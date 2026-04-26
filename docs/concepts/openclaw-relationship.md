# ClawX ↔ OpenClaw Relationship

This document covers exactly how the two projects relate: what files each one owns, how ClawX drives OpenClaw's configuration, and what you can expect when upgrading either component.

## Ownership model

ClawX and OpenClaw each own distinct parts of the file system:

```
OS Home (~/)
├── .openclaw/                    ← OpenClaw's territory
│   ├── openclaw.json             ← Primary runtime config (ClawX writes this)
│   ├── skills/                   ← Installed skill packages
│   │   ├── pdf/
│   │   ├── xlsx/
│   │   └── ...
│   ├── extensions/               ← Channel plugins
│   │   ├── wecom/
│   │   ├── feishu-openclaw-plugin/
│   │   └── openclaw-weixin/
│   └── sessions/                 ← Conversation history
│
└── .clawx/ (or %APPDATA%\ClawX\) ← ClawX's territory
    ├── settings.json             ← Theme, language, setupComplete, gatewayToken
    ├── clawx-device-identity.json ← WebSocket auth identity
    ├── logs/                     ← Application logs
    └── ...
```

**Rule of thumb:** `~/.openclaw/` is read/written by both ClawX and OpenClaw. `~/.clawx/` (or the platform userData path) is only used by ClawX.

## Where OpenClaw lives in the app bundle

OpenClaw is distributed as an npm package. ClawX bundles it at build time:

| Mode | Location |
|------|----------|
| Packaged (released app) | `{app}/Contents/Resources/openclaw/` (macOS) or `resources\openclaw\` (Windows/Linux) |
| Development (`pnpm dev`) | `node_modules/openclaw/` |

The entry point is always `openclaw.mjs` inside that directory. ClawX never installs OpenClaw from npm at runtime — it uses the version baked into the app package.

## What ClawX writes to `~/.openclaw/openclaw.json`

ClawX does not let users edit `openclaw.json` directly (in normal mode). Instead, every UI action that affects Gateway behaviour is translated into a config write by ClawX before the next Gateway launch.

The fields ClawX manages:

| Field | Set by | Written when |
|-------|--------|-------------|
| `mcpServers.openclaw-gateway.token` | ClawX (randomly generated) | Every launch — ensures Gateway token stays consistent |
| `proxy` | Settings → Gateway → Proxy | Every launch (via `syncProxyConfigToOpenClaw`) |
| `channels.*` | Settings → Channels | When user saves a channel config |
| `plugins.allow[]` | Automatic | When a channel plugin is installed |
| `browser` | Internal | Every launch (via `batchSyncConfigFields`) |
| `sessionIdle` | Internal | Every launch |

ClawX also performs a sanitize pass before launch (`sanitizeOpenClawConfig()`) that removes fields it knows are invalid in the current OpenClaw version. This protects against stale config that was written by an older ClawX or OpenClaw version.

## Channel plugins: auto-install and upgrade

Channels that require external plugins (WeChat via `@tencent-weixin/openclaw-weixin`, DingTalk via `@soimy/dingtalk`, Wecom, Feishu) need their plugin directories present in `~/.openclaw/extensions/` before the Gateway starts.

ClawX handles this automatically:

1. **On every Gateway launch**, ClawX reads `openclaw.json` to find which channels are configured.
2. For each configured channel that has a bundled plugin, ClawX compares the installed version in `~/.openclaw/extensions/<plugin>/` against the bundled version in the app's resources.
3. If the bundled version is newer (or no version is installed), ClawX copies the plugin into place before starting the Gateway.
4. For channels that are no longer configured, ClawX removes their plugin directory so the Gateway does not scan stale manifests.

The comparison is version-string based. If the version strings match, only a manifest ID fix-up runs (to correct any plugin IDs that older ClawX versions may have written incorrectly).

Built-in channels (Discord, Telegram) are handled entirely inside OpenClaw itself in recent versions. If ClawX finds a stale copy of these in `~/.openclaw/extensions/`, it deletes it — the built-in version takes precedence.

## How API keys flow from ClawX to OpenClaw

OpenClaw expects AI provider API keys as environment variables (e.g. `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`). ClawX stores these in the OS keychain, not in any file.

Flow:

```
User saves key in ClawX Settings → AI Providers
        │
        ▼
OS keychain (e.g. Windows Credential Manager, macOS Keychain, libsecret)
        │
        ▼ (on every Gateway start)
loadProviderEnv() reads from keychain
        │
        ▼
Injected as env vars on the Gateway's UtilityProcess spawn
        │
        ▼
OpenClaw reads env vars and uses them for model calls
```

The keys are **never written to disk** in any file that OpenClaw reads. They live in memory only while the Gateway process is running.

## Upgrading OpenClaw

Because OpenClaw is bundled inside the ClawX app package, upgrading OpenClaw means upgrading ClawX. The OpenClaw version you're running is always the one that shipped with your installed ClawX version.

ClawX's auto-updater checks for new releases and applies them. After an update:

1. The new app package contains a newer `openclaw` bundle.
2. On next Gateway start, `syncGatewayConfigBeforeLaunch()` runs the sanitize pass which handles any config schema differences between versions.
3. Plugin versions are re-checked and upgraded to the bundled versions as needed.

You do not need to manually run `npm update openclaw` or any other package management command.

## Developer mode and `openclaw.json`

If you need direct access to the underlying config, enable **Settings → Advanced → Developer Mode**. This exposes:

- **OpenClaw Doctor**: runs `openclaw doctor --json` and shows diagnostic output in a panel, useful for inspecting and repairing the config.
- Advanced proxy overrides (HTTP Proxy, HTTPS Proxy, SOCKS/ALL_PROXY as separate fields).

You can also edit `~/.openclaw/openclaw.json` directly with a text editor. ClawX will read it on the next Gateway launch, sanitize it, and merge in any fields it manages. Edits to fields ClawX owns (like `proxy`) will be overwritten on the next launch.

## Relationship to `openclaw` CLI

ClawX auto-installs the `openclaw` CLI to your shell profile during startup (via `autoInstallCliIfNeeded()`). This gives you access to `openclaw` commands in your terminal alongside the GUI. The CLI and the GUI share the same `~/.openclaw/` config directory, so they operate on the same sessions and settings.

The CLI is installed from the bundled OpenClaw package — it is the same binary version running inside the Gateway.
