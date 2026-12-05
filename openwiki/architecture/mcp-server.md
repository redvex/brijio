---
type: architecture-component
title: MCP Server Surface
description: The MCP server as the agent-facing API — Streamable HTTP transport with bearer auth, tool/resource/prompt registration, the SKILL.md skill system, websocket-client request layer, and error-code forwarding.
tags:
  [
    mcp,
    http-transport,
    tools,
    resources,
    prompts,
    skills,
    websocket-client,
    error-forwarding,
  ]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-c840f3fd0b704a3fd503c1e8
    resource: repo://docs/architecture/decisions/0027-mcp-skill-system.md
  - id: openwiki-source-92452913749f06d1d45cbf40
    resource: repo://docs/architecture/decisions/0061-forward-error-codes-through-mcp.md
  - id: openwiki-source-0e2fefeaecdd03cb7671fcf2
    resource: repo://servers/mcp/skills/using-brijio/SKILL.md
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-ac88caafdb9674d72e823a21
    resource: repo://servers/mcp/src/page-context.ts
  - id: openwiki-source-48d3485f346966d1c44c7ea7
    resource: repo://servers/mcp/src/protocol.ts
  - id: openwiki-source-13054dea741b794a82597d0c
    resource: repo://servers/mcp/src/skills.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# MCP Server Surface

The MCP server (`@brijio/mcp`) is the **only agent-facing surface** for Brijio. It speaks the Model Context Protocol over a Streamable HTTP transport, registers a fixed set of tools/resources/prompts, and translates every agent request into a single, explicit WebSocket round-trip to the relay and browser extension. It holds no browser state of its own: the non-negotiable invariant is that **every browser interaction is an explicit tool or resource request** that flows through the websocket-client layer, out to the relay, and back.

```mermaid
flowchart TD
    subgraph Agent
        A[MCP Client / Agent]
    end
    subgraph HTTP["MCP HTTP Server (http-server.ts)"]
        H1["GET /health"]
        H2["Bearer auth + CORS"]
        H3["StreamableHTTPServerTransport"]
    end
    subgraph SDK["McpServer (mcp-server.ts)"]
        T[Tools]
        R[Resources]
        P[Prompts]
        S[Skills loader]
    end
    subgraph WS["websocket-client.ts"]
        WB["requestBrijio\nauth → target → parse"]
    end
    A -->|"POST /mcp (Bearer token)"| H2
    H2 --> H3
    H3 --> T
    H3 --> R
    H3 --> P
    T -->|"requestEnvelope"| WB
    R -->|"requestEnvelope"| WB
    WB -->|"ws://relay"| RELAY[(WebSocket Relay)]
    RELAY -.->|"extension"| EXT[(Browser Extension)]
    S -->|"loadSkills()"| FILES[(servers/mcp/skills/*/SKILL.md)]
    S --> R
    S --> P
```

## HTTP transport

`http-server.ts` exposes a single MCP endpoint over Node's built-in HTTP server, using the SDK's `StreamableHTTPServerTransport`. Options come from `getMcpHttpServerOptionsFromEnv`:

| Env var                             | Default      | Role                                                                  |
| ----------------------------------- | ------------ | --------------------------------------------------------------------- |
| `MCP_HTTP_HOST`                     | `0.0.0.0`    | Bind host                                                             |
| `MCP_HTTP_PORT`                     | `8788`       | Bind port                                                             |
| `MCP_HTTP_PATH`                     | `/mcp`       | Exact pathname the MCP endpoint matches                               |
| `MCP_HTTP_AUTH_TOKEN`               | _(required)_ | Bearer token; startup throws if blank                                 |
| `MCP_HTTP_ALLOWED_ORIGINS`          | _(empty)_    | Comma-separated CORS allowlist; `*.` wildcards match host suffixes    |
| `BRIJIO_MCP_HTTP_TIMEOUT_MS`        | `60000`      | `server.timeout` / `requestTimeout`                                   |
| `BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS` | `5000`       | Buffer subtracted from the HTTP timeout to derive `approvalTimeoutMs` |

Request handling is ordered and strict:

