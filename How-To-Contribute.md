# How To Contribute

Thanks for your interest in ProjectNotes.

## Good Areas To Help

- Linux packaging
- Android bring-up
- reducing hard-coded tool paths
- normalizing `vcpkg` manifests across repositories
- documenting reproducible build environments
- improving mobile setup and deployment guidance

## Build And Install Documentation

The build documentation is split across focused pages:

- [[Build Prerequisites]]
- [[Desktop Builds]]
- [[Installer Builds]]
- [[Mobile Builds]]
- [[Architecture and Design]]

## Roadmap

Planned work is tracked in the public [Project Notes — High Level Roadmap](https://github.com/users/kestermckinney/projects/4/views/1). Check it before starting a larger feature and link related issues or pull requests to the relevant roadmap item.

## Repository Layout

ProjectNotes development expects sibling checkouts:

```text
Documents/Projects/
├── ProjectNotes/
├── ProjectNotes.wiki/
├── SqliteSyncPro/
└── vcpkg/
```

`SqliteSyncPro` is required because ProjectNotes links directly to `SqliteSyncProLib`.

## Current Packaging Status

| Platform | Packaging status |
|---|---|
| Windows | Installer available |
| macOS | Installer available |
| Linux | Self-hosted Flatpak available |
| iOS | App Store archive/export script available on macOS |
| Android | Planned |

## Suggested Next Improvements

- Replace hard-coded Python and vcpkg paths with configurable defaults
- Add Android toolchain setup once mobile work starts
