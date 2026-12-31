# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.31.2](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Queued work is checked again before it starts, and stopped tasks reject late results.
2. A provider quota limit can leave independent work running on other routes.
3. The Lead can repair more invalid plans and distinguish long questions with similar wording.
4. Document checks recognise more multilingual requirements and separate files.
5. Video review requires direct inspection when a requested action cannot be verified.

### Changes

1. Provider attempts are recorded before dispatch to help investigate interrupted work.
2. Long Lead questions can be expanded and copied.
3. This unsigned Windows x64 build requires manual installation after backing up your profile and closing Tokode.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.31.2-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.31.2/Tokode-Setup-2026.12.31.2-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.31.2-x64.exe -Algorithm SHA256
```
Expected SHA-256: `C8CAABED3BEA7A7EBDDBBA2C857CF584F7B23A5E4C0C35D0B803B5A9731E697F`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.