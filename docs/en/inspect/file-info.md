**English** | [Русский](../../ru/inspect/file-info.md)

# File Info panel

The **File Info** panel shows what a model file contains: its format and authorship, polygon and vertex counts, size and units, materials, and skeleton. It also holds the check that finds mesh errors and warnings. The counts match the ones that a 3D program or a game engine reports.

![A radio and the File Info panel next to its card.](../img/inspect/file-info_panel.webp)

## Open the panel

| What you want to see | Action |
|---|---|
| The panel of one card | Hover over the card and press `I`, or click **i** <img src="../img/icons/menu-file-info.webp" alt="i button" height="22"> in the header of the card menu. |
| The panels of several cards | Select the cards, hover over one of them, and press `I`. |
| The panel of the board | Hover over an empty area of the board and press `I`, or select the **File Info** checkbox in the **Selection** panel of the board menu. |

The panel of a card is placed next to the card and moves with it. When the card becomes too small on the screen, the panel is hidden. To close the panel, click the cross <img src="../img/icons/file-info-close.webp" alt="cross in the header of the File Info panel" height="22"> in its header.

The panel of the board is fixed on the screen: when you pan or zoom the board, the panel stays in place. It shows the totals for the whole board and, under them, the details of the selected card.

## How to read the panel

- To fold or unfold a section, click its heading.
- To find out what a heading, a number, or an icon means, hover over it. Each of them has a tooltip.
- Over some rows, the cursor turns into a hand. When you hover over such a row, the items that it describes are highlighted on the model. To keep the highlight, click the name in the row. Rows of this kind show objects, sub-objects, and the origin of the mesh's local axes (pivot point). After **Check Mesh** has run, they also show polygon types, open edges, and mesh errors and warnings.
- To scale the whole panel with its text and all its content, hover over the panel, hold `Ctrl`, and scroll the mouse wheel.

## Board totals

Only the panel of the board has these sections.

- **Board Polycount**

  The number of models, vertices, and triangles on the whole board. Hidden models are included in these numbers, but models that are still being imported are not included yet. The line under the numbers shows how many models are hidden and how many are still being imported.

- **Selected Models Together**

  The same counts for the selected models, when more than one model is selected.

## File section

The **File** section describes the file on disk: its folder, size, and date, the version and encoding of its format, and the program that saved it. The file name is shown if the card has a different name.

- **AI Generator**

  This row appears if the file records the name of a known AI generator of 3D models. The name is a sign that the model was made with that generator.

If the file was moved or deleted after it was opened, the section says so. The card keeps showing the data that was already read.

## Authorship section

The **Authorship** section shows what the file says about the title of the work, its author, the copyright, and the license. The section appears only if the file contains such records.

## Geometry section

- **polys**, **tris**, **verts**, **edges**

  The four counts in the top row: polygons, triangles, vertices, and edges. Polygons are counted before triangulation, and triangles after it. Budgets for game models are set in triangles.

- **Polygon Types**

  The shares of triangles, quads, and n-gons (faces with more than four corners), shown as a bar. The number of faces of each type is given under the bar. To see the faces of one type on the model, click the name of the type. If the mesh has not been checked yet, **Check Mesh** runs first.

  ![A curved sheet made of polygons of different types: quads are highlighted in green (1), triangles in yellow (2), and n-gons in orange (3).](../img/inspect/file-info_polygon-types.webp)

- **parts**, **objects**, **meshes**, **instances**, **sub-objects**

  How the file is organized. An instance places an object in the scene one more time without storing its mesh again. Sub-objects are the pieces of an object that are not connected to each other.

- **hard edges**

  Edges at which the two adjacent faces have different vertex normals, so the transition between them looks sharp. Next to the count, the row shows the share of hard edges among all edges and the number of hard edges that lie on UV seams.

- **Total verts**

  All the vertices that a game engine stores. One vertex stores one normal and one UV coordinate, so hard edges and UV seams split vertices. The bar shows how many vertices the model itself has (**visible verts**) and how many more are added by hard edges (**by hard edges**) and by UV seams (**by UV seams**).

- **open edges**

  Edges that belong to only one face. They are the borders of open surfaces and of holes. Open edges are not counted as an error. A model without open edges is marked **closed**.

The last row of the section lists what the mesh has: normals, UV channels, vertex colors, and materials.

## Mesh Analysis section

The **Mesh Analysis** section holds the **Check Mesh** button and the result of the check: mesh errors and warnings. See [Check a mesh](mesh-analysis.md) and [Mesh errors and warnings](mesh-errors.md).

## Size and Units section

- **W × H × D**

  The width, height, and depth of the bounding box of the model, in the units of the card.

- **volume**, **surface area**

  The volume and the surface area of the model. The volume does not include cavities, and where parts of the model intersect, it is counted once. If the surface has holes, the volume is approximate and marked with the ≈ sign. If the surface of the model is not closed, the row shows **no volume** instead.

- **Units**

  The units of the file and their source: recorded in the file or set by the format specification.

- **Up axis**

  The axis that points up in the file, for example **+Y up**.

- **Origin**

  Where the origin of the mesh's local axes (the point 0, 0, 0) lies. This point is also called the pivot point. Its position is given relative to the model, for example **bottom center**, and is shown in a small drawing <img src="../img/icons/file-info-origin.webp" alt="drawing of the position of the origin" height="22"> in the row. To see this point on the model, hover over the row.

See [Units and model size](../viewing/units.md).

## Materials and Textures section

In the **Materials and Textures** section, each material has a row with the tags of its UV channels. See [UV channels and UDIM](../materials/uv.md). When you unfold a material, the section shows the data of its UV layout:

- The number of UV vertices and UV shells
- The share of the tile that the layout fills
- The share of the layout that overlaps
- The number of faces that have no area in UV space
- The texel density: how many pixels of the material's texture fall on 1 cm of the surface

Textures that a material names but that are missing on disk are shown in red. The UV icon <img src="../img/icons/file-info-uv.webp" alt="UV icon in the row of a material" height="22"> in the row of a material shows or hides the node of its UV layout on the board.

## Animation and Rig section

The **Animation and Rig** section shows the number of bones, the number of skinned objects, and the largest number of bones that influence one vertex. It also lists the constraints, the blend shapes, and the animation clips with their frame counts and frame rates. Many game engines accept no more than 4 or 8 bones per vertex, so a value above 4 is highlighted in color.

## Scene of the File section

The **Scene of the File** section lists the cameras, lights, groups, and display layers that are saved in the file.

## Warnings in the File section

The **Warnings in the File** section shows the messages that appeared while the file was read, for example about meshes that no node of the file uses.

## Scene cards

The panel of a scene card lists the objects of the scene. For each object, it gives the format, the number of triangles, and the file.

## See also

- [Check a mesh](mesh-analysis.md)
- [Mesh errors and warnings](mesh-errors.md)
- [Supported formats](../reference/formats.md)

---

[← UV channels and UDIM](../materials/uv.md) | [Contents](../README.md) | [Check a mesh →](../inspect/mesh-analysis.md)
