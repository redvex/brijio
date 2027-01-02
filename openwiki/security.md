---
type: "Reference"
title: "Security and Trust Model"
description: "Brijio security posture: trust boundaries per hop, security goals, threat classes, explicit non-goals, the client-side action approval control, and change guidance for authentication, routing, and browser-state exposure."
tags: [security, trust-model, threat-model, non-goals, trust-boundaries]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-ddb891893094959f285c6239
    resource: repo://docs/artifacts/client-side-action-approval.md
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
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Security and Trust Model

Brijio is built around explicit control and minimal trust. A remote AI agent never reaches the browser directly; it must pass through a chain of authenticated hops, each of which is designed to expose as little as possible and to assume the least it can about the others. This page summarizes the trust boundaries, security goals, threat classes, explicit non-goals, and the change guidance that keeps these choices consistent.

## Architecture and trust boundaries

Brijio's request path is a fixed chain, and trust is negotiated differently at each boundary:

```mermaid
flowchart TD
    Agent["AI Agent"] --> MCP["MCP Server"]
    MCP --> Relay["Brijio Relay (WebSocket)"]
    Relay --> Ext["Browser Extension"]
    Ext --> Browser["Browser Session (active tab)"]
    Browser --> Ext
    Ext --> Relay
    Relay --> MCP
    MCP --> Agent
```

_The agent-to-browser request/response chain, and the reverse path responses take. Each arrow is a separately authenticated trust boundary._

### Agent ↔ MCP Server

The agent trusts the MCP server to relay requests accurately and return responses without modification. The MCP server does **not** trust the agent to limit itself to appropriate requests — every request is validated against the protocol specification.

### MCP Server ↔ Brijio Relay

The MCP server and relay authenticate with **separate tokens**. The relay trusts the MCP server to be an authorized consumer; the MCP server trusts the relay to route messages to the intended browser. Communication is authenticated, but the relay does not need to inspect message payloads.

### Relay ↔ Browser Extension

The relay and extension authenticate with a **pairing token**. The relay routes messages between authenticated parties without requiring content access. The extension does **not** trust the relay to protect data confidentiality — E2E encryption is planned but not yet implemented, so today the relay is trusted only as transport, not as a data processor. Future end-to-end encryption will make this boundary stronger by ensuring the relay cannot inspect payloads.

### Browser Extension ↔ Browser Session

The extension operates inside the user's browser with only the permissions the user has granted. The extension does **not** trust web page content: page data is read as structured context, never executed or evaluated.

### Where trust is placed, minimized, and not assumed

Trust is **placed** in the pairing token (browser identity, authenticated at WebSocket connection), the MCP auth token (agent authorization, separate from the extension token), the relay (message routing between authenticated parties), the user (browser connection state), and the extension (structured DOM reads, not arbitrary JS).

Trust is **minimized** across four boundaries:

- **Agent → Browser:** explicit request protocol, no continuous streaming.
- **Relay → Payload:** the relay routes without content inspection; E2E encryption is planned as defense in depth.
- **Website → Extension:** read-only structured extraction, no code execution.
- **Agent → Credentials:** Brijio never exports cookies, passwords, or MFA codes.

Trust is **not assumed** for the network (TLS required; E2E planned as defense in depth), cloud relay privacy (the relay is intended as transport, not a data processor), agent intent (all requests validated, no assumption of good behavior), and website content (read as data, never executed).

## Security goals

The threat model states the project's security goals directly:

- Protect browser sessions
- Avoid credential exposure
- Minimize unnecessary data transfer
- Reduce trust in relay infrastructure
- Maintain user control

These goals are realized architecturally — explicit request/response flows, no continuous streaming, user-controlled browser connections, and progressive disclosure — rather than as purely defensive code patterns bolted on afterward.

## Threat classes and mitigations

Brijio assumes AI agents, networks, cloud infrastructure, and third-party services may be imperfect or untrusted. The threat model names four attacker classes:

