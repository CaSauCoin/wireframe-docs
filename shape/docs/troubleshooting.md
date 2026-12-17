---
description: "Safe mode starts with default settings (your own settings stay as they are, for the next normal start), skips the \"Recover unsaved design?\" offer and draws with the software renderer, without anti-aliasing: the software renderer draws every sample on the processor."
---

# Troubleshooting: WireFrameShape won't start

## Start in safe mode

Safe mode starts with default settings (your own settings stay as they are, for the next normal
start), skips the "Recover unsaved design?" offer and draws with the software renderer, without
anti-aliasing: the software renderer draws every sample on the processor. It still autosaves, and
the next normal start offers what it kept.

- Windows: run `wireframeshape.exe --safe-mode` from a terminal in the install folder, or add
  ` --safe-mode` to the end of a shortcut's *Target*.
- macOS: `open -a WireFrameShape --args --safe-mode`
- Linux: `wireframeshape --safe-mode`

Setting `WIREFRAMESHAPE_SAFE_MODE=1` does the same. If two launches in a row stop
before the window opens, the next one starts in safe mode by itself. `WIREFRAMESHAPE_RENDERER=cpu`
uses only the software renderer and keeps your settings.

## Safe graphics mode

If a launch stops before it is up, or the graphics device is lost (the driver was reset), the
next launch starts in safe graphics mode: your graphics card and settings, but drawn the plain way
early versions did. The graphics API is the one wgpu picks by itself (no Direct3D 12 first, no
retries), with no anti-aliasing, ambient occlusion, blur behind panels, studio shading or GPU
path tracer. The view says "Started in safe graphics mode"; **Try full graphics** goes back to
full graphics at the next start and offers a restart.

The launch after a single failure tries full graphics again. If two full-graphics launches in a
row fail, safe graphics mode stays on until you click **Try full graphics**. A full-graphics
launch that runs a minute without losing its device clears the failures. To try it yourself, tick
Preferences › Graphics › **Start in safe graphics mode**; it applies to the next launch only.

## A design won't open or hangs while opening

- **A design that stopped the app while it was being reopened is skipped once.** If WireFrameShape
  crashes or hangs while reopening the designs from the last session, the next start does not
  reopen them: it says which design the last session stopped on and opens the start page
  instead, so the app stays usable. Open the design yourself if you want it; the skip clears
  itself either way.
- **Open the previous save.** Every save keeps the version it replaced next to it as
  `<file>.bak` (see [Files](files.md)). Copy it to a new name ending in `.sc`, for
  example `bracket-previous.sc`, and open that. Work saved after the previous save is
  not in it.
- **Check the crash reports.** If WireFrameShape crashed while the design was open, the newest report
  in the `crashes` folder (see the table below) usually holds a `design.sc` with the
  design as it was. Help > Crash Reports, or `wireframeshape --crashes`, lists the reports.
- **Unsaved designs** are in the `recovery` folder, not next to the file.
- **Report it.** Use **Report a bug** in the title bar, or write to support@wireframe.com.vn. Mail
  and web forms often refuse `.sc` attachments, so zip the file (`design.sc.zip`) and attach it,
  with the crash report if there is one.

## Reset the settings

WireFrameShape keeps its settings and its data in the folders below. All installed versions share
them. No version changes anything outside them: no system settings, drivers or registry
entries. Quit WireFrameShape, then **rename** (don't delete) the folders. WireFrameShape starts with
defaults and makes new ones. Rename them back to restore your settings, or send them to us
with a bug report.

| System | Settings (`app.ron`, `graphics.json`) | Data (`recovery`, `crashes`, `control`, thumbnails) |
|---|---|---|
| Windows | `%APPDATA%\WireFrameShape` | `%LOCALAPPDATA%\WireFrameShape` |
| macOS | `~/Library/Application Support/WireFrameShape` | (the same folder) |
| Linux | `~/.local/share/wireframeshape` | (the same folder); thumbnails in `$XDG_CACHE_HOME/WireFrameShape` or `/tmp/WireFrameShape` |

On Windows, paste `%APPDATA%` or `%LOCALAPPDATA%` into the Explorer address bar to open the
folder.

- The **`recovery`** folder holds autosaves of designs that were never saved. Rename the data
  folder rather than deleting it, so you can still open those autosaves (`.sc` files, or `.wireframeshape` from earlier releases)
  with File > Open.
- The **`crashes`** folder holds crash reports. Please attach the newest one to a bug report.

WireFrameShape also checks the settings files at start. A file it can't read is renamed
to `app.ron.bad-<time>` or `graphics.json.bad-<time>`, and WireFrameShape starts with defaults
instead.

## "No graphics adapter" or nothing happens at all

WireFrameShape needs Direct3D 12 or Vulkan on Windows, Metal on macOS, and Vulkan or OpenGL on
Linux. Without a graphics driver it falls back to the system's software renderer (WARP on
Windows, llvmpipe or lavapipe on Linux), which is slow but works. If no window can
be opened at all, WireFrameShape tries the software renderer once and otherwise shows a message
saying what failed (earlier versions closed without a word).

