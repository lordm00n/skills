# Worked examples

## Example 1 — Hot/cold split + optimistic lock (article system)

Requirements: articles listed by author/status constantly; body is large Markdown, read only on detail page; editors edit title/body concurrently in an admin console; view count is very hot.

Design decisions: body split by heat (P1); `view_count` isolated from the editable row (P2); editors do read-modify-write → `version` on the main table only (P6); list query drives the one composite index (P3).

```sql
CREATE TABLE articles (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  author_id  BIGINT UNSIGNED NOT NULL,
  title      VARCHAR(200) NOT NULL,
  status     TINYINT NOT NULL DEFAULT 0 COMMENT '0=draft 1=published 2=offline',
  version    INT UNSIGNED NOT NULL DEFAULT 0,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
  PRIMARY KEY (id),
  KEY idx_author_status_id (author_id, status, id)  -- serves: author's articles by status, id-ordered paging
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='文章主表(热)';

CREATE TABLE article_contents (
  article_id BIGINT UNSIGNED NOT NULL,
  body       MEDIUMTEXT NOT NULL,
  PRIMARY KEY (article_id)  -- 1:1 side table, same PK, joined only on detail reads
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='文章正文(冷,大字段)';

CREATE TABLE article_stats (
  article_id BIGINT UNSIGNED NOT NULL,
  view_count BIGINT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (article_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='文章计数(热点更新)';
-- increment atomically: UPDATE article_stats SET view_count = view_count + 1 WHERE article_id = ?
```

Edit update (conflict → 0 rows affected → return 409):

```sql
UPDATE articles SET title = ?, version = version + 1
WHERE id = ? AND version = ?;
```

## Example 2 — Review verdicts (what to flag)

Given a proposed `orders` table with: `order_no VARCHAR(32)` as PK, `items TEXT` storing comma-joined SKUs, `ext VARCHAR(500)`, `amount FLOAT`, uniqueness of `order_no` checked in app code, `deleted_at` soft-delete, no `version` though support staff edit orders in a console.

| # | Severity | Location | Principle | Cost | Fix |
|---|---|---|---|---|---|
| 1 | 🔴 | `order_no` PK + app-only uniqueness | P5, P8 | Business PK: changes/merges break every reference; app check races → duplicate orders | Add `id BIGINT UNSIGNED AUTO_INCREMENT` PK; `UNIQUE KEY uk_order_no (order_no)` |
| 2 | 🔴 | `amount FLOAT` | P7 | Binary float rounding on money | `DECIMAL(12,2)` |
| 3 | 🔴 | missing `version` | P6 | Concurrent console edits silently overwrite | Add `version INT UNSIGNED NOT NULL DEFAULT 0` + CAS updates with affected-rows check |
| 4 | 🟡 | `items` comma-list in `TEXT` | P4, P1 | Unindexable, can't join/aggregate per SKU; large field in hot table | Child table `order_items (order_id, sku, qty, price_snapshot ...)` — price/name are purchase-time snapshots |
| 5 | ⚪ | `ext VARCHAR(500)` | P4 | Junk drawer; semantics decay | Drop; add real columns (or governed JSON) when a real need lands |
| 6 | ⚪ | `deleted_at` soft-delete | P10 | Pollutes `uk_order_no` and every query | Hard delete + `order_history` ledger, unless audit requires soft-delete — then say why |

## Example 3 — When *not* to split / not to lock

- Product `detail_html` is rendered on every product-page query together with name/price, ~2KB, updated weekly → keep inline; splitting buys a JOIN on the hottest path (P1 counterexample).
- `payment_events` is insert-only流水 → no `version`, no `updated_at`; state lives in `payments`, history in the ledger (P6, P11).
- `stock`扣减 → no optimistic lock; atomic conditional update is the correctness mechanism: `UPDATE sku_stock SET stock = stock - 1 WHERE sku_id = ? AND stock >= 1`, 0 rows = sold out (P2, P6).
