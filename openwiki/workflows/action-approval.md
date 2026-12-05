---
type: workflow
title: Client-Side Action Approval
description: How browser-mutating actions are gated by an in-extension user approval step — the actionUUID/approvalRequest protocol, the popup/banner UX, approve/approve_session/deny decisions, and timeout handling.
tags: [approval, extension, mcp, protocol, security, workflow]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-46d9f24e40e9fa984f0c4b99
    resource: repo://clients/extensions/chrome/src/content-script-entry.ts
  - id: openwiki-source-992a62d4a0e989fc2da546d0
    resource: repo://docs/architecture/decisions/0048-client-side-action-approval.md
  - id: openwiki-source-aae624fcff023b16e3665555
    resource: repo://docs/security/SECURITY_GUARANTEES.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Client-Side Action Approval

Most Brijio browser actions (`click_element`, `fill_input`, `set_checked`,
`select_options`, `upload_file`, `write_text`) execute directly once they reach
the connected extension. A small, hardcoded set of _browser-mutating_ actions —
`submit_form`, `fetch_resource`, and `download_file` — require an additional
client-side approval step before they run. This workflow, defined by
[ADR 0048](../../docs/architecture/decisions/0048-client-side-action-approval.md),
preserves Brijio's core privacy boundary: the extension is user-controlled, and
agents must not gain silent background authority.

## Why approval exists

`submit_form` can send user-entered data to the current site and trigger
navigation or server-side side effects. `fetch_resource` issues an
authenticated `fetch` from the user's browser session (credentials included).
`download_file` initiates a browser download. These are the first actions that
must be explicitly user-approved in the browser. Approval is **not** required
for every action; gating everything would defeat the explicit-request model.

The approval workflow enforces the non-negotiable product invariants in
`AGENTS.md`: the user explicitly controls the bridge, browser state is only
available while the extension is connected, and client-side action approval
must not be bypassed. It also instantiates the broader
[security guarantees](../security.md) — _User Control Comes First_ and the
reactive, no-silent-surveillance model documented in
`docs/security/SECURITY_GUARANTEES.md`.

## Which actions are gated

The gated set is hardcoded in the shared background controller and matches the
`ApprovalActionType` union:

```ts
export type ApprovalActionType =
  "submit_form" | "fetch_resource" | "download_file";
```

`getApprovalActionType` returns the type only for these three; every other
action type returns `undefined` and bypasses approval entirely. Inside
`perform_batch`, only `submit_form` is gated — `fetch_resource` and
`download_file` are standalone tools, not batch actions. Policy is kept behind
this small function so it can later delegate to local configuration or an
enterprise policy API without changing the action execution pipeline.

## The protocol: actionUUID and approvalRequest

Each gated operation carries two fields the non-gated actions omit:

- a unique `actionUUID` identifying the specific action within a request or
  batch;
- `approvalRequest: true`, marking the operation as requiring user approval.

The MCP server assigns these at envelope-construction time, _before_ anything
is sent to the relay, so the extension can later correlate a specific
approved/denied/timed-out action:

- For single actions (`requestSubmitForm`, `requestDownloadFile`,
  `requestFetchResource`), the MCP server calls `createApprovalRequestOptions()`
  to mint a fresh `action-<timestamp>-<random>` UUID and sets
  `approvalRequest: true` on the action payload.
- For `perform_batch`, `addBatchActionApprovalMetadata` stamps **every** batch
  item with a `actionUUID` (whether or not it is gated) and adds
  `approvalRequest: true` only to `submit_form` items. Every item carrying a UUID
  is what makes approved/denied/timed-out actions identifiable inside a batch.

The WebSocket envelope `id` remains the request/response correlation
identifier; `actionUUID` identifies the action _within_ the request or batch.
Non-gated single tools never set these fields. On approval errors, the response
echoes the same `actionUUID`.

```json
{
  "type": "message",
  "id": "mcp-123",
  "payload": {
    "type": "perform_action",
    "pageContextId": 12,
    "visibleContextId": "vc_abc",
    "action": {
      "type": "submit_form",
      "actionUUID": "550e8400-e29b-41d4-a716-446655440000",
      "approvalRequest": true,
      "target": { "formId": "bb-2", "expectedLabel": "Checkout" }
    }
  }
}
```

See [Data and Protocol](../data-and-protocol.md) for the general envelope model.

## The approval lifecycle

The MCP server is commonly instantiated per tool invocation and must **not**
hold approval state. Continuity lives in the extension and the relay, which
already represent the live browser session and connection-routing boundary.
The flow is:

```mermaid
sequenceDiagram
  participant Agent as AI Agent
  participant MCP as MCP Server
  participant Relay as WebSocket Relay
  participant BG as Extension Background
  participant CS as Content Script
  participant User as User

  Agent->>MCP: submit_form tool call
  MCP->>MCP: mint actionUUID, set approvalRequest true
  MCP->>Relay: perform_action envelope
  Relay->>BG: forward action
  BG->>BG: check in-memory session grant for origin + action type
  alt matching grant exists
    BG->>CS: execute submit_form
    CS-->>BG: action result
  else no grant, approval needed
    BG->>BG: store pending action in memory
    BG->>CS: show_brijio_approval banner
    CS->>User: Approve / Approve session / Deny
    User-->>CS: decision
    CS-->>BG: approval decision
    BG->>BG: verify origin unchanged, maybe store session grant
    BG->>CS: execute submit_form
    CS-->>BG: action result
  end
  BG-->>Relay: action_result
  Relay-->>MCP: action_result
  MCP-->>Agent: structured tool result
```

The diagram above shows the single-action path; the batch path follows the
same gating per item (see [Batch sequencing](#batch-sequencing)).

### MCP server: assign and forward

The MCP server's only approval responsibility is to stamp each gated operation
with a fresh `actionUUID` and `approvalRequest: true`, then forward the envelope
over a single WebSocket round-trip to the relay. It carries no per-action
approval state across invocations. The computed `approvalTimeoutMs` is threaded
from the HTTP server configuration into the tool config and used as the
WebSocket request timeout for gated calls, so the MCP client connection stays
alive long enough for the user to respond (see
[Timeout model](#timeout-model)).

### Extension background: the state owner

The shared `BrijioBackgroundController` owns all approval state, kept **in
memory only** — never in page `localStorage`, extension storage, IndexedDB, or
other persistent stores. For each gated action it runs `ensureApprovedAction`,
which:

1. Returns `{ ok: true }` immediately if the action type is not gated or
   `approvalRequest` is not `true` — i.e. only genuinely gated, marked actions
   are ever prompted.
2. Requires a non-empty `actionUUID`; otherwise it returns
   `approval_unavailable`.
3. Requires an `ApprovalAdapter` and a resolvable active-tab `origin`;
   otherwise it returns `approval_unavailable` (fail closed).
4. Checks the in-memory session-grant set keyed by
   `${origin}\u0000${actionType}`. A matching grant short-circuits execution
   without a prompt.
5. Otherwise calls `waitForApprovalDecision`, racing the adapter's
   `requestApproval` promise against an application-level timeout.
6. After a positive decision, re-reads the active origin and fails with
   `approval_origin_changed` if it changed between prompt and execution — the
   grant is never silently reused across an origin change.
7. On `approve_session`, records the grant so subsequent matching actions on
   the same origin/type skip the prompt for the rest of the connection.

Session grants and any pending actions are cleared when the bridge disconnects
(`disconnect()` calls `this.approvalSessionGrants.clear()`), the extension
reloads, or the browser session ends. There is no persistence across
connections.

### Extension UI: the approval banner

The extension's `ApprovalAdapter` (e.g. `createChromeApprovalAdapter`) renders
the prompt inside the active tab's page via the content script, not through a
separate window:

- `getActiveOrigin()` queries the active tab and returns its URL origin only
  for regular page URLs.
- `requestApproval()` ensures the content script is injected, then sends a
  `show_brijio_approval` message carrying `actionUUID`, `actionType`, `origin`,
  and `timeoutMs`. The content script builds a fixed-position
  `brijio-approval-banner` dialog with three buttons — **Approve**,
  **Approve session**, **Deny** — each tagged with
  `data-brijio-approval-decision`. The clicked button removes the banner and
  resolves the promise with the decision.
- `hideApproval(actionUUID)` sends `hide_brijio_approval` so the banner can be
  torn down on timeout. If the message round-trip returns an unrecognized
  response, the adapter parses it as `deny` (fail closed).

`approve` approves only the current action. `approve_session` approves the
current action _and_ stores a grant for future `{ origin, actionType }` matches
during the same bridge connection. `deny` rejects the current action. The
`{ origin, actionType }` scope limits over-granting while reducing repeated
prompts on the same site.

## Batch sequencing

When a `perform_batch` contains any approval-gated action, the background
controller routes the whole batch through `performApprovalAwareBatch` instead
of the content-script batch executor. It executes actions **in order**, one at
a time, preserving ADR 0044's ordered batch semantics:

1. Non-gated actions execute normally.
2. Gated actions with a matching session grant execute normally.
3. Gated actions without a grant show the approval banner for _that action
   only_; the next action proceeds only after the current one succeeds, is
   denied, or times out.

Denial is a focused per-action outcome, not a reason to abort the whole batch.
A denied action returns `approval_denied` for its `actionUUID` and the runner
continues to later actions (batches use explicit IDs, not positional
selectors). `continueOnError` still governs execution failures _after_ an
action is approved (stale targets, unsupported controls, browser errors); page
navigation remains special and aborts remaining actions because previously
read page IDs may no longer be valid.

Approval timeout within a batch is **request-level**, not multiplied per
gated action. If the timer fires while a batch is waiting for approval, the
current action records `approval_timeout`, the banner is hidden, and the batch
returns a partial `batch_result`: already-completed actions keep their
results, the timed-out action and all remaining unexecuted actions are
returned as focused failed entries (remaining ones tagged
`approval_timeout` / `aborted: true`) so the agent can retry them in a later
call.

## Timeout model

Approval-gated requests use an application-level timer owned by Brijio that
must fire _before_ the local MCP HTTP request timeout, so Brijio returns a
structured approval error rather than letting the HTTP server or client
produce a generic timeout. The HTTP server derives the budget:

```text
approvalTimeoutMs = max(1000, httpRequestTimeoutMs - approvalTimeoutBufferMs)
```

with defaults `BRIJIO_MCP_HTTP_TIMEOUT_MS=60000` and
`BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS=5000`, yielding `approvalTimeoutMs=55000`.
The HTTP server sets both `server.timeout` and `server.requestTimeout` to the
HTTP timeout, and passes the derived `approvalTimeoutMs` down through the MCP
server and tool config. Gated tools and approval-aware batches use
`approvalTimeoutMs` (falling back to the plain `timeoutMs`) as their WebSocket
request timeout. For remote or enterprise deployments behind infrastructure
Brijio does not control, the timeout must be explicitly configured below the
shortest expected client, proxy, gateway, or load-balancer timeout.

On the extension side, `waitForApprovalDecision` races
`ApprovalAdapter.requestApproval` against `setTimeout(timeoutMs)`. On timeout
it calls `hideApproval(actionUUID)` to remove the banner and resolves
`'timeout'`, which `ensureApprovedAction` turns into an `approval_timeout`
error. The agent-visible result is a structured error, not an ambiguous
failure:

```json
{
  "type": "message",
  "id": "mcp-123",
  "payload": {
    "type": "action_result",
    "ok": false,
    "error": {
      "code": "approval_timeout",
      "message": "Timed out waiting for user approval.",
      "actionUUID": "550e8400-e29b-41d4-a716-446655440000"
    }
  }
}
```

The user-facing default is roughly 30–60 seconds depending on the configured
local HTTP timeout; the exact runtime value is the computed `approvalTimeoutMs`.

## Error codes

Approval adds four action error codes, all carrying `actionUUID` when
available and (in batches) the existing `aborted` flag:

- `approval_denied` — the user denied the action.
- `approval_timeout` — no decision before the computed approval timeout.
- `approval_unavailable` — the extension could not render the approval UI (no
  adapter, no active tab, missing `actionUUID`, or banner injection blocked on
  a restricted page).
- `approval_origin_changed` — the active tab origin changed between approval
  and execution.

## Privacy invariant

Approval is the concrete enforcement of the user-control boundary for
browser-mutating actions. The extension is the only place that can render a
user-facing prompt, and it is user-controlled; the agent and relay cannot
silently authorize side effects. This rests on the `AGENTS.md` non-negotiable
invariants — the user explicitly starts/stops the bridge, browser state is
only available while the extension is connected, every browser action is an
explicit MCP request, and configured client-side action approval must not be
bypassed — and on the [security guarantees](../security.md) that the browser
session stays local and user control comes first. Pending actions and grants
are memory-only and die with the bridge session, so approval authority never
outlives the user's connection.

## Related pages

- [Browser Extensions](../architecture/browser-extensions.md) — the extension
  ↔ browser boundary and the content-script injection used by the approval
  banner.
- [MCP Server](../architecture/mcp-server.md) — the per-invocation,
  stateless agent-facing surface that stamps `actionUUID` and forwards.
- [MCP ↔ Extension Flow](../architecture/mcp-extension-flow.md) — the
  end-to-end request/response chain this workflow plugs into.
- [Data and Protocol](../data-and-protocol.md) — the envelope protocol and
  message shapes carrying `actionUUID` / `approvalRequest`.
- [Security](../security.md) — the trust boundaries and non-negotiable
  invariants approval enforces.
