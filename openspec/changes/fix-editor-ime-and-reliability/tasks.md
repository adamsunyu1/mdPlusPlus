# Tasks: Fix Editor IME/Caret Bugs & Core Reliability Hardening

> **Execution Topology**:
> - **Wave 1 (Parallel, zero overlapping files)**: Execute **Workstream 1** (Rust Backend + CI/Release) and **Workstream 2** (Frontend Core: Editor IME/Caret/Save, AST Revision Renderer, Links, Export, Search) concurrently.
> - **Wave 2 (Sequential after Wave 1)**: Execute **Workstream 3** (Frontend Integration: Stores, Watcher, Content/TitleBar/SearchBar/App, Shortcuts, Cleanup & Docs) and run full end-to-end verification.

---

## Wave 1 — Workstream 1: Rust Backend, File Watcher, Native Openers & CI/Release

### 1.1 Atomic File Writes & Safe Custom Themes Directory (`P0-3`, `P1-2`)
- [x] In `src-tauri/src/commands/files.rs`: implement `pub(crate) fn atomic_write(path: &Path, content: &[u8]) -> Result<(), String>` using a unique sibling temp file in the same directory, `sync_all()`, symlink resolution (`fs::symlink_metadata` + `canonicalize`), Unix permission preservation, and atomic rename (with transient Windows sharing-violation retry and error cleanup).
- [x] In `src-tauri/src/commands/files.rs`: route `write_text_file` and `save_custom_theme` through `atomic_write`.
- [x] In `src-tauri/src/commands/files.rs`: rewrite `get_themes_dir` to ALWAYS resolve to `app.path().app_data_dir()?.join("themes")` (never writing inside `.app`/install dir), extract `migrate_legacy_themes(target_dir, legacy_dir)` performing one-time non-destructive copy of `*.css` gated by a `.migrated-v1` marker, and unify strict filename validation (`resolve_theme_path`) across `save_custom_theme`, `read_custom_theme`, and `delete_custom_theme`.
- [x] In `src-tauri/src/commands/recent.rs`: route `add_recent` persistence through `crate::commands::files::atomic_write`.
- [x] Add Rust unit tests in `src-tauri/src/commands/files.rs` and `recent.rs` covering: atomic overwrite with zero leftover `.mdpp.tmp` files, error rollback leaving original file intact, legacy theme migration + `.migrated-v1` non-resurrection after delete, and invalid theme filename rejection (`../a.css`, `.hidden.css`, `a.txt`, empty string).

