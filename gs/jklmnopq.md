# jeqew

jeqew exists because ciexyz hygiene on color values kept going wrong in our scripts.

jeqew - ciexyz hygiene for color values, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while sRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jeqew sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
jeqew [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
jeqew [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
jeqew [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
jeqew [repair] color #4: alpha may be written as 0-1 or as a percentage
jeqew [repair] color #5: named CSS colors differ slightly from X11 names with the sam
jeqew [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
