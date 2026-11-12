## An effect does not appear in the game

Check the following in order:

1. Make sure the effect's checkbox is on in the Natural Lighting settings.
2. Check that the settings are not greyed out. See the section about greyed-out settings on this page.
3. For sun shafts and chromatic aberration, open the game's log file `Player.log` and search for lines that start with `[NaturalLighting]`.

The line `Shader not found` or `Could not find shader bundle` means the mod could not load its shader bundle from `Assets/Shaders` in the mod folder. Reinstall the mod from the Steam Workshop. The mod supports Windows and macOS only. Report the problem on GitHub with the log lines if reinstalling does not help.

## The Natural Lighting settings are greyed out

Natural Lighting switches all its effects off when it detects a mod that changes the same lighting values. The checkboxes in **Options**, **Mod Settings**, **Natural Lighting** are then greyed out, and a message names the detected mod.

To fix this, disable the named mod, or select **Enable anyway** in the Natural Lighting settings. The list of conflicting mods is on the [[Natural Lighting]] page.
