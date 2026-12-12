---
type: concept
title: Page Context, Content, and Stale-ID Safety
description: How Brijio reads a page through progressive disclosure (structured context before chunked content) and the short-lived pageContextId/visibleContextId system that makes link, action, and form target IDs safe to act on.
tags: [page-context, progressive-disclosure, stale-ids, content-script, mcp]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-46d9f24e40e9fa984f0c4b99
    resource: repo://clients/extensions/chrome/src/content-script-entry.ts
  - id: openwiki-source-d8fb338cf9ae3af48b409cf5
    resource: repo://packages/shared/src/batch-handler.test.ts
  - id: openwiki-source-80e64b9dd72ec480e5446518
    resource: repo://packages/shared/src/batch-handler.ts
  - id: openwiki-source-c654d94d920c4eb0a95d78fc
    resource: repo://packages/shared/src/content-handler.test.ts
  - id: openwiki-source-bc65bb054d93f6f2010c5def
    resource: repo://packages/shared/src/content-handler.ts
  - id: openwiki-source-8f7ac232c897c15ca7cd93ae
    resource: repo://packages/shared/src/page-content.test.ts
  - id: openwiki-source-53b67975839245816ac31b9a
    resource: repo://packages/shared/src/page-content.ts
  - id: openwiki-source-9e22dfaa77107b2e54466cfd
    resource: repo://packages/shared/src/page-context.test.ts
  - id: openwiki-source-a1871d17727869ddfaa844c0
    resource: repo://packages/shared/src/page-context.ts
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-ac88caafdb9674d72e823a21
    resource: repo://servers/mcp/src/page-context.ts
  - id: openwiki-source-7c07f491a7b95deca63dcedd
    resource: repo://servers/mcp/src/page-reading-tool.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Page Context, Content, and Stale-ID Safety

Brijio never streams a live mirror of the browser. An agent reads a page by an
explicit request, the extension returns a **structured context** first and
then optional **content chunks**, and every action the agent takes afterwards
is guarded by short-lived IDs that detect when the page has moved on. This page
covers the two halves of that model: progressive disclosure of page data, and
the `pageContextId` / `visibleContextId` stale-detection system that keeps
short-lived target IDs honest. The AGENTS.md invariant that motivates it is:

> Prefer progressive disclosure: return structured context before larger page
> content or visual data.

For the end-to-end path a read or action travels (MCP server → WebSocket relay
→ extension → content script), see
[Architecture: MCP ↔ WebSocket ↔ Extension Flow](../architecture/mcp-extension-flow.md).

## Where it lives

- `packages/shared/src/page-context.ts` — `extractPageContext`, the structure
  extractors (headings, landmarks, links, images, forms, editables, actions),
  `ACTION_SELECTORS`, and the two visible-state fingerprints `computeVisibleContextId`
  / `computeVisibleFormStructureId`.
- `packages/shared/src/page-content.ts` — `extractPageContent` (readable
  Markdown) and `chunkReadableContent` (1-based byte-bounded chunking).
- `packages/shared/src/content-handler.ts` — the content-script request
  dispatcher `handleContentRequest`, the module-scoped `pageContextVersion`
  with `registerPageNavigationListener` / `getPageContextVersion`, and all
  action performers plus per-target stale validation.
- `packages/shared/src/protocol.ts` — the `PageContext`, `PageContent`,
  `StaleContextDetail`, and error-code (`ActionResultErrorCode`,
  `PageContentErrorCode`) types.
- `servers/mcp/src/page-reading-tool.ts` — the MCP-side `readCurrentPage` that
  implements progressive disclosure (context first, then chunks) for the
  `read_current_page` tool.
- `servers/mcp/src/mcp-server.ts` — registers the `read_current_page` tool and
  the `browser://page/current` / `browser://page/current/content/{index}`
  resources; action tools declare the optional `pageContextId` /
  `visibleContextId` inputs.

## Progressive disclosure: context first, content second

A page read returns two distinct payloads. The **context** is small and
structural; the **content** is the potentially large, readable text of the
page. The agent always gets the context, and only pulls content chunks when it
needs them.

### The context response

`extractPageContext` (page-context.ts) builds a `PageContext` containing:

