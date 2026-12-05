---
type: "Workflow"
title: "Multi-tab Workflow"
description: "How agents use explicit per-call tabId targeting for reads, actions, batch operations, and navigation, including list_tabs, open_tab, and the re-read-after-navigation rule."
tags:
  [multi-tab, tab-targeting, list_tabs, open_tab, navigation, control-flow, mcp]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-70dd1b5e429044bdf703d26f
    resource: repo://clients/extensions/safari/src/background-entry.ts
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-9d0286f606200dfc6de654df
    resource: repo://servers/mcp/skills/navigation/SKILL.md
  - id: openwiki-source-0e2fefeaecdd03cb7671fcf2
    resource: repo://servers/mcp/skills/using-brijio/SKILL.md
  - id: openwiki-source-d271a889a370d9b3b8f12157
    resource: repo://servers/mcp/src/click-element-tool.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Multi-tab Workflow

Brijio lets an agent target a specific browser tab — including a background
tab — on every tool call, without any hidden "selected tab" session state.
Targeting is **explicit and per-call**: the agent passes a `tabId` into each
read, action, batch, and navigation call; when `tabId` is omitted the request
falls back to the active foreground tab. This makes multi-tab workflows
(comparison tasks, cross-referencing, filling a form while reading a second
page) possible without the user manually switching tabs for each operation.

The decisions that shape this workflow are
[ADR 0060](../../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)
(explicit tab listing and per-call `tabId`),
[ADR 0062](../../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)
(threading `tabId` through the whole action stack), and
[ADR 0063](../../docs/architecture/decisions/0063-open-tab-action.md) (the
`open_tab` action). For the end-to-end request path that `tabId` rides on, see
[MCP ↔ WebSocket ↔ Extension flow](../architecture/mcp-extension-flow.md).

## How tabId threads through the stack

`tabId` is a string on the wire — the raw Chrome/Safari tab ID rendered as a
string. It enters the system at the MCP tool input, is placed on the request
envelope's `target` field, and is decoded exactly once in the extension's
background controller.

```mermaid
flowchart TD
    A["Agent calls a tool with tabId"] --> B["MCP tool wrapper extracts tabId from input"]
    B --> C["page-actions.ts / page-context.ts pass tabId to websocket-client"]
    C --> D["targetEnvelope adds target.tabId to the request envelope"]
    D --> E["WebSocket relay forwards envelope unchanged"]
    E --> F["BrijioBackgroundController.extractTabId parses target.tabId to number"]
    F --> G{tabId present?}
    G -->|yes| H["shared page-reader uses the numeric tabId directly"]
    G -->|no| I["shared page-reader queries active tab fallback"]
    H --> J["chrome.tabs.sendMessage(tabId, message) / chrome.tabs.update(tabId, ...)"]
    I --> J
```

Caption: per-call `tabId` flows from MCP tool input through the envelope `target`
field to the extension, where `extractTabId` is the one place it is decoded.

The layers involved, in order:

1. **MCP tool wrappers** (`*-tool.ts`) — every tab-operating tool's `inputSchema`
   includes `tabIdInput = z.string().optional()` ("Optional Brijio tab ID to
   target."). The wrapper normalizes input, validates `tabId` (a non-empty
   string when provided), and forwards it to `page-actions.ts` / `page-context.ts`.
2. **page-actions.ts / page-context.ts** — the thin config-forwarding layer.
   Each exported function accepts an optional `tabId?: string` and resolves the
   effective target with `tabId ?? config.defaultTabId` before calling
   `websocket-client.ts`.
3. **websocket-client.ts** — `targetEnvelope()` merges `target.tabId` onto the
   request envelope **only when a value is present**; with no target the
   envelope is sent unchanged (relay picks the default browser / active tab).
4. **WebSocket relay** — forwards the envelope verbatim. It never inspects or
   strips `target.tabId`.
