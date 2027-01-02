---
okf_version: "0.3"
---

# Files

- [Architecture Overview](architecture.md) - Brijio runtime architecture: the Agent -> MCP Server -> WebSocket Relay -> Browser Extension -> Browser Session chain, component ownership by package, the reactive request/response model, and which layer owns which kind of change.
- [Protocol and Data Model Guide](data-and-protocol.md) - Canonical reference for shared data structures and protocol shapes: the WebSocket envelope, auth/presence, browser capabilities, tab listing and targeting, file-upload staging, download/fetch status, and end-to-end error codes.
- [Major Domains](domains.md) - The major source domains in the Brijio monorepo and their ownership boundaries: shared protocol, WebSocket relay, MCP server, browser extensions, product framing, security, and design history. Includes the cross-layer change-order rule.
- [OpenWiki Quickstart](quickstart.md) - Entry point for the Brijio OpenWiki. States what the repo is, how the MCP-WebSocket-extension pieces fit together, the reactive request/response runtime model, and routes readers to the architecture, protocol, workflow, and security pages by task type.
- [Security and Trust Model](security.md) - Brijio security posture: trust boundaries per hop, security goals, threat classes, explicit non-goals, the client-side action approval control, and change guidance for authentication, routing, and browser-state exposure.
- [Workflows](workflows.md) - Repo-level development workflows: top-level and per-package pnpm commands, the per-domain smallest-verification-set rule, ADR-first and TDD change workflow from AGENTS.md, one-command local runtime, and git/PR conventions.

# Directories

- [architecture](architecture/)
- [workflows](workflows/)