On Windows, if the graphics API cannot create the window's renderer, WireFrameShape tries the
remaining APIs in order: Vulkan → Direct3D 12 → OpenGL, then software rendering. The status
message and **Preferences › Graphics** say which API failed and why. The saved graphics
preference stays unchanged. With an explicit `WGPU_BACKEND`, a failed start shows the error
and exits without switching; change or remove that variable to try another API.

Things to try:

- Install the graphics driver from the GPU maker (Intel, AMD, NVIDIA) rather than Windows Update.
- In a virtual machine, turn on 3D acceleration. Over Remote Desktop, try it on the machine itself.
- Run `wireframeshape --crash-log` to list recent crash reports, and attach the newest one to an
  issue.
- On an Intel Mac (Intel Iris graphics, macOS 12), "Parent device is lost" at start comes from
  the Metal compiler refusing wgpu's indirect-call validation shader. WireFrameShape leaves that
  validation off on Intel Macs. To change it, set `WGPU_VALIDATION_INDIRECT_CALL=1` (on) or `0`
  (off) before starting; a value you set is always kept.

## The desktop stutters or freezes while WireFrameShape builds bodies

Some graphics drivers hang on the shader WireFrameShape uses to build bodies on the GPU, and the
system then resets the GPU. WireFrameShape already builds bodies on the CPU on the AMD FirePro
D300/D500/D700 (Mac Pro 2013). On another GPU that does this, start WireFrameShape with
`WIREFRAMESHAPE_CPU_TESS=1` set to build bodies on the CPU, and open an issue with the GPU's name.

## The interface looks blurry on Linux with display scaling

