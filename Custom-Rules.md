# Custom rules

Policy is packaged in `hygeia/rules/`. Modifying these files is a source change;
there is no CLI flag for loading an arbitrary rule directory. Use a local checkout,
synthetic fixtures, and review before processing real data.

| File | Purpose |
|---|---|
| `pii_patterns.json` | Pattern categories, context rules, sensitive columns, and tables |
| `delete_patterns.json` | Artifact deletion rules |
| `preserve_patterns.json` | Preservation rules |
| `selective_db_rules.json` | Selective database policy |
| `plist_patterns.json` | Plist paths and sensitive key patterns |

Use the structure of the packaged JSON files and their consumers as the contract; do not
invent keys from prose examples. Test both intended matches and near misses, and
verify that changed rules reach the active pipeline.

[Extension architecture](https://github.com/Indegosblade/HYGEIA/blob/main/docs/ARCHITECTURE.md)
· [Packaged rules](https://github.com/Indegosblade/HYGEIA/tree/main/hygeia/rules)
· [Contribution checks](https://github.com/Indegosblade/HYGEIA/blob/main/CONTRIBUTING.md)
