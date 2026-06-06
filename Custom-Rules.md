# Custom Rules

HYGEIA ships with iOS rules by default. The core engine is platform-agnostic -- replace the JSON rule files in `hygeia/rules/` to sanitize any platform.

For most use cases, you don't need custom rules at all. The generic mode scans every TEXT column in every SQLite database for PII patterns without any platform-specific configuration. Custom rules are for when you need to control which files are deleted vs. preserved, or apply column-level SQL to specific databases.

---

## Rule Files

Create four JSON files in your rules directory:

### delete_patterns.json

Directories, file patterns, and database names to delete entirely.

```json
{
  "directories": [
    "AppData/Local/Google/Chrome/User Data/Default/Cache",
    "AppData/Roaming/Mozilla/Firefox/Profiles",
    ".local/share/Trash"
  ],
  "extensions": [".cookie", ".session", ".ldb", ".sst"],
  "databases": [
    "Login Data",
    "Cookies",
    "History",
    "Web Data"
  ],
  "scoped_extensions": {
    ".db": ["History", "Login Data", "Cookies"],
    ".sqlite": ["places", "cookies", "formhistory"]
  }
}
```

### preserve_patterns.json

Paths and extensions that must never be touched. Preserve rules always win over delete rules.

```json
{
  "directories": [
    "Windows/System32",
    "Program Files",
    "/usr/lib",
    "/System/Library"
  ],
  "extensions": [".sys", ".dll", ".exe", ".dylib", ".framework"],
  "critical_files": [
    "boot.ini",
    "ntldr",
    "kernel"
  ]
}
```

### selective_db_rules.json

Column-level SQL for databases that contain both personal and system data. Use when you need to preserve the database structure while removing specific content.

```json
[
  {
    "name": "chrome_history",
    "path_suffix": "History",
    "strategy": "selective",
    "sql_commands": [
      "DELETE FROM urls WHERE url LIKE '%mail%' OR url LIKE '%bank%'",
      "DELETE FROM downloads",
      "DELETE FROM keyword_search_terms"
    ]
  },
  {
    "name": "firefox_places",
    "path_suffix": "places.sqlite",
    "strategy": "selective",
    "sql_commands": [
      "DELETE FROM moz_places WHERE url LIKE '%mail%'",
      "DELETE FROM moz_inputhistory",
      "DELETE FROM moz_bookmarks WHERE title LIKE '%personal%'"
    ]
  }
]
```

### plist_patterns.json

Sensitive key patterns for binary plist redaction. Primarily useful for Apple platforms.

```json
{
  "sensitive_keys": [
    "email", "token", "auth", "password", "credential",
    "oauth", "secret", "api_key", "session", "cookie",
    "account", "username", "phone"
  ],
  "safe_keys": ["version", "build", "bundle", "identifier", "platform"]
}
```

---

## Using Custom Rules

### With the CLI

Place your rule files in a directory and point HYGEIA at them:

```python
from pathlib import Path
from hygeia.scanner import FileScanner

scanner = FileScanner(rules_dir=Path("my_rules/"))
result = scanner.scan_dump(Path("/path/to/dump"))
```

### Without Rules (Generic Mode)

For most non-iOS sanitization, you don't need rules. The generic engine handles everything automatically:

```bash
# Points at any directory -- no rules needed
hygeia --input ~/chrome_profile --output ~/chrome_clean
```

Generic mode:
1. Scans every SQLite database found in the directory
2. Checks every TEXT column in every table against 10 PII regex patterns
3. Checks every column name against 50+ sensitive name patterns
4. Nukes 30+ known PII table names (autofill, logins, cookies, etc.)
5. Rebuilds FTS shadow tables and VACUUMs

---

## Classification Priority

For each file in the dump:

1. **Preserve patterns** checked first (preserves always win)
2. **Delete patterns** checked (directory match, extension match, scoped extension match)
3. **Selective DB rules** checked (path suffix match)
4. **Plist patterns** checked (`.plist` extension)
5. **Default: PRESERVE** (safe by default -- unknown files are kept)
