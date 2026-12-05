---
type: operations
title: Operations and Local Runtime
description: Running and deploying Brijio — the one-command dev runtime, token generation, .env configuration, the daemon install/lifecycle, network detection and print-config, and Docker deployment profiles.
tags: [operations, dev-runtime, daemon, docker, configuration, tokens, network]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-05T16:49:17.919Z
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
  - id: openwiki-source-d18654b1d472f92852f23b2e
    resource: repo://scripts/brijio-token.mjs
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
generated: { by: "openwiki/0.9.0", at: "2026-12-05T16:49:17.919Z" }
---

# Operations and Local Runtime

Brijio ships three cooperating runtimes for the same pair of processes — the
WebSocket companion server (port `8787`) and the MCP HTTP server (port
`8788`):

- **`pnpm dev`** — a development orchestrator (`scripts/dev.mjs`) that bootstraps
  `.env`, generates tokens, spawns both servers under `tsx watch`, health-checks
  them, and prints a startup banner.
- **`brijio` / `npx @brijio/mcp`** — the published single binary
  (`servers/mcp/bin/brijio.mjs`) that starts both servers in one process,
  auto-generates tokens when absent, and exposes daemon lifecycle commands.
- **Docker** — one combined image that runs both servers under `s6-overlay`.

All three converge on the same `.env` variable set, the same auto-generated token
format (`crypto.randomBytes(32).toString('base64url')`), and the same legacy
`BROWSERBRIDGE_*` alias scheme during the BrowserBridge→Brijio rename.

## The One-Command Dev Runtime

`scripts/dev.mjs` is the `pnpm dev` entry point. Its job is to make a fresh clone
run with zero manual configuration: create `.env`, fill in tokens, start both
servers, wait until they answer `/health`, then print URLs and tokens. It is
documented in [ADR 0029](../docs/architecture/decisions/0029-one-command-startup.md).

### `.env` bootstrap and classification

`setupEnv()` first copies `.env.example` to `.env` if no `.env` exists, then
reads it and classifies the state via `classifyEnv()`:

- **`placeholders`** — either token still holds `replace-with-generated-token`
  / `replace-with-generated-mcp-token`; tokens are regenerated.
- **`configured`** — both `BRIJIO_PAIRING_TOKEN` (or its `BROWSERBRIDGE_*`
  alias) and `MCP_HTTP_AUTH_TOKEN` are real, non-placeholder values. The
  orchestrator shows the existing config with **masked** tokens and asks whether
  to regenerate (`y/N`). In non-interactive mode it keeps the existing tokens.
- **`incomplete`** — otherwise; tokens are regenerated.

Generated config comes from `generateConfig()`, which sets every documented
variable to its default and produces fresh `BRIJIO_PAIRING_TOKEN` and
`MCP_HTTP_AUTH_TOKEN` via `generatePairingToken()` / `generateAuthToken()`. The
result is merged over the existing env and written back with `writeEnv()`,
which preserves comments and ordering for keys that already exist and appends
new keys. `withCompatibilityAliases()` mirrors every Brijio value into its
`BROWSERBRIDGE_*` twin so older code paths reading the legacy names keep
working during the transition.

### Non-interactive / CI mode

`pnpm dev --yes` (or `CI=true`) sets `nonInteractive`, skipping all prompts and
using defaults. This is the mode Docker Compose and CI rely on.

### Server lifecycle, health checks, and supervision

After `.env` is ready, the orchestrator spawns two child processes with
`tsx watch`:

| Child | Command                                        |
| ----- | ---------------------------------------------- |
| `ws`  | `npx tsx watch servers/websocket/src/index.ts` |
| `mcp` | `npx tsx watch servers/mcp/src/index.ts`       |

It then polls `GET /health` on both servers (every 500 ms, up to 15 s) and only
prints the banner once both return HTTP 200. `0.0.0.0` is rewritten to
`127.0.0.1` for the health probes so loopback checks succeed when binding all
interfaces.

