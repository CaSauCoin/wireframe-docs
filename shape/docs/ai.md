---
description: "Three ways to use AI in WireFrameShape: Penalty and agent chat in a side panel, your own AI app over MCP, or a model on your computer."
---

# AI in WireFrameShape

You can use AI with WireFrameShape in three ways. In all of them the agent works on the design that is open, through WireFrameShape's own tools.

| Way | What you need | The model runs on | Page |
|---|---|---|---|
| **Penalty or a coding agent in the side panel** | The desktop app. For Penalty: your WireFrame account and your own key at DeepInfra or OpenRouter, or your own Claude Code, Codex or Antigravity. For a coding agent: that agent, signed in. | The provider or agent you chose, on your account with it | [Agent chat](agent-chat.md) |
| **Your own AI app, over MCP** | WireFrameShape open and signed in, and an MCP client such as Claude Desktop, Claude Code or Cursor | Your AI app, on your account with it | [MCP](mcp.md) |
| **A model on your computer** | Ollama, LM Studio or another OpenAI-compatible server, and a model that can call tools | Your own computer | [Local models](local-models.md) |

<img class="dark-ui" src="assets/wfs/agent-chat/panel.png" alt="WireFrameShape with the Penalty panel docked at the right: a question, a tool step and the answer" width="1280" height="800">
<img class="light-ui" src="assets/wfs/agent-chat/panel.light.png" alt="WireFrameShape with the Penalty panel docked at the right: a question, a tool step and the answer" width="1280" height="800">

## Penalty and agent chat

Agent chat is a side panel where you type a request and the agent changes the design. Penalty is WireFrame's own agent and is listed first. You can also pick a coding agent you already use, such as Claude Code, Codex or Google Antigravity, or an endpoint of your choice. Attach pictures, files and your selection to a message. See [Agent chat](agent-chat.md).

## Your own AI app over MCP

If you already work in an AI app, connect it to the open WireFrameShape window. **Connect AI assistants…** in **Preferences › Penalty › Agents through MCP** adds WireFrameShape to the clients it finds on your computer, with no key to paste. The agent then works in the window through the same commands as the toolbar, and every tool call counts as one of your account's MCP calls. See [MCP](mcp.md), and [MCP tools](mcp-tools.md) for the list of tools.

## A model on your computer

A model running on your computer can work in the same side panel. Add your server under **Preferences › Penalty › Agents › Add agent…**, then pick it in the panel. Not every model calls tools well, so [Local models](local-models.md) lists which ones passed a standard test.

## What is the same for all of them

- **Only WireFrameShape's own tools.** The agent reads and changes the open design through them. It cannot change your settings, and it clicks the interface only if you allow that.
- **You decide what it may do.** In the side panel, **Ask first**, **Make edits** and **Do everything** control what runs without a question.
- **One undo step per message** in the side panel: everything the agent did for one request is taken back together.
- **Keys stay in your keychain.** An endpoint's key is kept in your system keychain and never in WireFrameShape's settings.
- **One balance.** Every agent's tool calls count as MCP calls on your WireFrame account.
