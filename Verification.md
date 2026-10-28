# Verification

A pass requires no findings and no recorded incomplete checks within the configured
policy. It does not prove arbitrary personal data is absent.

| Field | Meaning |
|---|---|
| `performed` | Whether verification ran |
| `passed` | Whether its configured checks passed |
| `scope` | Human-readable requested only/skip selectors, or null |
| `incomplete` | Checks that could not finish, including failed actions added by the CLI |

Scope labels are review text, not a stable parseable category-list API. A non-null
scope always means a narrowed run, including individual pattern exclusions.

Verification checks supported text, SQLite row content/freelists, and image metadata.
Missing ExifTool with supported images, unreadable recognized databases, unsupported
FTS, and oversized supported text can yield incomplete results. The default text
scan cap is 10 MiB per file.

Patterns and contextual suppressions bound detection. Unknown or encrypted binary
content, image pixels, packet captures, and disk sectors are not generally decoded.
Review representative synthetic data and all action errors before sharing output.

[Full contract and limitations](https://github.com/Indegosblade/HYGEIA/blob/main/docs/VERIFICATION.md)
