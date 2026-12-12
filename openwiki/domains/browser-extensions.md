---
type: "Reference"
title: "Browser Extension Domain"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-dacf7bd89f09b6d1db0c5fa2
    resource: repo://clients/extensions/chrome/manifest.json
  - id: openwiki-source-0f5d8a945cabdf67f37b9ad7
    resource: repo://clients/extensions/chrome/src/background.ts
  - id: openwiki-source-46d9f24e40e9fa984f0c4b99
    resource: repo://clients/extensions/chrome/src/content-script-entry.ts
  - id: openwiki-source-fa213a96cd30a09d577d0a92
    resource: repo://clients/extensions/chrome/src/permissions.ts
  - id: openwiki-source-871acb1da002d2f54954dc1f
    resource: repo://clients/extensions/chrome/src/popup-entry.ts
  - id: openwiki-source-beb468a32961295d57274fd5
    resource: repo://clients/extensions/firefox/README.md
  - id: openwiki-source-918a0bd56842e75b089b67a5
    resource: repo://clients/extensions/safari/manifest.json
  - id: openwiki-source-70dd1b5e429044bdf703d26f
    resource: repo://clients/extensions/safari/src/background-entry.ts
  - id: openwiki-source-151988bbc60a918980820e71
    resource: repo://clients/extensions/safari/src/background.ts
  - id: openwiki-source-9ed1e74f8568c62c22029ffe
    resource: repo://clients/extensions/safari/src/content-script-entry.ts
  - id: openwiki-source-ab0e6d4f0bbfa1fdfcb0131a
    resource: repo://clients/extensions/safari/src/manifest.test.ts
  - id: openwiki-source-b1b279dd38a2cf03093a02f6
    resource: repo://clients/extensions/safari/src/permissions.ts
  - id: openwiki-source-52d2d0163e434323941f6855
    resource: repo://clients/extensions/safari/src/popup-entry.ts
  - id: openwiki-source-5524638d57e96598fd8e40d4
    resource: repo://packages/shared/src/background-controller.ts
  - id: openwiki-source-3a2454cb82811a478ce21783
    resource: repo://packages/shared/src/popup-init.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Browser Extension Domain

The browser extension is the user's hand on the wheel. It is the only thing
that connects an AI agent (via the WebSocket relay and the MCP server) to the
browser session the user already controls. This page covers how the Chrome and
Safari adapters are structured, what they share, where they diverge, and how the
user stays in control.

For the larger request path, see [MCP Extension Flow](../architecture/mcp-extension-flow.md)
and the [Architecture Overview](../architecture/overview.md). For trust
boundaries and the no-ambient-behavior rule, see [Security](../security.md).

## The thin-adapter principle

All cross-browser behavior that does not depend on a specific browser API lives
in `packages/shared`. Each extension package owns _only_ the browser-specific
wiring. The centerpiece of this split is `BrijioBackgroundController`
(`packages/shared/src/background-controller.ts`), a dependency-injected
controller that owns the WebSocket lifecycle, reconnect backoff, keepalive,
request routing, and approval gating. It never imports `chrome` or `browser`;
instead it consumes a set of adapter interfaces:

| Adapter interface       | Responsibility                                                                   |
| ----------------------- | -------------------------------------------------------------------------------- |
| `ActionAdapter`         | Badge text, badge background/text color, action title                            |
| `TimersAdapter`         | `setTimeout`/`clearTimeout`/`setInterval`/`clearInterval` (abstracted for tests) |
| `StorageAdapter`        | Read/write `BridgeSettings` from extension storage                               |
| `SetupAdapter`          | Open the setup/popup page when settings are missing                              |
| `PageReaderAdapter`     | `getPageContext` / `getPageContent` on the active tab                            |
| `PageActionAdapter`     | click, writeText, setChecked, selectOptions, submitForm, uploadFile              |
| `PageBatchAdapter`      | Batched page operations                                                          |
| `PageNavigationAdapter` | `navigateToUrl` with active-tab fallback and timeout                             |
| `PageOpenTabAdapter`    | `openTab`                                                                        |
| `PageScreenshotAdapter` | `captureScreenshot` (ADR 0064)                                                   |
| `DownloadAdapter`       | download status, download file, fetch resource                                   |
| `ApprovalAdapter`       | per-action user approval (approve / approve_session / deny)                      |
| `TabListerAdapter`      | list open tabs                                                                   |
| `createWebSocket`       | factory returning a `BrijioSocket` wrapper                                       |

