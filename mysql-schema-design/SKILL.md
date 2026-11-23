---
name: mysql-schema-design
description: MySQL table/schema design philosophy and review. Make sure to use this skill whenever the user designs, creates, reviews, or alters MySQL tables — CREATE TABLE / ALTER TABLE DDL, field or index design, 建表、表结构、字段设计、索引设计、DDL 评审、加字段/改表/分表, optimistic locking (version/revision) — even if they don't explicitly ask for "best practices" or "philosophy". Produces DDL plus index rationale, or a severity-ordered review; not for query tuning alone, other databases, or ORM-only changes.
---

# MySQL Schema Design

Core stance: **design around access patterns, write cost, and data lifecycle — the ER diagram is the starting point, not the finish.** A field, index, or split is only justified by a query it serves, a constraint it enforces, or a lifecycle it matches. Everything else is future storage, write amplification, and migration cost.

Follow the project's existing naming/type conventions when they exist. The defaults below apply when there is no house style.

## Workflow

### Designing a new table

1. Pin down before any DDL: the entity and its lifecycle (how long rows live, how they die — delete/archive/never), expected row count in 1–3 years, the top read queries (filters, joins, sorts), and the write pattern (insert-only, read-modify-write, hotspot counter).
   - Missing volume or query info: state an explicit assumption and proceed. Do not stall for perfect requirements, but never design indexes without at least assumed queries.
2. Apply the principles below to decide: one table vs split, fields/types, PK, constraints, indexes, optimistic lock.
3. Emit the output format for design (below). Run the pre-delivery self-check in `references/checklist.md`.

### Reviewing existing DDL / a schema change

1. Read the DDL plus any queries, entity code, or migration context provided. Ask for the queries only if index judgment is impossible without them; otherwise flag index findings as provisional.
2. Check against the same principles, ordered by severity: correctness/integrity first (constraints, types, PK), then write/read performance (hot row, indexes), then maintainability (junk fields, naming).
3. Emit the output format for review (below). Every finding names the principle, the concrete cost, and the fix. Give revised DDL for anything you ask to change.

### Altering a live table

All review rules, plus: estimate row count before proposing `ALTER`; prefer online-DDL-friendly changes (`ALGORITHM=INPLACE` where possible, add-nullable-then-backfill-then-constrain for new `NOT NULL` columns); never propose a change that rewrites a large table without saying so and offering the gh-ost/pt-osc alternative.

## Principles

### 1. Split by heat, not just by size

Vertical split axis: **access frequency × update frequency × width**.

- Large, rarely-read, rarely-updated payloads go to a side table sharing the PK: article body, product detail, `TEXT/BLOB`, large JSON, raw request/response. Why: InnoDB pages are 16KB; wide rows cut rows-per-page, pollute the Buffer Pool, and every update drags the payload through undo/binlog.
- Counterexample: a large field read on *every* query with the row stays inline — splitting it just buys a JOIN. Split only when heat or lifecycle actually differs.
- Hot tables keep rows narrow and small-field-only. Narrow row → more rows per page → higher cache hit rate.

### 2. Same-heat fields together; hotspot fields apart

"Small fields together" means *same access/update pattern* together, not all small fields in one table.

- A tiny but furiously updated field (`view_count`, `stock`, `balance`) does not belong in the main row even though it's small: it creates row-lock contention and forces whole-row updates. Isolate it, or better, update it atomically (`SET stock = stock - 1 WHERE stock >= 1`) instead of read-modify-write.
- Fields owned by different roles/services with different update cadences are split candidates even at equal size.

### 3. Indexes serve queries — and integrity

Design indexes backward from real SQL, not forward from fields:

- Derive from `WHERE / JOIN / ORDER BY / GROUP BY`; respect leftmost prefix; order composite columns equality → range → sort; prefer covering indexes for hot queries; high selectivity first.
- Every index is paid for on each write (maintenance + storage + Buffer Pool). No query, no index. Delete redundant indexes (an index whose columns are a prefix of another).
- Low-cardinality columns (`status`, boolean) alone are almost never worth an index; they earn their place as a composite member.
- Exception to "queries only": **unique indexes serve integrity.** Business uniqueness (order no, phone) must be a `UNIQUE` index in the DB, not an application check-then-insert, which races under concurrency.

### 4. No junk-drawer fields

Every field must have a clear meaning, an owner, and a lifecycle. Reject:

- `ext1/ext2`, spare `varchar` columns "just in case", one JSON column as a universal dump, comma-joined multi-values (unindexable, violates 1NF).
- Fields unrelated to this entity "because we might need them" — future fields are one `ALTER` away; speculative fields are paid for forever.
- Derivable values by default (compute them); store only with a stated consistency/invalidation plan, or when they are *snapshots* (order stores product name/price at purchase time — that redundancy is semantics, not junk).
- Files never go in the DB; store the object-storage reference.

Genuine extensibility: a governed JSON column with virtual-column indexes on the keys actually queried, or a proper extension table — not spare columns.

### 5. Primary key: monotonic, meaningless, immutable

InnoDB tables are clustered by PK, so PK shape is physical layout:

