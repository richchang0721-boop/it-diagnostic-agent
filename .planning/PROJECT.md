# IT Diagnostic Agent — Decision Tree Editor Mode

## What This Is

A browser-based IT diagnostic tool (single `index.html`) that guides IT staff through structured troubleshooting via a guided step-by-step diagnosis wizard and an AI chat interface. The project is adding a **Decision Tree Editor Mode** so non-developer IT staff can add and edit all diagnostic content (guided steps and static tree node cards) without touching HTML or JavaScript.

The audience is IT staff at an organization who currently rely on developers to update diagnostic content — the editor removes that dependency.

## Core Value

Non-developer IT staff can update all diagnostic content (guided steps and tree node cards, both zh and en) without touching code, and export the result as a versioned JSON file.

## Requirements

### Validated

- ✓ Guided deep diagnosis wizard (GUIDES step trees for server, network, printer) — existing
- ✓ AI chat with 4 LLM providers (Claude, Gemini, OpenAI, Ollama) — existing
- ✓ Bilingual UI (zh/en) with full string coverage via i18n engine — existing
- ✓ Dark/light theme toggle — existing
- ✓ Runbook mode — existing
- ✓ Static clickable tree node cards in sidebar — existing
- ✓ Provider settings and chat history persisted to localStorage — existing

### Active

- [ ] **EXPORT-01** — Serialize all GUIDES step data into a downloadable JSON file with a `version` field
- [ ] **EXPORT-02** — Serialize all static tree-section node card content into the same JSON export
- [ ] **IMPORT-01** — Read an uploaded JSON file and validate its version and structure
- [ ] **IMPORT-02** — Dynamically render the decision tree and GUIDES from imported data, replacing hardcoded content
- [ ] **IMPORT-03** — Show a clear error message on import failure; never break existing UI
- [ ] **EDITOR-01** — Form-based UI to add/edit GUIDES steps (both zh and en fields)
- [ ] **EDITOR-02** — Form-based UI to add/edit static tree node cards (both zh and en fields)
- [ ] **EDITOR-03** — Live preview of edits before saving
- [ ] **EDITOR-04** — Save editor state to localStorage
- [ ] **EDITOR-05** — Export editor state as a versioned JSON file (same format as EXPORT-01/02)

### Out of Scope

- Backend or server-side component — constraint: pure static HTML, no build step
- External JS/CSS libraries — constraint: zero new dependencies
- Automated test suite — none exists; manual verification only
- Real-time collaboration or multi-user editing — deferred; this is single-user local tooling
- Version history / diff / merge — deferred; v1 only needs a version field in the JSON

## Context

The existing codebase is a single-file application (`index.html`, ~1864 lines). All HTML, CSS, and JavaScript live in one file with no build system. The diagnostic content to be made editable is:

1. **GUIDES** — a JS object at `index.html:1398–1657` containing three step trees (server, network, printer). Each step has `zh`/`en` content, `tech` details, and `yes`/`no` outcome routing.
2. **Tree-section HTML** — static markup at `index.html:449–643` rendering clickable node cards. Currently rendered by `applyLang()` via the i18n engine; text content lives in the `I` (i18n data) object at lines 827–965.

The business trigger for this feature: the manager asked "will every IT person be able to modify this in the future?" — the editor directly answers that.

## Constraints

- **Tech stack**: Pure vanilla HTML/CSS/JS — no React, Vue, or any framework; no npm; no build step
- **Single file**: All new code goes into `index.html` alongside existing code
- **Backward compatibility**: All existing features (diagnosis flow, AI chat, guided deep diagnosis, theme toggle, bilingual toggle, Runbook mode) must continue to work after every phase
- **No tests**: No automated test suite exists — extra care required to avoid regressions; each phase must be manually verified before advancing
- **Phase gate**: Implement and verify Phase 1 completely before starting Phase 2; Phase 2 before Phase 3

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Export both GUIDES and tree-section nodes in Phase 1 | Phase 3 editor scope is both data types; exporting both now validates the full JSON schema early | — Pending |
| Phase-gated delivery (1 → 2 → 3) | Smallest unit first to validate approach; each phase is independently useful | — Pending |
| Single JSON format with `version` field | Enables future format migrations and import validation | — Pending |
| Keep pure static HTML, no new dependencies | Matches existing deployment model; works on any static host or `file://` | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-15 after initialization*
