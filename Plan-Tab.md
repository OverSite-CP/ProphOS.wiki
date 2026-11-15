# Plan tab

Build and change the programme, then schedule it. The tab fits a 1366 x 768 screen at 100%:
commands used less often are compact (two to a column) or under **Edit › More**. Editing needs a plan that allows it (see
[Plans and licences](Plans-and-Licences)); otherwise the commands are greyed with the reason.

![The Plan ribbon](images/plan-ribbon.png)

## File

- **Save** (Ctrl+S), **Save as…**, **Close programme** (Ctrl+W).

## Activities

- **Add activity** (Insert): below the selected activity in its WBS; at the end of a selected
  WBS row; or at the bottom. The new ID follows the selected one plus the increment (A1010 gives
  A1020), never jumping past an ID already used. Its name opens for typing.
- **Delete activity** (Delete): deletes the selected activities with their relationships,
  assignments and expenses, after asking. One undo step.
- **Dissolve**: deletes the selected activities and links each predecessor straight to each
  successor.

## Logic

- **Link** (Ctrl+L): links the selected activities in the order you clicked them. See
  [Relationships and linking](Relationships-and-Linking).

## Edit

- **Cut**, **Copy**, **Paste** (Ctrl+X, C, V): copied activities keep the relationships among them
  and paste as new activities (IDs get `-1`, `-2`… to stay unique). A copy also pastes into Excel
  as text with column titles; rows of text from Excel paste in as new activities.
- **More** opens the ones used less often:
  - **Fill down** (Ctrl+E): copies the first selected row's name or duration (the column last
    clicked) down the selection.
  - **Select all** (Ctrl+A): every row shown.
  - **Replace…**: find and replace in activity names or IDs, over all activities or the
    selection, previewed first. ID clashes are refused.
  - **Renumber…**: prefix, start, increment, zero-padding and suffix, in table order. Baselines
    follow the activities, not their IDs.

Select several rows with Ctrl+click, or a range with Shift+click.

## WBS

![Build WBS](images/plan-build-wbs.png)

- **Add child**, **Add sibling**, **Rename…**, **Delete…**, **Indent**, **Outdent**, **Up**,
  **Down**, **Move to WBS…** and **Build WBS…** (the whole tree in one window), on the WBS row
  selected in the grid; WBS rows have the same commands on their right-click menu, and rows can be
  dragged. See [WBS editing](WBS-Editing).

## History

- **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y). Scheduling does not clear undo, and the history is
  saved with the programme. In a shared programme Ctrl+Z undoes your own last change.

## Schedule

- **Schedule (F9)**: a full forward and backward pass from the data date with the programme's
  schedule options. ProphOS shows what moved.
- Only edits that can move a date mark the programme unscheduled; the status line counts them
  (**Reschedule N edits**). Names, IDs, codes and user fields do not.
- **Options…** (Schedule options): see [Setup](Setup-Tab#schedule-options).
- **Columns…**: choose the table's columns and their order.

## Editing in the table

![The row right-click menu](images/plan-right-click.png)

Click a cell to edit it. Activity IDs must be unique and not blank: a clash offers to add a prefix
or suffix, type another ID, or take the next free one. Right-click a row for **Add activity
below**, **Delete activity…**, **Link…**, **Add link**, **Trace forward**, **Trace backward**,
**Driving path**, **Why?** (on forecasts), **Go to in the Gantt**, **Properties**, **Add comment…**,
the micro plan commands, **Export table to Excel…** and **Filter**. Right-click a column title to
sort, filter, group by it, hide it or open **Columns…**.
