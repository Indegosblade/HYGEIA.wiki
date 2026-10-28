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
and filesystem deletion rules still run. Filters do not mean that only images
may change. `--skip-exif` skips the media stage, including PDF and Office
metadata processing; it does not disable image verification.

Current source (3.15.3) rejects unknown/empty selectors and combining `--only`
with `--skip-patterns` before processing. Individual exclusions now work alongside
category exclusions; 3.15.2 did not implement that contract. Global keyword-gated
context detectors remain active under category-only filters; an individual exclusion
can remove one explicitly. These filters do not select pipeline stages, and
`exif` is not a registered selector.

For mixed selections, `--only financial,date_of_birth` keeps the financial
category and the named global context detector, while omitting other global
context detectors. A mixed list with an individual ordinary pattern, such as
`--only financial,email`, loads no global context detectors. Category-only
`--only financial` retains them; choose the intended scope explicitly.

[Complete options and examples](https://github.com/Indegosblade/HYGEIA/blob/main/docs/CLI.md)
