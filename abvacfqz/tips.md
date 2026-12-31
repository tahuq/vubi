# hisob

hisob exists because keyid grade on TLS certificates kept going wrong in our scripts.

hisob - keyid grade for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hisob sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
hisob [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
hisob [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
hisob [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
hisob [note] certificate #4: PEM bundles can hold certificates in any order, but servers 
hisob [repair] certificate #5: intermediate certificates must be sent by the server; client
hisob [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
hisob [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
hisob [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