5. **BrijioBackgroundController** — `extractTabId(message)` reads
   `message.target.tabId`, returns `undefined` when absent, and
   `Number.parseInt`-validates it otherwise. This is the **only** place the
   string-on-the-wire becomes a number. The controller forwards the numeric
   `tabId` into every adapter call (`pageReader.getPageContext(tabId)`,
   `pageActions.*(..., tabId)`, `pageBatch.performBatch(message, tabId)`,
   `pageNavigation.navigateToUrl(url, tabId)`).
6. **Shared page-reader** (`page-reader.ts`) — `readActiveTabPage`,
   `performActiveTabAction`, and `performActiveTabBatch` each take an optional
   `tabId?: number`. When provided they **skip** the
   `tabs.query({ active: true, currentWindow: true })` lookup and use the tab
   ID directly; the resolved tab is then targeted by
   `scripting.executeScript({ target: { tabId }, ... })` and
   `tabs.sendMessage(tabId, message)`.
7. **Browser adapters** (Chrome `background.ts`, Safari `background.ts` /
   `background-entry.ts`) — forward `tabId` straight through to the shared
   page-reader and to `navigateActiveTabToUrl(url, tabId)`.

`list_tabs` and `open_tab` are browser-wide operations and do **not** take a
`tabId` input — `list_tabs` enumerates the browser, and `open_tab` _returns_ a
new `tabId` rather than consuming one.

### The fallback rule

When `tabId` is omitted (or not a safe integer), the shared page-reader falls
back to `deps.tabs.query({ active: true, currentWindow: true })` and targets
that tab. There is no hidden selected-tab session state — targeting is always
per-call, consistent with how `browserInstanceId` works. Existing callers and
tests that omit `tabId` keep working unchanged.

## list_tabs: discovering tabs

`list_tabs` returns all open tabs in the connected browser, including
background tabs. The extension's `tabLister` adapter queries `tabs.query({})`
and filters to regular HTTP/HTTPS pages with `isRegularPageUrl()` (rejecting
`chrome://`, `chrome-extension://`, `about:`, `file://`, `safari://`).
Incognito tabs are excluded for now.

Each returned `TabInfo` carries:

```ts
interface TabInfo {
  tabId: string; // raw Chrome/Safari tab id as a string
  windowId: string; // raw window id as a string
  title: string;
  url: string; // HTTP/HTTPS only
  active: boolean; // user's currently focused tab
  supported: boolean; // always true for listed tabs
}
```

If the extension does not supply a `tabLister` adapter, the controller returns
a `tab_list_response` with `ok: false, error.code: 'not_supported'`.

## open_tab: creating a new tab

`open_tab` opens a new browser tab at a given HTTP(S) URL and returns the new
tab's `tabId`. Use it when a workflow needs two pages open simultaneously —
comparing two pages, cross-referencing data, opening an auth flow — without
disrupting the user's current tab. The returned `tabId` should be passed to all
subsequent reads and actions on the new tab.

`open_tab` is implemented by the `PageOpenTabAdapter` (`pageOpenTab.openTab(url)`
on `BrijioBackgroundControllerOptions`). When the adapter is absent the
controller returns an `open_tab_response` with `ok: false, error.code:
'not_supported'`. When `tabs.create()` throws, the adapter surfaces an
`open_tab_failed` error.

Notes that matter for multi-tab workflows:

- `open_tab` returns immediately after `tabs.create()` resolves — it does **not**
  wait for the new page to fully load. To verify the page loaded correctly,
  call `read_current_page` on the new `tabId`, the same as after
  `navigate_to_url`.
- The new tab may **not** be the active foreground tab. Always pass the
  returned `tabId` to subsequent calls — omitting it targets the active tab,
  which may be a different page.
- `close_tab` and tab ownership tracking are deferred (P2.5); the user closes
  tabs the agent opens.

## Recommended workflow

```mermaid
flowchart TD
    A["list_tabs"] --> B["Choose a tabId from the response"]
    B --> C["Pass tabId into read / action / batch / navigation calls"]
    C --> D{"Navigation or mutation that invalidates IDs?"}
    D -->|yes| E["Re-read page context with the same tabId"]
    E --> C
    D -->|no, continue working| C
    C --> F["Intentionally switch tabs?"] -->|yes| B
```

Caption: the discover → target → re-read loop an agent follows for multi-tab work.

