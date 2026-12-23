**English** | [Русский](../../ru/reference/shortcuts.md)

# Keyboard and mouse

This page lists the default keyboard shortcuts and mouse actions. Most keys act on the card under the cursor, so you do not need to select the card first. If that card is part of the selection, the key acts on the whole selection. The keys `1`, `2`, `3`, `[`, and `]` act only on selected cards.

Some table rows pair a key with a mouse action, for example "`Ctrl` and click with the left mouse button" or "`S` and scroll the wheel." Hold the key during the mouse action.

To reassign a key that the tables mark "Yes," select **Menu** > **Preferences** and open the **Keyboard** page. Modifier keys and mouse buttons are assigned on the **Mouse** page. See [Preferences](preferences.md).

MeshGarage recognizes keys by their position on a US keyboard, whatever the input language is. On other keyboards, some of these keys have different labels. On a German keyboard, Y and Z are swapped: for `Ctrl+Z`, press Ctrl and the key labeled Y. The keys for `[` and `]` are labeled Ü and + there. On a Japanese keyboard, the keys for `[` and `]` are labeled @ and [.

## Mouse

| Mouse action | Result |
|---|---|
| Scroll the wheel | Zooms the board |
| Drag with the middle mouse button | Pans the board |
| Click with the left mouse button | Selects a card |
| `Ctrl` and click with the left mouse button | Adds the card to the selection or removes it from the selection |
| Drag a card with the left mouse button | Moves the card |
| Drag on an empty area of the board with the left mouse button | Selects with a marquee |
| `Alt` and drag with the left mouse button | Copies a model card, a scene card, a text note, or a mark |
| `Alt` and click an image card with the left mouse button | Changes the caption of the image: file name and resolution, file name only, resolution only, or no caption |
| Drag on a card with the right mouse button | Orbits the model in the card |
| Drag on a card with the right mouse button, then `Shift` | Orbits the model in 45° steps |
| `Shift`, then drag on a card with the right mouse button | Resizes the card |
| `Shift` and drag with the left mouse button | Rotates the HDRI map |
| Right-click a card | Opens the card menu |
| Right-click an empty area of the board | Opens the board menu |
| Drag on an empty area of the board with the right mouse button | Moves the MeshGarage window across the desktop; if the window is maximized, pans the board |
| Double-click an empty area of the board with the left mouse button | Opens the file dialog |
| `Ctrl` and scroll the wheel over a menu, panel, or window of the application | Makes that whole menu, panel, or window larger or smaller, together with its text |

In the two actions that combine the right mouse button with `Shift`, the order matters. If you hold `Shift` from the start of the drag, the card changes size. If you press and hold `Shift` after the drag has started, the model turns in steps.

## Board and cards

| Key | Action | Can be changed |
|---|---|---|
| `F` | Frames the selection; if nothing is selected, frames everything on the board | Yes |
| `O` | Shows or hides the Outliner | Yes |
| `Delete` | Deletes the selected cards, text notes, and marks | Yes |
| `T` | Turns the **Text** tool on or off | Yes |
| `D` | Turns the **Draw** tool on or off | Yes |
| `G` | Attaches a model to a scene: hold the key and drag from one surface to the other | Yes |
| `Ctrl+Z` | Undoes the last change to the board | No |
| `Ctrl+Y`, `Ctrl+Shift+Z` | Redoes the change that was undone | No |
| `Ctrl+G` | Groups the selection | No |
| `Shift+G` | Ungroups the selection | No |
| `Ctrl+V` | Pastes text from the clipboard as a text note | No |
| `Esc` | Turns off the **Measure**, **Text**, or **Draw** tool | No |

## Lights

| Key | Action | Can be changed |
|---|---|---|
| `Q` | Sets the direction of the key light: hold the key and move the mouse | Yes |
| `W` | Sets the direction of the fill light: hold the key and move the mouse | Yes |
| `E` | Sets the direction of the rim light: hold the key and move the mouse | Yes |
| `Q`, `W`, or `E` and scroll the wheel | Changes the brightness of a light: hold the key of that light and scroll the mouse wheel | No |
| `R` | Rotates the HDRI map: hold the key and move the mouse left or right | Yes |

## Material

| Key | Action | Can be changed |
|---|---|---|
| `1` | Switches to Clay mode | Yes |
| `2` | Switches to PBR mode | Yes |
| `3` | Switches to the Normals view | Yes |
| `[` | Decreases the gloss | Yes |
| `]` | Increases the gloss | Yes |
| `K` | Opens the material under the cursor in the card menu if the model has several materials | Yes |

## View tools

| Key | Action | Can be changed |
|---|---|---|
| `S` and scroll the wheel | Turns on the slice and moves its plane: hold the key and scroll the mouse wheel | Yes |
| `S+Alt` and scroll the wheel | Moves the slice plane in steps that are one fifth of the normal size: hold both keys and scroll the mouse wheel | No |
| `H` | Hides the object under the cursor; over the icon of a light, turns off this light; over a menu, hides the panel under the cursor | Yes |
| `Ctrl+H` | Hides every object of the model except the one under the cursor | No |
| `Shift+H` | Shows all hidden objects of the card and turns on all lights of its file; over a menu, shows all hidden panels | No |
| `M` | Turns the **Measure** tool on or off | Yes |
| `V` | Switches between perspective and orthographic projection | Yes |
| `U` | Shows or hides the texture nodes and UV nodes of the card | Yes |
| `I` | Shows or hides the **File Info** panel of the card; over an empty area of the board, shows or hides the **File Info** panel of the board | Yes |
| `L` | Over a menu, locks or unlocks the layout of its panels | Yes |

## Animation

| Key | Action | Can be changed |
|---|---|---|
| `Space` | Starts or pauses playback | Yes |
| `Shift+Space` | Turns the continuous rotation of the model (**Turntable**) on or off | No |
| `A` | Switches to the next clip | Yes |
| `,` | Shows the previous frame | Yes |
| `.` | Shows the next frame | Yes |
| `B` | Shows the skeleton or the mesh | Yes |
| `Shift+B` | Resets the bone rotations and the blend shape weights that you set by hand | No |
| `J` | Shows or hides the **Blend Shapes** panel | Yes |
| `N` | Opens the card in the Scene Editor if it is a scene card or its model has animation | Yes |

The following combinations change together with their base key: `Shift+Space`, `Shift+B`, `Shift+H`, `Ctrl+H`, `S+Alt`, and the light keys with the mouse wheel. If you assign another key in place of `Space`, `Shift` with the new key turns the rotation on and off.

## Scene Editor

The board and the Scene Editor share the assignments of the keys `G`, `I`, `Space`, `,`, `.`, `A`, and `B`. If you change them on the **Keyboard** page, the new keys also work in the Scene Editor. The other keys of the Scene Editor cannot be changed.

| Key | Action |
|---|---|
| `Q` | Turns on selection without a gizmo |
| `W` | Turns on the **Move** tool |
| `E` | Turns on the **Rotate** tool |
| `R` | Turns on the **Scale** tool |
| `S` | Turns on the **Snap Surfaces** tool |
| `G` and drag with the left mouse button | Places an object on the surface of another object: hold the key and drag from one surface to the other |
| `F` | Frames the selected object; if nothing is selected, frames the whole scene |
| `Shift+G` | Shows or hides the floor grid |
| `4` | Shows only the edges |
| `5` | Shows the objects with shading |
| `6` | Shows the objects with shading and edges |
| `V` | Switches between perspective and orthographic projection |
| `I` | Shows or hides the **File Info** panel of the selected object |
| `Alt` and drag with the left mouse button | Orbits the view around the point under the cursor |
| `Space` | Starts or pauses playback |
| `,` and `.` | Show the previous frame and the next frame |
| `A` | Switches to the next clip |
| `B` | Cycles through the mesh, the mesh with bones, and the bones alone |
| `Shift+B` | Resets the bone rotations that you made by hand |
| `Ctrl+Z` | Undoes the last action |
| `Ctrl+Y`, `Ctrl+Shift+Z` | Redoes the action that was undone |
| `Esc` | Cancels the action in progress or turns off the **Snap Surfaces** tool; otherwise, returns to the board |

## Sliders, lists, and color swatches

- To change the value of a slider in steps, scroll the mouse wheel over the slider. You do not need to click the slider first.
- To step through the items of a list, scroll the mouse wheel over the closed list.
- To change the brightness of a color, scroll the mouse wheel over its color swatch. To change the saturation, hold the right mouse button while you scroll.

## See also

- [Preferences](preferences.md)
- [Move around the board](../board/navigate.md)
- [Scene Editor](../scenes/scene-editor.md)

---

[← Preferences](../reference/preferences.md) | [Contents](../README.md) | [Supported formats →](../reference/formats.md)
