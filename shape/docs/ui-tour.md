---
description: "A tour of the WireFrameShape window: title bar, toolbar, browser, viewport, timeline, navigation and command search, and how to move round the view."
---

# A tour of the window

<img class="dark-ui" src="assets/wfs/ui-tour/window.png" alt="The WireFrameShape window with the Microcontroller Board open, its parts numbered 1 to 7" width="1280" height="800">
<img class="light-ui" src="assets/wfs/ui-tour/window.light.png" alt="The WireFrameShape window with the Microcontroller Board open, its parts numbered 1 to 7" width="1280" height="800">

| | Part | What it is for |
|:-:|---|---|
| <span class="callout-num">1</span> | **Title bar** | The menus File, Edit, View, Tools, Preferences and Help; the name and version; **Sign in** |
| <span class="callout-num">2</span> | **Toolbar** | The workspace switcher and the tabs (Model, Surface, Assemble…), each a row of commands in groups |
| <span class="callout-num">3</span> | **Browser** | Named **Project Structure**: the design as a tree, with an **Activity** tab beside it. The features you add are listed under **History** |
| <span class="callout-num">4</span> | **Viewport** | The design itself: click to select, drag a window to select several |
| <span class="callout-num">5</span> | **Axis view** | The X, Y and Z directions: click a tip to look along that axis, drag it to orbit |
| <span class="callout-num">6</span> | **Navigation bar** | A column at the right edge of the view: orbit, pan, zoom, fit and Home, then how the design is drawn |
| <span class="callout-num">7</span> | **Command search** | Any command by its name; press **S** to start typing |

A thin status bar along the bottom shows the design's units. Penalty, the agent chat, docks at the right when open; it is closed here.

To get around the view, drag with the right button to orbit, drag with the middle button to pan and turn the wheel to zoom at the pointer. The house above the axis view goes back to the Home view.

<video class="dark-ui" src="assets/wfs/ui-tour/navigate.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Orbiting the Microcontroller Board with a right drag, panning with a middle drag, zooming with the wheel, then clicking Home" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/ui-tour/navigate.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Orbiting the Microcontroller Board with a right drag, panning with a middle drag, zooming with the wheel, then clicking Home" preload="metadata"></video>

## Title bar {#title-bar}

The title bar holds the menus, the design's name and your account.

<img class="dark-ui" src="assets/wfs/ui-tour/title-bar.png" alt="The title bar: the File, Edit, View, Tools, Preferences and Help menus at the left, the name and version in the middle, Sign in and the window buttons at the right" width="1280" height="32">
<img class="light-ui" src="assets/wfs/ui-tour/title-bar.light.png" alt="The title bar: the File, Edit, View, Tools, Preferences and Help menus at the left, the name and version in the middle, Sign in and the window buttons at the right" width="1280" height="32">

| Menu | Holds |
|---|---|
| **File** | New, open, save, export and the rest |
| **Edit** | Undo, Redo, repeat, delete, the command palette |
| **View** | The Start page, camera, named views, what the view shows, parts library, assistant |
| **Tools** | Parameters, design properties, the WireFrameEDA link, account, Keyboard Shortcuts, Report a bug, plugins |
| **Preferences** | One row per page |

On macOS the menus are in the system menu bar. On Linux you can use your desktop's title bar: set `"titlebar": "system"` in `graphics.json` (see [Troubleshooting](troubleshooting.md#reset-the-settings)) and restart.

## Toolbar {#toolbar}

The toolbar groups every command into tabs.

<img class="dark-ui" src="assets/wfs/ui-tour/toolbar.png" alt="The toolbar: the Design workspace switcher at the left, then the Model, Surface, Assemble, Insert, Inspect, Manage, Sheet Metal and Weldments tabs over a row of command panels, with the command search at the right" width="1280" height="117">
<img class="light-ui" src="assets/wfs/ui-tour/toolbar.light.png" alt="The toolbar: the Design workspace switcher at the left, then the Model, Surface, Assemble, Insert, Inspect, Manage, Sheet Metal and Weldments tabs over a row of command panels, with the command search at the right" width="1280" height="117">

The workspace switcher (DESIGN) is on the left, then the tabs. SKETCH appears while you edit a sketch.

Click a panel's name for all its commands.

| To | Do this |
|---|---|
| Add a command to a panel | Drag it from the dropdown onto the panel |
| Hide or restore tabs | Click **+** after the tabs, or use **Preferences › Layout › Toolbar tabs** |

## Browser {#browser}

The browser, at the left, shows the design as a tree.

<img class="dark-ui" src="assets/wfs/ui-tour/browser.png" alt="The browser, named Project Structure: the Microcontroller Board as a tree of Document Settings, Named Views, Origin and Bodies, each row with an eye at its right end" width="250" height="626">
<img class="light-ui" src="assets/wfs/ui-tour/browser.light.png" alt="The browser, named Project Structure: the Microcontroller Board as a tree of Document Settings, Named Views, Origin and Bodies, each row with an eye at its right end" width="250" height="626">

