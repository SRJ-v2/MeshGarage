**English** | [Русский](../../ru/print/pieces-physics.md)

# Pieces and physics of print-in-place models

A print-in-place model is printed in a single run, and its pieces can move afterward. Flexi toys, chains, and hinges are made this way. The pieces stay movable only if the gaps between them are wide enough and do not close up during printing. MeshGarage finds the pieces, measures the gaps, and highlights the tight gaps. You can drag the pieces with the mouse to see how the model moves. The model file is not changed.

The tools are in the **3D Print** panel of the card menu. The panel is visible only when the menu is open for a single model card in Clay.

[![A flexi toy is lifted by its foot with the mouse: the links stretch out and pull the whole toy after them, and then it falls to the floor.](../img/print/pieces-physics_pull.webp)](../img/print/pieces-physics_pull.mp4)

## Check pieces and gaps

1. Select a model card and switch it to Clay.
2. Open the card menu and find the **3D Print** panel.

   After a few seconds, the panel shows how many separate pieces the model has and how many of them can move. Pieces that touch each other in the file move as one in MeshGarage. They will also print as one.

3. With the **Min Gap** slider, set the smallest gap that the printer prints without fusing the pieces: from 0.05 to 1 mm.
4. Read the result:

   - The **Tighter than Min Gap** row shows the number of pairs of pieces with a gap smaller than the **Min Gap** value. Such pieces might fuse during printing.
   - The **Touching in the file** row shows the number of pairs of pieces that touch each other in the file. Such pieces print as one.

5. To open the list of pairs, click the number. The list shows up to six pairs with the smallest gaps. Each row gives the numbers of the two pieces and the gap between them in millimeters. To see the place on the model, select the **Highlight Tight Gaps** checkbox and hover over the row.

## Highlight tight gaps

In the **3D Print** panel, select the **Highlight Tight Gaps** checkbox. Every place where the gap between two pieces is smaller than the **Min Gap** value is highlighted in red on the model. While physics is on, you see only dots at the narrowest places instead of the red areas.

![A flexi toy with tight gaps in its joints highlighted in red, and the 3D Print panel with the number of pieces and the gaps.](../img/print/pieces-physics_gaps.webp)

Tight gaps are inside the joints. To look into a joint, slice the model. See [Slice a model](../viewing/slice.md).

## Move the pieces

Before you turn on physics, check **Up Axis** in the **Model** panel: if the up axis is wrong, the model falls on its side. In many files made for printing, the Z axis points up.

1. In the **3D Print** panel, turn on **Physics**.

   The model drops onto the floor under gravity. A pale disc on the board shows the floor.

2. Drag a piece with the left mouse button.

   The piece follows the cursor and pulls the pieces that are linked to it. The model can leave its card: you can drag it across the whole board.

3. To drag pieces in another direction, orbit the model: drag across the card with the right mouse button.

   When you look from the side, moving the mouse up lifts the model. When you look from above, the model slides over the floor.

4. To return the model to its starting position, click **Reset**.
5. When you finish, turn off **Physics**.

## What physics shows

- Pieces that should move stay in place: they touch each other in the file, or the joint is locked.
- Pieces come off the model: the joint does not hold them, because the pin is too short or the socket is too open.
- A joint bends only up to a certain angle. This limit shows how flexible the model is.

Physics treats each piece as a rigid body of the shape stored in the file. The material does not bend, and the strength of a thin pin is not taken into account.

## Known limitations

- A model with more than 8 million triangles or more than 512 pieces is too large for the check and for physics.
- Physics works on model cards but not on scene cards.
- The highlights do not appear in rendered images. If physics is on, the model is rendered in its current pose.

## See also

- [3D print checks](print-checks.md)
- [Units and model size](../viewing/units.md)
- [Hide objects and explode a model](../viewing/parts.md)

---

[← 3D print checks](../print/print-checks.md) | [Contents](../README.md) | [Render an image →](../output/render-image.md)
