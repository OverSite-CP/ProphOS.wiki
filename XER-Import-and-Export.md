# XER import and export

ProphOS reads and writes **XER** files itself. Nothing else (no Java, no other software) needs to
be installed.

## Open an XER

- **Integrate › Files › Import…**: into a project, to edit and save there.
- **Quick look…**: read-only, with no project. **Add to a project…** later if you want to keep it.
- Or drop the file on the window.
- **Clean on import…**: as Quick look, but first lets you leave things out (see
  [Clean on import](#clean-on-import)).

ProphOS schedules the programme on opening with the scheduling options the file records, so you see
its dates worked out by ProphOS. **Administer › XER compliance** compares them with the dates
stored.

### What is read

Activities, WBS, calendars (with exceptions), relationships and lags, constraints, progress,
the project's scheduling options, resources and rates, assignments, expenses, activity codes,
activity user fields, XER resource curves and units of measure, and the programme's currency with
its **number format** (the decimal and digit grouping symbols of the file's currency table).

## An XER in a zip

**Open**, **Add programme…**, **Clean on import…** and dropping a file on the window all take a
**.zip** that holds XER files. With one XER in it, it opens straight away. With several, ProphOS
lists them (with the folder in the zip, the size and the date saved) and you choose one. Only that
file is unzipped, into a temporary folder; the zip itself is not changed, and other files in it are
ignored. An XER of several projects then goes on to the import screen below.

## A file with several projects

![An XER with a programme and its baseline](images/xer-multi-project-import.png)

When an XER holds more than one project, an import screen lists them and suggests a role for each:

- **Main programme**: imported as a programme.
- **Baseline of** a main programme: attached to that programme as a baseline (matched by Activity
  ID).

Each suggestion says why ("Found: the file links it", "Found: saved by ProphOS", "Suggested: check it").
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

![Clean on import, with the No costs preset](images/xer-clean-on-import.png)

The XER file itself is never changed. **File findings** records what was cleaned; to have
everything back, open the file again the usual way. Notebook text is never imported by ProphOS,
so it is shown as left out.

## Save as XER

![Save as XER with Include a baseline](images/xer-save-as-xer.png)

**Integrate › Files › Save as XER…** writes the programme into the project's `Exports` folder.
Schedule (F9) first: an unscheduled programme is refused.

The file carries the activities, WBS, calendars, logic, constraints, progress, resources,
assignments, expenses, activity codes and user fields, and a user field **OSGUID** on each
activity, so ProphOS can match the activities when the file comes back.

The file's currency is the programme's (US dollars when it has none), written with its number
format: **1,234.56** (a period for decimals, a comma between thousands; the XER default and ours
for every currency) or **1.234,56**. Choose it in **Setup › Programme details** or when you
[create the programme](Creating-Programmes). A file you open keeps the format its currency table
states, and writes it back the same. It is written to the file's currency table.

Before saving, a short window asks:

- **Include a baseline** (off by default): choose one of the programme's baselines. It is written
  as a project of its own in the same file, named after the programme with `-BL1`.
- **Include micro plan durations in use (not embedded)**, when any are in use: written as if
  embedded, for this export only.
- **Clean on export** (below).
- **XER version** (20.12 by default; also 23.12, 22.12, 21.12, 19.12, 18.8, 17.12, 16.2, 15.2
  and 8.4): the version written in the file's header, below.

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
- **Calendars written as project calendars**: off in every preset for now; otherwise the importing tool adds the
  file's calendars to its global calendars.

The preview counts what goes (click a line for the names) and reschedules the cleaned copy:
"Dates unchanged: n of n activities", or which activities would move. ProphOS remembers your last
choice.

![Save as XER with Clean on export](images/xer-clean-on-export.png)

### XER version

**XER version** sets the version written in the file's header, for a scheduling tool that
checks it. It changes only the header: the file's tables and fields are the same whichever you
choose, and an older version may ignore fields it does not know. ProphOS remembers your last
choice on this PC. It has been tested by import into one version (23.12).

### Making the included baseline a baseline

An XER does not link a baseline by itself. After importing both projects into your scheduling tool:

1. Open the programme's project.
2. Convert the `-BL1` project to a baseline of the current project.
3. Assign it as the project baseline.

A ProphOS baseline is dates only, so the baseline project carries each activity's baseline start
and finish, with no logic, progress or resources.

## Using the saved file

Import the XER file into your scheduling tool, then create a new project or update an existing one.

## What does not survive a round trip

Some things an XER file or ProphOS cannot hold change or drop. See
[Known limitations](Known-Limitations#xer-files). In short: the project's own scheduling options
are not written (defaults apply); resource curves and units of measure are read but not
written; a double quote in a name is doubled each round trip.

## Save as XML

**Integrate › Save as XML…** (1.0.3, editors) writes the programme as an XML schedule file: one
project, with ProphOS's scheduled dates, for tools that import XML rather than XER.

1. Reschedule (F9) first. ProphOS then checks the programme for what an import would refuse:
   blank or repeated activity IDs, IDs or names that are too long, blank codes, user fields with no
   title, unnamed calendars, characters the file cannot carry, and more.
2. Each finding has a fix, ticked by default. The fixes are made on a copy, never on your
   programme, and the dialog shows what would remain and that no date has moved.
3. Choose the XML version for the file's header, approve, and save.

Baselines are not written to the XML file. To take one across, open it as a programme and save it
on its own.

## Other formats

XML, Microsoft Project and Asta files are not read yet. Export is to XER, XML, PDF, Excel,
PowerPoint and PNG (from the reports).
