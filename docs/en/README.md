**English** | [Русский](../ru/README.md)

# MeshGarage user guide

This guide covers MeshGarage, an application for quickly viewing and thoroughly checking large collections of 3D models. On one board, you can open hundreds of models, compare them, arrange them in groups, and save a project with the files sorted into folders. The guide describes the Windows version.

![A board with model cards, two groups, and a text note.](img/getting-started/board-overview.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran (Poly Haven, CC0); [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0)</sub>

## How to read this guide

- If you have not used MeshGarage before, read [What MeshGarage is](getting-started/overview.md), and then work through the lesson [Your first board](getting-started/first-board.md). The lesson takes about 15 minutes.
- If you have a specific task, find its page in the table of contents. Each page can be read on its own. Most pages end with links to related pages.
- If you want to know what an option does, search for its English name.
- If MeshGarage does not work as expected, open [Troubleshooting](reference/troubleshooting.md).
- If you come across an unfamiliar term, look it up in the [Glossary](reference/glossary.md).

## How names and keys are written

The names of buttons, panels, and options are written in English, as in the screenshots, and set in bold, for example **Wireframe Overlay**. The MeshGarage interface is available in six languages. If your interface is in another language, find the element in the screenshots, or switch the interface to English. See [Install and start MeshGarage](getting-started/install.md).

A path such as **Menu** > **Preferences** > **General** shows which items to select and in what order.

Keys are written the way MeshGarage shows them, for example `Ctrl+Z`. The guide always gives the default keyboard shortcuts. You can assign other keys to most actions. See [Keyboard and mouse](reference/shortcuts.md).

## Getting started

- [What MeshGarage is](getting-started/overview.md): the board, the cards, and the purpose of the application
- [Install and start MeshGarage](getting-started/install.md): requirements, installer, portable version, language
- [Your first board](getting-started/first-board.md): a 15-minute lesson
- [Interface](getting-started/interface.md): title bar, board, menus, and panels
- [What's new](getting-started/whats-new.md): features of version 1.0

## Board

- [Open models and other files](board/open-files.md): files, folders, archives, projects
- [Move around the board](board/navigate.md): pan, zoom, selection, card size, undo
- [Card menu and board menu](board/menus.md): panels, hints, pinning, menu size
- [Outliner](board/outliner.md): the contents of the board as a list
- [Group cards](board/groups.md): groups and nested groups
- [Sort and arrange cards](board/sort.md): sizes, rows, order
- [Rename models](board/rename.md): one model or the whole selection
- [Text, marks, and images](board/notes.md): text, arrows, and images next to the models
- [Background, grid, and guides](board/board-settings.md): the look of the board

## Viewing a model

- [Orbit, projection, and Turntable](viewing/camera.md): a look at the model from every side, perspective and orthographic projection, continuous rotation
- [Clay, PBR, and the Normals view](viewing/shading.md): shading modes and the wireframe overlay
- [Slice a model](viewing/slice.md): a look inside the model
- [Measure a model](viewing/measure.md): overall size and distances
- [Units and model size](viewing/units.md): real size on the board
- [Hide objects and explode a model](viewing/parts.md): objects and sub-objects

## Lighting

- [Studio lights](light/studio-lights.md): key, fill, and rim lights
- [HDRI lighting](light/hdri.md): light from an environment map
- [AO Shadow and RT Shadow](light/shadows.md): darkened recesses and cast shadows

## Materials and textures

- [Clay materials](materials/clay.md): presets for plastic, metal, fabric, and resin
- [PBR materials and glass](materials/pbr.md): values for each material
- [Textures and slots](materials/textures.md): the table of materials and maps
- [Find textures for a model](materials/texture-search.md): where MeshGarage looks for the files and how to name them
- [Texture nodes and UV nodes](materials/nodes.md): maps and UV layouts next to the model card
- [UV channels and UDIM](materials/uv.md): layers and tiles

## Inspecting a file

- [File Info panel](inspect/file-info.md): what the file contains
- [Check a mesh](inspect/mesh-analysis.md): finding mesh errors and warnings and showing them on the model
- [Mesh errors and warnings](inspect/mesh-errors.md): what each row of the check means

## Animation and skeleton

- [Play animation](animation/playback.md): clips and frames
- [Skeleton, weights, and blend shapes](animation/rig.md): bones, bone influence, shapes
- [Add animation files](animation/animation-files.md): clips from other files

## Scenes

- [Scene cards](scenes/scenes.md): several models in one card
- [Scene Editor](scenes/scene-editor.md): arranging the objects of a scene
- [Attach a model to a scene](scenes/attach.md): surface to surface
- [Cameras and lights of a file](animation/file-cameras-lights.md): the view from the cameras of an FBX file, their motion, and the lights

## 3D printing

- [3D print checks](print/print-checks.md): thin walls and shallow relief
- [Pieces and physics of print-in-place models](print/pieces-physics.md): gaps and moving pieces

## Output

- [Render an image](output/render-image.md): the board as an image
- [Render a video](output/render-video.md): a video of the models rotating
- [Save and open projects](output/projects.md): board files
- [Save a sorted project](output/sorted-project.md): groups become folders

## Reference

- [Preferences](reference/preferences.md): the Preferences window
- [Keyboard and mouse](reference/shortcuts.md): default keyboard shortcuts and mouse actions
- [Supported formats](reference/formats.md): which data is read from each format
- [AI agents](reference/ai-agents.md): how an agent works with the board and files
- [License](reference/license.md): terms of use and the license file for organizations
- [Troubleshooting](reference/troubleshooting.md): symptoms and fixes
- [Glossary](reference/glossary.md): the terms used in the guide
