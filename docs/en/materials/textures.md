**English** | [Русский](../../ru/materials/textures.md)

# Textures and slots

The **Textures** panel in the card menu shows which textures each material of the model uses. In the same panel, you add, replace, turn off, and remove textures. The panel is visible when the menu is open for a single card, the card is in PBR, and the model has a UV layout.

MeshGarage assigns most textures by itself when it imports a model. See [Find textures for a model](texture-search.md). This page describes how to check and change the result.

![The Textures panel of a radio: the table of materials and maps, with the slots of the case material open.](../img/materials/textures_table.webp)

## Table of materials and maps

If the model has one material, its slots are under the **Texture Slots** heading. If the model has several materials or UV channels, the panel shows a table:

- Each row is a material or, under the **UV Channels** heading, an additional UV channel of the model. See [UV channels and UDIM](uv.md).
- Each column is a map: **Alb** (Albedo), **Nrm** (Normal), **Met** (Metallic), **Rgh** (Roughness), **AO** (Ambient Occlusion), **Emi** (Emissive), **Alp** (Alpha), **Spc** (Specular).

If the model has more than 6 materials, the list of materials is folded at first. To unfold the list, click the **Materials** heading.

| Cell | Meaning |
|---|---|
| <img src="../img/icons/tex-cell-empty.webp" alt="dot in a cell" height="22"> Dot | The slot is empty. |
| <img src="../img/icons/tex-cell-filled.webp" alt="green square" height="22"> Green square | The slot holds a texture. |
| <img src="../img/icons/tex-cell-off.webp" alt="gray square" height="22"> Gray square | The slot holds a texture, but the map is turned off. |
| <img src="../img/icons/tex-cell-channel.webp" alt="cell with a channel letter" height="22"> Letter R, G, B, or A | One file is shared by several slots (a packed map). The letter names the channel that this slot reads. |
| <img src="../img/icons/tex-cell-udim.webp" alt="number of tiles in a cell" height="22"> Number | The slot holds UDIM tiles. The number shows how many. |

To find out which material and map a cell belongs to and which file it holds, hover over the cell. The details appear in the hint line at the bottom of the menu.

### Work with the table

| Task | Action |
|---|---|
| Open the slots of a material | Click a filled cell <img src="../img/icons/tex-cell-filled.webp" alt="green square" height="22"> in the row of the material, or click the name of the material. To close the slots, click the name again. |
| Place a texture in an empty slot | Click an empty cell <img src="../img/icons/tex-cell-empty.webp" alt="dot in a cell" height="22"> and select a file, or drag a file onto the cell. |
| Hide the objects that use a material | Click the icon <img src="../img/icons/textures-material-on.webp" alt="material icon in the table" height="22"> in the row of the material. |
| Turn a map on or off in all materials | Click the heading of its column. |
| See where a material is on the model | Hover over the icon or the name in the row of the material. The objects that use this material are highlighted in green. |
| Open the material under the cursor | Hover over the model and press `K`. |

### Find a material

If the model has more than 12 materials, the **Find a material** box appears above the table.

1. Type one or more words from the name of a material or an object in the model.
2. To open the first material found, press `Enter`.

When you hover over the table or click the search box, the up and down arrow keys open the previous and the next material. `Esc` clears the search box.

## Texture slots

The slots of an open material are shown under its name. In a wide menu, they are arranged in two or more columns.

![One texture slot with its controls numbered.](../img/materials/textures_slot.webp)

1. The **C** button removes the texture from the slot. A texture that is stored inside the model file has no such button. You can turn off such a texture with the checkbox or replace it with a separate file.
2. The checkbox shows or hides the map on the model. The file stays in the slot.
3. The file button shows the name of the file. To select another file, click the button or drag a file onto it.
4. The **R**, **G**, **B**, and **A** buttons select the channels.
5. The list under the channel buttons sets the color space: **sRGB** or **Linear**.
6. The **On Board** checkbox shows the texture next to the card as a node. See [Texture nodes and UV nodes](nodes.md).

### Channels

The Metallic, Roughness, AO, and Alpha slots each read one channel of their file. Exactly one of the **R**, **G**, **B**, and **A** buttons is lit. To make the slot read the map from another channel, click another button. Packed maps work this way: one ORM or ARM file is placed in three slots, and each slot reads its own channel.

The Albedo, Normal, Emissive, and Specular slots use the whole image. In these slots, the buttons turn individual channels on and off, for example to inspect one of them.

### Color space

**sRGB** suits files that hold color: Albedo and Emissive. **Linear** suits files that hold data: Normal, Roughness, Metallic, and AO. It also suits EXR and HDR files. When a texture is loaded, MeshGarage sets the value according to the slot and the file. Change the value only if the texture looks too dark or too light.

## Options for all textures

- **OpenGL Normal Map**

  When the checkbox is selected, Normal maps are read according to the OpenGL convention. When the checkbox is cleared, they are read according to the DirectX convention. By default, the checkbox is selected. If dents look like bumps, change this setting.

- **Flip U**

  Flips the UV layout horizontally.

- **Flip V**

  Flips the UV layout vertically. If the textures are upside down, click this button.

## Add textures by dragging

- From File Explorer, drag one or more texture files, or a whole folder, onto the card. MeshGarage assigns the files to materials and slots by itself.
- To place a file in a specific slot, drag the file onto a cell of the table or onto the file button of the slot.

Texture files can be in the PNG, JPEG, TGA, BMP, TIFF, WebP, EXR, and HDR formats. DDS textures are read if the model file names them. Textures that are stored inside a GLB or FBX file also appear in the slots. The file button shows the name of the image.

## See also

- [Find textures for a model](texture-search.md)
- [Texture nodes and UV nodes](nodes.md)
- [PBR materials and glass](pbr.md)

---

[← PBR materials and glass](../materials/pbr.md) | [Contents](../README.md) | [Find textures for a model →](../materials/texture-search.md)
