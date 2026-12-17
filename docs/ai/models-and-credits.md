---
description: WireFrame's AI Copilot runs on your own model key — how to set it, what a plan's AI credit is, and exactly what is sent where.
---

# Your AI Model and Your Data

The AI Copilot runs on **your own model key**, with DeepInfra or OpenRouter. That provider bills you for the model time and WireFrame adds nothing. Some accounts are also granted an **AI credit** by agreement; where the account has one, you can choose it in the settings instead. This page covers the key, the credit, and what leaves your computer.

Open the settings with **Preferences ▸ AI Assistant**, or the **⋮** menu of the AI Copilot panel ▸ **AI settings…**.

## Your key

- On the **AI Assistant** page, choose a provider and paste a key from that provider's site. **Get a key** shows where. With no key and no credit, AI requests stop on your computer and the app tells you to add one.
- The key is kept on your computer. Each request carries it, through WireFrame's AI service, to the provider it was issued for; the service forwards it with that one request and never writes it to a database, a log or a backup.
- Your provider shows what the key has left. The **Credit left** line appears only on an account that was granted a plan's AI credit; one credit is **$0.01 of AI use**.

## Plans and the AI

| Plan | AI Copilot |
|---|---|
| **Free** | Every design tool and the AI Copilot, on your own key, with no time limit; MCP with a monthly allowance of calls |
| **Pro**, **Max** | Granted by agreement: the AI Copilot may also run on a monthly AI credit, and more devices |
| **Enterprise** | By agreement |

[MCP packs and MCP Unlimited](https://wireframe.com.vn/pricing#mcp) add calls for your own agent; they do not pay for model time. Your model key, in turn, pays for model time only: MCP calls count the same with it as without ([how calls are counted](mcp.md#how-calls-are-counted)). **The Copilot is free to chat; agent work counts calls:** each tool the Copilot calls is one MCP call, as your own agent's are, and a conversation in which it calls no tool counts nothing. With no calls left, the Copilot still answers, in words. Current prices and device counts are on the [pricing page](https://wireframe.com.vn/pricing). The design tools — schematic, PCB, 3D, checks, simulation and fabrication export — never depend on the AI.

## What is sent, and where

- **Your projects stay on your computer.** WireFrame has no cloud copy of your design.
- A Copilot request carries **only what that request needs**: your message, and the part of the design it is about — a block, a net, the BOM rows in question, a datasheet page.
- Requests go through WireFrame's AI service, which adds WireFrame's instructions and forwards them, with your key, to your provider. It records which task was run and what it cost — **not** the contents of your messages or your design.
- The design tools work **offline**. The app confirms your plan with WireFrame at least every 14 days; until then it keeps working without a network.

## Troubleshooting

| You see | What to do |
|---|---|
| *The AI Copilot runs on your own model key…* | Open AI Settings, choose DeepInfra or OpenRouter and paste a key from that site |
| *This period's AI credit is used up* | Add your own model key in AI Settings, or wait for your plan to renew |
| *The WireFrame AI service is busy right now* | Wait a minute and ask again; WireFrame also retries by itself |
| *Sign in to WireFrame to use the AI* | Sign in from the account menu; your session may have expired |

## See also

- [AI Copilot overview](index.md)
- [Copilot commands](commands.md)
- [FAQ](../faq.md)
