# What is ClawX?

ClawX is a desktop GUI for OpenClaw. It gives you a full AI-agent workspace — chat, scheduled tasks, channel integrations, skill management — without touching a terminal.

## The one-sentence mental model

> OpenClaw is the engine; ClawX is the dashboard.

OpenClaw is an open-source AI agent runtime that runs as a local Node.js process. It handles model calls, skill execution, channel routing, and persistence. It was designed as a headless tool operated via CLI.

ClawX wraps that runtime in an Electron application. When you click "Start Chat", ClawX starts OpenClaw in the background, keeps it alive, and forwards every request and response through a local WebSocket connection.

## Why does ClawX exist?

OpenClaw requires users to:

- Install Node.js and Python
- Manage YAML config files manually
- Run `openclaw gateway` from a terminal
- Install skills via `npm` or `pip`

ClawX removes every one of those steps. It ships OpenClaw bundled inside the app, manages the runtime lifecycle automatically, and exposes all configuration through a visual interface.

## Architecture at a glance

```
┌─────────────────────── ClawX Desktop App ────────────────────────┐
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  Electron Main Process                                        │ │
│  │  • Owns the app window, tray icon, auto-update               │ │
│  │  • Launches and supervises the OpenClaw Gateway process       │ │
│  │  • Syncs config to ~/.openclaw/ before each Gateway start     │ │
│  │  • Stores API keys in the OS native keychain                  │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                         │ Electron IPC                             │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  React UI (Renderer Process)                                  │ │
│  │  • Setup wizard, Chat, Models, Channels, Skills, Cron         │ │
│  │  • Reads state from Zustand stores                            │ │
│  │  • All backend calls go through a unified api-client layer    │ │
│  └──────────────────────────────────────────────────────────────┘ │
└────────────────────────────┬──────────────────────────────────────┘
                             │ WebSocket (localhost:18789)
┌────────────────────────────▼──────────────────────────────────────┐
│  OpenClaw Gateway (child UtilityProcess)                           │
│  • AI model calls and streaming                                    │
│  • Skill and plugin execution (Python via uv)                      │
│  • Channel connections (Telegram, WeChat, Discord, …)              │
│  • Reads config from ~/.openclaw/openclaw.json                     │
└───────────────────────────────────────────────────────────────────┘
```

## How it all fits together

1. **App launches** → Electron Main reads stored settings, syncs them to `~/.openclaw/openclaw.json`, then starts the OpenClaw Gateway as a child `UtilityProcess`.
2. **Setup wizard** → Checks the Gateway started correctly, installs the Python environment (via `uv`), and installs default skills.
3. **Normal use** → Every chat message, skill invocation, or channel event travels over a WebSocket between the Renderer and the Gateway. The Renderer never calls the Gateway HTTP API directly; it always goes through a Main-process proxy to avoid CORS issues.
4. **Config changes** → When you save a provider key or channel setting in the UI, ClawX writes to its own secure storage and then triggers a Gateway reload so the change takes effect without restarting the whole app.

## What ClawX does not change

ClawX does not fork or patch OpenClaw. The bundled `openclaw` package is the official npm release. All agent logic, model routing, and skill execution happen inside OpenClaw exactly as they would in a standalone install. ClawX only adds the GUI layer and process management on top.
