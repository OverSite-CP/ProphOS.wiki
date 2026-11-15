# P6 import and export

ProphOS reads and writes Primavera P6 **XER** files itself. Nothing else (no Java, no P6) needs to
be installed.

## Open an XER

- **Integrate › Files › Import…**: into a project, to edit and save there.
- **Quick look…**: read-only, with no project. **Add to a project…** later if you want to keep it.
- Or drop the file on the window.
- **Clean on import…**: as Quick look, but first lets you leave things out (see
  [Clean on import](#clean-on-import)).

ProphOS schedules the programme on opening with the scheduling options the file records, so you see
its dates worked out by ProphOS. **Administer › P6 compliance** compares them with the dates P6
stored.

### What is read

Activities, WBS, calendars (with exceptions), relationships and lags, constraints, progress,
the project's scheduling options, resources and rates, assignments, expenses, activity codes,
activity user fields, P6 resource curves and units of measure, and the programme's currency with
its **number format** (the decimal and digit grouping symbols of the file's currency table).

## An XER in a zip

**Open**, **Add programme…**, **Clean on import…** and dropping a file on the window all take a
**.zip** that holds XER files. With one XER in it, it opens straight away. With several, ProphOS
lists them (with the folder in the zip, the size and the date saved) and you choose one. Only that
file is unzipped, into a temporary folder; the zip itself is not changed, and other files in it are
ignored. An XER of several projects then goes on to the import screen below.

## A file with several projects

![An XER with a programme and its baseline](images/p6-multi-project-import.png)

When an XER holds more than one project, an import screen lists them and suggests a role for each:

- **Main programme**: imported as a programme.
- **Baseline of** a main programme: attached to that programme as a baseline (matched by Activity
  ID).

Each suggestion says why ("Found: P6 links it", "Found: saved by ProphOS", "Suggested: check it").
Change any role, then confirm. At least one must be a main programme. The screen also has a
**Clean on import** tick box (off unless you tick it).

## Clean on import

To leave things out of a programme as it comes in, use **Integrate › Files › Clean on import…** (or
tick **Clean on import** on the screen for a file with several projects). Opening an XER the usual
way never shows this.

Choose a preset, or **Choose what is cleaned** for the tick boxes:

| Preset | Leaves out |
|:--|:--|
| **Keep everything** | Nothing (the default) |
| **Tidy** | Calendars, resources, activity code values and user fields that nothing uses; odd characters in names |
| **No costs** | As Tidy, plus rates and costs (set to zero) and expenses |
| **Logic only** | Resources, assignments, expenses, activity codes and user fields |

The preview lists what goes, with a count for each (click a line for the names), and reschedules
the cleaned copy to check that the dates are unchanged ("Dates unchanged: 120 of 120 activities").
External dates (the early start and late finish a link to another project brings) are kept by every
preset; ticking **External dates** clears them, which can move dates, and the preview then says
which activities move.

![Clean on import, with the No costs preset](images/p6-clean-on-import.png)

The XER file itself is never changed. **File findings** records what was cleaned; to have
everything back, open the file again the usual way. P6 notebook text is never imported by ProphOS,
so it is shown as left out.

## Save as XER

![Save as XER with Include a baseline](images/p6-save-as-xer.png)

**Integrate › Files › Save as XER…** writes the programme into the project's `Exports` folder.
Schedule (F9) first: an unscheduled programme is refused.

The file carries the activities, WBS, calendars, logic, constraints, progress, resources,
assignments, expenses, activity codes and user fields, and a user field **OSGUID** on each
activity, so ProphOS can match the activities when the file comes back.

The file's currency is the programme's (US dollars when it has none), written with its number
format: **1,234.56** (a period for decimals, a comma between thousands; P6's own default and ours
for every currency) or **1.234,56**. Choose it in **Setup › Programme details** or when you
[create the programme](Creating-Programmes). A file you open keeps the format its currency table
states, and writes it back the same. In P6 it shows under **Admin › Currencies**.

Before saving, a short window asks:

- **Include a baseline** (off by default): choose one of the programme's baselines. It is written
  as a project of its own in the same file, named after the programme with `-BL1`.
- **Include micro plan durations in use (not embedded)**, when any are in use: written as if
  embedded, for this export only.
- **Clean on export** (below).

### Clean on export

Leave things out of the file you send. **The programme keeps everything; only this file is
cleaned.**

| Preset | Leaves out of the file |
|:--|:--|
| **Full** | Nothing: the file as ProphOS always wrote it (the default) |
| **Send to client** | Calendars, resources, activity code values and user fields that nothing uses; expense categories (the expenses stay). External dates stay, as a tick box |
| **No costs** | As Send to client, plus rates and costs (set to zero) and expenses |
| **Logic only** | Resources, assignments, expenses, activity codes and user fields |
| **Anonymise** | As Logic only, and every name replaced: activities become `ACT-00000`…, WBS, calendars and the project renamed; no OSGUID |

**Choose what is cleaned** shows the tick boxes, grouped by purpose. Two are worth knowing:

- **ProphOS identity field (OSGUID)**: kept by Send to client, so the copy the client returns can be
  matched to your programme. Tick it to leave it out.
- **External dates**: kept by every preset, so the dates in the file match the ones you see.
  Tick it to clear the external early start and late finish dates; this can move dates, and the
  preview says which.
- **Calendars written as project calendars**: off in every preset for now; P6 otherwise adds the
  file's calendars to its global calendars.

The preview counts what goes (click a line for the names) and reschedules the cleaned copy:
"Dates unchanged: n of n activities", or which activities would move. ProphOS remembers your last
choice.

![Save as XER with Clean on export](images/p6-clean-on-export.png)

### Making the included baseline a baseline in P6

P6 does not link a baseline from an XER by itself. After importing both projects into P6:

1. Open the programme's project.
2. **Project › Maintain Baselines › Add › Convert another project to a baseline of the current
   project**, and choose the `-BL1` project.
3. **Project › Assign Baselines** to make it the project baseline.

A ProphOS baseline is dates only, so the baseline project carries each activity's baseline start
and finish, with no logic, progress or resources.

## Into P6

In P6: **File › Import › Primavera PM (XER) › Project**, choose the file, then create a new project
or update an existing one.

## What does not survive a round trip

Some things P6 or ProphOS cannot hold change or drop. See
[Known limitations](Known-Limitations#p6-files). In short: the project's own scheduling options
are not written (P6's defaults apply); resource curves and units of measure are read but not
written; a double quote in a name is doubled each round trip.

## Other formats

P6 XML, Microsoft Project and Asta files are not read yet. Export is to XER, PDF, Excel,
PowerPoint and PNG (from the reports).
