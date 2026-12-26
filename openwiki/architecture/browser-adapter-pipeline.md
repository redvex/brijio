---
type: architecture
title: Browser Adapter and Page-Reading Pipeline
description: The browser-side execution model centered on BrijioBackgroundController — how WebSocket envelopes are dispatched to page-readers, content handlers, and per-browser adapters, plus short-lived target IDs and stale-context handling.
tags:
  [
    browser-adapter,
    background-controller,
    page-reading,
    content-script,
    chrome,
    safari,
    stale-context,
  ]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-46d9f24e40e9fa984f0c4b99
    resource: repo://clients/extensions/chrome/src/content-script-entry.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-b710fe0d8a89c32d021c335c
    resource: repo://docs/architecture/decisions/0020-safari-mv2-browser-action-wiring.md
  - id: openwiki-source-defeddf5a6c0bfc50c953003
    resource: repo://docs/architecture/decisions/0041-reliable-target-identity-and-stale-target-handling.md
  - id: openwiki-source-82dae6ecc2ead90ec4f6f7fa
    resource: repo://docs/architecture/decisions/0050-ios-safari-non-persistent-background.md
  - id: openwiki-source-f69a2741957d0592c2779376
    resource: repo://docs/architecture/decisions/0051-safari-platform-specific-builds.md
  - id: openwiki-source-3a9a453d50cda002ec878abd
    resource: repo://docs/architecture/decisions/0052-safari-client-reconnect-on-wake.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-80e64b9dd72ec480e5446518
    resource: repo://packages/shared/src/batch-handler.ts
  - id: openwiki-source-bc65bb054d93f6f2010c5def
    resource: repo://packages/shared/src/content-handler.ts
  - id: openwiki-source-53b67975839245816ac31b9a
    resource: repo://packages/shared/src/page-content.ts
  - id: openwiki-source-a1871d17727869ddfaa844c0
    resource: repo://packages/shared/src/page-context.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Browser Adapter and Page-Reading Pipeline

The browser extension is the only component that touches the live DOM. Everything else — the MCP server, the relay, the model — talks to it over a single WebSocket that carries JSON envelopes. Inside the extension, one class, `BrijioBackgroundController`, owns that socket and routes every inbound envelope to a handler that delegates to a browser-supplied adapter. The shared core lives in `@brijio/shared` and is identical for Chrome and Safari; only the thin adapter layer at the bottom changes.

This page documents that dispatch model, the adapter interfaces each browser must implement, the content-script pipeline that extracts and chunks page content, and the short-lived positional IDs plus stale-context guards that keep the agent from acting on a stale DOM.

## The controller and its dispatch

`BrijioBackgroundController` (in [background-controller.ts](../../packages/shared/src/background-controller.ts)) is constructed with a `BrijioBackgroundControllerOptions` bundle of dependencies and adapters. It owns the WebSocket lifecycle (connect, keepalive, reconnect with exponential backoff and jitter, disconnect) and routes inbound messages via `handleSocketMessage`.

### Dependencies

The controller depends on a fixed set of adapter roles, most of which are optional because not every browser supports every capability:

- `action: ActionAdapter` — badge text, badge color, badge text color, tooltip title (the connection-status UX: `ON`, `...`, `RCY`, `OFF`, `ERR`).
- `approval?: ApprovalAdapter` — optional; client-side action approval ([Action approval](../workflows/action-approval.md)).
- `createWebSocket`, `storage: StorageAdapter`, `setup: SetupAdapter`, `timers: TimersAdapter` — transport, persisted `BridgeSettings`, setup-page opening, and a `TimersAdapter` so reconnect logic can be injected/tested.
- `pageReader: PageReaderAdapter`, `pageActions: PageActionAdapter`, `pageBatch: PageBatchAdapter`, `pageNavigation: PageNavigationAdapter` — the page-reading and action surface (the subject of this page).
- `download?: DownloadAdapter`, `pageOpenTab?: PageOpenTabAdapter`, `pageScreenshot?: PageScreenshotAdapter`, `tabLister?: TabListerAdapter` — optional, browser-dependent capabilities.

Because the optional adapters are passed `undefined` by browsers that lack the capability, the controller reports `not_supported` (`capability_not_supported` for screenshots) rather than crashing when an unsupported request arrives.

