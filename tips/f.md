# xepew

xepew is a small TypeScript tool for diff count on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

xepew: compact json utility for diff count (typescript)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, deeply nested arrays can exhaust a recursive parser's stack.

## Usage

```sh
npx xepew input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/kejat
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
xepew: document 1: ok - NaN and Infinity are not valid JSON even though JavaScript c
xepew: document 2: ok - deeply nested arrays can exhaust a recursive parser's stack
xepew: document 3: warn - key order is not significant, so canonical output needs an e
xepew: document 4: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
xepew: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
xepew: document 6: ok - duplicate object keys are legal per RFC 8259 but most parser
xepew: document 7: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
