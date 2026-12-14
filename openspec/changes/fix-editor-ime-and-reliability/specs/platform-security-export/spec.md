# Spec: Platform Openers, Native File Association, Link Security & Export Hardening

## MODIFIED Requirements

### Requirement: Shell-Free Windows System Opener (`P1-4`)
`src-tauri/src/commands/opener.rs` MUST open local files on Windows without invoking `cmd.exe` or shell argument parsing.

#### Scenario: Opening a file whose path contains shell metacharacters on Windows
- **GIVEN** a file path such as `C:\Users\alice\report & calc.html` or `C:\tmp\a^b|c%PATH%.html`
- **WHEN** `open_file_with_system` executes on Windows
- **THEN** `open_file` SHALL invoke Win32 `ShellExecuteW` directly with UTF-16 verb `"open"` and the UTF-16 file path (verifying return code `> 32`)
- **AND** no `cmd.exe` process SHALL be spawned and no shell metacharacters SHALL be interpreted.

---

### Requirement: Native macOS LaunchServices File Association Without `swift` CLI (`P1-5`)
`check_file_association` and `register_file_association` on macOS MUST use direct Rust FFI to CoreServices / CoreFoundation wrapped in `spawn_blocking`, with zero external `swift` CLI calls and zero `/tmp` scripts.

#### Scenario: Checking default `.md` handler on macOS without Xcode Command Line Tools
- **GIVEN** a macOS system without Xcode or Xcode Command Line Tools installed
- **WHEN** `check_file_association` is invoked
- **THEN** it SHALL run on `tauri::async_runtime::spawn_blocking`, resolve the `.md` UTI via `UTTypeCreatePreferredIdentifierForTag` (fallback `net.daringfireball.markdown`), query `LSCopyDefaultRoleHandlerForContentType`, compare bundle identifiers case-insensitively, and release all owned `CFTypeRef` values via RAII
- **AND** it SHALL NOT invoke `swift` or write temporary files to `/tmp`.

#### Scenario: Registering `md++.app` as default handler on macOS
- **GIVEN** `md++` is running from an `.app` bundle on macOS
- **WHEN** `register_file_association` is invoked
- **THEN** it SHALL run on `tauri::async_runtime::spawn_blocking`, read `CFBundleIdentifier` from the `.app` bundle via `CFBundleCreate`/`CFBundleGetIdentifier`, register the bundle with `LSRegisterURL`, and call `LSSetDefaultRoleHandlerForContentType` for `.md`, `.markdown`, and `net.daringfireball.markdown` UTIs
- **AND** if invoked outside an `.app` bundle (e.g., `cargo` dev binary), it SHALL return a clear error without panicking or writing temp files.

---

### Requirement: Correct Local Path Resolution, `file://` URLs & Safe Local Link Opening (`P1-3`)
`src/features/markdown/links.ts` and `src/components/Content/Content.tsx` MUST preserve filesystem roots on `..` traversal, handle `file://` URLs, decode hashes at most once, scroll same-file anchors cleanly, and protect against unsafe non-`.md` local links.

#### Scenario: POSIX and Windows root `..` traversal clamping
- **GIVEN** `basePath = "/a/note.md"` and `href = "../../b.md"`
- **WHEN** `resolveLocalPath(basePath, href)` is called
- **THEN** it SHALL return `"/b.md"` (preserving the leading `/`)
- **AND** `resolveLocalPath("C:\\a\\note.md", "../../b.md")` SHALL return `"C:\\b.md"`.

#### Scenario: `file://` URL classification
- **GIVEN** links `file:///Users/a/my%20doc.md#sec`, `file:///C:/docs/spec.md`, or `file:///Users/a/pic.png`
- **WHEN** `classifyLink(href)` is called
- **THEN** it SHALL decode the path once into a local filesystem path (`"/Users/a/my doc.md"`, `"C:/docs/spec.md"`, `"/Users/a/pic.png"`) and classify it as `mdFile` or `localFile` accordingly
- **AND** dangerous schemes (`javascript:`, `data:`, `vbscript:`) SHALL classify as `{ kind: 'unknown' }`.

#### Scenario: Single-decoded hash with percent signs (`#100%`)
- **GIVEN** a link `[Rate](./other.md#100%25)` or `[Rate](./other.md#100%)`
- **WHEN** the user clicks the link in `Content`
- **THEN** `classifyLink` SHALL decode the hash at most once without throwing `URIError`, and `Content` SHALL NOT call `decodeURIComponent(link.hash)` a second time.

#### Scenario: Same-file anchor link (`current.md#section`)
- **GIVEN** `current.md` is open and contains `[Jump](current.md#section)`
- **WHEN** the user clicks the link
- **THEN** `Content` SHALL scroll directly to `#section` in the current container without invoking `openTab` and without inserting a leaked entry into `pendingAnchorByPath`.

#### Scenario: Executable block and non-`.md` local file open confirmation
- **GIVEN** a Markdown document contains `[Run](./script.sh)` (or `.exe`, `.bat`, `.cmd`, `.command`, `.app`, `.ps1`, `.pkg`, `.dmg`) and `[PDF](./spec.pdf)`
- **WHEN** the user clicks `[Run](./script.sh)`
- **THEN** `Content` SHALL block calling `openLocalPath` and display a security error toast
- **AND** when the user clicks `[PDF](./spec.pdf)`, `Content` SHALL prompt an in-app confirmation dialog showing the resolved path and SHALL only call `openLocalPath` if the user explicitly confirms.

---

### Requirement: Dark-Mode Standalone HTML Export & `<style>` Injection Escaping (`P1-6`)
`src/features/export/export.ts` MUST preserve dark-mode styling on screen in exported HTML and escape closing `</style` sequences in all interpolated CSS.

#### Scenario: Exporting standalone HTML in dark theme
- **GIVEN** `theme === 'dark'`
- **WHEN** `buildStandaloneHtml` produces exported HTML
- **THEN** `html, body { background: #ffffff !important; color: ... }` SHALL appear ONLY inside `@media print { ... }`, never at top-level stylesheet scope
- **AND** opening the exported HTML on screen SHALL display dark theme styling while printing applies light-mode print overrides.

#### Scenario: Custom theme CSS containing `</style><script>`
- **GIVEN** an active custom theme or CSS parameter containing `</style><script>alert(1)</script>` or `</StYlE>`
- **WHEN** `buildStandaloneHtml` interpolates CSS into `<style>...</style>`
- **THEN** every `</style` sequence (case-insensitive) SHALL be escaped as `<\/style` so the `<style>` element cannot be closed prematurely or inject executable HTML/JS.
