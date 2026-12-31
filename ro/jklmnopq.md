# puqeb

puqeb checks YAML documents for pipe listing problems and prints a short, stable report you can diff in CI.

puqeb - pipe listing for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx puqeb sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
puqeb [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
puqeb [note] document #2: tabs are not allowed for indentation, only spaces
puqeb [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
puqeb [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
puqeb [pass] document #5: anchors and aliases can expand exponentially (the billion la
puqeb [pass] document #6: a document can hold several streams separated by ---
puqeb [repair] document #7: the Norway problem: unquoted NO, off and y become booleans u
puqeb [note] document #8: tabs are not allowed for indentation, only spaces
puqeb [repair] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

puqeb only handles pipe listing for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
