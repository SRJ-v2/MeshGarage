**English** | [Русский](../../ru/output/sorted-project.md)

# Save a sorted project

A sorted project stores the board together with copies of all its files, sorted into folders. Each model is stored together with its textures, the groups on the board become folders, and the textures are named after their model and map. Files that were stored in different folders become one organized folder tree: you only need to group the cards on the board. The original files stay in their places and keep their names, because the project stores copies.

![Groups on the board and the folders that they become in a sorted project.](../img/output/sorted-project_folders.webp)<br><sub>Model: [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain)</sub>

## Before you save

1. Open the models on the board. MeshGarage finds the textures and assigns them itself. See [Find textures for a model](../materials/texture-search.md).
2. Group the cards. If needed, combine the groups into larger groups. Give each group a name: the folder of the group is created with the same name. See [Group cards](../board/groups.md).
3. Rename the models that have unclear file names. See [Rename models](../board/rename.md).

## Save the project

1. Click **Menu** and hover over **Save Sorted Project**.
2. Select what to save:

   - **Whole Board**: everything on the board.
   - **Selected Models**: the selected models with the marks drawn on them, and the selected images and notes. The groups of these models also become folders. This choice is available when at least one model is selected.

3. Select the kind of project:

   - **Project File (.meprj)**: one archive file.
   - **Project Folder**: the same content as a folder on disk, with the `.meg` project file inside.

4. Enter a name and save the project.

   While the files are copied, MeshGarage does not respond. A large project takes several seconds to save.

To hand the project over, send the `.meprj` file or the whole folder. To open a project, see [Save and open projects](projects.md).

## How the files are sorted

### Folders

- Each group on the board becomes a folder with the name of the group. A group inside a group becomes a folder inside a folder.
- Models outside groups go into folders with the same names as the folders that they were opened from. The folder that all these models share is not created. For example, if all of them came from the Downloads folder, they go directly into the project folder. Some source folders are not carried over to the project: a folder that only repeats the name of its model, and a folder named after a format.
- If the names of three or more models from one folder start with the same word, these models are saved in a separate folder. For example, `ork_boy_01`, `ork_boy_02`, and `ork_nob` go into the folder `ork`. This rule does not apply to models in groups. If the names of all models in the folder start with this word, no separate folder is made.
- If one folder of the project holds models of different formats, they are sorted into format folders inside it, for example `STL` and `OBJ`. This applies to the folders of groups as well.

### Models

- A model with textures, or with other files that it needs, is saved in its own folder. This folder holds the model file, a `textures` folder, and an `animations` folder for animation files.
- A model that consists of one file has no separate folder. Its file is saved directly in the folder that the model is sorted into, for example the folder of its group. Models for printing and GLB files with embedded textures are usually of this kind.
- A renamed model is saved under its new name. Its folder has the same name, and the names of the textures that MeshGarage found start with it.
- A texture shared by two models is copied into the folder of each, so you can send the folder of one model without the other.

### Texture names

A texture that MeshGarage found is named after its model, material, and map:

```
<model>_<material>_<map>.<extension>
```

The material is part of the name only if the model has several materials. The maps are named BaseColor, Normal, Metallic, Roughness, AO, Emissive, Opacity, and Specular. The name of a packed map has one letter per channel, for example ORM. If a texture holds only Roughness in the green channel and Metallic in the blue channel, its map is named MetallicRoughness. A UDIM tile keeps its number.

A texture keeps its own name in three cases:

- The model file itself names the texture, and the copied model must still find it.
- Its name already starts with the name of the model or the material and contains the name of the map.
- It is an image from the board that is connected to a slot.

## Other files of the project

- Images from the board go into the `_References` folder, and the HDRI map goes into the `_HDRI` folder.
- Files that are next to a model and that the model needs are copied with it. For a `.gltf` file, these are the `.bin` file and the images. For an OBJ file, this is the `.mtl` file.
- An image with a wrong extension is saved with the correct one: the extension `.png` of a JPEG file is changed to `.jpg`.

## See also

- [Save and open projects](projects.md)
- [Group cards](../board/groups.md)
- [Rename models](../board/rename.md)

---

[← Save and open projects](../output/projects.md) | [Contents](../README.md) | [Preferences →](../reference/preferences.md)
