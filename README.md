# vugof

Lint-style bool spell checks for INI and config files, implemented in Python with zero dependencies.

Bool spell checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
python -m vugof sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: repeated keys either override, append or raise, depending on the library; and separately, line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/gomyx/vugof
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.
- There is no INI standard; every parser picks its own comment and escape rules.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[FIXABLE] vugof setting=1 repeated keys either override, append or raise, depending on
[OK] vugof setting=2 line continuation with leading whitespace is a Python config
[FIXABLE] vugof setting=3 section names may or may not be case-sensitive
[FIXABLE] vugof setting=4 inline comments after a value are part of the value for some
[FIXABLE] vugof setting=5 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
