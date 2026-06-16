---
phase: 03-form-based-editor-ui
plan: 03
status: complete
completed: 2026-06-16
---

# Plan 03-03 Summary: Node Cards Editor — Card Group Schema, Two-Column Form, Array Key Persistence

## What Was Done

### Task 1: serializeNodes() extended + EDITOR_CARD_GROUPS defined + renderEditorCardForm() implemented

**serializeNodes() — array key extension** (~line 2115):
- Added a second pass in `serializeNodes()` using a new `arrayKeys` constant (44 keys) alongside the existing 37 string keys
- Array keys include: `nIpSteps`, `nDnsSteps`, `nWifiSteps`, `nIspSteps`, `cctvG1/S1–G3/S3`, `hwSG1/SS1–2`, `hwNG1/NS1–2`, `hwPG1/PS1–2`, `hwCommon`, `swAdG1/S1–G3/S3`, `swSqlG1/S1–G2/S2`, `swExG1/S1–G2/S2`, `swOfficeG1/S1–G2/S2`, `swOlG1/S1–G2/S2`, `swResolveSep`
- `buildExportData()` now captures all these keys in the exported JSON

**applyImportData() extended** (~line 2199):
- `nodeKeys` list extended with all 44 array-type keys
- Array values restore correctly from localStorage on import

**restoreImportedData() IIFE extended** (~line 2494):
- Same `nodeKeys` extension applied to the page-load restore path
- Array-type node card values (step lists, group labels) now round-trip correctly through localStorage

**Global state** (line 1140):
- Added `let editorCardKey = 'nIp';` after `pendingDeleteStepIdx`

**EDITOR_CARD_GROUPS constant** (line 1357):
- Defined `const EDITOR_CARD_GROUPS` with 3 sections: Network (5 cards), Hardware (6 cards), Software (8 cards)
- Each card entry: `{ key, label, stringKeys[], arrayKeys[] }`
- Covers all 37 string keys from `serializeNodes()` plus all array-typed step-list keys

**renderEditorCardForm()** (line 1394):
- Replaced empty stub with full two-column layout rendered into `#editor-card-form`
- Left panel (35% width): iterates EDITOR_CARD_GROUPS, renders uppercase section headers + clickable card rows (highlighted row for `editorCardKey`)
- Right panel (65% width): renders fields for the selected card — `<input type=text>` for each `stringKey`, `<textarea rows=3>` for each `arrayKey`
- Both zh and en fields shown for every key (stacked, labeled)
- Input `oninput` wires: `editorUpdateCardField(key, lang, value)` for string keys; `editorUpdateCardSteps(key, lang, value)` for array keys
- Apostrophes in values escaped with `.replace(/'/g, '&#39;')` in attribute strings
- Array values rendered as `arr.join('\n')` in textarea content

**editorSelectCard(key, btn)** (line 1467):
- Sets `editorCardKey = key`, calls `renderEditorCardForm()` to rebuild both panels

### Task 2: editorUpdateCardField(), editorUpdateCardSteps(), live update

**editorUpdateCardField(key, lang, value)** (line 1472):
- `I[lang][key] = value`
- Calls `applyLang()` (live preview — DOM elements like `#n-ip-title` update immediately)
- Calls `applyImportData(buildExportData())` (persist to localStorage)
- Does NOT call `renderEditorCardForm()` (prevents cursor-jump on input)

**editorUpdateCardSteps(key, lang, rawText)** (line 1478):
- Splits on `'\n'`, filters empty strings: `rawText.split('\n').filter(s => s !== '')`
- `I[lang][key] = arr`
- Calls `applyLang()` then `applyImportData(buildExportData())`
- Does NOT call `renderEditorCardForm()` (prevents cursor-jump in textarea)

**editorResetToDefaults() updated** (line 1318):
- Extended `nodeKeys` list to include all 44 array-type keys
- Now also calls `renderEditorCardForm()` after reset, so the card form reflects restored default values

**switchEditorTab() updated** (line 1292):
- Now calls `renderEditorCardForm()` when `tabId === 'cards'`, so the form is populated on first tab switch

## Key Line Numbers (post-edit)

| Addition | Approx Line |
|----------|-------------|
| `let editorCardKey = 'nIp'` (global state) | 1140 |
| `switchEditorTab()` cards trigger | 1299 |
| `editorResetToDefaults()` array keys + `renderEditorCardForm()` call | 1318 |
| `const EDITOR_CARD_GROUPS` | 1357 |
| `function renderEditorCardForm()` (full implementation) | 1394 |
| `function editorSelectCard(key, btn)` | 1467 |
| `function editorUpdateCardField(key, lang, value)` | 1472 |
| `function editorUpdateCardSteps(key, lang, rawText)` | 1478 |
| `serializeNodes()` arrayKeys extension | 2115 |
| `applyImportData()` arrayKeys extension | 2199 |
| `restoreImportedData()` arrayKeys extension | 2494 |

## Acceptance Criteria Verification

- [x] `serializeNodes()` captures both stringKeys (37) and arrayKeys (nIpSteps, nDnsSteps, cctvS1 etc.)
- [x] `const EDITOR_CARD_GROUPS` defined with 3 sections (Network, Hardware, Software)
- [x] `let editorCardKey = 'nIp'` in global state block
- [x] `function renderEditorCardForm()` has full body (not empty stub)
- [x] `function editorSelectCard(key, btn)` defined
- [x] `function editorUpdateCardField(key, lang, value)` assigns `I[lang][key]=value`, calls `applyLang()`, calls `applyImportData(buildExportData())`
- [x] `function editorUpdateCardSteps(key, lang, rawText)` splits on `'\n'`, assigns array, calls `applyLang()`, calls `applyImportData(buildExportData())`
- [x] `applyImportData()` nodeKeys list includes nIpSteps, nDnsSteps, nWifiSteps and all other array keys
- [x] `restoreImportedData` IIFE nodeKeys list includes all array keys
- [x] `editorResetToDefaults()` calls `renderEditorCardForm()` after reset
- [x] Neither `editorUpdateCardField` nor `editorUpdateCardSteps` calls `renderEditorCardForm()` (no cursor-jump)

## Deviations from Plan

- `hwCommon` and `swResolveSep` are strings in `I.zh`/`I.en`, but the plan lists them in the `arrayKeys` list for `serializeNodes()`. They were included in `serializeNodes()` arrayKeys pass and in all restore paths. They do NOT appear as textarea fields in any card's `arrayKeys` in `EDITOR_CARD_GROUPS` (correct — they are separator labels, not editable step lists).
- Used `var` instead of `let`/`const` for inner loop variables in `renderEditorCardForm()` to avoid potential redeclaration issues in older browsers (no functional difference; matches the inline-styles-only constraint spirit).
