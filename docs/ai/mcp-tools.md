---
description: The 50 tools WireFrame's MCP bridge offers your agent in 2.1.0 — what each one does, its parameters, whether it only reads or may change the design, and whether it counts as a call.
---

# MCP Tool Reference

When your agent connects to WireFrame, the bridge offers it **50 tools**. This page describes each one as WireFrame 2.1.0 reports it. The descriptions are the ones `wf-mcp-server --tools` of 2.1.0 prints, edited lightly for this guide; the parameters and the read-only marks are the ones each tool declares to your agent when it connects. WireFrame 2.0.3 and 2.0.4 offer 33 of them — not the pipeline, `write_brief`, `write_fab_outputs` or the WireFrameShape tools; 2.0.1 and 2.0.2 offer fourteen, call `ask_penalty` `chat`, and count every call.

`wf-mcp-server --tools` prints the list as JSON and needs no WireFrame running, so it is a quick way to see what your copy has (where the bridge is: [Find the bridge](mcp-connect.md#find-the-bridge)). It prints all 50. A connected agent is offered them only while WireFrame is open and signed in — started without WireFrame, or with nobody signed in, the bridge offers none and says why.

None of them runs until you press **Allow** in WireFrame's AI panel — see [Allow it in WireFrame](mcp-connect.md#allow-it-in-wireframe). Every call to a tool the app offers counts as an MCP call, a read as much as a change, except `is_busy` and `job_status`, which only check on work already counted, and `list_design_tools` and `list_commands`, which list what is on offer. With `ask_penalty`, `run_command` and `build_blocks`, Penalty's job also uses your AI model, as it would if you had typed the request in the panel, and each tool Penalty calls in the job counts as a call too. See [How calls are counted](mcp.md#how-calls-are-counted).

## The design tools behind `call_tool`

One of the 50, `call_tool`, reaches the design tools WireFrame's own Copilot works with. Which ones are offered follows what is open — the board tools need a board, the simulation tools a simulation — and on a real project with its schematic and board open there are **more than a hundred**. They are listed by task on [Use WireFrame from your own agent](mcp.md#the-design-tools). `list_design_tools` gives the list as it stands, and one tool's full description with `name`; the resource `wireframe://tools` gives every tool's parameters. Reading the resource does not count; calling `list_design_tools` does.

A design tool that can run for minutes — `propose_layout`, `optimize_layout`, `evaluate_layouts`, `propose_placement`, `propose_floorplans`, `close_open_connections`, `analyze_current`, `analyze_thermal`, `run_simulation`, `research_layout`, `repeat_channel` — answers within `wait_s` seconds (20 unless your agent asks for up to 50) or carries on as a job, and `job_status` gives its answer when it is done.

## What reads, and what may change the design

Each tool carries MCP's hints — `readOnlyHint`, and for the tools that are not read-only, `destructiveHint` — so your agent's client can decide what to ask you before it calls one:

| Marked | Tools |
|---|---|
| **Read-only** | `read_design`, `read_guide`, `design_status`, `list_projects`, `list_commands`, `read_transcript`, `is_busy`, `list_design_tools`, `job_status` |
| **Not read-only, not destructive** | `open_project`, `new_project`, `close_project`, `stop`, `attach`, `new_session` |
| **May change the design** (destructive) | `submit_bom`, `bind_part`, `install_part`, `confirm_parts`, `submit_netlist`, `revise_design`, `submit_blocks`, `edit_schematic`, `resolve_erc`, `save_design`, `ask_penalty`, `run_command`, `confirm_all`, `update_schematic`, `build_blocks`, `place_schematic`, `update_pcb`, `call_tool` |

`ask_penalty`, `run_command` and `call_tool` are marked as changing the design because they can: what they do depends on what is asked. `/bom`, or `call_tool` with `score_board`, only reads; `/layout apply`, or `call_tool` with `apply_layout`, writes. Every one of them counts as a call, whatever it does: `call_tool` with `score_board` counts, as `call_tool` with `apply_layout` does.

While Penalty is working on a job, a call that would change the design is refused — and not counted — until the job ends; so is a write, or a second long design tool, while a long design tool runs as a job. Tools that only read still answer. See [What changes the design, and what waits](mcp.md#what-changes-the-design-and-what-waits).

## Start here

Each call counts, but an agent that reads `read_guide` before each stage and loops on `design_status` until it says done does better work for the calls it spends.

### `read_guide`

*Read-only. Counts as a call.*

How to design a board here: the way of working and what good looks like, by topic. Read start_here first and each stage's guide before that stage. With no topic it lists them.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `topic` | string | no | start_here, schematic, parts, board_and_floorplan, power_stage, decoupling, routing, signal_and_noise, thermal, manufacturing, review |

### `design_status`

*Read-only. Counts as a call.*

Is this design done? ERC, board checks, open connections, signal integrity and manufacturability in one answer, with `done` and what remains. Loop until done is true, or until what remains is the person's to decide.

No parameters.

### `read_design`

*Read-only. Counts as a call.*

The plan as it stands: every part with its binding and what blocks it, every net, the checkers' findings, the blocks and sheets. `pins` adds the real pin tables: read them before writing a netlist, because pin numbers come from the symbols, never from memory. A list of designators gives those parts' tables whole; `true` gives a long BOM's in part.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `pins` | boolean or array | no | true, or a list of designators. Default none |

### `list_design_tools`

*Read-only. Not counted: it gives the catalogue that `wireframe://tools` gives.*

The design tools call_tool can run on this project, one line each. Pass `name` for one tool's full description and arguments.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | no | A tool's name. Omit for the list |

### `job_status`

*Read-only. Not counted: it checks on work already counted.*

The answer of a long tool that outlasted its call (optimize_layout, propose_layout, close_open_connections...). Says if it is still running, else gives its result. Omit `job` for the latest. `wait_s` waits up to 50 s first.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job` | string | no | The id the call gave, e.g. "j3" |
| `wait_s` | integer | no | Seconds to wait first. Default 0 |

## Follow the pipeline

The design goes through stages — brief, architecture, parts, netlist, schematic, board, placement, routing, verification, mechanical, release — and each ends at a gate the engines judge. These tools say where the design stands, open and close a stage, send a finding to the stage that owns it, and put a stage back.

### `pipeline_status`

*Read-only. Counts as a call.*

Where this design stands, stage by stage: brief, architecture, parts, netlist, schematic, board, placement, routing, verification, mechanical, release. Each stage's gate is judged by the engines' own checks (the BOM's bindings, the netlist validator, ERC, the board checks, design_status, the WireFrameShape link), never by what anyone says. Returns the stage the design is at, every gate's items with the numbers seen, and the next step.

### `read_skill`

*Read-only. Counts as a call.*

A pipeline stage's skill: who writes in the stage, the tools that writer uses, its budget, the gate that ends it, and how to do it well, with the guides it includes. With no stage it lists them in the pipeline's order. Read a stage's skill before you begin the stage.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `stage` | string | no | brief, architecture, parts, netlist, schematic, board, placement, routing, verification, mechanical or release |

### `pipeline_begin`

*Changes the pipeline's record, not the design. Counts as a call.*

Enter a pipeline stage before working in it. Every earlier stage's gate must pass (going back to rework one is always allowed); one stage is open at a time. Returns the stage's envelope: its writer, goal, inputs, the tools it allows, its budget, its gate as it stands and the change requests it owns. The record is kept with the project's plan; it changes no design.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `stage` | string | yes | The stage: brief, architecture, parts, netlist, schematic, board, placement, routing, verification, mechanical or release |

### `pipeline_finish`

*Changes the pipeline's record, not the design. Counts as a call.*

Leave the open stage. Its gate is judged now by the engines: when it passes and no change request of error severity it owns is open, the stage is committed and the next one may begin; otherwise it stays open and the answer lists what fails.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `stage` | string | yes | The open stage |

### `pipeline_request_change`

*Changes the pipeline's record, not the design. Counts as a call.*

Send a finding to the stage that owns it (verification does this; so does any stage that finds a fault upstream): {stage, item, change, reason, severity error|warning}. Or close one, from its own stage once fixed or from verification on a re-check: {close: id, note}. After three rounds a request goes to the person.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `change` | string | no | What should change |
| `close` | string | no | The id of a request to close, e.g. cr-3 |
| `item` | string | no | The part, net or feature, e.g. U1, VBUS, the lid |
| `note` | string | no | How it was fixed, when closing |
| `reason` | string | no | Why, with the number that shows it |
| `severity` | string | no | error or warning |
| `stage` | string | no | The stage that owns the item |

### `pipeline_rollback`

*Changes the design. Counts as a call.*

Put a stage back to how the project stood when it began. pipeline_begin saves the sheets, boards, project file and plan as a writer stage begins; this restores them, removes the sheets and boards made since, opens the project again, and records the visit as rolled back (its history is kept). For a stage whose work went wrong: begin it again afterwards. Every change made since that stage began is undone, later stages' too. Counted.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `reason` | string | no | Why, for the record: what went wrong |
| `stage` | string | yes | The stage to put back |

## Choose the project

Every other tool works on the active project. Listing, opening and closing projects count as calls too; a new project is also written to disk. `close_project` never discards anything: it refuses while any sheet or board of the project has unsaved changes, and names them.

### `list_projects`

*Read-only. Counts as a call.*

The projects open in WireFrame, the active one marked: every other tool works on that one. With `folder`, also the WireFrame projects (.prjxml) under it, three levels deep.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | no | An absolute folder to look in. Omit for the open projects only |

### `open_project`

*Changes which project is active, not a design. Counts as a call.*

Open a WireFrame project and make it the active one, the project every other tool works on. `path` is its .prjxml, or a folder holding exactly one. A project already open only becomes active. Its sheets and board open with it.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | Absolute path to the .prjxml, or to its folder |

### `new_project`

*Writes a new, empty project to disk. Counts as a call.*

Create an empty WireFrame project at `<folder>/<name>/<name>.prjxml` and make it the active one, ready for submit_bom. Refused when that folder already holds a project: open_project it instead. **This writes to disk.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | yes | Absolute path of the folder the project's own folder goes in |
| `name` | string | yes | The project's name: letters, digits, spaces, - and _ |

### `close_project`

*Changes which project is active, not a design. Counts as a call; refused, and not counted, while the project has unsaved changes.*

Close an open project, the active one unless `path` names another. Refused while any of its sheets or boards has unsaved changes: call save_design first, or leave it to the person. Nothing is ever discarded, and the plan stays with the project for when it is opened again.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | no | The .prjxml of an open project. Omit for the active one |

## Write the design yourself

Your agent's own work: the BOM, the bindings, the wiring, the blocks and sheets, and the push to the board. Each one counts as a call.

### `write_brief`

*Changes the design. Counts as a call.*

Write the design's brief (`requirement`) and, or, its architecture (`summary`) on their own, without a BOM. The requirement is what every later stage and the Verifier check the board against: numbered lines, `MUST:` for what the board must meet (with numbers and units, every connector with its edge), `ASSUMED:` for what was decided for the person, `OPEN:` for what is not. The summary is the blocks, rails, interfaces and deciding parts. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `requirement` | string | no | The brief, as numbered MUST / ASSUMED / OPEN lines |
| `summary` | string | no | The architecture: blocks, rails with currents, interfaces, deciding parts |

### `submit_bom`

*Changes the design. Counts as a call.*

Write the BOM yourself. Replaces the plan's parts and clears its wiring and blocks. Held to the same checks as any BOM, then every row is matched to the library; the answer says what bound and what blocks each row that did not. One physical part per row: a quantity above 1 is split. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `components` | array | yes | The parts |
| `requirement` | string | no | What the board must do, for the checks and later readers |
| `summary` | string | no | One line on the design |

### `bind_part`

*Changes the design. Counts as a call.*

Bind one BOM row to exactly the symbol and footprint you chose, overruling the matcher. `symbol` is a name in a loaded library, `symbol_file` an absolute path to a .kicad_sym to import. `footprint` is a footprint name, a standard land such as "0805 (SMD Passive)", or a wire pad in any size such as "SolderWirePad_1x01_SMD_3.5x4.5mm" ("SolderWirePad_1x01_THT_3.5x4.5mm_D1.7mm" with a plated hole for the wire); those two are made if they are not there yet. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `footprint` | string | no | Library footprint name |
| `id` | string | yes | The row's designator |
| `symbol` | string | no | Library symbol name |
| `symbol_file` | string | no | Absolute path to a .kicad_sym |

### `install_part`

*Changes the design. Counts as a call.*

Get a part the library does not hold yet, into this project's library. With `ids`: the part number those BOM rows name, as sold, from WireFrame's published library and then LCSC, bound to those rows. With `draft`: the id of a part draft_part drafted; bind it afterwards with bind_part. Calls no model. **This writes to the design and to disk.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `draft` | string | no | A draft's id from draft_part |
| `ids` | array | no | BOM rows to install for; rows naming one part share it |

### `confirm_parts`

*Changes the design. Counts as a call.*

Accept parts you have checked. Only a row that passes the checks can be confirmed. A confirmed row is protected from Penalty's work, and the record says you confirmed it, not a person. Rows sharing one symbol and footprint are confirmed together. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ids` | array | yes | Designators |

### `submit_netlist`

*Changes the design. Counts as a call.*

Write the wiring yourself, against the parts now bound. A part you leave out of every net is left unwired rather than refused. The answer carries the checkers' findings. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `netlist` | array | yes | The nets |
| `summary` | string | no | One line on the design |

### `revise_design`

*Changes the design. Counts as a call.*

Change only what you name; every other row keeps its binding and confirmation and only the blocks you touch are redrawn. Use it instead of resubmitting. `set_components`: rows by `id` with only the fields that change (name, type, role, value, package, rationale, pin_count, quantity, block); a new id adds a part. `remove_components`: ids. `set_nets`: nets by `name` with all their `pins`. `remove_nets`: names. A part that loses its binding is reported, not fetched for you. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `remove_components` | array | no | Designators to remove |
| `remove_nets` | array | no | Net names to remove |
| `set_components` | array | no | Rows by `id` with only the fields that change: name, type, role, value, package, rationale, pin_count, quantity, block. A new id adds a part |
| `set_nets` | array | no | Nets by `name`, each with all its `pins` |
| `summary` | string | no | What this revision does |

### `submit_blocks`

*Changes the design. Counts as a call.*

Split the parts into blocks and pages yourself, and draw the sheets. Every physical part in exactly one block, every block on exactly one page. Leave out `sheets` for one page per block. **This writes to the design and to disk.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `blocks` | array | yes | The blocks; every physical part in exactly one |
| `build` | boolean | no | Draw the sheets now. Default true |
| `sheets` | array | no | The pages; every block on exactly one. Leave out for one page per block |

### `edit_schematic`

*Changes the design. Counts as a call.*

Change the drawn schematic directly, as one undo step. `edits` are the ops call_tool preview_edit takes: add_component, remove_component, connect, disconnect, set_value. Checked here against the design: a change that introduces an error is refused. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `edits` | array | yes | The changes — `add_component`, `remove_component`, `connect`, `disconnect`, `set_value`, the ops `preview_edit` takes |
| `reason` | string | yes | One sentence, kept in the chat for the person |
| `sheet` | string | no | Which sheet, by name. Default: the one that holds these parts |

### `update_schematic`

*Changes the design. Counts as a call.*

Draw the planned design onto the schematic sheets, or update them after a revision. Reports the blocker instead when something is in the way. **This writes to the design.**

No parameters.

### `place_schematic`

*Changes the design. Counts as a call; with `review_only` it changes nothing, and still counts.*

Place the parts on the sheets, marking anything still unresolved on the canvas rather than refusing. With `review_only` it reports what can be drawn and what waits, and changes nothing.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `review_only` | boolean | no | Report without placing. Default false |

### `resolve_erc`

*Changes the design. Counts as a call.*

Act on what call_tool run_erc found, by its #numbers. `fix`: WireFrame's own fixes (No-Connect on a pin meant to stay open, PWR_FLAG on a rail fed from a connector, a dangling wire). `exclude`: items the design means, kept with `why`. Answers the ERC totals after. **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `exclude` | array | no | ERC item numbers the design means, kept with `why` |
| `fix` | array | no | ERC item numbers for WireFrame's own fixes |
| `why` | string | no | Why these are right |

### `update_pcb`

*Changes the design. Counts as a call.*

Push the schematic's netlist onto the PCB and save it — footprints and nets are overwritten. Run this before any /layout, and again after the schematic changes. **This writes to the design and to disk.**

No parameters.

### `save_design`

*Changes the design. Counts as a call.*

Write every open sheet and board to disk. An applied layout and an edited sheet stay in the window until this runs. **This writes to disk.**

No parameters.

### `write_fab_outputs`

*Writes the fab files to the project's folder, not the design. Counts as a call.*

Write what a fab and an assembler need, from the board as it is: Gerbers, drill, BOM, pick-and-place and the assembly drawing, into the project's fab/ folder, with a record of the board they were made from. An edit to the board after this makes them stale, and the pipeline's release gate says so. Saves the board first when it has unsaved edits. Run check_manufacturing first: outputs of a board the fab cannot build are not a release.

## Work with WireFrameShape

WireFrameShape, the mechanical side, and WireFrame meet in the project's exchange folder: the board and its BOM go out, the case's brief and models come back, and requests go to the design meeting. A change to the design from WireFrameShape waits for your yes (`approved`).

### `wfe_wfs_link_status`

*Read-only. Counts as a call.*

Where this board stands with WireFrameShape (WFS), the mechanical app that builds its enclosure. Says whether the board as it is now has been published to the exchange folder, whether WFS's newest mechanical result was built on it or is stale, its checks, the recent events of both apps, and the next step.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |

### `wfe_export_snapshot`

*Writes to the exchange folder, not the design. Counts as a call.*

Publish the open board for WFS: board/<board_id>/r<n>.json in WFS's contract (millimetres, right-handed, Z up; the outline, every part with its height, the connectors that reach the edge, mounting holes and keep-outs; hashed), then the event announcing it. An unchanged board writes nothing. It writes files outside the design, so it needs `approved: true` once the person agreed; without it, or with `dry_run: true`, it only says what it would write. It takes WFE's own lock (locks/wfe.json) while it writes and releases it, and is refused, with who holds it and until when, while WFS holds its lock. Changes no design.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `approved` | boolean | no | The person agreed to these files being written |
| `dry_run` | boolean | no | Check and report only; write nothing |
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |
| `owner` | string | no | Only when you hold a wfe_link_lock taken under another name: that name. Default: this client's name, as wfe_link_lock takes it |

### `wfe_export_bom`

*Writes to the exchange folder, not the design. Counts as a call.*

Publish the board's BOM for WFS beside its newest snapshot: bom/<board_id>/r<n>.json, one line per footprint with the package's numbers read off its name (chip, soic, pin header, radial cap, round LED, else a box the size of its courtyard). A line whose parts have no 3D model of their own asks WFS to draw one (wfs_generate_models). Publish the snapshot first. Needs `approved: true`, like the snapshot, and takes and releases WFE's own lock the same way; changes no design.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `approved` | boolean | no | The person agreed to the BOM being written |
| `dry_run` | boolean | no | Check and report only; write nothing |
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |
| `owner` | string | no | Only when you hold a wfe_link_lock taken under another name: that name. Default: this client's name, as wfe_link_lock takes it |

### `wfe_import_board_brief`

*Changes the design once `approved` is true; without it, it shows what it would do and changes nothing. Counts as a call either way.*

Take WireFrameShape's board brief (contract 1.4: the case's outline DXF with its hash, the board's thickness, mounting holes, cut-outs, the parts the case fixes, height limits, keep-outs, the bus and its pinout, what the electronics may choose, the open questions) into this project's board shape. The DXF is read as Import CAD Outline reads it and the brief's own edits go through edit_board_shape, all checked before anything is written. Without `approved: true` it shows the shape it would set and the electronics' MUST / ASSUMED / OPEN lines, and changes nothing (not counted). With it, it sets the shape (one counted write). Positions arrive in WireFrame's board frame (+Y down). The project's mechanical/link/brief folder holds briefs as WireFrameShape writes them, brief/<board>/<revision>.json (each revision of each board), or flat files.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `approved` | boolean | no | The person agreed to the board shape being set from this brief |
| `board` | string | no | A board_id: with no `path`, import the newest revision of this board from the project's mechanical/link/brief |
| `path` | string | no | The brief's JSON file, its outline DXF beside it: relative to the open project (mechanical/link/brief/<board>/<revision>.json) or whole. Leave it out to take the newest revision of the board `board` names, of the board the project already follows, or of the only board there is |

### `wfe_read_mechanical_result`

*Read-only. Counts as a call.*

WFS's mechanical result for this board: the enclosure's bodies, its cut-out for each connector and standoff for each hole, the board-to-enclosure transform, the checks, the clearance report, and each exported file (STEP) with its hash checked. The newest unless `wfs_revision` names one.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |
| `wfs_revision` | integer | no | Which result. Omit for the newest |

### `wfe_adopt_models`

*Changes the design once `approved` is true (and not a `dry_run`); otherwise it lists what it would link and changes nothing. Counts as a call either way.*

Take in the 3D models WFS drew for this board's BOM: each file checked against its hash, copied into the project's mechanical/models/, and set as the model of the parts it was drawn for, so they have a height and show in the 3D view. A part with a model of its own keeps it unless `keys` names its line. Without `approved: true` it only lists what it would link. **This writes to the design.** (one undo step). Publish the snapshot again after.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `approved` | boolean | no | The person agreed to these models |
| `dry_run` | boolean | no | List only; change nothing |
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |
| `keys` | array | no | Only these BOM lines. Omit for every line WFS drew |

### `wfe_file_meeting_request`

*Files the request once `approved` is true; without it, it shows what it would file and changes nothing. Counts as a call either way.*

File a request for WireFrameShape's design meeting (contract 1.5): the questions only WFS can answer, each with the evidence behind it, on the brief imported into this project (wfe_import_board_brief). WireFrameEDA fills in the board, the brief's revision and hash, the design revision and the time. When WFS declares it reads 1.5 (readers/wfs.json), it writes requests/<request_id>.json and then the event announcing it, and WFS puts the items on its next meeting's agenda; otherwise it writes nothing to the shared folder, keeps the request in its own wfe/requests/ and answers with the items in the form WFS's meeting.agenda {add} takes. A request is never rewritten: a correction is a new request with `supersedes`. Without `approved: true` it checks the request and shows what it would write, and writes nothing (not counted). With it, it writes (one counted write); WFS's lock refuses it.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `approved` | boolean | no | The person agreed to this request being filed |
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |
| `items` | array | yes | The questions, 1 to 64 |
| `owner` | string | no | Only when you hold a wfe_link_lock taken under another name: that name. Default: this client's name, as wfe_link_lock takes it |
| `request_id` | string | no | wfe-<lower case letters, digits and dashes>, at most 64 characters. Leave it out to have it made from the title and the date |
| `supersedes` | string | no | The earlier request this one corrects (its request_id) |
| `title` | string | yes | What the request is about, 1 to 200 characters. Names the request when `request_id` is left out: wfe-<title>-<date> |

### `wfe_link_lock`

*Writes a lock file in the exchange folder, not the design. Counts as a call.*

Take WireFrameEDA's advisory lock on the exchange folder (locks/wfe.json, contract 1.3) for `ttl_s` seconds (at most 600; take it again to renew): WFS then refuses to import a revision, draw models or publish a result, and says who holds it and until when. Refused while WFS holds its own lock, or another owner holds this one. Release it with wfe_link_unlock. Writes one small file outside the design.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |
| `owner` | string | no | Who holds it: a person, an agent or a process, 1 to 128 characters |
| `ttl_s` | integer | no | How long it holds, in seconds. Default 300 |

### `wfe_link_unlock`

*Writes a lock file in the exchange folder, not the design. Counts as a call.*

Release WireFrameEDA's lock on the exchange folder (removes locks/wfe.json). Says whether there was one.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | no | The exchange folder, an absolute path. Default <project>/mechanical/link, which WFS's wfs_* tools are then given as `folder` |

## Hand a job to Penalty

Penalty is WireFrame's own agent. `ask_penalty`, `run_command` and `build_blocks` wait for the job to finish — up to half an hour — before they answer. A job still running after that answers that it is still running, and nothing is lost: poll `is_busy`, then `read_transcript`.

### `ask_penalty`

*Changes the design. Counts as a call; the job also uses your AI model, as it would in the panel.*

Give Penalty, WireFrame's built-in co-pilot, one bounded job. You decide the design; Penalty does what you hand it: find candidates for a part, draft a symbol from a datasheet, review what you wrote, answer something it asked. The answer ends with what WireFrame measured it changing. Its report is a claim: check it against that. Uses your AI model. Blocks until the job is done.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `task` | string | yes | The job, in plain language, naming what it may touch |

### `run_command`

*Changes the design. Counts as a call; the job also uses your AI model, as it would in the panel.*

Have Penalty run one of WireFrame's slash commands. The ones a design uses: `/layout [place,route|fresh reseed|fix|apply|discard|check]` lays the PCB out and nothing changes until `apply`; `/board <describe it>` sets the shape; `/fix <REF> <what is wrong>` repairs one part; `/missing` lists parts with no symbol; `/bom`, `/nets`, `/findings`, `/review` read the design; `/topology` weighs one board against a stack; `/erc review` sorts real faults from intended ones. Call list_commands for the rest. Blocks until the command is done.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `command` | string | yes | The whole command, e.g. "/layout fresh reseed" |

### `list_commands`

*Read-only. Not counted: it lists the commands on offer.*

Every slash command Penalty offers right now, with what it does. Cheap, no model call — read it before guessing a command.

No parameters.

### `build_blocks`

*Changes the design. Counts as a call; the job also uses your AI model, as it would in the panel.*

Have Penalty group the design into blocks and build the sheets from them. Uses your AI model; to decide the grouping yourself use submit_blocks. `stage` is "group" (propose the grouping) or "build" (draw the sheets). **This writes to the design.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `stage` | string | yes | "group" or "build" |

### `confirm_all`

*Changes the design. Counts as a call.*

Accept everything Penalty is currently offering, unseen. Prefer confirm_parts, which names what you checked. **This writes to the design** — every change is one undo step, attributed to this client in the project's ledger.

No parameters.

## Follow and steer a job

None of these changes the design, and none counts.

### `read_transcript`

*Read-only. Counts as a call.*

The conversation so far, newest last. Use it after a job timed out, or to see what Penalty did and why.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `last` | integer | no | Only the last N messages. Omit for all |

### `is_busy`

*Read-only. Not counted: it checks on work already counted.*

Whether Penalty or the library match is still working. Poll this instead of guessing when a call reported that it was still running.

No parameters.

### `stop`

*Changes nothing in the design. Counts as a call.*

Cancel what Penalty is doing, or the long tool running as a job. A layout that has not been applied changes nothing on the board.

No parameters.

### `attach`

*Changes nothing in the design. Counts as a call.*

Put files in front of Penalty for the NEXT job — a datasheet PDF, a pinout image, a reference project. Paths on this machine.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `paths` | array | yes | Absolute paths |

### `new_session`

*Changes nothing in the design. Counts as a call.*

Start a fresh conversation with Penalty, keeping the planned BOM. Use it when the chat has grown long and Penalty is repeating itself; the design is not lost.

No parameters.

## Call a design tool

### `call_tool`

*May change the design, depending on the design tool it names. Counts as a call, whichever tool it names.*

Call one of WireFrame's design tools by name, with JSON arguments: the board, library, datasheet, layout, simulation and power engines Penalty uses. You choose and sequence them. list_design_tools shows what this project offers. Writes under names like apply_, edit_ and set_ land on the design. Their descriptions were written for Penalty: where one says to ask the person first, the decision is yours.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `arguments` | object | no | Its arguments. Omit for none |
| `name` | string | yes | The tool's name, e.g. "score_board" |
| `wait_s` | integer | no | A long tool waits this long (up to 50 s, default 20), then continues as a job: see job_status |

A design tool opens what it reads: if no sheet or no board of the project is open, `call_tool` opens them before it runs. It reaches only the tools `list_design_tools` lists for the open project; a name that is not one of them is refused, nothing runs, and the call is given back — the answer ends "No call was counted."

## See also

- [Use WireFrame from your own agent](mcp.md) — the design tools by task, and how calls are counted
- [Connect Claude, Codex, Cursor or another agent](mcp-connect.md)
- [What waits for your approval](approvals.md)
- [Copilot commands](commands.md) — what `run_command` can run
