---
type: "Reference"
title: "MCP ↔ WebSocket ↔ Extension Flow"
description: "End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back. Covers request routing, tabId threading, active-tab fallback, platform adapter differences, and editing guidance."
tags: ["mcp", "websocket", "extension", "tab-targeting", "request-flow"]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-dacf7bd89f09b6d1db0c5fa2
    resource: repo://clients/extensions/chrome/manifest.json
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-918a0bd56842e75b089b67a5
    resource: repo://clients/extensions/safari/manifest.json
  - id: openwiki-source-70dd1b5e429044bdf703d26f
    resource: repo://clients/extensions/safari/src/background-entry.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# MCP ↔ WebSocket ↔ Extension Flow

This page traces the runtime path Brijio uses to move an agent request from the
MCP server, through the WebSocket relay, into a browser extension tab, and
back. It covers the canonical source files, the request/response routing, the
per-call `tabId` targeting with active-tab fallback, the intentional Chrome vs
Safari platform differences, and the editing invariants that span the
protocol, relay, MCP, and adapter layers.

## Canonical source files

- `servers/mcp/src/mcp-server.ts` — MCP tool registration and input schemas
- `servers/mcp/src/page-actions.ts` — MCP-side action helpers that thread `tabId` into requests
- `servers/mcp/src/websocket-client.ts` — per-request WebSocket client that builds and targets the protocol envelope
- `servers/websocket/src/server.ts` — relay that authenticates, routes by `scopeKey`, and correlates responses via `pendingRequests`
- `packages/shared/src/background-controller.ts` — extension-side `BrijioBackgroundController` that dispatches envelopes to adapters
- `packages/shared/src/page-reader.ts` — shared active-tab read/action/batch helpers with the `tabId` fallback
- `clients/extensions/chrome/src/background.ts` — Chrome (MV3) adapter wiring
- `clients/extensions/safari/src/background.ts` and `clients/extensions/safari/src/background-entry.ts` — Safari (MV2) adapter wiring

## Request and response path

```mermaid
sequenceDiagram
    participant Agent
    participant Tool as MCP Tool
    participant WSClient as websocket-client
    participant Relay as WebSocket Relay
    participant Ctrl as Background Controller
    participant Reader as page-reader
    participant Tab as Browser Tab

    Agent->>Tool: call tool with optional tabId and browserInstanceId
    Tool->>WSClient: request via requestBrijio
    WSClient->>Relay: open socket and send auth envelope
    Relay->>WSClient: auth_success
    WSClient->>Relay: send targeted request envelope
    Relay->>Relay: selectBrowser and register pendingRequest
    Relay->>Ctrl: forward full message envelope
    Ctrl->>Ctrl: extractTabId from message target
    alt tabId present
        Ctrl->>Reader: handler with numeric tabId
        Reader->>Tab: inject content.js then message the tab
    else tabId absent
        Ctrl->>Reader: handler with undefined tabId
        Reader->>Tab: query active tab then message it
    end
    Tab->>Reader: content or action result
    Reader->>Ctrl: structured result
    Ctrl->>Relay: response envelope with same request id
    Relay->>Relay: routeExtensionResponse by scopeKey and id
    Relay->>WSClient: forward response envelope
    WSClient->>Tool: parse envelope and resolve promise
    Tool->>Agent: JSON result
```

The diagram above shows the end-to-end path. Each stage is described in detail
below.

## MCP tool layer

