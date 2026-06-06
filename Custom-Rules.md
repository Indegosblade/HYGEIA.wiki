# Custom Rules

HYGEIA ships with iOS rules by default. To sanitize other platforms, create your own JSON rule files.

## Setup

```python
from pathlib import Path
from hygeia.scanner import FileScanner

scanner = FileScanner(rules_dir=Path("my_rules/"))
result = scanner.scan_dump(Path("/path/to/dump"))
```

## Rule Files

Create four JSON files in your rules directory:

### delete_patterns.json

Directories and file patterns to delete entirely.

```json
{
  "directories": [
    "AppData/Local/Google/Chrome/User Data/Default/Cache",
    "AppData/Roaming/Mozilla/Firefox/Profiles"
  ],
  "extensions": [".cookie", ".session"],
  "scoped_extensions": {
    ".db": ["History", "Login Data", "Cookies"],
    ".sqlite": ["places", "cookies"]
  }
}
```

### preserve_patterns.json

Paths and extensions that must never be touched.

```json
{
  "directories": [
    "Windows/System32",
    "Program Files"
  ],
  "extensions": [".sys", ".dll", ".exe"],
  "critical_files": [
    "boot.ini",
    "ntldr"
  ]
}
```

### selective_db_rules.json

Column-level SQL for databases that contain both personal and system data.

```json
[
  {
    "name": "chrome_history",
    "path_suffix": "History",
    "strategy": "selective",
    "sql_commands": [
      "DELETE FROM urls WHERE url LIKE '%mail%' OR url LIKE '%bank%'",
      "DELETE FROM downloads"
    ]
  }
]
```

### plist_patterns.json

Sensitive key patterns for binary plist redaction. Only needed for Apple platforms.

```json
{
  "sensitive_keys": ["email", "token", "auth", "password", "credential"],
  "safe_keys": ["version", "build", "bundle"]
}
```

## How Classification Works

For each file in the dump:

1. Check preserve patterns first (preserves always win)
2. Check delete patterns (directory match, extension match, scoped extension match)
3. Check selective DB rules (path suffix match)
4. Check plist patterns (`.plist` extension)
5. Default: PRESERVE (safe by default)
