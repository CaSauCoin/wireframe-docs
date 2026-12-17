---
description: "WireFrameShape tells you when a newer release is out. It never installs one without asking, and the check sends nothing about you or your designs."
---

# Updates and privacy

WireFrameShape tells you when a newer release is out. It never installs one without asking, and the
check sends nothing about you or your designs.

## What you see

When a newer stable release exists, a small accent-coloured pill reading **Update to 1.0.2** (the
new version) appears in the title bar next to **Report a bug**. Nothing pops up by itself:
clicking the pill opens a small window with the new version, its release notes and these choices.
In a narrower window the pill shortens to **Update**, then to its icon alone.

- **Skip this version** hides the pill until an even newer release comes out.
- **Remind me later** hides it for three days.
- The main button depends on how WireFrameShape was installed (see below).

WireFrameShape checks every time it starts, so a release that came out since you last opened it
shows up straight away, and again once a day while it stays open.

**Preferences > General > Updates** has **Check at start and once a day** (on by default) and
**Check now**, which checks right away and shows the window even for a version you skipped.

**Help > Check for updates** runs the same check, including from the macOS menu bar. The window
shows progress, then the new version, or **WireFrameShape is up to date.** If the check fails, it
shows the error instead. A manual check works even when the automatic checks are turned off.

## What each installer does

WireFrameShape 1.0.1 is installed from one of three files, all from
[wireframe.com.vn/go/wfs/download](https://wireframe.com.vn/go/wfs/download). It never replaces
itself in the background: an update is a new installer, which you start or WireFrameShape starts
after you click.

| Installed from | The window offers | How to update |
|---|---|---|
| `.deb` (Linux) | **Download**, and the command to run, with a **Copy** button | Download the new `.deb`, then run `sudo apt install ./WireFrameShape_v<version>_amd64.deb` |
| `.dmg` (macOS) | **Download and open** | WireFrameShape downloads the new `.dmg`, checks it and opens it. Quit WireFrameShape, drag the new WireFrameShape to Applications over the old one, and open it again |
| `Setup .exe` (Windows) | **Update now** | WireFrameShape downloads `WireFrameShape_v<version>_Setup_Windows_x64.exe`, checks its SHA-256 against the release's list, asks about unsaved designs, closes, and starts the Setup, which replaces the install |

**Download** opens the download page when no file fits the installation. A computer that is not
Apple silicon (macOS) or x86-64 (Linux) gets the download page too.

Before the `.dmg` is opened or the Setup is started, its SHA-256 must match the release's `SHA256SUMS`, which is fetched
over HTTPS from the same download site. A download that does not match is deleted and nothing is
changed. This build does not check a signature on that list.

## What is sent

One HTTPS request each time WireFrameShape starts, and once a day while it stays open:

```text
GET https://download.wireframe.com.vn/wfs/releases/latest.json
User-Agent: WireFrameShape-update-check
```

The answer names the newest stable release and its files. WireFrameShape compares it with its own
version on your computer. The request carries no version number, no machine or user identifier, no
usage data and no cookies. The download site sees it as it sees any other visit (your IP address and
the time). **Update now** and **Download and open** then fetch `SHA256SUMS` and the one package from the same
site. The check asks `download.wireframe.com.vn`, not GitHub.

- Offline, or the site does not answer within 15 seconds: nothing is shown, and the check is tried
  again an hour later (or at the next start, whichever comes first).
- When the site says to wait, WireFrameShape waits that long, **Check now** included.
- Turning off **Check at start and once a day** stops the automatic checks; only **Check now** asks.
- Setting the environment variable `WIREFRAMESHAPE_UPDATE_CHECK=0` turns the automatic checks off,
  for example on managed machines.
- An organization can turn the checks off, or keep them on, for everyone with a policy: see
  [Managing WireFrameShape in an organization](managed-deployment.md).

Development builds never check.

## Managed by another program

When a program that installs and updates WireFrameShape for you sets the environment variable
`WIREFRAMESHAPE_MANAGED_BY` (its value is that program's name), WireFrameShape still checks for a
newer release, but the window says **Update available: update WireFrameShape in** that program, and
offers only **Skip this version** and **Remind me later**. Without the variable, nothing changes.

## Which release counts as newer

Versions compare as [semver](https://semver.org). Only a stable release is offered: nightly and
release candidate builds are never "latest". A nightly build counts as the release it was built
after, so it is offered only a newer stable release.
