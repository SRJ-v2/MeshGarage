**English** | [Русский](../../ru/viewing/measure.md)

# Measure a model

You can measure a model in two ways. The size rulers show the height, width, and depth of the whole model. The **Measure** tool measures the distance from one point to another on the surface of the model. All lengths are shown in the units that are set for the card in the **Units** row. See [Units and model size](units.md).

![A miniature with size rulers for its height, width, and depth (1), and a ruler between two points on a wrench (2).](../img/viewing/measure_rulers.webp)

## Measure the overall dimensions

1. Open the card menu.
2. In the **Model** panel, select the **H**, **W**, or **D** checkbox.

   A ruler appears along an edge of the bounding box of the model. The **H**, **W**, and **D** checkboxes turn on the rulers for height, width, and depth. The rulers are placed in 3D space and rotate with the model.

In the shared menu of the selection, these checkboxes act on all the selected cards.

## Measure between two marks

Each end of a size ruler has a green mark <img src="../img/icons/ruler-mark.webp" alt="green mark of a size ruler" height="22">.

1. Drag a mark along the ruler.

   While you drag the mark, the model shows the outline of its cross-section at the level of the mark.

2. Read the green label, which shows the distance between the marks.

For example, to find the height of a figure without its head, drag the upper mark of the height ruler down to the shoulders. Near an end of the ruler, the mark snaps to that end.

![The lowered upper mark of the height ruler, with the outline of the cross-section at the level of the mark and the distance between the marks.](../img/viewing/measure_marks.webp)

## Measure between two points

1. Press `M`, or open the card menu and, in the **View** panel, click **Measure (M)**.
2. Click the model to place the first point.
3. Click the model again to place the second point.

   A ruler appears between the points, with a label that shows the length.

4. Add more rulers the same way, or press `M` again to turn off the tool.

- To snap a point to the nearest vertex, hold `Ctrl` and click.
- To cancel a ruler after the first point, press `Esc`. A second press of `Esc` turns off the tool.
- To delete one ruler, click the number that shows its length while the tool is on.
- To delete all rulers on the card, click **Clear Rulers** in the **View** panel.

Rulers are saved with the board and appear in rendered images. On a small card, a label shrinks to a dot. To read the label, hover over the dot.

## Rulers in special cases

- Animated model. To place points, pause the clip. A ruler is attached to the surface: during playback, it moves with the surface, and its label shows the current length.
- Sliced model. You can place points only on the visible part of the model. If the **Cap** checkbox is selected, you can also place a point on the cap.
- Model with hidden objects. A click passes through the hidden objects, and the point is placed on the visible surface.
- Model with tens of millions of triangles. The `~` sign before a length means that the length is approximate.
- Scene card. The **Measure** tool does not work on it.

## See also

- [Units and model size](units.md)
- [Slice a model](slice.md)
- [File Info panel](../inspect/file-info.md)

---

[← Slice a model](../viewing/slice.md) | [Contents](../README.md) | [Units and model size →](../viewing/units.md)
