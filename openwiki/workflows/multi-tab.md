---
type: Workflow
title: Multi-tab Workflow
description: How agents use explicit per-call tabId targeting for reads, actions, batch operations, and navigation. Covers list_tabs, open_tab, the recommended multi-tab workflow, the active-tab fallback, and editing invariants.
tags: [multi-tab, tab-targeting, tabId, mcp, workflow, active-tab-fallback]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-9d0286f606200dfc6de654df
    resource: repo://servers/mcp/skills/navigation/SKILL.md
  - id: openwiki-source-0e2fefeaecdd03cb7671fcf2
    resource: repo://servers/mcp/skills/using-brijio/SKILL.md
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-5010399594ba6e70492859fd
    resource: repo://servers/mcp/src/open-tab-tool.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Multi-tab Workflow

Brijio lets an agent target a **specific browser tab on each tool call** through
an optional `tabId` parameter. There is no hidden "selected tab" session state:
the agent re-states which tab it means on every read, action, batch, or
navigation request. When `tabId` is omitted the system falls back to the
active foreground tab. This page covers the tools that drive multi-tab work,
the recommended workflow, how `tabId` threads through the stack, the
active-tab fallback, and the invariants to preserve when editing this area.

For the broader end-to-end request path (MCP server → WebSocket relay →
extension), see [Architecture: MCP ↔ WebSocket ↔ Extension Flow](../architecture/mcp-extension-flow.md).
For the short-lived element IDs that make tab actions safe, see
[Page Context, Content, and Stale-ID Safety](../concepts/page-context-and-stale-ids.md).

## Tools that participate in tab targeting

Every agent-facing tool that reads or mutates page state accepts an optional
`tabId` string (and `browserInstanceId`) in its input schema, registered in
`servers/mcp/src/mcp-server.ts`. The tab-targeting tools are:

| Tool                           | Accepts `tabId`? | Purpose                                                            |
| ------------------------------ | ---------------- | ------------------------------------------------------------------ |
| `list_tabs`                    | declared         | List open tabs in a browser; returns a `tabId` per tab             |
| `read_current_page`            | yes              | Read page context/content for a specific tab                       |
| `click_element`                | yes              | Click a link/action on a specific tab                              |
| `fill_input` / `fill_editable` | yes              | Write text into a form control / contenteditable on a specific tab |
| `set_checked`                  | yes              | Check/uncheck a control on a specific tab                          |
| `select_options`               | yes              | Select `<select>` values on a specific tab                         |
| `submit_form`                  | yes              | Submit a form on a specific tab                                    |
| `perform_batch`                | yes              | Execute up to 20 sequential write actions on a specific tab        |
| `navigate_to_url`              | yes              | Navigate a specific tab (or the active tab) to an HTTP(S) URL      |
| `open_tab`                     | no               | Open a **new** tab at an HTTP(S) URL; returns the new `tabId`      |

`open_tab` is the one tab tool that does not take `tabId`: its job is to
_create_ a tab, not target an existing one. Its result carries the new
`tabId` back so the agent can target that tab on every subsequent call.

## Recommended workflow

```mermaid
sequenceDiagram
    participant Agent
    participant MCP as MCP Server
    participant Ext as Extension
    Agent->>MCP: list_browsers
    MCP-->>Agent: browserInstanceId list
    Agent->>MCP: list_tabs(browserInstanceId)
    MCP->>Ext: list_tabs
    Ext-->>MCP: TabInfo per tab
    MCP-->>Agent: tabs with tabId
    Agent->>MCP: read_current_page(tabId)
    MCP->>Ext: get_page_context target tabId
    Ext-->>MCP: page context with short-lived IDs
    MCP-->>Agent: context
    Agent->>MCP: click_element / fill_input (tabId)
    MCP->>Ext: perform_action target tabId
    Ext-->>MCP: action result
    MCP-->>Agent: result
    Agent->>MCP: read_current_page(tabId) after navigation
```

Caption: the multi-tab workflow — list tabs, target one `tabId` across reads and actions, then re-read after navigation.

1. **Check connection.** Call `list_browsers` to confirm a browser is
   connected. If multiple browsers are connected, specify `browserInstanceId`
   in all subsequent calls (omitting it returns `ambiguous_browser_target`).
2. **Discover tabs.** Call `list_tabs` to enumerate open tabs in that
   browser, including background tabs.
3. **Choose a tab.** Pick the `tabId` of the tab you want to work on.
4. **Pass that `tabId` into subsequent calls.** Give the same `tabId` to
   every read, action, batch, and navigation call that should act on that
   tab.
5. **Keep using the same `tabId`** until you intentionally switch tabs.
6. **Re-read page context after navigation or any change that invalidates the
   page snapshot.** Element IDs are short-lived; after `navigate_to_url`,
   `click_element` that navigates, or a form submission, call
   `read_current_page` with the same `tabId` to get fresh IDs before acting
   again.

### What `list_tabs` returns

`list_tabs` returns an array of `TabInfo` objects. Each entry has:

- `tabId` — opaque tab identifier (the raw Chrome/Safari tab ID as a string).
- `windowId` — opaque window identifier (raw window ID as a string).
- `title` — page title.
- `url` — full URL, **HTTP/HTTPS only**.
- `active` — whether this is the user's currently focused tab.
- `supported` — whether the tab is eligible for Brijio actions (always
  `true` for listed tabs).

