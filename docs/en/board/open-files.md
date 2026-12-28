**English** | [Русский](../../ru/board/open-files.md)

# Open models and other files

This page describes every way to open files on the board and shows what a file of each type becomes. For the list of model formats, see [Supported formats](../reference/formats.md).

## Open files

You can open files in any of these ways:

- Drag one or more files from File Explorer onto the board.
- Drag a folder onto the board. MeshGarage opens all the models in this folder and in its subfolders.
- Double-click an empty area of the board, and then select the files in the file dialog.
- Click **Menu**, and then select **Open Project or Model**.
- In File Explorer, right-click a file, and then select **Open with** > **MeshGarage**.
- In File Explorer, double-click a file if you selected its format during the installation. See [Which files open in MeshGarage](../getting-started/install.md#which-files-open-in-meshgarage).

Models that you open together form one block on the board. The size of each card matches the real size of its model. If you open a single model, the board pans and zooms so that the card is in the middle of the screen.

![A folder of models right after it is dragged onto the board.](../img/board/open-files_folder.webp)

## What each file becomes

| File | Result |
|---|---|
| 3D model | A model card. |
| Folder | One card for each model in the folder and in its subfolders. ZIP archives in the folder are opened as well. Images in the folder are not added to the board, but MeshGarage looks among them for the textures of the models. |
| ZIP archive | The archive is unpacked into a folder next to it, for example `models.zip` into the folder `models.unpacked`. Models from the archive open with their textures, and images that are not textures become image cards. ZIP archives inside the archive open in the same way. If MeshGarage cannot write next to the archive, it unpacks the archive into its own `archives` folder. Password-protected archives do not open, and damaged files in an archive are left out. |
| Image dropped on an empty area of the board | An image card. See [Text, marks, and images](notes.md). |
| Image or folder of images dropped on a model card | Textures of this model. If the folder holds the textures of several models, the card gets only the textures of its own model. See [Textures and slots](../materials/textures.md). |
| HDRI file (`.hdr`, `.exr`) | The lighting of the board. An `.exr` file dropped on a model card becomes a texture of that model. See [HDRI lighting](../light/hdri.md). |
| Project (`.meg`, `.meprj`) | A saved board. Before the project replaces the current board, MeshGarage asks you to confirm. See [Save and open projects](../output/projects.md). |

## How a model is displayed after import

Right after import, a model that has a UV layout, its own normals, or textures is shown in PBR. A model that has none of these, such as a sculpt, a scan, or an STL file, is shown in Clay. All CAD models are also shown in Clay.

If texture files are stored next to the model, MeshGarage assigns them to the materials. See [Find textures for a model](../materials/texture-search.md).

## Model cache

When you open a model, MeshGarage saves its data in a cache on disk. Thanks to the cache, the model opens much faster the next time.

The cache takes up disk space, and you can clear it. Clearing the cache also removes all model cards and scene cards from the board, together with the marks drawn on them. Image cards and text notes stay, and the model files on disk do not change. You cannot undo this action. If you still need the board, save it as a project first.

To clear the cache, do the following:

1. Click **Menu**, and then select **Clear Cache**.
2. Confirm the action.

After the cache is cleared, models take as long to open as they did the first time.

## Files that do not open

If a model cannot be shown, its card states the reason:

| Message on the card | Meaning |
|---|---|
| **The .blend format is not supported** (or another extension) | MeshGarage does not read this 3D format. Export the model to a supported format. |
| **glTF extension … is not supported** | The glTF file requires an extension that MeshGarage does not read, for example Draco compression. |
| **No geometry in the file** | The file has no geometry, only materials or animation. This happens with glTF, USD, and 3MF files. |
| **Import failed** | The file is damaged, is missing, or cannot be read for another reason. |

MeshGarage skips files of all other types, for example text files in a folder that you open.

## See also

- [Units and model size](../viewing/units.md)
- [Sort and arrange cards](sort.md)
- [Supported formats](../reference/formats.md)

---

[← What's new](../getting-started/whats-new.md) | [Contents](../README.md) | [Move around the board →](../board/navigate.md)
