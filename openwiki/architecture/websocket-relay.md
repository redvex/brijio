---
type: architecture
title: WebSocket Relay
description: Internals of the WebSocket relay (servers/websocket) that authenticates extension and MCP clients with a shared pairing token, derives a per-token scopeKey, tracks runtime browser presence, and routes MCP requests to extensions.
tags: [websocket, relay, authentication, presence, routing, mcp, extension]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-48524485166ed3cd7c7732bd
    resource: repo://servers/websocket/src/index.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# WebSocket Relay

The WebSocket relay (`servers/websocket`) is a state-light, runtime-only message
broker between **MCP clients** and **browser extensions**. It does not persist
state: presence and pending-request correlation live entirely in process memory
and disappear when a socket closes. Clients authenticate with a shared pairing
token; the token is hashed into a **scopeKey** that isolates every client that
authenticated with the same token into one visibility scope.

The relay's role in the wider system is described in
[Overview](overview.md) and [MCP Extension Flow](mcp-extension-flow.md). The
on-wire envelope shapes it speaks are defined in the shared package and
documented in [Protocol and Data](../concepts/protocol-and-data.md); the pairing
token is a deployment secret covered in [Security](../security.md).

## Entry point and configuration

`src/index.ts` boots the server. It reads `WEBSOCKET_HOST` (default `0.0.0.0`)
and `WEBSOCKET_PORT` (default `8787`, must parse as a number) from the
environment, calls `createWebSocketServer`, and logs the resulting `url`.

`createWebSocketServer(options)` accepts:

- `host` / `port` — bind address (defaults `0.0.0.0:8787`).
- `pairingToken` / `additionalPairingTokens` — explicit token overrides for
  tests and multi-token deployments.
- `now` — injectable clock used to timestamp presence records; tests freeze it.

Internally it builds the accepted token set via `getPairingTokens`.

### Pairing-token resolution

`getPairingTokens(options)` resolves the primary token with this precedence:

1. `options.pairingToken`
2. `process.env.BRIJIO_PAIRING_TOKEN`
3. `process.env.BRIJIO_TOKEN`

If none is set or the resolved value is empty, it throws
`BRIJIO_PAIRING_TOKEN must be configured.` — the server will not start without a
pairing token. The primary token is combined with `options.additionalPairingTokens`
into a `Set<string>`, so multiple tokens are accepted but each independently
derives its own scopeKey (see below). All accepted tokens grant identical access;
the token's _hash_, not its identity, scopes visibility.

## Connection state

Each WebSocket owns a `ConnectionState`:

```ts
interface ConnectionState {
  role: BrijioRole | undefined; // 'extension' | 'mcp', set on auth
  scopeKey: string | undefined; // sha256(token), set on auth
  browserInstanceId: string | undefined; // set when an extension announces presence
}
```

Until `scopeKey` is set the connection is **unauthenticated**. Once set, every
subsequent message on that socket is dispatched by `role`:

- `extension` → `handleExtensionMessage`
- `mcp` → `handleMcpMessage`

### scopeKey derivation

`createScopeKey(token)` is `sha256(token)` as a hex digest. Two clients that
authenticate with the same token see each other; clients with different tokens
are isolated even when connected to the same relay. The token itself is never
stored — only its hash — so a leaked scopeKey (e.g. in logs, where it is
truncated to 8 chars) cannot be used to authenticate.

## Authentication handshake

When a socket receives its first message, `parseBrijioEnvelope` (from
`@brijio/shared`) validates that the raw frame is JSON with `{ type: 'message',
payload }`; malformed input returns an `invalid_json` / `invalid_message` error
envelope. If parsing succeeds but the connection is still unauthenticated, the
message must be an `auth` payload.

`handleUnauthenticatedMessage`:

1. Rejects any non-`auth` payload with `auth_required`.
2. Checks `pairingTokens.has(payload.token)`; on miss it logs `auth_failed` and
   returns an `auth_failed` error.
3. On success it records `state.role` and `state.scopeKey = createScopeKey(token)`,
   replies with an `auth_success` envelope echoing the request `id`, and logs
   `client_authenticated`.
