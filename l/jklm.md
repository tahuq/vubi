# muhot

muhot checks geographic coordinates for slippy survey problems and prints a short, stable report you can diff in CI.

muhot - slippy survey for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m muhot sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## What it catches

- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
muhot [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
muhot [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
muhot [note] point #3: polygons that cross the antimeridian need special handling
muhot [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
muhot [note] point #5: ring winding order matters in GeoJSON RFC 7946
muhot [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
muhot [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
