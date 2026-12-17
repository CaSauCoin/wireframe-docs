---
description: "Turn sketch profiles into solids: extrude, shell, fillet, hole and pattern, with the timeline that rebuilds when you change one."
---

# Solid features

Solid features turn sketches into bodies and shape them. They live in **History** (in the Browser) and rebuild from the first one that changed. Each can be edited (double-click), suppressed, renamed, reordered (if nothing it depends on moves after it), rolled back to and deleted. Deleting asks first when other features depend on it.

The sections below take the sketch from [Start a sketch](sketching.md#start-a-sketch) to an open box with holes. In each dialog, ++enter++ is the same as **OK**.

## Extrude

Extrude pushes a sketch profile into a solid.

1. Click **Extrude**, then the sketch's profile. A preview appears with an arrow.
2. Drag the arrow, or type the distance (12) and press ++enter++.

<video class="dark-ui" src="assets/wfs/features/extrude.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Extruding the sketch&#x27;s profile: clicking it, dragging the arrow, then typing 12 and pressing Enter" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/features/extrude.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Extruding the sketch&#x27;s profile: clicking it, dragging the arrow, then typing 12 and pressing Enter" preload="metadata"></video>

<!-- shot: features/extrude-dialog — the Extrude dialog with Profiles, Distance, Direction and Operation rows, a profile selected and the preview showing -->

| Option | What it does |
|---|---|
| Direction | One side, two sides (a distance each) or symmetric (the distance is the total thickness) |
| Extent | A distance, **Through All**, or **To Object** / **From Object** (a face, plane or point) |
| Taper | Slopes the side walls: positive grows the far end, negative shrinks it |
| Start offset | Starts the extrude away from the profile's plane |
| Operation | **New Body**, **Join**, **Cut** or **Intersect** |
| Thin Extrude | Builds a wall of constant thickness along sketch curves instead of filling profiles |
| **New Sketch** | Opens a sketch while the dialog waits; **Finish Sketch** returns with your settings kept |

## Choose the operation

Extrude, Revolve, Sweep, Loft, Coil, Box, Cylinder, Sphere and Torus pick their operation from what their material does, until you pick one yourself.

| Operation | Chosen when |
|---|---|
| **Join** | The new material makes one body with a body it touches |
| **New Body** | It would be a separate piece |
| **Cut** | It goes into a body, or lies inside one |

The choice comes from a test on a copy of the design, and **OK** waits for it. Only shown bodies take part. Turn this off with **Choose the operation automatically** (Preferences › Design). A Join that touches no target still joins and warns that the body is now in 2 separate pieces.

## Extent, taper and thin walls

- **Extrude to a picked target** (Preferences › Tools, on by default): picking a face away from the profile's plane switches **Distance** to **To Object**. Click the **Profiles** box to pick profiles again.
- **Extrude arrow stops at faces** (Preferences › Tools, on by default): the arrow snaps to flat faces parallel to the profile. Hold ++alt++ or ++ctrl++ for a free drag.
- A 10 x 10 mm square extruded 10 mm with a 5 deg taper has a far face of about 11.75 x 11.75 mm; with -5 deg, about 8.25 x 8.25 mm. A taper steeper than the profile's details is refused with the reason.
- Thin Extrude puts the wall on the curves' centre, inside, outside, or both sides with two thicknesses. Walls that cross become one piece. A wall thicker than the radius of a curve it follows on the inside is refused.

## Shell

Shell hollows a body, leaving walls of one thickness.

1. Click **Shell**, then the face to leave open (the top).
2. Keep the 2 mm wall and press ++enter++.

<video class="dark-ui" src="assets/wfs/features/shell.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Shelling the block with its top face removed and a 2 mm wall, then turning the view to look inside" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/features/shell.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Shelling the block with its top face removed and a 2 mm wall, then turning the view to look inside" preload="metadata"></video>

## Fillet and chamfer

Fillet rounds edges. Rounding after the shell keeps things simple, because Shell does not have to follow the rounds.

1. Click **Fillet**, then the four outer top edges.
2. Type the radius (1.5) and press ++enter++.

<video class="dark-ui" src="assets/wfs/features/fillet.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Rounding the four outer top edges of the box with a 1.5 mm fillet" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/features/fillet.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Rounding the four outer top edges of the box with a 1.5 mm fillet" preload="metadata"></video>

| Fillet option | What it does |
|---|---|
| **Type** › Curvature continuous (G2) | Blends straight edges between two planar faces so the curvature goes to zero at both contact rails |
| **Corners** › Ball or Smooth patch | Where three or more rounded edges meet: a piece of a sphere (default), or a patch with no reflection kink |

A G2 fillet needs each end to meet one planar face; otherwise it returns an error.

## Hole

Hole drills where you pick a planar face.

1. Click **Hole**, then the box's floor beside the tube.
2. Set **Diameter** to 4 and click **OK**.

<video class="dark-ui" src="assets/wfs/features/hole.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Placing a 4 mm hole on the floor of the box beside the tube" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/features/hole.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Placing a 4 mm hole on the floor of the box beside the tube" preload="metadata"></video>

<!-- shot: features/hole-dialog — the Hole dialog with the section drawing, Hole Tap Type, Size, Fit and the two Reference rows -->

| Hole Tap Type | What it makes |
|---|---|
| **Simple** | A hole of the diameter you type |
| **Clearance** | A hole a bolt passes through: pick **Size** (M1.6 to M64) and **Fit** (Close, Normal, Loose); the ISO 273 diameter fills **Clearance diameter**, which you can change |
| **Tapped** | A threaded hole, with a **Tap drill diameter** |

With Clearance, **Screw head** sizes a counterbore or countersink for a socket, button or countersunk head. You can change the sizes.

## Place a hole

- **Distance from edges.** With **Single** placement, click **Reference 1** and pick a straight edge, then **Reference 2** for a second. Type a **Distance** and the hole moves; it follows its edges when the part changes.
- **Sketch points.** A pick near a point of a shown sketch on the face, such as a circle's centre, places the hole exactly there.

| Setting (Preferences › Design, off by default) | What it does |
|---|---|
| **Snap to face and edge centres** | Offers the face's middle and each round edge's centre; ++alt++ or ++ctrl++ places exactly where you click |
| **Move holes by clicking or dragging** | Each hole gets a handle: drag to move it, click to take it out |

## Pattern

Pattern repeats a feature or body around an axis or along a direction.

1. Open the **Arrange** panel and choose **Circular Pattern**.
2. Set **Object Type** to Features and click **Hole1** under History.
3. For **Axis**, click the tube's rim.
4. Click the **Quantity** box, type 4 and click **OK**.

<video class="dark-ui" src="assets/wfs/features/pattern.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Patterning the hole four times around the tube with Circular Pattern" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/features/pattern.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Patterning the hole four times around the tube with Circular Pattern" preload="metadata"></video>

Four holes sit evenly round the tube. Wherever a command takes an axis (Revolve, Circular Pattern, Plane at Angle, Move's Rotate), you can pick a circular edge or a cylinder, cone or torus face. The axis stays tied to it when the model changes.

## Change a feature

Editing a feature rebuilds everything after it.

1. Double-click **Extrude1** under History in the browser. The model rolls back to it and its dialog opens.
2. Click the **Distance** box, type 20 and click **OK**.

<video class="dark-ui" src="assets/wfs/features/edit.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Double-clicking Extrude1 in the browser, changing its distance to 20: the shell, fillet, hole and pattern rebuild" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/features/edit.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Double-clicking Extrude1 in the browser, changing its distance to 20: the shell, fillet, hole and pattern rebuild" preload="metadata"></video>

The shell, fillet, hole and pattern rebuild on the taller block. A successful edit is one undo step.

The dialog's **Name** row names the feature; a name another feature has is refused. **Right-click › Rename** (++f2++) on a History row does the same. ++delete++ removes a selection as one undoable step.

## The feature list

Every feature type sits in one of four panels.

| Panel | Features |
|---|---|
| Create | extrude, revolve, sweep, loft, box, cylinder, sphere, torus, coil, gear, pipe, rib, web, emboss, hole, thread, patterns, mirror |
| Modify | press pull, fillet, chamfer, shell, draft, scale, combine, split body, offset face, replace face, move/copy, align, remove |
| Construct | offset plane, plane at angle, plane along path |
| Inspect | measure, section analysis, interference, compare bodies, curvature comb and map, zebra, draft, minimum radius, isocurves, centre of mass |

**Plane Along Path** takes one sketch curve or model edge and a **Position (0 to 1)**: 0 starts the path, 1 ends it. The **Thread** feature's **Hand** is **Right** (default), **Left** or **Both**.

## Combine with a clearance

Parts that fit into each other, such as a pin in a hole, need a small gap. With the operation Cut, Combine's **Offset** grows each tool by that much before it cuts. The tool bodies do not change.

| Option | What it does |
|---|---|
| **Offset** | Grows each tool; a negative value shrinks it, for a press fit |
| **Round Edges** | Rounds each edge between two moved faces, by **Round Radius** |

## Emboss and deboss

Emboss raises a sketch profile from a face, and Deboss cuts it in. Select the face (planar, a cylinder wall or a bore, or another curved face), then a sketch profile.

On a cylinder, profiles wrap round the wall by arc length, text included. They must lie wholly on the face; a Deboss that would break through the wall is refused.

**Offset X**, **Offset Y** and **Angle** place the profiles on the face without editing the sketch. Each takes an expression.

## Quick measurement and scale bar

Two aids in the view, both off by default.

| Aid | Turn it on | What it shows |
|---|---|---|
| **Quick measurement** | Preferences › Interface | Bottom right: the length, area, position, distance or angle of what you selected. A click copies it |
| **Scale bar** | View menu, right end of the navigation bar | Bottom left: a bar and the round length it stands for, such as `20 mm` |

## Section Analysis

Section Analysis cuts the view, not the design. It changes no geometry and is not saved with the design, but each change is an undo step.

A section has up to six planes. Each hides what lies beyond it, and cut faces are hatched, each plane at its own angle.

<!-- shot: features/section-analysis — the Section Analysis dialog on a box with one plane, the cut faces hatched and the Saved sections list -->

| To do this | Do this |
|---|---|
| Start a section | Click **Section Analysis**, then pick a plane or planar face |
| Move the cut | Drag the arrow or type a **Distance**: positive cuts more away, negative the other way |
| Hide the other side | **Flip** |
| Cut from a face | Right-click a planar face › **Section View** |
| Edit or remove one plane | Right-click a cut face › **Edit Section View** or **Turn Off Section View** |
| Hide or show a plane | Its eye in the **Analysis** folder |
| Keep a section | **Saved sections**: type a name and press **Save as…** |

## Compare two bodies

**Compare Bodies** lays two versions of one part over each other and finds the places where only one has material.

Without a pick it compares the two selected bodies, or the design's only two. Differences larger than the **tolerance** (0.01 mm) form regions: only in A, or only in B. Each region gives its volume, area, largest deviation and the faces it lies on.

With **color** on, faces that hold a region turn red where only A has material and green where only B has. That is one undo step. A volume that cannot be measured is reported as such, never estimated.
