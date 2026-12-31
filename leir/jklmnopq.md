# mikir

I wrote mikir after the third time bracket lineage in TOML files broke a release; it is one Python file.

mikir - bracket lineage for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mikir sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys.

## Sample output

```
mikir [note] table #1: inline tables cannot span multiple lines in TOML 1.0
mikir [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
mikir [pass] table #3: local date-times carry no offset and are easy to misread as 
mikir [note] table #4: integers are 64-bit, so larger values must be strings
mikir [repair] table #5: dotted keys and table headers can define the same table in c
mikir [pass] table #6: a table cannot be defined twice, even with the same keys
mikir [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
mikir [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
mikir [repair] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
