---
type: "Reference"
title: "Architecture Overview"
description: "Brijio runtime architecture: the explicit Agent→MCP→Relay→Extension→Browser request/response chain, the four core components, the privacy/user-control invariants it exists to preserve, and which layer owns which behavior."
tags:
  [
    "architecture",
    "runtime",
    "mcp",
    "websocket",
    "browser-extension",
    "privacy",
  ]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-ddecf2e5550aae0caa3b51ed
    resource: repo://docs/architecture/decisions/0019-safari-web-extension-and-shared-extension-package.md
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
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
  - id: openwiki-source-ac88caafdb9674d72e823a21
    resource: repo://servers/mcp/src/page-context.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Architecture Overview

Brijio connects remote AI agents to the browser session a user already
controls. Instead of cloning sessions, exporting cookies, or streaming
screenshots, Brijio makes the browser the source of truth and exposes it to
agents through explicit, on-demand requests. This page describes the runtime
view — how the components run and how a request flows through them. For the
source-tree map see [Domains](domains.md); for the step-by-step message flow
<!-- openwiki: broken internal link [mcp-extension-flow.md] file "mcp-extension-flow.md" does not exist. Fix the href or restore the target, then delete this comment. -->

see [MCP Extension Flow](mcp-extension-flow.md).

## The explicit request/response chain

The runtime is a single, explicit chain:

```text
Agent -> MCP Server -> WebSocket Relay -> Browser Extension -> Browser Session
```

Every browser read or action is initiated by an MCP tool or resource call.
There is no background polling and no continuous push of page state. The
extension is reactive: it answers specific requests and returns specific
results. The result then flows back along the same chain to the agent.

```mermaid
flowchart LR
 Agent[AI Agent] --> MCP[MCP Server]
 MCP --> WS[WebSocket Relay]
 WS --> Ext[Browser Extension]
 Ext --> Browser[Current Browser Tab]

 Browser --> Ext
 Ext --> WS
 WS --> MCP
 MCP --> Agent
```

_The Agent→MCP→Relay→Extension→Browser chain. The browser remains the source of truth; responses flow back along the same path._

## Core components

### MCP server (`servers/mcp`)

The MCP server is the agent-facing API surface. It speaks the Model Context
Protocol over a streamable HTTP transport and exposes Brijio to agents as
tools, resources, a prompt, and skill resources.

- **Entrypoint and runtime.** `servers/mcp/src/index.ts` reads environment
  options and starts the HTTP server via `startBrijioMcpHttpServer` in
  `servers/mcp/src/http-server.ts`. The HTTP server listens on
  `http://<host>:<port>/mcp` (defaults `0.0.0.0:8788/mcp`) using the
  `StreamableHTTPServerTransport` from the MCP SDK.
- **Authentication.** Every request to the MCP endpoint is authenticated with a
  bearer token (`MCP_HTTP_AUTH_TOKEN`); requests without a valid token are
  rejected with `unauthorized`. The server also validates the `Origin` header
  against an allowed-origins list and serves a `/health` endpoint.
- **Surface.** `servers/mcp/src/mcp-server.ts` builds the `McpServer` and
  registers the tools (`list_browsers`, `read_current_page`, `click_element`,
  `fill_input`, `fill_editable`, `set_checked`, `select_options`,
  `submit_form`, `perform_batch`, `list_tabs`, `navigate_to_url`, `open_tab`,
  and others), page resources (`browser://page/current` and
  `browser://page/current/content/{index}`), skill resources, and the
  `brijio-context` session prompt.
- **Translation to relay.** Tool and resource handlers do not touch the
  browser directly. They call `servers/mcp/src/websocket-client.ts`, which opens
  a WebSocket connection to the relay, authenticates with the pairing token,
  sends a structured request envelope, and waits for the matching response by
  request ID (with a timeout). Tool results use a predictable structured
  shape: `{ ok: true, data }` or `{ ok: false, error: { code, message } }`.

<!-- openwiki: broken internal link [mcp-server.md] file "mcp-server.md" does not exist. Fix the href or restore the target, then delete this comment. -->

See [MCP Server](mcp-server.md) for the server surface in detail.

### WebSocket relay (`servers/websocket`)