Both `clients/extensions/chrome/src/background.ts` and
`clients/extensions/safari/src/background.ts` build the same
`BrijioBackgroundControllerOptions` object, differing only in how each adapter
is implemented. The shared content-script handler, batch handler, and page
read/action helpers (`sharedReadActiveTabPage`, `sharedPerformActiveTabAction`,
`sharedPerformActiveTabBatch`) live in `packages/shared` and are invoked by both
adapters through an `ActiveTabDeps` struct (`{ tabs, scripting, isRegularPageUrl,
onCatchPermissionCheck? }`).

This is enforced by the repository's `AGENTS.md`: "Browser-specific integration
belongs in `clients/extensions/chrome` and `clients/extensions/safari`; keep
adapters thin and shared behavior shared", and "Consider both Chrome and Safari
for shared browser behavior. Document and test intentional platform
differences."

## User-controlled activation

The extension is **reactive, not ambient**. It connects and authenticates only
after an explicit user action:

- Clicking the browser action. In both Chrome and Safari, the action click
  handler calls `controller.handleActionClicked()`. If settings are missing the
  controller opens the setup page; if already connected it disconnects; otherwise
  it connects.
- Pressing **Connect** in the popup, which sends a `connect` runtime message that
  calls `controller.requestConnect()`.

There is no automatic connection on install and no background surveillance. The
`AGENTS.md` invariants state this directly: "The user explicitly starts and
stops the browser bridge" and "Do not implement silent background surveillance."

### Connection state and badges

The controller tracks a `ConnectionState` of
`disconnected | connecting | reconnecting | connected | error` and surfaces it
two ways:

1. **Action badge** — the `ActionAdapter.setBadgeText` is driven by the
   controller's state transitions, so the toolbar icon reflects connection state
   at a glance.
2. **Popup status** — `controller.getConnectionStatus()` returns
   `{ state, pendingRequests, lastError?, reconnectAttempt? }`, which the popup
   polls and renders through shared `formatStatusText` / `applyStatusUI`
   helpers.

### Reconnect and desired state

Reconnect after an unexpected close uses exponential backoff with jitter
(`INITIAL_RECONNECT_DELAY_MS` 1s, `MAX_RECONNECT_DELAY_MS` 30s, factor 2),
gated on `manualDisconnect` so an explicit disconnect suppresses reconnect.

Safari additionally persists a `desiredConnectionState` in `browser.storage.local`
and calls `reconnectIfDesired()` on background start and on a `brijio_page_active`
content-script message. This compensates for Safari MV2's non-persistent
background, restoring a connection the user previously requested without any
_new_ implicit user action. Chrome's service worker model re-registers the
message listener on startup and relies on the controller's in-memory state.

## Chrome adapter (MV3)

### Manifest

`clients/extensions/chrome/manifest.json` is manifest version 3:

- `background.service_worker` is `background.js`, type `module`.
- `permissions`: `activeTab`, `scripting`, `storage`, `tabs`, `downloads`.
- `host_permissions`: `http://*/*` and `https://*/*` — broad host access.
- `minimum_chrome_version`: `116`.
- No `content_scripts` entries: content scripts are injected on demand via
  `chrome.scripting.executeScript` (see below).

### Permissions: granted at install (ADR 0030)

