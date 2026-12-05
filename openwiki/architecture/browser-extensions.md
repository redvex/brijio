---
type: adapter
title: Browser Extension Adapters
description: The Chrome and Safari extensions are thin, user-controlled browser-side adapters that wire platform APIs into the shared background controller, which owns relay connection, presence, and request dispatch.
tags: [browser-extension, chrome, safari, adapters, mcp, bridge]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-dacf7bd89f09b6d1db0c5fa2
    resource: repo://clients/extensions/chrome/manifest.json
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-46d9f24e40e9fa984f0c4b99
    resource: repo://clients/extensions/chrome/src/content-script-entry.ts
  - id: openwiki-source-fa213a96cd30a09d577d0a92
    resource: repo://clients/extensions/chrome/src/permissions.ts
  - id: openwiki-source-918a0bd56842e75b089b67a5
    resource: repo://clients/extensions/safari/manifest.json
  - id: openwiki-source-70dd1b5e429044bdf703d26f
    resource: repo://clients/extensions/safari/src/background-entry.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-b1b279dd38a2cf03093a02f6
    resource: repo://clients/extensions/safari/src/permissions.ts
  - id: openwiki-source-cd2cbe24b834539f2b235d3e
    resource: repo://docs/architecture/decisions/0043-idempotent-content-script-injection.md
  - id: openwiki-source-992a62d4a0e989fc2da546d0
    resource: repo://docs/architecture/decisions/0048-client-side-action-approval.md
  - id: openwiki-source-82dae6ecc2ead90ec4f6f7fa
    resource: repo://docs/architecture/decisions/0050-ios-safari-non-persistent-background.md
  - id: openwiki-source-f69a2741957d0592c2779376
    resource: repo://docs/architecture/decisions/0051-safari-platform-specific-builds.md
  - id: openwiki-source-3a9a453d50cda002ec878abd
    resource: repo://docs/architecture/decisions/0052-safari-client-reconnect-on-wake.md
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-bc65bb054d93f6f2010c5def
    resource: repo://packages/shared/src/content-handler.ts
  - id: openwiki-source-a1871d17727869ddfaa844c0
    resource: repo://packages/shared/src/page-context.ts
  - id: openwiki-source-d380cba6c89b8f95a90615c9
    resource: repo://packages/shared/src/page-reader.ts
  - id: openwiki-source-3a2454cb82811a478ce21783
    resource: repo://packages/shared/src/popup-init.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Browser Extension Adapters

Brijio ships two browser extensions — Chrome and Safari — that act as
**browser-side adapters** for an AI agent. Neither extension contains business
logic of its own. Each one wires platform-specific WebExtension APIs into the
single shared controller in `packages/shared` (`BrijioBackgroundController`),
which owns the WebSocket relay connection, presence announcement, request
dispatch, reconnect/backoff, keepalive, and client-side approval. The
extensions are deliberately thin: they provide Browser/Chrome API adapters
(storage, scripting, tabs, downloads, badges, WebSocket) and a small amount of
platform-specific message wiring, and the shared controller does everything
else.

The product model is strictly **user-controlled and reactive**. The extension
never connects on its own, never publishes ambient browser state, and only
exposes browser data in response to an explicit MCP tool request routed over
the relay. This page documents how activation, content-script injection,
permissions, the popup, the approval UX, and the Chrome/Safari platform
differences work, and where each responsibility lives.

## Architecture at a glance

```mermaid
flowchart TD
  Popup["Popup UI (initPopup)"] -- "connect / disconnect / save_settings" --> Bg["Background entry"]
  Bg -- "wires adapters" --> Ctrl["BrijioBackgroundController (shared)"]
  Ctrl -- "auth + presence + keepalive" --> WS["WebSocket relay"]
  Ctrl -- "executeScript + sendMessage" --> CS["Content script (page)"]
  CS -- "extract / act on live DOM" --> Page["HTTP/HTTPS page"]
  Ctrl -- "approval banner via content script" --> Page
  Ctrl -- "downloads / fetch / screenshots" --> Browser["Browser APIs"]
  Bg -- "desiredConnectionState (Safari)" --> Store["storage.local"]
```