- Single instance: `BIGINT UNSIGNED AUTO_INCREMENT`. Distributed: trend-increasing IDs (Snowflake, UUIDv7). Never random UUIDv4 or a business identifier as PK — page splits, fragmentation, and every secondary index carries the fat PK.
- Business identifiers (order no, phone, ID card) get a `UNIQUE` index, never the PK: they change, leak volume when exposed, and collide on merges.
- PK is never updated and never reused. If an ID is exposed externally and enumeration is a concern, add a separate public ID column instead of uglifying the PK.

### 6. Optimistic lock (`version` / `revision`) on read-modify-write tables

For mutable aggregate tables edited through "read → think outside transaction → write back" flows (forms, admin consoles, multi-editor), add a version column and CAS every update:

```sql
version INT UNSIGNED NOT NULL DEFAULT 0  -- name it `revision` if the project already standardised on that; never both

UPDATE orders SET status = ?, version = version + 1
WHERE id = ? AND version = ?;  -- ? = version seen at read time
```

- **Check affected rows.** 0 rows = someone else wrote first → surface a conflict (HTTP 409 / refresh-and-merge prompt). A version column nobody checks in `WHERE` is decoration.
- Enforce on *all* write paths — ORM `@Version`/interceptor is the reliable way; one raw `UPDATE` bypassing the check voids the mechanism.
- When not to use it: append-only流水/log tables (never updated — dead field); hotspot rows like counters/inventory (conflicts would be constant — use atomic updates or pessimistic locking); single-writer tables (no concurrent editors, no benefit).
- Never substitute `updated_at` as the version: timestamp precision and clock skew make the CAS unreliable.
- One version guards the whole row. If different field groups are edited concurrently by different actors, that's a table-split signal (principle 2), not a second version column.
- Conflict policy: human editing → no silent retry, report the conflict; system jobs → re-read, merge, retry with a cap.

### 7. Type is constraint; pick the smallest that fits

- Money: `DECIMAL`, never `FLOAT/DOUBLE`. Status codes: `TINYINT` (+ app/DB enum mapping), not strings.
- `DATETIME` with a stated timezone convention (store UTC unless house rule says otherwise); charset `utf8mb4` everywhere.
- `NOT NULL` + sensible `DEFAULT` unless NULL carries real meaning — NULL complicates indexing and every comparison.
- A wrong type is harder to change than a missing index; decide ranges deliberately (`INT` vs `BIGINT`, `VARCHAR` length).

### 8. Push constraints down to the DB

`UNIQUE / NOT NULL / CHECK` (MySQL 8.0.16+) / defaults are the last line of defense under concurrency. Application validation is UX; DB constraints are correctness. Anything the app "guarantees" but the DB doesn't will eventually be violated.

### 9. Normalise first, denormalise with evidence

Default to 3NF to kill update anomalies. Denormalise only with measured read pain, and then record who keeps the copies consistent and how. Exception: historical snapshots (principle 4) are correct by semantics, not denormalisation debt.

### 10. Design for the lifecycle, not just launch day

Answer at creation time: row count in 3 years, how cold data is archived, how a column gets added to the by-then-large table. Avoid soft-delete unless audit truly requires it — it pollutes every unique index (`WHERE deleted_at IS NULL`) and every query; prefer hard delete + separate history table. Do not pre-shard or pre-partition without volume evidence; but choose the PK generation strategy (principle 5) as if you will shard, because that one is painful to retrofit.

### 11. State vs ledger

Current-state tables (`balance`, `status`) and append-only ledgers (balance changes, status transitions, payment流水) are different tables. The ledger is never updated, only inserted — which is also why it gets no `version` column. Mixing them makes reconciliation and audit miserable.

### 12. Baseline columns

Unless the project dictates otherwise, mutable business tables carry:

```sql
id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
-- business fields...
version    INT UNSIGNED NOT NULL DEFAULT 0,          -- only per principle 6
created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
PRIMARY KEY (id)
-- ENGINE=InnoDB DEFAULT CHARSET=utf8mb4, snake_case names, a COMMENT on table and non-obvious columns
```

Append-only tables drop `version` (and usually `updated_at`). Physical `FOREIGN KEY`s: follow house style — many high-scale shops enforce relations in the app to keep sharding/online-DDL options open; if used, index the referencing column.

## Output formats

### Design

1. **Assumptions** — entity, volume, lifecycle, top queries (only what's missing-and-assumed; skip if all given).
2. **DDL** — complete, runnable `CREATE TABLE`(s), including split tables when principle 1/2 applies.
3. **Index rationale** — table: index → query/constraint it serves. An index without a named query or constraint does not ship.
4. **Trade-offs** — splits made or refused, denormalisation, optimistic-lock applicability; name the cost accepted.

### Review

Findings table, severity-ordered (🔴 integrity/correctness, 🟡 performance, ⚪ maintainability):

| # | Severity | Location | Principle | Cost | Fix |
|---|---|---|---|---|---|

Then revised DDL (full table or the exact `ALTER`s). "Looks fine" is a valid verdict — if nothing violates a principle, say so in one line instead of inventing findings.

## Hard rejections

Flag these on sight, in design or review: business-meaning or random PK; junk-drawer fields (`extN`, dump JSON, comma-lists); file/blob payloads in a hot table; uniqueness enforced only in app code; version column without affected-rows checking; `FLOAT` for money; soft-delete by default; multi-value or type+id polymorphic associations.

See `references/checklist.md` for the pre-delivery self-check and `references/examples.md` for worked examples (hot/cold split, optimistic lock).
