# Baselines

A **baseline** is a record of the programme's dates at a moment, to measure progress against.
In ProphOS a baseline holds each activity's start and finish (actual dates where it has them).

## Capture a baseline

1. Schedule (F9).
2. **Control › Baselines › Capture baseline…**, and name it.

The whole programme is also kept as a version, so you can open it later.

## Choose which baselines are used

![Assign baseline](images/baselines-assign.png)

**Control › Baselines › Assign baseline…**:

- the **project baseline**: drawn under the bars and used by Schedule health (missed tasks, BEI),
  dashboards and the change report;
- **BL1**, **BL2**, **BL3**: the primary, secondary and tertiary user baselines.

You can also make another programme in the project, or a kept version, a baseline of the open
programme. Activities are matched by Activity ID, and ProphOS tells you how many matched, are
missing and are new.

## Baseline programmes

A programme marked as a baseline shows with its own icon and a *baseline* tag in the Navigator.
ProphOS warns before you edit it, and a **Push** never changes it. Right-click › **Un-mark as
baseline** to undo.

## Showing baselines

**Control › Compare** or **Layouts › Bars**: tick the baselines to draw under the bars, each in its
own colour, with a legend on screen and in print.

## Versions

**Control › Baselines › Versions…** lists the programme's kept versions: keep one now, compare two,
or revert. Keep a version at every update: [Insights](Insights-Tab) learns from them.

## Baselines and XER files

- An XER with several projects opens on an import screen that tells main programmes from
  baselines. You confirm each role.
- **Save as XER…** can include one baseline, as a separate project, for you to make a baseline. See [XER import and export](XER-Import-and-Export).
