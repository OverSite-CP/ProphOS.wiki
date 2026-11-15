# Troubleshooting and FAQ

## Installing

**Windows warns before running the installer.** Check the file's SHA-256 against its release
(`Get-FileHash .\ProphOS-Setup-<version>.exe -Algorithm SHA256`). Signed installers name OverSite
Pte Ltd as the publisher. Or install from the Microsoft Store.

**I have both the Store and the downloaded app.** Uninstall one. Your settings stay in your profile.

**ProphOS opens the copy already running.** Only one copy runs at a time. Starting it again (or
double-clicking a file) brings the open copy to the front and opens the file there.

## Signing in

**The browser says an administrator must approve ProphOS.** Your organisation stops users approving
apps. Send your IT team the [For IT administrators](For-IT-Administrators) page.

**My trial did not start.** ProphOS says why: the offer has closed, this account or email has had
the trial, you already have a plan, or the account service could not be reached (try again). If it
still does not start, write to support@oversitecp.com.

**Editing is greyed.** Hover over the command: the tooltip says why. Common reasons: not signed
in, your plan or role does not allow it, the programme is a quick look (use **Add to a
project…**), someone else holds it, or your access ticket lapsed offline (**Administer › My
account › Refresh access**, or F5).

## Opening and scheduling

**My XML or Microsoft Project file will not open.** Only XER is read today.

**ProphOS's dates differ from the stored dates.** Open **Administer › XER compliance** to see every difference
and trace each to its root. Check [Known limitations](Known-Limitations): for example, resource
calendars do not drive dates yet.

**Save as XER is refused.** Schedule (F9) first.

**A forecast says it needs more history.** Keep a version at each update
(**Control › Baselines › Versions…**). See [Insights](Insights-Tab).

## Working together

**Someone else's change replaced mine.** See **Notices** on the status line, and
**Control › Compare › Changes** to revert a change.

**I can only open the programme read-only.** Someone else has it open in a way that cannot be
shared; the message names them. Press F5 to bring in their latest save.

**I removed a workspace by mistake.** Its files are where they were. **Workspaces…** › add it again.

**The screen stutters about once a second while I edit.** On some laptops the graphics driver
pauses for about half a second. Open **Administer › Graphics…**, choose **Smoother on some
laptops (OpenGL)** and press **Restart now**. If ProphOS then fails to start steadily, it goes back
to Standard on its own and says so in the same window.

## When ProphOS hits a problem

The window shows **ProphOS hit a problem** with:

![The ProphOS hit a problem panel](images/troubleshooting-problem.png)

- **Reload window**: try this first. It says whether your changes are safe.
- **Send crash report…**: shows exactly what will be sent before it goes.
- **Show log folder**: opens `prophos.log`.

## Reporting a bug

Use **Administer › Report an issue…** in the app, or open an issue in this repository with the
bug report form. Give the version from **Administer › About**. **Never attach a programme that
holds confidential information.** If we need a file to reproduce it, we will ask, and a made-up
example is best.

## Questions

- **Does ProphOS need any other scheduling software?** No. It reads and writes XER files itself.
- **Does ProphOS upload my programmes?** No. See [Privacy and data](Privacy-and-Data).
- **Can I use it on a Mac?** Not yet.
