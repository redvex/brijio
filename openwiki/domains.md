---
type: "Reference"
title: "Major Domains"
openwiki_generated: true
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-0db3664b62cce837d1b4b364
    resource: repo://clients/apps/README.md
  - id: openwiki-source-5a60d3196588e015ba660b7b
    resource: repo://clients/extensions/chrome/package.json
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-71a0e8f6d491eb3a2c086e5e
    resource: repo://clients/extensions/safari/package.json
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
  - id: openwiki-source-c83ceec2d47257f066951051
    resource: repo://packages/shared/package.json
  - id: openwiki-source-265221f77947a8a08e9a018a
    resource: repo://packages/shared/src/index.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-475cb24dac2da48673b37928
    resource: repo://servers/websocket/package.json
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Major Domains

This repository is a pnpm workspace split across `packages/*`, `servers/*`, and `clients/extensions/*` (see [pnpm-workspace.yaml](../pnpm-workspace.yaml)). Within it there are seven clear domains that future agents should keep separate when making changes. Each maps to a package manifest or doc tree that is the authority for its name and boundary: `@brijio/shared`, `@brijio/websocket`, `@brijio/mcp`, `@brijio/chrome-extension`, and `@brijio/safari-extension` are the runtime packages; the rest are documentation domains.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->

```text
flowchart LR
  subgraph Packages
    SHARED["@brijio/shared<br/>protocol + browser-agnostic logic"]
  end
  subgraph Servers
    WS["@brijio/websocket<br/>relay: transport/auth/presence/routing"]
    MCP["@brijio/mcp<br/>agent-facing tools/resources/prompts/skills"]
  end
  subgraph Clients["Client extensions"]
    CHROME["@brijio/chrome-extension"]
    SAFARI["@brijio/safari-extension"]
  end
  SHARED --> WS
  SHARED --> MCP
  SHARED --> CHROME
  SHARED --> SAFARI
  MCP -.routes via.-> WS
  WS --> CHROME
  WS --> SAFARI
```

## 1. Shared protocol and browser-agnostic logic

**Package:** `@brijio/shared` — `packages/shared` (primary source `packages/shared/src/protocol.ts`)

This domain owns the data model and reusable logic that both servers and browser extensions depend on, and must **not** absorb transport, auth, or browser-specific behavior. Its manifest describes it as "Shared Brijio protocol types, message schemas, and browser-agnostic logic." The package re-exports the whole surface from a single entry point (`packages/shared/src/index.ts`).

`packages/shared/src/protocol.ts` defines:

- the WebSocket envelope (`WebSocketEnvelope`)
- the `extension` / `mcp` roles and auth/presence messages
- `BrowserCapability` names (e.g. `page_context`, `page_content`, `click`, `fill_input`, `navigate`, `batch`, `upload_file`, `download_status`, `fetch_resource`)
- `BrowserPresence` metadata and tab-listing shapes
- staged file upload and download/fetch status shapes

Beyond the protocol, the shared package holds the browser-agnostic implementations both extensions reuse: page-context extraction, page-content chunking, background controller logic, batch handling, popup helpers, timers, and logger utilities.

## 2. WebSocket relay

**Package:** `@brijio/websocket` — `servers/websocket` (primary source `servers/websocket/src/server.ts`)

This service is the transport and routing layer. It authenticates clients with the local pairing token and routes messages between the MCP server and connected browser extensions. It depends on `@brijio/shared` and `ws`; the manifest calls it the "Brijio WebSocket session router." It must **not** gain agent-facing tool semantics or browser-side parsing.

It is intentionally state-light: presence is runtime-only and disappears when the socket closes.

## 3. MCP server

**Package:** `@brijio/mcp` — `servers/mcp` (primary source `servers/mcp/src/mcp-server.ts`)

