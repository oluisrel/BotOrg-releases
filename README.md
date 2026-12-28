# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release: v2026.12.28.5 (Unsigned Preview)

### Fixes
1. Fixed conditional instructions with exception clauses, German necessary-condition phrasing, and strict numeric bounds being misread during final verification.
2. Fixed very short fragmented encoded payloads inside HTML elements, HTML attributes, and JSON arrays bypassing explicit prohibition checks.
3. Fixed submitting an unchanged or allowance-only revision update unnecessarily discarding completed candidate work.
4. Fixed duplicate or cyclic task dependencies in project plans being silently ignored instead of validated cleanly.

### Changes
1. Added a Network Diagram tab inside each project to view task dependencies, execution order, and historical accepted versions.
2. Added a Change revision button and drawer in Review so active revision instructions, target files, and allowances can be updated directly in the desktop app.
3. Added clickable prerequisite and downstream dependent links in the task detail drawer.
4. Added CLI, local API, and MCP support for inspecting project dependency networks and managing task dependencies.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- Tokode-Setup-2026.12.28.5-x64.exe — Windows x64 installer
- SHA256SUMS.txt — SHA-256 checksum for verifying the installer
- latest.json — Update notification manifest (
otificationOnly: true)
- RELEASE_NOTES.md — Release notes
- Verification.md — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
`powershell
Get-FileHash .\Tokode-Setup-2026.12.28.5-x64.exe -Algorithm SHA256
`
Expected SHA-256: 9D4AF42C93A9137458E56F3FBC3122D2668CEBF67B1B5DB44A87402BA77BAACB

> **Notice:** Current preview builds are unsigned (NotSigned). Automatic in-app installation remains disabled (
otificationOnly: true) until signed releases are provisioned. Existing local projects, settings, and workspaces are preserved across upgrades.