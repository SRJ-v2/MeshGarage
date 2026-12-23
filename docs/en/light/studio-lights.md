**English** | [Русский](../../ru/light/studio-lights.md)

# Studio lights

The studio lights are a set of three lights: **Key Light**, **Fill Light**, and **Rim Light**. They light every card the same way, so you can compare models under equal conditions. This page describes the options of the lights and the ways to change their direction and brightness.

![The Light panel in the board menu with the three lights and the Ambient slider.](../img/light/studio-lights_panel.webp)

## Where the lights are

To open the board menu, right-click an empty area of the board. The lights are in the **Light** panel, in the **Studio Lights** section.

The lights are tied to the view, not to the model. No matter how you orbit the model, each light stays in the same place relative to the screen. You can therefore look at any side of the model in the same light.

## Studio light options

- **Studio Lights**

  Turns the three lights on or off for cards in PBR mode. Cards in Clay mode are always lit by them, even when the switch is off. While the switch is off, the options of the lights are hidden in the menu.

- **Key Light**

  The main light. It is placed in front of the model and sets the direction of the light. In renders, it also sets the direction of the shadows.

- **Fill Light**

  A weaker light in front of the model. It brightens the side that the key light does not reach.

- **Rim Light**

  A light behind the model. It adds a bright rim along the silhouette.

All three lights have the same controls:

- A square field with a dot <img src="../img/icons/lamp-direction-sphere.webp" alt="light direction field" height="22">. To set the direction of the light, drag the dot.
- **Color**: the color of the light.
- **Intensity**: the brightness. At a value of 0, the light is off.

- **Ambient**

  Light from all sides. It brightens the shadows.

- **Show on Cards**

  If the checkbox is selected, every lit card shows where the lights are placed around the model. If the checkbox is cleared, a light is visible on the cards only while you hold the key of that light.

## Adjust the lights with keys

You can change the direction and the brightness of the lights interactively while the cursor is over a model card.

1. Hover over a model card.
2. Hold the key of a light: `Q` for the key light, `W` for the fill light, or `E` for the rim light.

   The light appears on the card with its name and its brightness value.

3. To set the direction of the light, move the mouse while you hold its key.
4. To set the brightness, scroll the mouse wheel while you hold the key.
5. Release the key.

The change applies to all cards on the board. The lighting settings are saved with the board.

[![The key light moves around the model while the Q key is held.](../img/light/studio-lights_key.webp)](../img/light/studio-lights_key.mp4)

## Reset the lights

The **Reset Global Lighting** button at the bottom of the board menu returns the lights and the **Ambient** option to their default values. It also removes the HDRI map from the board.

## Limits of the studio lights

- The Normals view has no lighting.
- A card that uses the lights of its own file ignores the studio lights of the board. See [Cameras and lights of a file](../animation/file-cameras-lights.md).

## See also

- [HDRI lighting](hdri.md)
- [AO Shadow and RT Shadow](shadows.md)
- [Clay, PBR, and the Normals view](../viewing/shading.md)

---

[← Hide objects and explode a model](../viewing/parts.md) | [Contents](../README.md) | [HDRI lighting →](../light/hdri.md)
