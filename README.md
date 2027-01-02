<a href="https://thatoneprocess.com"><img src="assets/readme.webp" alt="ThatOneProcess: find that one process" width="100%"></a>

# ThatOneProcess

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lunarwerxs-thatoneprocess-6f114545/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lunarwerxs-thatoneprocess-6f114545)

See what is running on your Windows PC, what started it, and what is slowing it down. A native process explorer and task manager, written in Rust.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneProcess/releases/latest/download/ThatOneProcess.exe)** · [Try it in your browser](https://thatoneprocess.com/#try)

One file, nothing to install. Free at home (it asks once for a free account after 30 days); [$5 a month or $50 a year](https://thatoneprocess.com/#pricing) for each PC at work. To hear about new versions, choose **Watch › Custom › Releases** at the top of this page.

[What it does](#what-it-does) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/windows.webp" alt="Three ThatOneProcess windows of different heights: a dark one with the details of python.exe, a narrow light one showing programs as trees, and one with charts above the list" width="100%">

## What it does

- **Shows what started what.** Every process in a tree, with CPU, memory, GPU, disk and network use.
- **Names who is to blame.** Point at a process to see the app behind it, even if the program that started it has already closed.
- **Remembers.** It records what used the most, so you can look up what slowed the PC down an hour ago.
- **Steps in.** When programs choke the PC, it slows them down or pauses them, and puts them back when you say so. In the tray menu: Help, I'm in danger.
- **Goes on without its window.** Turn on Record in the background, and a small Windows service keeps the history while the app is closed.
- **Finds what locks a file.** Ask about a file or folder and get the programs holding it open.
- **Shows who is connected.** Each network connection, with the program behind it.
- **Explains crashes.** It reads blue screen dumps and Windows' own error reports, and says what probably caused them.
- **Warns you** when a program keeps the PC busy or a drive is almost full.
- **Finds what runs too slow:** a USB 3 drive in a slow port, a screen below its best rate, a slow network cable, a missing driver, or a drive that keeps dropping out.
- **Can take over from Task Manager**, `Ctrl+Shift+Esc` included, and hand it back.
- **Works with AI assistants and scripts** through a built-in MCP server, a local web API and the `t1p` command.

### What is slowing the PC down, and what started it

<img src="assets/screenshots/answers.webp" alt="Charts for the whole PC with the programs using the most, node.exe under the program that started it, and CPU and memory charts for python.exe" width="100%">

### What happened earlier

<img src="assets/screenshots/history.webp" alt="History page with CPU, memory and disk use over the last hour" width="620">

### What is locking a file

<img src="assets/screenshots/locked-file.webp" alt="Node.js and Python listed as the programs that have orders.db open" width="600">

### Light when you leave it running

With about 450 programs running, average of three runs on 24 December 2026:

| | In the tray | Behind other windows | While you use it |
| --- | --- | --- | --- |
| **ThatOneProcess** | 15 MB | 18 MB | 103 MB |
| Process Lasso | 22 MB | | |
| System Informer | 41 MB | 42 MB | 43 MB |
| Process Explorer | 54 MB | 55 MB | 54 MB |
| Task Manager | 71 MB (minimized) | 71 MB | 72 MB |

In an hour in the tray it takes 9 seconds of processor time, where Process Explorer takes 2.5 minutes. Microsoft Edge draws the window, and is let go about 15 seconds after it is out of sight. [How it was measured](https://thatoneprocess.com/#compare)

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

Windows 10 and 11, with [a separate download for Arm](https://github.com/LunarWerxs/ThatOneProcess/releases/latest/download/ThatOneProcess-arm64.exe).

</details>

<details>
<summary><b>Windows says it does not know this program. Now what?</b></summary>

That happens with new programs, also when they are signed as this one is (by LUNARWERX LLC). Choose **More info**, then **Run anyway**.

</details>

<details>
<summary><b>How do I pay for it at work?</b></summary>

In the program, open **Help › License** and choose **Buy**. The license turns on by itself after you pay with Stripe. You can also buy at [thatoneprocess.com](https://thatoneprocess.com/#pricing): the key comes by email, and you paste it in the same place. A plan renews until you cancel it.

</details>

<details>
<summary><b>Where are my settings and history?</b></summary>

In `%LOCALAPPDATA%\ThatOneProcess`. To keep everything next to the program instead, make a folder called `data` beside it.

</details>

## Ideas

Tell us what you want from it on the [Issues tab](https://github.com/LunarWerxs/ThatOneProcess/issues), or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [Terms of use](https://thatoneprocess.com/terms/)

<div align="center">

[thatoneprocess.com](https://thatoneprocess.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com) &middot; [QuickDictate](https://quickdictate.lunarwerx.com)

</div>
