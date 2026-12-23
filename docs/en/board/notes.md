**English** | [Русский](../../ru/board/notes.md)

# Text, marks, and images

Next to the models on the board, you can place images, text notes, and marks: lines, arrows, and rectangles. This way, you can write down comments on a model, point at a problem area, or keep concept art next to the model made from it.

![A model card with an arrow and a rectangle drawn over it, a text note, and an image card.](../img/board/notes_marks.webp)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

## Images

To add an image, drag its file onto an empty area of the board. An image card appears on the board. MeshGarage reads PNG, JPEG, TGA, BMP, TIFF, and WebP files.

- Images that are added to the board together keep their sizes relative to one another.
- You move and delete an image card the same way as a model card. To resize an image card, hold `Shift` and drag the card with the right mouse button. If you press the right mouse button first, the size does not change.
- To change what the caption of an image shows, hold `Alt` and click the image. Each click switches to the next of four options: file name and resolution, file name only, resolution only, and no caption.
- If you drag images onto a model card, MeshGarage automatically distributes them among the slots of that model as textures. See [Textures and slots](../materials/textures.md).
- You can connect an image card that is already on the board to a model card with a thread. While you connect the thread, the model card shows a list of its materials and texture slots. Select the material and the slot in this list. See [Texture nodes and UV nodes](../materials/nodes.md).

## Create a text note

1. Press `T`, or click the **Text** button <img src="../img/icons/toolbar-text.webp" alt="Text button" height="22"> in the title bar.

   The cursor changes to a text cursor. The height of the text cursor shows how tall a line of the note will be.

2. Optional: To set the font size, scroll the mouse wheel.
3. Click the board where you want the first line to start, and then type the text.
4. To finish, press `Esc` or click outside the note.

You can also copy text from another source and paste it onto the board: press `Ctrl+V` while the cursor is over the board. An empty note is not kept.

To edit a note, double-click it. When one note is selected, a toolbar appears above it. On the toolbar, you set the text color and the weight, **Regular** or **Bold**. You can also add a background plate under the text and choose the color of the plate.

To scale a note together with its font, hold `Shift` and drag the note with the right mouse button. If you press the right mouse button first, the size does not change. While you edit a note, the same action resizes only its frame and its background plate, and the font size stays the same. If the note is selected together with cards, you can also scale it by dragging a corner bracket of the selection.

## Draw a mark

1. Press `D`, or click the **Draw** button <img src="../img/icons/toolbar-draw.webp" alt="Draw button" height="22"> in the title bar.
2. Optional: Select a color and a shape. To do this, click and hold the **Draw** button or right-click it. Select a color, and then select a shape: **Line** <img src="../img/icons/draw-line.webp" alt="Line shape icon" height="22">, **Arrow** <img src="../img/icons/draw-arrow.webp" alt="Arrow shape icon" height="22">, or **Rectangle** <img src="../img/icons/draw-rectangle.webp" alt="Rectangle shape icon" height="22">.
3. Optional: To set the line thickness, scroll the mouse wheel.
4. Drag across the board with the left mouse button.

   - A line follows the path of the cursor.
   - An arrow starts where you press the mouse button and points to where you release it. If you hold `Shift`, the angle changes in steps of 15°.
   - A rectangle is drawn from corner to corner. If you hold `Shift`, the rectangle becomes a square.

5. To finish drawing, press `Esc`.

The tool stays on after each mark, so you can draw the next mark immediately. If you press `Esc` while you are drawing a mark, that mark is deleted. The next press of `Esc` turns off the tool.

## Change a mark

First, turn off the **Draw** tool. You can then work with the marks in these ways:

- To select a mark, click its line. To select a rectangle, click its outline.
- To move a mark, drag it. To copy a mark, hold `Alt` and drag it. To delete a mark, select it and press `Delete`.
- To change the color and the line thickness of the selected marks, use the toolbar above them.

## Marks that follow cards

A mark that is drawn over a model card or an image card belongs to that card. The mark moves and scales with the card, and when you delete the card, the mark is deleted too. To detach a mark, drag it onto an empty area of the board.

A selected arrow has a handle <img src="../img/icons/arrow-handle-free.webp" alt="handle of a free arrow end" height="22"> at each end. To move an end of the arrow, drag its handle. If you release the end over a model card, an image card, or a text note, the end attaches to that item and follows it. The handle of an attached end is green <img src="../img/icons/arrow-handle-stuck.webp" alt="green handle of an attached arrow end" height="22">.

![A selected arrow: its head is attached to a model card and has a green handle, and its tail is free and has a white handle.](../img/board/notes_arrow-ends.webp)

Text notes and marks are saved in projects, and they appear in rendered images and videos.

## See also

- [Move around the board](navigate.md)
- [Render an image](../output/render-image.md)

---

[← Rename models](../board/rename.md) | [Contents](../README.md) | [Background, grid, and guides →](../board/board-settings.md)
