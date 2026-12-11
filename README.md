<p align="center"><img src="docs/media/readme/banner.jpg" alt="Strawberries, corn, apples, lettuce and a watermelon from the crop models" width="100%"></p>

<h1 align="center">Farm Simulator Blender Assets</h1>

<p align="center">The 3D models and animations behind the lab's <a href="https://github.com/greatroboticslab/FarmSimulator">farm simulator</a>:<br>crops, robots, machines, and the scripts that get them into Unity.</p>

<p align="center">
  <img src="https://img.shields.io/badge/crop%20models-43-2e7d32" alt="43 crop models">
  <img src="https://img.shields.io/badge/crops-10-558b2f" alt="10 crops">
  <img src="https://img.shields.io/badge/Blender-4.4%20%7C%202.79-e87d0d?logo=blender&logoColor=white" alt="Blender 4.4 and 2.79">
  <img src="https://img.shields.io/badge/made%20for-Unity-222c37?logo=unity&logoColor=white" alt="Made for Unity">
</p>

<p align="center"><a href="#crop-models">Crop models</a> &nbsp;|&nbsp; <a href="#what-is-in-this-repository">Folders</a> &nbsp;|&nbsp; <a href="#quick-start">Quick start</a> &nbsp;|&nbsp; <a href="#guides">Guides</a></p>

## Crop models

43 models of ten crops, added in November 2026. The plant and its fruit are separate models, so the simulator can hang any number of fruit on a plant and a robot can pick them one at a time. Every crop has two or three varieties and comes at real size. One Blender file per crop, in [`models/Crops/`](models/Crops/).

<table>
  <tr>
    <td align="center" width="20%"><a href="models/Crops/Strawberry/"><img src="docs/media/readme/strawberry.jpg" alt="Strawberry" width="100%"><br><b>Strawberry</b></a><br><sub>3 plants, 3 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Cucumber/"><img src="docs/media/readme/cucumber.jpg" alt="Cucumber" width="100%"><br><b>Cucumber</b></a><br><sub>2 plants, 3 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Watermelon/"><img src="docs/media/readme/watermelon.jpg" alt="Watermelon" width="100%"><br><b>Watermelon</b></a><br><sub>2 plants, 3 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Lettuce/"><img src="docs/media/readme/lettuce.jpg" alt="Lettuce" width="100%"><br><b>Lettuce</b></a><br><sub>3 plants</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Spinach/"><img src="docs/media/readme/spinach.jpg" alt="Spinach" width="100%"><br><b>Spinach</b></a><br><sub>3 plants</sub></td>
  </tr>
  <tr>
    <td align="center" width="20%"><a href="models/Crops/BellPepper/"><img src="docs/media/readme/bellpepper.jpg" alt="Bell pepper" width="100%"><br><b>Bell pepper</b></a><br><sub>2 plants, 3 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Apple/"><img src="docs/media/readme/apple.jpg" alt="Apple" width="100%"><br><b>Apple</b></a><br><sub>3 plants, 3 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Corn/"><img src="docs/media/readme/corn.jpg" alt="Corn" width="100%"><br><b>Corn</b></a><br><sub>2 plants, 2 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Soybean/"><img src="docs/media/readme/soybean.jpg" alt="Soybean" width="100%"><br><b>Soybean</b></a><br><sub>2 plants, 2 fruit</sub></td>
    <td align="center" width="20%"><a href="models/Crops/Dandelion/"><img src="docs/media/readme/dandelion.jpg" alt="Dandelion (weed)" width="100%"><br><b>Dandelion (weed)</b></a><br><sub>2 plants</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/media/readme/fruit.jpg" alt="The fruit models: strawberries, cucumbers, watermelons, bell peppers, apples, ears of corn and soybean pods" width="100%"></p>

Each crop folder has its own README with pictures, sizes and triangle counts. [`models/Crops/README.md`](models/Crops/README.md) explains how the files are laid out and how to take a model into Unity.

## What is in this repository

| Folder | What it holds |
|---|---|
| [`models/Crops/`](models/Crops/) | The crop models above: strawberry, cucumber, watermelon, lettuce, spinach, bell pepper, apple, corn, soybean and dandelion. Blender 4.4 files with packed textures. |
| [`Plants/`](Plants/) | Earlier plant models as .obj, with a few .blend files: bell pepper, corn, dandelion, soybean, the dirt row, plastic mulch and the pepper stake. |
| [`models/vggt_scans/`](models/vggt_scans/) | Scanned (VGGT) models after the post-processing guide below: apple, bell pepper, cabbage, strawberry plant. |
| [`models/BlenderWIP/`](models/BlenderWIP/) | The cabbage, work in progress. |
| [`Rover/`](Rover/), [`models/Tractor/`](models/Tractor/), [`models/Tools/`](models/Tools/) | The rovers and their parts, the tractor and plow, and hand tools. |
| [`models/Map/`](models/Map/), [`models/Misc/`](models/Misc/) | Map pieces (building, dirt patch, ground plane) and small helpers (markers, waypoint cone, person template). |
| [`Humanoid Animations/`](Humanoid%20Animations/), [`Tractor Animations/`](Tractor%20Animations/) | Humanoid animation .blend files with their .fbx exports. |
| [`Data/`](Data/) | Motion data and conversion tests (.fbx, .bvh). `Data/unity_fbx_files` and `Data/momask_bvh_files` are not tracked. |
| [`scripts/`](scripts/) | The .bvh and .npz conversion scripts and the copy-to-Unity script. |
| [`docs/`](docs/) | The step-by-step guides. |
| [`docs/media/`](docs/media/) | Pictures used by the READMEs and guides, and a screen recording in `docs/media/recordings/`. |

## Quick start

1. Get the files. The repository is large (about 2 GB), so a shallow clone is quicker:
   ```
   git clone --depth 1 https://github.com/greatroboticslab/FarmSimulatorBlender.git
   ```
2. Open a crop in Blender 4.4 or newer, for example `models/Crops/Lettuce/lettuce.blend`. Everything is at real size (1 unit is 1 metre, Z up) and the textures are inside the file.
3. To take a model into the farm simulator: select one object, move it to the world origin (Alt+G), and export it as FBX or OBJ with *Selected Objects* ticked. The details are in [`models/Crops/README.md`](models/Crops/README.md).

The older files (animations, rovers, tractor, the earlier plants) were made with Blender 2.79. Newer Blender versions open them; Blender 2.79 does not open the files in `models/Crops/`.

## Robots, machines and animations

The humanoid, the tractor and the rovers of the simulator are here too, with the humanoid's animations as .blend files and .fbx exports.

<p align="center"><img src="docs/media/screenshot.png" alt="Tractor animation example" width="80%"></p>

## Guides

| Guide | What it covers |
|---|---|
| [Preparing a scanned (VGGT) model](docs/vggt_post_processing.md) | Fifteen steps with pictures: import the remeshed point cloud, place it at the origin, lay out its UVs, cut away the background, export it for Unity. |
| [File conversion](docs/file_conversion.md) | Importing, exporting and previewing .npz motion files (IsaacLab), and turning MoMask .bvh files into .fbx animations for Unity. |
| [Crop models](models/Crops/README.md) | How the crop files are laid out and how to use a model in Unity. |
