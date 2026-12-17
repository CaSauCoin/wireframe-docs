---
description: "Agent chat is a side panel where you talk to a coding agent you already use (Claude Code, Codex, Google Antigravity, OpenCode, Grok Build and others), or to a model behind an OpenAI-compatible or Anthropic-compatible endpoint you choose."
---

# Agent chat

Agent chat is a side panel where you talk to a coding agent you already use (Claude Code,
Codex, Google Antigravity, OpenCode, Grok Build and others), or to a model behind an
OpenAI-compatible or Anthropic-compatible endpoint you choose (Ollama or LM Studio on your
computer, OpenAI, Anthropic, any other URL), and have it work on the design that's open. A
coding agent runs on your computer under **your own account** with that agent: WireFrameShape
doesn't sell or proxy a model and needs no key for it. An endpoint's key, if it needs one, goes
into your system keychain, never into WireFrameShape's settings.

Desktop app only.

## Turning it on and off

AI needs no plan (ADR 0013): the
master switch in Preferences is the only gate, and Penalty runs on your own provider key. Turned
off, WireFrameShape shows nothing of it (no AI button, no panel, no menu entry).

Everything about it is on one page: **Preferences → Penalty**.

- **Show AI features** (on by default) is the master switch. Turned off, WireFrameShape shows nothing
  of it: no AI button, no shortcut, no menu entry, no panel, and nothing is looked for or
  started. The page stays, so you can turn it back on.
- **Show Penalty button in application bar** (on by default): the **Penalty** icon in the application bar
  row, which stays there however wide the window is. Turn it off to keep only the shortcut and
  the menu entry.
- **Connect the last-used agent when WireFrameShape starts** (off by default): each launch starts
  the agent you connected last (the default one if you never connected), in the background,
  once WireFrameShape has looked for the installed agents. The panel's header shows **Starting…**,
  then **Ready**, or **Connection failed** with **Retry** in place of **Connect** (the agent is
  missing, could not start, or ended while starting); the conversation says why. A design
  opened in place of the empty one WireFrameShape starts with keeps the agent connected, as long
  as nothing was asked in that empty design's chat.
- **Open Penalty panel when WireFrameShape starts** (off by default): the panel (or its own
  window) is shown at each launch.
- **Keep one chat across design tabs** (off by default, under **Preferences → Penalty → Panel**): keep the same
  Penalty conversation and connection when switching tabs, opening linked sub-assemblies, or editing in
  place; tools always act on the active tab in front.

Neither applies when WireFrameShape is started with `--control` for automation.

With AI features on, the panel opens from:

- the **Penalty** icon in the application bar;
- **Ctrl+Shift+A** (Cmd+Shift+A on a Mac), which also works from the chat's own text box;
- **View settings** (the last button of the navigation bar under the view) → **Agent chat**.

Nothing runs until you need it: WireFrameShape looks for installed agents (a quick `--version`
each, in the background) when the panel or the AI page first opens, and starts an agent only
when you send a message or press **Connect** (or at launch, when you turned that on above).

## The panel

The header is described below (**The header**). There is no Connect button: sending a message
connects, and **Retry** shows only after a connection that failed. The agent's own menu (the
agent this conversation uses, switching to another, **Add agent…**, **Find installed agents**,
**Disconnect** while one runs, and **AI settings…**) is among the agent's controls, which **⋯**
(More) shows; with Penalty alone there is nothing to choose and no menu. The list of agents and
what to install shows only when there is no agent to use. Ctrl/Cmd+V pastes text, pictures and
copied files; with the panel clicked but the box not focused, pasted text goes to the end of the
box.

Penalty uses the shared panel layout. Narrow panels keep the conversation above
the composer. A wide floating panel places the conversation beside the provider
controls and composer when both columns have enough width. The conversation,
unsent draft and scroll state stay with the same Penalty when its placement
changes. The shared header reports the agent state and pending approvals.
Penalty’s own native window keeps its existing layout.

Penalty fills the available side height. The compass and navigation bar use the
remaining viewport space. Clicks and scrolling over the panel stay in the chat.