The orchestrator is also a supervisor. On a child `exit` it restarts that child
after a 2 s backoff, up to `MAX_RESTART_ATTEMPTS` (5); exceeding the limit exits
the whole orchestrator with code 1. `SIGINT`/`SIGTERM` trigger
`gracefulShutdown()`, which `SIGTERM`s all children, waits up to 5 s, then
`SIGKILL`s any survivors and exits 0.

```mermaid
sequenceDiagram
    participant User
    participant Dev as dev.mjs
    participant Env as .env
    participant WS as WebSocket Server
    participant MCP as MCP Server

    User->>Dev: pnpm dev [--yes]
    Dev->>Env: create .env from .env.example if missing
    Dev->>Dev: classifyEnv (placeholders/configured/incomplete)
    alt no .env or placeholder/incomplete tokens
        Dev->>Dev: generateConfig + withCompatibilityAliases
        Dev->>Env: writeEnv (tokens + aliases)
    else configured .env
        Dev->>User: show masked config, prompt to regenerate (skip in --yes)
    end
    Dev->>WS: spawn npx tsx watch .../websocket/src/index.ts
    Dev->>MCP: spawn npx tsx watch .../mcp/src/index.ts
    loop health (500ms poll, 15s timeout)
        Dev->>WS: GET /health
        Dev->>MCP: GET /health
    end
    Dev->>User: printBanner (URLs + tokens)
    loop supervisor
        Dev->>Dev: monitor children; restart w/ 2s backoff (max 5)
    end
    User->>Dev: SIGINT/SIGTERM
    Dev->>WS: SIGTERM
    Dev->>MCP: SIGTERM
    Dev->>Dev: exit 0
```

The dev banner differs from the production banner: it is the simpler
`printBanner()` from `dev.mjs`, displays `localhost` for `0.0.0.0`, and prints
both tokens in full. The production binary uses `formatStartupBanner()` (below),
which performs network detection and labels ephemeral tokens.

## Tokens

All tokens are 32 random bytes encoded as base64url, produced by the shared
helpers in `scripts/token-utils.mjs`:

```js
export function generatePairingToken() {
  return randomBytes(32).toString("base64url");
}
export function generateAuthToken() {
  return randomBytes(32).toString("base64url");
}
```

There are two distinct tokens serving two distinct auth boundaries:

- **`BRIJIO_PAIRING_TOKEN`** — authenticates browser extensions connecting to
  the WebSocket relay. The pairing token does not carry a hardcoded `bb_`
  prefix in the generator; the prefix shown in quickstart banners is the
  convention for display. `pnpm token` (`scripts/brijio-token.mjs`) prints a
  pairing token and reminds the user that `BROWSERBRIDGE_PAIRING_TOKEN` remains
  accepted as a legacy alias.
- **`MCP_HTTP_AUTH_TOKEN`** — the bearer token for the MCP HTTP endpoint
  (`Authorization: Bearer <token>`). The MCP server throws
  `MCP_HTTP_AUTH_TOKEN is required for MCP HTTP transport.` if it is empty, so
  the dev orchestrator and the `brijio` binary both generate one when absent.

During the BrowserBridge→Brijio rename, `withCompatibilityAliases()` and the
`resolveRenamedEnv()` helper in `bin/brijio.mjs` accept the old
`BROWSERBRIDGE_*` names and mirror them into the new `BRIJIO_*` names (and vice
versa) so configurations written before the rename keep working. See
[ADR 0037](../docs/architecture/decisions/0037-daemon-install-via-npx.md) and the
[project-rename ADR](../docs/architecture/decisions/0037-project-rename-to-brijio.md).

## `.env` Configuration

`.env.example` is the canonical reference for runtime configuration. The
dev orchestrator copies it verbatim on first run; the `brijio` binary and
Docker image apply equivalent defaults when env vars are unset.

### WebSocket server