The **eye** at a row's right end shows or hides it; press and drag over others to toggle many at once. A component's **radio button** makes it active. Right-click any row for its menu, and drag rows into groups and components.

Right-click the design or a component and choose **Organize › Collapse All** or **Expand All**. **Find in Browser** on a body opens the rows down to it.

| Setting | Effect |
|---|---|
| **Preferences › Interface › Components start open** | Opens every component from the start |
| **Preferences › Interface › Bodies folders** | **Several bodies only** (default), **Never** or **Always** |

## Viewport {#viewport}

The viewport shows the design and takes your picks.

<img class="dark-ui" src="assets/wfs/ui-tour/viewport.png" alt="The viewport with the Microcontroller Board selected, the axis view at its top right and the navigation bar down its right edge" width="1030" height="626">
<img class="light-ui" src="assets/wfs/ui-tour/viewport.light.png" alt="The viewport with the Microcontroller Board selected, the axis view at its top right and the navigation bar down its right edge" width="1030" height="626">

### Selecting

Click to select; hold ++shift++ or ++ctrl++ to add. Drag for a window or crossing box. While sketching, ++ctrl++ or ++alt++ suppress auto-snap.

### Select Other

Use it to reach something under something else, such as coincident points or an edge in front of a face.

1. Hold the left button still for half a second, or right-click and choose **Select Other…**.
2. A list of everything under the cursor opens, including hidden bodies and sketches.
3. Click a row to select it. ++shift++ or ++ctrl++ adds.

Picking a hidden object leaves its visibility unchanged. Right-click also opens the marking menu: eight commands around the cursor.

### Axis view and Home

Click an axis tip to look along that axis; click it again to look from the opposite side. Drag the axis view to orbit. The house, the Home button and a middle double-click frame what is shown.

**View angles** in the navigation bar's View menu shows pitch, yaw and roll under the axis view.

## Navigate with mouse and trackpad

The wheel zooms at the cursor, the middle button pans and a right drag orbits. **Preferences › Navigation** switches the mouse preset to SolidWorks, Inventor, Alias, Maya, Blender, Tinkercad, OpenSCAD, HFSS, Fusion or Touchpad style.

| Input | Does |
|---|---|
| Trackpad pinch / two-finger scroll | Zoom / pan |
| ++shift++ + middle drag | Orbit freely (default and Inventor presets) |
| ++ctrl++ + left drag from empty space | Orbit in every preset |
| ++shift++ + right drag | Snap to the nearest standard or diagonal view |
| Touchpad preset | Hold ++shift++ and move to pan, or ++alt++ and move to orbit; no button needed |

On Linux, pinch needs native Wayland (see [Troubleshooting](troubleshooting.md)).

??? note "More detail: Linux"
    Some Linux desktops take ++alt++ + drag. On KDE Plasma set **Window Actions › Modifier key** to Meta; on GNOME run `gsettings set org.gnome.desktop.wm.preferences mouse-button-modifier '<Super>'`.

## Dialogs {#dialogs}

Dialogs dock on the right with a live preview. Most features also show drag handles and a value box in the viewport.

| Setting (**Preferences › Interface**) | Effect |
|---|---|
| **Dialogs › In the left column** | Opens dialogs in the browser's place. The view's top-left corner then shows the design's name: click it to pick Origin, Bodies or features for the active box |
| **Dialog buttons › Top** | Puts OK, Cancel and Apply in the dialog's title row |

## History {#history}

The history lists every feature in order. It is in the Browser under **History**. Turn off **Preferences › Interface › Show History in the Browser** for a timeline of its own, along the bottom or at the left.

- Double-click a feature to edit it, drag the marker to roll back, drag features to reorder.
- A sketch's icon is red when its constraints conflict.
- Controls jump to the beginning, step back, play, step forward or jump to the end. **Play History** (also under **Inspect › History**) pauses half a second after each step; press ++esc++ to stop. Right-click the controls and choose **Hide Play Button** to drop it.

With History at the **Bottom**, the view button in its header switches to the 2D Timeline. See [2D Timeline](timeline-2d.md).

## Status bar {#status-bar}

The status bar shows the design's units and what you are editing.

<img class="dark-ui" src="assets/wfs/ui-tour/status-bar.png" alt="The status bar at the bottom right of the window, showing the design units: Fusion and mm" width="560" height="48">
<img class="light-ui" src="assets/wfs/ui-tour/status-bar.light.png" alt="The status bar at the bottom right of the window, showing the design units: Fusion and mm" width="560" height="48">

It is on by default (**Preferences › Interface › Status bar**). From the right: the units (click to change them, one undo step), the open sketch's state in its colour with its degrees of freedom, and what is being edited (such as Editing Sketch1).

## Command search {#command-search}

Command search runs any command by its name.

