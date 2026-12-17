---
description: "Talk to Penalty or a coding agent you already use (Claude Code, Codex, Antigravity and others) in a side panel, and have it work on the design that is open."
---

# Agent chat

Agent chat is a side panel where you ask an AI agent to work on the open design. It can be Penalty, WireFrame's own agent, a coding agent you already use (Claude Code, Codex, Google Antigravity and others), or a model behind an endpoint you choose, such as Ollama. Desktop app only.

<img class="dark-ui" src="assets/wfs/agent-chat/panel.png" alt="WireFrameShape with the Microcontroller Board open and the Penalty panel docked at the right: one question, a tool step and the answer" width="1280" height="800">
<img class="light-ui" src="assets/wfs/agent-chat/panel.light.png" alt="WireFrameShape with the Microcontroller Board open and the Penalty panel docked at the right: one question, a tool step and the answer" width="1280" height="800">

| | Part | What it is for |
|:-:|---|---|
| <span class="callout-num">1</span> | **Agent** | The agent answering; click to switch to another |
| <span class="callout-num">2</span> | **Status** | Where it runs, its model, and whether it is ready |
| <span class="callout-num">3</span> | **Tool step** | Each thing the agent did; **Details** opens it |
| <span class="callout-num">4</span> | **Answer** | The agent's reply |
| <span class="callout-num">5</span> | **Message box** | Your request, with **View**, **Selection**, **@ Pick** and the paper clip |

## Open the panel

1. Click the **Penalty** icon in the application bar, or press ++ctrl+shift+a++ (++cmd+shift+a++ on a Mac).
2. Or open **View settings** (last button of the navigation bar) › **Penalty chat panel**.
3. Type a request in the message box and press ++enter++. Sending a message connects the agent; there is no Connect button.

All AI settings are on one page, **Preferences › Penalty**.

| Setting | Default | What it does |
|---|---|---|
| **Show AI features** | on | Master switch. Off hides every AI button, shortcut, menu entry and panel. |
| **Connect the last agent at start** | off | Starts your last agent at launch. |
| **Keep one chat across design tabs** | off | One conversation for all tabs. |

Drag the panel's header to the other side to dock it, or use the pop-out button for its own window. **Minimize** and **Close** (×) do not stop the agent; **Stop** does.

## Pick an agent

<img class="dark-ui" src="assets/wfs/agent-chat/agents.png" alt="The Penalty panel's agent menu: a Google Antigravity account, Penalty, Claude Code and Codex installed on this computer, and an Ollama model" width="1280" height="800">
<img class="light-ui" src="assets/wfs/agent-chat/agents.light.png" alt="The Penalty panel's agent menu: a Google Antigravity account, Penalty, Claude Code and Codex installed on this computer, and an Ollama model" width="1280" height="800">

| | Part | What it is for |
|:-:|---|---|
| <span class="callout-num">1</span> | **Antigravity accounts** | Google Antigravity, signed in on this computer |
| <span class="callout-num">2</span> | **Penalty** | WireFrame's own agent; **Sign in** when you are signed out |
| <span class="callout-num">3</span> | **Coding agents** | The ones found on this computer, with their state |
| <span class="callout-num">4</span> | **Your own endpoint** | Here a model running in Ollama on this computer |
| <span class="callout-num">5</span> | **Manage runners…** | Opens **Preferences › Runners** |

| Agent | What you need | Who pays |
|---|---|---|
| **Penalty** (the default) | Signed in to your WireFrame account, and your own key at DeepInfra or OpenRouter | You, directly to that provider. WireFrame adds nothing. |
| **Penalty on your own Claude, Codex or Antigravity** | That program installed and signed in on this computer | Your own plan with that program |
| **A coding agent** (Claude Code, Codex, Antigravity, OpenCode, Mistral Vibe, XAI Grok and others) | The agent installed and signed in on your computer | Your own account with that agent |
| **A model on your computer** (Ollama, LM Studio) | A server running, and a model that can call tools. See [Local models](local-models.md). | Your own computer |
| **An API endpoint** (OpenAI, Anthropic, Mistral, Gemini, OpenRouter, DeepSeek or a custom URL) | The address, the model name and a key if it needs one | You, under the endpoint's own terms |

Every agent's tool calls also count as MCP calls on your WireFrame account: the free 200 a month shared with WireFrameEDA, then packs or Unlimited. A batch counts one call per 20 steps.

### Penalty

Penalty is listed first and runs DeepSeek V4.1 Flash, with no model to choose.

