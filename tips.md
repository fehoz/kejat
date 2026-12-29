# duvik

duvik grew out of a script I kept copying between projects to handle etag score in checksums and digests.

duvik: compact hash utility for etag score (typescript)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/kejat
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx duvik input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value.

## Example report

```
duvik: digest 1: ok - the same file hashed in text mode on Windows can differ
duvik: digest 2: warn - line-ending conversion changes the hash of a text file
duvik: digest 3: warn - truncated digests are common in UIs but weaker
duvik: digest 4: ok - base64 and base64url encodings differ in two characters and 
duvik: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
duvik: digest 6: warn - hex digests may be upper or lower case for the same value
duvik: digest 7: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
