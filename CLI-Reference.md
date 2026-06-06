# CLI Reference

## Usage

```bash
hygeia --input /path/to/dump --output /path/to/clean [OPTIONS]
```

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--input` | `-i` | Path to filesystem dump (required) |
| `--output` | `-o` | Output path for sanitized copy (required) |
| `--dry-run` | `-n` | Preview actions without executing |
| `--skip-verify` | | Skip post-sanitization verification |
| `--skip-exif` | | Skip EXIF stripping |
| `--verbose` | `-v` | Verbose logging |
| `--manifest` | `-m` | Custom manifest output path |

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success (verification passed or skipped) |
| 1 | Input error (path not found, permissions, output exists) |
| 2 | Verification failed (PII found post-sanitization) |

## Examples

```bash
# Basic sanitization
hygeia --input ./dump --output ./clean

# Preview without modifying anything
hygeia --input ./dump --output ./unused --dry-run

# Full pipeline with verbose logging
hygeia --input ./dump --output ./clean -v

# Skip EXIF stripping (no exiftool installed)
hygeia --input ./dump --output ./clean --skip-exif

# Custom manifest location
hygeia --input ./dump --output ./clean --manifest ./audit/manifest.json
```