1. **Health** — `GET /health` returns `{ status: 'ok', version, uptimeSeconds, websocket: { url, status: 'unknown' } }` without auth. It is the only unauthenticated route and is intended for liveness checks.
2. **Path match** — any non-matching pathname returns `404 not_found`.
3. **CORS preflight** — `OPTIONS` returns `204` directly.
4. **Origin validation** — if an `Origin` header is present and not in the allowlist, `403 forbidden_origin`.
5. **Bearer auth** — `Authorization: Bearer <token>` must equal `MCP_HTTP_AUTH_TOKEN`, else `401 unauthorized`.
6. **Method guard** — only `GET`, `POST`, `DELETE` are MCP-legal; others get `405 method_not_allowed`.
7. **MCP handling** — a fresh `McpServer` is created per request via `createBrijioMcpServer`, connected to a new `StreamableHTTPServerTransport` (sessionless: `sessionIdGenerator: undefined`, `enableJsonResponse: true`), and `transport.handleRequest` drives the exchange. The server is closed in a `finally` block, so each request gets an isolated tool/resource set with no cross-request session state.

The transport is deliberately **sessionless**: every request re-loads skills from disk and re-registers the full tool/resource/prompt surface. This keeps the server stateless but means skill-file edits require a process restart to take effect (see ADR 0027 consequences).

## Tool registration

`mcp-server.ts`'s `createBrijioMcpServer` factory builds the `McpServer` (name `brijio-mcp`) and registers all tools against shared Zod input schemas. Two optional inputs are factored out and appear on every browser-targeting tool:

- `browserInstanceId` — `z.string().optional()`, "Optional Brijio browser instance ID to target."
- `tabId` — `z.string().optional()`, "Optional Brijio tab ID to target."

When omitted, the websocket-client targets the relay's default browser and the active foreground tab. Every tool result is returned as a single `text` content chunk containing the JSON-serialized `BrijioResourceResult`; `capture_screenshot` is the exception (see below).

| Tool                 | Category        | Purpose                                                                                                                                                                                                                 |
| -------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_browsers`      | discovery       | Online browser instances for the pairing token (no `tabId`)                                                                                                                                                             |
| `list_tabs`          | discovery       | Open tabs (id, window, title, URL, active, supported); HTTP/HTTPS only                                                                                                                                                  |
| `read_current_page`  | discovery       | Page context plus optional paginated content chunks (`includeContent`, `maxContentChunks`, `startContentIndex`)                                                                                                         |
| `navigate_to_url`    | action          | Navigate to an HTTP(S) URL and wait for load                                                                                                                                                                            |
| `open_tab`           | action          | Open a new tab; returns the new `tabId` (no `tabId` input)                                                                                                                                                              |
| `click_element`      | action          | Click a `link`/`action` by short-lived `id`, with optional `expectedText`/`expectedHref`/`expectedRole` validation                                                                                                      |
| `fill_input`         | action          | Write text into a form control (`formId`/`controlId`)                                                                                                                                                                   |
| `fill_editable`      | action          | Write text into a contenteditable target (`id`)                                                                                                                                                                         |
| `set_checked`        | action          | Check/uncheck a checkbox or select a radio (`checked: boolean`)                                                                                                                                                         |
| `select_options`     | action          | Select option `values` in a `<select>`                                                                                                                                                                                  |
| `upload_file`        | action          | Upload base64-encoded file content to a file input                                                                                                                                                                      |
| `submit_form`        | action          | Submit a form by `formId` (approval-gated; uses `approvalTimeoutMs`)                                                                                                                                                    |
| `perform_batch`      | action          | Up to 20 sequential write actions (`click`, `write_text`, `set_checked`, `select_options`, `upload_file`, `submit_form`); `continueOnError` and `readAfterActions` flags; approval-gated actions use the longer timeout |
| `download_status`    | downloads/fetch | Download status by IDs or all; Safari returns `capability: "not_supported"`                                                                                                                                             |
| `download_file`      | downloads/fetch | Initiate a download (Chrome/Firefox via `chrome.downloads`; Safari fire-and-forget); approval-gated                                                                                                                     |
| `fetch_resource`     | downloads/fetch | Fetch a URL with browser session cookies; returns `cors_blocked` on failure; approval-gated                                                                                                                             |
| `capture_screenshot` | capture         | Viewport JPEG (quality 80) as base64; on `!ok` returns `isError: true` text, otherwise an `image` content block plus a metadata text block                                                                              |

The action tools share a staleness contract: optional `pageContextId` (page version) and `visibleContextId` (visible form-state version) inputs let the extension reject actions against a navigated or changed page with `page_navigated` or `stale_context`. Short-lived element IDs are ephemeral and must be re-read after any navigation or DOM change.

## Resources

Three resource families are registered:

- **`browser://page/current`** (`current-page-context`) — returns the JSON-serialized current page context via `getCurrentPageContext`.
- **`browser://page/current/content/{index}`** (`current-page-content`, a `ResourceTemplate`) — returns a normalized content chunk. `parsePageContentResourceIndex` validates the URI is a positive 1-based integer; an invalid index yields an `invalid_resource_uri` error rather than a browser round-trip.
- **`skill://brijio/{name}`** — one resource per loaded skill (see below), served as `text/markdown`.

