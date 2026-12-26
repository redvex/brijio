---
type: mcp-api-surface
title: MCP Tools, Resources, and Skills
description: The agent-facing MCP surface exposed by servers/mcp — the complete tool catalog, page/content resources, skill system, the brijio-context prompt, and the tool-to-protocol-envelope mapping that routes requests to the browser extension over WebSocket.
tags: [mcp, tools, resources, skills, websocket, browser-bridge]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-9b8357af9c7ef75912f57765
    resource: repo://docs/project/CAPABILITY_MATRIX.md
  - id: openwiki-source-45ccf4ff163f6f2991c87ac1
    resource: repo://servers/mcp/README.md
  - id: openwiki-source-5ed33ac94d61e6c5b4d5710f
    resource: repo://servers/mcp/src/batch-tool.ts
  - id: openwiki-source-d271a889a370d9b3b8f12157
    resource: repo://servers/mcp/src/click-element-tool.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-0e497abc3e4b543baa3c63c2
    resource: repo://servers/mcp/src/page-actions.ts
  - id: openwiki-source-7c07f491a7b95deca63dcedd
    resource: repo://servers/mcp/src/page-reading-tool.ts
  - id: openwiki-source-13054dea741b794a82597d0c
    resource: repo://servers/mcp/src/skills.ts
  - id: openwiki-source-fc4b25ba659ae4c102750c8d
    resource: repo://servers/mcp/src/websocket-client.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# MCP Tools, Resources, and Skills

The Brijio MCP server (`servers/mcp`) is the agent-facing API surface. It owns the
HTTP protocol boundary and tool/resource/prompt registration, and it routes
explicit browser requests to an already-connected browser extension through the
WebSocket relay. It does **not** start browser access, stream page state, or
summarize content — every action is a discrete, agent-initiated request/response
call over [WebSocket relay protocol](../data-and-protocol.md).

This page documents the tool catalog, resources, the skill system, the
`brijio-context` prompt, and the internal tool→protocol-envelope mapping. The
authoritative per-tool status and browser support live in the
[Capability Matrix](../../docs/project/CAPABILITY_MATRIX.md); this page summarizes the
categories and points there for mutable per-browser status.

```mermaid
flowchart LR
    Agent["MCP Client / Agent"] -->|"tool call / resource read / prompt"| Server["mcp-server.ts\n(MCP SDK Streamable HTTP)"]
    Server --> Wrapper["Tool wrappers\n(click, fill, page-reading, batch, ...)"]
    Wrapper -->|"normalize input"| Actions["page-actions.ts\nrequest* functions"]
    Actions --> Client["websocket-client.ts\ncreate*Envelope + wait"]
    Client -->|"perform_action / perform_batch / get_page_context"| Relay["WebSocket relay"]
    Relay --> Ext["Browser extension"]
    Ext -->|"action_result / batch_result / page_context_response"| Relay
    Relay -->|"parsed response"| Client
```

## Registration and Server Lifecycle

`createBrijioMcpServer` ([mcp-server.ts](../../servers/mcp/src/mcp-server.ts)) constructs
an `McpServer` from the official TypeScript MCP SDK using the Streamable HTTP
transport, then registers all tools, resources, and the session-start prompt.
Two shared Zod schemas — `browserInstanceIdInput` and `tabIdInput`, both optional
strings — are attached to every browser tool so agents can target a specific
browser instance and tab.

The server registers `tools: { listChanged: true }` capabilities, signaling that
the tool list may change at runtime. Every tool handler logs the call through
`logToolCall` and returns MCP `content` blocks: text JSON for most tools, an
`image` content block for `capture_screenshot`.

## Tool Catalog

Tools are registered in `mcp-server.ts`. The source registration is authoritative
over the capability matrix for tool names and inputs; where the two disagree,
this page follows the source. The full per-browser status matrix is in
[Capability Matrix](../../docs/project/CAPABILITY_MATRIX.md).

All browser tools accept the optional `browserInstanceId` and `tabId` inputs.
If `browserInstanceId` is omitted, the relay auto-routes only when exactly one
browser is online; if `tabId` is omitted, tools target the active foreground tab.
A default target can be pinned via `BRIJIO_BROWSER_INSTANCE_ID`.

### Read Tools

| Tool                | Purpose                                                                                  | Key inputs                                                                                                                                      | Protocol request                                      |
| ------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| `list_browsers`     | List browser instances online for the pairing token                                      | none                                                                                                                                            | relay browser-list request                            |
| `list_tabs`         | List open HTTP/HTTPS tabs for a browser (tabId, windowId, title, url, active, supported) | `browserInstanceId`, `tabId`                                                                                                                    | `createListTabsEnvelope` → `parseTabListEnvelope`     |
| `read_current_page` | Read current page context plus optional readable content chunks                          | `includeContent` (default true), `maxContentChunks` (default 1, max 10), `startContentIndex` (1-based, default 1), `browserInstanceId`, `tabId` | `get_page_context` then sequential `get_page_content` |

