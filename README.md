# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.28.14](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Tokode distinguishes exact document contents from phrases that can appear alongside other text.
2. Descriptions of source footage no longer impose the tested codec and duration requirements on finished videos.
3. The Sponsor inbox identifies affected tasks and separates read status from resolution.
4. Factory reset checks that work has stopped and verifies the recovery database before replacement.

### Changes

1. A guided tour points to workspace controls and offers an interactive example for new users.
2. Optional local TinyASR dictation adds editable text to bot chats and project briefs.
3. The media viewer offers timestamped transcripts with text and WebVTT export for supported clips up to 10 minutes and 64 MiB.
4. The Flow sidebar highlights waiting work, review capacity and the number of timing samples.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.14-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.28.14/Tokode-Setup-2026.12.28.14-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.14-x64.exe -Algorithm SHA256
```
Expected SHA-256: `D4E9C0B80F235235EA88B897EFCEB9D7F0793453EABC09969C94092799A8F332`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.