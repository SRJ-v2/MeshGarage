**English** | [Русский](../../ru/light/hdri.md)

# HDRI lighting

An HDRI map holds the light of a real place or of a studio as a panoramic image. MeshGarage lights cards in PBR mode with such a map, and the same map is visible in the reflections. A material looks the way it would look in that place. A board has one HDRI map for all its models. The map is loaded from an `.hdr` or `.exr` file.

![Cards in PBR mode lit by an HDRI map, with the Show on Cards checkbox selected.](../img/light/hdri_cards.webp)<br><sub>Models: [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock (Poly Haven, CC0); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0); HDRI: [San Giuseppe Bridge](https://polyhaven.com/a/san_giuseppe_bridge) by Greg Zaal (Poly Haven, CC0)</sub>

## Load an HDRI map

You can load a map in any of these ways:

- Drag an `.hdr` or `.exr` file from File Explorer onto the board.
- Select **Menu** > **Open Project or Model**, and then select the file.
- Right-click an empty area of the board. In the **Light** panel, turn on **HDRI**, and then click **Load HDRI** or drag the file onto this button.

If only the studio lights were on before you loaded the map, loading turns on the **HDRI** switch and turns off the **Studio Lights** switch. In this case, only the environment lights the cards in PBR mode. You can turn on the studio lights and HDRI together or one at a time. See the "HDRI with the studio lights" section.

> [!NOTE]
> An `.exr` file dropped on a model card becomes a texture of that model. To use the file as the lighting of the board, drag it onto an empty area of the board.

## HDRI options

The options are in the board menu, in the **Light** panel, in the **HDRI** section.

- **Show on Cards**

  Shows the HDRI map behind the model on every card in PBR mode.

- **Auto Exposure**

  Adjusts the brightness of the map so that maps of different brightness light the models equally. The label of the checkbox shows the correction in EV.

- **HDRI Exposure**

  An additional brightness correction in EV. Each unit doubles the brightness.

- **Rotation**

  Rotates the map around the vertical axis.

- **Clear**

  Removes the map from the board.

To select another map, click the button that shows the file name, or drag a new file onto that button.

## Rotate the HDRI map

1. Hover over a model card.
2. Hold `R` and move the mouse left or right.

   The light and the reflections rotate on all cards.

3. Release the key.

You can also rotate the map without the `R` key: hold `Shift` and drag left or right across the board with the left mouse button.

[![The HDRI map rotates around the models while the R key is held.](../img/light/hdri_rotate.webp)](../img/light/hdri_rotate.mp4)<br><sub>Models: [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock (Poly Haven, CC0); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0); HDRI: [San Giuseppe Bridge](https://polyhaven.com/a/san_giuseppe_bridge) by Greg Zaal (Poly Haven, CC0)</sub>

## HDRI with the studio lights

In the **Light** panel, turn on both **Studio Lights** and **HDRI**. The environment then provides the overall light and the reflections, and the studio lights add directional light.

You cannot turn off both the studio lights and HDRI: one of the two always stays on.

## What HDRI affects

- Cards in PBR mode receive light and reflections from the map.
- Cards in Clay mode are still lit by the studio lights. A Clay material with reflections, such as **Steel** or **Gold**, reflects the HDRI map instead of the built-in studio.
- If the **Tone Mapping** option is set to **Auto**, highlights that are too bright are softened under HDRI light. See [Preferences](../reference/preferences.md).

The HDRI map is saved with the board. A sorted project stores a copy of the map file.

## HDRI files as images

By default, MeshGarage loads `.hdr` and `.exr` files as the HDRI map. This happens when you drag a file onto an empty area of the board or open it with the **Open Project or Model** command. To open such files as image cards instead, select **Menu** > **Preferences** > **General** and clear the **Load HDRI Files into the Board Light** checkbox.

## See also

- [Studio lights](studio-lights.md)
- [PBR materials and glass](../materials/pbr.md)
- [Clay materials](../materials/clay.md)

---

[← Studio lights](../light/studio-lights.md) | [Contents](../README.md) | [AO Shadow and RT Shadow →](../light/shadows.md)
