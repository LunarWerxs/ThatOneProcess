<a href="https://thatoneprocess.com"><img src="assets/readme.webp" alt="ThatOneProcess: find that one process" width="100%"></a>

# ThatOneProcess

See what is running on your Windows PC, what started it, and what is slowing it down. A native process explorer and task manager, written in Rust.

**In development. There is no download yet.** To hear about the first release, choose **Watch › Custom › Releases** at the top of this page.

[What it does](#what-it-does) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/windows.webp" alt="Three ThatOneProcess windows of different heights: a dark one with the details of python.exe, a narrow light one showing programs as trees, and one with charts above the list" width="100%">

## What it does

- **Shows what started what.** Every process in a tree, with CPU, memory, GPU, disk and network use.
- **Names who is to blame.** Point at a process to see the app behind it, even if the program that started it has already closed.
- **Remembers.** It records what used the most, so you can look up what slowed the PC down an hour ago.
- **Finds what locks a file.** Ask about a file or folder and get the programs holding it open.
- **Shows who is connected.** Each network connection, with the program behind it.
- **Explains crashes.** It reads blue screen dumps and Windows' own error reports, and says what probably caused them.
- **Warns you** when a program keeps the PC busy or a drive is almost full.
- **Can take over from Task Manager**, `Ctrl+Shift+Esc` included, and hand it back.
- **Works with AI assistants and scripts** through a built-in MCP server, a local web API and the `t1p` command.

### What is slowing the PC down, and what started it

<img src="assets/screenshots/answers.webp" alt="Charts for the whole PC with the programs using the most, node.exe under the program that started it, and CPU and memory charts for python.exe" width="100%">

### What happened earlier

<img src="assets/screenshots/history.webp" alt="History page with CPU, memory and disk use over the last hour" width="620">

### What is locking a file

<img src="assets/screenshots/locked-file.webp" alt="Node.js and Python listed as the programs that have orders.db open" width="600">

## Questions

<details>
<summary><b>How is it different from Task Manager?</b></summary>

Task Manager shows what is happening now. ThatOneProcess also shows which program started each process, keeps a history, finds what locks a file and reads crash dumps.

</details>

<details>
<summary><b>Is it an alternative to Process Explorer?</b></summary>

Yes. It has the same kind of tree and colours, with threads, handles, loaded DLLs and signatures for each process. It installs no driver.

</details>

<details>
<summary><b>Which systems will it run on?</b></summary>

Windows.

</details>

<details>
<summary><b>When can I get it, and what will it cost?</b></summary>

Neither is decided yet. The first release will come with its price and licence terms.

</details>

## Ideas

Tell us what you want from it on the [Issues tab](https://github.com/LunarWerxs/ThatOneProcess/issues), or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation, and later the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved.

<div align="center">

[thatoneprocess.com](https://thatoneprocess.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com) &middot; [QuickDictate](https://quickdictate.lunarwerx.com)

</div>
