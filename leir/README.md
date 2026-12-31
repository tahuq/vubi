# kelal

kelal checks URLs for nullbyte ranking problems and prints a short, stable report you can diff in CI.

kelal - nullbyte ranking for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kelal sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
kelal [note] URL #1: default ports (80, 443) are usually dropped in canonical for
kelal [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
kelal [pass] URL #3: query parameter order is not significant to most servers but
kelal [repair] URL #4: internationalized domain names are compared in punycode form
kelal [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kelal only handles nullbyte ranking for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
