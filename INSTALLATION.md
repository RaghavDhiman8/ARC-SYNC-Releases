# ARC-SYNC Desktop — Installation Guide

Version **0.1.0** (pre-release **v0.1.0-preview.1**).

These are **experimental preview builds**. They are unsigned.

## Before you install

1. Download the package for your operating system from the
   [latest release](https://github.com/RaghavDhiman8/ARC-SYNC-Releases/releases).
2. Download `SHA256SUMS.txt` from the same release.
3. Verify the checksum of your file (see [Verify checksums](#verify-checksums)).
4. You need an ARC-SYNC server URL and a device token from your administrator.

## Verify checksums

### Linux and macOS

```bash
sha256sum -c SHA256SUMS.txt
```

macOS:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Run this from the folder that contains the downloaded files.

### Windows PowerShell

```powershell
Get-Content .\SHA256SUMS.txt
Get-FileHash .\ARC-SYNC.Desktop_0.1.0_x64-setup.exe -Algorithm SHA256
```

Compare the two hashes. They must match exactly.

## Linux

Packages are built for x86_64.

### DEB (Debian, Ubuntu)

```bash
sudo dpkg -i "ARC-SYNC.Desktop_0.1.0_amd64.deb"
sudo apt-get install -f
```

### RPM (Fedora, openSUSE)

```bash
sudo rpm -i "ARC-SYNC.Desktop-0.1.0-1.x86_64.rpm"
```

### AppImage (any distribution)

```bash
chmod +x "ARC-SYNC.Desktop_0.1.0_amd64.AppImage"
./"ARC-SYNC.Desktop_0.1.0_amd64.AppImage"
```

### Pacman tarball (Arch)

The tarball is a `tar.gz` package. Extract it and install with your package
tool, or place its files according to the archive layout. Check the archive
contents before installing:

```bash
tar -tzf "ARC-SYNC.Desktop_0.1.0_x86_64.tar.gz"
```

## Windows

1. Download `ARC-SYNC.Desktop_0.1.0_x64-setup.exe`.
2. Run the installer and follow the wizard.
3. Choose Start Menu and desktop shortcut options.
4. Complete installation.

The MSI package (`ARC-SYNC.Desktop_0.1.0_x64_en-US.msi`) is an alternative.

If Windows SmartScreen warns about an unknown publisher, this is expected for
an unsigned preview build. Verify the SHA-256 checksum first. Do not disable
Windows security features.

Uninstall with Windows **Apps & features**. Local data in `%APPDATA%\ArcSync`
is kept unless you delete it.

## macOS

Download the DMG for your architecture:

- Apple Silicon (arm64): `ARC-SYNC.Desktop_0.1.0_aarch64.dmg`
- Intel (x86_64): `ARC-SYNC.Desktop_0.1.0_x64.dmg`

1. Verify the SHA-256 checksum.
2. Open the DMG.
3. Drag **ARC-SYNC Desktop** into Applications.
4. Launch from Applications.

These DMGs are **unsigned development builds** and are not notarized. Do not
bypass Gatekeeper. If macOS blocks the app, wait for a signed and notarized
release.

## First launch

1. Open ARC-SYNC Desktop.
2. Open **Settings**.
3. Enter the **Server URL** (for example `https://sync.arclinelabs.in`).
4. Enter the **device token**.
5. Enter a **device name**.
6. Save and test the connection.
7. Choose a workspace and project, then clone it to a local folder.

## Application data

| Platform | Configuration and state | Credentials |
|---|---|---|
| Linux | `~/.arcsync/state.db` | 0600 file fallback |
| Windows | `%APPDATA%\ArcSync\state.db` | Windows Credential Manager |
| macOS | `~/Library/Application Support/ArcSync/state.db` | macOS Keychain |

## Updating

Automatic updates are **not active** for public preview builds. To update,
download the new package from the Releases page and install it. Your local
workspace and settings are preserved.

## Uninstall

- **Linux DEB:** `sudo apt remove arcsync-desktop` (package name depends on the
  packaged metadata; check with `dpkg -l`).
- **Windows:** uninstall from **Apps & features**.
- **Remove local data manually** if you want a full clean:
  - Linux: `~/.arcsync`
  - Windows: `%APPDATA%\ArcSync`
  - macOS: `~/Library/Application Support/ArcSync`

The server project data is not changed by uninstalling the desktop client.
