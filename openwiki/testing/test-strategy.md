---
type: Test Strategy
title: Test Strategy
description: How Brijio is tested — the per-package node:test layout, structured-result and fake-adapter conventions, the end-to-end integration harness, repo-level script tests, and what to run per change domain.
tags: [testing, test-strategy, integration-tests, unit-tests, tdd, node-test]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5a60d3196588e015ba660b7b
    resource: repo://clients/extensions/chrome/package.json
  - id: openwiki-source-71a0e8f6d491eb3a2c086e5e
    resource: repo://clients/extensions/safari/package.json
  - id: openwiki-source-2d2ad72255d67982e7f7cdd4
    resource: repo://docs/architecture/decisions/0034-integration-test-harness.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-c83ceec2d47257f066951051
    resource: repo://packages/shared/package.json
  - id: openwiki-source-5dc53cc4a67596ec1c70a8e2
    resource: repo://packages/shared/src/background-controller.test.ts
  - id: openwiki-source-a45f9ce10ca00a4fe1bb0a5a
    resource: repo://packages/shared/src/page-reader.test.ts
  - id: openwiki-source-47829117d4de7af6d4650069
    resource: repo://packages/shared/src/protocol.test.ts
  - id: openwiki-source-0e4f52f025d9f9d2f378b6de
    resource: repo://scripts/dev.test.mjs
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-241af4ebfa670c22ce047622
    resource: repo://servers/mcp/src/index.test.ts
  - id: openwiki-source-67381b0746c338c894e94515
    resource: repo://servers/mcp/src/integration.test.ts
  - id: openwiki-source-25c995206683788914e5f0b8
    resource: repo://servers/mcp/src/protocol.test.ts
  - id: openwiki-source-475cb24dac2da48673b37928
    resource: repo://servers/websocket/package.json
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Test Strategy

Brijio is tested as a set of co-located `*.test.ts` files inside each workspace package, run through Node's built-in test runner, plus a repo-level layer of `*.test.mjs` script tests. There is no single monolithic test suite; instead each package owns its own tests and the root orchestrates them. The most important cross-cutting asset is the integration harness (ADR 0034) that wires a real WebSocket relay server to a real MCP HTTP server and drives the full MCP → relay → extension path end to end.

## Test runner and per-package layout

Every package defines a `test` script that runs `node --import tsx --test` over its co-located test files. The shared package, the WebSocket server, and the MCP server all use `node --import tsx --test src/**/*.test.ts`; the Chrome and Safari extensions use the same runner with their own `src/**/*.test.ts` glob. The root `package.json` ties these together with `pnpm -r test && node --test scripts/*.test.mjs`, so a top-level `pnpm test` runs every workspace package's tests and then the repo scripts. See [Workflows](../workflows.md) for the full command list.

Tests are grouped by domain and live next to the code they exercise:

- **`packages/shared`** — the browser-agnostic core. Co-located tests include `protocol.test.ts`, `background-controller.test.ts`, `content-handler.test.ts`, `page-context.test.ts`, `page-reader.test.ts`, `batch-handler.test.ts`, `popup-init.test.ts`, plus smaller suites for bridge settings, content helpers, page content, popup messages/parsers, timers, and logger. These cover protocol envelope construction/parse round-trips and the background controller lifecycle (auth, presence, action routing, approval gating).
- **`servers/websocket`** — `server.test.ts` exercises the relay: `/health`, authenticated routing, presence registration, and disconnection semantics using raw `ws` clients against a real `createWebSocketServer()` on port 0.
- **`servers/mcp`** — `index.test.ts` (MCP HTTP server via the real MCP SDK client + `StreamableHTTPClientTransport` against a stubbed `WebSocketServer`), `websocket-client.test.ts` (the WS client that forwards tool requests), `protocol.test.ts` (envelope helpers), per-tool suites (`browser-list-tool.test.ts`, `click-element-tool.test.ts`, `fill-input-tool.test.ts`, `form-action-tools.test.ts`, `navigate-to-url-tool.test.ts`, `page-reading-tool.test.ts`, `batch-tool.test.ts`, `list-tabs-tool.test.ts`), `integration.test.ts` (the full-stack harness), plus `skills.test.ts`, `print-config.test.ts`, `daemon.test.ts`, `doctor.test.ts`, `network.test.ts`, `startup-banner.test.ts`, and `http-server.test.ts`.
- **`clients/extensions/chrome`** — `background.test.ts`, `content.test.ts`, `popup.test.ts` (via `popup-entry.test.ts`), `permissions.test.ts`. The Chrome package has no separate manifest test because its manifest is static.
- **`clients/extensions/safari`** — `background.test.ts`, `background-entry.test.ts`, `content-script-entry.test.ts`, `popup.test.ts`, `permissions.test.ts`, and `manifest.test.ts`.

