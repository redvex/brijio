---
type: workflow
title: Client-Side Action Approval Workflow
description: How the browser-side approval gate works for mutating actions (submit_form, fetch_resource, download_file), from MCP actionUUID assignment through the extension banner UI and session-grant reuse, grounded in ADR 0048.
tags: [approval, extension, mcp, security, action-approval]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-46d9f24e40e9fa984f0c4b99
    resource: repo://clients/extensions/chrome/src/content-script-entry.ts
  - id: openwiki-source-992a62d4a0e989fc2da546d0
    resource: repo://docs/architecture/decisions/0048-client-side-action-approval.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Client-Side Action Approval Workflow

Brijio lets AI agents drive a live browser through MCP tools, but a small set of
**mutating actions** — those that send user-entered data off-page or trigger
side effects — must pass an extra **browser-side user approval** gate before
they execute. This page documents that cross-system workflow as defined by
[ADR 0048](../../docs/architecture/decisions/0048-client-side-action-approval.md): which
actions are gated, how the approval request is built and routed, the
`ApprovalAdapter` boundary in the shared controller, the content-script banner
UI, the `approve` / `approve_session` / `deny` decisions, timeout handling, and
how approval configuration flows from the MCP HTTP server into the extension.

The security invariant is simple and central: **do not bypass approval checks.**
The extension is the user-controlled trust boundary; browser state is only
reachable while the bridge is connected; agents must never gain silent
background authority. The approval model preserves that boundary by requiring a
visible, in-page prompt for side-effecting actions and clearing all approval
state when the bridge disconnects, the extension reloads, or the session ends.

## Rationale and ownership of approval state

The MCP server is commonly instantiated **per tool invocation** and is therefore
not the long-lived holder of approval state. Continuity belongs to the extension
background and the WebSocket relay, which already represent the live browser
session and the connection-routing boundary. Consequently:

- The **MCP server** only _assigns_ the `actionUUID` and _marks_ qualifying
  actions with `approvalRequest: true`; it holds no approval grant.
- The **extension background** owns pending-action queueing, approval timeout
  timers, session approval grants, batch sequencing, and final result
  assembly — all in memory, never in `localStorage`, extension storage, IndexedDB,
  or any other persistent store.
- Approval grants are cleared on bridge disconnect, extension reload, or
  browser session end.

This keeps MCP stateless across per-invocation processes while still allowing a
single user decision to authorize repeated actions on the same site for the
duration of one connection.

## Which actions require approval

The approval-gated set is currently a **hardcoded local list**. In the shared
controller, `getApprovalActionType` recognizes exactly three action types:

```ts
function getApprovalActionType(type: string): ApprovalActionType | undefined {
  if (
    type === "submit_form" ||
    type === "fetch_resource" ||
    type === "download_file"
  ) {
    return type;
  }
  return undefined;
}
```

- **`submit_form`** — can send user-entered data to the current site and trigger
  navigation or server-side side effects. This is the first action that required
  approval and the only approval-gated action permitted inside `perform_batch`.
- **`fetch_resource`** — an exfiltration risk: it fetches arbitrary URLs and
  returns response bodies to the agent, so it requires explicit user consent.
- **`download_file`** — initiates browser downloads, a side effect requiring
  consent.

All other actions (`click`, `write_text`, `set_checked`, `select_options`,
`upload_file`, navigation, screenshots, etc.) execute **without** an approval
prompt. ADR 0048 is explicit that the system "must not require approval for every
action."

The policy is deliberately staged behind a small local evaluation point so it
can evolve without changing the action execution pipeline:

1. **Hardcoded local list** (current): `submit_form`, `fetch_resource`,
   `download_file`.
2. **Configurable local policy**: future local configuration selecting which
   supported operations require approval.
3. **Enterprise policy API**: future deployments returning the gated set from a
   policy endpoint.

## Protocol shape: actionUUID and approvalRequest

Every approval-gated operation carries two shared protocol fields:

- **`actionUUID`** — a unique identifier for the specific action, assigned by the
  MCP server. For `perform_batch`, _every_ batch item carries an `actionUUID` so
  approved, denied, or timed-out actions are individually identifiable. The
  WebSocket envelope `id` remains the request/response identifier; `actionUUID`
  identifies the action _within_ a single action request or a batch.
- **`approvalRequest: true`** — marks the operation as requiring user approval.

### MCP server assignment

In the MCP websocket client, `createApprovalRequestOptions` mints a fresh
`actionUUID` for each non-batch gated tool and sets `approvalRequest: true`:

```ts
function createApprovalRequestOptions(): ApprovalRequestOptions {
  return {
    actionUUID: createActionUUID(),
    approvalRequest: true,
  };
}
```

