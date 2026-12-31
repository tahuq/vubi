# jiniv

I wrote jiniv after the third time bitdepth layout in color values broke a release; it is one Python file.

jiniv - bitdepth layout for color values, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m jiniv sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
jiniv [pass] color #1: alpha may be written as 0-1 or as a percentage
jiniv [note] color #2: named CSS colors differ slightly from X11 names with the sam
jiniv [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
jiniv [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
jiniv [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
jiniv [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
jiniv [pass] color #7: alpha may be written as 0-1 or as a percentage
jiniv [pass] color #8: named CSS colors differ slightly from X11 names with the sam
jiniv [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jiniv only handles bitdepth layout for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
