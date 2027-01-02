---
type: "Reference"
title: "Major Domains"
description: "The major source domains in the Brijio monorepo and their ownership boundaries: shared protocol, WebSocket relay, MCP server, browser extensions, product framing, security, and design history. Includes the cross-layer change-order rule."
tags:
  ["domains", "ownership", "architecture", "cross-layer-changes", "monorepo"]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-40f5f962c5456b400be6ed92
    resource: repo://clients/extensions/chrome/README.md
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-4d09410afcbfa31fdd6833ec
    resource: repo://clients/extensions/safari/README.md
  - id: openwiki-source-ddecf2e5550aae0caa3b51ed
    resource: repo://docs/architecture/decisions/0019-safari-web-extension-and-shared-extension-package.md
  - id: openwiki-source-82dae6ecc2ead90ec4f6f7fa
    resource: repo://docs/architecture/decisions/0050-ios-safari-non-persistent-background.md
  - id: openwiki-source-f69a2741957d0592c2779376
    resource: repo://docs/architecture/decisions/0051-safari-platform-specific-builds.md
  - id: openwiki-source-3a9a453d50cda002ec878abd
    resource: repo://docs/architecture/decisions/0052-safari-client-reconnect-on-wake.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-a427fd56d2e816788e10b541
    resource: repo://docs/project/POSITIONING.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
  - id: openwiki-source-265221f77947a8a08e9a018a
    resource: repo://packages/shared/src/index.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Major Domains

Brijio is a user-controlled bridge between AI agents and the browser sessions
the user already controls. The monorepo separates that bridge into a few
distinct domains. Keeping these domains separate when changing code preserves
the repo's explicit-contract style and reduces hidden coupling.

The ownership boundaries below mirror the "Ownership and Cross-Layer Changes"
section of [AGENTS.md](../AGENTS.md).

## 1. Shared protocol and browser-agnostic logic

**Primary source:** `packages/shared`

This domain owns the data model and reusable logic that both servers and
browser extensions depend on. `packages/shared/src/index.ts` re-exports the
package's surface, including the protocol envelope, page-context extraction,
page-content chunking, the background controller, content handlers, timers,
popup helpers, and the logger.

`packages/shared/src/protocol.ts` defines the browser-agnostic contract that
crosses every layer:

- the WebSocket envelope and payload types
- the `extension` / `mcp` roles
- browser capability names
- browser presence metadata
- page-context and page-content shapes

Both the WebSocket relay and the MCP server depend on `@brijio/shared`. The MCP
package additionally keeps `servers/mcp/src/protocol.ts`, which defines
MCP-server-side envelope and tool-result types (for example `TabInfo` and the
tab-listing shape) and imports the `OpenTabResult` type from `@brijio/shared`
rather than redefining it. The shared package remains the canonical home for
protocol definitions; per AGENTS.md, protocol definitions live in
`packages/shared` and must not be duplicated.

## 2. WebSocket relay

**Primary source:** `servers/websocket`

This service is the transport and routing layer. It authenticates clients with
the local pairing token, records runtime presence, and routes messages between
the MCP server and connected browser extensions.

It is intentionally state-light. Presence is kept in an in-memory map keyed by
pairing-token scope and browser instance ID, and it disappears when the socket
closes. The relay forwards an extension's response to the requesting MCP peer
through a pending-request map; it does not echo the original request back to
the sender.

## 3. MCP server

**Primary source:** `servers/mcp`

This is the agent-facing surface. It exposes browser resources, tool calls,
prompts, and skills through the Model Context Protocol. It reaches connected
browser extensions through the WebSocket relay and returns structured results
to the agent.

Tool, resource, and prompt registration happens in
[servers/mcp/src/mcp-server.ts](../servers/mcp/src/mcp-server.ts), which wires
tools such as `list_browsers`, `list_tabs`, `read_current_page`,
`click_element`, `fill_input`, navigation, form actions, batch, download, fetch,
and screenshot capture. The server also ships a browser-friendly demo site
under `servers/mcp/demo` and skill markdown under `servers/mcp/skills` (one
directory per skill, loaded and exposed as `skill://{name}` resources).

