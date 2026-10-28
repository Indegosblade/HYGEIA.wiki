# Getting started

Use Python 3.10+ and a virtual environment. The latest published package is
[3.15.3](https://github.com/Indegosblade/HYGEIA/releases/tag/v3.15.3); record its
commit alongside the package version. ExifTool is needed for supported
image metadata removal and verification.

```bash
git clone --branch v3.15.3 --depth 1 https://github.com/Indegosblade/HYGEIA.git
cd HYGEIA
python -m venv .venv
# Activate: source .venv/bin/activate (macOS/Linux)
# Activate: .venv\Scripts\Activate.ps1 (PowerShell)
python -m pip install .
hygeia --help
hygeia --list-patterns
```

Use a stable offline source and a new destination outside the input tree:

```bash
hygeia --input ./data --output ./clean --dry-run
hygeia --input ./data --output ./clean --manifest ./audit.json
```

Review actions and verification before sharing. Keep the manifest private.
Dry runs do not create or verify a sanitized output; direct Python sanitizers
modify their target files in place.

The release page also contains a wheel, source archive, and checksums. Use tagged
documentation for a pinned package; the repository's main guides may describe
newer source behavior.

[Full getting-started guide](https://github.com/Indegosblade/HYGEIA/blob/main/docs/GETTING_STARTED.md)
