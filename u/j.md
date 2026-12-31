# xemag

I wrote xemag after the third time midnight layout in dates and durations broke a release; it is one TypeScript file.

xemag - midnight layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xemag sample.time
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
xemag [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
xemag [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
xemag [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
xemag [repair] timestamp #4: the IANA time zone database changes several times a year
xemag [note] timestamp #5: adding a month to January 31 has no single right answer
xemag [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
xemag [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
xemag [note] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
