# Workspaces and projects

A **workspace** is the folder that holds your company's programmes. ProphOS can remember several
and show them in the Navigator at once.

## Where a workspace can live

![Add a workspace: where to keep it](images/workspaces-setup-wizard.png)

| Storage | Where the files are | Notes |
|:--|:--|:--|
| **This computer** | A folder on your PC | Nothing leaves the PC |
| **Network drive** | A shared or mapped drive | Ordinary Windows file access, with your own rights |
| **Microsoft 365** | A SharePoint library, a Teams channel's files or OneDrive | Needs a work or school account. ProphOS keeps a working copy on your PC and saves back to Microsoft 365 |

Set one up with **Integrate › Files › Workspaces…** (also on **Administer**), or **Set up a
workspace…** on the start screen.

## The tree

![The Navigator: workspace, region, project and programmes](images/workspaces-navigator.png)

Workspace › Region › Client (optional) › Project › Programme.

In the **Navigator**, right-click a level for its commands: **New region…**, **New client…**,
**New project…**, **Add programme…**, **Properties…**, **Rename** (F2) and **Remove from
list…**. Arrow keys move through the tree; Enter opens a programme.

- A **project** holds the calendars, activity codes and resources its programmes share, its
  dashboards, POAPs, comments and baseline roles.
- A **programme** is one schedule. Its baselines, versions and branches are kept with it.
- Baseline programmes show with their own icon and a muted *baseline* tag.

## On disk

```
<Workspace>\<Workspace>.prpc
<Workspace>\<Region>\[<Client>\]<Project>\<Project>.prpj
                                          Programmes\*.prps
                                          Baselines\
                                          Exports\
```

ProphOS's files are its own; open them from inside ProphOS. Exports (XER, PDF, Excel) go to the
project's `Exports` folder.

## Removing things

- **Remove from list** on a workspace forgets it; its files stay where they are. For a
  Microsoft 365 workspace you can also tick to delete the copies cached on this PC.
- **Remove from list** on a programme takes it off the project's list and moves its file to the
  project's `Removed` folder. Nothing is deleted.

## Ownership

A workspace belongs to the account that set it up. A workspace made by a free account is
private to its owner. Paid plans can invite others and give them roles: see
[Plans and licences](Plans-and-Licences) and [Administer](Administer-Tab).
