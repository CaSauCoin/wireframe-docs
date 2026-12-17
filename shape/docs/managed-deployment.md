---
description: "An administrator can set some WireFrameShape settings for everyone who uses a computer: with Group Policy or Microsoft Intune on Windows, a configuration profile or MDM on macOS, and a file in /etc on Linux."
---

# Managing WireFrameShape in an organization

An administrator can set some WireFrameShape settings for everyone who uses a computer: with Group
Policy or Microsoft Intune on Windows, a configuration profile or MDM on macOS, and a file in
`/etc` on Linux. A setting under policy shows in Preferences as **Set by your organization**, and
people cannot change it. While any policy is set, WireFrameShape says it is **Managed by** the
organization.

A computer without a policy behaves as usual. WireFrameShape only reads the policy: it writes
nothing, and it sends nothing about the policy anywhere.

## Install

WireFrameShape ships as three installers from
[wireframe.com.vn/go/wfs/download](https://wireframe.com.vn/go/wfs/download): a `.deb` for Linux, a
`.dmg` for macOS and a Setup `.exe` for Windows. The Windows Setup installs for one user, under
`%LOCALAPPDATA%\Programs\WireFrameShape`, and asks for no administrator rights. WireFrameShape also
needs a WireFrame account to sign in with: see [Getting started](getting-started.md#sign-in).

## The policies

| Policy | Registry value | Type | Values |
|---|---|---|---|
| Check for updates | `CheckForUpdates` | `REG_DWORD` | `1`: checks at start and once a day, and people cannot turn them off. `0`: no checks at all ([Updates and privacy](updates.md)). |
| Anonymous usage statistics | `UsageStatistics` | `REG_DWORD` | `0`: no usage statistics. WireFrameShape 1.0.1 collects none, so the policy changes nothing yet; it is read so a later release that collects them starts with them off |
| Organization name | `OrganizationName` | `REG_SZ` | The name shown as **Managed by**, up to 64 characters on one line. It changes no setting. |
| Units of new designs | `DefaultUnits` | `REG_SZ` | `mm`, `cm`, `m`, `in` or `ft` (Preferences, Design). Designs that already exist keep their units. |
| Interface language | `Language` | `REG_SZ` | `system` to follow the operating system, or the code of a language WireFrameShape has, such as `en`, `de`, `fr`, `pt-BR` or `zh-TW` (Preferences, General, Language lists them). |
| Reopen designs at start | `ReopenDesigns` | `REG_DWORD` | `1`: reopens the designs that were open when WireFrameShape closed. `0`: does not, for example on shared computers. |
| Show AI features | `AiFeatures` | `REG_DWORD` | `1`: Penalty button, shortcut, menu entry and chat panel show. `0`: no AI features, and WireFrameShape looks for or starts no AI agent. |
| Show Penalty button | `AiToolbarButton` | `REG_DWORD` | `1`: the application bar shows it and people cannot hide it. `0`: hidden; the shortcut and View menu stay. |
| AI agent permissions | `AiPermissions` | `REG_SZ` | `ask` (every change asks first), `edits` (modelling runs, files and destructive actions ask) or `all` (nothing asks). An agent's own permissions and the **Always allowed** answers don't apply while it is set. |
| What runs Penalty | `PenaltyRunner` | `REG_SZ` | `account` (the WireFrame account's gateway), `claude` (Claude Code on this computer), `codex` (Codex on this computer) or `agy` (Antigravity on this computer). The program uses the person's own sign-in. |
| Claude account | `ClaudeAccount` | `REG_SZ` | `this-computer` (Claude's own sign-in on this computer) or the name of an account folder made in Preferences, Runners. WireFrameShape never reads its credentials. |
| Codex account | `CodexAccount` | `REG_SZ` | The same for Codex. |
| Changes per message | `AgentTurnLimit` | `REG_DWORD` | `1` to `200`: the most changes an agent in the chat makes for one message. `0`: no limit. |
| Let AI agents connect | `AgentControl` | `REG_DWORD` | `1`: the control channel (MCP, this computer only) is on. `0`: WireFrameShape opens no port for agents, not even one named with `--control` or `WIREFRAMESHAPE_CONTROL_PORT`. |
| Allow Open with EasyPrint | `AllowEasyPrint` | `REG_DWORD` | `0`: WireFrameShape offers no EasyPrint and sends no model to Printables, whoever asks. `1` or not set: people can use it after agreeing once. |
| Allow problem reports | `AllowProblemReports` | `REG_DWORD` | `0`: no problem report opens or is sent. Help, About WireFrameShape, **Copy diagnostic information** still copies the details. `1` or not set: people can send reports. |
| Add WireFrameShape to AI apps | `ConnectAiApps` | `REG_DWORD` | `1`: WireFrameShape adds its MCP server to the AI apps on the computer at start. `0`: it adds none and takes out the entries it added. |

On Windows the values live in the key `Software\Policies\WireFrameShape`:

- under `HKEY_LOCAL_MACHINE` for everyone on the computer, or
- under `HKEY_CURRENT_USER` for one person.

When both hold a value, the computer's value wins. A value of another type, a number or text
other than the ones listed, or an empty name counts as not set. Letter case and spaces around a
text value do not matter.

WireFrameShape reads the policy when it starts. A change applies the next time WireFrameShape starts.
WireFrameShape keeps each person's own choice for a setting under policy, and saves it: when the
policy is removed, that choice is back.

The same value names under `Software\Policies\WireFrameShape\Recommended` are reserved for defaults
that people may change. WireFrameShape reads them and does not apply them yet.

Any tool that writes these registry values gives the same result, for example:

```
reg add HKLM\Software\Policies\WireFrameShape /v CheckForUpdates /t REG_DWORD /d 0 /f
reg add HKLM\Software\Policies\WireFrameShape /v OrganizationName /t REG_SZ /d "Example Corp" /f
reg add HKLM\Software\Policies\WireFrameShape /v DefaultUnits /t REG_SZ /d in /f
reg add HKLM\Software\Policies\WireFrameShape /v AiPermissions /t REG_SZ /d ask /f
```

## macOS

WireFrameShape reads the same value names as managed preferences of the domain
`vn.com.wireframe.wireframeshape`, which a configuration profile installs: numbers as `integer`,
text as `string`. A profile for the computer (`/Library/Managed
Preferences/vn.com.wireframe.wireframeshape.plist`) wins over one for the user, value by value.
Values under a `Recommended` dictionary are reserved, as on Windows.

## Linux

WireFrameShape reads `/etc/wireframeshape/policy.json`, a JSON object of the same value names:

```json
{ "CheckForUpdates": 0, "UsageStatistics": 0, "OrganizationName": "Example Corp" }
```

Make it owned by root and not writable by others (`chmod 644`): a file anyone may write is
ignored.

## Keeping data inside the organization

These are the features that send something from WireFrameShape to a server outside your
organization, and the policy that turns each off:

| What leaves the computer | Where it goes | Policy |
|---|---|---|
| Update checks | WireFrameShape's download site | `CheckForUpdates` = `0` |
| Sign-in, this computer as a device, and the count of AI agent calls | The WireFrame account server (`wireframe.com.vn`) | None: WireFrameShape needs a WireFrame account |
| What a person asks an AI agent, and what the agent sees | The AI provider the agent uses | `AiFeatures` = `0`, `AgentControl` = `0`, `ConnectAiApps` = `0` |
| Problem reports, with what the person ticks | WireFrameShape's support | `AllowProblemReports` = `0` |
| A model sent to Open with EasyPrint | Printables | `AllowEasyPrint` = `0` |

Linked designs and fonts on network locations are read from your own file servers
(Preferences, General, Network locations).

## Check that a policy applies

While any policy is set, the application bar shows a briefcase and **Managed by** with the
organization's name (**Managed by your organization** without `OrganizationName`). A narrow
window shows **Managed** or the briefcase alone, and the tooltip has the whole text. Clicking it
opens Preferences, General. Preferences and About show the same line.

In Preferences, each setting a policy sets is greyed out, shows the organization's choice, and
says **Set by your organization**. With `AiPermissions` set, the Penalty page also says that each
agent's own permissions and the **Always allowed** answers don't apply. With `CheckForUpdates` set
to `0`, **Check now** is unavailable too.

An agent or a script sees the same through the control channel: the reply of `ui.prefs` has a
`policy` object that lists the locked settings, their values in force (`settings`), the
features turned off (`off`: `easyprint`, `problem_reports`) and the organization's name. The
settings themselves report each person's own stored choice, and a request that changes a locked
setting is refused.

## A policy is not a launcher

[Managed by another program](updates.md#managed-by-another-program) is about a program that
installs and updates WireFrameShape for one person. A policy is an organization's setting. The two do
not affect each other.
