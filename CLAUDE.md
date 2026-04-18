# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is the GitHub wiki for **Project Notes** — a Qt5/Qt6 C++ desktop application with embedded Python plugin support. This repo contains only documentation (Markdown files); the application source code lives in a separate repository.

## Files

- `Release-Notes.md` — Changelog by version (current: 5.0.0)
- `How-To-Contribute.md` — Build instructions for Ubuntu and Windows

## Application Architecture (for documentation context)

**Core stack:** Qt Creator project (`ProjectNotes.pro`), C++ (Qt5/Qt6), embedded Python 3.x via Python C API, SQLite database.

**Plugin system:** Python plugins live in a `plugins/` folder and are auto-loaded at startup. Plugins use global variables (`pluginname`, `plugindescription`, `pluginmenus`, `plugintimerevent`) and can call `projectnotes.update_data` / `projectnotes.get_data` to interact with the app. Plugin settings use `QSettings`. Background plugins run in threads separate from the main Qt thread.

**Cloud sync (v5.0.0+):** SqliteSyncPro library — supports self-hosted PostgREST or Supabase. Tables must have `id`, `updateddate`, and `syncdate` columns to participate in sync. Row-level AES-256-GCM encryption is available.

**Key dependencies:** Hunspell (spell checking), Python 3.11 (plugins), SQLite (database), PyQt6 (plugin UI dialogs).

**XML data interchange:** Plugin data exchange uses an XML tree path syntax: `[$tablename.columnname.rownumber]`.

## Build Setup Notes

- Ubuntu: install `build-essential`, `libhunspell-dev`, `qtbase5-dev`, `libqt5webkit5-dev`, `qttools5-dev`, `python3-dev`
- Windows: requires Visual Studio 2019, Qt 5.15.2 (MSVC 2019 64-bit), Python 3.11, Hunspell built from source
- Qt project file (`ProjectNotes.pro`) must have `INCLUDEPATH` and `LIBS` manually set to local Hunspell and Python paths on Windows
- Build steps in Qt Creator must copy `plugins/` and `dictionary/` folders to the build output directory
