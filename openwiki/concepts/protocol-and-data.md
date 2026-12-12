---
type: concept
title: Protocol and Data Model
description: Canonical reference for the shared WebSocket envelope, auth and presence messages, browser capabilities, tab listing, file-upload staging, download/fetch status, and result/error shapes defined in packages/shared.
tags:
  [
    protocol,
    websocket,
    data-model,
    shared,
    auth,
    presence,
    capabilities,
    envelope,
  ]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-265221f77947a8a08e9a018a
    resource: repo://packages/shared/src/index.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-7dcd7530e87d043a15f1c7af
    resource: repo://servers/websocket/src/protocol.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Protocol and Data Model

Brijio speaks one on-wire protocol over the WebSocket relay: a single
**`WebSocketEnvelope`** that wraps every request and response, carrying the
operation in a `payload` and the routing/targeting in the envelope itself. The
shapes are defined once in `packages/shared/src/protocol.ts` and consumed by
the relay (`servers/websocket`), the agent-facing MCP server
(`servers/mcp`), and the browser extensions. This page is the source of truth
for those cross-package shapes; changing them without updating the relay, MCP
server, and extensions will break interoperability.

For the runtime path a message travels, see
[WebSocket Relay](../architecture/websocket-relay.md) and
[MCP Extension Flow](../architecture/mcp-extension-flow.md). For the
progressive-disclosure read model and the short-lived
`pageContextId` / `visibleContextId` stale-detection system, see
[Page Context, Content, and Stale-ID Safety](page-context-and-stale-ids.md).

## Where the protocol lives

- `packages/shared/src/protocol.ts` — the canonical envelope, all payload
  interfaces, result/error shapes, error-code unions, and the
  constructor/predicate helpers. This file is the **shared source of truth**.
- `servers/websocket/src/protocol.ts` — a thin re-export module that pulls
  auth/presence helpers and types from `@brijio/shared` and adds only
  `createScopeKey` (the pairing-token → SHA-256 scope key used by the relay).
  It does **not** redefine the protocol; it re-exports and extends it for the
  relay's agent-facing surface.
- `servers/mcp/src/protocol.ts` — the MCP server's view of the protocol. It
  re-exports `OpenTabResult` from `@brijio/shared` and then defines its own
  envelope-constructor helpers and result/parse unions for the agent surface.
  Several of its types (e.g. `WebSocketEnvelope`, `BrowserPresence`,
  `PageContext`, `BrijioErrorCode`, `PageFormControl`) are local duplicates of
  the shared shapes used by the MCP server; the canonical definitions remain in
  `packages/shared`. Operators changing a shared shape must check both the
  relay and the MCP server for drift.

`packages/shared/src/index.ts` re-exports everything from `./protocol.js`, so
importers across the monorepo reach the types via `@brijio/shared`.

## The envelope

Every message on the wire is a `WebSocketEnvelope` (aliased as
`BrijioEnvelope`):

```ts
export interface WebSocketEnvelope {
  type: "message";
  id?: string;
  target?: {
    browserInstanceId?: string;
    tabId?: string;
  };
  payload: unknown;
}
```