Per ADR 0030, Chrome grants the broad host permission at install time via
`host_permissions`, so there is **no runtime permission request flow**.
`clients/extensions/chrome/src/permissions.ts` therefore makes
`hasRegularPageAccess()` always return `true`; only `isRegularPageUrl(url)`
(url starts with `http://` or `https://`) gates page eligibility. This is why
the shared read/action helpers can treat page access as a given on Chrome and
only fall back to `onCatchPermissionCheck` on Safari.

### Background wiring

`background.ts` declares a `ChromeApi` interface mirroring the parts of
`chrome.*` it uses (`action`, `runtime`, `storage`, `scripting`, `tabs`, and
optional `downloads`) and builds the controller inline with object-literal
adapters. Notable Chrome specifics:

- **Action**: `chrome.action.setBadgeBackgroundColor`/`setBadgeTextColor` are
  real (Chrome supports colored badges).
- **WebSocket**: `DomWebSocketAdapter` wraps a native `WebSocket` directly.
- **Setup**: `openSetupPage` opens `popup.html` in a new tab.
- **Downloads**: full support — `chrome.downloads.search` for status and
  `chrome.downloads.download` for files. If the `downloads` API is absent it
  reports `capability: 'not_supported'`.
- **Navigation**: `navigateActiveTabToUrl` wraps `chrome.tabs.update` in a
  10s `withTabTimeout` so a hung update still returns a structured result
  (`timeout` error code).
- **Approval**: `createChromeApprovalAdapter` injects `content.js` into the
  active tab via `chrome.scripting.executeScript`, then `tabs.sendMessage` with
  `show_brijio_approval`; the content script returns `approve` / `approve_session`
  / `deny`.

The message listener is registered conditionally:
`background.ts` checks `globalThis.chrome?.runtime?.onMessage?.addListener`
and only registers `createMessageHandler(controller)` when present, so the same
module loads under the test runner without a real `chrome` global.

### Content-script injection

Chrome has no manifest `content_scripts`. `content-script-entry.ts` registers
`chrome.runtime.onMessage` and delegates to shared `handleContentRequest` /
`executeBatch` / `registerPageNavigationListener`. It is injected lazily by the
background through `chrome.scripting.executeScript({ target: { tabId }, files:
['content.js'] })` whenever a page read, action, batch, or approval is needed.
It also renders the approval banner (`show_brijio_approval`) and a tab-indicator
banner (`show_brijio_tab_indicator`).

### Popup

Chrome's popup is fully shared. `popup-entry.ts` imports `initPopup` from
`@brijio/shared`, builds a promise-based `sendMessage` from
`chrome.runtime.sendMessage`, and boots `initPopup(document, sendMessage)`.
`popup.ts` re-exports the shared message creators and parsers.

## Safari adapter (MV2)

### Manifest

`clients/extensions/safari/manifest.json` is manifest version 2:

- `background.scripts: ["background.js"]` with `persistent: false`.
- `browser_action` (not `action`).
- `permissions`: `activeTab`, `scripting`, `storage`, `tabs`, and the host
  pattern `*://*/*` inline (MV2 has no separate `host_permissions`).
- `content_scripts`: statically declares `content.js` matching `http://*/*` and
  `https://*/*`. Safari relies on manifest injection rather than dynamic
  `scripting.executeScript` for the baseline content script.

A manifest test confirms the non-persistent background and that a
`create-platform-manifest.mjs` script generates platform-specific manifests:
**iOS/iPadOS** keeps `persistent: false`; **macOS** sets `persistent: true`
(per ADR 0051), reflecting Safari's platform-specific background persistence.

### Permissions: install-time, no runtime request (ADR 0019)

`clients/extensions/safari/src/permissions.ts` mirrors Chrome: Safari grants the
broad host permission at install, so `hasRegularPageAccess()` and
`requestRegularPageAccess()` always return `true`. Only `isRegularPageUrl`
filters pages. ADR 0019 also drives the other Safari-specific choices below.

### Background wiring

`background.ts` declares a `BrowserApi` interface for the `browser.*` namespace
(`browserAction`, `runtime`, `storage`, `scripting`, `tabs`). Adapters are
implemented as classes:

- **`SafariActionBadge`** — text-only badges. `setBadgeColor` and
  `setBadgeTextColor` are **no-ops** because Safari exposes no badge color API
  (ADR 0019). `setBadgeText` and `setTitle` work.
- **`SafariStorageAdapter`** — `normalizeBridgeSettings(values, 'Safari')` and
  settings persistence, plus explicit websocketUrl getters/setters.
- **`SafariSetupAdapter`** — `openSetupPage` is a no-op; Safari uses the popup
  directly rather than a separate setup page.
- **`SafariPageReaderAdapter`** — wraps `sharedReadActiveTabPage` with
  `ActiveTabDeps` including `onCatchPermissionCheck: hasRegularPageAccess`.
- **`SafariDownloadAdapter`** — `downloadStatus` returns
  `capability: 'not_supported'`; `downloadFile` is fire-and-forget via
  `tabs.create({ url })` returning `status: 'initiated_fire_and_forget'` and
  `downloadId: null`. (Safari has no `browser.downloads` API.) `fetchResource`
  is implemented identically to Chrome (fetch + base64 + SHA-256).
- **`SafariPageNavigationAdapter`** — `navigateToUrl` with the same 10s
  `withTimeout` semantics; treats a `tabs.update` resolving to `undefined` as
  success (Safari accepted the navigation).
- **`SafariWebSocketConnection`** — unlike Chrome's direct wrapper, this holds
  an initially-`undefined` `WebSocket` and exposes a `connect()` method that
  creates it lazily and re-attaches listeners, matching MV2's lifecycle.
- **`tabLister`** — lists all tabs, filtering to `isRegularPageUrl` URLs.

`background-entry.ts` instantiates these, constructs the
`BrijioBackgroundController`, registers
`browser.browserAction.onClicked` → `controller.handleActionClicked()` and
`browser.runtime.onMessage` for `get_settings` / `save_settings` / `connect` /
`disconnect` / `brijio_page_active` / `get_status`, then calls
`reconnectIfDesired()`. The `brijio_page_active` handler triggers
`reconnectIfDesired()` so content-script activity can reawaken a non-persistent
background and resume a user-desired connection.

### Content script

`content-script-entry.ts` is structurally parallel to Chrome's: it registers
`browser.runtime.onMessage`, delegates to the same shared handlers, and renders
the approval and tab-indicator banners. Because Safari declares it statically in
the manifest, the background still re-injects via `scripting.executeScript` for
approval flows to ensure freshness on the active tab.

### Popup

Safari's `popup-entry.ts` uses the same shared `initPopup`. The only difference
is the `sendMessage` wrapper: Safari's `browser.runtime.sendMessage` uses a
**callback** pattern in MV2, so `popup.ts`/`popup-entry.ts` promisify it with a
`new Promise` around the callback (ADR 0031).

## Connection and request flow

```mermaid
sequenceDiagram
    participant U as User
    participant P as Popup
    participant B as Background
    participant C as BrijioBackgroundController
    participant S as WebSocket Relay
    participant CS as Content Script
    participant Tab as Active Tab

    U->>P: Click Connect
    P->>B: connect message
    B->>C: requestConnect()
    C->>C: load BridgeSettings
    C->>S: open WebSocket
    S-->>C: onopen
    C->>S: auth envelope (pairingToken)
    S-->>C: auth success
    C->>S: browser presence announce
    Note over C: badge + status = connected
    S->>C: getPageContext request
    C->>B: pageReader.getPageContext
    B->>Tab: scripting.executeScript content.js
    B->>CS: extract_page_context message
    CS-->>B: page context
    B-->>C: PageReadResult
    C->>S: page context response
```

The sequence above shows the user-initiated connect and a representative page
read; the same backoff/reconnect gating and per-request `pendingRequests`
counting apply to all routed envelopes (actions, batch, navigation, openTab,
downloads, fetchResource, screenshot, listTabs).

## Connection lifecycle