The WebSocket relay is the local message router between agents (via the MCP
server) and browser extensions.

- **Entrypoint.** `servers/websocket/src/index.ts` reads `WEBSOCKET_HOST` and
  `WEBSOCKET_PORT` (defaults `0.0.0.0:8787`) and creates the server via
  `createWebSocketServer` in `servers/websocket/src/server.ts`.
- **Authentication and scoping.** Both extensions and the MCP server
  authenticate with the same pairing token (`BRIJIO_PAIRING_TOKEN`). On
  successful `auth`, the server records the role (`extension` or `mcp`) and a
  `scopeKey` derived from the token; clients can only see and route to peers
  in the same scope.
- **Presence.** After an extension authenticates, the relay sends a
  `browser_presence_request`; the extension replies with
  `browser_presence_announce`, which the relay stores in an in-memory presence
  map keyed by `scopeKey:browserInstanceId`. Presence is cleaned up when the
  socket closes.
- **Routing.** `list_browsers` is answered directly from the presence table.
  All other MCP requests are forwarded to the selected browser extension. If
  no `browserInstanceId` target is supplied and exactly one browser is online
  it is selected automatically; zero browsers returns `browser_unavailable`,
  more than one returns `ambiguous_browser_target`. Each forwarded request is
  recorded in a `pendingRequests` map keyed by `scopeKey:requestId` so the
  extension's response can be routed back to the originating MCP socket.
- **No content access.** The relay transports opaque envelopes. It does not
  need to (and does not) inspect message content to route; future end-to-end
  encryption is an explicit roadmap item precisely because the relay is not a
  trusted content endpoint.

<!-- openwiki: broken internal link [websocket-relay.md] file "websocket-relay.md" does not exist. Fix the href or restore the target, then delete this comment. -->

See [WebSocket Relay](websocket-relay.md) for routing and auth detail.

### Shared package (`packages/shared`)

`packages/shared` holds the protocol and browser-agnostic logic used by both
the server side and the extensions, so client and server never maintain
duplicate schemas.

- **Protocol.** `packages/shared/src/protocol.ts` is the canonical definition
  of the WebSocket envelope, roles, payloads (auth, presence, page
  context/content, actions, batch, downloads, screenshots, file upload,
  etc.), result types, and the `create*Envelope` / `parse*Envelope`
  helpers. `packages/shared/src/index.ts` re-exports the full surface.
- **Browser-agnostic extension logic.** The extensions are built around a
  shared `BrijioBackgroundController` and supporting modules (page-context
  extraction, page-content chunking, content handling, popup init/parsers,
  batch handling). Browser-specific code stays thin and only supplies the
  platform adapter (tabs, scripting, storage, downloads, and the
  client-side approval adapter).
- **Consumer boundary.** Change guidance (see below) requires protocol shapes
  and browser-agnostic behavior to live here, not be duplicated in
  `servers/*` or `clients/*`.

### Browser extensions (`clients/extensions/*`)

Chrome and Safari each provide a thin browser-specific adapter around the
shared logic. They connect only after explicit user action.

- **Chrome (`clients/extensions/chrome`).** The full implementation. Its
  background service (`clients/extensions/chrome/src/background.ts`) wires the
  shared `BrijioBackgroundController` to Chrome APIs and supplies a
  `createChromeApprovalAdapter` for client-side action approval. It also
  implements the regular-page host permission flow (`optional_host_permissions`
  requested at runtime).
- **Safari (`clients/extensions/safari`).** Safari Web Extension support with
  full Chrome feature parity, built on the same shared logic and Safari-specific
  adapters (accepted in ADR 0019). Safari grants broad host access at install
  rather than via runtime permission prompts, and uses a text-only status
  badge.
- **Firefox (`clients/extensions/firefox`).** A placeholder only. Firefox is
  planned but not implemented; the `clients/extensions/firefox/README.md`
  reserves the client boundary pending a future ADR. It contributes no
  runtime code.
- **Extension behavior.** On explicit user action the extension authenticates
  to the relay, announces browser presence (instance ID, label, browser/profile
  names, capabilities), sends keepalive messages every 20 seconds that carry
  no browser state, and answers explicit `get_page_context`,
  `get_page_content`, action, batch, and tab requests from the relay. Browser
  state is available only while the extension is connected.

