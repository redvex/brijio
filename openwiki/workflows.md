---
type: "Reference"
title: "Workflows"
description: "Repo-level development workflows: common pnpm and Make commands, per-package verification, the ADR/TDD change workflow from AGENTS.md, cross-layer change patterns, git/PR conventions, and local dev setup."
tags: ["workflows", "development", "verification", "adr", "cross-layer"]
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
  - id: openwiki-source-b79fbbd921df689b4bbdc82f
    resource: repo://docker-compose.yml
  - id: openwiki-source-a31e56605839ce458ceb1d44
    resource: repo://docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md
  - id: openwiki-source-2b66c8e72b793ad548b86a29
    resource: repo://docs/architecture/decisions/0062-thread-tabid-through-action-stack.md
  - id: openwiki-source-012f2c78e3b1446dfc35803f
    resource: repo://Makefile
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-c83ceec2d47257f066951051
    resource: repo://packages/shared/package.json
  - id: openwiki-source-d18654b1d472f92852f23b2e
    resource: repo://scripts/brijio-token.mjs
  - id: openwiki-source-7164859f3d7c069d9fda8e58
    resource: repo://scripts/dev.mjs
  - id: openwiki-source-fcb9077446e355679e57e130
    resource: repo://scripts/pre-commit
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-475cb24dac2da48673b37928
    resource: repo://servers/websocket/package.json
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Workflows

This page captures the repo-level workflows that matter most when editing Brijio. The authoritative instructions for coding agents live in [AGENTS.md](../AGENTS.md); the commands below are derived from [package.json](../package.json), the [Makefile](../Makefile), the per-package manifests, and the helper scripts under [scripts/](../scripts/).

## Runtime requirements

[package.json](../package.json) declares the supported toolchain. Use the package manifest as the authority for versions and commands, not copied inventories:

- `engines.node`: `>=22.0.0`
- `engines.pnpm`: `>=9.0.0`
- `packageManager`: `pnpm@10.32.1` (the pinned version CI uses)

## Common top-level commands

From [package.json](../package.json), the main scripts are:

- `pnpm build` — `pnpm -r build` across all workspace packages.
- `pnpm test` — `pnpm -r test` across packages, then `node --test scripts/*.test.mjs` for repo-level script tests.
- `pnpm check` — `pnpm -r check` (type-check / validation per package).
- `pnpm lint` — runs `pnpm lint:ts` then `pnpm lint:md`.
  - `lint:ts` — `ts-standard "**/*.ts"` (TypeScript style/format).
  - `lint:md` — `prettier --check "**/*.md"`.
