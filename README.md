# moris-caa-record

Small TypeScript command for caa record across DNS records, written so the output can be committed and diffed.

moris-caa-record - caa record for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about caa record
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/moris-caa-record/releases) and [wiki](https://github.com/gomyx/moris-caa-record/wiki)

## Running it

```sh
npx moris-caa-record sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: SPF allows at most 10 DNS lookups during evaluation, while wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:gomyx/moris-caa-record
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name.

## Sample output

```
moris-caa-record [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
moris-caa-record [pass] record #2: wildcard records do not match names that exist with other ty
moris-caa-record [repair] record #3: trailing dots make a name absolute; without one it may be co
moris-caa-record [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
moris-caa-record [pass] record #5: TXT records longer than 255 bytes are split into several str
moris-caa-record [repair] record #6: a CNAME cannot coexist with other records at the same name
moris-caa-record [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
moris-caa-record [note] record #8: wildcard records do not match names that exist with other ty
moris-caa-record [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
