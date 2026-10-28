# Architecture

```text
stable source -> copy -> classify -> sanitize supported content
              -> verify and aggregate errors -> private manifest
```

The CLI owns copying and stage coordination. Database handlers own schema-specific
changes; the generic sanitizer handles remaining SQLite values. Text, plist,
filesystem, and media processors own their respective transformations.

`sqlite_catalog` supplies the sanitizer and verifier's table/column inventory.
The verifier is a separate pass but shares this inventory and the pattern policy;
its result is not independent proof of completeness.

[Module ownership](https://github.com/Indegosblade/HYGEIA/blob/main/docs/ARCHITECTURE.md)
· [Python API and caller responsibilities](https://github.com/Indegosblade/HYGEIA/blob/main/docs/API.md)
