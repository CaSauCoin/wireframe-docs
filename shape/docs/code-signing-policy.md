---
description: "How WireFrameShape releases are built and signed, and what the app sends."
---

# Code signing and privacy

## What is signed

WireFrameShape is built by WireFrameEDA's release workflow, on WireFrameEDA's own build machines, and
every release is checked and published by hand. Each release lists the SHA-256 of every file in
`SHA256SUMS`, linked from the [download page](https://wireframe.com.vn/go/wfs/download).

- **macOS:** the app is signed ad hoc and is not notarized by Apple, so the first launch needs
  **System Settings › Privacy & Security › Open Anyway** (see [Getting started](getting-started.md)).
- **Windows:** the Setup installer, the app (`wireframeshape.exe`) and the MCP bridge
  (`wfs-mcp-server.exe`) are not signed yet, so SmartScreen asks you to confirm the first run.
- **Linux:** the `.deb` is not signed; check it against `SHA256SUMS`.

## Who makes it

WireFrameShape is made by WireFrameEDA. Questions and problems: **Report a bug** in the title bar, or
write to support@wireframe.com.vn.

## Privacy

WireFrameShape sends nothing about your designs unless you ask it to. It talks to the network for
these, and only these:

- **Your WireFrame account** (`wireframe.com.vn`): signing in, this computer as one of your
  devices, and the count of calls AI agents make through MCP, which your plan covers. The count says
  how many calls were made and which AI client made them, not what they did.
- **The update check** asks `download.wireframe.com.vn` whether a newer release exists, at start and
  once a day; see [Updates and privacy](updates.md) to turn it off.
- **A problem report** goes to `tickets.wireframe.com.vn` only when you send one, after you have
  read what it holds.
- **Penalty with an online model** sends your chat to the model provider you chose, only when you
  set it up and use it.

WireFrameShape 1.0.1 collects no usage statistics. The
[WireFrame privacy policy](https://wireframe.com.vn/legal/privacy) covers the account and what the
servers keep.
