---
description: "Let Claude Code, Codex, Cursor, Claude Desktop or another AI app model in your open WireFrameShape window. One-click setup, what it can do, what it costs."
---

# Use your own AI app over MCP

Connect the AI app you already use to WireFrameShape, so it can build and check parts in your open window.

## What it is

WireFrameShape talks to AI apps through the [Model Context Protocol](https://modelcontextprotocol.io) (MCP). A small program that installs with WireFrameShape, `wfs-mcp-server` (the bridge), passes the agent's requests to your open window. There is no key to paste: it uses the WireFrame account you are signed in to.

| The agent can | The agent cannot |
|---|---|
| Run the same commands as the toolbar and scripts | Open dialogs |
| Read, measure, look at and check the design | Reach files outside the folders it is allowed |
| Save, export and open designs | Change plugin access, graphics, file limits or signing |
| Hand a job to Penalty, your co-pilot | Make the chair's decisions in a design meeting without your **Confirm** |

## Connect your agent

Get your AI app to see WireFrameShape in a few clicks.

1. Install WireFrameShape, open it and sign in to your WireFrame account.
2. Check **Preferences › Penalty › Agents through MCP › Let AI agents connect**. It is on for a new install.
3. Press **Connect AI assistants…** in the same section.
4. Restart your AI app.
5. Keep WireFrameShape open. Started without it, the bridge offers no tools and does not look again until the app restarts it.

<img class="dark-ui" src="assets/wfs/mcp/connect.png" alt="Preferences, Agents through MCP: Let AI agents connect, ticked and listening, and the Connect AI assistants button" width="690" height="170">
<img class="light-ui" src="assets/wfs/mcp/connect.light.png" alt="Preferences, Agents through MCP: Let AI agents connect, ticked and listening, and the Connect AI assistants button" width="690" height="170">

| | Part | What it is for |
|:-:|---|---|
| <span class="callout-num">1</span> | **Let AI agents connect** | On: agents can reach the open window |
| <span class="callout-num">2</span> | **Connect AI assistants…** | Adds WireFrameShape to the AI apps it finds |

The same setup runs by itself when WireFrameShape starts, and the app says once which clients it connected. **Preferences › Penalty › Connecting › Add WireFrameShape to AI apps** turns it off and removes the entries.

| Client | File the app edits |
|---|---|
| Claude Code | `~/.claude.json` |
| Claude Desktop | `claude_desktop_config.json` in the Claude folder of your user data |
| Codex | `config.toml` in `~/.codex` |
| Cursor | `~/.cursor/mcp.json` |
| VS Code | VS Code's user `mcp.json` |
| OpenCode | `~/.config/opencode/opencode.json` |
| Gemini CLI | `~/.gemini/settings.json` |
| GitHub Copilot CLI | `~/.copilot/mcp-config.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Zed | Zed's `settings.json` |

Only the `wireframeshape` entries change. The app keeps the old file as `<name>.bak` and leaves a file it cannot read alone. An entry you wrote yourself is left as it is.

## Set it up by hand

Use this when your client is not in the table, or you prefer to edit its file yourself.

Where the bridge is, and what to give your client:

| Package | Command to give your client |
|---|---|
| Windows Setup `.exe` | `%LOCALAPPDATA%\Programs\WireFrameShape\wfs-mcp-server.exe` (the full path) |
| macOS `.dmg` | `/Applications/WireFrameShape.app/Contents/MacOS/wfs-mcp-server` |
| Linux `.deb` | `wfs-mcp-server` |

The bridge needs no arguments and no environment variables.

=== "Claude Code"

    ```sh
    claude mcp add --scope user wireframeshape -- wfs-mcp-server
    ```

    `--scope project` writes the entry to the repository's `.mcp.json` instead. In Claude Code, `/mcp` shows whether WireFrameShape is connected.

=== "Claude Desktop"

    Open **Settings › Developer › Edit Config** and add the entry under `mcpServers`, keeping the servers already there:

    ```json
    {
      "mcpServers": {
        "wireframeshape": { "command": "/Applications/WireFrameShape.app/Contents/MacOS/wfs-mcp-server" }
      }
    }
    ```

    On Windows, double each backslash. Quit Claude Desktop completely and open it again. Instead of this entry you can use the WireFrameShape extension (`wireframeshape-<version>.mcpb`), but not both.

=== "Codex"

    ```sh
    codex mcp add wireframeshape -- wfs-mcp-server
    ```

    Or in `~/.codex/config.toml`:

    ```toml
    [mcp_servers.wireframeshape]
    command = "wfs-mcp-server"
    ```

=== "Cursor"

    In `~/.cursor/mcp.json`, or `.cursor/mcp.json` inside one project:

    ```json
    {
      "mcpServers": {
        "wireframeshape": { "type": "stdio", "command": "wfs-mcp-server" }
      }
    }
    ```

=== "VS Code"

    In `.vscode/mcp.json` of the workspace. VS Code calls the list `servers`; with `mcpServers` the entry is ignored without a word.

    ```json
    {
      "servers": {
        "wireframeshape": { "type": "stdio", "command": "wfs-mcp-server" }
      }
    }
    ```

=== "OpenCode"

    In `opencode.json`. The command is a list:

    ```json
    {
      "mcp": {
        "wireframeshape": { "type": "local", "command": ["wfs-mcp-server"], "enabled": true }
      }
    }
    ```

Any other client: give it the command `wfs-mcp-server` as a **stdio** server, with no arguments and no environment.

To check it, ask the agent to call `app_status` (free), then `measure` on the open design.

## What it can do

The agent gets one tool per job. The full list, with arguments and notes, is in [MCP tools](mcp-tools.md).

| Group | Examples | What for |
|---|---|---|
| [Build and change](mcp-tools.md#build-and-change) | `execute`, `batch`, `set_parameter`, `undo` | Run any command, many at once, undoably |
| [Look and measure](mcp-tools.md#look-and-measure) | `measure`, `look`, `screenshot`, `inspect_design` | Read sizes, topology and pictures |
| [Checks and reports](mcp-tools.md#checks-and-reports) | `analyze`, `design_review`, `explain_failure` | Check walls, fit, failures and manufacturability |
| [Files and designs](mcp-tools.md#files-and-designs) | `open`, `save`, `export`, `design_switch` | Work with designs, tabs and exports |
| [Catalog and guides](mcp-tools.md#catalog-and-guides) | `list_commands`, `skill_reference` | Find commands and read the built-in guides |
| [Project memory](mcp-tools.md#project-memory) | `project_brief`, `memory_write` | Keep facts and notes for the next chat |
| [Long jobs](mcp-tools.md#long-jobs-and-status) | `pending`, `cancel`, `app_status` | Follow or stop a request that runs long |
| [Penalty](mcp-tools.md#penalty) | `ask_penalty` | Hand Penalty one bounded job |
| [WireFrameEDA link](mcp-tools.md#wireframeeda-link) | `wfs_plan_enclosure`, `wfs_sync_to_wfe` | Build an enclosure around a board |

When you select something in the window, every reply tells the agent what is selected.

## What counts

Agents spend MCP calls from your WireFrame account, in one balance shared with WireFrameEDA.

- **Free:** connecting, listing tools, `app_status`, `running`, `pending`, `job_status`, `list_commands`, `describe_command`, and polling a Penalty job already started.
- **Everything else counts one call**, a read as much as a change. A call that is refused or fails is given back.
- A `batch` or script counts one call for every 20 steps, at least one.
- Each month gives 200 free calls (shared with WireFrameEDA), then packs or Unlimited. When the calls are spent, a tool says so and nothing runs.
- Penalty is counted like any other agent.

## Safety

You stay in control of what an agent changes.

- **Folders.** The agent reads and writes only in the folder of the open design, folders it opened or saved in, WireFrameShape's recovery folder and folders you add. Home, hidden folders such as `~/.ssh`, and system folders are never in reach by default.
- **Turns.** An agent can group its changes into one turn, which undoes as one step. An exclusive turn makes other agents wait: their changes are refused until it ends. You are never blocked: your edit goes first.
- **Scopes.** An agent holds every permission until you narrow it: per agent in Preferences, or per client with `--scope`. The permissions are reading the project, inspecting geometry, changing the design, saving, exporting, syncing to WireFrameEDA and meeting records.
- **Driving the window.** Clicks and keystrokes into the window are off for every agent until you tick it yourself.
- **Decisions.** Chair decisions in a design meeting wait on the card until you press **Confirm**.

## An example session

Ask your agent for a small part. It does the work in a few calls.

1. It sketches a 40 × 30 mm rectangle on XY and extrudes it 20 mm.
2. It fillets an edge with a 3 mm radius.
3. It cuts a 5 mm radius hole at 20, 15.
4. It calls `measure` and gets a volume of 22,390.6 mm³.
5. It takes an isometric `screenshot` and exports a STEP file.

You see each change appear in the window, and `undo` takes it back.

## Troubleshooting

When something is wrong, the agent reports the bridge's own words. Match them here.

| The agent says | Fix |
|---|---|
| WireFrameShape is not open, so this connection offers no tools | Open WireFrameShape, sign in, check **Let AI agents connect**, then reconnect the client (Claude Code: `/mcp`; Claude Desktop: restart it) |
| Nothing listens on 127.0.0.1 | Open WireFrameShape again |
| WireFrameShape refused this connection | Reconnect the client. If it repeats, quit every WireFrameShape window and open one |
| Update WireFrameShape | The window is older than the bridge. Update, then reconnect |
| Serving as many AI clients as it takes | The window holds 5 sessions. Close another MCP client |
| A signed-out message, or "MCP is not included" / "calls are spent" | Sign in, or check the account's plan. Nothing ran and nothing was counted |
| Outside the folders this agent may use | Save inside the design's folder, or add `"--allow-path", "/path/to/folder"` to the client's arguments and restart it |
| The window quit mid-session | The call may or may not have run. Inspect the design before sending a change again |
