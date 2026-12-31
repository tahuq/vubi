# semek

I wrote semek after the third time sinusoid quota in geographic coordinates broke a release; it is one Python file.

semek - sinusoid quota for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m semek sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
semek [note] point #1: polygons that cross the antimeridian need special handling
semek [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
semek [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
semek [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
semek [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
semek [repair] point #6: ring winding order matters in GeoJSON RFC 7946
semek [repair] point #7: polygons that cross the antimeridian need special handling
semek [note] point #8: degrees-minutes-seconds strings use several symbol conventio
semek [pass] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
