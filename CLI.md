[[🇬🇧 EN]](CLI) | [[🇷🇺 RU]](CLI-RU) · [Home](Home)

# Command-line interface

Pass input paths **from highest to lowest priority**. Quote any paths or descriptions containing spaces.

```text
packstacker-cli --type resource --target 34 --output-format zip --output merged.zip high.zip low-folder
packstacker-cli --type data --target 48 --output-format directory --output merged-data high-folder low.zip
packstacker-cli --type resource --target 34 --output-format zip --output merged.zip --rules rules.json high.zip low.zip
packstacker-cli --help
```

If the executable is not on `PATH`, run it by path, for example `./bin/packstacker-cli` on Linux or `.\bin\packstacker-cli.exe` in Windows PowerShell.

| Argument | Meaning |
| --- | --- |
| `--type resource\|data` | Required. All inputs must be the selected type. |
| `--target FORMAT` | Required. Exact pack format, e.g. `34` or `65.1`. Every input must support it. |
| `--output-format zip\|directory` | Required. Controls the output type. |
| `--output PATH`, `-o PATH` | Required. New output path outside the inputs. |
| `--description TEXT` | Optional. Defaults to `Combined with PackStacker`. |
| `--rules FILE` | Optional. [Merge rules in JSON](Merge-Rules). |
| `--` | End of options, useful before an input name beginning with `-`. |

Use `-o path`, `-opath` or `--output=path`, not `-o=path`. For an empty description, pass a separate empty argument (`--description ""` in shells that preserve empty arguments), not `--description=`.

| Exit code | Meaning |
| --- | --- |
| `0` | Success, including help. |
| `2` | Invalid arguments or rules file. |
| `3` | Stack resolution failed, for example due to incompatible inputs. |
| `4` | Export failed, for example because the destination already exists. |
| `5` | Could not write to stdout. |

The CLI has no graceful signal-based cancellation. Forcibly terminating it can leave a `.packstacker-*` staging directory alongside the destination.
