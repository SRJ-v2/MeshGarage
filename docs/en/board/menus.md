**English** | [Русский](../../ru/board/menus.md)

# Card menu and board menu

Almost all the options of MeshGarage are in two menus: the card menu and the board menu. This page describes how these menus are organized and how to remove panels that you do not need, pin a menu, move it, and resize it.

| Menu | How to open | What it contains |
|---|---|---|
| Card menu | Right-click the card. | The options of this model: size and units, material, textures, viewing tools, animation. |
| Shared menu of the selection | Right-click one of several selected cards. | The options that all the selected models have in common. A change applies to all of these models. |
| Board menu | Right-click an empty area of the board. | The background, grid, selection, sorting, and lighting of the board. |

![The card menu, with numbers that mark the parts of the menu described on this page.](../img/board/menus_card-menu.webp)

1. The header with the name of the model.
2. The header buttons.
3. The panels.
4. The hint line.
5. The buttons at the bottom of the menu.

## Panels and menu contents

A menu consists of panels, for example **Model**, **Material**, **Textures**, and **View**. The panels arrange themselves in one or more columns to fit the size of the menu. In the shared menu of the selection, the **Model** panel is named **Models**.

- To fold or unfold a panel, click its header.
- To remove a panel from the menu, click the eye <img src="../img/icons/panel-eye.webp" alt="eye in the panel header" height="22"> at the end of the panel header, or hover over the panel and press `H`. The panel disappears from all menus of this type.
- To bring back all the hidden panels, hover over the menu and press `Shift+H`.

## Header buttons

| Button | Action |
|---|---|
| <img src="../img/icons/menu-file-info.webp" alt="i button" height="22"> **i** | Shows or hides the **File Info** panel next to the card. |
| <img src="../img/icons/menu-lock.webp" alt="padlock" height="22"> Padlock | Locks the current layout of the panels so that the columns do not change when you resize the menu. Key: `L`. The key works while the cursor is over the menu. |
| <img src="../img/icons/menu-pin.webp" alt="pin" height="22"> Pin | Pins the menu so that it stays open while you work on the board. |
| <img src="../img/icons/menu-follow-selection.webp" alt="cube in corner brackets" height="22"> Cube in corner brackets | Appears on a pinned menu. While this button is on, the menu follows the selection: it shows the options of whichever model is selected on the board, or the shared options of several selected cards. If nothing is selected, the menu stays empty. |
| <img src="../img/icons/menu-hidden-panels.webp" alt="eye with a number" height="22"> Eye with a number | Appears when some panels are hidden, and opens a list of them. To bring a panel back, click its name in the list. To bring all of them back, click **Show All**. |

## Hints

Hover over an option, and the hint line at the bottom of the menu shows a description of the option and its key, if it has one. The options have no tooltips.

![The hint line in the card menu, with the cursor over the Slice option.](../img/board/menus_hint.webp)

## Buttons at the bottom of the menu

- The card menu has the **Delete Card** button. In the shared menu of the selection, this button shows the number of cards, for example **Delete 3 Cards**, and deletes them all.
- In the board menu, the **Reset Background** button returns the board settings to their default values. The **Reset Global Lighting** button resets the lights and removes the HDRI map. See [Background, grid, and guides](board-settings.md).

## Move and resize a menu

- To move a menu, drag it by its header.
- To resize a menu, drag an edge or a corner of the menu. The size of a card menu is saved, so the menu opens at the same size the next time.
- To close a menu that is not pinned, click the board.
- To scale one whole menu up or down, font and contents included, hover over it, hold `Ctrl`, and scroll the mouse wheel. The Outliner, the **File Info** panels, and the windows of the application, for example **Preferences**, scale in the same way.

The **Interface Size** slider (**Menu** > **Preferences** > **General**) sets one size for all the menus, panels, and windows of the application. It also discards the sizes that you set for each of them separately.

## Sliders, colors, and lists

- To move a slider to the next notch, scroll the mouse wheel over the slider. To enter a number, click the value.
- To change the brightness of a color, scroll the mouse wheel over the color swatch <img src="../img/icons/color-swatch.webp" alt="color swatch" height="22">. If you hold the right mouse button while you scroll, the wheel changes the saturation. To open the color picker, click the swatch.
- To step through the items of a list without opening it, scroll the mouse wheel over the list.

## See also

- [Interface](../getting-started/interface.md)
- [Preferences](../reference/preferences.md)

---

[← Move around the board](../board/navigate.md) | [Contents](../README.md) | [Outliner →](../board/outliner.md)
