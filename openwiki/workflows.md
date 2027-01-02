---
type: "Reference"
title: "Workflows"
description: "Repo-level development workflows: top-level and per-package pnpm commands, the per-domain smallest-verification-set rule, ADR-first and TDD change workflow from AGENTS.md, one-command local runtime, and git/PR conventions."
verified:
  - by: openwiki/0.11.0
    at: 2027-01-02T15:05:36.942Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-5a60d3196588e015ba660b7b
    resource: repo://clients/extensions/chrome/package.json
  - id: openwiki-source-71a0e8f6d491eb3a2c086e5e
    resource: repo://clients/extensions/safari/package.json
  - id: openwiki-source-b79fbbd921df689b4bbdc82f
    resource: repo://docker-compose.yml
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-c83ceec2d47257f066951051
    resource: repo://packages/shared/package.json
  - id: openwiki-source-7164859f3d7c069d9fda8e58
    resource: repo://scripts/dev.mjs
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-475cb24dac2da48673b37928
    resource: repo://servers/websocket/package.json
generated: { by: "openwiki/0.11.0", at: "2027-01-02T15:05:36.942Z" }
---

# Workflows

This page captures the repo-level workflows that matter most when editing
Brijio. It derives commands from the workspace manifests (treat `package.json`
as the authority — do not hardcode mutable command lists) and the change
workflow from [AGENTS.md](../AGENTS.md). For onboarding order, start from
[Quickstart](quickstart.md); for which component owns what, see
[Domains](domains.md).

## Command authority

The root [package.json](../package.json) declares the package manager
(`pnpm@10.32.1`, engines `node>=22.0.0`, `pnpm>=9.0.0`) and the top-level
scripts. Each workspace package's `package.json` declares its own
`build`/`check`/`test`/`dev` scripts. Always read the manifest for the area you
are editing rather than relying on a copied inventory.

### Top-level commands

From [package.json](../package.json):

- `pnpm build` — `pnpm -r build`, build all workspace packages recursively.
- `pnpm check` — `pnpm -r check`, type-check across packages recursively.
- `pnpm test` — `pnpm -r test && node --test scripts/*.test.mjs`, workspace
  tests plus repo-level script tests.
- `pnpm lint` — `pnpm lint:ts && pnpm lint:md`; `lint:ts` runs
  `XDG_CACHE_HOME=.cache ts-standard "**/*.ts"` and `lint:md` runs
  `prettier --check "**/*.md"`.
