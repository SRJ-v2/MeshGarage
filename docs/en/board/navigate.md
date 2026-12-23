**English** | [Русский](../../ru/board/navigate.md)

# Move around the board

This page shows how to move around the board and how to select, move, copy, and delete cards, text notes, and marks.

## Zoom and pan the board

| Action | How to do it |
|---|---|
| Zoom | Scroll the mouse wheel. The board zooms around the cursor. |
| Pan the board | Drag the board with the middle mouse button. |
| Frame the selection | Press `F`. If nothing is selected, `F` frames everything on the board. |

The board holds models of any size. A bridge 400 meters long and a screw a few millimeters long fit on it side by side at their real sizes.

## Select cards

| Action | How to do it |
|---|---|
| Select one card | Click it. |
| Add a card to the selection or remove it from the selection | Hold `Ctrl` and click the card. |
| Select with a marquee | Drag with the left mouse button across an empty area of the board. Every card that the marquee touches is selected. |
| Clear the selection | Click an empty area of the board. |

You select text notes and marks in the same way as cards. Green corner brackets appear around a selected model card or scene card, and around a selection of several cards. You can change how the brackets look. See [Background, grid, and guides](board-settings.md).

![Three selected cards, with corner brackets around the whole selection.](../img/board/navigate_selection.webp)

## Move, copy, and delete cards

| Action | How to do it |
|---|---|
| Move | Drag the card with the left mouse button. The whole selection moves with it. |
| Copy | Hold `Alt` and drag a model card, a scene card, a text note, or a mark with the left mouse button. The copy follows the cursor. Image cards cannot be copied this way. |
| Delete | Select the card and press `Delete`. |

A deleted card disappears from the board, but the model file stays on disk.

## Resize a card

You can change the size of a card on the board in two ways:

- Hold `Shift` and drag the card with the right mouse button. If you press the right mouse button first, the model turns, and the card keeps its size.
- Select a model card or a scene card, and then drag one of the corner brackets. The opposite corner stays in place.

If several cards are selected, dragging a corner bracket scales the whole selection. Text notes in the selection scale together with their font.

To return a model card to its real size, click **Reset Card Size** in the **Model** panel of the card menu. The button is visible only while the card is not at its real size.

## Snapping

- **Snap to Cards**

  A card that you move snaps to the edges of nearby cards and stops flush against them or in line with them. This checkbox is cleared by default. It is in the board menu, in the **Selection** panel.

- **Snap to Grid**

  A card that you move snaps to the grid lines of the board. Snapping works while the grid is turned on. This checkbox is in the board menu, in the **Background** panel, in the **Grid** section.

If both checkboxes are selected and another card is nearby, the card that you move snaps to that card, not to the grid.

## Undo

`Ctrl+Z` undoes the last change to the board, and `Ctrl+Y` or `Ctrl+Shift+Z` redoes it. Panning and zooming the board and orbiting a model in its card are not recorded in the undo history.

## See also

- [Group cards](groups.md)
- [Sort and arrange cards](sort.md)
- [Orbit, projection, and Turntable](../viewing/camera.md)
- [Keyboard and mouse](../reference/shortcuts.md)

---

[← Open models and other files](../board/open-files.md) | [Contents](../README.md) | [Card menu and board menu →](../board/menus.md)
