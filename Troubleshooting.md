## An effect does not appear in the game

Check the following in order:

1. Make sure the effect's checkbox is on in the Natural Lighting settings.
2. Check that the settings are not greyed out. See the section about greyed-out settings on this page.
3. For sun shafts and chromatic aberration, open the game's log file `Player.log` and search for lines that start with `[NaturalLighting]`.

The line `Shader not found` or `Could not find shader bundle` means the mod could not load its shader bundle from `Assets/Shaders` in the mod folder. Reinstall the mod from the Steam Workshop. The mod supports Windows and macOS only. Report the problem on GitHub with the log lines if reinstalling does not help.
