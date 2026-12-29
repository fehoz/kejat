# kizug

This repository holds kizug, a dependency-free TypeScript helper that makes task guard on Markdown files predictable.

kizug: compact md utility for task guard (typescript)


## Links

- [Releases](https://github.com/fehoz/kejat/releases) and [wiki](https://github.com/fehoz/kejat/wiki)

## Usage

```sh
npx kizug input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:fehoz/kejat
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
kizug: file 1: fix - trailing double spaces create hard line breaks that editors 
kizug: file 2: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
kizug: file 3: ok - fenced code blocks can use backticks or tildes, and the fenc
kizug: file 4: ok - setext headings (underlined with === or ---) are easy to mis
kizug: file 5: ok - HTML blocks inside Markdown switch the parser into a differe
kizug: file 6: fix - heading anchors differ between renderers when titles contain
kizug: file 7: warn - trailing double spaces create hard line breaks that editors 
kizug: file 8: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
