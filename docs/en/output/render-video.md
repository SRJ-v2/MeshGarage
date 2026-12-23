**English** | [Русский](../../ru/output/render-video.md)

# Render a video

A video render saves the board as an MP4 file in which the models rotate. Over the length of the video, each model makes one full turn. The last frame leads into the first, so the video loops without a visible seam. Everything else on the board stays in place: text notes, marks, rulers, and image cards are in every frame.

[![A rendered video: the models on the board make one turn.](../img/output/render-video_turn.webp)](../img/output/render-video_turn.mp4)<br><sub>Models: [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock (Poly Haven, CC0); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0)</sub>

## Render a video of rotating models

1. Arrange the board on the screen, and orbit each model to the view that you want in the first frame.
2. Select **Menu** > **Render**.
3. In the window that opens, select **Video**.
4. Set the video options.
5. Click **Start Render**, enter a file name, and save the file.

   A window opens that shows the progress of the render frame by frame. The result is an MP4 file with H.264 video.

## Options

- **Picture Area**

  With **Visible Board** selected, the whole visible part of the board is recorded. With **Export Frame** selected, only what is inside the export frame is recorded. See [Render an image](render-image.md).

- **Aspect**

  The row is visible when **Export Frame** is selected. It sets the aspect ratio of the frame: 16:9 for horizontal video, 9:16 for vertical video, 1:1, 4:5, 4:3, or free <img src="../img/icons/export-aspect-free.webp" alt="free aspect ratio button" height="22">.

- **Quality**

  **As on the Board**, **Shadows**, or **Render**, as for an image. At **Render** quality, the lighting is computed in every frame, and the render takes the longest.

- **Samples**

  The row is visible at **Shadows** and **Render** quality. A video needs fewer samples per pixel than an image, because noise is less noticeable in motion.

- **Size**

  HD 720p, Full HD, QHD 1440p, or 4K. The size sets the longer side of the video.

- **Length**

  The length of the video, from 1 to 120 seconds. The models make one turn in this time.

- **Frame Rate**

  24, 30, or 60 frames per second.

- **Turn the Models**

  Each model makes one full turn, starting from its current view. To record the board without motion, turn off this option.

Under the options, the window shows the number of frames and the amount of video memory that the render needs.

## How long a render takes

Render time grows with the number of frames, the size, and the quality. An 8-second video at 30 frames per second has 240 frames.

- At **As on the Board** quality, a short video renders in a few seconds.
- At **Shadows** quality, the render takes tens of seconds.
- At **Render** quality, the render takes minutes.

Render a short test first: a 2-second video at HD 720p already shows how the result will look.

## Known limitations

- Animation does not play in the video: a model rotates in the pose that it had before the render.
- A board whose models have tens of millions of triangles takes noticeably longer to render as a video.
- If a card shows its model through a camera of the file, the model does not rotate.
- The video has no sound.

## See also

- [Render an image](render-image.md)
- [Orbit, projection, and Turntable](../viewing/camera.md)

---

[← Render an image](../output/render-image.md) | [Contents](../README.md) | [Save and open projects →](../output/projects.md)
