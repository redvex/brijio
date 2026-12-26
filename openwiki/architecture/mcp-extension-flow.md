---
type: "Request-flow reference"
title: "MCP ↔ WebSocket ↔ Extension Flow"
description: "End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back, covering envelope construction, relay forwarding, background-controller dispatch, tab targeting, and error propagation."
tags:
  [
    "mcp",
    "websocket",
    "browser-extension",
    "request-flow",
    "tab-targeting",
    "error-propagation",
  ]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-92452913749f06d1d45cbf40
    resource: repo://docs/architecture/decisions/0061-forward-error-codes-through-mcp.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-ac88caafdb9674d72e823a21
    resource: repo://servers/mcp/src/page-context.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# MCP ↔ WebSocket ↔ Extension Flow

This page traces the end-to-end runtime path Brijio uses to move an agent request from the MCP server to a browser tab and back. Each leg of the path is backed by a specific source file; the canonical ones are listed below.

## Canonical source files

- `servers/mcp/src/mcp-server.ts` — registers MCP tools and the `browserInstanceId`/`tabId` inputs.
- `servers/mcp/src/page-reading-tool.ts` — defines `BrijioToolResult`, the shape every tool returns to the agent.
- `servers/mcp/src/page-actions.ts` — tool-wrapper helpers that call the websocket-client request functions.
- `servers/mcp/src/websocket-client.ts` — builds protocol envelopes, authenticates, targets the relay, and parses responses.
- `servers/mcp/src/protocol.ts` — envelope constructors, `BrijioResourceResult`, `parseRouterErrorEnvelope`, and `parseErrorPayload`.
- `servers/websocket/src/server.ts` — the relay: authenticates peers, tracks presence, forwards envelopes, routes responses.
- `packages/shared/src/background-controller.ts` — `BrijioBackgroundController`, which receives envelopes and dispatches to browser adapters.
- `clients/extensions/chrome/src/background.ts` — Chrome adapter wiring and controller instantiation.
- `clients/extensions/safari/src/background.ts` — Safari adapter wiring and controller instantiation.

## Request and response flow

1. **Agent calls an MCP tool.** The tool handler in `mcp-server.ts` logs the call and delegates to a tool module (`read_current_page`, `click_element`, `navigate_to_url`, `perform_batch`, etc.). Most tools accept optional `browserInstanceId` and `tabId` string inputs declared via shared Zod schemas.
2. **Tool wrapper builds a protocol envelope.** Reading and action tools in `page-reading-tool.ts`/`page-actions.ts` call a `request*` helper in `websocket-client.ts`. Each helper generates a request id (`mcp-<ts>-<rand>`) and constructs an envelope with a `create*Envelope` helper from `protocol.ts` (`createGetPageContextEnvelope`, `createClickElementEnvelope`, `createPerformBatchEnvelope`, …).
3. **MCP websocket-client sends to the relay.** `requestBrijio` opens a fresh WebSocket to the relay URL, authenticates with the pairing token, and—once authenticated—sends the request envelope. If `browserInstanceId` or `tabId` is set, `targetEnvelope` merges a `target: { browserInstanceId?, tabId? }` object onto the envelope before sending.
4. **Relay authenticates and forwards.** The WebSocket server (`servers/websocket/src/server.ts`) authenticates each peer against the configured pairing tokens, derives a `scopeKey` from the token, and records `role`/`scopeKey`/`browserInstanceId` on the connection state. Extensions additionally announce browser presence. For MCP messages the relay selects a connected extension via `selectBrowser` (matching `message.target.browserInstanceId` against its presence table, or requiring exactly one online browser when omitted) and forwards the envelope **unchanged**, including the `target` object.
5. **Extension background hands the message to the shared controller.** The extension's background script (`background.ts`) wires platform adapters (page reader, actions, navigation, downloads, approval, tab lister) into a single `BrijioBackgroundController`. The controller's `socket.onmessage` handler routes the parsed envelope to `handleSocketMessage`.
6. **Controller dispatches to adapters.** `handleSocketMessage` extracts `tabId` from `message.target.tabId`, then dispatches by payload type (`isGetPageContextEnvelope`, `isPerformActionEnvelope`, `isNavigateToUrlEnvelope`, `isPerformBatchEnvelope`, `isListTabsEnvelope`, …) to a handler that calls the matching adapter method and serializes the structured result envelope back onto the socket. Reads/navigate/actions pass the parsed numeric `tabId`; presence/list-tabs/open-tab requests do not.
7. **Response returns through the relay.** The controller's response envelope is sent back over the same extension socket. The relay's `routeExtensionResponse` looks up the original request id in its `pendingRequests` map (keyed `scopeKey:requestId`) and forwards the response to the waiting MCP socket.
8. **MCP websocket-client parses the response.** `requestBrijio` first checks for a router-level error envelope via `parseRouterErrorEnvelope`, then runs the tool-specific `parseEnvelope` (e.g. `parsePageContextEnvelope`, `parseBatchResultEnvelope`) to produce a `BrijioResourceResult<T>`. The tool wrapper maps this onto a `BrijioToolResult<T>` and returns it to the agent as MCP content text.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Agent
  participant MCP as MCP Server
  participant Relay as WebSocket Relay
  participant BG as Extension Background
  participant Tab as Browser Tab

  Agent->>MCP: calls MCP tool with tabId
  MCP->>MCP: build envelope via websocket-client
  MCP->>Relay: auth envelope then request envelope with target.tabId
  Relay->>Relay: selectBrowser by target.browserInstanceId
  Relay->>BG: forward envelope unchanged
  BG->>BG: handleSocketMessage extracts tabId
  BG->>Tab: adapter performs tab-level work
  Tab-->>BG: structured result
  BG-->>Relay: response envelope with same id
  Relay-->>MCP: route response via pendingRequests map
  MCP-->>Agent: BrijioToolResult as MCP content text
