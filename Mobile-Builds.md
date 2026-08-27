# Mobile Builds

This page covers the current mobile build status for iOS and the planned Android work.

## iOS

The mobile app lives in:

```text
ProjectNotes/ProjectNotesMobile
```

It is currently an **iOS** app. The easiest supported build flow is through **Qt Creator on macOS**.

### Install prerequisites

Install:

- **Xcode**
- **Xcode Command Line Tools**
- **Qt 6.11.1 for iOS**
- **Qt 6.11.1 for macOS**

On Apple Silicon, the current CMake file expects the simulator build to use **x86_64 iOS simulator binaries**. Install Rosetta if needed:

```bash
softwareupdate --install-rosetta --agree-to-license
```

### Install vcpkg iOS dependencies

Use Qt **6.11.1** for both the iOS kit and the host macOS kit. Qt 6.10 has a proxy sort/filter issue that affects Project Notes' sorted and filtered views.

The mobile app hard-codes OpenSSL lookup paths inside `ProjectNotesMobile/CMakeLists.txt`, so you should install the required iOS triplets explicitly:

```bash
./vcpkg install openssl:arm64-ios
./vcpkg install openssl:x64-ios-simulator
```

### Open and build

Open:

```text
ProjectNotes/ProjectNotesMobile/CMakeLists.txt
```

in Qt Creator and select one of the iOS kits:

- **iOS device** for a physical iPhone or iPad
- **iOS simulator** for simulator testing

Then build and run from Qt Creator.

### Notes

- The iOS project depends on shared code from `ProjectNotesCore`.
- It also links `SqliteSyncProLib`.
- The current iOS deployment target is **iOS 16.0**.
- The app icon and `Info.plist` are stored under `ProjectNotesMobile/ios/`.
- `packaging/ios/build_appstore.sh` builds, archives, exports, and can upload an App Store build. It is intended for a macOS/Xcode environment with the required signing credentials and App Store Connect API credentials configured.

---

## Android

Android is a planned future target, but it is **not set up yet**.

Current status:

- there is no Android packaging directory
- there is no documented Android toolchain flow
- there is no official Android build page in the repo
- the root CMake files contain only placeholder comments for future Android support

When Android work starts, this page should grow a dedicated section for:

- Android Studio, SDK, and NDK prerequisites
- Qt for Android setup
- signing configuration
- APK or AAB packaging

## Suggested Future Work

- remove hard-coded iOS OpenSSL paths and make the triplets configurable
- document a full device-signing workflow for iOS
- add Android bring-up notes once the first target builds
