# Working together

A programme opened from a shared workspace (a network drive or Microsoft 365) can be edited by
several people at once. There is no edit lock in the way.

## How it works

- Each edit is saved to the programme's journal a few seconds after you stop typing.
- About every minute, and when you press **F5**, ProphOS sends your changes and brings in
  everyone else's, then shows them merged. Your selection stays put.
- **Also here** on the status line says who else has the programme open; the Navigator marks
  programmes someone is working in.
- Names are your Microsoft account's display name when you are signed in. Signed out, ProphOS
  uses the name you gave in the report form, if any, otherwise your Windows account name. Your
  PC's name is never shown to others.

## When changes meet

When someone else's change meets one of yours, both of you are told in **Notices** (bottom right),
without stopping your work. For example:

> Your duration on A1040 (10d) did not stay: *name* changed it to 12d at 14:02.

![A notice: Bob's duration did not stay](images/working-together-notices.png)

The other person is told too, and their change stands:

![A notice: the other person also changed the duration](images/working-together-also-changed.png)

**Notices (n)** on the status line keeps the history.

If two people give the same Activity ID before either sees the other's, the later one is renamed
and a notice offers **Change ID…**.

## Undo

In a shared programme, **Ctrl+Z** undoes your own last change only, as a new change everyone sees.

## Changes

**Control › Compare › Changes** lists every change: who, when, the activity, from what to what.
Filter it, go to the activity, or **Revert this change**. Changed cells can be highlighted.

![The Changes panel, filtered to name changes](images/control-changes.png)

## Renaming, moving, deleting

A shared programme's files move together when it is renamed or moved. Everyone else with it open
follows on their next refresh and is told.

## Comments

Comments on activities are kept in the project and shared with everyone in it. Closing one needs a closing comment, and reopening one a reason, so everyone
sees how it ended; the author and assignee are told. Only the comment's author, its assignee or an
administrator of that level can close or reopen it; everyone else can still reply (the buttons are
greyed, and the tooltip says who can). On a programme kept on your own PC, you close your own
comments. See [Control](Control-Tab#comments).

## Offline

In a shared workspace, editing stops after 12 hours without reaching OverSite's account service.
Viewing carries on for the days your workspace's policy allows.

## Programmes on your own PC

A programme in a **This computer** workspace, or opened with Quick look, is not shared. If someone
else already has a workspace programme open in a way that cannot be shared, you get it read-only
and are told who has it; **F5** brings in their latest save.