- `pnpm format:md` — `prettier --write "**/*.md"`.
- `pnpm dev` — `node scripts/dev.mjs`, the local multi-server helper (see [Local development](#local-development)).
- `pnpm dev:ws` — `tsx watch servers/websocket/src/index.ts` (WebSocket server only).
- `pnpm dev:mcp` — `tsx watch servers/mcp/src/index.ts` (MCP server only).
- `pnpm precommit` — `scripts/pre-commit`, which runs `pnpm lint` then `pnpm test`.
- `pnpm token` (alias `pnpm brijio`) — prints a generated pairing token via [scripts/brijio-token.mjs](../scripts/brijio-token.mjs).
- `pnpm serve:test-pages` — builds a static site from the repo test pages and serves it with `npx serve`.

The [Makefile](../Makefile) mirrors the core ones (`build`, `check`, `test`, `lint`) and adds Safari/Chrome and clean targets:

- `make safari` — builds the Safari extension (`@brijio/safari-extension`) and converts it into iOS and macOS Xcode projects via `xcrun safari-web-extension-converter`.
- `make chrome` — `pnpm --filter @brijio/chrome-extension build`.
- `make clean` — `pnpm -r clean` plus removal of extension build outputs and `packages/shared/dist`.

## Per-package commands

Each package defines its own `build`, `check`, and `test` (and some add `dev` or `pack`). Use the smallest set that exercises the domain you touched:

| Package                 | Filter                     | Scripts                                   |
| ----------------------- | -------------------------- | ----------------------------------------- |
| Shared protocol & logic | `@brijio/shared`           | build, check, test (`dev` is a stub)      |
| WebSocket relay         | `@brijio/websocket`        | build, check, test, dev                   |
| MCP server              | `@brijio/mcp`              | build, check, test, dev, `prepublishOnly` |
| Chrome extension        | `@brijio/chrome-extension` | build, check, test, `pack` (zip `dist`)   |
| Safari extension        | `@brijio/safari-extension` | build, check, test (`dev` is a stub)      |

## What to run after making changes

Run the smallest verification set that covers the change, then widen only when the change spans layers:

- Shared protocol or page logic: `pnpm --filter @brijio/shared test` and `pnpm --filter @brijio/shared check`.
- Relay/routing changes: `pnpm --filter @brijio/websocket test` and `pnpm --filter @brijio/websocket check`.
- MCP tool or resource changes: `pnpm --filter @brijio/mcp test` and `pnpm --filter @brijio/mcp check`.
- Chrome extension changes: `pnpm --filter @brijio/chrome-extension test` and `pnpm --filter @brijio/chrome-extension check`.
- Safari extension changes: `pnpm --filter @brijio/safari-extension test` and `pnpm --filter @brijio/safari-extension check`.

For cross-package changes, run the workspace-level `pnpm test` and `pnpm check`. Before a PR is ready, match CI exactly:

```sh
pnpm lint
pnpm build
pnpm test
```

The [pre-commit hook](../scripts/pre-commit) runs `pnpm lint` then `pnpm test`, so the CI gate and the local gate check the same thing. Before claiming completion, report exactly what passed and what could not be run.

## Docker validation

Use Docker validation only when container or runtime behavior changes, and derive the current profiles and commands from [docker-compose.yml](../docker-compose.yml). Do not assume a profile exists. The compose file defines three profiles:

- `runtime` — the `brijio` service (WebSocket on 8787, MCP on 8788).
- `legacy-runtime` — the `browserbridge` service, which `extends: brijio`.
- `test` — a `test-page` nginx serving `clients/test-page` on port 8080.

## Change workflow (ADR and TDD)

Classify the change before editing, as [AGENTS.md](../AGENTS.md) requires.

### ADR required

Write an ADR before implementation when a change introduces or alters:

- a product capability or intentional user-visible behavior;
- a cross-package protocol or schema;
- an architectural boundary or ownership decision;
- authentication, authorization, privacy, storage, or a trust boundary;
- browser routing, targeting, or lifecycle semantics;
- a dependency or framework that materially changes the architecture.

Create the ADR as `Proposed`. Before assigning a number, list existing ADRs under `docs/architecture/decisions/` and use the next unused number; never reuse a number. Include Mermaid diagrams when architecture or message flow is relevant. Wait for explicit user approval before implementing — a request to implement a feature does not by itself approve the ADR written for that feature. After approval, mark the ADR `Accepted`; if a decision is replaced, record the superseding/superseded relationship. Do not leave an implemented decision marked `Proposed`.

### ADR usually not required

An ADR is normally unnecessary for a bug fix that restores documented or tested behavior, tests for existing behavior, documentation-only corrections, a behavior-preserving refactor, narrowly scoped tooling or dependency maintenance, or implementation already covered by an accepted ADR. If a supposedly narrow change requires a new design decision, stop and follow the ADR workflow.

### Implementation (TDD)

For behavior changes, use TDD:

1. Write or adjust a test that fails for the expected reason.
2. Implement the smallest change that makes it pass.
3. Refactor only when necessary and keep the test green.
4. Run the relevant verification commands.

For documentation, configuration, or tooling changes where a failing test is not meaningful, validate with the narrowest applicable formatter, linter, build, or direct inspection.

## Ownership and cross-layer changes

[AGENTS.md](../AGENTS.md) assigns ownership by package and requires checking the full path when a protocol or browser capability changes:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

<!-- openwiki: broken internal link [../packages/shared] file "../packages/shared" does not exist. Fix the href or restore the target, then delete this comment. -->

- Shared protocol shapes and browser-agnostic behavior belong in [packages/shared](../packages/shared).

<!-- openwiki: broken internal link [../servers/websocket] file "../servers/websocket" does not exist. Fix the href or restore the target, then delete this comment. -->

- Relay authentication, presence, and routing belong in [servers/websocket](../servers/websocket).

<!-- openwiki: broken internal link [../servers/mcp] file "../servers/mcp" does not exist. Fix the href or restore the target, then delete this comment. -->

- Agent-facing tools, resources, prompts, and skills belong in [servers/mcp](../servers/mcp).

<!-- openwiki: broken internal link [../clients/extensions/chrome] file "../clients/extensions/chrome" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../clients/extensions/safari] file "../clients/extensions/safari" does not exist. Fix the href or restore the target, then delete this comment. -->

- Browser-specific integration belongs in [clients/extensions/chrome](../clients/extensions/chrome) and [clients/extensions/safari](../clients/extensions/safari); keep adapters thin and shared behavior shared.

When changing a protocol or browser capability, check every layer in the path above. Additional rules:

- Keep protocol definitions in `packages/shared`; do not duplicate them.
- Preserve explicit per-call browser and `tabId` targeting. Do not introduce hidden selected-browser or selected-tab session state.
- When `tabId` is optional, preserve the documented active-tab fallback unless an accepted ADR changes it.
- Re-read page context after navigation or a mutation that can invalidate short-lived target IDs.
- When tool behavior changes, update its tests, MCP registration, the relevant skills under `servers/mcp/skills`, the capability matrix, and relevant OpenWiki workflow pages.
- Consider both Chrome and Safari for shared browser behavior. Document and test intentional platform differences.

### Protocol or schema changes

<!-- openwiki: broken internal link [../packages/shared] file "../packages/shared" does not exist. Fix the href or restore the target, then delete this comment. -->

If you change any cross-package message shape, update [packages/shared](../packages/shared) first and then propagate the change through the WebSocket relay, MCP server, and browser adapters. See [Cross-layer changes](#ownership-and-cross-layer-changes) above for the full path.

### Browser-targeting changes

<!-- openwiki: broken internal link [../packages/shared] file "../packages/shared" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../servers/mcp] file "../servers/mcp" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../servers/websocket] file "../servers/websocket" does not exist. Fix the href or restore the target, then delete this comment. -->

