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
| <img src="../img/icons/sort-type.webp" alt="Type button" height="22"> **Type** (5) | Separate rows for models that have a UV layout, normals of their own, or textures, for models that have none of these, and for scenes. |
| <img src="../img/icons/sort-polycount.webp" alt="Polycount button" height="22"> **Polycount** (6) | By triangle count, with the lightest model first. |
| <img src="../img/icons/sort-real-size.webp" alt="Real Size button" height="22"> **Real Size** (7) | By the real size of the models, with the smallest model first. |
| <img src="../img/icons/sort-name.webp" alt="Name button" height="22"> **Name** (8) | By name, from A to Z. Numbers in names are compared by value. |

The hint for the **Type** button calls the two types of models Game Ready and Highpoly. The Highpoly type covers models without a UV layout, normals, or textures: sculpts, scans, STL files, and CAD models.

To reverse the order, click the same button again. The icon on a button shows the order that the next click gives. For example, the arrow on the **Name** button points from A to Z <img src="../img/icons/sort-name.webp" alt="from A to Z" height="22">, and after a click it points from Z to A <img src="../img/icons/sort-name-reversed.webp" alt="from Z to A" height="22">.

![Model cards in five formats: 1 before they are sorted by format, 2 after.](../img/board/sort_by-format.webp)

In the image, 1 shows the cards before sorting, and 2 shows the same cards sorted by format. Each row holds the models of one format.

## Rules

- Hidden cards stay where they are.
- A group is sorted as one unit, and the cards inside it keep their arrangement. The triangle count and the size of a group are the totals for all its models. The format and the type of a group are the ones that most of its models have.
- Each click of a button counts as one undo step.


## See also

- [Group cards](groups.md)
- [Units and model size](../viewing/units.md)

---

[← Group cards](../board/groups.md) | [Contents](../README.md) | [Rename models →](../board/rename.md)
