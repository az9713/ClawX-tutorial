# Onboarding Deep-Dive

This document explains exactly what ClawX does during each step of the Setup Wizard — what code runs, what files are created, and why each step exists. Read this if you're building on top of ClawX, debugging a stuck wizard, or just curious what "setting up" actually means.

## How the wizard is triggered

`App.tsx` checks a persisted boolean called `setupComplete` on every render:

```ts
// src/App.tsx
if (!setupComplete && !location.pathname.startsWith('/setup')) {
  navigate('/setup');
}
```

`setupComplete` starts as `false` in a fresh install and is stored in Electron's `userData` settings store. The wizard redirects every route to `/setup` until `markSetupComplete()` is called (either by finishing the last step or clicking "Skip Setup").

---

## Step 1 — Welcome (`STEP.WELCOME`)

**What the user sees:** ClawX logo, a language selector, and a bullet list of features.

**What ClawX does:**
- Reads the OS system locale and pre-selects the matching supported language (English, 简体中文, 日本語, Русский).
- Persists the chosen language to the settings store immediately via `setLanguage()`.
- Calls `i18n.changeLanguage()` to switch the UI without reloading.

**What is NOT done yet:** No Gateway operations, no file writes, no network calls.

**Advance condition:** Always — the Next button is immediately enabled.

---

## Step 2 — Environment Check (`STEP.RUNTIME`)

**What the user sees:** Three status rows (Node.js, OpenClaw Package, Gateway Service) with spinning or checkmark icons.

**What ClawX does:**

### Check 1: Node.js Runtime

This check is trivially always green. Because ClawX is an Electron app, Node.js is always available. The check exists to make the flow explicit and visible to users who might wonder if they need to install Node.js separately.

```ts
// src/pages/Setup/index.tsx
setChecks((prev) => ({
  ...prev,
  nodejs: { status: 'success', message: t('runtime.status.success') },
}));
```

### Check 2: OpenClaw Package

ClawX calls `invokeIpc('openclaw:status')` which runs in Electron Main and calls `getOpenClawStatus()` from `electron/utils/paths.ts`. This checks two things:

1. Does `{resourcesPath}/openclaw/package.json` exist? (packaged build) or `node_modules/openclaw/package.json`? (dev build)
2. Does the `dist/` subdirectory exist inside that package?

If either is missing, this check fails with the exact path that wasn't found — this is a packaging error, not a user error.

### Check 3: Gateway Service