The flowchart shows the extension's role as an adapter layer around the shared
controller: the popup and background entry are platform-specific, but the
controller, content handlers, and page-extraction code are shared.

## Thin adapters around the shared controller

The core invariant is that the extensions are **thin adapters**. The
`BrijioBackgroundController` (in `packages/shared/src/background-controller.ts`)
is constructed with a set of adapter interfaces — `ActionAdapter`,
`StorageAdapter`, `SetupAdapter`, `PageReaderAdapter`, `PageActionAdapter`,
`PageBatchAdapter`, `PageNavigationAdapter`, `PageOpenTabAdapter`,
`DownloadAdapter`, `ApprovalAdapter`, `TabListerAdapter`,
`PageScreenshotAdapter`, `TimersAdapter`, and a `createWebSocket` factory. Each
extension instantiates the controller with platform-specific implementations of
those interfaces and then registers a runtime message listener that forwards
popup commands to the controller.

- **Chrome** (`clients/extensions/chrome/src/background.ts`) builds a single
  `controller` object inline, wiring `chrome.*` APIs directly: `chrome.storage`
  for settings, `chrome.action` for badges, `chrome.scripting`/`chrome.tabs` for
  page reads and actions, `chrome.tabs.captureVisibleTab` for screenshots,
  `chrome.downloads` for download status/files, a `fetch()`-based
  `fetchResource`, and a `DomWebSocketAdapter` wrapping the global `WebSocket`.
- **Safari** (`clients/extensions/safari/src/background.ts` +
  `background-entry.ts`) builds named adapter classes
  (`SafariStorageAdapter`, `SafariActionBadge`,
  `SafariPageReaderAdapter`, `SafariDownloadAdapter`,
  `SafariPageNavigationAdapter`, `SafariWebSocketConnection`,
  `createSafariApprovalAdapter`, `tabLister`) wired to the `browser.*` API, and
  `background-entry.ts` constructs the controller and registers the
  `browser.browserAction.onClicked` and `browser.runtime.onMessage` listeners.