`read_current_page` reuses the same `get_page_context` / `get_page_content`
WebSocket path as the page resources. It is provided for tool-first clients that
discover tools more readily than resources. When content is requested it fetches
chunks sequentially starting at `startContentIndex` until either a chunk is not
`truncated` or `maxContentChunks` is reached, returning a `nextContentIndex` for
continuation.

### Action Tools

Action tools target short-lived element IDs returned by the latest
`read_current_page` / page context. IDs expire on any navigation or DOM mutation
— agents must re-read the page before retrying. Each tool accepts optional
`expectedText` / `expectedLabel` / `expectedHref` / `expectedRole` validation
fields and `pageContextId` / `visibleContextId` stale-context guards; if the
page has navigated the action fails with `page_navigated`, and stale visible
state fails with `stale_context`.

| Tool                 | Purpose                                                           | Key inputs                                                                                                                                        | Protocol request                                                          |
| -------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `click_element`      | Click a visible link or button-like action                        | `kind` (`link`/`action`), `id`, `expectedText`, `expectedHref`, `expectedRole`, guards                                                            | `perform_action` click → `action_result`                                  |
| `fill_input`         | Write text into a visible form control                            | `formId`, `controlId`, `text`, `expectedLabel`, guards                                                                                            | `perform_action` `write_text` → `action_result`                           |
| `fill_editable`      | Write text into a visible contenteditable target                  | `id`, `text`, `expectedText`, guards                                                                                                              | `perform_action` `write_text` (ADR 0016 editable shape) → `action_result` |
| `set_checked`        | Set a checkbox or select a radio                                  | `formId`, `controlId`, `checked`, `expectedLabel`, guards                                                                                         | `perform_action` → `action_result`                                        |
| `select_options`     | Select option values in a single/multi select                     | `formId`, `controlId`, `values[]`, `expectedLabel`, guards                                                                                        | `perform_action` → `action_result`                                        |
| `submit_form`        | Submit a visible form with browser validation                     | `formId`, `expectedLabel`, guards                                                                                                                 | `perform_action` → `action_result`                                        |
| `upload_file`        | Write base64 file content into a visible file input               | `formId`, `controlId`, `dataBase64`, `fileName`, `mimeType`, `expectedLabel`, guards                                                              | `perform_action` → `action_result`                                        |
| `navigate_to_url`    | Navigate the active (or targeted) tab to an HTTP/HTTPS URL        | `url`, `browserInstanceId`, `tabId`                                                                                                               | navigate request → `parseNavigateToUrlEnvelope`                           |
| `open_tab`           | Open a new tab with an HTTP/HTTPS URL; returns new tab ID         | `url`, `browserInstanceId`                                                                                                                        | `createOpenTabEnvelope` → `parseOpenTabEnvelope`                          |
| `perform_batch`      | Execute 1–20 explicit actions sequentially in one request         | `actions[]` (`click`, `write_text`, `set_checked`, `select_options`, `upload_file`, `submit_form`), `continueOnError`, `readAfterActions`, guards | `perform_batch` → `batch_result`                                          |
| `download_status`    | Get status of browser downloads by ID or all session downloads    | `ids[]`, `browserInstanceId`, `tabId`                                                                                                             | `createDownloadStatusEnvelope` → `parseDownloadStatusEnvelope`            |
| `download_file`      | Initiate a file download                                          | `url`, `filename`, `conflictAction`, `browserInstanceId`, `tabId`                                                                                 | `createDownloadFileEnvelope` → `parseDownloadFileEnvelope`                |
| `fetch_resource`     | Fetch a URL using the browser's session (cookies/auth); high-risk | `url`, `maxSizeBytes`, `fetchTimeout`, `browserInstanceId`, `tabId`                                                                               | `createFetchResourceEnvelope` → `parseFetchResourceEnvelope`              |
| `capture_screenshot` | Capture a viewport JPEG (quality 80) of the current tab           | `browserInstanceId`, `tabId`                                                                                                                      | `createCaptureScreenshotEnvelope` → `parseScreenshotEnvelope`             |

#### `perform_batch`

`perform_batch` sends up to 20 explicit actions in one WebSocket request. It
supports the same write-action shapes as the single-action tools. Reads are
intentionally not arbitrary batch steps; the only read is an optional trailing
`readAfterActions`. The result includes per-action entries plus a top-level
`aborted` flag so agents can detect that navigation stopped the remaining
actions and re-read the page before retrying. `continueOnError` (default false)
controls whether execution continues after a recoverable element error;
`upload_file` batch steps stage a `FileUploadPayload` via the same helper used by
the single-action tool.

