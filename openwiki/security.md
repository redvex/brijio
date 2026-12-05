---
type: "Reference"
title: "Security and Trust Model"
description: "Brijio security posture: core trust assumptions, security goals, threat actors and mitigations, explicit non-goals, trust boundaries, and change guidance for authentication, routing, and browser-state exposure."
tags:
  ["security", "trust-model", "threat-model", "trust-boundaries", "non-goals"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-992a62d4a0e989fc2da546d0
    resource: repo://docs/architecture/decisions/0048-client-side-action-approval.md
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-cbad6d495fc481cc62e88aef
    resource: repo://docs/security/THREAT_MODEL.md
  - id: openwiki-source-0c22eda9f95dd622fb06ce00
    resource: repo://docs/security/TRUST_BOUNDARIES.md
  - id: openwiki-source-c654d94d920c4eb0a95d78fc
    resource: repo://packages/shared/src/content-handler.test.ts
  - id: openwiki-source-45ccf4ff163f6f2991c87ac1
    resource: repo://servers/mcp/README.md
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Security and Trust Model

Brijio is built around explicit user control and minimal trust. The browser
session stays under the user's control; the bridge is reactive, not ambient;
and data is exchanged only on explicit request. The security posture is a set
of architectural choices — explicit protocol, no streaming, progressive
disclosure, least-privilege permissions, separate tokens — rather than purely
defensive code patterns.

## Core trust assumptions

From `docs/security/THREAT_MODEL.md` and `docs/security/TRUST_BOUNDARIES.md`:

- **User explicitly starts and controls browser connections.** The extension
  connects and disconnects only on explicit user action; there is no
  background auto-connect. Browser state is available only while the
  user-controlled extension is connected.
- **Authentication tokens are kept secret by authorized parties.** MCP clients
  and browser extensions each authenticate with their own token; tokens are
  never reused across boundaries.
- **The browser session belongs to the user.** Brijio operates on the
  authenticated session the user already controls; it does not clone it or
  export its cookies.
- **The relay transports messages without requiring content inspection.**
  The WebSocket relay routes envelopes between authenticated parties by
  token-derived scope; it is intended as transport, not a data processor.

## Security goals

The threat model defines the goals the architecture is designed to meet:

- protect browser sessions
- avoid credential exposure
- minimize unnecessary data transfer
- reduce trust in relay infrastructure
- maintain user control

These goals are realized through the explicit request/response protocol, the
absence of continuous streaming, progressive disclosure (structured context
before larger content or visual data), and client-side approval of sensitive
operations.

## Threat actors and mitigations

```mermaid
flowchart TD
  A[Malicious Agent] -->|explicit protocol, no streaming, progressive disclosure| M1[Mitigated]
  R[Compromised Relay] -->|routes by scope, no content access, E2E planned| M2[Mitigated]
  N[Network Attacker] -->|TLS, separate auth tokens| M3[Mitigated]
  W[Malicious Website] -->|least-privilege permissions, read-not-execute| M4[Mitigated]
```

Brijio assumes that AI agents, networks, cloud infrastructure, and third-party
services may be imperfect or untrusted.

- **Malicious agent** — an agent that tries to access data beyond what was
  requested, exfiltrate browser state, or perform unauthorized actions.
  Mitigated by the explicit request/response protocol, no continuous streaming
  by design, user-controlled browser connection, and progressive disclosure
  that limits data exposure.
- **Compromised relay server** — a relay that tries to inspect, modify, or log
  traffic between agents and browsers. Mitigated because the relay routes
  messages without requiring content access, user-controlled infrastructure
  allows self-hosting, and end-to-end encryption is planned to prevent content
  inspection.
- **Network attacker** — an attacker on the path between agent, relay, and
  browser. Mitigated by TLS for all transports and authentication tokens for all
  connections; future E2E encryption adds defense in depth.
- **Malicious website** — a website that tries to exploit the extension or
  inject content that misleads the agent. Mitigated by the extension's
  least-privilege permission model, a structured protocol that prevents
  arbitrary code execution, and content being read as structured context rather
  than executed or evaluated.

## Explicit non-goals

The capability matrix marks several boundaries as intentionally unsupported
(`🚫`), not missing features. These are product design choices enforced across
the architecture:

- **No cookie export** — violates the authenticated-session model; the browser
  is the source of truth.
- **No session cloning** — the browser remains the source of truth for
  authenticated state.
- **No browser mirroring** — Brijio is not remote-desktop software.
- **No continuous screenshots** — privacy and token efficiency; screenshots
  are only available on explicit request.
- **No continuous DOM streaming** — data is exchanged only on explicit
  request; agents poll via `read_current_page`.
- **No background surveillance** — the bridge is inactive until the user
  connects; keepalive messages carry no browser state.
- **No browser history collection** — out of project scope.
- **No credential extraction** — a security boundary; `fill_input` does not
  write to password fields and password controls return `unsupported_control`.
- **No MFA interception** — MFA challenges belong to the user.

## Trust boundaries

```mermaid
flowchart LR
  Agent[AI Agent] -->|requests validated against protocol| MCP[MCP Server]
  MCP -->|separate token, routes to browser scope| Relay[WebSocket Relay]
  Relay -->|pairing token, no content inspection, E2E planned| Ext[Browser Extension]
  Ext -->|least-privilege, read-only structured extraction| Browser[Browser Session]
```

Each boundary defines who is trusted, how much, and where trust is minimized.

### Agent ↔ MCP Server

The agent trusts the MCP server to relay requests accurately and return
responses without modification. The MCP server does **not** trust the agent to
limit itself to appropriate requests — all requests are validated against the
protocol specification. The agent is an untrusted consumer of the MCP surface.

### MCP Server ↔ Brijio Relay

The MCP server and relay authenticate with **separate tokens**. The relay
trusts the MCP server to be an authorized consumer; the MCP server trusts the
relay to route messages to the intended browser. Communication is authenticated
but the relay does not need to inspect message payloads.

### Relay ↔ Browser Extension

The relay and extension authenticate with a **pairing token**. The relay routes
messages between authenticated parties without requiring content access. The
extension does **not** trust the relay to protect data confidentiality; future
end-to-end encryption will make this boundary stronger by ensuring the relay
cannot inspect payloads.

### Browser Extension ↔ Browser Session

The extension operates inside the user's browser with the permissions the user
has granted. It does **not** trust web page content: page data is read as
structured context, not executed or evaluated. The extension uses
least-privilege permissions and reads structured DOM rather than arbitrary
JavaScript.

## How trust is placed and minimized

| Boundary            | Trust placed in | Reason                                            |
| ------------------- | --------------- | ------------------------------------------------- |
| Browser identity    | Pairing token   | Authenticated at the WebSocket connection         |
| Agent authorization | MCP auth token  | Separate from the extension pairing token         |
| Message routing     | Relay           | Routes between authenticated parties by scope key |
| Browser session     | User            | User controls connection state                    |
| Page data accuracy  | Extension       | Reads structured DOM, not arbitrary JS            |

| Boundary            | Minimized by                                          |
| ------------------- | ----------------------------------------------------- |
| Agent → Browser     | Explicit request protocol, no continuous streaming    |
| Relay → Payload     | Relay routes without content inspection; E2E planned  |
| Website → Extension | Read-only structured extraction, no code execution    |
| Agent → Credentials | Brijio never exports cookies, passwords, or MFA codes |

Trust is explicitly **not** assumed in: the network (TLS required; E2E planned
as defense in depth), cloud relay privacy (the relay is transport, not a data
processor), agent intent (all requests validated, no assumption of good
behavior), and website content (read as data, never executed).

## Enforcement in code

The security boundaries are enforced at concrete points in the codebase:

- **Pairing-token authentication and scope isolation.** Before routing, every
  WebSocket connection must authenticate. The server rejects unauthenticated or
  invalid-token messages with `auth_required` / `auth_failed`, then derives an
  internal SHA-256 scope key from the token so raw tokens never appear in logs,
  responses, or presence state. Routing, presence, and pending-request maps are
  keyed by scope, so an MCP client can only see and target browsers in its own
  token scope.
- **Password fields are blocked.** Write-text actions against `type="password"`
  controls return `unsupported_control` rather than writing, enforcing the
  no-credential-extraction boundary at the content-handler layer.
- **No state in keepalives.** Extension keepalive messages carry no browser
  state, so an idle connected bridge does not leak ambient page data.
- **Client-side action approval.** Sensitive operations (`submit_form`,
  `fetch_resource`, `download_file`) require explicit browser-side user
  approval identified by `actionUUID`; approval grants are held in extension
  memory only and are cleared when the bridge disconnects, the extension
  reloads, or the session ends. This preserves the boundary that the extension
  is user-controlled and agents must not gain silent background authority.
- **Separate MCP HTTP authentication.** The MCP HTTP server requires its own
  `MCP_HTTP_AUTH_TOKEN` (distinct from the Brijio pairing token) and validates
  request hosts and origins, so MCP clients authenticate independently of the
  relay/extension pairing boundary.

## Guiding rule

When evaluating any new feature, ask:

> "Does this change expand trust in any party that should not be trusted?"

If the answer is yes, the feature needs additional safeguards before it can be
accepted. The companion question from the capability matrix is whether the
feature helps a remote AI agent collaborate with an existing authenticated
browser session; if not, it likely does not belong in Brijio.

## Change guidance

Re-check the security docs before changing **authentication, routing,
browser-state exposure, or page-reading behavior**. Many design choices in
these areas are security choices, not just implementation choices:

- Authentication changes touch the pairing token, MCP HTTP auth token, and
  scope-isolation model; verify trust placement and token separation.
- Routing changes touch scope-keyed presence and pending-request routing; an
  MCP client must remain unable to see or target browsers outside its scope.
- Browser-state exposure changes touch the no-streaming, no-surveillance, and
  no-credential-extraction boundaries; do not add continuous page, DOM,
  screenshot, history, or browser-state streaming.
- Page-reading changes touch the read-not-execute model; page data must remain
  structured context, not evaluated code.

Per `AGENTS.md`, changes that introduce or alter authentication,
authorization, privacy, storage, a trust boundary, browser routing/targeting,
or page-reading behavior require an ADR before implementation, and the
non-negotiable product invariants (user-controlled bridge, explicit requests
only, no background surveillance, minimal permissions, progressive disclosure)
must be preserved.

## Related pages

- [Browser Extensions](architecture/browser-extensions.md) — least-privilege
  permissions, content-script injection, and the extension ↔ browser boundary.
- [MCP Server](architecture/mcp-server.md) — MCP HTTP auth, tools, and the
  agent-facing surface.
- [WebSocket Relay](architecture/websocket-relay.md) — pairing-token auth,
  scope-keyed routing, and relay ↔ extension pairing.
- [Data and Protocol](data-and-protocol.md) — the explicit request/response
  envelope protocol and message shapes.
- [Domains](domains.md) — the source-of-truth domains this page draws from.

## Source documents

- `docs/security/THREAT_MODEL.md`
- `docs/security/TRUST_BOUNDARIES.md`
- `docs/security/SECURITY_GUARANTEES.md`
- `docs/project/CAPABILITY_MATRIX.md`
- `AGENTS.md`
