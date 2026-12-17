---
description: "A design is a tree of components. Join them with joints, drive and study their motion, link other designs and list the parts."
---

# Components and joints

A design is a tree of **components**. **New Component** adds one, and **Create Components from Bodies** turns bodies into components. Each has its own origin, bodies, sketches and timeline entries.

## Components and the active component

The **active component** (the radio button in the browser) receives new sketches and features. The others are drawn faded.

Sketches drawn on a part's face while the design was active collect in the design's Sketches folder. **Move Sketches to Their Parts** (on that folder's or a sketch's menu) moves them to the part whose face each is drawn on, as one undo step.

A sketch with no single part to go to stays put, and the status bar says why.

## Make components

A two-leaf hinge is the example: each leaf is a plate with a barrel along one edge.

1. Right-click the **Bodies** folder in the browser.
2. Choose **Create Components from Bodies**.

Each body becomes a component. The first is grounded and stays put while the others move.

<video class="dark-ui" src="assets/wfs/assemblies/components.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Right-clicking the Bodies folder and choosing Create Components from Bodies: Leaf A and Leaf B become components, Leaf A grounded" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/assemblies/components.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Right-clicking the Bodies folder and choosing Create Components from Bodies: Leaf A and Leaf B become components, Leaf A grounded" preload="metadata"></video>

## Join two parts

1. On the **ASSEMBLE** tab, click **Joint**.
2. Click the end of Leaf B's barrel, then the same end of Leaf A's. Leaf B moves so the two circles meet.
3. Choose **Revolute** for a hinge.
4. If the part lands the wrong way round, tick **Flip**.
5. Click **OK**.

<video class="dark-ui" src="assets/wfs/assemblies/joint.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Creating a revolute joint between the barrel ends of Leaf B and Leaf A, flipping Leaf B so it lies beside Leaf A, then OK" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/assemblies/joint.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Creating a revolute joint between the barrel ends of Leaf B and Leaf A, flipping Leaf B so it lies beside Leaf A, then OK" preload="metadata"></video>

<!-- shot: assemblies/joint-dialog — the Joint dialog with Component 1 and 2, the joint type list, Flip, Offset, Angle and Limits -->

A joint moves one component against another, so its two picks must be on different components. For bodies of one component (a STEP import), the dialog offers **Create Components from Bodies**.

## Move and drive a joint

Drag Leaf B: it turns about the hinge. Leaf A is grounded and stays.

<video class="dark-ui" src="assets/wfs/assemblies/drag.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Dragging Leaf B, which swings about the hinge, then trying to drag grounded Leaf A, which stays where it is" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/assemblies/drag.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Dragging Leaf B, which swings about the hinge, then trying to drag grounded Leaf A, which stays where it is" preload="metadata"></video>

**Drive Joints** turns a joint through its values.

1. Click **Drive Joints**.
2. Drag the slider, or type the angle. A ghost shows where the part started.
3. Click **OK** to keep the new angle.

<video class="dark-ui" src="assets/wfs/assemblies/drive.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Drive Joints: dragging the angle slider swings Leaf B about the hinge while a ghost shows where it started, then OK" preload="metadata"></video>
<video class="light-ui" src="assets/wfs/assemblies/drive.light.mp4" autoplay loop muted playsinline controls width="100%" aria-label="Drive Joints: dragging the angle slider swings Leaf B about the hinge while a ghost shows where it started, then OK" preload="metadata"></video>

A rigid joint has nothing to drive: the dialog offers **Edit Joint** to change its type. A chain joined to nothing grounded never moves: ground a part of it.

## Joint types

**Joint** (++j++) connects two components by joint origins that snap to faces, edges, circles and vertices.

| Type | Motion allowed |
|---|---|
| Rigid | None: holds the parts still |
| Revolute | Turns about an axis |
| Slider | Slides along an axis |
| Cylindrical | Turns and slides (a screw on its own) |
| Pin-slot, Planar, Ball | Preview their motion in the dialog |

Picking a straight edge puts the origin at its midpoint with the motion axis along the edge. A revolute joint turns about the edge and a slider moves along it. 

| Related command | What it does |
|---|---|
| **As-built Joint** | Keeps the current position |
| **Rigid Group** | Locks components together |
| **Drive Joints** | Moves a joint through its values |
| **Motion Link** | Couples two joints; links can be chained |

## Joint options

A joint's origins are mated by default: B's z axis is turned against A's, as two faces meet. **Flip** lines them up instead.

