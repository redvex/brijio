---
type: "Reference"
title: "Protocol and Data Model Guide"
description: "Canonical reference for the shared data structures and protocol envelopes used across the WebSocket relay, MCP server, and browser extension: envelope, auth/presence, tabs, page context, action targets, batch, file upload, downloads, fetch, and screenshots."
tags:
  [
    "protocol",
    "data-model",
    "websocket",
    "envelope",
    "browser-presence",
    "actions",
    "batch",
  ]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-92452913749f06d1d45cbf40
    resource: repo://docs/architecture/decisions/0061-forward-error-codes-through-mcp.md
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Protocol and Data Model Guide

This page is the canonical reference for the data structures and protocol
envelopes that flow between the browser extension, the WebSocket relay, and
the MCP server. Every cross-package message is built from shapes defined here.

## Source of truth and the one-rule

[`packages/shared/src/protocol.ts`](../packages/shared/src/protocol.ts) is the
single source of truth for the protocol. It defines the envelope, auth and
presence, tab identity, browser capabilities, page context/content, action
targets, batch, file upload, downloads/fetch, and screenshots — together with
the constructor and validator functions the relay and extension use.

The rule that keeps the system interoperable:

> Protocol changes belong in `packages/shared` first. Do not duplicate shapes
> across packages. Changing a shape without updating the relay, MCP server, and
> extensions will break interoperability.

In practice this is mostly followed, but not perfectly. The two server-side
files diverge in different ways:

- [`servers/websocket/src/protocol.ts`](../servers/websocket/src/protocol.ts) is
  a **thin relay**: it re-exports the shared constructors and types
  (`createAuthSuccessEnvelope`, `parseBrijioEnvelope`, `BrowserPresence`,
  `BrijioRole`, etc.) and only adds one local helper, `createScopeKey`, which
  hashes a pairing token for logging scope. This is the model the rule wants.
- [`servers/mcp/src/protocol.ts`](../servers/mcp/src/protocol.ts) **re-declares
  many shapes** instead of re-exporting them. It defines its own
  `WebSocketEnvelope`, `BrowserPresence`, `PageContext`, `PageContent`, and
  the action-target/result types under _different names_ (e.g.
  `ClickElementTarget` vs the shared `ClickActionTarget`, `FillInputTarget` vs
  the shared `FormControlTarget`, `EditableTarget` vs `EditableActionTarget`,
  `SubmitFormTarget` vs `FormSubmitTarget`). It also defines its own, narrower
  `BrijioErrorCode` union and `BrijioResourceResult` family of result/parse
  types that exist only on the MCP side. This duplication is the MCP server's
  client-facing surface; the shared package remains the wire-format authority.
  When a shape changes in `packages/shared`, the MCP server's local copy must
  be updated in lockstep or the MCP client will parse the old shape.

The rest of this page documents the shapes by their role, noting where the MCP
server renames or loosens them.

## The envelope

Every message on the wire is a `WebSocketEnvelope` (aliased as
`BrijioEnvelope`):

```ts
interface WebSocketEnvelope {
  type: "message";
  id?: string;
  target?: { browserInstanceId?: string; tabId?: string };
  payload: unknown;
}
```

