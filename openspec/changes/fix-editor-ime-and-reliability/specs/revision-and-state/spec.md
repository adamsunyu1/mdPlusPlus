# Spec: Full-Document AST Revision Rendering, State Scoping & Search/Export Parity

## MODIFIED Requirements

### Requirement: Full-Document AST-Mapped Revision Preview
`RevisionPreview` MUST render changes between `oldSource` and `newSource` by parsing both complete Markdown documents and aligning block-level AST tokens rather than slicing raw diff lines into independent `renderMarkdown()` calls.

#### Scenario: Modifying lines inside fenced code blocks or Mermaid diagrams
- **GIVEN** a Markdown document with a fenced TypeScript code block (` ```ts ... ``` `) or Mermaid diagram (` ```mermaid ... ``` `)
- **WHEN** one or more lines inside the fence are added, modified, or deleted in Revision mode
- **THEN** `buildRevisionPreview(oldSource, newSource, hunks)` SHALL render intact `<div class="code-block-wrapper"><pre><code class="language-ts">` or `language-mermaid` blocks (never raw unclosed backticks)
- **AND** Shiki syntax highlighting and Mermaid SVG rendering SHALL succeed on both unchanged and changed blocks
- **AND** pure line deletion inside a code block (zero added lines) SHALL still surface the old block in `.rev-del` and the new block in `.rev-add`.

#### Scenario: Modifying GFM tables, block math, YAML frontmatter, footnotes, or reference links
- **GIVEN** a document containing a GFM table, display math (`$$...$$` or `\[...\]`), YAML frontmatter (`---\nkey: val\n---`), footnotes (`[^1]`), reference links (`[label][ref]`), or containers (`::: tip`)
- **WHEN** lines inside those structures or paragraphs referencing bottom-defined footnotes/links change
- **THEN** `buildRevisionPreview` SHALL render valid `<table>`, `.katex-display`, `.md-props` frontmatter cards, resolved reference `<a>` links, resolved footnote links, and intact containers without syntax corruption.

#### Scenario: Editing a single item in a multi-item list
- **GIVEN** a bullet or ordered list with multiple items where only one item is modified
- **WHEN** `buildRevisionPreview` renders the revision
- **THEN** unchanged `<li>` items SHALL remain unhighlighted while only the removed/added `<li>` items carry `.rev-block.rev-del` / `.rev-block.rev-add`.

#### Scenario: Single-source change-point navigation and valid DOM IDs
- **GIVEN** a revision with N distinct change groups
- **WHEN** `RevisionPreview` and `MonitoringIndicator` render and the user navigates with `navigateNext` / `navigatePrev`
- **THEN** each change group `i` (`0 <= i < N`) SHALL have exactly ONE DOM element with `id="rev-seg-${i}"` (no duplicate IDs) and `data-rev-seg="${i}"` on all blocks in the group
- **AND** `countRevisionChanges(revision)` used by `revisionStore` and `MonitoringIndicator` SHALL exactly match the number of `#rev-seg-*` anchors in the rendered DOM
- **AND** `injectAnchors` SHALL ignore headings inside `.rev-del` so TOC heading IDs stay aligned with `newSource`
- **AND** navigating between change points SHALL only scroll and SHALL NOT rewrite `.rev-preview` `innerHTML`.

---

### Requirement: Per-Tab Revision Scoping and Edit/Revision Mutual Exclusion
Revision mode state (`revisionStore`) MUST be scoped to a single `targetTabId`, MUST enforce tab readiness guards, and MUST be mutually exclusive with Edit mode.

#### Scenario: Preventing cross-tab revision contamination
- **GIVEN** Tab A is active and monitoring changes (`isRevisionMode === true`, `targetTabId === 'tab-a'`) and Tab B is open in the background
- **WHEN** Tab B is modified on disk
- **THEN** `useFileWatcher` SHALL NOT create a revision in `revisionStore` for Tab A using Tab B's content
- **AND** Tab B SHALL still be refreshed via the normal background reload path
- **AND** `Content` and `MonitoringIndicator` SHALL only render revision UI when `targetTabId === activeTabId`.

#### Scenario: Guarding entry on loading, failed, or lazy tabs
- **GIVEN** the active tab has `isLoading === true`, `loadError` set, or `isLazy === true`
- **WHEN** the user clicks the TitleBar monitoring button or presses `Ctrl+Shift+R` / `⌘+Shift+R`
- **THEN** `toggleRevisionMode()` SHALL refuse to enable Revision mode and display an informative toast
- **AND** the TitleBar monitoring button SHALL be disabled while the active tab is not ready.

#### Scenario: Mutual exclusion between Edit mode and Revision mode
- **GIVEN** Edit mode is active (`isEditing === true`)
- **WHEN** the user activates Revision mode via `toggleRevisionMode()`
- **THEN** if `isDirty === true`, the app SHALL prompt the discard confirmation dialog; if cancelled, Edit mode SHALL remain active and Revision mode SHALL NOT activate; if confirmed (or clean), Edit mode SHALL exit before Revision mode enables
- **AND** conversely, when Revision mode is active and the user enters Edit mode (`editStore.toggleEditing`), Revision mode SHALL automatically disable.

#### Scenario: Closing the monitored tab
- **GIVEN** Tab A is being monitored (`targetTabId === 'tab-a'`)
- **WHEN** Tab A is closed (single close or batch close)
- **THEN** `revisionStore.disableRevisionMode()` SHALL be called so stale revision state does not leak.

---

### Requirement: Revision Mode Search, Export Guard & Search UI Chrome Exclusion
Full-text search (`Ctrl+F`) MUST work in both normal preview and `RevisionPreview`, Export MUST show accurate mode feedback in Revision mode, and DOM search MUST exclude injected code-block UI chrome.

#### Scenario: Searching inside RevisionPreview
- **GIVEN** `RevisionPreview` is rendered for an active revision
- **WHEN** the user presses `Ctrl+F` / `⌘+F` and enters a keyword present in the document
- **THEN** `RevisionPreview` SHALL attach the shared `contentRef` to its `<main className="md-content rev-preview">` element
- **AND** `SearchBar` SHALL highlight and navigate matches inside `RevisionPreview` instead of reporting `0/0`.

#### Scenario: Exporting while in Revision preview mode
- **GIVEN** the user is viewing a `RevisionPreview` (`isRevisionMode && currentRevision`)
- **WHEN** the user triggers Export (`Ctrl+P` / `⌘+P`) or inspects the TitleBar export button
- **THEN** the TitleBar export button SHALL be disabled with a revision-specific tooltip
- **AND** triggering Export via shortcut SHALL display a toast instructing the user to stop monitoring changes (not the misleading "exit Edit mode" message).

#### Scenario: Excluding code-block UI chrome from search highlights
- **GIVEN** a rendered document with code blocks enhanced by `enhanceCodeBlocks` (`.code-block-copy` containing `"复制"`, `.code-block-lang` containing `"ts"`, `.line-numbers` containing `"1"`, `"2"`)
- **WHEN** `highlightMatches(root, keyword)` searches for `"复制"`, `"ts"`, or `"1"`
- **THEN** text nodes inside `.code-block-copy`, `.code-block-lang`, `.line-numbers`, `script`, and `style` SHALL be skipped and never wrapped in `<mark>`.
