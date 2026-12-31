# zocis

I wrote zocis after the third time rfc2822 verdict in dates and durations broke a release; it is one TypeScript file.

zocis - rfc2822 verdict for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zocis sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
zocis [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
zocis [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
zocis [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
zocis [note] timestamp #4: adding a month to January 31 has no single right answer
zocis [pass] timestamp #5: the IANA time zone database changes several times a year
zocis [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zocis only handles rfc2822 verdict for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
