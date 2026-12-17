---
description: "Draw sketches on a plane or face, constrain and dimension them, and turn closed loops into profiles for solid features."
---

# Sketching and constraints

A sketch is a flat drawing on a plane: an origin plane, a construction plane or a planar face.
Its closed loops become profiles that solid features use.

## Start a sketch

1. Click **New Sketch**, or pick a face first.
2. Move over the origin planes: the one under the pointer lights up and takes the grid. Click the Top (XY) plane.
3. The view turns to face the sketch.

<video class="dark-ui" src="assets/wfs/sketching/create.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Clicking New Sketch, hovering two origin planes so each lights up, then clicking the Top plane: the view turns to face the new sketch" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sketching/create.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Clicking New Sketch, hovering two origin planes so each lights up, then clicking the Top plane: the view turns to face the new sketch" preload="metadata"></video>

Right-clicking a plane, in the view or the browser, also offers **Create Sketch**.
**Finish Sketch** returns to the model. **Cancel Sketch** returns without keeping what changed.

<!-- shot: sketching/plane-pick — the origin planes lit up while New Sketch waits, one plane highlighted under the pointer -->

## Draw shapes

Draw a first outline: a 60 × 40 mm rectangle with a 12 mm hole.

1. Pick **Rectangle** and click the origin for the first corner.
2. Type 60, press ++tab++, type 40, then click or press ++enter++.
3. Pick **Circle**, click a centre inside the rectangle, type 12 for the diameter and click.

Each value you type becomes a dimension.

<video class="dark-ui" src="assets/wfs/sketching/draw.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Drawing a rectangle from the origin with 60 and 40 typed into its value boxes, then a circle inside it with a 12 mm diameter typed" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sketching/draw.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Drawing a rectangle from the origin with 60 and 40 typed into its value boxes, then a circle inside it with a 12 mm diameter typed" preload="metadata"></video>

## Dimension a sketch

Pin the sketch down so nothing moves by accident.

1. Pick **Dimension** (++d++).
2. Click the circle's centre, then the left side.
3. Click where the dimension goes and type 20.
4. Repeat from the bottom side.

With nothing left free, the sketch is fully constrained and its curves turn dark.

<video class="dark-ui" src="assets/wfs/sketching/dimension.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Dimensioning the circle&#x27;s centre 20 mm from the left side and 20 mm from the bottom side; the sketch becomes fully constrained" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sketching/dimension.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Dimensioning the circle&#x27;s centre 20 mm from the left side and 20 mm from the bottom side; the sketch becomes fully constrained" preload="metadata"></video>

## Finish a sketch

Close the sketch so features can use it.

Click **Finish Sketch**. The shaded region is a profile that Extrude can use ([Solid features](features.md)).

<img class="dark-ui" src="assets/wfs/sketching/parts.png" alt="The finished sketch, numbered 1 to 5" width="1280" height="800">
<img class="light-ui" src="assets/wfs/sketching/parts.light.png" alt="The finished sketch, numbered 1 to 5" width="1280" height="800">

| | In the picture | What it shows |
|:-:|---|---|
| <span class="callout-num">1</span> | **Sketch tools** | Line, Rectangle, Circle, Arc and the rest, in the **Sketch** tab |
| <span class="callout-num">2</span> | **A constraint** | This mark keeps the side vertical |
| <span class="callout-num">3</span> | **A dimension** | The rectangle's height, 40 mm; every dimension is also a parameter |
| <span class="callout-num">4</span> | **The sketch's state** | **Fully constrained** once nothing is left free; the status bar says it too |
| <span class="callout-num">5</span> | **Finish Sketch** | Back to the model, with the sketch ready as a profile |

## Offset

Copy curves at a distance, for walls and lips.

1. Pick **Offset** (++o++).
2. Click one side of the rectangle: the whole outline comes along (**Chain**).
3. Type 4 and press ++enter++ for a wall 4 mm inside.

The distance is a dimension like any other.

<video class="dark-ui" src="assets/wfs/sketching/offset.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Offsetting the rectangle&#x27;s outline 4 mm inward with one click on its bottom side" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sketching/offset.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Offsetting the rectangle&#x27;s outline 4 mm inward with one click on its bottom side" preload="metadata"></video>

## Trim and break

Cut curves back to where they cross.

| Tool | What it does |
|---|---|
| **Trim** (++t++) | Removes the piece you click |
| **Break** | Splits off the same piece and keeps it |
| **Extend** | Extends a curve beyond the selected end |

