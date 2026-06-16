# Phase 3: Form-based Editor UI - Context

**Gathered:** 2026-06-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Build a form-based editor mode accessible from a topbar toggle. When active, the editor replaces the main tree panel (editor forms on the left, live preview on the right). Non-developer IT staff can:
- Add, edit, delete, and reorder GUIDES steps for all three trees (server/network/printer) — full structural editing enabled because GUIDES is already data-driven via `activeGuides`
- Edit all text in existing node cards (title, subtitle, step lists, both zh and en) — HTML structure stays static; no add/delete of card categories in Phase 3
- See changes in a real-time preview pane
- Save editor state to localStorage (same `it_import_data` key as the importer)
- Export editor state as a versioned JSON file (reuses Phase 1 export infrastructure)
- Reset to defaults (clears `it_import_data`, restores built-in content; requires confirmation)

</domain>

<decisions>
## Implementation Decisions

### Editor Entry Point and Layout
- **D-01:** A **topbar toggle button** (alongside Theme / Lang / Settings buttons) activates/deactivates editor mode. No new modal tab, no full-screen overlay.
- **D-02:** When editor mode is active, the **left panel** (normally the tree panel) becomes the editor forms area; the **right panel** (normally the AI chat) becomes the **live preview pane**. Chat is hidden while in editor mode.
- **D-03:** The editor panel has **two tabs** at the top using the existing `.tab-row` / `.tab` CSS pattern: `GUIDES Editor` and `Node Cards Editor`.
- **D-04:** Toggling the topbar button to exit editor mode restores the normal view (tree panel + chat). No separate "Save & Exit" step — changes are already live and persisted.

### Safety and Destructive Actions
- **D-05:** A **"Reset to defaults"** button is visible in the editor. Clicking it shows a confirmation dialog before clearing `it_import_data` from localStorage and restoring the built-in GUIDES + node card content.
- **D-06:** **Confirmation is required** before: (a) Reset to defaults, (b) deleting any GUIDES step, (c) deleting any node card field. **No confirmation** needed for adding new steps.

### GUIDES Step Editor
- **D-07:** GUIDES step editor uses a **step list + side form** layout: a numbered list of steps for the selected tree (server / network / printer sub-tab) on the left side of the editor area; the form for the selected step on the right.
- **D-08:** The GUIDES tree selector (server / network / printer) uses a sub-tab or select element at the top of the GUIDES editor tab.
- **D-09:** Yes/no outcome routing is a **dropdown** listing existing step IDs (S1, S2, …) plus an "Action result" option. When "Action result" is selected, additional zh + en text fields appear for the result message. Prevents typos/broken routing.
- **D-10:** Steps can be **reordered using ▲/▼ buttons** on each step in the step list. No drag-and-drop library (no new dependencies).
- **D-11:** The tech detail field (an array of strings) is edited via a **`<textarea>`, one line per bullet item**. Planner splits on newlines when serializing. Same pattern used for node card step lists.

### Node Card Editor
- **D-12:** Node card editing is **text-only** for existing cards. The tree panel HTML structure stays static (no 200-line JS rewrite). Editing covers: title, subtitle, and step lists (all keys captured by `serializeNodes()`).
- **D-13:** Step lists inside node cards (e.g., `nIpSteps`, `nDnsSteps`) are editable via **textarea, one line per bullet** — same textarea pattern as GUIDES tech detail (D-11).
- **D-14:** The node card editor groups cards by tree section (Network / Hardware / Software) to match the existing tree panel layout.

### Live Preview
- **D-15:** The preview pane shows a **read-only replica of the current tree or GUIDES step** — rendered as it would appear to a real user (same HTML structure, no edit controls). Not JSON — the actual rendered output.
- **D-16:** Preview updates **in real-time on every `input` event** (no save button needed to see changes).
- **D-17:** Preview respects the **app's current lang toggle** (zh or en). User can switch lang while in editor mode to preview both languages.

### localStorage and State
- **D-18:** Editor state uses the **same `it_import_data` key** as the importer (last-write wins). No separate `it_editor_data` key. "Reset to defaults" clears `it_import_data`.
- **D-19:** Editor saves to `it_import_data` on every change (or at minimum on step/card edit completion). On page load, the existing `restoreImportedData()` IIFE already restores the data — no new page-load logic needed.

### Export from Editor (EDITOR-05)
- **D-20:** "Export JSON" in editor mode reuses the existing `exportJSON()` / `buildExportData()` functions from Phase 1 verbatim. No changes needed — `buildExportData()` already reads from `activeGuides` and the current `I` object, so editor changes are automatically included.

### Claude's Discretion
- Exact i18n key names for the editor topbar button label and any new editor UI strings
- Exact step ID naming convention (S1, S2, ... or index-based) in the routing dropdown
- How to auto-assign step IDs when user adds a new step (sequential, e.g., next available Sn)
- Internal re-render mechanism for the live preview pane (innerHTML replacement vs. targeted DOM updates)
- Whether the GUIDES sub-tree selector (server/network/printer) uses tabs or a `<select>` dropdown
- CSS/layout for the editor panel split (step list width vs. form width)

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements and roadmap
- `.planning/ROADMAP.md` — Phase 3 goal, success criteria, and 5 planned task descriptions
- `.planning/REQUIREMENTS.md` — EDITOR-01, EDITOR-02, EDITOR-03, EDITOR-04, EDITOR-05, COMPAT-01, COMPAT-02

