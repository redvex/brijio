---
type: domain
title: MCP Server Domain
description: The agent-facing MCP server (servers/mcp) — its HTTP StreamableHTTP transport, full tool inventory, env/config resolution, per-request WebSocket bridging, and structured BrijioToolResult/error contract.
tags: [mcp, http-transport, tools, websocket-client, config, errors]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5ed33ac94d61e6c5b4d5710f
    resource: repo://servers/mcp/src/batch-tool.ts
  - id: openwiki-source-5766be9fdca091bba2930898
    resource: repo://servers/mcp/src/click-element-tool.test.ts
  - id: openwiki-source-d271a889a370d9b3b8f12157
    resource: repo://servers/mcp/src/click-element-tool.ts
  - id: openwiki-source-669dfcfd15858394c20abf18
    resource: repo://servers/mcp/src/http-server.test.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-f1f5d8584551c3d42e50d725
    resource: repo://servers/mcp/src/index.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-ac88caafdb9674d72e823a21
    resource: repo://servers/mcp/src/page-context.ts
  - id: openwiki-source-7c07f491a7b95deca63dcedd
    resource: repo://servers/mcp/src/page-reading-tool.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# MCP Server Domain

The `@brijio/mcp` package (`servers/mcp`) is the only surface an AI agent sees.
It exposes Brijio browser resources over the Model Context Protocol, but it
owns no browser state itself. Every read and action is translated into a
one-shot WebSocket request to the relay, which forwards it to the user's
connected extension. This page covers the HTTP transport, the env/config
resolution, the full tool inventory, the tool-to-WebSocket-client mapping, the
structured result/error contract, and the maintenance rules that keep the
surface in sync with the rest of the stack.

For the end-to-end path a request travels once it leaves this server, see
[Architecture: MCP ↔ WebSocket ↔ Extension Flow](../architecture/mcp-extension-flow.md).
For how page context and short-lived target IDs make actions safe, see
[Page Context, Content, and Stale-ID Safety](../concepts/page-context-and-stale-ids.md).

## Responsibilities and boundaries

The MCP server is a thin, stateless translator. Its invariants, drawn from
the repo's `AGENTS.md`, are:

- Every browser read or action is initiated by an explicit MCP tool or
  resource request — never by background streaming.
- Per-call `browserInstanceId` / `tabId` targeting is preserved end-to-end;
  there is no hidden selected-browser or selected-tab session state.
- Results are structured `BrijioToolResult` values: explicit success data or
  an error with a stable `code`; no ad hoc string handling.
- Approval-gated actions (form submit, download, fetch) carry an
  `approvalRequest` flag so the extension's client-side approval check cannot
  be bypassed.

The server holds no long-lived connection to the relay. Each tool call opens a
fresh WebSocket in `websocket-client.ts`, authenticates, sends one envelope,
waits for one matching response, and closes. The HTTP layer similarly creates
a fresh `McpServer` per request and closes it in a `finally` block.

## Entry point and HTTP transport

`servers/mcp/src/index.ts` is the process entrypoint. It reads server options
from the environment, starts the HTTP server, and logs the resulting URL:

```ts
const options = getMcpHttpServerOptionsFromEnv();
const runtime = await startBrijioMcpHttpServer(options);
```

`servers/mcp/src/http-server.ts` implements the transport:

- `getMcpHttpServerOptionsFromEnv` resolves all HTTP-layer options from env and
  **throws if `MCP_HTTP_AUTH_TOKEN` is unset/empty** — the token is mandatory
  for the HTTP transport.
- `startBrijioMcpHttpServer` creates a Node `http.Server`. Each request is
  routed by `handleMcpHttpRequest`, which short-circuits a `GET /health` probe,
  matches the configured path, handles CORS preflight, validates the origin and
  bearer token, and only then hands the request to MCP.
- The MCP endpoint uses `StreamableHTTPServerTransport` from the MCP SDK with
  `sessionIdGenerator: undefined` and `enableJsonResponse: true` — sessions are
  not tracked across requests. A fresh `McpServer` is built via
  `createBrijioMcpServer` for each request and `close()`d afterwards.
- `server.timeout` and `server.requestTimeout` are both set to `httpTimeoutMs`.

