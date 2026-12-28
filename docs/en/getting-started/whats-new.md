**English** | [Русский](../../ru/getting-started/whats-new.md)

# What's new

## Version 1.0.1

This version fixes errors and adds a few features.

### Additions

- [Texture search](../materials/texture-search.md) in a folder shared by several models: each model gets only its own textures.
- Texture search in folders up to three levels above the model folder.
- UV layouts of all materials of a model [on the board](../materials/nodes.md) with the `U` key.
- Volume, surface area, and texel density in the [File Info](../inspect/file-info.md) panel.
- The **Open Models from File Explorer on One Board** option in the [preferences](../reference/preferences.md): models opened from File Explorer appear side by side on one board.

### Fixed display and rendering errors

- [AO Shadow](../light/shadows.md) of one model that darkened the models next to it.
- AO Shadow missing on some models when more than 255 cards were on the screen.
- White, opaque glass when a model was opened for the first time.
- Empty cards on boards with a large number of models and materials.
- Incorrect Smooth Normals and RT Shadow on models in some units.
- Lights that were too bright in some FBX files from Blender.
- Shadows of heavy models missing from [rendered images](../output/render-image.md).
- Wrong order of overlapping models in renders at **Shadows** and **Render** quality.

### Fixed window, menu, and node errors

- A window that stopped responding on computers with integrated Intel graphics.
- Parts of the old picture left after the window was resized.
- Loss of the last board after a model was opened from File Explorer.
- Menus that closed after a click in a list or palette extending past the menu edge.
- Several options that changed on the selected cards when only one was changed in their shared menu.
- Overlapping nodes on a model with dozens of materials.
- Alpha and Specular nodes that never finished loading.
- Tooltips missing from the File Info panels when several panels were open.

### Fixed Check Mesh errors

- Cavities of 3D print models listed as pieces inside out.
- Extra non-manifold edges in STEP and OBJ models.
- Loose vertices of glTF and GLB files missing from the results.

### AI agents

- Correct volume of a model whose parts intersect.
- Images of UV layouts, from which the agent judges the placement of the UV shells.

## Version 1.0

This is the official release of MeshGarage.

### Performance

- Optimized memory use.
- Support for models with more than 100 million triangles.
- More than 1 billion triangles on the board in real time.

### Formats and import

- [Model formats](../reference/formats.md): FBX, OBJ, glTF, GLB, STL, PLY, 3MF, STEP, IGES, USD.
- [Import of folders and ZIP archives](../board/open-files.md), including nested ones.
- Import of materials, the skeleton, animation, blend shapes, and [cameras and lights](../animation/file-cameras-lights.md) from FBX files.
- [Units](../viewing/units.md) and the real size of models on the board.

### Materials and textures

- [Automatic search for textures](../materials/texture-search.md) and their assignment to materials.
- [Texture slots](../materials/textures.md) for every material, with a choice of channel, UV channel, and color space.
- [Support for UDIM and multiple UV channels](../materials/uv.md).
- [Texture nodes and UV nodes](../materials/nodes.md) that highlight UV shells on the model.
- [Clay materials](../materials/clay.md): plastic, metal, ceramic, fabric, resin.
- [Glass](../materials/pbr.md) among the PBR materials.
- [Vertex colors](../viewing/shading.md), including Polypaint from ZBrush.

### Lighting

- Three [studio lights](../light/studio-lights.md).
- [HDRI lighting](../light/hdri.md).
- [AO Shadow and RT Shadow](../light/shadows.md).

### Board and projects

- [Card groups](../board/groups.md) (`Ctrl+G`), including nested groups.
- [Card sorting](../board/sort.md) by format, type, triangle count, real size, and name.
- [Model renaming](../board/rename.md), including batch renaming.
- [Text, marks, and images](../board/notes.md) on the board.
- [Projects](../output/projects.md) with links to the model files.
- [Sorted projects](../output/sorted-project.md): copies of the models and textures in folders named after the groups.
- Undo and redo.

### Viewing and checking models

- [File Info](../inspect/file-info.md) (`I`): information about the file, the mesh, the materials, and the skeleton.
- [Check Mesh](../inspect/mesh-analysis.md): finding mesh errors and showing them on the model.
- [Model slice](../viewing/slice.md) (`S` + mouse wheel).
- [Rulers](../viewing/measure.md): overall size and the distance between two points (`M`).
- [Exploded view and hiding objects](../viewing/parts.md).
- [Orthographic projection and Turntable](../viewing/camera.md).

### Animation and skeleton

- [Animation playback](../animation/playback.md) from FBX, glTF, and GLB files, including frame-by-frame playback.
- [Views of the skeleton and the weights](../animation/rig.md), bone rotation, and sliders for blend shapes.
- [Animation from separate files](../animation/animation-files.md) for models with a skeleton.

### Scenes

- [Scene cards](../scenes/scenes.md) made of several models.
- [Scene Editor](../scenes/scene-editor.md) with a gizmo and a timeline.
- [Attaching a model to the surface of another model](../scenes/attach.md) (`G`).

### 3D printing

- [Checks for thin walls and shallow relief](../print/print-checks.md).
- [Gap check and physics of moving pieces](../print/pieces-physics.md).

### Rendering

- [Image renders of the board](../output/render-image.md) at up to 16K.
- [MP4 video renders of the board](../output/render-video.md) at up to 4K, with the models rotating.
- The **Shadows** and **Render** quality settings with ray tracing.

### Interface and AI agents

- Six interface languages: English, German, Chinese, Japanese, Korean, Russian.
- [Customizable keyboard shortcuts and interface size](../reference/preferences.md).
- [AI agent access](../reference/ai-agents.md) through the command line and MCP.

---

[← Interface](../getting-started/interface.md) | [Contents](../README.md) | [Open models and other files →](../board/open-files.md)
