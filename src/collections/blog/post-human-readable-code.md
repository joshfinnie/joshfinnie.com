---
title: "Post Human-Readable Code"
date: "2026-12-08"
tags:
  - "ai"
  - "agents"
  - "claude-code"
  - "code-review"
slug: "post-human-readable-code"
description: "Agents now write most of the code and review much of it too. Why readable code is losing its human audience, and what we should optimize for instead."
heroImage: "blog/post-human-readable-code"
unsplash: "Sixteen Miles Out"
unsplashURL: "sixteenmilesout"
---

For as long as most of us have been writing software, readability has been the closest thing our industry has to a shared moral code. We name variables carefully, split functions, and argue about formatting because someone will have to read this later. That someone is increasingly not a person. We think it is time to say out loud where that leads, which is toward code that no human reads at all.

## Why We Wrote Code for Humans

The old line says we read code far more often than we write it. For decades that was true. A function got written once and then read by every engineer who touched the module, every reviewer on every pull request, and whoever got paged when it broke.

The entire style guide tradition grew from that math, from Clean Code and linters to the long fights over tabs and the rule that a clever one-liner should become three boring lines. The compiler never cared. All of it was for the next human, who was expensive and slow and needed every bit of help we could give.

## Who Actually Reads Code Now

Look at who reads the code in a repository today. When we ask Claude Code to add a feature, it reads dozens of files before writing a line. When a test fails, an agent reads the stack trace, the test, and the implementation. When a pull request opens, more and more of the time an agent reads the diff first.

The human reading still happens, but it has moved. I still read a lot of code, because I've done this long enough that reading code is how I think. But over the past few months I've been handing pull request review to Claude Code, and honestly, its reviews catch things I would have skimmed past. It reads every line of every diff with the same attention, at 4pm on a Friday, without wanting to get back to its own work.

Once the writer is an agent and the first reviewer is an agent, the human sits at the end of the chain, reading a summary of what changed and why. That is a different job entirely.

## The Case for Post Human-Readable Code

Readability made sense when the expensive part of the system was human attention spent on implementation details. If agents absorb that attention, the economics flip. We stop paying for every engineer to understand every function, and the cost of code that is hard for a person to read drops toward zero, as long as the agent can still work with it.

Regeneration pushes this further. A human-written module carries years of decisions that nobody wants to redo, so we keep it readable and change it in place. Agent-written code is cheap to throw away. If tests and types pin down a module's behavior, we can ask for a new one rather than carefully editing the old one, and how the previous version read stops mattering much.

What humans read, in that world, is the contract: the types at the boundary, the tests that say what must always be true, and the docs that explain why the system looks the way it does. We'll come back to those, because they are where the real argument lives.

