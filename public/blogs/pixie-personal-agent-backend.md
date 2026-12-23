---
title: "Turning an Org-Level Agent Harness Into Pixie, a Personal AI Assistant"
date: "2026-12-23"
description: "What had to change in our multi-tenant agent backend to ship Simbian's Pixie in Microsoft Teams, Slack, and email: per-person isolation, just-in-time tenant provisioning, owner-only approvals, Teams Adaptive Cards, and shared queue fairness."
author: "Pranav Nedungadi"
tags: ["Agents", "Python", "Multi-tenancy", "Microsoft Teams", "Architecture"]
---

# Turning an Org-Level Agent Harness Into Pixie, a Personal AI Assistant

At Simbian, we recently launched [Pixie](https://simbian.ai/products/pixie), a proactive personal AI security assistant that lives in a private 1-to-1 chat inside Microsoft Teams, Slack, and email. Instead of opening a separate web console, a security engineer can ask whether a new CVE affects their stack, triage an alert, draft security questionnaire answers, or track follow-ups directly in chat, with explicit approval before Pixie takes any write action.

Under the hood, Pixie runs on the same [multi-tenant agent harness](/blogs/agent-harness-architecture) we originally built for organization-wide agents like automated alert investigations and threat hunts. Adapting an org-scoped runtime into a personal assistant that anyone can install from the Microsoft Teams Store turned out to be much more than wiring up a chat webhook. Nearly every assumption about tenancy, ownership, permissions, scheduling, and session lifetime had to change.

## Org agents vs. personal agents

Our original harness assumed a tenant was the unit of ownership. An organization owned its agent definitions, shared integrations, skills, and workspace files, and any authorized user in that tenant could inspect an investigation session.

Pixie inverted that boundary. Every person gets their own long-lived assistant inside a shared organization:

| Dimension | Org-scoped agents | Personal assistant (Pixie) |
| --- | --- | --- |
| Session visibility | Shared within tenant RBAC | Private to the owner (even tenant admins cannot read it directly) |
| Workspace and artifacts | Tenant-level directories | Per-user directory plus read access to shared baseline skills |
| Permissions model | Controls snapshotted at session start | Person's role layer re-evaluated on every incoming message |
| Integrations and approvals | Org integrations, role-based approval | Personal integrations with owner-only approval, plus optional org access |
| Onboarding | Admin provisions tenant and integrations | Self-serve via Teams Store install or email |

Re-evaluating the person's role layer on each incoming message was an important split from org sessions. An automated alert investigation finishes in minutes and should keep the exact policy snapshot it started with. A personal Pixie conversation can stay active for weeks, so if a user's access changes in the organization, their next message has to pick up the updated permissions immediately.

Every turn also carries the initiating person's identity through background jobs, scheduled routines, and chat replies so tool calls execute and write audit logs under that person rather than a generic service account.

```mermaid
flowchart TD
    IN[Microsoft Teams, Slack, or email] --> ID[Verify identity + resolve org]
    ID --> JIT{Tenant linked?}
    JIT -->|No| PROV[Just-in-time tenant + Guest user]
    JIT -->|Yes| ROUTE[Route to tenant and user]
    PROV --> ROUTE
    ROUTE --> Q[Shared personal-work queue]
    Q --> H[Harness turn loop + user workspace]
    H --> AP{Connector write action?}
    AP -->|Yes| CARD[Send Approve/Deny card to owner]
    CARD --> H
    AP -->|No| OUT[Reply on user's active chat platform]
```

## Just-in-time provisioning from Teams and email

When someone installs Pixie from the Microsoft Teams Store and says "hi", they have no Simbian account, no pre-created tenant, and no org administrator setting up integrations for them.

On Teams, inbound webhooks verify the Bot Framework JWT and extract the caller's Microsoft Entra tenant ID and user email. We store the Microsoft tenant ID directly in account metadata so incoming messages resolve straight to the right tenant, or provision a new one on first contact. Because Teams Store installations do not come with a custom Microsoft Graph app registered in the customer's tenant, Pixie's Store integration operates using only bot credentials and the tenant ID, without assuming Graph permissions exist.

Email signup needed stricter intake rules because email headers are trivial to spoof:

- The sender's email domain maps to an organization, using a single shared free-mail domain list to reject personal addresses.
- Messages without passing DMARC verification are dropped before provisioning or session creation so spoofed senders cannot spin up tenants or burn model budget.

Self-provisioned tenants also exposed a subtle RBAC gap: a just-in-time tenant has no Admin user, so the first person arrives with a Guest role. We had to separate org administration from personal autonomy cleanly. A Guest should never reach org-wide integrations or another user's sessions, yet they must be able to use Simbian-provided baseline skills and tools, manage their own secrets and personal integrations, and open signed chat links without needing full web-app login.

Signed links carry their own boundary too: opening a link without logging in grants a restricted session scoped strictly to the link's paths. Any companion view a Guest needs from chat has to be reachable within that scope, which is easy to miss if you only test while already signed in as an admin.

## Owner-only approvals and Teams Adaptive Card quirks

Pixie asks before executing connector write actions. Once users could attach both personal integrations (like their own mailbox or calendar) and org-wide integrations, approval rules needed to follow the integration's owner:

- On a **personal integration**, only the owner can approve or deny an action, even if they hold a Guest role with no org permissions. Org admins cannot approve actions on someone else's personal connection.
- On an **org integration**, anyone holding the response-actions write permission can approve.

Putting that rule directly in the central permission check (rather than checking it inside each chat handler) kept Teams, Slack, and web approvals consistent, and treated an agent acting on the owner's behalf the same as the owner.

Shipping interactive cards in Microsoft Teams also came with platform-specific constraints:

- **Adaptive Card button feedback:** Our initial Approve/Deny, choice, and terms buttons used `Action.Submit`. Teams shows a built-in "Your response was sent to the app" toast for submit actions. Migrating those buttons to Universal Actions (`Action.Execute` on Adaptive Cards 1.5, keeping `Action.Submit` as a fallback for older clients) and handling `adaptiveCard/action` invoke payloads let our webhook return a proper Pixie confirmation message instead.
- **Manifest limits and Store review:** Teams caps the slash-command menu in the app manifest at 12 static commands shared across all customers, and even toggling a single manifest flag (such as enabling file attachments with `supportsFiles: true`) triggers a full Microsoft Teams Store certification cycle. Fixed commands belong in the manifest; dynamic lists like available skills are rendered as cards from the backend.
- **Platform-agnostic notices:** System notices (such as budget warnings) route to whichever platform the user interacted with last across Teams, Slack, or email, degrading gracefully to plain text without interactive buttons on email.

## Shared queue fairness and keeping long chats fast

Org agents usually run on per-workflow concurrency caps. Personal Pixie sessions, by contrast, share a single scheduler queue key with a global concurrency limit so personal traffic stays bounded across workers.

That created a head-of-line blocking bug as soon as we introduced per-person daily and lifetime spend budgets. In our first design, the scheduler picked queued tasks and rejected over-budget users at claim time. Because a rejected pick was not replaced during that scheduler tick, a handful of blocked users with queued tasks could starve everyone else waiting in the same queue. Filtering out over-budget users during task selection itself fixed the starvation, while sending each blocked user one clear notice per conversation per day and preserving their messages so nothing gets dropped.

Long-lived 1-to-1 chats also pushed our caching and compaction pipeline harder than short-lived investigations:

- **Extended prompt caches:** Keeping a personal chat warm across gaps between messages meant opting into longer provider cache windows (1 hour on Claude, 12 hours on OpenAI/Azure Responses) where supported.
- **Idle compaction before cache expiry:** Compacting mid-conversation adds latency right when the user is waiting for an answer, and compacting after the cache expires pays full uncached input rates to summarize. Running a background sweep that compacts idle sessions roughly 5 minutes before their prompt cache expires lets the summarizer run while the user is away, while letting any returning user message cancel the idle pass and win immediately.
- **Strict history hygiene:** In a chat that lasts for weeks, failing to retain operational state or leaking oversized tool errors into repeated checkpoints compounds quickly. Keeping summaries structured and moving large outputs to disk references kept recall consistent without blowing up token spend.

## What carried over and what did not

Building Pixie on the existing harness saved us from rebuilding tool execution, sandboxing, MCP integration, tracing, and cooperative cancellation. Almost all the new work sat at the edges where a single human meets a multi-tenant platform: zero-admin onboarding, strict per-user isolation, owner-scoped approvals, Teams protocol details, and fair scheduling across shared queues.
