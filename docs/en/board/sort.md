**English** | [Русский](../../ru/board/sort.md)

# Sort and arrange cards

The **Sort** panel resizes cards and lines them up in rows. The panel appears in two menus:

- In the board menu, the panel acts on all model cards and scene cards.
- In the shared menu of the selection, the panel acts on the selected model cards and scene cards.

Image cards and text notes stay where they are unless they belong to a group.

The buttons of the panel show icons instead of names. When you hover over a button, the hint line of the menu shows the name of the button and what the button does.

![The Sort panel in the board menu, with numbers on the buttons that this page describes.](../img/board/sort_panel.webp)

## Sizes and arrangement

- **Same Size** (1) <img src="../img/icons/sort-same-size.webp" alt="Same Size button" height="22">

  Makes all cards the same size. Each card is resized about its center, so the cards stay where they are.

- **Original Size** (2) <img src="../img/icons/sort-original-size.webp" alt="Original Size button" height="22">

  Returns each card to the size that matches the real size of its model.

- **Arrange to Window** (3) <img src="../img/icons/sort-arrange.webp" alt="Arrange to Window button" height="22">

  Packs the cards tightly into one block in the shape of the visible part of the board. The sizes of the cards do not change.

## Sorting into rows

The buttons under the **Sort By** label line up the cards in rows.

| Button | Order |
|---|---|
| <img src="../img/icons/sort-format.webp" alt="Format button" height="22"> **Format** (4) | Separate rows for each file format: FBX, OBJ, STL, and others. |
| <img src="../img/icons/sort-type.webp" alt="Type button" height="22"> **Type** (5) | Models that have a UV layout, their own normals, or textures are placed in separate rows from models that have none of these. Scenes are placed in separate rows as well. |
| <img src="../img/icons/sort-polycount.webp" alt="Polycount button" height="22"> **Polycount** (6) | By triangle count, from the lowest to the highest. |
| <img src="../img/icons/sort-real-size.webp" alt="Real Size button" height="22"> **Real Size** (7) | By the real size of the models, from the smallest to the largest. |
| <img src="../img/icons/sort-name.webp" alt="Name button" height="22"> **Name** (8) | By name, from A to Z. Numbers in names are compared by value. |

The hint for the **Type** button calls the two types of models Game Ready and Highpoly. The Highpoly type covers models that have no UV layout, no normals in the file, and no textures, such as sculpts, scans, and STL files. All CAD models are also of this type.

To reverse the order, click the same button again. The icon on a button shows the order that the next click gives. For example, the arrow on the **Name** button points from A to Z <img src="../img/icons/sort-name.webp" alt="from A to Z" height="22">, and after a click it points from Z to A <img src="../img/icons/sort-name-reversed.webp" alt="from Z to A" height="22">.

![Model cards in five formats before sorting by format (1) and after it (2).](../img/board/sort_by-format.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden (Poly Haven, CC0); Warrior, Wizard, and Ranger from [RPG Characters](https://quaternius.com/packs/rpgcharacters.html) by Quaternius (CC0); [MBE PMI test case models](https://www.nist.gov/ctl/smart-connected-systems-division/smart-connected-manufacturing-systems-group/mbe-pmi-0) from the National Institute of Standards and Technology (Public Domain)</sub>

In the image, 1 shows the cards before sorting, and 2 shows the same cards sorted by format. Each row holds the models of one format.

## Rules

- Hidden cards stay where they are.
- A group is sorted as one unit, and the cards inside it keep their arrangement. The triangle count and the size of a group are the totals for all its models. A group takes the format and the type that are the most common among its models.
- Each click of a button counts as one undo step.

## See also

- [Group cards](groups.md)
- [Units and model size](../viewing/units.md)

---

[← Group cards](../board/groups.md) | [Contents](../README.md) | [Rename models →](../board/rename.md)