### 1.2 Parent-Directory File Watcher (`P1-2`)
- [x] In `src-tauri/src/watcher.rs`: refactor `WatcherState` to share `Arc<Mutex<WatchedRegistry>>` (`files` map + `watched_dirs` map) with the 300ms debouncer callback.
- [x] Watch unique parent directories with `RecursiveMode::NonRecursive`; record a directory in `watched_dirs` ONLY when `watcher.watch(...)` returns `Ok(())` so failed watches retry on future syncs.
- [x] Normalize file & directory keys across platforms (Windows lowercase/backslash + `\\?\` stripping; macOS canonicalized parent directory handling `/tmp` vs `/private/tmp` and `/var` vs `/private/var`), filter debounced events via a pure `filter_changed_paths` helper to registered files only, deduplicate, and emit original registered paths.
- [x] Add Rust unit tests in `src-tauri/src/watcher.rs` covering: event deduplication, sibling unwatched file filtering, Windows case/slash normalization, failed directory not recorded in `watched_dirs`, and atomic temp+rename detection in a temp directory.

### 1.3 `ImageScope` Active-Tab Synchronization (`P2-4`)
- [x] In `src-tauri/src/local_images.rs`: implement `ImageScope::sync_documents(&self, md_file_paths: &[String])` to replace `roots` with the canonical parent directories of currently open documents (gracefully ignoring non-existent paths).
- [x] In `src-tauri/src/local_images.rs` & `src-tauri/src/lib.rs`: add `#[tauri::command] pub async fn sync_image_scope(scope: tauri::State<'_, ImageScope>, paths: Vec<String>) -> Result<(), String>` and register it in `tauri::generate_handler!`.
- [x] Add Rust unit tests in `src-tauri/src/local_images.rs` verifying `sync_documents` revokes closed directories (`403 FORBIDDEN`), preserves shared directories while another tab remains open (`200 OK`), and empties scope when all tabs close.

### 1.4 Windows `ShellExecuteW` Opener & macOS CoreServices FFI (`P1-4`, `P1-5`)
- [x] In `src-tauri/Cargo.toml`: add `"Win32_Foundation"` and `"Win32_UI_WindowsAndMessaging"` to Windows `windows` dependency features.
- [x] In `src-tauri/src/commands/opener.rs`: replace Windows `Command::new("cmd").args(["/C", "start", ...])` in `open_file` with direct Win32 `ShellExecuteW` using null-terminated UTF-16 verb `"open"` and target path, verifying path existence and return value `> 32`.
- [x] In `src-tauri/src/commands/opener.rs`: remove all `Command::new("swift")` code and `/tmp/mdpp_*.swift` / `.md` temp files; wrap `check_file_association_macos` and `register_file_association_macos` in `tauri::async_runtime::spawn_blocking`.
- [x] In `src-tauri/src/commands/opener.rs`: implement direct `#[cfg(target_os = "macos")]` FFI to `CoreFoundation` and `CoreServices` (`LSRegisterURL`, `UTTypeCreatePreferredIdentifierForTag`, `LSCopyDefaultRoleHandlerForContentType`, `LSSetDefaultRoleHandlerForContentType`, `CFBundleCreate`, `CFBundleGetIdentifier`, `CFRelease` via RAII `CfRef`).
- [x] Add macOS Rust unit tests in `src-tauri/src/commands/opener.rs` verifying `CFString` UTF-8/CJK round-trip, `resolve_markdown_utis` includes `net.daringfireball.markdown`, and `check_file_association_macos()` succeeds cleanly without spawning `swift` or touching `/tmp`.

### 1.5 CI & Release Workflow Safety (`P0-4`, `P2-1`)
- [x] In `.github/workflows/ci.yml`: add `cargo test --manifest-path src-tauri/Cargo.toml` step in `build-check` prior to `tauri-action`.
- [x] In `.github/workflows/release.yml`: restore `--draft` on `gh release create`, remove hardcoded v0.5.1 release notes in favor of `--generate-notes` plus a generic download/system-requirements notes file, and allow empty `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` in `Validate signing secrets` for both `build-windows` and `build-macos`.

### 1.6 Workstream 1 Verification
- [x] Run `cargo test --manifest-path src-tauri/Cargo.toml` and verify all existing + new Rust tests pass with zero warnings.

---

## Wave 1 — Workstream 2: Frontend Core (Editor IME/Caret/Save, Revision AST Renderer, Links, Export, Search)

### 2.1 Zero-Drift Dual-Layer Editor CSS & Live IME Sync (`Critical Editor Bugs`, `P0-1`)
- [x] In `src/styles/themes.css`: unify `.editor-textarea` and `.editor-highlight` under a shared metric-locked rule (`position: absolute; inset: 0; width: 100%; height: 100%; box-sizing: border-box; font-family: var(--font-mono); font-size: 14px; line-height: 24px; font-weight: 400; font-style: normal; letter-spacing: 0; word-spacing: 0; font-kerning: none; font-variant-ligatures: none; font-feature-settings: "liga" 0, "calt" 0; white-space: pre-wrap; overflow-wrap: break-word; word-break: normal; overflow-y: scroll; overflow-x: hidden; overscroll-behavior: none;`), remove `scroll-behavior: smooth`, hide `.editor-highlight` scrollbar thumb, add `.editor-textarea::selection` rule, change `.editor-highlight-line` to `display: inline;` (removing `display: block; min-height: 1.7em;`), and enforce strict zero-metric-mutation on all `.ed-*` syntax classes (no `font-weight`, no `font-style: italic`, `.ed-inline-code` `padding: 0` with `box-shadow`).
- [x] In `src/styles/themes.css`: refine `.rev-block.rev-del` styling so code blocks, Mermaid SVGs, and KaTeX blocks remain legible inside deleted revision blocks.
- [x] In `src/stores/editStore.ts`: add per-file self-save suppression state & actions (`recentSaves`, `recordSelfSave(filePath, content)`, `clearSelfSave(filePath)`, `isSelfSaveEvent(filePath, diskContent?)`) and update `markSaved(filePath?, content?)` while keeping `lastSaveAt` non-breaking for Wave 1 tests; also disable `useRevisionStore` when entering Edit mode in `toggleEditing`.
- [x] In `src/components/Editor/Editor.tsx`:
  - Render inline `<span class="editor-highlight-line">` lines ending with literal `'\n'` (removing `'&#8203;'`), keeping O(changed lines) incremental DOM patching in `syncHighlightedLines`.
  - Synchronize scroll via native `pre.scrollTop = textarea.scrollTop; pre.scrollLeft = textarea.scrollLeft;` instead of `transform: translateY`.
  - Implement live synchronous IME composition sync across `onCompositionStart`, `onCompositionUpdate` (with microtask re-sync), `onChange`, and `onCompositionEnd`; remove the `if (composingRef.current) return;` blocker; prevent external `activeTab.source` effect from overwriting `textarea.value` while `composingRef.current === true`; set `autoCapitalize="off" autoCorrect="off" autoComplete="off"`.
  - Implement save race protection with monotonic `editRevisionRef`, `mountedRef`, and cleaned-up `saveTimerRef`: call `recordSelfSave` before `writeFile`, refresh on success, clear on failure, keep `isDirty: true` and preserve newer textarea text when edited mid-save, and ignore stale saves after tab switch.
  - Replace `navigator.platform.includes('Mac')` with `isMac()`.
- [x] Update & expand `src/components/Editor/Editor.test.tsx`: keep all existing tests passing and add tests for: live `<pre>` update during IME composition (`compositionstart` -> `compositionupdate`/`change` -> `compositionend` commit & cancel), inline `\n` line rendering without `&#8203;`, typing mid-save preserving draft & `isDirty: true`, tab switch mid-save not clearing new tab's state, and `scrollTop` native sync on `<pre>`.

### 2.2 Full-Document AST Revision Renderer (`P0-2`)
- [x] In `src/features/markdown/frontmatter.ts`: include `bodyStartLine: number` on `FrontMatter` return value (exact number of normalized lines consumed before `body`).
- [x] In `src/features/markdown/render.ts`: keep `normalizeDetails` 1-to-1 line-count preserving (pushing `''` after collapsed `::: details <summary>`) and export a parse helper (`parseMarkdownWithMeta`) returning frontmatter card, line offsets, `tokens`, `env`, and pipe restoration.
- [x] Create `src/features/markdown/revision-render.ts` implementing `buildRevisionPreview(oldSource, newSource, hunks)` and `countRevisionChanges(revision)`:
  - Full-document `markdown-it` parsing of both `oldSource` and `newSource` (preserving frontmatter, fences, Mermaid, tables, math `$$...$$`, containers, footnotes, reference links, abbreviations).
  - Hunk line-number normalization when `oldLineNo`/`newLineNo` are omitted.
  - Block-level change detection (including pure deletions inside intact blocks) + list-item (`<li>`) granularity for partially edited `ul`/`ol` lists.
  - Two-pointer anchor interleaving and single-source change grouping assigning `id="rev-seg-${i}"` ONLY on the first block of each group (no duplicate IDs) and `data-rev-seg="${i}"` on all blocks in the group.
- [x] Create `src/features/markdown/revision-render.test.ts` testing: fenced code block edits & pure line deletion inside fence, Mermaid diagram edit, GFM table row edit, block math `$$...$$` edit, YAML frontmatter property edit, footnote & reference-link resolution across changed paragraphs, single-item edit in multi-item list, unique `#rev-seg-N` IDs matching `changeCount`, and unchanged-doc returning `changeCount === 0`.

### 2.3 Links, Export & Search Core Utilities (`P1-3`, `P1-6`, `P2-2`)
- [x] In `src/features/markdown/links.ts`:
  - Fix `resolveLocalPath` root clamping for POSIX `/`, Windows drive `C:\`, and UNC `\\server\share\`.
  - Support `file://` URLs (POSIX, Windows drive `/C:/...`, UNC) and reject `javascript:`/`data:`/`vbscript:`.
  - Split `#hash` and `?query` before decoding; decode path & hash at most once with safe fallback (no `URIError` on `%`).
  - Export `isDangerousLocalFile(filePath: string): boolean`.
- [x] Expand `src/features/markdown/links.test.ts` for POSIX/Windows root `..` clamping, `file://` URLs, `#100%25` & literal `#100%` hashes, dangerous schemes, and `isDangerousLocalFile`.
- [x] In `src/features/export/export.ts`: move light-mode `html, body` overrides inside `@media print { ... }` and add `escapeStyleContent` escaping `</style` (case-insensitive) across all interpolated CSS in `buildStandaloneHtml`.
- [x] Expand `src/features/export/export.test.ts` verifying dark-mode export does not inject top-level light overrides outside `@media print`, and `</style><script>` in custom theme CSS is safely escaped.
- [x] In `src/features/search/search.ts`: exclude text nodes inside `.code-block-copy`, `.code-block-lang`, `.line-numbers` in addition to `script` and `style`.
- [x] Expand `src/features/search/search.test.ts` verifying code-block copy button, language badge, and line-number gutter text are skipped.

### 2.4 Workstream 2 Verification
- [x] Run `pnpm test` and `pnpm build` and verify all tests and TypeScript compilation pass.

---

## Wave 2 — Workstream 3: Frontend Integration (Stores, Watcher, Content/UI, Shortcuts, Cleanup & Docs)

### 3.1 IPC, Types & Scoped Revision/Tab Stores (`P1-1`, `P1-2`, `P2-4`)
- [x] In `src/types/index.ts`: remove unused `Tab.tocExpanded` and add optional `changeCount?: number` on `Revision`.
- [x] In `src/ipc/files.ts`: add `syncImageScope(paths: string[]): Promise<void>` calling `invoke('sync_image_scope', { paths })`.
- [x] In `src/stores/discardConfirmStore.ts` & `src/components/ui/DiscardConfirmDialog.tsx`: add optional `danger?: boolean` (default `true`) on confirmation requests so non-destructive local-file confirmations render with neutral primary styling.
- [x] In `src/stores/revisionStore.ts`:
  - Add `targetTabId: string | null`, update `enableRevisionMode(source, tabId?)`, add centralized `toggleRevisionMode(): Promise<void>` (enforcing `isLoading || loadError || isLazy` guards + mutual exclusion with Edit mode via `editStore.reset(false)`).
  - Compute and store `changeCount` via `countRevisionChanges` in `addRevision` and use it in `navigateNext`/`navigatePrev`.
- [x] Update & expand `src/stores/revisionStore.test.ts` testing `targetTabId` scoping, loading/error/lazy guards, dirty Edit mode cancel/confirm mutual exclusion, and block-aligned `changeCount` navigation.
- [x] In `src/stores/tabsStore.ts`:
  - Remove all `tocExpanded` initializations/references.
  - In `updateSource`: clear `isLazy: false, isLoading: false, loadError: undefined`, bump `highlightVersions` for `id`, and run `scheduleHighlight` ONLY when `get().activeTabId === id`.
  - Add `cleanupClosedTabs(ids)` deleting `scrollPositions` + `highlightVersions` and disabling revision mode if `targetTabId` was closed; invoke across `closeTabNow`, `closeTabsToLeft`, `closeTabsToRight`, `closeOtherTabs`, `closeAllTabsNow`.
  - Invoke `syncImageScope(paths)` alongside `watchFiles(paths)` on every tab-list sync.
- [x] Update & expand `src/stores/tabsStore.test.ts` (and clean `tocExpanded` from `ephemeralStore.test.ts`, `Editor.test.tsx`, `useUnsavedCloseGuard.test.tsx`, `TitleBar.test.tsx`, `Content.test.tsx`, `useFileWatcher.test.tsx`) testing `updateSource` on lazy/background tabs, `highlightVersions` cleanup, revision reset on monitored tab close, and `sync_image_scope` invocation.

### 3.2 Hardened `useFileWatcher` (`P1-1`, `P1-2`)
- [x] In `src/features/fileWatch/useFileWatcher.ts`:
  - Replace global `lastSaveAt` check with per-file `useEditStore.getState().isSelfSaveEvent(tab.filePath, newSource)`.
  - Serialize per-normalized-path event processing and always read fresh `tabsStore`, `editStore`, and `revisionStore` state before and after `await readFile`.
  - Skip unloaded `isLazy` tabs.
  - Scope revision creation strictly to `rev.isRevisionMode && rev.targetTabId === tab.id`, while continuing to refresh all other open tabs normally.
- [x] Expand `src/features/fileWatch/useFileWatcher.test.tsx` testing: saving File A does not mute external changes to File B, same-file external change within 2s with different content is NOT muted, cross-tab revision isolation (Tab B refreshes normally without corrupting Tab A's revision), and tab closed/dirtied mid-`readFile` is respected.

### 3.3 `Content`, `TitleBar`, `SearchBar`, `App` & Shortcuts (`P0-2`, `P1-1`, `P1-3`, `P2-2`, `P2-3`)
- [x] In `src/components/Content/Content.tsx`:
  - Replace segment-slicing in `RevisionPreview` with synchronous `useMemo(() => buildRevisionPreview(oldSource, newSource, hunks), ...)` + async Shiki `highlightCodeBlocks` upgrade.
  - Forward `contentRef` into `RevisionPreview`'s `<main className="md-content rev-preview" ref={ref} ... />` and skip headings inside `.rev-del` during `injectAnchors`.
  - Gate `RevisionPreview` and `MonitoringIndicator` on `isRevisionMode && targetTabId === tabId`; use `countRevisionChanges(currentRevision)` for `segTotal`.
  - In `attachPreviewInteractions`: remove double `decodeURIComponent(link.hash)`, scroll directly on same-file `current.md#sec` links without leaking `pendingAnchorByPath`, delete pending anchor on `openTab` rejection, use `normalizePathKey` for `anchorKey`, block `isDangerousLocalFile` with error toast, and require `ConfirmDialog` confirmation before `openLocalPath` for other non-`.md` local files.
- [x] In `src/components/SearchBar/SearchBar.tsx`: subscribe to `isRevisionMode`, `currentRevisionId`, and `currentRevision?.newSource` so `Ctrl+F` highlights and updates cleanly in `RevisionPreview`.
- [x] In `src/components/TitleBar/TitleBar.tsx`: wire monitoring toggle to `useRevisionStore.getState().toggleRevisionMode()`, disable monitoring button when active tab is loading/error/lazy, and disable export button with accurate tooltip when in Edit mode or active Revision preview.
- [x] In `src/hooks/useGlobalShortcuts.ts`: add `Ctrl/⌘+W` (close active tab) and `Ctrl/⌘+Shift+C` (`onCopyRendered`).
- [x] In `src/hooks/useRevisionShortcuts.ts`: use `isMac() ? e.metaKey : e.ctrlKey`, `e.key.toLowerCase() === 'r'`, and delegate to `useRevisionStore.getState().toggleRevisionMode()`.
- [x] In `src/App.tsx`: wire `onCopyRendered` (cloning `contentRef`, stripping code-block UI chrome, writing rich HTML + plain text to clipboard with fallback & toast) and refine `requestExport` to give distinct, platform-aware toasts for Edit mode vs Revision preview mode.
- [x] Add/update frontend unit tests in `Content.test.tsx`, `TitleBar.test.tsx`, `App.test.tsx`, `useGlobalShortcuts.test.ts` (new), and `useRevisionShortcuts.test.ts` (new) covering all above behaviors.

### 3.4 Documentation Sync (`P2-3`)
- [x] Update `CLAUDE.md`: sync shortcuts table (including `Ctrl+W`, `Ctrl+Shift+C`, `Ctrl+Shift+Z`, `Ctrl+S`), release pipeline description (parallel builds + `publish` Draft Release + Apple Silicon `darwin-aarch64`), and backend module descriptions (`atomic_write`, `app_data_dir/themes`, parent-dir watcher, `sync_image_scope`, native macOS FFI & Windows `ShellExecuteW`).
- [x] Update `AUTO_UPDATE.md`: align release pipeline description (parallel `build-windows` / `build-macos` -> `publish` job), `darwin-aarch64` macOS CI target, Draft Release safety, and optional empty `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.

### 3.5 Final Full-Repository Verification
- [x] Run `pnpm test` — all unit & component tests pass.
- [x] Run `pnpm build` — TypeScript (`tsc`) and Vite production bundle succeed with zero errors.
- [x] Run `cargo test --manifest-path src-tauri/Cargo.toml` — all Rust backend tests pass.
- [x] Verify `git status` and `git diff` contain only intended changes inside `.worktrees/fix-editor-ime-and-stability`.
