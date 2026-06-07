# HYGEIA

**Cross-platform forensic PII sanitization. 20 tested handlers. Zero pip dependencies. Compliance-ready.**

Named after the Greek goddess of cleanliness, hygiene, and sanitation.

**Author:** [@Indegosblade](https://github.com/Indegosblade)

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

## The Problem

Filesystem dumps from personal devices contain years of accumulated PII across every platform: Chrome login databases and browsing history, Firefox form data and cookies, iOS knowledgeC behavioral databases and Photos.sqlite GPS clusters, Android contacts and SMS threads, Windows prefetch files and hibernation RAM snapshots, macOS TCC permission grants and Spotlight indexes.

Existing forensic tools (iLEAPP, MVT, Cellebrite, Autopsy, Magnet AXIOM) are built to **extract** personal data. HYGEIA does the opposite: selective, verified, forensic-grade removal.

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