## Test conventions

### Structured result assertions

Tool responses and relay results are JSON envelopes with an explicit `ok` boolean and either `data` or an `error.code`. Tests parse the tool result text and assert on this shape directly rather than matching free-form strings. For example, the integration harness asserts `parsed.ok === true` plus specific `parsed.data.*` fields for success, and `parsed.ok === false` plus `parsed.error.code` for failures (`browser_unavailable`, `unsupported_scheme`). The MCP `index.test.ts` asserts the same structure for unauthenticated requests (`{ ok: false, error: { code: 'unauthorized', ... } }`).

### Fake adapters

Pure logic is tested with in-memory fakes that implement the shared adapter interfaces, so the background controller can be exercised without a real browser, WebSocket, or storage backend. `background-controller.test.ts` builds a harness from fakes — `FakeStorageAdapter`, `FakeSetupAdapter`, `FakeActionAdapter`, `FakePageReaderAdapter`, `FakePageActionAdapter`, `FakePageBatchAdapter`, `FakePageNavigationAdapter`, `FakeDownloadAdapter`, `FakeTabListerAdapter`, `FakeApprovalAdapter`, and a `FakeSocketFactory` with `FakeTimersAdapter` — and wires them into `BrijioBackgroundController`. The fakes record sent messages and queued requests, letting tests assert exact emitted envelopes and approval decisions deterministically. `page-reader.test.ts` similarly builds an `ActiveTabDeps` fake via `makeDeps()` to test `readActiveTabPage`, `performActiveTabAction`, and `performActiveTabBatch` in isolation.

### Envelope parse/construct round-trips

Protocol tests verify that every envelope produced by a `create*Envelope` helper round-trips through `parseBrijioEnvelope` (shared) or the corresponding `parse*Envelope` (MCP) back to an equal structure, using `assert.deepEqual`. The shared `protocol.test.ts` covers auth, presence, tab-list, page-context, page-content, action-result, navigate, open-tab, screenshot, and batch envelopes; the MCP `protocol.test.ts` mirrors this for the agent-facing request/response helpers and includes `unsupportedSchemeResponse` and router-error parsing.

### Timeout and failure-path coverage

Failure paths are first-class. The WebSocket server tests cover `auth_required` rejection before authentication and removal of disconnected extensions from `getStatus`. The WS client tests use short `timeoutMs` values (e.g. `100`) and assert ordered payload sequences (`['auth', 'get_page_context']`). The integration harness covers `browser_unavailable` when no extension is connected, `unsupported_scheme` for non-http(s) URLs (rejected without reaching the extension), and authenticated-vs-unauthenticated request handling. Tests settle the event loop with minimal delays (`setTimeout(resolve, 10)` or `50`) after presence registration so presence propagation is deterministic.

## Integration test harness

ADR 0034 (`docs/architecture/decisions/0034-integration-test-harness.md`) records the decision to add a full-stack integration test that exercises every real layer rather than mocking the WebSocket relay. Before this, `index.test.ts` came close — it used the real MCP SDK client over `StreamableHTTPClientTransport` but stubbed the WebSocket layer with a raw `WebSocketServer`. The harness closes that gap.

`servers/mcp/src/integration.test.ts` implements the harness. `startIntegration()` brings up:

1. a real `createWebSocketServer()` on port 0 with a known pairing token;
2. a real `startBrijioMcpHttpServer()` pointed at that WS server's URL;
3. a mock browser extension connected via a raw `ws` WebSocket that authenticates, answers `browser_presence_request` with an `browser_presence_announce` (declaring capabilities), and then responds to forwarded requests with fixture data.