### Envelope routing

`handleSocketMessage` parses each inbound JSON message, extracts an optional `target.tabId` (a string from the MCP server, parsed to a number), and runs the message through a chain of `is*Envelope` predicates. The first match wins; each handler increments `pendingRequestCount`, awaits the delegated adapter, and writes the response envelope back over the socket. The dispatch order is:

1. `isAuthSuccessEnvelope` / `isBrowserPresenceRequestEnvelope` — announce presence (capabilities) back to the server.
2. `isListTabsEnvelope` → `handleListTabsRequest` → `tabLister.listTabs()`.
3. `isGetPageContextEnvelope` → `handlePageContextRequest` → `pageReader.getPageContext(tabId)`.
4. `isGetPageContentEnvelope` → `handlePageContentRequest` → `pageReader.getPageContent(index, tabId)`.
5. `isPerformActionEnvelope` → `handlePerformActionRequest` → approval check, then `performPageAction` → `pageActions.click/writeText/...`.
6. `isNavigateToUrlEnvelope` → `handleNavigateToUrlRequest` → `pageNavigation.navigateToUrl(url, tabId)`.
7. `isOpenTabEnvelope` → `handleOpenTabRequest` → `pageOpenTab.openTab(url)`.
8. `isPerformBatchEnvelope` → `handlePerformBatchRequest` → batch with optional approval awareness.
9. `isDownloadStatusEnvelope` / `isDownloadFileEnvelope` / `isFetchResourceEnvelope` → `download.downloadStatus/downloadFile/fetchResource` (download and fetch also run through `ensureApprovedAction`).
10. `isPerformActionRequestEnvelope` — a malformed-shape catch-all routed to `handleInvalidPerformActionRequest` (`invalid_action_target` / `unsupported_action`).
11. `isCaptureScreenshotEnvelope` → `handleScreenshotRequest` → `pageScreenshot.captureScreenshot()`.

```mermaid
flowchart TD
  WS["WebSocket (BrijioSocket)"] --> H["handleSocketMessage"]
  H --> P["extractTabId + is*Envelope predicates"]
  P --> PR["pageReader.getPageContext / getPageContent"]
  P --> PA["pageActions.click/writeText/setChecked/selectOptions/submitForm/uploadFile"]
  P --> PB["pageBatch.performBatch"]
  P --> PN["pageNavigation.navigateToUrl"]
  P --> OT["pageOpenTab.openTab"]
  P --> TL["tabLister.listTabs"]
  P --> DL["download.downloadStatus/downloadFile/fetchResource"]
  P --> SC["pageScreenshot.captureScreenshot"]
  PR --> CS["content script (extract_page_context/extract_page_content)"]
  PA --> CS2["content script (perform_* action)"]
  PB --> CS3["content script (perform_batch)"]
  CS --> RESP["WebSocket response envelope"]
  CS2 --> RESP
  CS3 --> RESP
  TL --> RESP
  DL --> RESP
  SC --> RESP
  PN --> RESP
  OT --> RESP
```

Caption: The background controller routes each WebSocket envelope to an adapter that delegates into the content script, then writes the response envelope back over the socket.

### Explicit per-call tabId, no hidden state

A key invariant: there is no hidden "selected tab" state in the controller. Every handler accepts an optional `tabId` threaded from the envelope's `target.tabId`. When `tabId` is omitted, the shared helpers (`readActiveTabPage`, `performActiveTabAction`, `performActiveTabBatch` in [page-reader.ts](../../packages/shared/src/page-reader.ts)) fall back to querying `{ active: true, currentWindow: true }`. This threads the explicit tabId through the entire action stack (ADR 0062) and lets the same extension serve multi-tab workflows ([Multi-tab workflows](../workflows/multi-tab.md)) without mutating shared state.

### Approval gating

`submit_form`, `fetch_resource`, and `download_file` actions can carry `approvalRequest: true` and an `actionUUID`. `ensureApprovedAction` resolves the active tab origin via `approval.getActiveOrigin()`, checks an in-memory `approvalSessionGrants` set keyed by `origin + actionType`, and otherwise calls `approval.requestApproval` (with a `Promise.race` against a timeout, default 55s). `approve_session` grants are cached for the session; `deny` and `timeout` produce distinct error codes. Batches that contain an approval-gated action take a sequential `performApprovalAwareBatch` path rather than the single content-script batch call. See [Action approval](../workflows/action-approval.md).