Each looks along the curve for the nearest crossing or constrained point. To trim several pieces at once, drag a path across them; they all go in one undo step. To extend two lines or arcs until they meet, hold ++shift++ and click the first, then the second.

To trim a notch, draw a circle across the top side. Click the piece of the side inside the circle, then the half of the circle outside the rectangle.

<video class="dark-ui" src="assets/wfs/sketching/trim.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Trimming a notch: removing the piece of the top side inside a circle, then the circle&#x27;s upper half" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/sketching/trim.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Trimming a notch: removing the piece of the top side inside a circle, then the circle&#x27;s upper half" preload="metadata"></video>

## Sketch settings

All of these are in **Preferences › Sketch**.

| Setting | Effect |
|---|---|
| **Turn to face a sketch when it opens** | Off keeps the view as it is; use **Look At** to face the sketch |
| **When a sketch ends** | Keep the view (default), **Return to the previous view**, or **Return unless rotated** |
| **Sketching on a part's face makes that part active** | A sketch on another component's face activates that component first. Off (default): it belongs to the active component |

In an assembly a new sketch belongs to the active component. Preferences › Interface › **Origin plane names** shows Top, Front and Right instead of XY, XZ and YZ.

<!-- shot: sketching/preferences — Preferences › Sketch page showing the settings above -->

**Plane Through Axis And Point** (Model › Construct): pick an axis, then a point off it. The plane follows its references and can hold a sketch.

## Drawing tools

| Tool | Variants | Key |
|---|---|---|
| Line | Line, midpoint line; chains of segments | ++l++ |
| Rectangle | Two-point, three-point, centre, rounded | ++r++ |
| Circle | Centre, two-point, three-point, tangent | ++c++ |
| Arc | Three-point, centre, tangent | |
| Polygon | Inscribed, circumscribed, by side | |
| Slot, Ellipse | | |
| Spline | Fit-point, control-point | |
| Conic, Point, Text | | |
| Construction line | Two-point, horizontal, vertical, angle, parallel, perpendicular, tangent, common tangent, bisector | |

Tools with variants share one button with a drop-down; the button and its shortcut start the variant you picked last ([Keyboard shortcuts](shortcuts.md)).

**Construction** (++x++) turns curves into reference geometry that forms no profiles. You can press it while drawing without losing picked points. The Sketch Palette's **Construction Geometries** option hides construction curves.

## Values and snaps

Once a shape's first point is down, value boxes follow the cursor. Type into the first, ++tab++ to the next, ++enter++ to place the shape. A value can be a number, an expression (`25`, `1 in`, `d1 * 2`) or `width = 20`, which also adds the parameter `width` ([Parameters](parameters.md)).

| Snap or guide | What happens |
|---|---|
| Points, midpoints | The pointer snaps to existing sketch points and line midpoints |
| **X** (crossing) | The new point stays on both curves where they cross |
| Alignment guide | A dotted line from a circle or arc centre or line midpoint when you move level or plumb with it |
| **H**, **V**, **H+V** | With **Line up with other sketch points while drawing** on, the pointer lines up with sketch points and adds Horizontal or Vertical constraints |

| Key | Effect |
|---|---|
| ++shift++ | Prefer a line midpoint |
| ++ctrl++ or ++alt++ (++cmd++ or ++option++) | Stop snapping for that gesture |


## Construction lines

Draw infinite reference lines.

The **Construction Line** drop-down in Sketch **CREATE** holds the tools in the table above.

1. For horizontal or vertical lines, click the point to pass through.
2. For an angle line, click its point, then type the angle and press ++enter++.
3. For parallel or perpendicular lines, pick a straight sketch line, then a point.

Right-click clears the current picks; ++esc++ ends the tool. A **Length** box stays empty (infinite) until you type a digit. With a length, the segment gets a length dimension, and **Construction | Normal** makes it a normal line that can close a profile.

## Text

Add letters to a sketch.

| Action | How |
|---|---|
| Change the text | Right-click a letter and choose **Edit Text**: text, **Font**, baseline X/Y, height, angle |
| Move it | Drag an outline; ++esc++ restores. For exact moves use **Move/Copy** |
| Make letters ordinary curves | Right-click and choose **Explode Text**; Undo brings it back |
| Follow a curve | Give the text a **Path**; that curve becomes construction |

