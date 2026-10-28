# Platform handlers and SQLite

Schema signatures identify supported Chrome/Chromium, Firefox, iOS, and Android
databases, plus a SQLite WebCache lookalike. Genuine Windows ESE WebCache files are
not parsed as SQLite. Filesystem removal rules are separate from database handlers.

Generic SQLite processing covers readable values regardless of declared affinity,
including generated/hidden columns and UTF-8/UTF-16 interpretations of BLOBs. Only
the literal reserved `sqlite_` prefix is excluded as internal state. A legal
SQLite-like name is not automatically omitted.

FTS shadows require matching module, configuration, and column shape. Stored-content
and supported external-content FTS5 indexes are rebuilt and checked after cleanup;
contentless or unsupported configurations remain incomplete.

[SQLite coverage and failure behavior](https://github.com/Indegosblade/HYGEIA/blob/main/docs/SQLITE.md)
· [Handler implementation](https://github.com/Indegosblade/HYGEIA/blob/main/hygeia/platform_handlers.py)
