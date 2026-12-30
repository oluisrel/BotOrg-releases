# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.30.2](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Document checks distinguish instructions for the whole file from requests to include a phrase.
2. Video reviews require timed observations for requested animated interactions.
3. Conflicting charges no longer count towards reliable cost coverage.
4. Repeated exports preserve the original document and save a numbered copy.

### Changes

1. Switch between Summary and History in Project Audit to review task acceptance, run allowances and blockers.
2. Project reports now include recommendations based on recorded outcomes.
3. Where a supported provider is available, you can request a separate AI draft after confirming the potential charge.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.30.2-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.30.2/Tokode-Setup-2026.12.30.2-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.30.2-x64.exe -Algorithm SHA256
```
Expected SHA-256: `92A549D23A922F50EB4A6200F301537A9E70F2AE7C0734C999AC1C178E3DD7A3`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.