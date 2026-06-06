# Architecture

Ten Python modules, four JSON rule files, zero pip dependencies.

```
hygeia/
├── scanner.py               # File classification engine (DELETE/PRESERVE/SELECTIVE_DB/PLIST/EXIF)
├── sqlite_sanitizer.py      # WAL-aware database sanitization -- iOS-specific + generic PII scanner
├── text_sanitizer.py        # JSON, log, CSV/TSV sanitization + shell history deletion
├── filesystem_sanitizer.py  # Forensic artifact removal -- LevelDB, caches, swap, indexes
├── plist_sanitizer.py       # Binary plist credential redaction (recursive key-walk)
├── exif_stripper.py         # Image metadata removal via exiftool (9 formats)
├── compliance.py            # HIPAA/GDPR/CCPA compliance profiles + coverage reporting
├── verifier.py              # Post-sanitization PII verification (regex + freelist + EXIF)
├── manifest.py              # JSON audit trail generation
└── rules/
    ├── delete_patterns.json       # 33 directory + 18 database + 10 extension patterns
    ├── preserve_patterns.json     # 18 directory + 5 file + 4 extension rules
    ├── selective_db_rules.json    # Column-level SQL for knowledgeC, Photos.sqlite, TCC.db
    └── plist_patterns.json        # 29 sensitive key patterns + path-based rules
```

---

## Detection Engine

PII detection operates at three levels simultaneously.

### Regex Patterns (10 families)

| Pattern | What It Catches |
|---------|----------------|
| Email | RFC 5322 local-part + domain |
| US phone | 10-digit with optional +1, parentheses, separators |
| International phone | 20+ country codes (UK, DE, FR, IN, JP, AU, BR, CN, etc.) |
| SSN | 3-2-4 format, excludes known-invalid prefixes |
| Credit card | Visa, Mastercard, Amex, Discover with optional separators |
| IPv4 | Dotted quad, excludes localhost/broadcast |
| IPv6 | Full 8-group colon-hex |
| IBAN | 2-letter country + 2 check digits + 11-30 alphanumeric |
| MAC address | Colon or hyphen separated hex pairs |
| ZIP code | Column-name detection only (regex causes false positives on all 5-digit numbers) |

### Column-Name Detection (50+ names)

Any column matching a sensitive name has all non-empty values replaced with `[REDACTED]`, regardless of content. This catches PII that doesn't match any regex -- names, street addresses, API keys.

Includes: `email`, `username`, `password`, `phone`, `address`, `street`, `city`, `zip`, `first_name`, `last_name`, `ssn`, `credit_card`, `latitude`, `longitude`, `api_key`, `token`, `cookie`, `session`, `encrypted_value`, `host_key`, and 30+ more.

### Table-Level Nuking (30+ tables)

Tables recognized as entirely PII -- all rows deleted, schema preserved:

- **Chrome/Chromium**: `autofill`, `autofill_profiles`, `credit_cards`, `logins`, `cookies`, `omni_box_shortcuts`, `top_sites`, `keyword_search_terms`
- **Firefox**: `moz_formhistory`, `moz_cookies`, `moz_inputhistory`, `moz_perms`
- **Android**: `raw_contacts`, `data`, `calls`, `sms`, `threads`, `canonical_addresses`
- **Messaging**: `chat_list`, `chat_view`, `message_thumbnails`
- **macOS**: `access` (TCC.db)
- **Generic**: `contacts`, `messages`, `call_log`, `accounts`, `search_history`

---

## WAL-Aware SQLite Pipeline

Every database goes through six steps:

1. `PRAGMA wal_checkpoint(TRUNCATE)` -- flush all WAL content into the main database
2. `PRAGMA secure_delete = ON` -- overwrite deleted content with zeros
3. Execute sanitization SQL -- regex scanning of TEXT columns, column-name redaction, table-level nuking
4. Rebuild FTS shadow tables -- `*_content`, `*_segments`, `*_segdir` retain indexed text after source deletion
5. `VACUUM` -- rebuild the entire database file, eliminate all free pages
6. Delete `.db-wal`, `.db-shm`, `.db-journal` companion files

After this pipeline: zero free pages, zero WAL records, zero FTS residue, zero recoverable data.

---

## Text File Sanitization

| File Type | Method |
|-----------|--------|
| JSON configs | Recursive key-walk: sensitive key detection + PII regex in values |
| Log files | All PII patterns applied to every line, inline replacement |
| CSV/TSV | Header-based column detection + PII regex scan of all cells |
| Shell history | Deleted entirely (`.bash_history`, `.zsh_history`, `.python_history`, etc.) |

---

## Forensic Artifact Cleanup

Data structures that survive file-level deletion:

| Artifact | Targets |
|----------|---------|
| LevelDB stores | Chrome localStorage, IndexedDB, Session Storage, GCM Store |
| Thumbnail caches | iOS PhotoData/Thumbnails, Android DCIM/.thumbnails, Windows Thumbcache, macOS thumbnails |
| Swap/hibernation | pagefile.sys, swapfile.sys, hiberfil.sys, sleepimage |
| Search indexes | Spotlight (.Spotlight-V100), SearchHistory.db |
| Session data | Chrome Current/Last Session, Firefox sessionstore.jsonlz4 |
| Event logs | Windows .evtx, macOS .fseventsd |
| Forensic markers | Prefetch (.pf), jump lists, LNK files, recycle bin ($I/$R) |

---

## Programmatic API

Every module is importable independently:

```python
from pathlib import Path

# Generic database sanitization (any platform)
from hygeia.sqlite_sanitizer import sanitize_database_generic
result = sanitize_database_generic(Path("any_database.db"))
print(f"Redacted {result['rows_redacted']} rows, found: {result['pii_types_found']}")

# Compliance-driven sanitization
from hygeia.compliance import get_compliance_profile
profile = get_compliance_profile("hipaa")
result = sanitize_database_generic(
    Path("patient_records.db"),
    extra_columns=profile.extra_sensitive_columns,
    extra_tables=profile.extra_pii_tables,
)

# Text file sanitization
from hygeia.text_sanitizer import sanitize_json, sanitize_log_file, sanitize_csv
sanitize_json(Path("config.json"))
sanitize_log_file(Path("server.log"))
sanitize_csv(Path("export.csv"))

# Forensic artifact cleanup
from hygeia.filesystem_sanitizer import sanitize_filesystem
actions = sanitize_filesystem(Path("/path/to/dump"), normalize_timestamps=True)

# iOS-specific database sanitization
from hygeia.sqlite_sanitizer import sanitize_knowledgec, sanitize_photos_sqlite
sanitize_knowledgec(Path("knowledgeC.db"))
sanitize_photos_sqlite(Path("Photos.sqlite"))

# Post-sanitization verification
from hygeia.verifier import verify_sanitization
result = verify_sanitization(Path("/path/to/clean"))
assert result.passed, f"{result.total_findings} PII findings remain"

# Plist credential redaction
from hygeia.plist_sanitizer import sanitize_plist
sanitize_plist(Path("com.example.app.plist"))

# EXIF stripping
from hygeia.exif_stripper import strip_exif_directory, verify_exif_stripped
strip_exif_directory(Path("/path/to/images"))
assert len(verify_exif_stripped(Path("/path/to/images"))) == 0
```