A new chat shows a short introduction at the bottom of the conversation, just above the message
box, ending with the hint to type a request there (#11256).

After clicking in Penalty, keyboard input stays in the chat, including when selecting text
in an answer. Copy, Cut and Paste do not also operate on selected CAD geometry. Moving the
pointer back over the model does not change this: click outside Penalty to return the
keyboard to CAD. Closing or minimising the panel also releases it.

To select more of the conversation than fits in the panel, drag the selection to its top or
bottom edge and hold it there: the conversation scrolls, faster the further past the edge you
go, and the selection grows with it. It stays when its start scrolls out of view, and Copy takes
all of it.

In Penalty, outside the message box, Ctrl+A (Cmd+A on macOS) selects the whole conversation:
every prompt and answer, including those scrolled out of view, but not thoughts, tool cards, plans or
notices. Ctrl+C then copies them in order as plain text, each under who wrote it. Esc or a
click ends the selection; in the message box Ctrl+A selects only the draft.

- **Docking:** on the left, Penalty is the first panel, before vertical history and the browser.
  The drag highlight shows the actual destination bounds. Drag the panel's header (the dotted grip and the title) to the other half of the
  window and let go. The side it would land on lights up while you drag. You can also pick
  **Left** or **Right** under Preferences → Penalty → Panel. WireFrameShape remembers the side.
- **Width:** drag the panel's inner edge. WireFrameShape remembers it.
- **Its own window:** the pop-out button in the header (a window with an arrow) moves the chat
  into a window of its own, named after the design, which you can move anywhere, including
  another screen. The window's own close button closes the chat, which opens there again next
  time; **Dock** (the same place in its header) puts it back in the side panel. You can also
  pick **Own window** under Preferences → Penalty → Panel. WireFrameShape remembers where the window
  was and how big.
- **Minimise** (the line in the header) folds the panel into a small floating strip (a side strip in the docked layout) that keeps the chat
  icon, the agent's state, and a count of anything waiting for your answer. Click the icon to
  unfold it. **Close** (×) hides the panel. Neither stops the agent; **Stop** does.
- **The header** shows Penalty's face, the agent's name with a chevron, **+** (New conversation)
  and **⋯** (More), and under them a status line: a dot for the state (green ready, blue working,
  amber when something needs you, red failed), then where the agent runs (the endpoint's host or
  the program's version) and the model, and the state; for Penalty only the state, as WireFrame
  names nothing under Penalty. The name opens the
  **conversations** of this design: a search box, **New conversation**, and the list, newest
  first, with how long ago each was last used; click one to open it, right-click it for **Delete
  conversation**. While a message is being answered the others are greyed out: switching would
  stop it. **⋯** has **Agent and model** (shows or hides the agent's own controls below the
  status line; a click on the status line does the same), the permission choices (Ask / Edits /
  All), **Export conversation as Markdown…**, **Copy conversation as Markdown**, **Disconnect**
  while the agent runs (or **Retry** after a connection that failed), and **AI settings…**.
  Popovers close on Esc, a second click or a click outside.
- **The agent switcher** among the agent's controls picks the agent for this conversation; switching stops
  the one running. When an ACP agent reports **configuration options** (including OpenCode V2),
  a compact inline strip below it shows the agent's model, reasoning effort, mode, and any other
  supported select options, wrapping when space is tight. Hover a selector for its full label and
  description. Their names and choices come from the agent: not every model offers adjustable
  reasoning effort. Changing the model can change or remove the effort choices. A selection is
  shown as applied only after the agent reports it; a rejected change leaves the confirmed
  selection in place and shows an error.
- **Older agents and API endpoints** keep their model and mode drop-downs when they report those
  choices (an ACP agent's legacy model/mode lists, or an endpoint's `/models`). WireFrameShape remembers
  the last model choice for each agent and puts it back on the next session when still available.
  An endpoint's agent also keeps it as its default model. An agent that reports no choices shows
  no drop-down. When these model lists include more than one provider (Hermes and OpenCode name
  each model `Provider · model`, or say `Provider: …` in its description), the picker groups the
  models under their providers, each a header with the count of its models that a click folds or
  opens: the provider of the model in use starts open and the others folded, a search opens every
  provider with a match, and a provider folded by hand stays folded until the picker closes. Models
  with no provider named are listed under *Other*. An endpoint whose listing names its models
  `Vendor: Model` under ids `vendor/model` (OpenRouter) is grouped by vendor the same way; its rows
  read the model's name, and the id stays in the tooltip and in the search.
- **Picking a model.** Every model picker opens on a search box over the list the agent or endpoint
  gave at this connection: WireFrameShape has no list of its own. The search covers ids, names and
  descriptions, and Enter takes the exact match or the first one shown. A model that isn't listed
  can be typed: **Use custom: …** takes what is in the box, for an endpoint, an ACP agent with a
  model option, or an older agent that listed models. An endpoint takes it as it is and keeps it as
  its default model. An agent may refuse it: its model stays as it was and the chat says why. Only
  an endpoint keeps a typed model for the next session; an agent gets it back only if it then
  lists it. An endpoint that can't list its models (it has no such address, or refuses the key)
  still shows its configured model, and the popup says why there are no others.
- **Reasoning effort is not permissions.** The agent's thinking setting does not change
  WireFrameShape's Ask / Edits / All approval policy. Reasoning options belong to the current session;
  changing them here does not rewrite OpenCode's configuration or another OpenCode session.

Your messages are light blocks at the right, as wide as their words; Penalty's replies are plain
text across the panel, its face and name on the first reply of each turn only. Hold the pointer on
a message for its icons: **Copy** (a reply's turn copies as the agent wrote it, in Markdown), and on
the last message **Edit and send again** (back into the box) or, on its reply, **Regenerate** (sent
again for a new answer), offered while nothing runs and the turn left no changes to undo. A failed
last message offers **Try again**. Right-click a message for **Copy selection** (when text is
selected), **Copy** (as it reads), **Copy as Markdown** (a reply) and **Select all** (then Ctrl+C).
Text selects by dragging, inside and across messages. Replies show as they arrive; scrolled up,
the conversation stays put and a round button jumps to the latest. Consecutive tool calls share
an activity group: click a row to inspect its output; failed calls have an error tint. Approval
cards retain the agent’s permission choices, and WireFrameShape’s own approvals offer Deny, Always
allow and Allow once. The permission choices in **⋯** (More) use the same Ask / Edits / All policy as
Preferences, for the selected agent, and shows the actual changes used against the configured
turn limit. Queue, Send now and Stop keep their existing behavior. The composer is one rounded
box: the text, then a row with the paper clip (files), the **View**, **Selection** and **@ Pick**
chips, and **Send**, which turns into **Stop** only while a message is being answered. **Enter**
sends and **Shift+Enter** starts a new line.

**Memory.** ADR 0033. The **Memory** button in the panel's header (a count on its corner shows the facts an agent wrote in this design's memory since you last looked, "9+" above nine) replaces the conversation with the design's memory: **This design**, **Product** and **Me**, each with the number of facts in force, and a search over subject, text, reason and links. The last handover and what changed since it come first, then the facts in groups (open items and decisions open, the rest folded). A row opens the fact: who wrote it and when, why, what it replaced, and the other facts on the same subject. **Edit**, **Pin** and **Close** (an open item) write through the same commands an agent's call takes (`memory.supersede`, `memory.close`), so a connected agent re-reads the brief; **Add** writes a fact of your own. **Forget…** asks first, on the page, and only a person may take it: an agent's press is refused. A forgotten fact leaves the page and the brief but its line stays in the file. The page reads the memory files on a background thread and never waits for them; it reads again when the design, its file or the memory changes.

**Tokens.** With an API endpoint or ACP agent that reports what it used, one quiet line under the
composer counts the conversation's tokens: what went in (everything sent to the model, the prompt
cache included) and what came out (the answer and the model's reasoning), and, billed to the
WireFrame account, its charge and the credits left. Counts above 9,999 read in thousands or
millions. The tooltip has every digit, per message and per conversation, and what the endpoint's
prompt cache read and wrote. The counts are the endpoint's own (`usage`: `input_tokens`,
`output_tokens`, `cache_creation_input_tokens` and `cache_read_input_tokens` for Anthropic-compatible
endpoints; `prompt_tokens`, `completion_tokens` and `prompt_tokens_details.cached_tokens` for
OpenAI-compatible ones, which report no cache writes). An ACP agent may report a whole turn's
tokens with its answer (`usage` of `session/prompt`, not yet a fixed part of ACP: `inputTokens`,
which holds `cachedReadTokens` and `cachedWriteTokens`, and `outputTokens` and `thoughtTokens`,
which count as output); Google Antigravity (`agy acp`) does, most ACP agents do not, and then no
line shows. **New chat** and a new connection start them again.

## Files and pictures

A message can carry up to eight files, to show the agent what you mean: a concept picture, a
sketch, a brief, a part to fit around.

- The **paper clip** in the message box has **Choose a file…** (a file dialog for the types below) and **Paste a
  picture** (the picture on the clipboard).
- **Drop files on the chat.** Files dropped on the panel (or its folded strip) attach to the
  next message, and the app doesn't open them too. While files are dragged over the chat, it says
  so. The window gives no position while something is dragged, so the drop is the chat's when the
  pointer was last seen over the chat; **+** always works.
- The files show as chips above the text box: a picture's thumbnail, the name, and × to take the
  file off. A picture is read off the window thread, so a large one never stops the window: its
  chip shows a spinner meanwhile, and **Send** waits for it. **Send** sends files with no text.
- **Pictures** (PNG, JPEG, GIF, WebP) go to the agent as they are when they are at most 2048 px
  on the long side and 3.75 MB (a picture's base64 then stays under 5 MB, so eight still fit in a
  prompt). Otherwise they are scaled down to 2048 px and re-encoded: as PNG when that fits, as
  JPEG when the picture has no transparency, halved until it fits; a GIF goes as its first frame.
  BMP and TIFF go as PNG. HEIC can't be read: export it as JPEG or PNG first. An agent that takes
  no pictures gets none, and the message says which were left out.
- **Text files** (UTF-8, up to 256 KB: Markdown, plain text, JSON, CSV, YAML, TOML, XML, SVG…)
  go in the message's text, whole as far as the message's 100,000-character cap allows: past it
  a file is cut (and says how much is missing) or named only.
- **CAD files** (STEP, IGES, FreeCAD, Rhino, STL, 3MF, OBJ, glTF) are imported into the design
  at once, as components of their own. A file joins the message once its import is in (its chip
  shows a spinner meanwhile, and **Send** waits), and the message tells the agent it was added; a
  failed import says why and the agent is told nothing of it. Taking a part's chip off the message
  leaves the part in the design (Undo removes it).
- Every file is named in the message. In the conversation the attached pictures show under it as
  thumbnails (hold the pointer over one for a bigger preview, click it to open the viewer, where
  the file's name is shown and ‹ › step through the message's pictures, together with the picture
  of the view); the other files are listed by name. Pictures in any of the formats above are
  decoded in the background, with a spinner until they are in. A photo stored turned by its EXIF
  orientation is attached upright: its chip and size are the turned picture's, and it is sent as
  upright pixels. A file that can't be attached says why.

Files stay with their message: one queued while the agent works keeps its files, and one sent
again after a sign-in sends them again. When several queued messages go as one prompt, their
files go with it, at most eight; the rest are named in the chat and not sent. **New chat**
clears the files waiting on the chips too.

## Typing while the agent works

Each design tab has its own conversation, agent session, draft, attachments and queued messages.
A new tab starts with an empty chat and a session of its own; a sign-in the chat confirmed in one
tab still counts in the others, so a new tab doesn't mark the agent as signed out. Switching away stops the current turn and keeps its
completed changes in that design's undo history. Returning restores the conversation; queued
messages wait for **Send**. Closing a design closes its conversation.

Conversations are kept across restarts, per design: each is saved when a message's turn ends and
before a new one starts, in WireFrameShape's data folder (`assistant/conversations`, one folder per
design file; designs not saved yet share one), never beside your design. Pictures, picks and open
questions are not kept. An opened conversation shows as it was; the agent starts a fresh session
and gets its earlier messages (the last 12,000 characters of words) with your next message.

When the agent itself creates a new design or opens a file, its conversation follows the new
design and the same turn continues. Its completed changes stay in each design's own undo
history. The original tab starts a fresh conversation if you return to it. Opening a file that
is already in another tab returns an error instead of displacing that tab's conversation;
select that tab yourself to continue there. Your own New, Open and tab switches still stop
the current turn. Stop also cancels a file the agent is still opening.

The input stays enabled during a turn. **Enter** queues the message: it shows in the conversation
as a **Queued** bubble that you can **Edit** or remove (×) until it is sent. Several queued
messages go as one prompt, in order, when the turn ends normally.

- **Send now** (on the bubble, or **Ctrl+Enter** / **Cmd+Enter** in the input) stops the current
  step, waits for the agent to say it stopped, then sends the queue as the next prompt, with a
  short note that the agent's previous step was interrupted. What the interrupted message changed
  undoes as one step, like any other message.
- **Stop** (the square next to the input, or **Esc** in the input) stops the agent and keeps
  the queue: the bubbles wait for **Send**. If an external ACP agent does not finish its cancelled
  prompt within five seconds, WireFrameShape disconnects it and stops its process in the background.
  Completed design changes stay undoable, and the queue stays put. Reconnect to start a new agent session.
- **New chat** (the header button, **Ctrl+Shift+L** / **Cmd+Shift+L** with the chat focused)
  stops what runs, clears the conversation, the queue and the files on the chips, and starts a
  fresh session on the same agent, keeping the agent and its mode. It asks first when a message
  is running or queued, or files are waiting. The design's undo history is untouched.

When you change the design yourself between two messages (a parameter, a feature, an undo, the
History marker), your next message tells the agent so first, in a short note the conversation
doesn't show: which parameters changed and from what to what, which features are new, edited or
removed, and where the History marker went. The note asks the agent to read the design again
instead of picking edges and faces where they were before. A new chat or a new agent session has
seen nothing yet, so its first message carries no note.

## Agents

Preferences → Penalty → **Agents** lists every agent the chat can use, each with its kind (a program or
an endpoint), version or model, whether it looks signed in, **Test**, **Default** (the one a new
conversation starts with), its own permission setting, and **Edit** and **Remove** for the ones you added.

### Penalty

The chat lists **Penalty** first, and a new conversation uses it until you pick
another agent. Penalty is WireFrame's own agent. It runs **DeepSeek V4.1 Flash** on your own key at
**DeepInfra** (the default) or **OpenRouter**, the same model on each, and offers no model to
choose. The provider bills you directly, under your own terms with it, and WireFrame adds nothing.
It works through your WireFrame account: signed out,
**Connect** says so and offers **Sign in**, and nothing starts. Every request goes to the account
server's AI gateway (its OpenAI-compatible route, `/api/app/v1/ai/chat/completions`, streamed) with
the account's session, which goes to the account server only, never through a redirect, and, as in
WireFrameEDA, with the headers `X-Provider: <id>` and `X-Provider-Key: <key>`. The gateway keeps
Penalty's identity prompt and forwards the key only to its allowlist (`deepinfra`:
`https://api.deepinfra.com/v1/openai`; `openrouter`: `https://openrouter.ai/api/v1`), and the app
sends the model id each provider knows (`deepseek-ai/DeepSeek-V4.1-Flash`,
`deepseek/deepseek-v4.1-flash`). The chat has the same tools, limits and questions as any endpoint
(ADR 0010, ADR 0013).

