**English** | [Русский](../../ru/getting-started/overview.md)

# What MeshGarage is

MeshGarage is an application for viewing 3D models quickly. Models open on a shared board, each in its own card. Inside the card, you can orbit the model and look at it from every side. You can move, group, and sort the cards themselves, and place images and text notes next to them.

![A board with model cards, two groups, and a text note.](../img/getting-started/board-overview.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran (Poly Haven, CC0); [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0)</sub>

## What MeshGarage is for

MeshGarage helps when you have many models and need to see them, compare them, and select the ones you want. These are the typical tasks:

- Looking through a large number of generated 3D models. All the models are shown side by side under the same light, so the good ones are easy to select. You can save the chosen models separately from the rest.
- Browsing kitbash sets. You find the part you need by its shape, not by its file name. You can combine parts from different files in a scene and check whether they fit together.
- Sorting out asset libraries and old folders of models. A folder opens together with its subfolders and ZIP archives, and all the models in it appear on the board.
- Choosing models for 3D printing. Miniatures and figurines are shown at their true relative sizes. You can drag the pieces of an articulated model with the mouse to see how the model moves.
- Reviewing models delivered by contractors. You check the mesh, the UV layout, and the textures without a 3D editor. You write comments next to the model and point to the exact place with an arrow.
- Comparing versions of one model. You put the cards side by side and compare the shape, the textures, and the polygon count.
- Gathering references for a new job. 3D models, concept art, photos, and your notes on them are all on one board.

## What you can do with MeshGarage

- Open models quickly, including sculpts, scans, and CAD assemblies with hundreds of millions of triangles. One board has room for hundreds of models.
- See textures without manual setup. MeshGarage finds the texture files in the folders next to the model and assigns them to the right materials.
- Organize files. You can group the models on the board, rename them, and save them in a project in which every group becomes a folder.
- Check the mesh. The **File Info** panel shows what the file contains, and **Check Mesh** finds mesh errors and warnings and shows them on the model.
- Judge the quality of a model. The tools for this are the Clay and PBR shading modes, the wireframe overlay, the slice, and the rulers. You can also view the UV layout, the skeleton, and the animation.
- Prepare a model for 3D printing. The checks find thin walls, shallow relief, and overly tight gaps between moving pieces.
- Present the result. You can render the board as an image or as a video in which the models rotate.

## Main concepts

| Concept | Meaning |
|---|---|
| Board | A workspace without boundaries that holds model cards, images, and text notes. You zoom the board with the mouse wheel and pan it with the middle mouse button. |
| Model card | An area of the board that shows one 3D model in its own 3D space. You move a card with the left mouse button and orbit the model inside it with the right mouse button. |
| Card menu | All the options of one model: material, textures, view, animation. To open it, right-click the card. |
| Board menu | The background, grid, selection, sorting, and lighting of the whole board. To open it, right-click an empty area of the board. |
| Scene card | A card that shows several models in a shared 3D space. |
| Image card | An image placed on the board next to the models, for example concept art or a technical drawing. |
| Project | A saved board. It is either one file with links to the models, or a file or folder with copies of the models themselves and their textures. |

When you orbit the model in one card, the models in the other cards do not move.

The other terms are explained in the [Glossary](../reference/glossary.md).

## Model files are not changed

MeshGarage only reads model files and writes nothing to them. The application has no tools for editing a mesh. Material options, hidden objects, rulers, card names, and your other changes are stored on the board and in saved projects.

## Next steps

- [Install and start MeshGarage](install.md)
- [Your first board](first-board.md)
- [Interface](interface.md)

---

[Contents](../README.md) | [Install and start MeshGarage →](../getting-started/install.md)