### Prior phase context (critical — read before planning)
- `.planning/phases/01-json-export/01-CONTEXT.md` — JSON schema contract; D-04 defines node card key scope; D-05 defines GUIDES export shape; D-06 defines `it-diagnostic-data.json` filename
- `.planning/phases/02-json-import/02-CONTEXT.md` — `activeGuides` mutable wrapper pattern; `applyImportData()` mechanism; `it_import_data` localStorage key; inline-styles-only constraint (D-03)

### Source code — primary integration points
- `index.html:820–833` — `#form-data` panel (Data tab) — Export and Import buttons live here; editor's Export button reuses `exportJSON()` from here
- `index.html:827–1001` — `I.zh` / `I.en` objects — all i18n strings; node card keys start after `quickKeys` (around line 990); new editor UI strings added here
- `index.html:1003–1031` — `lang`, `theme`, `modalTab`, `activeGuides`, `pendingImportData` — global mutable state the editor reads/writes
- `index.html:1033–1110` — `applyLang()` function — extend to inject editor topbar button bilingual label
- `index.html:1440–1500` — JSON export schema comment + `buildExportData()`, `serializeGuides()`, `serializeNodes()` — EDITOR-05 reuses these verbatim
- `index.html:1486–1760` — `const GUIDES` — the built-in guide trees; `activeGuides` starts here; editor builds on top of this
- `index.html:1805–1880` — `renderGuideStep()`, `guideAnswer()`, `handleOpt()` — read from `activeGuides`; preview pane for GUIDES section can call `renderGuideStep()` directly
- `index.html:1491–1544` (approx, after Phase 2) — `applyImportData()` — sets `activeGuides`, updates `I` node card keys, calls `applyLang()`, saves to `it_import_data`; editor's save operation should follow the same pattern

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `exportJSON()` / `buildExportData()` — EDITOR-05 reuses these verbatim; no changes needed
- `applyImportData(data)` — editor's "apply changes" call can reuse this function (it already sets `activeGuides`, updates `I` keys, calls `applyLang()`, and saves to localStorage)
- `serializeNodes()` — returns the exact list of 36 node card keys the editor must expose as form fields
- `renderGuideStep(device, stepIndex)` — reads from `activeGuides`; the GUIDES preview pane can call this (or a read-only variant) to render a live step preview
- `applyLang()` — extend to inject editor toggle button bilingual label
- `$t(id, v)` / `$h(id, v)` — use for any new i18n-driven editor UI elements

### Established Patterns
- **Topbar buttons:** `.btn-topbar` class + onclick — extend for the editor toggle button
- **Tab rows:** `.tab-row` / `.tab` / `.tab.active` CSS + `switchModalTab`-style logic — reuse for GUIDES Editor / Node Cards Editor tabs
- **Inline styles only:** No new CSS classes — all new element styling via `style=""` attributes
- **i18n:** Add new strings to both `I.zh.*` and `I.en.*`; inject in `applyLang()` via `$t()` or `$h()`
- **localStorage:** `it_` prefix; `it_import_data` is the shared editor+import storage key
- **Confirmation dialogs:** Implemented inline (like the existing import confirmation area) using show/hide div patterns, not browser `confirm()`
- **Array fields as textarea:** Established in this context session — one line per array item

### Integration Points
- `<div class="topbar-right">` (line ~20) — add editor toggle button here alongside existing topbar buttons
- `<div class="tree-panel">` — this element becomes the editor forms area when editor mode is active
- `<div class="chat-panel">` — this element becomes the live preview pane when editor mode is active
- `<style>` block (line 11) — add editor layout CSS here (minimal; prefer inline styles per established pattern)
- `I.zh` / `I.en` (lines 844–1001) — add new editor UI strings after existing `importErrFields` keys
- `applyLang()` (line 1033) — add `$t()` calls for editor toggle button and any new labeled elements
- `activeGuides` (line 1011, set in `applyImportData()`) — editor reads this as the source of truth for GUIDES data

</code_context>

<specifics>
## Specific Ideas

- **Reset to defaults flow:** button in editor → inline confirmation div (same pattern as import confirmation area) → on confirm, call `localStorage.removeItem('it_import_data')`, reset `activeGuides = GUIDES` (deep copy or reference), reset node card I keys to built-in values, call `applyLang()`, re-render preview.
- **Editor toggle state:** `let editorMode = false` global variable. Toggle button flips it, hides/shows tree-panel vs editor-panel and chat-panel vs preview-panel.
- **Routing dropdown:** When editing a step, the yes/no dropdowns populate dynamically from the current `activeGuides[device].steps` array (showing IDs + truncated zh question text as option label).
- **Step ID strategy:** Steps are indexed by position (S1 = index 0, S2 = index 1…). When adding a new step, it appends to the end with the next index. When deleting and reordering, IDs are reassigned by position.
- **Live preview for node cards:** call `applyLang()` (which already re-renders all node card text from the current `I` object) after each edit event; preview pane shows the result.

</specifics>

<deferred>
## Deferred Ideas

- **Making the tree panel fully dynamic** (JS-generated HTML to support add/delete of card categories) — too risky for Phase 3; belongs in a v2 milestone if needed.
- **Undo/redo in the editor** — not scoped for v1; "Reset to defaults" is the safety net.
- **Drag-and-drop step reordering** — deferred; ▲/▼ buttons are the v1 pattern (no new dependencies).

</deferred>

---

*Phase: 03-form-based-editor-ui*
*Context gathered: 2026-06-16*
