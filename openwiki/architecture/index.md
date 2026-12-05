# Files

- [Browser Extension Adapters](browser-extensions.md) - The Chrome and Safari extensions are thin, user-controlled browser-side adapters that wire platform APIs into the shared background controller, which owns relay connection, presence, and request dispatch.
- [MCP ↔ WebSocket ↔ Extension Flow](mcp-extension-flow.md) - End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back, including tabId threading, the per-request envelope target, and the stale-target re-read rule.
- [MCP Server Surface](mcp-server.md) - The MCP server as the agent-facing API — Streamable HTTP transport with bearer auth, tool/resource/prompt registration, the SKILL.md skill system, websocket-client request layer, and error-code forwarding.
- [WebSocket Relay](websocket-relay.md) - The Brijio relay as a transport-only runtime that authenticates clients with pairing tokens, isolates browser presence by scopeKey, routes pending MCP requests to a selected browser, and exposes a health endpoint.