1. **Discover** — call `list_tabs` to get every open tab and its `tabId`.
   (Call `list_browsers` first if more than one browser may be connected, and
   pass `browserInstanceId` throughout.)
2. **Choose** a `tabId` for the tab you want to work on.
3. **Target** — pass that `tabId` into `read_current_page`, `click_element`,
   `fill_input`, `fill_editable`, `set_checked`, `select_options`,
   `submit_form`, `upload_file`, `perform_batch`, and `navigate_to_url`. The
   `tabId` is a string — pass the exact value returned by `list_tabs` (or
   `open_tab`).
4. **Keep using the same `tabId`** on every call until you intentionally switch
   tabs. There is no implicit "current tab" carried between calls.
5. **Re-read after navigation or mutations** that invalidate short-lived target
   IDs. Element IDs (`e5`, `f2`, form IDs) expire when the page changes — after
   `navigate_to_url`, a form submission, or any DOM update — so call
   `read_current_page(tabId)` again before interacting with new elements. This
   is the same stale-target rule as single-tab workflows, applied per tab.

For a tab opened with `open_tab`, the cycle is `open_tab` (returns `tabId`) →
`read_current_page(tabId)` → interact with `tabId`.

## When to use tabId

| Scenario                                                      | Use `tabId`?                                      |
| ------------------------------------------------------------- | ------------------------------------------------- |
| User refers to a specific background tab by name or URL       | Yes — `list_tabs` first to find the right `tabId` |
| User says "do X on the Brijio tab" (not the active tab)       | Yes                                               |
| User says "do X on the tab I have open"                       | Yes — `list_tabs` first                           |
| Agent opened a tab via `open_tab` and wants to continue on it | Yes — pass the returned `tabId`                   |
| User says "do X on this page" (no tab ambiguity)              | No — active tab is fine                           |

## Failure modes

- **`no_active_tab`** — returned when `tabId` is omitted and no active tab
  with a URL is available.
- **`unsupported_page`** — the resolved tab's URL is not HTTP/HTTPS.
- **`no_such_tab` / tab closed** — a tab can close between `list_tabs` and a
  subsequent `tabId`-targeted action. The extension must return a clear
  tab-not-found error rather than silently acting on a different tab.
- **`open_tab_failed`** — `tabs.create()` failed (e.g. pop-up blocking). The
  background-context extension call should have the necessary permissions; if
  not, the error is surfaced as `open_tab_failed`.
- **`not_supported`** — the connected extension does not implement `tabLister`
  (for `list_tabs`) or `pageOpenTab` (for `open_tab`).

## Editing this area

- If you change any MCP tool that touches page state, confirm whether it should
  accept `tabId`, and thread the value end-to-end (tool wrapper → page-actions /
  page-context → websocket-client → controller adapter). A `tabId` accepted by
  the schema but dropped downstream is a no-op bug.
- Update the `using-brijio` and `navigation` skills together with tool behavior
  changes — they are the agent-facing description of this workflow.
- Keep Chrome and Safari in sync. Both implement the same `TabsApi`,
  `TabListerAdapter`, `PageOpenTabAdapter`, and navigation adapters; both use
  the same `BrijioBackgroundController` from `@brijio/shared`. Safari uses the
  `browser.*` namespace (already handled by the existing `BrowserApi`
  interface) and may return an empty tab list in private mode.

## Related docs

- [MCP ↔ WebSocket ↔ Extension flow](../architecture/mcp-extension-flow.md) — the end-to-end request path `tabId` rides on.
- [MCP server](../architecture/mcp-server.md) — tool inventory and `tabIdInput` schema.
- [Data and protocol](../data-and-protocol.md) — `TabInfo` and `list_tabs` / `open_tab` protocol types.
- [Action approval](action-approval.md) — approval flow that wraps tab-targeted actions.
- [ADR 0060](../../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md) — explicit tab listing and selection.
- [ADR 0062](../../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md) — threading `tabId` through the action stack.
- [ADR 0063](../../docs/architecture/decisions/0063-open-tab-action.md) — the `open_tab` action.
