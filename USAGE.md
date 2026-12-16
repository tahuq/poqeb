# Using poqeb

This usage guide shows how to run poqeb on image metadata, from a one-off altitude ref check to a step in a CI job.

```sh
python -m poqeb sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
