**English** | [Русский](../../ru/board/rename.md)

# Rename models

By default, a model card has the name of its file. The name is shown in the header of the card menu and in the Outliner. You can give the card another name, for example before you save a sorted project. The file on disk keeps its name. The new name goes only to the copy of the model that MeshGarage writes into the project along with the other files.

## Rename one model

1. Right-click the card to open its menu.
2. Double-click the name in the header of the menu.

   A text box appears in place of the name, with the whole name selected. The file extension stays outside the selection, and you cannot change it.

   ![The header of a card menu while the name is edited, with the file extension shown in gray.](../img/board/rename_title.webp)

3. Type the new name and press `Enter`.

To keep the previous name, press `Esc`. If you delete the whole name, the card takes the name of its file again.

## Rename several models

1. Select the models or a group.
2. Right-click one of the selected cards.
3. In the **Models** panel, in the **Rename** row, fill in one or more of the boxes:

   - **Prefix**: text that is placed before each name.
   - **Name**: one name for all the models. The models are numbered from left to right and from top to bottom: `Elf_01`, `Elf_02`.
   - **Suffix**: text that is placed after each name.

   ![The Rename row in the shared menu of the selection: the Prefix, Name, and Suffix boxes and the Apply button.](../img/board/rename_row.webp)

4. Click **Apply**, or press `Enter` in any of the boxes.

   The number of renamed models appears next to the **Rename** label.

The parts of a name are joined with `_`: the prefix `wh` and the name `ork` give `wh_ork`. If you leave the **Name** box empty, each model keeps its own name, and only the prefix and the suffix are added. If only one model is selected, no number is added to the name.

The whole operation counts as one undo step. Scene cards cannot be renamed.

## See also

- [Save a sorted project](../output/sorted-project.md)
- [Group cards](groups.md)

---

[← Sort and arrange cards](../board/sort.md) | [Contents](../README.md) | [Text, marks, and images →](../board/notes.md)
