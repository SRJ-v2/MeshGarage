**English** | [Русский](../../ru/reference/glossary.md)

# Glossary

This glossary defines the terms used in this guide. The entries are in alphabetical order.

- **AO (ambient occlusion)**

  Darkening of the places that receive less light: creases, corners, and joints. Also the name of the map that stores this darkening as a gray texture.

- **Blend shapes**

  Stored shapes of a mesh that are blended into it with a set weight, for example a smile. Also called morph targets or shape keys.

- **Board**

  A workspace without boundaries that holds model cards, image cards, text notes, and marks.

- **Board menu**

  The menu with the options of the whole board: background, selection, sorting, and lights. To open it, right-click an empty area of the board.

- **Card**

  An area of the board that shows one 3D model in its own 3D space and has its own settings. On the board, a card looks like a rectangle. A scene card shows several models.

- **Card menu**

  The menu with the options of one model. To open it, right-click the card.

- **Clay**

  A way to display a mesh in which one material without textures covers the whole model. It is used to judge the shape and to check models for 3D printing.

- **Clip**

  One animation stored in a file, with a name and a frame range.

- **Export frame**

  A rectangular area on the board that sets which part of the board is rendered.

- **Group**

  Cards, text notes, and marks that are selected and moved as one. A group has a frame, a name tab, and a color. It can contain other groups.

- **Hard edge**

  An edge at which the two adjacent faces have different vertex normals, so the transition between them looks sharp.

- **HDRI**

  A high-dynamic-range image of an environment. It lights the models and is visible in reflections.

- **Image card**

  An image placed on the board next to the model cards, for example concept art or a technical drawing.

- **Map**

  A texture with one purpose in a material, for example the Normal map or the Roughness map.

- **Mark**

  A line, an arrow, or a rectangle drawn on the board.

- **Model cache**

  Data of opened models that MeshGarage keeps on disk so that these models open faster the next time. The **Clear Cache** command clears the cache.

- **Node**

  An area of the board next to a card, connected to the card by a thread. A texture node shows a texture file, and a UV node shows a UV layout.

- **Normal**

  A vector that shows the direction a surface faces. The normal of a face follows from the order of its corners. Vertex normals are stored in the file and control the shading.

- **Object**

  A part of a model that has its own name in the file. In a scene, each model of the scene is called an object.

- **Open edge**

  An edge that belongs to only one face: the border of an open surface or of a hole.

- **Origin**

  The point 0, 0, 0 of the model's mesh, where its local axes start. Also called the pivot point. The **Origin** row of the **File Info** panel shows where this point lies.

- **Packed map**

  A texture file that holds a separate map in each color channel. For example, an ORM file holds AO, Roughness, and Metallic.

- **Panel**

  A part of a menu with a header that you can fold, for example the **View** panel of the card menu. The areas next to a card, such as the **File Info** panel, are also called panels.

- **PBR**

  Physically based rendering. A way to display a mesh in which a model is shown with its materials and textures, computed by a physically based shader. The materials are described by maps: Albedo, Normal, Roughness, Metallic, and others.

- **Piece**

  A part of a mesh that is not connected to the rest of the mesh. In a print-in-place model, the pieces move relative to each other. See [Pieces and physics of print-in-place models](../print/pieces-physics.md).

- **Print-in-place**

  A way of printing in which a model is made in one print and its pieces can move afterward.

- **Project**

  A saved board. A linked project stores links to the model files. A sorted project stores copies of these files, arranged in folders.

- **Rig**

  Everything that lets a model move: the skeleton, the skinning weights, and the controls.

- **Scene**

  Several models in one card, each with its own position.

- **Skeleton**

  The bone hierarchy of a model.

- **Skinning weights**

  Numbers that set how strongly each bone moves each vertex.

- **Slot**

  The place of one map in a material. A slot holds a texture file and the options for reading it.

- **Sub-object**

  A piece of an object that shares no edges or vertices with the rest of the object.

- **Thread**

  A line that connects a node, an image card, or an animation card to a model card.

- **Tile**

  One square of UV space with its own number in a UDIM layout, for example 1001.

- **Turntable**

  Continuous rotation of the model at a constant speed.

- **UDIM**

  A way to spread the UV layout of a model over several tiles, each with its own texture file.

- **Unit**

  The length that the number 1 stands for in a model file, for example a millimeter, a centimeter, or a meter.

- **UV channel**

  One UV layout of a mesh. A mesh can have several, for example one for textures and one for a lightmap.

- **UV shell**

  A connected piece of a UV layout. Also called a UV island.

- **Vertex color**

  A color stored in each vertex of a mesh.

- **Wireframe**

  The polygon mesh of a model, drawn as lines over it. The **Wireframe Overlay** option turns it on.

## See also

- [What MeshGarage is](../getting-started/overview.md)
- [Interface](../getting-started/interface.md)

---

[← Troubleshooting](../reference/troubleshooting.md) | [Contents](../README.md)
