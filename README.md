# fefum

I wrote fefum after the third time solar rubric in dates and durations broke a release; it is one TypeScript file.

fefum - solar rubric for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, adding a month to January 31 has no single right answer.

## Running it

```sh
npx fefum sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
fefum [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
fefum [repair] timestamp #2: adding a month to January 31 has no single right answer
fefum [repair] timestamp #3: the IANA time zone database changes several times a year
fefum [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
fefum [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
fefum [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
fefum [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
fefum [pass] timestamp #8: adding a month to January 31 has no single right answer
fefum [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fefum only handles solar rubric for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