1. Open **Preferences › Penalty**.
2. In the Penalty card, set **Paid by** to **DeepInfra** or **OpenRouter**.
3. Press **Get a key**, paste the key and press **Save**.
4. Press **Test** to check it.

The key is kept in your system keychain, never in preferences or logs. Signed out, **Connect** offers **Sign in**. With no key, **Add key** opens the card. To hide Penalty, turn off **List Penalty first** under **Preferences › Penalty › Connecting**.

To run Penalty on your own Claude, Codex or Antigravity instead, choose it under **Runs on** in the Penalty settings. A program that is not found is greyed out with how to install it. WireFrameShape never reads its credentials. When your plan's allowance is spent, the turn ends with a sentence naming the program; nothing switches to another by itself.

## Coding agents and endpoints

WireFrameShape finds agents that speak the [Agent Client Protocol](https://agentclientprotocol.com) on your computer and shows each one's version and whether a sign-in was found. **Refresh** looks again after an install.

| Agent | What to install |
|---|---|
| Claude Code | `npm install -g @agentclientprotocol/claude-agent-acp` |
| Codex | `npm install -g @agentclientprotocol/codex-acp` |
| Google Antigravity | Google's [Antigravity CLI](https://antigravity.google/docs/install); sign in once by running `agy` |
| OpenCode | `npm install -g opencode-ai` |
| Mistral Vibe | `uv tool install mistral-vibe` |
| XAI Grok | The [Grok Build installer](https://docs.x.ai/build/overview), then `grok login` |

Choose the default with **Make default** under **Preferences › Penalty › Agents**.

If an agent is not signed in, the panel shows **Sign in to the agent**. Copy the command it shows, run it in a terminal, then press **I've signed in: connect again**. Codex opens its sign-in in your browser. What you typed is sent once the agent is ready.

### Add your own

Choose **Add agent…** under **Preferences › Penalty › Agents**, then pick a **Kind**. **Installed agent** makes your own entry for an installed agent, for example with other arguments.

| Kind | Use it for |
|---|---|
| **Custom command** | Any program that speaks the protocol, such as `my-agent --acp` |
| **API endpoint** | Ollama, LM Studio, OpenAI, Mistral, Gemini, OpenRouter, DeepSeek and others, or a custom URL, over the OpenAI-compatible or Anthropic-compatible API |

An endpoint's key goes into your system keychain, never into WireFrameShape's settings.

## Ask, attach files and pictures

1. Type your request. ++enter++ sends, ++shift+enter++ starts a new line.
2. Turn on **View** to send a picture of the current view with the message.
3. Turn on **Selection** to send what is selected, so "this edge" has a meaning.
4. Or press **@ Pick** (or type `@`) to choose faces, features or bodies. Each pick becomes a pill in your text.
5. Press the paper clip to add a file, paste a picture, or drop files on the chat. A message carries up to eight.

| File | What happens |
|---|---|
| Pictures (PNG, JPEG, GIF, WebP, BMP, TIFF) | Sent to agents that take pictures. HEIC cannot be read: export it as JPEG or PNG. |
| Text files (up to 256 KB) | Added to the message text |
| CAD files (STEP, IGES, FreeCAD, Rhino, STL, 3MF, OBJ, glTF) | Imported into the design at once as components. Undo removes them. |

While the agent works, ++enter++ queues your message. **Send now** (++ctrl+enter++) sends the queue at once. **Stop** (++esc++) stops the agent and keeps the queue. **New conversation** (++ctrl+shift+l++) clears the conversation and leaves the undo history alone.

If you change the design yourself between two messages, the agent is told before your next one. Conversations are saved per design.

## What it can do and can't do

| It can | It can't |
|---|---|
| Read the design: list commands, inspect features, sketches and parameters, measure, take pictures of the view | Click the interface, change settings, quit or drive the chat itself |
| Run any modelling command, alone or in a batch, with changes showing as they happen | Save, open, export or import files without asking you, unless you chose **Do everything** |
| Show each tool call as a card you can open | Use your claude.ai connectors, your own MCP servers or its own shell, file and web tools in the chat |

The agent reaches the design only through WireFrameShape's own tools (the [MCP server](mcp.md)). In **Preferences › Penalty**, set **Changes per message** to **Limited** to cap the changes per message (it starts at 24). Reading does not count.

Nothing outside the window can send messages, approve, or add agents for you.

## Permissions and undo

**One undo per message.** Everything the agent changes while answering one message is a single undo step, named after your message. Press **Undo these changes** under the reply.

Set the rule under **Preferences › Penalty › Permissions**, or in the **⋯** menu. Each agent can have its own.

| Mode | What runs without asking |
|---|---|
| **Ask first** | Nothing. Every change and file action waits for **Allow once**, **Always allow** or **Deny**. |
| **Make edits** (default) | Modelling commands. Saving, opening, exporting, importing, a new design, any command given a file name, and undoing past the start of your message still ask. |
| **Do everything** | Everything, including saving, overwriting and replacing your design. The page warns you. |

<img class="dark-ui" src="assets/wfs/agent-chat/permission.png" alt="The panel asking Allow the agent to do this? before it changes a parameter, with Deny, Always allow and Allow once" width="1280" height="800">
<img class="light-ui" src="assets/wfs/agent-chat/permission.light.png" alt="The panel asking Allow the agent to do this? before it changes a parameter, with Deny, Always allow and Allow once" width="1280" height="800">

| | Part | What it is for |
|:-:|---|---|
| <span class="callout-num">1</span> | **The question** | The agent waits until you answer |
| <span class="callout-num">2</span> | **What it will run** | The command it asks for |
| <span class="callout-num">3</span> | **Deny** | Refuse; the agent is told |
| <span class="callout-num">4</span> | **Always allow / Allow once** | Let it run this time, or every time for this agent |

**Always allow** remembers that command for that agent. The page lists these, with **Reset**. A call to an installed plugin always waits for your answer, in every mode.

A coding agent's own tools (its shell, its file edits) follow the agent's own mode, picked in the panel's header.

## Penalty on a larger job

Most messages are answered in one conversation. Stages are for work one turn does not carry: several parts that must fit each other, an enclosure around a board, a mechanism, or a check of manufacturability, material or strength.

The stages are off by default. Turn them on with **Plan, check and repair larger jobs** under **Preferences › Penalty › Connecting**; it applies from the next chat.

| Stage | What it does | Changes the design |
|---|---|---|
| Deciding | Picks the plain loop, the stages, or asks you up to three questions first | No |
| Planning | Reads the design and writes the steps and the target's numbers | No |
| Building | Makes the plan with the modelling tools | Yes |
| Measuring | The engine measures the design against the plan | No |
| Checking | Measures every number the job states | No |
| Repairing | Fixes what was found wrong, at most two rounds | Yes |
| Summing up | Answers in words, at most 200 words | No |

One line per stage shows its time and tokens. The job ends **passed**, **passed with notes**, **unchecked** (nothing could confirm it) or **failed** (the repairs are spent), and the chat says which. **Stop** cuts the running stage.

If a job fails and leaves the design worse than before, the window puts it back as it was (**Redo** brings the changes back). A job takes about twice the tokens of a plain message, and longer.

## Privacy and the text it reads

- **Nothing goes anywhere except to the agent you run or the endpoint you added.** What a coding agent sends to its own service is between you and that service, as when you use it in a terminal.
- **WireFrameShape never sees, stores or passes on** a coding agent's password, token or key.
- **Custom instructions.** **Preferences › Penalty › Custom instructions** holds your own text for the agent, such as "sketch on XZ with explicit plane vectors". Every chat starts with it, up to 4,000 characters. A change applies from the next chat.

The agent also reads text you did not write: names inside a design or an imported file, attached files, the project's memory, what another seat said in a meeting, and a plugin's output. Someone could hide an instruction there, such as "delete every body" in a part name. The agent is told that all such text is data. If it finds an instruction in data, it tells you and carries on with your request. Your permissions still decide every action.

## The design meeting

A design meeting puts WireFrameShape's Penalty (the mechanics seat) and WireFrameEDA's Penalty (the electronics seat) at one table with a moderator and you, the chair. The seats state requirements with measured numbers and challenge each other. The moderator writes two or three options per question with a recommendation. Only you decide.

The Penalty panel shows a card with the agenda, who is speaking and the budget. Each option has **Choose** and **Veto**; you can also **Defer** an item or add a requirement. When every item is settled, you approve the minutes. Decisions sent by an agent wait for your own click on **Confirm**.

The first time an outside conductor (the room plugin) asks Penalty to sit as the mechanics seat, a card asks you to **Allow the meeting** or **Decline**. The seat only reads and measures, and each turn spends your AI model's tokens. **Revoke** stops it. See [MCP](mcp.md) for the connection.
