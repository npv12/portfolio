---
title: "Debugging Full-Text JSON Search Across PostgreSQL and Apache Doris"
date: "2026-10-13"
description: "Adding substring search over investigation JSON across PostgreSQL and Apache Doris: matching visible rows, fixing a correlated subquery that skipped tenant pruning, and measuring concurrent load."
author: "Pranav Nedungadi"
tags: ["SQL", "PostgreSQL", "Apache Doris", "Performance"]
---

# Debugging Full-Text JSON Search Across PostgreSQL and Apache Doris

Users wanted the investigation list search bar to match values inside the investigation JSON payload (things like an IP address or hostname), not just the title. The quick version was casting the JSON column to text and running `LOWER(...) LIKE '%needle%'`.

Once that predicate landed inside our multi-tenant list endpoint, three issues showed up: grouped rows stopped matching what users saw on screen, Apache Doris scanned across tenants even though the SQL had a tenant join predicate, and PostgreSQL collapsed under concurrent load even though single-query memory looked fine.

## Matching what the list actually shows

An investigation can have multiple execution runs over time. The list endpoint shows only the latest relevant execution, groups related items under a parent row, and loads child rows on expand.

When search ran against all execution rows instead of the represented one, an older run containing an IP address could pull an investigation into the results even though the visible execution did not mention it. Grouped rows had the same issue: if a child matched, its parent needed to stay visible, while expanding that parent still had to respect the search filter instead of returning unrelated siblings.

```mermaid
flowchart TD
    R[Execution rows] --> D[Select represented execution]
    D --> S[Apply search filter]
    S --> G[Resolve visible parents and matching children]
    G --> P[Sort and paginate]
    G --> C[Compute total count]
```

Page results, total counts, group membership, and child expansion all had to share that exact definition of a matching row. Writing the count query with a slightly looser shortcut made pagination totals disagree with the rows rendered on the page.

## Tenant isolation vs tenant pruning in Apache Doris

In our shared-table Apache Doris deployment, the search check lived inside a correlated `EXISTS` subquery:

```sql
EXISTS (
    SELECT 1
    FROM executions e
    WHERE e.tenant_id = visible.tenant_id
      AND e.id = visible.execution_id
      AND LOWER(CAST(e.analysis AS STRING)) LIKE '%needle%'
)
```

Logically, that query cannot leak data across tenants because `e.tenant_id = visible.tenant_id` binds it to the outer row. In the physical plan, however, Doris turned the correlation into a semi-join and did not push `tenant_id` down into the `executions` table scan. As a result, Doris could cast and scan JSON rows from other tenants before discarding them at the join.

Repeating the server-authorized tenant list directly inside the subquery fixed the scan plan:

```sql
AND e.tenant_id IN ('tenant_a', 'tenant_b')
```

The tenant list comes strictly from server-side authorization, never from request parameters. Checking `EXPLAIN` confirmed the `tenant_id` predicate moved into the scan predicates on `executions`. Keeping the query logically isolated across tenants is separate from ensuring the optimizer prunes other tenants before touching disk and CPU.

## Benchmarking the PostgreSQL path

PostgreSQL ran the same endpoint for tenants not on Doris, so I ran local benchmarks to see how `CAST(jsonb AS text) ILIKE` behaved on realistic payloads.

The first dataset had 50,000 rows built from real investigation document shapes: roughly 14 KB average per JSON payload, up to ~30 KB peak, about 669 MiB of serialized text total.

On a warm cache, single scans took 5.6 to 5.8 seconds for both matching and non-matching terms. Four concurrent non-matching scans took 6.0 to 6.4 seconds each. Process memory only increased by tens of MiB, so PostgreSQL was not buffering the whole serialized corpus in RAM, and it did not OOM. It was still saturating CPU and read bandwidth to serialize and scan every row.

Scaling up to a workload closer to the real list endpoint made the bottleneck obvious:

| Benchmark | Observed timing | Scope and caveats |
| --- | --- | --- |
| 50,000 rows, simple scan (warm cache) | 5.6–5.8s | Repeated document shapes, single caller |
| 50,000 rows, 4 concurrent callers | 6.0–6.4s each | Scan only, without full list query |
| 500,000 rows, list-like workload, 20 callers | ~304s median (completed subset) | Stopped early; includes dedup, sort, page + count |

The 500,000-row run was halted early: out of 1,000 planned requests, 120 finished, 20 in-flight queries were cancelled, and 860 never started. Because both row count and query shape changed (and the 120 completed requests are a biased subset), it is not a clean scaling curve. Even so, it showed that a 5.8-second single-caller test with low memory usage can still stall an endpoint under 20 concurrent users.

## Why existing indexes did not cover it

Existing GIN indexes on `jsonb` accelerate containment queries (`@>`), not arbitrary case-insensitive substring matching across serialized JSON text.

In PostgreSQL, a `pg_trgm` trigram index on a generated or expression text column can speed up `ILIKE '%term%'`, though short substrings, common tokens, and heap rechecks still degrade performance. Maintaining a separate searchable text projection avoids re-serializing JSON at read time, at the cost of write amplification and a backfill, and Apache Doris has its own indexing constraints so one database trick would not solve both backends anyway.

## Outcome

I shipped the explicit `tenant_id IN (...)` pruning fix in Doris (verified in `EXPLAIN`) and unified the search semantics across pagination, counts, and child expansion. For the broader JSON substring search feature, the benchmark numbers gave us concrete evidence not to turn unbounded text scans on in production without either narrowing the searchable fields, adding an indexed search projection, or capping the search scope.
