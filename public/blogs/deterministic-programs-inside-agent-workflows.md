---
title: "Replacing an LLM Delivery Step With a Versioned Python Program"
date: "2026-10-13"
description: "Moving a deterministic post-investigation integration step out of an agent loop into a versioned Python executable inside our runtime: zero model calls, explicit field precedence, and handling partial failures."
author: "Pranav Nedungadi"
tags: ["Python", "Agents", "Integrations", "Reliability"]
---

# Replacing an LLM Delivery Step With a Versioned Python Program

Once an agent finishes an investigation and produces a structured conclusion, the remaining work is usually mechanical: map accepted fields to a ticketing payload, create or link a case, optionally fire a webhook, and store the delivery result.

Originally, we ran that delivery step inside another LLM loop. That introduced variance where we wanted a fixed contract. Severity values occasionally drifted when rephrased by a second model call, and URL formatting depended on the model remembering to extract just the hostname.

I replaced that last-mile agent with a versioned Python executable running inside the same agent runtime. The investigation itself stays agent-driven, while delivery executes as deterministic code. In local validation runs, delivery completed with zero model calls.

## Keeping field precedence explicit

The delivery program takes the accepted investigation result as primary input and falls back to raw source-event fields only when the investigation result omits a field.

```mermaid
flowchart TD
    E[Source event + evidence] --> A[Agent investigation]
    A --> R[Accepted structured result]
    R --> P[Python delivery program]
    E -. fallback fields only .-> P
    P --> C[Create or link primary case]
    C --> W[Optional webhook call]
    C --> O[Record primary reference]
    W --> F[Finalize delivery outcome]
    O --> F
```

That ordering matters because the agent may intentionally upgrade or downgrade severity after reviewing evidence. Recomputing severity from the raw alert during delivery would silently overwrite the investigation's verdict.

Small formatting rules also become ordinary unit-testable code instead of prompt instructions. For an integration that required a bare hostname instead of a full URL, `urlsplit` handles scheme, port, path, query, and lowercasing reliably:

```python
from urllib.parse import urlsplit

source_url = "https://Example.test:8443/incidents/123?view=full"
host = urlsplit(source_url).hostname  # "example.test"
```

Parsing the hostname still pairs with explicit scheme and destination validation before making an outbound call. Required fields that are missing fail upfront during payload preparation rather than letting a model guess a placeholder value.

## Running inside the runtime's existing boundaries

Rather than importing provider SDKs or reading credentials directly, the Python program invokes integrations through the runtime's tool broker. That keeps permission checks, acting-user attribution, and audit traces on the same path as LLM-driven sessions.

Determinism on its own does not make an executable safe; code can still send bad payloads or bypass access controls if given direct network or credential access. Routing side effects through the broker keeps policy enforcement centralized while making the transformation logic inspectable in version control.

Each workflow pins a specific executable version. Publishing a new version affects new sessions without altering which version a historical session ran.

## Handling partial success across two side effects

Creating a case and sending a webhook are separate external calls. If case creation succeeds and the webhook fails, retrying the entire workflow from the top creates duplicate cases.

The delivery step therefore records each side effect's status separately so the primary reference is preserved even when secondary delivery fails:

```json
{
  "primary": { "status": "completed", "reference": "case-123" },
  "delivery": { "status": "failed", "retryable": true }
}
```

Separating those states makes retry handling clear:

- Rate limits and `5xx` responses on the webhook can retry with backoff without touching the already-created case.
- Validation (`400`) and authentication (`401`/`403`) failures surface for human intervention instead of retrying blindly.
- Request timeouts stay ambiguous because the remote server may have committed the mutation before the response dropped; preventing duplicates there requires an idempotency key or a lookup against the destination.

Moving the call from an LLM to Python removes formatting variance, not distributed-systems failure modes.

## What showed up during validation

Early test runs failed for purely operational reasons: an offline tunnel at the target endpoint, followed by broker timeouts. Running a read-only reachability check before retrying mutating steps avoids wasting runs on unreachable receivers.

Once the test receiver was online, four local workflow executions completed with HTTP 200 delivery. Inspecting the traces confirmed the pinned package version ran the provider lookup, case operation, webhook, and finalization step, with zero model calls and zero goal-evaluation calls logged in usage records.

One important limit of that local test: the mock receiver accepted arbitrary JSON payloads. It verified payload construction, routing, and zero-LLM execution, not downstream schema enforcement in the real ticketing system.

## Where the boundary belongs

Keeping the LLM focused on investigation and moving structured delivery into a versioned Python executable let us cover missing fields, malformed URLs, optional webhooks, and transient errors with fast unit tests. The runtime still owns admission, permissions, scheduling, and durable session state; taking the model out of the last mile simply stops paying for non-determinism after the judgment step is already done.
