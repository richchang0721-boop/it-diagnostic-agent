# Phase 1: JSON Export - Context

**Gathered:** 2026-06-15
**Status:** Ready for planning

<domain>
## Phase Boundary

Serialize the `GUIDES` step trees and tree-section node card content (titles and descriptions, both zh and en) into a downloadable JSON file. The only UI addition is a new "Data" tab in the existing Settings modal containing an "Export JSON" button. No import logic, no editor forms, no rendering changes.

</domain>

<decisions>
## Implementation Decisions

### Export button placement
- **D-01:** The "Export JSON" trigger lives in a new **"Data" tab** inside the existing Settings modal — alongside the existing provider tabs (Claude, Gemini, OpenAI, Ollama).
- **D-02:** The Data tab follows the existing bilingual pattern — tab label and all strings inside it must be added to both `I.zh` and `I.en` and rendered via `applyLang()`.
- **D-03:** Clicking "Export JSON" downloads immediately — no confirmation dialog. Browser download behavior provides sufficient cancel opportunity.

### Tree-section export scope
- **D-04:** Export only tree-section **node card keys** from the `I` object — card titles and descriptions only. Do **not** export: the entire `I` object, section headers (Hardware / Software / Network), or "Deep Diagnosis" button labels.
- **D-05:** GUIDES step data (`index.html:1398–1657`) is exported in full — both zh and en content, tech details, and yes/no outcome routing. The existing GUIDES schema is the export format.

### Downloaded file naming
- **D-06:** Static filename: `it-diagnostic-data.json`. Same name on every export — predictable and easy to replace.

### JSON structure (planner discretion)
- The JSON top-level must include a `version: 1` field (EXPORT-03).
- Tree-section node cards and GUIDES should be in separate top-level keys (e.g., `"guides"` and `"nodes"`).
- Internal schema design is left to the planner/researcher — the constraint is that Phase 2 must be able to import it and Phase 3 must be able to produce it from the editor.

### Claude's Discretion
- Exact i18n key names for the Data tab strings
- Exact JSON key names for `guides` and `nodes` sections
- How to identify which `I` keys are tree-node-card keys (requires reading `index.html:449–965` to identify the relevant key subset)

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements and roadmap
- `.planning/ROADMAP.md` — Phase 1 goal, success criteria, and 4 planned tasks
- `.planning/REQUIREMENTS.md` — EXPORT-01, EXPORT-02, EXPORT-03, COMPAT-01, COMPAT-02

### Source code (primary data sources)
- `index.html:827–965` — `I` i18n object; tree-section node card keys live here alongside all other UI strings — researcher must identify which keys are tree-card-specific
- `index.html:1398–1657` — `GUIDES` object (server, network, printer step trees); this is the primary GUIDES data to serialize
- `index.html:449–643` — Static tree-section HTML; cross-reference with `I` object to identify which i18n keys map to node cards
- `index.html:681–823` — Settings modal HTML (provider tabs, modal structure); new Data tab is added here
- `index.html:1341–1394` — `openModal()` / `saveProviderSettings()` / `switchModalTab()` — tab switching and modal logic to extend

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `switchModalTab(tab)` — existing function for switching Settings modal tabs; extend to handle `'data'` tab
- `applyLang()` — must be extended to inject new Data tab i18n strings via `$t()` / `$h()`
- `$t(id, v)` / `$h(id, v)` — DOM text injection helpers; use for any new i18n-driven elements

### Established Patterns
- **i18n:** Add new strings to both `I.zh.*` and `I.en.*`; inject in `applyLang()` via `$t()` or `$h()`
- **Settings modal tabs:** Add a `<button onclick="switchModalTab('data')">` tab button and a corresponding `<div id="modal-data" class="modal-tab-content">` panel in the modal HTML
- **localStorage keys:** Use `it_` prefix for any new storage (not needed for Phase 1 export, but convention to know)
- **Download via Blob:** No existing download pattern in the codebase — implement with `URL.createObjectURL(new Blob([json], {type:'application/json'}))` + programmatic `<a>` click
- **Function naming:** Export function should follow existing conventions — e.g., `exportJSON()` (action functions are camelCase)

### Integration Points
- Settings modal at `index.html:681–823` — add Data tab button and panel here
- `switchModalTab()` at `index.html:~1349` — extend to support `'data'` tab
- `applyLang()` — add `$t()` / `$h()` calls for new Data tab strings
- `I.zh` and `I.en` objects — add bilingual strings for tab label and button text

</code_context>

<specifics>
## Specific Ideas

No specific references or "I want it like X" moments from discussion — open to standard approaches within the constraints above.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 1-JSON Export*
*Context gathered: 2026-06-15*
