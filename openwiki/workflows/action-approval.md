---
type: workflow
title: Client-Side Action Approval Workflow
description: How browser-mutating MCP actions (submit_form, fetch_resource, download_file) require in-browser user approval, where approval state lives, and how timeouts, session grants, and batches behave.
tags: [approval, mcp, extension, workflow, security]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-992a62d4a0e989fc2da546d0
    resource: repo://docs/architecture/decisions/0048-client-side-action-approval.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-5ed33ac94d61e6c5b4d5710f
    resource: repo://servers/mcp/src/batch-tool.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Client-Side Action Approval Workflow

Some browser-mutating MCP actions require explicit **client-side user approval**
before the extension executes them. This is a cross-system workflow: the MCP
server annotates a gated action, the WebSocket relay forwards it, and the
extension background controller holds the in-memory approval state and drives the
user-facing banner. The privacy boundary this preserves is documented in
[Security](../security.md): the extension is user-controlled, browser state
is only available while the bridge is connected, and agents must not gain silent
background authority. The decision record is
[ADR 0048: Client-Side Action Approval](../../docs/architecture/decisions/0048-client-side-action-approval.md).

## Gated operation set

Approval is **not** required for every action. The current set is hardcoded:

| Action                                                                      | Where it is gated                       | Requires approval |
| --------------------------------------------------------------------------- | --------------------------------------- | ----------------- |
| `submit_form`                                                               | Single action and `perform_batch` items | Yes               |
| `fetch_resource`                                                            | Standalone tool only                    | Yes               |
| `download_file`                                                             | Standalone tool only                    | Yes               |
| `click`, `write_text`, `set_checked`, `select_options`, `upload_file`, etc. | —                                       | No                |

`fetch_resource` and `download_file` are standalone tools and are not valid batch
actions, so inside `perform_batch` only `submit_form` is approval-gated (the batch
tool's valid action types are `click`, `write_text`, `set_checked`, `select_options`,
`submit_form`, `upload_file`).

The hardcoded set has two anchors that must agree:

- **MCP side** marks the three gated tools with `approvalRequest: true` and a fresh
  `actionUUID`. `requestSubmitForm`, `requestDownloadFile`, and `requestFetchResource`
  each build an approval options object via `createApprovalRequestOptions()`, and the
  batch path only adds `approvalRequest: true` to `submit_form` items.
- **Extension side** recognizes the same set through `getApprovalActionType()`, which
  returns the type only for `submit_form`, `fetch_resource`, and `download_file` and
  `undefined` for everything else. An action is gated only when both
  `getApprovalActionType(action.type)` is defined **and** `action.approvalRequest === true`.

Changing the gated list therefore requires touching both anchors together (plus
[ADR 0048](../../docs/architecture/decisions/0048-client-side-action-approval.md) and the
capability matrix), otherwise the MCP server would mark an action the extension does
not gate (or vice versa).

### Policy evolution

[ADR 0048](../../docs/architecture/decisions/0048-client-side-action-approval.md) defines
three stages: (1) the hardcoded local list covered here, (2) a future configurable
local policy, and (3) a future enterprise policy API. The design keeps evaluation
behind a small local function (`getApprovalActionType()` on the extension side) so a
later stage can swap the source of the gated set without changing the action
execution pipeline.

## Where approval state lives

Approval state is **in-memory only** and lives in the extension background
controller and the relay — **not** in the per-invocation MCP server.

The MCP HTTP server creates a fresh MCP server per request and closes it in the
same `finally` block, so it cannot be the long-lived holder of approval state. The
extension and WebSocket relay already represent the live browser session and
connection-routing boundary, so they hold continuity instead.

Concretely, the `BrijioBackgroundController` keeps:

- `approvalSessionGrants` — a `Set<string>` of session approval grants, scoped to
  `{ origin, actionType }`.
- Pending approval timers and the user-decision wait.

These grants are cleared when the bridge disconnects (the controller's `disconnect()`
calls `approvalSessionGrants.clear()`), and they are not persisted to page
`localStorage`, extension storage, IndexedDB, or any other durable store. An extension
reload or browser session end likewise drops them because the in-memory state is gone.

## Protocol shape

Every approval-gated operation carries two shared fields:

- `actionUUID` — a unique identifier for the specific action. For `perform_batch`,
  **every** batch action carries an `actionUUID` (gated or not), so approved, denied,
  or timed-out actions are identifiable inside the batch.
