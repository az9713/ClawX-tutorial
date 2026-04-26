# Gateway Internals

The OpenClaw Gateway is the heart of ClawX. This document explains how ClawX starts, supervises, communicates with, and recovers the Gateway process.

## What the Gateway is

The Gateway is OpenClaw running in server mode: `openclaw gateway --port 18789 --token <secret>`. It is a Node.js process launched by Electron as a `UtilityProcess` (Electron's sandboxed child process type). It:

- Accepts WebSocket connections from ClawX on `localhost:18789`
- Executes AI model calls on behalf of the UI
- Runs skills (Python subprocesses via `uv`)
- Manages channel connections (Telegram, Discord, WeChat, etc.)
- Reads all its config from `~/.openclaw/openclaw.json`

## Startup sequence

The `GatewayManager` class (`electron/gateway/manager.ts`) orchestrates the startup. The high-level flow is:

```
GatewayManager.start()
│
├── prepareGatewayLaunchContext()            // config sync + env prep
├── findExistingGatewayProcess(port=18789)   // is something already there?
│
├─── YES: connect to existing process
│         (e.g. app restarted but Gateway kept running)
│
└─── NO: startProcess()
          │
          ├── Spawns openclaw.mjs as Electron UtilityProcess
          ├── Passes --port, --token, --allow-unconfigured
          ├── Injects provider API keys as environment variables
          ├── Injects proxy settings as HTTP_PROXY / HTTPS_PROXY env vars
          │
          └── waitForGatewayReady()
                │
                ├── Polls WebSocket endpoint until it accepts connections
                └── connect() — WebSocket handshake, token auth
```

### Config sync before launch

Before spawning the process, `syncGatewayConfigBeforeLaunch()` runs a series of preparatory writes to `~/.openclaw/`:

| Operation | What it does |
|-----------|-------------|
| `syncProxyConfigToOpenClaw()` | Writes proxy settings from ClawX UI to OpenClaw's config |
| `sanitizeOpenClawConfig()` | Removes invalid fields that would cause Gateway startup failures |
| `cleanupStaleBuiltInExtensions()` | Deletes residual Discord/Telegram extension directories that override the Gateway's built-in versions |
| `ensureConfiguredPluginsUpgraded()` | Copies newer channel plugin versions from the app bundle into `~/.openclaw/extensions/` |
| `cleanupUnconfiguredChannelPlugins()` | Removes plugin directories for channels no longer in the config |
| `batchSyncConfigFields()` | Writes gateway token, browser config, and session-idle settings in one read/write cycle |

This sync happens on every Gateway launch, not just the first one. It ensures the config file always reflects the current ClawX settings even if it was edited externally.

### Environment variable injection

API keys are never written to `~/.openclaw/openclaw.json`. Instead, `loadProviderEnv()` reads keys from the OS keychain and injects them as environment variables for the Gateway process:

```
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
DEEPSEEK_API_KEY=sk-...
OPENCLAW_GATEWAY_TOKEN=<internal token>
```

This means your keys are only in memory while the Gateway is running — never on disk in the config file.

## Communication protocol

ClawX and the Gateway talk over WebSocket using a custom JSON protocol. There are two message directions:

### Renderer → Gateway (requests)

```json
{ "type": "req", "id": "uuid", "method": "chat.send", "params": { ... } }
```

### Gateway → Renderer (responses)

```json
{ "type": "res", "id": "uuid", "ok": true, "payload": { ... } }
{ "type": "res", "id": "uuid", "ok": false, "error": { "message": "..." } }
```

### Gateway → Renderer (events / notifications)

```json
{ "type": "event", "event": "chat.message", "payload": { ... } }
{ "type": "event", "event": "gateway.ready", "payload": {} }
```

The `gateway.ready` event signals that the Gateway's internal subsystems (skills, plugins) have finished initializing. The UI waits for this before enabling some features. If the event never arrives within 30 seconds, a fallback timer marks the Gateway as ready anyway to avoid indefinite blocking.

## Health monitoring

After connecting, `GatewayManager` starts two background monitors:

### WebSocket ping/pong heartbeat

ClawX sends a WebSocket ping every 30 seconds (60 seconds on Windows, which has more OS-level variability). If a pong doesn't arrive within 12 seconds (25 seconds on Windows), it counts as a miss. After 3 consecutive misses (5 on Windows), ClawX restarts the Gateway.

| Platform | Ping interval | Pong timeout | Max misses before restart |
|----------|---------------|--------------|--------------------------|
| macOS / Linux | 30 s | 12 s | 3 |
| Windows | 60 s | 25 s | 5 |

Windows uses more lenient values because Windows Defender scans and system update I/O can block the Node.js event loop long enough to delay pong responses — false positives would otherwise trigger unnecessary restarts.

### Connection state monitoring

`GatewayConnectionMonitor` tracks whether the WebSocket socket is alive. Any incoming message resets the liveness timer.

## Restart and recovery

### Automatic restart

When the Gateway process exits unexpectedly, the exit handler calls `scheduleReconnect()`, which retries with exponential backoff up to a configurable maximum number of attempts.

### Self-healing: OpenClaw Doctor

If the Gateway fails to start because `~/.openclaw/openclaw.json` is malformed, the startup orchestrator (`startup-orchestrator.ts`) automatically runs `openclaw doctor --json`. Doctor repairs the config file and the startup retries. This prevents a corrupted config from permanently breaking the app.

### In-process config reload

When you change a provider or channel setting in the UI, ClawX tries to reload the Gateway config without a full restart:

- **macOS / Linux:** sends `SIGUSR1` to the Gateway process, which triggers an in-process config reload. The process keeps running with the same PID.
- **Windows:** `SIGUSR1` is not supported; ClawX falls back to a full restart.

If the Gateway was just started (connected within the last 8 seconds), the reload is skipped entirely — the process already read the latest config on startup.

### Restart governor

To prevent infinite restart loops, a `GatewayRestartGovernor` tracks restart frequency. If restarts are happening too fast (e.g. a bad config causes crash loops), the governor suppresses further restarts and logs an error instead of hammering the system.

## Port and process ownership

The Gateway always listens on `localhost:18789`. Only one process should own this port at a time.

ClawX uses two layers of single-instance protection:
1. Electron's built-in single-instance lock (`app.requestSingleInstanceLock()`)
2. A local file lock in the ClawX data directory (fallback for environments where Electron's lock fails)

If you see Gateway issues, verify nothing else is listening on port 18789:

```bash
# macOS / Linux
lsof -nP -iTCP:18789 -sTCP:LISTEN

# Windows (PowerShell)
Get-NetTCPConnection -LocalPort 18789 -State Listen
```

## Closing the app

Clicking the window close button (`X`) hides ClawX to the system tray — it does **not** stop the Gateway or quit the app. The Gateway keeps running so channel messages and cron jobs continue working.

To fully shut down ClawX and stop the Gateway, use **Tray menu → Quit ClawX**.