Resources are how an agent reads state without side effects, mirroring the "explicit request" invariant: even page reads are a discrete `resources/read` call.

## Skills system (ADR 0027)

Skills are Superpowers-format `SKILL.md` files under `servers/mcp/skills/{name}/`, each with optional YAML frontmatter (`name`, `description`) and a markdown body. `skills.ts` provides the loader:

- `resolveSkillsDir()` — resolves `../skills` relative to the module (works for compiled JS and TS source).
- `loadSkills(skillsDir)` — enumerates subdirectories, reads each `SKILL.md`, parses frontmatter, derives `name` (frontmatter `name` or directory name), `title` (first H1), `description` (frontmatter or first non-heading paragraph, truncated to 200 chars), and `content` (body). Returns skills sorted alphabetically by name. A missing skills directory or missing `SKILL.md` is tolerated (empty array / skipped skill).
- `skillResourceUri(name)` — builds the deterministic `skill://brijio/{name}` URI so agents can construct it from a skill name.
- `buildContextMessage(skillSummaries)` — assembles the `brijio-context` prompt text (see below).

During `createBrijioMcpServer`, the loaded skills are each registered as an MCP resource at `skill://brijio/{name}`. This makes the full workflow guides discoverable via `resources/list` and readable via `resources/read` for **any** MCP client, not just plugin-aware runtimes. The orientation entry point is the **`using-brijio`** skill, which documents the discovery-first workflow (always `list_browsers`, then `read_current_page`, then read any possibly-relevant skill before acting) and the short-lived-ID / staleness pitfalls.

Adding a skill is `mkdir + SKILL.md` with no code change; edits require a server restart because skills load once at server construction.

## The `brijio-context` prompt

The single registered prompt, `brijio-context`, injects a session-orientation message built by `buildContextMessage`. It summarizes:

- **Connected browsers** — instructs the agent to call `list_browsers` and pass `browserInstanceId` when multiple are connected.
- **Multi-tab targeting** — `list_tabs` returns a `tabId` per tab; pass it to any tool to target a specific (including background) tab; omitting it defaults to the active tab.
- **Available skills** — one line per skill (`- **Title** (name): description`), plus the `skill://brijio/{name}` read URI format.
- **Key pitfalls** — password fields return `browser_error` under `fill_input`; radios cannot be unchecked; readonly/disabled inputs error; short-lived IDs expire; never auto-submit unless explicitly asked; specify `browserInstanceId` when multiple browsers are connected; pass `tabId` for specific tabs.

The prompt returns a single `user`-role message containing this text, giving every session the same critical warnings regardless of client.

## websocket-client request layer

`websocket-client.ts` is the single funnel through which tools and resources reach the relay. The core is the generic `requestBrijio<T>` helper:

1. **Pre-check** — if `pairingToken` is blank, return `authRequiredResponse()` without opening a socket.
2. **Open** — connect a fresh `WebSocket` to `websocketUrl` (one connection per request; no pooling).
3. **Authenticate** — on `open`, send `createAuthEnvelope(pairingToken)`. Wait for an `auth_success` payload; anything else settles with `invalidResponse()`.
4. **Target + send** — once authenticated, send the request envelope augmented by `targetEnvelope()`: if `browserInstanceId` and/or `tabId` are set, a `target: { browserInstanceId, tabId }` field is merged onto the envelope so the relay routes to the right browser/tab. Without a target the envelope is sent unchanged (relay picks the default browser / active tab).
5. **Parse** — incoming messages are JSON-parsed; `parseRouterErrorEnvelope` is consulted first for relay-level errors, then the per-action `parseEnvelope` callback validates the response shape and matches the expected `action` type (e.g. `click`, `write_text`, `submit_form`), returning `invalidResponse()` on mismatch.
6. **Timeout** — a `setTimeout` armed at connection start fires `timeoutResponse(timeoutMessage)` after `timeoutMs`; each request type supplies a specific message.
7. **Connection failure** — `error` and unexpected `close` events settle with `connectionFailedResponse(websocketUrl)`. Already-settled results are ignored (idempotent `settle`).

Each public request function (`requestPageContext`, `requestClickElement`, `requestSubmitForm`, `requestPerformBatch`, `requestDownloadFile`, `requestFetchResource`, `requestCaptureScreenshot`, …) is a thin wrapper that builds a request envelope, supplies a `parseEnvelope` and `timeoutMessage`, and selects the timeout. Approval-gated actions — `submit_form`, `download_file`, `fetch_resource`, and any `perform_batch` containing a `submit_form` — use `approvalTimeoutMs` (the HTTP timeout minus the buffer) instead of the plain `timeoutMs`, so the agent can wait for human approval without hitting the HTTP server's request timeout first. Request IDs are generated by `createRequestId()` (`mcp-<ts>-<rand>`), overridable via `createRequestId` in the options for testing.

`page-context.ts` and `page-actions.ts` are the thin config-forwarding layer above `websocket-client.ts`: they expose `BrijioPageContextConfig` / `BrijioPageActionsConfig` (websocket URL, pairing token, timeouts, default browser/tab, and injectable request functions for tests) and call the websocket-client with the resolved `browserInstanceId`/`tabId` defaults.

## Error-code forwarding (ADR 0061)

A core correctness requirement is that **errors from the relay and extension flow back through the websocket-client parse functions unchanged** — the MCP server must not silently replace a specific error with a generic message. Two functions in `protocol.ts` enforce this:

- **`parseRouterErrorEnvelope`** (relay-level `{ type: 'error', error: { code, message } }` envelopes): forwards **any** string `code` and the original `message` as-is. It only falls back to `invalidResponse()` when the envelope is structurally malformed (no `error` object or non-string `message`). Unknown codes such as `invalid_message` or `invalid_json` from the WS server are forwarded rather than collapsed to `invalid_response`.
- **`parseErrorPayload`** (action-level `{ ok: false, error: { code, message } }` inside `action_result`): preserves `stale_context` and `page_navigated` with their structured `detail`, and forwards the **original** `code` string for all other cases (e.g. `not_supported`, `cors_blocked`, `http_error`, `size_exceeded`). Only a non-string `code` degrades to `browser_error`.

This means the agent receives actionable, specific codes it can branch on (permanently unsupported vs. transient, CORS-blocked vs. generic browser error) instead of a flattened `browser_error` or `"Received an invalid Brijio response."`. The result error `code` field is treated as an arbitrary `string`, since the relay and extension may emit codes the MCP server does not enumerate. See [action approval](../workflows/action-approval.md) and [data and protocol](../data-and-protocol.md) for the shared error vocabulary and approval semantics.

## Related pages

- [MCP Extension Flow](mcp-extension-flow.md) — end-to-end request path from this server through the relay to the extension.
- [WebSocket Relay](websocket-relay.md) — the relay this server's websocket-client connects to.
- [Data and Protocol](../data-and-protocol.md) — envelope shapes, error codes, and result types.
- [Action Approval](../workflows/action-approval.md) — approval-gated actions and timeout budget.
- [Multi-Tab Workflows](../workflows/multi-tab.md) — `tabId` targeting across open tabs.
