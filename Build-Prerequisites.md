# Build Prerequisites

This page covers the shared prerequisites for building ProjectNotes and its related applications.

## Repository Layout

The repositories should be checked out as sibling directories:

```text
Documents/Projects/
├── ProjectNotes/
├── ProjectNotes.wiki/
├── SqliteSyncPro/
└── vcpkg/
```

## vcpkg

Clone `vcpkg` if you do not already have it:

```bash
git clone https://github.com/microsoft/vcpkg.git
```

Bootstrap it once:

```bash
# macOS / Linux
./bootstrap-vcpkg.sh

# Windows
bootstrap-vcpkg.bat
```

## Qt 6

Install Qt using the Qt online installer.

Recommended selections:

- **Windows and Linux:** Qt **6.10.x** for the desktop platform
- **macOS:** Qt **6.11.1** for macOS
- **iOS:** Qt **6.11.1 for iOS** if you plan to build the mobile app
- **Qt Creator**
- **CMake**
- **Ninja**

For the mobile app, make sure your Qt installation includes:

- `Qt Quick`
- `Qt Quick Controls 2`
- `Qt Declarative`
- `Qt Network`
- `Qt SQL`

### macOS and iOS Qt version requirement

Build the macOS desktop and iOS applications with **Qt 6.11.1**. Qt 6.10 has a proxy sort/filter issue that affects Project Notes' `SortFilterProxyModel`-backed views. Keep the macOS and iOS kits on 6.11.1 rather than mixing Qt versions.

Because desktop plugins load PyQt6 in-process, the macOS PyQt6 wheels must match the Qt kit. With Qt 6.11.1, install the matching PyQt6 packages:

```bash
pip install "PyQt6==6.11.0" "PyQt6-WebEngine==6.11.0"
```

Those wheel versions resolve their bundled Qt libraries to Qt 6.11.1.

## Python

Current CMake expectations are:

- **Windows:** Python **3.13**
- **macOS:** Python **3.13**
- **Linux:** Python **3.12 or newer**

On macOS and Windows, the current build is designed around the **python.org** installer rather than a Homebrew Python runtime.

## Third-Party Libraries

The project currently uses a mix of repo manifests and manually installed libraries.

Important notes:

- On **Windows**, `ProjectNotes/vcpkg.json` covers the desktop app's OpenSSL and Hunspell dependencies during configure.
- On **macOS** and **iOS**, you should expect to install some packages manually. Linux development builds normally use distro packages; the Flatpak build supplies its SDK dependencies through its manifest.
- The **Project Notes Remote Host** app from `SqliteSyncPro/admin` may also require `libpq` and related PostgreSQL client libraries.

## Qt Creator Setup

If you use Qt Creator, add the vcpkg toolchain file to each relevant kit:

```text
CMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake
```

## Dependency Sources By Platform

### Windows

- **Visual Studio 2022** for the compiler toolchain
- **python.org Python 3.13**
- **vcpkg** for OpenSSL, Hunspell, and Remote Host runtime dependencies

### macOS

- **Xcode** and Xcode Command Line Tools
- **python.org Python 3.13**
- **Homebrew** for developer tools and optional PostgreSQL client tooling
- **vcpkg** for C/C++ libraries such as OpenSSL, Hunspell, and `libpq`

### Linux

- your distro package manager for build tools, Qt dev packages, Python 3.12-or-newer dev packages, Hunspell dev packages, and OpenSSL dev packages
- `vcpkg` is optional today on Linux; distro packages are the simpler path
