# Architecture

16 core Python modules (plus `__init__.py`/`__main__.py`/`exceptions.py`), 5 JSON rule files, zero pip dependencies.

```
hygeia/
├── cli.py                   # 7-stage pipeline orchestrator + CLI argument handling
├── scanner.py               # File classification engine (DELETE/PRESERVE/SELECTIVE_DB/PLIST/EXIF)
├── patterns.py              # Central pattern registry — loads pii_patterns.json, compiles regexes, filters by --only/--skip
├── sqlite_sanitizer.py      # WAL-aware database sanitization — checkpoint → secure_delete → scan → VACUUM
├── platform_handlers.py     # 21 tested schema-aware handlers with table-signature auto-detection
├── text_sanitizer.py        # JSON, log, CSV/TSV sanitization + shell history deletion
├── filesystem_sanitizer.py  # Forensic artifact removal — LevelDB, caches, swap, indexes
├── forensic_cleaner.py      # Anti-forensic hardening — slack space, swap files, extended attributes
├── plist_sanitizer.py       # Binary plist credential redaction (recursive key-walk)
├── exif_stripper.py         # Image metadata removal via exiftool (9 formats)
├── pdf_stripper.py          # PDF metadata stripping (author, creator, producer, keywords)
├── office_stripper.py       # Office document metadata removal (docx/xlsx/pptx XML properties)
├── compliance.py            # HIPAA/GDPR/CCPA compliance profiles + coverage reporting
├── verifier.py              # Post-sanitization PII verification (regex + freelist + EXIF) — read-only, fail-closed
├── manifest.py              # JSON audit trail generation
├── utils.py                 # Shared utilities (sha256 chain-of-custody hashing)
└── rules/
    ├── pii_patterns.json          # Single source of truth — 59 regex patterns + 9 context-gated patterns across 7 categories
    ├── delete_patterns.json       # 30 directory + 38 database + 10 extension patterns
    ├── preserve_patterns.json     # 18 directory + 5 file + 4 extension rules
    ├── selective_db_rules.json    # Column-level SQL for knowledgeC, Photos.sqlite, TCC.db
    └── plist_patterns.json        # 28 sensitive key patterns + path-based rules
```

---

## Platform Detection Engine

HYGEIA auto-detects database type by schema inspection, not filename. When a database is opened, its table names are read and matched against known platform signatures.

```python
_DETECTION_SIGNATURES = [
    (frozenset({"logins", "insecure_credentials"}), "chrome_login"),
    (frozenset({"urls", "visits", "visit_source"}), "chrome_history"),
    (frozenset({"moz_places", "moz_historyvisits"}), "firefox_places"),
    (frozenset({"ZASSET", "ZGENERICASSET"}), "photos_ios"),
    (frozenset({"raw_contacts", "data", "mimetypes"}), "android_contacts"),
    (frozenset({"Entries", "Containers"}), "windows_webcache"),
    # ... 23 total signatures mapping to 21 handler types
    # (photos_ios has two OR'd single-table signatures — see comment above)
]
```

When a signature matches, the platform-specific handler runs surgical sanitization (knows exactly which tables to nuke, which columns to redact). When no signature matches, the generic scanner examines every TEXT column in every table for PII patterns.

---

## PII Detection Stack

Detection operates at three levels simultaneously:

### Regex Patterns (59 always-on + 9 context-gated, 7 categories)

All patterns defined in `pii_patterns.json` — single source of truth. Selectable individually or by category via `--only`/`--skip-patterns`.

| Category | Count | What It Catches |
|----------|-------|----------------|
| Identity | 17 | Email, phone, SSN, UK NIN, Indian PAN/Aadhaar, ITIN, CPF, CURP, RRN, IMEI, IMSI, Apple ID |
| Location | 4 | GPS coordinates, IPv4, IPv6, MAC addresses |
| Financial | 7 | Credit cards, IBAN, SWIFT/BIC, EIN, routing numbers, CUSIP, ISIN |
| Credentials | 18 | AWS keys, GitHub/GitLab tokens, Slack/Stripe/OpenAI keys, JWT, generic API keys, private key headers |
| Crypto | 7 | Bitcoin (legacy + bech32), Ethereum, Litecoin, Ripple, Monero, Solana, Cardano |
| Healthcare | 4 | NPI, DEA numbers, Medicare MBI, NDC |
| Vehicle | 2 | VIN (ISO 3779), UK license plates |