| Option | What it does |
|---|---|
| **Offset X / Y / Z** | Shifts along the first attachment's axes (**Edit Joint** › Position) |
| **Angle** | Turns B about the axis |
| **Limits** | Minimum and maximum of each value |
| **Find Limits** | Fills the limits from where the moving parts first touch another part, each way; nothing changes until **OK** |
| **Alignment 1 / 2** | Fixes the turn about the axis (below) |

Z offset, angle, values and limits can be typed as expressions over the design's parameters, such as `gap + 2`. The joint works them out again when the design changes. Typing a plain number drops the expression.

## Relations

A relation is a joint that ties only part of a placement. Several relations between two parts add up; one that cannot be met is reported, not forced.

| Relation | What it ties |
|---|---|
| `parallel` | z along z; free to move and turn about it |
| `perpendicular` | z square to z |
| `angle` | z at the joint's angle from mated |
| `point_on_plane` | A point on a face's plane, `offset` off it |
| `point_on_line` | A point on an axis |
| `line_on_plane` | An axis on a face's plane; a cylinder's radius as `offset` lays it tangent |

Coincident faces are a planar joint, concentric is cylindrical and two points that meet are ball.

## Place and ground parts

A component is placed by its **occurrences**. Paste makes another instance of the same component, and **Paste New** makes an independent copy.

