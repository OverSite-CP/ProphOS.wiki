# Setup tab

Set up the company, the project and the programme before (or while) you plan.

## New

- **Create programme…**: makes a programme in the project chosen in the Navigator (or asks which),
  blank or from a template: Project ID and title, dates, calendars, codes, scheduling options,
  then an export readiness check. It gets a root WBS node coded as the Project ID. See
  [Creating programmes](Creating-Programmes).

  ![Create programme: choosing the start](images/create-programme-start.png)

  ![Create programme: identity](images/create-programme-identity.png)

  ![Create programme: export readiness](images/create-programme-review.png)

  ![Create programme from a template: what would be copied](images/create-programme-template.png)

## Company

Acts on the workspace's company.

- **Company details**: name, logo (used on dashboards and reports) and templates. A new project
  can copy the company's template calendars and activity codes. Changing a template changes no
  existing project.
- **Calendars** and **Codes**: the company's template calendars and activity codes.

## Project

![A programme compared with the project standards](images/setup-push.png)

Acts on the project of the programme on screen.

- **Project details**: the project's settings, including its own **Schedule health (DCMA)**
  thresholds (see [Schedule health](Schedule-Health)).
- **Calendars**, **Codes**, **Resources**: shared by the project's programmes. A programme takes a
  change when next opened, or straight away with **Push**.
- **Push**: brings the project's programmes into line with the project's calendars, codes and
  resources. A mapping window suggests like-for-like matches, shows a preview, and applies one
  change set per programme. Baseline programmes are never changed by a push.
- **Send to project**: puts the open programme's calendars, codes and resources into the
  project's copy.

## Programme

![Programme details](images/setup-programme-details.png)

![The calendar editor with exceptions](images/setup-calendars.png)

- **Programme details**: name, currency and number format (1,234.56 or 1.234,56), dates (planned
  start, must finish by, data date), defaults for new activities (type, calendar, ID prefix, suffix
  and increment), and the XER **schedule options**.
- **Calendars**: add, rename and remove calendars; working week, hours per day, week, month and
  year, and exceptions (holidays and part days). Editing a calendar marks the programme for
  rescheduling.
- **Codes & fields**: activity code types and values, and user fields (text, number, integer,
  date, yes/no).

## Schedule options

Kept in the XER file's words, so they mean what they mean there:

- When scheduling progressed activities use: **Retained Logic**, **Progress Override** or
  **Actual Dates**.
- Calculate start-to-start lag from: **Early Start** or **Actual Start**.
- Define critical activities as: total float less than or equal to a value.
- Calendar for scheduling relationship lag.

Also on **Plan › Schedule › Schedule options**.