A real MCP SDK `Client` over `StreamableHTTPClientTransport` then issues tool calls. The test verifies end-to-end responses for `list_browsers`, `read_current_page`, `click_element`, `fill_input`, `fill_editable`, `set_checked`, `select_options`, `submit_form`, `navigate_to_url`, and a fill → submit form lifecycle round-trip. Error flows assert structured error codes: `browser_unavailable` when no extension is connected (for both `read_current_page` and `navigate_to_url`), `unsupported_scheme` for an `ftp://` URL (rejected before reaching the extension), and `401` for unauthenticated MCP requests. The WS server answers `list_browsers` itself from presence data rather than forwarding to the extension, which the harness accounts for. Each test tears down both the MCP runtime and the WS server in `afterEach`.

The trade-off, called out in the ADR, is that integration tests are slower than unit tests because they use real TCP listeners and event-loop settling, and the mock extension responses must stay in sync with real extension behavior. The mitigations are to keep integration tests focused on critical paths (unit tests cover edge cases), reuse shared fixture helpers, and use minimal settling delays. The ADR also specified a Docker `test` profile to validate container builds and clean-environment test runs. This harness connects the [MCP extension flow](../architecture/mcp-extension-flow.md) and the [browser adapter pipeline](../architecture/browser-adapter-pipeline.md) end to end.

## Repo-level script tests

The root test command also runs `node --test scripts/*.test.mjs`. These test the repository's own tooling and demo layouts rather than runtime code:

- `dev.test.mjs` — the `scripts/dev.mjs` helper (env classification, config generation, env read/write, health check, banner, arg parsing).
- `brijio-token.test.mjs` — the pairing-token generation script.
- `tooling.test.mjs` — repo tooling checks.
- `release-workflow.test.mjs` — the release process.
- Demo layout tests — `demo-shared-layout.test.mjs`, `demo-single-flow-layout.test.mjs`, `mobile-demo-layout.test.mjs`, `navigation-layout.test.mjs`, `parse-download-layout.test.mjs`, `read-respond-layout.test.mjs`, `marketing-site.test.mjs` — validate the demo and marketing page layouts under `servers/mcp/demo` and `clients/test-page`.

## TDD expectation

`AGENTS.md` mandates test-driven development for behavior changes: write or adjust a test that fails for the expected reason first, then implement the smallest change that makes it pass, and refactor only when necessary while keeping the test green. After implementation, run the relevant verification commands. For documentation, configuration, or tooling changes where a failing test is not meaningful, validate with the narrowest applicable formatter, linter, build, or direct inspection instead. The same file requires writing an ADR before implementing a behavior change that introduces or alters a product capability, cross-package protocol, architectural boundary, authentication/authorization/trust boundary, or browser routing semantics — and notes that an ADR is usually not required for bug fixes, tests for existing behavior, documentation corrections, or behavior-preserving refactors.

## What to run per change domain

`AGENTS.md`'s Verification section prescribes the smallest verification set that covers the change; cross-reference the command list in [Workflows](../workflows.md). Each domain pair runs that package's tests plus its type-check/validation pass:

- **shared protocol or page logic** — `pnpm --filter @brijio/shared test` and `pnpm --filter @brijio/shared check`.
- **relay/routing changes** — `pnpm --filter @brijio/websocket test` and `pnpm --filter @brijio/websocket check`.
- **MCP tool or resource changes** — `pnpm --filter @brijio/mcp test` and `pnpm --filter @brijio/mcp check`.
- **Chrome extension changes** — `pnpm --filter @brijio/chrome-extension test` and `pnpm --filter @brijio/chrome-extension check`.
- **Safari extension changes** — `pnpm --filter @brijio/safari-extension test` and `pnpm --filter @brijio/safari-extension check`.

When a change spans several layers, run the workspace-level `pnpm test` (workspace tests plus repo scripts) or `pnpm check` when practical. Before opening a PR, run the full gate: `pnpm lint && pnpm build && pnpm test`.
