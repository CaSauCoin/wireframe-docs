---
description: "Open, save, import and export designs, and the CAD, mesh and drawing formats WireFrameShape reads and writes."
---

# Import and export

Everything here starts from the **File** menu at the top left.

<img class="dark-ui" src="assets/wfs/files/menu.png" alt="The File menu with Open, Save, Close Design, Import and Export numbered 1 to 5" width="330" height="430">
<img class="light-ui" src="assets/wfs/files/menu.light.png" alt="The File menu with Open, Save, Close Design, Import and Export numbered 1 to 5" width="330" height="430">

| | Menu entry | Keys | What it does |
|:-:|---|---|---|
| <span class="callout-num">1</span> | **Open…** | ++ctrl+o++ | Opens a design, or a STEP, IGES or mesh file as a new one |
| <span class="callout-num">2</span> | **Save** | ++ctrl+s++ | Saves the design |
| <span class="callout-num">3</span> | **Close Design** | ++ctrl+w++ | Closes the design shown |
| <span class="callout-num">4</span> | **Import** |  | Inserts a STEP file, a mesh, a point cloud or another design into this one |
| <span class="callout-num">5</span> | **Export** |  | STEP, STL, 3MF, OBJ, URDF, a DXF of the view or JSON; **Send to Slicer** |

On macOS the keys use ++cmd++ instead of ++ctrl++. The menu also has **New Design**, **Open Recent**, **Save As…**, **Save As JSON…** and **Quit**.

## Supported formats

This table shows what each format brings in and what it writes. A shorter list is on [File formats](formats.md).

| Format | Read | Write |
|---|---|---|
| `.sc` design (older `.wireframeshape` files still open) | yes | yes |
| `.json` (plain JSON design) | yes | yes |
| STEP (AP203, AP214, AP242) | solids, assemblies, units, names, colours | AP242 with names, colours and the component tree |
| IGES 5.3 | manifold solids, or trimmed surfaces sewn into solids | manifold solids with names and colours |
| FreeCAD `.FCStd` | sketches and features (Pad, Pocket, Revolution, Groove, Fillet, Chamfer, primitives, Mirrored, patterns), else solids and sketches | |
| Rhino `.3dm` | solids | Rhino 8: flat-faced bodies exact, others as meshes (desktop only) |
| 3MF, STL, OBJ | mesh bodies | yes |
| glTF 2.0 (`.glb`, `.gltf`) | mesh bodies as components, materials as appearances | `.glb` with colours, metallic and roughness |
| OpenUSD (`.usd`, `.usda`, `.usdc`, `.usdz`) | mesh bodies as components, or exact B-reps | bodies with exact B-rep and mesh, looks, component tree |
| 3MF with face tags | as 3MF | each triangle tagged with its B-rep face |
| URDF | | the assembly as a robot |
| DXF, SVG | into a sketch | sketches and flat patterns as DXF |
| Airfoil coordinates (`.dat`) | into a sketch | |
| PNG, JPEG | canvases and decals | |

## Open and import

Opening a STEP, IGES, FreeCAD or Rhino file creates a design with the file's bodies as a base feature. Inserting one adds them to the current design. A FreeCAD file's sketches and features are rebuilt as WireFrameShape features so you can edit their dimensions. If one cannot be rebuilt, its bodies come in as a base feature with its sketches beside them, and a warning says why.

Mesh bodies render, measure, move and export, but solid features need B-rep bodies.

Every imported file comes in as a new component named after the file, so its bodies never mix with yours. Undo removes a whole import in one step.

- A STEP assembly keeps its structure. Parts and sub-assemblies become nested components, and a part used several times is one component with an occurrence for each place.
- An imported assembly is rigid. To joint its parts one by one, right-click the component and choose **Placement › Unlock Contents**.
- glTF and OpenUSD files come in the same way. They are scaled to millimetres and turned to stand Z up. Textures, skins and animations are not imported, and compressed glTF meshes are refused (save the file uncompressed first).
- A 3MF project from a slicer comes in with one mesh body per object, named after the object.

??? note "More detail: imports"
    Reopening an unchanged STEP or IGES file reuses its earlier import from a local cache. **Preferences › Design › Reuse imports I've opened before** is on by default, and **Clear** removes cached imports.

    **Convert Mesh** rebuilds a closed mesh as a solid. **Surface › Mesh › Reduce Mesh** makes a separate, simpler copy from a percentage or a triangle count.

<!-- shot: files/import-assembly — an imported STEP assembly in the browser as nested components -->

## Save

Saves are safe against a crash: you keep either the old file or the new one, and the replaced version is kept as `<file>.bak`. A design opened through a symbolic link is saved into the file the link points to.

| Command | Result |
|---|---|
| **Save** | Writes a container; a file named `.json` keeps JSON |
| **Save As…** | Offers a container or plain JSON (use the `.json` extension) |
| **Save As JSON…** | Plain JSON, also on the web version |
| **Export Design as JSON** | A self-contained copy; the current file does not change |

Unsaved changes in every open tab are autosaved to a recovery folder, and the next start offers to recover each design. Older design files are upgraded when they open. A file from a newer version opens with a notice, and a feature this version can't read stays on the timeline with an error. Saving keeps what this version can't read.

## Export

Choose **File › Export** and the format, or use the right-click menu of a body.

