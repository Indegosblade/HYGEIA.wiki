# iOS Ruleset (Default)

The included rules cover iOS filesystem dumps with 33 delete patterns, 18 preserve paths, 29 sensitive plist keys, and column-level SQL for mixed databases.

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

## Jailbreak Detection

Automatic detection and preservation of three jailbreak families:

| Jailbreak | Detection Markers |
|-----------|------------------|
| Dopamine | `/var/jb/basebin/jailbreakd` + `libjailbreak.dylib` |
| palera1n | `/cores/jbinit.log` |
| RootHide | `/var/jb-*/` (randomized paths) |

Detected jailbreak files are always preserved, regardless of other rules.
