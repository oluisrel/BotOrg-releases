# Tokode Releases

Official Windows x64 release builds for **Tokode** — a harness for AI-based agentic project management.

## Latest Release — [v2026.12.31.1](https://github.com/oluisrel/Tokode-releases/releases/latest)

### Fixes

1. Related instructions can apply to a single deliverable without creating competing output requests. Planning also accepts an authorised Word document in an output restriction.
2. Planning and repair display the Lead’s current activity. The engine checks the project and saved brief again before committing a repaired plan.
3. Lead questions retain the text after a private document path. Longer questions can be expanded.
4. Document checks recognise additional multilingual phrase lists and separate file instructions. Video review requires observation for more descriptions of visible interactions.

### Changes

1. OpenCode catalogue names distinguish model variants and account routes while keeping the original model identifier for requests.
2. Project Audit and Project Report translate more generated text while preserving the original project objective.
3. Planning attempts now have a persistent record linked to the relevant brief. Existing paused projects remain paused until authorised to continue.

## Download & Checksum Verification

Download the latest release assets from [Releases](https://github.com/oluisrel/Tokode-releases/releases/latest):
- `Tokode-Setup-2026.12.31.1-x64.exe` — [Windows x64 installer](https://github.com/oluisrel/Tokode-releases/releases/download/v2026.12.31.1/Tokode-Setup-2026.12.31.1-x64.exe)
- `SHA256SUMS.txt` — SHA-256 checksum for verifying the installer
- `latest.json` — Update notification manifest (`notificationOnly: true`)
- `RELEASE_NOTES.md` — Release notes
- `Verification.md` — Public artifact verification and release status

Verify the installer checksum in PowerShell before running it:
```powershell
Get-FileHash .\Tokode-Setup-2026.12.31.1-x64.exe -Algorithm SHA256
```
Expected SHA-256: `2AFDF5E3866BC44AA1DAD0143C8F7BA12BD24BE3A71D129EA5EFFC34C6529CF7`

> **Notice:** This Windows build is unsigned (`NotSigned`). Automatic in-app installation remains disabled (`notificationOnly: true`) until signed releases are provisioned. Back up your profile and close Tokode before installation.