On Linux, WireFrameShape runs through XWayland whenever an X display is available, because file
drag and drop from a file manager only works there (niri and Hyprland stay on native Wayland
when Automatic is selected). A compositor that doesn't let X11 apps scale themselves draws an
XWayland window at 100 % and stretches it to the monitor's scale, so text and icons look soft.
That happens with fractional scaling (125 %, 140 %), and on GNOME 47 (RHEL and Rocky Linux 10)
at any scale, 200 % included. The diagnostics in a bug report show it as about 1 physical pixel
per point at a scale of 200 %. On Hyprland with `force_zero_scaling` and `GDK_SCALE` set, an
XWayland UI can instead look ~2.5× oversized relative to the desktop (#10480).

Run WireFrameShape on native Wayland instead: Preferences › Graphics › **Window system** ›
Wayland, which applies at the next start (Automatic already picks Wayland on niri and Hyprland).
Setting `WIREFRAMESHAPE_WAYLAND=1` in the environment does the same:

```
WIREFRAMESHAPE_WAYLAND=1 wireframeshape
```

On native Wayland, dropping files onto the window doesn't work; use File > Open or pass the file
on the command line.

## Trackpad pinch does nothing on Linux

A Wayland compositor reports touchpad gestures only to native Wayland windows. Through
XWayland there is no gesture protocol, so a pinch never reaches WireFrameShape at all (two-finger
scrolling still works there, because X11 reports it as a wheel). Run WireFrameShape on native
Wayland (see above) and pinch zooms the view at the cursor, as it already did on macOS and
the browser.

## WireFrameShape closes right away on Windows

A graphics driver can crash the app while it starts, before WireFrameShape can show anything (an
old Intel Vulkan driver, `igvk64.dll`, did). Windows' Event Viewer names the driver under
*Windows Logs › Application* ("Faulting module name").

WireFrameShape on Windows starts Vulkan first and loads no other graphics API when Vulkan has a
graphics card. Direct3D 12 and then OpenGL are tried only on a computer without one (older Intel
graphics, virtual machines, Remote Desktop), each only with a graphics card, and software
rendering only after both. A Vulkan device that fails to start falls back to Direct3D 12, then to
software rendering, and later launches go straight to the API that worked.

If a graphics driver crashes the app while it starts a graphics API, the next launch knows
which API it was and skips it on this computer, going on in the same order. Safe mode and
software rendering leave it out too, so that driver is not loaded again (unless every API has
crashed, when all are tried again). A new WireFrameShape version tries it once more. Choosing the API in **Preferences > Graphics > Graphics
API**, or setting `WGPU_BACKEND`, still starts it. This works the same on every system.
Only a crash after WireFrameShape started loading a graphics API counts, and only against an API
the platform supports (never Metal or Direct3D 12 on Linux). A start that stops earlier, such as one
missing a system library the window needs, blames no API.

If the graphics driver stops responding while WireFrameShape is open (the window stays white or
black and every click takes a second), WireFrameShape notices after a few seconds, closes, and
starts again on the next graphics API: Vulkan, then Direct3D 12, then OpenGL, then the software
renderer. Later starts keep the new one, as the Graphics API choice below (the software
renderer is kept as `"backend": "cpu"` in `graphics.json`); choose **Automatic** there to go
back. The restart doesn't keep a `WGPU_BACKEND` override, which would start the API that hung
again. The unsaved changes of every open design are offered for recovery; a design whose
changes couldn't be kept (no recovery folder, or writing it failed) is named in the new window
instead. A graphics card that is only slow, and still finishes each frame, doesn't count. The
software renderer draws without anti-aliasing unless you chose a level in Preferences ›
Graphics.

Choose **Preferences > Graphics > Graphics API** to select an API for the next start.
The page shows the current API separately from the saved choice. **Automatic** keeps
the Windows order above. **Vulkan** enables GPU path tracing when the graphics device
supports it. **Direct3D 12** and **OpenGL** remain available for compatibility.

Use **Restart now** to apply the saved choice. WireFrameShape asks about unsaved designs
before it closes and reopens saved designs after restarting. Canceling that save prompt
keeps the app open; the selected API remains saved for the next start. Canceling
Preferences restores the setting from when the dialog opened.

A newly selected API gets one guarded startup attempt. If the app stops before its first
frame is presented, the next normal launch restores the previous choice. A handled
startup failure restores it before retrying. A failure to save the guard uses software
rendering for that launch. The guard does not detect a blank image or a hang after the
first frame; on Windows the hang check above handles a hang, and device-loss recovery
still applies.

Safe mode uses the software renderer without consuming a pending API choice. An explicit
launch override still takes precedence and is shown in Graphics. Changing the API in
Preferences does not require commands, environment variables or editing settings files.

## GPU path tracing is unavailable in a Direct3D 12 session

On Windows, GPU path tracing needs a Vulkan session. WireFrameShape does not load Vulkan
behind a Direct3D 12 window, because initializing another installed driver can crash
the process.

In Render, select **GPU path tracing**, then **Restart with Vulkan** in the backend
message. Alternatively, choose **Vulkan** in **Preferences > Graphics > Graphics API**
and use **Restart now**. Both use the saved setting and the startup recovery described
above. CPU image methods remain available.

A successful Vulkan window does not guarantee that every GPU supports the path tracer.
If shader setup or a device capability still fails, Render reports that reason.
The API switch does not reduce shader compiler memory use.

With OpenGL on Windows, the window has the Windows title bar above WireFrameShape's application bar
instead of using the application bar as its title bar. Some OpenGL drivers (older Intel HD and
UHD graphics) otherwise show the picture a title bar's height lower than the window, so clicks
land above what they point at.

## WireFrameShape restarted, saying the graphics device was reset

When the graphics driver stops responding, the system resets it (on Windows, "Display driver
stopped responding and has recovered"), and the graphics device WireFrameShape draws with is gone
for good: the window can't draw anything more. On Linux that is when the driver reports the
device lost (Vulkan's `VK_ERROR_DEVICE_LOST`), as after a GPU reset or, with some drivers, after
waking from sleep. WireFrameShape then closes, writes the unsaved changes of every open design for
recovery, and starts again; the new window says what happened, with what the graphics driver
reported, and offers the changes back. A design whose changes couldn't be written (no recovery
folder, or the write failed) is named there instead. The old window
closes on its own; WireFrameShape doesn't wait for the driver to release it. If the device is reset
again within ten minutes of that restart, the next start uses software rendering, which doesn't
depend on the graphics driver. Updating the graphics driver from the GPU maker usually stops the
resets. Laptops that lose the device on waking from sleep (often with an NVIDIA GPU that doesn't
drive the screen) can keep WireFrameShape on the integrated GPU instead: Preferences › Graphics.

## WireFrameShape closed while the GPU path tracer was being set up

Choosing **GPU path tracing** in the Render workspace first has the graphics driver compile the
path tracer, which can take minutes. A few drivers crash while compiling it, and the crash takes
WireFrameShape with it; nothing inside WireFrameShape can catch a crash inside the driver. WireFrameShape
remembers that setup (`gpu-path-setup.json` in the settings folder) and doesn't run it again by
itself on that graphics adapter and driver: the Render workspace says what happened and offers
**Try again**. CPU ray tracing still works. A driver update also tries the setup again, and so
does deleting that file.

## A design saved by a newer version won't open

Designs saved by a newer WireFrameShape use a newer file format. Older versions may refuse them with
"this design was saved by a newer WireFrameShape" and don't change the file: open them with the current
version. Recent versions open them with a notice, and a feature they can't read shows an error
on the timeline; update to build it.

## Save As says the file can't be found (Windows)

If saving into *Documents* (or *Pictures*, *Desktop* and other protected folders) fails with a
"File not found" message from the Windows save dialog and nothing is saved, Windows Security's
*Controlled folder access* is probably blocking WireFrameShape. Windows usually also shows an
"Unauthorized changes blocked" notification. Either save to a folder that isn't protected, or
allow WireFrameShape: *Windows Security › Virus & threat protection › Ransomware protection ›
Controlled folder access › Allow an app through Controlled folder access*, then add
`wireframeshape.exe`.
