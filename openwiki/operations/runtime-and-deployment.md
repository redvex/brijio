---
type: operations
title: Runtime and Deployment
description: How Brijio runs — the one-command dev script, the npx daemon lifecycle, the combined Docker image, environment variables, ports, health endpoints, and token generation.
tags: [runtime, deployment, docker, daemon, tokens, health]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:40:59.176Z
sources:
  - id: openwiki-source-5f5b95b3d6a215fa02ceb945
    resource: repo://.env.example
  - id: openwiki-source-b79fbbd921df689b4bbdc82f
    resource: repo://docker-compose.yml
  - id: openwiki-source-7b4ede95e0ef0f0c7ae27a30
    resource: repo://docker/s6-rc.d/brijio/run
  - id: openwiki-source-2e02fceb5b2b3279c303cf50
    resource: repo://docker/s6-rc.d/brijio/type
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
  - id: openwiki-source-f123ddd303568576cb329d7b
    resource: repo://docs/architecture/decisions/0025-tailscale-friendly-mcp-http-hosts.md
  - id: openwiki-source-4ca8c6708aab9bf346de734a
    resource: repo://docs/architecture/decisions/0026-local-domain-friendly-mcp-http-hosts.md
  - id: openwiki-source-9aac2742ba1acf0d7cd75259
    resource: repo://docs/architecture/decisions/0033-health-endpoints-and-structured-logging.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-7164859f3d7c069d9fda8e58
    resource: repo://scripts/dev.mjs
  - id: openwiki-source-3c7b5a037751528b360755ed
    resource: repo://scripts/token-utils.mjs
  - id: openwiki-source-ae59149c7733dd98fdeaead4
    resource: repo://servers/mcp/bin/brijio.mjs
  - id: openwiki-source-ceadb6a3b6b9b72b892f43ce
    resource: repo://servers/mcp/package.json
  - id: openwiki-source-cde1053eb49eff18dfbe3aeb
    resource: repo://servers/mcp/src/daemon.ts
  - id: openwiki-source-a31d986242ba99fdbb81c244
    resource: repo://servers/mcp/src/doctor.ts
  - id: openwiki-source-1e871ebe65ae85a216285234
    resource: repo://servers/mcp/src/http-server.ts
  - id: openwiki-source-875036d8e83469fa1fc3f8e3
    resource: repo://servers/websocket/src/server.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:40:59.176Z" }
---

# Runtime and Deployment

Brijio ships as a single combined runtime: one Node.js entry point starts **both** the WebSocket companion server (port 8787) and the MCP HTTP server (port 8788) in one process. The same entry point backs three deployment surfaces — a one-command dev orchestrator, an `npx` daemon, and a combined Docker image — all reading the same environment variables and exposing the same health endpoints. [ADR 0035](../../docs/architecture/decisions/0035-combined-docker-image-and-npm-package.md) records the decision to merge what were previously two separate packages and containers into one.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->

```text
flowchart TD
  Dev["pnpm dev<br/>(scripts/dev.mjs)"] --- Both
  Npx["npx @brijio/mcp<br/>(brijio.mjs)"] --- Both
  Docker["docker run brijio/mcp<br/>(s6-overlay)"] --- Both
  Both["Combined entry point<br/>starts WS + MCP servers"]
  Both --> WS["WebSocket server<br/>0.0.0.0:8787"]
  Both --> MCP["MCP HTTP server<br/>0.0.0.0:8788/mcp"]
  WS --> WSH["GET /health<br/>status, version, uptime, extensions"]
  MCP --> MCPH["GET /health<br/>status, version, uptime, websocket"]
  WS --- Pair["BRIJIO_PAIRING_TOKEN"]
  MCP --- Auth["MCP_HTTP_AUTH_TOKEN"]
```

The runtime startup flow: dev, npx, and Docker all converge on the combined entry point, which starts both servers, binds the two ports, exposes health endpoints, and authenticates with the pairing and MCP auth tokens.

