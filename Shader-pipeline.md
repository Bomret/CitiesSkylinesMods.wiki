# Shader pipeline

The sun shafts and chromatic aberration effects use custom shaders. Cities: Skylines mods are plain .NET assemblies and cannot compile shaders, so the shaders are compiled in Unity and shipped as an asset bundle. The bundle is a binary file, and each platform needs its own copy.

## Build the bundle

The Unity project `unity/NaturalLighting` holds the shader sources in `Assets/Shaders`. The project is set up for Unity 5.6.7f1.

1. Open `unity/NaturalLighting` in Unity 5.6.7f1.
2. Select **NaturalLighting**, then **Build Natural Lighting Shader Bundle (All Platforms)**. The entry **(Current Platform Only)** builds for the editor's platform.
3. Find the bundles in `Assets/StreamingAssets/Windows/naturallighting` and `Assets/StreamingAssets/macOS/naturallighting`.
4. Copy each bundle to `mods/NaturalLighting/Assets/Shaders/<Windows|macOS>/` in the mod, and commit the files.

The editor script `Assets/Editor/SunShaftsBuilder.cs` assigns every `.shader` file under `Assets/Shaders` to one bundle named `naturallighting`. The script comment notes that Unity 5.6 prefers lowercase bundle names.

## Load the bundle

`ShaderProvider` in `libs/Common` picks the platform folder from the running platform, `Windows` or `macOS`, and loads the file with the bundle's name from `Assets/Shaders/<platform>` in the mod folder. It supports no other platform. It caches the loaded bundles and shaders. It unloads the bundles only when its `Dispose` method runs, and the mod's `OnDisabled` method disposes the features but not the provider. A feature asks for a shader by name, for example `GetShader("SunShafts", "naturallighting")`.

If the provider cannot find or load the bundle, it logs a warning or an error and returns no shader, and the feature does not enable its effect.
