---
description: "The CAD, mesh and drawing files WireFrameShape imports and exports, and its own .sc design files."
---

# File formats

Native designs are saved as `.sc` files.

| Format | Import | Export |
|---|:---:|:---:|
| STEP (`.step`, `.stp`) | Yes | Yes |
| IGES (`.igs`, `.iges`) | Yes | Yes |
| STL | Yes | Yes |
| 3MF | Yes | Yes |
| OBJ | Yes | Yes |
| FreeCAD (`.fcstd`) | Yes | |
| Rhino (`.3dm`) | Yes | |
| glTF (`.glb`, `.gltf`) | Yes | |
| Point clouds (`.ply`, `.xyz`, `.pts`) | Yes | |
| DXF | Into a sketch | Drawings and the current view |
| SVG | Into a sketch | Drawings |
| URDF (robots) | | Yes |

Native files from commercial CAD programs are not read directly; export STEP or IGES from them instead.