```mermaid
stateDiagram-v2
    [*] --> disconnected
    disconnected --> connecting: user Connect / action click
    connecting --> connected: socket onopen + auth success
    connecting --> error: socket onerror (pre-connect)
    connected --> reconnecting: onclose (not manual)
    reconnecting --> connected: reconnect socket open
    reconnecting --> error: reconnect exhausts or fails
    error --> connecting: requestConnect (user)
    connected --> disconnected: user Disconnect (manualDisconnect)
    disconnected --> [*]
```

The controller distinguishes manual disconnect (`requestDisconnect`) from
unexpected close; only the latter schedules reconnect. Reconnect attempts
increment `reconnectAttempt`, surfaced in the popup status as "Reconnecting
(attempt N)...".

## Approval flow

Actions that touch sensitive state (per `ApprovalActionType`:
`submit_form`, `fetch_resource`, `download_file`) require explicit user approval
before the controller completes them. The `ApprovalAdapter`:

1. `getActiveOrigin()` reads the active tab's URL origin (only for regular
   pages).
2. `requestApproval(request)` injects `content.js` and sends
   `show_brijio_approval` with `{ actionUUID, actionType, origin, timeoutMs }`.
   The content script renders a fixed banner with **Approve**, **Approve
   session**, and **Deny** buttons and returns the decision.
3. `hideApproval(actionUUID)` removes the banner when the action completes or
   times out.

Unrecognized or malformed responses default to **deny**, preserving the
"do not bypass approval checks" invariant. Session grants are tracked in the
controller's `approvalSessionGrants` set and cleared on disconnect.

## Platform differences at a glance

| Concern               | Chrome (MV3)                             | Safari (MV2)                                               |
| --------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| Background            | `service_worker` module                  | non-persistent `scripts` (iOS); persistent on macOS        |
| Namespace             | `chrome.*`                               | `browser.*`                                                |
| Action                | `action` with colored badges             | `browser_action`, text-only badges (color no-op)           |
| Host permission       | `host_permissions` at install (ADR 0030) | inline `*://*/*` at install (ADR 0019)                     |
| Content script        | dynamic `scripting.executeScript` only   | static `content_scripts` + dynamic injection               |
| Downloads             | full `chrome.downloads` API              | not_supported status; fire-and-forget via `tabs.create`    |
| `sendMessage`         | promise-based                            | callback-based, promisified in popup                       |
| Reconnect persistence | in-memory controller state               | `desiredConnectionState` in storage + `reconnectIfDesired` |
| Setup                 | opens `popup.html` tab                   | no-op (uses popup directly)                                |

## Firefox

Firefox support is **planned but unimplemented**. `clients/extensions/firefox/`
contains only a placeholder `README.md` reserving the client boundary. Per that
README and the AGENTS.md ADR workflow, Firefox packaging, permissions, and
user-control behavior must be designed in a **separate ADR before
implementation starts**; it is not a copy of either existing adapter.

## Build, test, and verification

Each extension is its own workspace package built with `esbuild`:

- Chrome (`@brijio/chrome-extension`): bundles `background.ts` as ESM
  (`--format=esm --platform=browser --target=chrome116`), `content-script-entry.ts`
  and `popup-entry.ts` as IIFE, copies `manifest.json`/`popup.html`/icons, and
  runs `scripts/verify-build-output.mjs`. Tests run with `node --import tsx --test`.
- Safari (`@brijio/safari-extension`): analogous build; additionally generates
  platform-specific iOS/macOS manifests via `scripts/create-platform-manifest.mjs`.

Per AGENTS.md, for a change touching this domain run the narrowest applicable
set, e.g. `pnpm --filter @brijio/chrome-extension test` and `... check`, plus
`pnpm --filter @brijio/safari-extension test`/`check`, and for cross-package
changes the full `pnpm test`, `pnpm check`, `pnpm build`. When a protocol or
browser capability changes, check the full path
`shared protocol -> relay -> MCP -> shared controller -> Chrome adapter -> Safari
adapter -> integration tests`.