#### `capture_screenshot` (ADR 0064, Proposed)

`capture_screenshot` is the viewport-only JPEG screenshot tool from ADR 0064.
It captures the active (or targeted) tab only, returns JPEG at quality 80 as
base64, and emits the result as an MCP `image` content block plus a `text` block
with width/height/tabId/capturedAt metadata. On failure it returns a `text`
block and sets `isError: true`. Because it is Proposed, agents should not rely on
it without checking the current [Capability Matrix](../../docs/project/CAPABILITY_MATRIX.md).

## Tool Input Conventions

- **Optional targeting on every browser tool**: `browserInstanceId` and `tabId`
  are optional strings on all browser tools. Omitting `browserInstanceId` lets the
  relay auto-route when exactly one browser is online; omitting `tabId` targets the
  active foreground tab.
- **Short-lived IDs**: `click_element`, `fill_input`, `fill_editable`,
  `set_checked`, `select_options`, `submit_form`, and `upload_file` target IDs
  (e.g. `e5`, `f2`, `a1`) come from the latest `read_current_page` response and
  expire when the page changes. Re-read before retrying.
- **Validation fields**: `expectedText`, `expectedLabel`, `expectedHref`,
  `expectedRole` are optional substring/role checks performed before acting;
  mismatch on a stale ID returns `stale_context`.
- **Stale-context guards**: `pageContextId` (page-context version) and
  `visibleContextId` (visible form-state id) detect navigation / form-state
  changes since the last read and fail with `page_navigated` / `stale_context`.
- **Content pagination**: `read_current_page` uses `includeContent`,
  `maxContentChunks` (integer 0–10), and `startContentIndex` (1-based). Use
  `includeContent: false` or `maxContentChunks: 0` for context only.

## Tool → Protocol-Envelope Mapping

Each tool is a thin wrapper that normalizes input, calls a request function in
`page-actions.ts`, which calls a `create*Envelope` / `request*` function in
`websocket-client.ts`, and waits for the parsed response. The wrappers share a
common result shape and a common request transport:

- **Tool wrappers** (`click-element-tool.ts`, `fill-input-tool.ts`,
  `page-reading-tool.ts`, `form-action-tools.ts`, `batch-tool.ts`,
  `download-status-tool.ts`, `download-file-tool.ts`, `fetch-resource-tool.ts`,
  `capture-screenshot-tool.ts`) accept loosely typed `unknown` inputs, validate
  and normalize them, and reject invalid input with the common error shape before
  any network call.
- **`page-actions.ts`** exposes one `*CurrentPage*` / `perform*` function per tool.
  Each resolves its request function from `BrijioPageActionsConfig` (defaulting to
  the `request*` functions from `websocket-client.ts`, which makes them injectable
  for tests), merges in the default browser/tab ids, and forwards the call.
- **`websocket-client.ts`** generates a request id, builds the protocol envelope
  via `create*Envelope` (e.g. `createClickElementEnvelope`,
  `createFillInputEnvelope`, `createPerformBatchEnvelope`), sends it through the
  shared `requestBrijio` transport with the configured timeout, and parses the
  matching response with the corresponding `parse*Envelope`.

The common result type is `BrijioToolResult<T>`, defined in
[page-reading-tool.ts](../../servers/mcp/src/page-reading-tool.ts):

```ts
type BrijioToolResult<T> =
  | { ok: true; data: T }
  | {
      ok: false;
      error: {
        code: BrijioToolErrorCode;
        message: string;
        detail?: StaleContextDetail;
      };
    };
```

Successful calls return `{ ok: true, data }`; failures return `{ ok: false, error }`
with structured error codes. Error codes include `connection_failed`, `timeout`,
`invalid_response`, `browser_error`, `invalid_resource_uri`, `auth_required`,
`auth_failed`, `browser_unavailable`, `ambiguous_browser_target`,
`invalid_browser_target`, `stale_context`, `page_navigated`, and `batch_failed`
(see [README](../../servers/mcp/README.md) for the canonical list).

## Resources

The MCP server registers two page resources plus one resource per skill:

| Resource               | URI                                                     | Purpose                                                                                                                                         |
| ---------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `current-page-context` | `browser://page/current`                                | Current page context (URL, title, headings, links, forms, editables, actions, content preview). Same structure as the `read_current_page` tool. |
| `current-page-content` | `browser://page/current/content/{index}` (URI template) | A single 1-based paginated chunk of normalized readable content.                                                                                |
| `<skill-name>`         | `skill://brijio/<name>`                                 | A skill's full markdown instructions (see Skills below).                                                                                        |

