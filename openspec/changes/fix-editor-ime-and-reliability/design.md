# Design: Fix Editor IME/Caret Bugs & Core Reliability Hardening

## 1. Editor Architecture: Zero-Drift Dual-Layer & Live IME Composition

### 1.1 Forensic Root-Cause Analysis (Screenshots 1–3)

Inspecting `src/components/Editor/Editor.tsx`, `src/styles/themes.css` (`:root` line 59, lines 1557–1636), `src/themes/tahoe.css` (line 55), and the macOS WKWebView reproduction screenshots reveals **two coupled defect families**:

#### A. Invisible IME Composition Text (Screenshot 1)
1. `.editor-textarea` (`themes.css:1564`) sets `color: transparent; caret-color: var(--fg);`. In macOS WKWebView, native marked text (`NSTextInputClient` pre-edit text such as `ce'shi'yi'xia`) is rendered using the `<textarea>` foreground `color`, while the marked-text underline is drawn in the system accent color. Thus `<textarea>` draws **invisible glyphs + a visible blue underline**.
2. `Editor.tsx:161–162` explicitly aborts highlight synchronization during IME composition:
   ```ts
   if (composingRef.current) return;
   ```
   and registers no `onCompositionUpdate` handler. Consequently, `<pre class="editor-highlight">` remains frozen at the pre-composition line (`5. `) until `compositionend`, so **neither layer renders the composing text**.

#### B. Vertical (~10–15px upward) & Horizontal Caret Drift (Screenshots 1 & 2)
Screenshot 2 shows the caret on line 11 (`5. abcdef|`, preceded by 12 visual lines including 10 CJK-bearing lines and 2 blank lines) horizontally aligned at the right of `f` but shifted **vertically UP by ~11–12 CSS px (~1px per visual line)**:
1. **Fractional `line-height` (`13.5px * 1.7 = 22.95px`) + Per-Line `display: block` Wrappers**:
   - `<pre>` wraps every line in `<span class="editor-highlight-line">` with `display: block; min-height: 1.7em;` (`themes.css:1613–1616`) and injects `'&#8203;'` for blank lines (`Editor.tsx:17`).
   - `<textarea>` renders all lines in a single flat Inline Formatting Context (`RenderTextControlMultiLine`) where `line-height: 22.95px` snaps/accumulates via primary monospace metrics.
   - `<pre>` creates a separate block box per line. On macOS, `--font-mono` contains only Latin monospace fonts; CJK glyphs fall back to `PingFang SC`, whose ascent/descent combined with `.ed-list-marker { font-weight: 600 }` and per-block rounding expands each `<span class="editor-highlight-line">` block to `~24px` (`+~1px/line` × 12 lines ≈ `+12px`). `<pre>` grows taller than `<textarea>`, making `<textarea>`'s caret and IME underline appear shifted **upward** relative to `<pre>`'s rendered text.
2. **Metric-Mutating Syntax Highlight Classes (`themes.css:1619–1636`)**:
   - `.ed-inline-code { padding: 1px 3px; }` adds **+6px horizontal layout width** per inline code span in `<pre>`, causing horizontal caret drift and divergent soft line-wrapping.
   - `.ed-heading { font-weight: 600 }`, `.ed-bold { font-weight: 700 }`, `.ed-list-marker { font-weight: 600 }`, and `.ed-italic { font-style: italic }` change font faces (or trigger synthetic bold/oblique on CJK fallback fonts), altering glyph advance widths and line-box bounds relative to `<textarea>`'s uniform `font-weight: 400; font-style: normal`.
3. **Scrollbar Width & Wrapping Width Mismatch (`themes.css:1557–1611`)**:
   - When content overflows vertically, `<textarea>` reserves vertical scrollbar width (6px via `*::-webkit-scrollbar` or OS classic scrollbar), reducing its inner client width and shifting `padding: 24px max(32px, calc((100% - 780px) / 2))` horizontally while `.editor-highlight` (`overflow: hidden`) keeps full 100% width.
4. **Transform Scroll Sync + Smooth Scroll Lag**:
   - `.editor-textarea` sets `scroll-behavior: smooth;` (`themes.css:1575`) while `.editor-highlight` has unbounded height and shifts via JS `pre.style.transform = translateY(-scrollTop)`. On macOS WKWebView this causes frame lag during trackpad scrolling, rubber-band overscroll desync, and GPU texture limits on 5,000+ line documents.
5. **Shaping / Wrapping Parity Gaps**:
   - `--font-mono` includes ligature-capable fonts (`JetBrains Mono`, `Fira Code`, `Cascadia Code`) without `font-variant-ligatures: none; font-feature-settings: "liga" 0, "calt" 0; font-kerning: none;`.
   - Deprecated `word-break: break-word` behaves inconsistently vs standard `overflow-wrap: break-word; word-break: normal;`.

### 1.2 Architectural Decision: Hardened Inline-Flow Dual-Layer vs Alternatives

