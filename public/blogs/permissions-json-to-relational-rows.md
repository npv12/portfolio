---
title: "Migrating Agent Permissions From JSON Blobs to Relational Rows"
date: "2026-10-24"
description: "Moving agent permissions out of JSON documents into role-backed PostgreSQL tables without changing effective access across backfill, all write paths, version snapshots, and rollback."
author: "Pranav Nedungadi"
tags: ["Django", "PostgreSQL", "RBAC", "Migrations"]
---

# Migrating Agent Permissions From JSON Blobs to Relational Rows

Originally, each agent definition stored its permissions inside a JSON configuration blob. That worked while permissions were edited one definition at a time. When we moved to role-backed RBAC, definitions needed to reference a role whose relational rows represented every grant and denial.

Parsing the JSON and inserting rows was straightforward. The hard requirement was zero behavior change: after the migration, every existing agent had to have the exact same effective permissions as before. Several subtle JSON conventions could easily be flattened or lost by a naive relational schema.

## Edge cases that had to survive the schema change

Permissions covered multiple resource families: tool rules with deny patterns and limits, scoped memory and skill access, SQL table permissions grouped by database, and filesystem path grants with access levels.

Before writing migrations, I listed every semantic distinction in the JSON policy that could change effective access if collapsed:

| Distinction | Risk if flattened |
| --- | --- |
| Missing policy vs empty grants | Missing may apply defaults; empty may deny everything |
| `NULL` scope vs empty string `""` | Represented different resource selections in existing policy |
| Exact tool name vs wildcard | Wildcards authorize future tools matching the pattern |
| Allow vs explicit deny | Dropping a deny widens access |
| Stored list order vs table order | Reconstructed policy must stay deterministic across queries |

In SQL migrations it is easy to normalize `NULL` and `""` together or treat absent keys as empty lists. Here those sentinels meant different things to the policy evaluator, so the schema and converters had to preserve each one explicitly.

## Verifying the backfill with round-trip equivalence

Rather than trusting row counts, the backfill normalized each stored JSON policy, converted it to relational rows, reconstructed the policy back from those rows, and aborted if the reconstructed policy did not match the normalized original:

```mermaid
flowchart TD
    J[Stored JSON permissions] --> N[Normalize policy]
    N --> R[Build role permission rows]
    R --> B[Reconstruct policy from rows]
    N --> Q{Exact match?}
    B --> Q
    Q -->|Yes| W[Commit role link and rows]
    Q -->|No| F[Abort migration]
```

```python
policy = normalize_permissions(stored_permissions)
rows = permissions_to_rows(policy)
restored = rows_to_permissions(rows)
assert restored == policy
```

Round-trip checks catch dropped fields across every permission family at once. Because a shared bug in both converters could still pass a round-trip check, I paired it with explicit test cases covering wildcards, explicit denies, `NULL` vs `""` scopes, SQL database grouping, ordering, and duplicate entries (deciding explicitly how duplicates present in legacy JSON should map onto unique relational constraints).

## Moving the write boundary instead of patching one editor

Backfilling existing rows was only part of the migration. Definitions could be modified through multiple entry points: management HTTP APIs, agent builder tools, archive imports, parent-to-child tenant inheritance, and version restore. Other paths read the JSON directly when exporting bundles or creating session snapshots.

Updating only the primary management API would have left two drifting sources of truth. Instead, I moved the write boundary centrally: updating the role, replacing its permission rows, and saving the remaining non-permission definition fields all run inside a single transaction. All readers go through one reconstruction path that merges row-backed permissions with the rest of the definition.

Historical version snapshots needed special handling. When exporting or inspecting an older version of a definition, it must never merge in the live role's current rows; otherwise viewing last month's version silently shows today's permissions.

## Staged rollout and replayable migrations

Because database migrations run while older application pods are still serving traffic, the schema change shipped in stages: add the nullable role foreign key, backfill and switch reads/writes, and only enforce `NOT NULL` and remove the legacy JSON field once old code is gone. During that deploy window the legacy column stayed in place on a defined retirement plan rather than remaining an indefinitely dual-written copy.

Data migrations also had to stay replayable in Django. Historical migration models skip current model `save()` hooks, and importing live application validators into a migration breaks old migrations whenever validators evolve later. Keeping a frozen copy of the conversion helper inside the migration was deliberate so future refactors cannot break historical replays.

## Avoiding silent data loss on rollback

Once live traffic starts editing relational permission rows, the legacy JSON column goes stale immediately. A reverse migration that only drops the role relationship restores the old schema while silently discarding every permission edit made after rollout, which could restore an old broad grant or drop a newly added restriction.

To keep rollback safe, the reverse migration reconstructs current permissions from the relational rows back into the legacy JSON column before removing the relational link. That worked because the policy vocabulary stayed equivalent in both representations; once a relational model gains features the old JSON cannot express, rollback needs an explicit cutoff instead.

## Leaving running sessions untouched

Changing how permissions are stored did not change runtime session semantics. Active sessions keep the configuration snapshot captured when they started; newly created sessions receive the reconstructed policy in their snapshot, while running sessions continue unchanged.

The migration was complete once every definition reconstructed identical permissions, historical versions stayed frozen, and rolling back preserved post-rollout edits.