- `approvalRequest: true` — present only on actions that require approval.

The MCP server mints `actionUUID` values with `createActionUUID()`
(`action-<timestamp>-<random>`). Single-action envelopes embed the fields in the
`action` object; `download_file` and `fetch_resource` embed them directly in the
payload. Batch envelopes embed `actionUUID` on every item and `approvalRequest: true`
only on gated items.

The WebSocket envelope `id` remains the request/response identifier; the
`actionUUID` identifies the specific action within a single request or a batch.

## Approval-gated request flow

```mermaid
sequenceDiagram
  participant Agent as AI Agent
  participant MCP as MCP Server
  participant Relay as WebSocket Relay
  participant BG as Extension Background
  participant User as User
  participant Page as Browser Page

  Agent->>MCP: submit_form tool call
  MCP->>MCP: assign actionUUID and approvalRequest true
  MCP->>Relay: perform_action envelope
  Relay->>BG: forward action
  BG->>BG: getApprovalActionType and check session grant
  alt matching session grant exists
    BG->>Page: execute submit_form
    Page-->>BG: action result
  else no grant, approval needed
    BG->>BG: store pending action in memory
    BG->>User: render approval banner
    User-->>BG: approve / approve_session / deny
    alt deny
      BG-->>Relay: approval_denied with actionUUID
    else timeout before decision
      BG->>BG: hide banner, cancel pending approval
      BG-->>Relay: approval_timeout with actionUUID
    else approve or approve_session
      BG->>BG: verify active tab origin unchanged
      BG->>Page: execute submit_form
      Page-->>BG: action result
    end
  end
  BG-->>Relay: action_result
  Relay-->>MCP: action_result
  MCP-->>Agent: structured tool result
```

_Approval-gated request flow from tool call through actionUUID assignment, session
grant check, user decision (or timeout), to the structured result._

### Approval decisions

The user chooses among three decisions, plus an implicit timeout:

- `approve` — approve only the current action.
- `approve_session` — approve this action and future matching actions during the
  same bridge connection.
- `deny` — reject the current action.
- _(timeout)_ — no decision before `approvalTimeoutMs`.

`approve_session` is scoped to `{ origin, actionType }`. The grant key is
`<origin>\u0000<actionType>`, so a session grant only matches the same site origin
and same action type. The origin is read from the active tab at approval time and
re-read after the decision: if it changed, the action fails with
`approval_origin_changed` instead of reusing the grant.

## Timeout behavior

Approval-gated requests use an application-level approval timer owned by Brijio,
deliberately shorter than the local MCP HTTP request timeout so Brijio can return a
structured `approval_timeout` error before the HTTP layer produces a generic timeout.

The HTTP server computes:

```text
approvalTimeoutMs = max(1000, httpTimeoutMs - approvalTimeoutBufferMs)
```

Configured by two environment variables:

- `BRIJIO_MCP_HTTP_TIMEOUT_MS` (default `60000`) — the HTTP request timeout.
- `BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS` (default `5000`) — the safety buffer.

With the defaults this yields `approvalTimeoutMs = 55000`. The controller falls back
to `55000` when no `approvalTimeoutMs` is configured. The MCP server uses the same
request budget for standalone approval-gated tools and `perform_batch`: gated tool
requests pass `approvalTimeoutMs ?? timeoutMs` as the WebSocket request timeout, and
a batch uses the approval timeout only when it contains an approval-gated action.

If the timer fires, the extension hides the banner, cancels the pending approval,
and returns a structured `approval_timeout` error carrying the `actionUUID`. The
user-facing default is roughly 30–60 seconds depending on configuration; the exact
runtime value is the computed `approvalTimeoutMs`.

## Error codes

Approval-specific action error codes:

- `approval_denied` — the user denied the action.
- `approval_timeout` — no decision before the computed approval timeout.
- `approval_unavailable` — the extension could not render the approval UI (no
  approval adapter, missing `actionUUID`, or no active tab origin).
- `approval_origin_changed` — the active tab origin changed before an approved
  action could execute.

Errors include `actionUUID` when available. Batch errors include an `aborted`
flag following existing batch result conventions.

## Batch behavior

Approval-aware batches execute action by action in the extension background
controller, treating every action independently:

1. If the action does not require approval, execute it normally.
2. If it requires approval and a matching session grant exists, execute normally.
3. If it requires approval and no grant exists, show the approval banner for that
   action only.
