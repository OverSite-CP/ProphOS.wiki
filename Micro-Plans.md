# Micro plans

A **micro plan** plans one activity in detail: a few micro activities with their own durations and
logic, inside the span of the activity in the programme.

## Make one

![The micro plan editor with its roll-up](images/micro-plan-editor.png)

Right-click an activity › **New micro plan…**. The editor opens over the programme:

- at the top, the activity as the programme has it (read-only), drawn as a grey bar with its
  finish as a dashed line;
- beneath, the micro activities: ID, name, duration, dates and bars. Link them by dragging between
  bars or in the relationships section; loops are refused. Add constraints where needed.
- the **roll-up**: the micro plan's span, finish and variance against the activity.

A micro plan starts no earlier than the data date. An activity in progress is planned for the
work left. A complete activity cannot have one.

## Using the result

Two ways to bring the micro plan's duration into the programme:

- **Use micro plan duration** (a switch in the roll-up): scheduling takes the micro plan's span as
  the activity's duration while the switch is on. The activity's own duration is untouched.
  **Layouts › Micro plans › In use** controls whether your screen applies the micro plans in use.
- **Embed micro plan duration…**: writes the span into the activity permanently, after asking. It
  shows in every export. **Restore previous duration** puts the old one back.

## The icon

An activity with a micro plan shows a small stacked-bars icon after its name: **amber** when the
micro plan runs past the activity's finish and is not used, **blue** when its duration is used or
embedded, **grey** otherwise. Hover for the details.

## Open, discard

- Right-click the activity › **Open micro plan…**, or open it from its line in the Navigator.
- **Discard micro plan…** removes it for everyone, after asking. The activity stays.

Micro plans need a plan that allows editing. See [Branches and Integrate](Branches-and-Integrate)
for whole-programme what-ifs.
