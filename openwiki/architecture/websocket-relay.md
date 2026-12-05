---
type: Architecture
title: WebSocket Relay
description: The Brijio relay as a transport-only runtime that authenticates clients with pairing tokens, isolates browser presence by scopeKey, routes pending MCP requests to a selected browser, and exposes a health endpoint.
tags: [websocket, relay, authentication, routing, presence, transport, runtime]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-0c22eda9f95dd622fb06ce00
    resource: repo://docs/security/TRUST_BOUNDARIES.md
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# WebSocket Relay

The WebSocket relay (`servers/websocket`) is the runtime bridge between MCP
servers (the `mcp` role) and browser extensions (the `extension` role). It owns
no business logic about page actions: it authenticates connections, tracks
which browsers are online, and routes envelopes between the two sides without
inspecting payload content. This transport-only posture is a deliberate trust
choice documented in [Trust Boundaries](../../docs/security/TRUST_BOUNDARIES.md)
(see the MCP Server ↔ Relay and Relay ↔ Browser Extension boundaries) and is
summarized in [Security and Trust Model](../security.md).

The relay is created by `createWebSocketServer` in
`servers/websocket/src/server.ts`, which stands up a Node `http.Server` with a
`ws` `WebSocketServer` attached to it and returns a `BrijioWebSocketServer`
handle (URL, `getStatus()`, `close()`). The process entrypoint in
`servers/websocket/src/index.ts` reads `WEBSOCKET_HOST` / `WEBSOCKET_PORT` and
starts it.

## Connection lifecycle

Every new socket starts unauthenticated. The server keeps a per-socket
`ConnectionState` of `{ role, scopeKey, browserInstanceId }`, all initially
`undefined`. Until `scopeKey` is set, incoming frames are treated as
authentication attempts.

```mermaid
sequenceDiagram
    participant Ext as Extension
    participant R as Relay
    participant Mcp as MCP Server
    Note over Ext,R: unauthenticated socket
    Ext->>R: auth { role: extension, token }
    R->>R: validate token, scopeKey = sha256(token)
    R-->>Ext: auth_success
    R-->>Ext: browser_presence_request
    Ext->>R: browser_presence_announce
    Note over R: store PresenceRecord[scopeKey:browserInstanceId]
    Mcp->>R: auth { role: mcp, token }
    R-->>Mcp: auth_success
    Mcp->>R: get_page_context (id, target.browserInstanceId?)
    R->>R: selectBrowser(presence)
    Note over R: pendingRequests[scopeKey:id] = mcpSocket
    R->>Ext: forward get_page_context
    Ext-->>R: page_context_response (id)
    R->>R: routeExtensionResponse: pendingRequests[scopeKey:id]
    R-->>Mcp: page_context_response
```

Above: auth → presence announcement → request routing for an MCP request. The
same token must be used on both sides for the request to be routable, because
the scopeKey is derived from the token.

## Authentication and scopeKey

Before a client is authenticated, the only acceptable payload is an auth
payload. `isAuthPayload` (in `packages/shared/src/protocol.ts`) requires
`{ type: 'auth', role: 'extension' | 'mcp', token: string }`. Anything else
arriving on an unauthenticated socket is rejected with an `auth_required`
error ("Authenticate before sending Brijio messages.").

The accepted token set is built by `getPairingTokens`:

- the primary token comes from `options.pairingToken`, falling back to
  `process.env.BRIJIO_PAIRING_TOKEN`, then the legacy `process.env.BRIJIO_TOKEN`;
- if no token is configured the server refuses to start, throwing
  "BRIJIO_PAIRING_TOKEN must be configured.";
- any tokens in `options.additionalPairingTokens` are added to the set.

A token that is not in the set yields an `auth_failed` error. On success the
relay records `state.role` and computes `state.scopeKey = createScopeKey(token)`,
a SHA-256 hex digest of the token (`servers/websocket/src/protocol.ts`). It
sends back `auth_success` and, for `extension` clients, immediately follows up
with a `browser_presence_request` so the extension can announce its browser.

Because the scopeKey is a deterministic hash of the token, **clients sharing a
pairing token share a scope**. Presence lookups and request routing are both
scoped by `scopeKey`, so two MCP servers using different tokens cannot reach
each other's browsers.

## Roles and message dispatch

Once authenticated, `handleAuthenticatedMessage` branches on `state.role`:

- `extension` → `handleExtensionMessage`
- `mcp` → `handleMcpMessage`

The relay never reads or validates the _contents_ of action payloads. It only
classifies payloads by `type` to decide routing (presence announce, keepalive,
list_browsers, response with `id`) and otherwise forwards the envelope
verbatim.

## Presence tracking

