[[🇬🇧 EN]](Troubleshooting) | [[🇷🇺 RU]](Troubleshooting-RU) · [Home](Home)

# Troubleshooting

| Symptom | What to check |
| --- | --- |
| A pack is missing or rejected | Check that `pack.mcmeta` is at the root of the folder or ZIP, not inside an extra enclosing folder. Check that the pack type matches the selected operation. |
| Target format rejected | Use a pack format, not a game version. The target must be supported by **every** input. Formats below 4 are rejected. If the inputs have no common format, get compatible versions of the packs. |
| Files from the “wrong” pack | Check stack order and the last matching [rule](Merge-Rules). Also check overlays and pack filters. JSON resources can merge rather than pick one whole file. |
| Duplicate or unsafe path | Remove unsafe names and resolve name collisions, including case and Unicode-normalization variants. Symlinks and Windows junctions are not accepted. |
| Output path rejected | Pick a new path separate from the source packs and check permissions. Existing results are never replaced. |
| A source changed during export | Stop editing or replacing the inputs, then start a new operation. |
| The GUI cannot start | Extract the entire distribution. For a local build, check Qt and compiler runtime availability and ABI compatibility. On Linux check missing runtime libraries and Qt platform plugins. The headless CLI can run without Qt. |
| Rules file rejected | Check UTF-8 JSON syntax, schema version `1`, exact strategy spelling and valid masks. Duplicate keys are not allowed. |

## Scope and limitations

- No Minecraft version conversion or automatic merging of legacy `.lang` files. Unknown metadata sections, `features`, and mod-specific extensions are not supported.
- Pack filters support a subset of Java regex. A stack of filters must share a namespace pattern or share a path pattern due to MC-271761. Custom rule masks are a separate syntax.
- The merger does not validate registry references, detect tag/font/sound cycles or check how the result renders. Test important results in Minecraft.

When [reporting a problem](https://github.com/prokdo/PackStacker/issues), give the PackStacker version, platform, target format, pack order, active rules, and the exact error. If possible, include a minimal input that you can redistribute.
