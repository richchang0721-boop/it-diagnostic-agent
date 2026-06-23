# IT Diagnostic Agent — Project Guide

## Project

Decision Tree Editor Mode for a single-file browser IT diagnostic tool.
See `.planning/PROJECT.md` for full context.

## Architecture

- **Single file:** All HTML, CSS, and JavaScript live in `index.html`. No build step, no dependencies.
- **Edit target:** Always edit `index.html` directly. Never create new files for app logic.
- **Data structures:**
  - `GUIDES` (~line 1398–1657) — step trees for guided deep diagnosis (server/network/printer)
  - `I` object (~line 827–965) — all i18n strings including tree-section node card text
  - `providers` object (~line 978–983) — LLM provider config

## Workflow

This project uses GSD (Get Shit Done) for structured phase-based delivery.

### Current status

**Milestone v1.0 complete.** A post-v1 dynamic decision-tree enhancement now supports node CRUD, ordering, and directed node connections while remaining a single static HTML file.

### Phase gate rule

The original phases are complete:
JSON Export → JSON Import → Form-based Editor UI.

Current JSON export format is version 2 (`guides`, legacy `nodes`, and dynamic `tree.nodes` / `tree.edges`). Version 1 imports are migrated automatically.

### Planning commands

```
/gsd:discuss-phase 1    # gather context for Phase 1
/gsd:plan-phase 1       # create Phase 1 PLAN.md
/gsd:execute-phase 1    # execute Phase 1
/gsd:verify-work        # verify Phase 1 completion
/gsd:progress           # check current status
```

## Critical Constraints

1. **No new dependencies** — zero new JS/CSS libraries; everything stays in `index.html`
2. **No regressions** — after every change, verify: AI chat, guided deep diagnosis, theme toggle, bilingual toggle, Runbook mode
3. **No tests exist** — there is no test suite; manual verification is the only safety net
4. **Browser-only** — all code runs client-side; no server, no build step

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | The entire application |
| `.planning/PROJECT.md` | Project context and requirements |
| `.planning/ROADMAP.md` | Phase structure and success criteria |
| `.planning/STATE.md` | Current progress and active decisions |
| `.planning/REQUIREMENTS.md` | All requirements with REQ-IDs |
