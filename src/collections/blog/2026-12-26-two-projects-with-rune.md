---
title: "Two Projects with Rune, a New Native UI Framework for Rust"
date: "2026-12-26"
tags:
  - "rust"
  - "rune"
  - "gui"
  - "agents"
slug: "two-projects-with-rune"
description: "What I learned building a terminal app and porting an iced writing app to Rune, Anomaly's pre-release GPU-rendered Rust UI framework, with real numbers and honest tradeoffs."
heroImage: "blog/rune-two-projects"
unsplash: "Ksenia Yakovleva"
unsplashURL: "ksyfffka07"
---

Desktop UI in Rust has always felt one framework away from good. My writing app started in iced. Its editor never got past plain text. Over the last week I built two projects on [Rune](https://github.com/anomalyco/rune), a pre-release native UI framework from Anomaly, and it is the first Rust toolkit that has made me want to keep going.

## What Rune Is

Rune describes itself as "a native GPU-rendered Rust UI framework for macOS, Windows, Linux, iOS, Android and the web, with its own renderer, text, layout and springs." You write a `view` function that takes your state and returns a tree of elements, and Rune lays it out, draws it and routes input back to closures that mutate that state. If you have written React or used iced's Elm-style update loop, the shape will feel familiar. It did to me within an hour.

The feature that sold me is less flashy: every Rune app can run headless. That means a test (or a coding agent) can build the real view, click elements by key, type into them, step frames forward and read back what the app drew. I build most side projects with Claude Code. An agent that can check its own UI work, without a person squinting at a window, changes how fast a project moves.

Rune is also young. There are no tagged releases. The README tells you to pin a git revision of the `dev` branch, and the maintainers do not take pull requests: you open an issue, and their own agents pick it up. I knew that going in, and you should too.

## rtd: A Terminal Built on Rune From Day One

The first project is rtd, a persistent terminal where a small server owns your shells and a native desktop app draws them. Sessions survive closing the window, other machines over SSH show up beside local ones, and coding agents can drive every action from the command line. Rune draws the app. It lives in one crate, so the rest of the workspace never touches graphics.

Before writing any real code I ran a spike to answer the question that would have killed the project: can Rune's `grid()` element keep up with a terminal dumping output at full speed? On a 120 Hz 5120×1440 display, a 641×84 grid (53,844 cells in a window 5,000 points wide) held 60 fps when every row changed on every frame, with Rune's update taking 6.5 ms. Scrolling new lines in, which is what `cat` of a big file does, ran at 119.5 fps. That was the answer I needed. The cost is Rune shaping each changed row, and it reuses unchanged rows, so I never wrote the custom GPU pass I had budgeted for.

From the first commit on December 21 to now, rtd has grown to around 7,500 lines in the app crate, with tabs and splits, a Markdown document viewer built on `rune-markdown`, find, selection, mouse reporting and input method support. About 2,200 of those lines are tests. They run the real app headlessly against a real server and assert on what it drew.

The rough edges were real but small. `grid()` draws nothing at all, with no error, if you forget the `terminal-grid` feature flag. Turn it on explicitly. Rune handles Tab, Return and Escape itself by default for focus navigation, so a terminal has to capture those keys first through `on_key_capture`. Debug builds were the worst of it. Unoptimized Rune is too slow to judge by eye and too large for the macOS linker's unwind table, so the workspace builds dependencies at `opt-level = 2` even in debug:

```toml
[profile.dev.package."*"]
opt-level = 2
```

Rune's maintainers have also declined to include an embedded web view, saying it belongs outside their repository. That is a fair call. They do expose the hooks to place a native view inside a Rune window, so rtd will build that piece as its own library.

## writer-assist: Porting From iced

The second project is a better test, because it already existed in another toolkit. writer-assist is a small distraction-free writing app I first built with iced 0.13, all in one 1,183-line `main.rs` with a file sidebar, a settings panel and an editor. On Christmas Day I started a `rune-spike` branch. How far could a port get in a day?

The iced version worked. The editor was the weak spot. iced's `text_editor` holds plain text, so "bold" meant inserting asterisks around the selection one character at a time:

```rust
fn wrap_selection(content: &mut text_editor::Content, prefix: &str, suffix: &str) {
    for ch in prefix.chars() {
        content.perform(text_editor::Action::Edit(text_editor::Edit::Insert(ch)));
    }
    // ...then the suffix, then move the cursor back left
}
```

There was no spellcheck and no real formatting. Nothing about it looked like a native Mac app. In Rune the editor is a `text_input` over a rich `TextEdit`, and the features I had given up on are one builder call each:

```rust
text_input(&doc.edit, body_style(&pr.manifest.style))
    .key(EDITOR_KEY)
    .placeholder("Start writing…", t.text_secondary)
    .return_inserts_newline(true)
    .spellcheck(true)
    .on_edit(|s: &mut State| s.editor_mut())
    .on_input_change(|s: &mut State, _: &mut Tx| s.doc_edited());
```

Bold, italic, underline and strikethrough are real marks now. The Format menu sets headings, quotes, lists and alignment as undoable block styles, and every menu is a native macOS menu with real key equivalents, declared as a list of `MenuItem`s with a closure each. Open and Save use native file dialogs. The toolbar reads the window's chrome insets, so the traffic lights no longer cover the H1 and H2 buttons.

By the end of the day the port had passed the iced version: a binder sidebar with documents and folders, style, font and line-height pickers, light and dark themes, and autosave that still reads the old `document.json` from the iced build. It runs to about 2,000 lines across `state.rs`, `view.rs`, `project.rs` and friends. That is bigger than the iced file, but it does far more, and 272 of those lines are end-to-end tests. Dependencies went the other way. The iced build pulled 478 packages into `Cargo.lock`, and the Rune build pulls 99.

Tests were pleasant to write. A test builds a `Runtime`, taps an element by its key, types and settles a few frames:

```rust
fn tap(rt: &mut Runtime<State>, key: &str) {
    let (x, y) = rt.find(key).unwrap_or_else(|| panic!("no element keyed {key}"));
    rt.pointer_down(x, y);
    rt.pointer_up(x, y);
    settle(rt);
}
```

Rune also lets an app declare named scenes, such as dark mode, no sidebar or a long document, that you can render to an image without opening a window. I leaned on those all day. Most layout changes got checked before I ever opened the app.

## How It Compares

Here is how I see the usual options for a desktop app that needs to feel native.

| Toolkit | What it does well | Where it falls short |
| --- | --- | --- |
| iced | Clean Elm-style architecture, stable releases, good docs | Plain-text editor, no spellcheck, apps do not look or feel native on macOS |
| egui | Fastest way to a working tool UI, immediate mode is easy to reason about | Looks like a debug panel, text editing and typography are basic |
| Tauri or Electron | Full web platform, every widget you could want | A browser engine per app, and the UI never matches the platform |
| Rune | Native menus, rich text, spellcheck, GPU grid fast enough for a terminal, headless testing | Pre-release, pinned git revisions, no outside pull requests, debug builds need tuning |

The honest tradeoff is stability. iced and egui have releases you can depend on for a year, while Rune changes under you every few days. I keep every Rune call inside one crate in rtd and pin the revision in both projects. Upgrades happen on purpose, never by accident. If you need to ship something to customers next month, that risk might rule Rune out today.

## Wrapping Up

Rune has won me over. rtd proved it can draw a terminal at full speed, and the writer-assist port turned a plain-text iced app into something that finally feels like a Mac app, with native menus, spellcheck, rich text and a fifth of the dependencies. The headless runtime is the part I did not expect to love, because it makes real end-to-end UI tests cheap and lets a coding agent check its own work. The cost is living on a pre-release framework. Pin your revision, keep Rune at the edge of your codebase and read its issues before you file one. Have you tried Rune, or are you still fighting another Rust UI toolkit? Let's chat on [**Bluesky**](https://bsky.app/profile/joshfinnie.dev).
