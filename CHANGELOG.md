# Changelog

## v0.1.0-preview.2 — 2026-12-28 — EXPERIMENTAL

Second public pre-release of ARC-SYNC Desktop.

### Changes

- Added the macOS Apple Silicon (arm64) DMG package. All eight platform
  packages are now published.
- Refreshed every platform package.
- `SHA256SUMS.txt` covers all eight packages with the exact published asset
  names.

### Packages

- Linux x86_64: DEB, RPM, AppImage and Pacman tarball.
- Windows x86_64: NSIS installer and MSI package.
- macOS: Apple Silicon (arm64) DMG and Intel (x86_64) DMG.

### Known limitations

- Packages are unsigned. No production signing or notarization.
- Automatic updates are not active for public preview builds.
- Native Windows and macOS installation/runtime testing is incomplete.
- No automatic text merge on conflicts.
- Preserved conflict copies are not cleaned up automatically.

## v0.1.0-preview.1 — 2026-12-27 — EXPERIMENTAL

First public pre-release of ARC-SYNC Desktop.

### Highlights

- Desktop client with a Tauri shell and a local Go synchronization bridge.
- Connects to an ARC-SYNC server over HTTP or HTTPS.
- Workspace and project discovery, cloning and synchronization.
- Bidirectional synchronization of source files and large binary assets.
- Conflict detection with local-copy preservation.
- Conflict resolution with **Use local version** and **Use server version**.
- Resume of interrupted uploads and downloads after restart or network loss.
- Offline editing with reconciliation on reconnect.
- Local SQLite state store and platform credential storage.

### Packages

- Linux x86_64: DEB, RPM, AppImage and Pacman tarball.
- Windows x86_64: NSIS installer and MSI package.
- macOS: Apple Silicon (arm64) DMG and Intel (x86_64) DMG.

### Known limitations

- Packages are unsigned. No production signing or notarization.
- Automatic updates are not active for public preview builds.
- Native Windows and macOS installation/runtime testing is incomplete.
- macOS packages are not yet available.
- No automatic text merge on conflicts.
- Preserved conflict copies are not cleaned up automatically.

See the [release notes](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/tag/v0.1.0-preview.1)
for the full details and checksums.
