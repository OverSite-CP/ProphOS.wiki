# WBS editing

Build and change the work breakdown structure in the grid of the [Plan tab](Plan-Tab), and move
activities between WBS nodes. Every command is one undo step, and works the same in a shared
programme, a branch and the integrate review. Editing needs a plan that allows it; in a quick look
or where you only view, the WBS commands are greyed or absent.

## Where the commands are

- **Plan › WBS** on the ribbon: **Add child**, **Add sibling**, **Rename…**, **Delete…**,
  **Indent**, **Outdent**, **Up**, **Down**, **Move to WBS…** and **Build WBS…** (the whole tree
  in one window). They act on the WBS row selected in the grid.
- **Right-click a WBS row**: the same commands, and **Add activity here**.

  ![The WBS row's right-click menu](images/wbs-row-menu.png)
- **Drag and drop** in the grid: drag activities onto a WBS row (or onto an activity in the node)
  to move them there; drag a WBS row into another node, or before or after a sibling. The drop
  says where (**Into 1.2**), or why not.
- **Cut then Paste** (Ctrl+X, Ctrl+V) on a WBS row moves the cut activities there, keeping their
  IDs, logic and progress. Nothing changes until you paste; Esc forgets the cut.
- The Activity panel's **WBS** field has a picker.

![Dragging an activity into a node: the drop says Into CH-EW](images/wbs-drag-into.png)

A new node shows in the grid at once, marked **(empty)** until it has activities.

## Codes

- A programme made in ProphOS has **one root node** coded as the Project ID, and each node's code
  is its parent's code, a dot and a segment (`PRJ.2.1`). A segment is 1 to 20 letters, digits, `-`
  or `_`; a whole code is at most 40 characters. An XER file holds only the segment (its WBS short name)
  and shows the path.
- **Renaming** changes what you type and nothing else: nodes beneath whose codes start with this
  one's take the new code as their prefix, so their segments stay.
- **Moving** a node (Indent, Outdent, drag, Move to WBS…) rewrites only the parent part of codes
  that follow the pattern; a segment already used by the new siblings takes the next free one.
- **Programmes read from XER files** often have codes that do not follow the pattern (`PC-DES` under
  `PC`), because the XER file stores each node's own short name. ProphOS keeps such a code as it is when the
  node is moved or its parent renamed, and says so in a note; renaming it edits the whole code.
  Saved back as an XER, every node keeps the short name it was read with.
- Nothing may sit beside the root, and the root cannot be moved. **Up** and **Down** reorder
  siblings.

## Deleting a node

**Delete…** asks how, with counts: **move its contents up** to the parent (the default), or
**delete the node, its sub-nodes and their activities** (with their relationships). The root can
only be deleted when it is empty.

![Delete WBS node: move its contents up, or delete it with its activities](images/wbs-delete.png)

## Moving activities

**Move to WBS…** (ribbon, or right-click selected activities) opens a searchable list of nodes.
The activities keep their IDs, logic, progress and baselines; the move is one undo step.

![Move to WBS: a searchable list of nodes](images/wbs-move-to.png)
