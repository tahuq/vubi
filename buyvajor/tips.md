# pidih

pidih checks TOML files for subtable breakdown problems and prints a short, stable report you can diff in CI.

pidih - subtable breakdown for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m pidih sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys.

## Sample output

```
pidih [repair] table #1: integers are 64-bit, so larger values must be strings
pidih [pass] table #2: local date-times carry no offset and are easy to misread as 
pidih [note] table #3: inline tables cannot span multiple lines in TOML 1.0
pidih [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
pidih [note] table #5: dotted keys and table headers can define the same table in c
pidih [note] table #6: a table cannot be defined twice, even with the same keys
pidih [note] table #7: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

pidih only handles subtable breakdown for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
