# Custom Rules

HYGEIA ships with rules covering Chrome, Firefox, iOS, Android, Windows, macOS, and Linux out of the box. The generic engine handles anything else automatically — scanning every TEXT column in every SQLite database for PII patterns without platform-specific configuration.

Custom rules are for when you need to control which files are deleted vs. preserved, or apply column-level SQL to specific databases beyond what the built-in handlers cover.

---

## Rule Files

HYGEIA loads rules from `hygeia/rules/`. Create or modify these JSON files:

### pii_patterns.json (PII detection patterns)

The single source of truth for all regex-based detection. Organized into selectable categories, each with a `description` and a `patterns` map. **The regex key is `regex`, not `pattern`** — `hygeia/patterns.py` reads `pat_def["regex"]` directly, so a `pattern` key is silently ignored:

```json
{
  "categories": {
    "identity": {
      "description": "Personal identity numbers and IDs",
      "patterns": {
        "ssn": {
          "regex": "\\b\\d{3}-\\d{2}-\\d{4}\\b",
          "description": "US Social Security Number"
        }
      }
    },
    "financial": {
      "description": "Financial account identifiers",
      "patterns": {
        "credit_card": {
          "regex": "\\b(?:4\\d{3}|5[1-5]\\d{2}|3[47]\\d{2}|6011)[-\\s]?\\d{4}[-\\s]?\\d{4}[-\\s]?\\d{4}\\b",
          "description": "Visa/MC/Amex/Discover"
        }
      }
    }
  }
}
```

A pattern with a `context_keywords` field (and optional `context_window`, default 120) is treated as context-gated instead of always-on — see the top-level `context_patterns` block in the real file for examples (`keywords` + `window` there, not `context_keywords`/`context_window` — the two blocks use slightly different field names).

Users select patterns via `--only`/`--skip-patterns` on the CLI or `load_patterns(only=..., skip=...)` in code.

### delete_patterns.json

Directories, database filenames, plist filenames, and extensions to delete entirely. **The real top-level keys are `directory_patterns`, `database_patterns`, `plist_delete_files`, `extension_patterns`, and `app_container_delete`** — not `directories`/`extensions`/`databases`/`scoped_extensions`; unrecognized keys are silently ignored by the JSON loader, so a rule written under the wrong key has no effect:

```json
{
  "_comment": "HYGEIA deletion rules — paths and patterns for personal data removal",
  "directory_patterns": [
    "/mobile/Library/SMS/",
    ".local/share/Trash"
  ],
  "database_patterns": [
    "sms.db",
    "WebCacheV01.dat",
    "History.db"
  ],
  "plist_delete_files": [
    "com.apple.wifi.plist"
  ],
  "extension_patterns": [
    {"ext": ".jpg", "scope": "/var/mobile/"}
  ],
  "app_container_delete": {
    "base_path": "/mobile/Containers/Data/Application/",
    "preserve_apps": ["Dopamine", "Sileo"]
  }
}
```

`database_patterns` and `plist_delete_files` are exact filename matches. `directory_patterns` matches by path suffix. `extension_patterns` entries pair an extension with a path scope. `app_container_delete.preserve_apps` lists app-container names to keep (used for jailbreak infrastructure preservation on iOS).

### preserve_patterns.json

Paths and extensions that must never be touched. Preserve rules always win over delete rules. **The real top-level keys are `paths`, `files`, `extensions_always_preserve`, and `jailbreak_markers`** — not `directories`/`extensions`/`critical_files`:

```json
{
  "paths": [
    "Windows/System32",
    "/usr/lib",
    "/System/Library"
  ],
  "files": [
    "boot.ini",
    "ntldr"
  ],
  "extensions_always_preserve": [".sys", ".dll", ".exe", ".dylib"],
  "jailbreak_markers": {
    "dopamine": ["/var/jb/basebin/jailbreakd", "libjailbreak.dylib"],
    "palera1n": ["/cores/jbinit.log"],
    "roothide": ["/var/jb-*/"]
  }
}
```

### selective_db_rules.json

Column-level SQL for databases that contain both personal and system data. Use when you need to preserve the database structure while removing specific content. **The file is a single JSON object with a top-level `databases` array** — not a bare top-level array:

```json
{
  "_comment": "HYGEIA selective database sanitization — column-level rules for mixed databases",
  "databases": [
    {
      "name": "knowledgeC",
      "path_suffix": "CoreDuet/Knowledge/knowledgeC.db",
      "strategy": "selective",
      "sql_commands": [
        "UPDATE ZOBJECT SET ZVALUESTRING = '[REDACTED]' WHERE ZVALUESTRING NOT LIKE 'com.apple.%' AND ZVALUESTRING IS NOT NULL",
        "DELETE FROM ZOBJECT WHERE ZSTREAMNAME LIKE '%safari%'"
      ]
    },
    {
      "name": "TCC.db",
      "path_suffix": "Library/TCC/TCC.db",
      "strategy": "preserve",
      "sql_commands": [],
      "_comment": "Preserve entirely — permission grants are valuable for research"
    }
  ]
}
```

A `strategy: "preserve"` entry with empty `sql_commands` is a documented way to exempt a matched database from any modification.

### plist_patterns.json

Sensitive key patterns for binary plist redaction. Useful for Apple and some cross-platform app configs. **The real top-level keys are `sanitize_paths`, `always_sanitize_files`, `never_sanitize_files`, `redact_all_values_files`, and `sensitive_key_patterns`** — not `sensitive_keys`/`safe_keys`:

```json
{
  "sanitize_paths": [
    "/mobile/Library/Preferences/"
  ],
  "always_sanitize_files": [
    "com.apple.mobilephone.plist"
  ],
  "never_sanitize_files": [
    "com.apple.security.plist"
  ],
  "redact_all_values_files": [
    "com.apple.MobileGestalt.plist"
  ],
  "sensitive_key_patterns": [
    "email", "token", "auth", "password", "credential",
    "oauth", "secret", "apikey", "api_key", "session", "cookie",
    "account", "username", "phone"
  ]
}
```

`sensitive_key_patterns` are substring matches against plist key names (recursive key-walk). `never_sanitize_files` is the closest analog to a "safe list" — files that are never touched regardless of key matches.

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
2. **Delete patterns** checked (directory match, database filename match, extension+scope match)
3. **Platform handler** checked (table signature → surgical sanitization)
4. **Selective DB rules** checked (path suffix match)
5. **Plist patterns** checked (`.plist` extension)
6. **Generic scanner** (regex + column-name scan of all remaining SQLite databases)
7. **Default: PRESERVE** (safe by default — unknown files are kept)
