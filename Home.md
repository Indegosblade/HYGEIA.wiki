# HYGEIA documentation

HYGEIA sanitizes copies of filesystem datasets and records actions, verification
findings, and incomplete checks. This wiki is a navigation layer for the reviewed
repository documentation, which changes with the code.
For an installed package, select its release tag when reading repository guides;
newer main documentation can describe behavior beyond that published snapshot.

## Start here

- [[Getting-Started]] — install, prepare input, and review output
- [[CLI-Reference]] — flags, exit status, and pattern scope
- [[Architecture]] — component ownership and the Python API
- [[Verification]] — result semantics and supported coverage
- [[Platform-Handlers]] — schema-specific handling and SQLite carriers
- [[Custom-Rules]] — extending packaged policy
- [[Compliance]] — rule profiles and their limits
- [[Anti-Forensic-Hardening]] — logical artifact cleanup and storage boundaries

A passing scan means no findings within the configured checks, not universal PII
absence. Skipped and scoped runs must not be presented as full verification.
Manifests can contain sensitive paths and should remain private.

See the [repository](https://github.com/Indegosblade/HYGEIA),
[changelog](https://github.com/Indegosblade/HYGEIA/blob/main/CHANGELOG.md), and
[security policy](https://github.com/Indegosblade/HYGEIA/blob/main/SECURITY.md).
