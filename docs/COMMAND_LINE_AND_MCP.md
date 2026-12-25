# ThatOneProcess from the command line and AI tools

ThatOneProcess answers on `http://127.0.0.1:17421`, on your own computer only. The command line, scripts and AI assistants all use the same live data.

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

### When ThatOneProcess runs as administrator

It never does so by itself, and it ends when you close its window. While it does, assistants, scripts and `t1p` can still look at everything, but only programs that run as administrator too may change something. From an administrator terminal, `t1p cleanup --apply` just works. For an assistant there, use the program itself, which takes care of it:

```powershell
claude mcp add thatoneprocess -- "C:\path\to\ThatOneProcess.exe" --mcp
```

Your own scripts send the header `X-T1P-Key` with the text of the file `action-key`, in the data folder that `http://127.0.0.1:17421/settings` names. Only administrators can read that file, and it changes at every start.

## Scripts (HTTP)

The full description of the API is at `http://127.0.0.1:17421/openapi.json`.

[Back to ThatOneProcess](../README.md)
