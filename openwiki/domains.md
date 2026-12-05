---
type: "Ownership Map"
title: "Major Domains and Ownership"
description: "Where each kind of behavior lives in the Brijio monorepo, who owns each source domain, the cross-layer change path, and the rules that keep shared behavior shared."
tags: ["domains", "ownership", "monorepo", "cross-layer", "adapters"]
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
  - id: openwiki-source-71a0e8f6d491eb3a2c086e5e
    resource: repo://clients/extensions/safari/package.json
  - id: openwiki-source-b7358bac5e08b21894e5a4c3
    resource: repo://docs/architecture/decisions/0001-initial-project-skeleton.md
  - id: openwiki-source-18b072a4ffeceeed4e9566a3
    resource: repo://docs/artifacts/first-mcp-page-context-resource.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-a427fd56d2e816788e10b541
    resource: repo://docs/project/POSITIONING.md
  - id: openwiki-source-aae624fcff023b16e3665555
    resource: repo://docs/security/SECURITY_GUARANTEES.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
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
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-48524485166ed3cd7c7732bd
    resource: repo://servers/websocket/src/index.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Major Domains and Ownership

This page is the **source-map and ownership** view of the repository: where each
kind of behavior lives and which package owns it. It is deliberately distinct
from [Architecture](architecture.md), which describes how the system _runs_ at
runtime. Here we care about _where code lives_ and _who is allowed to change
what_, so cross-layer changes stay ordered and shared behavior stays shared.

The repository is a pnpm workspace with three package groups — `packages/*`,
`servers/*`, and `clients/extensions/*` — plus a documentation tree. Behavior
falls into seven domains.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->

```text
flowchart TD
  subgraph Shared["1. Shared protocol and browser-agnostic logic"]
    SH["packages/shared"]
  end
  subgraph Servers["Server domains"]
    WS["2. WebSocket relay<br/>servers/websocket"]
    MCP["3. MCP server<br/>servers/mcp"]
  end
  subgraph Clients["4. Browser extensions"]
    CH["Chrome adapter<br/>clients/extensions/chrome"]
    SF["Safari adapter<br/>clients/extensions/safari"]
    FF["Firefox placeholder<br/>clients/extensions/firefox"]
  end
  subgraph Docs["Documentation domains"]
    PROD["5. Product framing<br/>README, docs/project"]
    SEC["6. Security and trust<br/>docs/security"]
    HIST["7. Design history<br/>docs/architecture/decisions, docs/artifacts"]
  end
  SH --> WS
  SH --> MCP
  SH --> CH
  SH --> SF
  WS --> MCP
```

The diagram shows the ownership and dependency direction: the shared package is
the common root that the two servers and the browser adapters all depend on,
while the relay sits between the MCP surface and the extensions at runtime.

## 1. Shared protocol and browser-agnostic logic

**Owner:** `packages/shared` (package `@brijio/shared`)

This domain owns the data model and reusable logic that both servers and
browser extensions depend on. Its public surface is re-exported from
`packages/shared/src/index.ts` and includes:

- `protocol.ts` — the canonical protocol shapes: the WebSocket envelope,
  auth and presence messages, browser capability names, browser presence
  metadata, tab-listing shapes, staged file upload messages, download and
  fetch status shapes, and the action/error envelopes.
- `background-controller.ts` — `BrijioBackgroundController`, the shared
  controller that owns connection state, the approval state machine, timeouts,
  and all action orchestration. The browser extensions are thin adapters
  around this controller; they do not re-implement its logic.
- page-context extraction, page-content chunking, page reading, content
  handlers, batch handling, popup helpers, bridge settings, timers, and the
  logger.

**Ownership rule:** protocol definitions live **only** in `packages/shared`.
Do not duplicate envelope, capability, presence, or action shapes in the
servers or extensions. When a protocol shape changes, this package changes
first.

## 2. WebSocket relay

**Owner:** `servers/websocket` (package `@brijio/websocket`)

This service is the transport and routing layer. It authenticates clients with
the local pairing token, tracks connected browser extensions, and routes
messages between the MCP server and extensions. It is intentionally
state-light: presence is runtime-only and disappears when the socket closes.
The relay authenticates both sides but does not need to inspect message
payloads to route them.

**Ownership rule:** relay authentication, presence, and routing belong here.
New routing or presence behavior is designed against ADRs (for example the
local pairing/presence/routing decision) before implementation.

## 3. MCP server

**Owner:** `servers/mcp` (package `@brijio/mcp`, published as `brijio`)

