---
description: "What to do when WireFrameShape won't start, a design won't open, or the graphics misbehave: safe mode, resetting settings and fixes by symptom."
---

# Troubleshooting: WireFrameShape won't start

Find your symptom in the table, then follow the link or the short fix.

| Symptom | What to do |
|---|---|
| The app won't start, or closes at once | [Start in safe mode](#start-in-safe-mode) |
| A design won't open or hangs while opening | [A design won't open](#a-design-wont-open) |
| Settings seem broken | [Reset the settings](#reset-the-settings) |
| "No graphics adapter", or nothing happens | [Graphics problems](#graphics-problems) |
| The window closed and came back saying the graphics device was reset | [Graphics problems](#graphics-problems) |
| Text looks blurry on Linux with display scaling | [Linux display and path tracing](#linux-display-and-path-tracing) |
| Trackpad pinch does nothing on Linux | [Linux display and path tracing](#linux-display-and-path-tracing) |
| "This design was saved by a newer version" | Open it with the current version of WireFrameShape. Recent versions open it with a notice, and a feature they can't read shows an error on the timeline; update to build it |
| Save As says the file can't be found (Windows) | [Save As fails in Documents](#save-as-fails-in-documents-windows) |

## Start in safe mode

Safe mode starts with default settings (yours stay as they are), skips the "Recover unsaved design?" offer and uses the software renderer without anti-aliasing. It still autosaves, and the next normal start offers what it kept.

| System | Command |
|---|---|
| Windows | `wireframeshape.exe --safe-mode` in a terminal in the install folder, or add ` --safe-mode` to the end of a shortcut's *Target* |
| macOS | `open -a WireFrameShape --args --safe-mode` |
| Linux | `wireframeshape --safe-mode` |

If two launches in a row stop before the window opens, the next one starts in safe mode by itself.

### Safe graphics mode

If a launch stops before it is up, or the graphics device is lost, the next launch starts in safe graphics mode: your graphics card, drawn the plain way, with no anti-aliasing, ambient occlusion, blur, studio shading or GPU path tracer. The view says "Started in safe graphics mode". Click **Try full graphics** to go back at the next start.

If two full-graphics launches in a row fail, safe graphics mode stays on until you click it. You can try it yourself with **Preferences › Graphics › Start in safe graphics mode** (next launch only).

## A design won't open

A design that stopped the app while it was being reopened is skipped once. The next start says which design it was and opens the start page.

| Try | How |
|---|---|
| Open the previous save | Every save keeps the version it replaced as `<file>.bak` (see [Files](files.md)). Copy it to a new name ending in `.sc` and open that. Later work is not in it |
| Check the crash reports | Look at the newest one in the `crashes` folder. It usually holds a `design.sc` with the design as it was. **Help › Crash Reports** lists them |
| Find unsaved designs | They are in the `recovery` folder, not next to the file |
| Report it | Use **Report a bug** in the title bar, or write to support@wireframe.com.vn. Zip the `.sc` (`design.sc.zip`), since mail often refuses it, and attach the crash report |

## Reset the settings

Quit WireFrameShape, then **rename** (don't delete) the folders below. It starts with defaults and makes new ones. Rename them back to restore your settings. All installed versions share these folders, and nothing outside them is changed.

| System | Settings (`app.ron`, `graphics.json`) | Data (`recovery`, `crashes`, thumbnails) |
|---|---|---|
| Windows | `%APPDATA%\WireFrameShape` | `%LOCALAPPDATA%\WireFrameShape` |
| macOS | `~/Library/Application Support/WireFrameShape` | the same folder |
| Linux | `~/.local/share/wireframeshape` | the same folder |

On Windows, paste `%APPDATA%` into the Explorer address bar to open the folder. Rename the data folder rather than deleting it, so you can still open autosaves in `recovery` with **File › Open**.

A settings file the app can't read is renamed to `app.ron.bad-<time>` or `graphics.json.bad-<time>`, and it starts with defaults.

## Graphics problems

WireFrameShape needs Direct3D 12 or Vulkan on Windows, Metal on macOS, and Vulkan or OpenGL on Linux. Without a driver it falls back to a software renderer, which is slow but works.

| Problem | What to do |
|---|---|
| "No graphics adapter", or nothing happens | Install the driver from the GPU maker (Intel, AMD, NVIDIA), not Windows Update. In a virtual machine turn on 3D acceleration. Over Remote Desktop, try on the machine itself. If no window can open, the app tries the software renderer once, then shows what failed |
| Closes right away on Windows | A driver can crash the app at start. Event Viewer names it under *Windows Logs › Application* ("Faulting module name"). The next launch skips the API that crashed. Choose another in **Preferences › Graphics › Graphics API** and click **Restart now** |
| The window goes white or black and clicks take a second | The app notices after a few seconds, closes and restarts on the next API (Vulkan, Direct3D 12, OpenGL, software). Your unsaved changes are offered for recovery. Choose **Automatic** in Graphics API to go back |
| "Graphics device was reset" | The driver stopped responding. The app saves your changes, restarts and offers them back. A second reset within ten minutes starts with software rendering. Update the driver. On a laptop, **Preferences › Graphics** can keep the app on the integrated GPU |
| The desktop stutters while building bodies | Some drivers hang on the GPU shader. Open an issue with the GPU's name |

??? note "More detail: choosing the graphics API"
    **Preferences › Graphics › Graphics API** picks the API for the next start; **Automatic** keeps the default order. **Vulkan** enables GPU path tracing when the device supports it. A newly chosen API gets one guarded start: if the app stops before its first frame, the next launch restores the previous choice. With OpenGL on Windows, the window keeps the Windows title bar above the application bar.

## Linux display and path tracing

| Problem | What to do |
|---|---|
| Blurry text on Linux with display scaling | Set **Preferences › Graphics › Window system › Wayland** and restart. On native Wayland, drag and drop of files onto the window doesn't work; use **File › Open** |
| Trackpad pinch does nothing on Linux | Same fix: run on native Wayland |
| GPU path tracing unavailable (Windows, Direct3D 12) | In Render choose **GPU path tracing**, then **Restart with Vulkan** |
| The app closed while the GPU path tracer was set up | A few drivers crash while compiling it. The app won't retry on that driver by itself: Render offers **Try again**. CPU ray tracing still works |

## Save As fails in Documents (Windows)

If saving into *Documents*, *Pictures* or *Desktop* fails with "File not found" and nothing is saved, Windows Security's *Controlled folder access* is probably blocking WireFrameShape.

1. Save to a folder that isn't protected, or allow the app:
2. Open *Windows Security › Virus & threat protection › Ransomware protection › Controlled folder access › Allow an app through Controlled folder access*.
3. Add `wireframeshape.exe`.
