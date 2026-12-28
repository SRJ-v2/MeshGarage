**English** | [Русский](../../ru/print/print-checks.md)

# 3D print checks

The checks show which areas of a model will fail in printing or casting: walls that are too thin and relief that is too shallow. MeshGarage measures the wall thickness and the relief height on the model and highlights the problem areas. The checks only measure: the model file is not changed.

The checks are in the **3D Print** panel of the card menu. The panel is visible only when the menu is open for a single model card in Clay.

![A bat made for 3D printing, with thin walls highlighted in red and shallow relief highlighted in orange, and the 3D Print panel with the result of the checks.](../img/print/print-checks_marks.webp)

## Run the checks

The checks need the real size of the model. If the model looks too large or too small on the board, set its units first. See [Units and model size](../viewing/units.md).

1. Select a model card and switch it to Clay.
2. Open the card menu.
3. In the **3D Print** panel, turn on **Thin Walls**, **Shallow Relief**, or both.

   After a few seconds, the problem areas are highlighted on the model, and the panel reports what the checks found.

4. Orbit the model and examine the highlighted areas.

Fix these areas in a 3D editor, then open the model again and repeat the checks. If everything is in order, **No problems found** appears under each check.

![The same model before it was corrected, with highlighted areas, and after it was corrected in a 3D editor, without them.](../img/print/print-checks_fixed.webp)

## Thin walls

- **Thin Walls**

  Highlights in red every wall that is no thicker than the **Min Wall** value.

- **Min Wall**

  The thinnest wall that the printer can print: from 0.05 to 5 mm. Enter a value or select the preset for your printing method.

| Preset | Min Wall |
|---|---|
| **Resin Print** | 0.2 mm |
| **Lost-Wax Casting** | 0.6 mm |
| **FDM Print** | 0.8 mm |
| **Pewter Casting** | 1.5 mm |

The same check finds thin pins, spikes, and blade edges.

## Shallow relief

- **Shallow Relief**

  Highlights in orange the relief details whose height or depth is less than the **Min Relief** value: engraving, embossing, and small bumps and recesses. Relief shallower than a quarter of this value is treated as surface texture and is not highlighted.

- **Min Relief**

  The smallest height of a raised detail, or depth of a recess, at which the relief is still visible after printing: from 0.02 to 3 mm.

| Preset | Min Relief |
|---|---|
| **Resin Print** | 0.15 mm |
| **Painted Miniature** | 0.2 mm |
| **Lost-Wax Casting** | 0.4 mm |
| **FDM Print** | 0.5 mm |
| **Silicone Mold Casting** | 1 mm |

The preset values come from the guidelines of printer manufacturers and print services, except for **Painted Miniature**, which is an estimate. The hint for each preset names its source. Check the values against the guidelines for your own printer or service.

## Check at another print height

Models are often printed at a size other than the one stored in the file. To check a model at the size at which it will be printed, set the print height.

1. In the **3D Print** panel, turn on **Thin Walls**, **Shallow Relief**, or both, and then select the **Check at Print Height** checkbox.
2. With the **Print Height** slider, set the height of the finished print: from 5 mm to 2 m.

   The height is measured along the axis that is set as the up axis on the card. The panel shows the height of the model in the file while the **Check at Print Height** checkbox is cleared.

The highlights now show what will be too thin or too shallow at this size.

## Read the result

- For each check, the panel shows what share of the surface is highlighted. For walls, the panel also shows the thickness of the thinnest wall in millimeters.
- The **No problems found** row under a check means that this check found nothing.
- The areas are highlighted only on a static model. A model in an animation pose and a rendered image show no highlights.

## Known limitations

- Models with more than 40 million triangles are not checked.
- The checks measure the mesh. They do not replace a slicer or a check by a print service: supports, model orientation, and material are not taken into account.

## See also

- [Pieces and physics of print-in-place models](pieces-physics.md)
- [Slice a model](../viewing/slice.md)
- [Measure a model](../viewing/measure.md)

---

[← Cameras and lights of a file](../animation/file-cameras-lights.md) | [Contents](../README.md) | [Pieces and physics of print-in-place models →](../print/pieces-physics.md)
