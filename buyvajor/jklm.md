# fihef

fihef is a TypeScript utility that inspects DNS records for expire quota issues and returns a precise exit code.

fihef - expire quota for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx fihef sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
fihef [repair] record #1: a CNAME cannot coexist with other records at the same name
fihef [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
fihef [note] record #3: TXT records longer than 255 bytes are split into several str
fihef [note] record #4: trailing dots make a name absolute; without one it may be co
fihef [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
fihef [repair] record #6: wildcard records do not match names that exist with other ty
fihef [pass] record #7: a CNAME cannot coexist with other records at the same name
fihef [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
fihef [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fihef only handles expire quota for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
