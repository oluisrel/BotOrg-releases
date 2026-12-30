# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.30.6](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Check each named document against its own instructions and distinguish supplied references from requested outputs.
2. Check repeated phrases and distinguish an exact quotation within a document from its entire contents.
3. Require evidence of more requested visual sequences during media review.
4. Flag uncertainty about interrupted draft planning without automatically starting work.

### Changes

1. Open Lead to discuss planning questions and see blocked tasks. Use Bots for team conversations.
2. Review an answer before confirming it. Confirmation updates the saved brief and resumes planning within existing allowances.
3. Open a paused project from its notification to see the Lead conversation.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.30.6-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.30.6/Tokode-Setup-2026.12.30.6-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.30.6-x64.exe -Algorithm SHA256
```
Expected SHA-256: `4D0207E47C751BFB84A68823393D6B53CA3B7F39B8EAFCFC156C08E984FF2F04`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.