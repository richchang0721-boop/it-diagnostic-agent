# Phase 2: JSON Import - Context

**Gathered:** 2026-06-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Enable a non-developer to upload a JSON file (exported by Phase 1) that replaces all diagnostic content — GUIDES step trees and tree-section node card text — with a validation gate, inline confirmation before overwrite, clear error feedback, and localStorage persistence across page refresh.

The only new UI surface is additions to the existing Data tab panel (`form-data`). No new modals, no new tabs, no changes to guided diagnosis overlay, AI chat, or any other section.

</domain>

<decisions>
## Implementation Decisions

### Import control placement and layout
- **D-01:** Import button lives in the existing Data tab panel (`id="form-data"`), stacked **vertically below** the Export button. Single-column layout, full-width buttons — matches modal style.
- **D-02:** Import uses a **hidden `<input type="file" accept=".json">`** triggered by a styled button. No visible browser file-chooser field.
- **D-03:** Import button uses **amber warning color** (`background:#d97706;color:#fff;border:1px solid #b45309`) to signal it is a destructive-ish action that overwrites current content. Export button stays teal (`var(--accent)`). Inline styles only, no new CSS classes.

### Import flow
- **D-04:** After the user selects a file, the app **validates first** (JSON parse + version check + required fields). If invalid → show error inline (see D-07). If valid → show inline confirmation (see D-05).
- **D-05:** After valid file is selected, show an **inline confirmation area** in the Data tab: filename + warning text ("This will replace your current diagnostic content") + **Confirm** and **Cancel** buttons. Import is only applied after the user clicks Confirm.
- **D-06:** On Cancel, the confirmation area is dismissed. No data is changed.
- **D-07 (error):** On import failure (bad JSON, wrong version, missing required fields), show a **short, specific error message** inline in the Data tab below the buttons. Examples: "Error: invalid JSON", "Error: version mismatch (expected 1)", "Error: missing required field `guides`". Bilingual (zh/en).
- **D-08 (success):** On successful import (after Confirm), show a brief **success message** inline in the same area. E.g., "匯入成功 / Import successful". Bilingual.
- **D-09 (persistence):** Inline feedback messages (error, success, confirmation) persist **until the user closes the modal**. Clearing logic: on modal close / re-open, reset to blank state.

### Data persistence
- **D-10:** After a confirmed import, the imported JSON is saved to **localStorage** using the `it_` prefix (e.g., `it_import_data`). On page load, if `it_import_data` exists and is valid, the app uses it instead of the hardcoded GUIDES and I object values for node cards.

### i18n
- **D-11:** All new UI strings (Import button label, confirmation warning, Confirm/Cancel button labels, success message, error prefix) are added to both `I.zh` and `I.en` and rendered via `applyLang()` / `$t()`.

### Claude's Discretion
- Exact localStorage key name for persisted import data (suggestion: `it_import_data`)
- Exact i18n key names for new strings
- GUIDES rendering strategy: introduce a module-level `let activeGuides = GUIDES;` variable (or similar) so rendering functions use the mutable source; on successful import, update `activeGuides` to the imported data
- Node card rendering strategy: on successful import, update `I.zh` and `I.en` node-card keys in place, then call `applyLang()` to re-render
- Specific color/border values for the muted Import button style and the confirmation/error/success areas — inline styles only
- Whether to call `applyLang()` or a subset re-render to reflect imported node card text

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements and roadmap
- `.planning/ROADMAP.md` — Phase 2 goal, success criteria, and 4 planned tasks
- `.planning/REQUIREMENTS.md` — IMPORT-01, IMPORT-02, IMPORT-03, COMPAT-01

### Phase 1 context (for JSON schema contract)
- `.planning/phases/01-json-export/01-CONTEXT.md` — D-05 defines GUIDES export shape; D-04 defines node card key list; D-06 defines filename `it-diagnostic-data.json`
- `.planning/phases/01-json-export/01-PLAN-01.md` — schema comment block specification (exact JSON shape the importer must validate against)

### Source code — integration points
- `index.html:820–822` — existing Data tab panel (`id="form-data"`) where all new Import HTML goes
- `index.html:827–965` — `I` object (`I.zh` and `I.en`); node-card keys start after `quickKeys` — new import i18n keys added here
- `index.html:975–997` — localStorage initialization pattern (`it_` prefix) — follow same convention
- `index.html:1004–1074` — `applyLang()` function; new `$t()` calls for Import strings added here
- `index.html:1350–1355` — `switchModalTab()` — relevant for clearing import feedback when tab changes
- `index.html:1380–1401` — `openModal()` / modal close logic — relevant for resetting feedback state on modal open/close
- `index.html:1423–1484` — `buildExportData()`, `serializeGuides()`, `serializeNodes()`, `exportJSON()` — export side; import must accept the exact JSON shape these produce
- `index.html:1486–1760` — `const GUIDES` — the guide trees that import replaces; needs a mutable wrapper (`let activeGuides`)
- `index.html:1805–1880` — `renderGuideStep()`, `guideAnswer()`, `handleOpt()` — reference `GUIDES[device]` directly; must be updated to use `activeGuides[device]`

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `switchModalTab(tab, btn)` at ~line 1350 — extend to reset import feedback area when user switches away from Data tab
- `applyLang()` at ~line 1004 — extend with `$t()` calls for all new Import string elements
- `$t(id, v)` / `$h(id, v)` — DOM text injection helpers for all new bilingual strings
- `openModal()` at ~line 1373 — extend to reset import feedback state when modal opens

### Established Patterns
- **i18n:** Add new strings to both `I.zh.*` and `I.en.*`; inject in `applyLang()` via `$t()` or `$h()`
- **localStorage:** `it_` prefix for all keys; initialize at page load time (lines 975–997)
- **Modal panels:** Use `id="form-{tab}"` pattern; `switchModalTab` shows/hides via display property
- **Inline styles only:** No new CSS classes — all new element styling via inline `style=""` attributes
- **File input pattern (new):** Hidden `<input type="file" accept=".json" id="import-file-input">` triggered by `document.getElementById('import-file-input').click()` from the Import button's onclick

### Integration Points
- `form-data` panel (`index.html:820`) — all new Import HTML goes here: Import button, hidden file input, confirmation area, feedback message area
- `I.zh` / `I.en` at ~line 901/971 — add Import UI string keys after existing `exportBtn` key
- `applyLang()` at ~line 1072 — add `$t()` calls for new element IDs
- `const GUIDES` at ~line 1486 — introduce a mutable `let activeGuides` reference that rendering functions use; `activeGuides` starts as GUIDES, updated on successful import
- `renderGuideStep()`, `guideAnswer()`, `handleOpt()` at ~lines 1805/1869/1762 — update to reference `activeGuides` instead of `GUIDES` directly

</code_context>

<specifics>
## Specific Ideas

- The inline confirmation area should show: **filename** (from `file.name`) + **warning text** ("將更換現有診斷資料 / This will replace your current diagnostic content") + two buttons: **Confirm** (`id="btn-import-confirm"`) and **Cancel** (`id="btn-import-cancel"`).
- Import flow state machine: `idle → file-selected → confirming → success | error → idle (on modal close)`
- On page load, check `localStorage.getItem('it_import_data')` — if present and parseable, apply it before `applyLang()` runs so the UI reflects imported data from the first render.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 02-json-import*
*Context gathered: 2026-06-16*
