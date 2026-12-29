# mozaq

mozaq grew out of a script I kept copying between projects to handle tab report in text strings.

mozaq: compact text utility for tab report (python)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/kejat
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m mozaq input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, the longest common subsequence is quadratic in time without pruning. Second, a similarity ratio needs a stated denominator to be comparable.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
mozaq: string 1: warn - the longest common subsequence is quadratic in time without 
mozaq: string 2: fix - a similarity ratio needs a stated denominator to be comparab
mozaq: string 3: ok - grapheme clusters, not code points, are what users see as ch
mozaq: string 4: fix - case folding is not the same as lowercasing for some scripts
mozaq: string 5: fix - whitespace includes more than space and tab in Unicode
mozaq: string 6: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
mozaq: string 7: warn - the longest common subsequence is quadratic in time without 
mozaq: string 8: ok - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
