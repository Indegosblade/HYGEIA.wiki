# Verification

Every sanitization run includes automatic verification (disable with `--skip-verify`). Verification is **fail-closed**: HYGEIA reports a dump clean only when there are zero PII findings *and* every check actually ran to completion. A residual match, a non-zero freelist, a missing tool, a locked/encrypted database, an oversized file, or a narrowed `--only`/`--skip-patterns` scope all block a PASSED result and make HYGEIA exit non-zero — it never guesses clean.

---

## Three Outcomes

Every run ends in exactly one state:

| Outcome | Meaning | Exit |
|---------|---------|:----:|
| **PASSED** | Zero PII findings, zero freelist findings, zero EXIF failures, and every check ran to completion. | 0 |
| **FAILED (findings)** | One or more residual PII, freelist, or EXIF findings — reported with the exact file, table, column, row, and matched pattern. | 2 |
| **FAILED (incomplete)** | Every check that ran found nothing, but at least one check could not complete: exiftool missing, a database locked/corrupt/encrypted and unreadable, a file too large to scan, or a `--only`/`--skip-patterns` run that narrowed the categories checked. HYGEIA prints which checks are incomplete and why. | 2 |

A `--only`/`--skip-patterns` run also carries a **scope** annotation: because it only checked the selected categories, a pass is reported as "PASSED for scoped categories (…) only — NOT a full-clean certification," never as an unqualified clean bill of health.

---

## Four Checks

| Check | What It Catches |
|-------|----------------|
| **Content scan** | Every surviving text file and the full content of every SQLite database — all tables, all columns including BLOB/INTEGER/REAL (bytes are UTF-8 decoded before matching), all rows, no row cap, opened strictly read-only (`mode=ro`) — regex-scanned for the full PII pattern set |
| **SQLite freelist** | Non-zero freelist page counts indicate recoverable deleted records; always reported as a finding (verification never runs its own VACUUM to hide one) |
| **EXIF tags** | GPS coordinates and device identifier metadata that survived stripping — checked only when exiftool is installed; otherwise reported **incomplete**, not passed |
| **False positive filtering** | URL columns, system framework paths, and already-redacted values are excluded to prevent noise |

Any check that cannot run to completion is recorded as **incomplete** and blocks a PASSED result — see [Three Outcomes](#three-outcomes) above.

---

## PII Pattern Coverage

| Pattern | Verification Regex |
|---------|-------------------|
| Email addresses | RFC 5322 format |
| US phone numbers | 10-digit with optional country code |
| International phone | 30+ country code formats |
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

# Fail-closed: passed requires zero findings AND zero incomplete checks.
if result.passed:
    print("Clean -- zero PII findings, every check completed")
else:
    if result.total_findings:
        print(f"FAILED: {result.total_findings} findings")
        for match in result.pii_matches:
            print(f"  [{match.pattern_name}] {match.path} line {match.line_number}: {match.match_text}")
        for finding in result.sqlite_freelist_findings:
            print(f"  [freelist] {finding}")
        for exif_fail in result.exif_failures:
            print(f"  [exif] {exif_fail}")
    for item in result.incomplete:      # checks that could not run to completion
        print(f"  [incomplete] {item}")

if result.scope:                        # set only for --only / --skip-patterns runs
    print(f"  scoped verification: {result.scope}")
```

---

## Compliance Alignment

When running with `--compliance`, the verification result feeds into the compliance coverage report. The report maps detected PII categories against the selected framework's requirements and identifies any gaps.

See [[Compliance]] for framework-specific details.
