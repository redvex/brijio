---
type: "Reference"
title: "Security and Trust Model"
description: "Brijio security posture: core trust assumptions, security goals, threat actors and mitigations, explicit non-goals, approval and exfiltration boundaries, and change guidance for authentication, routing, and browser-state exposure."
tags: [security, trust, authentication, approval, exfiltration, threat-model]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-992a62d4a0e989fc2da546d0
    resource: repo://docs/architecture/decisions/0048-client-side-action-approval.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-aae624fcff023b16e3665555
    resource: repo://docs/security/SECURITY_GUARANTEES.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
  - id: openwiki-source-0c22eda9f95dd622fb06ce00
    resource: repo://docs/security/TRUST_BOUNDARIES.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Security and Trust Model

Brijio connects remote AI agents to the authenticated browser session a user already
controls. Its security posture is defined by **explicit control and minimal trust**: the
user starts and stops the bridge, browser state is only available while the bridge is
connected, and every read or action is initiated by an explicit MCP tool call rather than
continuous streaming.

## Core trust assumptions

The trust model assumes the following ([docs/security/THREAT_MODEL.md](../docs/security/THREAT_MODEL.md#L52-L57)):

- The user **explicitly starts and controls** the browser connection; the bridge is
  inactive until the user connects the extension.
- **Authentication tokens are held only by authorized parties** — the pairing token by the
  extension and relay, the MCP auth token by the agent-facing MCP server and its clients.
- The **browser session belongs to the user**; Brijio operates inside the permissions the
  user has granted and never exports authenticated state out of it.
- The **relay transports messages without needing to inspect content**. Routing is
  authenticated but payload-content access is not a relay responsibility; end-to-end
  encryption is planned to harden this boundary ([docs/security/TRUST_BOUNDARIES.md](../docs/security/TRUST_BOUNDARIES.md#L19-L27)).

These assumptions frame where trust is placed and where it is minimized. Trust is placed in
the pairing token (browser identity), the MCP auth token (agent authorization), the relay
(routing between authenticated parties), the user (control of the browser session), and
the extension (reads structured DOM rather than evaluating page content). Trust is
**minimized** at the agent→browser, relay→payload, website→extension, and agent→credentials
boundaries ([docs/security/TRUST_BOUNDARIES.md](../docs/security/TRUST_BOUNDARIES.md#L40-L56)).

## Security goals

From the threat model ([docs/security/THREAT_MODEL.md](../docs/security/THREAT_MODEL.md#L6-L12)):

- Protect browser sessions
- Avoid credential exposure
- Minimize unnecessary data transfer
- Reduce trust in relay infrastructure
- Maintain user control

## Authentication model

Brijio uses two distinct token scopes, each authenticated at a different boundary.

**Pairing token (extension ↔ relay).** The extension authenticates its WebSocket connection
to the relay with a pairing token configured via `BRIJIO_PAIRING_TOKEN`
(`BRIJIO_TOKEN` is accepted as a backward-compatible alias). If unset, Brijio
auto-generates an ephemeral token and prints it to the console; tokens are regenerated on
every restart unless persisted in a `.env` file or `~/.brijio/.env`
([README.md](../README.md#L320-L338)). The relay accepts the configured token plus any
`additionalPairingTokens` passed in server options, building the accepted set as
`new Set([token, ...(options.additionalPairingTokens ?? [])])`
([servers/websocket/src/server.ts#L148-L153](../servers/websocket/src/server.ts#L148-L153)).
Unauthenticated messages are rejected with `auth_required`, and an unrecognized token
yields `auth_failed` ([servers/websocket/src/server.ts#L166-L189](../servers/websocket/src/server.ts#L166-L189)).

**Scope key.** After authentication the relay derives a `scopeKey` from the token
(`createScopeKey(message.payload.token)`). Presence, pending requests, and routing are all
keyed by `scopeKey`, so browsers and MCP consumers that authenticated with the same token
share a routing scope and cannot reach sessions authenticated under a different token
([servers/websocket/src/server.ts#L194-L227](../servers/websocket/src/server.ts#L194-L227)). The
MCP server derives the same `tokenScopeKey` to route to matching browsers
([servers/mcp/src/websocket-client.ts#L724](../servers/mcp/src/websocket-client.ts#L724)).

**MCP HTTP auth token (agent ↔ MCP server).** The MCP HTTP server authenticates agent
clients with a separate bearer token (`MCP_HTTP_AUTH_TOKEN`), distinct from the extension
pairing token, passed by the client in an `Authorization: Bearer …` header
([README.md](../README.md#L380-L390)). Like the pairing token, it is auto-generated if
unset and regenerated on restart unless persisted explicitly. This separation keeps
browser identity and agent authorization as independent credentials
([docs/security/TRUST_BOUNDARIES.md](../docs/security/TRUST_BOUNDARIES.md#L19-L22)).

## Threat actors and mitigations

The threat model calls out four classes of attacker
([docs/security/THREAT_MODEL.md](../docs/security/THREAT_MODEL.md#L14-L48)):

| Actor                 | Capability                                                                                              | Architectural mitigations                                                                                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Malicious agent**   | Tries to read data beyond what was requested, exfiltrate browser state, or perform unauthorized actions | Explicit request/response protocol; no continuous streaming by design; user-controlled browser connection; progressive disclosure limits exposure; client-side action approval |
| **Compromised relay** | Tries to inspect, modify, or log traffic between agent and browser                                      | Relay routes messages without requiring content access; user-controlled self-hosting; end-to-end encryption planned                                                            |
| **Network attacker**  | Sits on the path between agent, relay, and browser                                                      | TLS for all transports; authentication tokens for all connections; E2E encryption planned for defense in depth                                                                 |
| **Malicious website** | Tries to exploit the extension or inject content that misleads the agent                                | Least-privilege extension permissions; structured protocol prevents arbitrary code execution; page content is read as structured data, never evaluated                         |

The mitigations are architectural rather than purely defensive code patterns. The key
controls are: an **explicit request/response flow** where no data moves without a tool
call; **no continuous streaming** of pages, DOM, screenshots, or browser state; a
**user-controlled connection** that is inactive until the user connects and can be
disconnected at any time; **progressive disclosure** returning the minimum context needed;
and **client-side action approval** for mutating or exfiltrating operations.

## Client-side action approval boundary

Beyond the explicit-request boundary, selected mutating and exfiltrating actions require
**in-browser user approval** before they execute. This is the client-side action approval
control defined by ADR 0048 ([docs/architecture/decisions/0048-client-side-action-approval.md](../docs/architecture/decisions/0048-client-side-action-approval.md#L17-L44)):
`submit_form`, `fetch_resource`, and `download_file` require approval; other actions
(click, fill, check, select) do not. Each approval-gated action carries a unique
`actionUUID` and `approvalRequest: true`, and the extension renders an approval banner for
the user to **approve**, **approve_session** (reuse the grant for the same origin and action
type for the rest of the bridge connection), or **deny**
([docs/architecture/decisions/0048-client-side-action-approval.md](../docs/architecture/decisions/0048-client-side-action-approval.md#L149-L183)).
Pending actions and session grants are held in extension memory only and cleared when the
bridge disconnects; they are never persisted. Pending approvals time out before the local
MCP HTTP timeout and return a structured `approval_timeout` error to the agent. If the
active tab origin changes before execution, the action fails with `approval_origin_changed`.

This is a security control, not a convenience feature. Mutating actions such as form
submission and authenticated fetch can send user data to a site or trigger server-side
side effects, and must not gain silent background authority. Approval checks must not be
bypassed. For the runtime flow and error semantics, see
[Action approval](workflows/action-approval.md).

## Exfiltration-sensitive tools

Two tools sit at the exfiltration boundary and carry the approval control explicitly.

**`fetch_resource`** is an explicit **exfiltration risk**. It fetches a URL using the
browser's session cookies and credentials, streaming the authenticated response back to
the agent — exposing session-protected content that the agent could not otherwise reach.
The MCP server describes it as a high-risk tool that exposes session-protected content to
the agent ([servers/mcp/src/mcp-server.ts#L775-L782](../servers/mcp/src/mcp-server.ts#L775-L782)),
and the protocol marks these requests with `approvalRequest: true`
([servers/mcp/src/protocol.ts#L832-L852](../servers/mcp/src/protocol.ts#L832-L852)). The
request is gated by the client-side approval boundary; if the browser cannot perform the
fetch (for example, when CORS blocks it) it returns `cors_blocked`, and streaming responses
complete with `fetch_resource_complete` / `fetch_resource_error`
([servers/mcp/src/protocol.ts#L1432-L1490](../servers/mcp/src/protocol.ts#L1432-L1490)).

**`download_file`** initiates a file download in the browser
([servers/mcp/src/mcp-server.ts#L716-L748](../servers/mcp/src/mcp-server.ts#L716-L748)). Its
privacy boundary is **metadata-only**: the call may carry a suggested `filename` and a
`conflictAction`, but the extension only exposes the basename of the download — no local
filesystem path is reported back to the agent ([docs/architecture/decisions/0048-client-side-action-approval.md](../docs/architecture/decisions/0048-client-side-action-approval.md#L74-L81)). Like `fetch_resource`, it requires user approval.

Both tools' `actionUUID` and `approvalRequest` assignment is verified by shared protocol
tests ([servers/mcp/src/protocol.test.ts#L230-L270](../servers/mcp/src/protocol.test.ts#L230-L270)).

## Explicit non-goals

These are **product boundaries**, not missing features. Brijio intentionally does not
provide ([docs/project/CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md#L186-L203),
[docs/security/SECURITY_GUARANTEES.md](../docs/security/SECURITY_GUARANTEES.md)):

- **Cookie export** — no authentication or session cookies, no browser storage export.
- **Session cloning** — no duplicate authenticated environments; the user's browser remains
  the source of truth.
- **Browser mirroring** — not remote desktop software; no window mirroring or desktop
  streaming.
- **Continuous screenshots** — screenshots are only available on explicit request, never
  continuous.
- **Continuous DOM streaming** — data is exchanged only on explicit request.
- **Background surveillance** — the bridge is inactive until the user connects; keepalive
  messages contain no browser state.
- **Credential extraction** — password fields return `browser_error` on fill attempts;
  Brijio never exports passwords.
- **MFA interception** — MFA challenges belong to the user; Brijio does not intercept or
  relay them.

These boundaries are enforced as **non-negotiable product invariants**: do not add
continuous page/DOM/screenshot/history/browser-state streaming, silent background
surveillance, cookie export, credential extraction, session cloning, or MFA interception
([AGENTS.md](../AGENTS.md#L28-L49)). The extension is reactive: it answers explicit requests
and returns structured results, and does not publish ambient browser state.

## Change guidance

Many design choices in Brijio are **security choices**, not just implementation choices.
An ADR is required before implementing any change that touches authentication,
authorization, privacy, storage, a trust boundary, browser routing/targeting/lifecycle
semantics, or a dependency that materially changes the architecture
([AGENTS.md](../AGENTS.md#L51-L68)). When changing **authentication**, **routing**,
**browser-state exposure**, or **page-reading behavior**, re-check the security docs first:

- [docs/security/THREAT_MODEL.md](../docs/security/THREAT_MODEL.md)
- [docs/security/TRUST_BOUNDARIES.md](../docs/security/TRUST_BOUNDARIES.md)
- [docs/security/SECURITY_GUARANTEES.md](../docs/security/SECURITY_GUARANTEES.md)
- [docs/project/CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md)

The guiding rule for any new feature is: _does this expand trust in any party that should
not be trusted?_ If yes, the feature needs additional safeguards before it can be accepted
([docs/security/TRUST_BOUNDARIES.md](../docs/security/TRUST_BOUNDARIES.md#L66-L73)). In
particular, preserve user-visible connection state, configured client-side action approval,
explicit per-call browser/tab targeting, and the non-streaming, progressive-disclosure
request model — do not bypass approval checks or introduce hidden session state
([AGENTS.md](../AGENTS.md#L44-L49)).

## Related source files

- [docs/security/THREAT_MODEL.md](../docs/security/THREAT_MODEL.md)
- [docs/security/TRUST_BOUNDARIES.md](../docs/security/TRUST_BOUNDARIES.md)
- [docs/security/SECURITY_GUARANTEES.md](../docs/security/SECURITY_GUARANTEES.md)
- [docs/project/CAPABILITY_MATRIX.md](../docs/project/CAPABILITY_MATRIX.md)
- [docs/architecture/decisions/0048-client-side-action-approval.md](../docs/architecture/decisions/0048-client-side-action-approval.md)
- [AGENTS.md](../AGENTS.md)
- [README.md](../README.md)
- [Action approval](workflows/action-approval.md)
