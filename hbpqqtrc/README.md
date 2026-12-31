# neqez

neqez checks TOML files for exponent outline problems and prints a short, stable report you can diff in CI.

neqez - exponent outline for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m neqez sample.toml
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
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys.

## Sample output

```
neqez [note] table #1: local date-times carry no offset and are easy to misread as 
neqez [note] table #2: inline tables cannot span multiple lines in TOML 1.0
neqez [note] table #3: dotted keys and table headers can define the same table in c
neqez [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
neqez [repair] table #5: integers are 64-bit, so larger values must be strings
neqez [pass] table #6: a table cannot be defined twice, even with the same keys
neqez [note] table #7: local date-times carry no offset and are easy to misread as 
neqez [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
neqez [repair] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

neqez only handles exponent outline for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