This `ApprovalRequestOptions` is threaded into the envelope builders for
`submit_form`, `download_file`, and `fetch_resource`. For batches,
`addBatchActionApprovalMetadata` assigns an `actionUUID` to **every** item and
adds `approvalRequest: true` only to `submit_form` items:

```ts
function addBatchActionApprovalMetadata (action) {
  const actionUUID = /* preserve existing or mint new */
  if (action.type === 'submit_form') {
    return { ...action, actionUUID, approvalRequest: true }
  }
  return { ...action, actionUUID }
}
```

The result is that batch items which are not gated still carry an `actionUUID`
for traceability, but only `submit_form` items carry `approvalRequest: true`.

## Approval config flow: MCP to extension

Approval timeout configuration originates in the MCP HTTP server and flows down
through the page-action layer and websocket client into the extension
background controller.

### Computing the timeout

The MCP HTTP server owns its process and derives the approval timeout from the
configured HTTP timeout minus a safety buffer, so the approval timer always
fires _before_ the HTTP server or client would produce a generic timeout:

```text
approvalTimeoutMs = httpRequestTimeoutMs - approvalTimeoutBufferMs
```

From `getMcpHttpServerOptionsFromEnv`, defaults are
`BRIJIO_MCP_HTTP_TIMEOUT_MS=60000` and `BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS=5000`,
yielding a computed `approvalTimeoutMs` of `55000` (clamped to a minimum of
`1000`). This value is exposed on the server options.

### Threading the value to requests

`BrijioPageActionsConfig` carries an optional `approvalTimeoutMs`, which each
page-action function forwards into its websocket-client request options. The
websocket client uses `approvalTimeoutMs ?? timeoutMs` as the request timeout
for gated tools (`submit_form`, `download_file`, `fetch_resource`) and for
`perform_batch` only when the batch contains an approval-gated action. A batch
with no gated actions uses the ordinary `timeoutMs`. This longer budget gives
the user time to respond before the MCP-side request itself times out.

### Extension-side default

The `BrijioBackgroundController` accepts an optional `approvalTimeoutMs` on its
options and defaults to `55000` when unspecified. This is the value passed to
`ApprovalAdapter.requestApproval` and used for the in-controller approval
timer. For remote or enterprise deployments behind infrastructure Brijio does not
control, the timeout must be explicitly configured below the shortest expected
client, proxy, gateway, or load-balancer timeout.

## The ApprovalAdapter boundary

The shared `BrijioBackgroundController` does not know how to render UI; it
depends on an `ApprovalAdapter` injected through its options:

```ts
export interface ApprovalAdapter {
  getActiveOrigin: () => Promise<string | undefined>;
  requestApproval: (request: ApprovalRequest) => Promise<ApprovalDecision>;
  hideApproval: (actionUUID: string) => Promise<void>;
}
```

with:

```ts
export type ApprovalDecision = "approve" | "approve_session" | "deny";
export interface ApprovalRequest {
  actionUUID: string;
  actionType: ApprovalActionType;
  origin: string;
  timeoutMs: number;
}
```

The controller calls the adapter **before** executing any qualifying action. If
no adapter is wired, the controller returns `approval_unavailable` rather than
silently proceeding.

### The gating function: ensureApprovedAction

Every gated path funnels through `ensureApprovedAction`, which implements the
full decision logic:

1. **Type + flag check.** `getApprovalActionType` must recognize the action
   type **and** `action.approvalRequest === true`. Otherwise the action proceeds
   without approval. This double gate means a `submit_form` payload missing
   `approvalRequest: true` is _not_ treated as gated.
2. **actionUUID presence.** A gated action without a non-empty `actionUUID`
   returns `approval_unavailable`.
3. **Adapter presence.** If `options.approval` is undefined, return
   `approval_unavailable`.
4. **Active origin.** `getActiveOrigin()` must return a non-empty origin; if the
   active tab URL is unavailable or not a regular page, return
   `approval_unavailable`.
5. **Session grant reuse.** A grant key `origin\u0000actionType` is checked
   against an in-memory `Set`. If present, the action is approved without a
   prompt.
6. **Prompt with timeout.** Otherwise `waitForApprovalDecision` races
   `requestApproval(request)` against a `setTimeout` of `timeoutMs`. If the
   timer wins, the adapter's `hideApproval` is called and the result is
   `approval_timeout`.
7. **Deny.** A `deny` decision returns `approval_denied` with the `actionUUID`.
8. **Origin re-check.** After an `approve`/`approve_session` decision but before
   executing, the controller re-reads the active origin. If it changed, the
   action fails with `approval_origin_changed` rather than reusing the grant.
9. **Session grant storage.** Only an `approve_session` decision adds the grant
   key to the in-memory set; a plain `approve` authorizes exactly this one
   action.

