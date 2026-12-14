# Spec: CI Rust Testing, Release Safety, Shortcuts & Documentation Alignment

## MODIFIED Requirements

### Requirement: Rust Test Execution in CI (`P2-1`)
`.github/workflows/ci.yml` MUST run the Rust backend unit test suite on every CI run across Windows and macOS.

#### Scenario: CI build-check runs `cargo test`
- **GIVEN** a push to `dev` or pull request targeting `main`/`dev`
- **WHEN** `.github/workflows/ci.yml` executes the `build-check` job on `windows-latest` and `macos-latest`
- **THEN** the workflow SHALL execute `cargo test --manifest-path src-tauri/Cargo.toml` before running `tauri-action` so Rust regressions fail CI immediately.

---

### Requirement: Safe Draft Releases, Dynamic Notes & Optional Signing Password (`P0-4`)
`.github/workflows/release.yml` MUST create GitHub Releases as drafts, generate non-hardcoded release notes, and allow an empty `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.

#### Scenario: Creating a tagged release
- **GIVEN** a `v*` tag push triggers `.github/workflows/release.yml`
- **WHEN** the `publish` job creates the GitHub Release
- **THEN** `gh release create` SHALL include `--draft` so releases require manual review before publishing to live auto-update clients
- **AND** release notes SHALL NOT hardcode v0.5.1 changelog items, instead using `--generate-notes` combined with a version-agnostic download/requirements footer.

#### Scenario: Signing key without password
- **GIVEN** `TAURI_SIGNING_PRIVATE_KEY` is configured and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` is empty
- **WHEN** `Validate signing secrets` runs in `build-windows` and `build-macos`
- **THEN** validation SHALL succeed (requiring only non-empty `TAURI_SIGNING_PRIVATE_KEY`) and log that empty-password mode is active, matching `AUTO_UPDATE.md`.

---

### Requirement: Complete Documented Keyboard Shortcuts (`P2-3`)
`useGlobalShortcuts.ts` and `useRevisionShortcuts.ts` MUST implement all documented shortcuts consistently across Windows and macOS.

#### Scenario: Closing current tab with `Ctrl+W` / `⌘+W`
- **GIVEN** at least one tab is open (`activeTabId !== null`)
- **WHEN** the user presses `Ctrl+W` (Windows/Linux) or `⌘+W` (macOS)
- **THEN** the event default SHALL be prevented and `useTabsStore.getState().closeTab(activeTabId)` SHALL be called (preserving dirty-edit discard confirmation).

#### Scenario: Copying rendered preview content with `Ctrl+Shift+C` / `⌘+Shift+C`
- **GIVEN** the user is in preview mode with an active document rendered in `contentRef`
- **WHEN** the user presses `Ctrl+Shift+C` (Windows/Linux) or `⌘+Shift+C` (macOS)
- **THEN** the app SHALL clone the preview DOM, strip `.code-block-copy`, `.code-block-lang`, and `.line-numbers` UI chrome, write both `text/html` and `text/plain` to the clipboard (with `clipboard.writeText` fallback), and display a confirmation toast
- **AND** if triggered in Edit mode, it SHALL display an info toast instructing the user to switch to preview mode.

#### Scenario: Toggling revision mode under Caps Lock and platform modifiers
- **GIVEN** Caps Lock is enabled or the user is on macOS vs Windows
- **WHEN** the user presses `⌘+Shift+R` on macOS or `Ctrl+Shift+R` on Windows/Linux (whether `e.key` is `'r'` or `'R'`)
- **THEN** `useRevisionShortcuts` SHALL check `isMac() ? e.metaKey : e.ctrlKey` and `e.key.toLowerCase() === 'r'` and delegate to `useRevisionStore.getState().toggleRevisionMode()`.

---

### Requirement: Synchronized Project & Auto-Update Documentation (`P2-3`)
`CLAUDE.md` and `AUTO_UPDATE.md` MUST accurately describe the current shortcuts, release workflow, target architectures, and backend modules.

#### Scenario: Documentation matches implemented behavior
- **GIVEN** the updated codebase and workflows
- **WHEN** a developer reads `CLAUDE.md` and `AUTO_UPDATE.md`
- **THEN** `CLAUDE.md` SHALL list all active shortcuts (`Ctrl+O`, `Ctrl+W`, `Ctrl+F`, `Ctrl+Shift+T`, `Ctrl+Shift+Z`, `Ctrl+P`, `Ctrl+Shift+C`, `Ctrl+Shift+R`, `Ctrl+E`, `Ctrl+S`), accurate release job structure (parallel builds + `publish` Draft Release), and updated backend commands (`sync_image_scope`, parent-dir watcher, atomic writes, native macOS FFI / Windows `ShellExecuteW`)
- **AND** `AUTO_UPDATE.md` SHALL document parallel Windows/macOS builds feeding the `publish` job, Draft Release creation, optional empty signing key password, and current Apple Silicon (`darwin-aarch64`) macOS CI target.
