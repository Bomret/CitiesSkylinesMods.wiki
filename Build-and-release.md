# Build and release

A mod reaches players in two steps. A release tags the version and builds the package. You then upload that package to the mod's Steam Workshop item with the `workshop` task.

## Prerequisites

- Cities: Skylines installed through Steam. The mods reference the game's managed assemblies from its install path.
- [mise](https://mise.jdx.dev/), which installs the Node.js and .NET SDK versions that `mise.toml` pins (the current Node.js LTS and .NET 10). The file `global.json` pins the SDK feature band.

Run `mise install` to get both runtimes. Then run `mise run setup` once. It runs `npm ci`, `dotnet restore`, and `dotnet tool restore`, which install the npm dev dependencies and the commit hook and restore the .NET packages and tools.

## Build

Run `dotnet build CitiesSkylinesMods.slnx` from the repository root. The build compiles every mod and runs the `Microsoft.Extensions.StaticAnalysis` analyzers. A passing build shows that a change compiles and passes the analyzers. That is the compile-and-analyzer part of verification, and the Test section adds the rest.

## Test

The tests cover the Workshop upload tool in `apps/WorkshopUpload`, so a change that breaks one of its checks fails a test before it reaches an upload. They are MSTest tests in the project `apps/WorkshopUpload.Tests`. They never run an upload and never contact Steam. The mods and the shared library have no tests, because they run only inside the game. Test a change to a mod by hand in the game, with `publish`.

Two commands run the tests:

- `dotnet test --project apps/WorkshopUpload.Tests` runs the tests alone. It needs no game, no SteamCMD, no Steam login, and no network access.
- `dotnet test --solution CitiesSkylinesMods.slnx` builds every project, as `dotnet build` does, and then runs the tests. Like the build, it needs the game installed.

## Publish

Use `publish` to test a build in the game. Run `mise run publish:<package>`, where the package is `naturallighting` or `removechirper`. The script builds the mod in Release mode into the `publish` folder of the mod. The `DeployToLocalModDirectory` target then copies the build to the game's local mods directory, so you can test it in the game.

## Release

Use `release` only to ship a new version of a mod. Run `mise run release:<package>`. The task runs `setup` first and then uses [semantic-release](https://semantic-release.gitbook.io/), a tool that derives the next version from commit messages, with the plugin `semantic-release-monorepo`. Each mod gets its own version from the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) messages that touch it. The release pushes a tagged commit and a GitHub release to `origin`, so it needs push access to the repository. A release does the following:

1. Computes the next version from the commit messages.
2. Writes the version to `package.json` and the `.csproj` file of the mod.
3. Runs `mise run publish:<package>`.
4. Generates the release notes and writes them to `CHANGELOG.md`.
5. Commits `CHANGELOG.md`, `package.json`, and the `.csproj` file with the message `chore(<package>): release version <version> [skip ci]`.
6. Creates the GitHub release.

The `commit-msg` hook rejects a commit message that does not follow Conventional Commits. The hook runs commitlint. 

## Steam Workshop upload

The release does not upload to the Steam Workshop. The task `mise run workshop:<package>` uploads the build that the release left in the `publish` folder of the mod. It uses SteamCMD, the command-line Steam client. The task never rebuilds the mod, so run it after the release. It runs on macOS only, and each task reaches only its own mod's Workshop item.

The upload changes three things on the item. The content becomes the files of the `publish` folder, without hidden files such as `.DS_Store`. The change note becomes the newest section of the mod's `CHANGELOG.md`, without links and commit or issue references. The description becomes the text of `mods/<mod>/SteamWorkshop.md`. The item's title, preview image, and visibility stay as they are.

SteamCMD's item file has no escape sequences, so a straight double quote (") cannot go up as it is. The task changes each straight double quote in the change note and the description to a typographic quote. An opening quote (“) goes at the start of the text, after a space, tab, or line break, or after `(`, `[`, or `{`. A closing quote (”) goes everywhere else. Every other character goes up unchanged, so `SteamWorkshop.md` can keep its straight quotes.

Before it contacts Steam, the task checks the build. It stops with a one-line reason in these cases:

- The build or its `PreviewImage.png` is missing.
- The build's version differs from the version in `package.json`, or the version is a prerelease.
- The build targets another ICities version (major.minor) than the game installed on this Mac.
- The newest `CHANGELOG.md` section names another version, or the change note is longer than 1,000 characters.
- The path of the task's temporary content folder holds a straight double quote.

To prepare the first upload on a Mac:

1. Install SteamCMD with `brew install --cask steamcmd`.
2. Set `STEAM_USER` to your Steam username, for example in the git-ignored `mise.local.toml` under `[env]`.
3. Quit the Steam client. A real upload stops while the client runs. A dry run does not check for it.

To upload a release:

1. Run `mise run workshop:<package> -- --dry-run`. The task runs every check and shows the change note, the description, and the file list, with the quotes converted. It does not contact Steam.
2. Run `mise run workshop:<package>`. SteamCMD asks for your password and, on the first login, your Steam Guard code. The task never reads or stores either.

After SteamCMD exits, the task reads the item through the public Steam Web API every 15 s. It waits up to 5 min, or up to 1 min when SteamCMD exited with an error. It waits for the item's update time or its description to change. Steam keeps the update time when an upload changes only the description, so a changed description also counts. When SteamCMD exited 0 and the item already held the converted description before the upload, nothing changes, so the task compares the first read at once. The task compares the live description with `SteamWorkshop.md` with its quotes converted, and reports one of three results:

- Exit code 0: the item changed, or SteamCMD exited 0 on an item that already held the description, and the live description matches.
- Exit code 1: the live description differs. The message names the first difference. Fix the live description on the item page.
- Exit code 2: neither the update time nor the description changed in that time, so the result is unverified. The message names SteamCMD's exit code. Check the item page.

