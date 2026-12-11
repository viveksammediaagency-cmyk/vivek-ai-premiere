# VIVEK AI — Premiere Pro × Antigravity (v2.1.0)

**VIVEK AI** connects Adobe Premiere Pro directly to **Antigravity** for autonomous, creative video editing (folder media discovery, auto bin organization, beat-synced cutting, SaaS motion graphics, Lumetri color grading, transitions, and exporting).

## Quick Install (Windows & Mac)
- **Windows:** Extract `VIVEK-AI-Premiere-v2.1.0.zip` and double-click **`Install_Windows.bat`**.
- **Mac:** Extract `VIVEK-AI-Premiere-v2.1.0.zip` and double-click **`Install_Mac.command`** (opens Terminal automatically; if Gatekeeper prompts on first run, Right-Click > Open).
- Open **Adobe Premiere Pro** -> **`Window > Extensions > VIVEK AI`**, then click **`Login / Open Antigravity`** right inside the panel.

## Owner Commands & Private Web Dashboard
- **Private Active-Users Dashboard:** Open your Owner Web Command Center (`https://viveksammediaagency-cmyk.github.io/vivek-ai-premiere/`) and sign in with your Supabase admin credentials.
- **Release New Silent Update:**
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .\Build-Release.ps1 -NewVersion "2.1.1" -Notes "New features" -PackageBaseUrl "https://github.com/viveksammediaagency-cmyk/vivek-ai-premiere/releases/download/v2.1.1"
  ```
  Upload `dist/VIVEK-AI-Premiere-v2.1.1.zip` to GitHub Releases and commit `dist/version.json` to `main`.
