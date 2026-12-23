---
title: "Making Agent Context Compaction Survive Restarts"
date: "2026-09-10"
description: "Why our first context compactor summarized the same history on every turn, and how turning compaction into a persisted checkpoint with a durable transcript boundary fixed it."
author: "Pranav Nedungadi"
tags: ["Python", "Agents", "Persistence", "Architecture"]
---

# Making Agent Context Compaction Survive Restarts

Our first version of context compaction worked for exactly one turn. When a long-running session approached the model's context limit, the compactor summarized the older messages and the next model call succeeded. As soon as that turn ended and the next turn started, the transcript loader read the session back from disk, loaded the entire original history again, hit the limit again, and paid to summarize the exact same prefix a second time.

The summary prompt was fine. The bug was that compaction only mutated an in-memory message list and never recorded where the summary sat in the persisted transcript.

## Separating audit history from active context

A long-lived agent session needs two different views of its history:

- **Full trace:** an immutable record of every message, tool call, and tool output for debugging and audit.
- **Active context:** the bounded working set sent to the model on the next turn.

Deleting old entries from the transcript saves tokens at the cost of losing audit evidence. Reloading the entire transcript on every turn undoes compaction. Storing a compaction checkpoint alongside the append-only trace lets the loader reconstruct active context from the boundary forward:

```text
active context = latest checkpoint + events recorded after checkpoint boundary
```

```mermaid
flowchart TD
    T[Append-only transcript] --> L[Transcript loader]
    C[Persisted checkpoint + boundary] --> L
    L --> W[Summary + retained state + recent events]
    W --> M[Model call]
    M --> E[New events and tool outputs]
    E --> T
    W --> P{Over context threshold?}
    P -->|Yes| S[Summarize older prefix]
    S --> C
```

The missing piece in our first implementation was the edge from the persisted checkpoint back into the transcript loader. Once the loader starts from the latest boundary, restarting a worker or resuming a session hours later picks up the already-compacted state instead of replaying old history.

## Offloading large tool outputs before summarizing

Before reaching for an LLM summary, most context bloat comes from big tool outputs: SQL result sets, raw API responses, or minified single-line JSON logs that the agent inspects once and never needs inline again.

We separated what gets stored on disk from what stays inline in the prompt. Every full tool output is saved as a retrievable artifact, while the prompt keeps a bounded preview and a pointer to the artifact. Bounding previews by both byte size and line count matters because a single line of minified JSON can exceed the entire preview budget on its own.

During a turn, older tool results can be replaced with short references to their files on disk while keeping the most recent results inline. That reclaims context without spending tokens on a summarizer call. The trade-off is extra storage and an occasional follow-up read if the agent needs an old output again, which also assumes the agent still has the tool and permission to open that artifact.

## Preserving execution state alongside the prose summary

A text summary can capture what the agent was working on and still cause the next turn to fail if it drops concrete runtime state: instructions from a loaded skill, schemas fetched through tool discovery, or the exact file path the agent was editing.

Instead of hoping the summarizer remembers to mention those details, we structured the compacted working set into three explicit parts:

| Component | What it carries |
| --- | --- |
| Task summary | Goal, decisions already made, open questions |
| Operational state | Active skill instructions and loaded execution resources |
| Recent suffix | Exact recent messages and tool calls |

The recent suffix also has to cut cleanly between tool call/result pairs. Slicing right between a tool-use block and its tool-result block causes model APIs to reject the next request with a malformed conversation error.

## Publishing the summary and boundary atomically

Writing the summary and advancing the boundary as two separate file writes creates two failure windows if a worker crashes in between:

- If the summary is written first and the boundary does not update, the next load pairs the new summary with the old boundary and duplicates all the summarized events.
- If the boundary advances before the summary finishes writing, the next load silently skips history that was never summarized.

Both have to become visible together. In a relational database, that is a single transaction. On file-backed storage, writing a versioned checkpoint manifest that references the summary file and boundary index together (and publishing it atomically) ensures the loader either sees the complete new checkpoint or falls back cleanly to the previous one.

## Testing compaction across a full reload

Unit tests that only assert on the in-memory list returned by the compactor passed on our broken first version. The test that actually catches persistence bugs runs through a restart:

1. Seed a transcript long enough to trigger compaction.
2. Run compaction and persist the checkpoint and boundary.
3. Discard all in-memory state.
4. Reload the session through the production transcript loader.
5. Verify the compacted prefix is absent and the recent suffix appears once with valid tool call/result pairs.
6. Append a new event, reload again, and confirm the same prefix is not re-summarized.

One other operational check we added was comparing our internal token-pressure estimate against the prompt token counts reported by the provider. Character-based heuristics (`len // 4`) are cheap triggers, but they can drift far from real billed tokens on structured payloads. Checking both stops rough estimates from triggering unnecessary compactions or hiding real prompt growth.

Compaction still trades away fine-grained detail from older turns, and offloading tool results adds occasional file reads. Persisting the checkpoint and boundary fixes the narrower problem underneath: once you pay to compact a prefix, the next worker actually uses it.
