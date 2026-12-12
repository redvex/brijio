# Files

- [MCP ↔ WebSocket ↔ Extension Flow](mcp-extension-flow.md) - End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back, including tabId threading, active-tab fallback, and editing guidance.
- [Architecture Overview](overview.md) - High-level runtime architecture and component-ownership map for Brijio, covering the explicit request/response chain from agent to browser and the cross-layer change path.
- [WebSocket Relay](websocket-relay.md) - Internals of the WebSocket relay (servers/websocket) that authenticates extension and MCP clients with a shared pairing token, derives a per-token scopeKey, tracks runtime browser presence, and routes MCP requests to extensions.
