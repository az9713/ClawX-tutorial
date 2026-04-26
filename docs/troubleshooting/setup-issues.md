# Troubleshooting Setup Issues

Common problems during first launch and how to fix them.

---

## Gateway stays "Checking…" for more than 60 seconds

**Symptom:** The Environment Check step shows a spinning yellow icon next to "Gateway Service" and never turns green.

**Causes and fixes:**

1. **Something else is already using port 18789.** Check:

   ```bash
   # macOS / Linux
   lsof -nP -iTCP:18789 -sTCP:LISTEN

   # Windows (PowerShell)
   Get-NetTCPConnection -LocalPort 18789 -State Listen
   ```

   If a process is listed, kill it, then click **Re-check** in the wizard.

2. **A previous ClawX instance is still running.** On Windows, check the system tray for a ClawX icon. Right-click → **Quit ClawX**. Then relaunch.

3. **Antivirus software is blocking the subprocess.** Windows Defender and similar tools sometimes quarantine newly extracted executables. Check your antivirus quarantine log. If ClawX's bundled `node.exe` or `openclaw.mjs` appears there, restore and whitelist it, then restart ClawX.

4. **First launch on Windows with a long path.** Some Windows systems have MAX_PATH restrictions. Enable long paths in Windows settings or move ClawX to a shorter install path.

---

## "OpenClaw package not found" error

**Symptom:** The Environment Check step shows a red error under "OpenClaw Package" with a path like `C:\...\resources\openclaw`.

**Cause:** The app was not properly installed or the installation was interrupted.

**Fix:** Uninstall ClawX completely, then re-download and reinstall the latest release from the [Releases page](https://github.com/ValueCell-ai/ClawX/releases). Do not extract the installer into a folder with special characters or very long paths.

---

## Installing step fails with "Unknown error" or hangs indefinitely

**Symptom:** The progress bar stops before reaching 100%, skill items stay on "Installing…", and an error box appears (or the step never completes).

**Cause:** The Installing step calls `uv:install-all`, which downloads `uv` and sets up a Python environment. Network issues or firewall rules can block this download.

**Fixes:**

1. **Check internet connectivity.** `uv` needs to download from the internet on first install. Verify your connection.

2. **Set a proxy.** If you're behind a corporate proxy, configure it before this step: go back to the Welcome screen, then open **Settings → Gateway → Proxy** from another app window (or skip setup first and configure proxy from Settings, then run the environment setup again via Developer Mode).

3. **Skip and retry later.** Click **Skip this step**. You can trigger environment setup again later from **Settings → Advanced → Developer**. Skipping only means Python-based skills won't work until the setup completes.

4. **View logs.** On the Environment Check step, click **View Logs** to see what error `uv:install-all` produced. Common causes: `ECONNREFUSED` (firewall blocking `pypi.org`), `ENOSPC` (insufficient disk space), or permission errors on the ClawX data directory.

---

## Gateway shows "error" state with a config message

**Symptom:** Gateway check turns red with a message like "Invalid config" or the Gateway starts and immediately stops.

**Cause:** `~/.openclaw/openclaw.json` has become invalid — either from a failed edit, a version mismatch, or a partial write.

**Fix:** ClawX automatically runs `openclaw doctor` to repair the config when it detects this condition (the startup recovery mechanism). If automatic repair fails:

1. Open **Settings → Advanced → Developer Mode**
2. Click **Run OpenClaw Doctor**
3. Review the output and click **Restart Gateway**

If the problem persists, rename or delete `~/.openclaw/openclaw.json`. ClawX will create a fresh one on the next Gateway launch. You will need to re-configure any channels you had set up.

---

## Setup wizard appears on every launch (setup never completes)

**Symptom:** After clicking "Get Started", the next launch shows the wizard again.

**Cause:** `setupComplete` is not being persisted, which usually means the ClawX data directory is read-only or the app is running without write access to its `userData` path.

**Fix:**

1. Check permissions on the ClawX data directory:
   - Windows: `%APPDATA%\ClawX\`
   - macOS: `~/Library/Application Support/ClawX/`
   - Linux: `~/.config/ClawX/`

2. Ensure the current user has write access to that directory.

3. If running ClawX as a different user than expected, the data directory may be in a different location. Check the logs (click **View Logs** on the Environment Check step) for the `userData` path in use.

---

## Chat page works but skills fail with Python errors

**Symptom:** You can chat with the AI, but file-processing or code-execution skills return errors like "Python not found" or "uv not available".

**Cause:** The Installing step was skipped or failed.

**Fix:**

1. Open **Settings → Advanced → Developer Mode**
2. Click **Install Python Environment** (or equivalent trigger for `uv:install-all`)
3. Wait for completion, then restart the Gateway

Alternatively, close ClawX, run the wizard from scratch by deleting the `setupComplete` key from the settings file, and relaunch.

---

## Logs location

All ClawX application logs (including Gateway stderr) are written to:

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\ClawX\logs\` |
| macOS | `~/Library/Application Support/ClawX/logs/` |
| Linux | `~/.config/ClawX/logs/` |

From inside ClawX, you can reach the log directory at any time: **Setup wizard → Environment Check → View Logs → Open Log Folder**, or from the main app: **Settings → Advanced → Developer → Open Log Folder**.

---

## Getting more help

- **Discord community**: [discord.com/invite/84Kex3GGAh](https://discord.com/invite/84Kex3GGAh)
- **GitHub Issues**: [github.com/ValueCell-ai/ClawX/issues](https://github.com/ValueCell-ai/ClawX/issues)
- When filing an issue, attach the contents of your log directory and the output of **Run OpenClaw Doctor** if available.
