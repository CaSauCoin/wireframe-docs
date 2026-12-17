---
description: "The 2D Timeline shows each feature in the row of the component it changes, so you can see ownership and dependencies in an assembly."
---

# 2D Timeline

The 2D Timeline is an optional view of the timeline that shows each feature in the row of the component it changes. Columns are timeline steps, in the order WireFrameShape computes them. Rows are the root of the design and its components.

## Turn it on

Switch between the 1D and 2D Timeline with the view button.

1. Find the button left of the `…` menu in the timeline's header.
2. Click it. In the 1D timeline it shows three rows of chips; in the 2D Timeline it shows one row.

The 2D Timeline shows only at the bottom of the window. With the history on the left or in the browser, the button is off. WireFrameShape remembers your choice.

<!-- shot: timeline-2d/overview — the 2D Timeline with three component rows, a selected feature and its corridor -->

## Panel options

Click the settings button (the sliders) in the header. A check mark shows what is on.

| Option | What it does |
|---|---|
| **Alignment Dots** | Small dots in empty cells |
| **Click a Row to Activate** | A click on a row's label activates its component (on by default) |
| **Unsuppress: Restore State** / **All Features** | What unsuppressing brings back (see below) |

Drag the panel's top edge to change its height: all the way down shows one row, up shows every row. To pan rows that do not fit, drag an empty area, drag with the middle mouse button, use the wheel, or use the scrollbar.

The panel's `…` menu has **Floating**, **Bottom** and **Pop out to window**. It does not join another panel's tabs.

## Rows, columns and tracks

The top row is the design root. Each component follows in browser order, starting with a round indicator (`○` inactive, `⊙` active). The active component's row has a light background. A feature that changes several components shows a chip in each row, joined by a dotted line.

With joints, two tracks sit side by side: **Modeling Features** (blue) and **Assembly & Joints** (purple).

| Splitter control | Result |
|---|---|
| Drag the grip | Change each track's width |
| Lower purple button (`>|`) | Modeling track only |
| Upper blue button (`|<`) | Assembly track only |
| `◫` | Show both tracks again |

Each joint shows a chip in the row of every component it connects. Selecting a joint highlights other joints that share a row.

## The header

The step row shows step numbers and the **rollback marker**, a round pin. Drag the pin, or click a step number, to roll back to just before that step. Clicking a chip only selects the feature. In the Assembly track, a click on a joint step moves the assembly marker only.

The group row shows each group's bracket and name, and the green **movable corridor** while a feature is selected.

## Dependencies and reordering

Select a feature to see what it depends on and what depends on it.

| Outline | Meaning |
|---|---|
| White | The selected feature |
| Amber | Prerequisites: it cannot move before the last of them |
| Blue | Dependents: it cannot move after the first of them |
| Green brackets | Steps it can move to |

WireFrameShape also tries each corridor step on a copy of the design. The brackets then move in to the last step where the move works.

To reorder, drag a chip sideways within its corridor. Dropping past the rollback marker makes the feature active or inactive to match. You cannot drag into another component's row.

## Groups

1. Select features: ++shift++ + click for a range, ++ctrl++ + click (++cmd++ on macOS) to add or remove one.
2. Right-click neighbouring features and choose **Group Selection**.
3. Click the group's bracket once to fold it into a **group card**. Do not double-click, or the second click opens it again.

Right-click a group card for **Open/Close Group**, **Rename Group**, **Delete Group but expand content** and **Delete Group and content**.

## Suppress and roll back

A suppressed feature stays in the timeline but is not computed. Its chip has a dashed outline and a crossed-out eye. Features that depend on it are suppressed too.

When you unsuppress, its suppressed prerequisites come back. Dependents depend on the option:

- **Restore State** (default): only dependents that its suppression suppressed come back. This is remembered only while the design is open.
- **All Features**: all dependents come back.

Steps right of the rollback marker are inactive and grey. Steps left of it are computed, except suppressed ones.
