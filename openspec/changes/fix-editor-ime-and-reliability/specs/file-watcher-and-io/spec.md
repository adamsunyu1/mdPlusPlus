# Spec: Parent-Directory File Watcher, Atomic I/O, Safe Theme Storage & Tab/ImageScope Lifecycle

## MODIFIED Requirements

### Requirement: Parent-Directory File Watching with Event Filtering & Retry
The Rust watcher (`src-tauri/src/watcher.rs`) MUST watch parent directories (`RecursiveMode::NonRecursive`) instead of individual file paths, deduplicate and filter events strictly to registered files, and only track watches that succeeded.

#### Scenario: Detecting atomic temp-file + rename saves
- **GIVEN** `watch_files` is called with `["/dir/note.md"]`
- **WHEN** an external editor or AI assistant writes `/dir/.note.md.tmp` and atomically renames it over `/dir/note.md`
- **THEN** the watcher SHALL continue receiving events on `/dir` (`NonRecursive`), match `/dir/note.md` (including macOS `/tmp` vs `/private/tmp` canonicalization), and emit `"file-changed"` containing the original registered path `"/dir/note.md"`.

#### Scenario: Filtering sibling files and deduplicating bursts
- **GIVEN** `/dir/note.md` is watched and `/dir/other.txt` is NOT watched
- **WHEN** the 300ms debounce window receives multiple events for `/dir/note.md` and events for `/dir/other.txt`
- **THEN** `"file-changed"` SHALL contain `"/dir/note.md"` exactly once and SHALL NOT contain `"/dir/other.txt"`
- **AND** if only unwatched sibling files changed, no `"file-changed"` event SHALL be emitted.

#### Scenario: Retrying failed directory watches
- **GIVEN** watching a directory fails transiently during a `watch_files` call
- **WHEN** `watch_files` is invoked again later
- **THEN** the failed directory SHALL NOT have been recorded in `watched_dirs`, so the next sync retries watching it cleanly.

---

### Requirement: Atomic File Writes for Documents, Custom Themes & Recent History
All Rust persistence writes (`write_text_file`, `save_custom_theme`, and `add_recent`) MUST write atomically via a same-directory temporary file, flush/sync to disk, and rename over the target path.

#### Scenario: Atomic overwrite without partial corruption or leftover temp files
- **GIVEN** an existing file at `path`
- **WHEN** `atomic_write(path, bytes)` executes
- **THEN** it SHALL write to a unique sibling temp file in the same directory, call `sync_all()`, preserve Unix permissions (and follow symlinks to avoid replacing a symlink with a regular file), and rename over the target (with transient sharing-violation retry on Windows)
- **AND** on error, the temporary file SHALL be removed and the original file SHALL remain untouched.

---

### Requirement: Custom Themes Stored Strictly in App Data Directory with Safe Migration
Custom CSS themes (`src-tauri/src/commands/files.rs`) MUST always be read from and written to `app_data_dir()/themes` and MUST NEVER write inside `.app` bundles or installation directories.

#### Scenario: Packaged macOS/Windows build saves custom themes safely
- **GIVEN** the application is running from `/Applications/md++.app/Contents/MacOS/md++` or a Windows installation directory
- **WHEN** `list_custom_themes`, `save_custom_theme`, `read_custom_theme`, or `delete_custom_theme` is invoked
- **THEN** `get_themes_dir` SHALL resolve strictly to `app_data_dir()/themes`
- **AND** all theme filename operations SHALL validate against path traversal, dotfiles, and non-`.css` filenames.

#### Scenario: One-time non-destructive migration from legacy portable themes directory
- **GIVEN** a legacy `<install_dir>/themes/` directory exists containing `legacy.css` and `app_data_dir()/themes/.migrated-v1` does not yet exist
- **WHEN** `migrate_legacy_themes` runs
- **THEN** `legacy.css` SHALL be copied atomically into `app_data_dir()/themes/legacy.css` (without overwriting existing files or modifying the legacy directory), and `.migrated-v1` SHALL be created
- **AND** if the user later deletes `legacy.css`, subsequent launches SHALL NOT resurrect it.

---

### Requirement: Per-File Self-Save Suppression & Fresh-State File Watcher Hook
`useFileWatcher.ts` and `editStore.ts` MUST suppress only self-triggered saves for the matching file and content, MUST read fresh Zustand state across async boundaries, and MUST serialize concurrent events per file.

#### Scenario: Saving File A does not mute external edits to File B
- **GIVEN** Tab A (`a.md`) and Tab B (`b.md`) are open and the user saves `a.md`
- **WHEN** an external process modifies `b.md` within 2 seconds of saving `a.md`
- **THEN** `isSelfSaveEvent('b.md', contentB)` SHALL return `false` and Tab B SHALL refresh immediately
- **AND** the watcher echo for `a.md` with identical saved content SHALL return `true` and be ignored
- **AND** an external modification to `a.md` within 2 seconds whose content differs from the saved snapshot SHALL NOT be ignored.

#### Scenario: Fresh Zustand state after async `readFile`
- **GIVEN** a `file-changed` event arrives and `await readFile(path)` is in progress
- **WHEN** the user closes the tab, starts editing and makes the draft dirty, or exits Revision mode before `readFile` resolves
- **THEN** `useFileWatcher` SHALL re-read fresh `tabsStore`, `editStore`, and `revisionStore` state after `await readFile` and respect the latest tab existence, dirty draft protection, and revision target scoping.

---

### Requirement: Tab Lifecycle Hygiene & `ImageScope` Pruning
`tabsStore.ts` and `src-tauri/src/local_images.rs` MUST keep lazy flags, background highlighting, memory maps, types, and `ImageScope` directory permissions strictly synchronized with open tabs.

#### Scenario: `updateSource` on lazy and inactive tabs
- **GIVEN** an inactive or lazy tab receives `updateSource(id, source, rendered)`
- **WHEN** `updateSource` completes
- **THEN** `isLazy` SHALL be set to `false`, `isLoading` to `false`, and `loadError` cleared
- **AND** `scheduleHighlight` SHALL NOT run eagerly while `id !== activeTabId` (while bumping `highlightVersions` to invalidate any stale highlight task).

#### Scenario: Cleaning up per-tab caches and `ImageScope` on tab close
- **GIVEN** Tab A in `/dir-a/a.md` and Tab B in `/dir-b/b.md` are open
- **WHEN** Tab A is closed (via `closeTabNow`, `closeTabsToLeft`, `closeTabsToRight`, `closeOtherTabs`, or `closeAllTabsNow`)
- **THEN** both `scrollPositions` and `highlightVersions` entries for Tab A SHALL be deleted
- **AND** `syncImageScope` SHALL be invoked with remaining active tab paths so `ImageScope` immediately rejects `mdpp-img://` requests under `/dir-a` (`403 FORBIDDEN`) while continuing to serve `/dir-b` (`200 OK`)
- **AND** unused `Tab.tocExpanded` SHALL be removed from `Tab` and all call sites.