## Adapter interfaces

Each browser supplies concrete implementations of the interfaces defined in the shared package. The interfaces are the contract that keeps Chrome and Safari code on a single shared core.

### ActiveTabDeps

Defined in [page-reader.ts](../../packages/shared/src/page-reader.ts), `ActiveTabDeps` is the lowest-level adapter used by `readActiveTabPage` and `performActiveTabAction`:

- `tabs: TabsApi` — `query` and `sendMessage`.
- `scripting: ScriptingApi` — `executeScript` to (re-)inject the content script before each message (ADR 0043).
- `isRegularPageUrl(url)` — rejects `chrome://`, `about:`, etc.
- Optional `onCatchPermissionCheck` and `contentScriptMessageTimeoutMs` (default 4000ms) used by `sendMessageWithTimeout`.

Both readers resolve the tab (explicit `tabId` or active tab), reject non-HTTP(S) URLs with `unsupported_page`, inject `content.js`, send a `show_brijio_tab_indicator` message, then send the actual `ContentRequest`. A catch path maps missing permissions to `regular_page_permission_required`.

### PageReaderAdapter / PageActionAdapter / PageBatchAdapter / PageNavigationAdapter

These are the higher-level adapter roles the controller depends on. `PageReaderAdapter` exposes `getPageContext(tabId?)` and `getPageContent(index, tabId?)`. `PageActionAdapter` exposes the six action methods, each taking the target plus optional `pageContextId`, `visibleContextId`, and `tabId`. `PageBatchAdapter.performBatch` forwards the batch to the content script (with a single-action fallback for older content scripts). `PageNavigationAdapter.navigateToUrl` updates the target tab's URL.

### ApprovalAdapter, DownloadAdapter, TabListerAdapter

- `ApprovalAdapter` — `getActiveOrigin()`, `requestApproval(request) → ApprovalDecision` (`approve` | `approve_session` | `deny`), `hideApproval(actionUUID)`.
- `DownloadAdapter` — `downloadStatus(ids?)`, `downloadFile(url, filename?, conflictAction?)`, `fetchResource(url, maxSizeBytes?, timeout?)`. `downloadStatus` reports a `capability` of `full` or `not_supported`.
- `TabListerAdapter` — `listTabs()` returning `TabInfo[]`.

## The content-script pipeline

The content script runs in the page and operates on the live DOM. The Chrome entry ([content-script-entry.ts](../../clients/extensions/chrome/src/content-script-entry.ts)) registers a single `chrome.runtime.onMessage` listener that delegates to the shared `handleContentRequest` and `executeBatch`. Re-injection safety is handled by storing the listener on `globalThis.__brijioOnMessageListener` so a later `executeScript` removes the previous listener before adding its own (ADR 0043).

The listener also renders UI banners the background script cannot: the approval dialog (`show_brijio_approval` / `hide_brijio_approval`) and the "Brijio is active on this tab" indicator (`show_brijio_tab_indicator`). These are pure presentation; the shared handlers do the DOM work.

### Extracting page context

`handleContentRequest` (in [content-handler.ts](../../packages/shared/src/content-handler.ts)) dispatches on `request.type`. For `extract_page_context` it calls `extractPageContext` ([page-context.ts](../../packages/shared/src/page-context.ts)), which walks the live `Document` and builds a `PageContext` ([protocol.ts](../../packages/shared/src/protocol.ts)):

