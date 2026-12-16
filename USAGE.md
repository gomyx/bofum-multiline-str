# Using bofum-multiline-str

This usage guide shows how to run bofum-multiline-str on TOML files, from a one-off multiline str check to a step in a CI job.

```sh
python -m bofum-multiline-str sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
