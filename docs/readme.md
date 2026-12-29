# kojus

This repository holds kojus, a dependency-free Python helper that makes trailing lint on CSV files predictable.

kojus: compact csv utility for trailing lint (python)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and mixed line endings appear when files are concatenated.

## Install

```sh
pip install git+https://github.com/fehoz/kejat
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kojus input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Header names often differ only in case, spaces or punctuation.
- Empty trailing columns change the field count per row.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row.

## Example report

```
kojus: row 1: warn - numeric-looking IDs lose leading zeros when opened in spread
kojus: row 2: fix - mixed line endings appear when files are concatenated
kojus: row 3: fix - Excel adds a BOM and may use semicolons in some locales
kojus: row 4: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

kojus only handles trailing lint for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