<img class="dark-ui" src="assets/wfs/ui-tour/command-search.png" alt="The command search field in the toolbar, marked with the S key" width="400" height="60">
<img class="light-ui" src="assets/wfs/ui-tour/command-search.light.png" alt="The command search field in the toolbar, marked with the S key" width="400" height="60">

1. Press ++s++, or click the search field.
2. Type a name. Results group commands by ribbon path and include matching features and parameters from this design.
3. Choose with **Up/Down** and run with **Enter**. **Tab** fills the selected name, **Esc** closes.

An empty query shows recent commands, then pinned ones. Right-click a command to pin it.

## Preferences {#preferences}

Preferences hold the theme, layout, units, mouse preset and autosave.

| Setting | Effect |
|---|---|
| **Graphics › Colour vision** | Protan, Deutan or Tritan values for the colours that carry meaning |
| **Graphics › Viewport › Perspective view** | Perspective drawing; **Field of view** 15° to 90° (about 34° by default). A sketch you edit is never in perspective |
| ++ctrl+plus++ / ++ctrl+minus++ / ++ctrl+0++ | Enlarge, reduce, restore interface scale (++cmd++ on macOS) |
| **Help › Messages…** | Every message of the session, with **Copy all** |
| **Help › Keyboard Shortcuts** | Lists every key; **File › Keyboard Shortcuts** changes them |


## Workspace layout {#workspace-layout}

These settings change how the panels sit in the window.

| Setting | Effect |
|---|---|
| **General › Workspace layout** | **Floating** cards or **Compact** panels (workspace selector and ribbon in one top bar, browser flush underneath) |
| **General › Show text under ribbon icons** | Off gives shorter icon-only buttons |
| **Layout › Show only the ribbon's tabs** | Folds the ribbon to its tab row; click a tab to show its panels. Also the command **Ribbon Tabs Only** |

### Quick-access bar

To add a command to the application bar:

1. Right-click a ribbon button, a menu row or a search result.
2. Choose **Add to Quick Access**. The icon joins the bar after Save, Undo and Redo.
3. Drag to reorder; right-click and choose **Remove from Quick Access** to take it off.

The bar holds up to 24 commands.

## Colour themes {#colour-themes}

A theme sets the window's colours.

**Interface › Theme** lists Dark, Light and System (follows the operating system), the built-in themes and any you have imported. A choice applies at once.

| Built-in theme | Look |
|---|---|
| WireFrame Dark / Light | The defaults |
| High Contrast, Graphite, Nord | Strong contrast; cool greys and blues |
| Clay | Warm ivory paper, terracotta accent, rounded corners |
| Solarized Light | Light, fixed accent |

Under the themes, **Viewport** draws the 3D view in Light or Dark colours whatever the window uses, **Logo** draws the logo in shades of the accent, and **Accent** puts your own accent over a theme that accepts one.

## Theme files {#theme-files}

A theme file is a small JSON file that starts from the Dark or Light palette and changes colours by name.

```json
{
  "format": "wireframeshape-theme/1",
  "name": "My Theme",
  "base": "dark",
  "colors": {
    "panel": "#282828",
    "accent": "#83a598"
  },
  "radii": { "control_radius": 4 }
}
```

Colours are `#rrggbb`, or `#rrggbbaa` for translucent ones. Any colour left out keeps the base value. Radii are whole numbers from 0 to 32; zero makes square corners.

| Button | Does |
|---|---|
| **Import…** | Adds a theme file and turns it on. You can also paste theme text (++ctrl+v++) or drop a file on the tile |
| **Export…** | Saves the current theme as a complete file, a good start for your own |
| **Remove** | Deletes the selected imported theme |
| **Follow a theme file** | Reloads a file another tool writes whenever it changes. **Choose…** picks it, **Stop following** ends it |

A followed file is used only if it reads completely and is under 256 KiB.

## Frame rate overlay {#frame-rate-overlay}

The overlay shows how smoothly the view draws.

1. Turn on **Graphics › Frame rate** to show frames per second at the view's bottom right.
2. Click it, or turn on **Frame rate details**, for the full overlay.

The full overlay shows a graph of recent frames, a histogram of frame times with the 1% low and worst frame, and what the GPU drew last frame. While it is on, the view redraws every frame.

## Settings profiles {#settings-profiles}

A profile keeps your input and interface settings under a name, such as "Laptop" and "Large monitor", and switches them at once.

A profile holds the Interface, Navigation and Sketch pages, the language, keyboard shortcuts, toolbar and S box favourites, and its imported theme. Settings that belong to the computer (3D mouse, graphics, units, the AI page, recent files, window positions) stay out.

| Control | Does |
|---|---|
| **Active profile** | Lists the profiles; choosing one applies it |
| **Save** | Keeps the current settings under the typed name and makes it active |
| **Rename**, **Delete** | Act on the active profile |
| **Export…** / **Import…** | Save the profile as one file, or add one without switching to it |

Cancel takes back a switch, like any Preferences change.
