# zabud

I wrote zabud after the third time policy rating in DNS records broke a release; it is one TypeScript file.

zabud - policy rating for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vubi/releases) and [wiki](https://github.com/tahuq/vubi/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx zabud sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/vubi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
zabud [pass] record #1: wildcard records do not match names that exist with other ty
zabud [repair] record #2: a CNAME cannot coexist with other records at the same name
zabud [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
zabud [pass] record #4: trailing dots make a name absolute; without one it may be co
zabud [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
zabud [note] record #6: TXT records longer than 255 bytes are split into several str
zabud [pass] record #7: wildcard records do not match names that exist with other ty
zabud [note] record #8: a CNAME cannot coexist with other records at the same name
zabud [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