- `type` is always `'message'`. The only non-`message` frame on the wire is
  the `BrijioErrorEnvelope` (see [Errors](#errors)), whose `type` is `'error'`.
- `id` is the request/response correlation id. The relay keys pending
  requests by `scopeKey:id` and routes an extension's response back to the MCP
  socket that sent the matching request. Messages without an `id` are not
  correlated (e.g. `browser_presence_announce`).
- `target` carries per-call routing. **Targeting is per-call and in the
  envelope, not hidden in session state.** `browserInstanceId` selects which
  connected browser a request goes to; `tabId` scopes a request to a tab. The
  relay reads `message.target?.browserInstanceId` when selecting a browser
  and forwards the whole envelope unchanged to the chosen extension socket.
- `payload` is the operation. Its `type` discriminates request, response, and
  event payloads (e.g. `'auth'`, `'get_page_context'`, `'page_context_response'`,
  `'browser_presence_announce'`).

```mermaid
sequenceDiagram
    participant MCP as MCP server
    participant Relay as WebSocket relay
    participant Ext as Browser extension
    Note over MCP,Ext: Authentication (once per socket)
    MCP->>Relay: envelope{payload: auth}
    Relay->>MCP: envelope{payload: auth_success}
    Note over Relay,Ext: Extension connects and announces presence
    Ext->>Relay: envelope{payload: browser_presence_announce}
    Note over MCP,Ext: Request/response (correlated by id)
    MCP->>Relay: envelope{id, target{browserInstanceId}, payload}
    Relay->>Ext: envelope (forwarded unchanged)
    Ext->>Relay: envelope{id, payload: ...response}
    Relay->>MCP: envelope (routed by scopeKey:id)
```

_Caption: the shared envelope carries auth, presence, and correlated
request/response traffic between MCP server and extension through the relay._

### Parsing and validation

`parseBrijioEnvelope(rawMessage: string)` is the single entry point for
incoming frames. It `JSON.parse`s the raw string and returns
`{ ok: true, message: BrijioEnvelope }` for a valid envelope, or
`{ ok: false, error: BrijioErrorEnvelope }` otherwise:

- Invalid JSON → `invalid_json`.
- An object that is not a `{ type: 'message', payload }` record →
  `invalid_message`.
- A `target` present but not a `{ browserInstanceId?: string }` record →
  `invalid_message` (via the internal `isEnvelope` guard).

The relay calls `parseBrijioEnvelope` on every raw frame and, if parsing fails,
sends the returned `BrijioErrorEnvelope` back on the socket and drops the
message. A suite of `is*Envelope` / `is*Payload` guards (`isAuthPayload`,
`isGetPageContextEnvelope`, `isPerformActionEnvelope`, `isPerformBatchEnvelope`,
`isDownloadStatusEnvelope`, etc.) then discriminate and structurally validate
specific payloads. These guards are strict: for example
`isGetPageContentEnvelope` rejects a non-integer or `< 1` `index`, and
`isPerformBatchEnvelope` rejects a batch with fewer than 1 or more than
`BATCH_MAX_ACTIONS` (`20`) actions. The `perform_action` and batch guards also
enforce `ApprovalMetadata` validity: an empty `actionUUID` or a non-boolean
`approvalRequest` is rejected.

## Roles, auth, and presence

### BrijioRole

```ts
export type BrijioRole = "extension" | "mcp";
```

Every client authenticates as one of two roles. The relay dispatches
authenticated messages by role: extension messages flow through
`handleExtensionMessage`; MCP messages flow through `handleMcpMessage`. The
role is set on `ConnectionState` at auth time and never changes for the life of
the socket.

### Auth

```ts
export interface AuthPayload {
  type: "auth";
  role: BrijioRole;
  token: string;
}

export interface AuthSuccessPayload {
  type: "auth_success";
}
```

`createAuthEnvelope` builds the auth frame, accepting either a bare token
string (which defaults to role `'extension'`) or an
`{ requestId?, token, role }` object. The relay validates the token against
its accepted pairing-token set, derives a `scopeKey` via
`createScopeKey` (SHA-256 of the token), stores `{ role, scopeKey }` on the
connection, and replies with `auth_success` (via `createAuthSuccessEnvelope`).
An extension, after auth success, is immediately sent a
`browser_presence_request` so it announces itself.

`isAuthPayload` requires a non-empty `token` and a role of exactly
`'extension'` or `'mcp'`. Before auth, any non-`auth` payload is answered with
`auth_required`; a token not in the accepted set is answered with
`auth_failed`.

### Browser presence

```ts
export interface BrowserPresence {
  browserInstanceId: string;
  label: string;
  browserName: string;
  profileName: string;
  connectedAt?: string;
  lastSeenAt?: string;
  capabilities: BrowserCapability[];
}
```

After authenticating, an extension receives `browser_presence_request` and
replies with `browser_presence_announce` (a `BrowserPresence` plus
`type: 'browser_presence_announce'`). `isBrowserPresenceAnnouncePayload`
requires non-empty `browserInstanceId`, `label`, `browserName`, `profileName`,
and a `capabilities` array whose every element is a valid `BrowserCapability`.

The relay upserts the announcement into a per-scope presence table keyed by
`scopeKey:browserInstanceId`, preserving the original `connectedAt` on re-announce
and refreshing `lastSeenAt`. An MCP `list_browsers` request is answered directly
from this table; `list_tabs` is forwarded to the extension like any other
request and its `tab_list_response` is routed back by `id`.

## Browser capabilities

A `BrowserPresence` advertises a `capabilities: BrowserCapability[]` array.
Capabilities are a fixed union:

```ts
export type BrowserCapability =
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

These flags tell the MCP server what an extension can actually do. They map
loosely to request payload types: `page_context`/`page_content` to the read
requests, `click`/`fill_input`/`set_checked`/`select_options`/`submit_form`/
`upload_file` to `perform_action` variants, `batch` to `perform_batch`,
`navigate` to `navigate_to_url`, `download_status`/`download_file`/`fetch_resource`
to the download/fetch surface, and `screenshot` to `capture_screenshot`.
`isBrowserCapability` is the exhaustive guard used by the presence validator.

## Tabs

```ts
export interface TabInfo {
  tabId: string;
  windowId: string;
  title: string;
  url: string;
  active: boolean;
  supported: boolean;
}
```

`TabInfo` describes one listed tab. `tabId` and `windowId` are raw
Chrome/Safari tab/window IDs as strings; `url` is HTTP/HTTPS only; `active` is
the user's focused tab; `supported` is always `true` for listed tabs. The
request `list_tabs` and its `tab_list_response` (with `data: { tabs: TabInfo[] }`)
or error form (`ok: false`, `error: { code, message }`) carry the listing.
`isTabInfo` validates each tab; `isTabListResponsePayload` validates the whole
response. The relay forwards `list_tabs` to the selected extension and routes
the response back by `id`.

## File-upload staging

Large file uploads to an `<input type="file">` are not inlined into a single
action. They use a chunked staging handshake (separate `uploadId`), after
which an `upload_file` action references the staged file. The shared shapes:

- `StageFileUploadStartPayload` / `StageFileUploadStartEnvelope` — starts a
  staging session with `uploadId`, file metadata (`name`, `size`, `type?`,
  `sha256?`), `chunkSize`, and `totalChunks`.
- `StageFileUploadChunkPayload` / `StageFileUploadChunkEnvelope` — sends one
  chunk by `index` with `dataBase64`.
- `StageFileUploadCompletePayload` / `StageFileUploadCompleteEnvelope` —
  signals all chunks sent, optionally with a final `sha256`.
- `StageFileUploadStagedPayload` (`stage_file_upload_staged`) — extension
  confirms the file is staged.
- `StageFileUploadAckPayload` / `StageFileUploadAckEnvelope` — per-chunk ack.
- `StageFileUploadErrorPayload` / `StageFileUploadErrorEnvelope` — staging
  failure with a closed error-code union:
  `invalid_file_payload | checksum_mismatch | file_too_large | invalid_file_name
| invalid_file_type | upload_expired`.

These envelopes carry `target: { browserInstanceId? }` because staging targets a
specific browser. Once staged, an `upload_file` `perform_action` (with a
`FileUploadPayload`) targets the file input by `FormControlTarget`.

## Downloads and fetch status (ADR 0047)

### Status

```ts
export type DownloadState = "in_progress" | "complete" | "interrupted";

export interface DownloadInfo {
  id: number;
  kind: "download";
  filename: string;
  url: string;
  mime: string | null;
  size: number | null;
  state: DownloadState;
  error?: string;
  danger?: string;
}

export interface FetchResourceInfo {
  id: string;
  kind: "fetch";
  url: string;
  contentType: string | null;
  bytesReceived: number;
  totalBytes: number | null;
  state: DownloadState | "streaming";
  error?: string;
}
```

`download_status` requests status by optional `ids` (and optional
`browserInstanceId` in the envelope `target`). The response
(`download_status_response`) either succeeds with `ok: true`,
`capability: 'full' | 'not_supported'`, and an `items` array of `DownloadInfo |
FetchResourceInfo`, or fails with `ok: false` and an `{ code, message }` error.
The `not_supported` capability value lets an extension explicitly say it
cannot report download status.

### Download file

`download_file` (extends `ApprovalMetadata`) asks the browser to download a
`url`, optionally with `filename` and `conflictAction: 'uniquify' | 'overwrite'`.
The response (`download_file_response`) is either `{ ok: true, downloadId,
status: 'initiated' | 'initiated_fire_and_forget' }` or an error. `downloadId`
may be `null` when the browser initiates fire-and-forget.

### Fetch resource

`fetch_resource` (extends `ApprovalMetadata`) streams a resource by `url` with
optional `maxSizeBytes` and `timeout`. It is a **streaming** response, a union
`FetchResourceStreamMessage` of four message types sharing one `fetchId`:

- `fetch_resource_start` — `fetchId`, `url`, `contentType`, `totalBytes`.
- `fetch_resource_chunk` — `fetchId`, `index`, `dataBase64`.
- `fetch_resource_complete` — `fetchId`, `sha256`, `totalBytes`, optional
  `dataBase64` and `contentType`.
- `fetch_resource_error` — `fetchId?`, `error`, `httpStatus?`, `message`.

## Actions and results

The `perform_action` payload wraps a discriminated `action` union: `click`,
`write_text`, `set_checked`, `select_options`, `submit_form`, and
`upload_file`. Each action carries optional `ApprovalMetadata`
(`actionUUID?`, `approvalRequest?`). Targets are structural IDs from a prior
`page_context`:

- `ClickActionTarget` — `{ kind: 'link' | 'action', id, expectedText?,
expectedHref?, expectedRole? }`.
- `FormControlTarget` — `{ formId, controlId, expectedLabel? }` (used by
  `write_text`, `set_checked`, `select_options`, `upload_file`).
- `EditableActionTarget` — `{ kind: 'editable', id, expectedText? }`.
- `FormSubmitTarget` — `{ formId, expectedLabel? }`.

`write_text` accepts either a `FormControlTarget` or an `EditableActionTarget`
(the legacy aliases `WriteTextActionTarget` / `WriteTextEditableTarget` are
`@deprecated` aliases for these). Each action has a typed result-data shape
(`ActionResultData`, `WriteTextActionResultData`, `SetCheckedActionResultData`,
`SelectOptionsActionResultData`, `SubmitFormActionResultData`,
`UploadFileActionResultData`), all returned via the `action_result` envelope
with `ok: true` / `ok: false`. Results carry optional `contextStale` /
`contextStaleReason: 'visible_controls_changed'` / `currentVisibleContextId`
flags so an agent can detect that the page moved during the action (see
[Page Context, Content, and Stale-ID Safety](page-context-and-stale-ids.md)).

### Batches (ADR 0044)

`perform_batch` packs 1–`BATCH_MAX_ACTIONS` (`20`) actions with optional
`pageContextId`, `visibleContextId`, `continueOnError`, and `readAfterActions`.
The `batch_result` response is either a whole-batch error (`ok: false`, one
`{ code, message }`) or `{ ok, results: BatchResultEntry[], aborted }` where
each entry is a per-action `BatchActionOutcome` (one of the action result-data
shapes, or an error with `code`, `message`, `detail?`, `aborted`,
`actionUUID?`) or, when `readAfterActions` is set, a `BatchReadOutcome`
containing a fresh `PageContext`. `aborted` indicates the batch stopped early
(e.g. a page navigation or an error without `continueOnError`).

## Reads and navigation

- `get_page_context` → `page_context_response` with a `PageContext`
  (structured preview of headings, landmarks, links, images, forms,
  editables, actions) or an error. `PageContext.content` advertises that full
  content is available via `get_page_content`.
- `get_page_content` (with 1-based `index`) → `page_content_response` with a
  `PageContent` chunk (Markdown, `truncated`, `maxPayloadBytes`) or an error.
  `defaultPageContentMaxPayloadBytes` (`131072`) bounds a chunk.
- `navigate_to_url` → `navigate_to_url_response` with `NavigateToUrlResult`
  (`url`, `title`, `timestamp`, `redirected`, `navigationMs`) or a
  `NavigateToUrlErrorCode` error.
- `open_tab` → `open_tab_response` with `OpenTabResult` (`tabId`, `url`,
  `title`) or an `OpenTabErrorCode` error.
- `capture_screenshot` (ADR 0064) → `screenshot_response` with base64 image
  data plus `width`, `height`, `tabId`, `capturedAt`, or a
  `ScreenshotErrorCode` error
  (`capability_not_supported | capture_failed | no_visible_tab | timeout`).

`ExtensionResponse` is the union of all extension-originated response payloads;
the `create*Response` helpers build envelopes from it, and `createEnvelope`
adds the `id` (or omits it when `undefined`).

## Errors

```ts
export interface BrijioErrorEnvelope {
  type: "error";
  error: {
    code: BrijioErrorCode;
    message: string;
    browsers?: BrowserPresence[];
  };
}
```

The `BrijioErrorEnvelope` is the only non-`message` frame. `code` is drawn from
`BrijioErrorCode`, a broad union spanning protocol/auth failures
(`invalid_json`, `auth_required`, `auth_failed`, `invalid_auth_message`),
browser-targeting failures (`browser_unavailable`, `ambiguous_browser_target`,
`invalid_browser_target`), timeouts, unsupported actions, batch failures, the
file-upload staging codes, and download/fetch failures. The optional
`browsers` field is populated by the relay for `ambiguous_browser_target` so
the caller can disambiguate. `createErrorEnvelope(code, message, browsers?)`
builds these frames; the relay sends them directly on the socket on parse/auth
failures and when no single browser can be selected.

Per-surface error-code unions narrow the above for specific responses:
`PageContextErrorCode`, `PageContentErrorCode`, `ActionResultErrorCode`,
`NavigateToUrlErrorCode`, `OpenTabErrorCode`, `ScreenshotErrorCode`, and the
closed staging error union. These let an agent branch on a precise failure
rather than a generic `unsupported_action`.

## Invariants and ownership

- **One envelope, one wire format.** Every operation is a `WebSocketEnvelope`
  with `type: 'message'` and a discriminated `payload`; only errors use
  `type: 'error'`. There is no second framing layer.
- **Targeting is per-call, in the envelope.** `target.browserInstanceId` and
  `target.tabId` travel with each request; the relay never looks up routing
  from hidden session state. This keeps the relay state-light and lets an agent
  target any connected browser per call.
- **Correlation is by `id`.** The relay keys pending requests by
  `scopeKey:requestId`; an extension response with the same `id` is routed back
  to the originating MCP socket. Messages without an `id` are events (presence,
  streaming fetch chunks) and are not correlated.
- **The shared package is canonical.** `packages/shared/src/protocol.ts`
  owns the types and guards. The relay's `protocol.ts` only re-exports plus
  `createScopeKey`; the MCP server's `protocol.ts` keeps a local agent-facing
  view. Changing a shared shape requires updating both consumers and the
  extensions, or the wire contract breaks.
- **Validation is structural and strict.** Every `is*Envelope` guard checks
  the payload's discriminating `type` and the fields that matter for that
  operation (array bounds, integer indexes, non-empty IDs, approval metadata).
  Weak validation would let malformed requests reach the content script.