The 9 context-gated patterns (US passport, driver's license, Canadian SIN, Australian TFN, US routing number, date of birth, password key=value, AWS secret key, NPI-by-context) require a nearby confirming keyword within a configurable window to fire — a bare short digit sequence is too ambiguous to flag on content alone.

### Column-Name Detection (150+ names)

Any column matching a sensitive name has all non-empty values replaced with `[REDACTED]`, regardless of content. Catches PII that doesn't match any regex — names in `first_name`, addresses in `address`, keys in `api_key`.

### Table-Level Nuking (80+ tables)

Tables recognized as entirely PII — all rows deleted, schema preserved:

- **Chrome/Chromium**: `autofill`, `autofill_profiles`, `credit_cards`, `logins`, `cookies`, `omni_box_shortcuts`, `top_sites`, `keyword_search_terms`, `downloads`
- **Firefox**: `moz_formhistory`, `moz_cookies`, `moz_inputhistory`, `moz_perms`, `moz_hosts`, `moz_logins`, `webappsstore2`
- **Android**: `raw_contacts`, `data`, `calls`, `sms`, `threads`, `canonical_addresses`, `siminfo`, `carriers`
- **iOS**: `history_items`, `history_visits`, `zperson`, `zdetectedface`, `zdetectedfaceprint`, `zshare`, `zmemory`
- **Windows**: `notification`
- **Generic**: `contacts`, `messages`, `call_log`, `accounts`, `search_history`, `purchase_history`, `geolocation`, `location_history`

---

## WAL-Aware SQLite Pipeline

Every database goes through six steps:

1. `PRAGMA wal_checkpoint(TRUNCATE)` — flush all WAL content into the main database
2. `PRAGMA secure_delete = ON` — overwrite deleted content with zeros
3. Execute sanitization SQL — regex scanning of TEXT columns, column-name redaction, table-level nuking
4. Rebuild FTS shadow tables — `*_content`, `*_segments`, `*_segdir` retain indexed text after source deletion
5. `VACUUM` — rebuild the entire database file, eliminate all free pages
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

## Media Sanitization

| Format | What Gets Stripped |
|--------|-------------------|
| Images (JPEG, PNG, TIFF, HEIC, WebP, GIF, BMP, DNG, CR2) | All EXIF: GPS, device make/model, timestamps, serial numbers |
| PDF | Author, creator, producer, keywords, subject, title metadata |
| Office (docx/xlsx/pptx) | Core properties XML: creator, last modified by, revision, company |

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

# Platform-aware sanitization (auto-detects Chrome, Firefox, iOS, Android, etc.)
from hygeia.platform_handlers import sanitize_with_platform_detection
result = sanitize_with_platform_detection(Path("Login Data"))
print(f"Platform: {result.get('platform', 'generic')}, deleted: {result['rows_deleted']}")

# Pattern registry — configure which patterns are active
from hygeia.patterns import load_patterns, list_available
registry = load_patterns(only=["identity", "financial"])
registry = load_patterns(skip=["crypto"])
print(list_available())  # all categories + pattern names

# Text file sanitization
from hygeia.text_sanitizer import sanitize_json, sanitize_log_file, sanitize_csv
sanitize_json(Path("config.json"))
sanitize_log_file(Path("server.log"))
sanitize_csv(Path("export.csv"))

# Forensic artifact cleanup
from hygeia.filesystem_sanitizer import sanitize_filesystem
actions = sanitize_filesystem(Path("/path/to/dump"), normalize_timestamps=True)

# Post-sanitization verification
from hygeia.verifier import verify_sanitization
result = verify_sanitization(Path("/path/to/clean"))
assert result.passed, f"{result.total_findings} PII findings remain"

# Compliance-driven sanitization
from hygeia.compliance import get_compliance_profile
profile = get_compliance_profile("hipaa")
sanitize_database_generic(Path("patient.db"),
    extra_columns=profile.extra_sensitive_columns,
    extra_tables=profile.extra_pii_tables)
```

---

## Limitations

| Limitation | Detail |
|-----------|--------|
| **Encrypted databases** | Cannot read or sanitize encrypted SQLite (Signal sqlcipher, FileVault). Skipped with a warning. |
| **Non-SQLite databases** | ESE (Windows WebCache, SRUM) flagged but not parsed. LevelDB deleted entirely. |
| **Binary application data** | Chrome SNSS, Firefox sessionstore.jsonlz4 internals deleted rather than surgically edited. |
| **Network captures** | PCAP/PCAPNG not parsed. Remove separately. |
| **Disk-level artifacts** | Filesystem-level only. Cannot wipe unallocated sectors, MFT entries, or journal data below the FS. |
| **Steganography** | EXIF/XMP stripped; pixel content untouched. |
| **Memory dumps** | .raw/.vmem/hibernation files deleted but not parsed for PII. |
| **Language detection** | Patterns primarily English/Latin-script. Column-name detection still catches non-Latin PII in structured databases. |

---

## Verifier Suppressions

The post-sanitization verifier intentionally suppresses certain pattern matches that are structurally identical to PII but are not personally identifiable in context:

| Pattern | Suppressed When | Rationale |
|---------|----------------|-----------|
| `swift_bic` | 8-char all-uppercase, ≤2 unique chars, or inside `.plist` | Apple plist carrier bundle identifiers match SWIFT format |
| `url_credentials` | URL contains `apple.com` / `cdn-apple.com` | Apple CDN authenticated firmware URLs, not user credentials |
| `us_routing` / `cusip` / `south_korean_rrn` | ≤2 unique digit values, or inside `.plist` | Binary plist padding bytes (sequential/repeated digits) |
| `dea_number` | Inside `.plist` files | Carrier bundle checksums match DEA format by coincidence |
| `bitcoin_address` | Match is purely hexadecimal | Hex UUIDs/hashes (ChromaDB, git) aren't base58 crypto addresses |
| `password_kv` | Column is vector DB content (`string_value`, `metadata`, `document`) | Embedding DBs store conversation text containing the word "password" |
| `ssn` | CoreData internal columns or inside `.plist`/`.db` | Sequential integers and epoch timestamps match 9-digit format |
| `ip_v4` | RFC-1918 private, Apple 17/8, or all single-digit octets | Private IPs and version strings aren't user-identifying |
| `gps_coord` | Value > 180 or < 1, ≥8 decimal digits in `.plist` | Layout metrics and version numbers match float format |

If you suspect a suppression is hiding real PII: run `hygeia --skip-verify` and inspect the output manually.
