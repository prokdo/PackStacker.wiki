[[🇬🇧 EN]](Quick-Start) | [[🇷🇺 RU]](Quick-Start-RU) · [Home](Home)

# Quick start

PackStacker combines several **resource packs** or several **data packs** for Minecraft Java Edition. Inputs can be ZIP archives or unpacked folders with `pack.mcmeta` at their root. Do not mix the two pack types in one operation.

## Choose a download

Check [GitHub Releases](https://github.com/prokdo/PackStacker/releases) for a build for your OS. If there is no suitable release, see the [source repository](https://github.com/prokdo/PackStacker#documentation) for build instructions.

| Variant | Contents |
| --- | --- |
| Linux x64 `.tar.gz` or Windows x64 `.zip`, `gui` | `packstacker-gui` and `packstacker-cli` |
| Linux x64 `.tar.gz` or Windows x64 `.zip`, `headless` | `packstacker-cli` without Qt |

Extract the **whole** archive and open `bin/`. On Windows, executables end in `.exe`. Do not copy the GUI executable out by itself: its runtime files and plugins are part of the distribution. Linux builds may require system libraries.

## Combine your first stack

1. Choose packs of the same type that support the same target **pack format**. This is a number or a `major.minor` pair, not a Minecraft version such as `1.21`.
2. Put the pack whose files should usually win at the top in the [GUI](GUI), or pass it first in the [CLI](CLI).
3. Choose a **new** output path outside every input pack. Export a ZIP or a directory.
4. Place the result in Minecraft's `resourcepacks` folder for resource packs or the world's `datapacks` folder for data packs. Test it in game; PackStacker does not validate every game reference or simulate rendering.

The source packs are not edited. Do not change their contents while PackStacker is reading them. The tool does not convert between Minecraft versions.

Next: [How files are combined](Merge-Rules) · [Troubleshooting](Troubleshooting).
