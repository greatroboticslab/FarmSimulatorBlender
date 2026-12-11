[Back to the main page](../README.md)

# Models

3D models for the farm simulator, one folder per kind of model. Folders that existed before the December 2026 reorganization kept their names; the old paths are in [the repository map](../docs/REPO_MAP.md).

| Folder | What it holds |
|---|---|
| [`Crops/`](Crops/) | Crop models, plants and fruit as separate models, one .blend file per crop with packed textures (Blender 4.4 or newer). Each crop has its own README. |
| [`vggt_scans/`](vggt_scans/) | Scanned crops (VGGT) after [the post-processing guide](../docs/vggt_post_processing.md), as .obj with .mtl, one subfolder per crop: apple, bell pepper, cabbage, strawberry plant. |
| [`BlenderWIP/`](BlenderWIP/) | The cabbage, work in progress. |
| [`Tractor/`](Tractor/) | The tractor, its shift box and stick, and the plow, as .obj and .fbx, with a rigged tractor and an editable .blend file. |
| [`Tools/`](Tools/) | Hand tools: a garden fork. |
| [`Map/`](Map/) | Map pieces: a building, a house, dirt and grass patches, a grass path, a ground plane and a rock. |
| [`Misc/`](Misc/) | Small helpers: a place marker, waypoint cone and ring, a person template and a cone. |

Two older model folders are still at the top level: [`Plants/`](../Plants/) (earlier plant models) and [`Rover/`](../Rover/) (the rovers). Some of their .blend files load textures through paths that climb out of the folder, so they move here only after those textures are packed in Blender.

## Adding a model

- A new crop: make `Crops/<Name>/` with the .blend file, a `plants.jpg` (and `fruit.jpg` if it has fruit) and a README.md, the same way as the other crops, and add a row to [`Crops/README.md`](Crops/README.md).
- A new scan: follow [the post-processing guide](../docs/vggt_post_processing.md) and export into `vggt_scans/<crop>/`.
- Anything else: put it in the folder for its kind. If no folder fits, make a new one here with a lower-case name and no spaces, and add a row to the table above.
- Pack the textures into the .blend file (File > External Data > Pack Resources) or keep them next to the model in the same folder, so the folder can be moved without breaking texture paths.
