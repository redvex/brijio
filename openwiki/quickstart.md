---
type: Quickstart
title: OpenWiki Quickstart
description: Entry point for the Brijio OpenWiki knowledge base. Explains what the repository is, how the MCP server, WebSocket relay, and browser-extension pieces fit, and routes readers to the right architecture, concept, domain, workflow, operations, and integration pages.
tags: [quickstart, entrypoint, routing, architecture, mcp, websocket, extension]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-d9997f65a04e259507c45268
    resource: repo://docs/architecture/decisions/0063-open-tab-action.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# OpenWiki Quickstart

Brijio is a user-controlled, privacy-first bridge between remote AI agents and
the browser session a user already controls. Instead of giving the agent its own
browser, cloning sessions, or exporting cookies, Brijio lets the agent
collaborate with the authenticated browser the user is already running — while
the browser stays local and under the user's hand.

## The core product boundary

Brijio is intentionally **reactive**, not ambient. Three rules define the
boundary and everything in this wiki builds on them:

- The browser extension connects only after **explicit user action** (the user
  starts the bridge and enters the pairing token). It does not auto-attach.
- Agents ask through the **MCP server**. Every page read or action is initiated
  by an explicit MCP tool or resource request — there is no continuous
  streaming of screenshots, DOM, history, or browser state, and no background
  surveillance.
- Responses travel one explicit request at a time and return **structured**
  results; the browser remains the source of truth.

For the security reasoning behind these rules (the non-goals around cookie
export, session cloning, credential extraction, and MFA interception), see
[Security and Trust Model](security.md).

## How the pieces fit

Brijio is a pnpm TypeScript monorepo (see `pnpm-workspace.yaml` and
`package.json`). A single request flows through four owned systems plus the
browser itself:

```text
Agent  →  MCP Server (servers/mcp)  →  WebSocket Relay (servers/websocket)
        →  Browser Extension (clients/extensions/{chrome,safari})  →  Browser
```

Responses travel the same path in reverse. Each hop is request-scoped and
synchronous from the agent's point of view: the MCP server opens a fresh
WebSocket connection to the relay per request, the relay forwards to exactly
one connected extension socket, and the extension returns a result keyed by the
same request id.

The four owned systems and their responsibilities:

- **`servers/mcp`** (`@brijio/mcp`) — the only surface an AI agent sees. Exposes
  the MCP tool and resource inventory over HTTP Streamable HTTP transport, and
  translates each call into a one-shot WebSocket request to the relay. Owns no
  browser state.
- **`servers/websocket`** (`@brijio/websocket`) — a state-light, runtime-only
  relay that authenticates extension and MCP clients with a shared pairing
  token, tracks in-memory browser presence, and routes each request to the right
  extension socket. It persists nothing; presence disappears when a socket
  closes.
- **`clients/extensions/chrome` and `clients/extensions/safari`** — the
  browser-side bridge. Thin per-platform adapters over a shared
  `BrijioBackgroundController`; the only thing that touches the browser session.
- **`packages/shared`** — the shared protocol envelope and browser-agnostic
  page-reading logic used by all of the above.

For the end-to-end request path and the canonical source files behind it, see
[Architecture: MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md).

## Where to go next

Pick the page for the kind of question you have:

**Big picture and runtime architecture**

- [Architecture Overview](architecture/overview.md) — the high-level runtime
  chain and the component-ownership map.
- [MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md) — the
  end-to-end request path, `tabId` threading, and active-tab fallback.
- [WebSocket Relay](architecture/websocket-relay.md) — pairing-token auth,
  `scopeKey` isolation, presence tracking, and pending-request routing.

**Protocol and page model**

- [Protocol and Data Model](concepts/protocol-and-data.md) — the canonical
  `WebSocketEnvelope` and shared message shapes in `packages/shared`.
- [Page Context, Content, and Stale-ID Safety](concepts/page-context-and-stale-ids.md)
  — progressive disclosure and the short-lived `pageContextId` /
  `visibleContextId` system that keeps target IDs safe.

**Per-component ownership**

- [MCP Server Domain](domains/mcp-server.md) — the agent-facing tool inventory,
  env/config resolution, and structured result/error contract.
- [Browser Extension Domain](domains/browser-extensions.md) — Chrome and Safari
  adapters, shared controller, content-script injection, and user-controlled
  activation.

**Workflows**

- [Multi-tab Workflow](workflows/multi-tab.md) — explicit per-call `tabId`
  targeting, `list_tabs` / `open_tab`, and the active-tab fallback.
- [Development Workflow](workflows/development.md) — pnpm commands, per-package
  verification, the ADR workflow, and cross-layer change patterns.

**Operations**

- [Daemon, Config, and Operations](operations/daemon-and-config.md) — the
  `brijio` CLI, env-file config, the `doctor` preflight checks, and Docker
  profiles.

**Integrations**

- [Skills System](integrations/skills.md) — how `servers/mcp/skills` skill
  directories become MCP resources and a session-start prompt.

## External sources of truth

This wiki is just-in-time navigation, not a copy of the canonical records. For
authoritative facts, go to the source:

- [`docs/project/CAPABILITY_MATRIX.md`](../docs/project/CAPABILITY_MATRIX.md) —
  the canonical product contract: every capability's status (implemented,
  experimental, planned, or intentionally unsupported), browser support, and
  limits. Do not duplicate its contents here.

<!-- openwiki: broken internal link [../docs/architecture/decisions] file "../docs/architecture/decisions" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`docs/architecture/decisions`](../docs/architecture/decisions) — the
  architectural-decision records (ADRs) that define design history and the
  boundary decisions behind the current behavior. Key multi-tab work lives in
  ADR 0062 (thread `tabId` through the action stack) and ADR 0063 (`open_tab`).
- [`AGENTS.md`](../AGENTS.md) — agent instructions, the non-negotiable product
  invariants, ownership boundaries, and the change workflow.
- [`README.md`](../README.md) — public setup, run options (npx / daemon /
  Docker), and environment variables.

## Notes for future changes

- Keep this page short. It is the routing entrypoint, not the canonical home
  for any detail — link out instead of duplicating.
- If a tool input or the extension request path changes, update the
  architecture page and the relevant workflow page together, and re-check
  `docs/project/CAPABILITY_MATRIX.md` for status changes.
- The cross-layer change path for protocol or capability edits is documented in
  [Development Workflow](workflows/development.md) and `AGENTS.md`; follow it
  before touching shared shapes.
