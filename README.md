# ARC-SYNC Desktop

ARC-SYNC is a desktop client for synchronized project workspaces. It lets a
small team of developers keep the same project folder in sync across machines.
It handles text files and large binary assets. It detects conflicting edits
instead of overwriting them.

This repository is the **public binary distribution** for ARC-SYNC Desktop. It
contains installers, release notes, checksums and installation guides. The
application source code is private and is not published here.

> **Status: EXPERIMENTAL PREVIEW.** These builds are unsigned development
> packages. They are suitable for evaluation and feedback. They are not
> production-ready. Native installation testing is incomplete for Windows and
> macOS. See [PLATFORM_SUPPORT.md](PLATFORM_SUPPORT.md) for details.

---

# Download ARC-SYNC

Get the latest packages from the
[Releases page](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases).
The current pre-release is **v0.1.0-preview.1**.

## Windows (x86_64)

| Package | File | Size |
|---|---|---|
| Installer (NSIS, recommended) | [ARC-SYNC.Desktop_0.1.0_x64-setup.exe](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_x64-setup.exe) | 11.9 MiB |
| MSI package | [ARC-SYNC.Desktop_0.1.0_x64_en-US.msi](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_x64_en-US.msi) | 14.1 MiB |

Install: run the `.exe` installer and follow the wizard. See
[INSTALLATION.md](INSTALLATION.md#windows).

## Linux (x86_64)

| Package | File | Size |
|---|---|---|
| DEB (Debian, Ubuntu) | [ARC-SYNC.Desktop_0.1.0_amd64.deb](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_amd64.deb) | 14.6 MiB |
| RPM (Fedora, openSUSE) | [ARC-SYNC.Desktop-0.1.0-1.x86_64.rpm](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop-0.1.0-1.x86_64.rpm) | 14.6 MiB |
| AppImage (any distribution) | [ARC-SYNC.Desktop_0.1.0_amd64.AppImage](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_amd64.AppImage) | 88.7 MiB |
| Pacman tarball (Arch) | [ARC-SYNC.Desktop_0.1.0_x86_64.tar.gz](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_x86_64.tar.gz) | 14.6 MiB |

Install instructions: [INSTALLATION.md](INSTALLATION.md#linux).

## macOS

| Architecture | Package | File | Size |
|---|---|---|---|
| Apple Silicon (arm64) | DMG | [ARC-SYNC.Desktop_0.1.0_aarch64.dmg](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_aarch64.dmg) | 13.1 MiB |
| Intel (x86_64) | DMG | [ARC-SYNC.Desktop_0.1.0_x64.dmg](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases/download/v0.1.0-preview.1/ARC-SYNC.Desktop_0.1.0_x64.dmg) | 13.9 MiB |

These DMGs are **unsigned development builds** and are not notarized. Do not
bypass Gatekeeper. See [INSTALLATION.md](INSTALLATION.md#macos).

## Verify downloads

Every release includes `SHA256SUMS.txt`. Verify your download before running
it:

```bash
sha256sum -c SHA256SUMS.txt
```

On macOS: `shasum -a 256 -c SHA256SUMS.txt`. On Windows PowerShell:
`Get-FileHash .\FILE -Algorithm SHA256`.

---

## What ARC-SYNC does

- Connects to an ARC-SYNC server over HTTP or HTTPS.
- Discovers workspaces and projects.
- Clones projects into local folders.
- Synchronizes source files and large binary assets in both directions.
- Detects concurrent edits and records a conflict. It never silently overwrites
  local work.
- Lets you resolve a conflict:
  - **Use local version** — keeps your local file and publishes it as a new
    revision.
  - **Use server version** — preserves your local copy in
    `.arcsync/conflicts/`, then replaces the workspace file with the server
    revision.
- Resumes interrupted uploads and downloads after a restart or a network drop.
- Keeps working offline and reconciles changes after reconnect.

## How synchronization works

ARC-SYNC splits files into content-addressed chunks. Only missing chunks are
transferred. The server stores chunks in content-addressed object storage and
tracks revisions as manifests. The local engine keeps workspace state in a
local SQLite database and exchanges metadata with the server through the
local bridge process.

## How collaboration works

Each developer has an account and a device token. A project owner adds project
members. Changes are written as revisions. Other clients discover new revisions
and download only the changed chunks.

## Where data is stored

| Platform | Configuration and state | Credentials |
|---|---|---|
| Linux | `~/.arcsync` | 0600 file fallback |
| Windows | `%APPDATA%\ArcSync` | Windows Credential Manager |
| macOS | `~/Library/Application Support/ArcSync` | macOS Keychain |

## Current development status

| Area | Status |
|---|---|
| Go synchronization engine and server | Implemented and tested |
| Collaboration, conflicts, resume, offline recovery | Tested against the server protocol |
| Linux desktop packages | Built; package contents checked; native GUI install not automated |
| Windows desktop packages | Built on a native Windows runner; native install/runtime test pending |
| macOS desktop packages | Built on native runners (arm64 and Intel DMG); native install/runtime test pending |
| Public signing (Windows Authenticode, macOS notarization) | Pending |
| Automatic updater | Not enabled for public preview builds |

## Known limitations

- Builds are unsigned. Windows SmartScreen and macOS Gatekeeper may warn.
- The automatic updater is not active for these preview builds. Check this
  Releases page for new versions.
- Native Windows and macOS runtime testing is incomplete.
- macOS builds are built but unsigned, not notarized and not runtime-tested.
- Search and merge of conflicting text is manual; there is no automatic merge.
- Preserved conflict copies in `.arcsync/conflicts/` are not cleaned up
  automatically.
- Single-machine and isolated-client testing is done; physical two-machine
  collaboration is not yet tested.

## Security

- These preview builds are not code-signed and are not notarized.
- Do not disable system security features to run them. If your system blocks
  an unsigned build, wait for a signed release.
- Report security issues privately. Do not open public issues for
  vulnerabilities. See [SECURITY.md](SECURITY.md).

## Support and feedback

Open an issue on this repository:
https://github.com/RaghavDhiman8/ARC-SYNC-Releases/issues

Include the package name, version, operating system and the steps that
reproduce the problem. Do not include tokens, passwords or private data.

## More information

- [Installation guide](INSTALLATION.md)
- [Platform support and verification status](PLATFORM_SUPPORT.md)
- [Changelog](CHANGELOG.md)
- [Security policy](SECURITY.md)
- [License notice](LICENSE)
