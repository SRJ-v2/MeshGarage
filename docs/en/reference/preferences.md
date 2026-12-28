**English** | [Русский](../../ru/reference/preferences.md)

# Preferences

The **Preferences** window holds the settings of MeshGarage itself: the language, the interface size, startup, display quality in PBR, keyboard shortcuts, mouse actions, and AI agent connections. These settings apply to every board. The settings of a single board, such as the background and the lights, are in the board menu. See [Background, grid, and guides](../board/board-settings.md).

To open the window, click **Menu** and select **Preferences**. Every change takes effect immediately and is saved.

![The Preferences window with the General page open.](../img/reference/preferences_general.webp)

## General page

### Interface group

- **Language**

  The interface language: English, Russian, German, Chinese, Japanese, or Korean.

- **Interface Size**

  The size of all menus, panels, and windows of the application, including their text and everything else in them. To make a single menu, panel, or window larger or smaller, hover over it, hold `Ctrl`, and scroll the mouse wheel. If you move the slider after that, all menus, panels, and windows return to one size. **Reset** sets the size back to 100%.

### Units group

- **New Models**

  The units that are used for an imported model when its file does not store units. The option has three values: **3D Print (mm)**, **CG, Meters**, and **CG, Centimeters**. You can change the units of any card in its card menu. See [Units and model size](../viewing/units.md).

### Model Files group

- **Open Models from File Explorer on One Board**

  Double-clicking a model file in File Explorer opens a window with that model. The next models from File Explorer are added next to it on the same board. When the checkbox is cleared, each model opens in its own window. The checkbox is cleared by default.

### HDRI Files group

- **Load HDRI Files into the Board Light**

  An `.hdr` or `.exr` file is loaded as an HDRI map and lights the board. This happens when you drag the file onto the board, open it from the menu, or open a ZIP archive that contains it. Textures of the models in the archive stay textures. An `.exr` file dropped on a model card becomes a texture of that model. When the checkbox is cleared, HDRI files open as image cards.

### Startup group

- **Restore the Board on Startup**

  MeshGarage restores the board that was open when you closed the application: either the whole board or only its settings. The next checkbox decides which.

- **Board Settings Only**

  Restores only the board settings, for example the background, the grid, the guides, and the lighting. To reopen the models, images, and text notes as well, clear the checkbox.

Both checkboxes are selected by default, so the board opens empty but keeps its settings. The line under the checkboxes shows what will open the next time you start MeshGarage.

## Rendering page

### PBR Quality group

- **Supersampled Shading**

  Smooths the small details of models in PBR so that they flicker less while the model rotates. On a model with many triangles, this option usually does not slow down the display. When a model with few triangles fills the whole screen, the display can slow down. Clay and the Normals view are not affected. The checkbox is cleared by default.

### Tone Mapping (PBR) group

- **Tone Mapping**

  The method that converts the brightness of models in PBR to the colors of the screen. It sets the look of bright highlights. The option does not affect Clay.

| Value | Result |
|---|---|
| **Auto** | **PBR Neutral** under HDRI lighting, and **None** under studio lights alone. |
| **None** | No tone mapping: everything brighter than white becomes white. |
| **PBR Neutral** | Bright highlights roll off smoothly to white and keep their detail. Midtones become slightly darker. |
| **AgX** | Bright highlights fade smoothly into white and lose their color, as on film. |

- **Exposure**

  The brightness of all models in PBR, in stops: +1 doubles it, -1 halves it, and 0 leaves it unchanged.

## Keyboard page

The page lists all keyboard shortcuts by group: **Board and Cards**, **Lights**, **Material**, **View Tools**, **Animation**, and **Scene Editor (Fixed)**.

- To assign another key, click the button that shows the current key, and then press the new key. To keep the current key, press `Esc`.
- Keys in a gray frame cannot be changed.
- If you assign the key of one action to another action, the first action is left without a key, and its button reads **Not Set**.
- To find a key, type part of the action name or the key itself in the search box.

[Keyboard and mouse](shortcuts.md) lists all default shortcuts.

## Mouse page

- **Modifier Keys**

  The keys that you hold during mouse actions. With them, you rotate the HDRI map, copy a card, add a card to the selection, and resize a card. You also use them to scale the menus, panels, and windows of MeshGarage.

- **Mouse Buttons**

  The mouse buttons that pan the board and move the MeshGarage window across the desktop.

- **Built-in (Fixed)**

  Mouse actions that cannot be changed.

- **Reset to Defaults**

  Restores the defaults for all keys and mouse buttons.

## AI Agents page

- **Allow Agent Control**

  Lets AI agents and scripts on this computer control the open board. The checkbox is cleared by default. The line under it shows whether MeshGarage is waiting for commands. Agents can read model files even without this permission.

- **Command Line** and **MCP Server**

  Two ways to connect an agent. Each has a **Copy** button. The **Add to LM Studio** button in the **MCP Server** group adds MeshGarage to LM Studio.

See [AI agents](ai-agents.md).

## Where the settings are stored

The settings are stored in the `data` folder of the application, not in a project. When you send a project to someone, your shortcuts and your interface language do not go with it.

In the installed version, each user of the computer has separate settings. People who use the same portable copy share its settings, its last board, and its model cache.

## See also

- [Keyboard and mouse](shortcuts.md)
- [AI agents](ai-agents.md)
- [Save and open projects](../output/projects.md)

---

[← Save a sorted project](../output/sorted-project.md) | [Contents](../README.md) | [Keyboard and mouse →](../reference/shortcuts.md)
