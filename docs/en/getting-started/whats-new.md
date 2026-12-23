**English** | [Русский](../../ru/getting-started/whats-new.md)

# What's new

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
- [Glass](../materials/pbr.md) in PBR mode.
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
