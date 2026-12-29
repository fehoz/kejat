# foqih

This repository holds foqih, a dependency-free Python helper that makes bogon report on network identifiers predictable.

foqih: compact net utility for bogon report (python)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: private and reserved ranges change slowly but do change (RFC 6890 and successors), and 4-byte ASNs can be written as plain integers or in asdot notation.

## Usage

```sh
python -m foqih input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/kejat
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
foqih: record 1: ok - private and reserved ranges change slowly but do change (RFC
foqih: record 2: ok - 4-byte ASNs can be written as plain integers or in asdot not
foqih: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
foqih: record 4: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
foqih: record 5: ok - CIDR blocks with host bits set are accepted by some tools an
foqih: record 6: ok - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
