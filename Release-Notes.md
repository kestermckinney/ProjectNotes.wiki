### Version 5.0.1

#### New Features
  * **Mobile companion app (iOS)** — New `ProjectNotesMobile` app built with Qt Quick/QML providing a native mobile interface for the same SQLite database, including:
    - Projects list, project details, and team members
    - People and clients pages with detail views
    - Project notes with action item detail pages
    - Project tracker with tracker item details and comments
    - Project locations, status items, and meeting attendees
    - All-items view across projects
    - Sync settings and preferences pages
    - Tab-bar and hamburger drawer navigation
    - iOS app icon set and launch screen
  * **Shared core library (`ProjectNotesCore`)** — Common database objects and query model code extracted into a shared library used by both the desktop and mobile targets
  * **Quick Search toolbar** — A live filter search box added to the desktop toolbar that instantly narrows the current page's table view as you type; clears automatically when navigating to a different page

#### Fixes
  * Fixed debug build to not produce the release package
  * Various build system improvements to support both desktop and mobile targets

### Version 5.0.0

#### New Features
  * Added macOS installer with:
    - Signed and notarized `.pkg` installer built via `productbuild`
    - DMG wrapping for distribution
    - Embedded Python.framework bundled inside the app bundle
    - Hardened-runtime entitlements for embedded Python
  * Plugins can now be placed in the user's home folder (`~/ProjectNotes/plugins/`) in addition to the application plugins folder, making it easier to add custom plugins without modifying the application directory
  * Added cloud synchronization via SqliteSyncPro with support for:
    - Self-hosted PostgREST servers for complete data sovereignty
    - Supabase cloud hosting for managed database services
    - Transparent background synchronization that runs while the application operates
    - Row-level AES-256-GCM encryption for sensitive data protection
  * Database synchronization simplifies setup — no manual configuration of database files across machines needed
  * New **File > Cloud Sync Settings...** menu option to configure cloud connection parameters:
    - Host type selection (Self-Hosted or Supabase)
    - PostgREST server URL for self-hosted deployments
    - Email and password for authentication
    - Optional encryption passphrase for data at rest and in transit
    - Supabase anonymous key for cloud deployments
  * Automatic table discovery — only tables with required sync columns (id, updateddate, syncdate) are synchronized
  * Manual encryption key support for advanced integration scenarios
- **Database Cloud Syncing** — Added SQLite sync to cloud, simplifying database setup across machines
- **Sync All** — New "Sync All" menu option to synchronize all project data at once
- **Sync Status** — Sync status is now displayed in the interface
- **Drag and Drop** — Support for dragging and dropping file names and contact info
- **Export Tracker Items Plugin** — New plugin for exporting tracker items
- **Quick Team Member Add** — Added quick team member add functionality

### Improvements

- UI improvements when selecting records
- Performance optimizations throughout the application
- Added ability to filter out Cancelled and Deferred items by default
- Python plugin code optimized (string and loop improvements, standard naming conventions)
- Added defaults to plugin settings
- Additional logging added for sync operations
- Refactored C++ codebase for maintainability
- Modularized database structure files
- Updated Python plugin field names for v5.0.0 database schema
- Updated application_version table schema and upgrade logic
- Cross-thread row change propagation now uses Qt signals/slots
- Removed duplicate row ID in XML export

#### Documentation Improvements
  * Significantly expanded View Menu documentation with detailed explanations and examples
  * Expanded History Menu documentation explaining page state persistence and history navigation
  * Added comprehensive Log Viewer documentation to Plugins Menu
  * Completely rewrote "Presenting to Clients" section with strategies for using Internal Items and Filter Tool to hide sensitive information from clients
  * Major rewrite of "Adding Functionality" documentation covering:
    - Plugin architecture (main thread vs background threads)
    - Auto-reload mechanism for rapid plugin development
    - Complete explanation of required global variables (pluginname, plugindescription, pluginmenus, plugintimerevent)
    - QSettings usage for plugin configuration storage
    - Settings dialog best practices with PyQt6 examples
    - Detailed explanation of embedded Python functions (projectnotes.update_data and projectnotes.get_data)
    - Critical warnings about delete attribute and foreign key relationship dangers
  * Added Built-In Standard Plugins overview explaining configurability and highlighting IFS plugin compatibility notes
  * Added comprehensive "Variable Replacement in Plugins" section explaining:
    - XML tree path syntax: `[$tablename.columnname.rownumber]`
    - Relationship between plugin configurations and XML data
    - Real-world examples for My Shortcuts, template documents, and email configuration
  * Renamed all image files with meaningful names (e.g., icon-navigate-back.png, icon-new-item.png, etc.)
  * Enhanced standard plugin settings documentation with practical configuration examples

#### Fixes
  * Fixed internal column not hiding in Project Notes table when "View Internal Items" is unchecked
  * Fixed formatting in Edit Menu documentation (added blank lines before numbered lists for proper markdown rendering)
  * Fixed many issues with Copy Record
  * Fixed delete check search
  * Fixed update check for delete flag
  * Fixed Search Page failing bug
  * Fixed column colors and HTML text rendering in search
  * Fixed AppSettings crash on close
  * Fixed intermittent QTableView repaint after updateDisplayData
  * Fixed Preferences dialog
  * Fixed Filter Dialog and added save for last location in additional dialogs
  * Fixed plugin items for Apple
  * Fixed exported email dates in plugins
  * Fixed menus and crash when editing meeting and email types
  * Fixed record lock issue and reloading of edited records
  * Fixed release build on Windows to find PostgreSQL drivers
  * Fixed debug build include
  * Revamped record update processing from imports
  * Removed extra database upgrade steps

### Version 4.1.0

#### New Features
  * Added export for tracker items plugin
  * Added quick team member add
  * Added inserting and deleting replication
  * Added ability to filter out Cancelled and Deferred items by default

#### Improvements
  * Complete refactor of C++ code for improved performance
  * Refactored Python code to use standard naming conventions
  * Python string and loops optimization
  * Modularized database structure files
  * Updated application_version table schema and upgrade logic

#### Fixes
  * Fixed AppSettings crash on close
  * Fixed Search Page failing bug
  * Removed file watcher and replaced it with polling for better stability
  * Fixed menus and crash when editing meeting and email types
  * Fixed Filter Dialog display and behavior
  * Fixed record lock issue and reloading of edited records
  * Fixed column colors and HTML text rendering in search
  * Fixed checking for removing people from team by changing their name
  * Fixed file watcher reset when app gets focus
  * Various upgrade fixes

### Version 4.0.0

#### New Features
  * Updated to Qt 6.10.0
  * Added IFS Sync integration
  * Added File Finder functionality
  * Added GraphAPI integration for calendar and contact operations
  * Added Template add-ins support
  * Improved file locking mechanism
  * New email type handling

#### Improvements
  * Complete restructure of PNDatabaseObjects and PNSQLQueryModel
  * Many plugin system fixes and improvements
  * Added callable update_data and get_data methods for plugins
  * Added skip and top features to get_data method
  * Improved plugin processing and module reloading
  * Updated installer to reduce duplicate files
  * Enhanced LogViewer to handle large files

#### Fixes
  * Many sync fixes and improvements
  * Fixed XML Import and reworked data display refresh
  * Fixed meeting creation and tracker report generation
  * Fixed embedded icons display
  * Fixed SSRS report generation
  * Fixed file select button delegate
  * Fixed email type handling
  * Improved thread completion on app exit
  * Various menu and dialog state save fixes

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
