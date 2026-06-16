---
phase: 02-json-import
plan: 02
subsystem: ui
tags: [guided-diagnosis, activeGuides, data-driven, import]

# Dependency graph
requires:
  - phase: 02-json-import/plan-01
    provides: let activeGuides declaration and applyImportData stub
provides:
  - activeGuides initialized to GUIDES on module load
  - applyImportData() wires imported data into activeGuides
  - All three guide rendering functions (renderGuideStep, handleOpt, guideAnswer) use activeGuides
affects:
  - 02-json-import/plan-03 (node card i18n strings wired in next plan)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Mutable wrapper pattern: const GUIDES is immutable; let activeGuides shadows it and can be replaced by import"

key-files:
  created: []
  modified:
    - index.html

key-decisions:
  - "activeGuides assigned immediately after const GUIDES closes so it is available before any guide UI can be triggered"
  - "applyImportData() sets only activeGuides in this plan; node card strings deferred to Plan 03"

patterns-established:
  - "Mutable wrapper: declare let activeGuides; assign activeGuides = GUIDES; after the const — all rendering reads activeGuides, never the const directly"

requirements-completed:
  - IMPORT-02

# Metrics
duration: 10min
completed: 2026-06-16
---

# Phase 02 Plan 02: activeGuides Mutable Wrapper Summary

**Introduced `activeGuides` mutable wrapper so all three guide rendering functions use imported data instead of the hardcoded `const GUIDES` constant after a JSON import.**

## Performance

- **Duration:** ~10 min
- **Started:** 2026-06-16T00:00:00Z
- **Completed:** 2026-06-16T00:10:00Z
- **Tasks:** 4
- **Files modified:** 1

## Accomplishments

- `activeGuides = GUIDES;` inserted immediately after `const GUIDES` closes — guide rendering is data-driven from first page load
- `applyImportData(data)` stub replaced with `activeGuides = data.guides;` — imported guide tree takes effect on Confirm
- `renderGuideStep()`, `handleOpt()`, and `guideAnswer()` all updated from `GUIDES[guideState.device]` to `activeGuides[guideState.device]`
- Zero direct `GUIDES[guideState.device]` references remain in the file

## Task Commits

Each task was committed atomically:

1. **Task 1: Assign activeGuides after GUIDES constant and implement applyImportData()** - `1e3f321` (feat)
2. **Task 2: Update renderGuideStep() to use activeGuides** - `bba34c3` (feat)
3. **Task 3: Update handleOpt() to use activeGuides** - `db29635` (feat)
4. **Task 4: Update guideAnswer() to use activeGuides** - `2f80b2a` (feat)

## Files Created/Modified

- `index.html` — added `activeGuides = GUIDES;` after GUIDES block closes; replaced applyImportData stub; replaced 3 instances of `GUIDES[guideState.device]` with `activeGuides[guideState.device]`

## Grep Confirmations

| Pattern | Expected | Result |
|---------|----------|--------|
| `GUIDES[guideState.device]` | 0 matches | 0 matches |
| `activeGuides[guideState.device]` | 3 matches | 3 matches (handleOpt, renderGuideStep, guideAnswer) |
| `activeGuides = GUIDES` | 1 match | 1 match (line 1837, after const GUIDES closes) |
| `activeGuides = data.guides` | 1 match | 1 match (inside applyImportData) |

## Decisions Made

- activeGuides assigned at module scope immediately after const GUIDES definition so it is ready before any user interaction can trigger guide rendering.
- applyImportData() in this plan sets only activeGuides; node card i18n strings (the `I` object) are deferred to Plan 03 to keep each plan's scope minimal and independently verifiable.

## Deviations from Plan

None - plan executed exactly as written.

(Minor: the applyImportData stub used `// Stub:` comment in the file rather than `\ Stub:` as shown in the grep display — matched correctly once the raw content was read.)

## Issues Encountered

None — all edits applied cleanly. The only friction was a display artifact in the grep output (`\ Stub:` vs `// Stub:`); reading the raw file lines resolved it immediately.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- activeGuides is now the single source of truth for all guide rendering
- Plan 03 can wire `applyImportData()` to also update node card i18n strings (the `I` object) and add localStorage persistence
- No blockers

---
*Phase: 02-json-import*
*Completed: 2026-06-16*
