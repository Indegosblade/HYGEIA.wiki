# Architecture

Seven Python modules, four JSON rule files, zero pip dependencies.

```
hygeia/
├── scanner.py               # File classification engine (rule-driven, 6 action types)
├── sqlite_sanitizer.py      # WAL-aware 5-step database sanitization pipeline
├── plist_sanitizer.py       # Recursive binary plist credential redaction
├── exif_stripper.py         # Bulk image metadata removal (9 formats)
├── verifier.py              # 3-check post-sanitization PII verification
├── manifest.py              # JSON audit trail with compliance alignment
└── rules/
    ├── delete_patterns.json      # What to remove
    ├── preserve_patterns.json    # What to keep
    ├── selective_db_rules.json   # Column-level SQL for mixed databases
    └── plist_patterns.json       # Sensitive key patterns for plist redaction
```

---

## Platform-Agnostic Engine

Each module operates independently of the rule files:

| Module | Works On | Platform Dependency |
|--------|----------|-------------------|
| `sqlite_sanitizer.py` | Any SQLite database | None |
| `plist_sanitizer.py` | Any binary plist | None |
| `exif_stripper.py` | Any image (9 formats) | System exiftool |
| `verifier.py` | Any filesystem tree | None |
| `manifest.py` | Any sanitization run | None |
| `scanner.py` | Any filesystem dump | JSON rule files (swappable) |

The iOS rules in `hygeia/rules/` are the default ruleset. Replace them for Android, macOS, Windows, or any other filesystem.

---

## WAL-Aware SQLite Pipeline

Every database goes through five steps:

1. `PRAGMA wal_checkpoint(TRUNCATE)` -- flush WAL into main DB
2. `PRAGMA secure_delete = ON` -- zero freed pages on write
3. Execute sanitization SQL (DELETE, UPDATE, NULL)
4. `VACUUM` -- rebuild database file, eliminate all free pages
5. Delete `.db-wal`, `.db-shm`, `.db-journal` companion files

After this pipeline: zero free pages, zero WAL records, zero recoverable data.

---

## Column-Level Database Surgery

Not all databases should be deleted entirely. Some contain personal data and system metadata in the same tables. HYGEIA supports column-level SQL rules:

```json
{
  "name": "knowledgeC",
  "path_suffix": "CoreDuet/Knowledge/knowledgeC.db",
  "strategy": "selective",
  "sql_commands": [
    "UPDATE ZOBJECT SET ZVALUESTRING = '[REDACTED]' WHERE ZVALUESTRING NOT LIKE 'com.apple.%'",
    "DELETE FROM ZOBJECT WHERE ZSTREAMNAME LIKE '%safari%'"
  ]
}
```

---

## Binary Plist Redaction

Recursive key-pattern matching across nested plist structures. 29 sensitive key patterns (email, token, auth, password, OAuth, credential, etc.) with safe-key exclusions (bundle, version, build) to prevent false positives.

---

## Programmatic API

Every module is importable independently:

```python
from pathlib import Path
from hygeia.sqlite_sanitizer import sanitize_database, delete_database
from hygeia.plist_sanitizer import sanitize_plist
from hygeia.exif_stripper import strip_exif_directory
from hygeia.verifier import verify_sanitization

# Sanitize a single database with custom SQL
sanitize_database(
    Path("knowledgeC.db"),
    sql_commands=["DELETE FROM ZOBJECT WHERE ZSTREAMNAME LIKE '%safari%'"]
)

# Redact credentials from a plist
sanitize_plist(Path("com.example.app.plist"))

# Strip EXIF from all images in a directory
strip_exif_directory(Path("/path/to/images"))

# Verify a sanitized filesystem
result = verify_sanitization(Path("/path/to/clean"))
assert result.passed
```