| Command | What it does |
|---|---|
| Move triad, then **Capture Position** | Keeps the move and every joint's current values |
| **Revert Position** | Puts parts and joints back, clamped to their limits, in one undo step |
| **Ground** / **Unground** | Fixes or frees an occurrence (**Placement** in the browser's context menu) |

WireFrameShape asks before the next command if a move was not captured. The design's first part is grounded when made; later parts and copies start free. A grounded part refuses Move until ungrounded.

**Extract to File** (**Component** menu) moves a component into a design of its own, linked as **Insert Design** would.

## Drag and move parts

With the design active, drag a part: it follows the pointer and stays where you let go, as one undo step. ++esc++ puts it back.

A part held by joints moves only as far as its joints allow, and closed loops stay closed. A grounded part does not move.

To move along a joint's free axes, select a face or one part, then choose **Assemble › Move**. Straight arrows slide, circular arrows turn. Grounded parts and rigid joints have no handle.

While dragging, a readout shows the distance or angle from the starting pose. Rotation uses 10° steps near the ring; pull outside the dashed guide for 0.1° steps. Change both under **Preferences › Design › Assembly Move**. **Done** or ++esc++ closes the handles. Turn off **Use joint motion handles for assembly Move** to get the previous Move panel.

## Closed loops

Joints may close a loop, as in a four-bar linkage or a slider-crank. When one joint is driven, the others follow so every joint still meets, and the mechanism keeps its assembly mode.

If the motion goes past where the loop can still close, it stops at the last position that does, and the Drive Joints dialog says why.

## Gears, racks, screws and cams

These couplings are motion links on the **ASSEMBLE** panel. Drive the joint that drives the coupling, not the driven one. A new link leaves the driven joint where it is.

| Link | What it couples | Ratio |
|---|---|---|
| **Gear** | Two joints that turn | Joint 2 turns ra/rb as far as joint 1, the other way (**Internal gear**: same way) |
| **Rack and Pinion** | A turning joint and a sliding one | Travel = pitch radius x turn |
| **Screw** | A revolute joint and a slider | Advances the pitch per turn; right-handed, **Reverse** makes it left-handed |
| **Cam** | A cam on a revolute joint and a follower | Travel is worked out from the cam's profile |

Pick the round face of each gear, or type the radii or tooth counts. A radius or pitch may be an expression. **Reverse** turns the driven joint the other way.

A cam's follower is a slider or a revolute joint, riding a closed sketch profile or the cam's picked edges. Followers: **Knife edge** (a point), **Roller** (a typed radius, or taken from its round face) or **Flat face** (square to the slider's line). **Other side** puts the follower on the other flank.

## Motion studies

**Motion Study** keys joint values along a timeline. **Export Animation…** saves it as an animated GIF.

**Motion Trace** draws the path a point of a part takes while a joint is driven or a study plays, such as the coupler curve of a four-bar.

1. Click **Motion Trace** on the **ASSEMBLE** panel.
2. Pick a point on the part (a face centre, circle centre, edge midpoint or vertex).
3. Pick a joint and its from and to values, or a motion study, then click **OK**.

The trace is kept as a 3D sketch spline (**Motion Trace1**, ...) that can serve as a sweep or pipe path, and it updates when the mechanism changes.

| Motion Study control | What it does |
|---|---|
| **Plot** | Charts a joint value, or a **Picked point**, over the study's steps |
| **Quantity** | Value, velocity or acceleration |
| **Check collisions** | Lists pairs of parts that pass through each other, with the steps |


## Check clearance

**Interference** shows overlapping volumes in red and lists pairs closer than its **Clearance**. Mesh bodies (STL, 3MF, OBJ) are not checked, and the result lists them.

## Link other designs

**Insert Design** (**ASSEMBLE** panel and **File** menu) adds a component linked to another saved design, so each part can live in its own document. **Browse…** opens the file picker.

| Command | What it does |
|---|---|
| **Update Links** | Reads changed part files again; it runs by itself when an assembly opens or its tab comes back, in one undo step |
| **Break Link** | Keeps the bodies and forgets the file |
| **Edit in Place** | Double-click the part; edits it with the assembly faded around it |
| **Finish Edit** | **MODEL** tab, right end: saves the part and goes back |
| **Component › Relink Source (All Instances)…** | Points the component at another saved design after a file moves |
| **Component › Relink Source…** | Swaps one occurrence only, keeping its position, grounding and joints |

Linked parts in other folders load after you allow them: **Load** remembers the folders, **Not now** leaves the parts out of date. Manage them under Preferences › General › Files.

Changed geometry can invalidate a joint's face reference. Relinking reports those joints; repair the joint or undo the relink.

## Properties and mass

Right-click a component and choose **Component › Properties** (or **Inspect › Measure › Properties**) to see mass, volume, surface area, centre of mass and moment of inertia. Repeated instances count, and Root Properties measures the whole assembly.

## Part properties

A component carries its own **part properties**: part number, description, revision, **material**, **finish** and free text. Every occurrence shares them.

Material is what the part is ordered as, such as "5052-H32, 0.090 in". Finish is free text. Both appear in the bill of materials, a drawing's parts list and its title block. **Change Part Size** renumbers standard parts.

## Bill of materials

**Bill of Materials** (**INSPECT** panel) counts the placed components. The window lists the rows, edits a picked row's part number, description and revision, and exports to CSV or JSON.

| Level | Lists |
|---|---|
| Flat (default) | Parts at any depth |
| Top | Direct children; a subassembly is one row |
| All | Each subassembly's own rows too (items 1.1, 1.1.1) |

A component's **bill of materials type** decides how it counts in the assemblies it is placed in.

| Type | For | Counts as |
|---|---|---|
| Normal | Something you make | A row of its own |
| Phantom | A group, such as a fastener set | No row; what it holds counts as if placed directly |
| Reference | A fixture shown for context | Counted nowhere |
| Purchased | Something you buy | One row; nothing inside it is listed |
| Inseparable | One piece, such as a welded frame | One row; its purchased parts are listed too |

One occurrence can count as another type than its component. A **virtual component** has no geometry, such as grease or packaging: it is listed with its quantity and weighs nothing.

## Hole stacks

Parts held together by rivets, bolts or pins have holes that line up through two or more touching layers. **Find Hole Stacks** lists them.

| Result | Meaning |
|---|---|
| Stack | Axis, grip (the clamped thickness) and layers, outermost first |
| Lone | Holes in no stack |

Holes line up within 0.1 mm of each other's axis; layers are one stack when the gap is at most 0.05 mm.

## Find things in the browser

Click the magnifier in the Browser's header (or ++ctrl+f++ over the browser) to search components, bodies, sketches, joints and construction geometry by name. Text matches anywhere in a name, ignoring case. With `*` (any text) or `?` (one character), the whole name must match: `*:1` finds every first instance.

| Control | What it does |
|---|---|
The filter narrows the search to the kinds you tick. **Select all** selects what was found, and **Hide others** hides every body not found (with **Undo**).

## Secondary joint alignment

**Alignment 1** and **Alignment 2** fix the turn of a joint about its axis. Pick a planar face, a straight or circular edge, a cylindrical face's axis, a sketch line, or a construction axis or plane on the same occurrence as that side's primary origin.

<!-- shot: assemblies/alignment — the Joint dialog with Alignment 1 and 2 filled in and a hole rim showing the Circle center alignment marker -->

1. Choose the primary origins.
2. Click **Alignment 1** (moving component), hover to preview, click to confirm.
3. Do the same for **Alignment 2** (on the fixed component).

A circular rim aligns by its centre, so another hole can orient two plates even when the hole axes are parallel. **Clear** removes a reference.

| Setting | What it does |
|---|---|
| **Invert alignment** | Reverses the relative secondary orientation |
| **Preview alignment on hover** (Options) | Previews alignments while hovering |
| **Invert joint selection order** (Preferences › Design) | Off by default; picks the moving part first |
