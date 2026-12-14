# Spec: Editor IME Visibility, Zero-Drift Caret Alignment & Save Race Safety

## MODIFIED Requirements

### Requirement: Dual-Layer Typography and Geometry Metric Lock
The Markdown source editor (`Editor.tsx` + `themes.css`) MUST maintain bit-for-bit identical text layout, wrapping, line-box height, and scroll geometry between `.editor-textarea` and `.editor-highlight` across macOS WKWebView and Windows WebView2, including mixed CJK and ASCII documents.

#### Scenario: Mixed CJK and ASCII multiline alignment
- **GIVEN** a document containing multiple wrapped CJK paragraphs, ordered list markers (`1. `, `2. `, …, `5. `), and empty lines
- **WHEN** the user places the caret at the end of line 11 (`5. abcdef`) on macOS WKWebView or Windows WebView2
- **THEN** `.editor-textarea` and `.editor-highlight` SHALL share integer `font-size: 14px` and integer `line-height: 24px`, identical `font-family: var(--font-mono)`, `font-weight: 400`, `font-style: normal`, `font-kerning: none`, `font-variant-ligatures: none`, `overflow-wrap: break-word`, `word-break: normal`, `white-space: pre-wrap`, and identical padding
- **AND** `.editor-highlight-line` SHALL render as `display: inline` with literal `\n` line breaks inside `<pre>` (forming a single Inline Formatting Context matching `<textarea>`) instead of per-line `display: block` wrappers with `&#8203;`
- **AND** the caret vertical and horizontal coordinates SHALL align with the rendered glyphs with zero cumulative vertical drift.

#### Scenario: Metric-invariant syntax highlighting classes
- **GIVEN** a line containing headings (`# Title`), bold (`**bold**`), italic (`*italic*`), list markers (`1. `), and inline code (`` `code` ``)
- **WHEN** the highlight layer renders `.ed-heading`, `.ed-bold`, `.ed-italic`, `.ed-list-marker`, and `.ed-inline-code`
- **THEN** none of these classes SHALL alter `font-weight`, `font-style`, `font-size`, `line-height`, `letter-spacing`, `padding`, `margin`, or `border`
- **AND** `.ed-inline-code` SHALL use zero horizontal padding (`padding: 0`) and paint any visual pill using non-layout-affecting `background` and `box-shadow`
- **AND** incremental typing on large documents (e.g., 5,000 lines) SHALL patch only changed `<span class="editor-highlight-line">` nodes without rewriting `pre.innerHTML`.

#### Scenario: Identical scrollbar gutter and native scroll synchronization
- **GIVEN** a document long enough to scroll vertically
- **WHEN** the user scrolls `.editor-textarea` or enters edit mode at a restored `scrollTop`
- **THEN** both `.editor-textarea` and `.editor-highlight` SHALL reserve identical vertical scrollbar gutters (`overflow-y: scroll; overflow-x: hidden; overscroll-behavior: none;`) with no `scroll-behavior: smooth` on `.editor-textarea`
- **AND** `.editor-highlight` SHALL synchronize via native `scrollTop` / `scrollLeft` instead of CSS `transform: translateY(...)`
- **AND** `.editor-textarea::selection` SHALL render with a translucent accent background and `color: transparent` so selected text remains legible.

---

### Requirement: Live IME Composition Visibility
The editor MUST visibly render active IME pre-edit (composition) text inline above the OS marked-text underline on macOS WKWebView and Windows WebView2 without interrupting or losing composition state.

#### Scenario: Typing Chinese via macOS Pinyin IME
- **GIVEN** the user focuses `.editor-textarea` on line `5. ` and begins typing Chinese pinyin (`ceshiyixia`)
- **WHEN** `compositionstart`, `compositionupdate`, and `input`/`onChange` events fire while `composingRef.current` is true
- **THEN** the editor SHALL synchronously update the backing `<pre>` highlight layer with the current `textarea.value` (including a microtask re-sync on `compositionupdate` to cover WebKit event ordering)
- **AND** the composing text (`ce'shi'yi'xia`) SHALL be immediately visible inline directly above the native blue IME underline
- **AND** the editor SHALL NOT suppress highlight updates during composition.

#### Scenario: Committing or cancelling IME composition
- **GIVEN** an active IME composition session in `.editor-textarea`
- **WHEN** the user commits a candidate (`测试一下`) or cancels composition via `Escape` (`compositionend`)
- **THEN** the editor SHALL clear `composingRef.current`, synchronously synchronize `<pre>` with the final `textarea.value`, and preserve the exact committed or reverted text.

#### Scenario: External store refresh during active IME composition
- **GIVEN** an active IME composition session (`composingRef.current === true`)
- **WHEN** `activeTab.source` updates externally while `isDirty` is false
- **THEN** the editor SHALL NOT overwrite `textarea.value` while composition is in progress.

---

### Requirement: Save Race Safety and Platform Modifier Consistency
Saving in `Editor.tsx` MUST NOT lose keystrokes typed while `writeFile` is in flight, MUST NOT corrupt dirty state across tab switches, and MUST use `isMac()` for keyboard shortcuts.

#### Scenario: Typing while save is in flight
- **GIVEN** the user triggers Save (`Ctrl+S` / `⌘+S`) with draft `"v1"` and `await writeFile(...)` is still pending
- **WHEN** the user types `"v2"` into `.editor-textarea` before `writeFile` resolves
- **THEN** when `writeFile` finishes, the editor SHALL NOT clear `isDirty`, SHALL NOT overwrite `textarea.value` with `"v1"`, and SHALL return the Save button from `'saving'` to `'idle'` so `"v2"` can be saved immediately.

#### Scenario: Switching tabs while save is in flight
- **GIVEN** the user saves Tab A and switches to Tab B (or closes Tab A) before `writeFile` resolves
- **WHEN** `writeFile` resolves for Tab A
- **THEN** `tabsStore.updateSource` MAY update Tab A only if Tab A still exists, and the editor SHALL NOT clear `isDirty` or alter `saveState` for Tab B.

#### Scenario: Save shortcut platform detection and timer cleanup
- **GIVEN** the user presses `⌘+S` on macOS or `Ctrl+S` on Windows/Linux
- **WHEN** the editor handles the keydown event
- **THEN** it SHALL detect macOS via `isMac()` (not `navigator.platform`)
- **AND** any pending `'saved' -> 'idle'` timeout SHALL be cleared on unmount or tab change.