4. Continue to the next action only after the current action succeeds, is denied,
   or times out.

This preserves ordered batch semantics (see
[Multi-tab workflow](multi-tab.md) and the [Data and protocol](../data-and-protocol.md)
batch result conventions). The background controller owns the pending-action queue,
approval timeout timers, session grants, batch sequencing, and final
`action_result`/`batch_result` assembly — it does not store the whole batch in the
page context.

**Denial** is a focused per-action outcome, not a batch-wide abort. A denied action
returns `approval_denied` for its `actionUUID` and the runner continues to the next
action. The `continueOnError` flag continues to apply to execution failures _after_
an action is approved (stale targets, unsupported controls, browser errors). Page
navigation remains special: if an executed action navigates the page, remaining
actions still abort because previously read page IDs may no longer be valid.

**Timeout** is request-level for the current synchronous implementation, not
multiplied per approval-gated action. When the approval timer fires while a batch
waits for a decision, the current action records `approval_timeout`, the banner is
hidden, and the runner returns a partial `batch_result`: already-completed actions
keep their results, the timed-out action and remaining unexecuted actions are
returned as focused failed/skipped entries so the agent can retry them in a later
tool call.

```mermaid
flowchart TD
  Start["Start batch"] --> Next["Next action"]
  Next --> NeedsApproval{"Needs approval?"}
  NeedsApproval -- "No" --> Execute["Execute action"]
  NeedsApproval -- "Yes" --> Grant{"Session grant for origin + type?"}
  Grant -- "Yes" --> Execute
  Grant -- "No" --> Prompt["Show approval banner"]
  Prompt --> Decision{"User decision or timeout"}
  Decision -- "Approve" --> Execute
  Decision -- "Approve session" --> StoreGrant["Store in-memory grant"]
  StoreGrant --> Execute
  Decision -- "Deny" --> Denied["Record approval_denied"]
  Decision -- "Timeout" --> TimedOut["Record approval_timeout"]
  Execute --> Result{"Action result"}
  Result -- "Success" --> More{"More actions?"}
  Result -- "Failure" --> Continue{"continueOnError?"}
  Denied --> More
  TimedOut --> Partial["Return partial batch_result"]
  Continue -- "Yes" --> More
  Continue -- "No" --> Abort["Abort remaining actions"]
  More -- "Yes" --> Next
  More -- "No" --> Done["Return batch_result"]
  Abort --> Done
  Partial --> Done
```

_Approval-aware batch sequencing: per-action approval, focused denial, and
request-level timeout returning a partial batch result._

## Statelessness of the MCP server

Because the MCP server is commonly instantiated per tool invocation, the approval
design keeps it stateless across per-invocation processes. The MCP server's only
approval responsibilities are assigning `actionUUID` values and marking the gated
set with `approvalRequest: true`; it does not retain grants or pending approvals.

[ADR 0048](../../docs/architecture/decisions/0048-client-side-action-approval.md) notes
that future approval-status polling can be added without a long-lived MCP process:
the extension could send state updates to the WebSocket relay, which keeps a
session-scoped in-memory registry keyed by `actionUUID`, and a future MCP tool could
query status by `actionUUID`. That is out of scope for the current implementation.

## Safe changes

When changing the gated operation list, update these together:

1. **[ADR 0048](../../docs/architecture/decisions/0048-client-side-action-approval.md)** —
   the decision record's status/contents and hardcoded list.
2. **MCP-side marking** — the standalone tool request functions that call
   `createApprovalRequestOptions()` and the batch `addBatchActionApprovalMetadata`
   gating in [`websocket-client.ts`](../../servers/mcp/src/websocket-client.ts).
3. **Extension-side recognition** — `getApprovalActionType()` in
   [`background-controller.ts`](../../packages/shared/src/background-controller.ts).
4. **The capability matrix** and this page.

The two code anchors must agree: the extension only gates an action when both
`getApprovalActionType(action.type)` is defined and `action.approvalRequest === true`.
Adding an action to one anchor without the other leaves it either ungated in the
extension (a silent-authority regression) or marked-gated by the MCP server with no
extension handling (an `approval_unavailable` error for every call).

The non-negotiable invariants to preserve: do not bypass or weaken client-side
action approval; keep approval state in memory only; clear grants on bridge
disconnect, extension reload, or browser session end; and keep user-visible
connection state and configured client-side approval intact.