## The combined entry point

`servers/mcp/bin/brijio.mjs` is the single entry point published as the `brijio` (and legacy `browserbridge`) binary in [`@brijio/mcp`](../../servers/mcp/package.json#L8-L11). It applies environment configuration, auto-generates tokens when unset, and dynamically imports the server modules only in run mode. Server modules read `process.env` at evaluation time, so the entry point sets defaults and resolves legacy env-var aliases **before** importing them.

Token resolution follows a rename chain. The pairing token resolves from `BRIJIO_PAIRING_TOKEN`, falling back to the legacy aliases `BROWSERBRIDGE_PAIRING_TOKEN` and `BRIJIO_TOKEN`; the MCP auth token is `MCP_HTTP_AUTH_TOKEN`. When either is missing, the entry point generates one with `crypto.randomBytes(32).toString('base64url')` and mirrors the pairing token to the legacy `BROWSERBRIDGE_PAIRING_TOKEN` for compatibility.

In run mode it imports `createWebSocketServer` from `@brijio/websocket/server` and `startBrijioMcpHttpServer` from `servers/mcp/src/http-server.ts`, starts both, prints a startup banner to **stderr**, and wires SIGINT/SIGTERM to graceful shutdown of both servers. A port-in-use error (`EADDRINUSE`) is caught and reported with a hint to run `brijio --doctor` or set alternate ports.

## Deployment surfaces

### One-command dev script

`scripts/dev.mjs` (run via `pnpm dev`, per [ADR 0029](../../docs/architecture/decisions/0029-one-command-startup.md)) is the local-development orchestrator. From a fresh clone it produces a working stack with zero manual configuration:

1. **Configures `.env`** — if absent, copies `.env.example`; if it contains placeholder tokens, it replaces them. When real tokens already exist it shows masked values and asks (interactively) whether to regenerate. `--yes` or `CI=true` skips prompts and keeps existing tokens.
2. **Generates tokens** — `generateConfig()` calls [`generatePairingToken()` and `generateAuthToken()`](../../scripts/token-utils.mjs#L3-L8) (both `randomBytes(32).toString('base64url')`), merges them with any preserved env values, and applies BrowserBridge compatibility aliases via `withCompatibilityAliases`.
3. **Spawns both servers** as child processes with `tsx watch` — `npx tsx watch servers/websocket/src/index.ts` and `npx tsx watch servers/mcp/src/index.ts` — forwarding all `.env` values as the child environment.
4. **Health-checks both** — polls `GET /health` on each server (every 500 ms, 15 s timeout) before printing readiness.
5. **Supervises** — restarts a crashed child with 2 s backoff, up to 5 attempts, then exits. `SIGINT`/`SIGTERM` propagate `SIGTERM` to children with a 5 s grace period before `SIGKILL`.

`pnpm dev:ws` and `pnpm dev:mcp` remain available to run a single server in watch mode without the orchestrator.

### The daemon (`npx @brijio/mcp`)

The same binary exposes a daemon lifecycle via subcommands, per [ADR 0037](../../docs/architecture/decisions/0037-daemon-install-via-npx.md). Parsed by `parseDaemonCommand` in `servers/mcp/src/daemon.ts`, the [`DaemonCommand`](../../servers/mcp/src/daemon.ts#L20-L34) variants are:

| Command                                | Behavior                                                                                                                                                 |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `run` (default)                        | Start WS + MCP servers interactively in the foreground.                                                                                                  |
| `demo`                                 | Start servers with the demo page; binds WS/MCP to `127.0.0.1` and the demo server to `0.0.0.0`. Attaches to an already-running daemon if one is healthy. |
| `--print-config [agent]`               | Print MCP client config for an agent; exits without starting servers.                                                                                    |
| `--doctor`                             | Run diagnostic checks (config, ports, network, Node version).                                                                                            |
| `install [--ws-port N] [--mcp-port N]` | Create a launchd/systemd service and a shim, generate tokens, load the daemon.                                                                           |
| `uninstall`                            | Unload and remove the service link; preserves `~/.brijio/` config and logs.                                                                              |
| `start` / `stop` / `restart`           | Manage the installed daemon service.                                                                                                                     |
| `status`                               | Report load state and probe both `/health` endpoints.                                                                                                    |
| `logs [--lines N] [--live]`            | Show or follow daemon logs.                                                                                                                              |
| `help`                                 | Print usage.                                                                                                                                             |

`--dev` (a top-level flag, not a subcommand) forces `127.0.0.1` binding for both servers.

**Install** (`planDaemonInstall`) creates `~/.brijio/` containing a mode-0600 `.env` (auto-generating `BRIJIO_PAIRING_TOKEN` and `MCP_HTTP_AUTH_TOKEN` only if absent, making reinstall idempotent), an `.env.example` template, a `bin/brijio` shell shim wrapping the resolved binary, and a platform-specific service definition. On `darwin` it writes a LaunchAgent plist (`com.redvex.brijio`) with `RunAtLoad` and `KeepAlive` set, symlinked into `~/Library/LaunchAgents/`, then runs `launchctl load`. On `linux` it writes a systemd **user** unit (`brijio.service`) with `Restart=on-failure` and `EnvironmentFile=%h/.brijio/.env`, symlinked into `~/.config/systemd/user/`, then runs `systemctl --user enable --now`. `DaemonPlatform` is restricted to `darwin` and `linux`; other platforms throw.

**Env loading** (`loadBrijioEnv`) follows a fallback chain: `$BRIJIO_ENV_FILE`, then `./.env`, then `~/.brijio/.env`. `applyBrijioEnv` injects loaded values into `process.env` only where unset, so explicit environment variables take precedence over the file. **Status** reports whether the service is loaded (`launchctl list` / `systemctl --user is-active`) and probes `http://127.0.0.1:{wsPort}/health` and `...:{mcpPort}/health`. **Logs** read `~/.brijio/brijio.log` on macOS (via `tail`) or `journalctl --user -u brijio.service` on Linux; `--live` follows.

### Combined Docker image

The root [`Dockerfile`](../../Dockerfile) builds a single image (e.g. `brijio/mcp:0.1.1`) that runs both servers under **s6-overlay**. The build stage installs workspace dependencies with pnpm and runs `pnpm --filter @brijio/mcp build` (tsup) to bundle `dist/`. The runtime stage is `node:22-alpine` with s6-overlay v3.2.0.2 extracted; it copies only the bundled `dist/` and `package.json`, strips `workspace:*` references, and runs `npm install --omit=dev` (only `ws`, `zod`, and `@modelcontextprotocol/sdk` remain external).

Process supervision uses a single s6 **longrun** service, `brijio`, whose [`run`](../../docker/s6-rc.d/brijio/run) script executes `node dist/bin/brijio.js` from `/app` — the same combined entry point used by `npx`. s6 starts this one service, which internally manages both the WebSocket and MCP servers; the image does **not** define separate s6 services per server. The entrypoint is `/init` (s6-overlay), and `EXPOSE 8787 8788` declares both ports.

Default environment is baked in via `ENV` (tokens intentionally left unset so they auto-generate on first start). Auto-generated tokens are printed to stdout on first startup; persist them by setting the env vars explicitly.

[`docker-compose.yml`](../../docker-compose.yml) defines three services, selected by Compose **profiles**:

| Service         | Profile          | Notes                                                                                                                                                                                 |
| --------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `brijio`        | `runtime`        | Builds from the root Dockerfile; maps `${WEBSOCKET_PORT:-8787}:8787` and `${MCP_HTTP_PORT:-8788}:8788`. Tokens pass through `${BRIJIO_PAIRING_TOKEN:-}` / `${MCP_HTTP_AUTH_TOKEN:-}`. |
| `browserbridge` | `legacy-runtime` | `extends: brijio`; legacy alias service.                                                                                                                                              |
| `test-page`     | `test`           | `nginx:1.27-alpine` serving `clients/test-page` on `${TEST_PAGE_PORT:-8080}:80`.                                                                                                      |

Run e.g. `docker compose --profile runtime up` for the servers, or `docker compose --profile test up test-page` for the test page (Docker-only; `pnpm dev` does not start a test page).

## Environment variables

All three deployment surfaces read the same variables. Defaults shown are from `.env.example`, the Dockerfile `ENV`, and the entry point.

| Variable                     | Default               | Purpose                                                                                                                           |
| ---------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `WEBSOCKET_HOST`             | `0.0.0.0`             | WebSocket server bind host.                                                                                                       |
| `WEBSOCKET_PORT`             | `8787`                | WebSocket server port.                                                                                                            |
| `BRIJIO_WS_URL`              | `ws://127.0.0.1:8787` | WebSocket URL the MCP server connects to (legacy aliases `BROWSERBRIDGE_WEBSOCKET_URL`, `BRIJIO_WEBSOCKET_URL`, `WEBSOCKET_URL`). |
| `BRIJIO_REQUEST_TIMEOUT_MS`  | `5000`                | Request timeout in ms (legacy alias `BROWSERBRIDGE_REQUEST_TIMEOUT_MS`).                                                          |
| `BRIJIO_PAIRING_TOKEN`       | auto-generated        | Pairing token for extension/WebSocket auth (legacy aliases `BROWSERBRIDGE_PAIRING_TOKEN`, `BRIJIO_TOKEN`).                        |
| `BRIJIO_BROWSER_INSTANCE_ID` | (empty)               | Optional browser instance id.                                                                                                     |
| `MCP_HTTP_HOST`              | `0.0.0.0`             | MCP HTTP server bind host.                                                                                                        |
| `MCP_HTTP_PORT`              | `8788`                | MCP HTTP server port.                                                                                                             |
| `MCP_HTTP_PATH`              | `/mcp`                | MCP Streamable HTTP endpoint path.                                                                                                |
| `MCP_HTTP_AUTH_TOKEN`        | auto-generated        | Bearer token required for all MCP HTTP requests (required: the HTTP server throws if empty).                                      |
| `MCP_HTTP_ALLOWED_ORIGINS`   | (empty)               | Comma-separated allowed origins; wildcard `*.suffix` entries match host suffixes.                                                 |
| `TEST_PAGE_PORT`             | `8080`                | Test page port (Docker only).                                                                                                     |

Additional MCP HTTP timeouts read by `getMcpHttpServerOptionsFromEnv`: `BRIJIO_MCP_HTTP_TIMEOUT_MS` (default 60000) and `BRIJIO_APPROVAL_TIMEOUT_BUFFER_MS` (default 5000), with `approvalTimeoutMs = max(1000, httpTimeoutMs - buffer)`.

## Ports

- **8787** — WebSocket companion server (browser extensions connect here).
- **8788** — MCP HTTP server, endpoint at `/mcp`.
- **8080** — Test page (nginx, Docker `test` profile only).

## Health endpoints

Both servers expose `GET /health` returning JSON, enriched per [ADR 0033](../../docs/architecture/decisions/0033-health-endpoints-and-structured-logging.md).

**WebSocket server** — `handleHealthRequest` in `servers/websocket/src/server.ts` returns a [`WebSocketHealthStatus`](../../servers/websocket/src/server.ts#L26-L33) object:

```json
{
  "status": "ok",
  "version": "0.3.0",
  "uptimeSeconds": 3621,
  "extensions": {
    "count": 2,
    "browsers": [
      { "browserInstanceId": "chrome-default", "label": "Chrome Default" }
    ]
  }
}
```

The `extensions` count and `browsers` list are derived live from the presence table (only sockets whose `readyState === OPEN`). Any other path returns 404.

**MCP HTTP server** — `handleMcpHttpRequest` in `servers/mcp/src/http-server.ts` returns a [`McpHealthStatus`](../../servers/mcp/src/http-server.ts#L28-L35):

```json
{
  "status": "ok",
  "version": "0.3.0",
  "uptimeSeconds": 3621,
  "websocket": { "url": "ws://127.0.0.1:8787", "status": "unknown" }
}
```

Because the MCP server creates a throwaway WebSocket client per tool call rather than holding a persistent connection, the health `websocket.status` reports `"unknown"` (a lightweight probe is optional and non-blocking). `/health` is handled before path and auth checks, so it is reachable without a token; the MCP `/mcp` endpoint itself requires the bearer token.

## MCP HTTP transport and host validation

The MCP server uses the official SDK **Streamable HTTP** transport (ADR 0023) at `MCP_HTTP_PATH` (default `/mcp`). Each request to `/mcp` validates, in order: path match, `OPTIONS` preflight (204), `Origin` against `MCP_HTTP_ALLOWED_ORIGINS` (403 on mismatch), `Authorization: Bearer <MCP_HTTP_AUTH_TOKEN>` (401 if missing/invalid), and allowed method (GET/POST/DELETE; 405 otherwise). A fresh `StreamableHTTPServerTransport` (stateless, `enableJsonResponse: true`) and MCP server are created per request and closed in `finally`.

Origin/host validation is Tailscale- and local-domain-friendly (ADRs 0025, 0026): allow-list entries beginning with `*.` match hostname suffixes (e.g. `*.ts.net`, `*.local`), so tailnet and mDNS names work without per-host enumeration. Host matching is **not** authentication — the bearer token remains the actual boundary.

The `brijio --doctor` command (ADR 0038) runs preflight checks — config file presence, port availability (binding a throwaway server to detect `EADDRINUSE`), network detection, and Node.js version — and prints a diagnostic report, useful for resolving port conflicts and configuration problems before starting servers.

## Token generation

Two tokens govern Brijio's security boundary:

- **`BRIJIO_PAIRING_TOKEN`** (alias `BRIJIO_TOKEN`, legacy `BROWSERBRIDGE_PAIRING_TOKEN`) — authenticates browser extensions connecting to the WebSocket server. The WS server's `getPairingTokens` throws if no token is configured.
- **`MCP_HTTP_AUTH_TOKEN`** — authenticates MCP HTTP clients. The MCP server throws if it is empty.

Both are generated with [`randomBytes(32).toString('base64url')`](../../scripts/token-utils.mjs#L3-L8) from `scripts/token-utils.mjs`. Generation happens automatically in three places when the env var is empty: the `pnpm dev` orchestrator (writing them into `.env`), the `brijio` entry point (setting `process.env` before server startup), and `daemon install` (writing `~/.brijio/.env`). `pnpm token` (alias `pnpm brijio`, `scripts/brijio-token.mjs`) prints a manually generated pairing token to stdout with usage guidance; the MCP auth token has no dedicated CLI generator but is produced by the orchestrator and daemon install.

## Operational invariants

- **Persist tokens explicitly.** Auto-generated tokens are ephemeral — new ones are produced on every restart when the env var is empty. For stable tokens across restarts, set `BRIJIO_PAIRING_TOKEN` and `MCP_HTTP_AUTH_TOKEN` explicitly in `.env`, Docker Compose, or the daemon's `~/.brijio/.env`.
- **Do not commit real tokens.** `.env.example` ships with `replace-with-generated-token` placeholders; only placeholders belong in version control.
- **Docker requires `0.0.0.0` binding.** Inside a container, `127.0.0.1` binds only to the container loopback and is unreachable from the host even with `-p` port mapping. The image defaults to `0.0.0.0`; rely on the auth tokens (and host firewalls) for security, or use `--network=host` for local-only binding.
- **Derive Compose behavior from the file.** docker-compose profiles and commands should be read from `docker-compose.yml` rather than assumed — the `runtime`, `legacy-runtime`, and `test` profiles and their services are defined there.
