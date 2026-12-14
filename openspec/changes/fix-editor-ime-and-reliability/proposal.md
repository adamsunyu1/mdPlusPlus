# Proposal: Fix Editor IME/Caret Bugs & Core Reliability Hardening

## Context

`md++` (`mdPlusPlus` v0.5.1, Tauri v2 + React/TypeScript + Rust) is a lightweight Markdown reader and editor for macOS and Windows. Real-world usage on macOS WKWebView and an end-to-end reliability audit surfaced two user-blocking Editor regressions alongside high-severity correctness, data-safety, security, and release-pipeline defects across the frontend, Rust backend, and CI/CD workflows.

### User-Reported Critical Bugs (macOS WKWebView Editor)
1. **Invisible IME Composition Text**: Typing Chinese via macOS Pinyin IME in the Markdown editor renders the native blue marked-text underline and candidate popup (`1 测试一下`), but **zero composing text is visible above the underline**. Because `.editor-textarea` uses `color: transparent` while `Editor.tsx:162` returns early on `if (composingRef.current) return;`, neither layer renders pre-edit text.
2. **Vertical & Horizontal Caret Drift**: Typing mixed CJK and ASCII text causes the `<textarea>` caret (`|`) and IME underline to drift **vertically upward by ~10–15px** (roughly ~1px per visual line across 12 lines), and causes horizontal offset on inline code, bold/heading/list-marker spans, and scrolled views due to metric divergence between `<textarea>` and `<pre>`.

### Systemic Reliability, Security & Release Defects (P0–P2)
- **P0 Data Loss / Corruption / Release Safety**:
  - **P0-1**: Editor save race in `Editor.tsx` overwrites keystrokes typed while `writeFile` is in flight and wrongly clears `isDirty` (and leaks state across tab switches).
  - **P0-2**: `RevisionPreview` in `Content.tsx` slices line diffs and calls `renderMarkdown()` per segment, destroying fenced code blocks, Mermaid diagrams, GFM tables, block math (`$$...$$`), YAML frontmatter, footnotes, reference links, and containers.
  - **P0-3**: `get_themes_dir()` in `src-tauri/src/commands/files.rs` always resolves to the install/bundle directory (`/Applications/md++.app/Contents/MacOS/themes`) in packaged builds, breaking macOS code signatures, failing on read-only installs, and losing user CSS themes on every update.
  - **P0-4**: `.github/workflows/release.yml` creates live (non-draft) GitHub Releases with hardcoded v0.5.1 release notes and fails when `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` is empty despite `AUTO_UPDATE.md` documenting empty passwords as supported.
- **P1 Correctness, Security & Native Integration**:
  - **P1-1**: Global unscoped `revisionStore` causes cross-tab contamination during file-watch events, lacks mutual exclusion with Edit mode, and allows entering Revision mode on loading/failed/lazy tabs.
  - **P1-2**: File watcher watches individual file paths (breaking on atomic temp+rename saves from AI tools/editors), does not deduplicate/filter events, and records failed watches; frontend watcher reads stale Zustand state across `await` and uses a global 2s `lastSaveAt` mute that drops unrelated files' changes; `tabsStore.updateSource` leaves `isLazy` dirty, highlights inactive tabs eagerly, and leaks `highlightVersions`; Rust file/recent writes are non-atomic.
  - **P1-3**: `resolveLocalPath` drops the leading `/` on POSIX root `..` traversal and misclassifies `file://` URLs; `Content.tsx` double-decodes `link.hash` (throwing `URIError` on `#100%`), breaks same-file anchor links (`current.md#sec`) while leaking `pendingAnchorByPath`, and opens arbitrary non-`.md` local files/executables without guard or confirmation.
  - **P1-4**: Windows `open_file` in `opener.rs` passes paths through `cmd /C start`, creating a shell command-injection vector on filenames with `&`, `|`, `^`, `%`.
  - **P1-5**: macOS file association in `opener.rs` shells out to `Command::new("swift")` on the async executor with unescaped path interpolation and hardcoded `/tmp` files, triggering Xcode Command Line Tools install dialogs on end-user Macs.
  - **P1-6**: `export.ts` applies light-mode print overrides globally outside `@media print` (breaking dark-mode HTML export) and interpolates custom theme CSS raw into `<style>` (allowing `</style>` breakout).
- **P2 Completeness, Security Hygiene & Docs**:
  - **P2-1**: CI (`.github/workflows/ci.yml`) never executes `cargo test`.
  - **P2-2**: Export in Revision mode displays a wrong "exit Edit mode" message; `Ctrl+F` search returns `0/0` in `RevisionPreview`; `search.ts` highlights UI chrome (`.code-block-copy`, `.code-block-lang`, `.line-numbers`).
  - **P2-3**: Documented shortcuts `Ctrl+W` and `Ctrl+Shift+C` are unimplemented; `useRevisionShortcuts.ts` fails under Caps Lock and ignores macOS modifier conventions; `CLAUDE.md` and `AUTO_UPDATE.md` have drifted from implementation.
  - **P2-4**: `ImageScope` in `local_images.rs` never prunes directories when tabs close, leaving previously opened folders accessible via `mdpp-img://` for the lifetime of the process.

