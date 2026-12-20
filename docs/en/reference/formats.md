**English** | [Русский](../../ru/reference/formats.md)

# Supported formats

This page lists the file formats that MeshGarage opens. For each format, it states which data the application reads from the file.

## Model formats

| Format | Extensions | Mesh | Materials and textures | Animation and skeleton |
|---|---|---|---|---|
| glTF | `.gltf`, `.glb` | Yes | PBR materials, textures inside the file or next to it, glass, up to three UV channels, vertex colors | Clips, skeleton, skinning |
| FBX | `.fbx` | Yes | Materials, texture files, embedded textures, up to three UV channels, vertex colors | Clips, skeleton, skinning, Blend Shapes, constraints, cameras, lights |
| OBJ | `.obj` | Yes | Materials and textures from the MTL file, vertex colors | No |
| USD | `.usd`, `.usda`, `.usdc`, `.usdz` | Yes | Material names, up to three UV channels, vertex colors | No |
| PLY | `.ply` | Yes | Texture files named in the file, vertex colors | No |
| STL | `.stl` | Yes | No | No |
| 3MF | `.3mf` | Yes | No | No |
| STEP | `.step`, `.stp` | Yes, as triangles | No | No |
| IGES | `.iges`, `.igs` | Yes, as triangles | No | No |

MeshGarage also looks next to the model for textures that the file does not name. See [Find textures for a model](../materials/texture-search.md).

## Format details

- **glTF and GLB**

  MeshGarage applies the node transforms and the instancing of the scene. It reads files with meshopt compression and files with quantization. Files with Draco compression or KTX2 textures are not read: the card names the glTF extension that is not supported. Blend Shapes (morph targets) are listed but not played.

- **FBX**

  MeshGarage reads binary and ASCII files of every FBX version. The layers of a layered texture are assigned to UV channels. See [UV channels and UDIM](../materials/uv.md). The groups and display layers of the file appear in the Outliner.

- **OBJ**

  The objects and groups of the file become objects in the Outliner. MeshGarage reads vertex colors, including the Polypaint that ZBrush writes.

- **USD**

  MeshGarage reads Mesh prims with their transforms and instances. It does not read shading networks, textures, skinning, point instancers, subdivision surfaces, curves, or volumes.

- **PLY**

  MeshGarage reads ASCII and binary files. A point cloud without faces does not open.

- **STL**

  MeshGarage reads binary and ASCII files. The format stores only triangles, without units, names, or materials.

- **3MF**

  MeshGarage reads objects, components, and build items, together with the units of the file. It does not read colors or materials.

- **STEP and IGES**

  When a CAD file opens, its surfaces are tessellated into triangles. Parts and assemblies keep their names and appear in the Outliner. A large assembly takes several minutes to open.

## Units and up axis

| Format | Units | Up axis |
|---|---|---|
| glTF | Meters, as the standard defines | Y |
| FBX | Stored in the file | Stored in the file |
| USD | Stored in the file. If the file stores none, MeshGarage assumes centimeters. | Stored in the file |
| 3MF | Stored in the file. If the file stores none, MeshGarage assumes millimeters. | Z |
| STEP, IGES | Stored in the file | Not stored |
| OBJ, STL, PLY | Not stored | Not stored |

When a format does not store units (OBJ, STL, PLY), the card gets the units set in **Menu** > **Preferences** > **General** > **New Models**. When a format does not store the up axis (STEP, IGES, OBJ, STL, PLY), MeshGarage assumes that the Y axis points up. As a result, the model can lie on its side. You can change the units and the up axis of any card in its card menu. See [Units and model size](../viewing/units.md).

## Other files

| File | Extensions | What happens |
|---|---|---|
| Project | `.meg`, `.meprj` | The saved board opens. |
| ZIP archive | `.zip` | The archive is unpacked into a folder next to it. Its models open with their textures, and images that are not textures become image cards. ZIP archives inside the archive open in the same way. |
| Image | `.png`, `.jpg`, `.jpeg`, `.tga`, `.bmp`, `.tif`, `.tiff`, `.webp` | On an empty area of the board, the file becomes an image card. On a model card or in a slot, it becomes a texture. |
| HDRI | `.hdr`, `.exr` | By default, the file is loaded as an HDRI map and lights the board. A `.exr` file dropped on a model card becomes a texture. When the **Load HDRI Files into the Board Light** checkbox is cleared, the file opens as an image card. See [HDRI lighting](../light/hdri.md). |
| Folder | | All models in the folder and its subfolders open, including the models inside ZIP archives. |

## Unsupported formats

MeshGarage does not open the scene files of 3D programs, such as `.blend`, `.max`, `.ma`, `.mb`, `.c4d`, and `.ztl`. It does not open `.dae`, `.abc`, `.3ds`, `.skp`, or `.dwg` files either. Such a file gets a card that names its format. Export the model to FBX, glTF, or OBJ from the program in which it was made.

## What MeshGarage writes

| Result | Format |
|---|---|
| Linked project | `.meg` |
| Sorted project | `.meprj` or a folder |
| Image | PNG, JPEG |
| Video | MP4 (H.264) |

MeshGarage does not write or change model files. A sorted project holds exact copies of them.

## See also

- [Open models and other files](../board/open-files.md)
- [File Info panel](../inspect/file-info.md)
- [Troubleshooting](troubleshooting.md)

---

[← Keyboard and mouse](../reference/shortcuts.md) | [Contents](../README.md) | [AI agents →](../reference/ai-agents.md)
