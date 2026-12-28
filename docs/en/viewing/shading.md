**English** | [Русский](../../ru/viewing/shading.md)

# Clay, PBR, and the Normals view

MeshGarage has two ways to display a mesh: Clay and PBR. The Normals view is separate and helps you find shading errors. This page describes all three, together with the options that change the look of the surface.

![A toolbox in Clay (1), in PBR (2), and in the Normals view (3).](../img/viewing/shading_modes.webp)

## Switch between Clay, PBR, and the Normals view

| View | What it shows | What it is for |
|---|---|---|
| **Clay** | The whole model in one material, without textures | Judging the shape, the silhouette, and the smoothness of the surface, and checking a model for 3D printing |
| **PBR** | The materials and textures of the model, computed by a physically based shader | Checking the textures, the materials, and the look of the finished model |
| Normals view | The directions of the surface normals as colors | Finding shading errors, hard edges, and reversed normals |

Clay suits models made for 3D printing: the options for them are in the **3D Print** panel of the card menu, which is visible only in Clay. PBR suits game-ready models and models from other areas of CG, such as film, advertising, and visualization.

To switch between Clay and PBR, open the card menu and select **Clay** or **PBR** in the header of the **Material** panel. The keys act on the selected card: `1` turns on Clay, and `2` turns on PBR.

The Normals view has no button. To turn it on, select the card and press `3`. To leave it, select **Clay** or **PBR**, or press `1` or `2`.

In the shared menu of the selection, the switch applies to all the selected cards. If some of the cards are in Clay and others are in PBR, neither option is highlighted.

### After import

Right after import, a model that has a UV layout, its own normals, or textures is shown in PBR. A model that has none of these, such as a sculpt, a scan, or an STL file, is shown in Clay. All CAD models are also shown in Clay.

A model without normals looks faceted both in Clay and in PBR, because each face is lit separately. To smooth the shading of such a model in PBR, select the **Smooth Normals** checkbox. See the "Surface options" section.

## Surface options

These options are in the card menu. Each option is shown only for the models that it applies to.

- **Wireframe Overlay**

  In the **View** panel. Shows the polygon mesh over the model. If the file format stores polygons, you see the polygons themselves, not the triangles that they are split into. The option is unavailable for a model with more than 5 million triangles.

  ![A toolbox without Wireframe Overlay (1) and with it (2): the polygon mesh is visible over the model.](../img/viewing/shading_wireframe.webp)

- **Vertex Color**

  In the **Material** panel, if the vertices of the model are painted. Shows the colors that they are painted with. In Clay, these colors replace the material color, and the option is off by default. In PBR, the base color of the material is multiplied by the vertex colors, and the option is on by default.

  ![A workshop with painted vertices: the Vertex Color option is off (1) and on (2).](../img/viewing/shading_vertex-color.webp)

- **Back Faces**

  In the **Material** panel. Three buttons <img src="../img/icons/back-faces-control.webp" alt="Back Faces buttons with a color swatch" height="22"> set how the back side of the faces is displayed:

  - <img src="../img/icons/back-faces-hidden.webp" alt="empty rectangle" height="22"> Empty rectangle: back faces are transparent.
  - <img src="../img/icons/back-faces-same.webp" alt="gray rectangle" height="22"> Gray rectangle: back faces look the same as front faces, with the same texture.
  - <img src="../img/icons/back-faces-colored.webp" alt="colored rectangle" height="22"> Colored rectangle: back faces are filled with a separate color. This button is selected by default, and the color is dark green. With this color, a flipped face and the inner side of an open surface are immediately visible. The swatch next to the buttons sets the color.

  ![An open cardboard box: its back faces are transparent (1), look the same as the front faces (2), and are filled with green (3).](../img/viewing/shading_back-faces.webp)

- **Smooth Normals**

  In the **View** panel, if the card is in PBR and the model has no normals of its own. Averages the normals, so the model looks smooth. The mesh and the file do not change.

  ![A kettle without its own normals: the Smooth Normals option is off (1) and on (2).](../img/viewing/shading_smooth-normals.webp)

## Gloss keys

The `[` and `]` keys decrease and increase the gloss of the selected card. They change the value of the **Roughness / Gloss** slider in the **Material** panel.

## Settings for all boards

The **Rendering** page of the **Preferences** window holds the options that affect models in PBR on every board: **Tone Mapping**, **Exposure**, and **Supersampled Shading**. See [Preferences](../reference/preferences.md).

## See also

- [Clay materials](../materials/clay.md)
- [PBR materials and glass](../materials/pbr.md)
- [Studio lights](../light/studio-lights.md)

---

[← Orbit, projection, and Turntable](../viewing/camera.md) | [Contents](../README.md) | [Slice a model →](../viewing/slice.md)
