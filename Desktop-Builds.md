# Desktop Builds

This page covers desktop builds for Windows, macOS, and Linux.

## Windows

### Install prerequisites

Install:

- **Visual Studio Community 2022**
  - workload: **Desktop development with C++**
- **Python 3.13 (64-bit)** from [python.org](https://www.python.org/downloads/)
- **Python 3.13 embeddable package (64-bit)** from python.org
- **Qt 6.10.x → MSVC 2022 64-bit**

### vcpkg dependencies

For the main ProjectNotes desktop build, manifest mode should install the Windows dependencies automatically on first configure if the vcpkg toolchain file is enabled.

If you are also building the **Project Notes Remote Host** app from `SqliteSyncPro`, make sure the PostgreSQL client library is installed in vcpkg as well:

```cmd
vcpkg install libpq:x64-windows
```

### Configure and build

Open `ProjectNotes/CMakeLists.txt` in Qt Creator with the **MSVC 2022 64-bit** Qt kit, or use the command line:

```cmd
cmake -B build -G "Ninja" ^
    -DCMAKE_TOOLCHAIN_FILE=..\vcpkg\scripts\buildsystems\vcpkg.cmake ^
    -DCMAKE_BUILD_TYPE=Release

cmake --build build --config Release --parallel
```

### Notes

- The Windows installer flow expects both a normal Python installation and the embeddable Python package.
- If your Python embeddable folder or `site-packages` folder is in a different location, override:
  - `PYTHON_EMBED_DIR`
  - `PYTHON_PACKAGES_DIR`
  - `SQLITESYNCPRO_BUILD_DIR`

---

## macOS

### Install prerequisites

Install:

- **Xcode**
- **Xcode Command Line Tools**
- **Python 3.13** from [python.org](https://www.python.org/downloads/)
- **Qt 6.11.1 → macOS**

Recommended Homebrew tools:

```bash
brew install cmake ninja pkgconf
```

Optional but useful for Remote Host development:

```bash
brew install libpq
```

### vcpkg dependencies

ProjectNotes on macOS relies on libraries that are not fully covered by the current repo manifest. Install the matching packages for your architecture.

Examples:

```bash
# Apple Silicon
./vcpkg install openssl:arm64-osx hunspell:arm64-osx

# Intel Mac
./vcpkg install openssl:x64-osx hunspell:x64-osx
```

If you plan to build **Project Notes Remote Host**, also install `libpq` for the matching architecture:

```bash
# Apple Silicon
./vcpkg install libpq:arm64-osx-dynamic

# Intel Mac
./vcpkg install libpq:x64-osx-dynamic
```

### Configure and build

Open `ProjectNotes/CMakeLists.txt` in Qt Creator with the macOS Qt kit, or build from the command line:

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake \
    -DCMAKE_BUILD_TYPE=Release

cmake --build build --config Release --parallel
```

### Notes

The QML desktop build is the default desktop target. The legacy Widgets frontend is retained for compatibility but is off by default; add `-DBUILD_WIDGETS_LEGACY=ON` only when you need it.

Use Qt **6.11.1** on macOS. Qt 6.10 has a proxy sort/filter issue that affects the application's `SortFilterProxyModel` views. Update the embedded PyQt6 wheels to the matching 6.11 series as described in [[Build Prerequisites]].

The macOS build includes post-build steps that:

1. copy or symlink `plugins/`, `threads/`, and `dictionary/`
2. run `macdeployqt`
3. bundle the Python framework into the app

---

## Linux

Project Notes is distributed for Linux as a self-hosted Flatpak. Source builds are also supported for development.

### Install prerequisites

Use your distro packages for the toolchain and desktop dependencies.

Typical Ubuntu or Debian-style packages:

```bash
sudo apt install build-essential cmake ninja-build pkg-config
sudo apt install qt6-base-dev qt6-base-dev-tools qt6-tools-dev qt6-tools-dev-tools
sudo apt install libgl1-mesa-dev libhunspell-dev libssl-dev
```

Python is the main version-sensitive dependency on Linux. The current CMake logic requires **Python 3.12 development headers or newer**:

```bash
sudo apt install python3.12-dev
```

If your distro provides a newer supported Python, CMake accepts it. Use the matching `python3-dev` package name on distributions that do not package Python 3.12 separately.

### Configure and build

```bash
cmake -B build \
    -DCMAKE_BUILD_TYPE=Release

cmake --build build --config Release --parallel
```

### Notes

- Linux users can run from the build tree during development. For end users, use the [Flatpak installation guide](https://github.com/kestermckinney/ProjectNotes/blob/main/docs/Introduction/InstallLinux.md).
- If you prefer to use `vcpkg` on Linux, you can, but today the simpler path is to rely on distro packages for Linux desktop development.