4. **Extensions only:** immediately sends a `browser_presence_request`
   (`id: 'presence-1'`) so the extension announces itself. MCP clients receive
   only `auth_success`.

```mermaid
sequenceDiagram
    participant C as Client (extension or mcp)
    participant R as Relay
    C->>R: first message (auth payload: role, token)
    R->>R: parseBrijioEnvelope validates JSON and envelope shape
    alt payload is not auth
        R-->>C: error auth_required
    else token not in pairingTokens
        R-->>C: error auth_failed
    else token accepted
        R->>R: state.role and state.scopeKey = sha256(token)
        R-->>C: auth_success (echoes request id)
        opt role is extension
            R-->>C: browser_presence_request (id presence-1)
        end
    end
```

_Figure: the unauthenticated-to-authenticated handshake. scopeKey is set only
after the token check succeeds._

## Authenticated message routing

Once authenticated, messages split by role:

```mermaid
flowchart TD
    Msg["socket message (parsed BrijioEnvelope)"]
    Msg --> Check{"state.scopeKey set?"}
    Check -->|"no"| Unauth["handleUnauthenticatedMessage (auth / auth_required / auth_failed)"]
    Check -->|"yes"| Role{"state.role?"}
    Role -->|"extension"| Ext["handleExtensionMessage"]
    Role -->|"mcp"| Mcp["handleMcpMessage"]
    Ext --> PA{"payload.type?"}
    PA -->|"browser_presence_announce"| Upsert["upsertPresence + set browserInstanceId"]
    PA -->|"extension_keepalive"| KA["silently accepted (debug log only)"]
    PA -->|"has id and matching pending request"| RouteResp["routeExtensionResponse to MCP socket"]
    PA -->|"otherwise"| InvExt["error invalid_message"]
    Mcp --> PB{"payload.type?"}
    PB -->|"list_browsers"| List["answer directly from presence table"]
    PB -->|"list_tabs (logged)"| Select["selectBrowser"]
    PB -->|"other requests"| Select
    Select --> Sel{"browser selected?"}
    Sel -->|"no online browser"| ErrBr["error browser_unavailable"]
    Sel -->|"multiple, no target"| ErrAmb["error ambiguous_browser_target"]
    Sel -->|"one or explicit target"| Forward["record pending request + forward to extension socket"]
```

_Figure: role-based routing for an authenticated message._

### Extension messages (`handleExtensionMessage`)

1. **`browser_presence_announce`** — validated by `isBrowserPresenceAnnouncePayload`
   (non-empty `browserInstanceId`, `label`, `browserName`, `profileName`, and an
   array of valid `capabilities`). Sets `state.browserInstanceId` and upserts a
   presence record. The relay also runs a defensive field check and logs
   `invalid_message` with the missing fields if the payload is structurally off.
2. **`extension_keepalive`** — silently accepted; only a debug log is emitted,
   no reply. This is the extension's liveness ping.
3. **Responses** — any message whose `id` matches a pending MCP request is routed
   back to the requesting MCP socket via `routeExtensionResponse`, which deletes
   the pending entry.
