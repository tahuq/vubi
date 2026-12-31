# gecup

I wrote gecup after the third time xrange coverage in version strings broke a release; it is one TypeScript file.

gecup - xrange coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gecup sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
gecup [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
gecup [note] version #2: a leading v is common in tags but not part of the semver gra
gecup [note] version #3: pre-release versions sort before the release with the same c
gecup [repair] version #4: leading zeros in numeric fields are invalid
gecup [repair] version #5: build metadata after + is ignored for precedence
gecup [repair] version #6: numeric pre-release identifiers compare numerically, others 
gecup [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
gecup [pass] version #8: a leading v is common in tags but not part of the semver gra
gecup [note] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
