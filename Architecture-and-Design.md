# Architecture and Design

Project Notes is a Qt/C++ application suite with QML user interfaces, a shared SQLite data layer, and an embedded Python automation system. The desktop and mobile applications share the same data model so records behave consistently across devices.

## Components

```text
ProjectNotesDesktop (default desktop app, Qt Quick/QML)
        │
        ├── DesktopAppController and QML presentation layer
        ├── embedded Python plugins and background threads
        └── ProjectNotesCore (shared static C++ library)
                ├── database schema, upgrades, and SQLite models
                ├── query, filtering, sorting, and logging
                └── SqliteSyncProLib (cloud synchronization)

ProjectNotesMobile (separate iOS CMake project, Qt Quick/QML)
        └── AppController and mobile QML presentation layer
                └── ProjectNotesCore and SqliteSyncProLib
```

## Desktop Applications

`ProjectNotesDesktop/` is the default shipped desktop application. It uses Qt Quick Controls 2 and QML, with C++ controllers exposing the data layer and desktop services to QML. Its normal target is `ProjectNotes` (the application output is branded **Project Notes**).

The root-level Qt Widgets application remains available as the deprecated `ProjectNotesWidgets` target. It is disabled by default and can be included with `-DBUILD_WIDGETS_LEGACY=ON`. Both desktop frontends use `ProjectNotesCore`, so a data-layer change affects either frontend and the mobile app.

## Shared Core and Synchronization

`ProjectNotesCore/` builds a static library from the repository-root database, model, query, filter, and logging sources. This deliberately avoids duplicate copies of the business and data logic in desktop and mobile applications.

`SqliteSyncPro` is a required sibling checkout. The normal desktop configuration adds `../SqliteSyncPro/src`; Flatpak configuration supplies an in-build source path instead. The library provides the synchronization integration used by the applications.

## Plugins and Runtime Resources

The desktop application embeds Python and loads automation from the `plugins/` and `threads/` directories. It adds the adjacent `site-packages/PyQt6` paths at runtime, so local builds and bundles must make those files available.

On non-macOS platforms the build normally symlinks plugins and threads into the output directory. On macOS Debug it also uses symlinks; macOS Release requires the `sync_plugins` target to copy the real plugin resources into the application bundle. Hunspell is discovered at configure time and enables spell-check features when available.

The application uses a single-instance guard. Use `--developer-profile NAME` to run against a separate settings profile while developing or testing.

## Mobile Application

`ProjectNotesMobile/` is a separate, iOS-focused top-level CMake project; it is not added to the desktop build. It uses its own QML module and C++ controllers, while linking the shared core and synchronization library. It targets iOS 16 or later and has separate Xcode signing, asset, and packaging configuration. See [[Mobile Builds]] for the iOS build and App Store archive workflow.

## Build and Packaging Design

The root CMake project builds the default QML desktop app and generates `version.h` from `version.h.in`. Windows deployment uses a custom `deploy` target and installer workflow; macOS release builds run `macdeployqt` and bundle Python; Linux ships through the Flatpak configuration. The iOS archive/export flow is `packaging/ios/build_appstore.sh`.

See [[Build Prerequisites]], [[Desktop Builds]], [[Installer Builds]], and [[Mobile Builds]] for platform-specific instructions.
