---
type: "Reference"
title: "Protocol and Data Model Guide"
description: "Canonical reference for shared data structures and protocol shapes: the WebSocket envelope, auth/presence, browser capabilities, tab identity, page context/content, action and batch results, file upload, download/fetch, screenshot, and error codes."
tags: ["protocol", "data-model", "websocket", "shared", "reference"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-92452913749f06d1d45cbf40
    resource: repo://docs/architecture/decisions/0061-forward-error-codes-through-mcp.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-53b67975839245816ac31b9a
    resource: repo://packages/shared/src/page-content.ts
  - id: openwiki-source-a1871d17727869ddfaa844c0
    resource: repo://packages/shared/src/page-context.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Protocol and Data Model Guide

`packages/shared/src/protocol.ts` is the single source of truth for the shapes that cross package boundaries — the WebSocket relay, the MCP server, and the browser extension all agree on these types. `servers/mcp/src/protocol.ts` mirrors a subset of those shapes for the MCP server's own parsing/result layer and adds MCP-local result envelopes. Changing any shared shape without updating the relay, MCP server, and extension breaks interoperability.

## The WebSocket envelope

Every message on the wire is wrapped in a `WebSocketEnvelope` (aliased as `BrijioEnvelope`):

```ts
interface WebSocketEnvelope {
  type: "message";
  id?: string;
  target?: { browserInstanceId?: string; tabId?: string };
  payload: unknown;
}
```

- `type` is always `'message'` for normal traffic. Router-level failures use a distinct `{ type: 'error', error: { code, message } }` shape (`BrijioErrorEnvelope`), not `'message'`.
- `id` is the request/correlation id. Requests carry it so responses can be matched; it is optional and absent on unsolicited announcements.
- `target` is the envelope-based routing key. `browserInstanceId` selects a browser instance; `tabId` selects a tab within that instance. Routing lives on the envelope, not in hidden session state.
- `payload` is the discriminated-union message body, identified by its `payload.type` string.

`parseBrijioEnvelope` validates raw JSON into this envelope: it rejects non-JSON with `invalid_json` and any object lacking `type: 'message'` + `payload` with `invalid_message`.

### Request/response pairing

The major payload families pair requests (sent by the MCP server) with responses (sent by the extension or relay):

| Request payload `type`     | Response payload `type`                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| `auth`                     | `auth_success`                                                                                       |
| `browser_presence_request` | `browser_presence_announce`                                                                          |
| `list_tabs`                | `tab_list_response`                                                                                  |
| `get_page_context`         | `page_context_response`                                                                              |
| `get_page_content`         | `page_content_response`                                                                              |
| `perform_action`           | `action_result`                                                                                      |
| `perform_batch`            | `batch_result`                                                                                       |
| `navigate_to_url`          | `navigate_to_url_response`                                                                           |
| `open_tab`                 | `open_tab_response`                                                                                  |
| `download_status`          | `download_status_response`                                                                           |
| `download_file`            | `download_file_response`                                                                             |
| `fetch_resource`           | `fetch_resource_start` / `fetch_resource_chunk` / `fetch_resource_complete` / `fetch_resource_error` |
| `capture_screenshot`       | `screenshot_response`                                                                                |
| — (router failure)         | `error` envelope (`BrijioErrorEnvelope`)                                                             |

```mermaid
flowchart TD
  ENV["WebSocketEnvelope type message id target payload"]
  ENV --> AUTH["auth / auth_success"]
  ENV --> PRES["browser_presence_request / _announce"]
  ENV --> TABS["list_tabs / tab_list_response"]
  ENV --> CTX["get_page_context / page_context_response"]
  ENV --> CNT["get_page_content / page_content_response"]
  ENV --> ACT["perform_action / action_result"]
  ENV --> BAT["perform_batch / batch_result"]
  ENV --> NAV["navigate_to_url / _response"]
  ENV --> OPEN["open_tab / open_tab_response"]
  ENV --> DL["download_status / download_file and responses"]
  ENV --> FETCH["fetch_resource start chunk complete error"]
  ENV --> SHOT["capture_screenshot / screenshot_response"]
  ENV --> ERR["error envelope router-level BrijioErrorEnvelope"]
```

Envelope/payload families: every on-wire message is a `WebSocketEnvelope` whose `payload.type` selects one of these request/response families. The `error` envelope is the router-level failure path, distinct from per-action `ok:false` payloads.

## Auth, presence, and roles

Connection starts with auth and presence:

- `AuthPayload` — `{ type: 'auth', role, token }`. `BrijioRole` is `'extension' | 'mcp'`; the two endpoints authenticate with different roles.
- `AuthSuccessPayload` — `{ type: 'auth_success' }`, acknowledged by the relay.
- `BrowserPresence` — `browserInstanceId`, `label`, `browserName`, `profileName`, optional `connectedAt`/`lastSeenAt`, and a `capabilities: BrowserCapability[]` array.
- `BrowserPresenceRequestPayload` (`browser_presence_request`) / `BrowserPresenceAnnouncePayload` (`browser_presence_announce`, which extends `BrowserPresence`).

`createAuthEnvelope` accepts either a bare token (defaults role to `'extension'`) or an `{ requestId, token, role }` object (used by the MCP server with `role: 'mcp'`). `isAuthPayload` requires a non-empty token. `isBrowserPresenceAnnouncePayload` validates every capability against the `BrowserCapability` union.

## Browser capabilities

`BrowserCapability` is the closed union of named browser features a presence announcement may advertise:

```ts
type BrowserCapability =
  | "page_context"
  | "page_content"
  | "click"
  | "fill_input"
  | "fill_editable"
  | "set_checked"
  | "select_options"
  | "submit_form"
  | "navigate"
  | "batch"
  | "upload_file"
  | "download_status"
  | "download_file"
  | "fetch_resource"
  | "screenshot";
```

The capabilities a browser announces determine which request types the relay will route to it. The `isBrowserCapability` guard is the canonical validator used by presence parsing.

## Tab identity and explicit tab targeting

Tab awareness comes from ADR 0060 (explicit tab listing). `TabInfo` carries opaque browser identifiers plus display metadata:

```ts
interface TabInfo {
  tabId: string; // raw Chrome/Safari tab id as string
  windowId: string; // raw window id as string
  title: string;
  url: string; // HTTP/HTTPS only
  active: boolean; // user's currently focused tab
  supported: boolean; // always true for listed tabs
}
```

Request/response:

- `ListTabsRequestPayload` — `{ type: 'list_tabs' }`.
- `TabListResponsePayload` — `{ type: 'tab_list_response', ok: true, data: { tabs: TabInfo[] } }`.
- `TabListErrorResponsePayload` — same `type` with `ok: false` and an `error: { code, message }`.

The design choice is explicit, per-call tab targeting: the envelope `target.tabId` (and `target.browserInstanceId`) selects the recipient. There is no hidden session-level "selected tab" state. ADR 0062 threads `tabId` through the action stack so the relay can route actions to the tab the caller named.

## Page context and page content

Page inspection is split into a structural snapshot (`PageContext`) and paginated readable text (`PageContent`).

### PageContext

`extractPageContext` (in `page-context.ts`) builds a `PageContext` from a live `Document`. It contains:

- `url`, `title`, `timestamp`, `selectedText` (nullable).
- `visibleContextId` — a `ctx_<hash>` fingerprint of the visible form structure, computed by `computeVisibleContextId` from form labels, control types, required/disabled/readonly/sensitive flags, value states, fill owner, checked state, option selection, and validity reasons. It is the staleness key actions validate against.
- `preview` — `{ content, truncated, maxBytes }`, the first readable-content chunk.
- `structure` — `headings`, `landmarks`, `links`, `images`, `forms`, `editables`, `actions` arrays (see below).
- `content` — `{ available, requestType: 'get_page_content', firstIndex: 1, defaultMaxPayloadBytes }`, advertising that full text is available via paginated `get_page_content` calls.

`structure.forms` contains `PageForm` → `PageFormControl` with `requiredSource` (`'html' | 'aria'`), `valueState` (`'empty' | 'filled' | 'unknown'`), `filledBy` (`'brijio' | 'user_or_page'`, driven by the `data-brijio-fill-owner` attribute), `checked`, `multiple`, `options`, and a `validity` object whose `reason` is a `PageFormControlValidityReason` union (`value_missing`, `type_mismatch`, `pattern_mismatch`, `too_short`, `too_long`, `range_underflow`, `range_overflow`, `step_mismatch`, `bad_input`, `custom_error`). `structure.actions` lists interactive elements matched by `ACTION_SELECTORS` (buttons, submit/reset/image inputs, `summary`, and ARIA roles such as `button`, `menuitem`, `tab`, `switch`, `treeitem`, `option`, `link`), filtered to visible, non-disabled, non-hidden elements, each with `role`, `name`, `enabled`, `tagName`, and optional `description` (from `aria-describedby`/`title`).

`structure.editables` lists `contenteditable` elements with `id`, `label`, `role` (default `'textbox'`), and `multiline: true`.

### PageContent and pagination

Readable content is rendered to Markdown (`page-content.ts`) and chunked to fit a byte budget. `defaultPageContentMaxPayloadBytes` (131072) is the shared default chunk size. `chunkReadableContent(content, index, maxBytes)` returns a `ContentChunk` (`{ index, content, truncated }`); indices are 1-based and `index` out of range throws `invalid_index`. Splitting first breaks on blank-line-delimited blocks, then on individual characters for oversized blocks, measuring length with `TextEncoder` byte length.

`PageContent` carries one chunk: `{ url, title, timestamp, index, content, truncated, maxPayloadBytes }`. `GetPageContentRequest` is `{ type: 'get_page_content', index? }`; `isGetPageContentEnvelope` requires `index`, when present, to be an integer ≥ 1.

### Context/content responses and error codes

- `PageContextResponse` / `PageContextErrorResponse` (`type: 'page_context_response'`).
- `PageContentResponse` / `PageContentErrorResponse` (`type: 'page_content_response'`).

`PageContextErrorCode`: `not_connected`, `no_active_tab`, `unsupported_page`, `regular_page_permission_required`, `content_script_unavailable`, `extraction_failed`, `invalid_index`, `unsupported_request`.

`PageContentErrorCode`: `no_active_tab`, `unsupported_page`, `regular_page_permission_required`, `content_script_unavailable`, `extraction_failed`, `invalid_index`, `unsupported_request`.

## Actions, action results, and approval

`PerformActionRequest` wraps a single action: `{ type: 'perform_action', pageContextId?, visibleContextId?, action }`. The action union and its targets:

- `click` → `ClickActionTarget` (`kind: 'link' | 'action'`, `id`, optional `expectedText`/`expectedHref`/`expectedRole`).
- `write_text` → either `FormControlTarget` (`formId`, `controlId`, optional `expectedLabel`) or `EditableActionTarget` (`kind: 'editable'`, `id`, optional `expectedText`). (`WriteTextActionTarget` / `WriteTextEditableTarget` are deprecated aliases.)
- `set_checked` → `FormControlTarget` + `checked: boolean`.
- `select_options` → `FormControlTarget` + `values: string[]`.
- `submit_form` → `FormSubmitTarget` (`formId`, optional `expectedLabel`).
- `upload_file` → `FormControlTarget` + `file: FileUploadPayload` (`fileName`, `mimeType`, `contentBase64`, `sizeBytes`, optional `lastModified`).

### Approval metadata

Every action (and the `download_file` / `fetch_resource` requests) extends `ApprovalMetadata`:

```ts
interface ApprovalMetadata {
  actionUUID?: string;
  approvalRequest?: boolean;
}
```

Approval is governed in the extension by `ApprovalAdapter` (`packages/shared/src/background-controller.ts`). `ApprovalDecision` is `'approve' | 'approve_session' | 'deny'`. `ApprovalRequest` carries `actionUUID`, `actionType` (`'submit_form' | 'fetch_resource' | 'download_file'`), `origin`, and `timeoutMs`; the controller's `waitForApprovalDecision` resolves to the decision or `'timeout'`. `hasValidApprovalMetadata` (shared) rejects a non-string or blank `actionUUID` and a non-boolean `approvalRequest`. See [Action Approval](../openwiki/workflows/action-approval.md).

### ActionResult responses

`ActionResultResponse` (`type: 'action_result'`, `ok: true`) returns one of `ActionResultData` (click, with `observed.navigationStarted`/`detailsOpen`), `WriteTextActionResultData`, `SetCheckedActionResultData` (with `changed`), `SelectOptionsActionResultData`, `SubmitFormActionResultData` (with optional `validationErrors: FormValidationError[]`), or `UploadFileActionResultData`. Most non-click results include `contextStale`, `contextStaleReason: 'visible_controls_changed'`, and `currentVisibleContextId` when the visible form structure changed during the action.

`ActionResultErrorResponse` (`ok: false`) carries `ActionResultErrorCode`, `message`, optional `actionUUID`, and optional `detail: StaleContextDetail`. `ActionResultErrorCode` includes `no_active_tab`, `unsupported_page`, `regular_page_permission_required`, `content_script_unavailable`, `unsupported_action`, `invalid_action_target`, `target_not_found`, `target_disabled`, `target_readonly`, `unsupported_control`, `invalid_control_value`, `option_not_found`, `target_option_disabled`, `action_failed`, `stale_context`, `page_navigated`, `upload_not_staged`, and the approval codes `approval_denied`, `approval_timeout`, `approval_unavailable`, `approval_origin_changed`.

`StaleContextDetail` records expected-vs-found mismatches (`expectedText/foundText`, `expectedHref/foundHref`, `expectedRole/foundRole`, `expectedLabel/foundLabel`, `expectedType/foundType`), `formId`/`controlId`, previous/current `contextId` and `visibleContextId`, and `reason: 'visible_controls_changed'`.

## Batch

`PerformBatchRequest` (`type: 'perform_batch'`) runs 1–`BATCH_MAX_ACTIONS` (20) actions in order, with optional `pageContextId`, `visibleContextId`, `continueOnError`, and `readAfterActions`. `isPerformBatchEnvelope` enforces the 1–20 bound and validates each action via `isBatchAction`.

`BatchResultResponse` (`type: 'batch_result`, `ok`, `results: BatchResultEntry[]`, `aborted`). Each `BatchResultEntry` is either a `BatchActionOutcome` (action data or `BatchActionError`) or, when `readAfterActions` is set, a `BatchReadOutcome` containing a `PageContext`. `BatchActionError.code` extends `ActionResultErrorCode` with `'page_navigated'` and `'upload_staging_failed'`/`'upload_not_staged'`, plus an `aborted` flag and optional `StaleContextDetail`. A batch-level failure (no `results`) is `BatchResultErrorResponse` with a `BrijioErrorCode`. The MCP parser maps `page_navigated` to `stale_context`.

## Navigation and open tab

- `NavigateToUrlRequest` (`navigate_to_url`, `url`) → `NavigateToUrlResponse`/`NavigateToUrlErrorResponse` (`navigate_to_url_response`). Success `data` is `NavigateToUrlResult` (`url`, `title`, `timestamp`, `redirected`, `navigationMs`). `NavigateToUrlErrorCode`: `no_active_tab`, `unsupported_scheme`, `unsupported_page`, `navigation_failed`, `timeout`, `content_script_unavailable`.
- `OpenTabRequest` (`open_tab`, `url`) → `OpenTabResponse`/`OpenTabErrorResponse` (`open_tab_response`, ADR 0063). Success `data` is `OpenTabResult` (`tabId`, `url`, `title`). `OpenTabErrorCode`: `unsupported_scheme`, `open_tab_failed`, `timeout`.

## File upload staging

Staged uploads use their own envelope family (the payload types are not part of the main request/response table because they are a multi-message sub-protocol):

- `stage_file_upload_start` (`uploadId`, `file: { name, size, type?, sha256? }`, `chunkSize`, `totalChunks`).
- `stage_file_upload_chunk` (`uploadId`, `index`, `dataBase64`).
- `stage_file_upload_complete` (`uploadId`, `sha256?`).
- `stage_file_upload_staged` / `stage_file_upload_ack` (`uploadId`) — acks.
- `stage_file_upload_error` (`uploadId`, `error.code` is one of `invalid_file_payload`, `checksum_mismatch`, `file_too_large`, `invalid_file_name`, `invalid_file_type`, `upload_expired`).

A successfully staged upload is then attached to an `upload_file` action via `FileUploadPayload`. The action-level `upload_not_staged` / `upload_staging_failed` codes surface staging failures back through batch results.

## Download and fetch

ADR 0047 introduces download/fetch status and retrieval:

- `DownloadState` is `'in_progress' | 'complete' | 'interrupted'`. `DownloadInfo` (`kind: 'download'`, `id: number`, `filename`, `url`, `mime`, `size`, `state`, `error?`, `danger?`) and `FetchResourceInfo` (`kind: 'fetch'`, `id: string`, `url`, `contentType`, `bytesReceived`, `totalBytes`, `state: DownloadState | 'streaming'`, `error?`).
- `DownloadStatusRequest` (`download_status`, optional `ids`, optional `browserInstanceId` on the envelope target) → `DownloadStatusResponse` (`ok: true`, `capability: 'full' | 'not_supported'`, `items`) or `DownloadStatusErrorResponse`.
- `DownloadFileRequest` (`download_file`, `url`, optional `filename`, `conflictAction: 'uniquify' | 'overwrite'`, extends `ApprovalMetadata`) → `DownloadFileResponse` (`ok: true`, `downloadId: number | null`, `status: 'initiated' | 'initiated_fire_and_forget'`) or error.
- `FetchResourceRequest` (`fetch_resource`, `url`, optional `maxSizeBytes`/`timeout`, extends `ApprovalMetadata`) streams back `FetchResourceStartResponse` → `FetchResourceChunkResponse`* → `FetchResourceCompleteResponse` (with `sha256`, `totalBytes`, optional `dataBase64`/`contentType`), or `FetchResourceErrorResponse`. `FetchResourceStreamMessage` is the union of the four.

## Screenshot

ADR 0064 adds `CaptureScreenshotRequest` (`capture_screenshot`) → `CaptureScreenshotResponse` (`type: 'screenshot_response'`, `ok: true`, `data: { dataBase64, width, height, tabId, capturedAt }`) or `CaptureScreenshotErrorResponse` with a `ScreenshotErrorCode` of `capability_not_supported`, `capture_failed`, `no_visible_tab`, or `timeout`.

## Error codes and ADR 0061

Two error layers exist:

1. **Router-level errors** — `BrijioErrorEnvelope` (`{ type: 'error', error: { code, message, browsers? } }`), emitted by the relay. The shared `BrijioErrorCode` union is the authoritative list used here: `invalid_json`, `invalid_message`, `auth_required`, `auth_failed`, `invalid_auth_message`, `browser_unavailable`, `ambiguous_browser_target`, `invalid_browser_target`, `timeout`, `unsupported_action`, `batch_failed`, `invalid_file_payload`, `checksum_mismatch`, `file_too_large`, `invalid_file_name`, `invalid_file_type`, `upload_staging_failed`, `upload_not_staged`, `target_not_file_input`, `upload_expired`, `download_not_found`, `fetch_resource_failed`. `createErrorEnvelope` builds these and may attach candidate `browsers` for `browser_unavailable`/`ambiguous_browser_target`.
2. **Action/response-level errors** — `{ ok: false, error: { code, message, ... } }` inside a response payload, using `ActionResultErrorCode` / `PageContextErrorCode` / `PageContentErrorCode` / `NavigateToUrlErrorCode` / `OpenTabErrorCode` / `ScreenshotErrorCode` as appropriate.

ADR 0061 (Forward Error Codes Through the MCP Server) requires the MCP server's `parseRouterErrorEnvelope` and `parseErrorPayload` (`servers/mcp/src/protocol.ts`) to forward the original `code` and `message` from the relay and extension rather than collapsing them to generic `browser_error` / `invalid_response`. The MCP server keeps its own `BrijioErrorCode` union for internally-constructed errors (e.g. `timeoutResponse`, `connectionFailedResponse`, `unsupportedSchemeResponse`), but result error types use `code: string` so unrecognized codes pass through. `stale_context` and `page_navigated` are preserved with their `StaleContextDetail`. Per ADR 0061, the MCP-local error code union must be kept in sync with the shared `BrijioErrorCode`.

## Validation discipline

Shared guards enforce shapes on both sides of the wire:

- `isAuthPayload`, `isBrowserPresenceAnnouncePayload`, `isBrowserPresenceRequestPayload`, `isBrowserCapability`.
- `isListTabsEnvelope`, `isTabListResponsePayload`, `isTabInfo`.
- `isGetPageContextEnvelope`, `isGetPageContentEnvelope`, `isPerformActionEnvelope`, `isPerformBatchEnvelope`.
- `isNavigateToUrlEnvelope`, `isOpenTabEnvelope`, `isCaptureScreenshotEnvelope`.
- `isDownloadStatusEnvelope`, `isDownloadFileEnvelope`, `isFetchResourceEnvelope`.
- `hasValidApprovalMetadata` — used by both action and batch validation.

The MCP server's `parse*Envelope` functions additionally correlate by `id` (mismatched ids yield `{ ok: false, ignored: true }` so non-matching messages are not mistaken for the awaited response) and re-validate response payloads with `isPageContext`, `isPageContent`, `isTabInfo`, `isBrowserPresence`, and the action-result `is*` guards.

## Source of truth and related files

- `packages/shared/src/protocol.ts` — canonical shared shapes, envelope, guards, and constructors.
- `packages/shared/src/page-context.ts` — `PageContext` extraction and `visibleContextId` computation.
- `packages/shared/src/page-content.ts` — readable-content Markdown rendering and chunking.
- `packages/shared/src/background-controller.ts` — `ApprovalDecision` / `ApprovalRequest` / `ApprovalAdapter`.
- `servers/mcp/src/protocol.ts` — MCP-local mirrors, parse functions, and result envelopes.
- `docs/architecture/decisions/0044` (batch), `0047` (download/fetch), `0060` (tab listing), `0061` (error forwarding), `0062` (tabId threading), `0063` (open tab), `0064` (screenshot).

Related pages: [MCP Extension Flow](../openwiki/architecture/mcp-extension-flow.md), [MCP Server](../openwiki/architecture/mcp-server.md), [WebSocket Relay](../openwiki/architecture/websocket-relay.md), [Action Approval](../openwiki/workflows/action-approval.md), [Multi-Tab](../openwiki/workflows/multi-tab.md).
