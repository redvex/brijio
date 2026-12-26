# Files

- [Client-Side Action Approval Workflow](action-approval.md) - How the browser-side approval gate works for mutating actions (submit_form, fetch_resource, download_file), from MCP actionUUID assignment through the extension banner UI and session-grant reuse, grounded in ADR 0048.
- [Multi-tab Workflow](multi-tab.md) - How agents use explicit per-call tabId targeting for reads, actions, batch operations, and navigation across multiple browser tabs, including list_tabs, open_tab, and the threading path from MCP to the browser extension.
