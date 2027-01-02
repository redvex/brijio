---
type: "Reference"
title: "Multi-tab Workflow"
openwiki_generated: true
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-9d0286f606200dfc6de654df
    resource: repo://servers/mcp/skills/navigation/SKILL.md
  - id: openwiki-source-0e2fefeaecdd03cb7671fcf2
    resource: repo://servers/mcp/skills/using-brijio/SKILL.md
  - id: openwiki-source-5ed33ac94d61e6c5b4d5710f
    resource: repo://servers/mcp/src/batch-tool.ts
  - id: openwiki-source-5a3706e1092bd885c9371b8a
    resource: repo://servers/mcp/src/list-tabs-tool.ts
  - id: openwiki-source-d58aa506c8010e3c5ed54f35
    resource: repo://servers/mcp/src/navigate-to-url-tool.ts
  - id: openwiki-source-5010399594ba6e70492859fd
    resource: repo://servers/mcp/src/open-tab-tool.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-7c07f491a7b95deca63dcedd
    resource: repo://servers/mcp/src/page-reading-tool.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Multi-tab Workflow

Brijio's MCP tool surface treats the browser tab as an **explicit, per-call
target**. There is no hidden "currently selected tab" session state that the
server remembers between calls. Instead, every tool that touches page state
either receives a `tabId` argument on that specific call or, when `tabId` is
omitted, falls back to the user's active foreground tab.

This makes multi-tab behavior deterministic: an agent (or a workflow) decides
which tab to address on each call and keeps threading the same `tabId` forward.
The pattern is **list tabs → choose a `tabId` → thread it through every
subsequent read, action, batch, and navigation call → re-read after anything
that invalidates page context**.

## The tabId invariant

The core rule, enforced across the tool layer:

- `tabId` is **explicit and per-call**. It is a string (e.g. `"97212078"`,
  the raw Chrome/Safari tab id), passed on each tool invocation that should
  target a specific tab.
- When `tabId` is omitted, the system falls back to the **active foreground
  tab**. Omitting it is _not_ equivalent to "continue on the tab I used last
  time" — it means "use whatever tab is focused right now", which may be a
  different page.
- There is no selected-tab session state on the server. Each call resolves
  its target independently from its own arguments (plus the configured
  `defaultBrowserInstanceId` / `defaultTabId` server-side defaults).

This is why skills instruct agents to **always pass the returned `tabId`** after
`open_tab`, and to pass a discovered `tabId` whenever the user refers to a tab
other than the active one. See
[Using Brijio: Multi-Tab Targeting](../../servers/mcp/skills/using-brijio/SKILL.md)
and [Navigation: Opening a New Tab](../../servers/mcp/skills/navigation/SKILL.md).

## Recommended workflow

```mermaid
sequenceDiagram
    participant Agent
    participant MCP as MCP tool layer
    participant Extension as Browser extension
    Agent->>MCP: list_tabs(browserInstanceId?)
    MCP->>Extension: list_tabs
    Extension-->>MCP: tabs: [{tabId, title, url, active, supported}]
    MCP-->>Agent: tab list
    Agent->>Agent: choose tabId
    Agent->>MCP: read_current_page(tabId)
    MCP->>Extension: page context for tabId
    Extension-->>MCP: page context with short-lived IDs
    MCP-->>Agent: page context
    Agent->>MCP: click_element / perform_batch / navigate_to_url (tabId)
    MCP->>Extension: action on tabId
    Extension-->>MCP: result
    MCP-->>Agent: result
    Agent->>MCP: read_current_page(tabId) again
    Note over Agent: re-read after navigation or DOM change
```

The diagram shows the canonical loop: discover tabs, pick one, then
read → act → re-read on that same `tabId`.