### HTTP-level request handling

```mermaid
sequenceDiagram
    participant Client as MCP Client
    participant Http as http-server.ts
    participant Transport as StreamableHTTPTransport
    participant Mcp as createBrijioMcpServer
    participant Tool as tool wrapper

    Client->>Http: POST /mcp (Bearer token)
    Http->>Http: validate path, origin, bearer auth, method
    Http->>Mcp: createBrijioMcpServer(pageContextConfig + approvalTimeoutMs)
    Http->>Transport: new StreamableHTTPServerTransport
    Http->>Mcp: connect(transport)
    Http->>Transport: handleRequest(req, res)
    Transport->>Tool: invoke tool handler
    Tool->>Tool: normalize input, call page-actions/page-context
    Tool-->>Transport: BrijioToolResult as JSON text content
    Transport-->>Client: JSON response
    Http->>Mcp: close() (finally)
```

_Each HTTP request builds a throwaway MCP server, runs one tool call, and tears it down; no session state is kept._

### HTTP options and timeouts

| Env var                             | Default      | Purpose                                                      |
| ----------------------------------- | ------------ | ------------------------------------------------------------ |
| `MCP_HTTP_HOST`                     | `0.0.0.0`    | Bind host                                                    |
| `MCP_HTTP_PORT`                     | `8788`       | Bind port (validated 0–65535)                                |
| `MCP_HTTP_PATH`                     | `/mcp`       | Endpoint path                                                |
| `MCP_HTTP_AUTH_TOKEN`               | _(required)_ | Bearer token; server throws if empty                         |
| `MCP_HTTP_ALLOWED_ORIGINS`          | _(empty)_    | Comma-separated allowed origins; supports `*.host` wildcards |
| `BRIJIO_MCP_HTTP_TIMEOUT_MS`        | `60000`      | HTTP server/request timeout in ms                            |
| `BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS` | `5000`       | Buffer subtracted from HTTP timeout                          |

The **approval timeout is derived**, not set directly:
`approvalTimeoutMs = max(1000, httpTimeoutMs - approvalTimeoutBufferMs)`. This
keeps approval-gated tool calls from being killed by the HTTP layer before the
user can approve them. The derived value is threaded into the page-context
config passed to `createBrijioMcpServer`, so approval-gated requests in
`websocket-client.ts` use `approvalTimeoutMs` instead of the plain `timeoutMs`.

Authorization is a strict bearer match: `Authorization: Bearer <authToken>`.
Origin validation runs when an `Origin` header is present; `*.`-prefixed
entries match by hostname suffix. Non-MCP methods return
`method_not_allowed`; only `GET`, `POST`, and `DELETE` reach the transport.

## Environment and config resolution

The MCP server reads two config tiers. The HTTP options above are resolved by
`getMcpHttpServerOptionsFromEnv`; the browser-connection options are resolved by
`getPageContextConfigFromEnv` in `servers/mcp/src/page-context.ts`, which the
HTTP server embeds as `pageContextConfig`. Both accept an `env` parameter
(defaulting to `process.env`) so tests can inject values.

`getPageContextConfigFromEnv` resolves renamed env vars with a **new-name-wins,
legacy-alias fallback** policy via `resolveRenamedEnv`. The canonical name is
preferred; a legacy alias is used only when the new name is unset, and a warning
is emitted when both are set to different values.

| Canonical env var            | Legacy aliases                                                         | Default               | Meaning                                                           |
| ---------------------------- | ---------------------------------------------------------------------- | --------------------- | ----------------------------------------------------------------- |
| `BRIJIO_WS_URL`              | `BROWSERBRIDGE_WEBSOCKET_URL`, `BRIJIO_WEBSOCKET_URL`, `WEBSOCKET_URL` | `ws://127.0.0.1:8787` | WebSocket relay URL                                               |
| `BRIJIO_PAIRING_TOKEN`       | `BROWSERBRIDGE_PAIRING_TOKEN`, `BRIJIO_TOKEN`                          | `''` (empty)          | Pairing token; empty token yields `auth_required`                 |
| `BRIJIO_REQUEST_TIMEOUT_MS`  | `BROWSERBRIDGE_REQUEST_TIMEOUT_MS`                                     | `5000`                | Per-request WebSocket timeout in ms                               |
| `BRIJIO_BROWSER_INSTANCE_ID` | `BROWSERBRIDGE_BROWSER_INSTANCE_ID`                                    | _(unset)_             | Default browser instance to target when none is supplied per call |

