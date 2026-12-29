# pawar

pawar checks JSON documents for pointer count problems and prints a short, stable report you can diff in CI.

pawar: compact json utility for pointer count (typescript)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Why

The tool exists because a UTF-8 byte order mark before the first brace breaks many strict parsers. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Usage

```sh
npx pawar input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Key order is not significant, so canonical output needs an explicit sort.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Install

```sh
npm install github:fehoz/kejat
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
pawar: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
pawar: document 2: ok - duplicate object keys are legal per RFC 8259 but most parser
pawar: document 3: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
pawar: document 4: ok - key order is not significant, so canonical output needs an e
pawar: document 5: ok - deeply nested arrays can exhaust a recursive parser's stack
pawar: document 6: ok - NaN and Infinity are not valid JSON even though JavaScript c
pawar: document 7: ok - a UTF-8 byte order mark before the first brace breaks many s
pawar: document 8: fix - duplicate object keys are legal per RFC 8259 but most parser
pawar: document 9: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
