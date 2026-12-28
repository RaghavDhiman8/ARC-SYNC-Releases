# ARC-SYNC Desktop v0.1.0-preview.2 — EXPERIMENTAL PREVIEW

Second public pre-release of ARC-SYNC Desktop (version 0.1.0).

> These are unsigned development packages. They are for evaluation only and are
> not production-ready.

## Changes since v0.1.0-preview.1

- The macOS Apple Silicon (arm64) DMG is now published, together with the Intel
  (x86_64) DMG.
- All eight platform packages are covered by `SHA256SUMS.txt`, using the exact
  published asset names.
- Platform packages were rebuilt from the current source tree.

## Highlights

- Bidirectional workspace synchronization for source files and large binary
  assets.
- Conflict detection with local-copy preservation.
- Conflict resolution: **Use local version** and **Use server version**.
- Resume of interrupted uploads and downloads.
- Offline editing with reconciliation on reconnect.
- Local SQLite state store and platform credential storage.

## Packages

- Linux x86_64: DEB, RPM, AppImage, Pacman tarball.
- Windows x86_64: NSIS installer (.exe) and MSI.
- macOS Apple Silicon (arm64): DMG.
- macOS Intel (x86_64): DMG.

## Signing status

Unsigned. No Windows Authenticode, no Apple Developer ID and no notarization.
Automatic updates are not active for this preview.

Verify every file with `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

## Known limitations

- Native install/runtime testing is pending for Windows and macOS.
- macOS packages are unsigned development builds.
- No automatic text merge on conflicts.
- Preserved conflict copies are not cleaned up automatically.
- Physical two-machine collaboration has not been tested.

See the repository README and INSTALLATION.md for installation instructions.
