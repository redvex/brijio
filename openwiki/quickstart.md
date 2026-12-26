---
type: "Reference"
title: "OpenWiki Quickstart"
description: "Entry point for the Brijio OpenWiki knowledge base. Covers what the repository is, how the MCP-WebSocket-extension pieces fit together, the non-negotiable invariants, and where to go next by task."
tags: ["quickstart", "navigation", "overview", "brijio"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# OpenWiki Quickstart

Brijio is a **user-controlled bridge between remote AI agents and the browser
session the user already controls.** Instead of launching a separate browser,
cloning sessions, or exporting cookies, Brijio lets an agent collaborate with
the authenticated browser the user is already logged into. The design is
intentionally reactive: agents must explicitly request information, and the
browser never streams state on its own.

This is the navigation hub for the `openwiki/` knowledge base. It is short on
purpose — it routes you to the page that owns each detail rather than
duplicating it here.

## What this repository is

A pnpm TypeScript monorepo ([pnpm-workspace.yaml](../pnpm-workspace.yaml))
for a browser-bridge product, split across four runtime domains:

- **`packages/shared`** — shared protocol, data model, and browser-agnostic
  page-reading logic ([Major Domains](domains.md)).
- **`servers/mcp`** — agent-facing MCP tools, resources, prompts, and skills.
- **`servers/websocket`** — the relay: transport, auth, presence, and routing.
- **`clients/extensions/chrome`** and **`clients/extensions/safari`** — the
  browser-side bridge, each a thin adapter over `@brijio/shared`.

The mutable tool, resource, and capability inventory is the product contract,
not a wiki invariant — see
[CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md) for the current
list and browser support.

## How the pieces fit together

The runtime is a short, explicit request/response chain:

```text
Agent -> MCP Server -> WebSocket Relay -> Browser Extension -> Browser Tab
```

1. The user manually connects the browser extension to the relay.
2. An agent calls an MCP tool; the MCP server builds a protocol envelope and
   sends it to the relay.
3. The relay authenticates the peer, selects the connected extension by
   `browserInstanceId`, and forwards the envelope unchanged.
4. The extension's shared background controller dispatches to a browser
   adapter, which reads or acts on the targeted tab and returns a structured
   result.
5. The response flows back through the relay to the waiting MCP socket and is
   returned to the agent as MCP content.

For the full end-to-end path with source files, see
[MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md).

## Non-negotiable invariants

These hold across every change and are stated authoritatively in
[AGENTS.md](../AGENTS.md):

- The **user explicitly starts and stops** the bridge; browser state is
  available only while the user-controlled extension is connected.
- Every browser read or action is initiated by an **explicit MCP tool or
  resource request** — no continuous streaming of screenshots, DOM, history,
  or browser state.
- Targeting uses **explicit per-call `browserInstanceId` and `tabId`**; there
  is no hidden selected-tab or selected-browser session state. When `tabId`
  is omitted the system falls back to the active tab.
- **Preserve client-side action approval.** Do not bypass approval checks or
  the user-visible connection state.
- Re-read page context after navigation or a mutation that can invalidate
  short-lived target IDs.

## Task-routing map

Pick the page that owns your task:

| If you are changing…                               | Go to                                                                                                                            |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| the request path or protocol envelope              | [MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md) and [Protocol and Data Model Guide](data-and-protocol.md) |
| browser-side execution or adapters                 | [Browser Adapter and Page-Reading Pipeline](architecture/browser-adapter-pipeline.md)                                            |
| agent-facing tools, resources, or skills           | [MCP Tools, Resources, and Skills](integrations/mcp-tools-and-skills.md)                                                         |
| multi-tab or `tabId` targeting                     | [Multi-tab Workflow](workflows/multi-tab.md)                                                                                     |
| client-side action approval                        | [Client-Side Action Approval Workflow](workflows/action-approval.md)                                                             |
| the daemon, Docker, or dev environment             | [Runtime and Deployment](operations/runtime-and-deployment.md)                                                                   |
| tests                                              | [Test Strategy](testing/test-strategy.md)                                                                                        |
| security or trust boundaries                       | [Security and Trust Model](security.md)                                                                                          |
| common dev commands or cross-layer change patterns | [Workflows](workflows.md)                                                                                                        |

For the high-level component picture and change guidance by ownership layer,
see [Architecture Overview](architecture.md). For the seven source
domains and their boundaries, see [Major Domains](domains.md).

## External sources of truth

- [README.md](../README.md) — public setup, usage, and the capability summary.
- [AGENTS.md](../AGENTS.md) — agent instructions, invariants, change workflow,
  and verification commands.
- [CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md) — the canonical
  product contract: every capability, its status, and browser support.
