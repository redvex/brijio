---
type: "Reference"
title: "Architecture Overview"
description: "Brijio runtime architecture: the Agent -> MCP Server -> WebSocket Relay -> Browser Extension -> Browser Session chain, component ownership by package, the reactive request/response model, and which layer owns which kind of change."
tags:
  ["architecture", "runtime", "request-flow", "reactive", "mcp", "websocket"]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-0ea792c19cab7fadee891dba
    resource: repo://docs/architecture/ARCHITECTURE.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-0c22eda9f95dd622fb06ce00
    resource: repo://docs/security/TRUST_BOUNDARIES.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-265221f77947a8a08e9a018a
    resource: repo://packages/shared/src/index.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-f1f5d8584551c3d42e50d725
    resource: repo://servers/mcp/src/index.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Architecture Overview

Brijio connects remote AI agents to the browser session a user already controls. Its runtime is a single explicit chain:

```text
Agent -> MCP Server -> Brijio Relay (WebSocket Server) -> Browser Extension -> Browser Session
```

The browser remains the source of truth. Agents never receive a cloned browser, exported credentials, or a continuously streamed view of the page. They get structured context on demand and perform explicit, approved actions. This reactive boundary is the defining property of the design and is reinforced by the trust model in [Trust Boundaries](../docs/security/TRUST_BOUNDARIES.md).

## End-to-end request chain

The diagram below traces one agent request from tool call to browser session and back. Both the agent-facing side (MCP server, HTTP) and the browser-facing side (relay, WebSocket) are shown.

```mermaid
sequenceDiagram
    participant User
    participant Agent as AI Agent
    participant MCP as MCP Server
    participant WS as Brijio Relay
    participant Ext as Browser Extension
    participant Tab as Browser Session

    User->>Ext: Start bridge
    Ext->>WS: auth role=extension pairing token
    WS-->>Ext: auth_success
    WS->>Ext: browser_presence_request
    Ext-->>WS: browser_presence_announce

    Agent->>MCP: tools/call read_current_page
    MCP->>WS: connect, auth role=mcp token
    WS-->>MCP: auth_success
    MCP->>WS: get_page_context target=optional
    WS->>Ext: get_page_context
    Ext->>Tab: read active tab URL and title
    Tab-->>Ext: URL and title
    Ext-->>WS: page_context_response
    WS-->>MCP: page_context_response
    MCP-->>Agent: structured resource result
    Note over MCP,WS: MCP closes its per-request socket
```

_The relay authenticates both peers, routes the explicit request to the selected browser, and returns the response; the MCP server opens a fresh WebSocket per agent request._

## Core components

### Agent

The reasoning layer that drives tool calls. It can be any MCP-compatible client (Claude Desktop, Codex, Gemini CLI, Hermes, OpenClaw, or a cloud-hosted agent). The agent only ever talks to the MCP server; it has no direct connection to the relay or the browser.

### MCP server (`servers/mcp`)

The agent-facing API surface. It exposes Brijio capabilities as MCP tools and resources, translates each agent call into a relay message, and returns structured results to the agent. Its package entrypoint is [index.ts](../servers/mcp/src/index.ts), which starts an HTTP server built on the MCP SDK's StreamableHTTP transport ([http-server.ts](../servers/mcp/src/http-server.ts)). The tools and resources are registered in [mcp-server.ts](../servers/mcp/src/mcp-server.ts).

The agent-facing transport is HTTP, but communication with the relay is over WebSocket. For each agent request, the server opens a fresh WebSocket connection to the relay, authenticates with the pairing token (`role: mcp`), sends a single request envelope, awaits the matching response, and closes the socket. This per-request connection keeps the MCP server stateless with respect to the relay.

### Brijio Relay — WebSocket server (`servers/websocket`)

The local message relay. It authenticates clients with the pairing token, tracks browser presence, and routes messages between agents and browsers. Its entrypoint is [index.ts](../servers/websocket/src/index.ts); the routing logic lives in [server.ts](../servers/websocket/src/server.ts).

Both the MCP server and the extension authenticate with the same pairing token. The relay derives a `scopeKey` from the token (a SHA-256 hash) and scopes all presence records and pending requests by that key, so an MCP server can only see and route to browsers authenticated with the same token. On a successful `auth`, the relay immediately asks extension clients to announce browser presence.

Routing differs by message type:

- `list_browsers` is answered by the relay directly from its in-memory presence table; it never reaches the browser.
- All other requests (`get_page_context`, page actions, `list_tabs`, navigation, batch, screenshots, downloads, file uploads) are forwarded to the selected browser extension. Target selection requires exactly one online browser unless `target.browserInstanceId` names a specific instance; multiple online browsers without an explicit ID return an `ambiguous_browser_target` error.

### Shared package (`packages/shared`)

This is the canonical home of the protocol and the browser-agnostic logic shared by the extensions and the server-side code. [index.ts](../packages/shared/src/index.ts) re-exports the shared modules, and [protocol.ts](../packages/shared/src/protocol.ts) defines the canonical message and data shapes (envelopes, payloads, capabilities, presence, tabs).

