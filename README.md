# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release: v2026.12.28.9 (Unsigned Preview)

### Fixes
1. Fixed Japanese, Chinese, and Arabic alternative numerical requirements causing false approvals or unnecessary clarification prompts.
2. Fixed billable usage receipts that share a provider call identifier across different providers, accounts, or billing routes being treated as conflicts instead of separate charges.
3. Fixed unchanged verified deliverables being dropped from the latest task deliverable collection after a no-change validation run.
4. Fixed repeated file attachment flags in the command-line tool silently discarding earlier files outside direct artifact attachment.
5. Fixed blocked downstream tasks displaying generic prerequisite failure messages instead of identifying the specific upstream task requiring action.
6. Fixed inconsistent About wording across English and localised interface languages.

### Changes
1. Added explicit deliverable lineage and deterministic recovery inspection so incomplete or externally modified deliverable collections can be restored safely without losing prior versions or consuming extra AI runs.
2. Added deterministic reviewer preflight and final acceptance deliverable checks so incomplete deliverable packages are caught before independent review or project completion.
3. Standardised About copy across all ten supported languages to reflect the approved product description.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.9-x64.exe` — Windows x64 installer
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.9-x64.exe -Algorithm SHA256
```
Expected SHA-256: `D707DF3C86685FE4206D9598F3758A83F535F43BEEEC6A137D984CCE156C10F5`

> **Notice:** Current preview builds are unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Existing local projects, settings, and workspaces are preserved across upgrades.
