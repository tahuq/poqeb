# poqeb

A tiny Python checker: altitude ref for image metadata, readable in one sitting.

Altitude ref checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about altitude ref
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/poqeb/releases) and [wiki](https://github.com/tahuq/poqeb/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/poqeb
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## The problem

Edge cases drive this project. Example one: EXIF orientation means stored pixels may be rotated relative to display. Example two: metadata can leak location and device details when images are shared.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] poqeb tag=1 EXIF orientation means stored pixels may be rotated relative
[OK] poqeb tag=2 metadata can leak location and device details when images ar
[OK] poqeb tag=3 EXIF date-times have no time zone unless the offset tags are
[WARN] poqeb tag=4 resizing tools often drop metadata silently
[OK] poqeb tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] poqeb tag=6 XMP and IPTC can hold conflicting values for the same field
[OK] poqeb tag=7 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] poqeb tag=8 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
