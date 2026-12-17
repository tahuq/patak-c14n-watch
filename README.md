# patak-c14n-watch

Lint-style c14n watch checks for XML documents, implemented in TypeScript with zero dependencies.

C14n watch checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about c14n watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/patak-c14n-watch/releases) and [wiki](https://github.com/tahuq/patak-c14n-watch/wiki)

## The problem

Edge cases drive this project. Example one: an XML declaration's encoding must match the actual bytes. Example two: external entities can read local files if the parser resolves them (XXE).

## Quick start

```sh
npx patak-c14n-watch sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Attribute order is not significant, so canonical form needs sorting.
- Whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:tahuq/patak-c14n-watch
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[WARN] patak-c14n-watch element=1 an XML declaration's encoding must match the actual bytes
[OK] patak-c14n-watch element=2 external entities can read local files if the parser resolve
[WARN] patak-c14n-watch element=3 CDATA sections and escaped text are equivalent after parsing
[OK] patak-c14n-watch element=4 attribute order is not significant, so canonical form needs 
[WARN] patak-c14n-watch element=5 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
