---
type: "Reference"
title: "Development Workflow"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-0baec618f95cbf97dd8ca7f9
    resource: repo://docs/architecture/decisions/0029-one-command-startup.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-7164859f3d7c069d9fda8e58
    resource: repo://scripts/dev.mjs
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Development Workflow

This page describes how to make changes in the Brijio monorepo: the commands that build, test, and check the workspace, the per-package verification sets, the architecture-decision-record (ADR) workflow and its trigger criteria, the test-driven development (TDD) loop for behavior changes, and the cross-layer path a protocol or browser-capability change must follow. The authoritative source for these rules is [`AGENTS.md`](../../AGENTS.md); package manifests ([`package.json`](../../package.json) and the workspace package manifests) are the authority for available commands and runtime versions.

## Repository layout and ownership

Brijio is a pnpm monorepo. [`pnpm-workspace.yaml`](../../pnpm-workspace.yaml) declares three package groups — `packages/*`, `servers/*`, and `clients/extensions/*`. Each runtime concern owns its own package, and [`AGENTS.md`](../../AGENTS.md) fixes the ownership boundaries so that protocol definitions are never duplicated:

- **`packages/shared`** — shared protocol shapes and browser-agnostic behavior. Cross-package TypeScript types, message schemas, and browser-agnostic logic live here; protocol definitions must not be duplicated elsewhere.
- **`servers/websocket`** — relay authentication, presence, and routing (the WebSocket session router).
- **`servers/mcp`** — the agent-facing MCP surface: tools, resources, prompts, and skills.
- **`clients/extensions/chrome` and `clients/extensions/safari`** — browser-specific integration. Adapters are kept thin, with shared behavior kept in `packages/shared`; both Chrome and Safari must be considered for shared browser behavior, and intentional platform differences must be documented and tested.

See [Architecture Overview](../architecture/overview.md) for how these layers fit together at runtime, and the domain pages ([Browser Extensions](../domains/browser-extensions.md), [MCP Server](../domains/mcp-server.md)) and [Daemon and Config](../operations/daemon-and-config.md) for component detail.

## Common pnpm commands

The root [`package.json`](../../package.json) defines the top-level scripts. Most of them fan out across the workspace with `pnpm -r`:

| Command        | What it does                                                                                                                                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `pnpm build`   | `pnpm -r build` — builds every workspace package.                                                                                                                                                                                    |
| `pnpm test`    | `pnpm -r test && node --test scripts/*.test.mjs` — runs every package's test suite plus the root-level `scripts/*.test.mjs` tests.                                                                                                   |
| `pnpm check`   | `pnpm -r check` — runs each package's TypeScript `check` script (typically `tsc --noEmit`).                                                                                                                                          |
| `pnpm lint`    | `pnpm lint:ts && pnpm lint:md` — `ts-standard` over all `*.ts` files plus `prettier --check` over all Markdown.                                                                                                                      |
| `pnpm dev`     | `node scripts/dev.mjs` — the one-command orchestrator that configures `.env`, spawns the WebSocket and MCP servers, health-checks them, and supervises them (see [Local development orchestrator](#local-development-orchestrator)). |
| `pnpm dev:ws`  | `tsx watch servers/websocket/src/index.ts` — runs only the WebSocket relay with watch reload.                                                                                                                                        |
| `pnpm dev:mcp` | `tsx watch servers/mcp/src/index.ts` — runs only the MCP server with watch reload.                                                                                                                                                   |

Additional root scripts include `pnpm format:md` (Prettier write), `pnpm lint:ts`/`pnpm lint:md` (the two lint halves run separately), `pnpm precommit` (runs `scripts/pre-commit`), `pnpm serve:test-pages` (builds and serves the test-pages site), and `pnpm token`/`pnpm brijio` (generate a pairing/auth token via `scripts/brijio-token.mjs`). The Makefile mirrors `build`/`check`/`test`/`lint` and adds Safari Xcode conversion and `make chrome`/`make safari` build targets, but the pnpm scripts remain the authority for routine development.

### Local development orchestrator

`pnpm dev` is more than a process launcher. `scripts/dev.mjs` is a Node.js orchestrator (introduced by ADR 0029) that owns the full local startup lifecycle so a fresh clone needs zero manual configuration:

1. **Configure `.env`** — if no `.env` exists it is created from `.env.example`; pairing and MCP auth tokens are generated automatically. If `.env` already holds real tokens they are preserved (or regenerated on interactive confirmation). Placeholder tokens are detected and replaced. Legacy `BROWSERBRIDGE_*` env keys are mirrored to the current `BRIJIO_*` keys via `withCompatibilityAliases`.
2. **Spawn servers** — the WebSocket relay (`tsx watch servers/websocket/src/index.ts`) and the MCP server (`tsx watch servers/mcp/src/index.ts`) are spawned as child processes with the resolved `.env` injected, with each server's output prefixed `[ws]` / `[mcp]`.
3. **Health-check readiness** — before printing a ready banner, the orchestrator polls `GET /health` on both servers (default ports `8787` for WebSocket and `8788` for MCP) with a 15s timeout. The banner prints the WebSocket URL, MCP URL, pairing token, and MCP auth token, and instructs you to connect the extension with the pairing token and configure the MCP client with the URL and auth token.
4. **Supervise** — if a child exits unexpectedly the orchestrator restarts it with a 2s backoff, up to `MAX_RESTART_ATTEMPTS` (5) attempts before giving up.
5. **Shut down gracefully** — `SIGINT`/`SIGTERM` (e.g. Ctrl+C) propagates `SIGTERM` to all children, with a 5s grace window before `SIGKILL`; if all children exit early the process exits immediately.

`--yes`/`-y` (or `CI=true`) forces non-interactive mode, keeping existing tokens and accepting defaults. The health endpoints themselves are enriched per ADR 0033 (version, uptime, and connection state). See [Daemon and Config](../operations/daemon-and-config.md) for the runtime configuration that `pnpm dev` produces.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->

```text
flowchart TD
    A["pnpm dev<br/>scripts/dev.mjs"] --> B{"`.env` exists?"}
    B -- no --> C["Create from `.env.example`<br/>generate pairing + MCP tokens"]
    B -- placeholders --> D["Replace placeholder tokens"]
    B -- configured --> E{"Re-generate?<br/>(interactive)"}
    E -- no --> F["Keep existing tokens"]
    E -- yes --> G["Generate new tokens"]
    C --> H
    D --> H
    F --> H
    G --> H
    H["Apply BRIJIO/BROWSERBRIDGE<br/>compatibility aliases"] --> I["Spawn [ws] + [mcp]<br/>tsx watch children"]
    I --> J["Poll GET /health<br/>on :8787 and :8788"]
    J -->|both ready| K["Print ready banner<br/>with tokens + URLs"]
    J -->|fail| L["Shutdown + exit 1"]
    K --> M["Supervise: restart on crash<br/>with backoff (≤5)"]
    M --> N["SIGINT/SIGTERM<br/>graceful shutdown"]
```

## Per-package verification

Run the smallest verification set that covers the change. [`AGENTS.md`](../../AGENTS.md) defines a `test` and `check` pair per package, invoked through `pnpm --filter`:

- **Shared** — `pnpm --filter @brijio/shared test` and `pnpm --filter @brijio/shared check`.
- **WebSocket relay** — `pnpm --filter @brijio/websocket test` and `pnpm --filter @brijio/websocket check`.
- **MCP server** — `pnpm --filter @brijio/mcp test` and `pnpm --filter @brijio/mcp check`.
- **Chrome extension** — `pnpm --filter @brijio/chrome-extension test` and `pnpm --filter @brijio/chrome-extension check`.
- **Safari extension** — `pnpm --filter @brijio/safari-extension test` and `pnpm --filter @brijio/safari-extension check`.

For **cross-package changes**, run `pnpm test` and `pnpm check` to cover the whole workspace. Before a PR is ready, match CI with:

```sh
pnpm lint
pnpm build
pnpm test
```

Each package's `test` script runs Node's built-in test runner against its `src/**/*.test.ts` files under `tsx` (e.g. `node --import tsx --test src/**/*.test.ts`), and `check` runs `tsc --noEmit`. Docker validation should be used only when container or runtime behavior changes; derive the current profiles and commands from `docker-compose.yml` rather than assuming a profile exists. Before claiming completion, report exactly what passed and what could not be run.

## Classify the change before editing

[`AGENTS.md`](../../AGENTS.md) requires classifying a change before implementing it, because the classification decides whether an ADR is required and which verification applies.

### ADR required

Write an ADR **before** implementation when a change introduces or alters:

- a product capability or intentional user-visible behavior;
- a cross-package protocol or schema;
- an architectural boundary or ownership decision;
- authentication, authorization, privacy, storage, or a trust boundary;
- browser routing, targeting, or lifecycle semantics;
- a dependency or framework that materially changes the architecture.

ADR rules:

- Create the ADR as **`Proposed`**, include **Mermaid diagrams** when architecture or message flow is relevant, and **wait for explicit user approval** before implementing it. A request to implement a feature does not by itself approve the ADR written for that feature.
- Before assigning a number, list existing ADRs and use the **next unused number**. **Never reuse an ADR number** (note that the `decisions/` directory already contains duplicated numbers from historical collisions, e.g. two `0036`, two `0037`, two `0038` — pick a genuinely free number rather than reusing one).
- After approval, mark the ADR **`Accepted`**. If a decision is replaced, record its superseding/superseded relationship. Do not leave an implemented decision marked `Proposed`.

### ADR usually not required

An ADR is normally unnecessary for:

- a bug fix that restores documented or tested behavior;
- tests for existing behavior;
- documentation-only corrections;
- a behavior-preserving refactor;
- narrowly scoped tooling or dependency maintenance;
- implementation already covered by an accepted ADR.

If a supposedly narrow change turns out to require a new design decision, stop and follow the ADR workflow.

## TDD for behavior changes

For behavior changes, use test-driven development:

1. **Write or adjust a failing test** that fails for the expected reason.
2. **Implement the smallest change** that makes it pass.
3. **Refactor only when necessary**, keeping the test green.
4. **Run the relevant verification** (the per-package `test`/`check` pair above, or `pnpm test`/`pnpm check` for cross-package changes).

For documentation, configuration, or tooling changes where a failing test is not meaningful, validate with the narrowest applicable formatter, linter, build, or direct inspection instead.

## Cross-layer change pattern

When changing a protocol or browser capability, check the full path it traverses. [`AGENTS.md`](../../AGENTS.md) fixes this path:

```text
shared protocol -> WebSocket relay -> MCP surface -> shared controller
                -> Chrome adapter -> Safari adapter -> integration tests
```

Additional cross-layer rules:

- Keep protocol definitions in `packages/shared`; do not duplicate them.
- Preserve explicit per-call browser and `tabId` targeting. Do not introduce hidden selected-browser or selected-tab session state.
- When `tabId` is optional, preserve the documented active-tab fallback unless an accepted ADR changes it.
- Re-read page context after navigation or a mutation that can invalidate short-lived target IDs.
- When tool behavior changes, update its tests, MCP registration, relevant skills under `servers/mcp/skills`, the capability matrix, and relevant OpenWiki workflow pages.
- Consider both Chrome and Safari for shared browser behavior, and document and test intentional platform differences.

These invariants reflect the product's non-negotiable guarantees in [`AGENTS.md`](../../AGENTS.md): the user explicitly starts and stops the bridge; browser state is available only while the extension is connected; every read or action is initiated by an explicit MCP request; there is no continuous streaming or ambient surveillance; and client-side action approval must not be bypassed. See [Security](../security.md) for the trust-boundary details.

## Documentation-update rules

Update documentation according to what changed, and keep documentation linked rather than copying large mutable inventories between files ([`AGENTS.md`](../../AGENTS.md)):

- **Capability or support status** → `docs/project/CAPABILITY_MATRIX.md`.
- **Architectural decision** → `docs/architecture/decisions` (an ADR, per the workflow above).
- **Repository navigation or cross-layer workflow** → `openwiki` (this wiki).
- **Public setup, commands, or configuration** → root or package `README.md`.
- **Completed feature or operational explanation** → `docs/artifacts`.
- **Security boundary or guarantee** → `docs/security`.

## Git and pull requests

- Preserve unrelated changes and never revert user work.
- Keep changes focused; do not mix cleanup, formatting, dependencies, or documentation rewrites into an unrelated behavior change.
- Use **small, atomic commits** with meaningful messages. A commit should represent one coherent step — an ADR, tests, implementation, documentation, or tooling.
- **Stage files explicitly.** Avoid `git add .` and `git add -A` unless the entire working tree has been reviewed and confirmed as PR scope.
- Use a PR title and description that match the actual goal and scope.
- **Report verification results** and any known limitations in the PR description.
