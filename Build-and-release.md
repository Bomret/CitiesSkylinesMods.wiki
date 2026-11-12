# Build and release

A mod reaches players in two steps. A release tags the version and builds the package. You then upload the package to the Steam Workshop by hand from the game.

## Prerequisites

- Cities: Skylines installed through Steam. The mods reference the game's managed assemblies from its install path.
- The Node.js version in `.nvmrc` and the .NET SDK version in `global.json`. The script `setup-dev.ps1` (PowerShell 7) installs both into user-local folders.
- The package manager pnpm.

Run `pnpm install` once. Its `postinstall` step restores the .NET packages and tools.

## Build

Run `dotnet build CitiesSkylinesMods.slnx` from the repository root. The build compiles every mod and runs the `Microsoft.Extensions.StaticAnalysis` analyzers. Because the repository has no tests, a passing build is the check that a change compiles and passes the analyzers.

## Publish

Use `publish` to test a build in the game. Run `pnpm --filter <package> run publish`, where the package is `naturallighting` or `removechirper`. The script builds the mod in Release mode into the `publish` folder of the mod. The `DeployToLocalModDirectory` target then copies the build to the game's local mods directory, so you can test it in the game.

## Release

Use `release` only to ship a new version of a mod. Run `pnpm --filter <package> run release`. The script uses [semantic-release](https://semantic-release.gitbook.io/), a tool that derives the next version from commit messages, with the plugin `semantic-release-monorepo`. Each mod gets its own version from the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) messages that touch it. The release pushes a tagged commit and a GitHub release to `origin`, so it needs push access to the repository. A release does the following:

1. Computes the next version from the commit messages.
2. Writes the version to `package.json` and the `.csproj` file of the mod.
3. Runs `publish`.
4. Writes `CHANGELOG.md` and commits the changed files.
5. Creates the GitHub release.

The `commit-msg` hook rejects a commit message that does not follow Conventional Commits. The hook runs commitlint. 

## Steam Workshop upload

The release does not upload to the Steam Workshop. After the release, open the mod in the game's Content Manager and upload it from there. The listing text for each mod is in `mods/<mod>/SteamWorkshop.md`.
