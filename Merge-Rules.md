[[🇬🇧 EN]](Merge-Rules) | [[🇷🇺 RU]](Merge-Rules-RU) · [Home](Home)

# Merge rules

## Without custom rules

Ordinary files keep their original bytes: if a path occurs in multiple packs, the highest-priority copy wins. Minecraft-specific JSON files use the default strategy for their path: language dictionaries, tags, fonts, atlases and sound events are merged instead of copied wholesale. The stack also takes applicable overlays and supported pack filters into account.

## Override a strategy

Save this as a UTF-8 `rules.json`, import it in the [GUI](GUI), or pass `--rules rules.json` in the [CLI](CLI):

```json
{
  "version": 1,
  "rules": [
    {"match": "assets/**/lang/*.json", "strategy": "low_priority"},
    {"match": "assets/example/lang/en_us.json", "strategy": "standard"}
  ]
}
```

Masks match the entire case-sensitive path inside the pack, with `/` separators. `*` stays within one component, `**` can cross `/`, and `**/` can also match zero directories. These are not regexes. The **last matching rule** wins; no match means `standard`. In this example the lowest-priority complete language file wins, except for `assets/example/lang/en_us.json`, where normal key-by-key merging is restored.

| Strategy | Behavior |
| --- | --- |
| `standard` | Use the default strategy for the resource path. |
| `high_priority` | Copy the entire file from the highest-priority pack containing it. |
| `low_priority` | Copy the entire file from the lowest-priority pack containing it. |
| `language` | Merge dictionaries; highest priority wins for duplicate keys. |
| `tag` | Merge `values` from low to high priority; `replace` discards accumulated lower values. |
| `font` | Combine `providers` from high to low priority. |
| `atlas` | Combine `sources` from low to high priority. |
| `sounds` | Merge sound events, respecting `replace`. |

The document accepts `version` and `rules`; each entry has `match` and `strategy`. Unknown fields and unsupported strategy names are errors. The structured strategies reject incompatible JSON rather than falling back to copying.

The root `pack.mcmeta` is always generated. Companion `.mcmeta` files are handled with their base resource, not matched independently. With `low_priority`, a higher pack that contains only a companion cannot override the lower resource's companion or add one if it was absent. Rules do not bypass pack filters, path validation or target-format requirements.
