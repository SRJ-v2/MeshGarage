**English** | [Русский](../../ru/scenes/scene-editor.md)

# Scene Editor

The Scene Editor shows one scene full screen. In it, you move, rotate, and scale the objects of the scene and place them on one another. You play their animation on a timeline. The editor only arranges objects: it does not change any mesh, and it writes nothing to the model files.

![The Scene Editor: the toolbar, the object list, the viewport with the gizmo, and the timeline.](../img/scenes/scene-editor_overview.webp)<br><sub>Models: Warrior and Wizard from [RPG Characters](https://quaternius.com/packs/rpgcharacters.html) by Quaternius (CC0)</sub>

| Number | Part | What it holds |
|---|---|---|
| 1 | Toolbar | The tools, the view options, and the button that returns to the board <img src="../img/icons/se-back.webp" alt="back to the board button" height="22">. |
| 2 | **Objects** list | The objects of the scene. An object with a skeleton also has a **Rig** branch <img src="../img/icons/kind-rig.webp" alt="Rig branch icon" height="22">. |
| 3 | Viewport | The scene with the floor grid and the gizmo of the selected object. |
| 4 | Timeline | The keyframes of the objects and the list of clips. The timeline appears if any object has animation clips. |

## Open and close the editor

- To open a scene, double-click its card, or hover over the card and press `N`.
- To open a single model that has animation, click **Open Scene** <img src="../img/icons/scene-open.webp" alt="Open Scene button" height="22"> in the **Animation** panel of its card menu. You can also hover over the card and press `N`.
- To return to the board, press `Esc` or click the first button of the toolbar <img src="../img/icons/se-back.webp" alt="back to the board button" height="22">. If you are dragging the gizmo or **Snap Surfaces** is on, `Esc` first cancels the action or turns off this tool.

## Move around the scene

| Action | How to do it |
|---|---|
| Orbit the view | Drag in the viewport with the right mouse button. |
| Orbit the view around the point under the cursor | Hold `Alt` and drag in the viewport with the left mouse button. |
| Pan the view | Drag in the viewport with the middle mouse button. |
| Zoom | Scroll the mouse wheel. The view zooms toward the point under the cursor. |
| Frame the selected object, or the whole scene if nothing is selected | Press `F`. |

## Move, rotate, and scale an object

1. Click the object in the viewport or its name in the **Objects** list.
2. On the toolbar, select a tool: **Move** <img src="../img/icons/se-move.webp" alt="Move button" height="22"> (`W`), **Rotate** <img src="../img/icons/se-rotate.webp" alt="Rotate button" height="22"> (`E`), or **Scale** <img src="../img/icons/se-scale.webp" alt="Scale button" height="22"> (`R`).
3. Drag the gizmo.

   To move, rotate, or scale the object in fixed steps, hold `Ctrl` while you drag.

Press `Ctrl+Z` to undo the last action and `Ctrl+Y` to redo it.

Two lists on the toolbar set how the gizmo behaves:

- **Local** / **World**

  The gizmo axes follow the axes of the object (**Local**) or of the scene (**World**).

- **Pivot: Object** / **Pivot: Contact**

  The point around which the object rotates and scales: its center, or the place where it touches another object.

Press `Q` to return to plain selection without the gizmo.

## Place one object on another

The **Snap Surfaces** tool places an object so that one of its surfaces lies flush against a surface of another object. A surface is the polygon that you click together with the adjoining polygons that face almost the same way. The slider next to the button of the tool sets the largest angle by which they may differ from the clicked polygon.

1. On the toolbar, click **Snap Surfaces** <img src="../img/icons/se-snap.webp" alt="Snap Surfaces button" height="22">, or press `S`.
2. Click a surface of the object that you want to move.
3. Click a surface of the object that you want to place it on.

   The first object moves, the two surfaces meet, and the tool turns off.

4. To place another object, press `S` again. To turn off the tool without moving anything, press `Esc`. If a surface is already selected, the first press only clears this selection, and the second press turns off the tool.

You can do the same without the tool. Hold `G` and press the left mouse button on a surface of the object that you want to move. Then drag to the surface that you want to place the object on.

## View options

| Option | Key | Result |
|---|---|---|
| <img src="../img/icons/se-grid.webp" alt="floor grid button" height="22"> Floor grid | `Shift+G` | Shows or hides the grid under the objects. |
| **Wireframe** | `4` | Shows only the edges of the objects. |
| **Shaded** | `5` | Shows the objects with shading. |
| **Shaded + Wireframe** | `6` | Shows the objects with shading and edges. |
| <img src="../img/icons/projection-perspective.webp" alt="perspective projection button" height="22"> Projection | `V` | Switches between perspective and orthographic projection. |
| <img src="../img/icons/menu-file-info.webp" alt="i button" height="22"> **File Info** | `I` | Shows or hides the **File Info** panel of the selected object. |

## Animation in the editor

The clips of all objects of the scene play at the same time, and each object can have its own clip.

![The Scene Editor timeline with the keyframes of the selected object.](../img/scenes/scene-editor_timeline.webp)

- Press `Space` to start or pause playback. Press `,` or `.` to step one frame back or one frame forward.
- To go to another place in the animation, click the timeline or drag along it with the left mouse button.
- While nothing is selected, the timeline shows the keyframes of all objects. When you select an object, only its keyframes remain. When you select one of its bones, only the keyframes of this bone remain. To clear the selection, click an empty area of the viewport.
- To change the clip of the selected object, select another clip in the list next to the object's name on the timeline. The `A` key switches to the next clip.

To show the bones, press `B`. Each press switches the viewport to the next view: the mesh, the mesh with bones, and the bones alone. You can rotate a bone by dragging it, as on a card. Press `Shift+B` to undo these rotations. See [Skeleton, weights, and blend shapes](../animation/rig.md).

## Editor keys

The board and the Scene Editor share the assignments of the keys `G`, `I`, `Space`, `,`, `.`, `A`, and `B`. If you change them in **Menu** > **Preferences** > **Keyboard**, the new keys also work in the Scene Editor. The other keys of the Scene Editor cannot be changed. For the full list, see [Keyboard and mouse](../reference/shortcuts.md).

## See also

- [Scene cards](scenes.md)
- [Attach a model to a scene](attach.md)
- [Play animation](../animation/playback.md)

---

[← Scene cards](../scenes/scenes.md) | [Contents](../README.md) | [Attach a model to a scene →](../scenes/attach.md)
