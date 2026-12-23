**English** | [Русский](../../ru/board/board-settings.md)

# Background, grid, and guides

In the board menu, you set the look of the board: its background color, vignette, guides, grid, and the corner brackets of the selection. To open the board menu, right-click an empty area of the board.

![The board menu with the Background, Selection, Sort, and Light panels.](../img/board/board-settings_menu.webp)

## Background panel

- **Base Color**

  Sets the color of the board.

- **Vignette**

  Darkens the edges of the visible part of the board. The slider under the switch sets the strength of the darkening.

- **Guides**

  Shows guides: lines that divide the screen or the board into columns and rows, for example one column for each stage of the work.

  - **Vertical**, **Horizontal**: show the vertical and the horizontal lines.
  - **Columns**, **Rows**: set the number of columns and rows.
  - **Guide Color**, **Guide Thickness**: set the color and the thickness of the lines.
  - **Pin to Board**: pins the guides to the board so that they pan and zoom with it. If the checkbox is cleared, the guides stay still and divide the screen, not the board.

- **Grid**

  Shows a grid behind the cards.

  - **Type**: selects a grid of lines (**Lines**) or a grid of dots (**Dots**).
  - **Grid Size**: sets the grid spacing on the screen, in pixels. As you zoom in, the lines move apart and intermediate lines appear between them, so the grid does not become too sparse.
  - **Major Every**: makes every Nth line a major line. Major lines are thicker than the other lines, as on graph paper.
  - **Minor Color**, **Major Color**: set the colors of the minor and the major lines.
  - **Minor Opacity**, **Major Opacity**: set how visible the minor and the major lines are.
  - **Snap to Grid**: makes a card snap to the grid lines while you move it.

![The board with a grid of lines (1) and with a grid of dots (2).](../img/board/board-settings_grid.webp)

## Selection panel

- **Snap to Cards**

  Makes a card snap to the edges of nearby cards while you move it. This checkbox is cleared by default.

- **File Info**

  Shows the **File Info** panel on the board: the total number of models, vertices, and triangles, and the details of the selected card. See [File Info panel](../inspect/file-info.md).

- **Corner Brackets**

  Shows corner brackets around the selection. The next two options are visible only while this checkbox is selected.

- **Bracket Length**

  Sets the length of the corner brackets. At 100%, the brackets close into a frame.

- **Color**

  Sets the color of the corner brackets. The three swatches <img src="../img/icons/selection-color-swatches.webp" alt="three color swatches for the corner brackets" height="22"> give the default bright green, a dark green for light boards, and a custom color.

- **Camera** <img src="../img/icons/projection-perspective.webp" alt="perspective projection button" height="22">

  Switches all cards on the board between perspective and orthographic projection. After that, you can still switch each card separately. See [Orbit, projection, and Turntable](../viewing/camera.md).

## Other panels

- **Sort**: see [Sort and arrange cards](sort.md).
- **Light**: see [Studio lights](../light/studio-lights.md), [HDRI lighting](../light/hdri.md), and [AO Shadow and RT Shadow](../light/shadows.md).

## Reset

The **Reset Background** button at the bottom of the board menu returns the options of the **Background** and **Selection** panels to their default values. It also resets the **AO Shadow** option and the **Show on Cards** checkboxes in the **Light** panel. The projection of the cards does not change.

MeshGarage saves the board settings when you close the application. They are also saved in projects.

## See also

- [Card menu and board menu](menus.md)
- [Move around the board](navigate.md)

---

[← Text, marks, and images](../board/notes.md) | [Contents](../README.md) | [Orbit, projection, and Turntable →](../viewing/camera.md)