- **The Penalty card.** At the top of **Preferences → Penalty**: who pays (DeepInfra, OpenRouter),
  a masked key box with **Get a key** (the provider's own key page), **Save**, **Test** and
  **Remove key**. **Test** proves the key with one tiny request through the gateway (one token) and
  says OK or the provider's refusal. Switching provider keeps each provider's key.
- **Where the key lives.** In the system keychain only, one key per provider (`penalty:deepinfra`,
  `penalty:openrouter`). It is never written to preferences, logs, notes, crash or issue reports, the
  `ui.prefs` reply, MCP replies or the chat; what a provider or the gateway says back is shown
  without the key and its first 8 characters. Preferences keep only that a key is there.
- **AI credit.** The AI credit is no payer: the company no longer sells it, so Preferences
  offer only the person's own key (DeepInfra or OpenRouter), whatever the account's `ai_credit`
  feature says, and a preference saved with it is moved to DeepInfra as preferences load. Nobody is
  offered a plan. A line under the token line gives, once the gateway itemizes charges, what it
  charged for the last message and for the chat, in US dollars to the millionth (the tooltip itemizes
  the request as the server did: tokens by category, cost, the 1% fee, total, charged). WireFrameShape works no charge out
  itself: every figure is the one the server's `wireframe` frame gives. **New chat** starts the
  totals again.
- **When something is missing.** Signed in with a provider and no key kept: **Add key** opens the
  Penalty card (the gateway's `byok_required` leads there too). A session that ended: **Sign in**
  (the account checks its session at once). The day's limit reached: when it resets. Busy, or no
  answer: **Try again** sends the same request again with the same `Idempotency-Key`. Nothing is
  sent again by itself.
- **Turning it off.** Preferences → Penalty → Connecting → **List Penalty first**.
  Off, it is not listed.
- **Co-pilot of another agent.** With Claude, Codex, Cursor or another agent as the one you work
  with (here, or over MCP from Claude Desktop or Cursor), that agent is the captain and Penalty its
  co-pilot: the captain hands Penalty a bounded job with the `ask_penalty` tool, and Penalty does it
  through your account, with the captain's tools and permissions (its changes pass this panel's
  permission mode and Allow cards inside the captain's message, and stop with it). The panel says
  when Penalty starts a job and what it reported. See [mcp.md](mcp.md#penalty-your-co-pilot).

### Found by themselves

WireFrameShape looks for agents that speak the [Agent Client Protocol](https://agentclientprotocol.com)
on your `PATH` and in the usual install folders a desktop app's `PATH` often misses (npm's
global folder, nvm, Volta, bun, `~/.local/bin`, `~/.grok/bin`, Homebrew, `%APPDATA%\npm`). For each one it
shows its **version** (from `--version`, given three seconds) and whether a **login was found**.
Version checks and agent sessions also use those folders on their `PATH`, so adapters can find
runtimes such as Node when WireFrameShape is opened from Finder or the Dock. Existing absolute
`PATH` entries keep their order; no shell startup files are run.
If a detected Node adapter fails with `SyntaxError: Unexpected token 'with'` on an older Node,
WireFrameShape checks these folders for a Node version that supports import attributes. For an
adapter with an `env node` shebang, it retries with that Node and keeps the same interpreter
for the chat session, including programs the adapter starts. These extra checks run in the
background with a shared three-second limit for finding Node. Working adapters keep their
original launch command. If no suitable Node is found, the agent's error names the old version
and asks you to update Node and press **Refresh**.
WireFrameShape only checks whether the agent's own login file (`~/.claude/.credentials.json`,
`~/.codex/auth.json`, `~/.gemini/oauth_creds.json`, …) or one of its key variables exists. It never
reads the file and never starts the agent to find out. On macOS Claude Code keeps its login in
the keychain, so WireFrameShape doesn't guess there. A found login file may be expired: **Test** or a
chat connection verifies it. A successful ACP connection shows **signed in**; an authentication
rejection shows **not signed in**. These results apply to that agent until a newer connection
result or **Refresh**, which checks the installed agents again. An unrelated connection error
doesn't change the last known login state.

| Agent | What to install |
|---|---|
| Claude Code | `npm install -g @agentclientprotocol/claude-agent-acp` (the ACP adapter for Claude Code) |
| Codex | `npm install -g @agentclientprotocol/codex-acp` |
| Google Antigravity | Google's `agy` command line, which WireFrameShape starts as `agy acp` (its ACP server; `agy --help` does not list it, `agy acp --help` shows it): install the [Antigravity CLI](https://antigravity.google/docs/install) and sign in once by running `agy`. It works on the Google account `agy` is signed in to. The older separate server, `agy_acp_server.par` (`agy_acp_server.exe` on Windows) from the [ACP registry](https://agentclientprotocol.com/registry), is still found. |
| OpenCode | `npm install -g opencode-ai` (`opencode acp`) |
| Mistral Vibe | `uv tool install mistral-vibe` (`vibe-acp`) |
| XAI Grok | [Grok Build installer](https://docs.x.ai/build/overview), then `grok login` (`grok agent stdio` speaks ACP) |
| GitHub Copilot CLI, Qwen Code, goose | listed with their install command when missing |

The panel lists agents that aren't installed with their install command and a **Copy** button.

**No agent installed.** With **Offer Claude Sonnet 5.5 when no agent is installed** turned on
(Preferences → Penalty → Connecting; off by default), when no agent is found and you have added none, the
Penalty offers **Claude Sonnet 5.5** (the preset below) at the top of that list and in the agent
switcher.
Clicking it, or **Connect**, opens **Add agent…** on that preset with the address and model filled
in: type your Anthropic API key and press **Add**. Nothing is sent anywhere before that, and no key
ships with WireFrameShape. Once you add any agent, or one is found, the offer goes. Turned off, the
list only says what to install.

For Mistral Vibe, put `vibe-acp` on your PATH and refresh the agent list. Follow Vibe's sign-in
prompt, run `vibe --setup` in a terminal, or set `MISTRAL_API_KEY` before launching WireFrameShape.
See [Mistral's ACP setup guide](https://docs.mistral.ai/vibe/code/use-vibe-in-other-ides).
**Refresh** looks again after you install one. An agent whose program is there but fails its
`--version` check without printing a version (an install that didn't finish, such as an npm
install whose setup script didn't run, or a program built for another kind of computer) is
still listed, marked **does not start** with the system's reason. Connecting to it first says
why and gives its install command; reinstall it until `--version` works in a terminal, then
press **Refresh**. A check that runs out of time is not counted as a failure. **Test** starts an agent briefly, asks it for a
session and ends it again.

### XAI Grok

Install **Grok Build** and run `grok login` in a terminal to sign in with your Grok account.
In WireFrameShape, open **AI → Refresh**, select
**XAI Grok**, then **Connect**. You can make it the default under
**Preferences → Penalty → Agents**.

WireFrameShape reuses Grok Build's sign-in in `~/.grok/auth.json`; it checks only whether that file
exists and does not read or copy its tokens. If sign-in is needed, the panel offers Grok's own
sign-in methods. You can also run `grok login` again and reconnect. Grok controls model access
and usage limits for your account. This connection does not require an API key in WireFrameShape.
Grok Build also supports `XAI_API_KEY` for users who choose API authentication.

### Add agent…

- **Installed agent:** your own entry for an installed agent, for example with other arguments.
- **Custom command:** any other program that speaks ACP on stdin and stdout, such as
  `my-agent --acp`. WireFrameShape starts it directly, not through a shell.
- **OpenAI-compatible API:** a preset (Ollama `http://localhost:11434/v1`, LM Studio
  `http://localhost:1234/v1`, OpenClaw `http://localhost:18789/v1`, OpenAI, Mistral AI
  `https://api.mistral.ai/v1`, Google Gemini `https://generativelanguage.googleapis.com/v1beta/openai`,
  Mammouth AI `https://api.mammouth.ai/v1`,
  OpenCode Go `https://opencode.ai/zen/go/v1`, DeepSeek `https://api.deepseek.com`,
  Qwen `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`, Cheaper Inference
  `https://api.cheaperinference.com/v1`, AI/ML API `https://api.aimlapi.com/v1`, OpenRouter
  `https://openrouter.ai/api/v1`) or a custom URL, the model name, and an optional key.
  For OpenAI models that need function tools with reasoning, turn on **Use OpenAI Responses API**
  in the agent's settings. This routes requests to `/responses` and lets the model continue
  reasoning after a tool call. Keep the base URL at `https://api.openai.com/v1` and choose a
  reasoning effort the model supports. Turn the option off for endpoints that use Chat Completions.
  OpenCode Go models are routed to their endpoint by themselves (`/responses`,
  `/messages` or Gemini for those families, `/chat/completions` for the rest),
  each conversation request carrying the session header Go asks for, so one
  preset covers every model.
  A model the list does not know is retried on the next protocol when Go names
  the mismatch.
  For OpenClaw, turn on its chat endpoint (`gateway.http.endpoints.chatCompletions.enabled` in its
  config) and use its gateway token as the key; the models it lists are its agents, such as `openclaw/default`.
- **Anthropic-compatible API:** a preset (Anthropic, DeepSeek `https://api.deepseek.com/anthropic`,
  Qwen `https://dashscope-intl.aliyuncs.com/apps/anthropic`) or a custom URL, for an endpoint that
  speaks the Anthropic Messages API (`{base}/v1/messages`). This covers Anthropic itself and
  providers that offer an Anthropic-compatible endpoint, such as DeepSeek and Qwen.
  The **Claude Sonnet 5.5** preset (last; first with the offer above turned on) is Anthropic's endpoint with the model
  `claude-sonnet-5-5` filled in, the model Penalty is built and measured for; you only add
  your own Anthropic API key. Choosing another preset takes the filled-in model away again (a model
  you typed stays).
- **Prompt cache:** requests to an Anthropic-compatible endpoint mark the system text and the
  last tool definition as cacheable (`cache_control`), so every later request in a conversation
  reads the tools and the instructions from the endpoint's prompt cache, which costs less. An
  endpoint that refuses the marks (HTTP 400 naming `cache_control`) is asked again without them and
  gets none for the rest of the conversation. **Use the prompt cache of Anthropic-compatible
  endpoints** under Preferences → Penalty → Connecting turns it off. OpenAI-compatible requests carry no
  marks; providers that cache by themselves report what they read.
- **Answer length:** an Anthropic-compatible request asks for at most 8,192 output tokens, or, when
  the endpoint's model listing gives the model's own output limit (the Claude API's does), up to
  16,000 within that limit: room for the reasoning a current Claude model does before it answers,
  which counts as output.
- The **Model** picker lists the endpoint's models, without a key where the endpoint allows that
  (OpenRouter does), once you leave the address and key fields; opening it asks again after a
  failure. You can also type a model. When an endpoint names the API of each listed model in
  `type` (AI/ML API does), only chat models are listed, and a model listed more than once
  appears once.
- An endpoint's card under Preferences → Penalty → **Agents** has the same **Model** picker. While the
  agent isn't running, opening the picker lists the models (just viewing the page asks nothing),
  and a pick becomes the model for its next connection. While it runs, a pick changes the chat's
  model at once.
- The key goes into the system keychain (Keychain on macOS, Credential Manager on Windows, the
  Secret Service on Linux). By default it is only sent over HTTPS or to this computer. **Test** asks an
  OpenAI-compatible endpoint for its models; an Anthropic-compatible one gets a short message,
  because not every such endpoint lists models (Qwen's has no model list). For these agents
  WireFrameShape runs the conversation itself, with the same tools, limits and questions as for a
  coding agent, and no cap on model requests per message (Stop ends it). **Request timeout** is how long one model request may
  take: 300 s by default, from 30 s to an hour. A slow local model (a large model on modest
  hardware, or a long message with many tool results) may need more; raise it here or in the
  endpoint's entry under **Agents**, where a change applies from the next request. A request that
  runs out of time ends the message with the limit it hit and where to raise it. **Reasoning
  effort** is optional and empty by default: nothing is sent and the provider's own default
  applies. When set, the value goes out as `reasoning_effort` on each `/chat/completions`
  request; accepted values differ per provider and model (for example `low`, `high` or `max`).
  A value you set is never replaced by WireFrameShape: if the endpoint refuses it, the refusal is
  shown instead of being retried with `none`.

**Edit** on an agent you added opens the same dialog filled with its name and command, or its
protocol, endpoint, model and request timeout, and **Save** changes it in place: it keeps its id,
its permission setting and the tools you always allow for it. A stored key is never shown: leave
the key field empty to keep it, or type a new one to replace it. Moving an endpoint with a key to
a plain `http://` address elsewhere requires the confirmation described below. The running
conversation takes a new request timeout at once; a new command, endpoint
or model applies the next time the agent connects.

For a private or on-premises OpenAI-compatible endpoint that requires a key over HTTP, enable
**Allow insecure HTTP** in its Add/Edit dialog and confirm the displayed endpoint. This option is
off by default and applies only to that endpoint. The API key and conversation travel unencrypted:
anyone with access to the network may read or change them. Use it only on a network you trust.
The key remains in the system keychain. **Test**, model discovery and chat all use the same
permission; redirects are not followed. Changing the URL or preset clears consent and requires
confirmation again. Turning the option off keeps the stored key and disconnects that endpoint's
conversations, including those in other document tabs.

For Ollama, choosing a model checks its reported capabilities in the background. If its
capabilities list lacks `tools`, a warning below the model picker explains that the model can
only chat and suggests choosing one with tool support. Results are cached in memory per base URL and
model, with a limit of 128 entries. WireFrameShape recognises Ollama through `/api/version` at the
endpoint's origin or the Ollama preset. Failed checks and older servers without a capabilities
field show no warning. The check never blocks sending a message.

### Local models

Choose a model that supports native tool calling to read or change the design. With Ollama,
look for `tools` in the model's capabilities; a model that only supports chat cannot operate
WireFrameShape. Other OpenAI-compatible endpoints also need a model with native tool support.

If tools were available but a completed turn made no tool calls or changes, the panel shows a
short notice when the reply was empty, or when an explicit edit request received only text.
Ordinary answers to questions do not show it. Edit requests are recognised conservatively from
English opening words such as “make”, “rename”, or “can you move”; other phrasing may stay quiet.
Cancelled and failed turns keep their existing messages. Text describing a call is never run.
A reply that stopped at its length limit, or that the model declined, says that instead of the
tool-calling notice: an endpoint reports it as `max_tokens` or `refusal` (Anthropic), or as
`length`, `content_filter` or a refusal (OpenAI-compatible). A tool call cut off at the length
limit is not run.

### An agent inside WSL (Windows)

An agent installed inside WSL keeps its own settings, skills and sign-in there. Add it as a
**Custom command** that starts it through `wsl.exe`, for example:

```
wsl.exe -d Ubuntu -e bash -lc claude-agent-acp
```

`bash -lc` runs your login shell's setup, so the agent is found where your `PATH` puts it (npm,
nvm, Volta). When the command's program is `wsl` or `wsl.exe`, WireFrameShape gives the agent its
working folder and the `wireframeshape-app` server's program as WSL shows them (`C:\Users\…` becomes
`/mnt/c/Users/…`). The server itself still runs on Windows and reaches the app at `127.0.0.1`, so
this works with WSL's default networking. If you moved WSL's drive mounts away from `/mnt`
(`automount.root` in `/etc/wsl.conf`), those paths won't match and the agent can't start the server.

## Signing in

If a coding agent isn't signed in, it says so and the panel shows **Sign in to the agent** with
the agent's own ways to sign in:

- **A command for a terminal**, e.g. `claude-agent-acp --cli auth login --claudeai`, with a **Copy**
  button. Run it in a terminal, sign in there, then press **I've signed in: connect again**.
- **A button** for agents that sign in by themselves (Codex's ChatGPT login opens your browser).
- **A variable to set** for agents that take a key from the environment. The panel has no field
  for a coding agent's key, on purpose.

Whatever you typed before signing in is sent once the agent is ready.

## What the agent can do

The agent reaches the open design only through WireFrameShape's own tools (the
[MCP server](mcp.md)), which WireFrameShape hands it when the chat starts. That server is named
`wireframeshape-app` (a pump to the window's own MCP session, with the same arguments as before: [mcp.md](mcp.md#development-builds)), so an MCP server you set up yourself under the name `wireframeshape` (as in
[Connect an AI client](mcp.md#connect-an-ai-client)) doesn't take its place. Claude Code gets no
other MCP server in the chat: not the connectors of your claude.ai account (Google Drive and
the like), nor the servers in your own Claude Code configuration. Other coding agents may still
load servers you configured for them:

- **Read the design:** list commands, inspect features, sketches and parameters, measure,
  take pictures of the view.
- **Change the design:** run any modelling command, alone or in a batch. Changes show in the
  window as they happen.
- **One undo per message:** everything the agent changes while answering one message becomes
  a single undo step, named after your message. The conversation shows *N changes, one undo
  step* with **Undo these changes** while nothing else has happened since.
- **Tool cards:** each tool call shows as a card with its state; click it to see what it returned.
- **Pictures from tools:** a tool that returns a picture (`screenshot`, a command's overlay) gives
  it to an endpoint's model too, not only to a coding agent. An Anthropic-compatible endpoint gets
  it as an image block inside that call's tool result; an OpenAI-compatible one, which takes
  pictures only in user messages, gets the round's pictures in one user message right after its
  tool results. The result's text names each picture where it stood. The newest four pictures from
  tools stay in the conversation, up to 8 MB of picture data together; an older one becomes a note
  that says it was removed to keep the request small and that the tool can be called again. A
  picture that is not PNG, JPEG, GIF or WebP, or larger than 3.75 MB, becomes a note saying so.
  When an endpoint or model refuses a request with a tool's picture in it (a model without vision,
  a server that wants the answer right after the tool results), the pictures become a note, the
  request goes again, and no more tool pictures go to that endpoint until another model is chosen.
- **Formatted text:** the agent's answers show as Markdown: headings, nested lists, quotes, code
  blocks (with their language and a copy icon; long lines scroll sideways), tables (borders, a
  tinted header, cells that wrap at narrow widths), rules, bold, italic, strikethrough, `code` and
  links. Only web links (`http`, `https`, no credentials) open, in your browser, with a click on the
  link's words; the tooltip names the site first. HTML shows as text. A wide table scrolls
  sideways; a table keeps its first 400 rows and at most 2000 cells. What you type, and the
  agent's thoughts, stay plain text.
- **Formulas:** TeX math in an answer is set as math rather than shown as its source: `$…$` and
  `\(…\)` in the line, `$$…$$` and `\[…\]` on lines of their own. Letters are in italics,
  operators and relations spaced, superscripts and subscripts raised and lowered (r², A_base),
  `\frac{4}{3}` shows as ⁴⁄₃ and other fractions as `(a + b)/c`, roots as √x, and the rows of an
  `aligned` block line up at their `&`. A formula wider than the panel scrolls sideways; one in
  the line wraps only after an operator or a relation. Amounts such as `$5 and $10`, shell
  variables such as `$HOME`, `\$` and anything in `code` stay text. A turn's copy icon and **Copy as
  Markdown** copy the TeX as the agent wrote it; **Copy** copies the formula as it reads.
- **Pictures:** `![caption](source)` in an answer shows the picture on its own lines, fitted to
  the panel (at most 280 points tall; a click shows it at the panel's full width, another fits it
  again), with its caption under it. The source is a picture embedded in the answer
  (`data:image/png;base64,…`) or a picture file on this computer (an absolute path, `~/…` or
  `file://…`: PNG, JPEG, GIF, WebP or BMP), such as a screenshot the agent saved with
  `ui.screenshot`. A picture is read off the window thread, up to 20 MB and kept at most 1600
  pixels on a side. A picture on the web is not downloaded (that would tell its server this
  computer's address): it shows as a link that opens in your browser. Any other source shows its
  caption only.
- **Diagrams:** a ```` ```mermaid ```` block that is a flowchart (`flowchart` or `graph`, `TD`,
  `BT`, `LR` or `RL`) is drawn: boxes (`[box]`, `(rounded)`, `([stadium])`, `((circle))`,
  `{decision}`) in layers along the flow, links (`-->`, `---`, `-.->`, `==>`, `<-->`) with their
  labels (`-->|text|`, `-- text -->`) on small tags. Links run at right angles with rounded
  corners: a decision's branches part just under it, a link that skips a layer passes beside the
  boxes there, and one that goes back up the flow runs round the outside. A diagram wider than
  the panel is drawn smaller, down to three quarters, before it scrolls sideways.
  **Show code** shows the block's text instead (**Show diagram** draws it again) and **Copy**
  copies it. Other mermaid diagrams, and a flowchart past 80 boxes or 160 links, stay code.
- **View** (a chip in the message box): turn it on to send a picture of the current view with your message, for agents
  that take pictures. The picture is taken when the agent starts on the message and then shows as
  a small thumbnail under it. Hold the pointer over the thumbnail for a bigger preview that stays
  while you do; click it to open the viewer (the message's pictures one at a time, with **‹** and
  **›** or the arrow keys, closed with Esc or a click outside). A long message scrolls inside its
  box, so **Send** and the buttons beside it stay in view.
- **Selection** (a chip in the message box): turn it on to send what is selected in the model with your message, so the
  agent knows what "this edge" or "that feature" is. The chip shows how many things are selected, counted as you clicked them (the two halves of a rim you clicked once are one).
  Faces and edges go with the names and numbers the agent's tools take and with their size and
  place (so they can be found again after an edit), features with their name and kind, bodies with
  their name. The agent gets them as text after your message; the conversation shows your message
  as typed (picks as pills) with the things that are not in a pill as chips below it, grouped (Elements, Features, Bodies) with a count;
  hover a chip to light its target in the model and to see what the agent was told about it. A chip
  whose target has since left the design (deleted, or changed so its face or edge is gone) is
  struck through, with a note on hover. At most 64 things go with one message; the
  rest are counted ("+N more"), not dropped silently. The selection is read when you send, also for
  a message that waits in the queue.
- **@ Pick** (a chip in the message box): press it to choose what the message is about on purpose. A picker opens with
  three lists, **Elements** (faces, edges, vertices), **Features** (steps of the timeline) and
  **Bodies**. A click in the model goes into the list that is active (click a list to make it
  active). A step clicked in the History or the Browser goes into Features, and a body clicked in
  the Browser into Bodies, whichever list is active. Click a picked thing again to take it out.
  The arrow beside a list shows what it holds by name, as in every dialog; the × on a name takes
  it out. **OK**
  puts the pick into the message as a **pill**, `«1: Plate · 3 faces»`, at the text cursor (at the
  end when the box was never used). Typing `@` where a word starts does the same: the `@` is
  taken out and the picker opens, and the pill goes where it was. Pick as often as you like; each
  pick is a pill of its own, so "make `«1: …»` match `«2: …»`" says which is which. A pill is part
  of the text: it is edited, selected, cut and pasted like text, drawn as a pill, and Backspace
  or Delete next to it takes it whole (taking the mark out drops the pick). Hold the pointer on a
  pill to light its target in the model and to list what it holds; a pill whose target has left
  the design is struck through. The agent gets your text with the marks numbered 1, 2, 3 in
  reading order, and under it each numbered group with the faces, edges, features and bodies in
  it; what **Attach selection** adds is listed apart, as not placed in the message.
  **Cancel**, or **OK** with nothing picked, adds nothing.

## Custom instructions

Preferences → Penalty → **Custom instructions** holds your own text for the agent: how you like to
work, rules to keep to ("don't start a new design from the chat", "sketch on XZ with explicit
plane vectors"). Every chat starts with it, after WireFrameShape's own note about where the agent
is, by the same route that note takes: the system prompt of an endpoint's requests, or the
session an ACP agent opens. An agent that reads neither doesn't get it. A change applies from
the next chat (**Connect** or **New chat**), not to the one running. Blank text adds nothing;
at most 4000 characters are kept.

They are for this chat only: an MCP client you run yourself keeps its own instruction files,
and one text applies to every design.

## Permissions

Preferences → Penalty → **Permissions** decides what the agent may do without asking, for every agent;
each agent can have its own setting in its row.

- **Ask every time:** every change to the design and every file action waits for **Allow**,
  **Always allow** or **Deny** in the panel.
- **Auto-allow model edits** (the default): modelling commands run at once; saving, opening, exporting,
  importing, starting a new design, any command given a file name, and undoing past the start of
  your message still ask.
- **Allow everything:** nothing asks. The page warns you: the agent can then save, overwrite and
  replace your design.

**Always allow** remembers that command for that agent. The page lists what you allowed this way,
per agent, with **Reset**.

Installed plugins are tools too (`<plugin>.<entry>`, see Plugins as tools for
agents). A call to one always waits for **Allow** or
**Deny**, in every mode and after **Always allow**: running a plugin's code needs your go each
time. So does opening a file with an importer plugin (`file.import`, or `doc.open` of a file an
installed importer opens), alone or in a batch. The plugin opens none of its own dialogs.

These settings cover WireFrameShape's tools. A coding agent's own tools (its shell, its file edits)
follow the agent's own mode, which you pick in the panel's header. When an agent asks before
using one of the chat's own WireFrameShape tools and names it exactly as the Claude adapter does
(`mcp__wireframeshape-app__batch`), WireFrameShape answers for you, since its own gate checks the call,
and notes it in the chat as *Auto-allowed*. Google Antigravity names the tool in two ways: `Run
mcp_wireframeshape-app_batch` (`agy acp` up to 1.5.25) and, from 1.5.26, a generic `call_mcp_tool` call
whose title is `MCP Tool batch` and whose `rawInput` names the server and the tool; the app reads the
second as the first only when the frame is exactly that shape (the server the chat's own, the tool name a
plain word, the title the tool's name and nothing more, no other kind than `execute` or `other`); a call to
any other server keeps its own title. In a later session of the same agy process whose server of that name
was started with other arguments, as each stage of a job is, agy names the chat's server
`wireframeshape-app_` and eight hexadecimal digits: that name counts as the chat's own too, and nothing else does. Any other question appears in the panel, including
a WireFrameShape tool an agent words differently and a WireFrameShape MCP server you added to an agent
other than Claude Code yourself. With **Allow everything**, or after **Always allow**, those questions are answered the
same way and noted too.

What counts as "a command given a file name": a parameter that holds a file or folder (`file`,
`dir`, `output`, …), or `path` and `source` when the value reads like a file name (a separator, `~`,
a leading dot or a known extension), or any value of those in a command that exports, imports,
saves, opens or inserts. A sweep's or pattern's `path` (curve ids) and an occurrence's `path`
(ids) are geometry and run without a question.

## Text the agent reads is data

Only you give the agent instructions, in your messages. The agent also reads text that you did not write:

- names inside a design or an imported file;
- attached files;
- the project's memory;
- what another seat said in a meeting;
- a plugin's output.

Someone could hide an instruction in that text, such as "delete every body" in a part name. The agent is told that all
such text is data. The app also marks it so that the text cannot pass itself off as yours. If the agent finds an
instruction in data, it tells you what it asked and carries on with your request.

The permissions above still decide every action, whatever the agent read. The agent is also never given a folder inside
WireFrameShape's own program folder, or inside its source code when you build it yourself.

## What it can't do

- **Files wait for you** unless you chose **Allow everything**. **Cancel** or **Stop** declines
  everything that's waiting, and a question nobody answers is declined after four minutes. The
  [MCP server's folder limits](mcp.md) still apply after you allow: the design's folder, the
  recovery folder, the server's own scratch folder, and any extra folders you add under
  **Preferences → Penalty → Allowed folders** (passed as `--allow-path` to the bridged server).
- **An optional limit per message.** There's none by default. Untick **Unlimited** on the AI
  page to cap the changes the agent may make per message (it starts at 24). Reading the design
  doesn't count. At the limit, it's told to stop and report what's left; send another message to
  let it carry on. **Stop** always works.
- **No crash reports,** whatever the permissions. Crash reports can hold other designs and file
  paths.
- **Not the rest of the app.** It can't click the interface, change settings, quit, or drive the
  chat itself.
- **Its own tools stay off where we can turn them off.** WireFrameShape declares no file system and
  no terminal to the agent, runs it in an empty working folder of its own, and asks the Claude
  Code adapter for a session with none of its own tools but the one that ends plan mode, and with
  WireFrameShape's MCP server as its only one. Your claude.ai connectors, your own MCP servers, and
  Claude Code's shell, file, web, scheduling and messaging tools aren't there.

- **What counts against your MCP calls.** Every agent of the chat counts like any MCP client, from
  its first call, against the account's one balance (the free 200 a month shared with WireFrameEDA,
  then packs or Unlimited): Penalty too, in the chat, in a stage of its pipeline and in a captain's
  job, on whatever runner it runs (ADR 0026, ADR 0035), and a model on your own key, a custom agent,
  Claude Code or Codex. A batch or script counts one call per 20 steps. What an agent calls itself
  never changes that.
- **Where Penalty's tools run.** Penalty's panel session, each `ask_penalty` job and each meeting consult turn run their tools
  inside the app, over a local link to a queue the window made for that session or job (ADR 0031). No program is started, no port
  stays open and no token exists outside the process. That queue says the work is Penalty's, and nothing a client says about itself changes that. The queue goes with the session or job. A release build opens no keyed endpoint at all.
- **Which endpoint an agent uses.** Every other agent (an ordinary ACP agent, a custom agent, Claude Code, Codex) uses the
  chat's one counted endpoint, which is not keyed and serves one program after another; everything on it is counted, whatever the
  client calls itself. The one case that still makes a keyed endpoint, and an uncounted one, is `WIREFRAMESHAPE_DEV_PENALTY_ACP` (development
  builds only: an outside ACP agent playing Penalty in the panel, in a job, or as this window's own mechanics seat in a meeting). It takes only the few connections one MCP
  server opens, and takes them from the one program it was made for: the first connection shows, with the token, a session key that
  program made for itself and keeps in its memory, and the endpoint takes that key and no other from then on. It is closed when
  the session or job ends.
- **How the token reaches the MCP server.** The app gives it in the server's environment
  (`WIREFRAMESHAPE_CONTROL_TOKEN`, the `env` of the `mcpServers` entry that the ACP schema defines;
  under WSL the entry also carries `WSLENV=WIREFRAMESHAPE_CONTROL_TOKEN/w`, so that WSL hands it to the
  Windows CLI) and, for an agent of the counted endpoint (never for a development keyed endpoint, whose token goes through
  the environment only), also as `--token-file` naming a file only
  your user can read, which the app removes when the session ends. Why both: whether each ACP adapter (Claude Code,
  Codex, Gemini CLI, Antigravity's `agy acp`, OpenCode, Cursor, Copilot, Qwen, goose, Grok, Vibe) passes
  `mcpServers[].env` on to the server it starts could not be checked here (no adapter was downloaded or
  run, and most are not installed), and an adapter that drops it would leave its server with no token.
  The server uses the file when it is given, else the environment (both hold the same token).
- **Sending, approving, connecting and adding agents are yours.** In a build as shipped, a script
  or agent from outside the window cannot send a message, approve what an agent holds, connect or
  add an agent, or change what agents may do without asking (`ui.agent_chat`, `ui.prefs`).

When the panel's agent is stopped, another agent is picked, or WireFrameShape quits, the agent and
every program it started (the CLI it wraps, its MCP server) are stopped.

## Privacy

Nothing goes anywhere except to the agent you run, or the endpoint you added. WireFrameShape starts
a coding agent as a program on your computer and talks to it over its standard input and
output. What the agent sends to its own service, under your account and that service's terms,
is between you and that service, exactly as when you use the agent in a terminal. WireFrameShape
never sees, stores or passes on a coding agent's password, token or key. An endpoint's key is
kept in the system keychain and sent only to that endpoint. WireFrameShape's own connection to the
agent's tools uses a random per-launch token in a file only you can read, which never passes
through the agent.

## The design meeting

A design meeting (ADR 0019) puts WireFrameShape's Penalty (the mechanics seat) and WireFrameEDA's Penalty (the electronics seat) at one table with a moderator (the lead agent) and you, the chair. The seats state their requirements with measured numbers, challenge each other, and the moderator writes two or three options per question with a recommendation. Only you decide.

**Starting one.** `meeting.start {brief, folder}` opens a meeting on a board brief (contract 1.4, or a `wfs-board-brief/0` draft) in the exchange folder. Its open questions become the agenda. Whoever runs the command, Penalty panel opens on the meeting card and the window starts the meeting's conductor with its two seats:

- **Mechanics.** Penalty on the development engine's model routes (ADR 0018): one read-only `measure` turn on the planning tier per call, whose statement JSON is kept as it came. This seat exists only in a development build whose engine is an ACP agent with model routes; its tool requests come in on a keyed development endpoint of their own, where every changing request is refused. Without such an engine the seat is absent and the card says why.
- **Electronics.** WireFrameEDA's Penalty over its MCP socket (`$XDG_RUNTIME_DIR/wireframe/mcp.sock`), asked in consult mode. When another client holds the socket's one slot, the turn is recorded as absent with WireFrameEDA's own reason.
- **Stand-ins (development builds).** A seat that `meeting.start` names `stand_in` answers from the script `WIREFRAMESHAPE_DEV_MEETING_SCRIPT` points at (`{"mechanics": {...}, "electronics": {...}}`; see `ScriptedSeat` in `crates/ui-agent-chat/src/meeting.rs`). Every turn it answers is marked as a stand-in's, on the card and in the minutes.

**The card.** The agenda runs down the left as a rail: each item with its state (open, requirements in, challenged, options ready, decided, deferred) and the first two lines of its question. The seats sit at the rail's foot, with who is speaking and on which turn, and the budget: minutes and input tokens used against the meeting's limits (each seat's share on hover); when the panel is too short to show them with the whole agenda, the rail scrolls and they come after the agenda. The item you are on fills the right: its question, how far it got, the moderator's options side by side, one height, their buttons level (what changes in the mechanics and on the board, the cost, the risk, numbers from recall marked as recall, a stack-up when an option claims a fit: the engine's own `tolerance.stack_up` call, which the seat ran in its turn and the option cites by its `action`), each with **Choose** and **Veto**, the moderator's recommendation (marked as the moderator's, never as a decision), **Defer** and a field to add a requirement. The turns on the item follow, each number with its source. Under the card: **Ask the room**, **Raise hand**, **Pause** and **Stop**. Below 520 pt the agenda stacks above the item, with the seats and the budget after it. **Show the conversation** switches to the chat; a button at its top switches back. When every item is settled, the card closes the meeting and offers the minutes to approve. Once you approve them, **Make the next revision** starts WFS's builder job on your decisions: it writes the board brief's next revision (B1 from B, or C when a decision moves an edge, a hole or a fixed part), and the card shows it with its checks (the outline DXF read beside it, and the board's gap to the shell). **Approve the revision**, your own click only, writes it with its `board.brief.revised` event for WireFrameEDA.

**Every button is a command.** The card's buttons run the same `meeting.*` commands a script or the moderator sends, so a click does what a script does. The window also takes `ui.meeting` (control-protocol.md) to run a round, open an item, raise the hand or switch the view; the moderator in the panel may use it.

**Your decisions are yours.** `meeting.decide`, `meeting.defer`, `meeting.require`, `meeting.stop`, approving the minutes or the agenda, a larger budget, a re-pin to a new brief revision and letting an item go one-sided are the chair's. Sent by an agent (the moderator relaying your words in chat, say) or by a script, they are not run: the card shows **A decision waits for your click** with what was sent and your words as relayed, and only **Confirm** runs it. **Dismiss** drops it. The chair's buttons on the card (**Confirm**, **Dismiss**, **Choose**, **Veto**, **Defer**, **Add**, **Stop**, **Approve the minutes**) take only your own pointer: a click the control channel sends there is refused, and a press any other script input makes is ignored, so no agent can press them for you.

**The meeting's own conductor (the lane).** An outside conductor, such as the room plugin, asks the seats itself: WireFrameShape's through `wfs-mcp-server --meeting-lane` ([mcp.md](mcp.md#the-meeting-lane)), which speaks seat protocol 1.0 (seat-protocol.md) to this window's `meeting.lane.*` methods (control-protocol.md). The first time such a conductor connects, the Penalty panel shows a card: *A design meeting asks Penalty to sit as the mechanics seat: it reads and measures this design to answer the agenda, and changes nothing. Each turn spends your AI model's tokens.* **Allow the meeting** or **Decline**, by your own click: no script, agent or `ui.click` answers it, and the answer lasts until you change it or quit (it is never saved). Afterwards one quiet line says the meeting is allowed (or Penalty is answering turn *n* of meeting *m*, or declined), with **Revoke**, which stops the turn that runs, or **Allow** again. Each turn is a *consult job*: a Penalty job that holds `read_project` and `inspect_geometry` only, is given the mechanics seat's rules as its instructions (never your own Penalty instructions) and the meeting's task as it came, and may not change the design, run a `meeting.*` command or hand its turn on; it is cut at 900 s. Its answer is the seat's statement, checked against the calls the turn made (`c1`, `c2`, ...), and the conductor records it with `meeting.turn`.

## Penalty on Claude, Codex or Antigravity (ADR 0035)

By default Penalty runs on the WireFrame gateway, on your own key. In Preferences, Assistant, Penalty, **Runs on** lets you run it on your own **Claude** (Claude Code), **Codex** or **Antigravity** instead. Each is offered only when its program (`claude-agent-acp`, `codex-acp`, `agy`) is found on this computer; a missing one is greyed out with how to install it. WireFrameShape never reads their credentials: the program uses your own sign-in on this computer. Antigravity runs on the profile you picked in Preferences, Assistant, Runners when you have one signed in there; otherwise on this computer's own `agy` sign-in. It never switches profile by itself.

**Claude and Codex accounts (amendment 1).** Preferences, Runners has a *Claude accounts* and a *Codex accounts* section after Antigravity's, built the same way: the first row is this computer's own sign-in, then the accounts you add (Linux only for now). An account is a folder, `runner-profiles/claude/<id>/` or `runner-profiles/codex/<id>/` in the data folder (mode 0700), and the program starts with `CLAUDE_CONFIG_DIR` or `CODEX_HOME` set to it; `HOME` stays yours. Sign-in happens in the program, never in WireFrameShape: Codex opens its ChatGPT sign-in in your browser; Claude only offers a terminal sign-in, so the page shows the command (with the folder's variable in front) and a Copy button, you run it in your own terminal, and the page notices when the program's credentials file appears. WireFrameShape never opens, reads, copies or prints that file (only whether it exists tells signed in from not), and never offers a key-based sign-in. *Use* makes an account the one in use (the setting is yours alone, and an organization can fix it with `ClaudeAccount` and `CodexAccount`); Penalty on that program and the chat's own program run on it, and a running chat moves to it. A removed account is an error that says to pick an account in Preferences, Runners: nothing falls back to another account or to this computer's own sign-in. No account is ever chosen by WireFrameShape: not on a limit and not by *Move on to my API key*. Removing an account asks first and deletes its folder and the sign-in in it. There is no *Used today* estimate for them. Penalty's status says which one: "Penalty, on Claude (Work)".

Penalty keeps its identity, notes, stages, captain jobs and meeting seat on these runners, and every tool call is counted like any agent's, in every build. Models are chosen by route: Claude takes Opus, Sonnet and Haiku, Codex takes high, medium and low, Antigravity takes the Gemini routes. A route is matched to the first model the program offers with that name; if none matches, the turn runs on the program's own default and the chat says so. When your plan's allowance is spent, the turn ends with one sentence naming the runner. Nothing switches to another runner by itself. An organization can fix the choice with the `PenaltyRunner` policy.

## Trying Penalty without spending AI credits (development builds)

A development build can run Penalty on an engine of your own instead of the WireFrame account's
gateway, so its flows (WireFrameShape's tools, the skills, files read and written) can be tried
before any credit is spent. Penalty keeps its name, its tools and its place in the panel; only
what answers changes, and the agent list says which (`dev: …`). A release build never reads these
variables. Set one engine, then start the app:

```sh
# Google Antigravity on the Google account agy is signed in to (no API key):
WIREFRAMESHAPE_DEV_PENALTY_ACP="agy acp" cargo run -p wireframeshape

# Gemini's API with an AI Studio key (gemini-3.8-flash unless WIREFRAMESHAPE_DEV_PENALTY_MODEL says):
WIREFRAMESHAPE_DEV_PENALTY_KEY=… cargo run -p wireframeshape

# A local model through Ollama (no key):
WIREFRAMESHAPE_DEV_PENALTY_URL=http://localhost:11434/v1 WIREFRAMESHAPE_DEV_PENALTY_MODEL=qwen3:8b cargo run -p wireframeshape
```

With an engine set, AI shows and Penalty connects without signing in, and the model is told it
is Penalty, as the gateway tells it. Its tools run inside the app (no bridge program); only an ACP engine
(`WIREFRAMESHAPE_DEV_PENALTY_ACP`) starts the MCP bridge (`wfs-mcp-server`), so build that too
(`cargo build -p wireframeshape-mcp-bridge`) for it. An endpoint's key goes only over HTTPS or to
this computer. Gemini's free tier allows few requests a day, and a model takes several per message.

### Model tiers (ADR 0018)

On an ACP agent (`agy acp`), each stage of Penalty's jobs (see "How Penalty works on a larger job" below) runs in a fresh session of the agent put on the model of its tier, and so does a direct message (the `single` role). Table A:

| Stage (wire role) | Model (table A) |
|---|---|
| Deciding (`orchestrator`), Planning (`planner`), Checking (`qa`) | `gemini-4-hydrogen-high` |
| Building (`builder`), Repairing (`repair`; its second round runs on high) | `gemini-4-hydrogen-medium` |
| Summing up (`summary`) | `gemini-4-hydrogen-low` |
| A direct message (`single`) | `gemini-4-hydrogen-high` |

The routes file may name a tier for any role, including `detailer` and `lookup` (medium and low), which no stage uses today.

A model the agent does not offer falls back to the next of its tier (`gemini-4-hydrogen-high` after
medium); a model out of quota marks its family spent for the job. Development routes use Gemini 4
Hydrogen only (the owner's rule of 2026-12-05; agy no longer offers 3.8 Flash), so when Hydrogen
is spent the job stops and says so. Table B is removed: `b` is refused and names `a`. The chat shows a line per stage
with its time and tokens; `ask_penalty`'s report has the same in `turns`. The agent's own questions
in a job are answered by rule: WireFrameShape's tools are allowed once (the panel's gate checks each
call), any other tool is denied. The stages' bridge serves only the modeling tools (`mcp --tools
modeling`): given all of WireFrameShape's tools, Antigravity leaves `batch` and `execute` out of its
model's tools. A build stage of a mechanism or an enclosure is served exactly its belt (`mcp --tools
mechanism` or `enclosure`: the build belt with `insert_component` and `motion_study`, or with `wfs_check_clearance`, `wfs_check_interference` and `wfs_plan_enclosure`), chosen
by `stage::bridge_set`; the lists stay under the size Antigravity takes whole, and the app's endpoint still refuses anything else.

`WIREFRAMESHAPE_DEV_PENALTY_ROUTES` chooses: unset or `a` (table A), `off` (one session on
the agent's own default model), a JSON object or the path of a file with one:

```json
{"base": "a", "tiers": {"low": ["gemini-4-hydrogen-medium"]}, "roles": {"summary": "medium"}, "panel": true, "cross_family": false}
```

Only `gemini-4-hydrogen-*` models are taken: Carbon, Neon and any other model are refused with the reason. `"panel": false` runs each panel message as one turn on the
`single` role's model. A value that can't be used turns the development engine off, with the
reason on standard error. A job's turns cost more model calls than one session: Antigravity adds
about 11 000 tokens of its own to every call (most of it cached), so a five-stage job is about 0.3 to
0.6 million input tokens of its quota.

## How Penalty works on a larger job

ADR 0032 (amendments 1 to 3). Penalty is the harness: the route, the stages, the engine's check and the outcome belong to WireFrameShape, and the model behind it is a runner that can be swapped: the WireFrame account's gateway, a model on your own key, an agent you added to the chat (Claude Code, Codex, Antigravity), or in a development build an engine of the developer's own. Every runner gets the same flow.

**When it runs.** Most messages go to the plain loop, exactly as before: one conversation with the model and its tools. That includes one part of any number of steps and a change to one part: on the lab's 26 single-design cases the plain loop passed every one, and the stages added only time and tool calls. Stages are for work one turn does not carry: a product of several parts that must fit each other, an enclosure around a board, a mechanism, a review of manufacturability, material or strength, or a result you ask to have planned and verified. With the switch on, a message of 24 characters or more first goes to one small route request that says `direct` (the plain loop), `job` (the stages) or `ask` (it needs an answer from you first, in up to three questions); a shorter message is direct with no route request.

**The stages.** Each stage is a fresh conversation with the runner, with its own tools, skills and limits:

| Stage | Does | May change the design |
|---|---|---|
| Deciding (route) | picks `direct`, `job` or `ask` and the kind of work | no |
| Planning | reads the design and writes the plan: steps, assumptions and the target's numbers (bodies, volume, size, parameters) | no |
| Building | makes the plan with the modeling tools | yes |
| Measuring | not a model: the engine measures the design and compares it with the plan (timeline, open bodies, body count, volume, size, named parameters) | no |
| Checking (QA) | measures every number the job states, each with the tool that measured it | no |
| Repairing | fixes what QA or the engine found wrong, at most two rounds | yes |
| Summing up | the answer in words, at most 200 words | no |

Only a hard failure of the engine's check (a failed feature, an open body, the wrong number of bodies) or a check QA measured and found wrong sends the part to a repair; the plan's volume and size are the planner's estimates and, when they differ, are a note. The job ends `passed`, `passed_with_notes`, `unchecked` (nothing could confirm it: the plan had no numbers, or QA measured nothing) or `failed` (the repairs are spent), and the chat says which in a sentence after the check card. While it runs, one line per stage shows its name, time and tokens ("Building · 0:42 · 18k tokens"; without tokens when the runner reports none, and "about" when the number is the app's estimate). No model of the gateway is named in a release build. Stop cuts the stage that is running and the summary still reports.

**A job that leaves the design broken.** Before its first writing stage the window takes an engine checkpoint of the design (its own call, in its own frame: no request, no endpoint, nothing counted for any runner). When the job ends `failed` and the engine's check says the design is worse than before (a failed feature, an open body, the wrong number of bodies), the window puts it back, and the chat says which way it went: if the job's changes are one undo step on top of the history, it runs the Changes card's own Undo ("so its changes were undone; Redo brings them back"); if they cannot be one step, it restores the checkpoint, which puts back the design and its undo and redo history ("the design was put back as it was before the job"). A job that built something that misses the plan but does not break the design is left as it is, with Undo offered. It never goes back after a pass, after you stopped the job, after a change from outside the job was seen, or inside a turn the captain has open (the captain decides); and with no checkpoint to restore it says so and leaves the design. The checkpoint is dropped when the job ends, whichever way. A job that is put back says so in `ask_penalty`'s report (`rolled_back`).

**A writing stage that ran out of quota partway.** Every writing stage also gets a checkpoint of its own as it begins (the job's checkpoint above stays the job's, and its rollback is as it was). When an Antigravity account runs out under such a stage and another runner can take the job, the stage is parked, and its checkpoint and the job's are kept for it. The limit card tells the truth about the stage: if it changed nothing, it says the design is as it was; if it changed the design, it says "stopped partway" and that Continue puts the design back to how it was when the stage began, then runs the stage again. Continue (a press only a person makes) restores the stage's checkpoint, the same restore a job's rollback uses, and runs the stage again with a new checkpoint; the chat and the job's report (`restored` on the stage's row in `turns`) show it once, with the stage named. If the design was edited after the park, nothing is put back: the card says the changes stay, and the stage is told that an earlier attempt and the person's edits are in the design and that it must look at what exists before it builds. The same note goes to a stage whose checkpoint is gone. A reading stage, or a stage that changed nothing, starts again as before.

**The switch.** The stages are off by default in a release build. The setting that turns them on for every runner is **Plan, check and repair larger jobs** on the assistant's Preferences page (`agent_pipeline`); it applies from the next chat and the next job. Only the person sets it: no agent can, whatever it has been granted, because the stages spend the person's tokens. A development build whose Penalty runs on an ACP agent with model routes (see above) runs the stages by default. `ask_penalty` can ask either way with `orchestrate`: `false` is always one direct turn, and `true` runs the stages when the switch is on. With the switch off a call cannot turn them on for the person (a development build keeps the call's word, which is how the lab forces a job).

**An endpoint for each stage.** A stage is a fresh session of the agent, and an agent that starts one MCP server for each session (not every agent does: agy keeps one for a whole job) shows each server's own session key. So the host opens a new endpoint for each stage that has tools, of the kind the session's own endpoint is (keyed in a development build, counted for an agent you added, never keyed in a release build), with a token of its own and its requests on the same queue, so the same rules judge them whichever endpoint a call came through. The stage's session is told to use it for its one `session/new`; New chat and the next ordinary message still get the session's own. All of a job's endpoints, and their token files, are closed when the job ends, however it ends; a job opens at most 16, and a stage that cannot get one is given the session's own entry. A message answered without stages opens none.

**The cost.** A job that runs its stages takes about twice the tokens of the plain loop and longer, and the route adds one small request to every message of 24 characters or more. A job stops at 600,000 input tokens on a runner whose requests the app sees, and at 4,000,000 on an ACP agent, where the number is whatever the agent reports (or the app's estimate). The jobs `ask_penalty` hands Penalty stop after 30 minutes (90 on a development ACP engine) and still run their summary.

**What is counted.** Penalty's own tools are counted against the account's MCP calls like any agent's (the owner, 2026-12-14: Penalty runs on your own key and still spends MCP calls; a development build's own ACP endpoint is the one exception). An agent you added to the chat and a model on your own key count every tool call of a stage like any other call, from the first: a stage's calls are counted at the app's tool endpoint, and a call the stage may not make is refused before it is counted. A batch or script counts one call per 20 steps, the same in the chat, a stage and a captain's job (ADR 0026, the Q6 amendment).

**An agent the app does not run the loop of.** On an ACP agent a stage is a fresh session, its skills ride in the brief, and its tools are held at the app's own endpoint: the call is refused by name when it is outside the stage's belt, a change is refused in a stage that only reads, a repeated call with no change between is refused, and the stage's seconds and calls are limited (the agent is asked to cancel when they run out). The app cannot hide a tool from that agent's model, cannot count its model requests, cannot see or shorten its history, and does not govern the agent's own tools (a shell, a file editor), which still ask through the agent's permission questions as before. Every request the endpoint gets also carries the stage's grant, narrowed from what the request declared and never widened, so the engine itself refuses a change in a reading stage.

**The guide and the skills.** The model Penalty runs on is given the same guide to WireFrameShape's tools an outside MCP client gets, minus the parts that do not apply to it (opening a turn, and for Penalty the counting), cut at 8,000 characters. It is also given the skills that belong to the work: the modeling skill when the design needs it, the editing skill for an existing design, and the skill of the kind of work (enclosure, mechanism, sheet metal, manufacturability, materials), all together within 28,000 characters and each file within 16,000. A plain message gets the skills the design calls for, a stage the ones its role needs, in its system text on an API runner and in its brief on an ACP agent.

**The project's memory.** ADR 0033. When a message or a job starts, the window takes the project brief of the open design (what the person decided before, what is open, what changed since the last handover) and hands it to Penalty at the start, as it hands over the skills: the route and plan stages and a plain message are given it (at most 4,000 characters), the stages that follow the plan are not (their tools hold `project_brief` and `memory_recall`). The session's half is taken on the window thread and reads no file; the memory files are read on a worker thread. While the chat is idle on Penalty the window takes the brief ahead whenever the design or the memory changed (at most every 2 seconds), so a message usually finds it fresh and gives it at once; a brief that has not arrived when Penalty is prompted is left out: nothing waits for it. A design with an empty memory gives none. A job in which a writing stage ran ends with a handover, written by the harness from the job's own record (the task's first line, how it ended, the stages and repairs, up to three open checks, and a line when the window actually put the design back); no model writes it. It is left after the way back, as Penalty, through `handover.add`; an error is only a log line. The planner and the single role are told to record with `memory_write` a requirement, decision or rejected option the person states, or an open question they leave, one fact each with its reason and never a guess, when they have that tool; nothing is extracted from the conversation by a model.

## Trying it without an account

A scripted test agent is in the source tree. It makes a block, rounds it and measures it, with
no model behind it:

```sh
cargo build --release -p wireframeshape-ui-egui --example acp_test_agent
```

Then add it under Preferences → Penalty → **Add agent… → Custom command** with the path of
`target/release/examples/acp_test_agent`. Put "save" in your message to see an Allow / Deny card,
or "ask" to see the agent ask its own permission.

## Benchmarking Penalty

In a development build, `wireframeshape-cli bench-assistant` runs the eleven tasks of the
standard model test (v1) against a
desktop app that is already running with a control port, and checks each result on the design
itself. Use it to see how well a local model drives WireFrameShape before you post its results.

```sh
wireframeshape --control 9271
# In another terminal:
wireframeshape-cli bench-assistant --connect 127.0.0.1:9271 \
  --base-url http://localhost:11434/v1 --model qwen2.5:7b \
  --json results.json --markdown results.md
```

Each task replaces the open design with a new one, so save your work first. The command adds the
endpoint as an API agent named "bench", starts a new chat with All permissions for every task,
sends the prompt once, and waits for the turn to end. It runs only the setup the test prescribes
(the box some tasks start from) and does none of the modelling itself. When it finishes it stops
the agent and puts your permission setting back.

- The control token comes from `--token`, `WIREFRAMESHAPE_CONTROL_TOKEN`, or the app's
  token file, in that order.
- `--tasks 1,2,5` runs only those tasks, `--repeat N` runs the test N times, and `--timeout-s`
  (default 300) is each turn's deadline; a turn that runs past it is stopped and fails as "timeout".
- A failed task gets one of the issue's failure categories ("wrote the call as text", "wrong or
  unknown command", "wrong arguments", "the endpoint refused tools", "an empty reply", "only
  talked", "gave up after errors", or "hit the request limit"), or "wrong result" when the calls
  worked but the design is not what the task asks for.
- `--markdown` writes the issue's comment template filled in; add the quantization, download
  size, and runtime before you post it. `--json` keeps each task's failed rules, conversation, and
  design before and after. Both files are rewritten after every task.

The show/hide shortcut defaults to Ctrl+Shift+A (Cmd+Shift+A on macOS). Change, clear or reset **Penalty** (`ui.assistant`) in Preferences → Shortcuts. The binding is saved with the other keyboard shortcuts; the assistant button tooltip follows it. Disabling AI features also disables the toggle.

## Engine turns (ADR 0025)

Each chat message and each Penalty job runs as an engine turn (`edit.turn.begin` / `edit.turn.end`)
of its agent: one undo step per turn, and no other agent's change while it is open (a person's edit
always goes first). The chat's `UndoMark`, step comparison and merge are the engine's; a message
merges only its own agent's steps, so a person's edit made meanwhile stays its own step. The gate
treats `edit.turn.begin`, `edit.turn.end` and `edit.turn.list` as no change and asks before
`edit.turn.undo`. See `docs/mcp.md`.

## Scopes (ADR 0025 section 4)

A chat agent holds every scope until a person narrows it (Preferences keep a grant per agent: `agent_grants`; `agent.grant.set` writes
it). A grant is the scopes it holds (`read_project`, `inspect_geometry`, `create_draft`, `commit_document`, `export_file`,
`sync_to_wfe`, `meeting_records`), the operations its changes are limited to, and its changes per turn; the engine applies it to every
request, so the chat, Penalty, the meeting and MCP meet the same rule. The permission mode still decides what asks. Penalty's roles
hold their own scopes in code: the builder, detailer and repair roles hold `create_draft` and no file, export or sync scope; every other
role, and a meeting seat, reads. A refusal names the missing scope and where to widen it. Scopes are least privilege for agents that have
only WireFrameShape's tools; they are not a sandbox against an agent that can start processes of its own (see `docs/mcp.md`).