`createBrijioMcpServer` registers every browser-facing tool with the MCP SDK
and gives each tool a shared, optional input shape: `browserInstanceId`
(targets a specific connected browser) and `tabId` (targets a specific tab
within that browser). Both are declared as optional `z.string()` inputs
([repo://servers/mcp/src/mcp-server.ts#L57-L62](../../servers/mcp/src/mcp-server.ts#L57-L62)).

Most page-interaction tools accept `tabId` — `read_current_page`,
`click_element`, `fill_input`, `fill_editable`, `set_checked`,
`select_options`, `upload_file`, `submit_form`, `navigate_to_url`,
`perform_batch`, `download_status`, `download_file`, `fetch_resource`, and
`capture_screenshot` all expose it in their `inputSchema`. A few tools that
create or enumerate targets intentionally do not take `tabId`:

- `open_tab` only takes `url` and `browserInstanceId`, because it opens a new
  tab and returns the new `tabId` for subsequent targeting
  ([repo://servers/mcp/src/mcp-server.ts#L562-L573](../../servers/mcp/src/mcp-server.ts#L562-L573)).
- `list_browsers` takes neither (it queries the relay's presence table).
- `list_tabs` takes `browserInstanceId` and `tabId` in its schema, but tab
  listing is handled by the extension's `tabLister`, not by per-tab targeting.

Each tool handler delegates to an MCP-side helper in `page-actions.ts` (or
`page-context.ts` for reads). These helpers accept `browserInstanceId` and
`tabId`, fall back to `config.defaultBrowserInstanceId` /
`config.defaultTabId` when omitted, and forward the resolved values into a
`request*` function from `websocket-client.ts`
([repo://servers/mcp/src/page-actions.ts#L104-L121](../../servers/mcp/src/page-actions.ts#L104-L121)).

## WebSocket client: per-request connections and targeting

`requestBrijio` in `websocket-client.ts` is the single chokepoint for every
request. For each call it opens a **fresh WebSocket** to the relay, performs
a one-shot auth handshake, sends the targeted request, waits for the matching
response, and closes the socket. There is no persistent MCP-to-relay
connection; each tool call is independent
([repo://servers/mcp/src/websocket-client.ts#L698-L803](../../servers/mcp/src/websocket-client.ts#L698-L803)).

The handshake is:

1. On `open`, send a `createAuthEnvelope(pairingToken)`.
2. The first message expected is `auth_success`; anything else fails the
   request.
3. Once authenticated, send the actual request envelope via `targetEnvelope`,
   which adds a `target` object carrying `browserInstanceId` and/or `tabId`
   only when either is present. When both are absent the bare envelope is sent
   unchanged ([repo://servers/mcp/src/websocket-client.ts#L805-L836](../../servers/mcp/src/websocket-client.ts#L805-L836)).
4. Each response message is parsed. Router errors settle immediately; the
   expected result type is matched by `requestId`; `ignored` envelopes are
   skipped until the matching one arrives.

A timeout (`timeoutMs`, or `approvalTimeoutMs` for approval-gated actions such
as `submit_form`, `download_file`, and `fetch_resource`) resolves the promise
with a `timeoutResponse` if no matching reply arrives. Request IDs are
generated as `mcp-<timestamp>-<random>` so the relay can correlate them
([repo://servers/mcp/src/websocket-client.ts#L856-L858](../../servers/mcp/src/websocket-client.ts#L856-L858)).

## WebSocket relay: authentication, scope, and routing

`createWebSocketServer` (`servers/websocket/src/server.ts`) is the relay. Two
roles connect: `mcp` (the MCP websocket-client) and `extension` (the browser
background controller). Both authenticate with the same pairing token.

Authentication establishes a **scopeKey** — `sha256(pairingToken)` — which is
the tenant boundary: an MCP client can only reach extensions that paired with
the same token. The scope key is computed identically on both sides
([repo://servers/websocket/src/protocol.ts#L16-L18](../../servers/websocket/src/protocol.ts#L16-L18)).

After a client authenticates, the relay stores `role` and `scopeKey` on the
connection state. If the role is `extension`, the relay immediately requests a
`browser_presence_announce`, and the controller responds with its
`browserInstanceId`, label, browser name, profile name, and capabilities. The
relay records this in a `presence` map keyed by
`${scopeKey}:${browserInstanceId}`
([repo://servers/websocket/src/server.ts#L164-L200](../../servers/websocket/src/server.ts#L164-L200)).

### MCP request routing

`handleMcpMessage` handles messages from the `mcp` role
([repo://servers/websocket/src/server.ts#L334-L392](../../servers/websocket/src/server.ts#L334-L392)):

- `list_browsers` is answered **directly** from the presence table for the
  caller's scope — it never reaches the extension.
- Everything else calls `selectBrowser`, which picks the target extension:
  - If `message.target?.browserInstanceId` is set, it must match a present,
    open extension socket in scope, else `browser_unavailable`.
  - If omitted and exactly one browser is online, it is selected.
  - If zero are online, `browser_unavailable`; if more than one,
    `ambiguous_browser_target`.
- If the message has an `id`, the relay records
  `pendingRequests.set(${scopeKey}:${id}, mcpSocket)` so the eventual
  response can be routed back, then forwards the **full, unmodified message
  envelope** (including its `target`) to the selected extension socket.

### Extension response routing

When the extension replies, `handleExtensionMessage` distinguishes presence
announces and keepalives from responses. For a response, `routeExtensionResponse`
looks up `pendingRequests.get(${scopeKey}:${message.id})`; if found it deletes
the entry and forwards the message back to the original MCP socket
([repo://servers/websocket/src/server.ts#L286-L307](../../servers/websocket/src/server.ts#L286-L307)).

This `scopeKey` + `requestId` correlation is what lets many concurrent
one-shot MCP connections share one relay and one extension session without
ambiguity. When a socket closes, `cleanupPendingRequestsForSocket` removes
any pending entries owned by it, and the extension's presence record is
deleted ([repo://servers/websocket/src/server.ts#L128-L139](../../servers/websocket/src/server.ts#L128-L139)).

> Note: the relay forwards `target.tabId` through to the extension verbatim
> but does not itself interpret it — tab targeting is resolved entirely on
> the extension side. The relay only uses `target.browserInstanceId` for
> browser selection.

## Extension background controller

The extension keeps a **single persistent** WebSocket to the relay (with
keepalive and reconnect backoff). `BrijioBackgroundController` in
`packages/shared/src/background-controller.ts` is the same class used by both
Chrome and Safari; platform differences live only in the adapters passed to
its constructor.

`handleSocketMessage` parses each inbound envelope and dispatches by payload
type. The first thing it does is `extractTabId(message)`, which reads
`message.target.tabId` (a string placed by the MCP websocket-client) and
parses it to a number with `Number.parseInt`, returning `undefined` when
absent or non-numeric
([repo://packages/shared/src/background-controller.ts#L1783-L1800](../../packages/shared/src/background-controller.ts#L1783-L1800)).

That numeric `tabId` is threaded into the handlers that operate on page state:

- `handlePageContextRequest(id, tabId)` and `handlePageContentRequest(id, index, tabId)`
- `handlePerformActionRequest(id, action, pageContextId, visibleContextId, tabId)`
- `handlePerformBatchRequest(id, payload, tabId)`
- `handleNavigateToUrlRequest(id, url, tabId)`

Handlers that target the browser rather than a specific tab intentionally do
**not** receive `tabId`:

- `handleListTabsRequest(id)` — lists all tabs via `tabLister`.
- `handleOpenTabRequest(id, url)` — opens a new tab via `pageOpenTab`.
- `handleDownloadStatusRequest(id, ids)`, `handleDownloadFileRequest(...)`,
  `handleFetchResourceRequest(...)` — these operate on browser session state
  rather than a page, so `tabId` is not threaded through.
- `handleScreenshotRequest(id)` — captures the active visible tab.

Each handler calls the matching adapter, builds a response envelope with the
same `requestId`, and sends it back over the controller's socket. The relay's
`routeExtensionResponse` then delivers it to the waiting MCP socket.

## Per-call tabId targeting and the active-tab fallback

The invariant the system preserves is that **there is no hidden session-level
selected-tab state**. Targeting is per-call: each request envelope carries its
own `target.tabId`, and the extension resolves it independently. The
controller never remembers a "current tab" between requests, so two concurrent
tool calls can safely target different tabs.

The shared resolution logic lives in `packages/shared/src/page-reader.ts`.
`readActiveTabPage`, `performActiveTabAction`, and `performActiveTabBatch`
each accept an optional numeric `tabId`
([repo://packages/shared/src/page-reader.ts#L113-L147](../../packages/shared/src/page-reader.ts#L113-L147)):

- When `tabId` is provided, it is used **directly** as the target tab ID
  (`resolvedTabId = tabId`). No active-tab query is performed, so a background
  tab can be read or acted on without bringing it to the foreground.
- When `tabId` is `undefined`, the helper falls back to
  `tabs.query({ active: true, currentWindow: true })` and uses the first
  result, erroring with `no_active_tab` if none exists. It also validates the
  URL with `isRegularPageUrl`, returning `unsupported_page` for non-HTTP(S)
  tabs.

In both paths the helper injects the content script (`scripting.executeScript`
for `content.js`, per ADR 0043's idempotent re-injection), shows the tab
indicator, then `tabs.sendMessage(resolvedTabId, message)` and awaits the
content-script response. Batch actions use `sendMessageWithTimeout` and fall
back to a single-action loop if the content script returns an unexpected
response type ([repo://packages/shared/src/page-reader.ts#L335-L567](../../packages/shared/src/page-reader.ts#L335-L567)).

Because the fallback is per-call and stateless, omitting `tabId` always means
"the active tab right now" — it never implicitly continues targeting a tab a
previous call selected. Workflows that want a stable target must pass the same
`tabId` on every call (see [Multi-tab workflow](../workflows/multi-tab.md)).

## Chrome and Safari adapter differences

Both extensions instantiate the shared `BrijioBackgroundController` with
platform-specific adapters. The intentional differences, recorded in ADR 0019
and ADR 0051, are:

| Concern              | Chrome                                                                       | Safari                                                                                                |
| -------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Manifest             | MV3, `background.service_worker` module                                      | MV2, `background.scripts`, `persistent: false`                                                        |
| API namespace        | `chrome.*`                                                                   | `browser.*`                                                                                           |
| Badge                | Full color via `chrome.action.setBadgeBackgroundColor` / `setBadgeTextColor` | Text-only; `SafariActionBadge` makes color calls no-ops                                               |
| WebSocket            | `DomWebSocketAdapter` wrapping the DOM `WebSocket`                           | `SafariWebSocketConnection` with an explicit `connect()` call                                         |
| Downloads            | `chrome.downloads.search`/`download` for status and downloads                | Fire-and-forget via `tabs.create`; `downloadStatus` returns `not_supported`                           |
| Connection lifecycle | Reconnect driven by the shared controller                                    | `background-entry.ts` also persists a `desiredConnectionState` and reconnects on `brijio_page_active` |

Manifest evidence:
Chrome MV3 service worker
([repo://clients/extensions/chrome/manifest.json#L2-L8](../../clients/extensions/chrome/manifest.json#L2-L8));
Safari MV2 non-persistent background
([repo://clients/extensions/safari/manifest.json#L2-L9](../../clients/extensions/safari/manifest.json#L2-L9)).

Despite these differences, the **page-interaction path is shared**. Both
Chrome and Safari build `pageActions` that call
`sharedPerformActiveTabAction`, a shared `pageBatch` that calls
`sharedPerformActiveTabBatch`, and a `pageReader` that calls
`sharedReadActiveTabPage`, all from `packages/shared/src/page-reader.ts`. Both
pass `tabId` through, so per-call targeting works identically on either
browser. The screenshot adapter on both platforms uses
`tabs.captureVisibleTab` and therefore targets the active visible tab rather
than a `tabId`
([repo://clients/extensions/chrome/src/background.ts#L527-L562](../../clients/extensions/chrome/src/background.ts#L527-L562))
([repo://clients/extensions/safari/src/background-entry.ts#L165-L200](../../clients/extensions/safari/src/background-entry.ts#L165-L200)).

A subtle Safari-specific detail: `SafariPageReaderAdapter` wires an
`onCatchPermissionCheck: hasRegularPageAccess` into its `ActiveTabDeps`,
whereas the Chrome `chromeDeps` does not, because Safari gates regular-page
access differently.

## Why this exists

Brijio is designed around explicit requests rather than continuous browser
mirroring. This flow keeps the browser local, keeps the extension reactive,
and lets an agent target a specific tab without changing the core privacy
model: every request is scoped by the pairing token, routed to one extension,
and resolved against one tab chosen per call.

## What to watch for when editing this area

- **Tool input changes touch two layers together.** Adding or changing a tool
  input usually requires updates in `servers/mcp/src/protocol.ts` (the
  envelope builder and parser for that request type) and
  `packages/shared/src/background-controller.ts` (the dispatch handler and
  adapter interface that consume the envelope) together. The MCP
  websocket-client builds the envelope from `servers/mcp/src/protocol.ts`,
  and the controller recognizes and routes it via the shared protocol's
  `is*Envelope` guards — both must agree on the payload shape, or the
  controller silently drops the message.
- **Keep `tabId` threading complete.** A tool that should work on a background
  tab must accept `tabId`, pass it through `page-actions.ts` into the
  websocket-client request options, and have the controller extract and
  forward it to a `tabId`-accepting handler and adapter. The screenshot,
  download, and fetch tools deliberately stop at the active tab / browser
  level — extend `tabId` only when the behavior should be per-tab.
- **Extension adapters must stay in sync with the shared page-reader.**
  `readActiveTabPage`/`performActiveTabAction`/`performActiveTabBatch` define
  the `tabId`-or-active-tab contract; adapters must pass `tabId` through and
  must not reintroduce a hidden selected-tab state.
- **Approval-gated actions** (`submit_form`, `download_file`, `fetch_resource`)
  use `approvalTimeoutMs` instead of `timeoutMs` on the MCP side and run
  through `ensureApprovedAction` in the controller. See
  [Action approval](../workflows/action-approval.md).
- **Routing is keyed by `scopeKey` and `requestId`.** Any change to how IDs
  are generated (MCP side) or matched (relay `pendingRequests`) must keep
  them in sync, or responses will be dropped as unmatched.

## Related docs

- [Architecture overview](../architecture.md)
- [Data and protocol](../data-and-protocol.md)
- [Security](../security.md)
- [Multi-tab workflow](../workflows/multi-tab.md)
- [Action approval](../workflows/action-approval.md)
- ADR 0062: Thread tabId through the action stack (`docs/architecture/decisions/0062-thread-tabid-through-action-stack.md`)
