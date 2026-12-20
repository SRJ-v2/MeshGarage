**English** | [Русский](../../ru/getting-started/install.md)

# Install and start MeshGarage

This page lists the system requirements and shows how to install MeshGarage, start it for the first time, and choose the interface language.

## System requirements

| | Minimum | Recommended |
|---|---|---|
| System | Windows 10, 64-bit | Windows 11, 64-bit |
| Processor | 4 cores | 6 to 8 cores: heavy models open faster |
| Graphics card | DirectX 12 or Vulkan, 4 GB of video memory | 8 GB of video memory or more |
| RAM | 8 GB | 16 GB; 32 GB for models of hundreds of millions of triangles |
| Disk | About 100 MB for the application | A few more gigabytes for the model cache |

You do not need a graphics card with hardware ray tracing. The **RT Shadow** option and the render quality settings **Shadows** and **Render** work on any supported graphics card. The faster the graphics card, the less time they take.

## Install with the installer

1. Run `MeshGarage-<version>-Setup.exe`, and then select **Install for me only** or **Install for all users**. You need administrator rights only to install for all users.

   The installer is not digitally signed yet, so Windows might warn you about an unrecognized app. To continue, click **More info**, and then click **Run anyway**.

2. Read the license agreement and accept it.
3. Select the application folder and, if you want, another place for the model cache.
4. Select the file formats that you want to associate with MeshGarage. Project files (`.meg`, `.meprj`) are always associated.
5. Review the summary, and then click **Install**.

MeshGarage keeps all its files in the application folder: the preferences and the last board in the `data` folder, and the model cache in the `cache` folder. If MeshGarage is installed for all users, each user has separate `data` and `cache` folders, in `users\<name of the user folder>` inside the application folder.

The cache holds the data of opened models so that these models open faster the next time. Over time, the cache can grow to tens of gigabytes. If the disk with the application has little free space, select a place on another disk for the cache in the installer. MeshGarage creates its own folder there, `MG_Cache`, and changes nothing outside it.

The program that opens a 3D format by default stays the same. MeshGarage is only added to the **Open with** list in File Explorer.

To update MeshGarage, run the installer of the new version. It keeps the folders and formats that you selected. If you select another place for the cache, MeshGarage moves the cache there. On another disk, and in an installation for all users, it creates a new cache and deletes the old one.

When you uninstall MeshGarage, you are asked whether to delete the preferences, the last board, and the model cache as well. If you click **No**, they stay where they are. If you click **Yes**, the `archives` folder is deleted too. It holds models from ZIP archives that could not be unpacked next to the archive.

Studios that install MeshGarage on many computers can find the switches for a silent installation at [meshgarage.app/deployment](https://meshgarage.app/deployment/).

## Run the portable version

1. Unpack `MeshGarage-<version>-portable.zip` into a folder that you can write to. Do not use a folder that is synchronized with a cloud, such as OneDrive.
2. Run `MeshGarage.exe`.

To update the portable version, close MeshGarage and unpack the new version. Before you start it for the first time, move the `data` and `cache` folders, and the `archives` folder if it exists, into its folder from the folder of the old version.

To move MeshGarage to another disk or computer, close the application and copy its whole folder there. The preferences, the last board, and the cache move with it. Your own model files are not in this folder: to take a board to another computer together with its models, [save a sorted project](../output/sorted-project.md).

You can copy the folder of a version installed only for you in the same way. In its new place, it works as a portable version. If you selected another place for the cache in the installer, that cache stays there, and the copy creates a new one in its own folder. If MeshGarage is installed for all users, unpack the portable version in the new place, and copy your `data` folder, and the `archives` folder if it exists, into it from `users\<name of your user folder>`.

## First start

MeshGarage opens with an empty board. The title bar holds the **Menu** button and the buttons **Outliner** <img src="../img/icons/toolbar-outliner.webp" alt="Outliner button" height="22">, **Text** <img src="../img/icons/toolbar-text.webp" alt="Text button" height="22">, and **Draw** <img src="../img/icons/toolbar-draw.webp" alt="Draw button" height="22">. To open a model, drag its file onto the board.

You do not need an account, a license key, or a network connection. The terms of use are on the [License](../reference/license.md) page.

## Choose the interface language

The first time MeshGarage starts, its interface is in English. To choose another language, do the following:

1. Click **Menu**, and then select **Preferences**.
2. On the **General** page, in the **Language** list, select a language.

The interface switches to the selected language at once. Six languages are available: English, Russian, German, Chinese, Japanese, and Korean.

> [!NOTE]
> This guide gives the names of interface elements in English. If you want the names on screen to match the names in the guide, keep the interface in English.

## What the next start restores

When you close MeshGarage, it remembers the board settings, including the background, the grid, and the lighting. At the next start, the board opens with these settings but without the models.

To make the whole board open again, with its models, images, and text notes, select **Menu** > **Preferences** > **General**, and then clear the **Board Settings Only** checkbox. If you want to keep something for a long time, save it in a project. See [Save and open projects](../output/projects.md).

## Next steps

- [Your first board](first-board.md)
- [Interface](interface.md)
- [Supported formats](../reference/formats.md)

---

[← What MeshGarage is](../getting-started/overview.md) | [Contents](../README.md) | [Your first board →](../getting-started/first-board.md)
