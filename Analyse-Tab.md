# Analyse tab

Understand the logic and the critical path. Nothing here changes the programme.

## Trace logic

![Trace backward, three levels](images/analyse-trace-logic.png)

1. Select an activity.
2. **Trace backward** (predecessors) or **Trace forward** (successors).
3. Choose **Levels** (1 to 10, or All) and, if you like, **Driving only**.

The chain is highlighted in the table and the chart, and the **Trace logic** tab in the details
panel lists it by level: activity, side, relationship type, lag and whether it drives.

- **Driving path**: follows the driving predecessors back as far as they go.
- **Show only traced**: shows only the traced activities in the table and the chart, with the WBS
  above them, and a **Filtered by** chip naming the trace. It follows a new trace; click it again,
  or the chip's **×**, to show everything.
- **Zoom to traced**: fits the timescale to the traced activities' dates.
- **Clear trace** removes the highlight (and Show only traced with it).

Right-click a row for **Trace forward** and **Trace back** too.

**Show only traced**, **Zoom to traced**, **Group by path** and **Clear paths** are compact buttons,
one above the other, so the tab fits a 1366 x 768 window at 100%; their tooltips say what they do.

## Float paths

![Float paths, grouped](images/analyse-float-paths.png)

**Float paths…** works out P6's multiple float paths:

- ending at the selected activity, or the project finish;
- ranked by **total float** or by **free float** (the driving logic);
- for a number of paths (10 by default).

Each path gets its own colour on the chart, and the **Float path** columns show path and order.
**Group by path** groups the rows by path; **Clear paths** removes it all. Float paths are never
written to the programme.

## Review

- **Schedule health**: the DCMA 14-point check. See [Schedule health](Schedule-Health).

## Show only

![Look-ahead, four weeks](images/analyse-look-ahead.png)

Filter chips that combine:

- **All** clears every filter.
- **Critical** and **Negative float**.
- **Look-ahead**: only the work still to do in a window from the data date (4 weeks by default).
  Right-click it or use its arrow for 2, 4 or 6 weeks, 3, 6 or 12 months, or **Custom…**.
- **Filters**: built-in filters (not started, in progress, completed, milestones), **Custom
  filter…**, and saved custom filters, kept in the project and shared with the team. Right-click a
  cell for **Filter › Same … as this** or a column title for **Filter on this column…**.

When the table shows only some activities, from
[Schedule health](Schedule-Health#show-these-in-the-table) or **Show only traced**, a **Filtered
by** chip says so here and in a bar above the table; its **×** shows them all again. The other
filters stay on with it.

The same chips are on the [Layouts tab](Layouts-Tab).
