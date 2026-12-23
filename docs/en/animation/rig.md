**English** | [Русский](../../ru/animation/rig.md)

# Skeleton, weights, and blend shapes

A model made for animation has a skeleton, weights that bind its vertices to the bones, and often blend shapes. MeshGarage shows all of these on the card. You can see which vertices a bone moves, and you can rotate the bone to check the skinning. Each blend shape has a slider that sets its weight. None of these actions changes the model file.

![A model shown as a skeleton: the bone under the cursor and its weights on the mesh.](../img/animation/rig_skeleton.webp)<br><sub>Model: Business Female 01 from the [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), © 2020 Microsoft, MIT License</sub>

## Show the skeleton

1. Hover over the card of a model that has a skeleton.
2. Press `B`.

   The card shows the skeleton instead of the mesh. To return to the mesh, press `B` again.

A button in the **Animation** panel of the card menu does the same. The label next to the button names what the card shows now: **Mesh** <img src="../img/icons/anim-layer-mesh.webp" alt="Mesh view button" height="22"> or **Skeleton** <img src="../img/icons/anim-layer-skeleton.webp" alt="Skeleton view button" height="22">.

A file that holds a skeleton and animation but no geometry always opens as a skeleton.

## View bone weights

1. Show the skeleton.
2. Hover over a bone.

   The mesh appears again, colored by the weights of this bone. A label gives the name of the bone and the number of vertices that it moves.

3. To keep the bone selected, click it.

   To clear the selection, click next to the skeleton.

## Rotate a bone

1. Show the skeleton.
2. Drag a bone.

   The bone rotates around its joint, and the mesh follows it. The child bones move with the bone.

3. To rotate the bone around its own axis, hold `Ctrl` while you drag.
4. To undo all rotations, press `Shift+B` or click **Reset Bone Turns** in the **Animation** panel.

The rotations are added to the current pose: the pose from the file or a frame of the clip. The rotations are for checking only. They are not saved with the board and do not go into the file.

## Blend shapes

[![The Blend Shapes panel next to a card: one slider changes the face of the model.](../img/animation/rig_blend-shapes.webp)](../img/animation/rig_blend-shapes.mp4)<br><sub>Model: Business Female 01 from the [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), © 2020 Microsoft, MIT License</sub>

1. Hover over the card of an FBX model that has blend shapes.
2. Press `J`.

   The **Blend Shapes** panel opens next to the card, with a slider for each shape. You can also open the panel with the **Blend Shapes** switch <img src="../img/icons/anim-blend-shapes.webp" alt="Blend Shapes button" height="22"> in the **Animation** panel of the card menu. Next to the name of the switch, the menu shows the number of shapes.

3. To set the weight of a shape, drag its slider.

- A weight that you set by hand replaces the weight from the clip. The sliders that the clip drives are shown in a darker color.
- If the model has many shapes, type part of a name in the search box of the panel, or scroll the list with the mouse wheel.
- **Reset Bone Turns** also resets the weights that you set by hand.
- For a model without a skeleton, the **Animation** panel might not have the **Blend Shapes** switch or the **Reset Bone Turns** button. In that case, press `J` to open the **Blend Shapes** panel and `Shift+B` to reset the weights.

When the card becomes too small on the screen, the panel is hidden.

## Rig branch in the Outliner

In the Outliner, a model with a skeleton has a **Rig** branch <img src="../img/icons/kind-rig.webp" alt="Rig branch icon" height="22"> under it.

![The Rig branch in the Outliner: the weight checks and the bone tree.](../img/animation/rig_outliner.webp)

The first row of the branch shows how many vertices are bound to the skeleton and the largest number of bones that influence one vertex. The weight checks follow. To highlight the vertices that a check found, click the name of the check.

- **Vertices Without Weights**

  Vertices of a skinned mesh that no bone moves. When the skeleton moves, they stay in place.

- **Unnormalized Weights**

  Vertices whose weights do not add up to 100%. A game engine normalizes the weights to 100%, so in the engine these vertices move differently than in the program where the model was skinned.

- **Over 4 Bones per Vertex**

  Vertices influenced by more than 4 bones. Many engines use at most 4 or 8 bones per vertex and keep the bones with the largest weights.

- **Bones That Move No Vertex**

  Skin bones that no vertex follows.

The bone tree comes after the checks. To see the weights of a bone on the model, hover over its name. To select the bone, click the name. If the skeleton has more than 30 bones, the tree has a search box.

## Known limitations

- MeshGarage applies bone constraints only from FBX files. Programs usually bake them into animation keyframes on export.
- The **Blend Shapes** panel opens only for FBX files. For glTF and GLB files, the **Animation** panel shows only the number of shapes with the note **not played**.
- **RT Shadow** is unavailable while the skeleton or the weights of a bone are shown. It is also unavailable while a bone is rotated or the weight of a shape is set by hand.

## See also

- [Play animation](playback.md)
- [Add animation files](animation-files.md)
- [Outliner](../board/outliner.md)

---

[← Play animation](../animation/playback.md) | [Contents](../README.md) | [Add animation files →](../animation/animation-files.md)
