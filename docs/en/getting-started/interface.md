**English** | [Русский](../../ru/getting-started/interface.md)

# Interface

The MeshGarage interface consists of a title bar and the board, which takes up all the remaining space. The MeshGarage window has no standard Windows frame. In the screenshot, the card menu, the Outliner, and the **File Info** panel are open.

![MeshGarage, with numbers that mark the parts of the interface described on this page.](../img/getting-started/interface_main-window.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden (Poly Haven, CC0)</sub>

| Number | Part | Purpose |
|---|---|---|
| 1 | **Menu** button | Opens the main menu: projects, rendering, application settings. |
| 2 | Toolbar | The buttons **Outliner** <img src="../img/icons/toolbar-outliner.webp" alt="Outliner button" height="22">, **Text** <img src="../img/icons/toolbar-text.webp" alt="Text button" height="22">, and **Draw** <img src="../img/icons/toolbar-draw.webp" alt="Draw button" height="22">. |
| 3 | **?** button and window buttons | The **?** button <img src="../img/icons/title-help.webp" alt="? button" height="22"> opens the **About MeshGarage** window. The other buttons <img src="../img/icons/title-window-buttons.webp" alt="minimize, maximize, and close buttons" height="22"> minimize, maximize, and close the MeshGarage window. |
| 4 | Board | A workspace without boundaries that holds model cards, images, and text notes. |
| 5 | Model card | One 3D model in its own 3D space. |
| 6 | Card menu | The options of one model or of all the selected models. |
| 7 | Outliner | A list of the groups, models, images, and text notes on the board. |
| 8 | **File Info** panel | What the model file contains. |

## Title bar

- **Menu**

  Opens the main menu.

  - **Open Project or Model** opens a model, an image, an archive, or a project.
  - **Save File** saves the board to a `.meg` file with links to the model files.
  - **Save Sorted Project** saves the board together with copies of the models and textures, either to one project file or to a folder.
  - **Render** opens the render window, where you render an image or a video.
  - **Preferences** opens the application settings.
  - **Clear Cache** deletes the model cache from disk and removes the models from the board. See [Open models and other files](../board/open-files.md).

- **Outliner** <img src="../img/icons/toolbar-outliner.webp" alt="Outliner button" height="22">

  Shows or hides the Outliner. Key: `O`.

- **Text** <img src="../img/icons/toolbar-text.webp" alt="Text button" height="22">

  Turns the text tool on or off. This tool creates text notes. Key: `T`.

- **Draw** <img src="../img/icons/toolbar-draw.webp" alt="Draw button" height="22">

  Turns the drawing tool on or off. This tool draws marks: lines, arrows, and rectangles. Key: `D`. To choose a shape and a color, click and hold the button, or right-click it.

To move the MeshGarage window on the Windows desktop, drag it by the title bar. If the window is not maximized, you can also drag it by an empty area of the board with the right mouse button.

## Board and cards

The mouse wheel zooms the board, and the middle mouse button pans it. A model card shows one model. The left mouse button selects and moves a card, and the right mouse button orbits the model inside it. See [Move around the board](../board/navigate.md).

Besides model cards, the board holds scene cards, image cards, text notes, and marks. You can combine all of these into groups. A group has a frame and a name tab.

## Menus

Almost every option is in one of two menus:

- The card menu opens when you right-click a card.
- The board menu opens when you right-click an empty area of the board.

A menu consists of panels, for example **Model**, **Material**, and **View**. When you hover over an option, the hint line at the bottom of the menu shows its description and its key, if it has one. See [Card menu and board menu](../board/menus.md).

## Panels next to a card

Some information is shown in two panels next to a card: **File Info** and **Blend Shapes**. Both panels move together with their card. Only the **Blend Shapes** panel scales with the card. The **File Info** panel keeps its size. When a card becomes too small on the screen, its panels are hidden. Zoom in on the board, and they appear again.

## Outliner

The Outliner lists the groups, models, images, and text notes on the board. In the Outliner, you can select and hide cards, frame them, and unfold a model to see its parts: materials, objects, and the skeleton. See [Outliner](../board/outliner.md).

## About MeshGarage window

The **?** button <img src="../img/icons/title-help.webp" alt="? button" height="22"> opens the **About MeshGarage** window. This window shows the version of the application, the website address, and a contact email address. The **Third-Party Licenses** button shows the licenses of the open-source components. The **Add License File** button is described on the [License](../reference/license.md) page.

## Undo and redo

`Ctrl+Z` undoes the last change to the board, and `Ctrl+Y` or `Ctrl+Shift+Z` redoes it. MeshGarage keeps up to 100 undo steps. One drag, one move of a slider, one click, or one key press counts as one step.

Panning and zooming the board, orbiting a model in its card, changing the animation time, and loading or adjusting an HDRI map are not recorded in the undo history. The Scene Editor has its own undo history.

## See also

- [Keyboard and mouse](../reference/shortcuts.md)
- [Preferences](../reference/preferences.md)

---

[← Your first board](../getting-started/first-board.md) | [Contents](../README.md) | [What's new →](../getting-started/whats-new.md)