## 4. Browser extensions

**Primary sources:** `clients/extensions/chrome`, `clients/extensions/safari`

These packages implement the browser-side bridge. They differ in API surface
and packaging but share the same product rules, enforced by the shared
background controller and content handlers:

- user-controlled activation
- explicit request/response behavior
- no continuous streaming
- page context before page content
- action targeting through short-lived IDs

Chrome is the first implementation and the reference client. Safari is a
parallel implementation that reuses `@brijio/shared` for browser-agnostic logic
and adds Safari-specific adapters for the `browser.*` WebExtension API and MV2
differences. Safari uses an MV2 background page (non-persistent on
iOS/iPadOS, persistent on macOS), a text-only connection badge, and broad host
permissions granted at install time. Platform-specific builds emit
`dist-ios/` and `dist-macos/` outputs, which are converted into Xcode projects
via Makefile targets. See ADRs [0019](../docs/architecture/decisions/0019-safari-web-extension-and-shared-extension-package.md),
[0050](../docs/architecture/decisions/0050-ios-safari-non-persistent-background.md),
[0051](../docs/architecture/decisions/0051-safari-platform-specific-builds.md),
and [0052](../docs/architecture/decisions/0052-safari-client-reconnect-on-wake.md)
for these decisions.

### Firefox (planned, not implemented)

`clients/extensions/firefox` is reserved but not implemented. The folder
exists to hold the client boundary for a future Firefox extension; its
packaging, permissions, and user-control behavior should be designed in a
separate ADR before implementation starts. The [capability matrix](../docs/project/CAPABILITY_MATRIX.md)
marks every browser capability as planned (`📋 Planned`) for Firefox, in
contrast to the implemented (`✅`) status for Chrome and Safari.

## 5. Product and business framing

**Primary sources:** root `README.md`, `docs/project/POSITIONING.md`,
`docs/project/CAPABILITY_MATRIX.md`

These docs explain what Brijio is for and what it is not. The product is
positioned around existing authenticated browser sessions, privacy, and
explicit user control — _giving an agent access to the browser the user
already controls_ — rather than generic browser automation, cookie sharing,
browser cloning, or session replication.

The capability matrix is the canonical product contract: it lists every
capability, its status, browser support, and intentional boundaries, and it
distinguishes product limitations from bugs.

## 6. Security and trust

**Primary sources:** `docs/security/THREAT_MODEL.md`,
`docs/security/TRUST_BOUNDARIES.md`,
`docs/security/SECURITY_GUARANTEES.md`

Security docs explain the trust assumptions behind the bridge. Brijio assumes
agents, networks, cloud infrastructure, and third-party services may be
imperfect or untrusted, and mitigates through an explicit request/response
protocol, user-controlled connection, progressive disclosure, and
self-hostable relay. The product deliberately avoids credential export,
session cloning, browser mirroring, continuous DOM or screenshot streaming,
background surveillance, and MFA interception.

## 7. Docs and design history

**Primary sources:** `docs/architecture/decisions/*`, `docs/artifacts/*`,
`docs/project/*`

The docs tree holds the design history and the current product contract.
ADRs under `docs/architecture/decisions` record the decisions behind browser
actions, protocol shapes, connection behavior, packaging, and platform
differences; they are especially valuable when changing anything that crosses
the boundaries above. Some ADR numbers appear twice in the directory (for
example 0036 and 0038); list existing ADRs and use the next unused number
before creating a new one.

## Cross-layer change order

When a change touches more than one domain, update the layers in this order:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

This keeps protocol definitions canonical in `packages/shared`, the relay and
MCP surface consistent, and browser adapters thin. In practice this means:
change the shared protocol or write the ADR first, then the relay and server,
then the browser adapters — and re-read page context after any navigation or
mutation that can invalidate short-lived target IDs.
