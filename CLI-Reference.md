# CLI Reference

## Synopsis

```
hygeia --input PATH --output PATH [OPTIONS]
```

After `pip install -e .`, HYGEIA is available as `hygeia` on the command line, or `python hygeia_cli.py` from the repo root.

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
| `--normalize-timestamps` | | Set all file timestamps to epoch (anti-forensic) |
| `--skip-verify` | | Skip post-sanitization PII verification |
| `--skip-exif` | | Skip EXIF metadata stripping |
| `--optimize` | | Remove localizations and caches for smaller output |
| `--manifest PATH` | `-m` | Custom path for JSON audit manifest (default: `deletion_manifest.json`) |
| `--verbose` | `-v` | Enable detailed logging output |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Sanitization complete, verification passed (or skipped) |
| 1 | Input error -- path not found, output directory already exists, or missing permissions |
| 2 | Verification failed -- residual PII detected after sanitization. Review manifest for details. |

---

## Examples

### Basic Sanitization

```bash
hygeia --input /mnt/dump --output /mnt/clean
```

Auto-detects input type (iOS or generic). Runs the full 7-step pipeline. Outputs verification result and audit manifest.

### Dry Run

```bash
hygeia --input /mnt/dump --output /tmp/unused --dry-run
```

Scans and classifies all files, reports what would happen, modifies nothing.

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

### Chrome Profile Sanitization

```bash
hygeia --input ~/.config/google-chrome/Default --output ~/chrome_clean
```

Detects Chrome SQLite databases automatically. Nukes autofill, logins, cookies, browsing history, shortcuts, search terms. Deletes LevelDB localStorage/IndexedDB. Passes verification with zero findings.

### Custom Manifest Location

```bash
hygeia --input /mnt/dump --output /mnt/clean --manifest /var/log/hygeia_audit.json
```

---

## Pipeline Steps

```
[1/7] Scan              Classify files, detect iOS/generic mode, identify jailbreak
[2/7] Databases          SQLite: WAL checkpoint -> secure_delete -> scan -> nuke -> FTS rebuild -> VACUUM
[3/7] Text files         JSON config redaction, log file PII removal, CSV sanitization, shell history deletion
[4/7] Forensic cleanup   LevelDB, thumbnail caches, swap/hibernation, Spotlight, session data
[5/7] EXIF               Strip GPS, device IDs, timestamps from images (requires exiftool)
[6/7] Verify             Regex scan all content for residual PII, inspect SQLite freelists
[7/7] Manifest           Write JSON audit trail with actions, verification, compliance report
```

---

## Environment

- **Python**: 3.10 or later
- **exiftool**: Optional. Required for EXIF metadata stripping (step 5). Install via package manager (`apt install libimage-exiftool-perl`, `brew install exiftool`) or from [exiftool.org](https://exiftool.org/).
- **Disk space**: Output directory requires approximately the same space as the input. VACUUM operations may temporarily require additional space equal to the largest database being processed.
- **Dependencies**: Zero external pip packages. Stdlib only.
