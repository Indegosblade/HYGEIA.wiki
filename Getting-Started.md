# Getting started

Use Python 3.10+ and a virtual environment. Install from a reviewed source revision;
record its commit alongside the package version. ExifTool is needed for supported
image metadata removal and verification.

```bash
git clone https://github.com/Indegosblade/HYGEIA.git
cd HYGEIA
python -m venv .venv
# Activate the environment using your shell's activation command.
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

[Full getting-started guide](https://github.com/Indegosblade/HYGEIA/blob/main/docs/GETTING_STARTED.md)
