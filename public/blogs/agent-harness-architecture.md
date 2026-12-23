---
title: "Architecture of a Multi-Tenant Agent Harness"
date: "2026-11-08"
description: "An overview of our multi-tenant agent runtime: a thin Python orchestrator owning policy, nsjail sandboxes over gRPC, filesystem-backed session state, prompt-cache layout, compaction, skills, sub-agents, and cooperative cancellation."
author: "Pranav Nedungadi"
tags: ["Agents", "Architecture", "Prompt Caching", "Sandboxing", "Python"]
---

# Architecture of a Multi-Tenant Agent Harness

Calling an LLM API is a small fraction of running long-lived agents in production. Most of the work lives in the harness around the model: assembling context, enforcing tool permissions across tenants, executing untrusted code safely, surviving worker restarts, keeping prompt caching intact, and stopping runs cleanly.

We built a multi-tenant harness to run several kinds of long-running agents on shared infrastructure. This post walks through the full architecture and links out to deeper posts on individual subsystems.

## Three layers: orchestrator, dumb sandbox, shared filesystem

The harness separates responsibilities into three layers:

1. **Orchestrator:** a thin Python service built on [Strands Agents](https://strandsagents.com). It builds context, calls the LLM gateway, enforces every permission and budget rule, manages sessions and sub-agents, and records traces.
2. **Sandbox pods:** stateless gRPC workers that execute shell commands or Python code inside [nsjail](https://github.com/google/nsjail) with network access disabled. They contain no product or policy logic.
3. **Shared network filesystem:** mounted by both the orchestrator and the sandboxes, partitioned by tenant root and per-session workspace directories.

Keeping all policy checks inside the orchestrator and keeping the sandbox strictly an executor gives us one place to audit and fix access controls before any command ever reaches a sandbox pod.

```mermaid
flowchart TD
    IN[Humans, webhooks, schedules] --> Q[Session event inbox]
    Q --> H[Harness turn loop]
    C[Session controls snapshot] --> H
    H --> M[Model gateway]
    M --> H
    H --> FT[File tools]
    H --> CT[Code tools over gRPC]
    H --> MCP[MCP integration servers]
    CT --> S[nsjail sandbox pod]
    FT --> W[Shared session workspace]
    S --> W
    H --> TR[Transcript and tool traces]
    TR --> W
```

Tool execution follows the same split. File reads, writes, and edits run directly in the orchestrator against its own mount of the workspace (after path validation), while shell and Python execution always go over gRPC to a sandbox pod. External product integrations are exposed as [MCP](https://modelcontextprotocol.io) servers so the agent interacts with a uniform tool interface.

When an MCP server needs tenant or record context that the model should not supply itself (such as the record ID a session is attached to), the harness binds it when instantiating the server. That keeps tool arguments small and prevents the model from passing another record's ID.

## Persisting session state on the filesystem

PostgreSQL stores the lightweight session metadata (status, controls snapshot, pointers), while the session workspace directory holds all conversation and execution state:

```text
session/
├── events/       pending and processed inbox entries, budget ledger
├── trace/        transcript.jsonl, per-tool-call JSON records, sub-agent traces
├── skills/       pinned skill versions copied at session start
└── ...           working files written by the agent
```

Because nothing critical lives only in worker memory, any worker can resume any session from its DB row plus its workspace directory. Debugging a bad run means inspecting files in a folder, and every tool call's raw inputs and outputs remain recorded in `trace/` regardless of later compaction. I covered worker crash recovery and sandbox pinning in more detail in [Designing Durable Sessions and Pinned Sandboxes for an Agent Runtime](/blogs/sandbox-architecture).

## Event inbox and turn lifecycle

Every input to a session (human chat message, webhook payload, system notice, or inter-session message) appends a JSON line to an append-only inbox file.

```mermaid
sequenceDiagram
    participant P as Producer
    participant I as Event inbox
    participant H as Harness
    participant M as Model
    P->>I: Append event (HTTP 202)
    H->>I: Archive and drain pending events
    H->>M: Context + tagged events
    M-->>H: Tool calls
    H->>H: Check policy and run tools
    P->>I: Mid-turn event arrives
    H->>I: Drain again before next call
    H->>M: Context + new event
    M-->>H: Final response
```

A hook drains the inbox before **every** model call (not only at turn start), archiving read entries before injecting them as tagged messages (`<human>`, `<webhook>`, `<system>`). Archiving before injection prevents a crash from re-delivering the same event twice, and draining before every model call lets a user or webhook steer an agent mid-turn without waiting for a long tool chain to finish.

HTTP endpoints return `202 Accepted` immediately after appending the event and queuing background work, so turns are bounded by session duration budgets rather than HTTP timeouts. The UI polls history with a cursor to fetch incremental updates.

Behind the API, the lifecycle uses three objects: reusable **job templates**, persistent **sessions** (tracking terminal status separately from `processing`/`idle` live state), and transient **tasks** held by the scheduler while a session is active and deleted in the same transaction that ends the session. On worker restarts, orphaned task claims are released and another worker resumes from disk.

## Controls snapshot and budgets

At session creation, the harness snapshots a **controls** envelope containing:

- tool allow/deny lists with path, URL, and glob constraints
- budgets for tool calls, model spend, iterations, and wall-clock duration
- nsjail CPU, memory, timeout, and network limits

Running sessions read only their snapshot so template edits affect future runs only, and agents cannot request wider permissions at runtime. Repeated tool denials are returned to the model so it stops retrying disallowed calls. Background and scheduled runs carry the initiating user's identity so delegated runs cannot exceed that user's access. The relational storage migration behind these permissions is covered in [Migrating Agent Permissions From JSON Blobs to Relational Rows](/blogs/permissions-json-to-relational-rows).

Budgets have both hard caps (which halt execution) and soft warnings (which nudge the agent to wrap up). Soft warnings are injected carefully so they do not invalidate the prompt cache.

## Structuring prompts for prefix caching

Long sessions re-send the full conversation on every model call. Keeping the prompt prefix byte-identical across turns is what makes multi-hundred-call runs affordable:

```text
[ static system prompt ][ declared tools ] | boundary | [ workspace notes, memory, deferred tool names ]
[ append-only conversation history ........................................... ][ request-local tail ]
```

A few rules keep that prefix stable:

- Static system instructions sit above a boundary marker; dynamic workspace notes, memory pointers, and deferred tool lists sit below it.
- Integration tools are deferred: the model sees only tool names up front and fetches schemas via a search tool on demand. Where providers support it, loaded schemas attach alongside the request instead of reordering the root tool list, and context pruning keeps schema search results longer than regular tool outputs.
- Conversation history is strictly append-only.
- Transient nudges like soft budget warnings are appended only to the outbound request tail, never persisted into stored history or the system prompt.
- Forked sub-agents inherit the parent's exact system prompt, tool order, and history so their first call hits the parent's warm cache (overriding a fork's model breaks cache sharing and logs a warning).
- Every call carries a consistent session routing key to the model gateway, a bug I traced in [Tracing a Dropped Session ID That Broke Prompt Caching](/blogs/llm-gateway-cache-and-cost).

Only full compaction deliberately resets the prefix, which is worthwhile as long as it happens occasionally rather than on every turn.

## Context pipeline, skills, and sub-agents

**Context management** runs cheap steps before calling a summarizer model: large tool outputs are truncated on write with a pointer to the full JSON record in `trace/`; older tool results are swapped for short file stubs before model calls; a token estimator watches context pressure; past the threshold, a cheaper model summarizes older turns while retaining a tool-call log and recent turns intact; and truncated model outputs get bounded continuation prompts. Summaries are persisted with a transcript boundary so restarts do not re-compact the same history, covered in [Making Agent Context Compaction Survive Restarts](/blogs/agent-context-management).

**Skills** follow the `SKILL.md` folder convention (instructions plus optional scripts and reference files). At session start, the latest stable version of each skill is copied into the session's workspace so publishing updates cannot affect running sessions. Prompts include only skill names and one-line descriptions; invoking the skill tool loads full instructions and bundled file paths on demand. Active skill instructions are exempt from compaction so the agent does not lose the plan it is following.

**Sub-agents** are exposed as async tools so multiple children can run in parallel from one model turn:

- Fresh workers (`explore`, `plan`, `analyze`, etc.) start with empty history, a restricted tool set, and a configured model tier.
- Forks copy the parent's full prompt and conversation to reuse its cached prefix.

Only the main agent and general-purpose workers can spawn further children to cap recursion. Sub-agents inherit the parent's permission ceiling, write to their own trace subdirectories, emit lifecycle events plus 30-second heartbeats back to the parent session, and attribute token spend per agent.

## Cooperative cancellation

Stopping a run writes a cancel marker with a reason into the session's inbox. The running loop checks for that marker only at safe boundaries: after a tool result has been written and before starting the next model call.

Hard-killing the worker mid-call risks leaving an unpaired tool call in the transcript (which providers reject on resume) or a half-written file in the workspace. Waiting for a safe boundary trades a few seconds of stop latency for transcripts that always remain resumable. The marker reason sets the final state (`cancelled` for user stop, `completed` when marked done, `paused` on duration budget, with paused time excluded from the budget). Sub-agents share the workspace and pick up the same cancel marker at their next boundary.

## Known limitations

Three areas we still want to improve:

- **Cursor polling instead of streaming:** cursor polling works cleanly across stateless workers, though streaming turn events would cut request overhead and UI latency once event shapes stabilize.
- **In-process inter-session signalling:** sessions waiting on another session currently wake through an in-process signal, requiring both sessions on the same worker until moved to a real pub/sub channel.
- **Provider-specific compaction tuning:** the compaction pipeline itself is provider-agnostic, while its thresholds and summarizer parameters were calibrated on one model family.

Across the whole system, the three early decisions (policy only in the orchestrator, stateless execution in nsjail sandboxes, and file-backed session state) made later additions like mid-turn steering, cache-sharing forks, persistent compaction, and clean cancellation fit naturally instead of fighting the runtime. For shared long-term knowledge across independent sessions, see [Building a Shared Memory Store for Independent Agents in PostgreSQL](/blogs/agent-context-memory).
