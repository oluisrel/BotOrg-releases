# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release: v2026.12.28.10 (Unsigned Preview)

### Fixes
1. Fixed deliverable collection restoration allowing files modified outside Tokode or carrying mismatched integrity hashes to be restored silently, and preserved each file's original author attribution.
2. Fixed video and audio verification treating scene timing intervals as overall duration limits or expecting separate audio files when none were requested.
3. Fixed deliverable recovery actions not verifying the current project brief revision, active deliverable version, or duplicate-operation protection before applying changes.
4. Fixed usage cost reporting displaying misleading zero-cost totals when metered provider receipts had unverified pricing or missing token metrics.
5. Fixed multi-byte Unicode text being corrupted across split output chunks during long streaming agent responses.
6. Fixed task prerequisite links silently ignoring conditionally skipped upstream tasks instead of enforcing explicit trigger rules.

### Changes
1. Expanded interface and project language support from ten to twenty languages, including full right-to-left layout support for Arabic, Hebrew, and Persian, with a searchable language picker.
2. Added a Restore verified deliverables action in the desktop task drawer so Sponsors can inspect and restore incomplete deliverable collections directly in the app.
3. Added support for divisional and nested multi-manager organisation charts, independent sibling workstreams, and conditional task activation across the desktop app, CLI, and MCP interface.
4. Updated the Home subtitle to "Agentic Project Management" across all twenty supported languages while preserving the approved About wording.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.10-x64.exe` — Windows x64 installer
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.10-x64.exe -Algorithm SHA256
```
Expected SHA-256: `F13DA1D6F2956B373A81B691E7A0EBEA2FE20BDCC62644C188C593A61613289D`

> **Notice:** Current preview builds are unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Existing local projects, settings, and workspaces are preserved across upgrades.
