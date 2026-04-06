## Prerequisites (All Platforms)

### Repository layout

All three repositories must be checked out as sibling directories:

```
Documents/Projects/
├── ProjectNotes/       ← this repo
├── SqliteSyncPro/      ← required sibling (linked as SqliteSyncProLib)
└── vcpkg/              ← Microsoft vcpkg package manager
```

Clone vcpkg if you don't have it:

```bash
git clone https://github.com/microsoft/vcpkg.git
```

### Qt 6.10

Download the Qt Installer from [https://www.qt.io/download](https://www.qt.io/download) and install:

* **Qt 6.10.x** — select the kit for your platform (see platform sections below)
* **Qt Creator 12+** — recommended IDE

### Configuring vcpkg in Qt Creator

vcpkg handles Hunspell and OpenSSL automatically via `vcpkg.json`.  You do **not** need to build Hunspell manually.

In Qt Creator, open **Edit → Preferences → Kits** and add the following to each kit's **CMake Configuration**:

```
CMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake
```

---

## Building on Ubuntu / Linux

### Install system packages

```bash
sudo apt install build-essential cmake ninja-build
sudo apt-get install qtbase6-dev qt6-base-dev-tools qt6-tools-dev
sudo apt-get install libgl1-mesa-dev           # required by Qt Widgets
sudo apt-get install python3.14-dev
```

### Configure and build

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake \
    -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

vcpkg will automatically download and build Hunspell and OpenSSL on first configure.

---

## Building on macOS

### Install Xcode Command Line Tools

```bash
xcode-select --install
```

### Install Python 3.13

Download and install the **python.org macOS Framework installer** (not Homebrew) from [https://www.python.org/downloads/](https://www.python.org/downloads/).  The build expects the Framework at `/Library/Frameworks/Python.framework/Versions/3.13`.

### Qt 6.10 for macOS

In the Qt Installer select:

* **Qt 6.10.x → macOS**
* **Developer and Designer Tools → Qt Creator, CMake, Ninja**

### Configure and build

Open `ProjectNotes.pro` in Qt Creator, or build from the command line:

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake \
    -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

The post-build steps automatically:
1. Copy `plugins/`, `threads/`, and `dictionary/` into the app bundle
2. Run `macdeployqt` to deploy Qt frameworks
3. Bundle `Python.framework` into `Contents/Frameworks` with corrected rpaths

A `sync_plugins` CMake target is also available to quickly re-sync only Python files during development without a full rebuild.

---

## Building on Windows

### Install Visual Studio 2022

Install **Visual Studio Community 2022** with the **Desktop development with C++** workload.

### Install Python 3.13

Download and install **Python 3.13 (64-bit)** from [https://www.python.org/downloads/](https://www.python.org/downloads/).

Also download the **Python 3.13 embeddable package (64-bit)** — this is used when staging the Windows installer.  Extract it to a known location (default expected by CMake: `C:/Users/<you>/Documents/python-3.13.2-embed-amd64`).

### Install Qt 6.10 for Windows

In the Qt Installer select:

* **Qt 6.10.x → MSVC 2022 64-bit**
* **Developer and Designer Tools → Qt Creator, CMake, Ninja**

### Configure and build

Open Qt Creator, configure the kit with the vcpkg toolchain file (see Prerequisites), then open `CMakeLists.txt` and build.

Command-line equivalent:

```cmd
cmake -B build -G "Ninja" ^
    -DCMAKE_TOOLCHAIN_FILE=..\vcpkg\scripts\buildsystems\vcpkg.cmake ^
    -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

vcpkg handles Hunspell and OpenSSL automatically — no manual Hunspell build required.

---

## Building the macOS Installer

Both **Project Notes** and **Project Notes Remote Host** (from SqliteSyncPro) must be built in Release before running the installer script.

### One-time setup: notarization credentials

Store your Apple notarization credentials in the keychain:

```bash
xcrun notarytool store-credentials ProjectNotes-Notarize \
    --apple-id your@apple.id \
    --team-id YOURTEAMID \
    --password your-app-specific-password
```

You will also need a **Developer ID Application** and **Developer ID Installer** certificate in your keychain.

### Build the installer

```bash
cd packaging/macos
./build_installer.sh --all
```

`--all` signs both app bundles, builds component and distribution packages via `pkgbuild`/`productbuild`, notarizes, staples, and wraps everything in a `.dmg`.

Individual flags for iterative development:

| Flag | Effect |
|------|--------|
| *(none)* | Build unsigned `.pkg` only |
| `--sign` | Code-sign both bundles |
| `--notarize` | Sign + submit for notarization (implies `--sign`) |
| `--dmg` | Wrap the `.pkg` in a `.dmg` |
| `--all` | `--sign --notarize --dmg` |

Output is written to `packaging/macos/output/`.

Override build directories if your Qt Creator kit name differs:

```bash
PN_BUILD_DIR=/path/to/ProjectNotes/build/MyKit-Release \
SA_BUILD_DIR=/path/to/SqliteSyncPro/build/MyKit-Release/admin \
./build_installer.sh --all
```

---

## Building the Windows Installer

### Install NSIS

Download and install NSIS from [https://nsis.sourceforge.io/](https://nsis.sourceforge.io/).  Install the **MultiUser** and **EnVar** plugins (an EnVar plugin zip is included at `packaging/windows/EnVar_plugin.zip`).

### Build and stage

From a Visual Studio Developer Command Prompt (or Qt Creator's integrated terminal):

```cmd
packaging\windows\build_installer.bat
```

This script:
1. Runs `cmake --build . --target deploy` — stages the executable, Qt DLLs via `windeployqt`, vcpkg runtime DLLs, the Python embeddable distribution, site-packages, plugins, threads, and dictionary into `build/<kit>/deploy/`
2. Runs `makensis packaging/windows/setupscript.nsi` to produce `packaging/windows/ProjectNotes-Setup64.exe`

### Adjusting paths

If your Python embeddable distribution or site-packages are in non-default locations, override the CMake cache variables on the configure step:

```cmd
cmake -B build ^
    -DPYTHON_EMBED_DIR="C:\path\to\python-3.13.2-embed-amd64" ^
    -DPYTHON_PACKAGES_DIR="C:\Program Files\Python313\Lib\site-packages" ^
    -DSQLITESYNCPRO_BUILD_DIR="C:\path\to\SqliteSyncPro\build\<kit>"
```

### Access the SQLite database

Install **SQLiteStudio** to inspect and troubleshoot the application database: [https://sqlitestudio.pl/](https://sqlitestudio.pl/)
