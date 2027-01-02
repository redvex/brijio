---
type: "Reference"
title: "Protocol and Data Model Guide"
description: "Canonical reference for shared data structures and protocol shapes: the WebSocket envelope, auth/presence, browser capabilities, tab listing and targeting, file-upload staging, download/fetch status, and end-to-end error codes."
tags: ["protocol", "data-model", "websockets", "mcp", "browser-extension"]
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-92452913749f06d1d45cbf40
    resource: repo://docs/architecture/decisions/0061-forward-error-codes-through-mcp.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-265221f77947a8a08e9a018a
    resource: repo://packages/shared/src/index.ts
  - id: openwiki-source-c20cbcf46daa07e6332e3f7f
    resource: repo://packages/shared/src/protocol.ts
  - id: openwiki-source-7c07f491a7b95deca63dcedd
    resource: repo://servers/mcp/src/page-reading-tool.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Protocol and Data Model Guide

This page is the canonical OpenWiki reference for the shared data structures and
protocol shapes that flow between the AI agent, the MCP server, the WebSocket
relay, and the browser extensions. It establishes where those shapes live, how
they are targeted, and how errors are carried end to end.

## Editing rule

`packages/shared/src/protocol.ts` is the **single source of truth** for every
cross-package shape on this page. The MCP server re-exports one type and
mirrors the rest in `servers/mcp/src/protocol.ts`. **Changing any
cross-package shape without updating the relay, the MCP server, and both
browser extensions at the same time breaks interoperability**, because each
side validates the same envelopes independently. Start every cross-package
change in the shared package and propagate outward.

## The canonical envelope

All inter-process traffic rides on one envelope, defined in
`packages/shared/src/protocol.ts`:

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

`BrijioEnvelope` is an alias for `WebSocketEnvelope`. The envelope is
deliberately minimal: a fixed `type: 'message'` discriminator, an optional
correlation `id`, an optional `target`, and an opaque `payload` whose shape is
fixed by a `payload.type` string union negotiated separately. The error
channel is the only thing that is _not_ a `WebSocketEnvelope` — router-level
errors use `BrijioErrorEnvelope` with `type: 'error'`.

**Targeting lives in the envelope, not in hidden session state.** Both
targeting dimensions are carried per-call in the `target` field:

- `browserInstanceId` selects which connected extension handles the request
  (the existing multi-browser axis).
- `tabId` selects a specific tab within that browser (the multi-tab axis
  introduced by [ADR 0060](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)).

When both are omitted the request falls back to the active tab of the
addressed browser. There is no session-level “selected tab” or
`select_tab` default; targeting is stateless and explicit, mirroring how
`browserInstanceId` already worked.

The MCP server turns tool inputs into these envelopes. `targetEnvelope` in
`servers/mcp/src/websocket-client.ts` only attaches a `target` when a
`browserInstanceId` or `tabId` is actually present, so omitting them produces
an envelope with no `target` at all:

```mermaid
sequenceDiagram
    participant Agent
    participant MCP as MCP Server
    participant WS as WebSocket Server
    participant Ext as Extension
    Agent->>MCP: tool call { ..., tabId: "42" }
    MCP->>MCP: targetEnvelope sets target.tabId = "42"
    MCP->>WS: { type:"message", id, target:{tabId:"42"}, payload:{...} }
    WS->>Ext: Forwarded unchanged (target preserved)
    Ext->>Ext: handleSocketMessage extracts target.tabId
    Ext->>Ext: resolve tab via chrome.tabs.get(42) (else active-tab fallback)
    Ext-->>WS: response envelope
    WS-->>MCP: response envelope
    MCP-->>Agent: tool result
```

## Auth and presence

Before any action can flow, the parties authenticate and announce presence:

- `BrijioRole` — `'extension' | 'mcp'`, the two roles allowed on the relay.
- `AuthPayload` — `{ type: 'auth', role, token }`, sent on connect.
- `AuthSuccessPayload` — `{ type: 'auth_success'`, the relay’s acknowledgement.
- `BrowserPresenceRequestPayload` / `BrowserPresenceAnnouncePayload` — the
  relay asks the extension to announce itself, and the extension replies with
  its identity and supported capabilities.

`BrowserPresence` carries the extension’s identity:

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

