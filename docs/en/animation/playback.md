**English** | [Русский](../../ru/animation/playback.md)

# Play animation

MeshGarage plays the animation clips of FBX, glTF, and GLB files on the card. It plays skeletal animation and object motion. From FBX files, it also plays blend shapes. You can check a clip on the model before the file goes into a game engine. The model file is not changed.

![The Animation panel in the card menu: the clip list, the frame buttons, and the Frame slider.](../img/animation/playback_panel.webp)

## Play a clip

1. Hover over a model card that has animation.
2. Press `Space`.

   Animation turns on, and the first clip plays in a loop. To pause the clip, press `Space` again.

3. To go to the next clip, press `A`.
4. To step through the clip frame by frame, press `,` for the previous frame or `.` for the next frame.

   Stepping to another frame pauses playback.

You do not need to select the card first. Right after import, animation is off, and the model is shown in the pose that is saved in the file. If a file holds only a skeleton and animation, playback starts immediately.

## Animation panel

The card menu has the **Animation** panel when the model has clips, a skeleton, or blend shapes.

- **Animation**

  Turns animation on and off. While animation is off, the model is shown in the pose from the file. The frame buttons, the **Play** button, and the **Frame** slider appear when animation is on.

- **Clip**

  The list of clips. Each clip is listed with its name, its length in frames, and its frame range in the file. To add clips from another file, see [Add animation files](animation-files.md).

- **Frame buttons and the **Play** or **Pause** button**

  One frame back <img src="../img/icons/anim-frame-back.webp" alt="one frame back button" height="22">, play or pause, one frame forward <img src="../img/icons/anim-frame-forward.webp" alt="one frame forward button" height="22">. Next to the buttons, the panel shows the current frame, the last frame, and the frame rate stored in the file.

- **Frame**

  The current position in the clip. The frames are numbered as in the file. If the clip has no stored frame rate, the slider is named **Time** and shows the time in seconds.

- **Open Scene** <img src="../img/icons/scene-open.webp" alt="Open Scene button" height="22">

  Opens the model in the Scene Editor, where the clip has a timeline. See the "View the whole clip" section.

## View the whole clip

In a clip, the model can move off to the side or jump, and the card shows only what fits inside its borders. To see such a clip in full, open the model in the Scene Editor.

1. Open the card menu.
2. In the **Animation** panel, click **Open Scene** <img src="../img/icons/scene-open.webp" alt="Open Scene button" height="22">. You can also hover over the card and press `N`.

   The Scene Editor opens with this model alone. The timeline under the viewport shows the keyframes of the clip.

3. View the clip:

   - To start playback, press `Space`.
   - To go to another place in the clip, click the timeline or drag along it with the left mouse button.
   - To orbit the view, drag in the viewport with the right mouse button.

4. To return to the board, press `Esc`.

The clip and the frame that you select in the Scene Editor carry over to the card. See [Scene Editor](../scenes/scene-editor.md).

## What changes while animation is on

- **RT Shadow** is unavailable. To turn it on, turn off **Animation**.
- The `H` key does not hide objects.
- You can place the points of the **Measure** tool only while the clip is paused. During playback, a ruler follows the surface, and its label shows the current length.

## Known limitations

- MeshGarage plays animation only from FBX, glTF, and GLB files.
- The blend shapes of glTF and GLB files are listed in the **File Info** panel but are not played.
- You cannot start clips on a scene card. Start and pause the animation of its objects in the Scene Editor.

## See also

- [Skeleton, weights, and blend shapes](rig.md)
- [Add animation files](animation-files.md)
- [Cameras and lights of a file](file-cameras-lights.md)

---

[← Mesh errors and warnings](../inspect/mesh-errors.md) | [Contents](../README.md) | [Skeleton, weights, and blend shapes →](../animation/rig.md)
