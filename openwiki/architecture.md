---
type: "reference"
title: "Architecture Overview"
description: "Brijio runtime architecture: the MCP server, WebSocket relay, shared package, and browser extensions, the explicit request/response chain, why it exists, and change guidance by ownership layer."
tags: ["architecture", "runtime", "mcp", "websocket", "browser-extension"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-0ea792c19cab7fadee891dba
    resource: repo://docs/architecture/ARCHITECTURE.md
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-d9997f65a04e259507c45268
    resource: repo://docs/architecture/decisions/0063-open-tab-action.md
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
  - id: openwiki-source-48524485166ed3cd7c7732bd
    resource: repo://servers/websocket/src/index.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Architecture Overview

Brijio is a user-controlled bridge between remote AI agents and the browser
session the user already controls. Its runtime is a short, explicit
request/response chain rather than a cloned browser or a continuously streamed
view of the page.

```text
Agent -> MCP Server -> WebSocket Server -> Browser Extension -> Browser Session
```

The browser remains the source of truth: agents never receive a private
browser copy, exported cookies, or an ambient stream of page state. Every
browser read or action is initiated by an explicit MCP tool or resource
request, and browser state is only available while the user-controlled
extension is connected. These invariants are stated in
[AGENTS.md](../AGENTS.md) and reflected throughout the [Brijio README](../README.md).

## Component chain

The diagram below shows the runtime chain from agent request to browser
session and the structured result flowing back.

```mermaid
flowchart LR
    Agent["AI Agent"] --> MCP["MCP Server"]
    MCP --> WS["WebSocket Relay"]
    WS --> Ext["Browser Extension"]
    Ext --> Browser["Browser Session"]
    Browser --> Ext
    Ext --> WS
    WS --> MCP
    MCP --> Agent
```

_Caption: The end-to-end Brijio runtime chain. Requests flow left to right;
structured results flow back along the same path._

## Core components

### MCP server (`servers/mcp`)

The MCP server is the agent-facing API surface. It exposes tools, resources,
and skills, translates MCP calls into relay messages, and returns structured
results to the agent.

- [servers/mcp/src/index.ts](../servers/mcp/src/index.ts) is the package
  entrypoint. It reads runtime options from the environment and calls
  `startBrijioMcpHttpServer`.
- [servers/mcp/src/http-server.ts](../servers/mcp/src/http-server.ts) assembles
  the HTTP/MCP runtime. `getMcpHttpServerOptionsFromEnv` derives host, port,
  path, auth token, allowed origins, and timeouts from environment variables,
  and requires `MCP_HTTP_AUTH_TOKEN` for the HTTP transport. It serves the
  MCP request path over a Node HTTP server using the
  `StreamableHTTPServerTransport`.
- [servers/mcp/src/mcp-server.ts](../servers/mcp/src/mcp-server.ts) builds the
  `McpServer` (`createBrijioMcpServer`) and registers the tool set —
  `list_browsers`, `list_tabs`, `read_current_page`, `click_element`,
  `fill_input`, `navigate_to_url`, `open_tab`, form actions, batch, download,
  `fetch_resource`, and `capture_screenshot` — plus page-context/content
  resources and skills. Tool inputs carry optional `browserInstanceId` and
  `tabId` targeting parameters.

### WebSocket server (`servers/websocket`)

The WebSocket server is the local relay. It authenticates clients with the
pairing token, tracks browser presence, and routes messages to the correct
browser instance.

- [servers/websocket/src/index.ts](../servers/websocket/src/index.ts) is the
  entrypoint. It reads `WEBSOCKET_HOST` (default `0.0.0.0`) and
  `WEBSOCKET_PORT` (default `8787`) and calls `createWebSocketServer`.
- [servers/websocket/src/server.ts](../servers/websocket/src/server.ts)
  implements the relay. Connections authenticate as one of two roles
  (`extension` or `mcp`) against the configured pairing tokens. Once
  authenticated, each connection is scoped by a `scopeKey`. The server keeps a
  `presence` map of connected browser instances and a `pendingRequests` map,
  forwards message envelopes to the target browser, and exposes a health
  endpoint reporting connected extension count and browser labels.

### Shared package (`packages/shared`)

This package owns the protocol and browser-agnostic logic used by both
extensions and server-side code.

- [packages/shared/src/index.ts](../packages/shared/src/index.ts) re-exports the
  shared modules: `protocol`, `page-content`, `page-context`,
  `background-controller`, `content-handler`, `popup-messages`,
  `popup-parsers`, `bridge-settings`, `page-reader`, `logger`, and
  `batch-handler`.
- [packages/shared/src/protocol.ts](../packages/shared/src/protocol.ts) defines
  the canonical message and data shapes. The `WebSocketEnvelope` carries an
  optional request `id` and a `target` with optional `browserInstanceId` and
  `tabId`, plus an opaque `payload`. It defines the `BrijioRole`
  (`extension` | `mcp`), `BrowserPresence`, `BrowserCapability`, the auth
  handshake, and the per-capability request/response message pairs.

### Browser extensions (`clients/extensions/*`)

Chrome and Safari each provide thin, browser-specific adapters around the
shared controller and page-reader logic from `@brijio/shared`. They connect
only after explicit user action, authenticate with the relay, announce
presence, and answer explicit browser requests.

- [clients/extensions/chrome/src/background.ts](../clients/extensions/chrome/src/background.ts)
  uses the `chrome.*` namespace and a `ChromeApi` interface. It wires
  `BrijioBackgroundController` (imported from `@brijio/shared`) with
  Chrome-specific adapters for tabs, scripting, downloads, screenshots, and
  client-side action approval (`createChromeApprovalAdapter`).
- [clients/extensions/safari/src/background.ts](../clients/extensions/safari/src/background.ts)
  uses the `browser.*` namespace (per ADR 0019 and ADR 0051), MV2 background
  scripts, and platform-specific persistence. It wraps the same shared
  controller with Safari-specific adapters (`createSafariApprovalAdapter`,
  `SafariDownloadAdapter`) to reach feature parity with Chrome.

Adapters are intentionally thin: browser-specific API calls live at the edges,
while shared behavior — the controller, page reader, protocol handling, and
batch logic — stays in `packages/shared`.

## Request flow

The typical flow, also shown as a sequence in the [Brijio README](../README.md),
is:

1. The user explicitly starts the browser bridge in the extension UI.
2. The extension authenticates to the WebSocket relay with the pairing token
   (`role: extension`).
3. The relay requests presence and the extension announces browser presence
   (instance id, label, browser name, capabilities).
4. The agent calls an MCP tool or resource.
5. The MCP server authenticates to the relay (`role: mcp`) and sends a
   structured request envelope, optionally targeting a `browserInstanceId`
   and `tabId`.
6. The relay forwards the request to the matching browser instance.
7. The extension reads browser state or performs an approved action on the
   target tab (falling back to the active tab when `tabId` is absent).
8. The structured result flows back through the relay to the MCP server and
   then to the agent.

This explicit request/response model is a core product boundary. It is
reinforced by the security posture in `docs/security/THREAT_MODEL.md` and the
capability matrix in `docs/project/CAPABILITY_MATRIX.md`, and by the
non-negotiable invariants in [AGENTS.md](../AGENTS.md): no continuous streaming,
no session cloning, no cookie export, and no silent background surveillance.

## Layered ownership

Architecture is owned in distinct layers, as stated in
[AGENTS.md](../AGENTS.md):

- **Shared protocol and browser-agnostic behavior** — `packages/shared`.
  Protocol shapes live here and are not duplicated elsewhere.
- **Relay authentication, presence, and routing** — `servers/websocket`.
- **Agent-facing tools, resources, prompts, and skills** — `servers/mcp`.
- **Browser-specific integration** — `clients/extensions/chrome` and
  `clients/extensions/safari`; adapters stay thin and shared behavior stays
  shared.

Per-call targeting is a first-class concern: every browser call carries
explicit `browserInstanceId` and (since ADR 0060) optional `tabId` targeting.
There is no hidden selected-browser or selected-tab session state; when
`tabId` is optional, the documented active-tab fallback applies unless an
accepted ADR changes it.

## Why this architecture exists

Brijio is intentionally not a remote desktop or browser-cloning system. The
architecture exists to preserve authenticated sessions, reduce privacy
exposure, and keep browser control with the user. The README's key principles
capture the motivation:

- **Authenticated Browser First** — use the session you are already logged
  into; no cookie export, session replication, or browser cloning.
- **Privacy by Design** — the extension is reactive; it answers explicit
  requests and never streams screenshots, DOM changes, or browser history.
- **Progressive Disclosure** — structured context is returned first, with
  larger content or visual data only on request.
- **Human in Control** — the agent only gains access through explicit,
  approved requests.

These principles also shape the design history recorded as ADRs under
<!-- openwiki: broken internal link [../docs/architecture/decisions] file "../docs/architecture/decisions" does not exist. Fix the href or restore the target, then delete this comment. -->

[docs/architecture/decisions](../docs/architecture/decisions).

## Recent tab-targeting decisions

Multi-tab targeting is the most recent architectural extension of the chain.
Three ADRs define it:

- **[ADR 0060 — Explicit Tab Listing and Selection](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)**
  (Proposed) adds the `list_tabs` tool, an optional `tabId` targeting
  parameter on all tools, and a content-script indicator on the controlled
  tab. It preserves per-call targeting with no hidden selected-tab state and
  Chrome/Safari parity.
- **[ADR 0062 — Thread tabId Through the Entire Action Stack](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)**
  (Proposed) threads `tabId` from MCP tool input through the relay to the
  extension's `chrome.tabs.get` / `browser.tabs.get`, with a
  backward-compatible active-tab fallback when `tabId` is absent. Before
  this, `tabId` was accepted by the MCP schema but silently dropped at the
  extension.
- **[ADR 0063 — Open Tab Action](../docs/architecture/decisions/0063-open-tab-action.md)**
  (Accepted) adds the `open_tab` tool and `open_tab`/`open_tab_response`
  protocol pair, letting the agent create a new tab (HTTP/HTTPS only) and
  receive its `tabId` for subsequent targeting, without disturbing the
  original tab.

## Cross-layer change path

When a change touches a protocol shape or a browser capability, follow the
full path from [AGENTS.md](../AGENTS.md) and update every layer it crosses:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

Practical guidance from [AGENTS.md](../AGENTS.md):

- Keep protocol definitions in `packages/shared`; do not duplicate them.
- Preserve explicit per-call `browserInstanceId` and `tabId` targeting; do
  not introduce hidden selected-browser or selected-tab session state.
- When `tabId` is optional, preserve the documented active-tab fallback
  unless an accepted ADR changes it.
- Re-read page context after navigation or any mutation that can invalidate
  short-lived target IDs.
- When tool behavior changes, update its tests, MCP registration, relevant
  skills under `servers/mcp/skills`, the capability matrix, and relevant
  workflow pages.
- Consider both Chrome and Safari for shared browser behavior; document and
  test intentional platform differences.

An ADR is required before implementation when a change alters a product
capability, cross-package protocol, architectural boundary, authentication or
trust boundary, or browser routing/targeting semantics; see the change
workflow in [AGENTS.md](../AGENTS.md) for the full criteria.
