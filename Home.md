# HYGEIA

**Forensic-grade PII sanitization. Any platform. Any database. Compliance-ready.**

Named after the Greek goddess of cleanliness, hygiene, and sanitation.

**Author:** [@Indegosblade](https://github.com/Indegosblade)

---

## Quick Start

```bash
git clone https://github.com/Indegosblade/HYGEIA.git
cd HYGEIA
pip install -e .

# Sanitize any directory
hygeia --input /path/to/data --output /path/to/clean

# HIPAA-compliant sanitization
hygeia --input /path/to/data --output /path/to/clean --compliance hipaa

# Preview without modifying anything
hygeia --input /path/to/data --output /unused --dry-run
```

Python 3.10+. Zero pip dependencies. Optional: [exiftool](https://exiftool.org/) for image metadata stripping.

---

## The Problem

Filesystem dumps from personal devices contain years of accumulated PII: passwords in database WAL files, GPS coordinates in photo EXIF, OAuth tokens in plists, browsing history in SQLite, typed passwords in keyboard caches, facial recognition clusters, search queries, call logs, and messages.

Existing forensic tools (iLEAPP, MVT, Cellebrite, Autopsy, Magnet AXIOM) are built to **extract** personal data. HYGEIA does the opposite: selective, verified, forensic-grade removal.

## The Hard Part

**Deleting rows from a SQLite database does not delete the data.** WAL files contain 50-95% of recoverable PII. Free pages hold deleted records. FTS shadow tables retain indexed text. Standard file deletion leaves all of this intact.

HYGEIA's database pipeline: WAL checkpoint, secure_delete, regex scan, table nuke, FTS rebuild, VACUUM, companion file cleanup. Seven steps, zero recoverable records.

---

## Pipeline

```
[1/7] Scan          Classify every file. Auto-detect iOS or generic mode.
[2/7] Databases     WAL-checkpoint -> secure_delete -> regex scan -> table nuke -> FTS rebuild -> VACUUM
[3/7] Text files    Redact PII in JSON, logs, CSV/TSV. Delete shell history files.
[4/7] Forensics     Delete LevelDB stores, thumbnail caches, swap files, search indexes, session data.
[5/7] EXIF          Strip GPS, device identifiers, and metadata from all images.
[6/7] Verify        Regex scan all surviving text and database content for residual PII.
[7/7] Manifest      Write JSON audit trail: actions taken, verification result, compliance report.
```

A passing run means zero PII detections across all scanned content. A failing run reports exactly what was found and where.

---

## Platform Coverage

| Platform | Coverage |
|----------|----------|
| **iOS** | Full pipeline with jailbreak detection, knowledgeC/Photos.sqlite column-level rules, SEGB biomes |
| **Chrome/Chromium** | History, Login Data, Web Data, Cookies, Shortcuts, LevelDB stores, session data |
| **Firefox** | places.sqlite, cookies.sqlite, formhistory, IndexedDB, session restore |
| **Android** | contacts2.db, mmssms.db, telephony.db, calendar.db, thumbnail caches |
| **Windows** | Prefetch, jump lists, LNK files, event logs, recycle bin, swap/hibernation |
| **macOS** | TCC.db, quarantine events, Spotlight, FSEvents, shell history |
| **Linux** | Shell history, GNOME Tracker, thumbnail caches, journal artifacts |
| **Generic** | Any SQLite database: scans every TEXT column for PII patterns |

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

- [[Architecture]] -- Modules, detection engine, WAL pipeline, programmatic API
- [[CLI-Reference]] -- All flags, exit codes, examples
- [[Custom-Rules]] -- Writing JSON rule files for any platform
- [[iOS-Ruleset]] -- iOS-specific rules, jailbreak detection, column-level surgery
- [[Verification]] -- PII checks, freelist inspection, compliance alignment
- [[Compliance]] -- HIPAA, GDPR, CCPA framework details
- [[Anti-Forensic-Hardening]] -- Techniques that defeat forensic recovery tools
