# Creating programmes

Make a new programme in a project, blank or from another programme used as a template, ready to
build in the [Plan tab](Plan-Tab) and to export to XER. Creating needs a plan that allows editing
(the trial does; the free plan does not, see [Plans and licences](Plans-and-Licences)); otherwise
the command is greyed with the reason.

## Where to start

- **Setup › Create programme…**: in the project chosen in the Navigator (or it asks which).
- **Right-click a project** in the Navigator › **Create programme…**.
- **Integrate › Files › Create programme…**, or **Create programme…** on the start screen.

A programme is always made inside a project, also from a quick look.

## The steps

![Create programme: choosing the start](images/create-programme-start.png)

**Start from**: **Blank**, or **Template** (another programme you can view, from any project of
the workspace; search by name). A template's preview lists what is copied, each a tick box:
calendars, code types and values, user fields, resources (with their rates), schedule options and
currency. The WBS, activities, relationships and baselines are never copied.

![Create programme from a template: what would be copied](images/create-programme-template.png)

**Region** (Blank only): choose a regional starting point, or **No region** (the default). A
region fills in its public holidays as non-working days on the default calendar (named, for
example, "NZ 5 Day Workweek (public holidays)"), its currency and number format, a starter WBS
(Design, Procure, Build with Foundations and Frame, Handover) and a few plain linked activities.
Everything stays editable before **Create**; going back to **No region** takes away what the
region filled in and keeps your own changes. The regions are New Zealand (with a choice of
regional anniversary day), Australia – New South Wales, Australia – Victoria, United Kingdom –
England and Wales, Singapore and Japan. The holidays come from each government's official list,
from 2026 to 2030 where the dates are fixed by law, otherwise to the last year published (2027
for Victoria, Singapore and Japan, 2028 for England and Wales); add later years yourself. Check
them against your project's requirements.

1. **Identity**: the **Project ID** (at most 20 characters: letters, digits, `-`, `_` and `.`; it
   is the XER Project ID and the code of the root WBS node) and the **programme title** (the root WBS
   node's name). Next stays off until both pass; each field says why an XER file needs it.
2. **Dates**: planned start, data date (not before the planned start), and an optional must
   finish by.
3. **Calendars**: the default calendar, from the templates or copied.
4. **Codes and fields**: starter code sets you can tick (Zone, Trade, Phase, Responsibility), with
   editable values.
5. **Scheduling**: activity ID prefix and increment, currency and its **number format** (1,234.56
   or 1.234,56; the XER default is 1,234.56; yen are written with no decimals), an optional
   **starter WBS** typed as an outline (indent with two spaces), and **Add starter activities**
   (a start milestone, one task under each lowest starter node and a finish milestone, linked in
   order). The review shows them.
6. **Review**: what will be made, and **Export readiness**: the checks an XER import needs (one root
   WBS node, codes unique among siblings, no code over 40 characters, calendars with working
   hours, and so on). Required checks must pass before **Create**.

![Create programme: export readiness](images/create-programme-review.png)

**Create** adds the programme to the project. If its calendars have the same names as the
project's but different hours, ProphOS asks how to reconcile them first; the window stays where it
was while you answer, and **Cancel** adds nothing. Once the programme is in, it opens in the
**Plan** tab, where its [WBS is built](WBS-Editing) and activities added.

## Export to XER

Save the new programme as an XER from **Integrate › Save as XER**. It has one root WBS node coded
as the Project ID, every activity is under a WBS node, and the currency and its number format are
the ones chosen (change them later in **Setup › Programme details**). See
[XER import and export](XER-Import-and-Export).
