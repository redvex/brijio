---
type: Architecture
title: Architecture Overview
description: High-level runtime architecture and component-ownership map for Brijio, covering the explicit request/response chain from agent to browser and the cross-layer change path.
tags:
  [architecture, runtime, ownership, request-flow, mcp, websocket, extension]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-0ea792c19cab7fadee891dba
    resource: repo://docs/architecture/ARCHITECTURE.md
  - id: openwiki-source-265221f77947a8a08e9a018a
    resource: repo://packages/shared/src/index.ts
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Architecture Overview

Brijio connects a remote AI agent to the browser session a user already controls
without launching a separate browser, cloning sessions, exporting cookies, or
streaming ambient browser state. The agent never reaches the browser directly;
every read or action travels an explicit, request-scoped chain whose ends are
both user-controlled: the agent issues an MCP tool/resource call on one side, and
the user's installed browser extension executes it on the other.

## Runtime chain

A single request flows through four owned systems plus the browser itself:

```text
Agent
  ↓  MCP tool/resource call (HTTP, Streamable HTTP transport)
MCP Server                      servers/mcp
  ↓  one-shot WebSocket request envelope
WebSocket Relay                 servers/websocket
  ↓  forwarded envelope (with target browserInstanceId/tabId)
Browser Extension               clients/extensions/{chrome,safari}
  ↓  extension API call on the user's tab
Browser Session
```

Responses travel the same path in reverse. Each hop is request-scoped and
synchronous from the agent's perspective: the MCP server opens a fresh
WebSocket connection to the relay per request, the relay forwards to exactly one
connected extension socket, and the extension returns a structured result keyed
by the same request id.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->

```text
flowchart TD
 Agent["AI Agent (MCP client)"] -->|"tools/call, resources/read"| MCP["MCP Server<br/>servers/mcp"]
 MCP -->|"per-request WebSocket envelope"| Relay["WebSocket Relay<br/>servers/websocket"]
 Relay -->|"forwarded envelope + target"| Ext["Browser Extension<br/>clients/extensions"]
 Ext -->|"extension API on user tab"| Browser["Browser Session (user tab)"]
 Browser --> Ext
 Ext -->|"response keyed by request id"| Relay
 Relay -->|"routed to pending MCP socket"| MCP
 MCP -->|"structured ToolResult"| Agent
```

The runtime chain and component boundaries. The relay never touches the browser
directly; the agent never touches the relay's WebSocket surface except through
the MCP server.

### What each owned system is responsible for

| System                            | Location                     | Responsibility                                                                                                                                                                                                                                                                                 |
| --------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shared protocol & shared behavior | `packages/shared`            | Protocol envelope shapes, capability types, page-context/page-content parsing, the browser-agnostic `BrijioBackgroundController`, `readActiveTabPage`/`performActiveTabAction`/`performActiveTabBatch`, timers/logger, popup and content-script helpers. Browser-agnostic behavior lives here. |
| WebSocket relay                   | `servers/websocket`          | Authentication by pairing token, token-scope derivation (`scopeKey`), extension presence tracking, request routing by `scopeKey` + `browserInstanceId`, health endpoint, timeout cleanup. Relay auth/presence/routing belong here.                                                             |
| MCP server                        | `servers/mcp`                | Agent-facing MCP tools, resources, prompts, and skills (Streamable HTTP transport); the one-shot WebSocket client that forwards requests to the relay; `ToolResult<T>` shaping; daemon/banner/print-config lifecycle. Agent-facing surface belongs here.                                       |
| Chrome extension                  | `clients/extensions/chrome`  | Chrome-specific integration over the `chrome.*` namespace: MV3 background script, content script, popup, permissions, badge/download/tab adapters. A thin adapter over shared behavior.                                                                                                        |
| Safari extension                  | `clients/extensions/safari`  | Safari-specific integration over the `browser.*` namespace (ADR 0019, ADR 0051): MV2 background, platform-specific persistence, text-only badges. A thin adapter with full Chrome feature parity via shared `@brijio/shared` logic.                                                            |
| Firefox extension                 | `clients/extensions/firefox` | Boundary reserved only; not implemented (pending a future ADR).                                                                                                                                                                                                                                |

