# Quickstart

Get from zero to a working chat session in under 15 minutes.

## Prerequisites

| Requirement | Minimum | Verify |
|-------------|---------|--------|
| Operating system | macOS 11+, Windows 10+, Ubuntu 20.04+ | — |
| RAM | 4 GB (8 GB recommended) | — |
| Disk space | 1 GB free | — |
| AI provider account | Any supported provider | — |

ClawX bundles Node.js inside Electron. You do **not** need to install Node.js, Python, or the `openclaw` npm package separately.

## Step 1 — Download ClawX

Go to the [Releases page](https://github.com/ValueCell-ai/ClawX/releases) and download the installer for your platform:

| Platform | File |
|----------|------|
| Windows | `ClawX-x.y.z-Setup.exe` |
| macOS | `ClawX-x.y.z.dmg` |
| Linux | `ClawX-x.y.z.AppImage` |

Run the installer. On macOS, drag ClawX to Applications. On Windows, run the `.exe` installer.

## Step 2 — Launch ClawX

Open ClawX. The Setup Wizard appears automatically on first launch.

Expected output: a window with the "Welcome to ClawX" screen and a 4-step progress indicator at the top.

## Step 3 — Welcome screen

Select your preferred language, then click **Next**.

## Step 4 — Environment Check

ClawX verifies three things:

1. **Node.js Runtime** — always passes (bundled inside Electron)
2. **OpenClaw Package** — always passes on a proper install (bundled inside the app)
3. **Gateway Service** — ClawX starts the Gateway automatically; this check turns green once it's running

Wait for all three checks to show green checkmarks, then click **Next**.

If the Gateway check stays yellow for more than 30 seconds, click **Start Gateway** and wait. If it turns red, see [Troubleshooting](../troubleshooting/setup-issues.md).

## Step 5 — Installing components

ClawX installs the Python runtime environment (`uv`) needed to run skills. A progress bar shows installation status. This step completes automatically — do not close the window.

Expected time: 1–3 minutes depending on network speed.

## Step 6 — Setup complete

All components are installed and the Gateway is running. Click **Get Started**.

## Step 7 — Add an AI provider

You land on the Chat page, but you need an API key before sending a message.

1. Click **Settings** (gear icon in the sidebar)
2. Select **AI Providers**
3. Click **Add Provider**
4. Choose your provider (Anthropic, OpenAI, DeepSeek, etc.)
5. Paste your API key
6. Click **Validate & Save**

Your key is stored in the OS native keychain — it never leaves your machine.

## Step 8 — Send your first message

Click **Chat** in the sidebar. Type a message and press Enter.

Expected result: the AI responds within a few seconds and the response appears in the chat thread.

---

## What's next

- [Connect a messaging channel](../overview/key-concepts.md#channel) (Telegram, Discord, etc.) from the **Channels** page
- [Install additional skills](../overview/key-concepts.md#skill) from the **Skills** page
- [Schedule automated tasks](../overview/key-concepts.md#cron-job) from the **Cron** page
- Read the [Onboarding Deep-Dive](onboarding.md) to understand exactly what happened during setup
