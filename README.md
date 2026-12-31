# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.31](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Blocked or paused tasks no longer occupy execution slots simply because they appear in an active Kanban column. Resume and background scheduling now select work through the same dispatcher.
2. Retrying the same unanswered planning question keeps its identity and records another attempt. The inbox groups a live planning decision with its historical pause notices.
3. Document checks cover additional combinations of quoted phrases and file-specific requirements. Video review checks recognise more requests for visible changes and motion.
4. Long objectives wrap across pages in Project Audit and Project Report.

### Changes

1. Use Lead to choose an earlier reply, edit it and confirm a planning decision. Overview directs blocked work to Lead. Ordinary conversation does not commission work.
2. OpenCode 2 discovery reads the current account and model listings. Update checks distinguish the new package from earlier installations.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.31-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.31/Tokode-Setup-2026.12.31-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.31-x64.exe -Algorithm SHA256
```
Expected SHA-256: `7519CF698AFACF268056F9900D20E4346C9743EF2C87E71A6C1236BA1220200E`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.