**English** | [Русский](../../ru/materials/clay.md)

# Clay materials

In Clay, one material without textures covers the whole model. By default, this material is matte gray clay, which shows the shape best. You can make the material look like plastic, metal, ceramic, or translucent resin, for example to present a model made for 3D printing. The model file does not change.

![One model in eight cards with different Clay presets.](../img/materials/clay_presets.webp)

## Select a preset

1. Open the card menu.
2. In the header of the **Material** panel, make sure that **Clay** is selected.
3. In the **Material** row, click the button, and then select a preset.

| Presets | Look |
|---|---|
| **Clay** | Matte clay, the default |
| **Glossy Plastic**, **Matte Plastic**, **Rubber** | Nonmetals with different amounts of gloss |
| **Steel**, **Satin Aluminium**, **Dark Gunmetal**, **Brass**, **Copper**, **Gold** | Metals |
| **Painted Metal**, **Ceramic** | A glossy coat over the surface |
| **Fabric**, **Paper** | Soft matte surfaces |
| **Clear Resin**, **Amber Resin**, **Frosted Resin** | Resin that lets light through |

A preset without its own color keeps the color of the card.

## Material options

The options are in the **Material** panel. If you select a preset and then change a value, **(changed)** appears after the name of the preset.

- **Clay Color**

  The color of the material.

- **Roughness / Gloss**

  The gloss of the surface, from matte at the left end of the slider to glossy at the right end. The `[` and `]` keys change the gloss of the selected card.

- **Metal**

  At 0, the material looks like a nonmetal. At 1, it looks like a metal. A metal tints its reflections with its own color.

- **Reflections**

  How strongly the material reflects the environment.

- **Clear Coat**

  An extra glossy layer over the material, as on car paint.

- **Coat Gloss**

  The gloss of the clear coat, from satin to mirror-like. The slider is available while **Clear Coat** is above 0.

- **Sheen**

  A soft glow along the edges of the model, as on velvet.

- **Transmission**

  How much light passes through the model. Above 0, the material looks like resin. At 0, it is opaque.

- **Cloudiness**

  How milky the resin looks. The higher the value, the more the light scatters inside the model. The slider is visible while **Transmission** is above 0.

- **Tint Depth, mm**

  The thickness at which the resin reaches its full color. At a low value, even thin areas are deeply colored. The slider is visible while **Transmission** is above 0.

## What the material reflects

A glossy or metallic Clay material reflects the environment. While no HDRI map is loaded, the material reflects a built-in studio with lights in the same positions as the studio lights. If you change the direction of a light with the `Q`, `W`, or `E` key, the reflection of that light moves too. If an HDRI map lights the board, the material reflects that map. See [HDRI lighting](../light/hdri.md).

## Resin

A material whose **Transmission** value is above 0 looks like resin. Light passes through the model and is refracted at its surface. The thicker an area is, the darker and more saturated its color. Inner details show through the model, for example the joints of a print-in-place toy.

Thickness is measured in millimeters, so the look of the resin depends on the units of the card. See [Units and model size](../viewing/units.md).

![A chess rook with an opaque material (1) and with a resin preset (2): the spiral staircase inside is visible through the resin.](../img/materials/clay_resin.webp)

> [!NOTE]
> A sliced model and the objects in a scene card are shown opaque.

## Custom presets

Open the list of presets in the **Material** row. The list has these commands:

- **Save as Preset**: saves the current values as a new preset. Type a name and click **Save**. If a preset with this name already exists, the button is named **Replace**.
- **Update**: writes the current values to the selected preset.
- **Delete**: deletes the selected preset.
- **Restore Built-in Presets**: brings back the presets that come with MeshGarage. If you changed one of these presets, your changes to it are lost.

Presets are stored in MeshGarage, not in the project file, so they are available on every board.

## Clay and PBR

When you switch a card to PBR and back, the card keeps the selected preset and your changes to it. If you did not select a preset and changed only the color and the gloss, they return to their default values. If you press `1` when the card is already in Clay, the material becomes plain clay again.

In the shared menu of the selection, a change to the material applies to every selected card. In a scene card, each object has its own Clay material. See [Scene cards](../scenes/scenes.md).

## See also

- [Clay, PBR, and the Normals view](../viewing/shading.md)
- [Studio lights](../light/studio-lights.md)
- [3D print checks](../print/print-checks.md)

---

[← AO Shadow and RT Shadow](../light/shadows.md) | [Contents](../README.md) | [PBR materials and glass →](../materials/pbr.md)
