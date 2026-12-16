# Turok AI Switcher 3.5 Preview

Windows 10/11 x64. Preview build, unsigned. Build completed; 96 named Go tests and 1 installer backup test passed with race detection on Linux. Windows UI and installer runtime have not been tested.

- Context-ranked T9: recent phrase matching and current-sentence topic ranking, local only. Up to three options, explicit selection.
- Adjustable opacity 50–100%, compact suggestion panel with a 22-pixel text gap.
- Default update repository: `aryolcu/TurokAI-Switcher`. Optional automatic checks at startup and daily, stable/preview selection, tray notices.
- Local backup of previous installation and whitelisted preferences before update. No silent installation.

## Release publication status

The release metadata and checksums are committed here. The Windows installer and source ZIP must still be attached to a GitHub Release with tag `v3.5.0-preview`. Mark it as a pre-release. Until assets are published, the in-app updater cannot download this build. See `SHA256SUMS.txt` for expected hashes. GitHub asset SHA-256 is used by the downloader when available.
