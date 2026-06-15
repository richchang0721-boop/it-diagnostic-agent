# Requirements — IT Diagnostic Agent: Decision Tree Editor Mode

**Project:** IT Diagnostic Agent — Decision Tree Editor Mode
**Version:** v1.0
**Status:** Active

---

## v1 Requirements

### Phase 1 — JSON Export

- [ ] **EXPORT-01**: User can trigger a "Export JSON" action that downloads a JSON file containing all GUIDES step tree data (server, network, printer — both zh and en fields, tech details, and outcome routing)
- [ ] **EXPORT-02**: The same JSON export includes all static tree-section node card content (both zh and en), structured for re-import
- [ ] **EXPORT-03**: The exported JSON includes a `version` field (e.g., `"version": 1`) for future compatibility checking

### Phase 2 — JSON Import

- [ ] **IMPORT-01**: User can upload a JSON file; the app validates its `version` field and structural integrity before applying it
- [ ] **IMPORT-02**: On successful import, the decision tree nodes and GUIDES steps render from the imported data instead of the hardcoded values
- [ ] **IMPORT-03**: On import failure (bad JSON, wrong version, missing required fields), a clear error message is shown and all existing functionality remains intact

### Phase 3 — Form-based Editor UI

- [ ] **EDITOR-01**: User can add or edit GUIDES steps via a form with separate zh and en text fields (step text, tech details, yes/no outcome routing)
- [ ] **EDITOR-02**: User can add or edit static tree node cards via a form with separate zh and en fields (label, description, etc.)
- [ ] **EDITOR-03**: Editor shows a live preview of changes before saving
- [ ] **EDITOR-04**: Editor state is saved to `localStorage` so changes survive page refresh
- [ ] **EDITOR-05**: User can export the current editor state as a versioned JSON file (same format as Phase 1 export)

### Non-Regression Requirements (all phases)

- [ ] **COMPAT-01**: All existing diagnosis flows, AI chat, guided deep diagnosis, theme toggle, bilingual toggle, and Runbook mode continue to work after every phase
- [ ] **COMPAT-02**: No new external dependencies are introduced; all code stays in `index.html`

---

## v2 / Deferred

- Version history / diff / merge of exported JSON files
- Multi-user or real-time collaboration
- Backend or server-side persistence

---

## Out of Scope

- Backend or server-side component — pure static HTML constraint
- External JS/CSS libraries — zero new dependencies constraint
- Automated test suite — none exists; manual verification only
- Version history / diff / merge — v1 only needs a version field in the JSON

---

## Traceability

| REQ-ID | Phase | ROADMAP Phase |
|--------|-------|---------------|
| EXPORT-01 | Phase 1 | Phase 1 |
| EXPORT-02 | Phase 1 | Phase 1 |
| EXPORT-03 | Phase 1 | Phase 1 |
| IMPORT-01 | Phase 2 | Phase 2 |
| IMPORT-02 | Phase 2 | Phase 2 |
| IMPORT-03 | Phase 2 | Phase 2 |
| EDITOR-01 | Phase 3 | Phase 3 |
| EDITOR-02 | Phase 3 | Phase 3 |
| EDITOR-03 | Phase 3 | Phase 3 |
| EDITOR-04 | Phase 3 | Phase 3 |
| EDITOR-05 | Phase 3 | Phase 3 |
| COMPAT-01 | All | All phases |
| COMPAT-02 | All | All phases |
