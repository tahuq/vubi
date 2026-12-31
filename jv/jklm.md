# maziw

I wrote maziw after the third time publish grade in Dockerfiles broke a release; it is one Python file.

maziw - publish grade for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m maziw sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/vubi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
maziw [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
maziw [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
maziw [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
maziw [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
maziw [note] instruction #5: build arguments declared before FROM are only visible to FRO
maziw [repair] instruction #6: a .dockerignore file controls what reaches the build context
maziw [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
maziw [note] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

maziw only handles publish grade for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
