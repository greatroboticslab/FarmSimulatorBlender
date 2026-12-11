[Back to the main page](../README.md)

# Repository map

In December 2026 the top level of this repository was tidied so that it holds a few clearly named folders instead of a mix of folders and loose files. Files were moved with `git mv` only. No file was deleted, and no model, picture, motion or script file changed its content. Each step is its own commit, so the history of a moved file is still there (`git log --follow <new path>`), and any step can be undone with `git revert`.

## Moved folders

Every file in these folders moved with the folder. Names inside the folders did not change, so an old path becomes a new path by replacing the start of it.

| Old path | New path | Files |
|---|---|---|
| `Crops/` | `models/Crops/` | 38 |
| `Tractor/` | `models/Tractor/` | 20 |
| `Tools/` | `models/Tools/` | 2 |
| `Map/` | `models/Map/` | 15 |
| `Misc/` | `models/Misc/` | 10 |
| `output/` | `models/vggt_scans/` | 24 |
| `BlenderWIP/` | `models/BlenderWIP/` | 1 |
| `Media/` | `docs/media/` | 27 |
| `Recordings/` | `docs/media/recordings/` | 2 |

For example, `Crops/Apple/apple.blend` is now `models/Crops/Apple/apple.blend`, `output/apple/1.obj` is now `models/vggt_scans/apple/1.obj`, and `Media/readme/banner.jpg` is now `docs/media/readme/banner.jpg`.

## Moved files

| Old path | New path |
|---|---|
| `bvh.png` | `docs/media/bvh.png` |
| `npz.png` | `docs/media/npz.png` |
| `screenshot.png` | `docs/media/screenshot.png` |
| `test.bvh` | `scratch/test.bvh` |
| `sample.bvh` | `scratch/sample.bvh` |
| `falling_down.bvh` | `scratch/falling_down.bvh` |
| `fallingdown2.fbx` | `scratch/fallingdown2.fbx` |
| `rtest.blend` | `scratch/rtest.blend` |
| `rtest.blend1` | `scratch/rtest.blend1` |
| `reverse_engineering_test.npz` | `scratch/reverse_engineering_test.npz` |
| `download_vggt.sh` | `scratch/download_vggt.sh` |
| `New Text Document.txt` | `scratch/New Text Document.txt` |

In all, 151 files moved: 139 in the folders above and 12 single files.

## No longer tracked

| Path | What happened |
|---|---|
| `__pycache__/motion_loader.cpython-311.pyc` | Python bytecode, made when `scripts/motion_loader.py` runs. It is no longer tracked. `.gitignore` now ignores `__pycache__/`, `*.pyc` and new Blender backup files (`.blend1` and so on). Backup files committed before this change are still tracked. |

## Not moved, and why

| Path | Why it stayed |
|---|---|
| `Plants/`, `Rover/`, `Humanoid Animations/`, `Tractor Animations/` | Some .blend files here load textures that are not packed, through paths relative to the .blend file that climb two folders up (`//..\..\...`). Examples: `Plants/corn_plant.blend`, `Rover/jaguar_body.blend`, `Humanoid Animations/humanoid_animation_harvest1.blend`, `Tractor Animations/humanoid_animation_tractor.blend`. A path inside a .blend file cannot be fixed without opening and saving it in Blender, and moving the folder one level deeper would change where Blender looks. To move these folders later: open each file in Blender, pack or relink its textures (File > External Data), save it, and then move the folder. |
| `Unity Humanoid.fbx` | It stores its texture paths relative to its own folder (`..\Textures\...`), so moving it would change where they point. |
| `Unity Armature.fbx` | `scripts/bvh_to_fbx.py` loads it as `../Unity Armature.fbx`. It stays next to `Unity Humanoid.fbx`, its pair. |
| `Data/` | The scripts read and write `../Data/...` relative to `scripts/`, for example `Data/momask_bvh_files/`, `Data/unity_fbx_files/` and `Data/vggt_raw/`. |
| `scripts/` | The scripts are run from inside `scripts/` and use paths relative to it, including `../../FarmSimulator/` for the Unity project next to this repository. |

## What was checked

- Text references: every README and guide, every script in `scripts/`, and the `mtllib` and texture lines of every .obj and .mtl file. The links and image paths in `README.md`, `docs/file_conversion.md` and `docs/vggt_post_processing.md` were updated in the same commits as the moves. No script refers to a moved path, so no script changed.
- Paths stored inside binary files: every tracked .blend and .fbx file was searched for file paths. In the folders that moved, the stored paths are either absolute paths on the machines that made the files (they do not change with a move) or paths inside the file's own folder, such as the packed `//textures/` of the crop files. The folders whose files climb out of their own folder stayed where they were (see above). One exception moved: `scratch/rtest.blend` stores a relative folder path (`//../../../../Desktop/`) that points outside the repository. It names a folder, not a file, and is stored with the scene settings, so it is most likely an output location rather than something the scene loads. The file links no libraries and stores no image file paths.
- The Unity project gets copies of the animations through `scripts/copy_to_unity.sh`. Its scripts and README do not refer to paths in this repository.
