# Using quqiw-user-sort

This usage guide shows how to run quqiw-user-sort on Dockerfiles, from a one-off user sort check to a step in a CI job.

```sh
python -m quqiw-user-sort sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
