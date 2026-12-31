# difav

difav checks measured quantities for dimension recap problems and prints a short, stable report you can diff in CI.

difav - dimension recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx difav sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while dimensionless ratios still need a stated base to compare.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
difav [note] quantity #1: US customary and imperial gallons differ by about 20 percent
difav [pass] quantity #2: dimensionless ratios still need a stated base to compare
difav [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
difav [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
difav [note] quantity #5: floating-point rounding makes repeated unit conversion drift
difav [note] quantity #6: the abbreviation m can mean metre or minute depending on con
difav [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
difav [pass] quantity #8: dimensionless ratios still need a stated base to compare
difav [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
