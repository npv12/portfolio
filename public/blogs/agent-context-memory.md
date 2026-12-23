---
title: "Building a Shared Memory Store for Independent Agents in PostgreSQL"
date: "2026-07-27"
description: "Designing shared agent memory on PostgreSQL and pgvector: separating context and entity nodes, saving raw inputs before extraction, merging duplicate entities, and tracking usage without slowing down reads."
author: "Pranav Nedungadi"
tags: ["PostgreSQL", "pgvector", "Agents", "Data Modeling", "Architecture"]
---

# Building a Shared Memory Store for Independent Agents in PostgreSQL

Independent agent runs have no built-in way to share what they learn. If one agent investigates an incident on Monday and learns that an IP address belongs to a partner's VPN gateway, a different agent encountering the same IP on Thursday starts from scratch unless that fact was persisted somewhere both can query.

We built a shared context memory store that both humans and agents can read from and write to. People upload runbooks, rules, and environment notes; agents write back facts they discover during runs. This post covers the data model, the write and merge pipeline, how queries correlate knowledge across runs, and how we tracked which memories each run actually used.

## Splitting knowledge into context nodes and entity nodes

Everything in memory is stored as one of two node types:

- **Context nodes** hold a piece of knowledge: a fact, a rule, or a guide. Each carries its text, categories (including whether it is an instruction), a context timestamp (when the fact applied), creation time, creator (human or agent), source reference (run or uploaded file), scope (global or tenant), active/inactive state, and a list of linked entity IDs.
- **Entity nodes** represent concrete things like a user, host, domain, or IP address. Each has a type, typed attributes, a plain-text description, a risk level, and tags that can evolve over time.

Linking context nodes to entity IDs is what allows cross-run lookup. When Thursday's agent encounters an IP address, it resolves the entity first and pulls every context node pointing at that entity ID.

## Storing vectors and metadata together in PostgreSQL

