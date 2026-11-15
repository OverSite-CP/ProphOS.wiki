# Activity panel

The **Activity** tab of the details panel shows the selected activity. It is read-only on a plan
that cannot edit, and editable otherwise. Choose which of its tabs show, and their order, in
**Layouts › Options… › Panels**.

## General

![The General tab](images/activity-panel-general.png)

Activity ID, name, type, calendar, WBS, original duration and constraint. Type over the Activity
ID to change it; a blank or duplicate ID is refused in plain words.

Activity types: task dependent, resource dependent, level of effort, start milestone, finish
milestone and WBS summary.

## Status

Original and remaining duration, actual start and finish, percent complete, the constraint and its
date, and suspend and resume dates.

Constraints: start on, start on or after, start on or before, finish on, finish on or after,
finish on or before, mandatory start, mandatory finish, and as late as possible.

## Relationships

![Predecessors and successors side by side](images/activity-panel-relationships.png)

Predecessors and successors as two tables, like the main grid:

- Default columns: Activity ID, Activity Name, Type (a drop-down in the cell), Lag (type in the
  cell), Driving (◆), relationship free float and the other activity's early start (ES) and early
  finish (EF).
- Choose the columns with the column chooser. Every date is its own column, as in an XER file: ES, EF, LS
  and LF (early and late), AS and AF (actual start and finish, blank until the activity starts or
  finishes), and RES, REF, RLS and RLF (remaining early and late dates, shown only for activities
  that have started and are not finished). Point at a title for the full name.

  ![The relationship tables with the late and actual date columns added](images/activity-panel-relationship-dates.png)

- When the two tables need more room than the panel has, side by side shows them stacked until
  the panel is wider.
- Show the two tables **stacked** or **side by side**.
- Add a predecessor or successor, or remove one.

See [Relationships and linking](Relationships-and-Linking).

## Resources

![The Resources table](images/activity-panel-resources.png)

The activity's assignments as a table: Resource (a drop-down: choosing another keeps the units and
costs), type, budgeted, actual and remaining units, units per period, and budgeted, actual and
remaining cost, each typed in its cell.

## Codes, Expenses, User fields

The activity's code values, expense items and user-field values.

## Comments

The activity's comment threads. Add one, reply (Ctrl+Enter sends), assign, set a due date, close.

## Keys in the panel's tables

Arrow keys, Home, End, Page Up and Page Down move; Enter or F2 edits the cell; Delete removes the
row; Escape cancels an edit.