This is the agent-facing surface. It exposes browser resources, tool calls, prompts, and skills through the Model Context Protocol. It uses the WebSocket relay to reach connected browser extensions and returns structured results to the agent. Its dependencies are `@brijio/shared` (workspace) and `@brijio/websocket` (workspace), plus `@modelcontextprotocol/sdk` and `zod`.

The tool, resource, prompt, and skill inventory is the mutable product contract and is **not** duplicated here — see [docs/project/CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md) for the current capability list and browser support. Conceptually the server owns only agent-facing semantics; it must **not** own browser-specific adapters or the transport layer.

The server also ships a browser-friendly demo site under `servers/mcp/demo` and skill markdown under `servers/mcp/skills` (exposed to agents as `skill://{name}` resources).

## 4. Browser extensions

**Packages:** `@brijio/chrome-extension` (`clients/extensions/chrome`) and `@brijio/safari-extension` (`clients/extensions/safari`)

These packages implement the browser-side bridge. Both depend only on `@brijio/shared` for runtime logic and add a thin, browser-specific adapter layer. They differ in API surface and packaging, but share the same product rules:

- user-controlled activation
- explicit request/response behavior
- no continuous streaming
- page context before page content
- action targeting through short-lived IDs

Chrome is the first implementation (target `chrome116`, MV3 manifest). Safari is a parallel implementation with platform-specific manifests and MV2/MV3 differences; it produces separate iOS and macOS builds with `--external:browser` bundles and platform manifests. The extensions must **not** duplicate shared logic; they share behavior via `@brijio/shared`.

Firefox is **planned, not implemented**. `clients/extensions/firefox` is a stub README that reserves the client boundary and requires a separate ADR before implementation (see [clients/extensions/firefox/README.md](../clients/extensions/firefox/README.md)).

### Non-runtime client directories

`clients/apps` and `clients/test-page` are **demo/test fixtures, not runtime packages**. `clients/apps/README.md` reserves the folder for future desktop/mobile/web apps that do not exist yet. `clients/test-page` is a static test-page site used by the integration harness and demos; it is not part of the workspace package set.

## 5. Product and business framing

**Primary sources:** `docs/project/POSITIONING.md`, `docs/project/CAPABILITY_MATRIX.md`, `docs/project/ROADMAP.md`

These docs explain what Brijio is for and what it is not. The product is positioned around authenticated browser sessions, privacy, and explicit control, not generic browser automation. [docs/project/CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md) is the canonical product contract — every capability, its status, and its browser support live there, and this page intentionally points to it instead of copying the inventory.

## 6. Security and trust

**Primary sources:** [docs/security/THREAT_MODEL.md](../docs/security/THREAT_MODEL.md), `docs/security/TRUST_BOUNDARIES.md`, `docs/security/SECURITY_GUARANTEES.md`

Security docs explain the trust assumptions behind the bridge and why the project avoids credential export, browser cloning, and ambient browser surveillance. The threat model assumes agents, networks, cloud infrastructure, and third-party services may be imperfect or untrusted, and mitigates the malicious-agent, compromised-relay, network-attacker, and malicious-website threat actors through explicit request/response, no continuous streaming, user-controlled connections, and progressive disclosure.

## 7. Docs and design history

**Primary sources:** `docs/architecture/decisions/*`, `docs/artifacts/*`, `docs/project/*`

The docs tree contains the design history and the current product contract. ADRs under `docs/architecture/decisions/` are especially valuable when changing browser actions, protocol shapes, or connection behavior (for example, ADR 0019 established the shared extension package, ADR 0021 local pairing/presence routing, and ADR 0060 explicit tab listing and selection). `docs/artifacts/*` holds supporting reference material and historical write-ups.

## Practical rule for future changes

If a change touches more than one domain, update the **shared protocol or ADR first, then the relay/server, then the browser adapters**. This keeps the repo's explicit-contract style intact and reduces hidden coupling: `@brijio/shared` is depended on by both servers and extensions, so a protocol change propagates outward from the shared package rather than being patched in each adapter.