| Option | Pros | Cons | Decision |
|---|---|---|---|
| **A. Hardened Inline-Flow Dual-Layer (`<textarea>` + `<pre>`)** | Zero new dependencies; ~0 KB bundle impact; preserves native `<textarea>` undo/redo, macOS services, accessibility, and `Editor.test.tsx` (`.editor-textarea` + incremental `<pre>` patching); mathematically guarantees identical line boxes & live IME text. | Syntax classes cannot change font-weight/padding (must use color/background/box-shadow/text-decoration). | **SELECTED** |
| **B. CodeMirror 6** | Native single-layer rich editing & IME. | Adds ~350–500 KB dependencies, breaks `Editor.test.tsx` DOM contract (`HTMLTextAreaElement`, `HTMLPreElement`), high migration & theme-compatibility risk. | Rejected |
| **C. Plain `<textarea>` (remove `<pre>`)** | Guaranteed zero drift. | Regresses Markdown syntax highlighting and breaks `Editor.test.tsx`. | Rejected |

### 1.3 Guaranteed Zero-Drift + IME-Safe Design

#### 1. Shared Metric-Locked CSS Rule (`src/styles/themes.css`)
Apply ONE shared typography & geometry block to `.editor-textarea, .editor-highlight`:
- `position: absolute; inset: 0; width: 100%; height: 100%; box-sizing: border-box; margin: 0; border: 0;`
- `padding: 24px max(32px, calc((100% - 780px) / 2));`
- **Integer metrics**: `font-size: 14px; line-height: 24px;` (1.714x ratio: `24px` strictly contains both `SF Mono`/`Menlo`/`Consolas` at `14px` and `PingFang SC`/`Microsoft YaHei` at `14px` with zero line-box expansion and zero subpixel rounding!).
- **Identical font & shaping**: `font-family: var(--font-mono); font-weight: 400; font-style: normal; letter-spacing: 0; word-spacing: 0; font-kerning: none; font-variant-ligatures: none; font-feature-settings: "liga" 0, "calt" 0; tab-size: 2; -moz-tab-size: 2;`
- **Identical wrapping**: `white-space: pre-wrap; overflow-wrap: break-word; word-break: normal; text-align: left; text-indent: 0; text-transform: none; -webkit-text-size-adjust: 100%;`
- **Identical scrollbar geometry & native scroll**:
  - Both `.editor-textarea` and `.editor-highlight` use `overflow-y: scroll; overflow-x: hidden; overscroll-behavior: none;` so both reserve the **exact same vertical scrollbar gutter** (always equal `clientWidth`!).
  - Remove `scroll-behavior: smooth;` from `.editor-textarea`.
  - Hide `.editor-highlight`'s scrollbar thumb (`background: transparent`) while keeping identical `width: 6px` track so no duplicate thumb paints.
  - `.editor-viewport` sets `background: var(--bg);`; `.editor-highlight` uses `background: transparent; pointer-events: none; z-index: 1;`; `.editor-textarea` uses `background: transparent; color: transparent; caret-color: var(--fg); z-index: 2;`.
  - Explicit selection rule: `.editor-textarea::selection { background: color-mix(in srgb, var(--accent) 26%, transparent); color: transparent; }`.
- **Strict Metric-Invariance Law for `.ed-*` syntax classes**:
  - ALL `.ed-*` classes MUST inherit `font-weight: 400`, `font-style: normal`, `padding: 0`, `margin: 0`, `border: 0`, `line-height: inherit`.
  - `.ed-inline-code`: `color: var(--code-inline-fg); background: var(--code-inline-bg); border-radius: 3px; padding: 0; box-shadow: 0 0 0 1px var(--code-inline-bg);` (visual pill via zero-layout `box-shadow`).
  - `.ed-heading`, `.ed-bold`, `.ed-list-marker`: visual emphasis via color (and optional `text-shadow: 0 0 0.01px currentColor` — never alters glyph advance width!).
  - `.ed-italic`: distinct accent-tinted color with `font-style: normal`.

#### 2. Single Inline Formatting Context in `<pre>` (`src/components/Editor/Editor.tsx`)
- Change `.editor-highlight-line` to **`display: inline;`** (remove `display: block; min-height: 1.7em;`).
- Each line span renders `highlightMarkdownLine(line) + '\n'` (and blank lines render simply `'\n'`, removing `'&#8203;'`).
  - Because every line `0..N-1` ends with a literal `'\n'` inside `<pre>` (`white-space: pre-wrap`), `<pre>` forms ONE Inline Formatting Context identical to `<textarea>`'s internal text layout, and `syncHighlightedLines` continues O(changed lines) prefix/suffix patching without rebuilding `pre.innerHTML` (and without any special last-line `\n` transition edge case!).
- Scroll sync uses native `pre.scrollTop = textarea.scrollTop; pre.scrollLeft = textarea.scrollLeft;` (removing `pre.style.transform = translateY(...)`) both on `onScroll` and on initial scroll restoration.

