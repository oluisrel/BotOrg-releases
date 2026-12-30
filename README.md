# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.30](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Document checks distinguish exact file contents from required phrases in more English, German and Portuguese instructions.
2. Restore default settings keeps your provider paths and chosen Projects folder.
3. Local transcription includes speech on either stereo channel and asks before removing downloaded models.
4. Kanban cards show one blocker explanation and list only unresolved prerequisites under blockers.

### Changes

1. Speech to Text settings let you download shared TinyASR models and choose a default language.
2. Save local transcripts as TXT, WebVTT or SRT files.
3. Sponsors can request a correction from the original owner of a prerequisite in a paused project.
4. Release numbers follow the London build date.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.30-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.30/Tokode-Setup-2026.12.30-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.30-x64.exe -Algorithm SHA256
```
Expected SHA-256: `EC5B0D0B424D59AEBF17137CC3A241552A3C0856B18603CF75138173C993D416`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.