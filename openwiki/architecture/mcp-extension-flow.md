---
type: "Architecture"
title: "MCP ↔ WebSocket ↔ Extension Flow"
description: "End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back, including tabId threading, active-tab fallback, and editing guidance."
tags: ["mcp", "websocket", "extension", "request-flow", "tab-targeting"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# MCP ↔ WebSocket ↔ Extension Flow

This page describes the runtime path Brijio uses to move an agent request from
the MCP server to a browser tab and back. It covers the canonical source files,
the end-to-end control flow, how `tabId` is threaded through the stack with an
active-tab fallback, and the invariants to preserve when editing this area.

## Canonical source files

- `servers/mcp/src/mcp-server.ts` — MCP tool registration, shared `tabId`/`browserInstanceId` input schemas.
- `servers/mcp/src/protocol.ts` — envelope shape (`WebSocketEnvelope`, `target`).
- `servers/mcp/src/page-actions.ts` — action functions that pass `tabId` into the WebSocket client.
- `servers/mcp/src/websocket-client.ts` — per-request WebSocket transport, `targetEnvelope`, envelope parse/validate.
- `servers/websocket/src/server.ts` — relay: auth, presence, request routing by `scopeKey`/`browserInstanceId`.
- `packages/shared/src/background-controller.ts` — `BrijioBackgroundController`: dispatch by envelope type, `extractTabId`.
- `packages/shared/src/page-reader.ts` — shared `readActiveTabPage` / `performActiveTabAction` / `performActiveTabBatch` with tabId-or-active-tab resolution.
- `clients/extensions/chrome/src/background.ts` — Chrome adapter: `ActiveTabDeps`, `navigateActiveTabToUrl`, `pageReader`/`pageActions`/`pageNavigation` wiring, `BrijioBackgroundController` construction.
- `clients/extensions/safari/src/background.ts` — Safari adapter over the `browser.*` namespace.

The MCP-side tool wrappers (e.g. `page-reading-tool.ts`, `click-element-tool.ts`,
`form-action-tools.ts`, `navigate-to-url-tool.ts`, `batch-tool.ts`) normalize
`tabId` from tool input and forward it into `page-actions.ts` / `page-context.ts`.

## Request flow

1. An agent calls an MCP tool registered in `mcp-server.ts`. Every tool input
   schema declares an optional `tabId` (and `browserInstanceId`) so the agent
   can target a specific tab on each call.
2. The tool wrapper normalizes the input and calls the matching action in
   `page-actions.ts` (or `page-context.ts`), passing `tabId` through.
3. `page-actions.ts` delegates to a `request*` function in
   `websocket-client.ts`, which opens a one-shot WebSocket connection to the
   relay, authenticates with the pairing token, and sends the request envelope.
   When `tabId` or `browserInstanceId` is present, `websocket-client.ts` adds a
   `target: { browserInstanceId?, tabId? }` field to the envelope via
   `targetEnvelope`; otherwise the envelope carries no `target`.
4. The WebSocket relay (`servers/websocket/src/server.ts`) authenticates the
   socket by pairing token, derives a `scopeKey`, and selects a connected
   extension by `browserInstanceId` from its presence map. It stores the MCP
   socket as a pending request keyed by `scopeKey` + message id, then forwards
   the full envelope (including `target`) to the selected extension socket.
5. The extension background layer (`BrijioBackgroundController.handleSocketMessage`)
   receives the envelope, calls `extractTabId(message)` to read
   `message.target?.tabId`, and dispatches to the matching handler by payload
   type (page context, page content, action, batch, navigation, open tab,
   screenshot, downloads, fetch, list tabs).
6. Each handler calls the corresponding adapter method (`pageReader`,
   `pageActions`, `pageBatch`, `pageNavigation`, ...), passing `tabId` through.
   In the Chrome and Safari adapters these resolve to the shared
   `readActiveTabPage` / `performActiveTabAction` / `performActiveTabBatch` /
   `navigateActiveTabToUrl` helpers, which prefer the provided `tabId` and fall
   back to the active tab when it is absent.
7. The shared helpers inject the content script (`content.js`) into the
   resolved tab, send a `show_brijio_tab_indicator` notice, then send the
   structured content/action message and await the content-script response.
8. The response is serialized back through `BrijioBackgroundController` to the
   extension socket, relayed by the WebSocket server to the pending MCP socket,
   parsed and validated by `websocket-client.ts`, and returned to the agent as
   the MCP tool result.

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant MCP as MCP Server
    participant WS as WebSocket Relay
    participant BG as Extension Background Controller
    participant Helper as Shared Page Reader/Action Helper
    participant CS as Content Script (Tab)

    Agent->>MCP: call tool with optional tabId
    MCP->>WS: auth + request envelope with target.tabId
    WS->>WS: select extension by browserInstanceId
    WS->>BG: forward full envelope
    BG->>BG: extractTabId(message)
    BG->>Helper: handler(tabId) via adapter
    alt tabId present
        Helper->>Helper: use provided tabId
    else tabId absent
        Helper->>Helper: query active tab fallback
    end
    Helper->>CS: inject content.js + sendMessage(tabId, request)
    CS->>Helper: structured response
    Helper->>BG: PageReadResult / PageActionResult
    BG->>WS: response envelope
    WS->>MCP: routed to pending socket
    MCP->>Agent: tool result (JSON)
```

Caption: a single request/response from agent tool call through the WebSocket
relay and extension background controller to the targeted browser tab and back.

## tabId threading and the active-tab fallback

`tabId` is per-call and stateless, mirroring how `browserInstanceId` already
worked for multi-browser targeting. The threading has three layers:

- **MCP layer.** Every tool registered in `mcp-server.ts` shares a
  `tabIdInput` (`z.string().optional()`) and a `browserInstanceIdInput`. Tool
  wrappers extract `tabId` from the normalized input and pass it to the
  `request*` functions in `websocket-client.ts`. `websocket-client.ts` threads
  `tabId` (and `browserInstanceId`) through `PageContextRequestOptions` and the
  other `*RequestOptions` interfaces, and `targetEnvelope` copies them into
  `envelope.target` only when present.

- **Extension layer.** `BrijioBackgroundController.handleSocketMessage` calls
  `extractTabId(message)`, which reads `message.target.tabId` as a string and
  parses it to a safe integer. The resulting numeric `tabId` is forwarded to
  every handler (`handlePageContextRequest`, `handlePageContentRequest`,
  `handlePerformActionRequest`, `handlePerformBatchRequest`,
  `handleNavigateToUrlRequest`, ...), which pass it to the adapter methods.

- **Adapter/helper layer.** The shared `readActiveTabPage`,
  `performActiveTabAction`, `performActiveTabBatch`, and
  `navigateActiveTabToUrl` (the latter in the Chrome background script) each
  accept an optional `tabId`. When `tabId` is provided they use it directly;
  when it is omitted they query `{ active: true, currentWindow: true }` and use
  the foreground tab. Before messaging the content script they inject
  `content.js` (per ADR 0043) and send a `show_brijio_tab_indicator` notice so
  the user can see which tab is being controlled.

When `tabId` is omitted the whole path remains backward compatible: the
envelope carries no `target`, `extractTabId` returns `undefined`, and the
helpers fall back to the active tab. This keeps older agents working without
changes. See [Page Context and Stale IDs](../concepts/page-context-and-stale-ids.md)
for how `pageContextId`/`visibleContextId` guard the staleness of those reads
and actions, and [Multi-tab workflow](../workflows/multi-tab.md) for how an
agent combines `list_tabs` with per-call `tabId`.

## Relay responsibilities

The WebSocket server (`servers/websocket/src/server.ts`) is a thin, stateful
relay, not a request processor:

- It authenticates each socket with a pairing token and derives a `scopeKey`
  so an MCP client and an extension paired with the same token share a scope.
- Extensions announce browser presence (`browser_presence_announce`); the
  server keeps a presence map keyed by `scopeKey` + `browserInstanceId` and
  exposes `/health` with the connected browsers.
- For MCP messages it selects an extension by `message.target.browserInstanceId`
  (or the single/first record when unset), records the MCP socket as a pending
  request keyed by `scopeKey` + message id, and forwards the envelope
  unchanged. Extension responses are routed back to the pending MCP socket by
  id. The relay does not interpret `tabId`; it forwards the whole envelope.

## Editing invariants

- **Tool input changes touch `protocol.ts` and the controller together.** A
  change to tool inputs usually requires coordinated updates in
  `servers/mcp/src/protocol.ts` (envelope shape, `target`, parse/validate) and
  the shared `BrijioBackgroundController` dispatch plus adapter interfaces.
- **Adapters must stay in sync with shared page-reader behavior.** Chrome and
  Safari adapters delegate to the shared `readActiveTabPage` /
  `performActiveTabAction` helpers; their adapter interfaces
  (`PageReaderAdapter`, `PageActionAdapter`, `PageBatchAdapter`,
  `PageNavigationAdapter`) must keep accepting and forwarding `tabId`.
- **Background-tab tools must accept `tabId`.** Any tool that should work
  against a background tab must accept `tabId` and must not assume the active
  tab. The shared helpers only fall back to the active tab when `tabId` is
  absent; callers that need a specific tab should pass it explicitly.
- **Keep the relay opaque to `tabId`.** The relay forwards the full envelope;
  do not add `tabId`-specific logic there.

## Why this exists

Brijio is designed around explicit requests rather than continuous browser
mirroring. This flow keeps the browser local, keeps the extension reactive, and
makes it possible to target a specific tab without changing the core privacy
model. See the [overview](overview.md) for where this path fits in the wider
architecture and [WebSocket relay](websocket-relay.md) for the relay's
connection, auth, and presence lifecycle.

## Related decisions

- ADR 0060 — explicit tab listing and selection (the `list_tabs` tool and
  per-call `tabId` targeting).
- ADR 0062 — thread `tabId` through the entire action stack (the extension
  layer change that made `tabId` effective end-to-end).
