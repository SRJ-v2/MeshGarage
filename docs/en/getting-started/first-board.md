**English** | [Русский](../../ru/getting-started/first-board.md)

# Your first board

In this lesson, you open two models, look at them in different shading modes, move the lights, check a file, and save the board. The lesson takes about 15 minutes. You do not need any experience with MeshGarage.

![A model card on the board, with the File Info panel open next to it.](../img/getting-started/first-board_result.webp)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

## What you need

- MeshGarage, started with its default settings.
- Two model files. For the steps that involve textures, at least one of the models must have textures. A GLB file is suitable, and so is an FBX or OBJ file with a folder of textures next to it.

## 1. Open a model

1. Drag a model file from File Explorer onto the MeshGarage board.

   A card with the model appears on the board.

   ![A model card on the board right after the file is opened.](../img/getting-started/first-board_open.webp)<br><sub>Model: [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden (Poly Haven, CC0)</sub>

If texture files are stored next to the model, MeshGarage finds them and assigns them to the materials. Such a model opens with its textures, in PBR mode.

## 2. Move around the board

1. To zoom the board in or out, scroll the mouse wheel.
2. To pan the board, drag it with the middle mouse button.
3. Click the card.

   Green corner brackets appear around the card to show that it is selected.

4. Press `F`.

   The card fills the screen.

## 3. Orbit the model

1. Hover over the card.
2. Drag across the card with the right mouse button.

   The model turns.

3. Start orbiting the model again, and then press and hold `Shift`.

   While you hold `Shift`, the model turns in steps of 45°, so you can look at it directly from the front, the side, or the top.

The left mouse button moves a card across the board, and the right mouse button orbits the model inside the card.

## 4. Switch the shading mode

1. Click the card to select it.
2. Press `1`.

   The card switches to Clay mode. In this mode, one material without textures covers the whole model and brings out its shape and shading.

3. Press `2`.

   The card switches to PBR mode. In this mode, the model is shown with its materials and textures.

4. Press `3`.

   The Normals view turns on. It colors the surface by the direction of its normals, so shading errors appear as abrupt changes of color.

5. Press `2` to return to PBR mode.

![A chest in Clay mode (1), in PBR mode (2), and in the Normals view (3).](../img/getting-started/first-board_modes.webp)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

## 5. Move the lights

1. Hover over the card.
2. Hold `Q` and move the mouse.

   The key light follows the mouse. While you hold the key, the card shows the light and its direction.

3. To change the brightness of the light, keep holding `Q` and scroll the mouse wheel.
4. Release `Q`.

To move the fill light, hold `W` instead of `Q`. To move the rim light, hold `E`. The whole board shares one set of lights, so all cards are lit the same way.

## 6. Open the card menu

1. Right-click the card.

   The card menu opens. Its panels hold the options of this model.

2. In the **View** panel, turn on **Wireframe Overlay**.

   The edges of the mesh appear over the model.

   ![The card menu with the Wireframe Overlay option turned on, and the edges of the mesh visible over the model.](../img/getting-started/first-board_card-menu.webp)<br><sub>Model: Warrior from [RPG Characters](https://quaternius.com/packs/rpgcharacters.html) by Quaternius (CC0)</sub>

3. Hover over any option.

   The hint line at the bottom of the menu shows a description of the option and its key, if it has one.

4. Turn off **Wireframe Overlay**, and then click an empty area of the board to close the menu.

## 7. Check the file

1. Hover over the card and press `I`.

   The **File Info** panel opens next to the card. It shows the file format, the polygon count, the size of the model, and its materials and textures.

2. In the **Mesh Analysis** section, click **Check Mesh**.

   When the check finishes, the section lists the mesh errors and warnings, or shows a message that no errors were found.

3. If the section shows a list, hover over any name in it.

   The places where this error or warning was found are highlighted on the model.

   ![The File Info panel next to the card. The places found by Check Mesh are highlighted on the model, and a tooltip shows an example of the error.](../img/getting-started/first-board_file-info.webp)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

4. To close the panel, hover over the card again and press `I`.

## 8. Add a second model

1. Drag the second model file onto an empty area of the board.

   A second card appears on the board. The size of a card matches the real size of its model, so one card can be much larger than the other.

2. Click an empty area of the board to clear the selection, and then press `F`.

   Both cards fit on the screen.

3. Drag with the left mouse button across an empty area of the board so that the marquee touches both cards.
4. Right-click one of the selected cards.

   The shared menu of the selection opens. A change that you make in this menu applies to all the selected cards.

5. In the header of the **Material** panel, select **Clay**.

   Both models switch to Clay mode.

## 9. Save the board

1. Click **Menu**, and then select **Save File**.
2. Type a file name and save the file.

MeshGarage saves the board to a `.meg` file. This file stores the positions of the cards, all the settings, and links to the model files.

## What you have learned

- How to open models by dragging files onto the board.
- How to zoom and pan the board, and how to frame cards with `F`.
- How to orbit a model and switch between Clay mode, PBR mode, and the Normals view.
- How to move the lights of the board with `Q`, `W`, and `E`.
- How to open the card menu, read the hints, and check a file in the **File Info** panel.
- How to change the options of several cards at once and save the board.

## Next steps

- [Interface](interface.md)
- [Open models and other files](../board/open-files.md)
- [Check a mesh](../inspect/mesh-analysis.md)
- [Save a sorted project](../output/sorted-project.md)

---

[← Install and start MeshGarage](../getting-started/install.md) | [Contents](../README.md) | [Interface →](../getting-started/interface.md)
