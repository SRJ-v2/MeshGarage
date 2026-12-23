**English** | [Русский](../../ru/viewing/parts.md)

# Hide objects and explode a model

Most models consist of several parts. You can hide a part that blocks the view. You can also leave only one part visible, or move the parts of the model apart to see how the model is built. None of these actions changes the model file.

MeshGarage divides the parts of a model into objects and sub-objects:

- An object is a part of the model that has its own name in the file.
- A sub-object is a piece of an object that shares no edges or vertices with the rest of the object. For example, a single rivet inside the `Rivets` object is a sub-object.

## Hide objects on a card

1. Hover over an object of the model.
2. Press one of these keys:

| Key | Action |
|---|---|
| `H` | Hides the object under the cursor |
| `Ctrl+H` | Hides all objects of the model except the one under the cursor |
| `Shift+H` | Shows all hidden objects of this card; if the file of the model has lights, turns all of them on |

You do not need to select the card for this. The keys also work on a sliced model, but not on a scene card. `H` and `Ctrl+H` have no effect while animation or the exploded view is on, the skeleton is shown, or a sub-object is hidden.

## Hide objects in the Outliner

1. Press `O` to open the Outliner.
2. Unfold the row of the model.

   Under the row, the Outliner lists the materials of the model <img src="../img/icons/kind-material.webp" alt="material icon" height="22">, the objects of each material <img src="../img/icons/kind-model.webp" alt="object icon" height="22">, and the sub-objects of each object <img src="../img/icons/kind-subobject.webp" alt="sub-object icon" height="22">. If the model has only one material, the objects are listed directly under the row of the model.

3. To hide or show a material, an object, or a sub-object, click the eye <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> next to its name.

To highlight a sub-object on the model, hover over its name. To keep the highlight, click the name.

The Outliner also lists the groups and the display layers of an FBX file, and each of their rows has its own eye. See [Outliner](../board/outliner.md).

![The Outliner with the objects of a model, two of which are hidden on the card.](../img/viewing/parts_outliner.webp)<br><sub>Model: [Chess Set](https://polyhaven.com/a/chess_set) by Riley Queen (Poly Haven, CC0)</sub>

## Hide objects by material

Switch the card to PBR mode and open the card menu. In the **Textures** panel, click the icon <img src="../img/icons/textures-material-on.webp" alt="material icon in the table" height="22"> in the row of the material. The objects with this material disappear. To show them again, click the icon once more.

If the model has no UV layout, the card menu has no **Textures** panel. In that case, hide the material in the Outliner.

## Exploded view

The **Exploded View** option moves the parts of the model apart so that you can look at each part separately.

1. Open the card menu.
2. In the **View** panel, turn on **Exploded View**.
3. Select what to move apart:

   - **Objects**: only the objects move apart.
   - **Objects + Sub-objects**: the objects move apart, and inside each object, its sub-objects move apart too. If the model consists of a single object, select this option.

4. With the **Distance** slider, set the distance. At a value of 1, no part touches another.

The card grows to hold the separated parts, and the parts themselves keep their size on the screen. When you turn off **Exploded View**, the card returns to its previous size.

[![The wheels, the cannonballs, and the barrel of a cannon move away from the carriage and back again as the Distance slider moves.](../img/viewing/parts_explode.webp)](../img/viewing/parts_explode.mp4)<br><sub>Model: [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran (Poly Haven, CC0)</sub>

> [!NOTE]
> The menu of a scene card and the shared menu of the selection do not have the **Exploded View** option. If a model has more than 12 million triangles, its parts do not move apart. While the exploded view is on, the **RT Shadow** option is unavailable.

## See also

- [Outliner](../board/outliner.md)
- [Slice a model](slice.md)
- [Check a mesh](../inspect/mesh-analysis.md)

---

[← Units and model size](../viewing/units.md) | [Contents](../README.md) | [Studio lights →](../light/studio-lights.md)