The relay and MCP server each have a thin `protocol.ts` that re-export helpers and types from `@brijio/shared` rather than redefining the schema. Protocol and data-shape changes belong here, not as duplicated client/server schemas.

### Browser extensions (`clients/extensions/*`)

Chrome and Safari provide browser-specific adapters around the shared logic (ADR 0019). The Chrome background script is [background.ts](../clients/extensions/chrome/src/background.ts). An extension connects only after explicit user action, authenticates with the relay, announces browser presence (including its capabilities), and answers explicit requests. It never streams page state on its own.

## Request flow

A typical flow is:

1. The user starts the browser bridge in the extension UI.
2. The extension authenticates to the relay with the pairing token (`role: extension`).
3. On the relay's `browser_presence_request`, the extension announces browser presence with its `browserInstanceId`, label, and capabilities.
4. The agent calls an MCP tool or resource.
5. The MCP server opens a WebSocket to the relay, authenticates with the same pairing token (`role: mcp`), and sends a structured request envelope.
6. The relay selects a target browser by scope and `target.browserInstanceId`, records the request as pending, and forwards the envelope to that browser's socket.
7. The extension reads browser state or performs an approved action, then returns a structured response.
8. The relay matches the response to the pending request by message id and forwards it back to the MCP socket.
9. The MCP server parses the response and returns a structured result to the agent.

### Tab targeting

Targeting has two axes: **browser** (`browserInstanceId`, resolved by the relay) and **tab** (`tabId`, resolved by the extension). Every MCP tool accepts an optional `browserInstanceId` and `tabId`; both are per-call and stateless — there is no hidden "selected browser" or "selected tab" session state. When `tabId` is absent, the extension falls back to the active foreground tab.

`list_tabs` is itself an explicit, on-demand tool call: the relay forwards it to the extension, which returns the open HTTP/HTTPS tabs. The extension does not continuously stream tab updates. See the tab-targeting ADRs — [0060: Explicit Tab Listing and Selection](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md) and [0062: Thread tabId Through the Entire Action Stack](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md) — for the rationale and the end-to-end threading of `tabId` from MCP input through to `chrome.tabs.sendMessage(tabId, …)`.

## Why this architecture exists

Brijio is intentionally not a remote desktop or browser cloning system. The architecture exists to preserve authenticated sessions, reduce privacy exposure, and keep browser control with the user. The README states this directly: instead of launching a separate browser, cloning sessions, exporting cookies, or streaming screenshots, Brijio lets agents collaborate with the browser the user is already using.

That is why the repo favors:

- Short-lived, explicit requests over background monitoring — the browser does not continuously stream screenshots, page updates, DOM changes, or history.
- Progressive disclosure — agents receive structured page context first, then readable content chunks on request, rather than full DOM trees or screenshots up front.
- Shared protocol types over duplicated client/server schemas — the protocol lives in `packages/shared`.
- Browser-agnostic logic in `packages/shared` with thin browser-specific adapters at the edges.
- Human-in-the-loop control — the browser remains under user control; the agent only gains access through explicit requests, and actions can require user approval.

For the full set of supported and not-supported capabilities (including the explicit `❌` on cookie export, session cloning, and continuous streaming), see [Capability Matrix](../docs/project/CAPABILITY_MATRIX.md).

## Trust boundaries

The design minimizes trust at every boundary:

- **Agent ↔ MCP server.** The agent trusts the MCP server to relay requests and return results; the MCP server does not trust the agent and validates all requests against the protocol.
- **MCP server ↔ relay.** Both authenticate with the pairing token. The relay trusts the MCP server as an authorized consumer and routes messages without needing to inspect payloads.
- **Relay ↔ extension.** Both authenticate with the pairing token. The extension does not trust the relay for data confidentiality — the relay is transport, not a data processor — and end-to-end encryption is planned as defense in depth.
- **Extension ↔ browser session.** The extension operates with the permissions the user has granted and does not trust web page content: page data is read as structured context, never executed or evaluated.

See [Trust Boundaries](../docs/security/TRUST_BOUNDARIES.md) for the full model and [Threat Model](../docs/security/THREAT_MODEL.md).

## Change guidance

When changing architecture, first decide which layer owns the behavior:

- **Protocol and data shapes** usually belong in [`packages/shared`](../packages/shared/src/index.ts) (canonical) — and if a helper is relay/MCP specific, in the re-exporting `protocol.ts`, never as a duplicated schema.
- **Routing and authentication** changes belong in [`servers/websocket`](../servers/websocket/src/server.ts).
- **Agent-facing tools and resources** changes belong in [`servers/mcp`](../servers/mcp/src/mcp-server.ts) (registration) and the per-tool modules it imports.
- **Browser capability** changes belong in the browser extensions and the shared adapters in `packages/shared`.

If you add or change a cross-cutting flow, check the relevant ADRs under [docs/architecture/decisions/](../docs/architecture/decisions/), especially the recent tab-targeting decisions ([0060](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md) and [0062](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)).
