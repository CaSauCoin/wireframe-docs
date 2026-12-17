---
description: "Install WireFrameShape on Windows, macOS or Linux, sign in, open the sample design and learn the start page."
---

# Getting started

The desktop program is `wireframeshape`. The MCP bridge for AI assistants, `wfs-mcp-server`, is
installed beside it (see [MCP](mcp.md)). Designs are saved as `.sc`; older `.wireframeshape`
designs still open, and Save keeps their name.

## Install

Download the installer for your system from
[wireframe.com.vn/go/wfs/download](https://wireframe.com.vn/go/wfs/download). There are three
(`<version>` is the release number):

| System | File |
|---|---|
| Linux (x86-64) | `WireFrameShape_v<version>_amd64.deb` |
| macOS (Apple silicon) | `WireFrameShape_v<version>_macOS.dmg` |
| Windows (64-bit) | `WireFrameShape_v<version>_Setup_Windows_x64.exe` |

WireFrameShape is freeware: free to use, all rights reserved, under the
[WireFrame Terms of Service](https://wireframe.com.vn/legal/terms), which you accept by installing
or using it.

### Windows

Run the Setup file. It installs for your user account only, so it asks for no administrator
password, and puts the program under `%LOCALAPPDATA%\Programs\WireFrameShape`. It adds a Start menu
entry (a desktop icon is an option, off by default) and makes WireFrameShape the program that opens
`.sc` designs.

The installer is not signed, so on the first run Windows SmartScreen may say it protected your PC.
Choose **More info**, then **Run anyway**.

### macOS

WireFrameShape needs macOS 11 or later on Apple silicon. Open the `.dmg` and drag WireFrameShape to
Applications.

The app is signed ad hoc and not notarized by Apple, so macOS blocks the first launch and says it
could not verify the app. Click **Done**, open **System Settings › Privacy & Security**, scroll to the
message about WireFrameShape, click **Open Anyway** and confirm. Later launches open normally. (On
macOS 14 and earlier, Control-clicking the app and choosing **Open** does the same.)

### Linux

Install the package with apt, from the folder you downloaded it to:

```sh
sudo apt install ./WireFrameShape_v<version>_amd64.deb
```

The package puts `wireframeshape` and `wfs-mcp-server` in `/usr/bin`. Start WireFrameShape from the
application menu or with `wireframeshape`.

### Opening files

`wireframeshape part.step` opens a STEP, IGES, 3MF, STL or OBJ file as a new design, and
`wireframeshape design.sc` opens a saved design.

## Sign in

WireFrameShape needs a WireFrame account. On start it shows a sign-in screen, and nothing else of
the app is reachable until you sign in. **Sign in** opens a page in your browser; when you finish
there, the app is signed in, and it keeps the sign-in in your system keychain for the next start.
What an AI agent does through MCP is counted against your account.

## Update and uninstall

The app tells you when a newer release is out: see [Updates and privacy](updates.md).

- Windows: **Settings > Apps**, choose WireFrameShape, then **Uninstall**.
- macOS: drag WireFrameShape from Applications to the Bin.
- Linux: `sudo apt remove wireframeshape`.

Your saved designs stay where you put them.

## Using the app

### The start page

WireFrameShape opens on the start page; **View › Start page** brings it back.

<img class="dark-ui" src="assets/wfs/getting-started/start.png" alt="The start page, numbered 1 to 6" width="1280" height="800">
<img class="light-ui" src="assets/wfs/getting-started/start.light.png" alt="The start page, numbered 1 to 6" width="1280" height="800">

| | On the start page | What it does |
|:-:|---|---|
| <span class="callout-num">1</span> | **New design** | Starts a design in millimetres; **New design, inches** beside it starts one in inches |
| <span class="callout-num">2</span> | **Open…** | Opens a saved `.sc` design |
| <span class="callout-num">3</span> | **Import…** | Opens a STEP, IGES or mesh file as a new design |
| <span class="callout-num">4</span> | **Recent** | The designs you opened or saved lately |
| <span class="callout-num">5</span> | **Samples** | Finished designs to explore and change |
| <span class="callout-num">6</span> | **Side menu** | New, open, recover, save, export, design properties, preferences, keyboard shortcuts, crash reports and About |

A sample opens as an ordinary design you can change; a click on its tile is enough.

<video class="dark-ui" src="assets/wfs/getting-started/sample.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Clicking the Microcontroller Board tile on the start page: the sample opens, and the view turns to look round it" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/getting-started/sample.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Clicking the Microcontroller Board tile on the start page: the sample opens, and the view turns to look round it" preload="metadata"></video>

From there, [A tour of the window](ui-tour.md) shows what's where, and
[Sketching step by step](sketching.md#start-a-sketch) starts a part of your own.

### Units

Units are millimetres and degrees unless an expression says otherwise (`"1 in"`, `"30 deg"`),
and Z is up.