<!-- openwiki: broken internal link [browser-extensions.md] file "browser-extensions.md" does not exist. Fix the href or restore the target, then delete this comment. -->

See [Browser Extensions](browser-extensions.md) for the extension model.

## Request flow

A typical end-to-end flow is:

1. The user starts the browser bridge from the extension UI (explicit action;
   no background auto-connect).
2. The extension authenticates to the WebSocket relay with the pairing token.
3. The relay sends a presence request; the extension announces browser
   presence.
4. The agent calls an MCP tool or resource on the MCP server (bearer-token
   authenticated).
5. The MCP server opens a relay WebSocket connection and sends a structured
   request envelope (with a request ID and optional `browserInstanceId`/`tabId`
   target).
6. The relay selects the target browser (or returns a routing error) and
   forwards the envelope to that extension's socket, recording the pending
   request.
7. The extension reads browser state or performs an approved action in the
   active tab, applying client-side approval for actions when configured.
8. The extension's structured response is routed back through the relay
   (matched by request ID) to the MCP server, which returns it to the agent.

This explicit request/response model is the core product boundary. It is
reinforced by the trust model in `docs/security/THREAT_MODEL.md` and the
capability contract in `docs/project/CAPABILITY_MATRIX.md`.

## Why this architecture exists

Brijio is intentionally not a remote-desktop or browser-cloning system. The
architecture exists to preserve authenticated sessions, reduce privacy
exposure, and keep browser control with the user. The threat model calls out
malicious agents, a compromised relay, network attackers, and malicious
websites; the mitigations are the explicit request/response protocol, no
continuous streaming by design, user-controlled browser connections,
progressive disclosure, least-privilege extension permissions, and a relay
that routes without requiring content access.

That is why the repo favors:

- short-lived, explicit requests over background monitoring;
- shared protocol types in `packages/shared` over duplicated client/server
  schemas;
- browser-agnostic logic in `packages/shared` with thin platform adapters at
  the edges;
- structured context first, then larger content on request (progressive
  disclosure).

## Non-negotiable invariants

These invariants (from `AGENTS.md`) shape the runtime and must be preserved:

- The user explicitly starts and stops the browser bridge.
- Browser state is available only while the user-controlled extension is
  connected.
- Every browser read or action is initiated by an explicit MCP tool or
  resource request — no continuous page, DOM, screenshot, history, or
  browser-state streaming.
- No silent background surveillance, cookie export, credential extraction,
  session cloning, or MFA interception.
- Authenticated, private browser and tab routing use explicit request IDs,
  structured errors, and timeouts; user-visible connection state and
  client-side action approval must not be bypassed.
- Prefer progressive disclosure: return structured context before larger
  page content or visual data.

## Change guidance

When changing architecture, decide which layer owns the behavior first
(these ownership rules come from `AGENTS.md`):

- **Protocol and data shape** changes belong in `packages/shared` — keep
  protocol definitions there and do not duplicate them in `servers/*` or
  `clients/*`.
- **Relay authentication, presence, and routing** changes belong in
  `servers/websocket`.
- **Agent-facing tools, resources, prompts, and skills** belong in
  `servers/mcp`; when tool behavior changes, update its tests, MCP
  registration, relevant skills under `servers/mcp/skills`, the capability
  matrix, and relevant OpenWiki workflow pages.
- **Browser capability** changes belong in the browser extensions and their
  shared adapters (`clients/extensions/chrome`, `clients/extensions/safari`),
  keeping adapters thin and shared behavior shared.

For a cross-cutting change, follow the full path:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

Preserve explicit per-call `browserInstanceId` and `tabId` targeting (no hidden
selected-browser or selected-tab session state), and keep the documented
active-tab fallback where `tabId` is optional. Re-read page context after
navigation or a mutation that can invalidate short-lived target IDs.

Changes that introduce or alter a product capability, a cross-package
protocol, an architectural boundary, authentication/authorization/privacy, or
browser routing/targeting/lifecycle semantics require an ADR under
`docs/architecture/decisions/` before implementation. Recent tab-targeting
decisions (`0060` explicit tab listing/selection and `0062` threading `tabId`
through the action stack) are the current authority on tab targeting.
