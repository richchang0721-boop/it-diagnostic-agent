---
phase: 03-form-based-editor-ui
plan: 01
status: complete
completed: 2026-06-16
---

# Plan 03-01 Summary: Editor Mode Scaffold

## What Was Done

### Task 1: i18n strings + global state variables
- Added 37 new i18n keys to `I.zh` (after `importErrFields`, ~line 921)
- Added the same 37 keys to `I.en` (after `importErrFields`, ~line 1000)
- Added 3 global state variables after `let pendingImportData = null;` (line 1136):
  - `let editorMode = false;`
  - `let editorDevice = 'server';`
  - `let editorStepIndex = 0;`
- Extended `applyLang()` with 17 new `$t()` calls before `renderHistory()` (lines 1232–1248):
  - Core editor UI: `btnEditor`, `editor-tab-guides`, `editor-tab-cards`, `editor-reset-btn`, `editor-reset-warn-text`, `editor-reset-confirm-btn`, `editor-reset-cancel-btn`, `editor-preview-title`, `editor-export-btn`
  - Device sub-tabs: `editor-dev-server`, `editor-dev-network`, `editor-dev-printer`
  - Step management: `editor-add-step-btn`, `editor-delete-confirm-btn`, `editor-delete-cancel-btn`, `editor-delete-warn-text`

### Task 2: Topbar button + panel HTML scaffold
- Added `<button id="btnEditor" class="btn-topbar" onclick="toggleEditorMode()">` as first button inside `<div class="topbar-right">` (line 377)
- Added `#editor-panel` (line 678) inside `<div class="content">` after `.chat-panel`, containing:
  - Two-tab row: `#editor-tab-guides` / `#editor-tab-cards`
  - GUIDES content area `#editor-content-guides` with device sub-tabs (`#editor-dev-server`, `#editor-dev-network`, `#editor-dev-printer`)
  - Step list placeholder `#editor-step-list`, step form placeholder `#editor-step-form`
  - Add step button `#editor-add-step-btn`
  - Delete step confirmation dialog `#editor-step-delete-confirm`
  - Node cards content area `#editor-content-cards` (hidden) with `#editor-card-form`
  - Reset to defaults section with `#editor-reset-btn` and `#editor-reset-confirm` inline dialog
- Added `#preview-panel` (line 716) as sibling of `#editor-panel`, containing:
  - Preview title `#editor-preview-title`
  - Content area `#editor-preview-content`
  - Export button `#editor-export-btn` calling `exportJSON()`

### Task 3: JS functions
All editor JS functions added after `applyRunbookMode()` (starting line 1268), in a section marked `// ── Editor Mode ─`:

| Function | Line | Description |
|----------|------|-------------|
| `toggleEditorMode()` | 1268 | Flips `editorMode`, hides/shows tree+chat vs editor+preview panels, manages `#btnEditor` active class |
| `switchEditorTab(tabId, btn)` | 1291 | Scoped to `#editor-panel > .tab-row`, switches between guides/cards content areas |
| `switchGuideDevice(device, btn)` | 1299 | Sets `editorDevice`, resets `editorStepIndex=0`, calls `renderEditorStepList()` |
| `editorShowResetConfirm()` | 1307 | Shows `#editor-reset-confirm` |
| `editorHideResetConfirm()` | 1311 | Hides `#editor-reset-confirm` |
| `editorResetToDefaults()` | 1315 | Clears localStorage, resets `activeGuides=GUIDES`, restores nodeKeys from DEFAULT snapshots, calls `applyLang()` |

Stub functions (lines 1338–1345): `renderEditorStepList`, `renderEditorStepForm`, `renderEditorCardForm`, `renderEditorPreview`, `editorAddStep`, `editorShowDeleteStep`, `editorConfirmDeleteStep`, `editorCancelDeleteStep`

Added `DEFAULT_I_ZH` and `DEFAULT_I_EN` snapshots (lines 2108–2109) immediately after the `restoreImportedData` IIFE, as specified by the plan.

## Key Line Numbers (post-edit)

| Addition | Approx Line |
|----------|-------------|
| I.zh new editor keys | ~921–959 |
| I.en new editor keys | ~1000–1038 |
| Global state vars (`editorMode` etc.) | 1136–1138 |
| `applyLang()` editor $t calls | 1232–1248 |
| Topbar `#btnEditor` button | 377 |
| `#editor-panel` HTML | 678–715 |
| `#preview-panel` HTML | 716–723 |
| `toggleEditorMode()` + editor functions | 1268–1345 |
| `DEFAULT_I_ZH` / `DEFAULT_I_EN` | 2108–2109 |

## Acceptance Criteria Verification

All acceptance criteria verified by code inspection:

- [x] `editorBtn` key present in both `I.zh` and `I.en`
- [x] `editorTabGuides`, `editorTabCards`, `editorReset` present in both I objects
- [x] `let editorMode = false;` `let editorDevice = 'server';` `let editorStepIndex = 0;` declared
- [x] `applyLang()` contains `$t('btnEditor', T.editorBtn)` (line 1232)
- [x] `applyLang()` contains `$t('editor-tab-guides', T.editorTabGuides)` (line 1233)
- [x] `applyLang()` contains `$t('editor-preview-title', T.editorPreviewTitle)` (line 1239)
- [x] `id="btnEditor"` inside `<div class="topbar-right">`
- [x] `id="editor-panel"` with `style="display:none"` (set via flex show/hide logic)
- [x] `id="preview-panel"` with `style="display:none"`
- [x] `id="editor-tab-guides"` and `id="editor-tab-cards"` present
- [x] `id="editor-dev-server"`, `id="editor-dev-network"`, `id="editor-dev-printer"` present
- [x] `id="editor-reset-btn"` and `id="editor-reset-confirm"` present
- [x] `id="editor-step-list"` and `id="editor-step-form"` present
- [x] `id="editor-card-form"` present
- [x] `id="editor-preview-content"` inside `#preview-panel`
- [x] `id="editor-export-btn"` with `onclick="exportJSON()"` present
- [x] `function toggleEditorMode()` defined
- [x] `function switchEditorTab(tabId, btn)` defined, scoped to `#editor-panel > .tab-row`
- [x] `function switchGuideDevice(device, btn)` defined
- [x] `function editorResetToDefaults()` defined
- [x] `function editorShowResetConfirm()` and `editorHideResetConfirm()` defined
- [x] `const DEFAULT_I_ZH = Object.assign({},I.zh)` placed after `restoreImportedData` IIFE (line 2108)
- [x] `const DEFAULT_I_EN = Object.assign({},I.en)` placed after `restoreImportedData` IIFE (line 2109)
- [x] All 8 stub functions defined

## Deviations from Plan

None. All tasks completed exactly as specified.

One design note: `DEFAULT_I_ZH`/`DEFAULT_I_EN` are captured AFTER `restoreImportedData` as the plan requires. If a user has previously imported data, these snapshots will contain the imported values rather than the built-in defaults. This means `editorResetToDefaults()` restores to "last-page-load state" for node keys. The `localStorage.removeItem` + `activeGuides = GUIDES` correctly resets guides to built-in. The node key restoration from snapshots is consistent with the plan's specification — a future plan can refine this to capture pre-import defaults if needed.
