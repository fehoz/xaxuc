# xaxuc

xaxuc is a small TypeScript tool for float fix on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

xaxuc: compact json utility for float fix (typescript)


## Links

- [Releases](https://github.com/fehoz/xaxuc/releases) and [wiki](https://github.com/fehoz/xaxuc/wiki)

## Usage

```sh
npx xaxuc input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/xaxuc
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
xaxuc: document 1: ok - NaN and Infinity are not valid JSON even though JavaScript c
xaxuc: document 2: fix - duplicate object keys are legal per RFC 8259 but most parser
xaxuc: document 3: fix - key order is not significant, so canonical output needs an e
xaxuc: document 4: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
xaxuc: document 5: ok - a UTF-8 byte order mark before the first brace breaks many s
xaxuc: document 6: fix - deeply nested arrays can exhaust a recursive parser's stack
xaxuc: document 7: ok - NaN and Infinity are not valid JSON even though JavaScript c
xaxuc: document 8: ok - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