Only HTTP/HTTPS tabs are listed; `chrome://`, `file://`, and other schemes do
not appear. The `tabId` is a string (e.g. `"97212078"`), not a number — pass
the exact value returned by `list_tabs`.

## Opening new tabs

The `open_tab` tool opens a new browser tab at a given HTTP(S) URL and
returns the new `tabId`. Use it when a workflow needs two pages open at once
(comparison tasks, cross-referencing) without disrupting the user's current
tab. `open_tab` takes `url` (required) and `browserInstanceId` (optional); it
does not take `tabId`.

The returned `tabId` should be passed to all subsequent reads and actions on
that new tab. The new tab **may not be the active foreground tab**, so
omitting `tabId` on later calls could target the wrong page — always thread
the returned `tabId` through.

```
open_tab(url: "https://example.com")            → { tabId: "12345", url, title }
read_current_page(tabId: "12345")                → fresh page context
click_element(kind: "link", id: "e5", tabId: "12345")
```

`open_tab` rejects non-HTTP(S) URLs with `unsupported_scheme`. If the
connected browser extension does not support opening tabs, it returns
`not_supported`.

## How `tabId` threads through the stack

`tabId` is a **string at the MCP/tool layer** and a **number at the
extension layer**. It travels per-call, never as stored session state:

1. **MCP tool input** (`mcp-server.ts`) — each tool input schema declares an
   optional string `tabId`. The tool wrapper normalizes it and forwards it.
2. **Action functions** (`servers/mcp/src/page-actions.ts`,
   `servers/mcp/src/page-context.ts`) — `tabId ?? config.defaultTabId` is
   passed into the WebSocket client request options.
3. **WebSocket client** (`servers/mcp/src/websocket-client.ts`) —
   `targetEnvelope` places `tabId` (and `browserInstanceId`) into the
   envelope's `target` field: `target: { browserInstanceId, tabId }`.
4. **Background controller** (`packages/shared/src/background-controller.ts`)
   — `extractTabId` reads `message.target.tabId`, and when present parses
   the string to a number for the extension layer. When absent it returns
   `undefined`, which triggers the active-tab fallback. The controller
   dispatches by envelope type and passes the resolved numeric `tabId` into
   `pageReader.getPageContext`, `pageActions.*`, `pageBatch.performBatch`,
   and `pageNavigation.navigateToUrl`.
5. **Page reader** (`packages/shared/src/page-reader.ts`) —
   `readActiveTabPage` / `performActiveTabAction` / `performActiveTabBatch`
   use the provided `tabId` directly; when `tabId` is `undefined` they query
   the active foreground tab instead.

`open_tab` and `list_tabs` are not routed through `extractTabId` in the
controller — `list_tabs` takes no tab target, and `open_tab` creates a new
tab rather than targeting an existing one.

## The active-tab fallback

When no `tabId` is provided, reads and actions resolve to the **active
foreground tab**: the extension calls `tabs.query({ active: true,
currentWindow: true })` to find it. If no active tab with a URL is available
the call fails with `no_active_tab`; if the active tab's URL is not an
HTTP(S) page it fails with `unsupported_page`.

This fallback is the documented default and must be preserved unless an
accepted ADR changes it. The invariant from `AGENTS.md` is:

> Preserve explicit per-call browser and `tabId` targeting. Do not
> introduce hidden selected-browser or selected-tab session state. When
> `tabId` is optional, preserve the documented active-tab fallback unless
> an accepted ADR changes it.

## When to use `tabId`

| Scenario                                                      | Use `tabId`?                                           |
| ------------------------------------------------------------- | ------------------------------------------------------ |
| User refers to a specific background tab by name or URL       | Yes — call `list_tabs` first to find the right `tabId` |
| User says "read the Brijio tab" (not the active tab)          | Yes                                                    |
| Agent opened a tab via `open_tab` and wants to continue on it | Yes — pass the returned `tabId` to subsequent calls    |
| User says "do X on this page" with no tab ambiguity           | No — the active tab is fine                            |

## What to watch for when editing this area

- If you change any MCP tool that touches page state, confirm whether it
  should accept `tabId`, and thread it through `page-actions.ts` /
  `page-context.ts` and the WebSocket client's `targetEnvelope`.
- Update the `using-brijio` and `navigation` skills (`servers/mcp/skills/`)
  together with tool behavior changes — they document the tab-targeting
  workflow agents follow.
- Keep the active-tab fallback intact: when `tabId` is optional, omitting it
  must still target the active foreground tab.
- Do not introduce hidden selected-tab session state. Targeting is
  per-call and explicit.
- Re-read page context after navigation or any mutation that can invalidate
  short-lived target IDs (see
  [Page Context, Content, and Stale-ID Safety](../concepts/page-context-and-stale-ids.md)).
- Consider both Chrome and Safari adapters for shared browser behavior.

## Related docs

- [Architecture: MCP ↔ WebSocket ↔ Extension Flow](../architecture/mcp-extension-flow.md)
- [Page Context, Content, and Stale-ID Safety](../concepts/page-context-and-stale-ids.md)
- [MCP Server domain](../domains/mcp-server.md)
- [Skills System](../integrations/skills.md)
