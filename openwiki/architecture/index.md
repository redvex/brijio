# Files

- [Browser Adapter and Page-Reading Pipeline](browser-adapter-pipeline.md) - The browser-side execution model centered on BrijioBackgroundController — how WebSocket envelopes are dispatched to page-readers, content handlers, and per-browser adapters, plus short-lived target IDs and stale-context handling.
- [MCP ↔ WebSocket ↔ Extension Flow](mcp-extension-flow.md) - End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back, covering envelope construction, relay forwarding, background-controller dispatch, tab targeting, and error propagation.
