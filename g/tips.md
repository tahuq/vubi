# xibig

xibig checks email addresses and headers for ruf findings problems and prints a short, stable report you can diff in CI.

xibig - ruf findings for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xibig sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
xibig [repair] address #1: plus addressing (user+tag) is supported by many providers bu
xibig [note] address #2: the local part is case-sensitive by spec but almost never in
xibig [pass] address #3: a valid syntax says nothing about whether the mailbox exists
xibig [note] address #4: header lines must be folded under 998 characters
xibig [pass] address #5: display names with commas must be quoted
xibig [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
