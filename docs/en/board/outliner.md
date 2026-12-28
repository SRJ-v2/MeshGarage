**English** | [Русский](../../ru/board/outliner.md)

# Outliner

The Outliner shows the contents of the board as a list: groups, models, images, and text notes. In the Outliner, you can find, select, or hide a card and see the parts of a model: its materials, objects, sub-objects, and skeleton.

To show or hide the Outliner, press `O` or click the **Outliner** button <img src="../img/icons/toolbar-outliner.webp" alt="Outliner button" height="22"> in the title bar.

![The Outliner: groups, a model expanded down to its objects and sub-objects, images, and text notes.](../img/board/outliner_panel.webp)

## Sections

- **Groups**

  The groups of the board as a tree. The row of a group shows how many groups it contains and how many items in total: cards, text notes, and marks. An unfolded group lists the groups inside it first, and then its own cards and text notes.

- **Models**

  Model cards <img src="../img/icons/kind-model.webp" alt="model icon" height="22"> and scene cards <img src="../img/icons/kind-scene.webp" alt="scene icon" height="22">.

- **Images**

  Image cards <img src="../img/icons/kind-image.webp" alt="image icon" height="22">.

- **Text**

  Text notes <img src="../img/icons/kind-text.webp" alt="text note icon" height="22">. The pencil button <img src="../img/icons/outliner-edit-text.webp" alt="pencil button" height="22"> opens a note for editing, and the trash button <img src="../img/icons/outliner-delete-text.webp" alt="trash button" height="22"> deletes it.

The **Models**, **Images**, and **Text** sections list only what does not belong to any group.

By default, all rows are folded. To unfold a row, click the arrow <img src="../img/icons/outliner-arrow.webp" alt="arrow at the start of a row" height="22"> at its start.

## Parts of a model

Under the unfolded row of a model, the Outliner lists the parts of the model:

- Materials <img src="../img/icons/kind-material.webp" alt="material icon" height="22">, if the model has more than one.
- Objects <img src="../img/icons/kind-model.webp" alt="object icon" height="22">. An object is a part of the model that has its own name in the file.
- Sub-objects <img src="../img/icons/kind-subobject.webp" alt="sub-object icon" height="22">. A sub-object is a piece of an object that shares no edges or vertices with the rest of the object.

If a model consists of one object, its sub-objects are listed directly under the model.

An FBX file can have its own groups and display layers. The tree of these groups <img src="../img/icons/kind-file-group.webp" alt="file group icon" height="22"> and the **Display Layers** list <img src="../img/icons/kind-layers.webp" alt="display layers icon" height="22"> are then shown under the row of the model. If such a model has several materials, a switch in its branch selects what to show: **Groups** or **Materials**.

A model with a skeleton has a **Rig** branch <img src="../img/icons/kind-rig.webp" alt="Rig branch icon" height="22">. See [Skeleton, weights, and blend shapes](../animation/rig.md).

## Actions

| Action | How to do it |
|---|---|
| Select a card on the board | Click its name in the Outliner. If you hold `Ctrl`, the card is added to the selection or removed from it. |
| Frame a model card or an image card | Double-click its name in the Outliner. |
| Open an object of a scene in the Scene Editor | Double-click the name of the object in the Outliner. |
| Edit a text note | Double-click the note in the **Text** section. |
| Hide or show a model, material, object, sub-object, group, or layer on the board | Click the eye <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> next to the name. The eye of a board group hides only its models and scenes. |
| Highlight a material, object, or sub-object on the model | Click its name. To remove the highlight, click the name again. A sub-object is also highlighted while you hover over its name. |

The look of the eye shows the state of the item in its row:

- <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> Green eye: the item is shown on the board.
- <img src="../img/icons/outliner-eye-closed.webp" alt="closed gray eye" height="22"> Closed gray eye: the item is hidden.
- <img src="../img/icons/outliner-eye-pale.webp" alt="dim eye" height="22"> Dim eye: the item itself is not hidden, but the model, material, or group that contains it is hidden.

The eye in the row of an object does the same as the `H` key when the cursor is over this object. See [Hide objects and explode a model](../viewing/parts.md).

## Resize the Outliner

To change the width of the Outliner, drag its edge. To scale the whole Outliner up or down, font and contents included, hover over it, hold `Ctrl`, and scroll the mouse wheel.

## Known limitations

- Sub-objects are listed only for models with 10 million triangles or fewer.
- You can hide individual sub-objects only in models with 65,000 sub-objects or fewer.

## See also

- [Group cards](groups.md)
- [File Info panel](../inspect/file-info.md)

---

[← Card menu and board menu](../board/menus.md) | [Contents](../README.md) | [Group cards →](../board/groups.md)