### Session grant scope

`approve_session` is scoped to the pair `{ origin, actionType }`. The origin is
computed from the active tab URL at approval time. Before executing an approved
action, the extension verifies the active tab still has the same origin and the
same action type; if the origin changed, the action fails. This limits the blast
radius of a session approval to one site and one action kind for the duration of
one bridge connection.

### Where gating is applied

The controller applies `ensureApprovedAction` at three entry points, each
before the corresponding execution call:

- **`handlePerformActionRequest`** — single `submit_form` actions (the only gated
  perform_action). On failure it returns an `action_result` error carrying the
  approval error code, message, and `actionUUID`.
- **`handleDownloadFileRequest`** and **`handleFetchResourceRequest`** — call
  `ensureApprovedAction` with a synthesized `{ type, actionUUID, approvalRequest }`
  shape before delegating to the `DownloadAdapter`.
- **`performApprovalAwareBatch`** — invoked only when `hasApprovalGatedAction`
  detects at least one `approvalRequest === true` item with a recognized action
  type. It sequences actions one at a time, gating each individually.

Batches with no gated action skip the approval-aware path entirely and delegate
to the ordinary `pageBatch.performBatch`.

## Approval-aware batch sequencing

`performApprovalAwareBatch` preserves ADR 0044's ordered batch semantics while
adding per-action approval. For each action in order:

1. If a previous action set `aborted`, push a skipped entry and continue.
2. Call `ensureApprovedAction(action)`.
3. On a non-timeout approval failure (`approval_denied`,
   `approval_unavailable`, `approval_origin_changed`), record a focused
   per-action error and **continue** to the next action — denial is not a reason
   to abort the whole batch, because batch actions use explicit IDs, not
   positional selectors.
4. On `approval_timeout`, record the timed-out action, hide the banner, mark the
   batch `aborted`, and emit `approval_timeout` "skipped" entries for all
   remaining unexecuted actions. The batch then returns a **partial**
   `batch_result` so the agent can retry the timed-out and remaining actions
   later.
5. On approval, execute the action via `performPageAction`. Execution failures
   (stale targets, unsupported controls, browser errors) continue to honor the
   `continueOnError` flag. Page navigation remains special: a navigated page
   aborts remaining actions because previously read page IDs may be invalid.

The background script — not the content script — owns the pending-action
queue, timeout timers, session grants, batch sequencing, and final result
assembly. This keeps policy state outside the webpage and avoids persisting
action payloads.

## Content-script approval UI flow

The Chrome extension wires `createChromeApprovalAdapter` into the controller's
`approval` option. That adapter implements `requestApproval` by injecting the
content script into the active tab and sending a `show_brijio_approval` message:

```ts
const response = await chromeApi.tabs.sendMessage(tab.id, {
  type: "show_brijio_approval",
  actionUUID: request.actionUUID,
  actionType: request.actionType,
  origin: request.origin,
  timeoutMs: request.timeoutMs,
});
return parseApprovalDecision(response);
```

The content-script entry point ([content-script-entry.ts](../../clients/extensions/chrome/src/content-script-entry.ts))
defines the message shapes and the `BrijioApprovalDecision` type:

```ts
export type BrijioApprovalDecision = "approve" | "approve_session" | "deny";

export interface ShowBrijioApprovalMessage {
  type: "show_brijio_approval";
  actionUUID: string;
  actionType: string;
  origin: string;
  timeoutMs: number;
}

export interface HideBrijioApprovalMessage {
  type: "hide_brijio_approval";
  actionUUID: string;
}
```

### Banner lifecycle

When the background sends `show_brijio_approval`, the content script's
`chrome.runtime.onMessage` listener calls `showBrijioApprovalBanner`, which:

- Removes any existing banner for the same `actionUUID`.
- Creates a fixed-position `<section role="dialog" aria-live="polite">` styled
  as a yellow banner, tagged with `data-brijio-action-uuid`.
- Renders the label `Brijio wants to <action type> on <origin>` (with
  underscores turned to spaces) and three buttons: **Approve**,
  **Approve session**, and **Deny**.
- Returns `true` from the listener to keep the `chrome.runtime` message channel
  open for the async `sendResponse`, and on a button click removes the banner and
  responds `{ ok: true, decision }`.

On `hide_brijio_approval`, the listener calls `hideBrijioApprovalBanner`, which
removes the banner element whose `data-brijio-action-uuid` matches. The
background uses this on timeout to tear down a pending prompt.

The Chrome adapter's `parseApprovalDecision` defaults to **`deny`** when the
response is malformed or missing a recognized decision — the extension fails
closed rather than silently approving.

### Tab indicator lifecycle

