# Pre-delivery checklist

Run before emitting any design or revised DDL. Each item maps to a principle in SKILL.md.

## Structure

- [ ] Large payload (`TEXT/BLOB`/large JSON/body) split out — or explicitly justified inline by "read on every query" (P1)
- [ ] Hot table rows are narrow; furiously-updated fields (`*_count`, `stock`, `balance`) isolated or updated atomically, not read-modify-write (P2)
- [ ] Current-state and append-only ledger are separate tables (P11)
- [ ] No files/binary payloads stored in the DB — reference only (P4)

## Fields & types

- [ ] Every field has a meaning, owner, lifecycle; no `extN`, spare columns, dump JSON, comma-joined values, polymorphic `type+id` (P4)
- [ ] Smallest fitting types; `DECIMAL` for money; `utf8mb4`; timezone convention stated (P7)
- [ ] `NOT NULL` + default unless NULL is meaningful (P7, P8)
- [ ] Derivable values not stored, or consistency plan stated; snapshots labelled as snapshots (P4, P9)

## Keys & constraints

- [ ] PK is `BIGINT UNSIGNED AUTO_INCREMENT` or trend-increasing distributed ID; no business meaning, never updated/reused (P5)
- [ ] Every business uniqueness rule has a `UNIQUE` index in the DB (P3, P8)
- [ ] `CHECK`/defaults used where a value domain is closed (P8)

## Indexes

- [ ] Every index names the query or constraint it serves; no index without one (P3)
- [ ] No redundant/prefix-duplicated indexes; composite order is equality → range → sort; leftmost prefix respected (P3)
- [ ] No standalone low-cardinality index (P3)
- [ ] Write cost acknowledged when a table gains ≥4 secondary indexes (P3)

## Concurrency

- [ ] Read-modify-write mutable tables have `version`/`revision` + CAS update + affected-rows check on all write paths (P6)
- [ ] Append-only and hotspot tables correctly have *no* version column, with hotspot fields handled atomically instead (P6)
- [ ] `updated_at` is not being used as the optimistic-lock token (P6)

## Lifecycle

- [ ] 1–3 year row estimate stated; archive/deletion path named (P10)
- [ ] No soft-delete without an audit requirement; if present, unique indexes account for it (P10)
- [ ] Live-table changes are online-DDL-friendly or the rewrite risk is flagged (P10)
