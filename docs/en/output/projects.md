**English** | [Русский](../../ru/output/projects.md)

# Save and open projects

A project saves the board: the cards and their arrangement, all settings of each card, image cards, text notes, marks, groups, and lighting. MeshGarage has two kinds of projects.

| Kind | File | What it stores | When to use it |
|---|---|---|---|
| Linked project | `.meg` | The board and links to the model files and texture files on your disk. | The files stay where they are, and you work on one computer. |
| Sorted project | `.meprj` or a folder | The board and copies of all models and textures, sorted into folders. | You need to hand the project to another person, move it, or archive it. |

This page describes the linked project and how to open projects. For the sorted project, see [Save a sorted project](sorted-project.md).

## Save the board

1. Select **Menu** > **Save File**.
2. Enter a file name and save the file.

A `.meg` file is small because it does not contain the models themselves. If you later move or rename a model file, the project cannot find it, and the card of that model shows the message **Import failed**.

## Open a project

You can open a project in any of these ways:

- Select **Menu** > **Open Project or Model**.
- Drag the project file onto the board.
- Double-click the file in File Explorer if this file type is associated with MeshGarage.

If the board is not empty, MeshGarage asks whether to replace it. The confirmation message states how many model cards and image cards the project contains. To open the project, click **Replace Board**.

The board opens as it was saved: at the same position and zoom, with the same cards, and with nothing selected.

### Open a `.meprj` file

A `.meprj` file holds the project packed into an archive. MeshGarage unpacks the archive into a folder next to the file and opens the project from that folder. For example, `board.meprj` is unpacked into the folder `board.unpacked`. The next time, MeshGarage uses the same folder.

If MeshGarage cannot create the folder next to the file, for example on a read-only disk, it asks for another location. Click **Choose Folder** and select a folder.

## What a project saves

- The board: position, zoom, background, grid, guides, export frame, studio lights, and HDRI map.
- Each card: place, size, name, view of the model, choice of Clay or PBR, materials, texture slots, slice, rulers, units, hidden objects, open panels, and the size of its menu.
- Scenes with their objects, image cards, text notes, marks, groups, and animation files.

A project does not save the bone rotations and the blend shape weights that you set by hand, the highlight of UV shells, or the open menus. Animation playback and the **Turntable** rotation are not saved either: after you open a project, the models do not move.

## Choose what opens at startup

By default, MeshGarage starts with the settings of the last board, including its background, grid, and lighting. You can make MeshGarage open the whole board with its models at startup.

1. Select **Menu** > **Preferences**.
2. On the **General** page, in the **Startup** group, set the options.

- **Restore the Board on Startup**

  MeshGarage restores the board that was open when you closed the application: the whole board or only its settings. The next checkbox decides which. If the **Restore the Board on Startup** checkbox is cleared, MeshGarage opens a new board with the default settings.

- **Board Settings Only**

  Only the board settings are restored, for example the background, the grid, the guides, and the lighting. To reopen the models, images, and text notes as well, clear the checkbox.

## Undo

Press `Ctrl+Z` to undo the last change to the board and `Ctrl+Y` to redo it. The undo history keeps 100 steps. It records the changes that you make to the board and the cards. Panning and zooming the board, orbiting a model in its card, changing the animation time, and loading or adjusting an HDRI map are not recorded. The arrangement of objects in the Scene Editor is not recorded either: the editor has its own undo history.

## See also

- [Save a sorted project](sorted-project.md)
- [Open models and other files](../board/open-files.md)
- [Preferences](../reference/preferences.md)

---

[← Render a video](../output/render-video.md) | [Contents](../README.md) | [Save a sorted project →](../output/sorted-project.md)
