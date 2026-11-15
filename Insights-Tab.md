# Insights tab

Forecasts learnt **on your PC, from your own programmes**. ProphOS ships no model trained on
anyone else's data, and nothing is sent anywhere to learn or to forecast.

Insights is open to every plan, including free.

## How it learns

When you run a forecast, ProphOS learns in the background from:

- the open programme's **earlier updates** (its kept versions with earlier data dates);
- its **completed work**; and
- if you choose, **the project's other programmes**, up to this programme's data date.

The more updates it has, the more it can learn. With too little history it says so plainly, for
example "Slip risk needs a second update of this programme".

| Forecast | Needs at least |
|:--|:--|
| Slip risk | 2 updates and 1,000 matched activities (more detailed from 3 updates and 5,000) |
| Forecast duration, work in progress | 2 updates and 100 in-progress activities whose finish is now known |

Keep a version at each update (**Control › Baselines › Versions…**) so Insights has history to
learn from.

## Forecast › Forecast duration

![Forecast duration, with Why? for one activity](images/insights-forecast-duration.png)

How long work in progress is likely to take to finish, in working days on its calendar, with a
**range** (P10 to P90) learnt with it. Adds the **Forecast duration** and **Forecast range**
columns, and a pane in the details panel.

For work **not started**, ProphOS gives no learnt number (nothing beat "as planned" reliably).
The pane instead shows how the programme's completed work ran against plan: the share that ran
longer, and the typical ratio of actual to planned.

## Risk › Slip risk

The chance that each unfinished activity's finish is later at the next update. Adds the
**Slip risk** column and a **Slip risk** watch-list (activities at or above a threshold you set).

## Why?

![Slip risk: the watch-list and Why?](images/insights-slip-risk-why.png)

Select a forecast row and choose **Why?** to see the top reasons behind it.

## Parameters

Right-click a function's button to choose:

- **Activities shown**: every activity, the selection, the selected WBS and everything under it,
  or the rows the filter shows now;
- **Learn from**: this programme only, or this programme and the project's other programmes;
- the slip risk watch-list threshold.

## Results

- **Refresh** runs the forecasts again after edits or a new update.
- **Clear** removes the forecasts and their columns. Forecasts are never written into the
  programme or its exports.

Each forecast says what it learnt from and how accurate it was on the programme's own most recent
outcomes, held back for checking.

## Later

Greyed buttons show what is coming: P50 / P80 completion, Health score, Logic check and
Auto-code.
