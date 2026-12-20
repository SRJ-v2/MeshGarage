**English** | [Русский](../../ru/scenes/attach.md)

# Attach a model to a scene

On the board, you can place a model on another model without opening the Scene Editor. For example, put a hat on a head, a wheel on an axle, or a prop in a hand. The two cards become one scene card, and the model that you moved rests against the surface that you chose on the other model. The model files are not changed.

## Attach with two clicks

If you cannot see the surface that you need, for example the sole of a miniature, orbit the model first. To orbit it, drag across the card with the right mouse button.

1. Hold `G` and click a surface of the model that you want to move.

   The selected surface is highlighted in green. If it is not highlighted, turn off animation and the skeleton view on the card.

2. Release `G`.
3. Click a surface of the model on the other card.

To cancel after the first click, press `Esc`.

[![A click on the sole of a miniature and then on the top surface of a base: the miniature stands on the base, and the two cards become one scene.](../img/scenes/attach_clicks.webp)](../img/scenes/attach_clicks.mp4)

## Attach by dragging

1. Hold `G`.
2. Press the left mouse button on a surface of the model that you want to move.

   The surface under the cursor is highlighted in green.

3. Without releasing the button, move the cursor to the other card.

   A green line follows the cursor, and a frame marks the card that will take the model.

4. Release the mouse button over the surface on which you want the model to stand.

[![A green line is dragged from the sole of a miniature to the top surface of a base: the miniature stands on the base, and the two cards become one scene.](../img/scenes/attach_drag.webp)](../img/scenes/attach_drag.mp4)

## What you get

The result depends on the card that you attach the model to:

- If it is a model card, the two models form a new scene card. The scene takes the place, the size, and the view of the card that you attached the model to.
- If it is a scene card, the model is added to this scene. You cannot attach a scene card itself to another card.

## Adjust an object's position

Right after you attach a model, the gizmo of the Scene Editor appears on the card itself, and a small toolbar appears next to the card.

1. On the toolbar, select **Move** <img src="../img/icons/se-move.webp" alt="Move button" height="22"> (`W`), **Rotate** <img src="../img/icons/se-rotate.webp" alt="Rotate button" height="22"> (`E`), or **Scale** <img src="../img/icons/se-scale.webp" alt="Scale button" height="22"> (`R`).
2. Drag the gizmo.
3. To adjust the position of another object of the scene, click that object.
4. To finish, click **Done**, press `Esc`, or click the board outside the card.

To continue in the Scene Editor, click **Open Scene** <img src="../img/icons/scene-open.webp" alt="Open Scene button" height="22"> on the toolbar.

> [!NOTE]
> While this toolbar is shown, the `W`, `E`, and `R` keys select the gizmo tools on this card. They do not control the lighting of the board.

## Undo an attachment

Press `Ctrl+Z` on the board. The model returns to its own card. While the toolbar is still shown next to the card, `Ctrl+Z` first undoes what you did with the gizmo, one action with each press.

## See also

- [Scene cards](scenes.md)
- [Scene Editor](scene-editor.md)

---

[← Scene Editor](../scenes/scene-editor.md) | [Contents](../README.md) | [Cameras and lights of a file →](../animation/file-cameras-lights.md)
