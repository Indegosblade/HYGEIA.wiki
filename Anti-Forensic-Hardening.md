# Anti-Forensic Hardening

HYGEIA produces output that withstands examination by forensic tools including Cellebrite UFED, Autopsy, EnCase, and Magnet AXIOM.

---

## Techniques

| Technique | What It Defeats |
|-----------|----------------|
| WAL checkpoint + companion file deletion | WAL file carving for deleted records |
| `PRAGMA secure_delete = ON` | Deleted cell recovery within live database pages |
| VACUUM rebuild (failure surfaced, never silent) | Freelist page carving from unallocated database pages |
| FTS shadow table rebuild (fails closed on contentless/external-content tables) | Full-text search index data recovery (`*_content`, `*_segments`) |
| LevelDB directory deletion | Chrome localStorage/IndexedDB content carving |
| Thumbnail cache deletion | Thumbnail persistence after source file deletion |
| Swap/hibernation file deletion | RAM artifact recovery from pagefile.sys, hiberfil.sys |
| Shell history deletion | Command-line credential and activity recovery |
| Spotlight/search index deletion | Indexed document content recovery |
| Timestamp normalization | MACB timeline reconstruction and activity correlation |

---

## SQLite Deep Clean

The single most critical technical insight: **deleting rows from a SQLite database does not delete the data.**

### WAL (Write-Ahead Logging)

WAL is the default journal mode for SQLite on iOS, Android, Chrome, Firefox, and most modern applications. The `.db-wal` file contains uncommitted transactions, recently-deleted records, and overflow data. Forensic tools specifically target WAL files because they contain 50-95% of recoverable PII.

HYGEIA flushes the WAL with `PRAGMA wal_checkpoint(TRUNCATE)` before any sanitization begins. After sanitization, all `.db-wal`, `.db-shm`, and `.db-journal` companion files are deleted.

### Secure Delete

Without `PRAGMA secure_delete = ON`, SQLite marks deleted cells as free but leaves the content readable. Forensic tools recover this data trivially. HYGEIA enables secure_delete before any DELETE or UPDATE operations, forcing SQLite to overwrite freed content with zeros.

### Free Pages (Freelist)

Even after deleting rows with secure_delete enabled, the database file contains free pages -- entire 4KB blocks that held deleted records. The content of these pages is recoverable. `VACUUM` rebuilds the entire database file from scratch, eliminating all free pages and producing a minimal-size output.

### FTS Shadow Tables

Full-text search indexes maintain shadow tables (`*_content`, `*_segments`, `*_segdir`) that retain indexed text even after the source table is emptied. A database that had FTS enabled and was then "cleaned" by deleting source rows still contains the original text in its shadow tables. HYGEIA rebuilds or deletes FTS shadow tables before VACUUM.

---

## Filesystem Deep Clean

### LevelDB Stores

Chrome localStorage, IndexedDB, and Session Storage use LevelDB format (`.ldb`, `.sst`, `.log` files in directory trees). These contain arbitrary application data including tokens, user preferences, and cached content. Partial cleanup is unreliable -- HYGEIA deletes the entire directory tree.

### Thumbnail Caches

Thumbnails survive deletion of the original image. Forensic tools specifically target thumbnail databases:

- iOS: `PhotoData/Thumbnails/`
- Android: `DCIM/.thumbnails/`
- Windows: `Thumbcache_*.db`
- macOS: `~/.cache/thumbnails/`

### Swap and Hibernation

RAM snapshots written to disk contain in-memory credentials, decrypted content, and session data:

- Windows: `pagefile.sys`, `swapfile.sys`, `hiberfil.sys`
- macOS: `sleepimage`

### Search Indexes

Full-text search indexes contain copies of document content:

- macOS/iOS: `.Spotlight-V100/`
- Windows: `Windows.edb`
- iOS: `SearchHistory.db`

### Session Data

Browser session files contain open tab URLs, form data, and scroll positions:

- Chrome: `Current Session`, `Last Session`
- Firefox: `sessionstore.jsonlz4`

---

## Timestamp Normalization

Flag: `--normalize-timestamps`

File timestamps (Modified, Accessed, Created, Born) enable timeline reconstruction -- correlating user activity across files. The `--normalize-timestamps` flag sets all file timestamps to a uniform epoch value (2000-01-01 00:00:00 UTC), defeating MACB timeline analysis.

This is particularly important for:
- Forensic timeline tools that reconstruct user activity from file access patterns
- Correlation attacks that match timestamps across different data sources
- Activity profiling based on file creation/modification patterns
