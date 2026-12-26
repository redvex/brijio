---
type: "Workflow"
title: "Multi-tab Workflow"
description: "How agents use explicit per-call tabId targeting for reads, actions, batch operations, and navigation across multiple browser tabs, including list_tabs, open_tab, and the threading path from MCP to the browser extension."
tags: ["multi-tab", "tabId", "navigation", "browser-automation", "mcp"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-d9997f65a04e259507c45268
    resource: repo://docs/architecture/decisions/0063-open-tab-action.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-9d0286f606200dfc6de654df
    resource: repo://servers/mcp/skills/navigation/SKILL.md
  - id: openwiki-source-5a3706e1092bd885c9371b8a
    resource: repo://servers/mcp/src/list-tabs-tool.ts
  - id: openwiki-source-5010399594ba6e70492859fd
    resource: repo://servers/mcp/src/open-tab-tool.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-7c07f491a7b95deca63dcedd
    resource: repo://servers/mcp/src/page-reading-tool.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Multi-tab Workflow

Brijio supports explicit **per-call tab targeting** through `tabId` for the main
browser interaction path. Rather than operating on an implicit "current tab",
the agent can discover open tabs with `list_tabs`, target any one of them on
each tool call, and open additional tabs with `open_tab` — all without
introducing hidden session state. This makes multi-tab workflows possible
(auth flows that span tabs, comparison tasks, cross-referencing between pages)
while keeping targeting stateless and explicit, consistent with how
`browserInstanceId` already works for multi-browser targeting.

## The `tabId` targeting model

Every MCP tool that operates on a browser tab accepts an optional `tabId`
input parameter: `read_current_page`, `click_element`, `fill_input`,
`fill_editable`, `set_checked`, `select_options`, `submit_form`,
`upload_file`, `navigate_to_url`, `perform_batch`, `read_resource`,
`capture_screenshot`, `download_file`, `get_download_status`, and
`fetch_resource`. When `tabId` is provided, the browser extension resolves
that specific tab and operates on it (even if it is a background tab). When
`tabId` is omitted, behaviour is unchanged: the system falls back to the
active foreground tab in the current window.

There is no `select_tab` session-level default and no hidden "selected tab"
state. Targeting is re-evaluated on each call. This means two calls in the
same conversation can target different tabs simply by passing different
`tabId` values, and an existing caller that never passes `tabId` continues to
work exactly as before.

The `tabId` value is the raw Chrome/Safari tab ID exposed as a string. The
MCP layer treats it as an opaque string; the shared extension layer parses it
back to a number before calling `chrome.tabs.get` / `browser.tabs.get`.

## Threading path: MCP to extension

A `tabId` travels end-to-end from the MCP tool input through the WebSocket
request envelope to the browser extension, which uses it to resolve the
target tab. The layers are:

1. **MCP tool files** — each tool extracts `tabId` from its parsed input and
   passes it as a parameter to the corresponding `page-actions.ts` /
   `page-context.ts` function.
2. **`page-actions.ts` / `page-context.ts`** — the action and context
   functions forward `tabId` into the WebSocket request options as
   `tabId: tabId ?? config.defaultTabId`.
3. **`websocket-client.ts`** — each request builder (e.g.
   `requestClickElement`, `requestPageContext`, `requestListTabs`,
   `requestOpenTab`) passes `tabId` through to `requestBrijio`, which places
   it into `envelope.target.tabId`.
4. **WebSocket server** — forwards the full message envelope, including
   `target`, to the extension unchanged.
5. **`background-controller.ts`** — `handleSocketMessage` calls
   `extractTabId(message)`, which reads `message.target.tabId` and parses it
   to a number, then passes it to each handler (`handlePageContextRequest`,
   `handleActionRequest`, `handlePerformBatchRequest`,
   `handleNavigateToUrlRequest`).
6. **`page-reader.ts`** — `readActiveTabPage`, `performActiveTabAction`, and
   `performActiveTabBatch` accept an optional `tabId?: number`. When provided,
   they use it directly (`resolvedTabId = tabId`) and skip the
   `tabs.query({ active: true, currentWindow: true })` fallback. When
   omitted, they query the active tab and validate its URL with
   `isRegularPageUrl`.

```mermaid
sequenceDiagram
    participant Agent
    participant Tool as MCP Tool
    participant PA as page-actions / page-context
    participant WS as websocket-client
    participant Ext as background-controller
    participant PR as page-reader
    participant Tab as Target Tab

    Agent->>Tool: click_element(id, tabId: "42")
    Tool->>PA: clickCurrentPageElement(..., tabId)
    PA->>WS: requestClickElement({ tabId })
    WS->>WS: envelope.target.tabId = "42"
    WS->>Ext: forward unchanged
    Ext->>Ext: extractTabId(message) -> 42
    Ext->>PR: performAction(message, 42)
    alt tabId provided
        PR->>Tab: tabs.sendMessage(42, action)
    else tabId absent
        PR->>Tab: tabs.query active, then sendMessage
    end
    Tab-->>Agent: action result
```

The sequence above shows a `tabId`-targeted action; the same path applies to
reads, batch operations, and navigation. When `tabId` is absent, the shared
`page-reader` falls back to `tabs.query({ active: true, currentWindow: true })`
and validates the active tab's URL with `isRegularPageUrl` before operating.

## `list_tabs`

The `list_tabs` tool returns the tab list for a connected browser instance.
It mirrors the existing `list_browsers` pattern: the MCP tool calls
`requestListTabs`, which sends a `list_tabs` envelope through the WebSocket
server to the extension; the extension replies with a `tab_list_response`
containing the tab list.

The thin MCP wrapper in `list-tabs-tool.ts` accepts an optional
`browserInstanceId` (for multi-browser targeting) and delegates to
`requestListTabs`. The returned `TabInfo` entries expose:

| Field       | Type    | Description                                                                  |
| ----------- | ------- | ---------------------------------------------------------------------------- |
| `tabId`     | string  | Opaque tab identifier (raw Chrome/Safari tab ID as a string)                 |
| `windowId`  | string  | Opaque window identifier (raw Chrome/Safari window ID as a string)           |
| `title`     | string  | Page title                                                                   |
| `url`       | string  | Full URL (HTTP/HTTPS only)                                                   |
| `active`    | boolean | Whether this is the user's currently focused tab                             |
| `supported` | boolean | Whether the tab is eligible for Brijio actions (always true for listed tabs) |

Only regular HTTP/HTTPS tabs are listed. The extension filters using the
existing `isRegularPageUrl()` check, so `chrome://`, `chrome-extension://`,
`about:`, `file://`, and `safari://` pages are excluded, as are incognito
tabs. The tab list is fetched on demand via an explicit tool call — the
extension does not continuously stream tab updates.

## `open_tab`

The `open_tab` tool opens a new browser tab at a given HTTP/HTTPS URL and
returns the new tab's `tabId`. Use it when a workflow requires two pages open
simultaneously — comparison tasks, cross-referencing data from two sources,
opening an auth flow on a second tab — without disrupting the user's current
tab.

`open_tab` is a thin wrapper (`open-tab-tool.ts`) that validates the URL
scheme (only `http`/`https` allowed; other schemes return
`unsupported_scheme`) and delegates to `openNewTab` in `page-actions.ts`,
which calls `requestOpenTab`. The browser extension calls
`tabs.create({ url })` and returns the new tab's numeric ID (as a string),
URL, and title. The agent should pass the returned `tabId` to all subsequent
reads and actions on that tab:

```
open_tab(url: "https://example.com")        → { tabId: "12345", ... }
read_current_page(tabId: "12345")            → page context with fresh IDs
click_element(kind: "link", id: "e5", tabId: "12345")
```

The new tab may not be the active foreground tab. Always pass the returned
`tabId`; omitting it will silently target the active tab, which may be a
different page. `open_tab` returns immediately after `tabs.create()` resolves
— it does not wait for the page to fully load. Call `read_current_page` on
the new tab to verify it loaded and to obtain fresh element IDs.

## Recommended workflow

```mermaid
flowchart TD
    A["list_tabs"] --> B{"choose target tab"}
    B --> C["read_current_page(tabId)"]
    C --> D{"need action?"}
    D -->|"yes"| E["action(tabId)"]
    E --> F{"navigation or mutation?"}
    F -->|"yes"| G["re-read page context on same tabId"]
    G --> D
    F -->|"no"| D
    D -->|"no"| H{"switch tab?"}
    H -->|"yes"| B
    H -->|"no"| I["done"]
    B -->|"need new tab"| J["open_tab(url)"]
    J --> C
```

The recommended multi-tab workflow is:

1. **`list_tabs`** — discover the connected browser's open tabs.
2. **Choose a tab** — select the `tabId` you want to work on from the returned
   list.
3. **Pass `tabId` to every subsequent call** — `read_current_page`,
   `click_element`, `fill_input`, `perform_batch`, `navigate_to_url`, and
   any other tab-operating tool. Keep using the same `tabId` until you
   intentionally switch.
4. **Re-read after navigation or mutation** — element IDs (`e5`, `f2`, `a1`)
   are short-lived. After any click that triggers navigation, after
   `navigate_to_url`, after `open_tab`, or after any DOM mutation that
   invalidates the current page snapshot, call `read_current_page` again on
   the same `tabId` to obtain fresh IDs before interacting with elements.
5. **Switch tabs explicitly** — to target a different tab, call `list_tabs`
   again (or reuse a known `tabId`) and pass the new `tabId` to subsequent
   calls. There is no implicit tab switching.

### When not to use `open_tab`

- You just need to navigate the current tab — use `navigate_to_url` instead.
- The user is already on the target page — just `read_current_page`.
- You need to follow a click path on the current page — use `click_element`.

## Chrome and Safari parity

Both extensions implement the same `tabId` targeting, `list_tabs`, and
`open_tab` behaviour using the same shared `BrijioBackgroundController` and
`TabsApi` interfaces. The WebExtensions `browser.tabs.query({})`,
`browser.tabs.get(tabId)`, and `browser.tabs.create({ url })` APIs are
available on both Chrome and Safari, so tab listing, targeting, and creation
work identically. Safari may return an empty tab list in private mode; the
agent can still target the active tab by omitting `tabId`.

## Editing guidance for this area

- If you change any MCP tool that touches page state, confirm whether it
  should accept `tabId` and thread it through to the WebSocket envelope.
- Update the `using-brijio` and `navigation` skills together with tool
  behaviour changes so agent guidance stays accurate.
- Preserve the active-tab fallback: when no `tabId` is provided, the system
  uses the active foreground tab. Do not introduce hidden selected-tab
  session state.
- Keep Chrome and Safari parity for `open_tab` and `list_tabs` — both
  extensions must support new tab-orienting features in the same change.
- When `tabId` is provided, the shared `page-reader` skips the
  `isRegularPageUrl` active-tab check and uses the specified tab directly;
  only the fallback path validates the active tab's URL.

## Related docs

- [Architecture: browser adapter pipeline](../architecture/browser-adapter-pipeline.md)
- [Architecture: MCP extension flow](../architecture/mcp-extension-flow.md)
- [MCP tools and skills](../integrations/mcp-tools-and-skills.md)
- [Workflows](../workflows.md)
- [ADR 0060: Explicit Tab Listing and Selection](../../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)
- [ADR 0062: Thread tabId Through the Entire Action Stack](../../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)
- [ADR 0063: Open Tab Action](../../docs/architecture/decisions/0063-open-tab-action.md)
- [Navigation skill](../../servers/mcp/skills/navigation/SKILL.md)
