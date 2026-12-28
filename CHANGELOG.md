# Changelog

What changes in ThatOneProcess, newest first.

## 0.3.3, 27 December 2026

- Health finds what runs slower than it can: a USB 3 device in a USB 2 port, a screen below the best rate it offers, a wired network at 100 Mbps, memory or PCIe lanes below what they are made for, and devices without a working driver. Each finding says what limits it and what to try.
- It notices a drive that drops out and comes back, twice in a day.
- It updates itself in Program Files too, after you allowed it once.
- After 30 days the window asks once for a free account. One account is enough for all our desktop programs, and it goes on working without the internet. A license for work needs none.
- The icon is green, so it stands apart from our other programs.

## 0.3.1, 25 December 2026

- Administrator rights are never permanent: they end when you close the window, and ThatOneProcess goes on in the tray with normal rights. File > Return to Normal Rights does it right away.
- The title bar says when it runs as administrator.
- Programs, files and links you open from an administrator window get normal rights, unless you tick "as administrator". Restart gives a program back the rights it had.
- Opened in place of Task Manager, it starts with normal rights.
- The window also opens when somebody else's administrator login was used to start it.

## 0.3.0, 25 December 2026

- Blue screen dumps are read correctly, a hardware error names the right part, and "before the crash" shows the minutes before the PC went down.
- The history no longer loses programs that ran for a short time, or when programs ended.
- "Close forgotten searches: off" stays off after a restart.
- When ThatOneProcess runs as administrator, other programs and websites can look but not change anything. Its own window works as before.
- Cleaning up never closes a running AI chat or an editor along with what it was started in.
- Which program uses a folder, not just a file, is found too.
- Windows' own programs are no longer called unsigned, nor ordinary small tools suspicious.
- Kill and Restart say what really happened, and how many processes will close along.
- An update that does not start is undone by itself. Opening a newer download replaces the older one that is running.
- If the program cannot start, it says why.
- Everything works with the keyboard and is described to screen readers, and small text is easier to read in every theme.
- AI assistants: `--mcp` uses the open window's data instead of recording a second time, and long lists are shorter.

## 0.2.0, 24 December 2026

- Minimized or behind other windows, it now uses 18 MB instead of 157, and comes back just as you left it.
- While you use the window it takes a third less memory, and less processor time.
- Updates itself: once a day it looks for a new version, checks that it is really ours, and starts it while the window is closed. Switch it off or check now in Settings.
- The programs are signed by LUNARWERX LLC.
- "Show in ThatOneFile" finds the ThatOneFile that is running.

## 0.1.0, 24 December 2026

The first version.

- Process tree with CPU, memory, GPU, disk and network use, and details for each process.
- Who is to blame: the chain of programs that started a process, and the app behind it.
- History of what used the most, and warnings for programs that keep the PC busy.
- Which program locks a file or folder.
- Network connections, with the program behind each.
- Crash reports: blue screen dumps, hardware errors and Windows' own error reports.
- Can replace Task Manager, and give it back.
- `t1p` command, local web API and MCP server.
- An Animations setting: Normal, Faster or Minimal.
- License page (Help › License) for using it at work: buy it there, or paste a key. Free at home.
- History and settings are kept in `%LOCALAPPDATA%\ThatOneProcess`, or in a `data` folder next to the program if there is one.
