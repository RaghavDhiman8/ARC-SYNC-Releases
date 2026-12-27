# Platform Support and Verification Status

| Platform | Architecture | Packages | Built | Native install/runtime test | Signed |
|---|---|---|---|---|---|
| Linux | x86_64 | DEB, RPM, AppImage, Pacman tarball | Yes (Linux CI runner) | No GUI install in this cycle | No |
| Windows 10/11 | x86_64 | NSIS installer (.exe), MSI | Yes (native `windows-latest` runner) | Not yet | No |
| macOS | Apple Silicon (arm64) | DMG | Yes (native `macos-15` runner) | Not yet | No |
| macOS | Intel (x86_64) | DMG | Yes (native `macos-15-intel` runner) | Not yet | No |

## Requirements

- An ARC-SYNC server. The client needs a server URL and a device token.
- Linux x86_64 with WebKitGTK 4.1 runtime dependencies for the desktop shell.
- Windows 10 or Windows 11 x86_64.
- macOS 15 or later for the macOS DMG builds.

## What is verified

- Go synchronization engine and server protocol tests (collaboration, conflict
  resolution, 100 MiB upload/download, interrupted transfer resume, offline
  reconciliation).
- Package generation and file contents for Linux and Windows builds.
- SHA-256 checksums for published files.

## What is not verified

- Full GUI installation, login and sync on a physical Windows or macOS machine.
- Production code signing and notarization.
- Automatic update delivery for public preview builds.
- Physical two-machine collaboration.

## Experimental status

These builds are **experimental previews**. Do not treat a downloadable package
as production-ready. Do not disable operating-system security protections to
run an unsigned build.