| Variable                    | Default               | Purpose                                                                                                                               |
| --------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `WEBSOCKET_HOST`            | `0.0.0.0`             | Bind address for the WS companion server.                                                                                             |
| `WEBSOCKET_PORT`            | `8787`                | WS companion port.                                                                                                                    |
| `BRIJIO_WS_URL`             | `ws://127.0.0.1:8787` | URL the MCP server uses to reach the WS relay. In the combined image/binary both processes share a namespace, so loopback is correct. |
| `BRIJIO_REQUEST_TIMEOUT_MS` | `5000`                | Per-request timeout for WS relayed operations.                                                                                        |

### Tokens and identity

| Variable                     | Default        | Purpose                                 |
| ---------------------------- | -------------- | --------------------------------------- |
| `BRIJIO_PAIRING_TOKEN`       | auto-generated | Pairing token for WebSocket relay auth. |
| `BRIJIO_BROWSER_INSTANCE_ID` | empty          | Optional stable browser instance id.    |
| `MCP_HTTP_AUTH_TOKEN`        | auto-generated | Bearer token for the MCP HTTP endpoint. |

Legacy aliases still accepted during the transition:
`BROWSERBRIDGE_PAIRING_TOKEN`, `BROWSERBRIDGE_WEBSOCKET_URL`,
`BROWSERBRIDGE_REQUEST_TIMEOUT_MS`, `BROWSERBRIDGE_BROWSER_INSTANCE_ID`.

### MCP HTTP server

| Variable                   | Default   | Purpose                                                                                       |
| -------------------------- | --------- | --------------------------------------------------------------------------------------------- |
| `MCP_HTTP_HOST`            | `0.0.0.0` | Bind address for the MCP HTTP server.                                                         |
| `MCP_HTTP_PORT`            | `8788`    | MCP HTTP port.                                                                                |
| `MCP_HTTP_PATH`            | `/mcp`    | MCP endpoint path.                                                                            |
| `MCP_HTTP_ALLOWED_ORIGINS` | empty     | Comma-separated CORS origins (e.g. `http://localhost:3000`). Empty means no CORS restriction. |

> `MCP_HTTP_AUTH_TOKEN` is **required** by the MCP server; the orchestrator
> and binary generate one if it is missing, but a hand-written config that
> leaves it empty will fail to start.

### Test page (Docker only)

| Variable         | Default | Purpose                                                                       |
| ---------------- | ------- | ----------------------------------------------------------------------------- |
| `TEST_PAGE_PORT` | `8080`  | Host port mapped to the nginx test-page container. Not started by `pnpm dev`. |

## The `brijio` Binary and the Daemon

`servers/mcp/bin/brijio.mjs` is the published `bin` entry for `@brijio/mcp`
(`"bin": { "brijio": "dist/bin/brijio.js", "browserbridge": "dist/bin/brijio.js" }`).
It is a combined entry point: it loads `.env`, resolves legacy env aliases,
auto-generates any missing tokens, then dynamically imports the server modules
**only in run mode** and starts both the WebSocket companion
(`createWebSocketServer()`) and the MCP HTTP server
(`startBrijioMcpHttpServer()`) in one process. Daemon, print-config, and doctor
commands exit before any server module is imported, so they never trigger the
full module cascade.

### Env resolution and token auto-generation

`loadBrijioEnv()` searches a fallback chain — `BRIJIO_ENV_FILE`, `cwd/.env`,
then `~/.brijio/.env` — and `applyBrijioEnv()` applies only keys that are not
already set in `process.env`. The binary then resolves the pairing token from
`BRIJIO_PAIRING_TOKEN` → `BROWSERBRIDGE_PAIRING_TOKEN` → `BRIJIO_TOKEN`,
defaulting to a freshly generated token, and mirrors it to
`BROWSERBRIDGE_PAIRING_TOKEN`. If `MCP_HTTP_AUTH_TOKEN` is unset it generates
one. Servers that bind `0.0.0.0` by default; `--dev` and `demo` force
`WEBSOCKET_HOST`/`MCP_HTTP_HOST` to `127.0.0.1`.

