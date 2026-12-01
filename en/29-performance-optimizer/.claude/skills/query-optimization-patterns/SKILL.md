---
name: query-optimization-patterns
description: "Database performance optimization guide covering SQL/NoSQL query optimization patterns, execution plan analysis, indexing strategy, and N+1 problem resolution. Use this skill to improve database query performance, such as 'query optimization', 'execution plan', 'EXPLAIN', 'index design', 'N+1 problem', 'slow query', or 'DB performance'. Strengthens the DB performance analysis capabilities of bottleneck-analyst and optimization-engineer. Note: whole-system profiling and running benchmarks are outside this skill's scope."
---

# Query Optimization Patterns — Query Optimization Pattern Guide

A methodology for systematically analyzing and optimizing database query performance.

## Execution Plan Analysis

### Reading PostgreSQL EXPLAIN

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT o.*, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE o.created_at > '2024-01-01'
ORDER BY o.total_amount DESC
LIMIT 10;
```

### Interpreting Key Indicators

| Indicator | Meaning | Warning Sign |
|-----------|---------|--------------|
| **Seq Scan** | Full table scan | When it occurs on large tables |
| **Nested Loop** | Row-by-row join | When the outer table is large |
| **Hash Join** | Hash-based join | Spills to disk when exceeding work_mem |
| **Sort** | Sorting | External sort when memory is exceeded |
| **Bitmap Heap Scan** | Index → table access | Degrades with lossy bitmaps |
| **actual time** | Actual elapsed time | First row vs. all rows difference |
| **rows** | Estimated vs. actual difference | ≥10× difference → refresh statistics |

### Detecting Risky Patterns

```
❌ Seq Scan on large_table (rows=10000000)
   → Add an index

❌ Sort Method: external merge (Disk: 256MB)
   → Increase work_mem or sort via an index

❌ Nested Loop (actual rows=1000000)
   → Switch to Hash Join or Merge Join

❌ estimated=100 actual=100000
   → Run ANALYZE to refresh statistics
```

## Indexing Strategy

### When to Use Each Index Type

| Index Type | Good For | Not Good For |
|-----------|---------|--------------|
| B-Tree (default) | Equality, ranges, sorting | Arrays, JSON, full-text search |
| Hash | Equality comparisons only | Range queries |
| GIN | Arrays, JSONB, full-text search | Simple equality/range |
| GiST | Geospatial, range types | Simple scalars |
| BRIN | Physically ordered data | Random distributions |

### Composite Index Design Principles

```sql
-- Leftmost prefix rule
CREATE INDEX idx_orders ON orders(status, created_at, customer_id);

-- Queries this index covers:
✅ WHERE status = 'PAID'
✅ WHERE status = 'PAID' AND created_at > '2024-01-01'
✅ WHERE status = 'PAID' AND created_at > '2024-01-01' AND customer_id = 123
❌ WHERE created_at > '2024-01-01'  (status missing)
❌ WHERE customer_id = 123          (status, created_at missing)

-- Column order criteria:
-- 1. Equality-condition columns first (most selective)
-- 2. Range-condition columns next
-- 3. ORDER BY columns last
```

### Covering Indexes

```sql
-- Complete the query from the index alone, without table access
CREATE INDEX idx_covering ON orders(status, created_at) INCLUDE (total_amount);

SELECT total_amount FROM orders
WHERE status = 'PAID' AND created_at > '2024-01-01';
-- Index Only Scan → no heap access needed
```

## Solving the N+1 Problem

### Diagnosis

```python
# N+1 pattern (slow!)
orders = Order.objects.filter(status="PAID")  # query 1
for order in orders:
    print(order.customer.name)  # query N (one per order)
# Total queries: 1 + N

# Fix with eager loading
orders = Order.objects.filter(status="PAID").select_related("customer")  # 1 query (JOIN)
# or
orders = Order.objects.filter(status="PAID").prefetch_related("items")  # 2 queries (IN)
```

### Fixes by ORM

| ORM | N+1 Fix | Method |
|-----|---------|--------|
| Django | `select_related` / `prefetch_related` | FK JOIN / Reverse IN |
| SQLAlchemy | `joinedload` / `subqueryload` | JOIN / subquery |
| TypeORM | `relations` / `@JoinColumn` | eager/lazy settings |
| Prisma | `include` | Automatic batching |
| JPA | `@EntityGraph` / `JOIN FETCH` | JPQL/Criteria |

## Pagination Optimization

| Approach | SQL | Performance | Best For |
|----------|-----|-------------|----------|
| OFFSET | `LIMIT 20 OFFSET 10000` | O(N) — slow | Small datasets, early pages |
| Keyset | `WHERE id > 1000 LIMIT 20` | O(1) — fast | Large datasets, infinite scroll |
| Cursor | Encoded keyset | O(1) | APIs, client-facing |

```sql
-- OFFSET (from row 10000 → scans 10000 rows then discards them)
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 10000;

-- Keyset (jumps straight to the position)
SELECT * FROM orders WHERE id > 10000 ORDER BY id LIMIT 20;
```

## Query Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| `SELECT *` | Transfers unnecessary columns | List only needed columns |
| `WHERE func(column)` | Index cannot be used | Move the transformation to the constant side |
| `LIKE '%keyword%'` | Full scan | Full-text search index (GIN) |
| Subquery IN (large) | Slow execution | Rewrite as a JOIN |
| Implicit type conversion | Invalidates indexes | Match types |

## Query Optimization Checklist

- [ ] Run EXPLAIN ANALYZE to check the execution plan
- [ ] Confirm any Seq Scan is intentional (fine for small data)
- [ ] Check estimated vs. actual rows difference
- [ ] Confirm required indexes exist
- [ ] Confirm there are no N+1 query patterns
- [ ] Confirm pagination is keyset-based
- [ ] Remove unnecessary ORDER BY / DISTINCT
- [ ] Confirm transaction scope is minimal
