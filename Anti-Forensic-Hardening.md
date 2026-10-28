# Artifact cleanup and storage boundaries

HYGEIA processes logical files in a working dataset. Its cleanup mechanisms include
SQLite WAL preparation, secure deletion, supported FTS rebuilding, VACUUM, and
rule-based removal of selected stores, caches, histories, and filesystem metadata.

These mechanisms address known places where data may remain in the output. They
are not evidence of resistance to every forensic product or recovery method.
Deletion and overwriting cannot guarantee removal from SSD remapping, filesystem
snapshots, backups, or unallocated sectors. Timestamp normalization does not erase
all external timeline evidence.

Review action errors and verification. Failed cleanup must remain visible;
unsupported content must not be described as proven absent.

[SQLite mechanics](https://github.com/Indegosblade/HYGEIA/blob/main/docs/SQLITE.md)
· [Verification boundaries](https://github.com/Indegosblade/HYGEIA/blob/main/docs/VERIFICATION.md)
