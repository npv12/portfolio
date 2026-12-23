---
title: "Designing User-Triggered Agent Actions as a Thin Adapter"
date: "2026-09-23"
description: "Building a reusable workflow button on top of our agent runtime: registered UI placements, a closed host-rendered presentation schema, same-session human review, and three-way merges for multi-tenant distribution."
author: "Pranav Nedungadi"
tags: ["Backend", "Agents", "Multi-tenancy", "API Design"]
---

# Designing User-Triggered Agent Actions as a Thin Adapter

From the UI, the feature looks simple: a user selects a few rows, clicks an action button, reviews an agent-generated report, edits a field or two, and submits.

Behind that button sit input contracts, authorization, execution tracking, editable UI rendering, retries, and resuming after human review. Because our agent runtime already handled execution and persistent sessions, the main architectural goal was keeping actions as a thin adapter on top of the runtime rather than building a second workflow engine inside the product layer.

## Keeping execution in the runtime

Each action maps to a standard execution definition holding its instructions, execution mode, and allowed tools. Clicking the button normalizes the selected context and dispatches one persistent session in the runtime, even if the user selected five rows. If a workflow wants to fan out across rows, it does so inside the session rather than spawning five disconnected sessions from the UI.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Product adapter
    participant R as Agent runtime
    participant S as Session
    participant H as Host renderer
    U->>P: Trigger action with selected IDs
    P->>P: Authorize caller and build versioned context
    P->>R: Definition + normalized context
    R->>S: Create session and run agent
    S->>H: Structured result + presentation schema
    H-->>U: Render report and editable inputs
    U->>H: Submit edits
    H->>R: Append action input to same session
    R->>S: Resume with full history
```

The platform enforces the action's input schema, capability limits, and result schema while staying agnostic to product-specific details like ticket fields or report wording.

## Registered placements and strict context boundaries

The same button behaves differently depending on where it sits in the app. On an investigation detail page, there is an existing parent session to link against. On a list view, the user passes a set of selected record IDs across accounts they have access to, with no parent session.

We modeled each UI slot as a registered **placement**: a slot key paired with an exact context schema version. Product apps register their placements and context-builder strategies during startup. The runtime owns the registry and validation logic and never imports product code, keeping the dependency one-way.

Five constraints kept placements safe in practice:

1. **Exact schema versions only.** If the frontend and backend disagree on the context schema version, the request fails explicitly rather than silently falling back to "latest".
2. **Declared parent-linkage rules.** Each placement marks parent session linkage as `forbidden`, `optional`, or `required`. Detail-page slots require a parent; list slots forbid one so callers cannot attach a run to an unrelated parent.
3. **Bounded context size.** Serialized compact JSON is size-checked before and after the context strategy runs so an action cannot dump an entire table into a prompt.
4. **Backend-resolved tenant scope.** The browser sends candidate record IDs, never tenant identity. The backend resolves those IDs inside the caller's authorized accounts and rejects cross-schema collisions.
5. **Empty selection stays empty.** Passing zero selected IDs never expands into "all rows matching the current filter."

The same placement validator runs at registration, health/readiness checks, and launch time so there is one source of truth for valid placements.

## Closed presentation grammar and same-session review

The agent produces a structured JSON result alongside an optional **presentation** tree describing how the host UI should display it for review. Rather than letting an agent generate arbitrary frontend code or UI components, the presentation grammar is strictly closed: a `row` or `column` layout containing leaf nodes from three fixed families:

- form inputs bound to fields in the result schema
- editable templated HTML or Markdown blocks
- action buttons whose disabled state binds to a boolean field in the result

```json
{
  "summary": "Three records need review.",
  "destination": "review-queue",
  "can_submit": true
}
```

The host application controls which widgets exist and how clicks call backend endpoints. Any customer-supplied HTML renders inside a sandboxed iframe with scripts disabled, combined with normal HTML sanitization and backend authorization on submit.

Templates and assets are pinned into the session snapshot at creation time so editing an action later does not alter how past runs render. Field bindings are validated strictly at definition time: a broken template placeholder produces an ugly line of text, whereas a dangling button binding silently breaks submission.

When the reviewer edits fields and clicks submit, the backend saves their edits as structured action input, posts a fixed continuation message, and resumes the **same session**. The agent that assembled the report receives the edits with all its prior evidence still in context.

## Parent-to-child distribution and three-way config merges

Next, parent organizations (such as MSSPs) needed to push actions down to child tenants. Once pushed, the copied row lives in the child's database, while the execution definition still belongs to the parent and the child owns local switches like whether the action is enabled.

Hiding the edit button in the UI was not enough, because generic definition APIs and agent tools could still modify the underlying execution definition directly. We moved the ownership guard into the shared write boundary so every write path checks inheritance rules.

For fields that allow child overrides, we used a three-way merge against the last applied parent baseline:

```text
if local_value == last_applied_parent_value:
    accept incoming parent_value
else:
    preserve local_value
```

For example, suppose a parent pushed a 30-minute interval. Child A kept 30 minutes while Child B changed it to 60 minutes. When the parent updates its default to 45 minutes, Child A updates to 45 and Child B stays at 60. Storing `last_applied_parent_value` is what lets the sync distinguish an untouched default from an intentional child override.

If a child already created its own action under the same key, pushing from the parent preserves the child's copy and reports a conflict instead of silently overwriting it.

## Portable bundles and missing dependencies

Actions can be exported and imported across tenants along with their presentations, skills, and executable packages. Export resolves dependencies by following actual references in the definition rather than assuming resources share a naming prefix with the action.

An import bundle still cannot ship backend code. If a target environment does not have a placement's adapter registered, import stores the configuration, reports the missing placement dependency, and leaves that placement disabled with a warning instead of exposing a broken button.

Keeping placement validation, runtime execution, and host rendering separated let us ship user-triggered workflows on top of the existing agent platform without duplicating scheduling, permissions, or session persistence.
