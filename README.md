# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release: v2026.12.28.7 (Unsigned Preview)

### Fixes
1. Fixed alternative numeric values, range exclusions, German compound numeric subjects, and French inclusive lower-bound clauses being misread during final verification.
2. Fixed explicitly prohibited embedded payloads inside SVG data URIs, XML child elements, and nested HTML elements bypassing publication checks.
3. Fixed exhausted account-wide provider quotas, lowercase family identifiers, and expired family usage snapshots being misattributed or bypassed during model admission and status display.
4. Fixed contextual help tooltips being hidden behind modal dialogues and click interactions closing visible tooltips.
5. Fixed contradictory Project Director messaging and run-limit default labels in the New Project dialogue.
6. Fixed missing run costs displaying as $0.00 in Stats & usage instead of accurately separating estimated API-equivalent value from unreported metered charges.
7. Fixed duplicate bot assignments allowing an already engaged bot to be selected for another role in the same or another unfinished project.

### Changes
1. Refined the New Project dialogue into Project brief, Organisation & staffing, and collapsible Advanced settings with a fixed footer, minutes-based run time limits, and live team previews.
2. Added a dedicated Language page under Settings → App & Defaults with selectable language cards and removed the duplicate language dropdown from Appearance.
3. Defaulted new projects to inherit the application language automatically, with an explicit working-language override available in Advanced settings.
4. Upgraded Stats & usage with estimated API-equivalent cost totals, priced-run coverage, separate actual metered charges, provider-level estimates, and a locally cached pricing catalogue.
5. Enforced one permanent identity and single live reservation per roster bot across the bot selector, organisation charts, project commissioning, revisions, and native interfaces, with safe conflict recovery.
6. Preserved ambiguous legacy run-budget settings alongside an explicit one-time choice in Settings to adopt the 10-run factory default or keep 5.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.28.7-x64.exe` — Windows x64 installer
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.28.7-x64.exe -Algorithm SHA256
```
Expected SHA-256: `2BE80A09E6F0AC627FA71D8CEC06D36705B4CCAF454F8B57C0A714985B7E8C7D`

> **Notice:** Current preview builds are unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Existing local projects, settings, and workspaces are preserved across upgrades.
