**English** | [Русский](../../ru/viewing/shading.md)

# Clay, PBR, and the Normals view

A card shows its model in one of three ways: in Clay mode, in PBR mode, or in the Normals view. This page describes these three ways and the options that change the look of the surface.

![A chest in Clay mode (1), in PBR mode (2), and in the Normals view (3).](../img/viewing/shading_modes.webp)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

## Modes and the Normals view

| Mode or view | What it shows | What it is for |
|---|---|---|
| **Clay** | One material without textures | Judging the shape, the silhouette, and the smoothness of the surface |
| **PBR** | The materials and textures of the model, the way a game engine shows them | Checking the textures, the materials, and the look of the finished model |
| Normals view | The directions of the surface normals as colors | Finding shading errors, hard edges, and reversed normals |

To switch between the **Clay** and **PBR** modes, open the card menu and select the mode in the header of the **Material** panel. The keys act on the selected card: `1` turns on Clay, and `2` turns on PBR.

The Normals view has no button. To turn it on, select the card and press `3`. To leave it, select **Clay** or **PBR**, or press `1` or `2`.

In the shared menu of the selection, the switch sets the mode of all the selected cards. If the cards are in different modes, neither mode is highlighted.

### Mode after import

Right after import, a model that has a UV layout, its own normals, or textures is shown in PBR mode. A model that has none of these, such as a sculpt, a scan, or an STL file, is shown in Clay mode. All CAD models are also shown in Clay mode.

A model without normals looks faceted in any mode, because each face is lit separately. To smooth the shading of such a model in PBR mode, select the **Smooth Normals** checkbox. See the "Surface options" section.

## Surface options

These options are in the card menu. Each option is shown only for the models that it applies to.

- **Wireframe Overlay**

  In the **View** panel. Shows the edges of the mesh over the model. If the file format stores polygons, you see the polygons themselves, not the triangles that they are split into. The option is unavailable for a model with more than 5 million triangles.

  ![A hemisphere, a ring, and a cube without Wireframe Overlay (1) and with it (2): lines show the polygon edges.](../img/viewing/shading_wireframe.webp)

- **Vertex Color**

  In the **Material** panel, if the vertices of the model have colors. In Clay mode, the vertex colors replace the material color, and the option is off by default. In PBR mode, the base color of the material is multiplied by the vertex colors, and the option is on by default.

- **Back Faces**

  In the **Material** panel. Three buttons <img src="../img/icons/back-faces-control.webp" alt="Back Faces buttons with a color swatch" height="22"> set how back faces are shown:

  - <img src="../img/icons/back-faces-hidden.webp" alt="empty rectangle" height="22"> Empty rectangle: back faces are transparent.
  - <img src="../img/icons/back-faces-same.webp" alt="gray rectangle" height="22"> Gray rectangle: back faces look the same as front faces.
  - <img src="../img/icons/back-faces-colored.webp" alt="colored rectangle" height="22"> Colored rectangle: back faces are filled with a separate color. This button is selected by default, and the color is dark green. With this color, a flipped face and the inner side of an open surface are immediately visible. The swatch next to the buttons sets the color.

  ![An open hemisphere seen from below, with its inner side transparent (1), gray (2), and dark green (3).](../img/viewing/shading_back-faces.webp)

- **Smooth Normals**

  In the **View** panel, in PBR mode, for a model without its own normals. Shades the surface smoothly, without visible facets. The mesh and the file do not change.

## Gloss keys

The `[` and `]` keys decrease and increase the gloss of the selected card. They change the value of the **Roughness / Gloss** slider in the **Material** panel.

## Settings for all boards

The **Rendering** page of the **Preferences** window holds the PBR options that all boards share: **Tone Mapping**, **Exposure**, and **Supersampled Shading**. See [Preferences](../reference/preferences.md).

## See also

- [Clay materials](../materials/clay.md)
- [PBR materials and glass](../materials/pbr.md)
- [Studio lights](../light/studio-lights.md)

---

[← Orbit, projection, and Turntable](../viewing/camera.md) | [Contents](../README.md) | [Slice a model →](../viewing/slice.md)
