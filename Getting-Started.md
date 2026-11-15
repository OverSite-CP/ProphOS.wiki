# Getting started

## 1. Install

**From the Microsoft Store (recommended).** Search for ProphOS in the Microsoft Store app, or use
the link on the [repository's front page](../), and choose **Get**. The Store keeps it up to
date.

**From the signed download.** Download `ProphOS-Setup-<version>.exe` from the
[Releases](../releases) page. Check it before you run it:

```powershell
Get-FileHash .\ProphOS-Setup-<version>.exe -Algorithm SHA256
```

The result must match the `.sha256` file on the release. Run the installer and choose to install
for yourself (no administrator rights needed) or for everyone on the PC.

Install one or the other, not both. Your settings live in your Windows profile either way.

## 2. First run

![The start screen](images/getting-started-start-screen.png)

ProphOS opens on its start screen. From there you can:

- **Quick look at a file…**: open an XER read-only, with no project, to see it scheduled.
- **Set up a workspace…**: choose where your programmes will live (see
  [Workspaces and projects](Workspaces-and-Projects)).
- **Import into a project…** or **Create programme…**, once you have a workspace. **Create
  programme…** makes a new programme from a template or step by step (see
  [Creating programmes](Creating-Programmes)).

You can also drop an XER file on the window.

## 3. How ProphOS organises programmes

```
Workspace
└── Region
    └── (Client, optional)
        └── Project
            └── Programme   (and its baselines, versions and branches)
```

The **Navigator**, on the left, shows this tree. Choose a programme there to open it. A project's
programmes share its calendars, codes and resources. More in
[Workspaces and projects](Workspaces-and-Projects).

## 4. Open an XER programme

![Import: choosing the project](images/getting-started-import.png)

1. **Integrate › Files › Import…** (or **Import into a project…** on the start screen).
2. Choose the XER file and the project it goes into.
3. If the file holds several projects, the import screen shows each one as a main programme or a
   baseline of one. Check the roles and confirm.
4. ProphOS schedules it and shows the table and Gantt chart.

See [XER import and export](XER-Import-and-Export).

## 5. Sign in and the launch trial

Opening, viewing, printing and exporting need no account. To **edit**, sign in:

1. Choose **Sign in** at the top right of the window (the account chip).
2. Your browser opens at Microsoft's sign-in page. Use a work, school or personal Microsoft
   account. ProphOS stores no password.
3. Return to ProphOS. Your name and plan now show on the chip.

During the launch window, ProphOS offers **six months of ProphOS Team free** when you sign in.
Tick the terms and choose **Sign in and start my trial**. No card is needed. See
[Plans and licences](Plans-and-Licences).

![The six-month trial offer](images/getting-started-trial-offer.png)

When you sign in, a card says **Your Team trial has started**, with the date it ends and the
reminder that nothing is charged. Choose **Open a programme** or **Set up a workspace**, or
**Close**. The account chip then shows your name and **Team trial**, with the end date.

![Your Team trial has started](images/getting-started-trial-started.png)

## 6. Next steps

- Find your way round [the main window](The-Main-Window).
- Edit and reschedule on the [Plan tab](Plan-Tab).
- Learn the [keyboard shortcuts](Keyboard-Shortcuts).
