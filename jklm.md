# wupoh

wupoh checks YAML documents for anchors grade problems and prints a short, stable report you can diff in CI.

wupoh - anchors grade for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, a document can hold several streams separated by ---.

## Running it

```sh
npx wupoh sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
wupoh [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wupoh [pass] document #2: a document can hold several streams separated by ---
wupoh [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
wupoh [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wupoh [repair] document #5: tabs are not allowed for indentation, only spaces
wupoh [pass] document #6: anchors and aliases can expand exponentially (the billion la
wupoh [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wupoh [repair] document #8: a document can hold several streams separated by ---
wupoh [note] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wupoh only handles anchors grade for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
