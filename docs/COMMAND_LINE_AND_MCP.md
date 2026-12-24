# ThatOneProcess from the command line and AI tools

ThatOneProcess answers on `http://127.0.0.1:17421`, on your own computer only. The command line, scripts and AI assistants all use the same live data. It is still in development, so names can change before the first release.

## Command line

| Command | Shows |
| --- | --- |
| `t1p health` | What is slowing the PC down |
| `t1p top chrome` | Processes, filtered by name |
| `t1p pid 1234` | One process in detail |
| `t1p locked C:\file.txt` | What is holding a file or folder open |
| `t1p conns` | Network connections |
| `t1p history 24` | What used the most CPU in the last 24 hours |
| `t1p crashes` | Crashes in the last 30 days |
| `t1p cleanup` | Left-over processes that could be stopped (`--apply` stops the safe ones) |

## AI assistants (MCP)

The MCP server has 37 tools. This connects it to Claude Code:

```powershell
claude mcp add --transport http thatoneprocess http://127.0.0.1:17421/mcp
```

Once connected, you can ask things like "what is slowing my PC down?", "what is locking this folder?" or "why did my PC restart last night?".

Some tools change things, such as stopping a process. Your assistant is told to ask you first.

## Scripts (HTTP)

The full description of the API is at `http://127.0.0.1:17421/openapi.json`.

[Back to ThatOneProcess](../README.md)
