# Administer tab

## Accounts and access

What you see depends on your role and plan.

| Command | Who | What it does |
|:--|:--|:--|
| **My account…** | Everyone | Your Microsoft account, plan, seat and trial dates; how long you can work offline; **Refresh access**, **Switch account…**, **Sign out**; invitations to accept |
| **Members and roles…** | Owner and administrators | The workspace tree and who holds which role at each level. Invite by email, change a role, remove, or **Take over administration** (with a reason, audited) |
| **Activity and audit…** | Owner and administrators | Every grant, removal, invitation, role change and policy change, filtered and exported to Excel |
| **Policies…** | Owner | Who may be invited (outside your domain; free accounts), the role an invitation starts with, offline viewing days (1 to 7) |

![My account](images/administer-my-account.png)

![Members and roles, with a project's members and a pending invitation](images/administer-members.png)

Roles: **owner**, **administrator**, **planner**, **reviewer** (views and comments) and
**viewer**. See [Plans and licences](Plans-and-Licences).

**Delete my account…**, at the foot of My account, lists what is deleted and what is not, and asks
you to type your email before it goes ahead. See
[Plans and licences](Plans-and-Licences#deleting-your-account).

![Delete my ProphOS account](images/administer-delete-account.png)

## Administration

- **Workspaces…**: set up or switch workspaces.
- **Report an issue…**: tell OverSite about a bug, a problem or a suggestion from inside the app.
  Tick **Include the names of the workspace, project and programme open now** only if you want
  to share them: it is off by default, and the form shows exactly what will be sent before you
  press Send (without the tick, "(not shared)" goes in their place). Your name and email are
  always sent, so we can reply.
  **My reports** lists what you sent. Reports that cannot be sent wait on your PC and go later.
- **Updates…**: **Check for updates automatically** (on by default) and **Check now**. Not shown
  in the Microsoft Store edition, which the Store updates.
- **Graphics…**: **Standard** (the default) or **Smoother on some laptops (OpenGL)**. If the screen
  stutters about once a second while you edit, try OpenGL: it avoids a graphics-driver delay seen
  on some laptops. The choice applies when ProphOS restarts (**Restart now**). If ProphOS does not
  start steadily with OpenGL, it goes back to Standard by itself and tells you here. Your
  administrator can set it for the computer, and then it is greyed.
- **About**: version, edition, build date, whether it is signed, and the third-party notices.
- **Sharing**: the programme sharing terms. Programme sharing is switched off; ProphOS sends no
  programmes.

## Help

- **Show log folder**: opens the folder holding `prophos.log`.
- **Send crash report…**: shows exactly what will be sent (version, Windows, the last things done
  and the last lines of the log, with names, emails and paths removed) before it goes. The same
  optional tick box adds the workspace, project and programme names; it is off by default.

## XER compliance

**XER compliance** opens a tab comparing ProphOS's dates with the dates stored in the XER file:
how many activities agree on all four dates, the root causes of any differences, every
difference, **trace to root**, and the stored date columns. Close it with its **Close** button.

This is the only place ProphOS shows the dates stored in the XER file.

![XER compliance, comparing ProphOS's dates with the stored dates](images/administer-xer-compliance.png)
