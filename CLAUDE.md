# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **wiki/documentation repository** for **Project Notes** - a Qt-based desktop application for project management, tracking, and collaboration. The repository contains release notes, contribution guidelines, and build instructions.

- **GitHub:** https://github.com/kestermckinney/ProjectNotes.wiki
- **Source Repository:** https://github.com/kestermckinney/ProjectNotes (separate)

## Project Notes Application Overview

**Project Notes** is a cross-platform desktop application built with Qt that provides:

- **Project Tracking:** Earned value tracking, team member management, artifact tracking
- **Meetings & Notes:** Meeting tracking, notes management, action item tracking
- **Issue Management:** Issue tracking, priority management, status reporting
- **Plugins System:** Custom Python-based plugins for extensibility
- **Spell Checking:** Hunspell integration for inline spell checking
- **Data Exchange:** XML import/export, Microsoft Outlook integration

**Technology Stack:**
- **GUI Framework:** Qt 6.7.2+ (previously Qt 5.15.2)
- **Language:** C++, with Python 3.x plugin support
- **Spell Checking:** Hunspell
- **Database:** SQLite
- **Cross-Platform:** Windows and Ubuntu/Linux support

## Wiki Structure

### Release Notes (Release-Notes.md)
- **Format:** Chronological by version (newest first)
- **Sections:** Version number → New Features → Fixes
- **When to update:** After each release with feature/fix details
- **Current version:** 3.3.0 (preliminary)

### How-To-Contribute (How-To-Contribute.md)
- **Windows Build:** Visual Studio 2019, Qt Creator, Python 3.11, Hunspell
- **Ubuntu Build:** Qt5 dev tools, Hunspell dev libraries, Python development
- **Build Steps:** Must configure Qt Creator build steps to copy plugins and dictionary files
- **Key Dependencies:** Hunspell libraries, Python headers

## Common Tasks

### Adding Release Notes
1. Add a new version section at the top of `Release-Notes.md`
2. List features under "New Features"
3. List bug fixes under "Fixes"
4. Follow existing format: "* Feature/fix description"

### Updating Build Instructions
- **Windows:** Update Visual Studio/Python/Qt versions and pip packages as needed
- **Ubuntu:** Update package names and versions for latest Ubuntu releases
- **Build Steps:** Ensure plugin copying and dictionary copying steps are clear

### Contributing
- See `How-To-Contribute.md` for detailed setup instructions
- Both Windows and Ubuntu build paths are documented with specific versions and paths
- Highlight any new dependencies or configuration changes needed

## Key Context

- **Multi-platform:** Must maintain docs for both Windows and Ubuntu builds
- **Version tracking:** Careful attention to dependency versions (Visual Studio, Qt, Python, etc.)
- **Plugin system:** Users can create custom Python plugins; this should be encouraged in docs
- **Spell checking:** Hunspell is critical infrastructure; dictionary configuration must be explained
- **Database:** SQLite-based; users should understand persistence model
