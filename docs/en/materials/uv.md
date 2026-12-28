**English** | [Русский](../../ru/materials/uv.md)

# UV channels and UDIM

A UV layout defines which part of a texture is applied to each face of the model. A model can have several UV layouts, which are called UV channels. One layout can span several texture tiles, and such a layout is called UDIM. This page describes how to work with UV channels and with UDIM tiles.

## UV channels

MeshGarage reads up to three UV channels of a model: UV0, UV1, and UV2. FBX, glTF, GLB, and USD files can store more than one channel.

The textures of the materials normally use the first channel. Each additional channel has its own row in the table of the **Textures** panel, under the **UV Channels** heading. If the materials use different textures in one channel, each of these materials has its own row for the channel, for example `decals: M_metal`. An additional channel works as a layer over the materials. It usually holds decals, dirt, or a baked lightmap.

![A wooden crate and the table of the Textures panel: the crate material and the UV channels Decals and Light. The channel with the decals is on, and the stickers are visible on the model.](../img/materials/uv_channels.webp)

### Use channels as layers

1. Switch the card to PBR, open the card menu, and go to the **Textures** panel.
2. Click the icon <img src="../img/icons/textures-uv-channel-off.webp" alt="UV channel icon" height="22"> in the row of the channel.

   The icon turns green <img src="../img/icons/textures-uv-channel-on.webp" alt="green UV channel icon" height="22">, and the textures of the channel are laid over the materials.

3. To open the slots of the channel, click the name of the channel.
4. In the **Blend** row, select a blend mode.

- **Over**

  Covers the material where the Albedo texture of this UV channel is opaque. This mode suits decals and dirt. Use a PNG, TGA, or EXR file with an alpha channel, or place a separate map in the Alpha slot of this UV channel. A JPEG or BMP file without an Alpha map covers the material completely.

- **Multiply**

  Darkens the material according to the texture. This mode suits a baked lightmap.

A channel that the file ties to one material is laid only over the objects with that material. A channel for which the file names a texture is turned on from the start.

### Layer order

The channel rows work like a layers panel: a channel is applied over the channels in the rows below it. To change the order, drag a row by its name.

## UDIM

In a UDIM layout, the UV shells lie on several tiles. The tiles are numbered from 1001, and each tile has its own texture file. MeshGarage shows each tile at the full resolution of its file. On the board, the nodes of the tiles are arranged in the UDIM grid. See [Texture nodes and UV nodes](nodes.md).

![A race car with a UDIM layout: the nodes of the UV tiles on the left and the nodes of the texture tiles on the right.](../img/materials/uv_udim.webp)

### Tiles found by file name

If the file names contain tile numbers, MeshGarage assigns the tiles by itself. MeshGarage recognizes names like these:

- `name.1001.png`, `name.1002.png`
- `name_1001.png`
- `name_u1_v1.png`

In this case, the cell of the slot in the table <img src="../img/icons/tex-cell-udim.webp" alt="number of tiles in a cell" height="22"> shows the number of tiles.

### Assign tiles by hand

Use this method if the file names contain no tile numbers.

1. Open the slots of the material.
2. In the slot that you want to fill, select the **Manual UDIM** checkbox.

   For each tile of the layout, a button with the number of the tile <img src="../img/icons/udim-tile.webp" alt="button of tile 1001" height="22"> appears in the slot.

3. Click the button of a tile and select its file, or drag a file onto the button.

To remove all tiles of a slot, click the **C** button in the slot.

### Tiles as nodes

If the **On Board** checkbox is selected in a slot, the tiles of the slot are shown on the board as a grid. See [Texture nodes and UV nodes](nodes.md).

## UV layouts in the File Info panel

The **Materials and Textures** section of the **File Info** panel shows a tag for each UV channel of a material.

| Tag | Meaning |
|---|---|
| `UV0 0-1` | The layout lies inside the tile from 0 to 1. |
| `UV0 UDIM x4 (1001-1004)` | The layout spans 4 UDIM tiles. The numbers of the first and the last tile are in parentheses. |
| `UV0 outside 0-1` | The layout extends beyond the tile. In that area, the texture repeats. |
| `UV0 overlapping` | Parts of the layout lie on top of each other and use the same pixels of the texture. |

When you unfold the row of a material, the panel shows the number of UV vertices and UV shells. It also reports what share of the tile the layout fills and what share of the layout overlaps. See [File Info panel](../inspect/file-info.md).

## If textures look wrong

- The textures are upside down or mirrored. In the **Textures** panel, click **Flip V** or **Flip U**.
- Dents look like bumps. In the **Textures** panel, select or clear the **OpenGL Normal Map** checkbox.

See [Textures and slots](textures.md).

## See also

- [Texture nodes and UV nodes](nodes.md)
- [Find textures for a model](texture-search.md)
- [Supported formats](../reference/formats.md)

---

[← Texture nodes and UV nodes](../materials/nodes.md) | [Contents](../README.md) | [File Info panel →](../inspect/file-info.md)
