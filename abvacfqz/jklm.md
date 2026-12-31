# sefas

sefas checks URLs for backslash listing problems and prints a short, stable report you can diff in CI.

sefas - backslash listing for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m sefas sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
sefas [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
sefas [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
sefas [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sefas [repair] URL #4: internationalized domain names are compared in punycode form
sefas [pass] URL #5: query parameter order is not significant to most servers but
sefas [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
sefas [note] URL #7: default ports (80, 443) are usually dropped in canonical for
sefas [note] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
sefas [pass] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

sefas only handles backslash listing for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
