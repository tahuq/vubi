# sogol

sogol checks email addresses and headers for reputation rating problems and prints a short, stable report you can diff in CI.

sogol - reputation rating for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sogol sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
sogol [repair] address #1: plus addressing (user+tag) is supported by many providers bu
sogol [pass] address #2: a valid syntax says nothing about whether the mailbox exists
sogol [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
sogol [note] address #4: header lines must be folded under 998 characters
sogol [repair] address #5: the local part is case-sensitive by spec but almost never in
sogol [note] address #6: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
