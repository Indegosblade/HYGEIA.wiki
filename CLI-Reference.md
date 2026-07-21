# CLI Reference

## Synopsis

```
hygeia --input PATH --output PATH [OPTIONS]
```

After `pip install -e .`, HYGEIA is available as `hygeia` on the command line.

---

## Required Arguments

| Flag | Short | Description |
|------|-------|-------------|
| `--input PATH` | `-i` | Source data directory (filesystem dump, app data, any directory) |
| `--output PATH` | `-o` | Destination for sanitized copy (must not already exist) |

## Options

| Flag | Short | Description |
|------|-------|-------------|
| `--dry-run` | `-n` | Preview all actions without modifying files |
| `--compliance MODE` | | Compliance mode: `hipaa`, `gdpr`, `ccpa`, or `all` |
| `--only PATTERNS` | | Comma-separated categories or pattern names to activate exclusively |
| `--skip-patterns PATTERNS` | | Comma-separated categories or pattern names to exclude |
| `--list-patterns` | | Print all available categories and patterns, then exit |
| `--normalize-timestamps` | | Set all file timestamps to epoch (anti-forensic) |
| `--skip-verify` | | Skip post-sanitization PII verification |
| `--skip-exif` | | Skip EXIF metadata stripping |
| `--skip-forensic` | | Skip anti-forensic hardening (LevelDB, caches, swap, timestamps) |
| `--manifest PATH` | `-m` | Custom path for JSON audit manifest (default: `deletion_manifest.json`) |
| `--verbose` | `-v` | Enable detailed logging output |
| `--workers N` | `-w` | Parallel workers for independent sanitization tasks. `1` = sequential (default), `0` = auto-detect via `os.cpu_count()`, `>1` = explicit thread pool size |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Sanitization complete, verification passed (or skipped) |
| 1 | Input error — path not found, output directory already exists, or missing permissions |
| 2 | Verification failed (fail-closed) — residual PII detected, **and/or** verification could not certify the dump clean (missing exiftool, a locked/unreadable/encrypted database, an oversized file, or a narrowed `--only`/`--skip-patterns` scope). HYGEIA never exits 0 when it can't back that up. See [[Verification]]. |

---

## Examples

### Basic Sanitization

```bash
hygeia --input /mnt/dump --output /mnt/clean
```

Auto-detects platform from database schemas. Runs the full 7-step pipeline. Outputs verification result and audit manifest.

### Dry Run

```bash
hygeia --input /mnt/dump --output /tmp/unused --dry-run
```

Scans and classifies all files, reports what would happen, modifies nothing.

### Chrome Profile

```bash
hygeia --input ~/.config/google-chrome/Default --output ~/chrome_clean
```

Detects Chrome SQLite databases by table signature. Nukes autofill, logins, cookies, browsing history, shortcuts, search terms. Deletes LevelDB localStorage/IndexedDB. Passes verification with zero findings.

### Firefox Profile

```bash
hygeia --input ~/.mozilla/firefox/abc123.default --output ~/firefox_clean
```

Detects Firefox databases by `moz_*` table prefix. Clears places, formhistory, cookies, permissions. Deletes session restore and IndexedDB.

### Android Extraction

```bash
hygeia --input /mnt/android_dump --output /mnt/android_clean
```

Detects contacts2.db, mmssms.db, calendar.db by schema. Nukes contacts, SMS, call logs, calendar events. Cleans thumbnail caches.

### iOS Filesystem Dump

```bash
hygeia --input /mnt/ios_dump --output /mnt/ios_clean
```

Detects iOS databases (Messages, Photos, knowledgeC, etc.) plus jailbreak infrastructure. Applies column-level surgery where needed. Preserves jailbreak files.

### Pattern Selection

```bash
# Only strip identity and financial patterns
hygeia --input /data --output /clean --only identity,financial

# Everything except crypto wallet detection
hygeia --input /data --output /clean --skip-patterns crypto

# Only VINs and credit cards
hygeia --input /data --output /clean --only vin,credit_card

# See what's available
hygeia --list-patterns
```

### HIPAA Compliance

```bash
hygeia --input /mnt/patient_device --output /mnt/clean --compliance hipaa
```

Activates HIPAA Safe Harbor identifier detection. Output includes coverage report showing which of the 18 identifier categories were addressed.

### Maximum Sanitization

```bash
hygeia --input /mnt/dump --output /mnt/clean --compliance all --normalize-timestamps -v
```

Union of all compliance frameworks. Timestamp normalization defeats timeline analysis. Verbose logging for audit trail.

### Windows Forensic Image

```bash
hygeia --input /mnt/windows_image --output /mnt/clean
```

Deletes WebCacheV01.dat outright (ESE format — HYGEIA can't parse it, so the scanner removes the file rather than sanitizing its contents; see [[Platform-Handlers]]). Cleans prefetch files, jump lists, LNK files, event logs, recycle bin markers, swap/hibernation files.

---

## Pipeline Steps

```
[1/7] Scan              Classify files, auto-detect platform from database schemas
[2/7] Databases         SQLite: WAL checkpoint -> secure_delete -> scan -> nuke -> FTS rebuild -> VACUUM
[3/7] Text files        JSON config redaction, log file PII removal, CSV sanitization, shell history deletion
[4/7] Forensic cleanup  LevelDB, thumbnail caches, swap/hibernation, Spotlight, session data
[5/7] Media             Strip EXIF from images, metadata from PDFs and Office documents
[6/7] Verify            Regex scan all content for residual PII, inspect SQLite freelists
[7/7] Manifest          Write JSON audit trail with actions, verification, compliance report
```

---

## Environment

- **Python**: 3.10 or later
- **exiftool**: Optional. Required for EXIF metadata stripping (step 5). Install via package manager (`apt install libimage-exiftool-perl`, `brew install exiftool`) or from [exiftool.org](https://exiftool.org/).
- **Disk space**: Output directory requires approximately the same space as the input. VACUUM operations may temporarily require additional space equal to the largest database being processed.
- **Dependencies**: Zero external pip packages. Stdlib only.
