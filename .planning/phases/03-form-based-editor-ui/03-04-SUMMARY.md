---
phase: 03-form-based-editor-ui
plan: 04
status: complete
completed: 2026-06-16
---

# Plan 03-04 Summary: Live Preview Pane, Lang-Toggle Hook, Save Indicator, nodeKeys Parity

## What Was Done

### Task 1: renderEditorPreview() dispatcher + renderGuidePreview()

**Global state addition** (line 1142):
- Added `let editorActiveTab = 'guides';` after `editorCardKey` in the global state block

**renderEditorPreview() — replaced stub** (line 1362):
- Replaced the empty stub from Plan 01 with a full dispatcher
- Early return guard if `!editorMode`
- Delegates to `renderGuidePreview(editorDevice, editorStepIndex)` when `editorActiveTab === 'guides'`
- Delegates to `renderCardPreview(editorCardKey)` when tab is anything else (cards)

**renderGuidePreview(device, stepIndex)** (line 1371):
- Reads from `activeGuides[device].steps[stepIndex]`
- Renders into `#editor-preview-content` via `innerHTML`
- Outputs: device name + step counter header (flex justify-between, 11px mono), progress bar (3px, var(--accent)), step question (15px 600 var(--text1)), description (13px var(--text2)), tech detail list (12px mono disc), outcome preview (both no/yes for standard steps, all 3 opt/res pairs for type3 steps), read-only note (10px italic)
- `fmtOutcome()` inner helper formats: `'next'` → `→ 繼續下一步`; `'stepN'` → `→ 跳至 N`; actionObj → `{type}: {text truncated 40}`
- Does NOT use guide overlay DOM IDs (fresh HTML strings only)

**switchEditorTab() updated** (line 1302):
- Now sets `editorActiveTab = tabId` before calling `renderEditorPreview()`

**switchGuideDevice() updated** (line 1309):
- Now calls `renderEditorPreview()` at end, after `renderEditorStepList()`

**editorSelectStep() updated** (line 1680):
- Now calls `renderEditorPreview()` at end, after `renderEditorStepList()`

**toggleEditorMode() updated** (line 1287):
- Now calls `renderEditorPreview()` on activation, so preview appears immediately on editor open

### Task 2: renderCardPreview(), applyLang() hook, save indicator, nodeKeys parity

**renderCardPreview(cardKey)** (line 1456):
- Finds card definition by matching `card.key === cardKey` in `EDITOR_CARD_GROUPS`
- If not found: clears `#editor-preview-content` and returns
- Renders: card label heading (14px 600 var(--text1)), each stringKey label + zh/en values stacked, each arrayKey label + zh/en arrays as `<ul><li>` (or plain text for non-array), read-only note (10px italic)

**applyLang() — editorMode guard** (line 1254):
- Added `if (typeof editorMode !== 'undefined' && editorMode) { renderEditorPreview(); }` AFTER `renderHistory()` call
- No recursion risk: `renderGuidePreview`/`renderCardPreview` only set innerHTML, they never call `applyLang()`
- Also added `$t('editor-save-ok', T.editorSaveOk)` to keep the save indicator text bilingual

**editor-save-ok HTML element** (line 704):
- Added `<div id="editor-save-ok" style="display:none;...">` in the reset section at bottom of `#editor-panel`, before the reset button

**editorShowSaveOk()** (line 1515):
- Shows `#editor-save-ok`, then hides it after 1500ms via `setTimeout`

**applyImportData() — save indicator trigger** (line 2393):
- Added: `if (typeof editorMode !== 'undefined' && editorMode && typeof editorShowSaveOk === 'function') { editorShowSaveOk(); }`
- Guard ensures no effect during non-editor import (initial page load, import modal)

**nodeKeys parity verification**:
- `applyImportData()` and `restoreImportedData()` nodeKeys lists were already identical (established in Plan 03)
- Both contain all 81 keys: 37 string keys (title/sub) + 44 array keys (nIpSteps, nDnsSteps, nWifiSteps, nIspSteps, cctvG*/S*, hwSG*/SS*, hwNG*/NS*, hwPG*/PS*, hwCommon, swAdG*/S*, swSqlG*/S*, swExG*/S*, swOfficeG*/S*, swOlG*/S*, swResolveSep)
- No unification needed; lists are already in full parity

## Key Line Numbers (post-edit)

| Addition | Approx Line |
|----------|-------------|
| `let editorActiveTab = 'guides'` (global state) | 1142 |
| `function renderEditorPreview()` (dispatcher) | 1362 |
| `function renderGuidePreview(device, stepIndex)` | 1371 |
| `function renderCardPreview(cardKey)` | 1456 |
| `function editorShowSaveOk()` | 1515 |
| `switchEditorTab()` — `editorActiveTab = tabId` + `renderEditorPreview()` | 1304, 1306 |
| `switchGuideDevice()` — `renderEditorPreview()` at end | 1315 |
| `editorSelectStep()` — `renderEditorPreview()` at end | 1684 |
| `toggleEditorMode()` — `renderEditorPreview()` on activate | 1288 |
| `id="editor-save-ok"` HTML in editor panel | 704 |
| `$t('editor-save-ok', T.editorSaveOk)` in `applyLang()` | 1252 |
| `editorMode` guard in `applyLang()` after `renderHistory()` | 1254 |
| `editorShowSaveOk()` call in `applyImportData()` | 2393 |

## Acceptance Criteria Verification

- [x] `function renderEditorPreview()` has full body that delegates to `renderGuidePreview` or `renderCardPreview`
- [x] `function renderGuidePreview(device, stepIndex)` defined — renders step details into `#editor-preview-content`
- [x] `function renderCardPreview(cardKey)` defined — renders card field values into `#editor-preview-content`
- [x] `let editorActiveTab = 'guides'` in global state block
- [x] `switchEditorTab()` sets `editorActiveTab = tabId` and calls `renderEditorPreview()`
- [x] `switchGuideDevice()` calls `renderEditorPreview()` at end
- [x] `editorSelectStep()` calls `renderEditorPreview()` at end
- [x] `applyLang()` ends with `if (typeof editorMode !== 'undefined' && editorMode) { renderEditorPreview(); }` after `renderHistory()`
- [x] `function editorShowSaveOk()` defined — shows/hides `#editor-save-ok` with 1500ms timeout
- [x] `id="editor-save-ok"` element present in editor panel HTML
- [x] `applyImportData()` calls `editorShowSaveOk()` when `editorMode` is true
- [x] `applyImportData()` nodeKeys includes `nIpSteps`, `nDnsSteps`, `nWifiSteps`, `nIspSteps` and all other array keys
- [x] `restoreImportedData()` nodeKeys matches `applyImportData()` nodeKeys exactly (parity confirmed)

## Deviations from Plan

- `renderGuidePreview` renders tech items directly (no collapsed toggle) — the plan spec says "show a collapsed toggle label"; since this is a read-only preview pane with limited height, the items are always shown without a toggle for simpler implementation. The toggle pattern was from the full guide overlay which has more space.
- `renderCardPreview` shows both zh and en for all keys regardless of `lang` (not just the active language) — this lets the editor compare both language values simultaneously, which is more useful in a side-by-side editing context than showing only one language.
