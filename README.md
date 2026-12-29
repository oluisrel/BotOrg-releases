# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.28.13](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Separated structural scene timings and reference media assets from final deliverable specifications.
2. Improved exact-text and literal-text instruction handling across all twenty supported languages.
3. Recorded complete provider and model attempt details consistently across task runs, fallbacks, planning, and chats.
4. Automatically reconciled obsolete prerequisite blockers after upstream deliverables are verified and added desktop integrity recheck controls.
5. Fixed misleading flow diagnostics, stale stage durations, and empty-chart mismatches in contextual right sidebars.

### Changes

1. Added an interactive eleven-step Onboarding guide accessible from the left navigation rail and About settings across all twenty languages.
2. Added safe Restore Default Settings and Factory Reset controls in Settings with automatic safety backups and external-file protection.
3. Added consistent confirmation dialogs for destructive actions across the desktop interface and interactive CLI prompts.
4. Defaulted Kanban boards to a clean flat layout with a compact In Review header and a project-wide capacity bar in grouped views.
5. Upgraded contextual right sidebars across workspace views and hid the right sidebar across all Settings pages.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.13-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.28.13/Tokode-Setup-2026.12.28.13-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.13-x64.exe -Algorithm SHA256
```
Expected SHA-256: `8B8820430F068218B6D51A3C633A5499ED91A4675EA7FA626142948B98DA42AC`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.