**Malicious agent** — an agent that attempts to access data beyond what was explicitly requested, exfiltrate browser state, or perform unauthorized actions. Mitigations: the explicit request/response protocol, no continuous streaming by design, user-controlled browser connection, and progressive disclosure that limits data exposure.

**Compromised relay server** — a relay that attempts to inspect, modify, or log traffic between agents and browsers. Mitigations: the relay routes messages without requiring content access, future E2E encryption will prevent content inspection, and user-controlled infrastructure allows self-hosting.

**Network attacker** — an attacker on the network path between agent, relay, and browser. Mitigations: TLS for all transports, authentication tokens for all connections, and future E2E encryption for defense in depth.

**Malicious website** — a site that tries to exploit the extension or inject content that misleads the agent. Mitigations: a least-privilege extension permission model, a structured protocol that prevents arbitrary code execution, and page content that is read, not evaluated.

### Client-side action approval

The client-side action approval model is itself a security control, placing a user gate between the agent and sensitive browser actions. The MCP server marks approval-gated actions, and the extension requests explicit user approval before executing them. Approval state lives only in extension memory and is scoped to the active tab origin plus action type (for example `https://example.com` + `submit_form`); grants are cleared when the bridge disconnects or the extension reloads. See [Client-side action approval](workflows/action-approval.md) for the gated action set, batch behavior, and timeout semantics.

## Explicit non-goals

The following are **product boundaries, not missing features**. Brijio intentionally does not aim to provide:

- **Cookie export** — authentication, session, and browser storage are never exported; the browser session remains local. This violates the authenticated-session model where the browser is the source of truth.
- **Session cloning** — Brijio operates on the browser session the user already controls; it does not create duplicate authenticated environments.
- **Browser mirroring** — Brijio is not remote desktop software; it does not mirror browser windows, stream desktops, or provide remote desktop access.
- **Continuous screenshots** — screenshots are only available on explicit request (planned); they are never pushed continuously, for privacy and token efficiency.
- **Continuous DOM streaming** — data is exchanged only on explicit request; the browser does not push page updates.
- **Background surveillance** — the bridge is inactive until the user explicitly connects; the user controls connection state.
- **Credential extraction** — password fields return a `browser_error` on fill attempts; Brijio never collects passwords, passkeys, or MFA codes.
- **MFA interception** — MFA challenges belong to the user; Brijio does not intercept them.
- **Browser history collection** — outside project scope.

Because these are deliberate design choices, the capability matrix labels each as "Intentionally unsupported," not "Planned." When a capability changes status, the matrix should be updated first, then its linked references.

## Change guidance

Many design choices in Brijio are security choices, not just implementation choices. Before changing any of the following, re-check the security docs first:

- **Authentication** — altering the pairing token or MCP auth token model, or merging the two tokens, changes the agent-authorization and browser-identity boundaries.
- **Routing** — anything that makes the relay inspect payloads weakens the "transport, not data processor" guarantee; E2E encryption is the planned defense in depth but is not yet implemented.
- **Browser-state exposure** — adding continuous streaming, mirroring, or any push of page state would violate the reactive, explicit-request model that protects browser sessions.
- **Page-reading behavior** — executing or evaluating page content, rather than reading it as structured data, would cross the website→extension trust boundary.

The guiding rule from the trust boundaries document applies to any new feature: _"Does this change expand trust in any party that should not be trusted?"_ If yes, the feature needs additional safeguards before it can be accepted.

## Related source files

- [Threat model](../docs/security/THREAT_MODEL.md)
- [Trust boundaries](../docs/security/TRUST_BOUNDARIES.md)
- [Security guarantees](../docs/security/SECURITY_GUARANTEES.md)
- [Capability matrix](../docs/project/CAPABILITY_MATRIX.md)
- [Client-side action approval (artifact)](../docs/artifacts/client-side-action-approval.md)
- [README](../README.md)
