**English** | [Русский](../../ru/viewing/slice.md)

# Slice a model

The **Slice** option shows a model in cross-section. With a slice, you can look inside the model. You can check the wall thickness, examine the inner details, and see how the parts of the model fit into one another. The slice works in Clay, in PBR, and in the Normals view. A scene card cannot be sliced. The model file does not change.

![A chess rook in cross-section. With the Cap checkbox cleared, the inner side of the walls is visible (1). With the checkbox selected, a cap closes the cut (2).](../img/viewing/slice_cap.webp)

## Slice with a key and the mouse wheel

1. Hover over the card.
2. Hold `S` and scroll the mouse wheel.

   The slice plane moves through the model from top to bottom.

3. To move the plane in steps one fifth as large, hold `S+Alt` and scroll the mouse wheel.

You do not need to select the card for this. If the card is part of the selection, the slice moves in all the selected cards.

![The slice plane moves down through a miniature: the whole model (1) and three further positions of the slice (2-4).](../img/viewing/slice_wheel.webp)

## Slice from the card menu

1. Open the card menu.
2. In the **View** panel, turn on **Slice**.
3. Set the options of the slice.

- **Cap**

  Covers the cut of closed volumes with a flat cap, so the model looks solid. When the checkbox is cleared, you see the inner side of the walls.

- **Slice Axis**

  Sets the direction in which the slice plane moves. With **Horizontal**, the plane moves from top to bottom. With **Vertical**, the plane moves from right to left.

- **Fine Step**

  Makes each step of the mouse wheel one fifth as large.

- **Slice Depth**

  Sets the position of the slice plane as a percentage of the model size, from 0 to 100.

To remove the slice, turn off **Slice**. The card keeps the axis and the depth of the slice and uses them when you turn on **Slice** again.

## What the slice shows

- If the **Cap** checkbox is selected, a dark line outlines every surface that the plane crosses. If one part of the model lies inside another, each of the two parts has its own outline.
- If the **Cap** checkbox is cleared, the inner side of the walls is shown in a dark color.
- A surface without thickness, such as cloth or a sheet, has no cap, because it has no inner volume to close. Its cut is marked only with a line.
- On the part that is cut away, the edges that the **Wireframe Overlay** option shows are hidden too.

> [!NOTE]
> While the slice is on, the shadow from **RT Shadow** is not visible on the card.

## Tools on a sliced model

- The `H` key hides the object under the cursor, even when the cursor is over the cap of that object.
- With the **Measure** tool, you can place points on the visible part of a sliced model. If the **Cap** checkbox is selected, you can also place a point on the cap, for example to measure the thickness of a wall.

## See also

- [Measure a model](measure.md)
- [Hide objects and explode a model](parts.md)
- [3D print checks](../print/print-checks.md)

---

[← Clay, PBR, and the Normals view](../viewing/shading.md) | [Contents](../README.md) | [Measure a model →](../viewing/measure.md)