Both node types live in PostgreSQL using [pgvector](https://github.com/pgvector/pgvector) through [LangChain](https://www.langchain.com)'s Postgres vector store. Each tenant gets two collections (one for contexts, one for entities), and shared baseline knowledge sits in a global collection. All collections share one embedding table where each row holds the text, vector embedding, and full node payload in JSONB metadata.

```mermaid
flowchart TD
    A[Agents and humans] --> M[Context memory service]
    M --> C[Tenant context collection]
    M --> E[Tenant entity collection]
    M --> G[Global context collection]
    C --> T[Shared pgvector table + JSONB metadata]
    E --> T
    G --> T
    M --> U[Per-tenant usage table]
```

We avoided running a standalone vector database alongside Postgres because very few of our queries are purely semantic. Most lookups filter on entity IDs, categories, active state, and time windows, with similarity search applied on top when a query string is present. Keeping vectors and metadata in the same row lets one Postgres query handle both.

That gave us three distinct query paths:

1. Similarity search plus JSONB metadata filter when a caller supplies a search string.
2. Metadata-only queries ordered by creation time when there is no search string, skipping both the embedding call and the vector scan.
3. Cursor-paginated ID scans (returning IDs strictly greater than the last seen ID) for background maintenance jobs, keeping page cost flat without `OFFSET`.

State, risk, and tag updates merge into the JSONB column in place. We only re-embed a row if its text actually changes.

## Write path: save the original text first

Ingesting a document takes several LLM calls (categorization, entity extraction, merging, and splitting), so any step in the pipeline can fail or time out. We ordered the write path so a failure partway through still leaves usable data behind.

```mermaid
flowchart TD
    R[Raw text] --> K[Infer missing categories]
    K --> P[Insert parent context row]
    P --> X[Extract entities]
    X --> D[Match and merge entities]
    D --> L[Attach entity IDs to parent]
    L --> S[Split into focused sub-contexts]
    S --> W[Insert sub-contexts]
```

After filling in any missing categories, we immediately persist the raw text as a parent context node. Callers like file uploads can return right away while entity extraction and splitting finish in the background. If extraction fails later, the original content is still saved and searchable.

After entities are extracted and linked onto the parent, long documents are split into smaller sub-contexts linked back to both the parent and the entities they mention. Procedural instructions (rules and guides) are split separately from factual notes because agents consume them differently.

Context IDs are hashed from the tenant plus content. Re-ingesting identical text during a retry or across two agents produces the same ID and turns into a no-op instead of creating duplicates.

## Deduplicating and merging entities

Without merging, every agent mentioning the same host or IP would create a new entity node and break cross-run correlation. Each extracted entity goes through a three-step merge:

1. If the entity type has exact identifying attributes (like an IP address or domain name), look up an existing node with matching attribute values.
2. If there is no exact match, run a vector similarity search restricted to the same entity type and ask a model whether any candidate refers to the same entity.
3. On a match, merge descriptions, risk, and tags, union list attributes, and update the existing node in place while keeping its original ID and creation timestamp. Otherwise insert a new entity.

Running merges blindly in parallel causes a race: two concurrent extractions of the same entity type can both see "no match" and insert duplicates. We grouped extracted entities by type so different types merge concurrently while entities of the same type serialize, with a global semaphore bounding total concurrent LLM merges.

## Query rules and cross-run correlation

Reads accept filters for source runs (include/exclude), categories, entity IDs, time bounds on context timestamps, active state, and origin (human-only vs human-plus-agent). Treating missing `state` fields as active let us introduce soft deactivation without backfilling older rows.

Two filtering rules mattered most in practice:

- By default, raw parent documents are suppressed when their derived sub-contexts exist, so agents receive targeted paragraphs instead of whole uploaded files.
- Time windows apply to agent-learned facts, not human-written rules. A runbook uploaded a year ago is still valid; an observation an agent inferred a year ago may be stale. Reads run two queries (unbounded human entries and time-bounded agent entries) and merge the results.

To answer "what do we know about these indicators?", correlation works entity-first: resolve matching entities (exact or permissive), fetch all context nodes whose entity list overlaps those IDs under the human/agent time rules, keep only entities referenced by the returned contexts, and deduplicate by ID. Because every context records its source run, a caller can exclude its own run or restrict results to human input.

## Tracking memory usage on the hot read path

We also wanted reverse visibility: which runs relied on which memories, and which stored memories were actually getting used. We added a per-tenant usage table:

```text
node_id | node_type (context|entity) | kind (usage|access)
        | subject_type | subject_id | extra_context (jsonb)
        | created_at | updated_at
```

Every memory read writes rows here, making it the highest-write table in the subsystem. A few design choices kept it out of the way of agents:

- A unique constraint over `(node_id, node_type, kind, subject_type, subject_id)` (treating null subjects as equal) keeps one row per relationship. Reading the same memory ten times in one run updates `updated_at` in place instead of appending ten rows.
- Each read issues a single batch `INSERT ... ON CONFLICT DO UPDATE`. Before building the batch, we trim and normalize IDs and deduplicate in memory; otherwise `" abc "` and `"abc"` look distinct to Python and collide inside the same Postgres `ON CONFLICT` statement, which fails the query.
- Composite indexes lead with `(subject_type, subject_id, created_at)` and `(subject_type, subject_id, updated_at)` so listing all memories used by a run is a single range scan, with a separate index on `node_id` for reverse lookups.
- Usage logging runs after query results are assembled and catches its own exceptions. Missing an analytics row is fine; failing a memory read stalls the agent.
- Entity IDs are verified against existing nodes before recording usage so the table stays clean of dangling references.

## Decaying stale agent knowledge

Unbounded agent-learned memory degrades over time as outdated conclusions crowd out current ones. A per-tenant scheduled retention job walks active, agent-created context nodes older than a configured cutoff using the ID cursor scan and marks them inactive via a JSONB metadata merge.

Deactivating instead of deleting keeps historical nodes available for audit and lets humans re-enable them. Human-created entries are excluded from the query, a lock prevents overlapping workers from running retention simultaneously, and metadata-only updates avoid re-embedding costs.

## Cross-tenant scope and open trade-offs

General knowledge lives in the global collection and can be merged into tenant reads. Parent organizations managing child tenants can also copy context nodes into child tenants. Because these are copies rather than shared pointers, each child can edit or deactivate its own entries independently.

A few trade-offs remain:

- **JSONB filters vs real columns:** keeping node fields in JSONB made early schema changes painless, though heavily filtered keys eventually need dedicated columns and indexes.
- **LLM-assisted entity merges:** fuzzy matching catches variations exact keys miss, at the cost of extra model calls and occasional bad merges. Checking exact attributes first keeps fuzzy merges rare.
- **Async post-processing:** returning immediately after saving the raw parent keeps uploads fast, with a brief window before entities and sub-contexts appear.
- **Single shared embedding table:** operating one table is simple, though every tenant's rows share the same table and vector index.

This store is one of the backing services agents access through the [agent harness](/blogs/agent-harness-architecture).
