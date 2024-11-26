### Version 3.3.0

#### New Features
  * Added get_data, and update_data
  * Added support for multi-threaded calls to get_data, and update_data
  * Removed wait cursor from all plugin calls

### Version 3.2.1

#### New Features
  * Code updated to support Qt 6.7.2
  * Removed help system and replaced it with readthedocs.io solution
  

### Version 3.2.0

#### New Features
  * Code updated to support Qt 6.5.3
  * PyQt6 replaced PyQt6 for plugins

### Version 3.1.7

#### New Features
  * Added new email features in common.py
  * Added copy location path to clipboard plugin
  * Added send location file as an attachment plugin

#### Fixes
  * Fixed export for plugin to work correctly when sorting the table view
  * Added the project name and project number to the project locations export
  * Added a delete function the XML import, see help in application

### Version 3.1.5

#### Fixes
  * Right-click new item crashes application
  * Data not updating on related pages when changed
  * Sometimes action items are showing when sending meeting notes

### Version 3.1.3

#### New Features
  * Page state saved, navigating to the same project puts you back where you were before
  * Page history menu, the most recent 15 pages are stored

### Version 3.1.2

#### Fixes
  * Note not exporting via XML from a project
  * Priority color not showing - combo box not checking forground and background color

### Version 3.1.0

#### New Features
  * Inline spell checking throughout the application
  * Paste Unformatted text
  * Font size is adjustable throughout the application for presenting purposes

#### Fixes
  * Copying a meeting copies attendees
  * Copying a project copies team members
  * Right-click add to dictionary fixes
  * Unique stamp added to value when copying unique values
  * Drop downs not saving values that weren't selected, typed in values are allowed now
  * Note editor moving scroll bars and loosing undo buffer when loosing focus

### Version 3.0.0
  * A Near Complete Rewrite
  * Moved to a Single Document Interface from a Multi-Document Interface
  * Migrated to the Qt based platform from wxWidgets
  * Switched from embedded Lua to embedded Python for plugin-in customization
  * Removed client based filter
  * Removed view of all task for all projects
  * Added automatic filter of Resolved tasks
  * Added automatic filter of Internal items
  * Made record filtering of table views more universal
  * Integrated help documents view within application
  * Application renamed to "Project Notes 3" to allow for side by side install
    - to be renamed later without the " 34"

### Version 1.2.0

#### Fixes
  * Changes to Tracker/Action item comments change the updated date
  * Removed unused fields from the PCR template
  * Fixed error when double clicking a new action item
  * Fixed broken database search and listed items are made visible even when at the bottom of a long list
  * Fixed filter window not allowing keyboard input, missing search columns, and broken search range feature
  * Fixed various spelling errors
  * Fixed help file spellings

### Version 1.1.5

#### New Features
  * Many help file additions including custom plugins

#### Fixes
  * Status report date in email header incorrect
  * PO Totals fixed on Cornerstone status report

### Version 1.1.4
  * New Features
  * Default meeting location added to global settings

#### Fixes
  * XML Import can ignore record identifiers from other databases
  * Tracker report crashes when no items present
  * Find and replace crashes in a cell
  * Spell check and find and replace do not save in a cell
  * Action Item Details panel goes blank
  * Data view scrolls to hidden row when adding a new row
  * People list not refreshing when you add a company name
  * Some screens flickered while refreshing after an import

### Version 1.1.2

#### New Features
  * Job Title added to contacts import export
  * Role added to project imports
  * Stack dump added to LuaConsole

#### Fixes
  * People filter when using a text filter
  * Import of projects not working on Active status
  * Tracker Report and other XML items not sorting

### Version 1.1.0

#### New Features
  * Integrated help system

#### Fixes
  * Item Tracker list crashes when enabling/disabling filter

### Version 1.0.5

#### Initial Release
  * Project earned value tracking
  * Project team member tracking
  * Project artifacts tracking
  * Project notes/meetings tracking
  * Project issue tracking and meeting action items
  * Project performance monitoring
  * XML import/export capability
  * Full Lua script plugin integration
  * Full Windows COM functionality in Lua using LuaCOM
  * Simple Lua script editing

#### Included Plugins
  * Microsoft Outlook import/export
  * Send common meeting invites
  * Send standard formatted email messages to team members
  * Export and archive project related emails
  * Export and archive meeting notes
  * Generate new project documents from templates
  * Open the plugin editor

#### Cornerstone Controls
  * Generate status reports from IFS
  * Import project earned value metrics from IFS
  * Automatically check and map standard network drives
  * Schedule common meetings: Kickoffs, Lessons Learned, One on One, etc..
