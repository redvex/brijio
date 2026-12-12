---
type: operations
title: Daemon, Config, and Operations
description: How the brijio CLI dispatches run/demo/daemon commands, resolves env-file configuration and legacy aliases, runs doctor preflight checks and network detection, and how Docker profiles package the runtime.
tags: [daemon, configuration, operations, docker, doctor]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-b79fbbd921df689b4bbdc82f
    resource: repo://docker-compose.yml
  - id: openwiki-source-7b4ede95e0ef0f0c7ae27a30
    resource: repo://docker/s6-rc.d/brijio/run
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-d18654b1d472f92852f23b2e
    resource: repo://scripts/brijio-token.mjs
  - id: openwiki-source-7164859f3d7c069d9fda8e58
    resource: repo://scripts/dev.mjs
  - id: openwiki-source-3c7b5a037751528b360755ed
    resource: repo://scripts/token-utils.mjs
  - id: openwiki-source-ae59149c7733dd98fdeaead4
    resource: repo://servers/mcp/bin/brijio.mjs
  - id: openwiki-source-cde1053eb49eff18dfbe3aeb
    resource: repo://servers/mcp/src/daemon.ts
  - id: openwiki-source-a31d986242ba99fdbb81c244
    resource: repo://servers/mcp/src/doctor.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-0659ad40ad11a3d8ac2d12fe
    resource: repo://servers/mcp/src/network.ts
  - id: openwiki-source-277297053588f3982c25d153
    resource: repo://servers/mcp/src/print-config-commands.ts
  - id: openwiki-source-ee21ae7b3a961f6fa317c79f
    resource: repo://servers/mcp/src/print-config.ts
  - id: openwiki-source-5bc72e6946e4ebd3ab1afe08
    resource: repo://servers/mcp/src/startup-banner.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Daemon, Config, and Operations

The `brijio` binary is the single operational entry point for the whole system. It starts the WebSocket companion and MCP HTTP server, manages a persistent background daemon, prints agent-ready MCP config, runs preflight diagnostics, and detects reachable network paths. Everything below describes the installed npm package (`@brijio/mcp`), the dev workflow, and the Docker image — all of which share the same env-file contract.

## Command surface

`servers/mcp/bin/brijio.mjs` is the real dispatcher. It loads the daemon, print-config, doctor, startup-banner, and demo-server modules up front, applies the env file, auto-generates any missing tokens, then hands `process.argv` to `parseDaemonCommand` to choose a branch. The supported commands are:

| Command                             | Flags                          | Behavior                                                                                                                                                                         |
| ----------------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `brijio` (run)                      | `--dev`                        | Starts WebSocket + MCP servers interactively. `--dev` forces `0.0.0.0` hosts to `127.0.0.1`. Unknown args fall through to the server as positional args.                         |
| `brijio demo`                       | —                              | Like run, but also starts the demo page on `0.0.0.0` and binds WS/MCP to `127.0.0.1`. If a daemon is already healthy on the WS port, only the demo page starts.                  |
| `brijio --print-config [agent]`     | `--dev`                        | Prints a ready-to-paste MCP client config block to stdout; hint to stderr. Interactive agent picker when no `agent` and stdin is a TTY; otherwise the default `mcpServers` JSON. |
| `brijio --doctor`                   | —                              | Runs preflight checks and exits non-zero on failures.                                                                                                                            |
| `brijio install`                    | `--ws-port N`, `--mcp-port N`  | Creates `~/.brijio`, writes `.env` + service file + wrapper + symlink, generates tokens, and loads the service.                                                                  |
| `brijio uninstall`                  | —                              | Unloads/removes the service link but preserves `~/.brijio` (config + logs).                                                                                                      |
| `brijio start` / `stop` / `restart` | —                              | load/unload (darwin) or `systemctl --user start/stop/restart` (linux).                                                                                                           |
| `brijio status`                     | —                              | Reports load state, config path, binary path, and WS/MCP `/health` probes.                                                                                                       |
| `brijio logs`                       | `--lines N` / `-n N`, `--live` | Tails `~/.brijio/brijio.log` (darwin) or `journalctl --user -u brijio.service` (linux). `--live` streams.                                                                        |
| `brijio --help` / `-h` / `help`     | —                              | Prints usage. `--version` / `-v` prints the package version.                                                                                                                     |

