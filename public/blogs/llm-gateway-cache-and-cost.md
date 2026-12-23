---
title: "Tracing a Dropped Session ID That Broke Prompt Caching"
date: "2026-08-04"
description: "Why an append-only agent was getting 0-8% prompt cache hits, how capturing the raw HTTP request caught a silently dropped metadata field, and how moving it into extra_body brought caching up to ~91%."
author: "Pranav Nedungadi"
tags: ["Python", "LLM", "Debugging", "Caching"]
---

# Tracing a Dropped Session ID That Broke Prompt Caching

We had a long-running agent with a static system prompt and an append-only message history. That should have been an easy win for provider prefix caching, yet our runs were averaging 0 to 8% cache hits and paying full input cost on nearly every turn.

After fixing a few lines in the client adapter, a full run of the same agent hit ~91% cached prompt tokens, costing $0.09 total across the main agent and its evaluator. The tricky part was figuring out where the caching chain was actually breaking.

## Narrowing down the two causes

When an append-only conversation fails to hit the prompt cache, it usually comes down to one of two things:

1. **The prompt bytes are changing between turns** (a dynamic timestamp in the system prompt, reshuffled tool definitions, or mutated earlier messages).
2. **Requests are not landing on the same cached replica.** Our gateway used a session key for sticky routing so follow-up turns reached the backend holding the warm prefix.

```mermaid
flowchart TD
    A[Append-only conversation] --> B[Model client adapter]
    K[Stable session key] --> B
    B --> C[Serialized HTTP request to proxy]
    C --> D{Session key present?}
    D -->|No| E[Requests spread across replicas]
    D -->|Yes| F[Session-affine routing]
    E --> G[Cold prefixes on every turn]
    F --> H[Prefix reused from cache]
```

Before touching routing, I wanted to rule out prompt drift. I hashed the system prompt across turns and compared the serialized message prefixes turn by turn. The system prompt stayed byte-for-byte identical, and every turn appended cleanly to the end of the conversation.

That pointed to routing. In our Python code, the request parameters dict clearly included the session ID under `metadata`, so at first I assumed routing was configured properly and kept looking elsewhere.

## Capturing what actually went over the wire

Looking at the in-memory Python dict turned out to be the mistake. What mattered was the JSON payload leaving the process.

I pointed the model client at a small local HTTP server instead of the LLM proxy and dumped the raw request body. The JSON contained `model`, `messages`, and `max_tokens`, with no `metadata` field anywhere.

In the client library version and proxy route we were using, top-level `metadata` was silently dropped during serialization without raising an error or logging a warning. Checking the proxy logs confirmed it: the proxy never received a session key, so it had nothing to route on.

## Moving the key into `extra_body`

The adapter did forward `extra_body` verbatim into the outgoing JSON payload. Moving the session ID there fixed serialization:

```python
extra_body = {
    **extra_body,
    "metadata": {
        **extra_body.get("metadata", {}),
        "session_id": cache_key,
    },
}
```

Merging nested dictionaries instead of replacing `extra_body` or `metadata` avoids wiping out provider options or attribution tags set by other callers.

Rather than assuming the keyword worked, I ran the local capture server again, confirmed the raw JSON body contained `metadata.session_id`, and only then pointed the client back at the proxy.

## Verifying with a controlled three-turn test

Aggregate metrics across a fleet mix cold starts, different session lengths, and different routes, so they are noisy for verifying a fix. Instead, I ran a three-request conversation that appended one short turn per call so I could check the exact token counts reported by the provider.

Turn two reported **154 of 174** prompt tokens read from cache; turn three reported **173 of 193**. Only the new suffix was uncached, and the prior prefix was reused cleanly.

One gotcha during testing: the proxy also had a response cache enabled. When a response cache intercepts an identical request, the call never reaches the upstream provider and usage numbers stop measuring prefix caching. I set the proxy's cache-bypass controls on the test requests so every call hit the provider directly.

## Observed results

| Run | Cached prompt tokens |
| --- | ---: |
| Control session before fix | ~5% |
| Full agent run after fix | ~91% |

On that fixed run, the main agent and evaluator together cost **$0.09**. That number is from a single run rather than a multi-session benchmark, and costs still vary with conversation length and tool output size. The convincing proof was seeing the session key in the captured HTTP body and watching the three-turn test reuse the exact prefix length on each step.

## Debugging habits I kept from this

Whenever a downstream feature appears to ignore a config value:

- Rule out input drift first (fingerprint the actual prompt bytes before blaming routing or caching).
- Inspect the serialized HTTP body on the wire, not the Python dict passed to an SDK.
- Check what the receiving proxy or service actually logged.
- Validate fixes on a minimal deterministic sequence with intermediate caches bypassed, rather than waiting on fleet averages.