Note a boundary drift to watch: the shared type marks `connectedAt` and
`lastSeenAt` **optional** and types `capabilities` as `BrowserCapability[]`,
while the MCP mirror in `servers/mcp/src/protocol.ts` redeclares both
timestamps as required `string` and `capabilities` as `string[]`. Code that
relies on the MCP copy must not assume the richer shared typing.

## Browser capabilities

`BrowserCapability` is the closed set of named browser features an extension
can advertise. The shared union is:

`page_context`, `page_content`, `click`, `fill_input`, `fill_editable`,
`set_checked`, `select_options`, `submit_form`, `navigate`, `batch`,
`upload_file`, `download_status`, `download_file`, `fetch_resource`, and
`screenshot`.

These are the same names the shared `isBrowserCapability` guard accepts, and
they map one-to-one to the MCP tools the agent can invoke.

## Tab listing and tab targeting

Explicit tab awareness was added by
[ADR 0060](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)
and threaded end to end by
[ADR 0062](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md).

- `ListTabsRequestPayload` — `{ type: 'list_tabs' }`, the on-demand tab
  enumeration request (no ambient streaming).
- `TabListResponsePayload` — `{ type: 'tab_list_response', ok: true, data: { tabs: TabInfo[] } }`.
- `TabListErrorResponsePayload` — the `ok: false` counterpart with
  `{ code, message }`.

`TabInfo` is the per-tab descriptor:

```ts
export interface TabInfo {
  tabId: string; // opaque raw Chrome/Safari tab ID as string
  windowId: string; // opaque raw window ID as string
  title: string;
  url: string; // HTTP/HTTPS only; chrome://, file://, etc. are excluded
  active: boolean; // currently focused tab
  supported: boolean; // eligible for Brijio actions (always true for listed tabs)
}
```

`tabId` is raw and numeric-origin but typed as `string` so it can later be
aliased to opaque UUIDs for the cloud model without a protocol change. Every
tab-operating MCP tool accepts an optional `tabId` input; when it is absent
the extension falls back to `chrome.tabs.query({ active: true,
currentWindow: true })`. The MCP `parseTabListEnvelope` parser validates the
list against `isTabInfo` and yields a `BrijioTabListResult`.

## File-upload staging

File uploads are staged in chunks before an `upload_file` action consumes
them. The staging protocol is a start/chunk/complete handshake with ack and
error messages, each carried in its own `WebSocketEnvelope`:

- `StageFileUploadStartPayload` — declares `uploadId`, file metadata
  (`name`, `size`, optional `type`/`sha256`), `chunkSize`, and `totalChunks`.
- `StageFileUploadChunkPayload` — `uploadId`, `index`, `dataBase64`.
- `StageFileUploadCompletePayload` — `uploadId`, optional final `sha256`.
- `StageFileUploadStagedPayload` / `StageFileUploadAckPayload` — confirm
  staging from the extension side.
- `StageFileUploadErrorPayload` — `uploadId` plus an `error.code` drawn from
  the staging-specific union: `invalid_file_payload`, `checksum_mismatch`,
  `file_too_large`, `invalid_file_name`, `invalid_file_type`, `upload_expired`.

The staged file is later referenced by `PerformUploadFileAction`, which
targets a `FormControlTarget` (a form/control pair) and carries a
`FileUploadPayload` (`fileName`, `mimeType`, `contentBase64`, `sizeBytes`).

## Download and fetch status

Download and fetch status types (ADR 0047) let the agent inspect and retrieve
resources the browser is handling:

- `DownloadState` — `'in_progress' | 'complete' | 'interrupted'`.
- `DownloadInfo` — a tracked download (`id`, `filename`, `url`, `mime`,
  `size`, `state`, optional `error`/`danger`).
- `FetchResourceInfo` — a tracked fetch, whose `state` extends `DownloadState`
  with `'streaming'` and tracks `bytesReceived`/`totalBytes`.
- `DownloadStatusRequest` / `DownloadStatusResponse` /
  `DownloadStatusErrorResponse` — query status by id; the response carries a
  `capability` of `'full' | 'not_supported'` and an `items` array of
  `DownloadInfo | FetchResourceInfo`.
- `DownloadFileRequest` / `DownloadFileResponse` /
  `DownloadFileErrorResponse` — initiate a download; the response reports a
  `downloadId` and a `status` of `'initiated'` or `'initiated_fire_and_forget'`.
