---
phase: 03-form-based-editor-ui
plan: 02
status: complete
completed: 2026-06-16
---

# Plan 03-02 Summary: GUIDES Step Editor — List, Form, Mutations

## What Was Done

### Task 1: serializeGuides() fix + renderEditorStepList()

- **serializeGuides() fixed** (~line 1954): Changed `Object.keys(GUIDES)` to `Object.keys(activeGuides)` so that editor mutations to `activeGuides` are captured by `buildExportData()` and round-trip correctly through `applyImportData()`.

- **renderEditorStepList()** (line 1343): Full implementation renders a numbered list of step rows into `#editor-step-list`. Each row shows:
  - Step label (S1, S2…) + first 30 chars of step question (respects global `lang`)
  - ▲/▼ reorder buttons (disabled/dimmed at list ends) with `event.stopPropagation()`
  - Delete button (✕) in danger red
  - ⚙ type3 badge for three-choice steps
  - Highlighted row (bg3 + accent left border) for the currently selected step
  - Calls `renderEditorStepForm(editorStepIndex)` after building the list

- **editorSelectStep(idx)** (line 1373): Sets `editorStepIndex = idx`, calls `renderEditorStepList()`.

- **editorMoveStep(direction)** (line 1378): Swaps `steps[editorStepIndex]` with `steps[newIdx]`, updates `editorStepIndex`, calls `applyImportData(buildExportData())` then `renderEditorStepList()`.

### Task 2: renderEditorStepForm() + all mutation helpers

- **renderEditorStepForm(idx)** (line 1390): Full form renderer into `#editor-step-form`:
  - type3 steps: shows a read-only notice in both zh+en
  - Standard steps: builds groups for zh/en question (input), zh/en description (textarea rows=2), zh/en tech detail (textarea rows=4, one item per line), and No/Yes outcome routing
  - `outcomeHtml(dir)` inner helper builds a `<select>` with 5 options (next/action/resolved/escalate/stepN) plus conditional text fields (for action/resolved/escalate) or a number input (for stepN)
  - Outcome select is pre-populated to the current value by detecting whether step[dir] is `'next'`, a `'stepN'` string, or an actionObj

- **editorUpdateStepField(fieldLang, field, value)** (line 1500): Mutates `activeGuides[editorDevice].steps[editorStepIndex][fieldLang][field]`, persists, then rebuilds only `#editor-step-list` HTML (not the form) to avoid textarea/input cursor-jump.

- **editorUpdateTech(langKey, rawText)** (line 1532): Splits rawText on `'\n'`, filters empty lines, assigns to `tech[langKey]`, persists.

- **editorUpdateOutcomeType(dir, type)** (line 1538): Mutates `step[dir]` to `'next'`, `'step1'`, or `{type, zh:'', en:''}`, then re-renders the form via `renderEditorStepForm(editorStepIndex)`.

- **editorUpdateOutcomeText(dir, langKey, value)** (line 1547): Updates `step[dir][langKey]` if it's an object, persists.

- **editorUpdateOutcomeStep(dir, value)** (line 1555): Parses integer, sets `step[dir] = 'step' + n`, persists.

- **editorAddStep()** (line 1561): Appends a new blank step `{zh:{q:'新步驟',desc:''}, en:{q:'New Step',desc:''}, tech:{zh:[],en:[]}, no:'next', yes:{type:'resolved',zh:'',en:''}}`, sets `editorStepIndex` to the new last index, persists, re-renders list.

- **editorShowDeleteStep(idx)** (line 1575): Sets `pendingDeleteStepIdx = idx`, shows `#editor-step-delete-confirm`.

- **editorConfirmDeleteStep()** (line 1580): Guards on `pendingDeleteStepIdx >= 0`, splices the step, clamps `editorStepIndex`, resets pending index, hides confirm dialog, persists, re-renders list.

- **editorCancelDeleteStep()** (line 1591): Resets `pendingDeleteStepIdx = -1`, hides confirm dialog.

- **`let pendingDeleteStepIdx = -1`** added to global state block (line 1139) after `editorStepIndex`.

## Key Line Numbers (post-edit)

| Addition | Approx Line |
|----------|-------------|
| `let pendingDeleteStepIdx = -1` (global state) | 1139 |
| `serializeGuides()` iterates `activeGuides` | 1954 |
| `renderEditorStepList()` | 1343 |
| `editorSelectStep(idx)` | 1373 |
| `editorMoveStep(direction)` | 1378 |
| `renderEditorStepForm(idx)` | 1390 |
| `editorUpdateStepField(fieldLang, field, value)` | 1500 |
| `editorUpdateTech(langKey, rawText)` | 1532 |
| `editorUpdateOutcomeType(dir, type)` | 1538 |
| `editorUpdateOutcomeText(dir, langKey, value)` | 1547 |
| `editorUpdateOutcomeStep(dir, value)` | 1555 |
| `editorAddStep()` | 1561 |
| `editorShowDeleteStep(idx)` | 1575 |
| `editorConfirmDeleteStep()` | 1580 |
| `editorCancelDeleteStep()` | 1591 |

## Acceptance Criteria Verification

All acceptance criteria verified by code inspection:

- [x] `serializeGuides()` iterates `Object.keys(activeGuides)` not `Object.keys(GUIDES)`
- [x] `function renderEditorStepList()` has full body (not empty stub)
- [x] `function editorSelectStep(idx)` defined
- [x] `function editorMoveStep(direction)` swaps steps and calls `applyImportData(buildExportData())`
- [x] `function renderEditorStepForm(idx)` has full body (not empty stub)
- [x] `function editorUpdateStepField(fieldLang, field, value)` defined — updates field, calls persist, refreshes list only
- [x] `function editorUpdateTech(langKey, rawText)` defined — splits on `'\n'`
- [x] `function editorUpdateOutcomeType(dir, type)` defined — re-renders form via `renderEditorStepForm`
- [x] `function editorUpdateOutcomeText(dir, langKey, value)` defined
- [x] `function editorUpdateOutcomeStep(dir, value)` defined
- [x] `function editorAddStep()` defined — appends new step to `activeGuides[editorDevice].steps`
- [x] `function editorConfirmDeleteStep()` defined — calls `splice` on steps array
- [x] `function editorCancelDeleteStep()` defined
- [x] `function editorShowDeleteStep(idx)` defined
- [x] `let pendingDeleteStepIdx = -1` in global state block after `editorStepIndex`

## Deviations from Plan

- `editorUpdateStepField` parameter renamed from `lang` to `fieldLang` to avoid shadowing the global `lang` variable (prevents subtle bugs when the list-refresh code reads `lang` for display language).
- Redundant intermediate variables (`noDesc`, `noDescEn`) in `renderEditorStepForm` removed.
- Outcome textarea content uses `&amp;`/`&lt;`/`&gt;` escaping (not just `&quot;`) for correct HTML content rendering when step text contains special characters.
