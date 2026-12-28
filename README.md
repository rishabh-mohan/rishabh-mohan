<h1>
<picture>
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: reduce)" srcset="./beach-header-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./particle-field-still.svg">
  <source media="(prefers-color-scheme: light)" srcset="./beach-header.svg">
  <img src="./particle-field.svg" alt="Rishabh Mohan · Purdue Computer Science" width="900">
</picture>
</h1>

I’m a Purdue CS student (B.S. May 2029) interested in algorithms and machine intelligence. I build tools for problems I run into, such as keeping up with coursework and fixing web pages.

**Portfolio:** [rishabh-mohan.github.io](https://rishabh-mohan.github.io/)

## Selected projects

### <img src="./brightspace-icon.png" alt="" width="24"> [Brightspace Canvas Wrapper](https://github.com/rishabh-mohan/brightspace-canvas-wrapper) · Chrome and Firefox extension

A Canvas-style dashboard for Brightspace with what-if grades and optional Gradescope and Ed Discussion integrations. About 20 people use it.

- Courses, assignments, grades and the calendar in one interface.
- Gradescope and Ed Discussion work merged in, without duplicate reminders.
- What-if grades that follow the gradebook’s drop rules.
- Runs in the browser with the student’s own sign-in, and sends no data anywhere else.

Published on the [Chrome Web Store](https://chromewebstore.google.com/detail/brightspace-canvas-wrappe/ediicphlmlkiglmhnmfdkinefbnbckbp) and [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/brightspace-canvas-wrapper/).

<details>
<summary>View dashboard</summary>

![Brightspace Canvas Wrapper dashboard with demo course cards and a weekly task tracker](./brightspace-demo-dashboard.png)

</details>

### <img src="./beeline-icon.svg" alt="" width="24"> [Beeline](https://rishabh-mohan.github.io/beeline/) · Visual feedback for coding agents

Pin a note on any part of your local site, send it to Claude Code or Codex, and review the change on the page.

- Queue notes across a whole page, then send them to your agent together.
- Approve each change where it happened.
- Undo the last batch, with a warning if you have edited a file since.
- No code to add to your site. It works with any framework served from your own computer.

A Chrome extension draws the pins, and a Windows desktop app built with Rust and Tauri passes them to your agent. I designed it and directed AI coding agents to build it. Beeline is in private preview. You can [try the demo](https://rishabh-mohan.github.io/beeline/) on its site.

### <img src="./lb3-icon.svg" alt="" width="24"> [LB3 Android Port](https://github.com/rishabh-mohan/LB3_Android) · Static recompilation

A clean-room ARM64 Android port of LEGO Batman 3: Beyond Gotham (PC). A Python recompiler lifts the x86 binaries from your own copy into C, with its own VM, Win32 replacements and a Direct3D 9 to Vulkan bridge. No game files are included. I directed AI coding agents to build it. Inspired by Toby’s [LBM_Android](https://github.com/ttom795/LBM_Android).

### <img src="./d31-icon.png" alt="" width="24"> [d31](https://github.com/rishabh-mohan/d31) + <img src="./pack-studio-icon.png" alt="" width="24"> [Pack Studio](https://github.com/rishabh-mohan/pack-studio) · Game engine and editor

An independent Flutter rebuild of Korean Student Simulator’s 31-Day Mode, with no original game assets. Campaigns are JSON packs, and Pack Studio is the Android editor for them. I designed, directed and debugged both with AI assistance.

<details>
<summary>View d31 and Pack Studio</summary>

<p>
  <img src="./d31-gameplay.jpg" alt="d31 day-one school scene with weekly goals, subject stats, and activity cards" width="220">
  <img src="./pack-studio-screenshot.jpg" alt="Pack Studio home screen with New pack, Open pack, and recent packs" width="220">
</p>

d31 gameplay and the Pack Studio home screen.

</details>

## Open source contributions

- **[LNReader](https://github.com/lnreader/lnreader)**, a light novel reader for Android. I used AI agents for both: [opening Global Search from the Browse tab](https://github.com/lnreader/lnreader/pull/2388) (merged) and a [per-novel glossary](https://github.com/lnreader/lnreader/pull/2389) for fixing translated names (in review).

## More projects

- **[Better Google Home](https://github.com/rishabh-mohan/better-google-home)**: a Nest Hub-style interface for a Lenovo Smart Display, with timers, recipes and a morning briefing. It runs on LANovo and Home Assistant. AI-directed.
- **[rr-scraper](https://github.com/rishabh-mohan/rr-scraper)**: a CLI that saves serialized fiction for offline reading as TXT, PDF or EPUB.
- **[gemini-api](https://github.com/rishabh-mohan/gemini-api)**: a command-line client that drives the Gemini Enterprise web app through Playwright.
- **[Gemini Bridge](https://github.com/rishabh-mohan/hydrogen-bridge)**: a local OpenAI-compatible server that lets the OpenCode coding agent use an organization’s Gemini Enterprise models. AI-directed.

[More on GitHub →](https://github.com/rishabh-mohan?tab=repositories)

<picture>
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: reduce)" srcset="./day-ridge-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./night-ridge-still.svg">
  <source media="(prefers-color-scheme: light)" srcset="./day-ridge.svg">
  <img src="./night-ridge.svg" alt="" width="900">
</picture>
