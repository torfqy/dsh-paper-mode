# Changelog

## 0.1.1

- TeX binaries are now found even when the Host starts without the TeX bin directory on
  PATH: the usual MiKTeX (per-user and system-wide) and TeX Live locations are searched.
- A missing compiler reports a clear message instead of a bare "English build failed".
- `/open` reports the full toolchain (`xelatex`, `pdflatex`, `lualatex`, `bibtex`,
  `pdftoppm`, `pdfinfo`, `pdftotext`, `synctex`) and the UI warns when something is missing.
- Fix: switching projects while a build was in flight left the new project queued forever.
  The old build is now aborted, its results are discarded, and the queued rebuild uses the
  current project and buffers.
- Build requests for a superseded build are no longer sent.

## 0.1.0

First public release.

- Four-pane workbench: source, English typeset pages, Chinese typeset twin, assistant.
- Source-level bilingual translation with placeholder validation, retry ladder and a shared
  translation memory under the Harness home.
- Bidirectional SyncTeX navigation: double-click a page to jump to the source, move the caret
  to scroll and highlight the corresponding box.
- Selectable PDF text layer built from `pdftotext -bbox-layout`.
- Compile settings panel: compiler, root document, page resolution, single-pass mode,
  stop-on-error, bibliography strategy, CJK package, auto-compile delay, sync toggle.
- Three cache layers: build signature (0 ms no-op rebuilds), translation memory, page images.
- Platform-aware CJK preamble (Windows / macOS / Linux fonts) with Fandol fallback.
- Tests: dependency-free segmenter tests plus a jsdom mount test for the browser half.
