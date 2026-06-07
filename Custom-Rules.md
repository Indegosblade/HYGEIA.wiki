# Custom Rules

HYGEIA ships with rules covering Chrome, Firefox, iOS, Android, Windows, macOS, and Linux out of the box. The generic engine handles anything else automatically — scanning every TEXT column in every SQLite database for PII patterns without platform-specific configuration.

Custom rules are for when you need to control which files are deleted vs. preserved, or apply column-level SQL to specific databases beyond what the built-in handlers cover.

---

## Rule Files

HYGEIA loads rules from `hygeia/rules/`. Create or modify these JSON files:

### pii_patterns.json (PII detection patterns)

The single source of truth for all regex-based detection. Organized into selectable categories:

```json
{
  "categories": {
    "identity": {
      "ssn": {
        "pattern": "\\b\\d{3}-\\d{2}-\\d{4}\\b",
        "description": "US Social Security Number"
      }
    },
    "financial": {
      "credit_card": {
        "pattern": "\\b(?:4\\d{3}|5[1-5]\\d{2}|3[47]\\d{2}|6011)[-\\s]?\\d{4}[-\\s]?\\d{4}[-\\s]?\\d{4}\\b",
        "description": "Visa/MC/Amex/Discover"
      }
    }
  }
}
```

Users select patterns via `--only`/`--skip-patterns` on the CLI or `load_patterns(only=..., skip=...)` in code.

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
  }
]
```

### plist_patterns.json

Sensitive key patterns for binary plist redaction. Useful for Apple and some cross-platform app configs.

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

## Pattern Selection (no custom files needed)

For most use cases, you don't need custom rule files. Use the built-in pattern selection:

```bash
# Only run identity + financial patterns
hygeia --input /data --output /clean --only identity,financial

# Skip crypto wallet detection
hygeia --input /data --output /clean --skip-patterns crypto

# Only detect VINs and credit cards
hygeia --input /data --output /clean --only vin,credit_card

# List all available categories and patterns
hygeia --list-patterns
```

---

## Classification Priority

For each file in the dump:

1. **Preserve patterns** checked first (preserves always win)
2. **Delete patterns** checked (directory match, extension match, scoped extension match)
3. **Platform handler** checked (table signature → surgical sanitization)
4. **Selective DB rules** checked (path suffix match)
5. **Plist patterns** checked (`.plist` extension)
6. **Generic scanner** (regex + column-name scan of all remaining SQLite databases)
7. **Default: PRESERVE** (safe by default — unknown files are kept)