### Startup banner

`formatStartupBanner()` (`servers/mcp/src/startup-banner.ts`) writes to
**stderr** (keeping stdout clean for piping). Unless `--dev` is set, it runs
`detectNetworkPaths()` and prints one URL row per reachable address (Local,
Tailscale, mDNS). Tokens are printed with an `[ephemeral]` marker when they
were auto-generated rather than provided, plus a warning that ephemeral
tokens change on restart and should be persisted via env vars. In demo mode it
can also print a demo page URL, and if it detects an already-running daemon on
the WS port it attaches the demo server only and omits WS/MCP URLs/tokens.

### Daemon lifecycle (`servers/mcp/src/daemon.ts`)

The daemon subsystem (ADR 0037) installs Brijio as a user-level service that
starts at login and survives terminal close. It supports `darwin` and `linux`
only; `normalizePlatform()` throws for anything else. Subcommands are parsed by
`parseDaemonCommand()` and dispatched in `bin/brijio.mjs`:

| Command                                | Effect                                                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `run` (default)                        | Start both servers interactively; unknown args pass through. `--dev` forces loopback binding.           |
| `demo`                                 | Run servers plus a static demo page for quick verification.                                             |
| `--print-config [agent]`               | Emit a ready-to-paste MCP client config block.                                                          |
| `--doctor`                             | Run diagnostic checks (config, ports, network, Node version).                                           |
| `install [--ws-port N] [--mcp-port N]` | Install the daemon: generate/persist tokens, write the service definition, load it.                     |
| `uninstall`                            | Unload and remove the service link; **preserves** `~/.brijio/`.                                         |
| `start` / `stop` / `restart`           | Wrap `launchctl load/unload` (macOS) or `systemctl --user start/stop/restart` (linux).                  |
| `status`                               | Report daemon loaded state, config/binary paths, and WS/MCP health probes.                              |
| `logs [--lines N] [--live]`            | Tail `~/.brijio/brijio.log` (macOS) or `journalctl --user -u brijio.service` (linux); `--live` follows. |

`planDaemonInstall()` materialises the `~/.brijio/` layout:

```
~/.brijio/
├── .env                 # persistent tokens + ports, mode 0600
├── .env.example         # written on first install if missing
├── bin/brijio           # shell wrapper → exec node <resolved-binary> "$@"
└── brijio.log           # macOS daemon log (stdout+stderr)
```

- On **macOS** it writes a launchd plist `com.redvex.brijio` to
  `~/.brijio/com.redvex.brijio.plist` and symlinks it into
  `~/Library/LaunchAgents/`. The plist sets `RunAtLoad` and `KeepAlive` to true,
  `WorkingDirectory` to `~/.brijio`, and redirects both streams to
  `~/.brijio/brijio.log`; it deliberately carries **no** `EnvironmentVariables`
  — `.env` is the single source of truth, keeping tokens out of the
  user-readable plist.
- On **linux** it writes a systemd **user** unit `brijio.service` to
  `~/.brijio/brijio.service` and symlinks it into
  `~/.config/systemd/user/`. The unit uses `EnvironmentFile=%h/.brijio/.env`,
  `Restart=on-failure`, `RestartSec=5`, and `WantedBy=default.target`, so no
  `sudo` is required.

Install is idempotent: an existing `~/.brijio/.env` is parsed and its tokens
preserved; only missing tokens are generated, and `--ws-port`/`--mcp-port`
override existing port values. The binary path is resolved at install time
(`resolveCurrentBinaryPath()`) and baked into the service definition via the
`bin/brijio` wrapper, avoiding `npx` resolution lag on every start; the ADR
notes the npx-cache-pruning risk and recommends a global install or `npm link`
for production.

`uninstall` unloads the service and removes the link but leaves `~/.brijio/`
intact (it prints the `rm -rf` command for full removal). `getDaemonStatus()`
reports `loaded` (via `launchctl list` / `systemctl --user is-active`), probes
both `/health` endpoints, and returns the config and binary paths; `formatStatus()`
renders them as a fixed-width table.

