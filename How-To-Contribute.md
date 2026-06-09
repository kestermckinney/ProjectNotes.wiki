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
| Linux | No official installer yet |
| iOS | Developer build workflow only |
| Android | Planned |

## Suggested Next Improvements

- Add Linux packaging notes when the first distro package is created
- Replace hard-coded Python and vcpkg paths with configurable defaults
- Add Android toolchain setup once mobile work starts
