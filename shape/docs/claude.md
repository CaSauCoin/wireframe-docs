---
description: "Add the WireFrame plugin repository to Claude and install the plugin, so Claude can work in the app you have open."
---

# Use it from Claude

WireFrameShape has a built-in MCP server: an agent such as Claude Code or Codex can work in the open app, in
plain language. Every package installs the app's MCP bridge, `wfs-mcp-server`, beside the app.

## Add the plugin

The plugin comes from the public repository `CaSauCoin/wireframe-claude`. Type these two lines in Claude (the
desktop app's Code tab, or `claude` in a terminal):

```
/plugin marketplace add CaSauCoin/wireframe-claude
/plugin install wireframe@wireframe
```

Or run the same steps from a terminal, outside Claude:

```
claude plugin marketplace add CaSauCoin/wireframe-claude
claude plugin install wireframe@wireframe
```

The plugin holds the WireFrameShape and WireFrameEDA tools and the design meeting room. It works on Linux and
macOS only.
