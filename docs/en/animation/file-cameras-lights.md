**English** | [Русский](../../ru/animation/file-cameras-lights.md)

# Cameras and lights of a file

An FBX file can store the cameras and lights of its scene. MeshGarage reads them, so you can view the model through a camera of the file and light it with the lights of the file. The card then shows the shot with the composition and the lighting that the author set up. If a camera is animated, you can also watch its motion on the card.

![A card with the view from a camera of the file, lit by a light of the file: a cafe on a street corner.](../img/animation/file-cameras-lights_card.webp)<br><sub>Scene: [Amazon Lumberyard Bistro](https://developer.nvidia.com/orca/amazon-lumberyard-bistro), Open Research Content Archive (ORCA), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), textures converted to PNG</sub>

## Scene panel

When the model file holds cameras or lights, the card menu has a **Scene** panel. If a clip records their motion, you play the clip in the adjacent **Animation** panel.

![The Animation and Scene panels in the card menu, with numbers on the items that this section describes.](../img/animation/file-cameras-lights_panel.webp)

- **Play** (1)

  Plays the clip and, with it, the motion of the cameras and lights. The button is visible while the **Animation** switch is on.

- **View From** (2)

  Lists the cameras of the file. Each camera is listed with the focal length of its lens, and the field of view of the selected camera is shown under the list. The **Orbit** item returns the card to its regular view.

- **Scene Lights** (3)

  Lights the model with the lights of the file. On this card, they replace the studio lights and the HDRI map, both in Clay mode and in PBR mode. The other light options are visible while the switch is on.

- **Auto Exposure** and **Exposure** (4)

  The **Auto Exposure** checkbox sets the brightness of the file's lights automatically. The **Exposure** slider corrects that brightness in EV: +1 doubles it, and -1 halves it.

- **List of lights (5)**

  The name and the type of each light: **Point**, **Directional**, **Spot**, or **Area**. To turn a light off or on, click the eye <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> next to its name.

- **Show Cameras and Lights** (6)

  Shows the cameras of the file as frustums and the lights as icons <img src="../img/icons/file-light-disc.webp" alt="light icon on the card" height="22">, drawn over the model.

- **Open Scene View** (7) <img src="../img/icons/scene-view-open.webp" alt="Open Scene View button" height="22">

  Opens the scene of the file full screen. See the "Scene View" section.

## Look through a camera of the file

1. Open the card menu.
2. In the **Scene** panel, open the **View From** list and select a camera.

   The card shows the model through this camera. Dark bars cover the parts of the card that are outside the camera frame.

3. To return to the regular view of the card, select **Orbit** in the list, or drag across the card with the right mouse button.

## Play the camera motion

1. Select a camera in the **View From** list.
2. Hover over the card and press `Space`.

   Animation turns on, and the card shows the scene as the moving camera sees it.

3. To pause playback, press `Space` again. To go to a specific frame, drag the **Frame** slider.

To see the path of the camera and the view from it at the same time, add the model to the board as two cards. On the first card, keep the regular view and select the **Show Cameras and Lights** checkbox. This card shows where the camera travels through the scene. On the second card, select this camera in the **View From** list.

[![Two cards of one scene: the left card shows the whole street and the moving camera, and the right card switches to the view from this camera.](../img/animation/file-cameras-lights_camera.webp)](../img/animation/file-cameras-lights_camera.mp4)<br>*On the left card, the number 1 marks the camera.*<br><sub>Scene: [Amazon Lumberyard Bistro](https://developer.nvidia.com/orca/amazon-lumberyard-bistro), Open Research Content Archive (ORCA), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), textures converted to PNG</sub>

## Use the lights of the file

1. Open the card menu.
2. In the **Scene** panel, turn on **Scene Lights**.
3. If the model is too dark or too bright, change **Exposure**.

You can also turn lights off on the card itself. Select the **Show Cameras and Lights** checkbox, and then use these keys:

- To turn off a light, hover over its icon and press `H`.
- To turn all lights on again, hover over the card and press `Shift+H`. This also shows all hidden objects of the card.

Surfaces that no light of the file shines on stay black. The shaded side of a street looks like this, for example, when the only light in the file is a sun. To light the scene from all sides, turn off **Scene Lights**. The card returns to the lighting of the board.

## Scene View

Scene View shows the model full screen, over the board, with the cameras and lights of its file.

![Scene View: the list of cameras, lights, and groups of the model on the left, and the whole scene with a camera frustum on the right.](../img/animation/file-cameras-lights_scene-view.webp)<br><sub>Scene: [Amazon Lumberyard Bistro](https://developer.nvidia.com/orca/amazon-lumberyard-bistro), Open Research Content Archive (ORCA), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), textures converted to PNG</sub>

1. In the card menu, in the **Scene** panel, click **Open Scene View** <img src="../img/icons/scene-view-open.webp" alt="Open Scene View button" height="22">.
2. Look around the scene:

   - To orbit the view, drag in the viewport with the left or right mouse button.
   - To orbit the view around the point under the cursor, hold `Alt` and drag in the viewport with the left mouse button.
   - To pan the view, drag in the viewport with the middle mouse button.
   - To zoom, scroll the mouse wheel. The view zooms toward the point under the cursor.
   - To frame the model with its cameras and lights, press `F`.

3. To look through a camera of the file, click the camera in the viewport or its name in the list.
4. To start or pause the animation, press `Space` or click **Play** on the toolbar.
5. To make the card on the board show the view from the selected camera, click **Use on Card**.
6. To return to the free view, press `Esc`. To return to the board, press `Esc` again.

The list next to the viewport contains the cameras, the lights, and the model itself. Under the name of the model are the same items as in the Outliner: groups, materials, objects, sub-objects, and the skeleton. To highlight an object on the model, click its name. To hide an object, click the eye <img src="../img/icons/outliner-eye-on.webp" alt="green eye" height="22"> next to its name. See [Outliner](../board/outliner.md).

## Known limitations

- Cameras and lights are read only from FBX files.
- The lights of a file cast no shadows.

## See also

- [Scene cards](../scenes/scenes.md)
- [Orbit, projection, and Turntable](../viewing/camera.md)
- [Studio lights](../light/studio-lights.md)
- [Play animation](playback.md)

---

[← Attach a model to a scene](../scenes/attach.md) | [Contents](../README.md) | [3D print checks →](../print/print-checks.md)