The controller owns all connection lifecycle state: the WebSocket socket, the
connection state machine (`disconnected` → `connecting` → `connected` →
`reconnecting` → `error`), the reconnect backoff timer, the keepalive timer,
the pending-request counter, and the in-memory approval session grants. The
extensions hold no durable connection state of their own except Safari's
<!-- openwiki: broken internal link [#reconnect-on-wake-safari] heading anchor "reconnect-on-wake-safari" does not exist in /openwiki/architecture/browser-extensions.md. Fix the href or restore the target, then delete this comment. -->

`desiredConnectionState` flag (see [Reconnect on wake](#reconnect-on-wake-safari)).

## Activation and connection lifecycle

Activation is **user-started from the popup**. The popup
(`packages/shared/src/popup-init.ts` `initPopup`, with Chrome-specific message
helpers in `clients/extensions/chrome/src/popup.ts`) collects the WebSocket
URL, pairing token, profile name, and browser label, then sends `connect`,
`disconnect`, `get_settings`, `save_settings`, and `get_status` messages to the
background entry over `runtime.sendMessage`.

The background entry forwards those messages to the controller:

- `connect` → `controller.requestConnect()`, which reads saved settings from
  storage, and if usable, calls the private `connect()` to open a WebSocket.
- `disconnect` → `controller.requestDisconnect()`, which sets
  `manualDisconnect = true`, clears the socket, stops keepalive, clears
  approval grants, and sets the stopped badge state.
- `get_status` → `controller.getConnectionStatus()`, returning the connection
  state, last error, reconnect attempt, and pending request count (the popup
  polls this to update its status UI).

Chrome also lets the toolbar action itself toggle the bridge: when no popup
were set, `handleActionClicked()` connects if disconnected (opening the setup
page when settings are missing) and disconnects if connected. Safari registers
`browser.browserAction.onClicked` for the same toggle behavior; since both
extensions ship a popup, the popup is the primary activation surface.

Once connected, the controller authenticates and announces itself:

1. **Auth** — on `socket.onopen`, the controller sends an auth envelope
   containing the pairing token (`createAuthEnvelope(settings.pairingToken)`).
2. **Presence** — when the relay replies with an auth-success envelope (or a
   browser-presence request), the controller calls `announcePresence()`, which
   sends a `BrowserPresenceAnnounceEnvelope` carrying the browser instance ID,
   label, browser name, profile name, and the capability list
   (`page_context`, `page_content`, `click`, `fill_input`, `fill_editable`,
   `set_checked`, `select_options`, `submit_form`, `navigate`, plus
   `download_status`/`download_file`/`fetch_resource` when a download adapter is
   provided). The relay then routes MCP tool requests to this browser session.
3. **Keepalive** — the controller starts a keepalive timer on open and stops it
   on close/error.
4. **Reconnect** — on an unexpected close or error (when not manually
   disconnecting), the controller schedules a reconnect with exponential
   backoff plus jitter (`INITIAL_RECONNECT_DELAY_MS` → `MAX_RECONNECT_DELAY_MS`,
   multiplier 2). Manual disconnect cancels reconnect and reports the stopped
   state. The popup polls `get_status` to reflect `reconnecting` and the
   attempt count.

```mermaid
sequenceDiagram
  participant U as User
  participant P as Popup
  participant B as Background entry
  participant C as BackgroundController
  participant R as WebSocket relay
  participant S as Page content script
  U->>P: Click Connect
  P->>B: connect message
  B->>C: requestConnect()
  C->>C: read settings from storage
  C->>R: open WebSocket
  C->>R: send auth envelope (pairing token)
  R-->>C: auth success
  C->>R: announce presence with capabilities
  Note over C,R: keepalive + reconnect backoff armed
  R->>C: MCP request (page context, action, ...)
  C->>S: executeScript + sendMessage
  S-->>C: page data / action result
  C->>R: response envelope
  U->>P: Click Disconnect
  P->>B: disconnect message
  B->>C: requestDisconnect()
  C->>R: close WebSocket
```

The diagram shows the connect/auth/presence/request/disconnect lifecycle. The
extension only speaks to the page through the content script and to the relay
through the controller's WebSocket; there is no ambient browser-state
publishing.

## Content-script injection and page-context extraction

Page reads and actions are performed by a **content script** injected into the
active HTTP/HTTPS tab. The shared `page-reader.ts` (`readActiveTabPage` /
`performActiveTabAction` / `performActiveTabBatch`) resolves the active tab
(given an explicit `tabId` or by querying the active tab in the current window),
gates it through `isRegularPageUrl`, then calls
`deps.scripting.executeScript({ target: { tabId }, files: ['content.js'] })`
**before every `tabs.sendMessage`**, and finally sends the request message to
the injected content script. The content-script entry
(`clients/extensions/chrome/src/content-script-entry.ts` and the analogous
Safari file) registers a `runtime.onMessage` listener that delegates to the
shared `handleContentRequest` / `executeBatch` handlers from
`@brijio/shared`.

The page-context extraction itself is **pure, read-only DOM code** with no
Chrome API dependencies. `packages/shared/src/page-context.ts`'s
`extractPageContext` takes a `Document`, location, title, selected text, and a
`now()` clock, and produces a `PageContext` (URL, title, timestamp, selected
text, a `visibleContextId`, a truncated preview, and a structure tree of
headings, landmarks, links, images, forms, and editables). Content extraction
(`extractPageContent` / `chunkReadableContent`) paginates the readable content
into bounded chunks. The content handlers run against the **live DOM** and
perform reads (and, for actions, mutations like clicks/fills) but the
extraction model is read-only; there is no arbitrary code execution on the
page.

### Idempotent injection (ADR 0043)

Because the background calls `executeScript` before every `sendMessage`, the
content script can be re-injected into an already-injected page. Re-injection
creates a fresh module scope, which historically caused three bugs: duplicate
`onMessage` listeners (where the first `sendResponse` wins and a stale listener
could answer first), duplicate `pageshow` navigation-counter listeners, and a
reset `pageContextVersion` that mismatched reads against actions.

ADR 0043 fixes this with **listener replacement**. The content-script entry
stores its `onMessage` listener on `globalThis.__brijioOnMessageListener`, and
on re-injection the new module removes the previous listener via
`onMessage.removeListener` before adding its own. The shared
`registerPageNavigationListener` does the same for the `pageshow` listener via
`globalThis.__brijioPageShowListener`. This guarantees at most one `onMessage`
listener per page whose `pageContextVersion` matches the current module scope,
while still letting the background always inject the latest content-script
code (important after an extension update, where Safari may keep a stale
manifest-injected script). A `globalThis` sentinel guard was explicitly
rejected because a fresh module scope with the guard set would register no
listener at all.

The content-script entry also renders two in-page UI surfaces via messages:
the **tab indicator** (`show_brijio_tab_indicator` /
`hide_brijio_tab_indicator`), a persistent blue banner plus a `● ` title
prefix shown while Brijio is interacting with the tab; and the **approval
banner** (see [Approval UX](#approval-ux)).

## Permissions

Permissions gate which pages the extension may touch. The shared contract is
`isRegularPageUrl`, defined identically in both
`clients/extensions/chrome/src/permissions.ts` and
`clients/extensions/safari/src/permissions.ts`:

```ts
export function isRegularPageUrl(url: string): boolean {
  return url.startsWith("http://") || url.startsWith("https://");
}
```

The extension only reads or acts on **regular HTTP/HTTPS pages** (ADR 0011).
Protected/browser-managed pages (`chrome://`, `about:`, the Web Store, etc.) are
rejected before any script injection is attempted, returning an
`unsupported_page` error. `isRegularPageUrl` is wired into the shared
`ActiveTabDeps` used by both extensions and is applied in `page-reader.ts`
before resolving a tab for reads/actions, and in the `tabLister` adapter to
filter listed tabs.

Both extensions grant the broad host permission for `http://*/*` and
`https://*/*` **at install time** via the manifest, so there is no runtime
permission request flow: `hasRegularPageAccess()` always resolves to `true` in
both Chrome and Safari. Chrome declares them as `host_permissions`
(MV3); Safari declares `"*://*/*"` as a required permission (MV2 has no
`host_permissions` / `optional_host_permissions` and Safari does not support
the `chrome.permissions` API). When a page read nonetheless fails to reach the
content script, the shared reader falls back to a `regular_page_permission_required`
error only when `onCatchPermissionCheck` (the
`hasRegularPageAccess` callback) reports access is missing — which, given the
install-time grant, is a defensive path rather than the common one.

## Popup and config

The popup is the configuration and control surface. `initPopup`
(`packages/shared/src/popup-init.ts`) queries the required DOM elements
(settings form, WebSocket URL / pairing token / profile name / browser label
inputs, connect/disconnect buttons, status text and spinner), loads saved
settings via `get_settings`, validates the form, and wires the connect/
disconnect/save flows. Browser-specific code is minimal: Chrome's `popup.ts`
just re-exports the shared message creators and parsers and provides a
Promise-based `sendMessage` wrapper over `chrome.runtime.sendMessage` (MV3
returns a Promise natively); Safari provides its own equivalent.

On connect, the popup sends `connect`; the background saves settings (if a
save is pending), reads them from storage, and starts the bridge. On
disconnect, it sends `disconnect`. The popup polls `get_status` after a
connect (up to ~5s) to reflect `connecting`/`reconnecting`/`connected`/`error`
and applies CSS state classes and spinner visibility. Saving settings resets
the controller to a stopped state, so the user must click Connect again.

## Approval UX

A small set of browser-mutating operations require **client-side user approval**
before they execute: `submit_form`, `fetch_resource`, and `download_file`
(ADR 0048). The approval system preserves Brijio's privacy boundary — the
extension is user-controlled, and agents must not gain silent background
authority. Approval state is held **in memory only** (in the controller), never
in page `localStorage`, extension storage, or IndexedDB; grants are cleared on
disconnect, extension reload, or session end.

The flow spans the controller and the content script:

1. When a request envelope for an approval-gated action arrives, the
   `BrijioBackgroundController` calls `approval.getActiveOrigin()` to get the
   active tab's origin. If a session grant already exists for
   `{origin, actionType}`, the action proceeds without prompting.
2. Otherwise it calls `approval.requestApproval({ actionUUID, actionType,
origin, timeoutMs })` (default timeout 55s). The platform
   `ApprovalAdapter` (`createChromeApprovalAdapter` /
   `createSafariApprovalAdapter`) ensures the content script is injected into
   the active tab and sends a `show_brijio_approval` message carrying the
   action UUID, action type, origin, and timeout.
3. The content-script entry renders an in-page **approval banner** (a dialog
   with `Approve`, `Approve session`, and `Deny` buttons) and returns the
   decision to the adapter via `sendResponse`.
4. The controller races the approval promise against the timeout. A `deny`
   yields `approval_denied`; a timeout yields `approval_timeout` and hides the
   banner via `approval.hideApproval(actionUUID)`; an `approve` re-checks that
   the active origin hasn't changed (else `approval_origin_changed`) and then
   executes the action; an `approve_session` adds a grant for
   `{origin, actionType}` to `approvalSessionGrants` so subsequent same-origin
   same-type actions skip the prompt for the rest of the connection.

The shared controller owns the approval state machine and timeout/backoff
semantics; the extensions only provide the `ApprovalAdapter` that bridges to
the content script and the in-page banner. See
[action-approval workflow](../workflows/action-approval.md) for the full
end-to-end approval workflow, and [security.md](../security.md) for the
privacy boundary it enforces.

## Platform differences

The extensions share all business logic but differ in the WebExtension API
surface, manifest version, background lifecycle, and badge/download support.

| Aspect                   | Chrome                                         | Safari                                                                                                                |
| ------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| API namespace            | `chrome.*`                                     | `browser.*`                                                                                                           |
| Manifest version         | 3                                              | 2                                                                                                                     |
| Background               | service worker (`"background.service_worker"`) | background script (`"background.scripts"`), `"persistent": false` in source                                           |
| Action API               | `chrome.action` (MV3)                          | `browser.browserAction` (MV2)                                                                                         |
| Badges                   | text + background/text color                   | text only; `setBadgeColor`/`setBadgeTextColor` are no-ops (ADR 0019)                                                  |
| Host permissions         | `host_permissions` (install-time)              | required `"*://*/*"` permission (install-time); no `chrome.permissions` API                                           |
| Content script injection | programmatic `executeScript` only              | manifest `content_scripts` **and** programmatic `executeScript`                                                       |
| Downloads                | `chrome.downloads` (full status + files)       | not supported; `downloadFile` is fire-and-forget via `tabs.create({ url })`, `downloadStatus` reports `not_supported` |
| WebSocket adapter        | `DomWebSocketAdapter` wrapping `WebSocket`     | `SafariWebSocketConnection` with explicit `connect()`/`disconnect()` lifecycle                                        |
| Setup page               | `chrome.tabs.create` to `popup.html`           | popup is the config UI; `openSetupPage` is a no-op                                                                    |

### Safari background lifecycle (ADR 0050 / 0051)

Safari on iOS and iPadOS does not support persistent background pages, so the
Safari source manifest declares `"persistent": false` and the background is
designed to be **unload-tolerant** (ADR 0050):

- All WebExtension event listeners are registered at top level in
  `background-entry.ts`.
- Durable configuration lives in `browser.storage.local` (WebSocket URL,
  pairing token, browser instance ID, browser name, profile name, label, and the
  `desiredConnectionState` flag).
- The WebSocket, pending requests, timers, and controller instances are
  treated as **volatile** background-page memory, recreated when Safari wakes
  the background page.

Because a single source manifest cannot be both iOS-safe and
desktop-persistent, ADR 0051 splits Safari build output by platform: a build
script generates `dist-ios` (`persistent: false`) for iOS/iPadOS App Store
validation and `dist-macos` (`persistent: true`) for desktop Safari stability,
both from the iOS-safe source manifest. macOS Safari keeps the more stable
persistent background behavior; iOS stays non-persistent.

### Reconnect on wake (Safari, ADR 0052)

Because iOS can unload the background page and drop the WebSocket, the Safari
background entry persists the user's **desired connection state**:
`desiredConnectionState: "connected"` after Connect and
`"disconnected"` after Disconnect. When the background entry point starts, it
calls `reconnectIfDesired()`: if the controller is not already connected and the
desired state is `connected` (and saved settings are usable), it calls
`controller.requestConnect()` again. Safari content scripts also send a
lightweight `brijio_page_active` message on `pageshow`, `focus`, and
`visibilitychange` (when the document becomes visible), giving the background
page another event-driven chance to reconnect. This does not keep the
WebSocket alive while iOS has unloaded extension JavaScript — it only
reconnects when Safari gives the extension runtime another event. Disconnect
remains explicit and durable, so a user who clicked Disconnect will not be
reconnected on wake.

The Chrome extension, running as a persistent (MV3 service-worker) background,
relies on the controller's own reconnect/backoff path for ordinary WebSocket
closes and does not need the desired-state reconnect mechanism.

## Invariants and failure semantics

- **User-controlled activation.** The bridge starts only after an explicit
  popup Connect (or toolbar toggle). There is no auto-connect and no ambient
  publishing of browser state; the relay only sees the browser after the user
  authenticates it and the controller announces presence with capabilities.
- **Reactive, not ambient.** The extension responds to MCP tool requests
  routed through the relay. It does not proactively stream tab state, and
  `tabLister`/page reads run only when a `list_tabs` / `get_page_context` /
  `get_page_content` request arrives.
- **Regular pages only.** `isRegularPageUrl` gates all script injection,
  reads, and actions to `http://`/`https://`; protected pages are rejected
  before injection.
- **Idempotent injection.** Re-injecting `content.js` is safe because the
  content-script entry replaces its previous `onMessage` and `pageshow`
  listeners (ADR 0043), preventing duplicate-listener and version-mismatch
  bugs.
- **In-memory approval.** Approval grants live only in the controller's memory
  and are cleared on disconnect/reload; `approve_session` grants are scoped to
  `{origin, actionType}` for the current connection only (ADR 0048).
- **Unload-tolerant Safari background.** iOS may unload the background page;
  durable state lives in `storage.local` and the background reconnects on wake
  only if the user previously chose Connect (ADR 0050 / 0052).
- **Manual disconnect is sticky.** `requestDisconnect` sets
  `manualDisconnect`, cancels reconnect, and (Safari) stores
  `desiredConnectionState: "disconnected"`, so closes/errors after a manual
  disconnect do not trigger automatic reconnection.

## Extension points

- **New browser actions.** Add the action type to the shared
  `PageActionAdapter` and `handleContentRequest`, wire the platform-specific
  `pageActions` implementation in each background, and add the capability to
  `announcePresence`. Approval gating is a hardcoded local list
  (`getApprovalActionType`); adding a new gated action means extending that
  list and the `ApprovalActionType` union.
- **New adapters.** A new browser capability (e.g. a new `DownloadAdapter`
  behavior) is added by extending the adapter interface in the shared
  controller and implementing it per platform; the controller dispatch logic
  then routes the matching request envelope to the adapter.
- **Approval policy.** ADR 0048 anticipates policy evolution from the
  hardcoded list to configurable local policy and eventually an enterprise
  policy API, kept behind a small `requiresApproval`-style function so the
  execution pipeline does not change.
- **New browser platform.** Because all business logic is in `@brijio/shared`
  behind adapter interfaces, a new browser would only need to provide its own
  background entry, adapter implementations, and manifest, mirroring the
  Chrome/Safari split.
