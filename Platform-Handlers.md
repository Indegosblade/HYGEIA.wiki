# Platform Handlers

HYGEIA ships with 20 schema-aware database handlers across 7 platforms. Each handler is tested against real-world databases from that platform. Detection is by table signature — HYGEIA opens the database, reads its schema, and matches against known structures. No reliance on filenames or directory paths.

When no handler matches, the generic scanner examines every TEXT column in every table for PII patterns. You never have to configure anything — point HYGEIA at a directory and it figures out what it's looking at.

---

## Chrome / Chromium (4 handlers)

| Handler | Detection Signature | Tables Nuked |
|---------|-------------------|--------------|
| `chrome_history` | `urls` + `visits` + `visit_source` | `urls`, `visits`, `visit_source`, `keyword_search_terms`, `downloads`, `downloads_url_chains` |
| `chrome_login` | `logins` + `insecure_credentials` | `logins`, `insecure_credentials`, `stats`, `field_info`, `password_notes` |
| `chrome_webdata` | `autofill` + `credit_cards` + `keywords` | `autofill`, `autofill_profiles`, `credit_cards`, `keywords`, `local_addresses` |
| `chrome_cookies` | `cookies` + `meta` | `cookies` |

**Additional cleanup**: LevelDB localStorage/IndexedDB directory deletion, Chrome session data (Current Session, Last Session), Shortcuts, Top Sites, Favicons, DIPS, Network Action Predictor, Extension Cookies, Affiliation Database, Media History.

---

## Firefox (3 handlers)

| Handler | Detection Signature | Tables Nuked |
|---------|-------------------|--------------|
| `firefox_places` | `moz_places` + `moz_historyvisits` | `moz_places`, `moz_historyvisits`, `moz_inputhistory`, `moz_bookmarks` |
| `firefox_formhistory` | `moz_formhistory` | `moz_formhistory` |
| `firefox_cookies` | `moz_cookies` | `moz_cookies`, `moz_perms`, `moz_hosts` |

**Additional cleanup**: permissions.sqlite, content-prefs.sqlite, key4.db (key material), cert9.db, signons.sqlite, webappsstore.sqlite. IndexedDB storage directory deletion. Session restore file deletion (sessionstore.jsonlz4).

---

## iOS (8 handlers)

| Handler | Detection Signature | Strategy |
|---------|-------------------|----------|
| `contacts_ios` | `ABPerson` + `ABMultiValue` | Full table nuke |
| `messages_ios` | `message` + `chat` + `handle` | Full table nuke |
| `photos_ios` | `ZASSET` + `ZGENERICASSET` | Column-level: NULL GPS, delete face data |
| `health_ios` | `samples` + `quantity_samples` + `objects` | Full table nuke |
| `safari_history` | `history_items` + `history_visits` | Full table nuke |
| `safari_bookmarks` | `bookmarks` + `folders` | Full table nuke |
| `notes_ios` | `ZICCLOUDSYNCINGOBJECT` + `ZICNOTEDATA` | Column-level surgery |
| `knowledgec` | `ZOBJECT` + `ZSTRUCTUREDMETADATA` | Column-level: redact 3rd-party apps, preserve system |
| `screentime` | `kusage` + `kapp_usage` | Full table nuke |
| `tcc` | `access` | Full table nuke (permission grants) |

### Column-Level Surgery

**knowledgeC.db**: CoreDuet's knowledge database tracks app usage, device state, and user activity. Preserves system app usage data while redacting third-party app names:

```sql
UPDATE ZOBJECT SET ZVALUESTRING = '[REDACTED]'
  WHERE ZVALUESTRING NOT LIKE 'com.apple.%';
DELETE FROM ZOBJECT WHERE ZSTREAMNAME LIKE '%safari%';
```

**Photos.sqlite**: Removes GPS coordinates and facial recognition data, preserves photo metadata structure:

```sql
UPDATE ZASSET SET ZLATITUDE = NULL, ZLONGITUDE = NULL;
DELETE FROM ZDETECTEDFACE;
DELETE FROM ZFACECROP;
DELETE FROM ZPERSON;
```

### Jailbreak Detection

Automatic detection and preservation of three jailbreak families:

| Jailbreak | Detection Markers |
|-----------|------------------|
| **Dopamine** | `/var/jb/basebin/jailbreakd` + `libjailbreak.dylib` |
| **palera1n** | `/cores/jbinit.log` |
| **RootHide** | `/var/jb-*/` (randomized paths) |

Detected jailbreak files are always preserved regardless of other rules.

### SEGB Biome Streams

iOS 16+ SEGB (Structured Event Graph Binary) format telemetry — app usage, location, device state. Detected and deleted.

---

## Android (3 handlers)

| Handler | Detection Signature | Tables Nuked |
|---------|-------------------|--------------|
| `android_contacts` | `raw_contacts` + `data` + `mimetypes` | `raw_contacts`, `data`, `phone_lookup`, `name_lookup` |
| `android_sms` | `sms` + `threads` + `canonical_addresses` | `sms`, `threads`, `canonical_addresses` |
| `android_calendar` | `Events` + `Calendars` + `Attendees` | `Events`, `Attendees`, `Reminders`, `Instances` |

**Additional cleanup**: thumbnail caches (DCIM/.thumbnails), Google Analytics databases, accounts.db, webview.db, telephony.db.

---

## Windows (1 handler)

| Handler | Detection Signature | Strategy |
|---------|-------------------|----------|
| `windows_webcache` | `Entries` + `Containers` | Selective: clear browsing entries, preserve schema |

**Filesystem-level cleanup**: Prefetch files (.pf), jump lists (.automaticDestinations-ms), LNK files, event logs (.evtx), recycle bin markers ($I/$R files), swap/hibernation files (pagefile.sys, swapfile.sys, hiberfil.sys), thumbnail caches (Thumbcache_*.db).

---

## macOS

No schema-based handler (macOS databases vary widely), but filesystem-level coverage:

- **TCC.db**: Permission grants cleared
- **Quarantine events**: `com.apple.LaunchServices.QuarantineEventsV2` table nuked
- **Spotlight indexes**: `.Spotlight-V100` directories deleted
- **FSEvents**: `.fseventsd` directories deleted
- **Shell history**: All history files deleted
- **Accounts databases**: Cleared

---

## Linux

Filesystem-level coverage:

- Shell history files (`.bash_history`, `.zsh_history`, `.python_history`, `.node_repl_history`, etc.)
- GNOME Tracker databases (`meta.db`, `data.db`)
- Thumbnail caches (`~/.cache/thumbnails/`)
- systemd journal artifacts

---

## Generic Fallback

Any SQLite database that doesn't match a known signature gets full generic scanning:

1. Every TEXT column in every table is regex-scanned against 40+ PII patterns
2. Columns with sensitive names (60+ patterns) get blanket `[REDACTED]` regardless of content
3. Tables with known-PII names (80+ patterns) get all rows deleted
4. FTS shadow tables are rebuilt
5. Database is VACUUMed

This means even databases HYGEIA has never seen before get sanitized. The platform handlers just do it more surgically.

---

## Adding New Handlers

To add support for a new database type:

1. Identify the unique table signature (2-3 tables that only exist in this database type)
2. Add the signature to `_DETECTION_SIGNATURES` in `platform_handlers.py`
3. Add the tables to nuke in `_NUKE_TABLES` (or write a custom handler function for column-level surgery)
4. Run the test suite to verify no signature collisions

The detection system is designed so new platforms can be added in <20 lines of code.
