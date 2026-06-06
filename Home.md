# HYGEIA

**Forensic-grade PII sanitization engine for filesystem dumps.**

Classifies, sanitizes, verifies, and audits. Ships with iOS rules -- the engine works on any SQLite database, binary plist, or image regardless of platform.

**Author:** [@Indegosblade](https://github.com/Indegosblade)

---

## Quick Start

```bash
git clone https://github.com/Indegosblade/HYGEIA.git
cd HYGEIA
pip install .

hygeia --input /path/to/dump --output /path/to/clean
```

Python 3.9+. Zero pip dependencies. Optional: `exiftool` for image metadata stripping.

---

## The Problem

Filesystem dumps contain everything: photos, messages, GPS history, health data, typed passwords in keyboard caches, OAuth tokens in plists, facial recognition clusters, browsing history. You can't share them. You can't publish them.

Forensic extraction tools (iLEAPP, MVT, Cellebrite) are built to **find** personal data -- the opposite of what you need. HYGEIA does selective, verified removal.

## The Hard Part

**Deleting a database does not delete the data.** SQLite WAL files contain 50-95% of recoverable PII. Standard file deletion leaves them intact. Most tools don't handle this.

HYGEIA's pipeline: WAL checkpoint, secure_delete, sanitize, VACUUM, companion file cleanup. Five steps, zero recoverable records.

---

## Pipeline

```
Input --> Scan & Classify --> Sanitize --> Verify --> Manifest
```

| Stage | What Happens |
|-------|-------------|
| **Copy** | Duplicate the input to preserve the original |
| **Scan** | Classify every file: DELETE, PRESERVE, SELECTIVE_DB, PLIST_SANITIZE, EXIF_STRIP |
| **Sanitize** | WAL-aware database deletion, column-level SQL, plist key redaction |
| **EXIF strip** | Remove GPS, device model, timestamps from images (9 formats) |
| **Verify** | Three independent checks: regex PII scan, SQLite freelist, EXIF tags |
| **Manifest** | JSON audit trail for compliance and reproducibility |

---

## Pages

- [[Architecture]] -- Modules, rule files, platform-agnostic design
- [[CLI-Reference]] -- All flags and exit codes
- [[Custom-Rules]] -- Writing rule files for non-iOS platforms
- [[iOS-Ruleset]] -- What the default rules delete and preserve
- [[Verification]] -- PII checks and compliance alignment
