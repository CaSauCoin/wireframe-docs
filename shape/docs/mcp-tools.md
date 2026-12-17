---
description: "Every tool WireFrameShape offers to an AI app over MCP, grouped by job, with what each does and which ones write. Plus notes for agent builders."
---

# MCP tools

The tools an AI app gets when it connects to WireFrameShape, see [Use your own AI app over MCP](mcp.md). Except the free ones, every tool call counts as one MCP call, and a `batch` counts one per 20 steps.

## Build and change

Tools that change the design. Each change can be undone.

| Tool | What it does | Notes |
|---|---|---|
| `execute` | Runs one command with JSON parameters; a failure leaves the design unchanged | Writes. `expect` checks volume, body count or box afterwards |
| `batch` | Runs steps in order, stops at the first error and undoes the completed ones | Writes. Takes a script file as `path` |
| `set_parameter` | Creates or changes a user parameter and recomputes | Writes (undoable) |
| `check_parameters` | Tries parameter values, reports measures and errors, then restores the design | Not a `batch` step |
| `undo`, `redo` | Undo or redo one change | Writes (undoable) |
| `checkpoint` | Saves a named restore point (the last 16 are kept) | Restore with `execute edit.restore_checkpoint` |
| `configuration_apply` | Sets parameters and suppressions to a configuration row | One undo step |
| `insert_component` | Inserts a design, STEP, IGES, FreeCAD, Rhino or mesh file as a component | Needs an allowed folder |
| `<plugin>.<entry>` | Each enabled plugin's entries, as tools | Run without dialogs, one undo step |

## Look and measure

Tools that read the design or take pictures.

| Tool | What it does | Notes |
|---|---|---|
| `measure` | Area, bounding box, volume, mass and topology per body, or distances between picked items | Read-only |
| `body_topology` | Faces and edges of a body, with the points that pick them | Read-only, paged |
| `inspect_design` | Parameters, timeline, bodies, sketches, joints and selection | Read-only |
| `look` | A picture of the model from a view or camera | Read-only, keeps no file |
| `look_views` | One picture for each of up to 8 views | Read-only |
| `screenshot` | A picture of the window or the model | With `path`, writes a file |
| `compare_picture` | Compares the model's outline with a reference photo | Read-only |
| `query` | Runs one read-only command | Anything else is refused |
| `configuration_list` | The configuration table and the active row | Read-only |
| `plugin_list` | Installed plugins and their entries | No plugin code runs |

## Checks and reports

Tools that judge the design.

| Tool | What it does | Notes |
|---|---|---|
| `analyze` | One report: mass, bounds, health, timeline, sketches, walls, holes, materials, fit | Read-only |
| `design_review` | A manufacturing review for FDM, SLA, SLS, injection molding, CNC milling or sheet metal | Read-only |
| `explain_failure` | Why a feature failed, with the cause and proposals | Read-only |
| `sketch_status` | What each sketch is missing to be fully constrained | Read-only |
| `wfs_check_clearance` | Overlaps and bodies closer than a set clearance | Read-only |
| `wfs_check_interference` | Interference between bodies by exact intersection | Read-only |
| `motion_study` | Plays a motion study and returns joint values and energy | Reads only; the design does not move |
| `wfs_get_project_digest` | A short fingerprint of the design, the units and the linked board | Read-only |

## Files and designs

Tools for designs, tabs and the app.

| Tool | What it does | Notes |
|---|---|---|
| `open` | Opens a `.sc` design, STEP, 3MF or STL file, or a KiCad board | Can open in a new tab |
| `save` | Saves the design; refuses to overwrite a file changed elsewhere | Writes; `overwrite: true` replaces |
| `export` | STEP, IGES, 3MF, STL, OBJ, GLB, USD, 3dm, URDF or MJCF | Writes a file |
| `new_design` | Starts an empty design | Replaces the open one unless `new_tab` |
| `design_list`, `design_switch` | Lists open designs; makes another active | You see the tab change |
| `drawing_list`, `drawing_render` | Lists drawings; renders a sheet as a PNG | Read-only |
| `documents` | Lists, switches, closes or opens tabs | Desktop app. Closing with unsaved changes is refused unless `force` |
| `quit_app` | Exits WireFrameShape cleanly | Desktop app |
| `preferences` | Reads or sets display and unit preferences | Other keys are refused |
| `agent_cursor` | Reads or sets the agent's cursor: show, speed, follow camera | Desktop app |

## Catalog and guides

Tools to find out what exists.

