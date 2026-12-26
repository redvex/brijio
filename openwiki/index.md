---
okf_version: "0.3"
---

# Files

- [Architecture Overview](architecture.md) - Brijio runtime architecture: the MCP server, WebSocket relay, shared package, and browser extensions, the explicit request/response chain, why it exists, and change guidance by ownership layer.
- [Protocol and Data Model Guide](data-and-protocol.md) - Canonical reference for the shared data structures and protocol envelopes used across the WebSocket relay, MCP server, and browser extension: envelope, auth/presence, tabs, page context, action targets, batch, file upload, downloads, fetch, and screenshots.
- [Major Domains](domains.md)
- [OpenWiki Quickstart](quickstart.md) - Entry point for the Brijio OpenWiki knowledge base. Covers what the repository is, how the MCP-WebSocket-extension pieces fit together, the non-negotiable invariants, and where to go next by task.
- [Security and Trust Model](security.md) - Brijio security posture: core trust assumptions, security goals, threat actors and mitigations, explicit non-goals, approval and exfiltration boundaries, and change guidance for authentication, routing, and browser-state exposure.
- [Workflows](workflows.md) - Repo-level development workflows: common pnpm and Make commands, per-package verification, the ADR/TDD change workflow from AGENTS.md, cross-layer change patterns, git/PR conventions, and local dev setup.

# Directories

- [architecture](architecture/)
- [integrations](integrations/)
- [operations](operations/)
- [testing](testing/)
- [workflows](workflows/)
