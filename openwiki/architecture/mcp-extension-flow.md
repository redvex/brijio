---
type: "Reference"
title: "MCP ↔ WebSocket ↔ Extension Flow"
description: "End-to-end runtime path from an MCP tool call through the WebSocket relay to the browser extension and back, including tabId threading, the per-request envelope target, and the stale-target re-read rule."
tags:
  [
    mcp,
    websocket,
    browser-extension,
    control-flow,
    tab-targeting,
    stale-context,
  ]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-defeddf5a6c0bfc50c953003
    resource: repo://docs/architecture/decisions/0041-reliable-target-identity-and-stale-target-handling.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-bc65bb054d93f6f2010c5def
    resource: repo://packages/shared/src/content-handler.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-d271a889a370d9b3b8f12157
    resource: repo://servers/mcp/src/click-element-tool.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# MCP ↔ WebSocket ↔ Extension Flow

Brijio is built around explicit, request-driven browser access: an AI agent
calls an MCP tool, the MCP server opens a short-lived WebSocket to the relay,
the relay forwards the request to the connected extension for the chosen
browser instance, the extension performs the tab-level work, and the structured
result flows back over the same path. There is no persistent MCP↔extension
channel and no ambient browser mirroring — every read, action, navigation, and
batch is one round trip.

This page traces that round trip end-to-end and documents the two targeting
decisions that shape it: per-call `tabId` threading
([ADR 0060](../../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md),
[ADR 0062](../../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md))
and the stale-target re-read rule
([ADR 0041](../../docs/architecture/decisions/0041-reliable-target-identity-and-stale-target-handling.md)).
It deliberately stops short of the tool inventory (see
<!-- openwiki: broken internal link [../architecture.md#mcp-server] heading anchor "mcp-server" does not exist in "../architecture.md". Fix the href or restore the target, then delete this comment. -->

[MCP server](../architecture.md#mcp-server)) and the relay internals (see the
relay section of the architecture overview); link targets are noted below.

## The shared envelope

Every request and response on the wire is a `BrijioEnvelope` (aliased from
`WebSocketEnvelope`). Its shape is the contract that every hop agrees on:

```ts
interface WebSocketEnvelope {
  type: "message";
  id?: string;
  target?: {
    browserInstanceId?: string;
    tabId?: string;
  };
  payload: unknown;
}
```

`id` correlates a response to its request. `target.browserInstanceId` selects
_which connected browser_ should handle the request, and `target.tabId`
selects _which tab within that browser_. Both are optional and stateless —
there is no hidden selected-tab or selected-browser session state. When either
is omitted the system falls back (to the only online browser, or to the active
foreground tab). `payload` carries the typed request or result
(`get_page_context`, `perform_action`, `navigate_to_url_response`, an error
envelope, etc.).

## End-to-end sequence

The diagram below shows a representative action tool call (`click_element`)
flowing down to a specific tab and the structured result flowing back. The
same shape applies to `read_current_page`, `fill_input`, `perform_batch`,
`navigate_to_url`, and the other tab-scoped tools.

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant MCP as MCP Server (mcp-server.ts)
    participant WSClient as websocket-client.ts
    participant Relay as WS Relay (server.ts)
    participant Ctrl as BrijioBackgroundController
    participant Reader as page-reader.ts / background.ts
    participant CS as Content Script (tab)

    Agent->>MCP: click_element { kind, id, tabId: "42", pageContextId }
    MCP->>MCP: click-element-tool.ts normalizes input, extracts tabId
    MCP->>WSClient: clickCurrentPageElement(config, target, browserInstanceId, tabId, pageContextId)
    WSClient->>WSClient: targetEnvelope() sets envelope.target.tabId
    WSClient->>Relay: open WS, auth, send envelope { target: { tabId: "42" } }
    Relay->>Relay: selectBrowser(presence, browserInstanceId)
    Relay->>Ctrl: forward envelope unchanged to extension socket
    Ctrl->>Ctrl: handleSocketMessage extracts target.tabId via extractTabId()
    Ctrl->>Reader: pageActions.click(target, pageContextId, visibleContextId, 42)
    Reader->>Reader: resolve tabId 42 (else active tab fallback)
    Reader->>CS: executeScript + sendMessage(42, perform_click)
    CS-->>Reader: ActionResult { ok, data } or { ok: false, code }
    Reader-->>Ctrl: PageActionResult
    Ctrl-->>Relay: response envelope (same id)
    Relay-->>WSClient: routed back via pendingRequests map
    WSClient-->>MCP: parsed BrijioClickElementResult
    MCP-->>Agent: tool result (JSON)
```

_Caption: a `click_element` call threaded with `tabId` from the agent down to a
specific tab's content script and back. The relay forwards the envelope
unchanged; only the controller unpacks `target.tabId`._

## Hop by hop

### 1. MCP tool registration and input

`servers/mcp/src/mcp-server.ts` builds the `brijio-mcp` `McpServer` and
registers each tool with a Zod `inputSchema`. Two optional targeting fields are
declared once and reused across every tab-scoped tool:

- `browserInstanceIdInput` — `z.string().optional()`, "Optional Brijio browser
  instance ID to target."
- `tabIdInput` — `z.string().optional()`, "Optional Brijio tab ID to target."

The tool handler is a thin wrapper: it logs the call, delegates to the tool's
own module (e.g. `clickElement(pageContextConfig, input)`), and serializes the
result into MCP `content`. Each tool module normalizes its raw input and
extracts `tabId` before calling into `page-actions.ts` or `page-context.ts`.
For example, `click-element-tool.ts` pulls `tabId` out of `ClickElementInput`
and passes it as the fourth argument to `clickCurrentPageElement`.

### 2. page-actions.ts / page-context.ts — thread tabId into the request

The MCP-side action functions in `servers/mcp/src/page-actions.ts`
(`clickCurrentPageElement`, `fillCurrentPageInput`, `navigateToCurrentPageUrl`,
`performBatch`, etc.) and the page-context functions in
`servers/mcp/src/page-context.ts` (`getCurrentPageContext`,
`getCurrentPageContent`) all accept an optional `tabId?: string`. They resolve
the effective target with `tabId ?? config.defaultTabId` (and
`browserInstanceId ?? config.defaultBrowserInstanceId`) and hand the resulting
`PageContextRequestOptions` / action options to `websocket-client.ts`.

`BrijioPageActionsConfig` also carries a `defaultTabId` so a deployment can pin
a default tab without per-call arguments, but the per-call value always wins.

### 3. websocket-client.ts — build and send the envelope

Each `request*` function in `servers/mcp/src/websocket-client.ts` calls the
private `requestBrijio<T>()` helper. `requestBrijio` is the single choke point
for the MCP→relay half of the round trip:

1. If the pairing token is empty it short-circuits with `authRequiredResponse()`.
2. It opens a fresh `WebSocket` to `options.websocketUrl`, sends an auth
   envelope, and waits for `auth_success`.
3. On success it sends `targetEnvelope(options)`, which spreads the original
   request envelope and adds `target: { browserInstanceId?, tabId? }` only when
   at least one is present — so an untargeted request stays untargeted.
4. It parses the next non-router-error message with the tool-specific
   `parseEnvelope` (e.g. `parseClickActionResultEnvelope`), correlating on the
   shared `requestId` (`mcp-<timestamp>-<random>`).
5. A `timeoutMs` guard resolves with `timeoutResponse(...)` if no matching
   response arrives; socket `error`/`close` resolve with
   `connectionFailedResponse(...)`.

Each request gets its own `requestId` and its own socket; there is no
connection pooling or multiplexing on the MCP side.

### 4. WebSocket relay — route, don't interpret

`servers/websocket/src/server.ts` is a stateless forwarder scoped by pairing
token. After auth, each connection is tagged with a `scopeKey` derived from the
token (via `createScopeKey`), and extensions additionally announce browser
presence (`browser_presence_announce`) which is stored in a `presence` map
keyed by `(scopeKey, browserInstanceId)`.

For an MCP message, `handleMcpMessage` either answers locally
(`list_browsers` builds a `browser_list` from presence) or selects a target
browser with `selectBrowser(records, message.target?.browserInstanceId)` and
forwards the **entire envelope unchanged** to that extension's socket. The
relay never inspects or strips `target.tabId` — it is preserved verbatim for
the extension. If no browser matches it returns a `browser_unavailable` (or
`ambiguous_browser_target`) error envelope directly to the MCP socket.

Responses coming back from an extension are correlated by `message.id` in
`routeExtensionResponse`: the relay looks up the MCP socket that registered
that `id` in `pendingRequests`, deletes the entry, and forwards the response
envelope to it. On socket close, `cleanupPendingRequestsForSocket` drops any
still-pending requests for that peer.

See the architecture overview's relay section for presence, keepalive, and
multi-browser routing details.

### 5. Extension background — BrijioBackgroundController

The extension side is a thin adapter around the shared
`BrijioBackgroundController` in `packages/shared/src/background-controller.ts`
(see [Browser Extension Adapters](browser-extensions.md)). The controller owns
the persistent WebSocket to the relay, presence announcement, keepalive,
reconnect/backoff, and request dispatch.

`handleSocketMessage(data)` is the entry point for every relayed request. It
parses the envelope and immediately calls `extractTabId(message)`:

```ts
function extractTabId(message: unknown): number | undefined {
  if (!isRecord(message)) return undefined;
  const target = message.target;
  if (!isRecord(target)) return undefined;
  if (typeof target.tabId !== "string" || target.tabId.length === 0)
    return undefined;
  const numericId = Number.parseInt(target.tabId, 10);
  return Number.isSafeInteger(numericId) ? numericId : undefined;
}
```

This is the one place `target.tabId` is decoded: a string on the wire becomes
the numeric tab ID the browser APIs expect. `extractTabId` returns `undefined`
when absent, which is exactly the "fall back to active tab" signal.

The controller then dispatches by payload type, bumping `pendingRequestCount`
around each handler and forwarding `tabId` into every adapter call:

- `isGetPageContextEnvelope` → `handlePageContextRequest(id, tabId)` →
  `pageReader.getPageContext(tabId)`
- `isGetPageContentEnvelope` → `handlePageContentRequest(id, index, tabId)` →
  `pageReader.getPageContent(index, tabId)`
- `isPerformActionEnvelope` → `handlePerformActionRequest(id, action,
pageContextId, visibleContextId, tabId)` → the matching `pageActions.*`
  adapter method
- `isPerformBatchEnvelope` → `handlePerformBatchRequest(id, payload, tabId)` →
  `pageBatch.performBatch(message, tabId)`
- `isNavigateToUrlEnvelope` → `handleNavigateToUrlRequest(id, url, tabId)` →
  `pageNavigation.navigateToUrl(url, tabId)`
- `isListTabsEnvelope`, `isOpenTabEnvelope`, download/fetch/screenshot envelopes
  are handled by their own adapters (some, like `list_tabs` and `open_tab`, are
  browser-wide and do not take a `tabId`).

Each handler serializes its result back over the controller's socket as the
matching `*_response` or `*_error_response` envelope, reusing the original
`message.id` so the relay can route it to the waiting MCP socket.

### 6. Shared page-reader and browser adapters — resolve the tab

`packages/shared/src/page-reader.ts` holds the tab-resolution logic shared by
Chrome and Safari. `readActiveTabPage`, `performActiveTabAction`, and
`performActiveTabBatch` each take an optional `tabId?: number` and follow the
same pattern:

```ts
let resolvedTabId: number;
if (tabId !== undefined) {
  resolvedTabId = tabId;
} else {
  const [activeTab] = await deps.tabs.query({
    active: true,
    currentWindow: true,
  });
  // ... no_active_tab / unsupported_page guards ...
  resolvedTabId = activeTab.id;
}
```

When `tabId` is provided the active-tab query is skipped entirely and the
explicit tab is used directly; when omitted, the foreground tab is resolved and
validated against `isRegularPageUrl` (only HTTP/HTTPS tabs are eligible). The
resolved tab is then targeted by `scripting.executeScript({ target: { tabId },
files: ['content.js'] })` (idempotent re-injection per ADR 0043) followed by
`tabs.sendMessage(resolvedTabId, message)`. A `show_brijio_tab_indicator`
message is sent first so the user can see which tab the agent is controlling.

The browser adapters forward `tabId` straight through:

- **Chrome** (`clients/extensions/chrome/src/background.ts`) wires
  `pageReader.getPageContext` / `getPageContent` to `sharedReadActiveTabPage`,
  each `pageActions.*` method to a `performActiveTab*` wrapper, and
  `pageNavigation.navigateToUrl` to `navigateActiveTabToUrl(url, tabId)`.
  `navigateActiveTabToUrl` uses `chrome.tabs.update(targetTabId, { url })` when
  `tabId` is present and falls back to `chrome.tabs.query({ active: true,
currentWindow: true })` otherwise, wrapped in a 10s `withTabTimeout`.
- **Safari** (`clients/extensions/safari/src/background.ts` +
  `background-entry.ts`) mirrors this with `browser.*` APIs: the
  `SafariPageReaderAdapter` and the inline `pageActions`/`pageBatch` objects in
  `background-entry.ts` all accept `tabId` and forward it to the shared
  `sharedPerformActiveTabAction` / `sharedPerformActiveTabBatch` helpers.

### 7. Content script — perform and return

The content script (built from `packages/shared/src/content-handler.ts`) runs
in the targeted tab and answers the `sendMessage` request. It extracts page
context, performs the click/fill/submit/etc., and returns a `ContentResponse`
(`{ ok: true, data }` or `{ ok: false, error: { code, message, detail? } }`)
that the page-reader maps back into the `PageReadResult` / `PageActionResult`
shapes the controller serializes. This is also where the stale-target rule is
enforced (next section).

## Representative trace: read_current_page

A read flows through the same hops with the page-context payload type:

1. **Agent** calls `read_current_page { includeContent, tabId }`.
2. **`mcp-server.ts`** handler calls `readCurrentPage(pageContextConfig, input)`.
3. **`page-reading-tool.ts`** normalizes input, calls
   `getCurrentPageContext(config, browserInstanceId, tabId)`.
4. **`page-context.ts`** calls `requestPageContext({ ..., tabId })`.
5. **`websocket-client.ts`** builds a `get_page_context` envelope, `targetEnvelope`
   adds `target.tabId`, auths, and sends it.
6. **`server.ts`** selects the browser from presence and forwards the envelope
   unchanged to the extension socket.
7. **`background-controller.ts`** `handleSocketMessage` → `extractTabId` →
   `handlePageContextRequest(id, tabId)` → `pageReader.getPageContext(tabId)`.
8. **Chrome/Safari adapter** → `sharedReadActiveTabPage({ type:
'extract_page_context', ... }, deps, tabId)` → resolves the tab →
   `executeScript` + `sendMessage(resolvedTabId, ...)`.
9. **`content-handler.ts`** returns the extracted context (with
   `pageContextId`) as a `ContentResponse`.
10. The result flows back: reader → controller (`createPageContextResponse`) →
    relay (`routeExtensionResponse` by `id`) → `websocket-client.ts`
    (`parsePageContextEnvelope`) → `page-reading-tool.ts` (optionally fetches
    content chunks with the same `tabId`) → MCP `content` → agent.

## tabId threading rules

The threading model is deliberately stateless and per-call
([ADR 0060](../../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md),
[ADR 0062](../../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)):

- **MCP tool wrappers accept a per-call `tabId`.** It is an optional string in
  every tab-scoped tool's `inputSchema` (`tabIdInput`).
- **It is included in the protocol envelope target.** `targetEnvelope` in
  `websocket-client.ts` sets `target.tabId` only when a value is present; the
  relay forwards `target` unchanged.
- **Shared helpers prefer `tabId` over active-tab lookup.** `readActiveTabPage`,
  `performActiveTabAction`, `performActiveTabBatch`, and
  `navigateActiveTabToUrl` skip the `tabs.query({ active: true, currentWindow:
true })` call whenever a numeric `tabId` is supplied.
- **When omitted, fall back to the active tab.** Omitting `tabId` (or
  `extractTabId` returning `undefined`) reproduces the pre-targeting behaviour
  exactly, so existing callers keep working.
- **There is no hidden selected-tab session state.** Targeting is explicit on
  each call, mirroring how `browserInstanceId` works. A workflow that wants to
  keep working on the same tab must keep passing that `tabId` on every call (see
  [Multi-tab workflow](../workflows/multi-tab.md)).

`list_tabs` and `open_tab` are browser-wide operations and do not take a
`tabId`; `open_tab` returns the new tab's `tabId` for subsequent targeting.

## Stale-target re-read rule

Page-context IDs (`bb-1`, `bb-2`, …) and the `pageContextId` returned by
`read_current_page` are short-lived. After a navigation or a DOM change that
invalidates them, acting on stale IDs silently targets the wrong element.
[ADR 0041](../../docs/architecture/decisions/0041-reliable-target-identity-and-stale-target-handling.md)
defines two distinct signals the content script returns _before_ performing an
action:

- **`page_navigated`** — the content script keeps a module-scoped
  `pageContextVersion` counter, incremented on every `pageshow` event (full
  navigation, including back/forward cache). `read_current_page` embeds the
  current `pageContextId` in its response. When an action request carries a
  `pageContextId` that no longer matches `pageContextVersion`, the content
  script returns `page_navigated` with `previousContextId` / `currentContextId`
  in `detail` and performs no action. This is definitive: the entire previous
  snapshot is invalid.
- **`stale_context`** — each action target accepts optional validation fields
  (`expectedText`, `expectedHref`, `expectedRole` for clicks; `expectedLabel`
  for form controls and forms; `expectedText` for editables). If the element at
  the positional ID exists but its label/href/role/text does not match, the
  content script returns `stale_context` with a `detail` describing expected
  vs. found. The page may have shifted minimally; re-reading may produce similar
  IDs.

`target_not_found` remains its own code (the positional ID is out of range —
likely a bug, re-read to verify). Together these give the agent structured
recovery guidance: on `page_navigated` or `stale_context`, re-read the page
with `read_current_page` and retry with fresh IDs and a fresh `pageContextId`.
SPA-internal mutations are intentionally _not_ folded into `pageContextId`
(they would cause false positives); they are left to `stale_context` and the
optional `visibleContextId` check.

## Failures and timeouts

- **No / multiple browsers online.** The relay's `selectBrowser` returns
  `browser_unavailable` (no presence for the scope) or `ambiguous_browser_target`
  (more than one browser and no `browserInstanceId` given); `websocket-client.ts`
  surfaces these via `parseRouterErrorEnvelope`.
- **Missing pairing token.** `requestBrijio` returns `authRequiredResponse()`
  without opening a socket.
- **Relay/extension timeout.** `requestBrijio`'s `timeoutMs` guard resolves
  with `timeoutResponse(...)`; an unexpected socket close or error resolves
  with `connectionFailedResponse(url)`.
- **No eligible tab.** The shared page-reader returns `no_active_tab` (no
  foreground tab with a URL) or `unsupported_page` (not HTTP/HTTPS); the
  controller forwards these as the matching error envelope.
- **Content script unavailable.** If `sendMessage` does not return a valid
  `ContentResponse`, the reader returns `content_script_unavailable`; batch
  requests fall back to a single-action path and ultimately
  `content_script_unavailable` per action.
- **Navigation hang.** `navigateActiveTabToUrl` wraps `chrome.tabs.update` in a
  10s `withTabTimeout`, returning `timeout` or `navigation_failed`.

## Editing guidance

- **Tool inputs.** A change to a tool's input usually requires coordinated
  updates in `mcp-server.ts` (Zod schema), the tool module, `page-actions.ts` /
  `page-context.ts`, and the `request*`/`parse*` pair in `websocket-client.ts`.
- **Protocol envelope.** `target` lives on `WebSocketEnvelope` in
  `packages/shared/src/protocol.ts`; the relay forwards it untouched, so only
  `websocket-client.ts` (build) and `background-controller.ts` (`extractTabId`,
  consume) should care about its fields.
- **Extension adapters must stay in sync** with the shared page-reader. Both
  Chrome and Safari adapters must forward `tabId` for any tool expected to work
  on a background tab; a tool that assumes the active tab will silently misbehave
  when the agent targets a non-foreground tab.
- **Stale-target handling.** Any new action target should gain the ADR 0041
  validation fields plus `pageContextId` and follow the `page_navigated` /
  `stale_context` / `target_not_found` error code split.

## Related docs

- [Browser Extension Adapters](browser-extensions.md)
- [Multi-tab workflow](../workflows/multi-tab.md)
- [ADR 0041: Reliable target identity and stale-target handling](../../docs/architecture/decisions/0041-reliable-target-identity-and-stale-target-handling.md)
- [ADR 0060: Explicit tab listing and selection](../../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)
- [ADR 0062: Thread tabId through the action stack](../../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)
