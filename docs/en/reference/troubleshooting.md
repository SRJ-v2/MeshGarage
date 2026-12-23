**English** | [Русский](../../ru/reference/troubleshooting.md)

# Troubleshooting

Find the symptom of your problem on this page, read its cause, and follow the steps of the fix in order.

## A model does not open

### The card says that the format is not supported

Cause: The file is a scene file of a 3D program, for example `.blend` or `.max`, or has another format that MeshGarage does not read.

Fix: Export the model to FBX, glTF, or OBJ from the program in which it was made. See [Supported formats](formats.md).

### The card says that a glTF extension is not supported

Cause: The file needs a glTF extension that MeshGarage does not read, for example Draco compression or KTX2 textures. MeshGarage does read files with meshopt compression and files with quantization.

Fix: Export the file again without this extension.

### The card says "No geometry in the file"

Cause: The file contains no geometry, only materials or animation. glTF, USD, and 3MF files can be like this.

Fix: Open the file that stores the mesh. An FBX file that contains only a skeleton and animation opens as a skeleton.

### The card says "Import failed"

Cause: The file is damaged, another program is still writing to it, or the file was moved after the project was saved.

Fix:

1. Make sure that the file is still in its original location and that it opens in the program in which it was made.
2. If the card belongs to a project, put the model file back in its place. Next time, save a sorted project, which stores copies of the files.
3. If the file is a STEP or IGES file, make sure that the file `MeshGarageCad.exe` is next to the file `MeshGarage.exe`. If it is missing, install MeshGarage again, or unpack the portable version again.

## A model looks wrong

### The model is gray, without textures

Cause: The textures were not found, or the card is in Clay mode.

Fix:

1. Select the card and press `2` to switch it to PBR mode.
2. In the card menu, open the **Textures** panel and check which maps have no file. In the table, such a map has an empty cell <img src="../img/icons/tex-cell-empty.webp" alt="dot in a cell" height="22">. If the model has one material, the panel shows its slots instead of a table.
3. Drag the folder with the textures onto the card. See [Find textures for a model](../materials/texture-search.md).

### The model lies on its side

Cause: In the file, a different axis points up.

Fix: In the card menu, in the **Model** panel, set the **Up Axis** option.

### The card is much smaller or larger than the others

Cause: The file stores no units, or it stores units other than the ones the model was made in.

Fix: In the card menu, in the **Model** panel, set the **Units** option. See [Units and model size](../viewing/units.md).

### Dents look like bumps

Cause: The Normal map was baked for the other convention: DirectX instead of OpenGL, or the reverse.

Fix: In the **Textures** panel, select or clear the **OpenGL Normal Map** checkbox.

### A texture is upside down or mirrored

Cause: The file uses a different UV direction.

Fix: In the **Textures** panel, click **Flip V** or **Flip U**.

### A UDIM material shows only its first tile

Cause: The graphics driver or the graphics card itself cannot show all the tiles. This happens on some older graphics cards.

Fix: Update the graphics driver. If the update does not help, open the model on a computer with a newer graphics card.

### Some objects of the model are transparent

Cause: The file marks the material as transparent, or MeshGarage treats the material as glass because of its name.

Fix: Select the material and, in the **Material** panel, move the **Glass** slider back to 0. If the slider is already at 0, the transparency is set in the model file itself. You can change it in the program in which the model was made. See [PBR materials and glass](../materials/pbr.md).

### Some faces of the model are dark green

Cause: You are looking at back faces. Either the normals of these faces are flipped, or you see the inner side of an open surface. This is a property of the model itself.

Fix: Hover over the card and press `I`. In the **File Info** panel, click **Check Mesh**. See [Mesh errors and warnings](../inspect/mesh-errors.md). To make back faces look the same as front faces, change the **Back Faces** option in the **Material** panel.

## A tool is missing or does not work

### A key does nothing

Cause: The cursor is not over a card, the card is not selected, the keystrokes go to a text box, or the key is assigned to another action.

Fix:

1. Click the card to select it. Keep the cursor over the card and press the key again.
2. Click an empty area of the board to leave the text box.
3. Check the key on the **Menu** > **Preferences** > **Keyboard** page.

### The card menu has no Textures panel

Cause: The panel appears only when the menu is open for a single card, the card is in PBR mode, and its model has a UV layout.

Fix: Select one card and press `2`. Textures cannot be applied to a model without a UV layout.

### The card menu has no 3D Print panel

Cause: The panel appears only when the menu is open for a single model card and that card is in Clay mode.

Fix: Select one card and press `1`.

### RT Shadow does not turn on

Cause: The option is unavailable in these cases:

- Animation, physics, the exploded view, or the Normals view is on for the card.
- The skeleton or the weights of a bone are shown.
- A bone is rotated, or the weight of a blend shape is set by hand.
- A sub-object is hidden, or the card shows only the objects with the error that is selected in the **Mesh Analysis** section.

On a sliced card, the option turns on, but the shadow is not visible. Scene cards do not have this option.

Fix: Turn off **Animation**, **Physics**, or **Exploded View**, press `B` to return to the mesh, or press `Shift+H` to show the hidden sub-objects. If the card shows only the objects with an error, click the icon of this error again. To reset bone rotations and blend shape weights, press `Shift+B`. To leave the Normals view, press `1` or `2`. To see the shadow on a sliced card, turn off **Slice**.

### A menu panel has disappeared

Cause: The panel was hidden with the `H` key or by clicking the eye in its header.

Fix: Hover over the menu and press `Shift+H`.

### A panel next to a card has disappeared

Cause: The card has become too small on the screen. In this case, the **File Info** and **Blend Shapes** panels are hidden.

Fix: Zoom in on the board or make the card larger.

### An HDRI file opens as an image card

Cause: The **Load HDRI Files into the Board Light** checkbox is cleared.

Fix: Select **Menu** > **Preferences** > **General**, and then select this checkbox.

## Speed and rendering

### A board with many heavy models is slow

Cause: The graphics card is not fast enough for everything shown on the screen, or it does not have enough video memory.

Fix:

1. Turn off **Wireframe Overlay**, **RT Shadow**, and **AO Shadow** if you do not need them.
2. Keep fewer cards with heavy models on the screen: pan the board or zoom in.
3. Close other programs that use the graphics card, for example a 3D editor or a game engine.
4. Update the graphics driver.

### A video does not render at the selected size

Cause: The video encoder on this computer does not support this size.

Fix: Select a smaller size in the **Size** list of the render window.

### A size in the render window is grayed out

Cause: The graphics card cannot create an image of this size.

Fix: Select a smaller size, or render the board in parts with the export frame.

## Settings are not saved

Cause: MeshGarage keeps the preferences, the last board, and the model cache in the application folder, and writing to this folder is not allowed. This happens when the portable version is in `Program Files` or in a shared read-only folder. The **Cannot Write to the MeshGarage Folder** window appears at startup.

Fix: Close the application, and move its folder to a place on a local disk where you can create files, for example to your user folder `C:\Users\<user name>`. Do not move it to a folder that is synchronized with a cloud service, such as OneDrive: the model cache can grow to tens of gigabytes, and it holds the data of your models.

If the **Cannot Write to the Cache Folder** window appears, the preferences are saved, but writing to the place that you selected for the cache during the installation is not allowed. Allow writing to it, or run the installer again and select another place.

## A model needs to be read again

MeshGarage keeps the data of opened models in a cache so that they open faster the next time. If a model looks wrong after its file was replaced with another file of the same size and date, clear the cache. Clearing the cache also removes all model cards and scene cards from the board, together with the marks drawn on them. Image cards and text notes stay, and the model files on disk do not change. You cannot undo this action, so save the board first.

1. Click **Menu**, and then select **Clear Cache**.
2. Confirm the action.
3. Open the models again.

## See also

- [Supported formats](formats.md)
- [Preferences](preferences.md)
- [Install and start MeshGarage](../getting-started/install.md)

---

[← License](../reference/license.md) | [Contents](../README.md) | [Glossary →](../reference/glossary.md)
