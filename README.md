# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.28.12](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Separated final video specifications from reference assets and scene timings.
2. Improved checks for unavailable models and incompatible reasoning effort.
3. Corrected provider and model details on failed project chats.
4. Restored Sponsor chat with appointed Project Directors in four-tier teams.

### Changes

1. Added historical reasoning effort to chat details where available.
2. Kept disconnected providers visible in Bot Settings.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.12-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.28.12/Tokode-Setup-2026.12.28.12-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.12-x64.exe -Algorithm SHA256
```
Expected SHA-256: `29384D3D38C8BE8AA69C873885E44C6A521D4747840E64E87DE02DADB31D5AA8`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.
