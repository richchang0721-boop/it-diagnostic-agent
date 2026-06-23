# Requirements — IT Diagnostic Agent: Decision Tree Editor Mode

**Project:** IT Diagnostic Agent — Decision Tree Editor Mode
**Version:** v1.0
**Status:** Active

---

## v1 Requirements

### Phase 1 — JSON Export

- [x] **EXPORT-01**: User can trigger a "Export JSON" action that downloads a JSON file containing all GUIDES step tree data (server, network, printer — both zh and en fields, tech details, and outcome routing)
- [x] **EXPORT-02**: The same JSON export includes all tree-section node card content (both zh and en), structured for re-import
- [x] **EXPORT-03**: The exported JSON includes a `version` field for compatibility checking

### Phase 2 — JSON Import

- [x] **IMPORT-01**: User can upload a JSON file; the app validates its `version` field and structural integrity before applying it
- [x] **IMPORT-02**: On successful import, the decision tree nodes and GUIDES steps render from the imported data instead of the hardcoded values
- [x] **IMPORT-03**: On import failure (bad JSON, wrong version, missing required fields), a clear error message is shown and all existing functionality remains intact

### Phase 3 — Form-based Editor UI

- [x] **EDITOR-01**: User can add or edit GUIDES steps via a form with separate zh and en text fields (step text, tech details, yes/no outcome routing)
- [x] **EDITOR-02**: User can add or edit tree node cards via a form with separate zh and en fields (label, description, etc.)
- [x] **EDITOR-03**: Editor shows a live preview of changes before saving
- [x] **EDITOR-04**: Editor state is saved to `localStorage` so changes survive page refresh
- [x] **EDITOR-05**: User can export the current editor state as a versioned JSON file

### Post-v1 — Dynamic Decision Tree

- [x] **TREE-01**: User can add and delete decision-tree nodes
- [x] **TREE-02**: User can reorder nodes within Network, Hardware, and Software sections
- [x] **TREE-03**: User can create and delete directed connections between nodes
- [x] **TREE-04**: Connections support separate zh/en labels and navigation to the target node
- [x] **TREE-05**: JSON version 2 persists dynamic nodes and edges while version 1 imports remain compatible

### Post-v1 — Dynamic GUIDES Books

- [x] **GUIDE-01**: User can add, delete, and rename GUIDES Books
- [x] **GUIDE-02**: Each Book supports separate zh/en titles and device labels
- [x] **GUIDE-03**: Any decision-tree node can link to any GUIDES Book
- [x] **GUIDE-04**: Deleting a Book reports and clears decision-tree node references
- [x] **GUIDE-05**: Dynamic Books and their steps persist through JSON and localStorage

### Non-Regression Requirements (all phases)

- [x] **COMPAT-01**: All existing diagnosis flows, AI chat, guided deep diagnosis, theme toggle, bilingual toggle, and Runbook mode continue to work after every phase
- [x] **COMPAT-02**: No new external dependencies are introduced; all code stays in `index.html`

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
