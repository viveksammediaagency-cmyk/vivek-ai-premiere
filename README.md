# VIVEK AI — Premiere Pro × Antigravity Team Edition (v2.0.0)

**VIVEK AI** connects Adobe Premiere Pro (2022–2027+) directly to **Antigravity** via MCP, with an animated SaaS UI, SHA-256 tamper protection, silent OTA UI/feature auto-updates, and team active-user monitoring.

## Team Installation (Windows & Mac)
1. Extract the shared ZIP (`VIVEK-AI-Premiere-v2.0.0.zip`).
2. **Windows:** Double-click **`Install_Windows.bat`** (automatically installs Python if missing, installs the Premiere CEP panel, configures Antigravity MCP & skills).
   **Mac:** Run `bash Install_Mac.command` in Terminal.
3. Open/restart **Adobe Premiere Pro** -> **`Window > Extensions > VIVEK AI`**.
4. Open/reload **Antigravity** and give editing commands!

## Security & Tamper Shield
- Core branding (`VIVEK AI`), creator avatar (`assets/vivek-avatar.jpg`), `manifest.xml`, `index.html`, `style.css`, `panel.js`, and `vivek_premiere.jsx` are SHA-256 sealed at release build time.
- Any unauthorized modification immediately displays a lock pop-up inside Premiere Pro (**CHHED-CHHAD DETECTED!**) and blocks the bridge.

## Owner: Publishing Auto-Updates for Everyone
1. Build a sealed release ZIP + `version.json`:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\Build-Release.ps1 -NewVersion "2.0.1" -Notes "New UI & features" -PackageBaseUrl "https://github.com/viveksammediaagency-cmyk/vivek-ai-premiere/releases/download/v2.0.1"
   ```
2. Upload `dist/VIVEK-AI-Premiere-v2.0.1.zip` to GitHub Releases and push `dist/version.json` to your `main` branch (`updateUrl`).
3. Every teammate's VIVEK AI panel automatically downloads, verifies SHA-256, updates UI/logo/scripts/MCP, and reloads live!

## Owner: Live Active Users Tracking (Optional Free Cloudflare Worker)
Deploy `cloud-backend/worker.js` to Cloudflare Workers (bind KV `VIVEK_USERS`) and put the Worker URL in `version.json` -> `telemetryUrl`. You can then see all live active users in the panel's **Active Users** tab or ask Antigravity (`vivek_ai_active_users`).
