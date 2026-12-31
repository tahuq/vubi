# raqoh

raqoh is a TypeScript utility that inspects dates and durations for hhmm rating issues and returns a precise exit code.

raqoh - hhmm rating for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx raqoh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
raqoh [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
raqoh [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
raqoh [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
raqoh [repair] timestamp #4: the IANA time zone database changes several times a year
raqoh [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
raqoh [pass] timestamp #6: adding a month to January 31 has no single right answer
raqoh [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
raqoh [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
