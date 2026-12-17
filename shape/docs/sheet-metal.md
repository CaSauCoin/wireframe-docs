---
description: "Make sheet metal parts: base and edge flanges, bends, hems and tabs, then export the flat pattern with its bend table as DXF or CSV."
---

# Sheet metal

Sheet metal parts have a constant thickness and are built under a **sheet metal rule**: thickness, bend radius and K-factor. Flat lengths match what a press brake will make.

## What you can make

The **SHEET METAL** tab is always available. **Convert to Sheet Metal** is in MODEL → MODIFY.

| Tool | What it does |
|---|---|
| **Flange** | Base flange (sketch profile), contour flange (open sketch of lines and arcs) or edge flange (part edge) |
| **Tab** | Adds a flat piece to a sheet from a closed sketch on one of its flat faces |
| **Hem** | Returns a sheet edge back toward the sheet; no new sketch needed |
| **Fold** | Bends the sheet along a sketch line |
| **Unfold / Refold** | Work on the flat part |
| **Convert** | Turns the faces of a solid or surface body into sheet metal |
| **Recognize Sheet Metal** | Reads a body that is sheet metal already as one sheet |
| **Create Flat Pattern** | Flat part with bend lines and bend table; exports DXF or CSV |


## Step 1: base flange

Start a tray: a plate with a flange up each long side.

1. Sketch an 80 × 50 mm rectangle on the Top plane and finish the sketch.
2. On the **SHEET METAL** tab, click **Flange**.
3. Click the profile, then **OK**.

You get a plate at the rule's thickness.

<video class="dark-ui" src="assets/wfs/sheet-metal/base.mp4" autoplay loop muted playsinline controls width="100%" aria-label="A base flange from a sketched rectangle: Flange, click the profile, OK" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sheet-metal/base.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="A base flange from a sketched rectangle: Flange, click the profile, OK" preload="metadata"></video>

## Step 2: edge flanges

Bend the long sides up.

1. Click **Flange** again.
2. Click the plate's two long top edges.
3. Type the height (20) and press ++enter++.

Each flange bends up at the rule's radius.

<video class="dark-ui" src="assets/wfs/sheet-metal/flange.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Edge flanges 20 mm high from the plate&#x27;s two long top edges" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sheet-metal/flange.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Edge flanges 20 mm high from the plate&#x27;s two long top edges" preload="metadata"></video>

<!-- shot: sheet-metal/flange-dialog — the Flange dialog with Height, Height From, Bend Position and Corner Relief Shape -->

## Step 3: flat pattern

Lay the part flat for cutting.

Click **Flat Pattern**. It shows the part flat, with a dashed line for each bend, its flat size and a table of bends to export as DXF or CSV.

<video class="dark-ui" src="assets/wfs/sheet-metal/flat.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Create Flat Pattern: the tray laid flat with its two bend lines, flat size and bend table" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sheet-metal/flat.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Create Flat Pattern: the tray laid flat with its two bend lines, flat size and bend table" preload="metadata"></video>

## Sheet metal rules {#rules-and-tools}

Pick the material and thickness.

At the top of **Sheet Metal Rules**, the **Standard library** has stock thicknesses for mild steel, stainless 304, aluminium 5052-H32 and 6061-T6, copper and brass, each also in metric thicknesses 0.5 to 6 mm.

1. Pick a **Material**.
2. Choose **Sizes** (gauges or metric).
3. Pick a **Thickness**; the manager shows a rule of that name.
4. Click **OK** to add it to the design.

The gauge is only a label; the rule keeps the thickness. The bend radius stays the rule's own. For 5052-H32 and 6061-T6 the manager warns when it is under the published minimum. The K-factor is an estimate from the **Bend method** (air bending, bottoming or coining); a value your shop measured is better.

<!-- shot: sheet-metal/rules-manager — Sheet Metal Rules with the Standard library, Material, Sizes, Thickness and Bend method -->

**Import pack…** reads a JSON or CSV file of rules; **Export pack…** writes them.

## Personal rules

Keep rules for every design, not just one.

A rule is saved in its design, and a new design starts with only the default steel rule. Open **Personal rules** at the top of Sheet Metal Rules to keep rules in your profile (up to 64).