The resulting `BrijioPageContextConfig` (`websocketUrl`, `pairingToken`,
`timeoutMs`, optional `defaultBrowserInstanceId`) is passed to every tool and
down into `websocket-client.ts`. A blank `pairingToken` short-circuits every
`requestBrijio` call to `authRequiredResponse()` without ever opening a socket.

## Tool inventory

`createBrijioMcpServer` (in `servers/mcp/src/mcp-server.ts`) registers every
tool with the MCP SDK, declaring Zod input schemas and a handler. Each handler
logs the call and returns the tool's `BrijioToolResult` serialized as a single
text content block (the screenshot tool is the exception — see below). The
server also registers `tools.listChanged` capability.

The full tool inventory:

| Tool                 | Source                       | Purpose                                                                     |
| -------------------- | ---------------------------- | --------------------------------------------------------------------------- |
| `list_browsers`      | `browser-list-tool.ts`       | List online browser instances for the pairing token                         |
| `list_tabs`          | `list-tabs-tool.ts`          | List open HTTP/HTTPS tabs (id, window, title, url, active, supported)       |
| `read_current_page`  | `page-reading-tool.ts`       | Read page context plus optional chunked content (progressive disclosure)    |
| `click_element`      | `click-element-tool.ts`      | Click a link or action target by short-lived ID                             |
| `fill_input`         | `fill-input-tool.ts`         | Write text into a form control                                              |
| `fill_editable`      | `form-action-tools.ts`       | Write text into a contenteditable surface                                   |
| `set_checked`        | `form-action-tools.ts`       | Set checkbox/radio state                                                    |
| `select_options`     | `form-action-tools.ts`       | Select option values in a `<select>`                                        |
| `upload_file`        | `form-action-tools.ts`       | Upload base64 file content into a file input                                |
| `submit_form`        | `form-action-tools.ts`       | Submit a form (approval-gated)                                              |
| `navigate_to_url`    | `navigate-to-url-tool.ts`    | Navigate to an HTTP/HTTPS URL and wait for load                             |
| `open_tab`           | `open-tab-tool.ts`           | Open a new tab; returns the new tab ID                                      |
| `perform_batch`      | `batch-tool.ts`              | Run 1–20 actions sequentially with optional continue-on-error and post-read |
| `download_status`    | `download-status-tool.ts`    | Query download status by IDs or all session downloads                       |
| `download_file`      | `download-file-tool.ts`      | Initiate a file download (approval-gated)                                   |
| `fetch_resource`     | `fetch-resource-tool.ts`     | Fetch a URL with browser session credentials (approval-gated, high-risk)    |
| `capture_screenshot` | `capture-screenshot-tool.ts` | Capture a JPEG viewport screenshot (ADR 0064)                               |

### Shared input schema

Every action tool declares the same two optional inputs through shared Zod
schemas:

- `browserInstanceId` — `z.string().optional()`, targets a specific browser
  instance; falls back to `config.defaultBrowserInstanceId` and then to the
  relay's active-instance selection.
- `tabId` — `z.string().optional()`, targets a specific tab; when absent the
  extension resolves to the active tab (see
  [MCP ↔ WebSocket ↔ Extension Flow](../architecture/mcp-extension-flow.md)).

### Stale-context guards

`click_element`, `fill_input`, `fill_editable`, `set_checked`,
`select_options`, `upload_file`, `submit_form`, and `perform_batch` all accept
optional `pageContextId` and `visibleContextId`. These are the short-lived
version fingerprints from the last `read_current_page`. If the page has
navigated the action fails with `page_navigated`; if the visible form state has
changed it fails with `stale_context` (carrying a structured `detail`). See
[Page Context, Content, and Stale-ID Safety](../concepts/page-context-and-stale-ids.md).

### The `read_current_page` progressive-disclosure loop