The Gateway starts automatically when ClawX launches (in `App.tsx`'s `useEffect` → `initGateway()`). The check reads `useGatewayStore.getState().status.state` and maps it:

| Gateway state | Check display |
|--------------|---------------|
| `running` | Green — "Running on port 18789" |
| `starting` | Yellow spinner — "Starting…" |
| `reconnecting` | Yellow spinner — "Starting…" |
| `error` | Red — error message + "Start Gateway" button |
| `stopped` | Yellow spinner — "Waiting for gateway…" |

The check has a 600-second timeout before it gives up and turns red. In practice the Gateway starts in 5–30 seconds; the long timeout accommodates slow machines and first-run Python environment setup.

**Advance condition:** All three checks must be green. The Next button is disabled until `runtimeChecksPassed` is `true`.

---

## Step 3 — Installing (`STEP.INSTALLING`)

**What the user sees:** A progress bar and a list of five components (OpenCode, Python Environment, Code Assist, File Tools, Terminal) all moving through pending → installing → installed.

**What ClawX actually installs:**

Despite the five named components in the UI, the entire step is a single IPC call:

```ts
const result = await invokeIpc('uv:install-all')
```

This calls `electron/utils/uv-setup.ts` in Main, which:

1. Downloads `uv` (a Rust-based Python package manager) to the ClawX data directory if not already present
2. Creates a managed Python virtual environment using `uv venv`
3. Installs required Python packages into that environment

The five named components in the UI are display labels only — they all succeed or fail together as one operation. This design keeps the UI informative without requiring five separate install steps.

**Why `uv` instead of system Python?**

ClawX uses `uv` to create an isolated, managed Python environment under its own data directory. This means:
- No conflict with any system Python or conda environment
- Works on machines with no Python installed at all
- Reproducible across OS versions

**Auto-advance:** When `invokeIpc('uv:install-all')` resolves successfully, `handleInstallationComplete()` is called and after a 1-second pause, `currentStep` advances to the Complete step automatically. There is no manual Next button during this step.

**Skip:** A "Skip this step" button is available. Clicking it advances the wizard without installing `uv`. This is useful for machines where network access to PyPI is blocked — skills that require Python will fail later, but the rest of ClawX works fine.

**Separate pre-installed skills:**

In addition to the wizard's `uv:install-all`, Electron Main runs two other skill installation routines on every app launch (before the wizard, in `electron/main/index.ts`):

- `ensureBuiltinSkillsInstalled()` — deploys skills bundled inside the app package (pdf, xlsx, docx, pptx document processors) to `~/.openclaw/skills/`
- `ensurePreinstalledSkillsInstalled()` — deploys pre-selected skill bundles to `~/.openclaw/skills/`

These happen silently in the background and are not part of the wizard UI. They run on every launch so that skills stay up-to-date when the app is updated.

---

## Step 4 — Complete (`STEP.COMPLETE`)

**What the user sees:** A summary card showing what was installed and Gateway status.

**What ClawX does:**

Nothing — this is a read-only confirmation screen. It reads `installedSkills` (passed down from the Installing step) and `useGatewayStore((state) => state.status)` to display current Gateway status.

**Finishing the wizard:**

Clicking **Get Started** calls:

```ts
markSetupComplete();      // sets setupComplete = true in persisted store
toast.success('Setup Complete!');
navigate('/');            // redirects to Chat page
```

`markSetupComplete()` is the only action that permanently ends the wizard. On the next app launch, `setupComplete` is `true` so the wizard is skipped entirely.

---

## Full onboarding timeline

Here is everything that happens from double-clicking the app icon to the first chat response, in sequence:

```
App launches
│
├── Electron Main starts
│   ├── Acquires single-instance lock (prevents duplicate app windows)
│   ├── Creates main browser window
│   ├── Starts Host API Server (internal HTTP, used by Renderer for ClawX-specific calls)
│   ├── ensureBuiltinSkillsInstalled() — deploys bundled skill packages to ~/.openclaw/skills/
│   ├── ensurePreinstalledSkillsInstalled() — deploys preselected skills
│   └── Registers IPC handlers
│
├── Renderer loads (React app bootstraps)
│   ├── initSettings() — loads persisted settings (theme, language, setupComplete)
│   ├── initGateway() — triggers Gateway startup
│   └── setupComplete is false → navigate('/setup')
│
├── Gateway startup (runs in background while wizard is visible)
│   ├── prepareGatewayLaunchContext()
│   │   ├── syncGatewayConfigBeforeLaunch()
│   │   │   ├── syncProxyConfigToOpenClaw() — writes proxy to ~/.openclaw/openclaw.json
│   │   │   ├── sanitizeOpenClawConfig() — fixes malformed config fields
│   │   │   ├── cleanupStaleBuiltInExtensions() — removes overriding copies of Discord/Telegram
│   │   │   ├── ensureConfiguredPluginsUpgraded() — copies channel plugins to ~/.openclaw/extensions/
│   │   │   └── batchSyncConfigFields() — writes gateway token and session settings
│   │   ├── loadProviderEnv() — reads API keys from OS keychain, injects as env vars
│   │   └── resolveChannelStartupPolicy() — skips channel init if none configured
│   ├── findExistingGatewayProcess() — checks if a Gateway is already running on port 18789
│   ├── (if not found) startProcess() — spawns openclaw.mjs as Electron UtilityProcess
│   ├── waitForGatewayReady() — polls until WebSocket responds
│   └── connect() — WebSocket handshake with token auth
│
├── Setup Wizard — Step 1 (Welcome)
│   └── User selects language → Next
│
├── Setup Wizard — Step 2 (Environment Check)
│   ├── Node.js check: always passes
│   ├── OpenClaw check: confirms openclaw package exists in app resources
│   ├── Gateway check: reads store state set by background startup above
│   └── All green → Next
│
├── Setup Wizard — Step 3 (Installing)
│   ├── invokeIpc('uv:install-all')
│   │   ├── Downloads uv binary
│   │   ├── Creates managed Python venv
│   │   └── Installs Python dependencies
│   └── Auto-advances on success
│
├── Setup Wizard — Step 4 (Complete)
│   └── User clicks "Get Started" → markSetupComplete() → navigate('/')
│
├── User lands on Chat page
│   └── Settings → AI Providers → adds provider key → key stored in OS keychain
│
└── First chat message
    ├── Renderer sends request via api-client
    ├── Main proxies to Gateway WebSocket
    ├── Gateway calls AI provider API (using injected key from env)
    └── Response streams back through Gateway → Main → Renderer → UI
```

---

## What "Skip Setup" does

Clicking **Skip Setup** on any step calls `markSetupComplete()` and navigates to `/`. The Gateway may still be starting in the background. Chat will work as soon as the Gateway reaches `running` state. The Python environment will not be installed, which means skills requiring Python (file processing, code execution) will fail until you run the Installing step manually or trigger it by visiting **Settings → Developer**.