Text uses the built-in font (Liberation Sans) unless you pick another installed font; restart WireFrameShape after installing fonts. Height and position accept expressions, so text follows parameters.

<!-- shot: sketching/edit-text — the Edit Text dialog with Font, height and angle fields -->

## Project model edges

Bring model geometry into a sketch so it follows later changes.

1. Select source curves, model edges, faces, vertices, bodies, axes or planes.
2. Press ++p++ (**Project**), or use **Intersect**.

Sketching on a face projects its edges automatically. Picking a face projects every loop of its boundary, holes included. Projected geometry is fixed, so constrain your own geometry to it.

??? note "More detail: lost or broken projections"
    If a projection's source edge is gone, the sketch fails and names the lost projection; features built on it fail too. Delete the projection or project it again. With **Projection display and picking** on in the Project tool's options (off by default, this session only), each projection's menu offers **Update References**, **Freeze Link**, **Resume Link**, **Remove Projection**, **Break Link** and **Repair Link…**.

## 3D sketch

Draw lines and splines off the plane.

| Item | What it does |
|---|---|
| **3D Sketch** (Model tab, Sketch panel menu) | Starts a 3D sketch in one step, on the XY plane of the active component |
| **3D Spline** | Passes through every point you click |
| **3D Control Point Spline** | Starts and ends on your first and last points; the others pull the curve |
| **Fillet** | Rounds the corner where two 3D lines meet, for tube and pipe paths; the radius is a dimension |

To leave the plane, snap to a vertex, edge or face, or drag a point's X, Y or Z arrow. Pipe, Sweep and Loft follow either spline.

## Constraints

| Constraint | Picks |
|---|---|
| Coincident | Two points, a point and a curve, or two lines |
| Horizontal/Vertical | A line, or two points |
| Parallel, Perpendicular, Equal, Tangent, Collinear | Two curves |
| Concentric | Two circles or arcs, or one with a point |
| Midpoint | A point and a line, or two lines |
| Symmetry | Two points and a symmetry line |
| Fix, Curvature (G2), Polygon | |

Select the curves (++shift++-click for the second) and choose the constraint, or start it first and pick.

Under-constrained geometry is blue and fully constrained geometry turns dark; the status shows the remaining degrees of freedom. Over-constraining is refused. If a change elsewhere makes constraints conflict, the failing ones are drawn red.

## Dimensions

Set exact sizes.

1. Press ++d++ and click what to measure.
2. Type the value (`25`, `1 in`, `2*width`, or `width = 40` to name a parameter).
3. Click to place the text, or press ++enter++.

| Dimension | Measures |
|---|---|
| Linear, aligned, horizontal, vertical | Between points or along a line; where you place the text picks which |
| Radius, diameter | A circle or arc |
| Arc length | Click the arc, then an end point |
| Angle | Two lines |

To change one, double-click it. A dimension the sketch cannot take becomes a driven one, in parentheses. The first length dimension scales the drawing; turn off **The first dimension scales the drawing** to size only what it measures.

??? note "More detail: dimension options"
    Preferences › Sketch: **Dimension values › In a window** opens a small window for values. **Dimension new shapes** dimensions each shape as you draw it; **Also place them from the origin (fully constrained)** adds distances from the origin.

## Profiles

Closed loops become profiles automatically, including regions split by crossing lines and islands inside outlines. Extrude, revolve, sweep and loft pick profiles. A feature remembers a picked profile by the curves around it, not by where you clicked, so it keeps the same region when a parameter moves the geometry.

## Units and measuring

Change units in **Document Settings › Units** in the browser. Annotations and Measure follow the design units without resizing geometry.

Measure shows the selected distance and separate X, Y and Z distances on the canvas. Turn off **Preferences › Graphics › Show X/Y/Z distances** to hide the extra lines.

## Mirror, pattern and offset

Mirror, Pattern and Offset share one tool window. Click an input to change it; click a selected object again to remove it.

| Item | Behaviour |
|---|---|
| Preview | Proposed geometry is **green** until you press **OK**; **Cancel** discards it |
| Mirror line | One preselected straight construction line is used automatically |
| Pattern | Copies follow the seed; double-click the pattern badge or choose **Edit Sketch Pattern** to change quantity, spacing, direction or angle |
| Offset | Distances are driving dimensions; **Symmetric** shares one, **Two Sides** has one each |

Deleting a seed, copy or pattern relation breaks the association.

<!-- shot: sketching/pattern-window — the circular pattern tool window with its inputs and a green preview -->