- **Save new** keeps the shown rule under a name.
- Picking a personal rule fills the manager; **OK** adds it to the design.
- **Rename** and **Delete** change the personal rule only, never designs.

A design keeps its own copy of each rule, so it builds the same on a computer without your personal rules.

## Mirror and copies

A copy of a sheet metal body is sheet metal too. **Mirror** makes the opposite hand, with its own flat pattern, DXF and bend table. A copy from **Move** or a body pattern takes further sheet metal features of its own. Mirroring or patterning flange features themselves is not supported yet.

## Flange height and position

**Height From** in the Flange dialog sets where the height starts.

| Height From | Starts at |
|---|---|
| **Outer Sharp** (default) | The outer virtual sharp, where the base's and flange's outer faces meet |
| **Inner Sharp** | The inner virtual sharp |
| **Tangent** | For bends past 90°: the line square to the flange touching the outside of the bend |


**Bend Position** sets how far inside the picked edge the base is cut back.

| Bend Position | Result |
|---|---|
| **Inside** (default) | Outer virtual sharp on the edge |
| **Outside** | Bend starts at the edge; the base stays whole |
| **Middle** | Cuts back half of Inside |
| **Material Outside** | Inner virtual sharp on the edge |
| **Tangent** | For bends past 90°: the bend is tangent to the edge's face |

## Relief at bends

Where an edge flange's edge ends at an inside corner of the base, the rule's **bend relief** (Relief Width and Relief Depth in Sheet Metal Rules) is cut into the base beside the bend's end. A relief that can't be cut is left out with a warning.

## Corner relief

The rule's **Corner Relief Shape** decides. A feature can choose its own shape and size in the Flange dialog; **Rule** and an empty size take the rule's.

| Shape | What is cut |
|---|---|
| **Notch** (default) | Nothing more: bends end square, leaving a step |
| **Tear** | No relief, no step: each bend ends in a straight cut |
| **Round** | A round relief the size of **Corner Relief** across, centred on the corner |
| **Rectangular** | A square relief of that size |

A relief that doesn't fit, or overlaps another, is left out with a warning. A base or contour flange takes corners from the rule only.

??? note "More detail: closing the corners"
    Edge flanges of one feature close toward each other at their corner, the rule's **gap** apart. A corner that can't be closed (a gap under 0.01 mm, flanges bending opposite ways) stays open with a warning.

## Angle and height per edge

Give each flange of one feature its own angle and height.

In the Flange dialog, picking more than one edge shows a row per edge with an angle and a height box; an empty box takes the feature's value. This is how to close a corner between flanges at different angles, because flanges of separate features don't close toward each other.

**Split Edge** divides an edge into segments, each with its own angle, height and side.


## Further bends and Path Flange

Make flaps that bend more than once.

**Further Bends**, under Bend Position in the Flange dialog, lets an edge flange bend again. **Add bend** adds a row with an angle and a height; the bin removes it. A further bend turns the way the one before did; **turns › Other way** makes an offset (a jog).

**Path Flange** makes the same chain from a sketch. Sketch an open chain of lines on a plane square to the edge, starting at the edge, then pick the edge and the lines. Each line becomes a flange and each corner a bend. Changing the sketch changes the flap. Arcs are not supported yet.

## Tab

Add a flat piece of material, such as a mounting ear or a lug.

1. Sketch a closed profile on a flat face of the sheet, touching or overlapping the face's outline.
2. Open **Tab** (SHEET METAL → CREATE).
3. Pick the profile.

The profile joins that panel through the sheet's thickness, with no second body and no seam. The tab unfolds with its panel, so the flat pattern and DXF carry it. A tab that only touches the outline at a corner, reaches into a bend zone or overlaps another panel is refused, with a message saying why.

## Returns and side flanges

A return runs along the far edge of a flange, from end to end. Returns of one feature that meet at a corner are mitred, like a picture frame. Make the returns round a corner in one feature; returns of separate features don't close toward each other.

A flange can also stand on a straight side edge of an existing flange. Select that edge and the adjoining edge of its supporting panel in one feature. A tear across an existing bend is not supported yet and leaves the notch with a warning.

