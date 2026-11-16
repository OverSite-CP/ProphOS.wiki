# The main window

```
┌ title bar ─────────────────────────────────────────── account chip ┐
│ Setup  Plan  Resource & Cost  Control  Analyse  Insights  Layouts   │
│ Report  Integrate  Administer                     (stage tabs)      │
│ ribbon: the chosen tab's commands, in groups                        │
├ Navigator ┬ activity table ───────────┬ Gantt chart ───────────────┤
│           │                           │                            │
│           ├ details panel: Activity, Schedule health, Trace logic… ┤
└ status line: data date, rows, who else is here, comments ──────────┘
```

![The main window: Plan tab, activity table, Gantt chart and details panel](images/main-window-overview.png)

## Stage tabs and the ribbon

The ten tabs follow a planner's work, from setting up to reporting. Each changes the ribbon only;
the programme on screen stays the same. A command that cannot run yet is greyed, and its tooltip
says why.

## Activity table and Gantt chart

- The table is grouped by WBS (or by an activity code, or not at all). Click a column title to
  sort; Shift+click to add a further sort key.
- Double-click a column edge to fit it. Drag to resize.
- The Gantt chart draws bars by type, critical work in red, progress, baseline bars, relationship
  lines, non-working time and the data date line.
- The table and chart scroll sideways on their own scroll bars; Shift+wheel scrolls sideways too.
- **Search** at the top right: Ctrl+F to jump to it; Enter (or F3) for the next match, Shift+Enter (or Shift+F3) for the one before, Escape to clear it. A match inside a folded WBS node is shown, the node opened.

## Details panel

Along the bottom, or docked right (**Layouts › Panels › Dock right**). Its tabs include the
[Activity panel](Activity-Panel), Schedule health, File findings, Scheduling warnings, Trace logic,
Float paths, Changes, Comment sheet and the Insights panes. Drag its edge to resize, or hide it
with **Layouts › Panels › Details**.

## Status line

Shows the data date and row count, who else has the programme open (**Also here**), open comments,
notices, and **Reschedule N edits** when edits are waiting for F9.

## Saving

**Ctrl+S** saves from anywhere. The title bar shows **• edited** while there are unsaved changes,
and ProphOS asks before closing, quitting or signing out. Programmes in a shared workspace are also
saved continuously: see [Working together](Working-Together).

## When something goes wrong

If part of a window fails, it shows **ProphOS hit a problem** with **Reload window**, **Send crash
report…** and **Show log folder**, and says whether your changes are safe. See
[Troubleshooting and FAQ](Troubleshooting-and-FAQ).
