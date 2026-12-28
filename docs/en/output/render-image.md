**English** | [Русский](../../ru/output/render-image.md)

# Render an image

A render saves the board as an image: model cards and image cards, text notes, marks, rulers, and nodes. You can use the image in a review sheet, in a presentation, or for publication. The image can be much larger than the screen: up to 16K on the longer side, if the graphics card supports that size.

![The render window with the image options.](../img/output/render-image_window.webp)

## Render the visible part of the board

1. Arrange the board on the screen the way you want the image to look.
2. Select **Menu** > **Render**.
3. In the window that opens, select **Image**.
4. In the **Picture Area** row, select **Visible Board**.
5. In the **Quality** row, select the quality. In the **Size** list, select the size.
6. In the **Format** row, select **PNG** or **JPEG**.
7. Click **Start Render**, enter a file name, and save the file.

   A window opens that shows the progress of the render. When the render finishes, the window reports the size of the image in pixels.

Menus, panels, and corner brackets are left out of the image. The highlights of mesh errors, UV shells, and 3D print checks are left out too.

## Render part of the board

The export frame marks a rectangular area on the board. Only what is inside the frame is rendered, and the image has exactly the aspect ratio of the frame.

![A 9:16 export frame on the board and the Export Image window. The area outside the frame is darkened.](../img/output/render-image_frame.webp)

1. In the render window, in the **Picture Area** row, select **Export Frame**.

   A frame appears on the board, and the board outside the frame darkens.

2. In the **Aspect** row, select an aspect ratio: 16:9, 1:1, 9:16, 4:5, 4:3, or free <img src="../img/icons/export-aspect-free.webp" alt="free aspect ratio button" height="22">.
3. To resize the frame, drag one of its corners or sides on the board. To move the frame, drag the label above its top-left corner.

   The label shows the aspect ratio of the frame and the size of the rendered image in pixels.

4. Click **Start Render**.

The frame is saved with the board. To hide the frame, click the cross <img src="../img/icons/export-frame-cross.webp" alt="cross on the label of the export frame" height="22"> on its label.

## Quality

- **As on the Board**

  Everything is saved as it looks on the board, without extra computation. This quality is the fastest.

- **Shadows**

  Materials stay the same as on the board. Ray tracing adds the shadows that a model casts on itself and on the floor.

- **Render**

  Ray tracing computes the shadows and all the lighting, including light reflected from nearby surfaces. Models in Clay are rendered this way. For models in PBR, only the shadows are computed, and the materials stay the same as on the board. Models in Clay that use **Clear Coat**, **Sheen**, **Vertex Color**, or **Scene Lights** are rendered in the same way as models in PBR. Resin looks opaque at this quality.

![A workshop rendered at three quality settings: As on the Board (1), Shadows (2), and Render (3).](../img/output/render-image_quality.webp)

At **Shadows** and **Render** quality, edges in the image come out smoother. The floor itself is not visible: you see only the shadow on it. The **AO Shadow** option has no effect at either quality, because the ray-traced shadows take its place.

- **Samples**

  The row is visible at **Shadows** and **Render** quality. It sets the number of samples per pixel. More samples give a cleaner image and a longer render. Increase the value if you see noise in the shadows.

Some cards look the same as on the board at any quality:

- Scene cards
- Cards in the Normals view
- Cards with a slice
- Cards with an animation pose or rotated bones
- Cards with the exploded view turned on
- Cards with hidden materials, objects, or sub-objects

## Size and format

- **Size**

  With **Visible Board**, you can select **Window Size**, **2x Window**, **4x Window**, Full HD, 4K, 8K, 16K, or **Custom**. With **Export Frame**, you can select **Frame Size**, **2x Frame**, **4x Frame**, one of the same fixed sizes, or **Custom**. A fixed size sets the longer side of the image. A size that is too large for the graphics card is shown in gray.

- **Longer Side**

  The box is visible when **Custom** is selected in the **Size** list. It sets the longer side of the image in pixels.

- **Format**

  **PNG** saves the image without loss, and the file is larger. **JPEG** gives a smaller file with a slight loss of quality.

Under the options, the window shows the size of the image in pixels and the amount of video memory that the render needs.

## During a render

- While a render runs, you can work in other programs: the render continues even when MeshGarage is minimized. The board itself does not respond until the render finishes or is canceled.
- The **Cancel** button in the progress window stops the render. No file is created.

## See also

- [Render a video](render-video.md)
- [Text, marks, and images](../board/notes.md)
- [AO Shadow and RT Shadow](../light/shadows.md)

---

[← Pieces and physics of print-in-place models](../print/pieces-physics.md) | [Contents](../README.md) | [Render a video →](../output/render-video.md)
