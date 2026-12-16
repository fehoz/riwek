# riwek

This repository holds riwek, a dependency-free TypeScript helper that makes key fix on JSON documents predictable.

riwek: compact json utility for key fix (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about key fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/riwek/releases) and [wiki](https://github.com/fehoz/riwek/wiki)

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/riwek
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx riwek input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
riwek: document 1: fix - deeply nested arrays can exhaust a recursive parser's stack
riwek: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
riwek: document 3: fix - a UTF-8 byte order mark before the first brace breaks many s
riwek: document 4: warn - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