### Request/response detail

The handshake and one full request illustrate the reactive, request-scoped
model. The extension authenticates once on connect and announces presence; each
agent request is an independent round trip:

```mermaid
sequenceDiagram
 participant A as AI Agent
 participant M as MCP Server
 participant R as WebSocket Relay
 participant E as Browser Extension
 participant T as Browser Tab

 E->>R: auth role=extension token
 R-->>E: auth_success
 R->>E: browser_presence_request
 E-->>R: browser_presence_announce
 A->>M: tools/call list_browsers
 M->>R: auth role=mcp token
 R-->>M: auth_success
 M->>R: get_page_context target optional
 R->>E: forwarded envelope + target
 E->>T: read active tab URL/title
 T-->>E: URL and title
 E-->>R: page_context_response (same id)
 R-->>M: routed to pending socket
 M-->>A: structured resource result
```

One connect/auth/presence handshake followed by a single request round trip. The
extension never publishes ambient state; it only answers explicit requests.

Key mechanics behind that chain:

- **Per-request transport.** `servers/mcp/src/websocket-client.ts` opens a new
  WebSocket to the relay for each `request*` call, authenticates with the pairing
  token, sends the request envelope, awaits the matching response or a timeout,
  and closes. There is no long-lived MCP↔relay socket to keep in sync.
- **Token-scoped routing.** The relay authenticates each socket by pairing token
  and derives a `scopeKey` (a hash of the token). MCP request sockets and
  extension presence sockets that share a token share a scope, so the relay can
  route a request to the correct extension's `browserInstanceId` from its
  presence map. `servers/websocket/src/server.ts` stores MCP sockets as pending
  requests keyed by `scopeKey` + message id and forwards the full envelope
  (including `target`) to the selected extension socket.
- **Explicit targeting.** Every MCP tool input schema declares optional
  `browserInstanceId` and `tabId`. When present, `websocket-client.ts` adds a
  `target: { browserInstanceId?, tabId? }` field to the envelope; otherwise the
  envelope carries no target and the extension falls back to the active tab.
  There is no hidden selected-browser or selected-tab session state on the relay.
- **Structured results.** Tool and resource results use a predictable
  `ToolResult<T>` shape — `{ ok: true; data: T }` or
  `{ ok: false; error: { code, message } }` — so the agent receives explicit
  success data or error codes, never ambiguous output.
- **Progressive disclosure.** Agents first read page context (URL, title,
  metadata, visible links/actions), then request page content chunks only if
  needed. This reduces privacy exposure, token consumption, and latency.

## Why not remote-desktop or browser-cloning

Brijio is intentionally not a browser-cloning, screenshot-streaming, or
remote-desktop tool. That decision is a product invariant, not a limitation:

- **Preserve authenticated sessions.** The user is already logged into Workday,
  Jira, GitHub, Gmail, and internal tools. Cloning a session, exporting cookies,
  or spinning up a separate browser would forfeit those authenticated sessions
  or require re-authentication and credential handling. Brijio keeps the agent
  inside the user's live, authenticated session without ever touching
  credentials, cookies, or MFA.
- **Reduce privacy exposure.** The extension is reactive: it answers explicit
  requests and returns structured results. It does not stream screenshots, page
  updates, DOM changes, or browser history, and it does not record the browser.
  The agent receives only the context or content it explicitly asks for.
- **Keep browser control with the user.** The user explicitly starts and stops
  the bridge, browser state is available only while the user-controlled
  extension is connected, every read or action is initiated by an explicit MCP
  request, and configured client-side action approval is never bypassed. The
  browser remains the source of truth and stays under user control at all times.

