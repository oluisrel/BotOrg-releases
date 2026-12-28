# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release: v2026.12.28.6 (Unsigned Preview)

### Fixes
1. Fixed historical accepted versions in the Network Diagram failing to load across the desktop app, local API, CLI, and MCP.
2. Fixed completed projects still permitting direct task dependency edits outside the explicit revision workflow.
3. Fixed the Network Diagram showing omitted upstream deliverables as satisfied evidence and labeling planning-stage tasks as waiting on capacity.
4. Fixed Arabic, Hindi, Japanese, and Chinese only-if instructions and mixed signed decimal-comma numeric ranges failing final verification.
5. Fixed smaller explicitly declared base64 payloads inside JSON, HTML, and XML reports bypassing explicit prohibition instructions.
6. Fixed an exhausted model family on a multi-family provider being misattributed to or disabling a different healthy model family.

### Changes
1. Updated the Network Diagram to use an adaptive full-width layout matching the Work Breakdown Structure, with a readable minimum default Fit zoom, separate Overview zoom, and responsive virtualization for large project graphs.
2. Increased the factory default Max Runs per Task from 5 to 10 for fresh installations and untouched defaults while preserving existing projects and user-customized limits, and added a Reset to defaults action in Settings.
3. Updated provider usage chips, tooltips, and quota checks across all providers to clearly label the active model family and allowance window.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.6-x64.exe` — Windows x64 installer
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.6-x64.exe -Algorithm SHA256
```
Expected SHA-256: `B72F94CA0D4A8FD5D3633A1E66EB1B8715E12F231B8E90652AE2928F8A6ED796`

> **Notice:** Current preview builds are unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Existing local projects, settings, and workspaces are preserved across upgrades.