Review follows the same shape. The review I run is a skill I wrote called [staff-review](https://github.com/joshfinnie/skills/tree/main/plugins/joshfinnie-skills/skills/staff-review), and the important thing about it is that it reads far more than the diff. A script gathers every file outside the diff that references a changed symbol, and the skill then tells Claude to go open each one:

```md
3. Follow every lead from the script: each caller of a changed function,
   each file still using a renamed field or dropped column, each importer
   of a changed module. Open them and decide whether they still work.
```

From there it hunts for the connections no script can see, like frontends parsing the API's output, rows the old code already wrote to production, and how migrations actually get applied. No human reviewer I have worked with does that on every pull request, and I certainly don't. What comes back is a verdict, findings ranked by severity with a `file:line` and the concrete scenario that triggers each one, and a short list of what the branch got right. I read that report, and I go into the code only when something in it looks wrong.

## The 2am Objection

The standard objection is the 2am page. Production is down, the agent wrote the code nobody read, and now some groggy engineer has to open a file full of dense generated logic and work out what it does under pressure. We used to find that argument convincing. We don't anymore, because the person on call no longer has to be the one reading the code.

When something breaks now, the first move is to hand Claude Code the alert, the stack trace, and access to the logs, then ask what happened. It reads the failing path, the recent diffs, and the tests that should have caught it, faster than any of us could while half awake, and it does not care whether anyone wrote the code with human eyes in mind. The engineer reads the explanation and the proposed fix and decides whether it makes sense. That is still a human in the loop, but the human is reading a diagnosis rather than the source.

Security review follows the same pattern. The bugs that matter there tend to hide in the lines a tired reviewer skims, like a missing auth check or an unescaped value three calls deep. An agent that reads every line of every diff with equal attention is better at that job than a person working through the queue on a Thursday afternoon.

What remains is accountability. Somebody still signs off on what ships, and "the agent reviewed the agent" is a hard sentence to say after a breach. But accountability has never required reading every line. Engineering managers sign off on systems they have never read, and they rely on tests, process, and people they trust. We are heading toward that same relationship with our agents, where we own the outcome and the guardrails without owning the reading.

## Readability Moves to the Contract

Readability does not vanish. It moves out of the implementation and into three things that sit around it: types, tests, and documentation. These are the parts of a codebase that both readers depend on. Agents use them as guardrails while they work, and humans read them to decide whether the work is right. If we are going to stop reading the code, these are the places to spend everything we used to spend on clean functions, and we think most teams are still underinvesting in all three.

### Types Are the Interface

A type checker is the cheapest reviewer we have. It runs on every change, it never gets tired, and it tells the agent exactly where it went wrong in a format the agent can act on immediately. The stricter the types, the more mistakes get caught before any reviewer, human or agent, has to look. We lean on it hard.

That means writing types that carry meaning rather than just shape. Here is a signature we would want on the discount logic:

```ts
type Cents = number & { readonly __brand: "Cents" };

type DiscountResult =
  | { ok: true; price: Cents }
  | { ok: false; reason: "invalid_rate" };

export function applyDiscount(
  item: { price: Cents; cost: Cents },
  rate: number,
): DiscountResult;
```

A human can read those dozen lines and know a lot about the function without ever opening the body. Prices are in cents, so nobody passes dollars by accident. The function never throws, and callers have to handle the failure case because the compiler makes them. The agent writing the implementation gets that same information as hard constraints. For us this also means turning on `strict` and `noUncheckedIndexedAccess` in every TypeScript project and treating `any` in agent output as a review failure.

### Tests Are the Spec

If types describe the shape of the contract, tests describe its behavior, and they are the file we expect people to keep reading long after they stop reading the implementation. That changes how we write them. A test suite written for a human reader names the rule it protects, uses realistic values, and reads top to bottom like a short list of promises the code makes:

```ts
describe("applyDiscount", () => {
  it("never prices an item below its cost", () => {
    const result = applyDiscount(item({ price: 10000, cost: 8000 }), 0.5);
    expect(result).toEqual({ ok: true, price: 8000 });
  });

  it("rejects rates outside 0 to 1", () => {
    const result = applyDiscount(item({ price: 10000, cost: 8000 }), 1.2);
    expect(result).toEqual({ ok: false, reason: "invalid_rate" });
  });
});
```

The implementation underneath can be whatever the agent produced, tidy or a dense pile of branches for rounding and promo stacking. If these pass, we stop caring. That puts real weight on the tests. We review agent-written tests far more closely than agent-written code for that reason. A test that asserts the wrong thing is the one bug that lets every other bug through.

### Documentation Is the Onboarding

An agent starts every session knowing nothing. Each task begins the way a new hire's first day does, except it happens dozens of times a day, so whatever we write down gets read constantly. A `CLAUDE.md` at the root is the most-read document in any repository I work in now.

The trick is documenting what the code cannot tell a reader on its own. The agent can see what a function does by reading it, but it cannot see why the system has the shape it has or which rules nobody gets to break:

```md
## Pricing invariants

- All money is integer cents (`Cents`). Never use floats for prices.
- A discounted price can never go below `cost`. Finance relies on this.
- Promo stacking happens in `pricing/stack.ts` only. Don't apply discounts elsewhere.
```

Docs like this rot much more slowly than comments describing what a function does, because they record decisions instead of mechanics. They help humans too. A new engineer needs exactly this page, and it finally stays current because the agent reads it every day and complains when it's wrong.

### Maps Instead of Source

Hand-written docs cover the why, but somebody still needs a picture of what exists, and we want a tool to draw that picture. I built [repomap](https://github.com/joshfinnie/repomap) for the agent side of this. It is a small Rust CLI that uses Tree-sitter to parse a repository and emit a Markdown map of every file's imports and symbols. It shows signatures, not bodies. Run against the pricing module, it produces this:

```text
## pricing/discount.ts
imports: ./money
L3    | type      | export type DiscountResult                                   | (3 lines)
L7    | fn        | export function applyDiscount( item: { price: Cents; cost: Cents }, rate: number, ): DiscountResult | (8 lines)
```

I wrote it to give agents dense context without burning their context window on implementation, and `repomap --claude` keeps that map current inside `CLAUDE.md`. A map of signatures is the contract with the implementation stripped out, which is the level we argued humans should read at too. It is still a list of symbols, though, and people understand systems better as pictures.

So the human half of the map is a diagram. Claude can read the repomap output and draw the application as a whole, showing how a request moves through the modules rather than what any single line does:

```bash
repomap --max-tokens 8000 . | claude -p \
  "Draw a Mermaid flowchart of how a checkout request moves through these modules. Output a fenced mermaid block only." \
  > docs/architecture.md
```

For our pricing example, that comes back as something like this:

```mermaid
flowchart LR
  API["POST /checkout"] --> Cart["cart/service.ts"]
  Cart --> Stack["pricing/stack.ts"]
  Stack --> Discount["pricing/discount.ts"]
  Discount --> Money["money.ts (Cents)"]
  Cart --> Orders[("orders table")]
```

Regenerate it in CI on every merge and it never drifts from the code, which is the failure that killed every architecture diagram we ever drew by hand. The agent reads the map. The human reads the picture. Nobody reads the lines of code underneath unless something in one of those two views looks wrong.

## Putting It Together

Readable code was always a means to an end, and that end was helping the next person understand and change the system safely. Agents now do most of that reading, including at 2am, and I've stopped pretending my own PR reviews are better than what Claude Code gives me. We think the endpoint is code that humans rarely read, and the craft does not disappear so much as move to the contract around it. Strict types that carry meaning, tests written as a spec people actually read, documentation that records the why, and generated maps and diagrams of the whole system are where readability lives now, and they deserve the care we used to lavish on clean functions. Are you still reading every diff, or have you started putting that energy into the contract instead? Let's talk about it on [**Bluesky**](https://bsky.app/profile/joshfinnie.dev).