`parseDaemonCommand` extracts `--dev` before subcommand parsing, so `brijio demo --dev` and `brijio --dev` both work. The `install` subcommand validates ports (`1`–`65535`) and `logs` validates a positive `--lines`. Invoking the binary as `browserbridge` (the legacy alias still shipped in `package.json#bin`) prints a deprecation warning and otherwise behaves identically.

## Env-file resolution and legacy aliases

`loadBrijioEnv` resolves the env file in priority order: the path in `BRIJIO_ENV_FILE`, then `./.env` (cwd), then `~/.brijio/.env`. It parses simple `KEY=value` lines, ignoring comments and blank lines, and unquoting quoted values. `applyBrijioEnv` copies loaded values into `process.env` only for keys that are unset or empty, so explicit shell variables always win.

The package supports two naming eras. The canonical Brijio names are preferred, but the older BrowserBridge names are still accepted during the transition:

| Canonical                    | Legacy aliases still accepted                                          | Default                                     |
| ---------------------------- | ---------------------------------------------------------------------- | ------------------------------------------- |
| `BRIJIO_PAIRING_TOKEN`       | `BROWSERBRIDGE_PAIRING_TOKEN`, `BRIJIO_TOKEN`                          | auto-generated (32 random bytes, base64url) |
| `BRIJIO_WS_URL`              | `BROWSERBRIDGE_WEBSOCKET_URL`, `BRIJIO_WEBSOCKET_URL`, `WEBSOCKET_URL` | `ws://127.0.0.1:8787`                       |
| `BRIJIO_REQUEST_TIMEOUT_MS`  | `BROWSERBRIDGE_REQUEST_TIMEOUT_MS`                                     | `5000`                                      |
| `BRIJIO_BROWSER_INSTANCE_ID` | `BROWSERBRIDGE_BROWSER_INSTANCE_ID`                                    | `''`                                        |

`resolveRenamedEnv` (in the CLI) warns and prefers the canonical name when both old and new are set, then mirrors the resolved value back to the legacy env var so both code paths see it. The dev script's `withCompatibilityAliases` does the same mirroring for its generated config.

### Server-binding env vars

| Variable                            | Default        | Purpose                                                                                                                                |
| ----------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `WEBSOCKET_HOST`                    | `0.0.0.0`      | Bind host for the WebSocket server. `--dev`/`demo` override to `127.0.0.1`.                                                            |
| `WEBSOCKET_PORT`                    | `8787`         | WebSocket server port.                                                                                                                 |
| `MCP_HTTP_HOST`                     | `0.0.0.0`      | Bind host for the MCP HTTP server. `--dev`/`demo` override to `127.0.0.1`.                                                             |
| `MCP_HTTP_PORT`                     | `8788`         | MCP HTTP server port.                                                                                                                  |
| `MCP_HTTP_PATH`                     | `/mcp`         | MCP HTTP endpoint path; normalized to start with `/`.                                                                                  |
| `MCP_HTTP_AUTH_TOKEN`               | auto-generated | **Required** for MCP HTTP. `getMcpHttpServerOptionsFromEnv` throws if blank. Bearer token checked via `Authorization: Bearer <token>`. |
| `MCP_HTTP_ALLOWED_ORIGINS`          | `''`           | Comma-separated CORS origins; wildcard `*.host` suffix matching supported.                                                             |
| `BRIJIO_MCP_HTTP_TIMEOUT_MS`        | `60000`        | HTTP server timeout.                                                                                                                   |
| `BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS` | `5000`         | Subtracted from the HTTP timeout to derive the approval timeout.                                                                       |
| `TEST_PAGE_PORT`                    | `8080`         | Demo/test page port (Docker only).                                                                                                     |

### `.env.example`

The committed `.env.example` documents the full set and is the template `pnpm dev` copies when no `.env` exists. It ships placeholder token values (`replace-with-generated-token`, `replace-with-generated-mcp-token`) that the dev script and `brijio` both detect and replace with generated tokens.

## The `pnpm dev` script

`scripts/dev.mjs` is the local development entry point (`pnpm dev`). It:

1. Ensures a `.env` exists by copying `.env.example`, classifying it as `configured`, `placeholders`, or `incomplete`.
2. Generates fresh `BRIJIO_PAIRING_TOKEN` and `MCP_HTTP_AUTH_TOKEN` (via `scripts/token-utils.mjs`'s `randomBytes(32).toString('base64url')`) when tokens are missing or placeholders, merging them with `withCompatibilityAliases`.
3. Spawns the WebSocket server (`npx tsx watch servers/websocket/src/index.ts`) and MCP server (`npx tsx watch servers/mcp/src/index.ts`) as child processes, prefixing their stdout/stderr with `[ws]`/`[mcp]`.
4. Waits for both `/health` endpoints (up to 15s, polling every 500ms) before printing the banner.
5. Auto-restarts crashed children up to `MAX_RESTART_ATTEMPTS` (5) with `RESTART_BACKOFF_MS` (2000ms) backoff, then exits 1.
6. On `SIGINT`/`SIGTERM` runs a graceful shutdown: `SIGTERM` to all children, then `SIGKILL` after `SHUTDOWN_GRACE_MS` (5000ms).

`pnpm token` (`scripts/brijio-token.mjs`) generates and prints a single pairing token to stdout, with a hint that it is usable as `BRIJIO_PAIRING_TOKEN` or the legacy `BROWSERBRIDGE_PAIRING_TOKEN`.

## Startup banner and network detection

`formatStartupBanner` prints the "🚀 Brijio ready!" banner to **stderr** (keeping stdout pipe-clean). In non-dev mode it calls `detectNetworkPaths` and lists every reachable address pair — Local, Tailscale, mDNS — with WS and MCP URLs; in dev/demo mode it forces `127.0.0.1`. Tokens are shown and marked `[ephemeral]` when they were not user-provided, with a warning that ephemeral tokens change on restart.

### Network detection priority

`detectNetworkPaths` probes three layers and returns a `bestHost` with priority **Tailscale → mDNS → localhost**:

1. **Tailscale** — runs `tailscale status --json` (2s timeout) and picks the first IP in the CGNAT range `100.64.0.0/10` (first octet `100`, second octet `64`–`127`); verified by `isTailscaleIP`. If the CLI is absent, `detectTailscaleInterface` falls back to scanning `os.networkInterfaces()` for a `100.64.0.0/10` address.
2. **mDNS** — `dns.resolve(`<hostname>.local`)`; native on macOS, requires avahi-daemon/systemd-resolved on Linux. Returns `<hostname>.local` on success.
3. **Localhost** — always `127.0.0.1`.

## Doctor preflight checks

`brijio --doctor` runs `runDoctorChecks` and prints a formatted report, exiting `1` if any check `fail`s. The checks, in order:

1. **Config** — `pass` if the resolved config path is readable; `warn` if no path was detected or the file is missing (servers will use env vars / auto-generation).
2. **MCP HTTP port** and **WebSocket port** — binds a throwaway `net.Server` to each port; `fail` with `EADDRINUSE` if already bound, otherwise `pass`.
3. **Network** — runs `detectNetworkPaths` and reports the Tailscale/mDNS/localhost signals it found; `warn` on detection failure.
4. **Node.js** — `fail` if `process.version` major is `< 18`, otherwise `pass`.

The report distinguishes `fail` (blocking), `warn` (non-blocking), and `pass`, and prints the fix hint for port conflicts.

## `--print-config`

`handlePrintConfig` resolves the best host via `detectNetworkPaths` (or `127.0.0.1` in dev), builds `mcpUrl`/`wsUrl`, and dispatches to an agent formatter. `AGENTS` lists the supported clients (claude-desktop, cursor, vscode, cline, codex, hermes, claude-code, gemini, windsurf, zed, continue, goose) with aliases; `resolveAgentName` maps names/aliases to the canonical entry. Formatters split between JSON-block agents (claude-desktop/cursor/cline, vscode, windsurf, zed, continue — each using that agent's native envelope key) and shell-command agents (codex, claude-code, gemini — `*_mcp_add …` commands). `goose` is intentionally instructional: it reports that Goose only supports stdio MCP and points at a stdio-to-HTTP bridge. Ephemeral tokens are annotated in the output.

## Daemon install plan

`planDaemonInstall` (called by `installDaemon`) materializes a self-contained, user-scoped daemon under `~/.brijio`:

| Artifact             | darwin                                                                                     | linux                                   |
| -------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------- |
| `configDir`          | `~/.brijio`                                                                                | `~/.brijio`                             |
| `envFilePath`        | `~/.brijio/.env` (chmod `0600`)                                                            | `~/.brijio/.env` (chmod `0600`)         |
| wrapper              | `~/.brijio/bin/brijio` — a `#!/bin/sh` script exec-ing `node <binary> "$@"` (chmod `0755`) | same                                    |
| `serviceFilePath`    | `~/.brijio/com.redvex.brijio.plist` (launchd)                                              | `~/.brijio/brijio.service` (systemd)    |
| `linkPath` (symlink) | `~/Library/LaunchAgents/com.redvex.brijio.plist`                                           | `~/.config/systemd/user/brijio.service` |

The service label is `com.redvex.brijio`; the systemd unit is `brijio.service`. `planDaemonInstall` preserves an existing `.env` and only fills in `BRIJIO_PAIRING_TOKEN` / `MCP_HTTP_AUTH_TOKEN` when absent (using a `tokenFactory` of `randomBytes(32).toString('base64url')`), then writes a companion `.env.example` with `<generated-on-install>` placeholders on first install. `--ws-port`/`--mcp-port` are written into the env when supplied. The launchd plist sets `RunAtLoad`/`KeepAlive` and redirects stdio to `~/.brijio/brijio.log`; the systemd unit uses `Restart=on-failure` and `EnvironmentFile=%h/.brijio/.env`.

`installDaemon` then loads the service: `launchctl unload` (best-effort) then `load` on darwin; `systemctl --user daemon-reload` then `enable --now` on linux. `uninstallDaemon` reverses the load and removes the symlink but leaves `~/.brijio` in place, telling the user to `rm -rf ~/.brijio` for full cleanup. `startDaemon`/`stopDaemon`/`restartDaemon` hit the same platform-specific `launchctl`/`systemctl` commands. `getDaemonStatus` checks load state via `launchctl list <label>` / `systemctl --user is-active --quiet` and probes both `/health` endpoints. `getDaemonLogs`/`streamDaemonLogs` read `~/.brijio/brijio.log` (darwin, via `tail`) or `journalctl --user -u brijio.service` (linux).

## MCP HTTP server startup

`servers/mcp/src/index.ts` is the server's own entry (used by `pnpm dev` and the Docker `run` script). It calls `getMcpHttpServerOptionsFromEnv`, which throws if `MCP_HTTP_AUTH_TOKEN` is empty, derives the approval timeout from `BRIJIO_MCP_HTTP_TIMEOUT_MS − BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS`, and starts the Streamable-HTTP transport on the resolved host/port/path. `handleMcpHttpRequest` serves `/health`, rejects unmatched paths (`404`), handles `OPTIONS`, validates CORS origins, checks the bearer token (`401`), enforces GET/POST/DELETE (`405`), then connects the MCP server to the transport per request.

## Docker image and profiles

The `Dockerfile` is a two-stage build: `node:22-alpine` installs workspace deps with pnpm, builds the tsup bundle (`dist/`), then a runtime stage installs s6-overlay and copies only `dist/` plus production npm deps (after stripping `workspace:` specifiers). The container runs both servers under s6-overlay via `docker/s6-rc.d/brijio/run` (`exec node dist/bin/brijio.js`) as a `longrun` service in the `user` bundle. Default `ENV` sets the standard host/port/path/timeout defaults; tokens auto-generate when empty and are printed to stdout on first start.

`docker-compose.yml` defines three profiles, each gating a distinct service:

- **`runtime`** — the `brijio` service, building from `Dockerfile`, exposing `${WEBSOCKET_PORT:-8787}` and `${MCP_HTTP_PORT:-8788}`, passing through `BRIJIO_PAIRING_TOKEN`, `MCP_HTTP_AUTH_TOKEN`, and `BRIJIO_REQUEST_TIMEOUT_MS`.
- **`legacy-runtime`** — the `browserbridge` service, which `extends: service: brijio` (same image/build/ports) under the legacy name.
- **`test`** — the `test-page` service, an `nginx:1.27-alpine` serving `clients/test-page` on `${TEST_PAGE_PORT:-8080}:80`, not started by `pnpm dev`.

Start a profile with, e.g., `docker compose --profile runtime up`.