- `url`, `title`, `timestamp`, `selectedText` (the user's current selection).
- `visibleContextId` — a fingerprint of the _safe visible form state_ (see
  [Stale detection](#stale-detection-pagecontextid-and-visiblecontextid)).
- `preview.content` — a small first chunk of readable content bounded by
  `previewMaxBytes`, with `preview.truncated` and `preview.maxBytes`.
- `structure` — arrays of `headings`, `landmarks`, `links`, `images`, `forms`,
  `editables`, and `actions`, each entry carrying a short-lived `id`.
- `content` — metadata describing how to fetch the full content:
  `available`, `requestType: 'get_page_content'`, `firstIndex: 1`, and
  `defaultMaxPayloadBytes` (default `131072`, from
  `defaultPageContentMaxPayloadBytes` in protocol.ts).

Every structure entry gets a per-read positional `id` of the form `bb-N`
(`createId`), where `N` is the 1-based index of that element among its
_sibling collection_. A link's `bb-3` means "the third visible `a[href]` in
document order"; a form control's `bb-2` inside a form with `id` `bb-1` means
"the second visible control of the first visible form". These IDs are not DOM
ids and are not stable across reads — they are the short-lived targets the
agent passes back to action tools. See [Stale detection](#stale-detection-pagecontextid-and-visiblecontextid).

The structure extractors filter for visibility (`script`, `style`, `template`,
`noscript`, `hidden`, `aria-hidden`, `display: none`, `visibility: hidden`,
and hidden inputs are skipped) and exclude disabled/aria-disabled or
hidden/aria-hidden actions. Form controls are reported with their _visible,
non-sensitive_ state only: `valueState` (`empty`/`filled`/`unknown`),
`filledBy` (`brijio` when Brijio wrote the value vs `user_or_page`),
`required`/`requiredSource` (`html`/`aria`), `checked`, `multiple`, `options`,
and `validity` — but never raw text values (passwords never leak into context
or readable content).

### The content chunks

Readable content is produced by `extractPageContent`, which walks the readable
root (preferring `<body>`) and emits Markdown: headings become `#` headings,
links become `[text](href)`, images become `![alt](src)`, tables become
Markdown tables, and paragraphs/list items/labels become text blocks. It is
the same string the preview is sliced from.

`chunkReadableContent` (page-content.ts) splits that string into byte-bounded
chunks using UTF-8 byte length (`TextEncoder`):

- `index` is **1-based**. `chunkReadableContent(content, 1, maxContentBytes)`
  returns the first chunk; an index below 1 or past the last chunk throws
  `invalid_index`.
- It splits on blank-line block boundaries first, only falling back to
  character-level splitting (`splitLongBlock`) when a single block exceeds the
  budget, so chunks stay readable rather than cutting mid-word arbitrarily.
- Each chunk reports `truncated`: `true` when more chunks follow, `false` for
  the final one.

### The `read_current_page` tool

`readCurrentPage` (page-reading-tool.ts) implements progressive disclosure at
the MCP layer for the `read_current_page` tool. Its inputs are:

- `includeContent` (default `true`) — whether to fetch content chunks at all.
- `maxContentChunks` (default `1`, capped at `10` by `maxAllowedContentChunks`)
  — how many content chunks to fetch in this call.
- `startContentIndex` (default `1`, must be a positive integer) — the 1-based
  index of the first chunk to fetch. An agent continues a truncated read by
  passing the `nextContentIndex` from a previous response here.
- optional `browserInstanceId` / `tabId` for targeting (see
  [Multi-tab workflow](../workflows/multi-tab.md)).

The flow is always context-first:

1. Fetch the page context (`getCurrentPageContext`). If it fails, return the
   error without requesting any content.
2. If `includeContent` is false, `maxContentChunks` is `0`, or
   `context.content.available` is false, return the context alone with
   `content: []`, `contentTruncated: false`, `nextContentIndex: null`.
3. Otherwise fetch content chunks sequentially from `startContentIndex`, up to
   `maxContentChunks`. After each chunk, if `truncated` is false the read is
   complete; otherwise continue to the next index.
4. If the budget runs out while the last chunk was still truncated, return
   `contentTruncated: true` and `nextContentIndex` set to the next index to
   read; otherwise `contentTruncated: false` and `nextContentIndex: null`.

`maxContentChunks` outside `0..10` returns `invalid_tool_input`; a
non-positive `startContentIndex` returns `invalid_tool_input` before any
network request is made.

The same data is also available as MCP resources: `browser://page/current`
returns the page context, and `browser://page/current/content/{index}` returns
a single content chunk whose `{index}` is parsed by
`parsePageContentResourceIndex` (must be a positive integer).

## Stale detection: `pageContextId` and `visibleContextId`

The positional IDs (`bb-3`, form `bb-1`/control `bb-2`, etc.) are only
meaningful for _one_ snapshot of the page. Brijio gives the agent two guards
so acting on a stale snapshot fails loudly instead of clicking or filling the
wrong element:

- **`pageContextId`** — a monotonically increasing version for the _whole
  page_. It changes when the page navigates.
- **`visibleContextId`** — a fingerprint of the _safe visible form state_. It
  changes when visible form controls are added, removed, or change
  label/type/required/disabled/readonly/sensitive/checked/multiple/options/
  validity in a way that would shift what a `bb-N` control ID points at.

Both are returned in the `PageContext` (`pageContextId` is added by the
content-script dispatcher, `visibleContextId` is computed by
`extractPageContext`). Action tools accept both as optional inputs and the
content script checks them before performing any action.

### `pageContextId` and navigation

`pageContextVersion` is a module-scoped counter in `content-handler.ts`,
starting at `1`. The content-script entry points (`clients/extensions/chrome`
and `safari`) call `registerPageNavigationListener()` at load time, which
adds a `pageshow` listener that increments `pageContextVersion`. Per ADR
0043, the listener is stored on `globalThis.__brijioPageShowListener` so a
re-injection of `content.js` (which the page reader does before every
request) replaces the previous listener instead of accumulating duplicates.

When `extract_page_context` runs, the dispatcher stamps the response with
`pageContextId: pageContextVersion` (and `_csVersion: CONTENT_SCRIPT_VERSION`,
which bumps when `ACTION_SELECTORS` or the response shape changes). So every
context read carries the version that was current when it was taken.

Before any action (`perform_click`, `perform_write_text`, `perform_set_checked`,
`perform_select_options`, `perform_submit_form`, `perform_upload_file`), the
dispatcher checks `'pageContextId' in request`:

- If the supplied `pageContextId` differs from the current `pageContextVersion`,
  it returns a structured `page_navigated` error with a
  `StaleContextDetail` (`kind: 'page'`, `previousContextId`, `currentContextId`)
  and a message naming both versions and instructing the agent to call
  `read_current_page` for fresh context.
- If `pageContextId` is omitted, the check is skipped — the action proceeds.
  This keeps the guard opt-in and backward compatible.

`page_navigated` is therefore the signal that the _whole page_ has moved on
since the agent's last read: either a real navigation (which bumped
`pageContextVersion` via `pageshow`) or the agent held onto a context from a
previous version of the same tab.

### `visibleContextId` and visible form state

Even without a navigation, a page can mutate its forms (a country field that
reveals a state field, a control that becomes required, an option that gets
disabled). That would change which element a given `bb-N` control ID points
at. `visibleContextId` catches this.

`computeVisibleContextId` (page-context.ts) builds a signature from every
visible form and its controls — label, type, required, requiredSource,
disabled, readonly, sensitive, valueState, filledBy, checked, multiple,
selected/disabled option states, and validity reason — JSON-serializes it, and
hashes it with an FNV-1a-style hash (`hashString`) into `ctx_<8-hex>`. Because
it includes value/filled state but only the _safe_ (non-text) parts, it changes
on meaningful structural or visible-state shifts without leaking input text.

The dispatcher checks `'visibleContextId' in request` after the
`pageContextId` check (so a navigation is reported as `page_navigated` first):
if the supplied value differs from a freshly computed
`computeVisibleContextId(document)`, it returns a `stale_context` error with
`kind: 'visible_context'`, `reason: 'visible_controls_changed'`, and both the
previous and current IDs.

### Per-target stale validation

Beyond the two version guards, each performer re-validates the _specific
element_ it resolved against optional `expected*` fields the agent may supply.
This catches the case where the element at position `bb-N` still exists but is
no longer the element the agent thought it was (different text, href, role, or
label):

- **Click** (`validateClickTarget`): `expectedText` (case-insensitive
  substring of the element's accessible name/visible text), `expectedHref`
  (pathname comparison for links), `expectedRole` (role attribute or implicit
  role for actions). A mismatch returns `stale_context` with `kind` matching
  the target kind and the expected/found fields populated.
- **Form controls** (`validateFormControlTarget`): `expectedLabel`
  (case-insensitive substring of the control's label).
- **Editables** (`validateEditableTarget`): `expectedText`.
- **Form submit** (`validateFormSubmitTarget`): `expectedLabel` for the form.

All of these return `stale_context` (not `page_navigated`) and a message that
ends with "Call read_current_page and retry with fresh IDs." A missing element
altogether (the positional index no longer resolves) returns `target_not_found`.

### Post-action staleness reporting

A successful form action can itself invalidate the visible context — for
example writing a country value that reveals a new state field.
`addVisibleContextStaleness` compares the `computeVisibleFormStructureId`
captured _before_ the action to a fresh one after it. (`computeVisibleFormStructureId`
is a stricter sibling fingerprint that omits value/filled state, so it only
fires on genuine structural change, not on the value the action just wrote.)
If they differ, the success data is annotated with `contextStale: true`,
`contextStaleReason: 'visible_controls_changed'`, and a fresh
`currentVisibleContextId` — so the agent learns the IDs are now stale even
though the action succeeded, and re-reads before the next action.

### Batch execution

`executeBatch` (batch-handler.ts) runs a sequence of actions in the content
script under a single `pageContextId`/`visibleContextId`. It checks
`visibleContextId` up front (returning a single `stale_context` entry and
aborting if it has changed), threads `pageContextId` into every action via
`batchActionToContentRequest`, and after each action compares
`environment.locationHref` to the URL before the batch. A URL change sets
`aborted = true` and remaining actions are skipped with a `page_navigated`
error — `page_navigated` _always_ aborts, regardless of `continueOnError`.
`continueOnError` only controls whether ordinary element-level errors abort
the batch or are recorded and skipped over. When `readAfterActions` is set,
the batch appends a fresh `extract_page_context` read as the final result
entry, so the agent gets updated IDs in the same response.

### Why agents must re-read after navigation or mutation

Because the positional IDs are per-snapshot, any of these invalidate them and
require a fresh `read_current_page` before the next action:

- a navigation (`pageContextVersion` bumped → `page_navigated`),
- a visible form-state change (`visibleContextId` changed → `stale_context`),
- a mutation the agent itself caused (`contextStale` annotated on the action
  result),
- or the element at a position no longer matching expectations
  (`stale_context` from per-target validation).

Re-reading is not a courtesy; it is the only way to obtain IDs the next action
will accept.

```mermaid
flowchart TD
    A["Agent calls action tool with target id and optional pageContextId / visibleContextId"] --> B{"pageContextId provided and differs from pageContextVersion?"}
    B -- yes --> NAV["Return page_navigated (kind: page)"]
    B -- no / not provided --> C{"visibleContextId provided and differs from current?"}
    C -- yes --> STALE["Return stale_context (kind: visible_context, reason: visible_controls_changed)"]
    C -- no / not provided --> D["Resolve element by positional id"]
    D -- not found --> TNF["Return target_not_found"]
    D -- found --> E{"expected* fields match element?"}
    E -- no --> STALE2["Return stale_context (kind: link/action/form_control/form/editable)"]
    E -- yes --> F["Perform action"]
    F -- form action --> G{"visibleFormStructureId changed after action?"}
    G -- yes --> H["Return success with contextStale true and currentVisibleContextId"]
    G -- no / non-form --> I["Return success"]
```

Caption: stale-detection flow for an action request, from the pageContextId
and visibleContextId version checks through per-target validation to
post-action staleness reporting.

## Relationships to other pages

- [Architecture: MCP ↔ WebSocket ↔ Extension Flow](../architecture/mcp-extension-flow.md)
  — the request path these reads and actions travel, and how `tabId` is
  threaded alongside `pageContextId`/`visibleContextId`.
- [Multi-tab workflow](../workflows/multi-tab.md) — combining `list_tabs` with
  per-call `tabId` and re-reading context per tab.