## Network Detection and `--print-config`

### Network detection (`servers/mcp/src/network.ts`, ADR 0038)

`detectNetworkPaths()` probes three reachability paths and chooses a `bestHost`
with priority **Tailscale > mDNS > localhost**:

- **Tailscale** — `detectTailscale()` runs `tailscale status --json` (2 s
  timeout) and extracts the first `TailscaleIPs` entry in the CGNAT range
  `100.64.0.0/10` (`isTailscaleIP()`). `detectTailscaleInterface()` is a
  fallback that scans `os.networkInterfaces()` for a `100.64.0.0/10` address
  even when the CLI is not on `PATH`; the CLI result is preferred, with the
  interface scan as a fallback.
- **mDNS** — `detectMdns()` resolves `<hostname>.local` via `dns.resolve()`
  (native on macOS; needs avahi-daemon/systemd-resolved on linux).
- **Local** — `127.0.0.1` is always included.

The returned `NetworkPaths.addresses` list drives the multi-row URL display in
the startup banner and `--print-config`. Detection is best-effort: failures are
swallowed so they never block startup.

These friendly-host behaviours originate in
[ADR 0025 (Tailscale)](../docs/architecture/decisions/0025-tailscale-friendly-mcp-http-hosts.md)
and [ADR 0026 (`.local`)](../docs/architecture/decisions/0026-local-domain-friendly-mcp-http-hosts.md),
which make `MCP_HTTP_ALLOWED_HOSTS`/`MCP_HTTP_ALLOWED_ORIGINS` accept `*.ts.net`
and `*.local` suffixes — always as a convenience, never as a substitute for the
`MCP_HTTP_AUTH_TOKEN` boundary.

### `--print-config` (`servers/mcp/src/print-config.ts`, ADR 0038)

`brijio --print-config [agent]` emits a ready-to-copy config block for a
specific MCP client, choosing the MCP/WS URL host from `detectNetworkPaths()`
(or `127.0.0.1` in `--dev`). The config goes to **stdout**; a one-line hint about
where to paste it goes to **stderr**. With no `agent` argument and a TTY it
shows `formatInteractivePrompt()` (a numbered menu); without a TTY it falls
back to the widest-compatible `mcpServers` JSON.

Supported agents (`AGENTS`): claude-desktop, cursor, vscode, cline, codex,
hermes, claude-code, gemini, windsurf, zed, continue, goose. Formatters produce
the shape each tool expects:

- **claude-desktop / cursor / cline** — `mcpServers.brijio` JSON with
  `url` + `Authorization: Bearer` header.
- **vscode** — a `servers` block with `type: "http"`.
- **codex / claude-code / gemini** (`print-config-commands.ts`) — a shell
  command (`codex mcp add …`, `claude mcp add --transport http …`,
  `gemini mcp add …`); codex references the token via an env-var name to avoid
  embedding the secret in the command.
- **hermes** — YAML; **windsurf** — `mcpServers` with `${env:...}` interpolation;
  **zed** — `context_servers`; **continue** — YAML with metadata.
- **goose** — instructional only: Goose supports stdio-only MCP, so it prints a
  workaround note pointing at a stdio-to-HTTP bridge.

Ephemeral (auto-generated) tokens are annotated `# [ephemeral — changes on
restart]` in the relevant formatters so users know to persist them.

## Docker Deployment