The page-context resource handler opens a WebSocket, sends a `get_page_context`
request with a generated id, waits for the matching `page_context_response`, and
returns structured JSON. The content resource handler parses the 1-based
`{index}` path segment, sends a `get_page_content` request, waits for
`page_content_response`, and returns the chunk. Both reuse the same request path
as `read_current_page`.

> **Note on URIs**: The capability matrix documents the resource URIs as
> `brijio://current-page-context` and `brijio://current-page-content/{index}`,
> while the source registers `browser://page/current` and
> `browser://page/current/content/{index}`. The source registration is
> authoritative; the matrix URI scheme is a documentation simplification.

## Skills System

Skills are markdown workflow guides shipped under `servers/mcp/skills/`. The
skill loader ([skills.ts](../../servers/mcp/src/skills.ts)) is the system that turns
those directories into MCP resources and populates the `brijio-context` prompt.

### Loading

`loadSkills(skillsDir)` reads each directory under the skills root for a
`SKILL.md` file. Each `SKILL.md` may begin with optional YAML frontmatter:

```
---
name: form-filling
description: "Complete forms on authenticated pages..."
---
# Smart Form Filling
...
```

- `name` defaults to the directory name when not in frontmatter.
- `title` is extracted from the first `# H1` heading.
- `description` defaults to the first non-heading paragraph (whitespace-collapsed,
  truncated at 200 characters) when not in frontmatter.
- `content` is the body after the closing `---`.

Skills with no `SKILL.md` are skipped silently, and the returned array is sorted
alphabetically by name. `resolveSkillsDir()` resolves the skills directory
relative to the module location (next to compiled JS in production, next to TS
source in development).

### Exposure

Each loaded skill is registered as an MCP resource with URI `skill://brijio/<name>`
and MIME type `text/markdown`, so any MCP client can discover and read the full
workflow instructions via `read_resource`. This follows the Superpowers MCP
server pattern.

### Shipped Skills

The skills directory contains ten shipped skills:

| Skill             | Purpose                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| `accessibility`   | Work with accessibility-tree snapshots for structured page understanding |
| `comparison`      | Compare two pages or tabs for differences                                |
| `data-extraction` | Extract structured data from web pages                                   |
| `ecommerce`       | Navigate and interact with e-commerce workflows                          |
| `form-filling`    | Complete forms on authenticated pages safely and accurately              |
| `monitoring`      | Monitor pages for changes over time                                      |
| `navigation`      | Navigate between pages and manage browser tabs                           |
| `onboarding`      | First-run setup and configuration guide for new users                    |
| `using-brijio`    | General orientation: how to connect, read pages, and perform actions     |
| `web-qa`          | Quality-assurance workflows: check pages, debug issues, validate content |

Skill markdown follows progressive disclosure: the directory gives agents the
name and short description, and agents read the full `SKILL.md` only when a task
matches. For example, `navigation/SKILL.md` opens with the frontmatter
description and then walks through checking connection, reading the page,
finding the right link, and clicking through menus/breadcrumbs instead of
constructing URLs.

## `brijio-context` Prompt

The `brijio-context` prompt injects session orientation into the agent. Its
body is built by `buildContextMessage` ([skills.ts](../../servers/mcp/src/skills.ts)),
which assembles, in order:

1. An orientation line ("You have access to Brijio, a bridge to the user's real
   browser.").
2. **Connected Browsers** — instruction to call `list_browsers` and specify
   `browserInstanceId` when multiple browsers are available.
3. **Multi-Tab Targeting** — instruction to call `list_tabs` and pass the
   returned `tabId` to any tool to target a specific tab instead of the active
   one.
4. **Available Skills** — a bulleted list of each skill's title, name, and
   description, plus the `skill://brijio/{skill_name}` read-resource URI format.
5. **Key Pitfalls** — password fields return `browser_error`; radio buttons
   cannot be unchecked; readonly/disabled inputs return `browser_error`;
   short-lived IDs expire on page changes; never auto-submit forms; specify
   `browserInstanceId` when multiple browsers are connected; without `tabId`
   tools act on the active tab.

MCP clients call this prompt at session start to orient the agent.

## Relationship to Related Workflows

- **Action approval**: mutating tools respect an approval timeout
  (`approvalTimeoutMs` in `BrijioPageActionsConfig`); see
  [Action Approval](../workflows/action-approval.md).
- **Multi-tab**: `list_tabs` + `tabId` targeting is the mechanism behind
  [Multi-tab workflows](../workflows/multi-tab.md).
- **Extension flow**: how the relay forwards these requests to the extension is
  covered in [MCP extension flow](../architecture/mcp-extension-flow.md).
- **Protocol envelope shapes**: the `create*Envelope` / `parse*Envelope`
  definitions and the full message catalog live in
  [Data and Protocol](../data-and-protocol.md).
