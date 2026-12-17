---
description: "WireFrameShape is a parametric 3D CAD application written in pure Rust. Sketch on a plane, constrain and dimension the sketch, turn profiles into solids with features on a timeline, and change a parameter to watch the whole timeline rebuild."
---

# Introduction

WireFrameShape is a parametric 3D CAD application written in pure Rust.
Sketch on a plane, constrain and dimension the sketch, turn profiles
into solids with features on a timeline, and change a parameter to watch the whole timeline
rebuild.

<img src="assets/wfs/introduction/rc2-car.jpg" alt="RC-2, an off-road RC car designed in WireFrameShape, one design file per part, shown in its renderer" width="1280" height="720">

It comes as:

- a **desktop app** for Windows, macOS and Linux;
- an **MCP bridge**, `wfs-mcp-server`, installed beside the app, so an AI assistant such as Claude
  Code can work in the window you have open (see [MCP](mcp.md)).

Everything you can do is a *command* with parameters. The toolbar, the dialogs and AI agents all run
the same commands, so anything you can click you can also hand to an agent.

Sketching, solid modelling, parameters, assemblies with joints, sheet metal and plastic parts work
today. New designs are saved as `.sc`; designs saved as `.wireframeshape` still open, and Save keeps
their name.

The pages that follow are the user guide: start with [Getting started](getting-started.md).

WireFrameShape is freeware: free to use under the [WireFrame Terms of Service](https://wireframe.com.vn/legal/terms),
with all rights reserved by WireFrameEDA. Parts of it come from SolidCraft and stay under the MIT or
Apache-2.0 licence; their notices ship with the app. It is independent: behaviour is designed from public
documentation, general CAD conventions and user feedback, and reference tests use analytic
values and open-source tools. WireFrameShape is not affiliated with Autodesk, Dassault Systèmes,
PTC or any other CAD vendor; product names such as Fusion, SolidWorks and Onshape are trademarks of
their respective owners, named only to describe compatibility.
