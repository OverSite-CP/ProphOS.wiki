# Resource & Cost tab

Resources, assignments and expenses for the programme on screen. All are read from the XER and
written back to it.

## Resources

The programme's resources: ID, name, type (labour, non-labour or material), calendar, maximum
units, rates by effective date, and cost per use. Add, change and remove them. A project's shared
resources are managed on **Setup › Project › Resources**.

## Assignments

![The Assignments table](images/resource-assignments.png)

Every resource assignment in the programme in one table: resource, activity, budgeted, actual and
remaining units and costs. Edit them in place. The [Activity panel](Activity-Panel)'s Resources
tab shows the selected activity's assignments.

## Expenses

Costs that are not resources: name, category, and budgeted, actual and remaining cost. Add, change
and remove them.

## What ProphOS does with them

- Costs are kept as entered (or as the XER file gave them). ProphOS does not recalculate a cost when units
  or rates change.
- Resources do not drive dates: activities schedule on their own calendar, and there is no
  resource levelling yet.
- Dashboards spread assignments over time (by the XER file's resource curves where the XER has them) for
  S-curves, histograms and earned-value reporting.

See [Known limitations](Known-Limitations).
