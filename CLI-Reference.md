# CLI reference

`hygeia --help` describes the installed parser. `hygeia --list-patterns` lists
patterns without requiring paths; processing requires `--input` and `--output`.

| Result | Meaning |
|---|---|
| Exit 0 | Normal completion, including dry runs and skipped/scoped verification |
| Exit 1 | Input/output error or uncaught runtime failure |
| Exit 2 | Verification failure/incompletion, or invalid CLI arguments |

Inspect `performed`, `passed`, `scope`, and `incomplete` in the manifest. Do not
use exit zero alone as permission to publish.

Pattern filters configure text sanitization and verification. Database handlers
and filesystem deletion rules still run. `--only exif` does not mean that only
images may change. `--skip-exif` skips the media stage, including PDF and Office
metadata processing; it does not disable image verification.

[Complete options and examples](https://github.com/Indegosblade/HYGEIA/blob/main/docs/CLI.md)