`type` is always `'message'` for normal traffic; `'error'` is reserved for
router-level error envelopes (see [Error flow](#error-flow-adr-0061)). `id` is
a request id used to correlate responses; it is optional because some
announcements (presence) carry none. `target` carries explicit routing:
`browserInstanceId` selects a browser, `tabId` selects a tab. Targeting is
per-call and lives on the envelope, never in hidden session state. The
`payload` is an untyped `unknown` here; each payload type discriminates itself
with a `type` string field.

`parseBrijioEnvelope` is the entry point for any raw JSON string: it parses,
rejects non-JSON as `invalid_json`, and rejects anything that is not an object
with `type: 'message'` and a `payload` as `invalid_message`. Downstream
callers then discriminate by `payload.type` with dedicated `is*Envelope`
guards.

## Auth, presence, and capabilities

Connection establishment uses auth then presence:

- `BrijioRole` is `'extension' | 'mcp'`, identifying which side a peer is.
- `AuthPayload` (`{ type: 'auth', role, token }`) is sent by a peer to
  authenticate; `AuthSuccessPayload` (`{ type: 'auth_success' }`) is the
  relay's acknowledgement.
- `BrowserPresence` describes a connected browser: `browserInstanceId`,
  `label`, `browserName`, `profileName`, optional `connectedAt`/`lastSeenAt`
  timestamps, and a `capabilities` array.
- `BrowserPresenceRequestPayload` (`browser_presence_request`) asks for
  presence; `BrowserPresenceAnnouncePayload` extends `BrowserPresence` with
  `type: 'browser_presence_announce'`.

`BrowserCapability` is the closed union of named browser features the
protocol recognizes:

`page_context`, `page_content`, `click`, `fill_input`, `fill_editable`,
`set_checked`, `select_options`, `submit_form`, `navigate`, `batch`,
`upload_file`, `download_status`, `download_file`, `fetch_resource`, and
`screenshot`.

The shared `isBrowserCapability` guard validates each entry against this
union. The MCP server's local `BrowserPresence` copy loosens `capabilities`
to `string[]` (and makes `connectedAt`/`lastSeenAt` required), so it accepts
capability names the MCP side does not yet know about.

## Tabs and explicit per-call targeting

Tab awareness was added by [ADR 0060](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)
and threaded through the action stack by
[ADR 0062](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md).

- `TabInfo` — opaque `tabId` and `windowId` (raw browser IDs as strings),
  `title`, `url` (HTTP/HTTPS only), `active` (currently focused), and
  `supported` (always true for listed tabs).
- `ListTabsRequestPayload` (`{ type: 'list_tabs' }`) requests the list.
- `TabListResponsePayload` (`{ type: 'tab_list_response', ok: true, data: { tabs } }`)
  and `TabListErrorResponsePayload` (`{ type: 'tab_list_response', ok: false, error }`)
  carry the result. Success and error share the `tab_list_response` type and
  discriminate on `ok`.

The design intent is explicit and per-call: there is **no session-level
"selected tab"** state. A `tabId` is supplied on each request via the envelope
`target`, and the MCP client threads `options.tabId` into every request. The
shared `isTabInfo` guard validates the six required fields; the relay's
`createTabListResponse` builds the success envelope, and
`isTabListResponsePayload` validates an incoming one.

## Page context and content

Reading a page produces a `PageContext`, optionally followed by one or more
`PageContent` chunks.

`PageContext` is the structured summary:

- Identity and freshness: optional `pageContextId` (number) and
  `visibleContextId` (string) used for stale-context validation, plus `url`,
  `title`, and `timestamp`.
- `selectedText` (string or null) and a `preview` (`content`, `truncated`,
  `maxBytes`).
- `structure`, grouping `PageHeading[]`, `PageLandmark[]`, `PageLink[]`,
  `PageImage[]`, `PageForm[]`, `PageEditable[]`, and `PageAction[]`.
  - `PageHeading` (`id`, `level`, `text`), `PageLandmark` (`id`, `role`,
    `name`), `PageLink` (`id`, `text`, `href`), `PageImage` (`id`, `alt`,
    `src`).
  - `PageForm` (`id`, `label`, `controls: PageFormControl[]`). A
    `PageFormControl` carries `id`, `label`, `type`, `required` (with
    `requiredSource` of `html`/`aria`), `disabled`, `readonly?`, `sensitive`,
    plus fill-state (`valueState`, `filledBy`), `checked?`, `multiple?`,
    `options?` (`PageFormControlOption[]`), and a `validity?`
    (`PageFormControlValidity` with a `reason` from
    `PageFormControlValidityReason`).
  - `PageEditable` (`id`, `label`, `role`, `multiline`) for contenteditable
    regions.
  - `PageAction` (`id`, `role`, `name`, `enabled`, and optional `tagName`,
    `description`, `hidden`) for activatable elements.
- `content` advertises availability: `available`, `requestType:
'get_page_content'`, `firstIndex: 1`, and `defaultMaxPayloadBytes`
  (sourced from `defaultPageContentMaxPayloadBytes`, 131072).

`PageContent` is a paginated chunk: `index` (1-based), `content`, `truncated`,
and `maxPayloadBytes`. Content is fetched with `GetPageContentRequest`
(`{ type: 'get_page_content', index? }`); the shared
`isGetPageContentEnvelope` guard requires `index`, when present, to be an
integer ≥ 1.

The MCP server's local `PageContext` copy is slightly leaner (it omits the
shared `_csVersion` and `editables`/some `PageAction` optional fields), and its
`isPageContext` guard enforces the subset it cares about.

## Action targets and validation

Actions are carried in `PerformActionRequest` (`{ type: 'perform_action',
pageContextId?, visibleContextId?, action }`). The `action` union covers
click, write_text, set_checked, select_options, submit_form, and upload_file.
Each action targets an element via one of the target shapes; all targets
support optional validation fields the extension checks before acting.

| Shared (canonical)     | MCP alias            | Shape                                                                                    |
| ---------------------- | -------------------- | ---------------------------------------------------------------------------------------- |
| `ClickActionTarget`    | `ClickElementTarget` | `kind: 'link' \| 'action'`, `id`, plus `expectedText?`, `expectedHref?`, `expectedRole?` |
| `FormControlTarget`    | `FillInputTarget`    | `formId`, `controlId`, plus `expectedLabel?`                                             |
| `EditableActionTarget` | `EditableTarget`     | `kind: 'editable'`, `id`, plus `expectedText?`                                           |
| `FormSubmitTarget`     | `SubmitFormTarget`   | `formId`, plus `expectedLabel?`                                                          |
| `FileUploadPayload`    | `FileUploadPayload`  | `fileName`, `mimeType`, `contentBase64`, `sizeBytes`, `lastModified?`                    |

Validation fields let a caller assert what it expects to find
(`expectedText`, `expectedLabel`, `expectedHref`, `expectedRole`). If the
element no longer matches, the extension returns a `stale_context` error with
a `StaleContextDetail` describing the expected-vs-found mismatch. The shared
package marks `WriteTextActionTarget`/`WriteTextEditableTarget` as `@deprecated`
aliases for `FormControlTarget`/`EditableActionTarget`.

Every action (and batch action) carries optional `ApprovalMetadata`
(`actionUUID?`, `approvalRequest?`) for the client-side approval flow
([ADR 0048](../docs/architecture/decisions/0048-client-side-action-approval.md)).
The MCP client auto-generates an `actionUUID` per action and sets
`approvalRequest: true` for approval-gated actions like `submit_form`,
`download_file`, and `fetch_resource`.

Action results come back as `ActionResultResponse`/`ActionResultErrorResponse`
(`type: 'action_result'`, discriminated on `ok`). Success `data` is one of
`ActionResultData` (click, with `ClickObserved` describing navigation/details
side effects), `WriteTextActionResultData`, `SetCheckedActionResultData`,
`SelectOptionsActionResultData`, `SubmitFormActionResultData` (with
`validationErrors`), or `UploadFileActionResultData`. Each may report
`contextStale` with `contextStaleReason: 'visible_controls_changed'` and a
`currentVisibleContextId`.

## Batch

Batch (ADR 0044) bundles up to `BATCH_MAX_ACTIONS` (20) actions in one
`PerformBatchRequest` (`{ type: 'perform_batch', pageContextId?,
visibleContextId?, actions, continueOnError?, readAfterActions? }`). The
shared `isPerformBatchEnvelope` guard enforces 1–20 actions, each a valid
`BatchAction`, and validates the optional flags.

The response is `BatchResultResponse` (`{ type: 'batch_result', ok, results,
aborted }`) where `results` is an array of `BatchResultEntry`. Each entry is
either a `BatchActionOutcome` (action success/failure) or, when
`readAfterActions` was set, a `BatchReadOutcome` carrying a fresh `PageContext`.
A batch-level error (no browser, timeout) uses
`BatchResultErrorResponse` (`{ type: 'batch_result', ok: false, error }`).

The MCP `parseBatchResultEnvelope` maps partial failures specially: a
response with `ok: false` but a populated `results` array is _not_ treated as
an error — the batch completed and individual action outcomes (including
errors) live in `data`. It also maps `page_navigated` action errors to
`stale_context` via `mapBatchErrorCode`. The MCP client's
`requestPerformBatch` adds approval metadata to each action and extends the
timeout when any action is approval-gated.

## Staged file upload

Large file uploads use a staged chunked protocol separate from the inline
`upload_file` action:

1. `StageFileUploadStartPayload` (`stage_file_upload_start`) announces
   `uploadId`, `file` (`name`, `size`, `type?`, `sha256?`), `chunkSize`, and
   `totalChunks`.
2. `StageFileUploadChunkPayload` (`stage_file_upload_chunk`) sends each chunk
   by `index` with `dataBase64`.
3. `StageFileUploadCompletePayload` (`stage_file_upload_complete`) finalizes
   with an optional `sha256`.
4. The browser acknowledges with `StageFileUploadStagedPayload`
   (`stage_file_upload_staged`) then `StageFileUploadAckPayload`
   (`stage_file_upload_ack`).
5. Failures return `StageFileUploadErrorPayload`
   (`stage_file_upload_error`) with a closed `code` union:
   `invalid_file_payload`, `checksum_mismatch`, `file_too_large`,
   `invalid_file_name`, `invalid_file_type`, `upload_expired`.

Each stage has its own envelope variant; start/chunk/complete envelopes carry
`target: { browserInstanceId? }`, while ack/error envelopes make `target`
optional.

## Downloads and fetch

Download/fetch awareness (ADR 0047) exposes two kinds of transfers:

- `DownloadInfo` (`kind: 'download'`, numeric `id`, `filename`, `url`, `mime`,
  `size`, `state` of `DownloadState` = `in_progress|complete|interrupted`,
  optional `error`/`danger`).
- `FetchResourceInfo` (`kind: 'fetch'`, string `id`, `url`, `contentType`,
  `bytesReceived`, `totalBytes`, `state` of `DownloadState | 'streaming'`,
  optional `error`).

Status queries use `DownloadStatusRequest` (`{ type: 'download_status',
ids?, browserInstanceId? }`) and return `DownloadStatusResponse`
(`download_status_response`, `ok: true`, `capability: 'full' | 'not_supported'`,
`items`) or `DownloadStatusErrorResponse`.

Initiating downloads and fetches is approval-gated:

- `DownloadFileRequest` (`download_file`, `url`, `filename?`,
  `conflictAction?` of `uniquify|overwrite`, `browserInstanceId?`) →
  `DownloadFileResponse` (`downloadId: number | null`, `status` of
  `initiated|initiated_fire_and_forget`) or error.
- `FetchResourceRequest` (`fetch_resource`, `url`, `maxSizeBytes?`,
  `timeout?`, `browserInstanceId?`) uses a **streaming** response:
  `FetchResourceStartResponse`, one or more `FetchResourceChunkResponse`,
  then `FetchResourceCompleteResponse` (with `sha256`, `totalBytes`,
  optional `dataBase64`), or `FetchResourceErrorResponse`. The union
  `FetchResourceStreamMessage` covers all four. The MCP
  `parseFetchResourceEnvelope` reassembles these, expecting the final
  `fetch_resource_complete` (single-chunk fast path reads `dataBase64`
  directly) or `fetch_resource_error`.

## Screenshots

Screenshots (ADR 0064) use `CaptureScreenshotRequest` (`capture_screenshot`)
and return `CaptureScreenshotResponse` (`screenshot_response`, `ok: true`,
`data: { dataBase64, width, height, tabId, capturedAt }`) or
`CaptureScreenshotErrorResponse` with a `ScreenshotErrorCode` of
`capability_not_supported`, `capture_failed`, `no_visible_tab`, or `timeout`.
The MCP server surfaces this as `ScreenshotResultData` /
`BrijioScreenshotResult`.

## MCP client: envelope construction and parsing

[`servers/mcp/src/websocket-client.ts`](../servers/mcp/src/websocket-client.ts)
is the MCP server's WebSocket client. Each tool maps to a `request*` function
that builds an envelope with a `create*Envelope` constructor and parses the
reply with a `parse*Envelope` parser, all funneled through one generic core.

The core, `requestBrijio`, implements the request lifecycle:

1. Reject an empty pairing token with `authRequiredResponse`.
2. Open a socket; on `open`, send `createAuthEnvelope(token)` (role `mcp`).
3. Wait for an `auth_success` payload; on success, send the targeted request
   envelope (`targetEnvelope` merges `options.browserInstanceId` and
   `options.tabId` into `target`, leaving the envelope untouched when neither
   is set — preserving explicit per-call targeting).
4. Each inbound message is first checked by `parseRouterErrorEnvelope` for a
   router-level `{ type: 'error' }` envelope; if not ignored, it settles the
   promise. Otherwise the envelope-specific parser runs; a parser returning
   `{ ok: false, ignored: true }` is left pending (waiting for the matching
   `id`), any other result settles.
5. A timeout settles with `timeoutResponse`; socket error/close settle with
   `connectionFailedResponse`.

The constructors (`createGetPageContextEnvelope`,
`createClickElementEnvelope`, `createFillInputEnvelope`,
`createWriteEditableEnvelope`, `createSetCheckedEnvelope`,
`createSelectOptionsEnvelope`, `createSubmitFormEnvelope`,
`createUploadFileEnvelope`, `createNavigateToUrlEnvelope`,
`createOpenTabEnvelope`, `createPerformBatchEnvelope`,
`createDownloadStatusEnvelope`, `createDownloadFileEnvelope`,
`createFetchResourceEnvelope`, `createCaptureScreenshotEnvelope`,
`createListTabsEnvelope`) all produce `{ type: 'message', id, payload }` and
conditionally spread `pageContextId`/`visibleContextId` onto the payload. The
download/fetch/list constructors additionally fold `browserInstanceId` into
the envelope `target`. The parsers (`parsePageContextEnvelope`,
`parsePageContentEnvelope`, `parseActionResultEnvelope`,
`parseBatchResultEnvelope`, `parseTabListEnvelope`,
`parseDownloadStatusEnvelope`, `parseDownloadFileEnvelope`,
`parseFetchResourceEnvelope`, `parseScreenshotEnvelope`,
`parseNavigateToUrlEnvelope`, `parseOpenTabEnvelope`,
`parseBrowserListEnvelope`) share a common shape: validate `type: 'message'`,
match `id` to the request id (else `ignored`), check `payload.type`, then
branch on `ok`. The action parsers wrap `parseActionResultEnvelope` and
narrow by `data.action`.

## Error flow (ADR 0061)

Errors travel `Extension → WS Server → MCP Server → Agent`. The shared
`BrijioErrorEnvelope` (`{ type: 'error', error: { code: BrijioErrorCode,
message, browsers? } }`) carries router-level errors; the shared
`BrijioErrorCode` union is the broadest set (`invalid_json`, `invalid_message`,
`auth_required`, `auth_failed`, `browser_unavailable`, `ambiguous_browser_target`,
`unsupported_action`, `batch_failed`, the file-upload codes,
`target_not_file_input`, `download_not_found`, `fetch_resource_failed`, …).

[ADR 0061](../docs/architecture/decisions/0061-forward-error-codes-through-mcp.md)
fixed a behavior where the MCP server discarded specific codes and replaced
them with generic ones. The implemented behavior, in
[`servers/mcp/src/protocol.ts`](../servers/mcp/src/protocol.ts):

- `parseRouterErrorEnvelope` forwards **any string `code`** as-is rather than
  checking it against the MCP-local union. It only falls back to
  `invalid_response` when the envelope is structurally malformed. This lets
  codes the MCP side does not know (e.g. `invalid_message`, `invalid_json`)
  reach the agent verbatim, and preserves an optional `browsers` list.
- `parseErrorPayload` preserves `stale_context` and `page_navigated` with
  their structured `StaleContextDetail`, and forwards **any other string code**
  from the extension (e.g. `not_supported`, `cors_blocked`, `http_error`,
  `size_exceeded`) instead of flattening it to `browser_error`.

The MCP `BrijioResourceResult` error `code` is therefore `string`, not the
narrow union — the union is kept only for the local response constructors
(`timeoutResponse`, `connectionFailedResponse`, `authRequiredResponse`,
`unsupportedSchemeResponse`, `invalidResourceUriResponse`). The
`fetch_resource_error` path already followed this pass-through precedent and
emits a composite `fetch_resource_error:<code>: <message>` string.

## Core protocol entities

```mermaid
erDiagram
  ENVELOPE ||--o| TARGET : carries
  ENVELOPE ||--|| PAYLOAD : wraps
  TARGET {
    string browserInstanceId
    string tabId
  }
  ENVELOPE {
    string type
    string id
    unknown payload
  }
  PAYLOAD }o--o| PRESENCE : announces
  PAYLOAD }o--o| TABINFO : lists
  PAYLOAD }o--o| PAGECONTEXT : returns
  PAYLOAD }o--o| ACTIONRESULT : returns
  PRESENCE {
    string browserInstanceId
    string label
    string browserName
    string profileName
    string connectedAt
    string lastSeenAt
    string capabilities
  }
  TABINFO {
    string tabId
    string windowId
    string title
    string url
    boolean active
    boolean supported
  }
  PAGECONTEXT {
    number pageContextId
    string visibleContextId
    string url
    string title
    string timestamp
    object structure
    object content
  }
  ACTIONRESULT {
    string action
    object target
    object observed
    boolean contextStale
  }
```

The envelope wraps an untyped payload; the payload discriminates into
presence announcements, tab listings, page contexts, and action results.

## Related source files and decisions

- [`packages/shared/src/protocol.ts`](../packages/shared/src/protocol.ts) —
  canonical shapes, constructors, and validators.
- [`packages/shared/src/index.ts`](../packages/shared/src/index.ts) — re-exports
  `protocol.js` and the rest of the shared package.
- [`servers/mcp/src/protocol.ts`](../servers/mcp/src/protocol.ts) — MCP-side
  result/parse types and renamed target shapes (duplicate; keep in sync).
- [`servers/mcp/src/websocket-client.ts`](../servers/mcp/src/websocket-client.ts)
  — MCP WebSocket client, request lifecycle, envelope targeting.
- [`servers/websocket/src/protocol.ts`](../servers/websocket/src/protocol.ts) —
  thin relay re-export plus `createScopeKey`.
- [ADR 0044](../docs/architecture/decisions/0044-batch-request-tool.md),
  [ADR 0047](../docs/architecture/decisions/0047-download-awareness.md),
  [ADR 0060](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md),
  [ADR 0061](../docs/architecture/decisions/0061-forward-error-codes-through-mcp.md),
  [ADR 0062](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md),
  [ADR 0063](../docs/architecture/decisions/0063-open-tab-action.md),
  [ADR 0064](../docs/architecture/decisions/0064-visual-action-verification.md).