```

_Caption: One request/response round trip from an MCP tool call to a browser tab and back, threaded through the WebSocket relay._

## Request ID correlation and timeouts

The relay does not generate request ids; it correlates requests purely by the id the MCP client chose. When forwarding an MCP message that has an `id`, `handleMcpMessage` records `pendingRequests.set(pendingRequestKey(scopeKey, message.id), socket)` so the later extension response can be routed back to the originating MCP socket via `routeExtensionResponse`. If the MCP socket closes before the response arrives, `cleanupPendingRequestsForSocket` drops all pending entries for that socket.

On the MCP side, `requestBrijio` enforces a per-call timeout with `setTimeout`. The timeout duration comes from `BRIJIO_REQUEST_TIMEOUT_MS` (falling back to `BROWSERBRIDGE_REQUEST_TIMEOUT_MS`, default 5000ms), parsed in `getPageContextConfigFromEnv`. Approval-gated actions (submit form, download file, fetch resource, and batch requests containing them) use `approvalTimeoutMs` when provided. On timeout the client resolves with `timeoutResponse`; on socket error/early close it resolves with `connectionFailedResponse`; with an empty pairing token it resolves immediately with `authRequiredResponse`. Because each tool call opens and closes its own WebSocket, there is no long-lived MCP-side pending map—correlation is the relay's responsibility.

## Tab targeting

`tabId` threading follows ADR 0062. The MCP server declares an optional `tabId` string input on the relevant tools. Tool wrappers pass it (alongside optional `browserInstanceId`) into the `request*` options, and `targetEnvelope` only adds `target.tabId` to the envelope when it is actually set—so envelopes with no `tabId` stay unchanged for backward compatibility.

The relay forwards `target` opaquely; it never interprets `tabId`. The extension's `BrijioBackgroundController.extractTabId` reads `message.target.tabId`, validates it is a non-empty string, parses it to an integer, and passes that number to the page-reader, action, and navigation adapters. When `tabId` is omitted (or unparseable) the adapters receive `undefined` and fall back to the active-tab behavior implemented in the shared `readActiveTabPage`/`performActiveTabAction` helpers. This means a tool can target a background tab by passing `tabId`, and omitting it preserves the original "operate on the active tab" semantics.

## Error propagation

Brijio carries two distinct error channels end to end, both terminating in a `BrijioToolResult` returned to the agent. Per ADR 0061, the MCP server forwards the _original_ error code and message rather than collapsing them to generic codes.

**Router-level errors** are `{ type: 'error', error: { code, message } }` envelopes produced by the relay itself (e.g. `auth_required`, `auth_failed`, `browser_unavailable`, `ambiguous_browser_target`, `invalid_message`). In `requestBrijio`, `parseRouterErrorEnvelope` is checked _before_ the success-path parser. It forwards any string `code` as-is (defaulting to `invalid_response` only when the envelope structure is malformed), preserving `browsers` lists where present. Only structurally invalid error envelopes fall back to `invalidResponse()`.

**Action-level errors** come from the extension as `{ ok: false, error: { code, message } }` inside a result payload. The relay forwards them unchanged; the MCP-side parser passes them through `parseErrorPayload`, which preserves `stale_context` and `page_navigated` (with their structured `detail`), and for every other code forwards the original string `code` instead of wrapping it as `browser_error`. The `fetch_resource_error` path composes a composite `browser_error` code from the inner error and message.

Both result shapes use `BrijioResourceResult<T>` (and its tool-facing alias `BrijioToolResult<T>`), whose `error.code` is typed as `string` rather than a closed union, so extension- and relay-specific codes (e.g. `not_supported`, `cors_blocked`, `invalid_json`) survive the round trip. Tools surface these errors to the agent as MCP content text; they are not raised as MCP-level `isError` failures.

## Why this exists

Brijio is built around explicit, request-driven browser actions rather than continuous mirroring. Keeping the browser local and the extension reactive, this flow lets an agent target a specific tab and receive structured, code-bearing results without changing the core privacy model or introducing long-lived MCP-side connections.

## Editing guidance

- Adding or changing tool inputs usually requires coordinated edits in `mcp-server.ts` (schema), the tool wrapper, `websocket-client.ts` (options + `targetEnvelope`), and the background controller's `handleSocketMessage` dispatch.
- The relay intentionally treats envelopes as opaque; do not add tab-routing logic to `servers/websocket/src/server.ts`. Tab selection lives in the controller's `extractTabId` and the adapters.
- Extension adapters must stay in sync with the shared adapter interfaces in `background-controller.ts`; a new adapter method must be wired in both `clients/extensions/chrome/src/background.ts` and `clients/extensions/safari/src/background.ts`.
- For background-tab support, a tool must accept `tabId`, thread it through `targetEnvelope`, and ensure its controller handler passes it to the adapter—never assume the active tab.

## Related pages

- [Architecture overview](../architecture.md)
- [Browser adapter pipeline](browser-adapter-pipeline.md)
- [Data and protocol](../data-and-protocol.md)
- [MCP tools and skills](../integrations/mcp-tools-and-skills.md)
- [Action approval](../workflows/action-approval.md)
- [Multi-tab workflow](../workflows/multi-tab.md)