ADR 0035 collapses the former two-image/two-container setup into a single
combined image that runs both servers under [s6-overlay](https://github.com/just-containers/s6-overlay)
in one container. See
[ADR 0035](../docs/architecture/decisions/0035-combined-docker-image-and-npm-package.md).

### `Dockerfile` (combined image)

A two-stage build:

1. **Build stage** (`node:22-alpine`) — `pnpm install --filter @brijio/mcp...`,
   then `pnpm --filter @brijio/mcp build` (tsup) to produce bundled `dist/`.
2. **Runtime stage** (`node:22-alpine`) — installs s6-overlay v3.2, copies
   `dist/` and `package.json`, strips `workspace:*` dependencies before
   `npm install --omit=dev` (only `ws`, `zod`, and
   `@modelcontextprotocol/sdk` remain external), copies
   `docker/s6-rc.d/`, and sets `ENTRYPOINT ["/init"]`.

Default `ENV` mirrors the `.env` defaults; `EXPOSE 8787 8788`. Auto-generated
tokens are printed to stdout on first startup and should be persisted by
setting `BRIJIO_PAIRING_TOKEN` / `MCP_HTTP_AUTH_TOKEN` explicitly.

### s6 service

`docker/s6-rc.d/brijio/` is a single `longrun` service whose `run` script is:

```sh
#!/command/with-contenv sh
cd /app
exec node dist/bin/brijio.js
```

There is **one** s6 service, not two: the Node.js `brijio.js` entry point starts
both servers in-process (token auto-generation, banner, graceful shutdown). The
MCP server reaches the WS companion at `ws://127.0.0.1:8787` because both share
the container's network namespace.

### `docker-compose.yml` profiles

The compose file defines three services, each gated by a profile so `docker
compose up` with no profile starts nothing:

| Service         | Profile          | Notes                                                                                                                                                     |
| --------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `brijio`        | `runtime`        | Builds the combined image; maps `8787`/`8788`; reads `BRIJIO_PAIRING_TOKEN` / `MCP_HTTP_AUTH_TOKEN` from the host env (empty → container auto-generates). |
| `browserbridge` | `legacy-runtime` | `extends: brijio` — same image/ports, retained as the old name for the transition.                                                                        |
| `test-page`     | `test`           | `nginx:1.27-alpine` serving `clients/test-page` on `${TEST_PAGE_PORT:-8080}`.                                                                             |

Typical invocations (derive from the file; do not assume a profile exists):

```sh
# Combined runtime
docker compose --profile runtime up
# Legacy-named runtime (same image)
docker compose --profile legacy-runtime up
# Test page only (nginx), no servers
docker compose --profile test up test-page
```

Because `browserbridge` `extends` `brijio`, the `legacy-runtime` and `runtime`
profiles must not be enabled simultaneously — both would bind the same host
ports. Inside the container, binding `127.0.0.1` is unreachable from the host
even with `-p` port mapping; Docker deployments use the default `0.0.0.0` and
rely on the auth tokens for security, or run with `--network=host`.

## Quick Reference

| Goal                           | Command                                       |
| ------------------------------ | --------------------------------------------- |
| First-run dev (interactive)    | `pnpm dev`                                    |
| Non-interactive dev / CI       | `pnpm dev --yes` (or `CI=true`)               |
| Targeted dev (no orchestrator) | `pnpm dev:ws` / `pnpm dev:mcp`                |
| Manual pairing token           | `pnpm token`                                  |
| Run the published binary       | `npx @brijio/mcp` (alias `browserbridge`)     |
| Loopback-only run              | `brijio --dev`                                |
| Demo (servers + demo page)     | `brijio demo`                                 |
| Agent config block             | `brijio --print-config [agent]`               |
| Diagnostics                    | `brijio --doctor`                             |
| Install daemon                 | `brijio install [--ws-port N] [--mcp-port N]` |
| Daemon lifecycle               | `brijio start \| stop \| restart \| status`   |
| Daemon logs                    | `brijio logs [--lines N] [--live]`            |
| Docker runtime                 | `docker compose --profile runtime up`         |

### Related pages

- [MCP Server](architecture/mcp-server.md) — the MCP HTTP server, transport, and tools.
- [WebSocket Relay](architecture/websocket-relay.md) — the companion relay and extension pairing.
- [Quickstart](quickstart.md) — end-to-end first-run walkthrough.
- [Security](security.md) — auth-token boundaries and host/origin validation.
- [Workflows](workflows.md) — request lifecycle and control flow.
