**English** | [Русский](../../ru/materials/pbr.md)

# PBR materials and glass

A card in PBR mode shows the materials of the model with their textures. The sliders of the **Material** panel in the card menu set the values that the textures do not provide. You can change these values for all materials at once or for one material. In the same panel, you can turn a material into glass. The model file does not change.

![The Material panel of a card in PBR mode: a color swatch and sliders.](../img/materials/pbr_panel.webp)

## Material values

- **Base Color**

  The color of the whole model. The colors and the textures of all its materials are multiplied by this color. For a model with textures, the color is white by default. It acts on all materials, even when only one of them is selected.

- **Roughness / Gloss**

  The gloss of the surface, from matte at the left end of the slider to glossy at the right end. The `[` and `]` keys change the value for the selected card.

- **Metal**

  At 0, the material looks like a nonmetal. At 1, it looks like a metal.

- **Reflections**

  How strongly a nonmetal surface reflects light when you view the surface head-on.

- **Clear Coat**

  An extra glossy layer over the material, as on car paint.

- **Coat Gloss**

  The gloss of the clear coat. The slider is available while **Clear Coat** is above 0.

- **Glass**

  How much light passes through the material. At 0, the material is opaque. See the "Glass" section.

For a material with textures, some of the sliders have no effect:

- **Roughness / Gloss** and **Metal** have no effect if the material has any of these textures: Roughness, Metallic, or AO. The values come from the textures and from the model file.
- **Clear Coat** and **Coat Gloss** affect only materials without textures.

When a card switches to PBR mode, **Base Color** and **Roughness / Gloss** return to their default values. The same happens if you press `2` when the card is already in this mode. The values that you set for individual materials are kept.

## Edit one material

By default, the sliders change all materials of the model, and the line under the sliders reads **All Materials**. To change only one material, select it in any of these ways:

- With the card menu open, click the model where the material is.
- Hover over the model where the material is, and press `K`. If the card menu is closed, it opens. A card in Clay mode switches to PBR mode.
- In the **Textures** panel, click the name of the material in the table.

The line under the sliders now shows the name of the material, and the sliders change only that material. When you click the model or press `K`, the objects that use this material flash green.

- A material with its own values is marked with `*`.
- The **Use the Card Values** button returns the material to the shared values of the card.
- The cross <img src="../img/icons/material-line-cross.webp" alt="cross at the end of the material line" height="22"> at the end of the line switches back to editing all materials.

## Glass

The **Glass** slider turns a material into glass. MeshGarage shows thin glass the way game engines do: the surface has no thickness, and it both transmits and reflects light. Thin glass suits windows, lenses, visors, and bottles.

1. Select a material as described in "Edit one material."
2. Drag the **Glass** slider.

   The higher the value, the more light passes through the material.

If the material has an Alpha texture, the texture sets where the glass is more transparent.

To make the material opaque again, return the **Glass** slider to 0.

![A lantern with an opaque globe (1) and the same lantern with a glass globe (2).](../img/materials/pbr_glass.webp)<br><sub>Model: [Lantern 01](https://polyhaven.com/a/Lantern_01) by Rajil Jose Macatangay (Poly Haven, CC0)</sub>

### Glass assigned automatically

- If the file says that a material transmits light, the material becomes glass immediately. MeshGarage reads the transmission parameter in glTF files, the transparency of materials in FBX files, and the glass materials in MTL files.
- Any other material becomes glass if its name suggests glass: glass, lens, window, visor, and similar words in several languages. Its **Glass** value starts at 0.5. Names such as `lens_body` and `window_frame` stand for a housing or a frame, not for glass, so these materials stay opaque.

If an object is transparent after import but should not be, select its material and return the **Glass** slider to 0. If the slider is already at 0, the transparency is set in the model file itself. You can change it in the program in which the model was made.

### Known limitations of glass

- Where two glass objects intersect, they might be drawn in the wrong order.
- **AO Shadow** and **RT Shadow** ignore glass.

## Other options in the panel

The **Vertex Color** and **Back Faces** options are described in [Clay, PBR, and the Normals view](../viewing/shading.md).

## See also

- [Textures and slots](textures.md)
- [HDRI lighting](../light/hdri.md)
- [Clay materials](clay.md)

---

[← Clay materials](../materials/clay.md) | [Contents](../README.md) | [Textures and slots →](../materials/textures.md)
