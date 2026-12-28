**English** | [Русский](../../ru/scenes/scenes.md)

# Scene cards

A scene card shows several models together in one 3D space: a character with its props, an assembled set of parts, or furniture in a room. You build a scene from cards that are already on the board, and at any time you can split it back into the same cards. The model files are not changed: the position, rotation, and scale of each object are stored in the scene.

![A scene card with five objects on a floor grid: an armchair, a wooden crate, a lantern, a toolbox, and a radio.](../img/scenes/scenes_card.webp)

A model file can also store a scene: an FBX file can contain cameras and lights. Such a file opens as a regular model card. Its card menu has a **Scene** panel with the views from the cameras of the file and with the lights of the file. See [Cameras and lights of a file](../animation/file-cameras-lights.md).

## Merge cards into a scene

1. Select two or more model cards.
2. Right-click one of them to open the shared menu of the selection.
3. At the top of the menu, click **Merge into Scene** <img src="../img/icons/scene-merge.webp" alt="Merge into Scene button" height="22">.

   The cards become one scene card, and each model becomes an object of this scene. The objects are placed side by side on the floor at their real sizes.

A card whose model is still being imported cannot join a scene. Wait until the model appears. If the selection includes a scene card, **Merge into Scene** is unavailable. To add a model to an existing scene, attach it on the board.

To arrange the objects, open the scene in the [Scene Editor](scene-editor.md). You can also place a model on another model directly on the board. See [Attach a model to a scene](attach.md).

## Work with a scene card

A scene card behaves like a model card. You can move it, add it to a group, and render it. You resize a scene card the same way as a model card. To orbit the scene, drag across the card with the right mouse button.

- To open the Scene Editor, double-click the card, or hover over the card and press `N`.
- To hide one object, click the eye <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> next to its name in the Outliner. The Outliner lists the objects under the scene card.

## Scene card menu

- **Scene**

  Shows the number of objects. **Open Scene** <img src="../img/icons/scene-open.webp" alt="Open Scene button" height="22"> opens the Scene Editor. **Split Scene** <img src="../img/icons/scene-split.webp" alt="Split Scene button" height="22"> turns each object back into a separate card. **Show Grid** shows or hides the floor grid under the objects.

- **Material**

  The **Clay** / **PBR** switch applies to the whole scene. In Clay, each object has its own block with its Clay material. The **All Objects** block changes the material of all objects at once. In PBR, each object is shown with its own materials and textures.

- **Textures**

  The panel is visible in PBR. Select an object in the **Object** list, and then work with its table of materials and maps as on a model card. See [Textures and slots](../materials/textures.md).

- **View**

  The **Camera** <img src="../img/icons/projection-perspective.webp" alt="perspective projection button" height="22">, **Turntable**, and **Wireframe Overlay** options and the **Reset Camera** button. This button returns the scene to its original view.

## Split a scene

1. Open the card menu of the scene.
2. In the **Scene** panel, click **Split Scene** <img src="../img/icons/scene-split.webp" alt="Split Scene button" height="22">.

   Each object becomes a separate card again. Materials and textures that you changed in the scene are kept. The position, rotation, and scale that you set in the scene are lost.

## Scenes in projects and renders

- A project saves a scene together with its objects and their positions.
- A sorted project stores copies of the files of each object. If the scene card is in a group, its objects go into the folder of that group. Otherwise, they are sorted by the same rules as models outside groups. See [Save a sorted project](../output/sorted-project.md).
- A scene card is rendered together with the other cards, but at any quality it looks the same as on the board. See [Render an image](../output/render-image.md).

## Known limitations

- Scene cards have no **RT Shadow** option.
- You cannot start or pause animation on a scene card. Do that in the Scene Editor. If you close the editor during playback, the card keeps playing the animation.
- Changes to the objects of a scene are not recorded in the undo history of the board. The Scene Editor has its own undo history.

## See also

- [Scene Editor](scene-editor.md)
- [Attach a model to a scene](attach.md)
- [Group cards](../board/groups.md)

---

[← Add animation files](../animation/animation-files.md) | [Contents](../README.md) | [Scene Editor →](../scenes/scene-editor.md)
