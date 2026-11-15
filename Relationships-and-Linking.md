# Relationships and linking

ProphOS has P6's four relationship types: **finish-to-start (FS)**, **start-to-start (SS)**,
**finish-to-finish (FF)** and **start-to-finish (SF)**, each with a lag (negative for a lead) on
the relationship's lag calendar.

## Link the selected activities (Ctrl+L)

1. Click the first activity (the predecessor).
2. Ctrl+click the next (the successor). Shift+click takes a range from the first.
3. Press **Ctrl+L**, or right-click › **Add link**, or **Plan › Logic › Link**.

The activities are linked in the order you clicked them: A → B, and with more selected, a chain
A → B → C. A new link is finish-to-start with no lag. Pressing Ctrl+L again on a pair already
linked finish-to-start adds a start-to-start link, then a finish-to-finish one. Change the type or
lag afterwards in the [Activity panel](Activity-Panel).

![Two activities selected and linked with Ctrl+L](images/linking-ctrl-l.png)

ProphOS refuses, and says why:

- a link that would make a loop;
- a link to or from a WBS row.

It works in the table and on the Gantt chart.

## Drag on the Gantt chart

Drag from the end of one bar to another bar to link them.

## In the Activity panel

**Relationships** lists predecessors and successors. Add one, change the type from the drop-down,
type the lag, or remove it. The **Driving** column marks the relationships that set the
activity's dates. The other activity's early dates show by default; add its late, actual and
remaining dates (LS, LF, AS, AF, RES, REF, RLS, RLF) from the column chooser.

## Remove a link

In the [Activity panel](Activity-Panel)'s Relationships tab, select the relationship and press
Delete. Right-click a row › **Link…** opens the activity's relationships.

## Dissolve

**Plan › Restructure › Dissolve** deletes the selected activities and links each predecessor
straight to each successor, keeping the predecessor relationship's type and lag.

## Seeing the logic

Use **Analyse › Trace logic** to follow predecessors or successors level by level, and **Driving
path** to follow what drives an activity. See [Analyse](Analyse-Tab).
