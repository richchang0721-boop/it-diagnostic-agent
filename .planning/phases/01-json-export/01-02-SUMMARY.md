---
plan: 01-PLAN-02
status: completed
completed_at: "2026-06-15"
---

# Plan 02 Summary — serializeGuides()

## What was done

Implemented `serializeGuides()` adjacent to `buildExportData()` in `index.html`. The function deep-copies all three GUIDES trees (server, network, printer) into the export schema shape.

## Key changes

- **`serializeGuides()`** iterates `Object.keys(GUIDES)` and for each guide copies `zh.title`, `zh.device`, `en.title`, `en.device`, and `steps` array.
- **`serializeStep(step)`** inner function copies all standard fields (`zh`, `en`, `tech`, `no`, `yes`) and conditionally copies three-choice fields (`type3`, `opt1–3`, `res1–3`) when `step.type3 === true`.
- GUIDES constant is not mutated — function creates new objects throughout.

## Verification

- `grep -c "function serializeGuides" index.html` → 1 ✓
- All three guide trees have 8 steps each ✓
- `server.steps[2]` has `type3: true` with `opt1/2/3` and `res1/2/3` ✓
- `buildExportData().guides` is populated (no longer null) ✓
