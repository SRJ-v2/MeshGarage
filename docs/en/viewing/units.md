**English** | [Русский](../../ru/viewing/units.md)

# Units and model size

A model file stores sizes as numbers. The number 1 can mean a millimeter, a centimeter, or a meter, depending on the format and on the program that saved the file. The units of length in which the sizes are given are called the units of the file. This page describes how to find out the units of a file, how they affect the size of the card, and how to correct them.

## Cards at real size

Right after import, the size of a card on the board matches the real size of its model. Models from different files therefore keep the correct sizes relative to one another: a bolt next to an engine looks small.

![Models of different real sizes on one board, each with a height ruler.](../img/viewing/units_real-size.webp)<br><sub>Models: [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain); [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden (Poly Haven, CC0)</sub>

You can change the size of any card. To return a resized card to its real size, click **Reset Card Size** in the **Model** panel of the card menu. To return many cards to their real size at once, click **Original Size** <img src="../img/icons/sort-original-size.webp" alt="Original Size button" height="22"> in the **Sort** panel. This panel is in the board menu and in the shared menu of the selection. See [Sort and arrange cards](../board/sort.md).

## Units stored in the file

| Format | Units in the file |
|---|---|
| FBX | Stored in the file, usually centimeters |
| glTF, GLB | Meters, as set by the format specification |
| USD | Stored in the file; centimeters if they are not set |
| 3MF | Stored in the file; millimeters if they are not set |
| STEP, IGES | Stored in the file |
| OBJ, STL, PLY | Not stored |

To find out the units of a file, hover over the word **Units** in the card menu and read the hint line. The **Size and Units** section of the **File Info** panel shows the same information together with the size of the model.

## Units row

The **Units** row is in the **Model** panel of the card menu. It has two modes.

- **3D Print**

  The model is measured in the units of its file. If the file stores no units, its sizes are read as millimeters, as in slicers. Lengths are shown in millimeters or meters. If the model comes out smaller than 1 mm or larger than 10 m, a warning appears under the row. Such a size usually means that the file was saved in other units.

- **CG**

  You select the units from a list. The **Auto** item takes the units from the file. With the other items, you set the units yourself: millimeters, centimeters, meters, inches, or feet. Next to each item, the list names the programs that use these units by default. With the **Custom** item, you can enter how many millimeters one unit of the file equals.

The choice of units does not change the mesh. It affects only what MeshGarage shows:

- The lengths on the size rulers and on the rulers of the **Measure** tool
- The sizes in the **File Info** panel
- The size of the card, until you change it by hand
- The size of the model inside a scene card
- The results of the 3D print checks, because their thresholds are set in millimeters
- The look of resin in Clay mode

In the shared menu of the selection, the **Units** row sets the units of all the selected cards.

## Units of models after import

The **Menu** > **Preferences** > **General** > **New Models** option defines the units in which a model is measured after import when its file stores no units. The option has three values: **3D Print (mm)**, **CG, Meters**, and **CG, Centimeters**. You can change the units of each card later. They are saved with the board.

## Up axis

Programs and formats differ in which axis points up. In Maya and glTF, the up axis is Y. In Blender, 3ds Max, and most STL files, it is Z. If a model lies on its back or on its side, a different axis points up in its file.

To stand the model upright, in the **Up Axis** row of the **Model** panel, select the axis that points up: **Y Up** or **Z Up**. Only the view of the model changes, and the file stays the same. This axis also defines what counts as height for the size rulers, the slice, and the 3D print tools.

## See also

- [Measure a model](measure.md)
- [Supported formats](../reference/formats.md)
- [3D print checks](../print/print-checks.md)

---

[← Measure a model](../viewing/measure.md) | [Contents](../README.md) | [Hide objects and explode a model →](../viewing/parts.md)
