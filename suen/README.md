# qipaj

I wrote qipaj after the third time overwrite triage in TOML files broke a release; it is one Python file.

qipaj - overwrite triage for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qipaj sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while integers are 64-bit, so larger values must be strings.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
qipaj [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
qipaj [repair] table #2: integers are 64-bit, so larger values must be strings
qipaj [pass] table #3: dotted keys and table headers can define the same table in c
qipaj [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
qipaj [pass] table #5: a table cannot be defined twice, even with the same keys
qipaj [repair] table #6: local date-times carry no offset and are easy to misread as 
qipaj [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
qipaj [pass] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qipaj only handles overwrite triage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