- `pnpm format:md` — `prettier --write "**/*.md"`.
- `pnpm dev` — `node scripts/dev.mjs`, the one-command local runtime (see
  [Local runtime](#local-runtime)).
- `pnpm dev:ws` — `tsx watch servers/websocket/src/index.ts`, the WebSocket
  server alone in watch mode.
- `pnpm dev:mcp` — `tsx watch servers/mcp/src/index.ts`, the MCP server alone
  in watch mode.
- `pnpm token` (alias `pnpm brijio`) — `node scripts/brijio-token.mjs`,
  generate a pairing/auth token without starting servers.
- `pnpm serve:test-pages` — build the static test-page site and serve it.
- `pnpm precommit` — `scripts/pre-commit`.

### Per-package commands

Workspace packages define their own scripts; the filter names below are the
`pnpm --filter` targets used for per-domain verification:

- [`packages/shared`](../packages/shared/package.json) (`@brijio/shared`):
  `build`, `check`, `dev` (stub), `test`. `build` compiles with `tsc` then
  bundles ESM with `esbuild`; `test` runs `node --import tsx --test src/**/*.test.ts`.
- [`servers/websocket`](../servers/websocket/package.json) (`@brijio/websocket`):
  `build` (`tsc --noEmit`), `check`, `dev` (`tsx watch src/index.ts`), `test`.
- [`servers/mcp`](../servers/mcp/package.json) (`@brijio/mcp`): `build` (`tsup`),
  `check`, `dev`, `test`, `prepublishOnly` (`pnpm build`). Publishes `brijio`
  and `browserbridge` bins.
- [`clients/extensions/chrome`](../clients/extensions/chrome/package.json)
  (`@brijio/chrome-extension`): `build`, `check`, `dev` (stub), `test`, `pack`.
  `build` targets `chrome116` and runs `verify-build-output.mjs`; `pack` zips
  `dist`.
- [`clients/extensions/safari`](../clients/extensions/safari/package.json)
  (`@brijio/safari-extension`): `build`, `check`, `dev` (stub), `test`. `build`
  targets `safari17`, emits `dist-ios`/`dist-macos`, runs
  `create-platform-manifest.mjs` per platform, and verifies output.

## Local runtime

`pnpm dev` runs [`scripts/dev.mjs`](../scripts/dev.mjs), which is the
one-command way to get both servers running locally. It:

1. Creates `.env` from `.env.example` if absent, and classifies an existing
   `.env` as `placeholders`, `configured`, or `incomplete`.
2. Auto-generates tokens when the file is missing, incomplete, or still
   contains placeholders (`replace-with-generated-token` /
   `replace-with-generated-mcp-token`): a pairing token
   (`BRIJIO_PAIRING_TOKEN`) and an MCP auth token (`MCP_HTTP_AUTH_TOKEN`), and
   writes them back into `.env` (preserving comments/order and backfilling the
   legacy `BROWSERBRIDGE_*` compatibility aliases).
3. Spawns both servers with `tsx watch` — the WebSocket server
   (`servers/websocket/src/index.ts`) on port `8787` and the MCP server
   (`servers/mcp/src/index.ts`) on port `8788` — passing the full `.env` to the
   children so host/port/network settings take effect, not just tokens.
4. Polls each server's `/health` endpoint, then prints a banner with the
   WebSocket URL, MCP URL, pairing token, and auth token. `Ctrl+C` triggers a
   graceful shutdown (SIGTERM, then SIGKILL after a grace period). Crashed
   children restart with backoff up to a max attempts limit.

By convention, `pnpm dev` auto-generates tokens; never commit secrets, real
tokens, user data, generated credentials, or user-specific configuration
(such as a customized `.env`). For a token without running servers, use
`pnpm token`.

## Change workflow

Before changing the repository, read [Quickstart](quickstart.md),
then the architecture, workflow, domain, security, or testing page relevant
to the task; inspect the working tree and preserve unrelated user changes;
and read the package manifest and tests for the area being changed. The full
workflow lives in [AGENTS.md](../AGENTS.md).

### Classify the change

Decide whether an ADR is required before editing.

**ADR required** — write the ADR as `Proposed` (with Mermaid diagrams when
architecture or message flow is relevant) and wait for explicit user approval
before implementing, when a change introduces or alters:

- a product capability or intentional user-visible behavior;
- a cross-package protocol or schema;
- an architectural boundary or ownership decision;
- authentication, authorization, privacy, storage, or a trust boundary;
- browser routing, targeting, or lifecycle semantics;
- a dependency or framework that materially changes the architecture.

Before numbering, list existing ADRs and use the next unused number; never
reuse an ADR number. After approval mark it `Accepted`; if superseded, record
the relationship. Do not leave an implemented decision marked `Proposed`. A
request to implement a feature does not by itself approve the ADR written for
it.

**ADR usually not required** for a bug fix that restores documented/tested
behavior, tests for existing behavior, documentation-only corrections,
behavior-preserving refactors, narrowly scoped tooling/dependency maintenance,
or implementation already covered by an accepted ADR. If a supposedly narrow
change nonetheless requires a new design decision, stop and follow the ADR
workflow.

### Implementation (TDD)

For behavior changes, use test-driven development:

1. Write or adjust a test that fails for the expected reason.
2. Implement the smallest change that makes it pass.
3. Refactor only when necessary and keep the test green.
4. Run the relevant verification commands.

For documentation, configuration, or tooling changes where a failing test is
not meaningful, validate with the narrowest applicable formatter, linter,
build, or direct inspection.

## What to run after making changes

Run the smallest verification set that exercises the modified domain, using
the `@brijio/*` filter names:

- Shared protocol or page logic:
  `pnpm --filter @brijio/shared test` and `pnpm --filter @brijio/shared check`.
- Relay/routing changes:
  `pnpm --filter @brijio/websocket test` and `pnpm --filter @brijio/websocket check`.
- MCP tool or resource changes:
  `pnpm --filter @brijio/mcp test` and `pnpm --filter @brijio/mcp check`.
- Chrome extension changes:
  `pnpm --filter @brijio/chrome-extension test` and `pnpm --filter @brijio/chrome-extension check`.
- Safari extension changes:
  `pnpm --filter @brijio/safari-extension test` and `pnpm --filter @brijio/safari-extension check`.

If a change spans several layers, run the workspace-level `pnpm test` and
`pnpm check`. Before a PR is ready, match CI exactly with:

```sh
pnpm lint
pnpm build
pnpm test
```

Use Docker validation only when container or runtime behavior changes, and
derive the current profiles and commands from
[`docker-compose.yml`](../docker-compose.yml) rather than assuming a profile
exists. The compose file defines three profiles: `runtime` (the `brijio`
service), `legacy-runtime` (a `browserbridge` service that extends `brijio`),
and `test` (an `nginx` test-page server). Before claiming completion, report
exactly what passed and what could not be run.

## Change patterns to watch for

### Protocol or schema changes

If you change any cross-package message shape, update `packages/shared` first
and then propagate the change through the full cross-layer path:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

Keep protocol definitions in `packages/shared`; do not duplicate them.
Preserve explicit per-call browser and `tabId` targeting — do not introduce
hidden selected-browser or selected-tab session state. When `tabId` is
optional, preserve the documented active-tab fallback unless an accepted ADR
changes it. Re-read page context after navigation or a mutation that can
invalidate short-lived target IDs. When tool behavior changes, update its
tests, MCP registration, relevant skills under `servers/mcp/skills`, the
capability matrix, and relevant OpenWiki workflow pages. Consider both Chrome
and Safari for shared browser behavior; document and test intentional platform
differences.

### Browser-targeting changes

The repo strongly prefers threading `tabId` explicitly through every layer
rather than storing hidden selected-tab session state. Preserve that pattern
unless a new ADR says otherwise. Changes in this area often require updates
across `packages/shared`, `servers/mcp`, `servers/websocket`, and both
extension packages.

### Extension UI or manifest changes

Chrome and Safari have different manifest and runtime constraints. Check the
package README files before changing popup behavior, host permissions, or
background lifecycle assumptions. The Safari build emits separate
`dist-ios`/`dist-macos` manifests via `create-platform-manifest.mjs`; the
Chrome build targets `chrome116` and zips via `pack`.

### Demo and docs changes

Demo pages and docs artifacts under `servers/mcp/demo`, `clients/test-page`,
`docs/artifacts`, and `scripts/` are useful for validating UX and layout
assumptions, but they are not the main runtime path.

## Git and pull requests

Per [AGENTS.md](../AGENTS.md):

- Preserve unrelated changes and never revert user work.
- Keep changes focused; do not mix cleanup, formatting, dependencies, or
  documentation rewrites into an unrelated behavior change.
- Use small, atomic commits with meaningful messages; a commit should
  represent one coherent step (ADR, tests, implementation, documentation, or
  tooling).
- Stage files explicitly; avoid `git add .` and `git add -A` unless the whole
  working tree has been reviewed and confirmed as PR scope.
- Use a PR title and description that match the actual goal and scope, and
  report verification results and any known limitations in the PR
  description.
