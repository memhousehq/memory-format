<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Memory Format — roadmap

The format has no goals of its own. It is planned as part of the MemHouse roadmap,
[`docs/roadmap.md`](https://github.com/memhousehq/memhouse/blob/main/docs/roadmap.md) in the
monorepo, which numbers every goal (`G01`, `G02`, …). This file lists the goals that touch the
format, and is updated when one of them lands.

The format is developed in the monorepo (`memory-format/` and `docs/memory-format.md`) and
tested there; changes land there first and are then brought here.

## Status

| Version | State | Since |
|---|---|---|
| 1 | superseded; still readable ([SPEC.md § Version 1](SPEC.md#version-1)) | — |
| 2 | **current**: records, versions, provenance, labels, scopes, links, policies and decision values; 20 conformance vectors. From schema 7 (G11): the `taxonomic` kind, and the scope as part of the content hash. From schema 9 (G36): the optional `language` field of a record. From schema 10 (G19): `stale_since` and `seen_hash` on a code reference | G04 (2 November 2026) |

## Goals that touch the format

| Goal | What it means for the format | State |
|---|---|---|
| G04 — Logical schema v2 and Memory Format v2 | Memory Format v2 and its conformance vectors | done (2 November 2026) |
| G09 — Open-source publication | this repository split out of the monorepo with its history | done (3 November 2026) |
| — | CI: manifest coverage and conformance against the reference reader (#1) | done (5 November 2026) |
| G11 — Memory types, scopes and promotion | still v2: the `taxonomic` kind and the scope in the content hash (both from schema 7); one new vector, `v2-memory-types.jsonl` | done (13 November 2026) |
| G36 — Language packs | still v2: the optional `language` field of a record (from schema 9); one new vector, `v2-language.jsonl` | done (14 November 2026) |
| — | the rule for additions within a version ([SPEC.md § Additions within a version](SPEC.md#additions-within-a-version)): a reader refuses a newer schema at the header; two new vectors, `invalid-newer-schema.jsonl` and `invalid-header-without-schema.jsonl` | done (20 November 2026) |
| G19 — Coding template v1 | still v2: `stale_since` and `seen_hash` on a code reference (from schema 10): since when the file has other content, and the hash last seen; two new vectors, `v2-staleness.jsonl` and `invalid-seen-hash-without-stale.jsonl` | done (27 November 2026) |
| G16 — Lite profile: embedded store | no change: a second store that reads and writes the format | done (21 November 2026) |
| G17 — Profile migration | migration goes through export and import; "Done when" is a round trip identical by record hashes; no change to the format | done (25 November 2026) |
| G23 — Context-provider plugin system, connectors and importers | no change: importers for Mem0, Zep and chat logs write through the memory API, not through format files | done (28 November 2026) |
| G28 — Access Policy Decision Register | export and import of access-policy decisions (v2 already carries decision values) | planned |

A goal that changes the format bumps its version in [SPEC.md](SPEC.md) or, for an addition
within a version, comes with a new schema version; it adds conformance vectors for the change and
keeps every earlier version and schema readable.
