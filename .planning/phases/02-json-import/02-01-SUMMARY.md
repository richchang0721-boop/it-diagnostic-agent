---
phase: 02-json-import
plan: 01
subsystem: import-ui
tags: [import, i18n, html, state, ui]
dependency_graph:
  requires: [01-04-SUMMARY]
  provides: [import-ui-scaffold]
  affects: [index.html]
tech_stack:
  added: []
  patterns: [FileReader API, inline confirmation flow, bilingual i18n]
key_files:
  modified:
    - index.html
decisions:
  - "applyImportData is a stub — Plans 02 and 03 complete the data application logic"
  - "resetImportFeedback resets pendingImportData to null as well as clearing UI, ensuring no stale pending data survives modal reopen"
metrics:
  duration: "~15 minutes"
  completed: "2026-06-16"
  tasks: 6
  files: 1
---

# Phase 02 Plan 01: Import JSON UI Scaffold Summary

Import JSON UI and flow functions added to the Data tab — bilingual button, hidden file input, inline confirmation area, validation error messages, and a stub applyImportData() ready for Plans 02 and 03.

## What Was Done

1. **Task 1 — i18n strings:** Added 8 key pairs to both I.zh and I.en (importBtn, importWarn, importConfirmBtn, importCancelBtn, importOk, importErrJson, importErrVersion, importErrFields).

2. **Task 2 — State variables:** Added `let activeGuides;` and `let pendingImportData = null;` immediately after `let modalTab = 'claude';`.

3. **Task 3 — Import HTML:** Added to the `form-data` panel below the Export button:
   - Hidden file input (`import-file-input`)
   - Muted Import JSON button (`btn-import-json`)
   - Inline confirmation area (`import-confirm-area`) with filename div, warning div (amber), and Confirm/Cancel buttons
   - Inline feedback area (`import-feedback`) for success/error messages

4. **Task 4 — applyLang() wiring:** Added 4 `$t()` calls for btn-import-json, import-warning, btn-import-confirm, btn-import-cancel so all import strings switch with the bilingual toggle.

5. **Task 5 — Import functions:** Implemented 7 functions between `exportJSON()` and the GUIDES comment:
   - `importJSON()` — triggers file picker
   - `handleImportFile(file)` — reads file, validates JSON, version===1, and presence of guides/nodes.zh/nodes.en; shows confirmation area on success, inline error on failure
   - `confirmImport()` — calls applyImportData stub, clears pending data, shows success message
   - `cancelImport()` — clears confirm area without touching data
   - `showImportFeedback(msg, type)` — displays message in red (error) or green (success)
   - `resetImportFeedback()` — clears both confirm area and feedback area, resets pendingImportData
   - `applyImportData(data)` — stub with comment; completed in Plans 02 and 03

6. **Task 6 — openModal reset:** Added `resetImportFeedback();` as first statement inside `openModal()` so all import UI state is cleared on every modal open.

## Commits

| Task | Hash | Message |
|------|------|---------|
| 1 | 8897efa | feat(02-01): add i18n strings for import flow to I.zh and I.en |
| 2 | 7f419d5 | feat(02-01): add state variables activeGuides and pendingImportData |
| 3 | 8a17708 | feat(02-01): add Import JSON HTML structure to form-data panel |
| 4 | 7cdb790 | feat(02-01): wire import UI strings into applyLang via $t() calls |
| 5 | edee870 | feat(02-01): implement 7 import flow functions |
| 6 | e8c55ee | feat(02-01): reset import feedback state on modal open |

## Key Decisions

- `applyImportData` is intentionally a stub in this plan. The actual data replacement logic (GUIDES override, node card text override, re-render) is deferred to Plans 02 and 03.
- `resetImportFeedback` also clears `pendingImportData` to null, not just the UI elements, so no stale confirmation data survives a modal reopen cycle.
- All validation happens before any state mutation — `pendingImportData` is only set after all three checks (valid JSON, version===1, required fields present) pass.

## Threat Model Compliance

T-02-03 (version mismatch) is mitigated: `handleImportFile` rejects any file where `data.version !== 1` before touching `pendingImportData`.

## Known Stubs

| Stub | File | Line | Reason |
|------|------|------|--------|
| `function applyImportData(data) { /* stub */ }` | index.html | ~1570 | Data replacement logic implemented in Plans 02 (nodes) and 03 (guides) |

## Deviations from Plan

None — plan executed exactly as written.

## Self-Check

- [x] `importBtn` appears in index.html at lines 903 (zh) and 981 (en)
- [x] `importErrFields` appears at lines 910 (zh) and 988 (en)
- [x] `let activeGuides` at line 1000, `let pendingImportData` at line 1001
- [x] `import-file-input`, `btn-import-json`, `import-confirm-area`, `btn-import-confirm`, `btn-import-cancel`, `import-feedback` all present in form-data panel
- [x] `btn-export-json` still intact (no regression)
- [x] `$t('btn-import-json'`, `$t('btn-import-confirm'` present in applyLang()
- [x] All 7 import functions present: importJSON, handleImportFile, confirmImport, cancelImport, showImportFeedback, resetImportFeedback, applyImportData
- [x] `resetImportFeedback()` is first statement inside openModal()
- [x] All 6 task commits exist in git log

## Self-Check: PASSED
