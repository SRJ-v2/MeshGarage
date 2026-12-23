<div align="center">

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.png">
<img src="assets/logo-on-light.png" alt="MeshGarage" width="390">
</picture>
</p>

**An infinite 2D board for 3D models**

Quickly view, check, and analyze large collections, from game assets, scenes, and skeletal animation to models for 3D printing.

**English** | [Русский](README.ru.md)

[Download](#download) | [Features](#features) | [Documentation](#documentation) | [License](#license)

</div>

![A board with model cards, two groups, and a text note.](docs/en/img/getting-started/board-overview.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran (Poly Haven, CC0); [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0)</sub>

## Download

| MeshGarage 1.0 for Windows | Size | |
|---|---|---|
| **Installer** | 23 MB | [MeshGarage-1.0.0-Setup.exe](https://github.com/SRJ-v2/MeshGarage/releases/latest/download/MeshGarage-1.0.0-Setup.exe) |
| **Portable version**, runs without installation | 34 MB | [MeshGarage-1.0.0-portable.zip](https://github.com/SRJ-v2/MeshGarage/releases/latest/download/MeshGarage-1.0.0-portable.zip) |

Windows 10 or 11, 64-bit, and a graphics card with DirectX 12 or Vulkan. No account, license key, or network connection is needed.

[System requirements and installation](docs/en/getting-started/install.md) | [What's new in version 1.0](docs/en/getting-started/whats-new.md) | [All releases](https://github.com/SRJ-v2/MeshGarage/releases)

> [!NOTE]
> The installer is not digitally signed yet, so Windows might warn you about an unrecognized app. To continue, click **More info**, and then click **Run anyway**.

## Features

The board handles over a billion triangles in real time. The first time you open a model, MeshGarage caches a prepared copy of it, so the model opens faster the next time.

<table>
<tr>
<td width="50%" valign="top">
<a href="docs/en/materials/texture-search.md"><img src="docs/en/img/board/open-files_folder.webp" alt="Textures find their models"></a>
<h3>Textures find their models</h3>
Drag a folder or a ZIP archive with models and textures onto the board. MeshGarage places each texture in the right slot of its material. It looks at the file names and the images themselves.
<br><a href="docs/en/materials/texture-search.md">Read more</a>
</td>
<td width="50%" valign="top">
<a href="docs/en/output/sorted-project.md"><img src="docs/en/img/output/sorted-project_folders.webp" alt="Groups on the board become folders on disk"></a><br><sub>Model: <a href="https://open.smk.dk/artwork/image/KAS38">Sphinx (plaster cast KAS38)</a> from SMK, Statens Museum for Kunst (Public Domain)</sub>
<h3>Groups on the board become folders on disk</h3>
Select models and press <kbd>Ctrl+G</kbd> to group them. The <b>Save Sorted Project</b> command saves each group in a folder with the same name. The original files are not changed.
<br><a href="docs/en/output/sorted-project.md">Read more</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/en/inspect/mesh-analysis.md"><img src="docs/en/img/inspect/mesh-analysis_marks.webp" alt="Mesh analysis right on the model"></a>
<h3>Mesh analysis right on the model</h3>
The <b>Check Mesh</b> command finds flipped face normals, unconnected vertices, and other errors. Hover over an error to highlight it on the model.
<br><a href="docs/en/inspect/mesh-analysis.md">Read more</a>
</td>
<td width="50%" valign="top">
<a href="docs/en/print/pieces-physics.md"><img src="docs/en/img/print/pieces-physics_pull.webp" alt="Checks before 3D printing"></a>
<h3>Checks before 3D printing</h3>
Pull a part of a flexi toy with the mouse to see what moves and what is fused. Thin walls and tight gaps light up on the model.
<br><a href="docs/en/print/pieces-physics.md">Read more</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/en/materials/clay.md"><img src="docs/en/img/materials/clay_presets.webp" alt="The same light for all models"></a>
<h3>The same light for all models</h3>
All models share the same lighting: the studio lights or an HDRI map. With the Clay presets, a sculpt looks like plastic, metal, or resin.
<br><a href="docs/en/materials/clay.md">Read more</a>
</td>
<td width="50%" valign="top">
<a href="docs/en/scenes/scenes.md"><img src="docs/en/img/scenes/scenes_card.webp" alt="One scene from several files"></a>
<h3>One scene from several files</h3>
You can combine models from different files into one scene: place one model on another, surface to surface.
<br><a href="docs/en/scenes/scenes.md">Read more</a>
</td>
</tr>
</table>

MeshGarage also plays [animation and shows the skeleton](docs/en/animation/rig.md), [slices](docs/en/viewing/slice.md) and [measures](docs/en/viewing/measure.md) models. It renders the board as an [image](docs/en/output/render-image.md) or a [video](docs/en/output/render-video.md), and works with [AI agents](docs/en/reference/ai-agents.md) through the command line and MCP.

## Model formats

FBX, OBJ, glTF, GLB, STL, PLY, 3MF, STEP, IGES, USD

[What MeshGarage reads from each format](docs/en/reference/formats.md)

## Documentation

The [user guide](docs/en/README.md) is illustrated with screenshots and videos. If you are new to MeshGarage, start with the lesson [Your first board](docs/en/getting-started/first-board.md), which takes about 15 minutes.

| Section | Pages |
|---|---|
| **Getting started** | [What MeshGarage is](docs/en/getting-started/overview.md) · [Install and start MeshGarage](docs/en/getting-started/install.md) · [Your first board](docs/en/getting-started/first-board.md) · [Interface](docs/en/getting-started/interface.md) · [What's new](docs/en/getting-started/whats-new.md) |
| **Board** | [Open models and other files](docs/en/board/open-files.md) · [Move around the board](docs/en/board/navigate.md) · [Card menu and board menu](docs/en/board/menus.md) · [Outliner](docs/en/board/outliner.md) · [Group cards](docs/en/board/groups.md) · [Sort and arrange cards](docs/en/board/sort.md) · [Rename models](docs/en/board/rename.md) · [Text, marks, and images](docs/en/board/notes.md) · [Background, grid, and guides](docs/en/board/board-settings.md) |
| **Viewing a model** | [Orbit, projection, and Turntable](docs/en/viewing/camera.md) · [Clay, PBR, and the Normals view](docs/en/viewing/shading.md) · [Slice a model](docs/en/viewing/slice.md) · [Measure a model](docs/en/viewing/measure.md) · [Units and model size](docs/en/viewing/units.md) · [Hide objects and explode a model](docs/en/viewing/parts.md) |
| **Lighting** | [Studio lights](docs/en/light/studio-lights.md) · [HDRI lighting](docs/en/light/hdri.md) · [AO Shadow and RT Shadow](docs/en/light/shadows.md) |
| **Materials and textures** | [Clay materials](docs/en/materials/clay.md) · [PBR materials and glass](docs/en/materials/pbr.md) · [Textures and slots](docs/en/materials/textures.md) · [Find textures for a model](docs/en/materials/texture-search.md) · [Texture nodes and UV nodes](docs/en/materials/nodes.md) · [UV channels and UDIM](docs/en/materials/uv.md) |
| **Inspecting a file** | [File Info panel](docs/en/inspect/file-info.md) · [Check a mesh](docs/en/inspect/mesh-analysis.md) · [Mesh errors and warnings](docs/en/inspect/mesh-errors.md) |
| **Animation and skeleton** | [Play animation](docs/en/animation/playback.md) · [Skeleton, weights, and blend shapes](docs/en/animation/rig.md) · [Add animation files](docs/en/animation/animation-files.md) |
| **Scenes** | [Scene cards](docs/en/scenes/scenes.md) · [Scene Editor](docs/en/scenes/scene-editor.md) · [Attach a model to a scene](docs/en/scenes/attach.md) · [Cameras and lights of a file](docs/en/animation/file-cameras-lights.md) |
| **3D printing** | [3D print checks](docs/en/print/print-checks.md) · [Pieces and physics of print-in-place models](docs/en/print/pieces-physics.md) |
| **Output** | [Render an image](docs/en/output/render-image.md) · [Render a video](docs/en/output/render-video.md) · [Save and open projects](docs/en/output/projects.md) · [Save a sorted project](docs/en/output/sorted-project.md) |
| **Reference** | [Preferences](docs/en/reference/preferences.md) · [Keyboard and mouse](docs/en/reference/shortcuts.md) · [Supported formats](docs/en/reference/formats.md) · [AI agents](docs/en/reference/ai-agents.md) · [License](docs/en/reference/license.md) · [Troubleshooting](docs/en/reference/troubleshooting.md) · [Glossary](docs/en/reference/glossary.md) |

## License

MeshGarage is free for everyone: for personal and commercial work, for one person and for a company of any size. See the [License Agreement](LICENSE.md).

MeshGarage is not an open-source application. This repository holds the documentation, and the ready-to-run files are on the [Releases](https://github.com/SRJ-v2/MeshGarage/releases) page.

Developer: Sergei Popovichev (SRJ_2.0). Questions and error reports: contact@srj-2.com