Changes to browser/tab routing generally touch [packages/shared](../packages/shared), [servers/mcp](../servers/mcp), [servers/websocket](../servers/websocket), and both extension packages. The canonical pattern is threading `tabId` explicitly through every layer rather than storing hidden selected-tab session state; preserve it unless a new ADR says otherwise. See [Multi-tab Workflow](workflows/multi-tab.md) for the targeting rules and source files. The relevant ADRs are:

- [0060 — Explicit tab listing and selection](../docs/architecture/decisions/0060-explicit-tab-listing-and-selection.md)
- [0062 — Thread tabId through the action stack](../docs/architecture/decisions/0062-thread-tabid-through-action-stack.md)

### Extension UI or manifest changes

Chrome and Safari have different manifest and runtime constraints. Check the package README files and manifests before changing popup behavior, host permissions, or background lifecycle assumptions. The Safari build additionally produces platform-specific manifests and Xcode projects via the [Makefile](../Makefile) `safari` targets and `scripts/create-platform-manifest.mjs`.

### Demo and docs changes

<!-- openwiki: broken internal link [../servers/mcp/demo] file "../servers/mcp/demo" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../clients/test-page] file "../clients/test-page" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../docs/artifacts] file "../docs/artifacts" does not exist. Fix the href or restore the target, then delete this comment. -->

Demo pages and docs artifacts live under [servers/mcp/demo](../servers/mcp/demo), [clients/test-page](../clients/test-page), [docs/artifacts](../docs/artifacts), and [scripts/](../scripts/). They are useful for validating UX and layout assumptions, but they are not the main runtime path. Update documentation per [AGENTS.md](../AGENTS.md):

- Capability or support status: `docs/project/CAPABILITY_MATRIX.md`.
- Architectural decision: `docs/architecture/decisions`.
- Repository navigation or cross-layer workflow: `openwiki`.
- Public setup, commands, or configuration: root or package `README.md`.
- Completed feature or operational explanation: `docs/artifacts`.
- Security boundary or guarantee: `docs/security`.

Keep documentation linked rather than copying large mutable inventories between files.

## Git and pull requests

From [AGENTS.md](../AGENTS.md):

- Preserve unrelated changes and never revert user work.
- Keep changes focused; do not mix cleanup, formatting, dependencies, or documentation rewrites into an unrelated behavior change.
- Use small, atomic commits with meaningful messages. A commit should represent one coherent step (an ADR, tests, implementation, documentation, or tooling).
- Stage files explicitly. Avoid `git add .` and `git add -A` unless the entire working tree has been reviewed and confirmed as PR scope.
- Use a PR title and description that match the actual goal and scope.
- Report verification results and any known limitations in the PR description.

## Local development

`pnpm dev` runs [scripts/dev.mjs](../scripts/dev.mjs), which is more than a single-server helper. It:

1. Creates `.env` from `.env.example` if missing, and classifies the existing env (`placeholders`, `configured`, `incomplete`).
2. Generates a pairing token (`BRIJIO_PAIRING_TOKEN`) and MCP auth token (`MCP_HTTP_AUTH_TOKEN`) when needed, replacing placeholder values and writing them back to `.env`. It also maintains legacy `BROWSERBRIDGE_*` compatibility aliases.
3. Spawns the WebSocket server (`tsx watch servers/websocket/src/index.ts`) and the MCP server (`tsx watch servers/mcp/src/index.ts`) with the merged env, prefixing their output `[ws]` / `[mcp]`.
4. Health-checks both servers against `/health` (15s timeout, 500ms interval) and fails fast if either is not ready.
5. Prints a banner with the WebSocket URL, MCP URL, pairing token, and MCP auth token (tokens are masked unless shown).
6. Restarts a crashed server up to 5 times with 2s backoff, then exits; on `SIGINT`/`SIGTERM` it gracefully shuts down children (SIGTERM, then SIGKILL after 5s).

Use `--yes`/`-y` for non-interactive mode (also active when `CI=true`), which keeps existing configured tokens instead of prompting. For single-server workflows, `pnpm dev:ws` and `pnpm dev:mcp` run each server in watch mode directly.

## Related pages

- [Multi-tab Workflow](workflows/multi-tab.md) — `tabId` targeting for reads, actions, batch, and navigation.
- [Domains](domains.md) — per-domain responsibilities.
- [Runtime and Deployment](operations/runtime-and-deployment.md) — server runtime, env, and deployment.
- [Test Strategy](testing/test-strategy.md) — testing approach.