Extensions announce browsers with a `browser_presence_announce` payload
(`BrowserPresenceAnnouncePayload`, which extends `BrowserPresence`). The relay
stores a `PresenceRecord` per `presenceKey = `${scopeKey}:${browserInstanceId}`in an in-memory`presence`map.`upsertPresence`preserves the original`connectedAt`on re-announce and refreshes`lastSeenAt`(via the injectable`now`clock), along with`label`, `browserName`, `profileName`, and
`capabilities`.

Presence is **runtime-only**. There is no persistence: on `socket.on('close')`
the relay deletes the record keyed by the socket's `scopeKey:browserInstanceId`
and runs `cleanupPendingRequestsForSocket` to drop any pending-request entries
that pointed at that socket. A disconnected browser therefore disappears from
`list_browsers` and health output immediately, and any in-flight request it
owned simply stops being routable.

## MCP request routing and browser selection

`handleMcpMessage` handles three cases:

1. **`list_browsers`** — answered directly from the presence table. The relay
   builds a `browser_list` response containing only browsers in the caller's
   `scopeKey` whose sockets are still `OPEN`. No extension round-trip occurs.
2. **`list_tabs`** — logged, then falls through to normal forwarding.
3. **Everything else** — forwarded to a selected browser.

For forwarding, `selectBrowser` resolves a target from the in-scope presence
records:

- an explicit `message.target.browserInstanceId` must match a connected
  browser in scope, else `browser_unavailable` ("No matching Brijio browser is
  online.");
- with no explicit target and zero browsers online, `browser_unavailable`
  ("No Brijio browser is online.");
- with no explicit target and more than one browser online,
  `ambiguous_browser_target` ("Multiple Brijio browsers are online. Specify
  browserInstanceId."), whose error payload includes the candidate `browsers`
  list so the caller can disambiguate;
- exactly one browser online with no explicit target is routed automatically.

For any forwarded message that carries an `id`, the relay records a pending
request: `pendingRequestKey = `${scopeKey}:${requestId}` → the requesting MCP
socket. The envelope is then sent to the selected browser's socket unchanged.

### Response routing

When an extension sends a message with an `id`, `routeExtensionResponse`
builds the same `scopeKey:requestId` key, looks it up in `pendingRequests`,
deletes the entry, and forwards the envelope back to the original MCP socket.
This is how a `page_context`/`page_content`/`tab_list_response` reaches the
requester. If no pending entry matches, the message is treated as invalid
(extension messages must announce presence or respond to a pending request)
and the socket gets an `invalid_message` error.

## Keepalive

Extensions send `extension_keepalive` payloads to keep the WebSocket alive.
`isKeepalivePayload` detects them and the relay silently accepts them — no
error, no forwarding, no state change. This is purely liveness traffic; it
does not refresh presence (`lastSeenAt` is updated only by presence
announcements).

## Health endpoint

The same HTTP server that hosts the WebSocket listener serves `GET /health`.
`handleHealthRequest` returns `WebSocketHealthStatus`:

```json
{
  "status": "ok",
  "version": "<package version>",
  "uptimeSeconds": <int>,
  "extensions": {
    "count": <n>,
    "browsers": [{ "browserInstanceId": "...", "label": "..." }]
  }
}
```

`getStatus` derives `count` and `browsers` from the presence map, filtered to
sockets whose `readyState === OPEN`. All other HTTP paths return 404. The
health endpoint is unauthenticated; it exposes only browser labels and counts,
not tokens or scope keys.

## Transport-only invariant

The relay classifies payloads only enough to route them. It does not parse,
validate, or act on action payloads (clicks, form fills, screenshots, uploads,
downloads, fetch). Per [Trust Boundaries](../../docs/security/TRUST_BOUNDARIES.md),
the MCP↔Relay and Relay↔Extension boundaries are authenticated but the relay
"does not need to inspect message payloads," and the relay↔extension boundary
is explicitly treated as transport, not a data processor. Adding payload-level
logic to the relay would expand the trust placed in it and should be weighed
against that guiding rule.

## Configuration and operation

| Concern               | Source                                                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Primary pairing token | `options.pairingToken`, else `BRIJIO_PAIRING_TOKEN`, else legacy `BRIJIO_TOKEN`                                                     |
| Additional tokens     | `options.additionalPairingTokens`                                                                                                   |
| Bind host / port      | `options.host` (default `0.0.0.0`), `options.port` (default `8787`); in the process entrypoint, `WEBSOCKET_HOST` / `WEBSOCKET_PORT` |
| Health path           | `GET /health` on the same listener                                                                                                  |
| Clock                 | `options.now` (injected for deterministic `connectedAt`/`lastSeenAt` in tests)                                                      |

If no pairing token is configured, `createWebSocketServer` throws and the
process exits, so a token-less relay never accepts connections.

## Tests

`servers/websocket/src/server.test.ts` exercises the full behavior over real
`ws` connections against an in-process server (random port, fixed `now`):
pre-auth rejection (`auth_required`), bad-token rejection (`auth_failed`), the
`auth_success` + `browser_presence_request` handshake, scopeKey isolation
(listing only same-token browsers), default/ambiguous/explicit `selectBrowser`
paths with their error codes, request forwarding, response routing back to the
MCP socket, silent keepalive acceptance, and presence removal on disconnect.
`servers/websocket/src/protocol.test.ts` covers `createScopeKey` and the
shared payload/envelope helpers the relay depends on.
