---
okf_version: "0.2"
---

# Files

- [Architecture Overview](architecture.md) - Brijio runtime architecture: the explicit Agent→MCP→Relay→Extension→Browser request/response chain, the four core components, the privacy/user-control invariants it exists to preserve, and which layer owns which behavior.
- [Protocol and Data Model Guide](data-and-protocol.md) - Canonical reference for shared data structures and protocol shapes: the WebSocket envelope, auth/presence, browser capabilities, tab identity, page context/content, action and batch results, file upload, download/fetch, screenshot, and error codes.
- [Major Domains and Ownership](domains.md) - Where each kind of behavior lives in the Brijio monorepo, who owns each source domain, the cross-layer change path, and the rules that keep shared behavior shared.
- [Operations and Local Runtime](operations.md) - Running and deploying Brijio — the one-command dev runtime, token generation, .env configuration, the daemon install/lifecycle, network detection and print-config, and Docker deployment profiles.
- [OpenWiki Quickstart](quickstart.md) - Entry point for the Brijio OpenWiki knowledge base. Orients a coding agent to what the repository is, the MCP-WebSocket-extension runtime chain, the core product invariants, and routes tasks to the right architecture/workflow/operations page.
- [Security and Trust Model](security.md) - Brijio security posture: core trust assumptions, security goals, threat actors and mitigations, explicit non-goals, trust boundaries, and change guidance for authentication, routing, and browser-state exposure.
- [Development Workflows](workflows.md) - Repo-level development workflows: common pnpm commands, per-package verification, protocol/browser-targeting change patterns, ADR and TDD conventions, integration test harness, and documentation update rules.

# Directories

- [architecture](architecture/)
- [workflows](workflows/)
