---
description: "Download WireFrameShape for Windows, macOS or Linux, check the download, install it, and sign in with the WireFrame account WireFrameEDA uses."
---

# Install and sign in

## Download

The installers are on the [download page](/shape/download), one per system:

| System | File | Needs |
|---|---|---|
| Windows | `WireFrameShape_v<version>_Setup_Windows_x64.exe` | Windows 10 or 11, 64-bit |
| macOS | `WireFrameShape_v<version>_macOS.dmg` | Apple Silicon (M1 and later) |
| Linux | `WireFrameShape_v<version>_amd64.deb` | Ubuntu or Debian, 64-bit |

## Check the download

The Windows and macOS installers are not signed with a paid certificate yet, so Windows SmartScreen and
macOS Gatekeeper warn the first time you open them. Check the file against the release's `SHA256SUMS`
(on the download page) before you choose to open it anyway:

- **Linux:** `sha256sum -c --ignore-missing SHA256SUMS`
- **macOS:** `shasum -a 256 WireFrameShape_v<version>_macOS.dmg`
- **Windows (PowerShell):** `Get-FileHash .\WireFrameShape_v<version>_Setup_Windows_x64.exe`

The printed hash must match the file's line in `SHA256SUMS`.

## Install

- **Windows:** run the installer and follow its steps.
- **macOS:** open the `.dmg` and drag WireFrameShape into Applications.
- **Linux:** `sudo apt install ./WireFrameShape_v<version>_amd64.deb`

## Sign in

WireFrameShape signs in with your WireFrame account: the same account WireFrameEDA uses. If you do not have
one yet, [create it here](/login?mode=register). A computer that runs both apps counts as one device on your
[account](/account).
