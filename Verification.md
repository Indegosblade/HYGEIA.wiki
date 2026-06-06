# Verification

HYGEIA runs three independent checks after every sanitization. If any check fails, the tool exits with code 2.

## Three Checks

| Check | What It Catches |
|-------|----------------|
| **Regex PII scan** | Emails, phone numbers, SSNs, Apple IDs, GPS coordinates, IMEIs, device names |
| **SQLite freelist** | Non-zero free pages = recoverable records survived VACUUM |
| **EXIF tags** | GPS or device metadata that survived stripping |

## Compliance Alignment

HYGEIA generates JSON audit manifests aligned with:

| Standard | Coverage |
|----------|----------|
| **NIST SP 800-88 Rev. 2** | Clear-level: secure_delete + VACUUM + audit trail |
| **HIPAA Safe Harbor** | 13 of 18 identifiers covered |
| **GDPR Anonymization** | Irreversible: VACUUM rebuild, WAL deleted, verified |

## Manifest Format

The JSON manifest documents every action taken:

```json
{
  "tool": "HYGEIA",
  "version": "1.0.0",
  "ios_version": "15.5",
  "jailbreak": {"detected": true, "type": "dopamine"},
  "summary": {
    "total_files_scanned": 45000,
    "files_deleted": 12000,
    "databases_sanitized": 8,
    "plists_sanitized": 15,
    "exif_stripped": 200,
    "bytes_removed": 2147483648
  },
  "verification": {"passed": true},
  "elapsed_seconds": 1847.3
}
```
