# Phase 2: JSON Import - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-06-16
**Phase:** 02-JSON Import
**Areas discussed:** Import UI layout, Result feedback UX

---

## Import UI Layout

| Option | Description | Selected |
|--------|-------------|----------|
| Stack vertically | Export button on top, Import button below — consistent with single-column modal layout | ✓ |
| Side by side | Export and Import in a two-column row — compact but may feel tight | |

**User's choice:** Stack vertically

---

| Option | Description | Selected |
|--------|-------------|----------|
| Button triggers hidden file input | Styled button activates hidden `<input type="file">` — no browser-default file picker ugliness | ✓ |
| Visible file input | Native file chooser field visible inline — inconsistent with modal UI | |

**User's choice:** Button triggers hidden file input

---

| Option | Description | Selected |
|--------|-------------|----------|
| Match Export button style | Same accent color, same full-width pill — no visual warning | |
| Different style — secondary/muted | Export stays accent (primary), Import gets muted style to signal overwrite risk | ✓ |
| You decide | Leave visual treatment to planner | |

**User's choice:** Secondary/muted style to differentiate Import from Export

---

## Result Feedback UX

| Option | Description | Selected |
|--------|-------------|----------|
| Inline in Data tab below buttons | Small text/div area appears right below Import button — green/red, stays in modal | ✓ |
| Toast / floating message | Floating notification fades after a few seconds | |
| Browser alert() | Native browser dialog for errors | |

**User's choice:** Inline in Data tab, below buttons

---

| Option | Description | Selected |
|--------|-------------|----------|
| Until user closes the modal | Message stays while modal is open; cleared on modal close/reopen | ✓ |
| Auto-dismiss after ~3 seconds | Fades automatically — needs setTimeout + CSS | |
| Until next import action | Clears when user picks another file or clicks Import again | |

**User's choice:** Persist until user closes the modal

---

| Option | Description | Selected |
|--------|-------------|----------|
| Short specific reason | E.g. "Error: version mismatch (expected 1)" — actionable for non-developer | ✓ |
| Generic message only | "Import failed, please check the file" — not actionable | |
| Technical detail | Full JS error message — too noisy for non-developer audience | |

**User's choice:** Short specific reason (bilingual)

---

**User's additional requirement (free-text):** Import is a destructive action. Before applying an imported file, show a confirmation dialog — inline in the Data tab — with the filename, a warning that current content will be replaced, and Confirm/Cancel buttons. Import is only applied after the user clicks Confirm.

| Option | Description | Selected |
|--------|-------------|----------|
| Browser confirm() dialog | Native browser prompt — zero new UI | |
| Inline confirmation in Data tab | After validation, show filename + warning + Confirm/Cancel in the panel | ✓ |

**User's choice:** Inline confirmation in Data tab

---

| Option | Description | Selected |
|--------|-------------|----------|
| Filename + warning + Confirm/Cancel | Shows selected filename, warns about replacement, two action buttons | ✓ |
| Just Confirm / Cancel buttons | Minimal — no filename shown | |

**User's choice:** Filename + warning + Confirm/Cancel buttons

---

## Claude's Discretion

- localStorage key name for persisted import data (suggestion: `it_import_data`)
- Exact i18n key names for new strings
- GUIDES rendering strategy — mutable `let activeGuides` wrapper or similar
- Node card rendering strategy — mutate I.zh/I.en in place + call applyLang()
- Specific color/border values for muted Import button and confirmation/error/success states
- Whether to call full `applyLang()` or a subset re-render after import

## Deferred Ideas

None — discussion stayed within phase scope.
