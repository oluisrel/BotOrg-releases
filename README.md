# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release: v2026.12.28.8 (Unsigned Preview)

### Fixes
1. Fixed explicitly prohibited embedded payloads inside encoded markup attributes and folded structured-text fields bypassing publication checks.
2. Fixed chosen bot identities being silently reassigned to other bots during project creation and team updates.
3. Fixed partially reported multi-call charges appearing as complete and conflicting provider billing receipts silently overwriting earlier amounts in usage summaries.
4. Fixed project-scoped roster availability queries allowing exclusion parameters for bots outside the authorised project scope.
5. Fixed clear compound numerical requirements with exclusions or multilingual alternatives triggering unnecessary clarification prompts.
6. Fixed mixed-direction language names and secondary labels aligning to opposite edges on the Language settings page.
7. Fixed ambiguous legacy five-run defaults lacking preference history being silently changed to ten during migration.

### Changes
1. Added explicit preference-policy version tracking and synchronized explanatory defaults in Resource & Concurrency settings while preserving ambiguous legacy five-run profiles with a one-time choice to adopt ten or keep five.
2. Added audited usage-receipt reconciliation and correction support so conflicting or incomplete metered billing records remain transparent in usage reporting.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.8-x64.exe` — Windows x64 installer
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.8-x64.exe -Algorithm SHA256
```
Expected SHA-256: `8A56B5F1F25F6F3E8B1D0D18B9AF5E673F6AC72A810729A415CC16A339111614`

> **Notice:** Current preview builds are unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Existing local projects, settings, and workspaces are preserved across upgrades.
