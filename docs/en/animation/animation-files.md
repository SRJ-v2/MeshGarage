**English** | [Русский](../../ru/animation/animation-files.md)

# Add animation files

You can add a separate animation file to a model that has a skeleton and play the clips of that file on the model. Studios often store animation this way: the file holds a skeleton and keyframes but no geometry. MeshGarage matches the bones by name, as game engines do. It does not retarget animation to a different skeleton. No file is changed.

![An animation card connected to a model card by a thread.](../img/animation/animation-files_thread.webp)<br><sub>Model: [Animated Characters 2](https://opengameart.org/content/animated-characters-2) by Kenney (CC0)</sub>

## What you need

- A model with a skeleton in an FBX, glTF, or GLB file.
- An animation file in one of these formats, made for the same skeleton: its bones have the same names as the bones of the model.

## Add a file

1. Open the card menu of the model.
2. Drag the animation file from File Explorer onto the **Clip** list in the **Animation** panel.

   You can also open this list and select **Add Animation File**.

3. Wait while MeshGarage reads the file and compares its skeleton with the skeleton of the model.

   If the skeleton fits, the clips of the file appear in the **Clip** list, and the first of them starts to play. If the skeleton does not fit, a message gives the reason, and the file is not added.

A file fits if its animation moves at least half of the bones that move the mesh of the model.

## Differences between the skeletons

The skeleton of a file that fits can still differ from the skeleton of the model. In that case, an exclamation mark <img src="../img/icons/clip-warning.webp" alt="exclamation mark in the Clip row" height="22"> appears in the **Clip** row. To see the differences, click the exclamation mark. A message appears that lists these bones:

- Bones of the model that the animation does not move. They keep their pose.
- Bones of the animation that the model does not have. Their keyframes are ignored.
- Bones that have a different parent.
- Bones that have no rotation keyframes but are rotated in the animation file by more than 15 degrees relative to the pose of the model. Their rotation is taken from the animation file.
- Bones of a different length. The bone positions are taken from the animation, so the model can stretch. The same happens in a game engine without retargeting.

## Animation cards on the board

A separate card for the added file appears on the board. A thread connects this card to the model card. The animation card shows the skeleton from the file and plays the animation together with the model. While a clip from this file is selected in the **Clip** list, the **Clip** row shows the **On Board** checkbox and a cross.

- To remove the card from the board and keep the clips, clear the **On Board** checkbox in the **Clip** row.
- To detach the file from the model, click the cross <img src="../img/icons/clip-detach.webp" alt="cross in the Clip row" height="22"> in the **Clip** row, or drag the end of the thread away from the model. The clips disappear from the list, and the card stays on the board as an independent card.
- To give the animation to another model, drag the end of the thread from the first model to the other model.

### Connect a card that is already on the board

1. Open the animation file and the model on the board as two cards.
2. Hover over the animation card.

   A socket <img src="../img/icons/socket.webp" alt="socket on the edge of the card" height="22"> appears on the edge of the card.

3. Drag with the left mouse button from the socket to the model card, and then release the button.

   If the skeleton fits, a thread connects the cards, and the clips appear in the **Clip** list of the model.

## Shared playback

A model and its animation card play a clip together. When you press `Space` with the cursor over either card, playback starts or pauses on both. Stepping to another frame also affects both cards. If you switch the model to a clip from its own file, playback on the animation card stops.

## Known limitations

- You cannot add an animation file to a scene card. Connect the animation to the model before you add the model to a scene.
- MeshGarage does not fit animation to a skeleton with different bone names or different proportions. If you need that, retarget the animation in an animation program first.

## See also

- [Play animation](playback.md)
- [Skeleton, weights, and blend shapes](rig.md)
- [Save a sorted project](../output/sorted-project.md)

---

[← Skeleton, weights, and blend shapes](../animation/rig.md) | [Contents](../README.md) | [Scene cards →](../scenes/scenes.md)
