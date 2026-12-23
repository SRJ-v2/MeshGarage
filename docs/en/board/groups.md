**English** | [Русский](../../ru/board/groups.md)

# Group cards

A group ties cards on the board together so that you can work with them as one. A group can hold, for example, the models of one character or of one supplier. It can contain model cards, scene cards, image cards, text notes, marks, and other groups. When you save a sorted project, every group becomes a folder.

![Three groups on the board: two of them are inside the third, and each has a frame and a name tab.](../img/board/groups_nested.webp)<br><sub>Model: [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain)</sub>

## Make a group

1. Select two or more cards.
2. Press `Ctrl+G`.

   A frame in the color of the group appears around the cards. The name tab of the group is at the top-left corner of the frame.

You can also make a group from the menu: right-click one of the selected cards, and then, in the **Models** panel, click **Make Group**.

## Put groups inside a group

1. Select the groups and the single cards that you want to combine.
2. Press `Ctrl+G`.

   The selected groups become part of the new group, along with everything that they contain. Groups can be nested to any depth.

## Select groups and cards

- To select the outermost group that contains a card, click the card.
- To go one level deeper, double-click the card. Repeat until you reach the single card.
- To select a group at any level of nesting, click its name tab.

While a single card of a group is selected, you can move, change, or delete it without affecting the other cards of the group.

## Change a group

| Action | How to do it |
|---|---|
| Rename | Double-click the name tab of the group, type a name, and press `Enter`. `Esc` brings the previous name back. |
| Open the menu of the group | Right-click the name tab of the group. |
| Change the color | In the menu of the group, in the **Models** panel, click the **Color** swatch and select a color. |
| Move | Drag the group by its name tab or by any of its cards. |

When you move a group, its frame can snap to the frames of other groups and to the edges of nearby cards. To turn this on, select the **Snap to Cards** checkbox in the **Selection** panel of the board menu.

## Ungroup

1. Select the group.
2. Press `Shift+G`, or click **Ungroup** in the menu of the group.

   Only the group itself disappears. Its cards and nested groups move to the group that contained it. If the group was not inside another group, they stay on the board without a group.

A group that is left with fewer than two cards or groups is removed automatically.

## Where groups matter

- The **Groups** section of the Outliner shows the groups as a tree. The eye <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> in the row of a group hides or shows the models and scenes of the group.
- The buttons of the **Sort** panel treat a group as one unit and keep the arrangement of the cards inside it. See [Sort and arrange cards](sort.md).
- In a sorted project, a group becomes a folder, and a group inside a group becomes a folder inside a folder. See [Save a sorted project](../output/sorted-project.md).
- Rendered images show the frames and name tabs of groups.

## See also

- [Rename models](rename.md)
- [Outliner](outliner.md)

---

[← Outliner](../board/outliner.md) | [Contents](../README.md) | [Sort and arrange cards →](../board/sort.md)