4. Anything else is rejected with `invalid_message` ("Extension messages must
   announce browser presence or respond to a pending request.").

### MCP messages (`handleMcpMessage`)

1. **`list_browsers`** — answered directly from the in-memory presence table,
   returning only browsers in the caller's scopeKey whose sockets are still
   `OPEN`. The relay logs `list_browsers` with scope/browser counts.
2. **`list_tabs`** and all other requests — forwarded to a selected extension
   after `selectBrowser` resolves the target. `list_tabs` is additionally logged
   (`list_tabs_forwarded`) before forwarding; its response (`tab_list_response`)
   comes back through the normal response-routing path.

`selectBrowser(records, target?.browserInstanceId)`:

- If an explicit `browserInstanceId` is requested, finds the matching record or
  returns `browser_unavailable` ("No matching Brijio browser is online.").
- With no target and **zero** online browsers → `browser_unavailable` ("No
  Brijio browser is online.").
- With no target and **more than one** → `ambiguous_browser_target`, attaching
  the candidate browser list so the caller can disambiguate.
- With exactly one → forwards to it.

Before forwarding, if the request has an `id`, the relay records a **pending
request** keyed by `pendingRequestKey(scopeKey, id)` mapping to the MCP socket,
so the eventual extension response can be routed back.

## Presence and pending-request maps

Two in-memory maps hold all relay state:

- **`presence: Map<string, PresenceRecord>`** keyed by
  `presenceKey(scopeKey, browserInstanceId)` = `"${scopeKey}:${browserInstanceId}"".
A `PresenceRecord`carries the scopeKey, the extension's`WebSocket`, the full
`BrowserPresence`fields, plus`connectedAt`(preserved across re-announces)
and`lastSeenAt`(refreshed on every announce). Upsert preserves the original`connectedAt`while updating`lastSeenAt` and the socket, so reconnecting
  extensions keep their first-seen timestamp.
- **`pendingRequests: Map<string, WebSocket>`** keyed by
  `pendingRequestKey(scopeKey, requestId)` = `"${scopeKey}:${requestId}"`,
  mapping an MCP request id to the MCP socket awaiting the extension's reply.

### Runtime-only lifecycle

Presence is **runtime-only**. When a socket closes:

1. If the connection had a `scopeKey` and `browserInstanceId`, its presence
   record is deleted from the map and `client_disconnected` is logged.
2. `cleanupPendingRequestsForSocket` scans `pendingRequests` and removes every
   entry whose stored socket is the closing one, so an MCP client that
   disconnects mid-request leaves no dangling correlation, and an extension
   disconnecting drops presence immediately.

There is no disk persistence, no restart recovery, and no idle sweep beyond the
`readyState === OPEN` filter applied when listing browsers. If the relay
process restarts, every client must re-authenticate and every extension must
re-announce presence.

## Health endpoint

The HTTP server underlying the `WebSocketServer` handles a single route:

- `GET /health` → `200` with a `WebSocketHealthStatus` JSON body:

```ts
interface WebSocketHealthStatus {
  status: "ok";
  version: string; // from package.json
  uptimeSeconds: number; // floor((now - startTime) / 1000)
  extensions: {
    count: number;
    browsers: Array<{ browserInstanceId: string; label: string }>;
  };
}
```

The `extensions` block is derived from `getStatus()`, which filters the presence
map to records whose socket is still `OPEN` and projects `browserInstanceId` and
`label`. Disconnected extensions are excluded, so `/health` reflects live
browsers only. Any other path/method returns `404`.

`getStatus()` is also exposed on the returned `BrijioWebSocketServer` object
(used by tests and operators) alongside `close()`, which gracefully closes all
WebSocket clients and then the HTTP server.

## Failure behavior and tests

`server.test.ts` pins the observable contract:

- Messages before authentication → `auth_required`; bad tokens → `auth_failed`.
- Extensions receive `auth_success` followed by `browser_presence_request`.
- `list_browsers` returns only browsers in the caller's token scope — a second
  extension authenticated with `otherToken` is invisible to an MCP client using
  `validToken`.
- Single online browser is routed by default; multiple with no explicit target
  → `ambiguous_browser_target` with the candidate list; an explicit
  `target.browserInstanceId` routes to that one (or `browser_unavailable`).
- `list_tabs` is forwarded verbatim to the selected extension.
- Extension responses are routed back to the requesting MCP socket via request
  `id` correlation.
- `extension_keepalive` produces no reply to either side.
- Closing an extension removes its presence so a subsequent `list_browsers`
  returns an empty list; `getStatus` reflects the disconnect.

### Notable invariants

- **scopeKey isolation:** presence listing and request routing always filter by
  `scopeKey`; a token never sees another token's browsers.
- **OPEN socket filtering:** both `list_browsers` and `getStatus` filter on
  `socket.readyState === OPEN`, so half-closed sockets do not appear as live.
- **No token storage:** only `sha256(token)` is kept; the raw token is discarded
  after the scopeKey is derived.
- **Request correlation is best-effort:** an extension response with no matching
  pending request is dropped (returns `false` from `routeExtensionResponse`,
  then falls through to `invalid_message` unless it is a keepalive or presence
  announce).
