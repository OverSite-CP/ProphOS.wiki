# Branches and Integrate

A **branch** is a working copy of a programme where you can try something (a what-if) without
touching the programme everyone else uses, called **main**. When it is ready, you review its
changes one by one and bring back the ones you want.

## Make a branch

In the Navigator, right-click a programme › **New programme branch…** and name it. Branches show
beneath their programme, with their kind (*what-if* or *micro plan*), who made it, a marker when
someone is working in it, and a tag once integrated or archived.

Right-click a branch to **Open**, **Rename**, **Archive** or **Delete** it.

## Work in a branch

![The branch banner](images/branches-banner.png)

An orange banner shows across the top while a branch is open:

> Branch: *name* · what-if · from main at 14:02 · **Compare with main** · **Integrate…**

Edit, schedule (F9) and undo as usual.

## Compare with main

**Compare with main** opens a short comparison: the branch's own changes since it began, grouped
by kind, with each value at the start, in the branch and in main now. **Choose milestones…**
picks the milestones to show; **Full change report…** opens the [change report](Report-Tab#change).

## Integrate

![The integrate review with accepted and rejected changes](images/branches-integrate-review.png)

**Integrate…** opens the review window. Every change the branch made is a row, grouped (activities,
logic, dates and durations, WBS, calendars, resources, codes and user fields, programme settings),
with its value at the start, in the branch and in main now.

1. **Accept** or **reject** each change. A **Conflict** badge marks a change main has also made.
2. Each row shows its impact; the summary counts what moves.
3. **Commit to main**.

Integrating needs an administrator (or owner) role. Once integrated, the banner says so and
**Integrate…** is greyed.

## POAPs and dashboards from a branch

In a POAP or dashboard, choose **Programme** to draw it from a branch, and **Main (current)** as
the baseline to compare the branch with main.

See also [Micro plans](Micro-Plans), which are branches of a single activity.
