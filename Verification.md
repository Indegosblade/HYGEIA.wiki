# Verification

Every sanitization run includes automatic verification (disable with `--skip-verify`). If any check fails, HYGEIA exits with code 2 and reports the exact location of every remaining PII match.

---

## Four Checks

| Check | What It Catches |
|-------|----------------|
| **Content scan** | All surviving text files and SQLite database contents are regex-scanned for 10 PII pattern families |
| **SQLite freelist** | Non-zero freelist page counts after VACUUM indicate potential data recovery |
| **EXIF tags** | GPS coordinates and device identifier metadata that survived stripping |
| **False positive filtering** | URL columns, system framework paths, and already-redacted values are excluded to prevent noise |

---

## PII Pattern Coverage

| Pattern | Verification Regex |
|---------|-------------------|
| Email addresses | RFC 5322 format |
| US phone numbers | 10-digit with optional country code |
| International phone | 20+ country code formats |
| Social Security numbers | 3-2-4 with invalid-prefix exclusion |
| Credit card numbers | Visa, Mastercard, Amex, Discover |
| IPv4 addresses | Dotted quad, excludes localhost/broadcast |
| IPv6 addresses | Full 8-group colon-hex |
| IBAN | Country code + check digits + account number |
| MAC addresses | Colon or hyphen separated hex pairs |

---

## False Positive Handling

The verifier filters known false-positive sources:

- **URL columns**: `url`, `original_url`, `favicon_url`, `page_url` -- these legitimately contain email-like patterns in URL syntax
- **Noisy value columns**: Generic `value` columns that store structured data matching numeric patterns
- **System paths**: Framework paths and system identifiers that resemble PII patterns
- **Redacted values**: Strings already containing `[REDACTED]` are not flagged

Column filtering uses qualified paths (`database:table.column`) to precisely target false-positive sources without masking real findings.

---

## Freelist Inspection

After VACUUM, every SQLite database should have zero free pages. Free pages contain deleted records that are recoverable by forensic tools. HYGEIA checks:

```sql
PRAGMA freelist_count;
```

Any non-zero result after VACUUM indicates the database was not fully rebuilt and deleted records may be recoverable.

---

## Verification Result Format

```python
from hygeia.verifier import verify_sanitization
from pathlib import Path

result = verify_sanitization(Path("/mnt/clean"))

if result.passed:
    print("Clean -- zero PII findings")
else:
    print(f"FAILED: {result.total_findings} findings")
    for match in result.pii_matches:
        print(f"  [{match.pattern_name}] {match.path} line {match.line_number}: {match.match_text}")
    for finding in result.sqlite_freelist_findings:
        print(f"  [freelist] {finding}")
    for exif_fail in result.exif_failures:
        print(f"  [exif] {exif_fail}")
```

---

## Compliance Alignment

When running with `--compliance`, the verification result feeds into the compliance coverage report. The report maps detected PII categories against the selected framework's requirements and identifies any gaps.

See [[Compliance]] for framework-specific details.
