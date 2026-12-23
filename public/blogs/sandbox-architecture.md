---
title: "Designing Durable Sessions and Pinned Sandboxes for an Agent Runtime"
date: "2026-09-06"
description: "Separating definitions, sessions, tasks, and pinned sandbox assignments so worker crashes, budget pauses, and dead pods each have an explicit recovery path."
author: "Pranav Nedungadi"
tags: ["Agents", "Distributed Systems", "Kubernetes", "Architecture"]
---

# Designing Durable Sessions and Pinned Sandboxes for an Agent Runtime

When a worker pod dies halfway through an agent run, "retry" can mean three very different things: re-claiming a queued scheduling job, reloading a multi-week conversation from disk, or reconnecting to a live browser session whose process just vanished with the pod.

Early on, all three sat behind a single `running` status. Separating those lifetimes into distinct objects and states is what made recovery predictable when workers restarted or pods disappeared.

## Three durable objects: definitions, sessions, and tasks

Our runtime models execution with three persisted records:

- **Definition:** reusable specification of what may run (prompt instructions, resource references, permissions, budgets, execution mode). Edited by product owners; describes a type of work rather than a single run.
- **Session:** one persistent conversation. Owns its inputs, workspace directory, transcript, results, and configuration snapshot.
- **Task:** transient scheduling handle used to admit, claim, and dispatch work to a worker. Holds no prompt or conversation history of its own.

Early drafts also included a fourth `Run` object representing each individual invocation. We dropped it before shipping because it duplicated state that `Task` already tracks while queued and `Session` already tracks while active. Persisting two separate status columns that both claim to know whether work is running inevitably drifts out of sync.

Every trigger (manual, webhook, periodic schedule, or a human replying to a three-week-old conversation) enters the exact same path: enqueue a task against a session, admit it, and dispatch it to a worker.

```mermaid
flowchart TD
    D[Versioned definition] --> S[Persistent session]
    G[Manual, event, or periodic trigger] --> T[Dispatch task]
    T --> A[Admission + claim lock]
    A --> W[Worker turn]
    S --> W
    W --> R[Transcript + results]
    R --> S
    W --> X[Sandbox execution]
    X --> F[Session workspace]
    H[Human reply or wait timer] --> N[New dispatch task]
    N --> A
```

When a workflow pauses waiting for a human reply or a timer, no worker stays blocked holding a slot. The reply or timer simply creates a new dispatch task for the same session. Reopening a completed session also revives the existing session instead of forking a new one so the workspace and audit trace stay in one place.

## Snapshotting configuration and separating terminal states

When a session is created, it snapshots the execution configuration from its definition. Later edits to the definition apply only to new sessions, so a live run cannot change rules halfway through and old runs stay reproducible. Emergency kill switches and tenant revocations are enforced through their own explicit runtime checks rather than mutating historical snapshots.

Terminal states also distinguish operational outcomes:

- A user stopping a run marks it `cancelled`.
- Hitting a duration budget marks it `paused` (resumable), not `failed`.
- Unrecoverable execution errors mark it `failed`.

Separating `paused` from `failed` keeps alerting clean: a long agent hitting its time budget is expected behavior, while an actual crash should page someone.

## What shared storage can and cannot recover

Mounting the same network workspace on a replacement worker lets it reload transcripts and files. It does not bring back live process state:

| State | Recoverable from shared filesystem alone? |
| --- | --- |
| Saved input or output file | Yes, once durably written |
| Conversation transcript | Yes, via the session loader |
| Logged-in browser tab / DOM | No, process memory died with the pod |
| Open REPL / shell environment | No, unless checkpointed separately |

For computer-use and stateful long-running workflows, losing the pod means losing the live browser or shell process. Those sessions need to stay pinned to a specific sandbox pod rather than bouncing across a pool.

## Three-stage sandbox pinning

A stateless sticky load balancer is brittle here because the control plane and the proxy can silently disagree about which pod owns a session. We split pinning into three explicit stages:

1. **Admission before session creation.** Placement happens before inserting the session row. Admission requires a verified ready image and a ready worker pool with an observed worker identity, returning a binding of artifact, image digest, policy fingerprint, pool, and endpoint. If any requirement is missing, creation fails cleanly rather than leaving a broken session row.
2. **Durable assignment rows with leases and generations.** Each binding gets an assignment row recording the exact pod identity and endpoint, moving through `pending`, `active`, `degraded`, and `released`. Released assignments are never reused so a new session cannot inherit leftovers from an old pod. In pooled mode, the least-occupied pod with a matching egress policy is chosen; in dedicated mode, the pod must hold no other active session. Each row carries both a lease owner (who may reconcile right now) and a monotonic assignment/lease generation (which rejects delayed writes from a stalled reconciler whose lease already expired).
3. **Fail-closed routing.** Every sandbox RPC verifies that tenant, session, worker identity, and assignment generation match the active assignment. Any mismatch returns an error instead of falling back to another warm pod, which would silently execute against the wrong process or an empty workspace.

## Enforcing concurrency at the claim transaction

Checking concurrency limits in an API handler and checking them again in a worker with separate queries breaks under multiple replicas: two callers can both observe open capacity and exceed the cap.

We moved concurrency enforcement into the single claim transaction under a row lock. Periodic schedules follow the same rule. The scheduler loop keeps no in-memory "last run" timestamps; on each tick it submits enabled schedules to admission, and the database decides under a lock on the schedule row whether a run is due or conflicts with an active run. Multiple scheduler replicas can suggest the same tick and only one gets admitted. Manual test runs are excluded from the automatic cadence check so an engineer testing a workflow does not delay the next scheduled run.

Even with transactional admission, a process crash right after committing the database row and before publishing to the queue leaves an accepted task that never dispatches. Closing that gap requires an outbox or recoverable dispatch record, keeping `accepted` and `delivered` as separate tracked states.

## Explicit answers on failure

Splitting definitions, sessions, tasks, and pinned sandbox assignments means every failure mode maps to a concrete question:

- Worker died mid-turn: can the task claim be released and retried?
- Session resumed later: which transcript checkpoint and config snapshot load?
- Sandbox pod died: which live process state was lost and cannot be recovered from disk?

Instead of promising generic "resumability", the runtime makes each boundary visible so operators and callers know exactly what survived.