This is the agent-facing surface. It exposes browser resources, tool calls,
prompts, and skills through the Model Context Protocol, uses the WebSocket
relay to reach connected browser extensions, and returns structured results to
the agent. Tool implementations (`*-tool.ts`), the MCP registration/server
(`mcp-server.ts`), the HTTP server, daemon, doctor, and config printing all
live here. The server also ships a browser-friendly demo site under
`servers/mcp/demo` and skill markdown under `servers/mcp/skills`.

**Ownership rule:** agent-facing tools, resources, prompts, and skills belong
here. When tool behavior changes, update its tests, MCP registration, the
relevant skills, the capability matrix, and the relevant workflow pages.

## 4. Browser extensions

**Owners:** `clients/extensions/chrome` (`@brijio/chrome-extension`) and
`clients/extensions/safari` (`@brijio/safari-extension`)

These packages implement the browser-side bridge. They share the same product
rules as the rest of the system — user-controlled activation, explicit
request/response behavior, no continuous streaming, page context before page
content, and action targeting through short-lived IDs — and they are built as
**thin adapters** over the shared controller in `packages/shared`. Chrome is
the first implementation; Safari is a parallel implementation with
platform-specific manifests and MV2/MV3 differences (including iOS/macOS
platform-specific builds).

`clients/extensions/firefox` is **placeholder-only**: it contains only a
README reserving the client boundary for a future Firefox extension. Firefox
packaging, permissions, and user-control behavior must be designed in a
separate ADR before any implementation starts.

**Ownership rule:** browser-specific integration belongs in the extensions;
keep adapters thin and shared behavior shared. Consider both Chrome and
Safari for shared browser behavior, and document and test intentional platform
differences.

## 5. Product and business framing

**Owners:** `README.md`, `docs/project/POSITIONING.md`,
`docs/project/CAPABILITY_MATRIX.md`, `docs/project/ROADMAP.md`

These docs explain what Brijio is for and what it is not. The product is
positioned around authenticated browser sessions, privacy, and explicit
control — remote agents, local browser, no shared credentials — rather than
generic browser automation. The capability matrix is the canonical product
contract for capability and support status, and is the authority on which
features are implemented, planned, or intentionally unsupported.

## 6. Security and trust

**Owners:** `docs/security/THREAT_MODEL.md`,
`docs/security/TRUST_BOUNDARIES.md`, `docs/security/SECURITY_GUARANTEES.md`

Security docs define the trust boundaries behind the bridge (agent ↔ MCP
server ↔ relay ↔ extension ↔ browser session), the security guarantees
(no cookie/credential export, no session cloning, no continuous monitoring),
and the threat actors and mitigations. They explain why the project avoids
credential export, browser cloning, and ambient browser surveillance, and why
the relay routes without requiring content inspection.

## 7. Docs and design history

**Owners:** `docs/architecture/decisions/*`, `docs/artifacts/*`

The docs tree holds the design history and the current product contract. ADRs
under `docs/architecture/decisions` are the architectural decision record and
are especially valuable when changing browser actions, protocol shapes, or
connection behavior; `docs/artifacts` holds completed feature and operational
explanations. AGENTS.md requires an ADR before implementation for new product
capabilities, cross-package protocols, architectural boundaries, auth/privacy
changes, browser routing/lifecycle semantics, or materially new dependencies.

## Cross-layer change path

When a change touches more than one domain, follow the explicit path from
AGENTS.md so the repo's explicit-contract style stays intact:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

```mermaid
flowchart LR
  P["shared protocol"] --> R["WebSocket relay"]
  R --> M["MCP surface"]
  M --> C0["shared controller"]
  C0 --> C1["Chrome adapter"]
  C1 --> C2["Safari adapter"]
  C2 --> T["integration tests"]
```

The diagram shows the ordering: the shared protocol changes first, then the
relay and MCP surface that depend on it, then the shared controller and the
two browser adapters that consume the controller, and finally the integration
tests that verify the whole stack.

### Practical change rule

Update the **shared protocol or the relevant ADR first**, then the
relay/server, then the browser adapters, then tests. Additional rules that
keep coupling explicit:

- Keep protocol definitions in `packages/shared`; do not duplicate them.
- Preserve explicit per-call browser and `tabId` targeting. Do not introduce
  hidden selected-browser or selected-tab session state.
- When `tabId` is optional, preserve the documented active-tab fallback unless
  an accepted ADR changes it.
- Re-read page context after navigation or a mutation that can invalidate
  short-lived target IDs.
- When tool behavior changes, update its tests, MCP registration, relevant
  skills, the capability matrix, and relevant workflow pages.
- Consider both Chrome and Safari for shared browser behavior, and document
  and test intentional platform differences.

### Verification by domain

Each domain has its own check/test commands; run the smallest set that covers
the change. See [Workflows](workflows.md) for the full verification flow.