1. **Discover.** Call `list_tabs` to enumerate every open tab in the connected
   browser, including background tabs. Each tab is returned as a `TabInfo`
   with `tabId`, `windowId`, `title`, `url`, an `active` flag, and a
   `supported` flag (only HTTP/HTTPS tabs are supported). See
   [protocol TabInfo](../../packages/shared/src/protocol.ts#L64-L75).
2. **Choose.** Pick the `tabId` of the tab you want to work on — typically by
   matching `title` or `url`, or the `active: true` tab when no specific tab
   is requested.
3. **Thread.** Pass that `tabId` into subsequent `read_current_page`,
   `click_element`, `fill_input`, `perform_batch`, and `navigate_to_url`
   calls so they all address the same tab.
4. **Hold.** Keep using the same `tabId` until you intentionally switch tabs.
   Do not re-call `list_tabs` between actions unless the tab set may have
   changed.
5. **Re-read.** After navigation or any mutation that invalidates short-lived
   element IDs, re-read page context with `read_current_page(tabId)` before
   interacting again. Element IDs (`e5`, `f2`, …) expire when the page changes.

## Tool inputs and the active-tab fallback

Every tool that reads or mutates page state accepts an optional `tabId` of type
`string | undefined`. The normalizers validate it the same way everywhere: if
provided it must be a non-empty string, otherwise the call is rejected with
`invalid_tool_input`; if omitted it resolves to `undefined` and the action
layer falls back to `config.defaultTabId` and ultimately the active tab. This
pattern is shared by `read_current_page`, `click_element`, `fill_input`,
`set_checked`, `select_options`, `submit_form`, `upload_file`,
`navigate_to_url`, `perform_batch`, and the screenshot/download tools.

The fallback resolution lives in the shared action layer, where each request
computes `tabId: tabId ?? config.defaultTabId` before sending the WebSocket
envelope; a still-`undefined` `tabId` reaches the extension, which queries the
active tab via `tabs.query({ active: true, currentWindow: true })` and returns
`no_active_tab` if none is available. See
[navigateToCurrentPageUrl](../../servers/mcp/src/page-actions.ts#L281-L298) and
[readActiveTabPage](../../packages/shared/src/page-reader.ts#L64-L120).

`list_tabs` itself is the discovery entry point: it takes only an optional
`browserInstanceId` (no `tabId`, since the whole point is to _list_ tabs) and
returns the tab set that the agent then targets. See
[list-tabs-tool](../../servers/mcp/src/list-tabs-tool.ts#L6-L14).

## Opening new tabs

The `open_tab` tool opens a new browser tab at a given HTTP(S) URL and returns
its brand-new `tabId`. Use it when a workflow needs a second page open
simultaneously — comparison tasks, cross-referencing — without disrupting the
user's current tab.

```
open_tab(url: "https://example.com")        → { tabId: "12345", url, title }
read_current_page(tabId: "12345")            → fresh page context
click_element(kind: "link", id: "e5", tabId: "12345")
```

Two things to remember, both called out by the skills:

- **`open_tab` does not accept `tabId`** — it _creates_ one. Its input is just
  `url` plus optional `browserInstanceId`, and the returned `tabId` is the
  handle for all later work on that tab. See
  [OpenTabInput](../../servers/mcp/src/open-tab-tool.ts#L5-L13).
- **The new tab may not be the active foreground tab.** Always pass the
  returned `tabId` to subsequent calls; omitting it would silently retarget
  the active tab, which is a different page.

If the workflow instead needs to move the _current_ tab to a new URL, use
`navigate_to_url` (which navigates in place) rather than `open_tab`.

## Navigation and re-reading

`navigate_to_url` drives a tab (active or explicitly targeted) to an HTTP(S)
URL and reports the final `url`, `title`, `redirected`, `navigationMs`, and
`timestamp`. After it succeeds you still have **no element IDs** — the result
only carries URL/title metadata. A follow-up `read_current_page(tabId)` is
required before any `click_element`, `fill_input`, or `perform_batch`.

This is the same short-lived-ID discipline the [Navigation skill](../../servers/mcp/skills/navigation/SKILL.md)
teaches for click-through flows: after any click or navigation that changes the
page, re-read before interacting. Brijio additionally tracks visible form
state and returns `stale_context` when the visible form structure changed
between read and action — on that error, re-read and retry. See
[Using Brijio: Short-Lived IDs](../../servers/mcp/skills/using-brijio/SKILL.md).

## Batch actions

`perform_batch` runs up to 20 explicit write actions
(`click`, `write_text`, `set_checked`, `select_options`, `submit_form`,
`upload_file`) on a single page in one call. It accepts the same `tabId` as
the individual action tools, plus `pageContextId`/`visibleContextId` for
staleness protection and an optional `readAfterActions` to refresh context in
the same round trip. See
[performBatchTool](../../servers/mcp/src/batch-tool.ts#L16-L52).

Use `perform_batch` only after reading the page and choosing valid IDs from
that context; it is for compact write sequences on one page, not for hidden
reads or open-ended automation. If it returns `data.aborted: true` (e.g.
navigation aborted the remaining actions), stop using the old IDs, re-read,
and decide whether to retry against fresh context.

## What to watch for when editing this area

When changing a tool that touches page state, confirm whether it should accept
`tabId` and update the `using-brijio` and `navigation` skills together with the
tool behavior change — the skills are the agent-facing contract for these
inputs.

A concrete gotcha: `navigate_to_url` and `perform_batch` **declare** `tabId`
in their tool input interfaces, but their input normalizers currently build the
normalized request from only `url` and `browserInstanceId` and do not pass
`tabId` into the action layer. So although the action layer
([navigateToCurrentPageUrl](../../servers/mcp/src/page-actions.ts#L281-L298),
[performBatch](../../servers/mcp/src/page-actions.ts#L318-L352)) fully supports
`tabId`, these two tool wrappers will drop a caller-supplied `tabId` today.
The `read_current_page`, `click_element`, and `fill_*` tools do thread `tabId`
correctly through their normalizers. If you rely on `tabId` with
`navigate_to_url` or `perform_batch`, verify the wrapper is fixed first, or
target the tab another way. See
[navigate-to-url normalizeInput](../../servers/mcp/src/navigate-to-url-tool.ts#L43-L73)
and
[performBatchTool options](../../servers/mcp/src/batch-tool.ts#L87-L99).

Keep the fallback behavior in mind as well: even tools that correctly thread
`tabId` resolve an omitted value to `config.defaultTabId` before the active
tab, so a server configured with `defaultTabId` will silently override the
active-tab expectation unless that default is unset.

## Related pages

- [MCP ↔ WebSocket ↔ Extension flow](../architecture/mcp-extension-flow.md)
- [Data and protocol](../data-and-protocol.md)
- [Action approval](action-approval.md)
