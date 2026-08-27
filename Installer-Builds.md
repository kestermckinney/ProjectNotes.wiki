# Installer Builds

This page covers the current installer workflows for Windows and macOS.

## Current Status

| Platform | Status | Notes |
|---|---|---|
| Windows | Supported | NSIS installer available |
| macOS | Supported | Signed and notarized installer workflow available |
| Linux | Supported | Distributed as a self-hosted Flatpak |

## Windows Installer

The Windows installer packages both:

- `Project Notes.exe`
- `Project Notes Remote Host.exe`

### Prerequisites

- built **Release** version of `ProjectNotes`
- built **Release** version of `SqliteSyncPro`
- **NSIS** installed

The installer flow stages:

- Qt DLLs via `windeployqt`
- Python embeddable files
- `site-packages`
- plugins
- threads
- dictionary files
- Remote Host runtime DLLs

### Build

From a Developer Command Prompt or Qt Creator terminal:

```cmd
packaging\windows\build_installer.bat
```

This script runs the `deploy` target first, then compiles the NSIS installer.

### Output

The result is:

```text
packaging/windows/ProjectNotes-Setup64.exe
```

## macOS Installer

The macOS installer packages both:

- `Project Notes.app`
- `Project Notes Remote Host.app`

### Prerequisites

Before building the installer:

1. build **ProjectNotes** in **Release**
2. build **SqliteSyncPro/admin** in **Release**
3. make sure Apple signing and notarization credentials are configured

Store notarization credentials:

```bash
xcrun notarytool store-credentials ProjectNotes-Notarize \
    --apple-id your@apple.id \
    --team-id YOURTEAMID \
    --password your-app-specific-password
```

### Build

```bash
cd packaging/macos
./build_installer.sh --all
```

Useful flags:

| Flag | Effect |
|---|---|
| *(none)* | Build an unsigned `.pkg` |
| `--sign` | Sign the app bundles |
| `--notarize` | Sign and notarize |
| `--dmg` | Wrap the installer in a `.dmg` |
| `--all` | Sign, notarize, and create the `.dmg` |

### Output

Installer output is written under:

```text
packaging/macos/output/
```

### Notes

- If your Qt Creator kit names differ from the script defaults, override `PN_BUILD_DIR` and `SA_BUILD_DIR`.
- The script can also build unsigned packages for local testing.

## Linux Packaging

Project Notes is published as a self-hosted Flatpak with automatic updates. See [Installing on Linux](https://github.com/kestermckinney/ProjectNotes/blob/main/docs/Introduction/InstallLinux.md) for installation and update instructions.

AppImage, `.deb`, `.rpm`, and CPack archives are not currently published.