## Why

1. **Unusable Editing Experience**: Invisible IME composition and misaligned carets make editing Chinese/CJK Markdown documents effectively broken on macOS.
2. **Data Integrity & User Trust**: Save races, non-atomic writes, bundle-dir theme writes, broken diff previews, and accidental non-draft releases directly risk user data and production stability.
3. **Desktop Security & Native Polish**: Eliminating Windows `cmd.exe` injection, macOS `swift` CLI dependency, executable link auto-launch, `<style>` breakout, and stale `ImageScope` grants hardens `md++` to production desktop standards.

## Summary of Changes

| Capability Spec | Scope |
|---|---|
| `editor-ime-caret` | Zero-drift inline-flow dual-layer editor CSS/DOM, live synchronous IME composition rendering, revision-tracked atomic-safe save flow, `isMac()` modifier usage. |
| `revision-and-state` | Full-document AST-mapped `RevisionPreview` (`revision-render.ts`), per-tab `targetTabId` revision scoping, Edit/Revision mutual exclusion & readiness guards, `RevisionPreview` search & export handling, `search.ts` UI chrome filtering. |
| `file-watcher-and-io` | Parent-directory `NonRecursive` Rust watcher with canonical filtering/dedup, shared Rust `atomic_write` helper (`files.rs`, `recent.rs`), `app_data_dir()/themes` storage with one-time non-destructive legacy migration, per-file content-aware self-save suppression, fresh-state serialized `useFileWatcher`, `tabsStore` lazy/highlight/cleanup fixes & `Tab.tocExpanded` removal, `ImageScope` active-tab synchronization. |
| `platform-security-export` | Windows `ShellExecuteW` opener, macOS LaunchServices/CoreFoundation FFI wrapped in `spawn_blocking`, POSIX/Windows/`file://` link resolution, single-decode hash & same-file anchor scrolling, executable block + local-file open confirmation, `@media print` scoping & `</style>` escaping in HTML/PDF export. |
| `ci-shortcuts-docs` | `cargo test` in `ci.yml`, `--draft` + dynamic notes + optional empty signing password in `release.yml`, `Ctrl+W` & `Ctrl+Shift+C` global shortcuts, case-insensitive platform-aware `Ctrl+Shift+R`, `CLAUDE.md` & `AUTO_UPDATE.md` synchronization. |

## Impacted Modules

- **Frontend Editor & Styles**: `src/components/Editor/Editor.tsx`, `src/styles/themes.css`
- **Frontend Markdown, Export & Search**: `src/features/markdown/frontmatter.ts`, `src/features/markdown/render.ts`, `src/features/markdown/revision-render.ts` (new), `src/features/markdown/links.ts`, `src/features/export/export.ts`, `src/features/search/search.ts`
- **Frontend State, Watcher & UI**: `src/types/index.ts`, `src/ipc/files.ts`, `src/stores/editStore.ts`, `src/stores/revisionStore.ts`, `src/stores/tabsStore.ts`, `src/stores/discardConfirmStore.ts`, `src/components/ui/DiscardConfirmDialog.tsx`, `src/features/fileWatch/useFileWatcher.ts`, `src/components/Content/Content.tsx`, `src/components/TitleBar/TitleBar.tsx`, `src/components/SearchBar/SearchBar.tsx`, `src/hooks/useGlobalShortcuts.ts`, `src/hooks/useRevisionShortcuts.ts`, `src/App.tsx`
- **Rust Backend**: `src-tauri/Cargo.toml`, `src-tauri/src/lib.rs`, `src-tauri/src/watcher.rs`, `src-tauri/src/local_images.rs`, `src-tauri/src/commands/files.rs`, `src-tauri/src/commands/recent.rs`, `src-tauri/src/commands/opener.rs`
- **CI/CD & Docs**: `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `CLAUDE.md`, `AUTO_UPDATE.md`

## Non-Goals

- Replacing the lightweight Editor with a heavy third-party editor framework (e.g., CodeMirror 6 / Monaco) — would bloat bundle size, introduce new dependencies, and break the existing `.editor-textarea` + incremental `<pre>` test contract.
- Adding Intel macOS (`darwin-x86_64`) CI builds or universal binary packaging in this release (instead, documentation is synced to reflect current Apple Silicon `darwin-aarch64` CI builds accurately).
- Implementing multi-document simultaneous split-view editing or per-tab independent dirty edit buffers (editor remains single-active-tab with discard-confirm guard).
- Building an inline word-level diff UI inside rich Markdown prose beyond block/list-item AST diff rendering.
