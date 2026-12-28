**English** | [Русский](../../ru/materials/texture-search.md)

# Find textures for a model

During import, MeshGarage automatically finds the textures of a model, assigns them to the matching materials, and places them in the right slots. This page describes where MeshGarage looks for the files, how best to name them, and what to do if a slot stays empty.

## Where MeshGarage looks for textures

1. In the model file itself. FBX and glTF files, and the MTL file next to an OBJ file, name the textures that the model needs. Sometimes the textures are stored inside the model file. Textures of both kinds are assigned to the materials that the file specifies. An FBX file can hold a wrong path to a texture. In that case, MeshGarage looks for the texture next to the model and in the folders `textures`, `tex`, `maps`, and `images`.
2. In the folders around the model. MeshGarage scans the folder of the model and the texture folders inside it and next to it. Only the slots that are still empty are filled. If the textures are stored inside an FBX file, MeshGarage does not scan these folders.
3. Among the files that you drag onto the card. Files that you drop together are assigned together, and they replace what the slots held before.

If MeshGarage finds no textures next to the model, the rest of the search depends on what you opened:

- A folder. MeshGarage scans the whole folder, including all its subfolders.
- A single file. MeshGarage scans all the folders inside the folder of the model, and then the folders one, two, and three levels above it, together with their subfolders. For example, for the file `chair/source/fbx/chair.fbx`, MeshGarage finds the textures in the folder `chair/textures`.

If a folder holds the textures of several models, each model gets only its own textures. The same happens when you drag such a folder onto a card.

You can connect an image card that is already on the board to a slot by hand. See [Texture nodes and UV nodes](nodes.md).

If a model has no UV layout, MeshGarage does not look for its textures.

## How to name the files

MeshGarage places a file most reliably when the file name states the model, the material, and the map.

- Put the textures in the folder of the model or in a `textures` folder inside it.
- Name the files according to the pattern `<model>_<material>_<map>`, for example `lantern_glass_roughness.png`.
- Write the name of the map in full: `basecolor`, `normal`, `roughness`, `metallic`, `ao`, `emissive`, `opacity`.
- For UDIM, put the tile number before the extension: `lantern_basecolor.1001.png`.

From the parts of the name, MeshGarage determines the slot, the UDIM tile, and the material:

| Part of the name | Examples | What it sets |
|---|---|---|
| Name of the map | `basecolor`, `albedo`, `diffuse`, `normal`, `nor_gl`, `roughness`, `metallic`, `ao`, `emissive`, `opacity` | The slot |
| Letters of a packed map | `orm`, `arm`, `rma`, `metallicRoughness` | Several slots, one channel for each |
| Tile number | `1001`, `1002`, `u1_v1` | The UDIM tile |
| The other words | The name of the model, of a material, or of an object of the model | The material |

To assign a texture to a specific material, include the name of that material in the file name. If the file name contains only the model name, the texture is assigned to the model's only material or to the materials that have no textures yet.

In addition to the name, MeshGarage checks the image itself: it compares the image with the outlines of the model's UV shells. When MeshGarage scans folders, it therefore skips the textures of other models, even if their names follow the pattern. On the other hand, MeshGarage can assign a file whose name says nothing about its content, for example `IMG_2041.png`. A name that follows the pattern is still more reliable.

Tileable textures, such as brick or wood, do not depend on a particular UV layout. For this reason, MeshGarage assigns them by name and looks for them only next to the model.

MeshGarage skips the maps that have no slot: height, displacement, bump, and glossiness maps. It also skips an image of the UV layout itself, for example `chair_uv.png`. To assign such an image to a material, drag only this file onto the card.

When you save a project with the **Save Sorted Project** command, the copies of the textures are named according to this pattern. See [Save a sorted project](../output/sorted-project.md).

## If a slot stays empty

MeshGarage assigns a texture only when the texture is certain to fit this model and this material. A slot usually stays empty for one of these reasons:

- The file is outside the folders that MeshGarage scans.
- Neither the file name nor the image identifies the material or the type of the map.
- The image does not match the UV layout of the model. It is a render, concept art, a photo, a texture of another model, or a texture for an earlier version of the layout.

If the file does fit this material, place the file in a slot by hand. Drag it onto a cell of the table in the **Textures** panel. See [Textures and slots](textures.md).

## Textures in a ZIP archive

When you open a ZIP archive, its contents are unpacked into a folder next to the archive. Images become textures of the models if the model file refers to them, if their file names contain the name of a map, or if they are in a folder such as `textures`, `maps`, or `images`. The other images in the archive become image cards next to the models.

Inside the archive, a model and its textures can be in separate ZIP archives, for example `FBX.zip` and `Textures.zip`. MeshGarage opens these archives as well and finds the textures of the model.

## Check the result

- The table in the **Textures** panel shows all slots of all materials.
- The **Materials and Textures** section of the **File Info** panel shows in red the textures that a material names but that are missing on disk.

## See also

- [Textures and slots](textures.md)
- [UV channels and UDIM](uv.md)
- [Open models and other files](../board/open-files.md)

---

[← Textures and slots](../materials/textures.md) | [Contents](../README.md) | [Texture nodes and UV nodes →](../materials/nodes.md)
