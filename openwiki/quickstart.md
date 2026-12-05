---
type: "Reference"
title: "OpenWiki Quickstart"
description: "Entry point for the Brijio OpenWiki knowledge base. Orients a coding agent to what the repository is, the MCP-WebSocket-extension runtime chain, the core product invariants, and routes tasks to the right architecture/workflow/operations page."
tags:
  [
    "overview",
    "routing",
    "architecture",
    "invariants",
    "mcp",
    "websocket",
    "browser-extension",
  ]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5a60d3196588e015ba660b7b
    resource: repo://clients/extensions/chrome/package.json
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-c83ceec2d47257f066951051
    resource: repo://packages/shared/package.json
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-668797a390c0d949bb6ac91d
    resource: repo://QUICKSTART.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-475cb24dac2da48673b37928
    resource: repo://servers/websocket/package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# OpenWiki Quickstart

Brijio connects remote AI agents to the browser session a user already
controls. Instead of launching a separate browser, cloning sessions, or
exporting cookies, Brijio makes the user's authenticated browser the source of
truth and exposes it to agents through explicit, on-demand requests. This page
is the routing entry point for the OpenWiki knowledge base: it orients a coding
agent to the repository shape, states the core invariants, and points at the
page that owns each detail. Keep this page short; deep facts live on the linked
pages.

[AGENTS.md](../AGENTS.md) is the authority for the product invariants and the
change workflow. When the wiki and the code disagree, source code and tests
win; report or fix the discrepancy rather than silently choosing one.

## What this repository is

A pnpm TypeScript monorepo (pnpm 10, Node 22+) for a user-controlled
browser-bridge product. The workspace has four working packages and one
reserved client boundary:

<!-- openwiki: broken internal link [../packages/shared] file "../packages/shared" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`packages/shared`](../packages/shared) — shared protocol types, message
  schemas, and browser-agnostic page-reading logic. Client and server never
  duplicate protocol shapes; this is where they live.

<!-- openwiki: broken internal link [../servers/websocket] file "../servers/websocket" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`servers/websocket`](../servers/websocket) — the WebSocket relay that routes
  requests between the MCP server and connected browser extensions.

<!-- openwiki: broken internal link [../servers/mcp] file "../servers/mcp" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`servers/mcp`](../servers/mcp) — the MCP server that exposes Brijio to agents
  as tools, resources, a prompt, and skill resources over a streamable HTTP
  transport.

<!-- openwiki: broken internal link [../clients/extensions/chrome] file "../clients/extensions/chrome" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`clients/extensions/chrome`](../clients/extensions/chrome) and

<!-- openwiki: broken internal link [../clients/extensions/safari] file "../clients/extensions/safari" does not exist. Fix the href or restore the target, then delete this comment. -->

[`clients/extensions/safari`](../clients/extensions/safari) — the browser-side
bridge adapters, built on shared logic with thin platform-specific layers.
<!-- openwiki: broken internal link [../clients/extensions/firefox] file "../clients/extensions/firefox" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`clients/extensions/firefox`](../clients/extensions/firefox) — a reserved
  boundary only; Firefox is planned but not implemented (see its `README.md`).

## How the pieces fit together

The runtime is a single explicit request/response chain:

```text
Agent → MCP Server → WebSocket Relay → Browser Extension → Browser Session
```

There is no background polling and no continuous push of page state. The
extension is reactive: it answers specific requests and returns structured
results, which flow back along the same chain to the agent. The user must
manually connect the extension before any browser state is available; agents
cannot start the bridge.

For the end-to-end message path including `tabId` threading and the
stale-target re-read rule, see
[MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md).

## Core product invariants

These invariants are non-negotiable and [AGENTS.md](../AGENTS.md) is the
authority. They shape every architectural decision and constrain every change:

- The user explicitly starts and stops the browser bridge.
- Browser state is available only while the user-controlled extension is
  connected.
- Every browser read or action is initiated by an explicit MCP tool or
  resource request — explicit request/response only.
