# Schedule health

**Analyse › Review › Schedule health** runs the DCMA 14-point assessment on the programme on
screen and lists the result in the details panel.

![DCMA results against their thresholds](images/schedule-health.png)

## The checks

| # | Check | Looks for |
|--:|:--|:--|
| 1 | Logic | Activities missing a predecessor or a successor |
| 2 | Leads | Relationships with a negative lag |
| 3 | Lags | Relationships with a positive lag |
| 4 | Relationship types | Too few finish-to-start relationships |
| 5 | Hard constraints | Constraints that stop the logic moving dates |
| 6 | High float | Total float over the threshold |
| 7 | Negative float | Total float below zero |
| 8 | High duration | Remaining durations over the threshold |
| 9 | Invalid dates | Actual dates after the data date, or forecasts before it |
| 10 | Resources | Activities with no resources or costs |
| 11 | Missed tasks | Work the baseline had finished by now that is not finished |
| 12 | Critical path test | Whether a delay on the critical path moves the finish |
| 13 | Critical path length index (CPLI) | How achievable the finish is |
| 14 | Baseline execution index (BEI) | Work finished against work the baseline planned |

Checks 11 and 14 are measured against the **project baseline** (**Control › Baselines › Assign
baseline…**). With no project baseline they say they were not assessed.

## Reading the result

Each check shows its count and percentage, pass or fail, the threshold it was measured against,
and examples. Click a check to see up to 10 examples, and click an example to go to the activity.

## Show these in the table

Under an open check, **Show these N in the table** shows every activity the check flags in the
table and the chart, not only the 10 examples (for a check on relationships, their successors).
Work through them with your own columns, or send them to Excel with **Report › Export table…**.

A **Filtered by: <check> (N)** chip on Show only, and a bar above the table, say what is shown;
their **×** shows everything again.

## Your own thresholds

By default the DCMA's thresholds apply. A project can set its own on **Setup › Project › Project
details › Schedule health (DCMA)**. The Threshold column then shows *(project)* beside each one the
project changed. Dashboards use the same thresholds.

## Other findings

Next to Schedule health, the details panel can show:

- **File findings**: things in the XER that contradict themselves or that ProphOS had to adjust.
- **Scheduling warnings**: anything ProphOS met while scheduling that you should know about.