| Export | What it writes |
|---|---|
| **Export STL…**, **Export 3MF…**, **Save As Mesh** | The selected bodies, with the format changeable in the dialog |
| 3MF with face tags | An ordinary 3MF where every triangle names its B-rep face, for meshing and analysis tools |
| **Export GLB…** | One binary glTF file in metres, Y up, with colours and materials |
| **Export OpenUSD…** | A stage for Omniverse, Isaac Sim, Blender and other USD viewers; the extension picks text, binary or `.usdz` |
| **Export Rhino…** | A Rhino 8 file; round-faced bodies are written as meshes without name or colour |
| **Export URDF…** | A link per component with its mesh, mass and inertia, plus the joints; meshes are STL files beside the `.urdf` |

If a body cannot be meshed, STL, OBJ and 3MF still write the other bodies, and a message names each one left out. GLB refuses transparent bodies and bodies with textures or optics, naming the body. FreeCAD files cannot be exported. A 3MF has one object per body, so a slicer arranges the bodies of a multi-body part apart on the bed.

### Export file names

**Preferences › Design › Export file name** is a template for the name offered in the save dialog.

| Placeholder | Replaced with |
|---|---|
| `{design}` | The design's name |
| `{body}` | The exported body's name (the first one if there are several) |
| `{source}` | The name of the file the body was imported from, else the design's name |
| `{project}`, `{part_number}`, `{revision}`, `{author}`, `{organization}`, `{description}`, `{license}` | That [design property](#design-properties) |

With `{part_number}_rev{revision}`, part number RV-102 and revision C give `RV-102_revC.step`. A property that is not set is left out.

### Default folders

**Preferences › Design › Folders** sets where the save dialogs open: a **Designs folder** for designs never saved, and an **Exports folder** for exports, meshes and drawings. Both are empty by default, so dialogs open in the folder you used last.

## Send to a slicer

**File › Send to Slicer** saves the selected bodies as a 3MF in millimetres and opens it in your slicer. It is also on the Insert tab's Files panel and in a body's right-click menu.

1. Select the bodies.
2. Choose **File › Send to Slicer**.
3. Pick a slicer. The one you used last is pre-selected, so the usual case is one click or ++enter++.

**Custom…** adds another program to the list. Sending again replaces the file the slicer has open, so use the slicer's Reload from disk. To keep the file with your other parts, tick **Keep in a folder** and **Choose…** a folder. It is saved there with the next free version (`Mount plate-v1.3mf`); tick **Replace file** to keep one file.

The list also has **EasyPrint (Printables, in the browser)**. It uploads the 3MF (100 MB at most) to Printables' servers and opens it in your browser. The link expires after 30 minutes. WireFrameShape asks once before the first upload, and nothing is uploaded unless you pick this row.

### Print face

A body can have a **print face**: the flat face it should lie on in the slicer.

1. Select the face.
2. Press ++ctrl+b++ (or **Print Face** in the face's right-click menu). Press again to clear it.

Each send then turns a copy of the body so the print face points down; your design does not move. Curved faces and mesh bodies can't be print faces.

## Large files

STEP, IGES and other CAD files open up to **512 MB**, and design files up to **256 MB**. Point cloud files read up to 1 GB. A larger file is refused before it is read, and the message says how to raise the limit.

To raise it, set **Preferences › General › Largest file to open** (up to 16 GB). Expect several times the file's size in RAM, and a slow view for an assembly with hundreds of thousands of faces. A design with a large STEP import also needs the design limit raised to open it again.

## Design properties

**File › Design Properties…** records who made a design and what it is: project, part number, revision, author, organization, description, material, finish and licence. It is also under **Document Settings** in the Browser. **OK** applies the changes as one undo step.

Exports carry them where the format has a place:

| Format | Written |
|---|---|
| STEP | `author` and `organization`, and `description` |
| IGES | `author` and `organization` |
| 3MF | `project` as `Title`, `author` as `Designer`, `description`, `license` as `LicenseTerms` |

The part number and revision stay in the design. Inserting or linking another design doesn't copy its properties; Save As keeps them.

## Designs in shared or synced folders

A design on a network share or in a synced folder (Dropbox, OneDrive, Syncthing, Google Drive) can be open on two computers at once. The desktop app watches for two writers.

| Situation | What you see |
|---|---|
| Open elsewhere | A small `.~<file>.lock` file sits beside the design. Opening it says so: **Open Read-Only**, **Open Anyway** or **Cancel** |
| Changed on disk | If another program wrote the file since you opened it, **Save** asks: **Save a Copy** (default), **Overwrite** or **Cancel** |


## Designs in Git

A design saved as `.json` is plain text, so Git shows what changed with no setup. Choose `.json` with **Save As** for a design without imported files.

A `.sc` design or `.scdwg` drawing is a ZIP container, which Git shows as binary. To see changes as text:

1. Add these lines to the repository's `.gitattributes` and commit them:

   ```text
   *.sc diff=wireframeshape
   *.scdwg diff=wireframeshape
   ```

2. On each computer, run once:

   ```text
   git config --global diff.wireframeshape.textconv "wireframeshape --textconv"
   ```

Web pages that show a repository's changes do not run this, so a `.sc` design still shows as binary there.

## Airfoil coordinate files

Wing sections published as `.dat` files (Selig or Lednicer layout) can be drawn into a sketch as one spline scaled to a chord you set, in millimetres. The trailing edge stays sharp. One sketch per section and a loft between them make a wing. Options set the pivot, an angle for tip washout, and a flip across the chord line.
