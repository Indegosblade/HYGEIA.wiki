# HYGEIA

Forensic-grade PII sanitization that actually understands what it's looking at.

20 schema-aware handlers detect and surgically clean Chrome profiles, Firefox databases, iOS filesystem dumps, Android extractions, and Windows forensic artifacts — by table signature, not filename guessing. Everything else gets full regex + column-name scanning as a safety net. Zero external pip dependencies.

**Platforms tested in-house:** Chrome/Chromium (4 handlers) · Firefox (3) · iOS (8) · Android (3) · Windows (1 + filesystem rules) · macOS · Linux

**Compliance:** HIPAA Safe Harbor · GDPR Article 4/9 · CCPA — with per-run coverage reporting.

**Author:** [@Indegosblade](https://github.com/Indegosblade)

---

## Why HYGEIA?

Existing tools either don't do this or solve a different problem:

- **Cellebrite UFED / Magnet AXIOM / EnCase** — $15K–$50K/seat forensic *acquisition* tools. They extract and present PII. They don't remove it. If you need to share a dump without leaking personal data, they have no answer.
- **Autopsy** — Free forensic analysis. Same problem: it finds PII, it doesn't sanitize it. There's no "redact and export clean" workflow.
- **Manual SQLite editing** — Misses WAL files (which contain 50–95% of "deleted" records), misses freelist pages, misses FTS shadow tables, misses LevelDB, misses thumbnail caches. One missed artifact and the data is recoverable.
- **Generic regex scrubbers** — Don't understand database schemas. Can't distinguish a Chrome Login Data table from a Firefox permissions table. Can't do WAL checkpointing or VACUUM. Can't handle platform-specific column semantics.

HYGEIA exists because no tool combines platform-aware surgical sanitization with anti-forensic hardening in a single pass. It's built for security researchers sharing device dumps, forensic analysts preparing court exhibits, red teams sanitizing test data, and compliance teams processing DSAR requests.

---

## Quick Start

```bash
git clone https://github.com/Indegosblade/HYGEIA.git
cd HYGEIA
pip install -e .

# Sanitize any directory — auto-detects platform by table signature
hygeia --input /path/to/data --output /path/to/clean

# HIPAA-compliant sanitization
hygeia --input /path/to/data --output /path/to/clean --compliance hipaa

# Only strip identity + financial patterns
hygeia --input /path/to/data --output /path/to/clean --only identity,financial

# Preview without modifying anything
hygeia --input /path/to/data --output /unused --dry-run
```

Python 3.10+. Zero pip dependencies. Optional: [exiftool](https://exiftool.org/) for image metadata stripping.

---

## The Hard Part

**Deleting rows from a SQLite database does not delete the data.** WAL files contain 50-95% of recoverable PII. Free pages hold deleted records. FTS shadow tables retain indexed text. Standard file deletion leaves all of this intact.

HYGEIA's database pipeline: WAL checkpoint, secure_delete, regex scan, table nuke, FTS rebuild, VACUUM, companion file cleanup. Seven steps, zero recoverable records.

## The Hard Part

**Deleting rows from a SQLite database does not delete the data.** WAL files contain 50-95% of recoverable PII. Free pages hold deleted records. FTS shadow tables retain indexed text. Standard file deletion leaves all of this intact.

HYGEIA's database pipeline: WAL checkpoint, secure_delete, regex scan, table nuke, FTS rebuild, VACUUM, companion file cleanup. Seven steps, zero recoverable records.

---

## Pipeline

```
[1/7] Scan          Classify every file. Auto-detect platform by table signature.
[2/7] Databases     WAL-checkpoint -> secure_delete -> regex scan -> table nuke -> FTS rebuild -> VACUUM
[3/7] Text files    Redact PII in JSON, logs, CSV/TSV. Delete shell history files.
[4/7] Forensics     Delete LevelDB stores, thumbnail caches, swap files, search indexes, session data.
[5/7] Media         Strip EXIF from images, metadata from PDFs and Office documents.
[6/7] Verify        Regex scan all surviving text and database content for residual PII.
[7/7] Manifest      Write JSON audit trail: actions taken, verification result, compliance report.
```

A passing run means zero PII detections across all scanned content. A failing run reports exactly what was found and where.

---

## Platform Coverage

Every platform listed has tested, schema-aware handlers that auto-detect by table signature — not filename.

| Platform | Handlers | What Ships Tested |
|----------|----------|-------------------|
| **Chrome/Chromium** | 4 | History, Login Data, Web Data/Autofill, Cookies + LevelDB stores + session data |
| **Firefox** | 3 | places.sqlite, cookies.sqlite, formhistory + IndexedDB + session restore |
| **iOS** | 8 | Messages, Photos, Health, Contacts, Safari, Notes, knowledgeC, Screen Time, TCC |
| **Android** | 3 | contacts2.db, mmssms.db, calendar.db + thumbnail caches |
| **Windows** | 1 | WebCacheV01.dat + prefetch, jump lists, LNK, event logs, swap/hibernation |
| **macOS** | — | TCC.db, quarantine events, Spotlight, FSEvents, shell history |
| **Linux** | — | Shell history, GNOME Tracker, thumbnail caches, journal artifacts |
| **Generic** | — | Any SQLite database: full regex + column-name scanning of every TEXT column |

---

## Detection

40+ regex patterns across 7 categories, 60+ sensitive column names, 80+ table-level nuke rules. All patterns defined in a single JSON source of truth and selectable individually or by category via `--only`/`--skip-patterns`.

| Category | Patterns | Examples |
|----------|----------|----------|
| Identity | 12 | SSN, UK NIN, Indian PAN/Aadhaar, US passport, driver's license |
| Location | 4 | GPS coordinates, IPv4, IPv6, MAC addresses |
| Financial | 6 | Credit cards, IBAN, SWIFT/BIC, routing numbers, crypto addresses |
| Credentials | 8 | AWS keys, GitHub tokens, Slack tokens, JWT, API keys, private keys |
| Crypto | 4 | Bitcoin (legacy + bech32), Ethereum, Monero, Solana |
| Healthcare | 3 | NPI, DEA numbers, Medicare MBI |
| Vehicle | 2 | VIN (ISO 3779), UK license plates |

---

## Compliance

| Framework | Flag | Coverage |
|-----------|------|----------|
| **HIPAA Safe Harbor** | `--compliance hipaa` | All 18 PHI identifiers |
| **GDPR Article 4/9** | `--compliance gdpr` | Special category data (racial, political, health, biometric) |
| **CCPA** | `--compliance ccpa` | Browsing history, geolocation, purchase records |
| **Combined** | `--compliance all` | Union of all frameworks |

Per-run coverage reports show which identifier categories were addressed and which have gaps.

---

## Pages

- [[Architecture]] — Modules, detection engine, WAL pipeline, programmatic API
- [[CLI-Reference]] — All flags, exit codes, examples
- [[Platform-Handlers]] — All 20 handlers: what they detect, what they nuke, how auto-detection works
- [[Custom-Rules]] — Writing JSON rule files for additional platforms
- [[Verification]] — PII checks, freelist inspection, compliance alignment
- [[Compliance]] — HIPAA, GDPR, CCPA framework details
- [[Anti-Forensic-Hardening]] — Techniques that defeat forensic recovery tools
