# iOS Ruleset

The default rule files in `hygeia/rules/` target iOS filesystem dumps. These rules run automatically when HYGEIA detects iOS-specific paths. For non-iOS input, HYGEIA falls through to the generic platform-agnostic engine.

The iOS ruleset includes 33 delete patterns, 18 preserve paths, 29 sensitive plist keys, and column-level SQL for mixed databases.

---

## What Gets Removed

| Category | Target | Method |
|----------|--------|--------|
| Photos & Videos | DCIM/, PhotoData/, Recordings/ | Directory delete |
| Messages | sms.db + WAL + Attachments/ | WAL-aware delete |
| Contacts | AddressBook.sqlitedb | WAL-aware delete |
| Call History | CallHistory.storedata | WAL-aware delete |
| Safari | History.db, Cookies/ | WAL-aware delete |
| Health | healthdb_secure.sqlite | WAL-aware delete |
| Location | routined caches, locationd | WAL-aware delete |
| Accounts | Accounts3.sqlite, iCloud tokens | WAL-aware delete |
| Keyboard Cache | dynamic-text.dat | File delete |
| Biome Streams | iOS 16+ SEGB binary telemetry | Directory delete |
| Third-party Apps | All non-jailbreak app containers | Directory delete |
| Credentials | OAuth tokens, passwords in plists | Key-level redaction |
| Image EXIF | GPS coordinates, device model | Metadata strip |

---

## What Gets Preserved

| Category | Why |
|----------|-----|
| Kernelcache, kexts | Kernel research |
| dyld shared cache | Framework analysis, symbol resolution |
| System binaries | /System/, /usr/, /bin/, /sbin/ |
| Sandbox profiles | Security boundary mapping |
| Crash logs | Kernel panics, exception traces |
| TCC.db | Permission grants (research value) |
| Jailbreak infrastructure | /var/jb/, Dopamine, basebin, preboot |

---

## Column-Level Database Surgery

Some iOS databases contain both personal data and system metadata in the same tables. HYGEIA applies column-level SQL rules instead of wholesale deletion:

### knowledgeC.db

CoreDuet's knowledge database tracks app usage, device state, and user activity. HYGEIA preserves system app usage data while redacting third-party app names:

```sql
UPDATE ZOBJECT SET ZVALUESTRING = '[REDACTED]'
  WHERE ZVALUESTRING NOT LIKE 'com.apple.%';
DELETE FROM ZOBJECT WHERE ZSTREAMNAME LIKE '%safari%';
```

### Photos.sqlite

The photo library database contains GPS coordinates and facial recognition data alongside photo metadata:

```sql
UPDATE ZASSET SET ZLATITUDE = NULL, ZLONGITUDE = NULL;
DELETE FROM ZDETECTEDFACE;
DELETE FROM ZFACECROP;
DELETE FROM ZPERSON;
```

### TCC.db

The Transparency, Consent, and Control database records which apps have been granted which permissions. The schema is preserved but user-granted permissions are cleared.

---

## Jailbreak Detection

Automatic detection and preservation of three jailbreak families:

| Jailbreak | Detection Markers |
|-----------|------------------|
| **Dopamine** | `/var/jb/basebin/jailbreakd` + `libjailbreak.dylib` |
| **palera1n** | `/cores/jbinit.log` |
| **RootHide** | `/var/jb-*/` (randomized paths) |

Detected jailbreak files are always preserved regardless of other rules. This includes package databases, bootstrap binaries, and jailbreak-specific directories.

---

## SEGB Biome Streams

iOS 16+ uses SEGB (Structured Event Graph Binary) format for system telemetry. These binary streams contain app usage, location, and device state data. HYGEIA detects and deletes SEGB directories.

---

## Combining iOS Rules with Generic Mode

When HYGEIA detects an iOS filesystem dump, it applies the iOS ruleset first, then runs the generic PII scanner on any remaining databases. This catches PII in third-party app databases that aren't covered by iOS-specific rules.

When running with `--compliance`, the compliance profile's extra columns and tables are injected into the generic scanner, extending coverage to framework-specific identifiers (HIPAA medical record numbers, GDPR special categories, etc.).
