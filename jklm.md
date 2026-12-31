# xocil

xocil is a TypeScript utility that inspects DNS records for apex quota issues and returns a precise exit code.

xocil - apex quota for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx xocil sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types.

## Sample output

```
xocil [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
xocil [repair] record #2: trailing dots make a name absolute; without one it may be co
xocil [repair] record #3: SPF allows at most 10 DNS lookups during evaluation
xocil [repair] record #4: TXT records longer than 255 bytes are split into several str
xocil [repair] record #5: a CNAME cannot coexist with other records at the same name
xocil [repair] record #6: wildcard records do not match names that exist with other ty
xocil [note] record #7: TTLs are cached by resolvers, so lowering one takes effect o
xocil [pass] record #8: trailing dots make a name absolute; without one it may be co
xocil [repair] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xocil only handles apex quota for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