- `FetchResourceRequest` plus the streaming `FetchResourceStartResponse` /
  `FetchResourceChunkResponse` / `FetchResourceCompleteResponse` /
  `FetchResourceErrorResponse` — stream a fetched resource back in base64
  chunks terminated by a `sha256`.

A related, newer capability is screenshots (ADR 0064):
`CaptureScreenshotRequest`/`CaptureScreenshotResponse`/
`CaptureScreenshotErrorResponse` return `dataBase64`, dimensions, `tabId`,
and `capturedAt`, with `ScreenshotErrorCode` values
`capability_not_supported`, `capture_failed`, `no_visible_tab`, and
`timeout`.

## End-to-end error codes

Errors flow back `Extension → WS Server → MCP Server → Agent`, and the
agent only acts well when the original code survives the trip. Two error
unions coexist, and they are _not_ identical:

- **Shared / WS-server / extension union** — the authoritative
  `BrijioErrorCode` in `packages/shared/src/protocol.ts`, used inside
  `BrijioErrorEnvelope` (`type: 'error'`, `error: { code, message, browsers? }`).
  It includes transport and staging codes such as `invalid_json`,
  `invalid_message`, `unsupported_action`, `upload_staging_failed`,
  `download_not_found`, and `fetch_resource_failed`.
- **MCP-server local union** — a smaller `BrijioErrorCode` in
  `servers/mcp/src/protocol.ts` with generic surface codes such as
  `connection_failed`, `invalid_response`, `browser_error`, `stale_context`,
  and `page_navigated`.

[ADR 0061](../docs/architecture/decisions/0061-forward-error-codes-through-mcp.md)
was written precisely because these unions had drifted: the MCP server’s
`parseRouterErrorEnvelope` checked incoming codes against its _local_ union
and replaced unrecognized codes (e.g. `invalid_message`, `invalid_json`)
with a generic `invalidResponse()`, hiding the real failure from the agent.
The fix is a **passthrough strategy**:

- `parseRouterErrorEnvelope` forwards any string `code` and `message`
  as-is, returning `invalidResponse()` only when the envelope structure
  itself is malformed.
- `parseErrorPayload` preserves `stale_context` and `page_navigated` with
  their structured `StaleContextDetail`, and forwards the original `code`
  string for everything else instead of collapsing to `browser_error`.
- The result types were relaxed so the forwarded code is a plain `string`:
  `BrijioResourceResult` and `BrijioToolResult` error `code` fields are
  `string`, and `BrijioToolErrorCode = string` in `page-reading-tool.ts`.

The practical consequence: **preserve structured error codes end to end.** The
MCP server keeps its local `BrijioErrorCode` union for constructing its own
errors (timeouts, connection failures) but never constrains the result type
to it, so extension/WS codes the MCP does not know about pass through
verbatim. Agents must therefore handle arbitrary string codes rather than
switching on a fixed set.

## The shared ↔ MCP boundary

The two protocol files have a deliberate, asymmetric relationship:

- `packages/shared/src/protocol.ts` owns every shape. It is consumed by the
  WS relay, both browser extensions, and the MCP server, and it is
  re-exported wholesale through `packages/shared/src/index.ts`.
- `servers/mcp/src/protocol.ts` is a **mirror**, not a second source of truth.
  It imports the one shape it cannot cheaply redefine —
  `OpenTabResult` from `@brijio/shared` — and uses it directly
  (`BrijioOpenTabResult = BrijioResourceResult<OpenTabResult>`). For the rest
  it redeclares the request/response/validation types locally so the MCP
  package can validate envelopes against its own copies.

That mirroring is the root of the drift risk above: `WebSocketEnvelope`,
`TabInfo`, and `BrowserPresence` exist in both files, and the MCP copies can
lag the shared definitions (the `BrowserPresence` timestamp/capability typing
is one live example). When you change a shared shape, update or re-export the
matching MCP definition in the same change; treat a divergence between the
two files as a bug, not a feature.

## Related pages

- [MCP extension flow](architecture/mcp-extension-flow.md)
- [Domains](domains.md)
- [Action approval](workflows/action-approval.md)
- [Multi-tab workflows](workflows/multi-tab.md)
