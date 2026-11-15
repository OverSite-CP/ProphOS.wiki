# For IT administrators

For anyone deciding whether to allow ProphOS, and how to deploy it.

## What ProphOS is

A Windows desktop app for construction planners, made by OVERSITE PTE. LTD., Singapore. It opens
Primavera P6 XER files and schedules them with its own engine. It is built with Electron.

- **No telemetry**: no usage data or analytics.
- Installs no service, driver, scheduled task or browser extension, and does not start with
  Windows.
- No Java, Python or .NET needed: everything ships inside the app.

## Requirements

Windows 10 (1809 or later) or Windows 11, 64-bit. A web browser for Microsoft sign-in.

## Two ways to install

| | Microsoft Store | Signed download |
|:--|:--|:--|
| Package | MSIX, signed by Microsoft | NSIS installer `ProphOS-Setup-<version>.exe`, signed by OVERSITE PTE. LTD. |
| Updates | By the Store | ProphOS's own update check (can be turned off) |
| Deploy with | Microsoft Store for Business routes, Intune (Store app) | The silent switches below, Intune (Win32 app), your own tools |

Use one or the other on a PC, not both.

## Silent install (signed download)

| Switch | Effect |
|:--|:--|
| `/S` | Silent |
| `/currentuser` | Install for the current user (no administrator rights) |
| `/allusers` | Install for all users (elevated prompt) |
| `/D=C:\Path\To\ProphOS` | Install folder. Must be the last argument, without quotes |

Example: `ProphOS-Setup-<version>.exe /S /allusers /D=C:\Program Files\ProphOS`

Per-user installs go to `%LOCALAPPDATA%\Programs\ProphOS`; per-machine installs to
`%ProgramFiles%\ProphOS`. The installer adds Start menu and desktop shortcuts named ProphOS, an
uninstall entry in **Settings › Apps**, and associates the `.prps` programme file.

Check each download against the SHA-256 on its release before deploying it.

## Turning off the update check (signed download)

For one user: **Administer › Updates…** › untick **Check for updates automatically**.

For the whole computer, set either:

- Registry: `HKEY_LOCAL_MACHINE\Software\OverSite\ProphOS`, value `DisableUpdateCheck`,
  `REG_DWORD` `1`.

  ```
  reg add "HKLM\Software\OverSite\ProphOS" /v DisableUpdateCheck /t REG_DWORD /d 1 /f
  ```

- Environment variable: `PROPHOS_DISABLE_UPDATE_CHECK=1`.

ProphOS then makes no update request at all, and the Updates window shows "Turned off by your
administrator". Deploy new versions yourself. The Store edition never checks for itself.

## Graphics setting

Users choose **Administer › Graphics…**: Standard, or OpenGL (`--use-angle=gl`) for laptops whose
graphics driver stalls the window. To set it for the whole computer, either:

- Registry: `HKEY_LOCAL_MACHINE\Software\OverSite\ProphOS`, value `Graphics`, `REG_SZ`
  `Standard` or `OpenGL`.
- Environment variable: `PROPHOS_GRAPHICS=standard` or `opengl`.

That wins over the user's choice, which is then greyed. It applies at the next start. If ProphOS
does not start steadily with OpenGL it falls back to Standard, even when set here.

## Network

All connections are outbound HTTPS on port 443, and all are made only for the purposes below.
ProphOS uses the Windows proxy settings (including PAC scripts) and the Windows certificate store.
ProphOS's windows load nothing from the internet.

| Purpose | When | Needed for |
|:--|:--|:--|
| Update check and download (signed download only) | At start and every six hours, unless turned off | Updates |
| OverSite account service | After sign-in; a new ticket every 6 hours, notices each minute | Editing and shared workspaces. Without it ProphOS opens files view-only |
| Issue reports | When a user sends one | Report an issue |
| `login.microsoftonline.com` | Signing in | Sign-in |
| `graph.microsoft.com`, `*.sharepoint.com` | Microsoft 365 workspaces | Microsoft 365 only |
| `localhost`, a random port, for up to five minutes | Receiving the sign-in result from the browser | Sign-in (never leaves the PC) |

For the current host names to allow, write to
[support@oversitecp.com](mailto:support@oversitecp.com).

## Microsoft 365

ProphOS is registered in OverSite's Microsoft Entra as a multi-tenant public client. It signs in
with the authorisation code flow and PKCE in the system browser, and asks only for these
**delegated** Microsoft Graph permissions:

| Permission | Used for |
|:--|:--|
| `Files.ReadWrite.All` | Reading and writing workspace files the user can already reach |
| `Sites.Read.All` | Finding SharePoint sites and their libraries |
| `Team.ReadBasic.All` | Listing the user's Teams |
| `User.Read` | Who signed in |
| `offline_access` | Staying signed in |

ProphOS acts only as the signed-in user, has no application permissions, no background access and
no secret. Files pass between the PC and Microsoft only, never through OverSite.

**Approving it for everyone:** once someone has tried to sign in, ProphOS appears in the Entra
admin center under **Enterprise applications**. Open it and choose **Permissions › Grant admin
consent**. Use **Properties › Assignment required?** to limit who can use it, and **Sign-in logs**
to see who did. Deleting it from Enterprise applications revokes access.

## Files and locks

ProphOS's files (`.prpc` company, `.prpj` project, `.prps` programme) are SQLite databases in the
workspace folder. Users need ordinary read and write rights there, including creating and
deleting small lock and presence files beside the programmes. A save never overwrites a newer save
by someone else; it is offered as a copy instead. Locks left by a crash expire after 12 hours.

## Data on the PC

In the user's profile: the workspace list, layouts and settings, the Microsoft sign-in and access
ticket (both encrypted with Windows data protection), unsent reports and changes, the Microsoft 365
cache, and a log (`prophos.log`, rotated at 2 MB, five kept, with names, emails and paths removed).
**Administer › Help › Show log folder** opens it.

Uninstalling leaves these in place. To clear them, delete ProphOS's folder in the user's
`%APPDATA%` after uninstalling, and revoke the Entra consent if wanted. Workspaces are never
deleted by ProphOS.

## Security reports

Email [support@oversitecp.com](mailto:support@oversitecp.com) with "Security" in the subject.
Please do not open a public issue. See the repository's security policy.

## Contact

OVERSITE PTE. LTD., 10 Sims Drive, #18-32, Singapore 387390 (UEN 202551198K) ·
[support@oversitecp.com](mailto:support@oversitecp.com)
