---
type: "Reference"
title: "Development Workflows"
description: "Repo-level development workflows: common pnpm commands, per-package verification, protocol/browser-targeting change patterns, ADR and TDD conventions, integration test harness, and documentation update rules."
tags: ["workflows", "verification", "adr", "tdd", "integration-tests", "pnpm"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-2d2ad72255d67982e7f7cdd4
    resource: repo://docs/architecture/decisions/0034-integration-test-harness.md
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-012f2c78e3b1446dfc35803f
    resource: repo://Makefile
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-7164859f3d7c069d9fda8e58
    resource: repo://scripts/dev.mjs
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-6c2f9bc7e6e794893feef9dc
    resource: repo://servers/mcp/src/daemon.test.ts
  - id: openwiki-source-67381b0746c338c894e94515
    resource: repo://servers/mcp/src/integration.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Development Workflows

This page captures the repo-level workflows that matter most when editing Brijio. It is the operational companion to the [Quickstart](quickstart.md) and to the [Domains](domains.md) and [Operations](operations.md) references; for protocol-level detail see the [architecture flow](architecture/mcp-extension-flow.md) and the [multi-tab workflow](workflows/multi-tab.md).

## Common commands

The top-level `package.json` defines the workspace-wide entry points. All workspace packages are pnpm workspace packages, so per-package commands are run with `pnpm --filter`.

- `pnpm build` — recursively build all workspace packages (`pnpm -r build`).
- `pnpm test` — run per-package tests (`pnpm -r test`) plus the repo-level `scripts/*.test.mjs` suite via `node --test`.
- `pnpm check` — recursively type-check across packages (`pnpm -r check`, i.e. `tsc --noEmit` per package).
- `pnpm lint` — `pnpm lint:ts && pnpm lint:md`: TypeScript linting via `ts-standard` and Markdown formatting checks via `prettier`.
- `pnpm format:md` — rewrite Markdown in place with `prettier`.
- `pnpm dev` — `node scripts/dev.mjs`, the local one-command helper that generates pairing/auth tokens, writes `.env`, and starts the WebSocket and MCP servers (see [Operations](operations.md)).
- `pnpm dev:ws` — `tsx watch servers/websocket/src/index.ts`, the WebSocket relay in watch mode.
- `pnpm dev:mcp` — `tsx watch servers/mcp/src/index.ts`, the MCP HTTP server in watch mode.
- `pnpm token` / `pnpm brijio` — generate a pairing/auth token (`node scripts/brijio-token.mjs`).
- `pnpm precommit` — run the repository pre-commit hook (`scripts/pre-commit`).
- `pnpm serve:test-pages` — build and serve the demo/test pages site.

The `Makefile` mirrors the core commands (`make build`, `make check`, `make test`, `make lint`, `make clean`) and adds Safari/Chrome packaging targets (e.g. `make safari`, `make safari-extension-build`, `make chrome`) that wrap `xcrun safari-web-extension-converter` and the extension build steps.

## Per-package verification

Run the smallest verification set that exercises the modified domain. Each package owns its own `build`, `check`, and `test` scripts; per-package unit tests use `node:test` (imported from `node:test`), run via `node --import tsx --test`.

- `@brijio/shared` (`packages/shared`): `pnpm --filter @brijio/shared test` and `pnpm --filter @brijio/shared check`.
- `@brijio/websocket` (`servers/websocket`): `pnpm --filter @brijio/websocket test` and `pnpm --filter @brijio/websocket check`.
- `@brijio/mcp` (`servers/mcp`): `pnpm --filter @brijio/mcp test` and `pnpm --filter @brijio/mcp check`.
- `@brijio/chrome-extension` (`clients/extensions/chrome`): `pnpm --filter @brijio/chrome-extension test` and `pnpm --filter @brijio/chrome-extension check`.
- `@brijio/safari-extension` (`clients/extensions/safari`): `pnpm --filter @brijio/safari-extension test` and `pnpm --filter @brijio/safari-extension check`.

For cross-package changes, run the workspace-level `pnpm test` and `pnpm check` when practical. Before a PR is ready, match CI with:

```sh
pnpm lint
pnpm build
pnpm test
```

Use Docker validation only when container or runtime behavior changes, and derive the current profiles and commands from `docker-compose.yml` rather than assuming a profile exists.

## Change classification and the ADR workflow

Classify a change before editing. Brijio requires an **ADR** before implementing when a change introduces or alters:

- a product capability or intentional user-visible behavior;
- a cross-package protocol or schema;
- an architectural boundary or ownership decision;
- authentication, authorization, privacy, storage, or a trust boundary;
- browser routing, targeting, or lifecycle semantics;
- a dependency or framework that materially changes the architecture.

The ADR lifecycle from `AGENTS.md`:

1. Create the ADR as `Proposed` in `docs/architecture/decisions/`.
2. Include Mermaid diagrams when architecture or message flow is relevant.
3. Before assigning a number, list existing ADRs and use the next unused number. Never reuse an ADR number.
4. Wait for explicit user approval before implementing. A request to implement a feature does not by itself approve the ADR written for it.
5. After approval, mark the ADR `Accepted`. Do not leave an implemented decision marked `Proposed`.
6. If a decision is replaced, record its superseding/superseded relationship explicitly.

An ADR is usually **not** required for a bug fix that restores documented or tested behavior, tests for existing behavior, documentation-only corrections, a behavior-preserving refactor, narrowly scoped tooling or dependency maintenance, or implementation already covered by an accepted ADR. If a supposedly narrow change requires a new design decision, stop and follow the ADR workflow.

## TDD for behavior changes

For behavior changes, follow test-driven development:

1. Write or adjust a test that fails for the expected reason.
2. Implement the smallest change that makes it pass.
3. Refactor only when necessary and keep the test green.
4. Run the relevant verification commands (the per-package set above).

For documentation, configuration, or tooling changes where a failing test is not meaningful, validate with the narrowest applicable formatter, linter, build, or direct inspection.

## Change patterns to watch for

### Protocol or schema changes

Protocol definitions live in `packages/shared` and must not be duplicated. Any change to a cross-package message shape starts in `packages/shared` and then propagates through the relay, MCP server, and browser adapters. The full path to check is:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

### Browser-targeting changes

Multi-tab behavior threads an explicit `tabId` through every layer rather than storing hidden selected-tab session state; this is enforced by ADR 0060 (`explicit-tab-listing-and-selection`) and ADR 0062 (`thread-tabid-through-action-stack`). Changes in this area typically span `packages/shared`, `servers/mcp`, `servers/websocket`, and both extension packages. Preserve explicit per-call browser and `tabId` targeting; when `tabId` is optional, preserve the documented active-tab fallback unless an accepted ADR changes it. Re-read page context after navigation or any mutation that can invalidate short-lived target IDs. See the [multi-tab workflow](workflows/multi-tab.md) before changing tab-aware tools or skills.

### Extension UI or manifest changes

Chrome and Safari have different manifest and runtime constraints (e.g. Safari iOS non-persistent background, ADR 0050). Check the package `README.md` files and the Safari build targets in the `Makefile` before changing popup behavior, host permissions, or background lifecycle assumptions. Keep extension adapters thin and keep shared behavior in `packages/shared`; consider and test intentional platform differences.

### Demo and docs changes

The repository contains demo pages and docs artifacts (e.g. under `servers/mcp/demo`, `clients/test-page`, `docs/artifacts`, and `scripts/`). These are useful for validating UX and layout assumptions, but they are not the main runtime path.

## Integration test harness

Per ADR 0034, `servers/mcp/src/integration.test.ts` is a full-stack integration test that exercises every layer together, complementing the per-package unit tests:

1. Start a real `createWebSocketServer()` from `@brijio/websocket/server` (port 0, known pairing token).
2. Start a real `startBrowserBridgeMcpHttpServer()` pointed at that WS server.
3. Connect a mock browser extension over a real `ws` WebSocket: authenticate, announce presence, and answer forwarded requests with fixture responses.
4. Make real MCP tool calls via the MCP SDK `Client` + `StreamableHTTPClientTransport` over HTTP → MCP server → WS client → WS server → extension.
5. Assert end-to-end responses and error codes.

The suite covers `list_browsers`, `read_current_page`, `click_element`, `fill_input`, `fill_editable`, `set_checked`, `select_options`, `submit_form`, and `navigate_to_url`, plus error flows such as `browser_unavailable` (no extension connected) and `unsupported_scheme` (validated before hitting the extension). It also exercises the fill-and-submit form lifecycle with `formId` tracking. The mock extension's presence announce lists the capabilities the extension claims to support, and a `handleExtensionRequest` helper returns fixture `page_context_response`, `page_content_response`, `navigate_to_url_response`, and `action_result` messages.

Integration tests are slower than unit tests (real TCP listeners, event-loop settling) and stay focused on critical paths; unit tests cover edge cases. The per-package unit tests and the integration test all use `node:test`.

## Documentation update rules

Update documentation according to what changed, and keep it linked rather than copying large mutable inventories between files:

- Capability or support status → `docs/project/CAPABILITY_MATRIX.md`.
- Architectural decision → a record in `docs/architecture/decisions`.
- Cross-layer workflow or repository navigation → `openwiki`.
- Public setup, commands, or configuration → root or package `README.md`.
- Completed feature or operational explanation → `docs/artifacts`.
- Security boundary or guarantee → `docs/security`.

When tool behavior changes, also update its tests, MCP registration, relevant skills under `servers/mcp/skills`, the capability matrix, and relevant OpenWiki workflow pages.

## Git and pull requests

Keep changes focused and atomic; do not mix cleanup, formatting, dependency, or documentation rewrites into an unrelated behavior change. Stage files explicitly and avoid `git add .`/`git add -A` unless the whole working tree has been reviewed as PR scope. Each commit should represent one coherent step (an ADR, tests, implementation, documentation, or tooling). Report verification results and any known limitations in the PR description.
