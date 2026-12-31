# jasiv

jasiv checks dates and durations for isoweek ranking problems and prints a short, stable report you can diff in CI.

jasiv - isoweek ranking for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx jasiv sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
jasiv [note] timestamp #1: adding a month to January 31 has no single right answer
jasiv [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
jasiv [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
jasiv [note] timestamp #4: the IANA time zone database changes several times a year
jasiv [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
jasiv [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
jasiv [pass] timestamp #7: adding a month to January 31 has no single right answer
jasiv [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
jasiv [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jasiv only handles isoweek ranking for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
