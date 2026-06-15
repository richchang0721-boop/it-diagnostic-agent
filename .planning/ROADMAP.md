# Roadmap — IT Diagnostic Agent: Decision Tree Editor Mode

**Milestone:** v1.0 — Decision Tree Editor Mode
**Phases:** 3 | **Requirements:** 13 | **Mode:** Vertical MVP

---

## Phase Overview

| # | Phase | Goal | Requirements | Plans |
|---|-------|------|--------------|-------|
| 1 | JSON Export | Non-developer can download all diagnostic content as a versioned JSON file | EXPORT-01, EXPORT-02, EXPORT-03, COMPAT-01, COMPAT-02 | 4 |
| 2 | JSON Import | Non-developer can upload a JSON file to replace diagnostic content, with error safety | IMPORT-01, IMPORT-02, IMPORT-03, COMPAT-01 | 4 |
| 3 | Form-based Editor UI | Non-developer can edit all diagnostic content via a form, with live preview and persistence | EDITOR-01, EDITOR-02, EDITOR-03, EDITOR-04, EDITOR-05, COMPAT-01 | 5 |

---

## Phase Details

### Phase 1: JSON Export
**Goal:** Non-developer can download all diagnostic content as a versioned JSON file
**Mode:** mvp
**Requirements:** EXPORT-01, EXPORT-02, EXPORT-03, COMPAT-01, COMPAT-02
**Success Criteria:**
1. Clicking "Export JSON" downloads a `.json` file to the user's machine
2. The downloaded file contains all three GUIDES trees (server, network, printer) with both zh and en strings intact
3. The downloaded file contains all static tree-section node card content in both languages
4. The file has a top-level `"version"` field
5. All existing features (AI chat, guided diagnosis, theme, language, Runbook) work without regression

**Plans:**
1. **Design JSON schema** — define the full export schema covering GUIDES steps and tree-section node cards, with version field
2. **Implement GUIDES serializer** — write JS function to serialize the GUIDES object into the schema
3. **Implement tree-section serializer + Export button** — serialize tree-section i18n content, add export trigger to UI
4. **Regression check** — manual verification that all existing features are unaffected

---

### Phase 2: JSON Import
**Goal:** Non-developer can upload a JSON file to replace diagnostic content, with error safety
**Mode:** mvp
**Requirements:** IMPORT-01, IMPORT-02, IMPORT-03, COMPAT-01
**Success Criteria:**
1. Clicking "Import JSON" opens a file picker
2. A valid JSON file (correct version, required fields present) replaces diagnostic content visibly in the UI
3. An invalid file (bad JSON, wrong version, missing fields) shows a clear error message
4. After any import failure, all existing functionality remains intact
5. Imported content persists across page refresh (stored in localStorage)

**Plans:**
1. **Implement import file picker + validator** — file input, JSON parse, version and structure validation, error display
2. **Implement GUIDES renderer from data** — refactor guide rendering to accept a data object instead of hardcoded GUIDES constant
3. **Implement tree-section renderer from data** — refactor tree-section rendering to accept imported data
4. **Regression + error-path check** — manual verification of success path, each error path, and all existing features

---

### Phase 3: Form-based Editor UI
**Goal:** Non-developer can edit all diagnostic content via a form, with live preview and persistence
**Mode:** mvp
**Requirements:** EDITOR-01, EDITOR-02, EDITOR-03, EDITOR-04, EDITOR-05, COMPAT-01
**Success Criteria:**
1. An "Editor" mode is accessible from the main UI (e.g., a toggle or tab)
2. User can add, edit, and delete GUIDES steps with zh and en fields and outcome routing
3. User can add, edit, and delete tree node cards with zh and en fields
4. Changes appear in a live preview panel without requiring a save action
5. Saving to localStorage persists editor state across page refresh
6. "Export JSON" in editor mode downloads the current editor state as a versioned JSON file

**Plans:**
1. **Editor panel scaffold** — add editor mode toggle, panel layout, navigation between GUIDES and tree-section editing
2. **GUIDES step editor forms** — add/edit/delete step forms with zh + en fields and yes/no outcome routing
3. **Tree node card editor forms** — add/edit/delete card forms with zh + en fields
4. **Live preview + localStorage persistence** — wire preview panel to editor state; save/load from localStorage
5. **Export from editor + regression check** — reuse Phase 1 export for editor state; full regression verification

---

## Requirement Coverage

| REQ-ID | Description | Phase | Status |
|--------|-------------|-------|--------|
| EXPORT-01 | Export GUIDES step data as JSON | 1 | ○ |
| EXPORT-02 | Export tree-section node cards in JSON | 1 | ○ |
| EXPORT-03 | JSON includes version field | 1 | ○ |
| IMPORT-01 | Upload JSON with validation | 2 | ○ |
| IMPORT-02 | Render from imported data | 2 | ○ |
| IMPORT-03 | Error message on failure, no UI breakage | 2 | ○ |
| EDITOR-01 | Form editor for GUIDES steps (zh + en) | 3 | ○ |
| EDITOR-02 | Form editor for tree node cards (zh + en) | 3 | ○ |
| EDITOR-03 | Live preview | 3 | ○ |
| EDITOR-04 | localStorage persistence | 3 | ○ |
| EDITOR-05 | Export from editor as versioned JSON | 3 | ○ |
| COMPAT-01 | No regression in existing features | All | ○ |
| COMPAT-02 | No new dependencies, stays in index.html | All | ○ |

---

*Roadmap created: 2026-06-15*