#### 3. Live Synchronous IME Composition Rendering (`src/components/Editor/Editor.tsx`)
- Never skip highlight synchronization while `composingRef.current === true`:
  - `onCompositionStart`: set `composingRef.current = true`; sync `<pre>` if needed.
  - `onCompositionUpdate`: read `textarea.value` and sync `<pre>` immediately **plus** schedule a `queueMicrotask` re-read (handles Safari/WKWebView firing `compositionupdate` just before updating `textarea.value`, deduplicated against `syncedSourceRef.current`).
  - `onChange` (React synthetic `input`): always mark dirty (`setDirty(true)`), increment `editRevisionRef.current`, update `syncedSourceRef.current = val`, and:
    - During active composition (`composingRef.current`): call `updateHighlight(val)` **synchronously** (updating only the single edited line in <0.05ms, zero 1-frame lag behind WebKit's native IME underline!).
    - Outside composition: cancel pending rAF and schedule `requestAnimationFrame(() => updateHighlight(val))` (preserving smooth high-rate typing & existing test behavior).
  - `onCompositionEnd`: set `composingRef.current = false`, read `textarea.value`, increment `editRevisionRef.current` if changed, update `syncedSourceRef.current`, and synchronously call `updateHighlight(val)` (handles both commit and `Esc` cancel).
- Disable native macOS autocorrect perturbations on `<textarea>`: `autoCapitalize="off" autoCorrect="off" autoComplete="off" spellCheck={false}`.
- External sync guard: in the `useEffect` syncing `activeTab.source` into `<textarea>`, never overwrite `textarea.value` while `composingRef.current === true` (in addition to existing `!isDirty` guard).

#### 4. Editor Save Race Protection (`P0-1`)
- Track `editRevisionRef = useRef(0)` (monotonic integer incremented on every local change, tab switch, or accepted external sync), `mountedRef = useRef(true)`, and `saveTimerRef = useRef<number | null>(null)` (cleared on unmount & tab switch).
- On `handleSave`:
  1. Snapshot `targetTabId = activeTab.id`, `targetPath = activeTab.filePath`, `eol = detectEol(activeTab.source)`, `saveRev = editRevisionRef.current`, `raw = textarea.value`, `saved = restoreEol(raw, eol)`.
  2. Call `useEditStore.getState().recordSelfSave(targetPath, saved)` **before** `await writeFile(targetPath, saved)` so early OS watcher events are suppressed.
  3. On `writeFile` success:
     - Refresh `recordSelfSave(targetPath, saved)` (anchor TTL after write completes).
     - If `targetTabId` still exists in `useTabsStore.getState().tabs`, render and call `updateSource(targetTabId, saved, rendered)`.
     - **Only if** `mountedRef.current && syncedTabIdRef.current === targetTabId && editRevisionRef.current === saveRev`:
       - Set `syncedSourceRef.current = raw`.
       - Call `markSaved(targetPath, saved)` (`isDirty: false`).
       - Set `saveState('saved')` and arm `saveTimerRef` (1500ms -> `'idle'`).
     - **If user typed mid-save** (`syncedTabIdRef.current === targetTabId && editRevisionRef.current !== saveRev`):
       - Do **NOT** clear `isDirty`, do **NOT** overwrite `textarea.value`, immediately set `saveState('idle')` so the user can save the newer edits right away.
     - **If user switched tabs mid-save** (`syncedTabIdRef.current !== targetTabId`):
       - Do **NOT** mutate `editStore.isDirty` or `saveState` for the new tab.
  4. On `writeFile` error: call `clearSelfSave(targetPath)`, toast error, reset `saveState('idle')` (if still on same tab & mounted).
- Replace `navigator.platform.includes('Mac')` with `isMac()` from `src/utils/platform.ts`.

---

## 2. Full-Document AST-Mapped `RevisionPreview` (`P0-2`)

### 2.1 Why Segment Slicing Breaks
`Content.tsx:323–341` slices `RevisionHunk[]` into raw text chunks and calls `renderMarkdown()` independently on each chunk. Changing even one line inside a fenced code block, Mermaid diagram, GFM table, display math `$$...$$`, YAML frontmatter, container (`::: tip`), GitHub alert, or paragraph referencing a bottom-defined footnote/reference link breaks Markdown syntax boundaries.

### 2.2 Architecture: `src/features/markdown/revision-render.ts`

Introduce a dedicated pure module `src/features/markdown/revision-render.ts` exporting:
- `buildRevisionPreview(oldSource: string, newSource: string, hunks: RevisionHunk[]): { html: string; changeCount: number }`
- `countRevisionChanges(revision: Pick<Revision, 'oldSource' | 'newSource' | 'hunks' | 'changeCount'>): number`

#### Pipeline
1. **Frontmatter Line Offset (`src/features/markdown/frontmatter.ts` + `render.ts`)**:
   - Extend `FrontMatter` with `bodyStartLine: number` (0-based line index where `body` starts in the normalized source, i.e., exact number of lines consumed by leading blank lines + opening `---` + YAML + closing `---`).
   - In `render.ts`, ensure `normalizeDetails()` preserves 1-to-1 line count (when collapsing `<details>\n<summary>Title</summary>`, push `::: details Title` followed by `''` — identical HTML output, 0 line-number drift!) and export a shared helper `parseMarkdownWithMeta(source: string)` returning `{ frontMatterCard, frontMatterEndLine, bodyStartLine, tokens, env, restorePipes }`.
2. **Full-Document Parsing of Both `oldSource` and `newSource`**:
   - Parse `oldSource` and `newSource` completely with full `markdown-it` `env` (preserving reference links, footnotes, abbreviations, containers, tables, math, fences, and frontmatter!).
   - Partition top-level tokens into an ordered list of `DocBlock`s:
     - Optional frontmatter block covering 1-based lines `[1, frontMatterEndLine]`.
     - Each top-level token group (`nesting === 0` single token like `fence`/`hr`/`math_block`, or `nesting === 1` matched to `depth === 0`), with 1-based `[startLine, endLine]` shifted by `bodyStartLine`, plus its rendered HTML via `md.renderer.render(slice, md.options, env)` (with `PIPE` restored).
     - Footnote definition section (`footnote_block_open`..`close`, which markdown-it appends at the end without `map`): assign line span from footnote definition lines or attach at document end; render intact.
3. **Normalize `RevisionHunk[]` Line Numbers**:
   - If any hunk omits `oldLineNo`/`newLineNo` (e.g., unit-test fixtures like `Content.test.tsx:78–84`), infer sequential 1-based `oldLineNo` (incrementing on `removed | unchanged`) and `newLineNo` (incrementing on `added | unchanged`).
   - Build `removedOldLines: Set<number>`, `addedNewLines: Set<number>`, `oldToNew: Map<number, number>`, `newToOld: Map<number, number>`.
4. **Block Change Detection & Smart List Decomposition**:
   - A `newBlock` `[ns, ne]` is changed if:
     - Any `l ∈ [ns, ne]` is in `addedNewLines`, OR
     - Among unchanged lines inside `[ns, ne]` mapped to `[osMin, osMax]`, any old line `ol ∈ [osMin, osMax]` is in `removedOldLines` (catches pure deletion inside a fence/table/paragraph!), OR
     - An `oldBlock` sharing at least one unchanged line with `newBlock` has any line in `removedOldLines`.
   - Symmetrically, an `oldBlock` `[os, oe]` is changed if any `l ∈ [os, oe]` is in `removedOldLines` OR it shares an unchanged line with a changed `newBlock`.
   - **List-item granularity**: If a changed `oldBlock` and changed `newBlock` are both top-level lists (`bullet_list` or `ordered_list`) of the same tag (`ul`/`ol`) and share at least one unchanged item, decompose their direct `list_item` children (`list_item_open`..`close`, each having its own `token.map`) using the exact same alignment logic, emitting unchanged `<li>` and changed `<li class="rev-block rev-del|rev-add">` inside the list so editing 1 item in a long list does not highlight the entire list!
5. **Deterministic Two-Pointer Interleaving & Single-Source Change Grouping**:
   - Anchor each changed `oldBlock` to the index of the first `newBlock` it shares an unchanged line with, or (if pure deletion) the first `newBlock` whose `startLine` follows the last unchanged line before `oldBlock.startLine`.
   - Emit interleaved stream `[unchanged | removed | added]`.
   - Group consecutive non-unchanged blocks (`removed` followed by `added`, or standalone `removed`/`added`) into change groups `0 .. changeCount - 1`.
   - Assign **`id="rev-seg-${groupIdx}"` ONLY on the first block of each change group** (fixing duplicate HTML IDs!) and `data-rev-seg="${groupIdx}"` on every block in the group.
   - Return `{ html, changeCount }`.
6. **Synchronous Initial Render + Post-Processing Parity (`Content.tsx`)**:
   - Compute `{ html: baseHtml, changeCount }` synchronously via `useMemo` (eliminating spinner flash and ensuring immediate DOM readiness for `SearchBar`), then run async `highlightCodeBlocks(baseHtml, theme)` in `useEffect` to apply Shiki syntax colors to both unchanged and changed code blocks.
   - Fix `injectAnchors` in `RevisionPreview` to skip headings inside `.rev-del` so TOC anchor indices match `newSource`.
   - Store `changeCount` on `Revision` when `addRevision` runs (or derive via `countRevisionChanges`) so `revisionStore.navigateNext`/`navigatePrev` and `MonitoringIndicator` (`currentSegmentIndex + 1 / segTotal`) ALWAYS match the exact `#rev-seg-N` elements in the DOM.
   - In `themes.css`, refine `.rev-block.rev-del` so Mermaid SVGs, KaTeX blocks, and code blocks remain visually readable (muted opacity + red accent border rather than distorting SVG/math layout).

---

## 3. Revision State Scoping, Mode Mutual Exclusion & File Watcher Reliability (`P1-1`, `P1-2`, `P2-2`, `P2-4`)

### 3.1 Scoped `revisionStore` & Mode Mutual Exclusion
- Add `targetTabId: string | null` to `RevisionState`.
- Add centralized `toggleRevisionMode(): Promise<void>` on `useRevisionStore`:
  1. If `isRevisionMode`, call `disableRevisionMode()` and return.
  2. Look up `activeTab` from `useTabsStore.getState()`.
  3. **Readiness guard**: if `!activeTab || activeTab.isLoading || activeTab.loadError || activeTab.isLazy`, show toast (`文件读取失败，无法监听变更` or `文件仍在加载，请稍候`) and return.
  4. **Mutual exclusion with Edit mode**: if `useEditStore.getState().isEditing`, call `await useEditStore.getState().reset(false)` (triggers discard confirm if dirty). If still `isEditing` (user cancelled), abort. Re-read `activeTab` and verify it is still valid.
  5. Call `enableRevisionMode(activeTab.source, activeTab.id)`.
- In `editStore.ts:toggleEditing`: when entering Edit mode (`!isEditing`), call `useRevisionStore.getState().disableRevisionMode()` if `isRevisionMode` is active.
- In `Content.tsx`: render `RevisionPreview` and `MonitoringIndicator` ONLY when `isRevisionMode && targetTabId === tabId`.
- In `tabsStore.ts`: when any close operation removes `revisionStore.targetTabId`, call `disableRevisionMode()`.
- Both `TitleBar.tsx` and `useRevisionShortcuts.ts` delegate directly to `toggleRevisionMode()`.

### 3.2 Per-File Self-Save Suppression & Fresh-State Serialized `useFileWatcher`
- Replace global `lastSaveAt: number` in `editStore.ts` with per-file suppression map `recentSaves: Record<string, { at: number; content: string }>` keyed by `normalizePathKey(filePath)` (TTL `2000ms`):
  - `recordSelfSave(filePath, content)` records timestamp + exact written content and prunes stale entries (`> 5000ms`).
  - `clearSelfSave(filePath)` removes entry on write failure.
  - `isSelfSaveEvent(filePath, diskContent)` returns `true` iff entry exists within `2000ms` **and** `entry.content === diskContent`.
    - Saving File A **never** suppresses external edits to File B.
    - An immediate external edit to File A (within 2s) with different content is **not** suppressed.
- In `useFileWatcher.ts`:
  - Serialize per-normalized-path processing via a lightweight `Map<string, Promise<void>>` chain so rapid consecutive `file-changed` events for the same file never interleave `readFile` -> `addRevision` out of order.
  - Always read fresh `useTabsStore.getState()`, `useEditStore.getState()`, and `useRevisionStore.getState()` **both before and after** `await readFile(filePath)`.
  - Skip unloaded `isLazy` background tabs (they will read fresh disk content when first activated).
  - Unify revision & normal loops: if `freshRev.isRevisionMode && freshRev.targetTabId === freshTab.id`, diff against fresh baseline and call `addRevision` + `updateSource`; for all other tabs (even while another tab is in Revision mode!), perform the normal refresh flow!

### 3.3 `tabsStore` Lifecycle & `ImageScope` Synchronization (`P1-2`, `P2-4`)
- `updateSource(id, source, rendered)`:
  - Sets `isLazy: false, isLoading: false, loadError: undefined`.
  - Bumps `highlightVersions` for `id` to invalidate any in-flight Shiki task.
  - Calls `scheduleHighlight` **only if** `get().activeTabId === id` (inactive background tabs remain `highlightComplete: !hasCodeBlocks(rendered.html)` and highlight lazily in `setActive`).
- Cleanup helper `cleanupClosedTabs(ids: string[])`:
  - Deletes `scrollPositions` and `highlightVersions` entries (which also immediately cancels in-flight chunked highlighting because `highlightVersions.get(id) !== version`).
  - Disables revision mode if `targetTabId` is among closed IDs.
  - Applied uniformly in `closeTabNow`, `closeTabsToLeft`, `closeTabsToRight`, `closeOtherTabs`, `closeAllTabsNow`.
- Remove unused `Tab.tocExpanded` from `src/types/index.ts`, `tabsStore.ts`, and all test fixtures.
- Add Rust `ImageScope::sync_documents(&self, md_file_paths: &[String])` + `#[tauri::command] pub async fn sync_image_scope` (registered in `lib.rs`) and `src/ipc/files.ts::syncImageScope(paths)`.
- Call `syncImageScope(paths)` alongside `watchFiles(paths)` whenever the open tab set changes so closed directories are immediately revoked (shared directories remain allowed as long as at least one open tab resides in them).

### 3.4 Search & Export in Revision Mode + Search Chrome Filtering (`P2-2`)
- Forward `contentRef` from `Content` into `RevisionPreview` (`<main className="md-content rev-preview" ref={ref} ... />`) so `SearchBar` (`Ctrl+F`), `Ctrl+A`, and `Ctrl+Shift+C` operate on the live DOM in Revision preview too.
- In `SearchBar.tsx`, also subscribe to `isRevisionMode` and `currentRevisionId` (and `currentRevision?.newSource`) so search re-highlights cleanly when entering/navigating revisions.
- In `App.tsx:requestExport` & `TitleBar.tsx`: explicitly check `isEditing` vs `isRevisionMode && currentRevision` and show an accurate, platform-aware toast (`导出需在预览模式下使用，请先退出编辑 (⌘E/Ctrl+E)` vs `修订预览模式下不支持导出，请先停止监听变更 (⌘⇧R/Ctrl+Shift+R)`) while disabling the TitleBar export button in both non-exportable modes.
- In `src/features/search/search.ts`: reject text nodes where `p.closest('script, style, .code-block-copy, .code-block-lang, .line-numbers')` is non-null.

---

## 4. Rust Backend: Parent-Dir Watcher, Atomic I/O, Themes Dir & Platform Openers (`P0-3`, `P1-2`, `P1-4`, `P1-5`)

### 4.1 Parent-Directory Watcher (`src-tauri/src/watcher.rs`)
- Replace direct file watching with **parent-directory `RecursiveMode::NonRecursive` watching**, surviving atomic `temp + rename` writes from AI coding assistants, editors, and `md++` itself.
- Share `Arc<Mutex<WatchedRegistry>>` between `WatcherState` and the 300ms debouncer callback:
  - `files: HashMap<String, String>` mapping canonicalized/normalized file keys -> original frontend file paths (plus raw normalized key fallback so macOS `/tmp` vs `/private/tmp` and `/var` vs `/private/var` symlinks always resolve!).
  - `watched_dirs: HashMap<String, PathBuf>` recording **only directories whose `watcher.watch(dir, NonRecursive)` succeeded**, enabling automatic retry on subsequent syncs if a watch failed transiently.
- Extract a pure, unit-testable `filter_changed_paths(events, &registry)` that maps event paths against `registry.files`, discards non-watched sibling files, and returns deduplicated sorted original paths.

### 4.2 Atomic File Writes (`src-tauri/src/commands/files.rs`, `recent.rs`)
- Implement `pub(crate) fn atomic_write(path: &Path, content: &[u8]) -> Result<(), String>` in `commands/files.rs`:
  1. If `path` is a symlink (`fs::symlink_metadata`), resolve target via `fs::canonicalize` so symlinks are not replaced with regular files.
  2. Construct unique sibling temp path `.{file_name}.{pid}.{seq}.mdpp.tmp` in the same parent directory (guaranteed same filesystem).
  3. Create with `OpenOptions::new().write(true).create_new(true)`, write all bytes, `sync_all()`.
  4. On Unix, preserve existing file permissions if target exists.
  5. Rename temp -> target (on Windows, retry up to 3× with 20ms backoff on transient sharing/permission errors from AV/indexer; clean up temp file on any error).
- Use `atomic_write` in `write_text_file`, `save_custom_theme`, and `commands/recent.rs::add_recent`.

### 4.3 Custom Themes Storage & Migration (`src-tauri/src/commands/files.rs`, `P0-3`)
- `get_themes_dir(app)` ALWAYS resolves to `app.path().app_data_dir()?.join("themes")`, never writing inside `.app` or the installation directory.
- Extract unit-testable `migrate_legacy_themes(target_dir: &Path, legacy_dir: Option<&Path>) -> Result<(), String>`:
  - Creates `target_dir` if absent.
  - Checks for `.migrated-v1` marker in `target_dir`; if absent and `legacy_dir` exists & differs from `target_dir`, copies each `*.css` file that does not yet exist in `target_dir` using `atomic_write` (non-destructive; never mutates `legacy_dir`; logs and continues on per-file errors), then writes `.migrated-v1` so user-deleted themes never resurrect on future launches.
- Add unified `resolve_theme_path(dir: &Path, name: &str) -> Result<PathBuf, String>` used by `save_custom_theme`, `read_custom_theme`, and `delete_custom_theme` (rejects path traversal, hidden dotfiles, and non-`.css` names).

### 4.4 Windows Safe Opener (`src-tauri/src/commands/opener.rs`, `P1-4`)
- Add `"Win32_Foundation"` and `"Win32_UI_WindowsAndMessaging"` to `windows` features in `src-tauri/Cargo.toml` (already uses `windows = "0.61"` with `"Win32_UI_Shell"`).
- Replace `Command::new("cmd").args(["/C", "start", "", "/B"]).arg(path)` with direct Win32 `ShellExecuteW(None, w!("open"), PCWSTR(wide_path), PCWSTR::null(), PCWSTR::null(), SW_SHOWNORMAL)` after verifying the target path exists (checking `(result.0 as isize) > 32`). Zero shell invocation, immune to `&`, `|`, `^`, `%` injection.

### 4.5 macOS Native CoreServices/CoreFoundation File Association (`src-tauri/src/commands/opener.rs`, `P1-5`)
- Delete all `Command::new("swift")` code, Swift template strings, and `/tmp/mdpp_*.swift`/`.md` temp files.
- Wrap both `check_file_association_macos` and `register_file_association_macos` in `tauri::async_runtime::spawn_blocking`.
- Declare zero-dependency `#[cfg(target_os = "macos")]` FFI bindings linking `CoreFoundation` and `CoreServices` frameworks (verified against macOS SDK `LSInfo.h` & `UTType.h`):
  - `CFStringCreateWithBytes`, `CFStringGetLength`, `CFStringGetMaximumSizeForEncoding`, `CFStringGetCString`, `CFURLCreateFromFileSystemRepresentation`, `CFBundleCreate`, `CFBundleGetIdentifier`, `CFRelease`
  - `LSRegisterURL`, `LSCopyDefaultRoleHandlerForContentType`, `LSSetDefaultRoleHandlerForContentType`, `UTTypeCreatePreferredIdentifierForTag`
- Wrap every owned `CFTypeRef` in an RAII `CfRef` guard (`Drop` calls `CFRelease`) to eliminate leaks.
- Resolve UTIs dynamically via `UTTypeCreatePreferredIdentifierForTag("public.filename-extension", ext)` for `"md"` and `"markdown"`, deduplicated with `"net.daringfireball.markdown"`.
- `register_file_association_macos`: locate enclosing `*.app` bundle (return friendly error if run outside `.app` bundle), read `CFBundleIdentifier`, call `LSRegisterURL(bundle_url, 1)`, then `LSSetDefaultRoleHandlerForContentType(uti, K_LS_ROLES_ALL, bundle_id)` for each resolved UTI.
- `check_file_association_macos`: read expected bundle ID from `.app` bundle (falling back to `"com.easymd.app"` in dev builds), query `LSCopyDefaultRoleHandlerForContentType` for `.md` UTI (`K_LS_ROLES_ALL`), and compare case-insensitively.

---

## 5. Links, Anchors, Export & Shortcuts/CI/Docs (`P1-3`, `P1-6`, `P2-1`, `P2-3`, `P0-4`)

### 5.1 Links & Anchors (`src/features/markdown/links.ts`, `src/components/Content/Content.tsx`)
- `classifyLink(href)`:
  - Reject `javascript:`, `data:`, `vbscript:` -> `{ kind: 'unknown' }`.
  - Support `file://` URLs: parse with `new URL(href)`, extract hash, decode pathname once, strip leading `/` on Windows drive paths (`/C:/...` -> `C:/...`), preserve UNC `\\host\share\...`, classify by `.md`/`.markdown` extension.
  - Split `#hash` and `?query` **before** decoding; decode path and hash at most **once** via `safeDecodeURIComponent` (gracefully preserving malformed `%` literals like `100%` without throwing `URIError`).
- `resolveLocalPath(basePath, href)`:
  - Extract explicit root prefix before normalizing segments: POSIX `/`, Windows drive `C:\`, or UNC `\\server\share\`.
  - Clamp `..` at the root boundary so `resolveLocalPath('/a/note.md', '../../b.md') === '/b.md'` and `resolveLocalPath('C:\\a\\note.md', '../../b.md') === 'C:\\b.md'`.
- `isDangerousLocalFile(filePath)`: case-insensitive check against executable/script extensions (`.exe`, `.bat`, `.cmd`, `.com`, `.msi`, `.msp`, `.ps1`, `.vbs`, `.vbe`, `.js`, `.jse`, `.wsf`, `.wsh`, `.scr`, `.pif`, `.reg`, `.hta`, `.lnk`, `.cpl`, `.msc`, `.jar`, `.app`, `.command`, `.sh`, `.bash`, `.zsh`, `.csh`, `.pkg`, `.dmg`, `.workflow`, `.scpt`, `.applescript`, `.run`, `.bin`, `.out`).
- `Content.tsx:attachPreviewInteractions`:
  - Remove redundant `decodeURIComponent(link.hash)`.
  - For `mdFile`: if `normalizePathKey(resolved) === normalizePathKey(filePath)`, scroll directly via `scrollToAnchor(container, link.hash)` without touching `pendingAnchorByPath` or calling `openTab`; if cross-file `openTab` rejects, delete the pending anchor entry.
  - For `anchor`: safely scroll using decoded hash if element ID matches.
  - For `localFile`:
    1. If `isDangerousLocalFile(resolved)` -> block opening and push error toast.
    2. Otherwise -> prompt confirmation via `useDiscardConfirmStore.getState().ask(..., { danger: false })`; open via `openLocalPath(resolved)` only upon confirmation.

### 5.2 Export Hardening (`src/features/export/export.ts`, `P1-6`)
- Move `html, body { background: #ffffff !important; color: rgb(35 35 40) !important; -webkit-print-color-adjust: exact; print-color-adjust: exact; }` inside `@media print { ... }` in `PRINT_CSS` so exported dark-mode HTML renders cleanly in dark mode on screen while printing cleanly in light mode.
- Add `escapeStyleContent(css: string): string` (`css.replace(/<\/(style)/gi, '<\\/$1')`) and apply it to all CSS blocks interpolated inside `<style>` in `buildStandaloneHtml`.

### 5.3 Shortcuts, CI & Release Pipeline (`P0-4`, `P2-1`, `P2-3`)
- `useGlobalShortcuts.ts`: add `Ctrl/⌘+W` (close active tab via `tabsStore.closeTab`) and `Ctrl/⌘+Shift+C` (invoke `options.onCopyRendered` to copy sanitized preview HTML + plain text to clipboard with toast feedback).
- `useRevisionShortcuts.ts`: use `isMac() ? e.metaKey : e.ctrlKey`, `e.key.toLowerCase() === 'r'`, and delegate to `useRevisionStore.getState().toggleRevisionMode()`.
- `.github/workflows/ci.yml`: add `cargo test --manifest-path src-tauri/Cargo.toml` in `build-check`.
- `.github/workflows/release.yml`: restore `--draft` on `gh release create`, replace hardcoded v0.5.1 notes with `--generate-notes` + generic download/requirements notes file, and allow empty `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` in both build jobs.
- `CLAUDE.md` & `AUTO_UPDATE.md`: sync shortcuts table, release pipeline flow (parallel builds + `publish` job + Draft Release + optional empty signing password + Apple Silicon `darwin-aarch64` target), and backend module descriptions.

---

## 6. Execution Workstreams (Zero File Overlap Plan for Grok 4.6 High)

To maximize parallelism and eliminate merge conflicts, execution is partitioned into **3 cohesive workstreams** across **2 waves** with **zero overlapping files between parallel workstreams**:

### Wave 1 (Run in Parallel — Strictly Disjoint File Sets)

#### Workstream 1: Rust Backend, File Watcher, Native Openers & CI/Release
- **Owned files (100% disjoint from `src/**`)**:
  - `src-tauri/Cargo.toml`
  - `src-tauri/src/lib.rs`
  - `src-tauri/src/watcher.rs`
  - `src-tauri/src/local_images.rs`
  - `src-tauri/src/commands/files.rs`
  - `src-tauri/src/commands/recent.rs`
  - `src-tauri/src/commands/opener.rs`
  - `.github/workflows/ci.yml`
  - `.github/workflows/release.yml`
- **Verification**: `cargo test --manifest-path src-tauri/Cargo.toml`

#### Workstream 2: Frontend Core Foundations (Editor IME/Caret/Save, Revision AST Renderer, Links, Export, Search)
- **Owned files (100% disjoint from WS-1 & WS-3)**:
  - `src/styles/themes.css`
  - `src/stores/editStore.ts`
  - `src/components/Editor/Editor.tsx`
  - `src/components/Editor/Editor.test.tsx`
  - `src/features/markdown/frontmatter.ts`
  - `src/features/markdown/render.ts`
  - `src/features/markdown/revision-render.ts` (new)
  - `src/features/markdown/revision-render.test.ts` (new)
  - `src/features/markdown/links.ts`
  - `src/features/markdown/links.test.ts`
  - `src/features/export/export.ts`
  - `src/features/export/export.test.ts`
  - `src/features/search/search.ts`
  - `src/features/search/search.test.ts`
- **Exported Contracts for Wave 2**:
  - `useEditStore`: `recentSaves`, `recordSelfSave(filePath, content)`, `clearSelfSave(filePath)`, `isSelfSaveEvent(filePath, diskContent?)`, `markSaved(filePath?, content?)` (temporarily keeping `lastSaveAt` property optional or defaulted until WS-3 migrates remaining tests, OR keeping `lastSaveAt: 0` removed only in WS-3? **Contract**: keep `recentSaves` + new methods in WS-2 and remove legacy `lastSaveAt` cleanly in WS-3 or update callers — to keep WS-2 `pnpm test` 100% green immediately in Wave 1, keep `lastSaveAt: number` backward-compatible during WS-2 and remove/migrate all `lastSaveAt` references in WS-3! Even better: keep `editStore.ts` owned by WS-2 with `recentSaves` AND `lastSaveAt` deprecated/unused so existing tests in `tabsStore.test.ts`/`useFileWatcher.test.tsx`/`useUnsavedCloseGuard.test.tsx` stay green during Wave 1, then WS-3 switches `useFileWatcher.ts` to `isSelfSaveEvent`!).
  - `revision-render.ts`: `buildRevisionPreview(oldSource, newSource, hunks)`, `countRevisionChanges(revision)`.
  - `links.ts`: `classifyLink`, `resolveLocalPath`, `isDangerousLocalFile`.
- **Verification**: `pnpm test` && `pnpm build`

### Wave 2 (Run Sequentially After Wave 1 Merges)

#### Workstream 3: Frontend Integration (Stores, Watcher, Content/UI Wiring, Shortcuts, Cleanup & Docs)
- **Owned files**:
  - `src/types/index.ts`
  - `src/ipc/files.ts`
  - `src/stores/discardConfirmStore.ts`
  - `src/components/ui/DiscardConfirmDialog.tsx`
  - `src/stores/revisionStore.ts` & `src/stores/revisionStore.test.ts`
  - `src/stores/tabsStore.ts` & `src/stores/tabsStore.test.ts`
  - `src/stores/ephemeralStore.test.ts`
  - `src/features/fileWatch/useFileWatcher.ts` & `src/features/fileWatch/useFileWatcher.test.tsx`
  - `src/components/Content/Content.tsx` & `src/components/Content/Content.test.tsx`
  - `src/components/TitleBar/TitleBar.tsx` & `src/components/TitleBar/TitleBar.test.tsx`
  - `src/components/SearchBar/SearchBar.tsx`
  - `src/hooks/useGlobalShortcuts.ts` & `src/hooks/useGlobalShortcuts.test.ts` (new)
  - `src/hooks/useRevisionShortcuts.ts` & `src/hooks/useRevisionShortcuts.test.ts` (new)
  - `src/hooks/useUnsavedCloseGuard.test.tsx`
  - `src/App.tsx` & `src/App.test.tsx`
  - `src/components/Editor/Editor.test.tsx` (only removing `tocExpanded: {}` fixture field after `types/index.ts` drops it)
  - `CLAUDE.md`, `AUTO_UPDATE.md`
- **Final Verification**: `pnpm test` && `pnpm build` && `cargo test --manifest-path src-tauri/Cargo.toml`
