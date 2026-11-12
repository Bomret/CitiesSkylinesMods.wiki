# Architecture

The repository is a monorepo of two mods and one shared library. Each mod is a class library for .NET Framework 3.5 (`net35`), the framework version the game supports for plugins. Both mods compile against the game's managed assemblies, so a build needs a local Steam installation of the game.

## Projects

- `mods/RemoveChirper` holds one `GameMod` class. It extends `ChirperExtensionBase` and calls `DestroyBuiltinChirper` when the game creates Chirper.
- `mods/NaturalLighting` holds a `GameMod` class that owns a list of features, the settings, and the translations.
- `libs/Common` holds the code Natural Lighting builds on: the feature base class, the settings store, and the providers described below.
- `unity/NaturalLighting` is not part of the .NET solution. It compiles the shaders (see [[Shader pipeline]]).

## Feature lifecycle

Natural Lighting splits each visual effect into a feature, a class that derives from `Feature<ModSettings>`. This keeps one effect's code, state, and cleanup in one place, and a failure in one feature does not stop the others. `GameMod` wraps every call into a feature in a `try` block and logs the error.

A feature has four phases:

1. `OnLoaded` runs when a level loads. The feature finds the scene objects it needs, stores the game's default values, and applies its effect if the setting is on.
2. `OnSettingsChanged` runs when the player changes a setting. The feature compares the new value with its current one and applies the effect only when the value differs.
3. `OnUnloading` runs when the level unloads. The feature restores the game's default values.
4. `Dispose` runs when the mod is disabled and calls the feature's `OnDispose` for final cleanup.

## Cached scene objects

Unity destroys scene objects, such as the camera and the sun light, when a level unloads. A feature that cached such an object keeps a reference to a destroyed object. Unity's `== null` operator treats a destroyed object as null, but `is null`, `ReferenceEquals`, and `??` do not. A feature therefore checks every cached scene object with `== null` and finds the object again when the check is true. It never skips this check behind state that survives `OnUnloading`. The rule is invariant INV-0001 in `docs/invariants.md`. Breaking it fails silently, for example by leaving the sun shafts off after the player loads a second save.

## Shared services

`GameMod` registers two services in a `ServiceProvider` when the mod is enabled, and each feature reads what it needs in `OnLoaded`.

- `IShaderProvider` loads shaders from the mod's asset bundle.
- `ILutProvider` loads color correction lookup table (LUT) images from `Assets/Luts` as 3D textures.

`ModProvider` reads the loaded plugins from the game's `PluginManager`. Natural Lighting uses it to find its own folder and to detect incompatible mods by their Steam IDs. When it finds one, `GameMod` passes the features a copy of the settings with every effect off, unless the player selected **Enable anyway**.

`ModSettingsStore` serializes the settings class to an XML file in the game's local application data folder and resets to defaults if the file is missing or unreadable. `Translator` reads `.restext` resource files from `Assets/Locales` and picks the string for the game's current language.

## Verification

The repository has no test suite, because the mods run only inside the game and Unity's engine behavior has no test seam outside it. The solution build and its analyzers are the automated check, and a player-facing check happens by hand in the game.
