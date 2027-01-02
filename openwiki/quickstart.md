---
type: "Reference"
title: "OpenWiki Quickstart"
description: "Entry point for the Brijio OpenWiki. States what the repo is, how the MCP-WebSocket-extension pieces fit together, the reactive request/response runtime model, and routes readers to the architecture, protocol, workflow, and security pages by task type."
tags: ["quickstart", "entry-point", "architecture", "monorepo", "routing"]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-ddecf2e5550aae0caa3b51ed
    resource: repo://docs/architecture/decisions/0019-safari-web-extension-and-shared-extension-package.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# OpenWiki Quickstart

Brijio connects remote AI agents to the browser session a user already controls.
Instead of launching a separate browser, cloning sessions, exporting cookies, or
streaming screenshots, the agent collaborates with the authenticated browser the
user is already using. The system is intentionally **reactive**: the browser
extension connects only after explicit user action, and agents must ask for
browser state or perform actions through explicit, request/response tool calls.
The product framing and non-goals live in the [root README](../README.md) and the
[capability matrix](../docs/project/CAPABILITY_MATRIX.md), the canonical product
contract for what is implemented, planned, and intentionally unsupported.

## What this repository is

A pnpm TypeScript monorepo (package manager `pnpm@10.32.1`, `node>=22.0.0`) for a
browser-bridge product. The workspace is declared in
[pnpm-workspace.yaml](../pnpm-workspace.yaml) as `packages/*`, `servers/*`, and
`clients/extensions/*`; treat [package.json](../package.json) as the authority for
commands rather than copying any inventory here. The workspace packages are:

<!-- openwiki: broken internal link [../packages/shared] file "../packages/shared" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`packages/shared`](../packages/shared) — shared protocol and browser-agnostic
  logic. The single source of truth for cross-package protocol shapes
  (`packages/shared/src/protocol.ts`).

<!-- openwiki: broken internal link [../servers/websocket] file "../servers/websocket" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`servers/websocket`](../servers/websocket) — the relay: authenticates clients,
  tracks in-memory presence, routes messages between the MCP server and
  connected browser extensions.

<!-- openwiki: broken internal link [../servers/mcp] file "../servers/mcp" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`servers/mcp`](../servers/mcp) — the agent-facing surface: exposes MCP tools,
  resources, prompts, and skills; reaches browsers through the relay.

<!-- openwiki: broken internal link [../clients/extensions/chrome] file "../clients/extensions/chrome" does not exist. Fix the href or restore the target, then delete this comment. -->

- [`clients/extensions/chrome`](../clients/extensions/chrome) and

<!-- openwiki: broken internal link [../clients/extensions/safari] file "../clients/extensions/safari" does not exist. Fix the href or restore the target, then delete this comment. -->

[`clients/extensions/safari`](../clients/extensions/safari) — the browser-side
bridge. Chrome is the reference client (MV3); Safari reuses `@brijio/shared`
with platform-specific adapters (MV2).

- `clients/extensions/firefox` is reserved but not implemented; see
  [Major Domains](domains.md).

## How the pieces fit together

The runtime is a single explicit chain:

```text
Agent -> MCP Server -> Brijio Relay (WebSocket) -> Browser Extension -> Browser Session
```

The basic request/response path is:

1. The user manually connects the browser extension (paired with a local token).
2. The MCP server receives a tool call from an agent.
3. For that call it opens a fresh WebSocket to the relay, authenticates, and
   sends a targeted request envelope.
4. The relay routes the request to the connected extension for that browser
   instance (and, when supplied, to a specific `tabId`).
5. The extension reads or acts on the browser tab and returns a structured
   result the relay forwards back to the MCP server and the agent.

Responses ride the same chain in reverse. There is no persistent MCP-to-relay
connection and no continuous browser streaming; each tool call is independent,
which is what makes the design reactive rather than a browser-clone or
remote-desktop model.

## Where to go next

Pick the page that matches the task. This is the routing map for the OpenWiki.

| Task                                                                             | Start here                                                             |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Understand the end-to-end runtime chain and component ownership                  | [Architecture Overview](architecture.md)                               |
| Trace one request through MCP -> relay -> extension and back, edit across layers | [MCP ↔ WebSocket ↔ Extension Flow](architecture/mcp-extension-flow.md) |
| Read or change a cross-package protocol shape (envelope, presence, tabs, errors) | [Protocol and Data Model Guide](data-and-protocol.md)                  |
| Find which package owns a concern and the cross-layer change order               | [Major Domains](domains.md)                                            |
| Understand trust boundaries, threat classes, and explicit non-goals              | [Security and Trust Model](security.md)                                |
| Run pnpm commands, follow the ADR-first / TDD change workflow                    | [Workflows](workflows.md)                                              |
| Target a specific tab (`list_tabs` -> choose `tabId` -> thread it)               | [Multi-tab Workflow](workflows/multi-tab.md)                           |
| Add or change a browser-mutating action that needs user approval                 | [Client-Side Action Approval Workflow](workflows/action-approval.md)   |

For product scope, browser support status, and intentional boundaries, read the
[capability matrix](../docs/project/CAPABILITY_MATRIX.md). For the headline product
framing, read the [root README](../README.md).

## Notes for future changes

- Keep this page short; it is the entrypoint, not the canonical home for details.
- If you change tool inputs, the extension request path, or a protocol shape,
  update the relevant linked page (architecture, protocol, or the matching
  workflow page) together with the source — and follow the cross-layer change
  order in [Major Domains](domains.md).
