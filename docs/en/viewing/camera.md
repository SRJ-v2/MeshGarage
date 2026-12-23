**English** | [Русский](../../ru/viewing/camera.md)

# Orbit, projection, and Turntable

You can orbit the model in a card and look at it from any side. The **Camera** option switches the projection between perspective and orthographic, and the **Turntable** option rotates the model continuously. The model always fills its card. To see the model larger, make the card larger or zoom in on the board.

## Orbit the model

- To orbit the model, drag across the card with the right mouse button.
- To orbit the model in steps of 45°, start orbiting, and then press and hold `Shift`. This way, you can look at the model exactly from the front, from the side, and from above.

> [!NOTE]
> If you press `Shift` before the right mouse button, you resize the card instead of orbiting the model.

The view of the model is saved with the board. Orbiting is not recorded in the undo history.

## Card size

You can change the size of a card on the board in two ways:

- Hold `Shift` and drag the card with the right mouse button. If you press the right mouse button first, the model turns, and the card keeps its size.
- Select the card and drag one of the corner brackets of the selection.

The model grows or shrinks together with the card. See [Move around the board](../board/navigate.md).

To make a card fill the screen without changing its size on the board, select the card and press `F`.

## Perspective and orthographic projection

In perspective projection, the model looks the way an eye or a lens sees it. Orthographic projection has no perspective distortion: parallel edges stay parallel, and you can compare proportions directly.

![Two rows of identical posts. In perspective (1), the far posts are smaller than the near ones. In orthographic projection (2), all the posts are the same size.](../img/viewing/camera_projection.webp)

You can switch the projection of one card in two ways:

- Open the card menu, and in the **View** panel, click the button <img src="../img/icons/projection-perspective.webp" alt="perspective projection button" height="22"> in the **Camera** row. The label next to the button shows the current projection: **Perspective** or **Ortho** <img src="../img/icons/projection-ortho.webp" alt="orthographic projection button" height="22">.
- Hover over the card and press `V`.

If the card is part of the selection, the `V` key switches all the selected cards.

To switch all cards on the board, right-click an empty area of the board, and in the **Selection** panel, click the button <img src="../img/icons/projection-perspective.webp" alt="perspective projection button" height="22"> in the **Camera** row. The **Mixed** label means that the cards have different projections. If you click the button in that case, all cards switch to orthographic projection.

When the projection changes, the model keeps its size on the card.

## Turntable

The **Turntable** option rotates the model continuously. Use it to check the silhouette and to show the model from all sides.

1. Open the card menu.
2. In the **View** panel, turn on **Turntable**.

   The model starts to rotate, and the **Speed** slider appears under the switch.

3. With the **Speed** slider, set the speed in degrees per second. At a value of 30, one full turn takes 12 seconds.

You can also turn on **Turntable** from the keyboard: hover over the card and press `Shift+Space`. If the card is part of the selection, the shortcut acts on all the selected cards.

[![A miniature of a warrior with a sword rotates on a card while the Turntable option is on.](../img/viewing/camera_turntable.webp)](../img/viewing/camera_turntable.mp4)

When you open a saved board, **Turntable** is off on every card. The speed is saved with the card.

## Related options

- The up axis of the model: see the **Up Axis** option on the [Units and model size](units.md) page.
- Cameras saved in an FBX file: see [Cameras and lights of a file](../animation/file-cameras-lights.md).
- A video in which every model makes a full turn: see [Render a video](../output/render-video.md).

## See also

- [Move around the board](../board/navigate.md)
- [Clay, PBR, and the Normals view](shading.md)
- [Keyboard and mouse](../reference/shortcuts.md)

---

[← Background, grid, and guides](../board/board-settings.md) | [Contents](../README.md) | [Clay, PBR, and the Normals view →](../viewing/shading.md)
