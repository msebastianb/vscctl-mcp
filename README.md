# vscctl — a VS Code MCP server

`vscctl` gives an agent hands on **VS Code**: which windows are open, which file is in front, what
is open in each window, and the ability to open files, diffs, search a workspace and read or write
settings. It runs locally, speaks MCP over stdio, and needs **nothing installed inside VS Code**: no
extension, no restart, no debug port, no Accessibility permission.

That constraint is the point. Half of what an editor knows lives inside its process, and the usual
way to reach it is a companion extension — which means editing somebody's editor to let an agent in.
`vscctl` reads and drives the editor entirely from outside, through three doors that are already
open on any running VS Code:

- **the `code` CLI**, which reaches the live window over VS Code's own IPC socket (`-g file:line`,
  `-r`, `-n`, `--diff`, `--install-extension`, …);
- **`code --status`**, the only place that lists the open windows together with the **active file**
  and the workspace folder;
- **the state VS Code keeps on disk** — `workspaceStorage/<hash>/workspace.json` (which folder a
  window has open) and `state.vscdb`, the SQLite database where the open editors live. That is how
  it can tell you the 28 files sitting in your tabs, not just the focused one.

## What it does

Eight tools over MCP — the ones an agent needs on every turn — and nine more as CLI-only verbs.

| purpose | MCP tools | CLI only |
|---|---|---|
| look | `windows` `state` `read` `search` | `status` `history` `backups` |
| act | `open` `diff` `settings` | `folder` `settings-set` `ext` |
| wait | `wait_for` | — |
| rarely needed | — | `keybindings` `snippets` `palette` |

The split is deliberate and measured: the eight MCP tools cost **1,799 bytes of definitions ≈ 450
tokens on every turn** (asking the server for `tools/list`), down from 3,513 bytes / ~878 tokens
when all seventeen were exposed. The nine CLI-only verbs cost nothing until used — an agent with a
shell reaches them as `vscctl ext list`, everyone else never pays for them.

Examples:

```bash
vscctl windows                       # titles, active file, folder — what is on screen right now
vscctl state                         # open editors of the most recent window
vscctl read src/app.ts --grep "TODO" -C 2
vscctl open "src/app.ts:120"         # opens it in the running window, cursor at line 120
vscctl search "featureFlag"          # ripgrep across the open workspace
vscctl settings editor.formatOnSave  # reads one setting
vscctl ext list                      # CLI-only: which extensions are installed
```

## Install and connect

Requirements: macOS, Python 3 (standard library only), and the `code` CLI in `PATH` — in VS Code,
*Cmd+Shift+P → "Shell Command: Install 'code' command in PATH"*.

```bash
install -m 755 vscctl ~/.local/bin/vscctl
```

With Hermes Agent:

```bash
hermes mcp add vscctl --command ~/.local/bin/vscctl --args mcp
hermes mcp test vscctl
```

Any other MCP client takes the same stdio definition:

```json
{
  "mcpServers": {
    "vscctl": { "command": "/Users/you/.local/bin/vscctl", "args": ["mcp"] }
  }
}
```

Claude Code and the GitHub Copilot CLI install it with the shape every stdio server uses:

```bash
claude mcp add -s user vscctl -- /Users/you/.local/bin/vscctl mcp
copilot mcp add vscctl -- /Users/you/.local/bin/vscctl mcp
```

## What it cannot do, and why

Not a shortcoming of the implementation — these are the boundaries of driving an editor from
outside it. Say them out loud rather than let an agent guess:

- **Run editor commands** (Command Palette, save, format, rename symbol), **read diagnostics**, or
  **read the integrated terminal**. They live inside the VS Code process; reaching them needs an
  extension or synthetic keystrokes. `vscctl palette "<command>"` is the declared exception: it
  sends keystrokes and therefore needs Accessibility permission for the host app — without it, it
  returns `ok:false` with `not allowed to send keystrokes (1002)` instead of pretending.
- **Close a window.** Not exposed by the CLI, and killing the renderer would lose unsaved work.
- **See unsaved edits.** `read` shows the file on disk. VS Code's own unsaved buffers are in
  `Backups/` (`vscctl backups`, experimental).
- **Trust a high loopback port.** A `Code Helper` process listening on one answers
  `{"type":"error","error":{"type":"authentication_error"}}`: that is VS Code's own authenticated
  service, not a DevTools endpoint. Nothing to build on.

## Measured: a small local model using it

Four tasks, one after another, driven by **`Inkling-2-Mini UD-Q4_K_XL`** (Unsloth GGUF, MoE with
~5.4B active parameters, served by `llama.cpp` on an M5 Pro at ~26 tok/s) through Hermes one-shots.
No hint in the prompt, no skill loaded, no example of how to call a tool.

| task | tools it chose on its own | wall time | tokens | outcome |
|---|---|---|---|---|
| which window and file are in front | `windows`, `state` | 116 s | 70,951 | correct |
| how many files are open, plus the first three | `state` | 33 s | 51,472 | correct (27 files) |
| open a file and report what it contains | `open` | 37 s | 86,054 | file opened and read |
| which file is focused (repeat) | `state` | 37 s | 69,308 | correct, with the full path |

Two things this says, both useful:

- **Explicit tool names get found by a small model.** The failure mode seen with a terminal tool —
  the model hunting for tools and falling back to hand-written commands — did not appear here.
- **The prose still needs checking.** In the `open` task the model added a detail it never read
  ("a.md, identical, 9 bytes"). The tool returned correct data; the model embellished.

Cost note, honestly: 69k tokens for a task is **not** the tool definitions (450 of ~17k context per
call). It is four API calls, each carrying the system prompt and the conversation. Trimming tools
saves ~430 tokens per call; the dominant term is how many calls the task needs.

## Pitfalls worth knowing

- **`code --status` can come back empty right after another `code` call.** Retry once before
  concluding "no windows" — the tool does.
- **`state.vscdb` is a live database**: open it read-only (`mode=ro`) and never hold the connection.
  Its editor list is a memento, so it can be one action behind what is on screen; cross-check with
  the window title before asserting.
- **`settings.json` is JSONC.** A read-modify-write in Python strips `//` comments: back the file up
  first and say so (`vscctl settings-set` does both and reports the warning).
- **A long-lived MCP child keeps the old code.** Hermes keeps MCP server processes alive between
  sessions: after editing `vscctl`, the running child still serves the previous version (and its
  audit log stays empty). `pkill -f "vscctl mcp"` — Hermes respawns it — or reload the gateway.
  Check `ps -o lstart` against the file's mtime before debugging the new code.

Every invocation is logged to `~/.local/state/vscctl.log` with the verb and the calling process,
which is how the table above was verified: `vscctl mcp:call state | parent=.../python3`.

## Repository layout

```
vscctl            the MCP server + CLI (one file, standard library only)
README.md         this file
LICENSE           MIT
```

## License

MIT — see [LICENSE](LICENSE).
