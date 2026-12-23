**English** | [Русский](../../ru/light/shadows.md)

# AO Shadow and RT Shadow

The **AO Shadow** and **RT Shadow** options add shadows that the studio lights do not produce. **AO Shadow** darkens recesses and joints on all cards on the board at once. **RT Shadow** is turned on for each card separately and shows the exact shadow that the model casts on itself.

The main difference between the two is the way the shadows are computed. **AO Shadow** computes shadows fast, in real time, and puts almost no load on the computer, so you can leave it on all the time. **RT Shadow** computes its shadow with true ray tracing. Such a shadow is more accurate, but computing it puts a noticeable load on the graphics card, especially with a heavy model. Turn on **RT Shadow** only on the cards where you need an exact shadow.

![One model without shadows (1), with AO Shadow (2), and with RT Shadow (3).](../img/light/shadows_compare.webp)

In the image, 1 is the model without shadows, 2 is the model with **AO Shadow**, and 3 is the model with **RT Shadow**.

| | **AO Shadow** | **RT Shadow** |
|---|---|---|
| Acts on | All cards on the board | Each card separately |
| Where it is | Board menu, **Light** panel | Card menu, **View** panel |
| Computation | Fast, in real time | Ray tracing |
| Load on the computer | Low | Noticeable |
| When it appears | Immediately | After a few seconds |
| Accuracy | Approximate | Exact |

## AO Shadow

The **AO Shadow** option darkens the places that receive less light: creases, corners, and the joints between objects. These shadows make the shape of the model easier to see.

Right-click an empty area of the board, and in the **Light** panel, turn on **AO Shadow**.

- **AO Intensity**

  How dark the shadow is.

- **AO Radius**

  How far the shadow spreads from a crease. The radius is set as a fraction of the model size, so the shadow looks the same at any board zoom.

- **AO Contrast**

  How sharp the edges of the shadow are.

**AO Shadow** is off by default. On a board with many cards, it slightly slows down the display.

## RT Shadow

The **RT Shadow** option shows how much each point of the surface is shaded by the rest of the model. Use it where **AO Shadow** only approximates the shadows: in undercuts, in deep cavities, and on objects that shade one another.

1. Open the card menu.
2. In the **View** panel, turn on **RT Shadow**.

   The shadow appears after a few seconds and gradually becomes cleaner.

3. Adjust the look of the shadow.

- **RT Shadow Strength**

  How dark the shadows are.

- **RT Shadow Color**

  The tint of the shadows.

If you orbit the model, the shadow is computed again.

The **RT Shadow** option is unavailable in these cases:

- Animation is on for the card, or the skeleton is shown in place of the mesh.
- At least one bone is rotated, the weights of a bone are shown, or the weight of a blend shape is set by hand.
- The Normals view, the exploded view, or the **Physics** option is on for the card.
- A sub-object of the model is hidden in the Outliner.
- The card shows only the objects with the error that is selected in the **Mesh Analysis** section.
- The card is a scene card.

On a sliced card, you can turn on the option, but the shadow is not visible. To see the shadow, turn off **Slice**.

## Shadows in rendered images

In the render window, shadows are set separately. With the **Shadows** or **Render** quality, ray-traced shadows appear on the model and on the floor under it. See [Render an image](../output/render-image.md).

## See also

- [Studio lights](studio-lights.md)
- [HDRI lighting](hdri.md)
- [Render an image](../output/render-image.md)

---

[← HDRI lighting](../light/hdri.md) | [Contents](../README.md) | [Clay materials →](../materials/clay.md)