Separately from the approval banner, the content script manages a persistent
"Brijio is active on this tab" indicator via `show_brijio_tab_indicator` and
`hide_brijio_tab_indicator` messages. `showBrijioTabIndicator` prepends a `● `
prefix to the document title, installs a `MutationObserver` to re-apply the
prefix if the page changes its title, injects a fixed blue banner, and starts a
60-second inactivity timer (`indicatorInactivityTimeoutMs`) that auto-hides the
indicator. A repeat `show` while the indicator is active only resets the expiry
timer, avoiding flicker when `executeScript` re-injects the content script.
`hideBrijioTabIndicator` clears the timer, disconnects the observer, restores
the original title, and removes the banner. This indicator signals the
user-visible connection state that the approval model depends on.

## End-to-end approval flow

The diagram below traces a single `submit_form` (or `fetch_resource` /
`download_file`) request from agent invocation through the approval decision and
back, including the session-grant fast path.

```mermaid
sequenceDiagram
  participant Agent as AI Agent
  participant MCP as MCP Server
  participant WS as WebSocket Relay
  participant BG as Extension Background
  participant CS as Content Script
  participant Usr as User
  participant Page as Browser Page

  Agent->>MCP: invoke submit_form tool
  MCP->>MCP: assign actionUUID and approvalRequest true
  MCP->>WS: perform_action with actionUUID
  WS->>BG: forward action
  BG->>BG: ensureApprovedAction checks session grant
  alt session grant for origin and action type exists
    BG->>CS: execute submit_form
    CS->>Page: submit form
    Page-->>CS: result
    CS-->>BG: result
  else no grant
    BG->>CS: show_brijio_approval with actionUUID actionType origin timeoutMs
    CS->>Usr: render banner with Approve Approve session Deny
    Usr-->>CS: choose approve_session
    CS-->>BG: decision approve_session
    BG->>BG: re-check active origin then store in-memory grant
    BG->>CS: execute submit_form
    CS->>Page: submit form
    Page-->>CS: result
    CS-->>BG: result
  end
  BG-->>WS: action_result
  WS-->>MCP: action_result
  MCP-->>Agent: structured tool result
```

The sequence above shows the approve_session branch storing a grant; a plain
`approve` executes the same action once without storing a grant, and a `deny`
returns `approval_denied` without execution.

## Timeout behavior

Approval-gated requests use an application-level approval timer owned by the
extension background. The timer must fire before the local MCP HTTP request
timeout so Brijio returns a **structured** approval error rather than a generic
HTTP timeout. When the timer fires, the controller:

1. Calls `approval.hideApproval(actionUUID)` to remove the banner.
2. Resolves the decision race as `timeout`.
3. Returns `approval_timeout` with the `actionUUID`.

For single actions the error payload is:

```json
{
  "ok": false,
  "error": {
    "code": "approval_timeout",
    "message": "Timed out waiting for user approval.",
    "actionUUID": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

For batches, the timed-out action records `approval_timeout`, and every
remaining unexecuted action records a focused `approval_timeout` "skipped"
entry so the agent can retry them in a later call.

## Error codes

Approval-specific action error codes are:

- **`approval_denied`** — the user denied the action.
- **`approval_timeout`** — the user did not respond before the computed
  approval timeout.
- **`approval_unavailable`** — the extension could not render the approval UI
  (no adapter, no active tab, missing `actionUUID`, or non-regular page).
- **`approval_origin_changed`** — the active tab origin changed between
  approval and execution.

Errors include `actionUUID` when available. Batch errors include `aborted`
following existing batch result conventions.

## Security invariants

- **Never bypass approval checks.** All three gated action paths funnel through
  `ensureApprovedAction`; there is no execution shortcut that skips it.
- **Approval state is memory-only.** Pending actions and session grants live in
  the extension background process and are cleared on bridge disconnect,
  extension reload, or session end. They are never written to `localStorage`,
  extension storage, or IndexedDB.
- **The extension is user-controlled.** The approval banner is rendered inside
  the page by the content script, and a malformed response defaults to `deny`.
- **Origin binding is enforced twice.** The origin is captured at prompt time
  and re-verified before execution; a changed origin fails closed with
  `approval_origin_changed`.
- **Session grants are narrowly scoped.** `approve_session` authorizes only
  the same `{ origin, actionType }` for the current connection, limiting the
  risk of over-broad authorization.
- **MCP stays stateless.** The per-invocation MCP process assigns identifiers
  and marks requests; it holds no approval state. Continuity lives in the
  extension and relay.

## Related pages

- [Browser adapter pipeline](../architecture/browser-adapter-pipeline.md)
- [MCP extension flow](../architecture/mcp-extension-flow.md)
- [Data and protocol](../data-and-protocol.md)
- [Security](../security.md)
