# jopil

jopil is a Python utility that inspects TOML files for spec sanity issues and returns a precise exit code.

jopil - spec sanity for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m jopil sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
jopil [pass] table #1: a table cannot be defined twice, even with the same keys
jopil [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
jopil [repair] table #3: dotted keys and table headers can define the same table in c
jopil [pass] table #4: integers are 64-bit, so larger values must be strings
jopil [note] table #5: inline tables cannot span multiple lines in TOML 1.0
jopil [repair] table #6: local date-times carry no offset and are easy to misread as 
jopil [note] table #7: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jopil only handles spec sanity for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

jopil only handles spec sanity for TOML files. Anything else is left to other tools.
