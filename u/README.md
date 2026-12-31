# lonut

lonut exists because emptyseg triage on URLs kept going wrong in our scripts.

lonut - emptyseg triage for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lonut sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
lonut [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
lonut [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lonut [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
lonut [pass] URL #4: internationalized domain names are compared in punycode form
lonut [pass] URL #5: query parameter order is not significant to most servers but
lonut [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
