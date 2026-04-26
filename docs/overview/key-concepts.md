# Key Concepts

Every term used across the ClawX documentation is defined here.

---

**OpenClaw** — The open-source AI agent runtime that ClawX wraps. It is a Node.js package (`openclaw` on npm) that exposes a WebSocket gateway, executes skills, and routes messages to/from AI providers and messaging channels. ClawX bundles a specific version of OpenClaw and never requires a separate installation.

**Gateway** — The OpenClaw server process that ClawX starts and supervises. It listens on `localhost:18789` by default and accepts WebSocket connections using a token-authenticated JSON-RPC-like protocol. "Gateway running" means this process is alive and connected. Every feature in ClawX — chat, cron jobs, channel messages — requires the Gateway to be running.

**Gateway Token** — A randomly generated secret that ClawX creates on first launch. It is passed to the Gateway via `--token` on startup and sent by the UI on every WebSocket connection. This prevents other local processes from connecting to your Gateway.

**Electron Main Process** — The privileged half of the ClawX app. It runs Node.js with full OS access, owns the Gateway subprocess, reads/writes files, and holds API keys. The UI (Renderer) never has direct file-system or keychain access; it always asks Main via IPC.

**Renderer Process** — The sandboxed half of ClawX that renders the React UI. It communicates with Main via IPC and with the Gateway indirectly through a Main-process HTTP proxy. This keeps CORS and security boundaries clean.

**IPC (Inter-Process Communication)** — The message channel between Renderer and Main, implemented with Electron's `ipcRenderer`/`ipcMain`. Every call from the UI that needs OS capabilities (open a folder, read a keychain secret, start the Gateway) goes over IPC.

**Provider** — An AI service that supplies the language model. Examples: Anthropic, OpenAI, DeepSeek, Ollama (local). Each provider has a type, an API key (stored in the OS keychain), and optionally a custom base URL. The selected default provider is injected as an environment variable when the Gateway starts, so OpenClaw can make model calls.

**Skill** — A self-contained capability bundle that extends what the AI agent can do. Skills are installed to `~/.openclaw/skills/` and executed by the Gateway's Python runtime. Examples: `file-tools`, `terminal`, `pdf`, `tavily-search`. Skills are discovered and managed from the Skills page.

**Channel** — A messaging platform integration (Telegram, WeChat, Discord, DingTalk, Feishu, etc.) that lets an AI agent send and receive messages outside the ClawX UI. Channels are configured in the Channels page and stored in `~/.openclaw/openclaw.json`. Channel plugins live in `~/.openclaw/extensions/`.

**Cron Job** — A scheduled task that runs an AI agent automatically on a time-based trigger. Cron jobs are stored as `jobs.json` inside the OpenClaw config directory and executed by the Gateway.

**Setup Wizard** — The four-step flow shown on first launch. It checks the environment (Node.js, OpenClaw package, Gateway), installs the Python runtime via `uv`, and marks setup as complete so subsequent launches go directly to the Chat page.

**`uv`** — A fast Python package manager written in Rust that ClawX uses to bootstrap the managed Python environment required by skills. The Setup wizard's "Installing" step calls `uv:install-all` to download and configure `uv` and its Python environment.

**Config directory (`~/.openclaw/`)** — Where OpenClaw stores all its persistent state: `openclaw.json` (runtime config), `skills/` (installed skill packages), `extensions/` (channel plugins), `sessions/` (conversation history). ClawX reads this directory to sync settings and write plugin upgrades before each Gateway launch.

**ClawX data directory** — Platform-specific Electron `userData` path (e.g. `%APPDATA%\ClawX` on Windows). Stores ClawX-specific settings (theme, language, setup state, gateway token), logs, and the device identity file. Separate from `~/.openclaw/`.

**Device Identity** — A UUID and key pair stored in the ClawX data directory (`clawx-device-identity.json`). Used in the WebSocket handshake so the Gateway can identify the connecting client.

**Host API Server** — A small HTTP server that Electron Main runs internally (separate from the Gateway). The Renderer calls it for ClawX-specific operations (reading logs, checking app version, managing providers) that don't involve the Gateway.

**OpenClaw Doctor** — The `openclaw doctor` command that ClawX can invoke automatically when the Gateway fails to start. It diagnoses and repairs broken config files. Accessible in the UI at **Settings → Advanced → Developer → Run OpenClaw Doctor**.
