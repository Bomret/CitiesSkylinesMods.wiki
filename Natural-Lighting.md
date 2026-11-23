
# Natural Lighting

Natural Lighting adjusts the in-game lighting of Cities: Skylines to look more natural. The game tints everything yellow by default, and shadows on buildings look harsh. The mod removes the tint and softens those shadows without any setup. It needs no configuration, and it does not use Harmony, so it also runs on Apple Silicon hardware. It does not change save files.

Use Natural Lighting when you want a better look with no tuning. If you want fine control over every lighting value, a mod such as Render It! or Lumina fits better.

## What the mod changes

The mod has five effects. Each effect has its own setting, and you can switch it on or off while you play.

- **Natural sunlight** replaces the sunlight color over the day with a whiter gradient. This removes the yellow tint.
- **Softer shadows on buildings** replaces the ambient light color that lights the sides of buildings. Shadows on buildings look less dark and harsh.
- **Natural Lighting LUT** replaces the game's color correction lookup table with a table that ships with the mod. A LUT (lookup table) maps each input color to a graded output color. You can leave this off and use any other LUT you like.
- **Sun shafts** draws light rays (also called god rays) from the sun. The rays follow objects that block the sun, such as trees and buildings. The rays fade out smoothly as the sun leaves the screen.
- **Chromatic aberration** shifts the color channels slightly, radially from the center of the screen, like a camera lens. This effect is off by default.

All effects except chromatic aberration are on by default.

## Settings

Open **Options**, then **Mod Settings**, then **Natural Lighting**. The group **General Settings** holds one checkbox for each effect. A change applies at once if a city is loaded, and the mod saves it to `Natural Lighting.xml` in the game's local application data folder. The mod ships translations of its settings menu in German, English, Spanish, French, Korean, Polish, Portuguese, Russian, and Simplified Chinese.

## Compatibility

The mod supports game version 1.19.2-f3. The mod conflicts with Daylight Classic, Softer Shadows, Render It!, Lumina, Sun Shafts, Sun Shafts (Chinese), and PostProcessFX - Multi-platform, because those mods change the same lighting values.

When the mod detects a conflicting mod, it switches all its effects off. The settings panel then shows a message that names the first conflicting mod among the loaded mods. If several conflicting mods are enabled, the panel names only that one and does not list the others. You have two options:

1. Disable the conflicting mods.
2. Select **Enable anyway** in the Natural Lighting settings.

With **Enable anyway**, every enabled mod applies its values and the result is a mix of them. The game does not crash. Use this only if you know the conflicting mods well, for example to start from Natural Lighting and then fine tune with Render It! or Lumina.

See [[Troubleshooting]] if the effects do not appear.