The prohibited behaviors are explicit product invariants: no continuous
page/DOM/screenshot/history/browser-state streaming; no silent background
surveillance, cookie export, credential extraction, session cloning, or MFA
interception; no persisting page content unless an accepted ADR requires it.

## Component ownership and cross-layer change path

Ownership is assigned by AGENTS.md to keep protocol and browser-agnostic
behavior in one place and browser-specific code in thin adapters:

- **`packages/shared`** — shared protocol shapes and browser-agnostic behavior.
  Protocol definitions live here and are not duplicated across packages.
- **`servers/websocket`** — relay authentication, presence, and routing.
- **`servers/mcp`** — agent-facing tools, resources, prompts, and skills.
- **`clients/extensions/chrome` and `clients/extensions/safari`** —
  browser-specific integration; adapters are kept thin and shared behavior stays
  shared. Both must be considered for shared browser behavior, with intentional
  platform differences documented and tested.

### Cross-layer change path

When a protocol shape or browser capability changes, check the full path in
order so every layer that depends on the change is updated:

```text
shared protocol  ->  WebSocket relay  ->  MCP surface
                 ->  shared controller  ->  Chrome adapter
                 ->  Safari adapter     ->  integration tests
```

Concretely: change the protocol in `packages/shared/src/protocol.ts` first
(`servers/mcp/src/protocol.ts` and `servers/websocket/src/protocol.ts` re-export
or mirror the shapes they need); then the relay routing/presence logic in
`servers/websocket/src/server.ts`; then the MCP tool/resource surface in
`servers/mcp/src/mcp-server.ts` and the per-request transport in
`servers/mcp/src/websocket-client.ts`; then the shared dispatch and page
handling in `packages/shared/src/background-controller.ts`,
`page-reader.ts`, and `content-handler.ts`; then the Chrome adapter in
`clients/extensions/chrome/src/background.ts` and the Safari adapter in
`clients/extensions/safari/src/background.ts`; finally the integration tests in
`servers/mcp/src/integration.test.ts` and the per-package test suites.

Additional rules that govern changes to this chain:

- Keep protocol definitions in `packages/shared`; do not duplicate them across
  packages.
- Preserve explicit per-call `browserInstanceId` and `tabId` targeting. Do not
  introduce hidden selected-browser or selected-tab session state.
- When `tabId` is optional, preserve the documented active-tab fallback unless an
  accepted ADR changes it.
- Re-read page context after navigation or any mutation that can invalidate
  short-lived target IDs (stale-context errors exist precisely to surface this).
- When tool behavior changes, update its tests, MCP registration, relevant
  skills under `servers/mcp/skills`, the capability matrix, and relevant OpenWiki
  workflow pages.
- Consider both Chrome and Safari for shared browser behavior; document and test
  intentional platform differences.

### Verification

The smallest verification set mirrors the ownership map. Per package:

```sh
pnpm --filter @brijio/shared test && pnpm --filter @brijio/shared check
pnpm --filter @brijio/websocket test && pnpm --filter @brijio/websocket check
pnpm --filter @brijio/mcp test && pnpm --filter @brijio/mcp check
pnpm --filter @brijio/chrome-extension test && pnpm --filter @brijio/chrome-extension check
pnpm --filter @brijio/safari-extension test && pnpm --filter @brijio/safari-extension check
```

For cross-package changes run `pnpm test` and `pnpm check`, and before a PR
match CI with `pnpm lint`, `pnpm build`, `pnpm test`.

## Related pages

- [MCP ↔ WebSocket ↔ Extension Flow](mcp-extension-flow.md) — end-to-end request
  path, `tabId` threading, and active-tab fallback in detail.
- [WebSocket Relay](websocket-relay.md) — relay auth, presence, and routing.
- [Protocol and Data](../concepts/protocol-and-data.md) — envelope and payload
  shapes.
- [Browser Extensions](../domains/browser-extensions.md) — extension domain
  guidance.
- [MCP Server](../domains/mcp-server.md) — MCP server domain guidance.
- [Security](../security.md) — trust boundaries and the token-based security
  model.
