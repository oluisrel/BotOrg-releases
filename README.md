# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.30.1](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Document checks recognise more instructions that restrict a file to the requested words.
2. Correction confirmations now say Request changes and show the affected tasks.
3. Tasks awaiting a correction no longer offer an inappropriate repair action.
4. Missing required attachments and certain missing timeline references are flagged earlier.

### Changes

1. Open Project Audit in Overview to trace work, reviews and recorded costs.
2. Generate a local Project Report for an accepted revision without using AI credits.
3. Export either document as PDF or Markdown.
4. Reviewers are prompted for direct evidence of demonstrations and playback.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.30.1-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.30.1/Tokode-Setup-2026.12.30.1-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.30.1-x64.exe -Algorithm SHA256
```
Expected SHA-256: `4951249E8A710838F084C8E1C0B07B788D1B2F6A394087B99CCF92B9926DFE59`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.