| Tool | What it does | Notes |
|---|---|---|
| `list_commands` | The command catalog, or a directory of its areas | Free |
| `describe_command` | One command's parameters and schemas | Free |
| `skill_reference` | Reads a bundled skill document: modeling, editing, checking, mechanisms, sheet metal, reporting and the WFS Agent's | Read-only |
| `read_guide` | The engineer's guides, by topic | Read-only |
| `version` | The build answering | Call it on its own |
| `crash_reports` | Crash reports on this computer | Read-only |

## Project memory

Facts and notes kept in a file beside the design. They never change the design.

| Tool | What it does | Notes |
|---|---|---|
| `project_brief` | Everything a new chat needs: the design, what changed, pinned facts, open items | Call it first in a new chat |
| `memory_recall` | Searches the project's facts | Read-only |
| `memory_write` | Adds a fact, replaces one or closes an open item | Writes memory only |
| `handover_write` | Leaves a note (2,000 characters at most) for the next chat | Writes memory only |

## Long jobs and status

Tools for requests that take time.

| Tool | What it does | Notes |
|---|---|---|
| `app_status` | Whether the app runs, you are signed in and agents may work; the open designs | Free |
| `running` | What the app is running or has queued | Free |
| `pending` | Waits up to 60 s for a request that was still running | Free |
| `job_status` | Waits for a long `execute`, `batch` or `export` | Free |
| `cancel` | Cancels this client's request that is still running | Not a `batch` step |
| `design_changes` | What changed since a revision, waiting up to 60 s | Read-only |
| `history_list` | Checkpoints, undo depth and the last features | Read-only |

## Penalty

Penalty is your co-pilot: you decide the design, it does the bounded jobs you hand it.

| Tool | What it does | Notes |
|---|---|---|
| `ask_penalty` | Hands Penalty one job in words and waits for its report | Needs your own provider key in Preferences; one job at a time; polling is free |

Check the report with `inspect_design` or `measure` before relying on it. Undo takes its changes back.

## WireFrameEDA link

Tools that tie a design to a board published by WireFrameEDA through a shared exchange folder.

| Tool | What it does | Notes |
|---|---|---|
| `wfs_wfe_link_status` | Which board revision the design is linked to, and whether a newer one is out | Read-only |
| `wfs_import_wfe_snapshot` | Links the design to a board snapshot | A new revision needs `accept_change` after you see its impact |
| `wfs_plan_enclosure` | Plans an enclosure around the board: box, standoffs, openings, lid | Changes nothing; run its commands as one `batch` |
| `wfs_generate_models` | Draws the 3D models the BOM lacks | `dry_run` first; writing needs your approval |
| `wfs_find_component_model` | Ranked models from the component library | Read-only |
| `wfs_sync_to_wfe` | Publishes the mechanical revision to WireFrameEDA | `dry_run` first; final sync needs your approval; refused while the link is stale |
| `link_events` | The exchange folder's events | Read-only |
| `link_wait` | Waits for a new snapshot, BOM or event | Up to 60 s |
| `link_lock`, `link_unlock` | Takes or releases WireFrameShape's lock on the folder | At most 10 minutes |

## For agent builders

What you need to know to write an agent for WireFrameShape.

**Resources.** `wireframeshape://design`, `wireframeshape://commands` and `wireframeshape://project/brief` can be read. Subscribe to the design or the brief for a notification when it changes; subscribing is free, reading counts.

**Camera.** The `camera` of `screenshot` is `{target, yaw, pitch, distance, fov?}` in millimetres and radians, not degrees. `yaw: 0, pitch: 0` is the front view, looking along +Y with +X to the right. `fov` 0 or missing is orthographic. To look at part of a large model, remove what is in the way, cut with `solid.box` and `inspect.section`, and shoot from the cut side with `grid: false`.

**Compact replies.** `execute` and `batch` reply in short form unless you pass `verbose: true`. No reply is larger than 24,000 bytes: a longer one is cut, stays valid JSON and says what was cut and how to ask for the rest.

**Action log.** Every command is logged with who ran it. A tool result that ran a command carries `_meta.action`; read the log with `actions.list`.

**Turns and the lease.** `edit.turn.begin {label, exclusive?, ttl_s?}` and `edit.turn.end {turn}` merge your changes into one undo step. An exclusive turn refuses other agents' changes until it ends, at `ttl_s` (default 900 s) or when your server exits. A person is never blocked.

**Revisions.** `execute`, `batch`, `set_parameter`, `save`, `undo` and `redo` take `document_id` and `expected_revision`: a call for another design, or an older state, is refused unrun.

**Scopes.** A refusal comes as data: `structuredContent.refusal` with `needs` (the scope or operation) and who can widen it. Start the bridge with `--scope` and `--allow-operations` to narrow a session; it can never widen one.

**Long calls.** A call over 60 s answers "still running" and keeps running. Use `pending`, or `cancel`, and never send it again. Set your client's timeout above 330 s.
