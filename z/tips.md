# wajix

wajix checks TLS certificates for notbefore tally problems and prints a short, stable report you can diff in CI.

wajix - notbefore tally for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m wajix sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
wajix [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
wajix [pass] certificate #2: wildcards cover exactly one label, not sub-subdomains
wajix [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
wajix [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
wajix [note] certificate #5: intermediate certificates must be sent by the server; client
wajix [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
wajix [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
wajix [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
wajix [note] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
