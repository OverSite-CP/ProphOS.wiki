# Control tab

Progress, baselines, versions, changes and comments.

## Compare

- **Baseline bars**: choose which baselines draw under the activity bars: the project baseline
  and the primary, secondary and tertiary user baselines (BL1 to BL3), each in its own colour,
  with a legend. Saved in the layout.
- **Changes**: what changed in the programme, newest first: when, who, the activity, and from
  what to what. Filter by person, date, activity and field; go to the activity; **Revert this
  change** (recorded as a new change); highlight changed cells.

![The Changes panel](images/control-changes.png)

## Comments

![The comment sheet](images/control-comment-sheet.png)

- **Add comment…**: leave a comment on the selected activity: a query, issue, action, risk,
  change or note, with a priority, an assignee and a due date. Others reply in threads.
- **Close… and Reopen…**: closing a comment needs a **Closing comment** saying how it was
  resolved; the button stays greyed until you have written it. The note is shown at the end of
  the thread ("Closed by Ann on 13-Nov-26 10:30: ..."). Not ready to close? **Add a further
  comment instead** keeps it open. A closed comment is reopened with a **Reason for reopening**.

  ![Closing a comment](images/comments-close-form.png)

  ![A closed comment, with its closing comment](images/comments-closed-thread.png)
  The comment's author and assignee get a notice when someone else closes or reopens it. Only
  the comment's author, its assignee or an administrator can close or reopen it; for anyone else
  the buttons are greyed and the tooltip says who can. They can still reply.
- **Comment sheet**: every comment on the programme (or the whole project), with filters, and
  **Export to Excel…**. The sheet and the workbook carry Closed, Closed by and the Closing
  comment; comments closed before closing comments existed say "Closed without a comment".

Activities with comments show a dot after their name, amber while any is open.

## Progress and baselines

![Update progress](images/control-update-progress.png)

- **Update progress…**: choose a new data date. Activities planned to start before it get an
  actual start; those planned to finish by it get an actual finish and 100%; the rest get their
  remaining duration worked out. Apply it to every activity planned before the date, or only the
  selection. Then reschedule (F9).
- Progress for one activity is edited in the [Activity panel](Activity-Panel)'s Status tab.

## Baselines

- **Capture baseline…**: keeps the programme's dates as a baseline, and the whole programme as a
  version. Schedule (F9) first.
- **Assign baseline…**: chooses the project baseline and BL1 to BL3. You can also make another
  programme in the project, or a kept version, a baseline of this one.
- **Upload baseline…**: brings in a baseline from a file.
- **Versions…**: keep the programme as it is now, compare versions, or revert to one.

See [Baselines](Baselines).
