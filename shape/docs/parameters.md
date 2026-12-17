---
description: "Name values in your design, write formulas with units, and check how a design behaves when a parameter changes."
---

# Parameters and expressions

Parameters name a value so one change updates the whole design.

Every dimension and feature input is a **model parameter** (`d1`, `d2`, …). **User parameters** are ones you add yourself, with a unit, an expression and an optional comment. The timeline rebuilds from the first feature that uses a changed parameter.

## The Parameters dialog

Use the dialog to add, edit and review parameters. Open it from **Change Parameters**, or click **Parameters** in the PARAMETERS section of the MANAGE tab.

<img class="dark-ui" src="assets/wfs/parameters/dialog.png" alt="The Parameters dialog, numbered 1 to 5" width="800" height="500">
<img class="light-ui" src="assets/wfs/parameters/dialog.light.png" alt="The Parameters dialog, numbered 1 to 5" width="800" height="500">

| | In the dialog | What it does |
|:-:|---|---|
| <span class="callout-num">1</span> | **Apply each change as you leave its field** | A change takes effect when you leave its field, not only on Enter |
| <span class="callout-num">2</span> | **User parameters** | Your own named values; **Add parameter** makes one |
| <span class="callout-num">3</span> | **Model parameters** | The sketches' and features' own values, grouped by the one they belong to (here Sketch1) |
| <span class="callout-num">4</span> | **Expression** | A number, or a formula such as `d2 / 2` |
| <span class="callout-num">5</span> | **Value** | What the expression works out to, in its unit |

To add a parameter:

1. Click **Add parameter**.
2. Type a name, an expression and, if you like, a comment.
3. Press **Enter**. An invalid entry stays open for you to fix.

The **Filter** box matches a name, expression, comment or group, and the starts of a name's words: `toodia` finds `tooth_outward_flange_diameter`.

<!-- shot: parameters/filter — the Filter box narrowing the list with autocomplete open -->

## Writing expressions

An expression can use other parameters, units and functions.

| You write | Meaning |
|---|---|
| `2 * width + 5 mm` | Arithmetic with units |
| `+ - * / ^ %` and parentheses | Operators |
| `sin cos tan asin acos atan atan2 sinh cosh tanh asinh acosh atanh` | Trigonometry |
| `sqrt abs sign min max floor ceil round trunc mod exp ln log log10 pow hypot` | Other functions (`log` is base 10) |
| `1 in + 3 mm` | Units convert |
| `1/2 in`, `2 1/8"` | Fractions and mixed numbers (0.5 in, 2.125 in) |
| `2,5 mm` | A decimal comma works (inside a function's parentheses the comma separates arguments: `max(2.5, 3)`) |

A length where an angle is expected is an error. Renaming a parameter updates everything that uses it. A parameter in use cannot be deleted; the error lists its users.

The design's units (Document Settings) set how a bare number is read: in an inch design `0.25` means 0.25 in. Explicit units win: `2 mm` is still two millimetres.

## Using parameters while you work

In a sketch dimension's value box:

1. Double-click another dimension to apply the current value and edit that one.
2. Single-click another driving dimension to insert its name. If the box holds only a number, the name replaces it; otherwise it goes at the cursor.
3. Add arithmetic such as `/ 2` for a dependent dimension.
4. Press **Enter** to apply or **Escape** to cancel.


### Name a value as you type it

Type `width = 40` (or `#width = 40`) in any value input. This works for a dimension, a shape's size box, an extrude distance, a fillet radius, a hole diameter and more. WireFrameShape adds the user parameter `width` with the expression `40`, and the input uses `width` from then on. The command and its parameter are one undo step.

If the value already has its own parameter (`d7`), `height = 12` renames it and sets it to 12. A name already taken, or a self-reference, is refused with the reason.

### Suggestions and stepping

Press ++ctrl+space++ in an expression field to open suggestions (also in an empty field). **Up/Down** picks one, **Enter/Tab** accepts it without submitting, **Escape** dismisses.

With **Preferences › Design › Step values with the arrow keys and the wheel** on (off by default), **Up/Down** and the wheel step a plain number by 1 in its unit. Hold **Shift** for 10 or **Alt/Option** for 0.1.

## Import, export and configurations

Parameters export to and import from CSV or JSON. In a CSV, a value a spreadsheet would run as a formula (starting with `=`, `+`, `-` or `@`) is written with a `'` before it, and the import removes it. Excel can drop the `'`, so export again from WireFrameShape instead of passing that file on.

**Configurations** (MANAGE tab) keep a table of rows, each with its own parameter values, suppressed features, materials and appearances. Choose **Follow material** to clear an appearance override.

## Check a design across a range

**Parameter Sweep** rebuilds a copy of the design at each value of one parameter and reports what no longer holds. Your design is not changed.

For each value it reports failed or warned features, lost or turned joints, and sketches that flip or fail.

**Compare Parameter Variants** changes several parameters together. Each named variant (up to 12, each with up to 16 parameters) starts from the same open design. It reports the baseline's volume, mass and body counts, then each variant's regressions.
