---
type: "Reference"
title: "Security and Trust Model"
description: "Brijio security posture: core trust assumptions, trust boundaries, security goals, threat classes, explicit non-goals, non-negotiable product invariants, and change guidance for authentication, routing, and browser-state exposure."
tags: [security, trust-model, threat-model, authentication, privacy]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-aae624fcff023b16e3665555
    resource: repo://docs/security/SECURITY_GUARANTEES.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
  - id: openwiki-source-0c22eda9f95dd622fb06ce00
    resource: repo://docs/security/TRUST_BOUNDARIES.md
  - id: openwiki-source-bc65bb054d93f6f2010c5def
    resource: repo://packages/shared/src/content-handler.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Security and Trust Model

Brijio is built around explicit control and minimal trust. The security model
is architectural before it is defensive: the extension is reactive, every read
and action is initiated by an explicit MCP request, and the browser remains the
user's authenticated, local session. The result is that most threats are
mitigated by what the product _refuses to do_ — continuous streaming, cookie
export, credential extraction, background surveillance — rather than by
detection logic layered on top of otherwise permissive behavior.

## Core trust assumptions

The threat model (`docs/security/THREAT_MODEL.md`) and trust boundaries
(`docs/security/TRUST_BOUNDARIES.md`) state the assumptions the design relies
on:

- The user explicitly starts and controls the browser connection.
- Authentication tokens are kept secret by the authorized parties that hold
  them.
- The browser session belongs to the user; Brijio does not create a parallel
  authenticated environment.
- The relay transports messages between authenticated parties without needing
  to inspect message payloads.

These assumptions are deliberately narrow. The design does **not** assume that
agents behave well, that the network is private, that the cloud relay is
trustworthy as a data processor, or that website content is safe to execute.

## Trust boundaries and how they are enforced

Brijio separates four boundaries, each authenticated independently and each
minimizing trust in the other side.

```mermaid
flowchart TD
  Agent["AI Agent"]
  MCP["MCP Server"]
  WS["Brijio Relay"]
  Ext["Browser Extension"]
  Tab["Browser Tab / Page"]

  Agent -- "Bearer token (MCP_HTTP_AUTH_TOKEN)" --> MCP
  MCP -- "same pairing token scope" --> WS
  WS -- "pairing token (BRIJIO_PAIRING_TOKEN)" --> Ext
  Ext -- "read structured DOM, no evaluation" --> Tab
```

_Trust boundaries: the MCP HTTP boundary is authenticated by a separate bearer
token from the extension pairing token; the relay routes by token-derived scope
key without inspecting payloads; the extension reads page data as structured
context, not as code._

### Agent ↔ MCP server

The agent trusts the MCP server to relay requests accurately and return
responses without modification. The MCP server does **not** trust the agent:
every request is validated against the protocol specification, and the HTTP
transport rejects any request whose `Authorization` header is not exactly
`Bearer <MCP_HTTP_AUTH_TOKEN>` with a 401. There is no IP allowlist; the bearer
token is the security boundary, which is why the server can bind `0.0.0.0` for
Tailscale-style remote access without additional host filtering.

### MCP server ↔ Brijio relay

The MCP server and the relay authenticate with the same pairing token
(`BRIJIO_PAIRING_TOKEN`), but the relay does not trust the MCP server to be
well-behaved — it only trusts that it is an authorized consumer for the same
token scope. When a client authenticates, the relay derives a `scopeKey` as the
SHA-256 hash of the presented token (`createScopeKey`) and stores all presence
and pending-request state under that key. Two parties that present the same
pairing token share a scope; parties with different tokens are isolated even
when the relay process is shared.

### Relay ↔ browser extension

The relay and extension authenticate with the pairing token. The relay routes
messages between authenticated parties and does not require content access to
do so. The extension does **not** trust the relay to protect data
confidentiality: the relay is treated as a transport, and end-to-end encryption
(planned) will make this boundary stronger by ensuring the relay cannot inspect
payloads even if it wanted to.

### Browser extension ↔ browser session

The extension operates inside the user's browser with only the permissions the
user has granted. It does **not** trust web page content: page data is read as
structured context (URL, title, headings, links, forms, editables, actions,
chunked readable text) and is never evaluated as code. Disabled targets are
rejected (`target_disabled`) rather than silently worked around, and the
extension follows a least-privilege permission model.

## Security goals

`docs/security/SECURITY_GUARANTEES.md` and `docs/security/THREAT_MODEL.md`
define the guarantees the product is designed to provide:

- **Protect browser sessions.** The authenticated session stays local; Brijio
  does not export cookies, clone sessions, or mirror windows.
- **Avoid credential exposure.** Brijio does not collect passwords, passkeys, or
  MFA codes, and `fill_input` rejects `type="password"` fields.
- **Minimize unnecessary data transfer.** Progressive disclosure returns
  structured context first; larger page content or visual data is returned only
  when explicitly requested.
- **Reduce trust in relay infrastructure.** The relay is intended as transport,
  not as a data processor; self-hosting is supported.
- **Maintain user control.** The user starts and stops the bridge; the agent only
  gets access through explicit requests while the extension is connected.

## Threat classes and mitigations

The threat model calls out four classes of attacker. The mitigations are
architectural — explicit request/response, user-controlled connections,
progressive disclosure, no continuous streaming — not heuristics that classify
bad behavior after the fact.