`read_current_page` is the canonical way to read a page. It returns the
structured `context` first, then fetches up to `maxContentChunks` (default 1,
max 10) content chunks starting at `startContentIndex` (1-based). When a chunk
is `truncated`, the response carries a `nextContentIndex` the agent passes back
as `startContentIndex` to continue. Setting `includeContent: false` or
`maxContentChunks: 0` returns context only. This implements the AGENTS.md
invariant: _return structured context before larger page content or visual
data._

### `perform_batch`

`perform_batch` accepts 1–20 actions of type `click`, `write_text`,
`set_checked`, `select_options`, `submit_form`, or `upload_file`. By default it
stops on the first error; `continueOnError: true` records per-action errors
and continues. `readAfterActions: true` reads a fresh page context after the
actions complete. Each action gets a generated `actionUUID`, and `submit_form`
actions are additionally flagged `approvalRequest: true`. Because batch actions
can be approval-gated, `requestPerformBatch` raises its timeout to
`approvalTimeoutMs` when any action requires approval.

### Screenshot — the image return path

`capture_screenshot` is the one tool that does not return a JSON text block.
On success its handler returns an `image` content block (JPEG, quality 80,
base64) plus a text block with `width`, `height`, `tabId`, and `capturedAt`. On
failure it sets `isError: true` and returns the `BrijioToolResult` error as
text. The tool description notes it requires a vision-capable agent to
interpret.

## Tool → WebSocket-client mapping

Each tool follows the same three-layer delegation, and the request functions
are **injectable via config for testing**:

```mermaid
flowchart TD
    A["MCP handler in mcp-server.ts"] --> B["tool wrapper, e.g. click-element-tool.ts"]
    B --> B1["normalizeInput: validate and coerce browserInstanceId/tabId/IDs"]
    B1 --> C["page-actions.ts action, e.g. clickCurrentPageElement"]
    C --> D["websocket-client.ts request*, e.g. requestClickElement"]
    D --> E["requestBrijio: one-shot WS, auth, send envelope, parse response"]
    E --> F["protocol.ts create*Envelope / parse*Envelope"]
```

1. The MCP handler calls the tool wrapper with the page-context/actions config
   and the raw input.
2. The tool wrapper (`*-tool.ts`) **normalizes input**: it validates types,
   coerces optional `browserInstanceId`/`tabId` (rejecting empty strings),
   builds the typed target, and returns `invalid_tool_input` early on failure —
   never reaching the network.
3. The wrapper calls the matching action in `page-actions.ts` (or
   `page-context.ts` for reads), passing the normalized target, IDs, and the
   config.
4. `page-actions.ts` selects the `request*` function. If the config provides an
   override (e.g. `config.requestClickElement`), it uses that; otherwise it
   imports the real `request*` from `websocket-client.ts`. This is the
   test-injection seam: every test in `click-element-tool.test.ts`,
   `batch-tool.test.ts`, etc. supplies a fake `request*` and asserts the exact
   options passed downstream.
5. `websocket-client.ts`'s `request*` builds the request envelope via
   `protocol.ts`'s `create*Envelope`, then calls the shared `requestBrijio`
   transport with a `parseEnvelope` callback that validates the response and
   maps it to a `BrijioResourceResult`.

`requestBrijio` is the single transport primitive. It opens a `WebSocket`,
sends `createAuthEnvelope(pairingToken)`, waits for an `auth_success` payload,
then sends the target-bearing request envelope and resolves with the first
parsed, non-`ignored` response. Routing/targeting is added by `targetEnvelope`:
only when `browserInstanceId` or `tabId` is present does the envelope get a
`target: { browserInstanceId?, tabId? }` field; otherwise the envelope carries
no `target` and the relay/extension apply the active-tab fallback.

Approval-gated requests (`requestSubmitForm`, `requestDownloadFile`,
`requestFetchResource`, and `requestPerformBatch` when an approval-gated
action is present) attach an `ApprovalRequestOptions` (`{ actionUUID,
approvalRequest: true }`) to the envelope and use `approvalTimeoutMs` for the
socket timeout.

## The `BrijioToolResult` contract

All tools return the same discriminated union, defined in
`page-reading-tool.ts` and mirroring `BrijioResourceResult<T>` in `protocol.ts`:

```ts
type BrijioToolResult<T> =
  | { ok: true; data: T }
  | {
      ok: false;
      error: { code: string; message: string; detail?: StaleContextDetail };
    };
```

The success branch carries typed `data`; the error branch carries a stable
`code`, a human-readable `message`, and an optional structured `detail` (used by
`stale_context`/`page_navigated` to tell the agent _what_ changed and _how_).
MCP handlers `JSON.stringify` the result into a text content block (except
screenshots).

### Error codes

Tool-input validation produces `invalid_tool_input` synchronously, before any
network call. Transport/relay/extension errors flow through `protocol.ts`:

- `auth_required` — pairing token is blank (returned by `requestBrijio`
  before opening a socket).
- `connection_failed` — WebSocket could not connect, errored, or closed
  unexpectedly.
- `timeout` — no matching response within `timeoutMs` (or `approvalTimeoutMs`).
- `invalid_response` — the relay/extension returned a message that failed
  schema validation.
- `stale_context` — visible form state changed since the last read; carries
  `detail` with the mismatched IDs/text.
- `page_navigated` — the page navigated since the last `pageContextId`; may
  carry `detail`.
- `unsupported_scheme` — `navigate_to_url`/`open_tab` rejected a non-HTTP(S)
  URL.
- `invalid_resource_uri` — a `browser://page/current/content/{index}` resource
  URI was malformed or non-positive.
- Forwarded codes — for other extension/relay failures, `parseErrorPayload`
  and `parseRouterErrorEnvelope` **forward the original string `code`** from
  the extension rather than collapsing it to a generic code. This is why tests
  assert specific codes like `not_supported`, `cors_blocked`,
  `browser_unavailable`, `ambiguous_browser_target`, `navigation_failed`,
  `target_not_found`, `no_active_tab`, `open_tab_failed`, `invalid_message`,
  and `invalid_json`. The MCP server benefits from surfacing the real failure.

## Resources, prompts, and skills

Beyond tools, `createBrijioMcpServer` registers:

- **`current-page-context`** resource at `browser://page/current` — returns
  the current page context JSON (without content chunks).
- **`current-page-content`** resource template at
  `browser://page/current/content/{index}` — returns one content chunk;
  `parsePageContentResourceIndex` validates the 1-based positive index.
- **Skill resources** — every Markdown skill under `servers/mcp/skills` is
  exposed as an MCP resource (`skillResourceUri(skill.name)`,
  `text/markdown`) so any MCP client can discover workflow instructions.
  `loadSkills` / `resolveSkillsDir` locate and read them.
- **`brijio-context` prompt** — injects a `buildContextMessage` summary of
  connected browsers, available skills, and key pitfalls at session start.

Skills are the workflow library; see
[Integrations: Skills](../integrations/skills.md) for authoring guidance and
`/openwiki/workflows/development.md` for how they relate to the change
workflow.

## Keeping the surface in sync

`AGENTS.md` records the cross-layer maintenance rule that applies whenever a
tool's behavior changes:

> When tool behavior changes, update its tests, MCP registration, relevant
> skills under `servers/mcp/skills`, the capability matrix, and relevant
> OpenWiki workflow pages.

Concretely, for a tool behavior change the full path to check is:

1. The tool wrapper (`*-tool.ts`) and its test (`*-tool.test.ts`).
2. Its `mcp-server.ts` registration (description, input schema, handler).
3. The `request*` function and `protocol.ts` envelope/parse helpers it relies
   on, plus `websocket-client.test.ts` / `protocol.test.ts`.
4. Skills under `servers/mcp/skills` that document the tool's workflow.
5. `docs/project/CAPABILITY_MATRIX.md` for support/capability status.
6. Relevant OpenWiki workflow pages.

Because protocol definitions live in `packages/shared` and relay routing in
`servers/websocket`, a protocol or capability change must also be checked
across `shared protocol -> WebSocket relay -> MCP surface -> shared controller
-> Chrome adapter -> Safari adapter -> integration tests` before claiming
completion. Verification for this package is `pnpm --filter @brijio/mcp test`
and `pnpm --filter @brijio/mcp check`; cross-package changes run the full
`pnpm test`, `pnpm check`, `pnpm lint`, `pnpm build` set.