- No continuous page, DOM, screenshot, history, or browser-state streaming.
- No cookie export, credential extraction, session cloning, or MFA
  interception; no silent background surveillance.
- Preserve authenticated, private browser and tab routing with explicit
  request IDs, structured errors, and timeouts.
- Preserve user-visible connection state and configured client-side action
  approval; do not bypass approval checks.
- Keep permissions minimal and document why each browser permission is needed.

## Task-routing map

Start with the overview, then follow the link that matches the task. Do not
treat this page as the canonical home for any detail.

### Architecture and runtime

- [Architecture Overview](architecture.md) — the explicit request/response
  chain, the four core components, the privacy/user-control invariants, and
  which layer owns which behavior.
- [MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md) — the
  end-to-end request path from an MCP tool call through the relay to the
  extension and back, including `tabId` threading and stale-target re-read.
- [WebSocket Relay](architecture/websocket-relay.md) — pairing-token auth,
  role-based connection state, `scopeKey` isolation, browser presence, pending
  request routing, browser selection, keepalive, and the health endpoint.
- [MCP Server Surface](architecture/mcp-server.md) — the agent-facing API:
  HTTP transport and bearer auth, tool/resource/prompt registration, the skill
  system, error-code forwarding, and the WebSocket-client request layer.
- [Browser Extension Adapters](architecture/browser-extensions.md) — the Chrome
  and Safari extensions as browser-side adapters: user-controlled activation,
  the shared background controller, content-script injection, permissions,
  popup/config, approval UX, and platform differences.
- [Protocol and Data Model Guide](data-and-protocol.md) — the canonical shared
  data structures and protocol shapes: the WebSocket envelope, auth/presence,
  browser capabilities, tab identity, page context/content, action results,
  batch, file upload, download/fetch, screenshot, and error codes.

### Source domains and ownership

- [Major Domains and Ownership](domains.md) — where each kind of behavior lives
  in the source tree, the cross-layer change path, and how to keep shared
  behavior shared.

### Workflows

- [Development Workflows](workflows.md) — common pnpm commands, per-package
  verification, protocol/browser-targeting change patterns, ADR and TDD
  conventions, and the integration test harness.
- [Multi-tab Workflow](workflows/multi-tab.md) — explicit per-call `tabId`
  targeting for reads, actions, batch operations, and navigation, including
  `list_tabs`, `open_tab`, and re-read-after-navigation rules.
- [Client-Side Action Approval Workflow](workflows/action-approval.md) — the
  cross-system approval workflow for selected browser-mutating actions:
  which actions require approval, the actionUUID/approvalRequest protocol, the
  extension-side approval UX, decisions, and timeout handling.

### Security and operations

- [Security and Trust Model](security.md) — trust assumptions, security goals,
  threat actors and mitigations, explicit non-goals, trust boundaries, and
  change guidance for auth/routing/browser-state exposure.
- [Operations and Local Runtime](operations.md) — running and deploying Brijio:
  the one-command dev runtime, token generation, `.env` configuration, the
  daemon install/lifecycle, network detection, print-config, and Docker
  profiles.

### Product contract

- [Capability Matrix](../docs/project/CAPABILITY_MATRIX.md) — the canonical
  product contract: every capability, its status, browser support, and what is
  intentionally unsupported.

<!-- openwiki: broken internal link [../docs/architecture/decisions] file "../docs/architecture/decisions" does not exist. Fix the href or restore the target, then delete this comment. -->

- [Architecture Decision Records](../docs/architecture/decisions) — the design
  history and accepted decisions. Write or update an ADR before implementing
  any change to a product capability, cross-package protocol, architectural
  boundary, or trust boundary; see [AGENTS.md](../AGENTS.md) for the full ADR
  workflow.

## Notes for future changes

- The source of truth for recent multi-tab behavior is ADR 0062 in
  `docs/architecture/decisions/`; if you change tool inputs or the extension
  request path, update the architecture page and the multi-tab workflow page
  together.
- Do not enumerate mutable tool inventories or repository trees here; route
  readers to the relevant pages instead. This page is the entry point, not the
  canonical home for detail.
