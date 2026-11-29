# Known limitations

What ProphOS does not do yet, what it does instead, and how you would notice. We would rather tell
you than leave you to find out.

## Scheduling

| What | What ProphOS does instead | How you would notice |
|:--|:--|:--|
| Resource calendars driving dates | Resource-dependent activities schedule on their own calendar | Dates differ from the stored dates where assigned resources have their own calendars |
| Float across calendars | Float is worked out on each activity's own calendar | Total float differs from the stored float where a driving path crosses calendars |
| Resource levelling | Not done; over-allocation is not detected | Levelling delays never appear |
| Elapsed-duration activities | Treated as task dependent | The activity observes non-working time |
| Expected finish | Ignored | The XER file's expected finish does not pull an activity in |
| Longest path as the critical definition | Critical is total float at or below a threshold | Choose total float in the schedule options |
| Monte Carlo risk analysis | Not available | — |
| Float paths | Worked out for analysis only, never saved | A saved or exported file carries no float path values |

## XER files

| What | What happens | How you would notice |
|:--|:--|:--|
| Other XML formats, Microsoft Project, Asta | Not read yet | Only XER opens |
| Save as XML | One project per file, no baselines | Save a baseline as its own file |
| The project's scheduling options on export | Not written; defaults apply | After importing the file, the project's scheduling options are the defaults |
| Resource curves and units of measure | Read and used, not written back | After a round trip, assignments are linear and resources have no unit of measure |
| A double quote in a name | Doubled on each round trip | `Pour "level 2"` comes back as `Pour ""level 2""` |
| An in-progress activity with no remaining duration | Written with its whole original duration | The full duration shows as remaining |
| Leveling priorities | Written as the default | A project's own priorities return as the default |
| Rates 2 to 5, expense quantities and unit prices, role-only assignments, code value hierarchy, user fields on anything but activities | Dropped on import (role-only assignments and indicator fields are warned) | Those come back empty after a round trip |
| Fields an XER file cannot hold | Cost per use dropped; yes/no user fields written as 0/1; code types written at project scope | Seen after a round trip of a programme edited in ProphOS |
| A programme made with Create programme | Its export readiness list is ProphOS's reading of what an XER file needs, not a check by another tool | An XER of a created programme could still be refused on import for a rule we have not met; tell us the message |
| A baseline in an exported XER | Written as a separate project; The XER does not link it by itself | Make it a baseline by hand (see [XER import and export](XER-Import-and-Export)) |
| WBS codes from XER files that do not follow "parent code, dot, segment" | Kept as they are when a node is moved or its parent renamed, and written back with the same short names; a short name already used by the new siblings becomes `X-2` | A note after the move; a short name that starts with its parent's and a dot (`PC.X` under `PC`) comes back as `X` |

## Costs and resources

| What | What happens |
|:--|:--|
| Costs | Kept as given, never recalculated from units and rates |
| Earned value | Worked out by dashboards for reporting only, never written to the programme |
| Assignment dates, lags and resource calendars | Assignments are spread over the activity's dates and calendar, by resource curve where there is one |

## The app

| What | Notes |
|:--|:--|
| POAP links in PowerPoint | Joined to the shape only where PowerPoint's standard connection points exist (bars other than chevrons, and diamond milestones); elsewhere they stay put if the shape is moved |
| Programme sharing | Switched off |
| macOS and Linux | Not available yet |
| Look-ahead and the Analyse ribbon | With Look-ahead on, the ribbon is a few pixels wider than a 1366-pixel window and shows a thin scroll bar; everything stays reachable |
| Insights | P50 / P80 completion, Health score, Logic check and Auto-code are still to come; no learnt forecast for work not started |

Found something that should be here? [Open an issue](../issues/new/choose).
