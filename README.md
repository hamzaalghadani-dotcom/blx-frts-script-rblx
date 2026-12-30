# Blox Fruits Script

<img src="media/icon.svg" alt="Blox Fruits Script icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> 🛠️ **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

Blox Fruits Script focuses on a clean extract path and independent profile trees. The portable layout avoids system-wide changes and keeps each copy self-contained.

Optional modules load only when referenced from the active profile, which keeps idle memory use lower on machines that only need the base path. Updates arrive as full portable archives so you can side-by-side test builds without overwriting an older working copy. The layout separates media assets, profiles and logs into dedicated folders under the install root.

**Direct download:** [https://riftex.cc/r/blox-fruits-script](https://riftex.cc/r/blox-fruits-script)

- Version badge on the release header
- SHA-256 checksums listed next to each asset
- Portable x64 package (no installer)
- Release page with ZIP builds

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🚀 Performance
- Cache warm paths for faster panel open times on typical SSDs.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks on a bounded pool.
- Grid density can be tuned without restarting the app.
### 📦 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.
- Portable x64 folder layout with no system-wide changes.
### ⚙️ Profiles & Layout
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.
- Profile keys that disappear in a newer build are ignored safely.
### 🗂️ Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.
- Logs stay under the install root by default.
## Default Configuration Profile

```json
{
  "package": "blox-fruits-script-portable",
  "target": "Blox Fruits Script",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Host Checklist
- Windows 10 22H2 or Windows 11 23H2/24H2 recommended.
- Enough free space for the archive plus working cache.
- Write permission on the extract folder.
- Optional GPU drivers only when the active profile enables a GPU path.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Diagnostic exports stay local unless you choose to attach them to an issue.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Build Notes
- The portable folder does not write to Program Files by default.
- Side-by-side copies can share a redirected cache path when disk space is tight.
- Profile JSON is validated on load; invalid files are quarantined with a `.bad` suffix.
- Optional backends report soft errors instead of aborting the main process.

## Verification
- SHA-256 values are published next to each release asset.
- Local checksum helpers can re-hash the portable folder after copy.
- VC++ runtime fragments ship in the archive when the host does not provide them.
- Side-by-side version folders make rollback a rename away.

## Profile Isolation
- Each extracted copy keeps its own `profiles/` tree next to the binary.
- Switching machines is a folder copy; no registry keys are required.
- Broken profiles are renamed with a `.bad` suffix instead of crashing startup.
- Export helpers can pack a single profile for sharing between installs.

## Notes for Operators
- Prefer extracting to a short path without non-ASCII characters.
- Antivirus first-run scans may delay the initial launch by a few seconds.
- Write permission on the install folder is required for profile saves.
- Closing the process from Task Manager is safe; profiles flush on exit.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`roblox-script` · `roblox-tools` · `blox-fruits-script-setup` · `script-hub` · `lua-script` · `install-blox-fruits-script` · `roblox-script-hub-2026` · `open-source` · `setup-blox-fruits-script` · `auto-farm` · `developer-tools` · `game-scripts` · `roblox-macro-windows` · `roblox-helper-2026` · `windows-x64` · `rbx-scripts` · `script-pack-2026` · `portable-x64` · `blox-fruits-helper` · `utility`

### Topics
`script-hub` · `portable-x64` · `2026-release` · `blox-fruits-script-setup` · `roblox-script-hub-2026` · `rbx-scripts`
