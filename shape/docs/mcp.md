---
description: "WireFrameShape speaks the Model Context Protocol over stdio (JSON-RPC 2.0, one message per line; protocol revisions 2025-06-18, 2025-03-26 and 2024-11-05)."
---

# Driving WireFrameShape with an AI agent (MCP)

WireFrameShape speaks the [Model Context Protocol](https://modelcontextprotocol.io) over stdio
(JSON-RPC 2.0, one message per line; protocol revisions 2025-06-18, 2025-03-26 and 2024-11-05).
An agent models exactly like a person does: every tool runs engine commands, the same ones the
toolbar, palette, scripts and control channel use, and never opens a dialog.

Asynchronous product images go through the ordinary `execute` tool: `render.preflight`,
`render.start`, `render.status`, `render.cancel` and `render.export`. Keep the complete returned
job ID; image bytes remain in the session until explicit PNG export. See render jobs.

For sandboxed plugins and parametric timeline
features that also use `run(command, args)`, see RFC 0002. Desktop MCP in this
document remains the reference implementation today.

## Connect an AI client

An AI client reaches WireFrameShape through a small program that comes with it, `wfs-mcp-server`
(the bridge). The client starts it, and it passes every request to the WireFrameShape window you have
open. There is no key to paste and no server to run: the bridge uses the account WireFrameShape is
signed in to. The MCP server itself runs in the window: the bridge connects the client's stdio to a
session the window serves on its control channel (`mcp.session`,
control-protocol.md) and copies
bytes both ways without reading them. The tools, the folder limits, the scopes and the call count all
live in the window.

### What you need

1. **WireFrameShape, installed and open.** The bridge never starts it. Open a design too if you want the agent to work on one.
2. **Signed in to your WireFrame account.** The window answers an agent only for a signed-in account that may use MCP (see [The WireFrame account](#the-wireframe-account)).
3. **"Let AI agents connect" on.** It is on for a new install: Preferences > Penalty > Agents through MCP. The channel listens on `127.0.0.1` only and every connection must show a token made fresh for that launch.

### Find the bridge

It is installed with WireFrameShape, beside the app, by every installer:

| Package | Where the bridge is | Give your client |
|---|---|---|
| Windows Setup `.exe` | `wfs-mcp-server.exe` next to `wireframeshape.exe` (by default `%LOCALAPPDATA%\Programs\WireFrameShape\wfs-mcp-server.exe`) | that full path |
| macOS `.dmg` | `/Applications/WireFrameShape.app/Contents/MacOS/wfs-mcp-server` | that path |
| Linux `.deb` | `/usr/bin/wfs-mcp-server` | `wfs-mcp-server` |

Every example below says `wfs-mcp-server`; put what your install needs in its place. The bridge
takes no argument and no environment variable: a client's configuration is the program alone.

### The easy way: Help > Connect AI assistants

**Help > Connect AI assistants…** adds a `wireframeshape` entry to every client it finds on this
computer: OpenCode, Claude Desktop, Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot CLI,
Windsurf, Zed and VS Code. It writes the right command for the package the app runs from (the
table above), in each client's own form. A client counts as installed when its configuration folder
exists, and no client program is started. The same happens by itself when the app starts, and the
app says once which clients it connected. **Preferences > Penalty > Make WireFrameShape available to
AI apps on this computer** turns that off, which removes the entries it added. A run with `--control`
or `WIREFRAMESHAPE_CONTROL_PORT` (automation) leaves your clients alone.

| Client | Configuration file the app edits |
| --- | --- |
| OpenCode | `~/.config/opencode/opencode.json` (or `.jsonc`) |
| Claude Desktop | `%APPDATA%\Claude\claude_desktop_config.json`, `~/Library/Application Support/Claude/`, `~/.config/Claude/`, and the Microsoft Store package's folder |
| Claude Code | `~/.claude.json` (user scope `mcpServers`) |
| Cursor | `~/.cursor/mcp.json` |
| Codex | `$CODEX_HOME` or `~/.codex`, `config.toml` (CLI, IDE extension and desktop app) |
| Gemini CLI | `~/.gemini/settings.json` |
| GitHub Copilot CLI | `~/.copilot/mcp-config.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Zed | Zed's `settings.json` (`context_servers`) |
| VS Code | VS Code's user `mcp.json` |

Only the `wireframeshape` entries change; everything else in the file (other servers, comments,
order) stays as it was. Updates replace the file atomically and keep the previous version as
`<name>.bak`. A file that does not parse is left alone. An entry from an earlier release that names
`wireframeshape-cli` with the argument `mcp` is recognised as the app's own and rewritten to the
bridge. An entry you wrote yourself (extra arguments, another program) is left as you have it; if it
names `wireframeshape-cli`, the app tells you that program is no longer installed and what to put
instead. Restart the client afterwards.

### Claude Desktop

Open **Settings > Developer > Edit Config** (it opens the file the app really reads: the Microsoft
Store build keeps its data in its own package folder), and add WireFrameShape under `mcpServers`,
keeping any servers already there:

```json
{
  "mcpServers": {
    "wireframeshape": { "command": "/Applications/WireFrameShape.app/Contents/MacOS/wfs-mcp-server" }
  }
}
```

On Windows, double each backslash: `"C:\\Program Files\\WireFrameShape\\wfs-mcp-server.exe"`. Quit
Claude Desktop completely (from the notification area) and open it again. Open WireFrameShape
**first**: started without it, the bridge connects, offers no tools and says why, and does not look
again until the client restarts it.

Claude Desktop can instead use the WireFrameShape extension (`wireframeshape-<version>.mcpb`), which
carries the bridge alone; use the config entry or the extension, not both. The extension needs
WireFrameShape installed and open as well.

### Claude Code

```sh
claude mcp add --scope user wireframeshape -- wfs-mcp-server
```

`--scope project` writes it to the repository's `.mcp.json` instead. Inside Claude Code, `/mcp` shows
whether WireFrameShape is connected.

### Codex

```sh
codex mcp add wireframeshape -- wfs-mcp-server
```

or in `~/.codex/config.toml`:

```toml
[mcp_servers.wireframeshape]
command = "wfs-mcp-server"
```

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "wireframeshape": { "type": "stdio", "command": "wfs-mcp-server" }
  }
}
```

### VS Code

`.vscode/mcp.json` in the workspace. VS Code calls the list `servers`, not `mcpServers`; with the
wrong key the entry is ignored without a word:

```json
{
  "servers": {
    "wireframeshape": { "type": "stdio", "command": "wfs-mcp-server" }
  }
}
```

### OpenCode

`opencode.json`; the command is a list:

```json
{
  "mcp": {
    "wireframeshape": { "type": "local", "command": ["wfs-mcp-server"], "enabled": true }
  }
}
```

### Any other client

The bridge is an ordinary **stdio** MCP server. Give the client:

- **command:** the path to `wfs-mcp-server`- **arguments:** none
- **environment:** none; no key and no token

Gemini CLI, Windsurf and Zed take the same `command` in their own list (`mcpServers`, `mcpServers`,
`context_servers`); GitHub Copilot CLI wants `"type": "local"`, the command, `"args": []` and
`"tools": ["*"]`. The client's own documentation says where its configuration lives.

### Let AI agents connect, and what is counted

With "Let AI agents connect" on (Preferences > Penalty > Agents through MCP), the app opens its
control channel on `127.0.0.1:27878`, or the next free port when that one is taken, and says so once
the first time. It writes the port to `control/current.port` beside its token file; the bridge reads
both, so it needs no port and no token from the client. With the setting off and no `--control` flag,
the app listens on nothing and the bridge finds no window. With several windows open, the one started
last is found.

Connecting, `initialize`, `tools/list`, `ping`, and a few status tools are free. Every other tool
call counts as one of the account's MCP calls, a read as much as a change; a call that is refused or
answered with an error is given back. [The WireFrame account](#the-wireframe-account) says exactly
what counts. Penalty, the app's own AI, is counted like any other agent: it runs on your own key, or on your own Claude, Codex or Antigravity when you chose one in Preferences ([Penalty on Claude, Codex or Antigravity](agent-chat.md#penalty-on-claude-codex-or-antigravity-adr-0035)), and its tool calls spend MCP calls as an outside client's do. Its tools run inside the app over a local link: no program is started, no port stays open and no token is given to anything (ADR 0031).

### Check that it works

With WireFrameShape open and signed in, ask the agent: *"Call `app_status`."* It is free, and it
answers with the window's state. Then ask it to measure the open design (`measure`): that call counts.

### When it does not connect

The agent reports the bridge's own words (the `instructions` of the connection, and the error of
every tool call). What each one means:

| The agent says | Why | What to do |
|---|---|---|
| "WireFrameShape is not open, so this connection offers no tools (no WireFrameShape window has opened its channel on this computer)" | The bridge started, but no window has written its port. | Open WireFrameShape, sign in, check "Let AI agents connect", then reconnect the client: Claude Desktop, restart it or turn the extension off and on; Claude Code, `/mcp`. |
| "… (nothing listens on 127.0.0.1:PORT)" | A window left a port behind, or `--connect` names a port nobody serves. | Open WireFrameShape again, or drop `--connect`. |
| "… (no token for 127.0.0.1:PORT (no window listens there, or its token file is in another data folder))" | The window runs in a sandbox whose data folder the bridge cannot see. | Give the bridge the token: `--token-file FILE`, or the variable `WIREFRAMESHAPE_CONTROL_TOKEN`. |
| "WireFrameShape refused this connection: …" | The window did not accept the token or the request; the reason follows. | Reconnect the client. If it happens again, quit every WireFrameShape window and open one. |
| "This WireFrameShape cannot serve MCP to wfs-mcp-server …: update WireFrameShape" | The window is older than the bridge. | Update WireFrameShape, then reconnect. |
| "WireFrameShape is serving as many AI clients as it takes: …" | The window holds up to 5 sessions at once. | Close another MCP client, then reconnect. |
| A signed-out message, or "MCP is not included…" / "calls are spent…" | The window refuses every request from outside until a signed-in account may use MCP; it says why and how to sign in. Nothing ran and nothing was counted. | Sign in, or see the account's plan. |
| "… outside the folders this agent may use …" | A save or export went outside the session's folders. | Add `--allow-path DIR` to the client's arguments (below), or save inside the design's folder. |

When the window quits or crashes mid-session, the session ends and the client sees the bridge leave;
a call that was running may or may not have run, so inspect the design before sending a change again.

### Narrowing a session

A client's configuration is the bridge alone, and that is enough. A person who wants to narrow what
one client may do adds flags to its `args` (`"args": ["--allow-path", "/Users/NAME/Documents/Designs"]`;
for OpenCode, after the command in its list). The bridge can narrow a session and never widen it.

| Flag | What it does |
|---|---|
| `--connect 127.0.0.1:PORT` | A fixed port, or a second window (loopback only). |
| `--token T`, `--token-file FILE` | The window's token, when its data folder is in a sandbox the bridge cannot see. Prefer the file or the variable `WIREFRAMESHAPE_CONTROL_TOKEN`: command-line arguments are visible to other users in the process list. |
| `--allow-path DIR` | A folder where the agent may also read and write (repeatable; it must exist). Relative folders are made absolute against the folder the bridge runs in. |
| `--allow-any-path` | No folder limit. |
| `--require-allow-path` | Refuse to start when every `--allow-path` is unusable. |
| `--param-check off\|warn\|strict` | Check each call's parameters against the command's contract. |
| `--compact`, `--verbose` | Compact or full replies. |
| `--tools modeling` | List only the modeling tools. `--tools mechanism` and `--tools enclosure` list exactly the build belt of a mechanism's or an enclosure's stage (the build belt, memory tools included, with `insert_component` and `motion_study`, or with `wfs_check_clearance`, `wfs_check_interference` and `wfs_plan_enclosure`): the chat's bridge for such a stage, under agy's size cap. |
| `--scope`, `--allow-operations` | Narrow the session's scopes ([Scopes](#scopes-least-privilege-for-agents-adr-0025-section-4)). |
| `--live` | Accepted and meaning nothing: the bridge always works through the window. |

What the flags say goes to the window as the session's declaration; the window builds the folder
limits and the grant from it, and says in `notes` what it could not use (a folder that does not
exist), which the bridge prints on stderr. A declaration the window cannot read refuses the session:
it never means "no limit". Any other flag is refused with exit code 2. To pin the bridge to one
port, start the app with a control port (`wireframeshape --control 7878`, or `setx
WIREFRAMESHAPE_CONTROL_PORT 7878` once on Windows) and add `"--connect", "127.0.0.1:7878"` to the
arguments.

### The meeting lane

A design meeting's conductor reaches WireFrameShape's Penalty through the same program:

```sh
wfs-mcp-server --meeting-lane --connect 127.0.0.1:PORT [--token T | --token-file FILE]
```

The window runs with `--control PORT`. It speaks the seat protocol (seat-protocol.md)
on stdin and stdout and takes only those flags (`--connect` is required; anything else is a usage
error, exit 2). With no window reachable it answers the seat protocol's own refusal, `unreachable`.
[The design meeting](#the-design-meeting) says what the lane serves.

### With no window open

The bridge answers `initialize`, `tools/list` (no tools), `tools/call` (an error that says what to
do) and `ping`, until the client leaves. It does not move to a window opened later: reconnect the
client. It never starts the app (this replaces the start of the app by the first tool call, ADR 0013
point 3).

### The WireFrame account

As in WireFrameEDA, agents work in WireFrameShape for a signed-in WireFrame account. The window
answers a request from outside it (an agent over MCP, a script on the control channel) only then;
before the user signs in, or when MCP is not available for the account (or for a build too old to
count its calls: the account server decides), every request is refused with why, and nothing runs.
A signed-out window says how to sign in. `running`, `mcp.options` and `app_status` answer anyway.

What counts (ADR 0013 point 4, as in WireFrameEDA). **Free:** connecting, `initialize`, `tools/list`,
`ping`, reading the `wireframeshape://commands` catalog, subscribing to the design and the notifications it brings ([Changes the server pushes](#changes-the-server-pushes)), and the tools `app_status`, `running`, `pending`, `job_status`, `list_commands` and `describe_command`, and a poll of a Penalty job already handed over (`ask_penalty` with `job`, no `task`).
**Every other tool call and the `wireframeshape://design` and `wireframeshape://project/brief` resource reads count as one of the
account's MCP calls, a read as much as a change**, in one balance with WireFrameEDA (the month's
free calls first, then any calls added to the account; the account server decides the balance and
what an account may use). A call that is refused, or answered with an error, is given back. The
server asks the window before each call (`mcp.meter` on the control channel,
on a connection of its own so a call still running never holds it up). A take names the tool and a digest of its arguments, for the app's own guards; neither leaves this computer. The window leases the calls
from the account server in blocks of 50 and settles each block when it is spent, after two idle
minutes, when the agent leaves (not while another session's call is still running: the idle settle then catches up, as a settlement under a running call would lose that call's give-back), at sign-out and when the app closes. A give-back that finds its block already settled is credited to the account's next call, and the credit ends at sign-out. A `take` and a `give_back` every two minutes keep a block from being settled as idle until it is spent or expires (no call goes uncounted while the window lives; the account server's own accounting of an unsettled block is its business). Every lease carries a
`lease_id` (a UUID): a lease whose reply was lost is asked again with the same id and gets the same
block, and the server's `lease_conflict` (409) is asked again once with a new id. `mcp_not_released`
(409) means this build is too old for the account: the tool says to update WireFrameShape. Out of
calls, a tool answers `Not run: This account's MCP calls are spent for now…` and nothing runs;
nobody signed in, it says how to sign in. Nothing here ever offers a sale. A headless development
session counts nothing.

The window counts what reaches it from outside, not only what this server sends: a counted call's
`take` from a session of this window answers with a ticket for that one call, which the server puts on that call's requests
(`mcp_ticket`). Only a session of this window is given one: its identity was minted in the window and is never shown, and the ticket vouches only for requests that show it. A client that only speaks the control protocol (a script, a wrapper written from these docs, an out-of-process pump from before the in-app server) is counted for its `take` and gets no ticket, so it pays for each request it sends. A call that runs an `engine.batch` or `engine.script` costs `max(1, ceil(steps / 20))` MCP calls (20 steps are one call, 21 are two, the largest batch of 1,000 is 50), the steps summed over the call's batches and scripts; the window counts the steps from the request it runs, and takes the calls beyond the first before the request runs, all or none: if the account cannot pay them all, the request is refused with the calls it needs and the calls left, nothing runs and nothing is taken for it. A give-back returns every call the call took. The same holds for a request with no ticket and for the chat's agents and Penalty (ADR 0026, the Q6 amendment). A session's ticket covers 1,064 units (a batch or script spends one for each step, any other request one, a free read none: one call's work is bounded by its 1,000 steps, plus what a tool sends around a full batch),
alive 60 s after its latest request's reply (an hour for a batch) and while a request is running,
ended by the next `take`, `give_back` or `settle`, and, for every ticket, at sign-out and when the app closes. The window gives a call back only when nothing
ran under it, judged by the call's own requests and not by what the window did meanwhile: no request is still running, none was answered well, and none made an `Ok` entry in the action log (so a script that stopped at a failing step stays counted, a request refused before it ran did nothing, and a batch that fails at its first step, at run time, ran nothing: its own checkpoint is not an effect); an export or a plugin run stopped by `control.cancel` or the person's Stop counts as having run, since its files may be written, while a stopped reading did nothing; the design's activity stands in only for a request whose effects the window did not note. A call that ends having failed outright and was never given back by the server (a long call answered "still running" whose job later failed) is given back by the window when the session's next call begins or the session ends. The seat gives back a consult or a read only when the window refused it before anything ran; one that answered, even with an error, ran a turn or a read and stays counted. Free reads count neither for nor against it; a give-back it did not see earned is
refused and reported with the next progress report and the settlement. Any other request from outside the window (a script on the control channel, a client of its own) is a
call of its own, counted before it runs. The window holds a closed list of free reads, by method and
params, and nothing a client says adds to it: `mcp.options`, `app.status`, the lane's `meeting.lane.open`, `describe`, `classes`, `busy`, `poll` and `stop` (its consult and read are calls, and so is any method added later), `engine.execute` of `plugin.tools` (the plugin part of `tools/list`), of `engine.describe` (one command's entry of the catalog) and of
`edit.turn.end` (a session's clean-up of a turn it left open), `ai.ask_penalty` with a `job` and no `task` (a poll of a job already counted), and, with no parameter but the
transport's own (`allow_paths`, `design_folders`, `param_check`), `control.subscribe` and
`document.revision` (the two fields `app_status` shows), `document.selection` (the block every
counted reply carries), `engine.commands` (the catalog) and `ui.documents` (the tab rows). A free
read under a ticket keeps its call alive and spends nothing. Penalty (the account's own AI in the agent chat, its pipeline's stages and the jobs a captain hands it) is counted
like every other agent (ADR 0026, amended 2026-12-14): there is no free Penalty. Every agent in the chat (Penalty, a model on the user's own key, a custom agent, Claude
Code, Codex) spends the account's one balance like any MCP client, from its first call: the free
200 calls a month (shared with WireFrameEDA), then the packs or Unlimited, and the server's own
refusal when it is spent. The one request not counted is a development build's own ACP endpoint for Penalty
(`WIREFRAMESHAPE_DEV_PENALTY_ACP`, which no release build has), known by the window's own knowledge of which endpoint it
started, never a name a client gives.

The bridge works only through the window: it has no flag for a session of its own (`mcp`,
`--headless` and `--in` are refused with exit code 2 before it connects to anything), and while no
window is open it has no tools and says to open WireFrameShape and sign in. Headless sessions exist
in development builds only (see [Development builds](#development-builds)).

`execute` `view.pick` with `rays: [{origin, dir}…]` answers in every session, headless too:
for each world ray, the body, face index, world `point`, outward `normal` and `depth` where it
first meets the design's shown bodies, decided on their exact faces (`null` where it meets
nothing; `all: true` lists every body it meets, nearest first). In a development build's headless session the engine answers; connected, the app does.
Picking screenshot `pixels` requires a connection to the running WireFrameShape app; `frame:
"model"` chooses the pixels of a rendered model image and does not enable headless pixel picks.
See `ui.pick` in the control protocol for pixel and ray parameters.

### The app listens when turned on

The desktop app opens its control channel on `127.0.0.1:27878` (or the next free port when that
one is taken) when Preferences > Penalty > Agents through MCP > "Let AI agents connect" is on. It is
on for a new install (turn it off there; an explicit off stays off); the setting and its port take effect at once. It is reachable from this
computer only, and every connection must show the token made fresh for that launch, readable only
by your user account (control-protocol.md). The app writes the port to
`control/current.port` in the same folder as its token file; `wfs-mcp-server` with no
arguments reads it. `--control PORT` and `WIREFRAMESHAPE_CONTROL_PORT` still choose the port and apply
even when the setting is off. With the setting off and no flag, the app listens on nothing.

Bridged, the server finds the app's control token in the token file the app wrote for that port
(control-protocol.md); `--token T` or `WIREFRAMESHAPE_CONTROL_TOKEN` give
it explicitly when the app runs in a sandbox whose data folder the server can't see (prefer the
variable: command-line arguments are visible to other users in the process list).

A client that starts its server before the window (or after the window was closed) gets a server with no tools, whose
`instructions` say that WireFrameShape is not open; reconnecting the client after the window runs finds it. When the window quits or
crashes mid-session, the session ends and the client sees the server leave; a call that was running when it went away may or may not
have run, so inspect the design before sending a change again.

The window serves up to 5 MCP sessions at once on its own port and 1 on each agent endpoint of the chat (Penalty's own sessions, in the panel, in a job and in a meeting consult turn, are served inside the app over a local link and take no place on any port), and 8 handed-over connections
per listener (the pumps connected to a session hold control connections of their own, which count against the listener's 16 places
like any client's). A session past the limit is refused with `too_many_sessions`, which the pump retries three times and then reports
("WireFrameShape is serving as many AI clients as it takes"). A call past the places says the app refused it without running it, so it is
safe to send again once one of them has ended. A staged job of an agent that starts one MCP server for each session opens one more agent endpoint for each stage that has tools (at most 16 for the job), each with a token of its own and, in a development build, its own session key; they all close when the job ends, so they never meet the limit of 1 session an endpoint. A session holds its place while its client is connected, however idle; the person
closes the window's channel (Preferences > Penalty > Agents through MCP) to end every session.

stdout carries only protocol messages; errors go to stderr. Bridged screenshots are written to a
temporary file by the app and read back by the server, so both must run on the same machine.

### Parameter checking

Commands with a typed parameter contract (every new command, and more of the older ones as they
are converted; `describe_command` shows a command's schemas) can be checked as they are called.
`--param-check off|warn|strict` sets the level for a headless session, including a script or
recipe given with `--in`, and for calls bridged to the app; the default is `off`, which changes
nothing. `warn` runs the call and adds `param_warnings` to its result, such as ``unknown key
`operaton`; did you mean `operation`?`` (a starting script's warnings go to stderr). `strict`
refuses the call, and the design is left as it was. Bridged, the server asks the app once per
connection whether it checks a request's own level (`control.capabilities` and `param_check` in
control-protocol.md). If it does, every call and `batch` is sent with the
level and the app checks it against its own commands, so a newer app's keys are not refused. At
`strict`, a reply that doesn't say the app checked the call at that level is an error (it may
have run unchecked: inspect the design), and the server checks the next calls itself.
An older app is checked here instead, against the server's own commands' contracts, before
anything is sent: `strict` sends nothing that breaks one, and a command the server has no
contract for goes to the app unchecked. With such an app, use the server from the same release:
an app newer than the server may take keys the server's contracts don't know yet, and `strict`
would refuse them.

### Which files the agent can reach

Tool calls read, write and delete files only inside the server's folders:

- the folder of the open design (the `--in` design, the design open in the app, or whatever
  the agent last opened or saved), when it lies strictly inside your home folder (or the temporary
  folder) and not in a hidden folder, or on Windows at least two folders below the root of another
  local drive (neither your home drive nor the system drive) outside system and hidden folders.
  Home itself, a folder above it (`/`, `/home`, `/Users`, a drive's root), a top-level folder on
  another drive, Windows system folders, hidden folders such as `~/.config`, and folders elsewhere
  don't count. Hidden files and folders inside the design's folder (`.env`, `.git`, `AppData`) are
  out of reach too;
- on the same terms, every folder the agent opened or saved a design file in during this
  server's run (`open`, `save`, or `doc.open`, `file.save` and `file.save_as` through `execute`
  or `batch`, with the path given in full) and, headless, every folder a design was open in,
  until the server stops (the 16 most recent). So after a new design, an opened STEP file or a
  save-as elsewhere, the agent can still save beside the design it worked on. Such a call
  succeeded only because its folder was already one of the agent's, so no folder joins just
  because the agent names it;
- WireFrameShape's own recovery folder, so `doc.recovery_list`, `doc.recover` and
  `doc.recovery_discard` work out of the box (discarding deletes only real recovery entries);
- the server's own scratch folder (a new private `wireframeshape-mcp-*` folder in the temporary
  folder), where `screenshot` without a `path` goes;
- every `--allow-path DIR` (repeat it for more). A folder named here is reached in full,
  hidden files included. A folder that does not exist (or can't be resolved) is left out and
  stderr says so (`allow-path DIR ignored: it doesn't exist`); the server still starts. In a
  development build's headless session (it decides paths itself), a refused path
  under it names that `--allow-path` in the error. A folder that does not exist yet is not
  accepted: create it, then name it. `--require-allow-path` makes the server refuse to start
  when every `--allow-path` is unusable.

The CLI removes its own scratch folder if it is empty when the MCP command returns, including
after a startup error. A nonempty scratch folder is kept, so saved files are not deleted.

The working folder the server was started in does not count by itself, so `~/.ssh`, `~/.aws`,
`~/.bashrc` and other dotfiles are never in reach by default. stderr lists the folders at
start-up and says when the `--in` design's folder was left out; `--allow-path` adds it back.

Paths are resolved before they are compared, so `..` and symlinks that lead out are refused
(saving through a link writes the file it points to, so the link's target is what counts), and
a new file must go into a folder that exists (a missing folder inside an allowed one is reported as missing; it is not created and does not call for a wider `--allow-path`). On Windows a path must be on a local drive
(`C:\…` or `\\?\C:\…`): UNC, device and NT paths in any spelling (`\\server\share`,
`//server/share`, `\\?\UNC\…`, `\??\…`, `\\.\…`), drive-relative paths (`C:file`), a `:` in a
file name (alternate data streams), reserved device names with any extension (`NUL`, `CON`,
`COM1.txt`, …) and short 8.3 names (`PROGRA~1`) are refused before any file system call, and the
resolved path is checked again, so a link or junction that leads to a share is refused too. This
includes a `sketch.text` font given as a file path and the font file a design's text names when
the design is opened; installed fonts named by family still work.
The server spells its own folders (scratch, recovery) with long names, so they work when the
temporary folder's path has a short name (`…\NAME~1.XYZ\AppData\Local\Temp`, as Windows often
gives when the user folder's name is long).
A refused path is a tool error saying why.

A KiCad board's component models are read from the board's folder (in reach, because the agent
opened the board there) and from KiCad's own 3D model library on this machine: the installed
`3dmodels` folder, and the folders the shell's and KiCad's own `KICAD<n>_3DMODEL_DIR` and
`KISYS3DMOD` variables name. Nothing else outside the agent's folders opens that way: only model
files (`.wrl`, `.wrz`, `.step`, `.stp`, `.stpz`) inside those folders, with links and `..` resolved
first. A model in any other folder is refused with the folder named in the board's `warnings`;
add it with `--allow-path`.

A hard link inside an allowed folder can't be told apart from an ordinary file, so a hard link
to a file elsewhere is reachable through it; don't keep such links in a folder you allow.

```sh
wfs-mcp-server --allow-path ~/designs --allow-path ~/exports
wfs-mcp-server --allow-any-path   # no limit (the behaviour before this option existed)
```

When a `save` (or any other call) is refused with `… outside the folders this agent may use …`,
add the folder to the bridge's `args` in your MCP client's configuration (see
[Narrowing a session](#narrowing-a-session)), for example
`"args": ["--allow-path", "/Users/NAME/Documents/Designs"]`, and restart the client.
An agent should ask you to do that rather than save through the app's control port, which
knows nothing of these folders.

Bridged, the server sends its folders with every request (`allow_paths`, and the folders the
agent opened or saved a design in as `design_folders`, see
control-protocol.md) and the app adds its own recovery folder and the
folder of the design open in it, under the same rules, so give absolute paths: a relative one
resolves against the app's working folder, not the server's. The app's own
file dialogs are never limited.

### Compact output

Compact output is the default, because an agent pays for every byte. The verbose form (the
replies of earlier releases: pretty-printed, whole, no size cap) is there on request:

- `wfs-mcp-server --verbose`;
- or the environment variable `WIREFRAMESHAPE_MCP_COMPACT=0` (`false`, `no` and `off` work too;
  `1`, `true`, `yes`, `on`, empty or unset: compact; any other value is an error at start-up).
  `--compact` and `--verbose` win over the variable; both at once is an error.

`wfs-mcp-server --tools modeling` lists only the modeling tools (building, measuring,
looking, the design's state and history, the failure tools `explain_failure` and `sketch_status`, the report `analyze`, saving and exporting, and the memory tools `project_brief`, `memory_recall`, `memory_write` and `handover_write`; a failure block's `next` names a tool on this list); the others, and plugins, are not
listed and a call to one is refused as unknown. The agent chat starts Penalty's bridge this way on
a development engine with model routes ([agent-chat.md](agent-chat.md)): Google Antigravity
(`agy acp` 1.5.16) leaves the largest definitions, `batch` and `execute`, out of its model's tools
when a server lists all of WireFrameShape's, then answers "unknown tool" for them.

**Preferences › Penalty › Agents through MCP › Compact output** in the app keeps every server bridged
to it (`--connect`, and the agents its chat starts) compact, even one started with `--verbose`.
The server asks the app (`mcp.options` on the control channel) when the
agent first lists or calls a tool, and keeps the answer for the session, so the tools it listed
keep their shape: a change applies to agent sessions started after it. An app that is not running
yet is asked again on the next call. With compact output:

- Tool results that are JSON are compact, not pretty-printed.
- No reply's text is larger than **24,000 bytes** (about 8,000 tokens; pictures are not text).
  A larger reply is cut where it is longest (its longest lists to their first entries, then its
  longest strings), stays valid JSON, and carries `reply_truncated: {reply_bytes, cap_bytes,
  cut: [{at, shown, of, unit}], more_cuts, how}`: how large it was, what was cut and how to ask
  for the rest (a filter, a page or a field list, as `how` says for that tool). A reply that is not
  JSON ends with a line saying the same. The cap leaves whole what a call asks for whole: a skill
  document (`skill_reference`), one command's schemas (`describe_command`), sketches named in
  `inspect_design {sketches}`, and `execute` or `batch` with `verbose: true`.
- `list_commands` with nothing to narrow it is a directory of the command areas, and a listing
  larger than the cap comes back as its first page with `next_offset`.
- `body_topology` counts its faces and edges first and pages them (`offset`, `limit`, `fields`).
- `execute` and `batch` default to `verbose: false` (see [Compact replies](#compact-replies)).
- `inspect_design` summarises each sketch (`id`, `name`, `plane`, the number of `points`,
  `curves`, `constraints` and `profiles`, `dof`, `status`, `visible`) instead of returning its
  contents: a sketch of 720 points is some 4 KB in the summary and over 80 KB in full. `sketches`
  takes a list of sketch names or ids to return in full (as `execute` `sketch.inspect` gives
  them), `true` for all of them, or `false` / `"summary"` (the default). `bodies` (a list of
  names) keeps only those bodies and measures only them; `"names"` and `false` work as without
  compact output. An unknown sketch or body name is an error that lists the names there are.
- Tool results that are JSON are compact, not pretty-printed.

On the sample plate (`sample::script`, one body), reply sizes in bytes, verbose → compact:
`list_commands {}` 393,481 → 1,889; `inspect_design {}` 14,343 → 3,086; `body_topology {body}`
18,273 → 9,276 (whole: the plate fits the cap).

```sh
wfs-mcp-server --connect 127.0.0.1:7878 --verbose
WIREFRAMESHAPE_MCP_COMPACT=0 wfs-mcp-server --connect 127.0.0.1:7878
```

### Desktop app management

External MCP clients connected to the desktop app can also use:

- `documents {}` lists tabs. `action: "switch"` selects `index`; `"close"` closes it
  (the active tab if omitted); `"new"` opens an empty design.
- `quit_app {}` exits cleanly, avoiding crash recovery on the next launch.
- `preferences {}` reads the display and unit preferences: `default_units`, `theme`, `language`, `up_axis`, `ui_scale`, `zoom_to_cursor`, `smooth_wheel_zoom` and `show_frame_rate`. Named keys set them and return the updated values.
- `agent_cursor {}` reads cursor settings; `show`, `speed` (1–5 or `"instant"`), and `follow_camera` change them.

Closing or quitting with unsaved changes is refused and names the designs unless `force: true`
explicitly discards them, including their recovery copies. These calls never open dialogs.
`preferences` refuses every other key before changing any settings, so an AI client cannot change plugin access, graphics, file limits, signing or file paths, or use the interactive `open`, `button` and `stand_up` actions.
Headless servers return an error
saying they need the desktop app. Confined clients cannot start persistent `theme_follow` reads; use inline `theme_import` instead. These tools cannot be used as `batch` steps or wrapped in
`execute`. The in-app Penalty does not offer them: its permission gate excludes app management.

### Tool annotations

Each tool says what it may do, for clients that ask before running tools (or auto-approve on
these hints). An annotation cannot depend on a call's arguments, so where a tool can both look and
write, a read-only tool stands next to it. `list_commands`, `describe_command`, `inspect_design`,
`measure`, `body_topology`, `skill_reference`, `crash_reports`, `pending`, `running`, `query` (a
read-only command; anything else is refused), `look` (a picture, no file), `compare_picture` (it
reads the reference picture and writes nothing), `wfs_check_clearance`, `wfs_check_interference`,
`wfs_get_project_digest`, `wfs_wfe_link_status` and `wfs_plan_enclosure` are read-only (`look` may
turn the view, never the design). `set_parameter`, `undo` and `redo` change the design undoably,
and so does `check_parameters` (it changes the design and puts it back: not read-only, not
destructive). `new_design` replaces it (destructive). `documents` and `quit_app` are
  also destructive, because a forced close can discard unsaved work; `preferences` and `agent_cursor`
  change app settings (not read-only, not destructive). `execute`, `batch`, `open`, `save`, `export`,
`screenshot` (whose `path` writes a file), `ask_penalty` (Penalty may do what those tools do) and
the WireFrameEDA tools that write to the exchange folder can read, write, overwrite or delete files: they are not read-only, `destructiveHint` and
`openWorldHint` are true. `crates/mcp/src/tests.rs` holds every tool to its annotation, and
`the_read_path_changes_nothing` runs every command `query` accepts and checks that the design, its
undo history and the view are as they were.

`cancel` changes the design only by keeping a change from landing; it touches no files.

### Agent skills

The `skills/` folder of the source tree holds these [Agent Skills](https://agentskills.io) for agents that model through this server:

- `wireframeshape-modeling` covers building a new part.
- `wireframeshape-editing` covers changing an existing design.
- `wireframeshape-checking` adds checks for errors WireFrameShape does not report, regression tests and porting, next to the other two.
- `wireframeshape-mechanisms` covers assemblies: joints placed by world coordinates, motion links, closed loops such as actuators, contact sets and motion studies, checked against analytic values.
- `wireframeshape-sheetmetal` covers flanges, bends and flat patterns.
- `wireframeshape-reporting` turns a problem the user hit into a bug report: it reproduces it in a fresh design, shrinks it to a minimal command script, checks the numbers with `measure` and a screenshot, and searches existing issues first.

They cover the workflow, the command shapes, how to verify with `measure`, and the known traps. With them an agent builds a part in a few `batch` calls and reads far less output. To install them for Claude Code, copy the folders into `~/.claude/skills/`. The `skill_reference` tool below serves the same documents without any files.

The `skill_reference` tool returns these documents from the copies built into WireFrameShape, so an agent without file access can follow them: `{"skill": "wireframeshape-modeling"}` returns its `reference.md`, the default file. Mechanisms and sheet metal also have `reference.md`, checking has `reference/porting.md`, and every skill has `SKILL.md` (editing uses modeling's reference). `wireframeshape-reporting` has `SKILL.md` and `reference/report-template.md`. It also serves the WFS Agent's skills a modelling agent follows, each a `SKILL.md`: `wfs-agent` (its rules: approvals, provenance tags, the task lifecycle), `wfs-concept` (a product's form before its detail; it also has `reference.md`), `wfs-enclosure` (an enclosure around a board, and how to prove it), `wfs-contracts` (the data WireFrameEDA and WireFrameShape share) and `wfs-engineer` (the engineer's guides, one document per topic: see `read_guide`) and `wfs-mechanical-design` (a product of several parts as a pipeline of roles; it also has `reference.md`). The reply cap never cuts a skill document. It never reads a path from disk, and an unknown skill or file is refused with the available choices. WireFrameShape's own chat turns the agent's file tools off, so this is how its agent reads the skills there. The instructions the server sends at `initialize` point agents at `skill_reference` first, then say how to plan the numbers, build in a few `batch` calls and verify each stage with `measure`; the same pointer is in the system note WireFrameShape's own chat gives its agent.

### Development builds

This is true of a development build only (a build from the repository with `cargo build`), never of
an installed WireFrameShape. No package contains `wireframeshape-cli`; the repository keeps it for
tests, the labs, the book and the extension's tool list.

```sh
# The pump the bridge replaced, with the same flags, and the meeting lane as `seat`:
wireframeshape-cli mcp
wireframeshape-cli mcp --connect 127.0.0.1:7878
wireframeshape-cli seat --connect 127.0.0.1:7878 --token-file FILE

# An in-process design session of its own, with no window (screenshots are drawn on the GPU),
# optionally from a design file or a command script. A release build of the CLI refuses both
# before it connects to anything.
wireframeshape-cli mcp --headless
wireframeshape-cli mcp --in part.sc
wireframeshape-cli mcp --headless --meeting-chair wfs   # or WIREFRAMESHAPE_MEETING_CHAIR=wfs

# The tools the server lists (name and description, no plugin's) as JSON, without connecting to
# anything; the extension's packer reads it (docs/releasing.md).
wireframeshape-cli mcp --tool-manifest
```

A development build with no window serves a headless session for that run (it does not move to a
window opened later), unless `--live` or `--connect` was given; a headless session counts nothing,
and its sign-in screen can be skipped with `WIREFRAMESHAPE_NO_SIGN_IN=1`. A release build of the CLI
(`WIREFRAMESHAPE_LAB_CLI=1` keeps the headless sessions for timing) refuses `run`, `eval`, `check`,
`script`, `snapshot`, `render`, `exec`, `plugin` and `crashes replay`: they need a development
build. Everything else the CLI did has a place in the app: `wireframeshape --crashes`,
`wireframeshape --gpu`, `wireframeshape --textconv`, `wireframeshape --licences` and the
`list_commands` and `describe_command` tools.

## Tools

Every tool but `app_status`, `running`, `pending`, `job_status`, `list_commands`, `describe_command` and a job poll (`ask_penalty` with `job`) counts as one MCP call (`skill_reference` does), except that a `batch` counts one call per 20 steps (at least one, taken before it runs) (see [The WireFrame account](#the-wireframe-account)). The writing tools `execute`, `batch`, `set_parameter`, `save`, `undo` and `redo` also take an optional `document_id` and `expected_revision`: a call for another design than the active one, or for an older state of it, is refused unrun with the current revision, and one that went through says the revision it left (`_meta`). The check is made just before the call, so a change that lands between the two is not caught.

| Tool | Arguments | What it does |
|---|---|---|
| `version` | none | The WireFrameShape build answering the call: `{version, commit, mode}`. Connected sessions report the app's version and commit with `mode: "app"`; headless sessions report their own build with `mode: "headless"`. `commit` is `"unknown"` when unavailable, including builds without Git. This reads metadata without opening Help or returning diagnostics. Call it on its own, outside a batch. |
| `list_commands` | `filter?`, `prefix?`, `panel?`, `compact?`, `fields?`, `limit?`, `offset?` | The command catalog: id, label, tab/panel, shortcut, parameter docs, enabled now. `filter` matches id, label, tab and panel. `prefix` keeps the ids that start with it (`"sketch."`) and `panel` the commands of one whole toolbar panel or tab (`"Modify"`), both ignoring case. `compact: true` keeps only `id` and `label` of each entry, about an eighth of the size; `fields` keeps the keys it lists instead. `limit` and `offset` page the matches, and the reply becomes `{commands, total, offset, next_offset}` (`next_offset` is null on the last page). With none of these the reply is a directory of the command areas, `{commands, areas: [{prefix, commands}], note}` (about 1.9 KB), and a listing larger than the [reply cap](#compact-output) comes back as its first page with `next_offset` and a `note`. With `--verbose` the unfiltered reply is the whole catalog, about 390 KB, as in earlier releases. |
| `describe_command` | `id` | One command's parameter docs (`params`) and, for commands with a typed contract (every new command, and more of the older ones as they are converted), the JSON Schemas (2020-12) of its parameters (`input`) and of a successful result (`output`); `null` for the others. The same as `execute` `engine.describe {command}`. |
| `execute` | `command`, `params?`, `verbose?` (default false; true with `--verbose`), `expect?` | Run any command with JSON parameters (`list_commands` shows them). Failures leave the design unchanged. A feature command replies with the feature (`feature`, `name`), every body (`bodies`) and the bodies it created, changed and removed (`created_bodies`, `changed_bodies`, `removed_bodies`), and, when it made more than one body or split one (a `new` extrude of separate profiles, a cut that splits a body), `body_ids`: each created or changed body with the feature id that made it and, for a piece a cut or split left, `split_from`. `verbose: false` uses the same compact reply as `batch`. `expect` checks the design after the command, as it does for `batch` (see below). |
| `batch` | `commands: [{command, params}]` or `path` (a script file, see below), `rollback?` (default true), `verbose?` (default false; true with `--verbose`), `timings?`, `profile?`, `coalesce_parameters?` (default false), `expect?` | Run steps in order, stop at the first error and undo the completed steps. The reply names the failing step (`failed.index`, `failed.command`, `failed.error`), every result before it, `rolled_back` (true only when a rollback was asked for and the design is where the batch started: its completed steps were undone, or nothing ran; false when `rollback: false` or when the design could not go back), `undone`, `applied` (the indices of the steps whose changes are in the design) and `not_run` (the steps never sent). A step may name a tool instead of a command, with that tool's arguments as `params`: `set_parameter` (runs `parameters.change`; `value` or `expression`), `list_commands` (`engine.commands`, narrowed by its arguments as the tool narrows it), `describe_command` (`engine.describe`), `execute` (`{command, params}`), `measure` (`summary: true` summarised as the tool summarises it), `compare_picture` (`inspect.compare_picture`, numbers only: no overlay PNG), `inspect_design` (`document.inspect`: each sketch as its counts, not its full contents, and no joints), `undo`, `redo`, `export`, `save`, `open`, `new_design`, `crash_reports`, `query` (checked as the tool checks it: a step that is not a read fails the batch before anything runs), `wfs_check_clearance` and `wfs_check_interference` (their short replies) and `wfs_get_project_digest`. `screenshot`, `look`, `body_topology` (use `model.edges` and `model.faces`), `batch`, `check_parameters`, `pending`, `running` and `skill_reference` can't be steps, nor can `component.edit_in_place` and `component.finish_edit`, however a step names them, as they go to another design's tab (send them with the `execute` tool on their own): such a batch fails before anything is sent. So does a step the batch would certainly refuse at its turn (#5853): a step without a command, an unknown command id (the error names the closest ids) or, with `--param-check strict`, parameters that break a command's contract. A headless session checks this itself; an app checks it against its own commands when it gets the batch, and a bridged server at `--param-check strict` checks the contracts before it sends the batch. `verbose: false` keeps the reply small in large designs: feature steps leave out the full body list (`created_bodies`, `changed_bodies`, `removed_bodies` stay) and sketch steps the ids they repeat outside `created`. Bridged to an app that has `engine.batch`, the whole batch is one control request (one frame of the app). Older apps, and apps showing the agent cursor, get the steps one by one. `timings: true` adds `timings: [{index, command, ms}]` for every step run, the failing one included, and `total_ms`. `profile: true` also adds each step's `profile: {boolean_ms, tessellate_ms, other_ms}`, its time in kernel booleans, in tessellation and the rest. Steps are timed where they run: in the app when bridged. An app without `engine.batch` is timed step by step, without `profile`. `coalesce_parameters: true` sets each run of consecutive plain parameter edits (`parameters.change` or `set_parameter` with a name and a value, or `changes`) together, so the design rebuilds once per run instead of once per edit. Steps between runs see the design up to date. Each step keeps its own result (`coalesced`: the run's length), and the run is one undo step. The run skips the states between its edits, so an edit refused on its own can go through with the run's later ones. A refused run goes step by step, naming the refused step. |

**Plugin tools.** After the built-in tools, `tools/list` lists every installed, enabled plugin's
entries as tools named `<plugin>.<entry>`, read afresh at each listing: a command entry with its
declared inputs as arguments, and an importer as "Open .ext files with Plugin name" with `path`
and `options`. Each has a `plugin` field (`{id, name, version, entry, kind, effect}`), and the
plugin's own description reaches the agent between `<plugin-text>` markers, as plugin text. A
call runs without the plugin's dialogs, under its existing grants, as one undo step; arguments are
checked as strictly as a command's; a missing grant or a `read` entry's refused import is an error
naming it, also as `structuredContent.plugin_error`. For revision-aware edits, use
`execute` with the namespaced command's `expected_design` precondition
(design revisions). See Plugins as tools for
agents.

Ordinary tool calls do not query plugin tools. A bridge queries `plugin.tools` only when the
app advertises `plugin_tools: true` in `control.capabilities`; older apps keep their built-in
tools without a plugin query. Plugin listings and plugin calls read the entries afresh.

**The selection** goes with every tool reply (but `running` and `pending`, which only report on an earlier request, and a reply that says a request is still running): when the user has something selected, the reply ends with one more text block, `[Selected in WireFrameShape right now: N item(s). ...]`, in the format the chat's Attach selection sends (faces and edges with the names and indices the tools take, features and bodies by name, at most 64 items and the rest counted). Nothing is added when nothing is selected. The server reads it with the app's `document.selection`; an app from before it adds nothing.

**`expect`** on `batch` and `execute` turns the verify step into part of the build. An agent
computes the volume, body count or bounding box a stage should produce before building it;
instead of a `measure` call and a comparison by hand after every stage, it gives them to the
call: `"expect": {"volume_mm3": 59824.9, "tol": 0.002, "bodies": 1, "bbox": {"min": [0, 0, 0],
"max": [140, 90, 30]}}`. Every key is optional (at least one of `volume_mm3`, `bodies` and `bbox`);
`tol` is relative to the expected volume (default 0.002, so 0.2 %), and each bounding-box
coordinate must lie within 0.05 mm. Once the call has gone through, the server measures the
design the way `measure` does (the total volume of the closed bodies, the body count and the
box round every body) and the reply gains
`"expectation": {"ok": bool, "measured": {"volume_mm3", "bodies", "bbox"}, "expected": {...}, "mismatch": ["volume: measured 59680, expected 59824.9 (-0.24 %)", ...]}`.
On a mismatch the tool result is flagged `isError: true`, with the mismatch text as its first
content block and the reply as the second, so the model notices; the design is kept as built
(undoably, as ever), and the agent decides whether to undo, edit a feature (`timeline.edit`) or
carry on. A batch that fails is not measured, and an `expect` the tool cannot use (an unknown key,
a value of the wrong type, a negative `tol`, a `bbox` without three coordinates a side) is
refused before anything runs. `expect` is an argument of the tool, not a key of a step: a step
carrying one is treated as any step with a key the batch does not know. Volume and body count
say nothing about which kernel built the design, which is the point: the check holds whatever
builds it.
| `inspect_design` | `measure?` (default true), `sketches?` (default true), `joints?` (`true`: the default, every joint; `"summary"`: every joint but the rigid joints holding an imported assembly's contents, which `joint_summary` counts; `false`: no joints), `timeline?` (`true`: the default; `"summary"`: each feature as `id`, `name` and `type`, with `error`, `warning`, `suppressed` and `rolled_back` only when it has them; `false`: no timeline), `bodies?` (`true`: the default; `"names"`: only the body names, nothing measured; `false`: no bodies); with [compact output](#compact-output) `sketches?` (names or ids, `true`, or `false` / `"summary"`: the default) and `bodies?` also takes a list of names | On a design of hundreds of features and bodies, `timeline: "summary"` and `bodies: "names"` (or `false`) keep the reply small enough for an agent's tool output. Design properties (`metadata`: project, author… and other tools' keys; set them with `execute` `document.metadata.set`), parameters, timeline (type, suppressed, rolled back, error, warning, timing), bodies (volume, area, centre of mass, bbox, face/edge/vertex counts, visible; `removed_later: true` while a sketch is being edited on a rolled-back timeline and a later feature deletes the body, which is then not shown), sketches (curves, points, constraints, profiles, DOF, solve status, visible), joints when the design has any (as `joint.inspect` gives them: each origin's occurrence, component and path, the snap as saved, the feature, face, edge or sketch curve (`sketch: {id, name, curve}`) its persistent names refer to, `resolves` and the `error` when it is lost; kind, offset, angle, flip, values, limits, expressions, motion links; `execute` `joint.inspect {joint}` gives one joint; with `joints: "summary"` the rigid joints that hold an imported assembly's contents together, one per placement, are left out, and `joint_summary` (`joints`, `by_type`, `suppressed`, `rigid_groups: [{component, name, joints, members}]`, the 20 largest, and `more_rigid_groups: {groups, joints}` counting the rest) counts them instead, or, when it can't be had, is `{omitted, error}`: what was left out and why: `execute` `joint.list` with `exclude_rigid_groups`, `moving_only`, `kinds`, `occurrences` or `dof_free_only` narrows the full list the same way), selection, undo depth. Hide helper sketches, bodies or construction planes with `execute` `browser.visibility` (`{items, visible}` or `{folder, visible}`), and joint glyphs with `{joints: [id or name], visible}` or `{folder: "joints", visible}` (a hidden joint still constrains and drives; `joint.list` reports each joint's `visible`). |
| `measure` | `body?` or `items?`, `summary?` (default false), `within?`: {min, max}, `mode?`: intersects (default) or inside | Area (mm²), bbox, topology counts and `closed` per body. Volume (mm³), volume centre of mass, density and mass are reported only for closed, consistently oriented bodies (null or omitted for open surfaces). Volume/mass totals skip open bodies; `total.open_bodies_skipped` gives their count. Area and topology totals include all bodies. With `items` (one or two selections as `execute` takes them: `face`, `edge`, `vertex`, `sketch_curve`, `profile`), the picked geometry instead: faces and edges need only `type`, `body` and either `point` or `index` (from `model.faces` / `model.edges`). See below. `summary: true` keeps one short object per body (`name`, `volume_mm3`, `bbox: {min, max}`, `faces`, `closed`; a body that could not be measured keeps its `error`), `body_count` and `total.volume_mm3`, nothing else: what a stage check against computed numbers needs, at a fraction of the size. It applies to the bodies reply, not to `items`. With `within`, measure only bodies whose world-coordinate bounding boxes overlap or touch the specified box (mm); `mode: "inside"` requires complete containment. Totals cover only matching bodies. |
| `body_topology` | `body`, `faces?` (`all`, `cylinders`; default `all`), `offset?`, `limit?`, `fields?` | Edges (index, midpoint, length, ends) and faces (index, name, area, centroid, normal, `point`, and for a cylindrical face its `cylinder`: `origin`, `axis`, `radius`). An edge midpoint is the `[x,y,z]` that picks that edge for fillet and chamfer. A face's `point` lies on it and picks it (its centroid may not: that of a face with a hole is in the hole); a face's `name` picks it for the commands that take faces (`face.delete`, `solid.shell`, `solid.draft`, `solid.offset_face`, `solid.split_face`, `solid.replace_face`, and `face` of `sheet.convert`). `faces: "cylinders"` replies `cylinders` instead of `edges` and `faces`: one entry per cylinder, `{radius, origin, axis, extent, names}`, the halves the kernel splits a cylinder into merged (same radius, same axis line; `origin` and `axis` as the first half's `cylinder` gives them), `extent` the `[min, max]` distance along `axis` from `origin` that the body's points on the cylinder span (the faces' `point`s and the ends of the edges lying on it; left out when none were found), and `names` the merged faces' names, any of which picks the face. Enough to check where every hole and boss is, in a few lines instead of the whole topology. The reply counts both lists first (`edge_count`, `face_count`) and pages them: `offset` and `limit` keep entries `[offset, offset + limit)` of each list, `fields` keeps only the keys it names of each entry (`index` always stays: `["mid"]` for edge picks, `["name", "point"]` for faces), and `next_offset` is where the next page starts (null on the last). A body whose lists would not fit the [reply cap](#compact-output) comes back as the largest first page that fits, with a `note`. With `--verbose` and none of these arguments the reply is `{body, edges, faces}`, whole, as in earlier releases. |
| `set_parameter` | `name`, `value` or `expression` (number or expression), `unit?`, `comment?` | Create or change a user parameter and recompute. `expression` is another name for `value` (the one `parameters.change` uses): give one of them, or both only when they agree; neither, or two that differ, is an error. Reports `recomputed` (features rebuilt), `restored` (features whose earlier result for the same inputs was reused, e.g. a value set back) and features that now fail. An expression `new_name = expression` renames the parameter as it sets it; in any other tool's expression parameter it adds the user parameter `new_name` and the input uses it (`defined`, `definitions` in the reply). |
| `check_parameters` | `set: {name: value}` (a number or an expression each, as `set_parameter`'s `value`), `report?` (`measure`, `cylinders`, `errors`; default all three), `bodies?` (a list of body names: only those are measured and their cylinders listed; default all), `summary?` (`measure` as the `measure` tool's `summary: true`; default false) | Try parameter values without keeping them: one `edit.checkpoint`, every value set in one `parameters.change {changes}` (one rebuild; an app without `changes` gets one change per name), the reports read, then `edit.restore_checkpoint`, so the design, its parameters and its undo history are exactly as before. The reply has `values` (each parameter's value with the tried expressions in), `recomputed`, `measure` (volume, bbox, bodies and faces per body, as the `measure` tool reports them), `errors` and `warnings` (the features that fail or warn: `{feature, name, error}`) with `parameter_errors` (the parameters that don't evaluate), `cylinders` (every cylindrical face of every body as `{body, radius, origin, axis, faces, name, area}`; the halves a kernel splits one cylinder into are one entry, `origin` is the axis point closest to the world origin and `axis` points so that its first non-zero component is positive) and `restored: true`. On a large design, `bodies` with the bodies a change touches and `summary: true` keep the reply small. A name the design has no parameter of, a value that is not a number or a string, an expression that does not evaluate, an unknown report item or a `bodies` that is not a list of names is an error, and nothing changes; a body name the design does not have after the change is an error after the design is put back. If the checkpoint cannot be restored the call is an error with `restored: false`, `restore_error` and a note that the tried values are still in the design: set them back before saving. Replaces the loop `set_parameter`, `measure`, `body_topology`, `set_parameter` back, which cost every agent session three to five calls and up to 16 s of rebuilds. Not a `batch` step. |
| `compare_picture` | `reference`, `view?`, `camera?`, `bodies?`, `crop_px?`, `crop_fraction?`, `part_fills_crop?`, `fit?` (width, height, both; default width), `rows?` | Compare the model's outline with the part in a reference picture (a PNG or JPEG inside the server's folders, read through the same path rules as `screenshot`). A JPEG's EXIF orientation is applied, so a phone photo is measured as every viewer shows it (#19138). The compare is outline only: holes are not compared — both the picture's and the model's holes are filled. The model's outline is `inspect.silhouette` seen from `view` (default front) or `camera`; the picture's part is found by growing the background in from the border through small colour steps, filling holes and keeping the largest piece, so a backdrop's shading stays background and labels on a board drop out; a part touching the border, a white part on a light grey backdrop, and a part on a transparent background all separate. `crop_px` (`[x, y, w, h]` in pixels) or `crop_fraction` (the same as fractions 0..1) takes one view off a board; with `part_fills_crop: true` the crop box is the part itself and no background search runs, for a crop that tightly frames the part; `fit` names the dimension the one uniform scale comes from, never stretched per axis (`both` scales by width and reports `aspect_mismatch`). Returns an image content block (the overlay PNG: model red, picture blue) and text: `overlap` (0..1) and the model's top, bottom, left and right edges against the picture's in mm at nine stations, positive where the model reaches past the picture, null where a station misses one of the two. As a `batch` step it runs `inspect.compare_picture` without the overlay. |
| `export` | `path`, `format?` (step, stp, iges, igs, 3mf, 3mf-tagged, stl, stla, obj, glb, usd, usda, usdc, usdz, 3dm, urdf, mjcf), `bodies?`, `writer?` (STEP and IGES: wireframeshape, the default, or cadmpeg), `mesh_prefix?`, `place_meshes?`, `effort?`, `velocity?`, `hierarchy?`, `mimic?`, `physics?` (OpenUSD, default false), `render_setup?` (OpenUSD, default none), `images?` (URDF and OpenUSD, default false), `purpose?` (OpenUSD: interchange, the default, or distribution), `exact_brep?` (OpenUSD, default from `purpose`) | STEP, IGES, 3MF or mesh export; GLB writes binary glTF in metres with Y up, with each body's colours, metallic, roughness and opacity (alpha blended when not opaque) and the Glass a render setup gives it (glTF transmission, IOR and volume), and each occurrence a named node holding its part's bodies (`hierarchy: false`: every body flat in world coordinates, as 0.40 did); URDF writes the whole assembly with its meshes next to it, or where `mesh_prefix` points with `place_meshes` (`docs/urdf.md`), and MJCF (`format: mjcf`) the same assembly as a MuJoCo model (`docs/mjcf.md`); OpenUSD writes each body's exact shape beside its mesh, the assembly as prims; Rhino (`3dm`, Rhino 8) writes each body where the design shows it, as its exact shape when every face is planar and every edge straight, else as its mesh, with warnings for what the file leaves out. OpenUSD's `physics: true` also writes the joints, grounded parts and each component's mass as physics, for a simulator. `render_setup` names the saved render setup whose image textures a `.usdz` package holds. `images: true` also writes the pictures shown on the model (OpenUSD: in a `.usdz` package only). OpenUSD's `purpose: distribution` writes meshes only, with the pictures shown on the model (`images` then defaults to true and `exact_brep` to false); a given `images` or `exact_brep` overrides the purpose. `writer: cadmpeg` writes STEP and IGES through cadmpeg instead of WireFrameShape's own writers. |
| `look` | as `screenshot`, without `path` | The same picture as `screenshot`, keeping no file, and read-only: the view (`view`, `camera`) is the one thing it changes, never the design or a file. Use it to look; use `screenshot` to keep a picture. Not a `batch` step. |
| `screenshot` | `view?` (iso, top, front, back, bottom, left, right, home, fit, or a named view saved with `view.save`), `camera?` (`{target, yaw, pitch, distance, fov?}`, as `view.apply`), `path?`, `width?`, `height?`, `source?` (window, model), `grid?`, `axes?` | A PNG image content block; with `path`, also kept there, which is why it is annotated as writing files (`look` is the read-only one). Headless: a render with the viewport's pipelines on a headless GPU device (see `wireframeshape --gpu`; with no adapter, the CPU rasterizer, without analysis colours), fitted to the model, or from the named view or camera; the reply's `renderer` says which (`gpu`, `gpu-software`, `cpu`, with a `warning` for `cpu`). Bridged: the app window (default) or a model render with the app's camera; a named view or camera moves the app's viewport there first (`execute` `view.apply` does the same without a screenshot). `grid: false` and `axes: false` leave the ground grid (it lies on Z 0 and cuts through a part that straddles it) and the origin's axes out of a model render; axes hidden with `browser.visibility` stay out whatever `axes` says. Bridged, a screenshot that gives `grid` or `axes` is a model render, which follows the app's Grid and Origin switches for what it does not give; `source: "window"` with either is an error. A window that is minimised or on another macOS Space presents no frame: with no `source` the reply is a model render and says so (`fallback`); `source: "window"` is an error saying why, at once. Agents that don't need the app's chrome can ask for `source: "model"`. |
| `undo`, `redo` | — | Undo / redo one change. |
| `pending` | — | Bridged: the result of a request that was still running when its call returned (an error starting `still running:`), waiting up to 60 s for it; `done: false` while it runs (call again), `pending: null` when nothing runs. See [Long-running requests](#long-running-requests). |
| `crash_reports` | `id?`, `limit?` | The crash reports on this computer, newest first; with `id`, the whole report (backtrace, command, recent commands, `design_path`/`replay_path`). See crash-reports.md. |
| `skill_reference` | `skill`, `file?` (default `reference.md`, or `SKILL.md` for a skill that has none) | Read a bundled skill document, whole (the reply cap never cuts one). Skills: `wireframeshape-modeling`, `wireframeshape-mechanisms`, `wireframeshape-editing`, `wireframeshape-checking`, `wireframeshape-sheetmetal`, `wireframeshape-reporting` (`SKILL.md` and `reference/report-template.md`), and the WFS Agent's `wfs-agent`, `wfs-enclosure` and `wfs-contracts`, which have only `SKILL.md`, and `wfs-concept` and `wfs-mechanical-design`, which also have `reference.md`. |
| `read_guide` | `topic?` | The engineer's guides (the `wfs-engineer` skill): with no topic, the index of topics with a "Use when" line each (`topics`); with a topic, that guide's whole text (`guide`). Read-only; the description of the tool carries the index. Topics: `engineer` (the five laws and which guide to read when), `design_brief`, `machine_elements`, `motion_and_actuators`, `electronics_in_product`, `fits_and_assembly`, `environment`, `find_the_cause`, `proof_of_done`, `orders_and_data`. The server's instructions say to read `engineer` before a product or a job of several parts, and each stage's guide before that stage. |
| `project_brief` | `max_chars?` (1,000 to 40,000, default 10,000), `handovers?` (1 to 5, default 1) | Everything a new chat needs, as `{text}` (`project.brief`, ADR 0033): the design now, what changed since the last handover (compared by the design's fingerprint and hash, never the revision), the last handover, the pinned facts, the open items, the facts by kind, the product's facts and the related designs. A section that did not fit ends in a line that says how to ask for the rest, for example `memory_recall {"kind":"decision"}`. Call it first in a new chat. Read-only; counts as a call. A size given in `max_chars` is never cut by the reply cap. |
| `memory_recall` | `text?`, `kind?` (`requirement`, `constraint`, `decision`, `rejected`, `correction`, `open_item`, `preference`, `note`), `subject?`, `status?` (`active`, `superseded`, `done`, `forgotten`), `pinned?`, `scope?` (`design`, `product`, `user`), `design?` (a related design by the name the brief lists, never a path), `page?`, `per_page?` (1 to 50, default 20) | Search the project's facts, newest first (`memory.list`): `memory`, `file`, `facts: [{id, kind, subject, text, why?, scope, links?, pinned, by, at, status, superseded_by?}]`, `total`, `page`, `per_page`, `more`, `skipped` (lines of the file that could not be read), `skipped_total`. Read-only. |
| `memory_write` | `action?` (`add` by default, `supersede` or `close`), `kind`, `subject`, `text`, `why?`, `links?`, `pinned?`, `scope?`, `id` (for `supersede` and `close`), `design?` (only the open design's own name) | Record a fact (`memory.add`), replace an active one (`memory.supersede`: the old fact stays in the history) or close an answered open item (`memory.close`). Reply: `fact`, `superseded?`, `scope`, `file`, `active`. It changes the project's memory, which is a file beside the design, and not the design: no revision moves, nothing is undone with it, and it needs only the reading permission. The engine's refusal (for example to use `supersede` with the fact's id, or a fact written by the person) is the tool's error text. Forgetting a fact is the person's own, in the app. |
| `handover_write` | `text` (at most 2,000 characters) | Leave a note for the next chat (`handover.add`): what was asked, what is done, where it stands, what comes next and what is unsure. The app adds where the design stands (its hash, a fingerprint of the timeline, the last checks and the features that fail). Reply: `handover`, `at`, `by`, `revision`, `hash`, `features`, `checks?`, `failing?`, `file`. Changes the project's memory, not the design. |
| `query` | `command`, `params?` | Run one read-only command and return its result, as `execute` would: the commands the engine counts as reads (`inspect.*` and `model.*` queries, `*.inspect`, `*.list`, `document.revision` and the like), less those that change what the view shows (a view analysis such as `inspect.zebra`, `inspect.section`, `inspect.colored_components`, `inspect.analysis {off}`), `inspect.compare {color}` (an undo step) and exports. Anything else is refused before it is sent, with the reason and a pointer to `execute`. Annotated read-only, so a client can run it without asking. |
| `wfs_check_clearance` | `bodies?`, `against?`, `clearance?` (mm, default 0), `min_volume?`, `nearest?`, `skip_within?`, `tolerance?` | `inspect.clearance` in short: `ok` (true only when nothing overlaps, nothing is closer than `clearance` and every pair was checked), `overlaps: [{a, b, volume_mm3, center}]`, `near: [{a, b, distance_mm, from, to}]` nearest first, `unchecked: [{a, b, reason}]` (mesh bodies and pairs that could not be worked out: never clear), `affected` (the bodies in any of them, sorted), `bodies_checked`, `pairs: {checked, pruned, reused}`, `truncated`, and with `nearest` each body's nearest others. Lengths to 0.0001 mm, volumes to 0.001 mm³, measured on the exact faces and edges. Read-only. |
| `wfs_check_interference` | `bodies?`, `exclude_pairs?`, `budget_s?` | `inspect.interference` in short: `ok`, `count`, `interferences: [{a, b, volume_mm3, center, a_path?, b_path?}]` (the occurrences each body is placed through), `unchecked`, `affected`, `bodies_checked`, `pairs: {candidate, cleared, intersected, excluded, not_checked}`, `truncated`, `budget_exceeded`. Read-only. |
| `analyze` | `bodies?` (at most 200), `checks?` (a subset of `mass`, `bounds`, `health`, `timeline`, `sketches`, `walls`, `holes`, `materials`, `fit`), `wall_threshold_mm?` (above 0, at most 1000), `clearance_mm?` (0 to 1000), `budget_s?` (1 to 600, default 60) | One report of the design pinned to a revision (`inspect.analyze`, ADR 0025 §7): `based_on` (`document_id`, `revision`, `hash` as `inspect.digest` gives it), each body's `mesh`, `closed`, exact `volume_mm3`, `area_mm2`, `bbox`, `center_of_mass`, `material`, `density_kg_m3` and `mass_g` (only for a body the design has assigned a material: none is guessed), `faces`, `edges` and `thinnest_wall` (from `inspect.wall_thickness`, on the exact faces), `thinner_walls` and `undecided_wall_pairs` (pairs of faces the wall check could not decide: the walls are then partial), `totals` (a figure is absent when its check did not run; a sum over fewer bodies than are listed says `partial` and names the others in `missing`), the `timeline` (failed features with their `class`, warnings, suppressed), the `sketches` (under-defined and failing), the `holes` (each hole feature's definition: diameter, depth or through, thread, count, the `bodies` it is in, every placement of a placed part, and the patterns and mirrors that copy it; the holes of an imported body are not listed and the report says why), the `threads` (each thread feature and the bodies it sits on) and `holes_not_built` (hole and thread features that failed, were skipped or are rolled back, or that no body can be said to have, with the `state`; they make the holes check partial; a suppressed one is listed and does not); only the bodies in `bodies` are listed, `fit` (interference by exact intersection, with `truncated` and `skipped_pairs` when more pairs had overlapping boxes than one call intersects, which makes the check partial; with `clearance_mm`, pairs closer by exact distance, a pair measured on the display mesh listed as unchecked), `checks` (each `measured`, `partial` or `not_run` with `reason`, `method`, the `bodies` a partial check could not decide, each as `{body, why}` (or `{feature, why}` for a hole or thread feature that built nothing, whose bodies are not known), and `ms`; a `method` names the steps a mesh decides, which only ever rule a pair out), `unmeasured` and `warnings`. A check that does not fit `budget_s` is `not_run` with the reason `budget`. Every number is an exact read's own and none is estimated. Read-only. |
| `design_review` | `process` (`fdm`, `sla`, `sls`, `injection_molding`, `cnc_milling` or `sheet_metal`), `bodies?`, `machine?` (`nozzle_mm`, `layer_mm`, `bed_mm`, `tool_min_radius_mm`, `min_drill_mm`), `rules?` (limit overrides by rule id, each with its `source`), `pull?` | A manufacturing (DFM) review of the design for one process (`inspect.design_review`, ADR 0025 §8): the exact reads of `analyze` judged against the process's rule pack. `review` (`r-<n>`), `based_on` (`document_id`, `revision`, `hash`), `rule_pack`, `result` (`pass`, `pass_with_warnings`, `fail` or `not_run`), `complete`, `limits_from` (`default`, `person` or `agent`), `covers` (`all_bodies` or `some_bodies`), `findings` (`rule`, `kind`, measured value, limit, `limit_source`, `affected`: bodies, features with ids, faces, pairs, where, rolled-back count; `method`, `exact`), `not_run` (each check no exact query answers yet, with why, and `needs` when an input would let it run), `assumptions`, `proposals` (commands that run, or `null` when only a person can choose). A review with anything `not_run` is not `complete` and is never `pass`. Read-only; the session keeps the verdict, and `wfs_sync_to_wfe` takes the manufacturing verdict from a review that stands for the product (same design, the process it names, every body, limits that are the pack's or the person's; one is made on a copy when none exists). |
| `explain_failure` | `feature?` (id or name; default the first failed feature), `all?`, `max?` (1 to 50, default 10), `attempt?` (`last`, or the attempt id a failure block names: a command of this session that failed as a feature, explained as it stood before the design was put back, with `rolled_back: true`, its `command` and `params` and the revision and hash it was `attempted_on`; the proposals re-run the command with a smaller size; asked alone) | Why a feature failed (`inspect.explain_failure`, ADR 0025 §5): for each failure the `class` from one table (`reference_lost`, `projection_lost`, `expression`, `upstream_failed`, `profile_open`, `blend_too_large`, `blend_corner`, `blend_other`, `offset_self_intersects`, `offset_other`, `boolean_failed`, `tolerance`, `unsupported`, `invalid_input`, `internal`, `unknown`), taken from the feature's failure kind and the kernel's own error kind, never from the message; the error and the kernel call's code; `references` (sketches, features and bodies it is built on, and whether the design still has them), `inputs` (the expressions it holds, each with the `value` and `unit` it comes to), `facts` (a sentence is a fact with `exact: false`; for an open profile its loose ends; for a blend too large the largest size that builds, from the kernel's own refusal when it named one), `upstream` (the features it follows from, nearest first), `dependents` (features that failed because of it, each with its `state`), `proposals` (rules, never run) and `not_known` in words. Read-only. A feature that fails in `execute` or `batch` also carries `structuredContent.failure` (in a batch, the failing step's, copied as `failed.failure`): `{feature: {id, name}, error_code?, class, next: "explain_failure"}`, built where the feature failed from its own record, so it is there on the bridged path too and is never read from the error's words; a lost reference, an open profile, an expression or an upstream failure has one with no `error_code`. See control-protocol.md. |
| `sketch_status` | `sketch?` (id or name; default every sketch), `detail?` (`summary` or `full`; default summary for all, full for one), `max_items?` (1 to 500, default 50) | What each sketch is missing (`inspect.sketch_status`, ADR 0025 §6.1), read from what the design already solved: `totals`, and for each sketch its `status` (`fully_constrained`, `under_defined`, `failing`, `failed`, `not_evaluated` when rolled back, or `skipped` when suppressed or cancelled: neither is counted as failing), `dof` and `planar_dof`, `free_points` and `free_curves` (count; with `full` the first, points with their `at`), `failing` and `redundant` constraints (id and kind), `folded`, `oversized`, `loose_ends` (open and untied), `profiles` (count and areas), `lost_projections`, `used_by` (the features that name it, in the summary too) and `proposals` (a command with a parameter template: `sketch.constraint.fix`, `sketch.dimension`, `sketch.delete` for a constraint, `parameters.change` on a dimension's own parameter, `sketch.loose_ends.tie`; never run). A proposal that needs the sketch open carries `needs: {command: "sketch.edit", params: {sketch}}`. `based_on` has the design's `hash`, as `inspect.digest` gives it. Solves nothing. Read-only. |
| `wfs_get_project_digest` | `task?: {id?, goal?, permission?, expected_output?}`, `max_bodies?` (0 to 200, default 20) | The project digest, context tiers T0 and T1 of ADR 0005 (`inspect.digest`): `schema`, `revision` (as `document.revision`: it moves when the design changes), `hash` (sha256 of the design as it would be saved: the same design has the same hash in every run), `t0` (app, version, the task as given) and `t1`: the document (name, file, unsaved changes, active sketch), units (`mm`, `deg`), frame (world, right-handed, +Z up), `bounds_mm`, `volume_mm3`, counts (bodies, open and mesh bodies, components, occurrences, features, suppressed, failed and rolled-back features, sketches and those left under-defined, user parameters, joints), the largest bodies, the linked WireFrameEDA board (revision, hash, `current` or `stale`, its size, components, connectors, holes and keepouts) and `warnings`. Deterministic: asked twice about the same design, the same bytes. About 0.9 KB for a one-part design such as the sample plate: send it when a task starts, and compare `revision` before trusting older context. Read-only. |
| `ask_penalty` | `task` (the job, in words), or `job` (a job number an earlier call answered); `wait_s?` (0 to 240, default 50); `orchestrate?` (`true` runs the job in stages when the person has switched them on in Preferences, and a call cannot switch them on; `false` is one direct turn; left out is the app's own rule) | Hand Penalty, WireFrameShape's own agent and your co-pilot, one bounded job (`ai.ask_penalty`, see [Penalty, your co-pilot](#penalty-your-co-pilot)). Waits up to `wait_s` for the report: `job`, `status` (`running`, `done`, `stopped`, `failed`, `refused`), `answer`, `steps` (Penalty's tool calls and how each ended), `design_changed`, `charged_micro_usd`, `credits_remaining`, `error`, `next` (what the person does for a refusal: `add_key`, `sign_in`, `top_up` (only when the account's AI credit pays)…) and a `note`. A job run in stages (see [agent-chat.md](agent-chat.md#how-penalty-works-on-a-larger-job)) adds `turns` (each turn's `stage`, wire `role`, time, tokens and `refused_calls`), `way` (`direct`, `job` or `ask`), `kind`, `outcome` (`passed`, `passed_with_notes`, `unchecked`, `failed` or `direct`), `repairs`, `refused_calls`, `rolled_back` (`true` when the job left the design broken and the window put it back, with the sentence in `note`) and the engine's `check` of the plan's numbers (control-protocol.md); `tokens` is whatever the runner reported, with `tokens_estimated` when a turn's number is the app's estimate. Needs the app, signed in to a WireFrame account, and Penalty's own provider key in Preferences → Penalty (no plan needed; with no key the call is refused and says where to add it); headless it is refused. Never a `batch` step. |
| `running` | - | What the app is running or has queued, for every client (`control.running`, see control-protocol.md): each request's connection and id, method, command id or a batch's step count, `running_s` and `queued`, never its parameters. Answers at once while the app is busy, also while another call from this client, such as a long `batch`, is still waiting for its reply: bridged, it is then asked on a connection of its own (its `self` marks no request) and its reply comes before that call's. Ask it when a call timed out before sending a change again. Headless: always `{"running": []}`. |
| `new_design` | `name?`, `new_tab?` | Start an empty design. With `new_tab: true` in the desktop app it opens in a tab of its own and becomes the active design, and the design that was open stays open; the reply names it (`document_id`). Every later call acts on the active design. `execute` `document.list` lists the open designs and which is active, and `execute` `document.activate {document_id}` shows one (design tabs). |
| `cancel` | — | Bridged: cancel this server's request that was still running in the app when its call returned (`control.cancel`, see [Cancelling a request](#cancelling-a-request)). Headless: an error, as nothing is ever left running. Not a `batch` step. |
| `open` | `path`, `new_tab?`, `up?`, `names?`, `geometry?`, and for a KiCad board `thickness?`, `components?`, `copper?`, `silkscreen?`, `color?`, `representation?` | Open a `.sc` design (or a `.wireframeshape` one from an earlier release), a STEP file (`.step`/`.stp`) as a new design holding its bodies (an Import base feature), a 3MF/STL file as mesh bodies, or a KiCad board (`.kicad_pcb`, or the project's `.kicad_pro`) with its copper, silkscreen and component models; the KiCad options are `doc.open`'s own, the same as `execute` with `doc.open` takes, and the reply's `warnings` name each component model that could not be read, and why. With `new_tab: true` in the desktop app the file opens in a tab of its own and the design that was open stays open. Unlike `new_design`, its reply does not name the design: `execute` `document.revision` gives the id of the design that is active, `document.list` shows which design is active (a person busy in a dialog or tool at the window gets the new tab behind the active one), and `execute` `document.activate {document_id}` shows it before you edit. |
| `save` | `path?`, `format?` (container, json), `overwrite?` (default false) | Save the design (to its current file without `path`). A save over a design file that another program or computer changed since it was opened or saved is refused; `overwrite: true` replaces it. |
| `wfs_wfe_link_status` | `folder?`, `board?` | Which WireFrameEDA board revision the design is linked to, and whether WireFrameEDA has published a newer one (`state: stale`, with its `impact`). Unlinked, `folder` lists the boards there. `board: true` adds the board's digest. `wfe.link.status`. See [WireFrameEDA link](#wireframeeda-link). |
| `wfs_import_wfe_snapshot` | `path?`, `folder?`, `board_id?`, `accept_change?`, `dry_run?` | Link the design to a board snapshot, checked whole and refused whole on any problem. Another revision of the linked board waits for `accept_change: true`, which the user approves after seeing its impact. `wfe.snapshot.import`. |
| `wfs_plan_enclosure` | `wall?`, `clearance?`, `standoff?`, `standoff_diameter?`, `pilot_diameter?`, `pilot_depth?`, `top_clearance?`, `opening_margin?`, `lid?` | Plan an enclosure around the linked board, in its frame: the board, an open box, a standoff and screw pilot per mounting hole, an opening per connector and a lid. Changes nothing: run the reply's `commands` as one `batch`; `derived` gives the size, the enclosure's bodies and the `cutouts` and `mounts` pairs for `wfs_sync_to_wfe`. `wfe.enclosure.plan`. |
| `wfs_generate_models` | `folder?`, `path?`, `keys?`, `approved?`, `dry_run?` | Draw the 3D models WireFrameEDA's BOM lacks, each on its own from its package's numbers, as STEP files in the folder's `models/`, with a model result and a `component.models.created` event. The design is not touched. A line drawn earlier for the same BOM is kept unless named in `keys`. `dry_run: true` first; writing needs `approved: true`. `wfe.models.generate`. |
| `wfs_find_component_model` | `query?`, `part_number?`, `package?`, `kind?`, `manufacturer?`, `origins?`, `limit?` (default 5) | Read-only. Ranked candidates from the local component library, best first and in the same order every time: `id`, `origin`, `part_number`, `package`, `kind`, `score`, the `sources` of its dimensions, the weakest `confidence`, `verified` and the model's `type` and `license`. `library.component.search`. See [Component library](#component-library). |
| `wfs_sync_to_wfe` | `enclosure_bodies`, `cutouts?`, `mounts?`, `exports?`, `manufacturing_process?`, `manufacturing?`, `clearance?`, `board_to_enclosure?`, `folder?`, `approved?`, `dry_run?` | Publish a mechanical revision to WireFrameEDA: the rebuild and clearance are checked on the engine, then the result, its report, the exports and the events are written. Use `dry_run: true` first. The final sync needs `approved: true`. Refused while the link is stale. `wfe.result.publish`. Name `manufacturing_process` and the manufacturing verdict is the engine's own review of this design for that process (over every body, with the pack's or the person's limits, never an agent's; made on a copy when none exists), `not_run` when no process is named; a `manufacturing` of `pass` or `pass_with_warnings` is refused unless that review says at least that. The reply and the clearance report carry `manufacturing_review` (`review`, `process`, `result`, `complete`, `limits_from`). |
| `app_status` | — | **Free.** Whether the app runs, its control channel is on, someone is signed in and agents may work (`agents_allowed`, `refusal`), `calls_left` when the account said, the open `designs` (`index`, `name`, `dirty`, `active`, `document_id`, `revision`, `path`) and `active_document_id`. Never starts the app. `app.status` on the control channel. |
| `design_list` | — | The open designs, as `app_status` lists them. A tool acts on the active design; `revision` moves whenever a design changes, whoever changes it. |
| `design_switch` | `document_id` or `index` | Make another open design active (the person sees the tab change). |
| `design_changes` | `since: {document_id, revision}`, `wait_s?` (0 to 60, default 0) | `{changed, reason (revision_changed, not_active, design_closed), revision, counts, counts_delta, bodies, unsaved_changes}`: what changed since a revision, waiting up to `wait_s` for a change. It follows `document.revision`, the machinery behind the control channel's `design.changed` events. |
| `checkpoint` | `name?` | `edit.checkpoint` with a name (kept by this server): `{checkpoint, name, document_id, revision}`. Restore with `execute edit.restore_checkpoint`. The app keeps the last 16. |
| `history_list` | `limit?` (default 50) | The active design's checkpoints (with names), `undo_depth` and the last `limit` timeline features. |
| `job_status` | `job` | A long `execute`, `batch` or `export` that outlasts its wait answers `structuredContent.job` (`job-N`); this waits for it as `pending` does and says `running`, `done` (with `result`) or `finished`. |
| `drawing_list` | — | `drawing.list`: id, name, sheets, whether open. |
| `drawing_render` | `drawing?`, `sheet?`, `dpi?` (25 to 300, default 100) | A drawing's sheet as a PNG image block through `drawing.export`. The drawing is opened for it and the one open before is put back. |
| `look_views` | `views` (1 to 8: standard views, saved view names or `{camera}`), `width?`, `height?`, `source?`, `grid?`, `axes?` | `look` for each view: one image block per view, each followed by its text line. |
| `motion_study` | `study?` (id or name; the only one by default), `duration?` (seconds, default 1, up to 3600), `steps?` (2 to 500, default 20), `pictures?` (2 to 8) | Play a motion study (`motion.plot`): `{study, duration_s, time, step, joints: [{joint, name, index, unit, values}], stopped_at, stopped_by_loop, stopped_by_contact, energy}`. `energy` is the rigid-body simulation from rest under gravity (`motion.simulate`, not the study's keyed motion): `kinetic_j`, `potential_j` and `total_j` over its `time`, their extremes, `total_change_j` and `max_constraint_error`, or `{available: false, reason}` when the assembly cannot be simulated. With `pictures: n`, n image blocks follow the text: the assembly posed at n evenly spaced steps (`motion.export_animation` to a folder of frames, read back and removed). Reads only: the design does not move. |
| `plugin_list` | — | `plugin.list`: the installed plugins' manifests, entries, the effect each declares and its input schema. No plugin code runs. Enabled entries are also tools, `<plugin>.<entry>`. |
| `configuration_list` | — | `config.table`: the columns, the rows with their ids, the active row and whether the design still matches it. |
| `configuration_apply` | `name` (a row's name or id), `document_id?`, `expected_revision?` | `config.activate`: set the design's parameter values and suppressions to that row, one undo step. An unknown name is refused, naming the rows. |
| `insert_component` | `path`, `position?` (`[x, y, z]` mm), `ground?` (default false), `document_id?`, `expected_revision?` | Insert a file as a component of the open assembly: a design (`.sc`, `component.insert_design`, linked), a STEP, IGES, FreeCAD or Rhino file (`file.insert_step`) or a mesh (`file.insert_mesh`); then `occurrence.move` to `position` and `occurrence.ground`. `{kind, component, occurrence, name, position, grounded, warnings}`. The file must be in a folder the server lets the agent reach ([Which files the agent can reach](#which-files-the-agent-can-reach), `--allow-path`): the engine refuses any other. |
| `link_events` | `folder?`, `since?` (an event id), `limit?`, `producer?` | `wfe.events`: the exchange folder's sync events, oldest first, including `bom.published`. |
| `link_wait` | `folder?`, `wait_s?` (0 to 60, default 30) | Block until a new snapshot, BOM, event or lock appears in the exchange folder, then `{changed, new_events, new_snapshots, new_boms, locks, status}` with the link's `wfe.link.status`. |
| `link_lock` | `owner`, `ttl_s` (1 to 600), `folder?`, `purpose?`, `board_id?` | Take WireFrameShape's advisory lock `locks/wfs.json` (contract 1.3), at most 10 minutes, renewable by its owner. Refused while WireFrameEDA's unexpired lock stands. |
| `link_unlock` | `owner`, `folder?` | Release it. |

`measure` with `items` reports each item under `items` (`length_mm`, `area_mm2` or `position`).
A circle, arc, hole or other cylindrical face also gives `diameter`, `radius`, `center` and
`axis`, with `circumference` when it goes all the way round, or `arc_length` and `angle_deg`
for an arc; `round` says which (`circle`, `arc`, `cylinder`). A slot (a sketch profile of two
half circles and two lines, or one half-cylinder end of a slot in a solid) gives `slot`:
`width`, `center_distance` and `overall_length`. With one item these fields are repeated at
the top level. With two items:

- `min` (also `distance_mm`, with `from`, `to` and `delta`): the closest distance;
- `max` (with `max_from`, `max_to`): the farthest distance;
- `center_distance` (with `center_from`, `center_to`): when an item is round, from its centre
  or axis: axis to axis for parallel axes, the closest distance between the axes otherwise,
  and axis to plane, line or point;
- `measure`: the distance the Measure panel shows first (`center` where there is one, else `min`);
- `angle_deg` between two planar faces or straight edges.

Earlier fields are unchanged, so older scripts keep working.

To select geometry in the view, use `execute` `select.set` with
`{"items":[{"type":"face","body":"Body1","point":[5,5,10]}]}` (or `"type":"edge"`).
The point is in world millimetres and uses the same proximity tolerance as Measure. An
`index` can replace the point; the command then supplies a point on that face or edge,
including curved faces and placed components. Existing selections with both fields keep
their index and point. Missing geometry or an invalid partial pick leaves the entire
selection unchanged, including with `"add":true`. `inspect_design` reports the completed
selections with both fields.

To change a feature after it is made, read its definition with `execute` `timeline.inspect`
(`{feature}`: id or name) and change fields with `timeline.edit` (`{feature, set}`; e.g.
`{"extent": {"distance": "30"}}`). The fields per feature type are listed in the book's
*Solid features* chapter.

To observe changes without reading the whole design again, `execute`
`document.revision` answers `{document_id, revision}`. Its numeric observation revision
also follows visibility and uncaptured positions. The document identity belongs to the
open document's session; opening or importing a design creates a fresh identity,
including when reopening the same file. Revision-aware plugin edits use the session's
design-state token, whose revision is an opaque string. Saving preserves that token;
each committed edit, undo and redo creates a fresh one. Neither token field is saved
in authored document content or undo snapshots; see
design revisions.
See control-protocol.md.

To compare design proposals with several parameter edits each, call `execute` with
`inspect.parameter_variants`. It rebuilds a separate copy for each candidate. A direct call
connected to the desktop window can run on a worker, like a long measurement. Use the
baseline and each result's `metrics` to compare
volume, mass and body count; check `ok` and `diagnostics` before applying any candidate.

```json
{"command": "inspect.parameter_variants", "params": {"variants": [
  {"name": "Lighter", "set": {"width": "45 mm", "thickness": "4 mm"}},
  {"name": "Wider", "set": {"width": "75 mm", "thickness": "6 mm"}}
]}}
```

Apply the selected values separately with `parameters.change {changes}` if you intend to
edit the design. Use `describe_command` for the input and output schemas.

Resources: `wireframeshape://design` (inspect JSON with measurements), `wireframeshape://commands`
(the catalog) and `wireframeshape://project/brief` (the project brief as Markdown text: what `project_brief`
gives, counted as a read like the design).

### Changes the server pushes

The server advertises `resources.subscribe` and `tools.listChanged` at `initialize`. A client that sends
`resources/subscribe` for `wireframeshape://design` is sent `notifications/resources/updated` (`params.uri`)
whenever the design changes: an edit, undo or redo, a design opened or switched, by the agent, the person or
another agent. The notifications follow the app's `design.changed` events (`control.subscribe`, control
protocol), which the app coalesces to about ten a second; read
`wireframeshape://design` (or `design_changes`) for what changed. A client that subscribes to
`wireframeshape://project/brief` is sent the same notification when the project memory is written (a fact or a
handover, by any agent or the person), which moves no revision and so never comes with a `design.changed`: the
app's `project_memory.changed` event; a headless session sends it for the writes its own client makes.
`resources/unsubscribe` stops them, and only these two resources can be subscribed to (the command catalog never changes). The server
sends `notifications/tools/list_changed` when the installed plugins' tools change (a plugin installed,
removed, turned on or off), read about every two seconds; call `tools/list` again. Nothing is sent before the
client's `notifications/initialized`. **Subscribing, unsubscribing and the notifications are free**; reading
the resource after one counts like any read. A headless session (development builds) has no window to follow
and sends none; a server started before the app follows it once it runs.

Errors: an unknown tool or arguments that don't match the tool's schema are JSON-RPC
`-32602` errors (an unknown argument's error lists the tool's arguments); an engine failure
(bad command parameters, a feature that fails) is a tool result with `isError: true` and the
engine's message, which the model can read and correct.

### WireFrameEDA link

WireFrameEDA and WireFrameShape sync through an exchange folder that both apps read and write (ADR 0007). WireFrameEDA publishes board snapshots there. WireFrameShape links a design to one board, publishes mechanical revisions back, and writes events (`wfe.events` reads them). The folder must be one of the agent's folders: start the server with `--allow-path` and the folder.

1. `wfs_wfe_link_status {folder}`: see the boards WireFrameEDA published.
2. `wfs_import_wfe_snapshot {folder}`: link the design. The reply's `board` digest holds the numbers to build from.
3. `wfs_plan_enclosure`, then run its `commands` as one `batch` and check the result (or build the enclosure your own way).
4. `wfs_sync_to_wfe` with `dry_run: true` and the plan's `cutouts` and `mounts`: show the user the revision, the checks and the files.
5. With their approval, call it again with `approved: true`.
6. When WireFrameEDA has written a BOM to `bom/`: `wfs_generate_models {dry_run: true}`, show the user the lines, and with their approval call it with `approved: true`.

People do the same from the WireFrameEDA Link window (Insert → Links → WireFrameEDA Link): it shows the link as status chips, the linked board, a new revision's impact with **Accept**, **Build enclosure** (one undo step), the cut-out and mount pairs as dropdowns, **Check** before **Publish**, and **Draw models** for the BOM lines without a model.

With contract 1.3 (ADR 0013): `link_wait {folder, wait_s}` blocks until WireFrameEDA writes a snapshot, a BOM (`bom.published`) or an event, `link_events` reads the events, and `link_lock {owner, ttl_s}` holds the folder (at most 10 minutes) while you publish, `link_unlock` releases it. A WireFrameEDA lock that has not expired refuses `wfs_import_wfe_snapshot`, `wfs_generate_models` and `wfs_sync_to_wfe` (not their dry runs), naming who holds it and until when.

When WireFrameEDA publishes a new revision, the status turns `stale` and publishing is blocked. Import it, show the impact to the user and, with their approval, accept it with `accept_change: true`. Then revisit the features the impact names before publishing again.

### Penalty, your co-pilot

The agent you connect (Claude, Codex, Cursor, …) is the lead agent: the captain. Penalty, the agent
WireFrameShape ships, is its co-pilot. `ask_penalty {task}` hands Penalty one bounded job in words
("fillet the four top edges 2 mm", "find why Extrude3 fails and fix it", "measure the wall
thickness of the lid"). You decide the design; Penalty does what you hand it, then reports.

- **Same tools, same permissions.** Penalty works with the tools you have. Asked from the AI
  Penalty panel, its changes pass the panel's permission mode and Allow cards inside your message,
  count toward its change limit, and stop when your message is stopped. Asked over MCP, its
  requests go to the window as yours do. It is never offered `ask_penalty` itself.
- **The person's own key pays.** Penalty works through the account the user is signed in to, on the
  provider key kept in Preferences → Penalty (DeepInfra or OpenRouter, DeepSeek V4.1 Flash on
  both), exactly as in the panel; the provider bills the person directly and WireFrame adds nothing.
  The call names no model and never carries a key. Signed out, or with no key kept, nothing starts
  and the error says why. A refusal of the gateway (`byok_required`, say) comes back as
  `status: refused` with `next`, and the panel shows the person its button.
- **One job at a time.** A second job is refused until the first ends. The call waits up to
  `wait_s` seconds (default 50, under the minute many clients give a tool call); a job still running
  then answers `{status: "running", job: n}`, and `ask_penalty {job: n}` waits for its report. The
  last eight reports are kept. A job stops after 30 minutes.
- **The report is a claim.** `design_changed` says whether the design changed; check it
  (`inspect_design`, `measure`, `look`) before relying on what Penalty says. Undo takes its
  changes back.

The panel says when Penalty starts a job and what it reported, so the person sees the co-pilot at
work.

### The design meeting

A design meeting (ADR 0019) is run with the `meeting.*` commands through `execute`:

- `meeting.start {brief, folder}` opens it on a board brief in the exchange folder.
- `meeting.turn` records each turn a seat took, with its statement JSON. A statement that answers an item it was not asked, or names a call its turn did not make, is recorded as rejected.
- `meeting.options` records the moderator's options and recommendation for an item. An option that claims a fit (`claims_fit`) cites `stack_up: {turn, action, method, result}`: `action` is the `seq` of the `tolerance.stack_up` entry in the action log that the turn's own seat ran, in that turn, and that went through. The engine copies that call's reply into the record's `result`, with the model's words after it, so the minutes show the engine's numbers; anything else is refused, naming which check failed.
- `meeting.agenda` reads where the meeting stands: each item's state, the budget used, and the push-backs left. `add: [{id?, question, depends_on?, group?, source?}]` puts an item on the agenda; `source: {kind: "request", ref, board_id?, revision?}` says it is one of the other app's requests (WireFrameEDA's `wfe-requests.json` items, contract 1.4), and any other `kind` is refused: a brief question or a revision is made by the meeting itself.
- `meeting.minutes` writes the minutes from the records.
- `meeting.revise {meeting, folder, builder: {answers, edits, questions?}, wall?: {board, shell, min_gap_mm?}}` proposes the board brief's next revision once the meeting has ended and the chair approved the minutes. WFS's builder job writes `builder`: how each chosen option answers its question, the brief fields it changes (each a whole value naming its decision), and the questions it raises (`raised_by`). The revision bumps the letter when a decision moves an edge, a hole or a fixed part, else the number, past the revisions already in `brief/<board>/`. Its checks run: the outline DXF beside the brief is read (its SHA-256, millimetres, the board's size, the cut-outs on it), and with `wall` the board's gap to the shell in the open design (at least 0.5 mm). Nothing is written until the chair approves it: `approve: true` is the chair's call, as `meeting.decide` is; it writes `brief/<board>/<revision>.json` beside its outline, with a `board.brief.revised` event, once every check passes.

The records are contract 1.4 (`docs/contracts/wireframe-meeting*.schema.json`), under `meeting/<meeting_id>/` in the exchange folder.

**The mechanics seat on stdio: `wfs-mcp-server --meeting-lane`.** A meeting's conductor reaches WireFrameShape's Penalty through `wfs-mcp-server --meeting-lane --connect 127.0.0.1:PORT [--token T | --token-file FILE]` (the window runs with `--control PORT`): seat protocol 1.0 (seat-protocol.md) on its stdin and stdout, the same protocol WireFrameEDA's meeting lane speaks on its socket. It serves the conductor only (`clientInfo.name` `wireframeshape-meeting`), lists `seat_describe`, `ask_penalty` (start a consult turn, or poll one by `job`), `stop`, `is_busy`, `design_status`, `read_design`, `read_guide` and `command_classes`, and maps each to one `meeting.lane.*` method of the window (control-protocol.md). A refusal comes back as a tool result with `structuredContent.refusal {code, message, ran, counted}`. The window holds the person's Allow (the meeting card in the Penalty panel), the lane's one client, and the grant: every request of the lane holds `read_project` and `inspect_geometry` whatever it declares, and the lane takes no `--scope`, `--allow-operations`, `--allow-path`, `--tools` or other flag beyond `--connect`, `--token` and `--token-file` (a usage error, exit 2). With no window reachable it answers the seat protocol's `unreachable` refusal. A turn's start and the common reads count as MCP calls, as any MCP call does; polls, stops, describes and the class table do not. `wfs-mcp-server --tools seat` lists the tools of a consult turn's own agent (reads and measures, and the memory tools `project_brief`, `memory_recall` and `memory_write`; no tool that saves, exports, opens or changes a parameter).

**With the window.** `meeting.start` opens the meeting card and the window runs the seats itself: Penalty, and WireFrameEDA's Penalty over its MCP socket. The decisions are the chair's. `meeting.decide`, `meeting.defer`, `meeting.require`, `meeting.stop`, `meeting.minutes {approve: true}` and `meeting.agenda` with `approve`, `extend`, `repin` or `one_sided` sent over MCP are held on the card until the person's own pointer clicks **Confirm**: the answer is `{held: true}`, and nothing is decided until then. A `ui.click` on the card's chair buttons is refused (`person_only`). Pass the chair's own words in `said`, so the card shows them.

**Without a window.** A headless session (`wireframeshape-cli mcp --headless`, a development build only) has no card to hold the chair's calls, so it refuses them: the tool error says the call is the chair's to run, with `structuredContent.chair_error: {code: "needs_the_chair", command}`, and nothing is written. An outside moderator still calls both apps' `ask_penalty`, records each answer with `meeting.turn` and writes options with `meeting.options`.

The person starting a development build's server may make it the chair's own session:

```sh
wireframeshape-cli mcp --headless --meeting-chair wfs   # or WIREFRAMESHAPE_MEETING_CHAIR=wfs
```

`wfs` or `wfe` says where the chair decides from (WireFrameShape or WireFrameEDA); every decision this session records takes that `via`, whatever the call says. Set it only at launch, only when you are the chair: an agent reaching this session can then decide for you. With a window (the default) the flag does nothing; the window holds the calls instead.

### Component library

The library (ADR 0009) holds a record per part: identity, dimensions with the source, confidence and verification of each, and a model with its licence. Three indexes are searched together: the built-in one (every standard part size and common electronic packages, which WireFrameShape draws itself, so search works offline), the user's library (`components.json` in the app's data folder, or `WIREFRAMESHAPE_LIBRARY_DIR`), and the design's own (`models/components.json` beside the saved design).

- **Provenance.** A dimension's source is one of the contract's seven (`standard_table` and `web_lookup` since 1.2), each with a confidence ceiling. A standard part's numbers are `standard_table`, naming the standard. What WFS sends to WireFrameEDA carries the two 1.2 sources as `default_assumption` with the true source in `source_ref` until WireFrameEDA reads them.
- **Verification.** Only a person verifies, in the app, with the method and the evidence recorded. From an agent, `library.component.verify` is a proposal that changes nothing, and `library.component.add` never takes `verified`. A `web_lookup` or `extracted_from_model` number is verified only by giving its `datasheet`, which becomes the source. In the design's (shared) library, whoever added a part does not verify it.
- **Licences.** A model's SPDX licence gives its class; `redistributable` is computed from it. GPL, LGPL and AGPL models are refused. Only `CC0-1.0`, `MIT`, `Apache-2.0`, `CC-BY-*` and `CC-BY-SA-4.0` (with or without `KiCad-libraries-exception`) travel as bytes; any other model goes to WireFrameEDA as a reference (`exports/r<n>/model-references.json`), and `wfe.result.publish` refuses exports while the design holds one. A model WFS draws is `CC0-1.0` and belongs to the user.

1. `wfs_find_component_model {part_number: "M6", kind: "washer"}`: candidates with their provenance and licence class. `library.component.get {id}` gives a whole record.
2. `execute` `library.component.insert {id, point?}`: the part as a component of its own, in one undo step, with its record and model hash kept in the component property `wireframeshape.library_part`.
3. `library.component.add {part_number, path, license, ...}` registers a STEP file by its path and SHA-256, with its licence; the file stays where it is, and an insert refuses it once its hash changes. `source: "kicad-installed"` takes a file from the installed KiCad library, with that library's licence.
4. Sources: `library.source.list` shows the shipped definitions (host, address, access mode, caching rule, terms and the day they were read), the excluded ones (CADENAS, TraceParts, EasyEDA/LCSC, BOLTS) and which are enabled. None is enabled on install, and only a person enables or adds one (`library.source.enable`, `library.source.add` are `person_only` in `engine.commands`; an agent's call is refused).
5. Online lookup, `library.component.research {part_number, manufacturer?, package?}`: the call sends nothing and returns the plan (the words that would leave the computer, and every address), and pages of enabled deep-link sources to open in the browser. Sending needs the person's approval in the app (the chat's card); an agent's `approved: true` is refused. Findings are filed as unverified `web_lookup` records, models as addresses nobody downloaded. Answers are kept as each source's rule allows.
6. Download, `library.component.download {source, path, size?}`: only from an enabled open-file source (LibrePCB), one file at a time. The call returns the plan naming the file, its size, its licence and the address; a person approves it in the app. The file is refused past 64 MiB (a gzip one past 20 times its size), after 120 s or on Cancel, kept by its SHA-256 in the library folder, read by the STEP reader, which never follows a file's external references, and filed as a record.

### Long-running requests

The app answers a control request that runs longer than 60 seconds (a big fillet, say) with
"still running" (control-protocol.md); it has not failed, and was
not cancelled. The bridged server then keeps the connection, where the reply will come, and
asks the app (`control.pending`) every half second for up to 240 seconds more, saying on stderr
how long it waits; when the request finishes, the tool call returns its real result. If it still
runs after that, the tool call fails with an error starting `still running:` that names the
request and says what it still does: it will still apply when it finishes, or will still write
the file (an export or a save: the design does not change), or only reads (nothing changes). Don't
send it again: call the `pending` tool, which waits up to 60 seconds for its result each time, or
`cancel` it ([Cancelling a request](#cancelling-a-request)). Any other tool call first waits up to 60 seconds for it too, and is not sent while it still runs
(so nothing is queued to apply unseen behind it); a request that finishes in that wait keeps its
result for `pending`. If the connection to the app is lost meanwhile, the result is lost with it,
and `pending` says so: inspect the design before sending a change again.

So a single tool call may block for up to 300 seconds (the app's 60 s wait plus 240 s of polling)
before it returns `still running:`, and a call made while an earlier request still runs for up to
60 seconds more. An MCP client needs a per-call timeout above that (say 330 s) to see that error;
a client that gives up sooner only sees its own timeout, though the request goes on running in the
app: then call `pending` (or `inspect_design`) before sending anything again.

A `batch` step that is still running stops the batch like a failure. Its rollback first waits for
the step (as above), so a restored checkpoint takes the step back too; if it still runs, the
reply says `rolled_back: false`, marks the step `still_running` and lists it in `applied`, as it
will apply when it finishes.

`batch` rollback goes back to an engine checkpoint (`edit.checkpoint`) taken before the first
step. It restores the design (including drawings), the active sketch, the open drawing and the
undo history. A checkpoint that a step takes stays after a successful batch. A rollback uses it
up. An older app without checkpoints undoes as many steps as the batch added to its undo history.

Connected to the desktop app, rollback applies within one design tab. With rollback enabled,
the server refuses `open` (`doc.open`), `file.import`, `document.activate`, `view.next_tab`,
`view.previous_tab`, and `file.new` (or `new_design`) with `new_tab: true` before any steps run.
Run those commands separately, or use `rollback: false` to keep completed steps.
If the desktop batch endpoint is unavailable or the request is too large to send in one call,
the MCP server must recognize every command before it runs a rollback batch step by step.
Use an MCP server that recognizes the command, run it separately, or use `rollback: false`.
A checkpoint restores the design data across `file.new` in the same tab or a headless
`doc.open`, while the file path follows the current session.

A long batch, such as a polyline of hundreds of points, can be written to a JSON file and run with
`path` instead of `commands`, so the steps don't have to go through the chat. The file holds an array
of steps or `{"commands": [...]}`, the format a development build's `wireframeshape-cli run` takes and its `wireframeshape-cli script`
writes. The server reads it (at most 32 MB), within the folders the agent may use, and runs the steps
as if they had been sent inline: the same tool steps, rollback and reply. `path` and `commands` can't
both be given, and a file that can't be read, isn't JSON or has no steps fails before anything is sent.

### Cancelling a request

A request the app is still running when its call returns (an error starting `still running:`) has
not failed and was not cancelled. `cancel` cancels it at once, without first waiting for it as
other calls do, on the connection it was sent on (`control.cancel`,
control-protocol.md):

- still waiting its turn in the app: removed, it never runs (`outcome: "removed"`);
- a design change or an export computing off the app's window thread (Preferences > Penalty > Keep the
  window responsive while agents run commands): stopped, nothing of it applied (`outcome:
  "stopped"`; an export's file may still be written). The work stops early in the background;
- already applying on the window thread, or a file being opened: a tool error starting
  `cannot be cancelled:`. It will still finish; inspect the design before sending it again;
- already finished: `cancelled: null` with its reply.

Once it is removed, stopped or finished, later calls no longer wait for it and `pending` says
`pending: null`. With nothing running, `cancel` says `nothing to cancel`. Only this server's own request can be
cancelled; another client's requests are out of its reach.

## Camera and close-up recipe

The `camera` of `screenshot` (the object `view.apply`, `view.save` and a development build's `wireframeshape-cli snapshot --camera` take too) is an orbit camera, `{target, yaw, pitch, distance, fov?}`, in millimetres and **radians**. Unlike the `angle` of `solid.move`, a bare number is not degrees here. The eye is at `target + distance * (-sin(yaw) * cos(pitch), -cos(yaw) * cos(pitch), sin(pitch))`, looking at `target` with Z up on the screen. So `yaw: 0, pitch: 0` is the front view: the eye at -Y, looking along +Y, with +X to the right. A yaw of π/2 looks from -X, π from +Y and -π/2 from +X. The pitch is the elevation angle up from the XY plane, and π/2 looks straight down with +X to the right and +Y up; `view.apply` refuses a pitch past ±π/2. A positive `roll` turns the picture clockwise. The app's View angles readout (`view.angle_readout`) shows the same yaw, pitch and roll in degrees. `fov` is the vertical field of view in radians. `0`, or no `fov`, is an orthographic view whose visible half-height is 0.4 × `distance`; with a perspective `fov` the half-height at the target is `distance * tan(fov / 2)`. `inspect.section` removes what lies on the side its normal points to: it keeps the points `p` with `n · p < d`, where `d = n · origin` (`flip: true` keeps the other side, the plane staying put). `offset` moves the cut against the normal you give, so a positive offset cuts more away: from a face's outward normal it goes into the part. To look into the cut, put the eye on the removed side. With `add: true` the plane joins the section's others (up to six): each plane removes what lies beyond it, so the section keeps only what every plane keeps (a quarter for two planes square to each other), and a plane added on a face at offset 0 changes nothing; `replace: <id>` moves that plane to the new `plane` and keeps the others, `remove: <id>` takes one plane out, `hide` and `show` (an id or a list) keep a plane in the section without cutting, `folder: false` hides the browser's Analysis folder (the planes on show stop cutting until `folder: true`; meanwhile `hide` and `show` change only which come back), and the reply's `planes` lists every plane with its id and `hidden`, and `folder` the ids that come back with the hidden folder (null while it is shown). Each change is an undo step (`edit.undo` brings the section back), and none is saved with the design.

To look closely at one part of a large model, such as a STEP assembly, work in a headless session. These steps change only the open design in memory:

1. Open the model with the `open` tool (in a development build, also `wireframeshape-cli mcp --in assembly.step`). The tool also takes `up` and `names`, see step 4 and STEP import. `inspect_design` lists the bodies with their names and bounding boxes.
2. Remove what is in the way with `solid.remove`, e.g. `{"bodies": ["Cover"]}`.
3. Cut the region out of the rest with `solid.box`, e.g. `{"corner": [40, 0, -45], "length": 20, "width": 50, "height": 45, "operation": "intersect", "targets": ["Housing", "Plate"]}`. Each listed body is trimmed to the box, and one that lies wholly outside the box is removed. The box itself is not kept.
4. If the model lies on its back (many STEP files have +Y up), open it with `up: "y"` (the `open` tool, `doc.open`, `file.insert_step`), which turns the file's bodies a quarter turn about X (Y becomes Z). One already open is stood Z up with `solid.move`, listing every body you keep, e.g. `{"bodies": ["Housing", "Plate"], "axis": [1, 0, 0], "angle": 90}`. It turns the bodies about the world origin, and a bare angle is in degrees. A turn of +90° about X takes +Y to +Z.
5. Colour the parts that matter with `appearance.assign`, e.g. `{"bodies": ["Housing"], "color": "#3a7bd5"}`, and hide helper bodies or sketches with `browser.visibility`, e.g. `{"items": ["Plate"], "visible": false}`.
6. Cut a section with `inspect.section`, e.g. `{"plane": {"origin": [50, 30, 0], "normal": [0, 1, 0]}}` or `{"plane": "XY", "at": 5}`.
7. Take the picture with `screenshot`: a `camera` whose `target` is the centre of the region and whose eye is on the cut side, `source: "model"`, `grid: false` if the region straddles Z 0 (the ground grid would cut through it), and `path`, `width` and `height` as needed. An orthographic picture is 0.8 × `distance` high, so a `distance` of about 1.5 times the region's size frames it. Look at the image, adjust `yaw`, `pitch` and `distance`, and shoot again. Headless, the picture is always a render of the model; bridged to the app, `source: "model"` asks for that render instead of the app's window.

## Compact replies

`execute` and `batch` default to `verbose: false`, the compact reply described here (with
`--verbose` they default to `verbose: true`, the full command results). Ask for the full results
of one call with `verbose: true`, which the [reply cap](#compact-output) also leaves whole:

```json
{"name": "execute", "arguments": {"command": "solid.box", "params": {"length": 10, "width": 10, "height": 10}, "verbose": true}}
```

With `verbose: false`, a `created` list of more than 20 ids (a drawing of many curves) is left out and
counted instead: `curve_count`, `constraint_count`, `dimension_count` and `point_count`.
`sketch.inspect` lists every id.

Feature replies omit the full `bodies` list while keeping `feature`, `name`,
`created_bodies`, `changed_bodies`, `removed_bodies` and `body_ids`. A cut can therefore report a
changed body even when no body name was added or removed. Sketch replies keep new
IDs under `created` and omit only identical top-level `points`, `curves`,
`constraints` and `dimensions` lists. When a sketch command creates more points than
its new curves have ends (the poles of an offset's splines), `created.points` becomes
`created.point_count`: refer to those curves by their ids. A `sketch.move_points` reply gives
`moved_count` and `reached` (true when every point reached its target) instead of the `moved`
list, and lists only the moves that missed under `not_reached` (`point`, `to`, `at`).
An export's mesh warnings (STL, OBJ and 3MF: faces left short of the smallest angle asked or
off the surface, edges off the curve) are counted. Two or more lines of one kind become one line
that gives how many there were, the bounds or reasons that stopped the mesh, the worst of them and
the bodies they are on, for example
`3 faces short of the 25° asked (stopped by: Corner, Points); the sharpest: smallest angle 3.00°
("Base": face 9); bodies: "Lid" (1), "Base" (2)`. A face past its chord tolerance is never counted with
one within it, and a surface or curve summary gives the chord tolerance of the face or edge it
names. Body names are quoted, and faces that no bound stopped are counted as "nothing stopped
N faces". `warning_count` gives the number of lines that `verbose: true` lists, and is there only
when some lines were counted together. An export with one warning, or with no two warnings of one
kind, keeps its `warnings` list as it is and has no `warning_count`: the length of `warnings` is the
count. A line in a wording the compact reply doesn't know stays as it is.

A `warning` that is null is left out. A null `error` stays, so a client that reads `error` still
finds it. A `display_value` the same as `value` (a new parameter in its own unit) is left out.

`timeline.export_script` with a `path` writes the script and replies with `path` (as given),
`absolute_path` (the file written, in full: a relative `path` resolves against the folder the app
runs in), `bytes` (its size) and `steps`. `absolute_path` is left out when it can't be worked out:
in browser storage, or when the app's folder has a name that isn't valid UTF-8. On Linux and macOS
a `..` stays in it, because removing it from the text alone would name another file when the folder
before it is a symbolic link; Windows removes it, as Windows resolves the path that way itself. The compact reply leaves the script itself out, as it is in the file. An older app
that gives no `bytes` keeps the script in the reply.

All other fields and errors are unchanged;
inspection commands still return their complete results. Compaction uses the
engine's reply directly, without an additional design-inspection request.

## Demo: an enclosure built over MCP

`examples/demo/enclosure_mcp.py` is a small MCP client. It drives a running app (`wireframeshape
--control PORT`) through `wfs-mcp-server --connect` (a development build's `wireframeshape-cli mcp --connect` works the same) and builds an electronics enclosure one
`execute` call at a time (`enclosure_steps.json`): a rounded box, shelled open at the top, a
USB port cut through a side wall, four screw bosses, and then a change of the `width`
parameter that the timeline rebuilds. `examples/demo/record.sh` records the run with ffmpeg,
with each step's caption burnt in.

`examples/demo/enclosure_ui_mcp.py` (v2) builds the same part the way a person would: the
modelling goes through the app's UI over its control channel. The pointer glides to toolbar
buttons and faces and clicks them, the real dialogs open, the sketches go on the model's faces,
and the camera follows. The parameters, the sketch dimensions bound to them and two extrudes go
over MCP. With `--story v3` (the default) one standoff is patterned 2 × 2 in the Rectangular
Pattern dialog with spacings from the parameters, and width and wall are then changed in the
Parameters dialog. `record_ui.sh` records it and draws the pointer and the captions.

## A typical session

```text
→ {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"me","version":"1"}}}
→ {"jsonrpc":"2.0","method":"notifications/initialized"}
→ {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"batch","arguments":{"commands":[
     {"command":"sketch.create","params":{"plane":"XY"}},
     {"command":"sketch.rectangle.two_point","params":{"p0":[0,0],"p1":[40,30]}},
     {"command":"sketch.finish"},
     {"command":"solid.extrude","params":{"distance":20}},
     {"command":"solid.fillet","params":{"edges":[[0,0,10]],"radius":3}},
     {"command":"sketch.create","params":{"plane":"XY"}},
     {"command":"sketch.circle.center","params":{"center":[20,15],"radius":5}},
     {"command":"solid.extrude","params":{"distance":20,"operation":"cut"}}]}}}
← {"jsonrpc":"2.0","id":2,"result":{"content":[{"type":"text","text":"{\"ok\": true, \"completed\": 8, \"results\": [...]}"}]}}
→ {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"measure","arguments":{}}}
← … "total": {"volume_mm3": 22390.6, …}
→ {"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"screenshot","arguments":{"view":"iso"}}}
← {"jsonrpc":"2.0","id":4,"result":{"content":[{"type":"image","mimeType":"image/png","data":"iVBORw0…"},{"type":"text","text":"{\"source\":\"model\",…}"}]}}
→ {"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"export","arguments":{"path":"/tmp/part.step"}}}
```

The tests in `crates/mcp/src/tests.rs` run sessions like this (box → fillet → hole, parameters,
batch rollback, hostile arguments) and check the results only through MCP.

## Action log and `_meta.action`

Every command a session runs is recorded once, with who ran it and how it ended (ADR 0025). A
headless server logs under the name the client gave in `initialize` (`clientInfo.name`, cut at 64
characters, marked `verified: false`: the name only labels the entry). Over the bridge to the app the server also sends a private random `client_id`, the same on every connection it opens, so its turn survives a reconnect; the app shows only a short number made up for it (`mcp:<name>#<n>`), never the id, and whoever knows the id speaks as that server. A tool result that
ran a command carries `_meta.action`, the `seq` of the newest entry it made. Read the log with
`execute` or `query` of `actions.list` (`since`, `actor`, `turn`, `changes_only`, `limit`) and
write it with `actions.export` to a `.jsonl` file. The log is kept in memory, never in the design
file.

## Turns and the writer lease

`edit.turn.begin {label, exclusive?, ttl_s?}` opens a turn for the calling client and
`edit.turn.end {turn}` ends it: the undo steps the client made in between merge into one step named
after the turn (unless a person's step came between, or the steps changed more than one part of the
design; the reply says why). While an exclusive turn is open, another agent's design-changing
command is refused, naming who holds the design and until when; reads, file writes and the turn
commands themselves always run. A person is never blocked: their edit goes first and marks the turn
interleaved. A lease ends with its turn, at `ttl_s` (10 to 3600 s, default 900), when the MCP
server that opened it exits (it ends its open turns when its client leaves), or when a person ends
the turn. A script, a plugin or a meeting seat never holds the design (its turn is shared), and is
never held. `edit.turn.undo {turn}` takes an ended turn's merged step back only while it is the very
step the turn left and the latest of its part; `edit.undo` by an MCP client takes only its own
steps of its own turn. `edit.turn.list` lists the turns. A client that never opens a turn works as
before. The chat panel's message and Penalty's job each run as a turn of their own; a job an agent
asked for while it had a turn open works inside that turn (its steps are the turn's).
A turn id (`t-<n>`) is unique in the whole process, across designs, so the same calls in a new
session do not give the same ids: compare transcripts without them.

## Scopes: least privilege for agents (ADR 0025 section 4)

What an agent may do is a **grant**: `{scopes, allowed_operations?, max_changes_per_turn?}`. The scopes are `read_project` (reads of the
document), `inspect_geometry` (`inspect.*`, `model.*`, `tolerance.stack_up`), `create_draft` (every command that changes the design),
`commit_document` (`file.save`, `file.save_as`), `export_file` (writes a file: `file.export*`, `file.save_mesh`, `drawing.export`, an
export with a `path`), `sync_to_wfe` (`wfe.result.publish`, `wfe.models.generate`, `wfe.snapshot.import` with `accept_change`, the
exchange folder's locks) and `meeting_records` (the design meeting's records). A seventh, `drive_ui` (input to the window as if from the keyboard
and the mouse: `ui.click`, `ui.key`, `ui.menu`, `ui.text`, ...), is held by no default: not "every scope", not a role's, and a server's
`--scope` cannot add it to what the window holds. Only a person grants it (`agent.grant.set`, or the `drive_ui` box in an agent's row of Preferences, Assistant, Permissions, which only the person's own press ticks), for example to their own scripts. `allowed_operations` (at most 64 command id prefixes, such
as `material.` and `appearance.`) limits the commands that change the design, and `max_changes_per_turn` the changes one open turn makes.
No scope grants a person-only command, the chair's calls, `diagnostics.*`, `app.*`, `prefs.*` or `plugin.run`.

- **Defaults change nothing.** An agent holds every scope until a person narrows it: per chat agent and for MCP clients in Preferences
  (`agent.grant.list` shows the grants, `agent.grant.set` is a person's command), per MCP server with
  `wfs-mcp-server --scope read_project,inspect_geometry --allow-operations material.,appearance.`. Penalty's roles hold the
  scopes of their role in code (the builder, detailer and repair roles change the design; the rest read) and a meeting seat reads.
- **A session declares it when it opens.** `--scope` and `--allow-operations` travel in the session request; the window reads them with
  the parser the CLI used (an unknown scope or too many prefixes refuses the session), holds the session to them before sending each
  request, and applies the narrower of them and its own grant for that binding. Nothing a client sends later widens them.
- **A request holds the narrower of the two.** The server refuses outside its grant before it sends, and sends the grant with each
  bridged request; the window applies the narrower of its own grant for the client and the request's. A turn narrows itself further:
  `edit.turn.begin {label, scope}` takes a grant or a template's name (`materials`, `fea_analyst`) and can only narrow.
- **A refusal is data** as well as words: `{code: "scope_refused", reason, command, class, needs: {scope} or {operation}, holds, binding, widen, message}`, where `needs` is `{scope}` or `{operation: <the command>, allowed: [prefixes]}` and `widen` is `{command: "agent.grant.set", by: "person", at}`, or null (with `widen_note`) where nothing widens: a Penalty role's or a seat's scopes (fixed in code) and what no scope grants. It comes in the window's reply as `refusal` beside `error` and in a tool result as `structuredContent.refusal`. `binding` says which layer refused: `grant` (the window's, for a chat agent or MCP clients), `role` (a Penalty role or a seat), `turn`, `declared` (the grant the server declared) or `cli` (the server's own flags). It is logged as `refused`.
- **`max_changes_per_turn` is per turn**, by design: it bounds what one turn can do and what one undo must reverse; outside a turn nothing is counted and each new turn starts from zero.
- **Delegating never widens.** A Penalty job an agent asks for holds the narrower of its role's scopes and what its asker held when it asked (its grant, the grant its request declared, its turn's scope) and what its asker's window grant is now at each step, so narrowing the asker mid-job narrows the job; a job the person starts from the window keeps its role's scopes. A request's declared grant is read, and an unreadable one refused, before any router answers it, `ai.ask_penalty` included.
- **Control methods are held too.** Every method the window answers has a class (`policy::METHOD_CLASSES`): a client that holds only reads can look but not click, quit, close designs with `force` or drive the documents, and no agent ever writes `agent_grants` or `mcp_grant` through `ui.prefs` (Restore Defaults on the AI page keeps the grants too). Input methods need `drive_ui`, and what an agent's input triggers runs in the frame that reads it as that agent: a person-only control refuses it and a publish it triggers has `limits_from: agent`. A control client that names no `client` is an unnamed agent under the grant MCP clients hold, never the person, and a grant it declares applies to it too; a declared grant too large or unreadable refuses the request. As a last hold, a person-only preference (every key of `policy::PERSON_PREFS`) or the chat's chosen agent that a frame replaying an agent's input changed is put back when the frame ends, and said once in the status line and as a refused `ui.person_only` row of the action log; what a handled control request changed is kept (its class was checked), and so is the person's own queued work. The system keychain takes no write from such a frame either.
- **Publish never reviews on the window thread.** `wfs_sync_to_wfe` with a `manufacturing_process` and no engine review of the design for it says `not_run`, why, and `next: {tool: design_review}`; headless sessions review inline.
- **What this is not.** Scopes are least privilege for agents that have only WireFrameShape's tools: chat agents, Penalty and MCP
  clients with no shell. They are no sandbox against an agent that can start processes of its own: it could start its own unscoped
  server. ADR 0004's "by instruction and tool allowlist" still holds for those.
