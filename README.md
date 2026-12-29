# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.28.11](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Prevented task conditions from waiving mandatory file deliveries.
2. Rechecked evidence before applying conditional decisions.
3. Fixed planning for independent conditional branches and required dependencies.
4. Improved multilingual instructions and Malay language selection.
5. Separated video timing cues and supplied footage from delivery duration.

### Changes

1. Distinguished skipped work from delivered tasks in project reports.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.11-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.28.11/Tokode-Setup-2026.12.28.11-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.11-x64.exe -Algorithm SHA256
```
Expected SHA-256: `66EEA7DE04EE95A6F557D5DC5B290DA97ADF86DC95BF6ACF2B04736C437DC1C7`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.
