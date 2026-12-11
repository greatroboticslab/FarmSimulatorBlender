[Back to the main page](../README.md)

# Scratch

Loose test files that used to sit at the top level of the repository. Nothing in the repository refers to them. They are kept so that nothing is lost, but they are not maintained.

| File | What it is |
|---|---|
| `test.bvh`, `sample.bvh`, `falling_down.bvh` | Test motion files (.bvh). |
| `fallingdown2.fbx` | A test .fbx of a falling-down motion. |
| `rtest.blend`, `rtest.blend1` | A test scene (Blender 4.1) and its backup. |
| `reverse_engineering_test.npz` | A test motion file. An identical copy sits next to its .blend file in [`Humanoid Animations/`](../Humanoid%20Animations/). |
| `download_vggt.sh` | An older copy of [`scripts/download_vggt.sh`](../scripts/download_vggt.sh). It downloads into the current folder and also fetches the VGGT images. |
| `New Text Document.txt` | An empty text file. |

## Adding to it

Put quick tests here rather than at the top level. When a file turns out to be useful, move it with `git mv` to the folder where it belongs (`models/`, `Data/` or `scripts/`). Check that no one needs a file before deleting it.