- `url`, `title`, `timestamp`, `selectedText` (current selection, or `null`).
- `visibleContextId` — a signature of the visible form structure (see [stale-context handling](#short-lived-target-ids-and-stale-context-handling)).
- `preview` — the first chunk of readable content (`previewMaxBytes`, 4096) with `truncated` and `maxBytes`.
- `structure.headings/landmarks/links/images/forms/editables/actions` — each item gets a positional `id` of the form `bb-N` (1-indexed per list).
- `content` — metadata telling the agent content is `available`, the `requestType` is `get_page_content`, `firstIndex` is `1`, and `defaultMaxPayloadBytes`.

The response is enriched with `_csVersion` (content-script version) and `pageContextId` (the module-scoped `pageContextVersion`).

### Chunking readable content

`extractPageContent` produces a readable Markdown rendering of the page. `chunkReadableContent` ([page-content.ts](../../packages/shared/src/page-content.ts)) paginates it into 1-indexed `ContentChunk`s that fit `maxContentBytes` (120000 per request), splitting on blank-line blocks and, if a single block is too large, character-by-character. Each chunk reports `index` and `truncated` (true when more chunks follow). Byte length uses `TextEncoder.encode().byteLength` so multi-byte characters are counted correctly.

The agent therefore gets a **progressive-disclosure** model: `get_page_context` returns structure plus a small preview, and `get_page_content` fetches full content one chunk at a time by index. There is no continuous streaming — each chunk is a discrete request/response over the socket.

### Handling actions in the content script

`handleContentRequest` first applies stale-context checks (below), then runs the action (`perform_click`, `perform_write_text`, `perform_set_checked`, `perform_select_options`, `perform_submit_form`, `perform_upload_file`) against the live DOM, returning `ActionResultData` or a typed error.

### Batches

`executeBatch` ([batch-handler.ts](../../packages/shared/src/batch-handler.ts)) runs actions sequentially in one content-script invocation. It checks `visibleContextId` once up front, and after each action compares `locationHref` to the URL captured before the batch; a navigation aborts all remaining actions with `page_navigated`. `continueOnError` controls whether element-level errors stop the batch; `page_navigated` always aborts. `readAfterActions` appends a fresh `extract_page_context` result to the batch results. The background controller's approval-aware batch path runs actions one at a time so it can interleave `ensureApprovedAction` between them.

### Navigation invalidation

`registerPageNavigationListener` adds a `pageshow` listener that increments the module-scoped `pageContextVersion` on every navigation (including back/forward cache). The listener reference is stored on `globalThis.__brijioPageShowListener` so re-injection replaces it instead of accumulating duplicates. This version is surfaced as `pageContextId` in every context response and checked against every action request.

## Short-lived target IDs and stale-context handling

Per [ADR 0041](../../docs/architecture/decisions/0041-reliable-target-identity-and-stale-target-handling.md), the extension uses **short-lived positional IDs** — `bb-1`, `bb-2`, … — generated during `read_current_page`, plus `formId`/`controlId` for form controls. These IDs are only valid for the page-context snapshot that produced them. ADR 0041 closes three gaps:

1. **All action tools gain validation fields.** Each target type accepts optional `expectedLabel` / `expectedText` / `expectedHref` / `expectedRole` fields. The content script re-resolves the element at the positional ID and validates the expected value (case-insensitive substring for text/label, pathname-only for `expectedHref`, exact for `expectedRole`). Mismatch returns `stale_context` with a `detail` object naming the expected vs. found values.
2. **Post-navigation invalidation.** Every action request may carry a `pageContextId`. If it does not match the current `pageContextVersion`, the content script returns `page_navigated` _before_ any target resolution — a definitive signal that the entire snapshot is stale. This is checked before per-target validation.
3. **Split `target_not_found`.** Three distinct error codes give the agent clear recovery guidance: `stale_context` (element exists at the position but doesn't match validation — re-read and retry), `page_navigated` (whole snapshot invalid — re-read), and `target_not_found` (no element at that position at all — likely a bug). See [Data and protocol](../data-and-protocol.md) for the full error taxonomy.

`visibleContextId` adds a finer-grained guard for the visible form-control structure. `computeVisibleContextId` builds a signature from visible forms and their controls; if an action request carries a `visibleContextId` that no longer matches, the content script returns `stale_context` with `kind: 'visible_context'`. The batch handler applies the same check once up front. Successful form actions may annotate their result with `contextStale: true` and a fresh `currentVisibleContextId` when the visible form structure shifted mid-action but the action itself succeeded.

### The re-read invariant

The rule that ties this together: **after any navigation or mutation that invalidates IDs, the agent must re-read page context before acting again.** The error messages (`page_navigated`, `stale_context`) explicitly instruct this. New validation fields are all optional, so the behavior is fully backward compatible — but agents that omit them risk acting on a stale DOM.

## Chrome vs Safari adapter differences

The shared controller and content handlers are browser-agnostic; the differences live entirely in the adapter layer wired by each extension's `background.ts`.

### Namespace and manifest

Chrome uses the `chrome.*` namespace with a Manifest V3 service worker; Safari uses the `browser.*` namespace with a Manifest V2 background script ([ADR 0019](../../docs/architecture/decisions/0019-safari-web-extension-and-shared-extension-package.md), [ADR 0020](../../docs/architecture/decisions/0020-safari-mv2-browser-action-wiring.md)). Chrome exposes `chrome.action` (MV3 action API); Safari exposes `browserAction` instead. The Chrome `ChromeApi` and Safari `BrowserApi` interface types reflect this (e.g. `action` vs `browserAction`, optional `downloads`).

### Badges

Chrome sets badge text, background color, and text color via `chrome.action.setBadgeBackgroundColor` / `setBadgeTextColor`. Safari supports text-only badges: `SafariActionBadge.setBadgeColor` and `setBadgeTextColor` are no-ops per ADR 0019. The shared controller calls all four `ActionAdapter` methods on both browsers; on Safari the color calls simply do nothing.

### Downloads

Chrome has a full `chrome.downloads` API: `downloadFile` returns a real `downloadId` with status `initiated`, and `downloadStatus` queries actual download state (`capability: 'full'`). Safari has **no `browser.downloads`**: `downloadStatus` reports `capability: 'not_supported'` with empty items, and `downloadFile` is **fire-and-forget** — it opens the URL as a new tab via `tabs.create` and returns `downloadId: null` with status `initiated_fire_and_forget`. Both browsers implement `fetchResource` identically (in-page `fetch` with credentials, base64 + SHA-256), subject to CORS.

### Screenshots and navigation

Chrome captures via `chrome.tabs.captureVisibleTab(undefined, { format: 'jpeg', quality: 80 })`. Safari uses `browser.tabs.captureVisibleTab` with the same options. Navigation differs in robustness: Safari's `SafariPageNavigationAdapter` wraps `tabs.update` in a `withTimeout` (10s) because Safari may hang or return `undefined` on restricted pages, and still reports success when the request was accepted but no tab object was returned.

### Safari lifecycle

Because iOS/iPadOS Safari cannot keep a persistent background page ([ADR 0050](../../docs/architecture/decisions/0050-ios-safari-non-persistent-background.md)), the background page can be unloaded and recreated. Safari persists the _desired_ connection state and reconnects on wake ([ADR 0052](../../docs/architecture/decisions/0052-safari-client-reconnect-on-wake.md)), and the build is split by platform so macOS can keep a persistent page while iOS stays App Store-compatible ([ADR 0051](../../docs/architecture/decisions/0051-safari-platform-specific-builds.md)). The controller's reconnect-with-backoff logic is reused by both; the difference is that iOS relies on `scheduleReconnect` plus persisted desired state rather than an always-alive page.

### Wiring summary

| Adapter                 | Chrome                                                 | Safari                                                                                                    |
| ----------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `ActionAdapter`         | `chrome.action` with full color                        | `browserAction`, text-only badges (color no-ops)                                                          |
| `ActiveTabDeps`         | `chrome.tabs` + `chrome.scripting`, `isRegularPageUrl` | `browser.tabs` + `browser.scripting`, `isRegularPageUrl` + `onCatchPermissionCheck: hasRegularPageAccess` |
| `DownloadAdapter`       | full `chrome.downloads`                                | no `browser.downloads`; fire-and-forget via new tab                                                       |
| `TabListerAdapter`      | `chrome.tabs.query({})`                                | `browser.tabs.query({})`                                                                                  |
| `PageScreenshotAdapter` | `chrome.tabs.captureVisibleTab`                        | `browser.tabs.captureVisibleTab`                                                                          |
| `PageNavigationAdapter` | `chrome.tabs.update`                                   | `browser.tabs.update` wrapped in 10s timeout                                                              |
| Background lifecycle    | MV3 service worker                                     | MV2 background script; non-persistent on iOS (ADR 0050), reconnect-on-wake (ADR 0052)                     |

Both extensions ultimately construct the same `BrijioBackgroundController` with their adapter instances, which is why the shared dispatch, page-reading, and stale-context logic is identical across browsers.