| Threat                       | What it tries                                                                          | Architectural mitigation                                                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Malicious agent**          | Read beyond what was requested, exfiltrate browser state, perform unauthorized actions | Explicit request/response protocol; no continuous streaming by design; user-controlled connection; progressive disclosure limits per-request exposure |
| **Compromised relay server** | Inspect, modify, or log traffic between agent and browser                              | Relay routes by token-derived scope key without requiring content access; user-controlled infrastructure allows self-hosting; E2E encryption planned  |
| **Network attacker**         | Intercept or tamper with traffic on the network path                                   | TLS for transports; separate authentication tokens for all connections; E2E encryption planned as defense in depth                                    |
| **Malicious website**        | Exploit the extension or inject content that misleads the agent                        | Least-privilege extension permissions; structured protocol prevents arbitrary code execution; page content is read, not evaluated                     |

## Non-negotiable product invariants

From `AGENTS.md`, these invariants are binding on every change:

1. The user explicitly starts and stops the browser bridge.
2. Browser state is available only while the user-controlled extension is
   connected.
3. Every browser read or action is initiated by an explicit MCP tool or
   resource request.
4. No continuous page, DOM, screenshot, history, or browser-state streaming.
5. No silent background surveillance, cookie export, credential extraction,
   session cloning, or MFA interception.
6. No persisting page content unless an accepted ADR explicitly requires it.
7. Preserve authenticated, private browser and tab routing with explicit
   request IDs, structured errors, and timeouts.
8. Preserve user-visible connection state and configured client-side action
   approval; do not bypass approval checks.
9. Keep permissions minimal and document why each browser permission is needed.
10. Prefer progressive disclosure: return structured context before larger page
    content or visual data.

The extension is reactive: it answers explicit requests and returns structured
results; it does not publish ambient browser state.

## Explicit non-goals

These are product boundaries, not missing features. The capability matrix
(`docs/project/CAPABILITY_MATRIX.md`) marks each as 🚫 Intentionally
unsupported, and `docs/security/SECURITY_GUARANTEES.md` restates them as
guarantees Brijio is designed _not_ to provide:

- **Cookie export** — Brijio does not export authentication cookies, session
  cookies, or browser storage. The browser session remains local.
- **Session cloning** — Brijio operates on the browser session the user already
  controls; it does not create duplicate authenticated environments.
- **Browser mirroring** — Brijio is not remote desktop software; it does not
  mirror windows, stream desktops, or provide remote desktop access.
- **Continuous screenshots** — screenshots, when added, will be explicit and
  logged, never automatic.
- **Continuous DOM streaming** — data is exchanged only on explicit request;
  agents poll `read_current_page` rather than receiving pushed updates.
- **Background surveillance** — the bridge is inactive until the user connects;
  keepalive messages carry no browser state.
- **Credential extraction** — Brijio does not collect passwords, passkeys, or
  MFA codes; password fields are blocked at the action layer.
- **MFA interception** — MFA challenges belong to the user; Brijio does not
  intercept them.

## Change guidance

Many design choices in Brijio are security choices, not just implementation
choices. Before changing any of the following, re-check the security docs first
and keep the invariants above intact:

- **Authentication** — the pairing token authenticates the extension ↔ relay
  boundary; a separate MCP HTTP bearer token authenticates the agent ↔ MCP
  boundary. Do not collapse the two tokens into one shared secret without
  considering scope isolation. Do not weaken the `Bearer` check or add IP
  allowlists as a substitute.
- **Routing** — the relay routes by token-derived `scopeKey` and explicit
  `browserInstanceId` / `tabId` targeting. Do not introduce hidden
  selected-browser or selected-tab session state, and preserve the documented
  active-tab fallback when `tabId` is omitted.
- **Browser-state exposure** — keep the model explicit-request-only. Do not add
  continuous page, DOM, screenshot, history, or browser-state streaming. Do not
  persist page content unless an accepted ADR requires it. Keep keepalive
  messages free of browser state.
- **Page-reading behavior** — page data is read as structured context and never
  evaluated. Keep progressive disclosure: structured context before larger
  content. Re-read page context after navigation or any mutation that can
  invalidate short-lived target IDs.
- **Action approval** — do not bypass configured client-side action approval.
  Keep permissions minimal and document why each browser permission is needed.

The guiding rule from `docs/security/TRUST_BOUNDARIES.md` applies to any new
feature: ask _"Does this change expand trust in any party that should not be
trusted?"_ If yes, the feature needs additional safeguards before it can be
accepted. Changes to a product capability, cross-package protocol, trust
boundary, authentication, routing, or browser lifecycle semantics require an
ADR before implementation.

## Related pages

- [Architecture Overview](architecture/overview.md)
- [WebSocket Relay](architecture/websocket-relay.md)
- [MCP Extension Flow](architecture/mcp-extension-flow.md)
- [Browser Extensions](domains/browser-extensions.md)

## Source references

- `docs/security/THREAT_MODEL.md` — threat actors, security goals, trust
  assumptions.
- `docs/security/TRUST_BOUNDARIES.md` — boundary-by-boundary trust placement,
  minimization, and non-assumption.
- `docs/security/SECURITY_GUARANTEES.md` — product guarantees and explicit
  non-goals.
- `docs/project/CAPABILITY_MATRIX.md` — canonical product contract and
  security-properties table.
- `AGENTS.md` — non-negotiable product invariants and change workflow.
- `README.md` — key principles and communication flow.