## Convert from picked faces

Turn solid or surface faces into a sheet.

Pick a face and the sharp edges that become bends (**Bend Edges** in the dialog). The faces reached from the picked face across those edges become the sheet. Bends use the rule's radius and K-factor, not the modeled radius.

| Item | Behaviour |
|---|---|
| Edge between two faces that is no bend | Cut open, half the rule's **gap** each side |
| Bend drawn as a chamfer | Pick its two edges |
| Bend modeled as a cylinder | Pick it anywhere; a bend while its inside radius is under about five thicknesses, otherwise a roll |
| No bend edges | The sheet is the picked faces alone |

Not converted yet: a hole that reaches into a bend's band (cut it after converting), and bends that close a ring.

## Recognize Sheet Metal

Read a body that is already sheet metal, such as a shelled part or a part from another system.

The side of the face you pick (**Surface Face**) is the sheet's surface; every face of that side has its other side one thickness behind it. A body with more than one wall thickness is refused. The sheet takes the rule's thickness and bend radius; **New Rule** first makes a rule of the body's own.

Flat-floored recesses, such as an engraved label, are kept as pockets: the DXF draws their outline on a pocket layer, for a laser to mark rather than cut.

## Flat pattern export

Export the flat part for a shop.

| Export | Contents |
|---|---|
| DXF | A laser-cutting drawing, in millimetres, one layer per kind of line |
| Bend table | CSV (or JSON): rule, thickness, bend angles, radii, allowances and flat centre-line coordinates |
| **One file per body** | With several sheet bodies, one file each |

Each bend has its bend angle and its included angle. Lengths are in millimetres, angles in degrees. A bend that cut-outs split gets a row for each piece.

<!-- shot: sheet-metal/export-dialog — the save picker for the flat pattern DXF and bend table with the export options -->

## DXF layers

| Layer | Holds |
|---|---|
| `OUTLINE` | Outer contour of each piece |
| `CUT` | Holes, slots and loose pieces inside it |
| `TEXT` | Letters cut through the sheet |
| `ETCH` | Letters to be marked, not cut |
| `BEND_UP`, `BEND_DOWN` | Bend centre lines (dashed), by direction |
| `BEND_NOTES` | A note beside each bend, only if you ask |
| `POCKET_…` | Pockets, one layer per depth |
| `PERFORATION` | Holes of a perforation field |

Each kind of line has its own layer and colour. Holes are circles and arcs are arcs; other curves are splines. For a machine that reads only lines and arcs, choose arcs: free-form curves become tangent arcs and lines within 0.001 mm.

## DXF options and profiles

Fit the DXF to your cutter.

| Option | Effect |
|---|---|
| Bend notes | Adds a note like `B1 UP 90° R1` beside each bend line |
| No bend lines | Leaves bend lines out, for a program that cuts every line |
| Single layer | Writes everything on layer `0` |
| **DXF profile** | A small file your shop writes once: layer name, colour and linetype for each role, or the role turned off |

A role a profile does not mention keeps the layer above.

Press brakes are often set by the **included angle**, 180° less the bend angle (a 58° bend is set as 122°). The rule's **Angle Display** (Bend or Included) picks which one the bend notes give. The flange angle stays the bend angle.

## Cuts and the flat pattern

Cuts that cross a sheet edge become notches in the flat outline.

| Cut | In the sheet |
|---|---|
| Box, or Cylinder along the sheet's normal | Through the sheet: a cut-out. Part way: a pocket |
| Hole, square to a panel | Through: a round cut-out. Counterbore or blind: a round pocket |
| Slanted cut, or across a folded bend | Refused |

Pockets survive Unfold / Refold, but a pocket crossing a bend zone cannot yet be refolded. Fillets, chamfers and extrudes joined onto a sheet are not in the flat pattern yet; the flat pattern and exports are refused, naming them.

## Sketches on a sheet

A sketch can be drawn on a flat face of any panel, on either side, and it finds the face again after a parameter change or Unfold / Refold. If the face is gone, **Redefine Sketch Plane** attaches it to another face.
