# Phase 3: Form-based Editor UI - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-06-16
**Phase:** 03-form-based-editor-ui
**Areas discussed:** Editor entry point, GUIDES step editor layout, Live preview scope, Node card add/delete depth

---

## Editor Entry Point

| Option | Description | Selected |
|--------|-------------|----------|
| Topbar toggle button | Button next to Theme/Lang/Settings; switches main content area to editor | ✓ |
| New tab in Settings modal | 'Editor' tab alongside Claude/Gemini/Data tabs; small 500px modal | |
| Full-screen overlay | Like guide overlay; covers the whole app | |

**User's choice:** Topbar toggle button

---

**Editor layout when active**

| Option | Description | Selected |
|--------|-------------|----------|
| Editor on left + preview pane on right (replaces chat) | Tree panel → editor; chat panel → preview | ✓ |
| Editor on left, chat stays | Only replaces tree panel; chat remains | |
| Full-width editor, preview on toggle | Full content area; Preview button to view | |

**User's choice:** Editor replaces tree panel; chat panel becomes live preview pane

---

**Editor navigation (GUIDES vs Node Cards)**

| Option | Description | Selected |
|--------|-------------|----------|
| Two tabs at top of editor panel | 'GUIDES Editor' and 'Node Cards Editor' tabs (reuses .tab-row) | ✓ |
| Sidebar navigation within editor | Vertical list for server/network/printer + node card sections | |
| You decide | Leave to planner | |

**User's choice:** Two top-level tabs using existing .tab-row pattern

---

**Exit editor behavior**

| Option | Description | Selected |
|--------|-------------|----------|
| Toggle exits back to normal view, changes already live | No extra save step needed | ✓ |
| Prompt to save before exiting | 'Save & Exit' button; extra friction | |

**User's choice:** Toggle off restores normal view; changes already persisted

---

**User-provided note (free text):** Since edits are live and auto-saved with no cancel/undo, there must be a "Reset to default" button in the editor that clears `it_import_data` from localStorage and restores the original built-in GUIDES and node cards. This is the safety net. Confirmation dialog required for reset (destructive). Confirmation required for deleting any node/step. No confirmation for adding.

---

## GUIDES Step Editor Layout

| Option | Description | Selected |
|--------|-------------|----------|
| Step list + side form | Numbered list of steps on left, form for selected step on right | ✓ |
| Accordion (inline expand) | All steps listed; click to expand fields inline | |
| One step at a time (wizard) | Prev/next navigation, full form for one step | |

**User's choice:** Step list + side form

---

**Yes/no outcome routing**

| Option | Description | Selected |
|--------|-------------|----------|
| Dropdown of step IDs + 'action' option | `<select>` listing step IDs + 'Action result'; extra fields appear if action selected | ✓ |
| Text input | User types step ID or action type; error-prone | |
| You decide | Leave to planner | |

**User's choice:** Dropdown of step IDs + 'Action result' option with conditional zh/en fields

---

**Step reordering**

| Option | Description | Selected |
|--------|-------------|----------|
| Move up/down buttons (▲/▼) | Simple buttons on each step, no drag library | ✓ |
| Fixed order (add only at end) | New steps append to bottom | |
| You decide | Leave to planner | |

**User's choice:** ▲/▼ buttons for reordering

---

**Tech detail array editing**

| Option | Description | Selected |
|--------|-------------|----------|
| Textarea, one line per item | `<textarea>` where each line = one bullet; planner splits on newlines | ✓ |
| Dynamic list with +/− buttons | Individual inputs per item with add/remove controls | |
| You decide | Leave to planner | |

**User's choice:** Textarea, one line per item

---

## Live Preview Scope

| Option | Description | Selected |
|--------|-------------|----------|
| Read-only replica of current tree/guide | Full rendered output (node cards or GUIDES step) as users see it | ✓ |
| JSON preview | Shows current editor state as formatted JSON | |
| Miniature preview of current field | Only the field being edited shown in preview | |

**User's choice:** Read-only replica of the full current tree or GUIDES step

---

**Preview update timing**

| Option | Description | Selected |
|--------|-------------|----------|
| On every input event (real-time) | Updates as user types; no save button | ✓ |
| On field blur | Updates when user leaves a field | |
| On explicit 'Preview' button click | Manual refresh | |

**User's choice:** Real-time on every input event

---

**Preview language**

| Option | Description | Selected |
|--------|-------------|----------|
| Respects app's current lang toggle | Preview shows zh or en based on active lang state | ✓ |
| Always zh | Preview always zh regardless of lang toggle | |
| Both languages side by side | zh and en stacked or split | |

**User's choice:** Respects the app's current lang toggle

---

## Node Card Add/Delete Depth

**Clarification question from user:** Is GUIDES already fully dynamic via activeGuides, and does that enable a hybrid approach?

**Claude's answer:** Yes — GUIDES rendering is already data-driven via `activeGuides`. Full add/delete/reorder of GUIDES steps is low-risk. Node cards are static HTML (~200 lines); making them dynamic is a large scope rewrite with regression risk. Under the hybrid: users CAN'T add new card categories or delete existing ones, but CAN edit all text on existing cards AND fully restructure GUIDES trees. This satisfies the core "non-developers can maintain diagnostic content" goal for procedures and labels.

| Option | Description | Selected |
|--------|-------------|----------|
| Hybrid: full add/edit/delete for GUIDES, text-only for node cards | GUIDES dynamic; tree panel HTML stays static | ✓ |
| Make tree panel fully dynamic | Rewrite static HTML as JS-generated; enables add/delete of card types | |

**User's choice:** Hybrid approach

---

**Node card step list editing**

| Option | Description | Selected |
|--------|-------------|----------|
| Yes — textarea, one line per bullet | Same pattern as GUIDES tech detail | ✓ |
| No — title and sub only | Step lists stay hardcoded | |

**User's choice:** Yes, step lists are editable via textarea

---

**localStorage key strategy**

| Option | Description | Selected |
|--------|-------------|----------|
| Same key (it_import_data) — last-write wins | Editor and importer share the same slot | ✓ |
| Separate key (it_editor_data) | Independent keys; requires merge/priority logic | |

**User's choice:** Same `it_import_data` key; last-write wins

---

## Claude's Discretion

- Exact i18n key names for editor toggle button label and any new UI strings
- Step ID naming convention (S1, S2, … or index-based) in the routing dropdown
- Auto-assignment of step IDs when a new step is added
- Internal preview re-render mechanism (innerHTML replacement vs. targeted DOM updates)
- Whether the GUIDES tree selector (server/network/printer) uses tabs or `<select>`
- CSS/layout for the editor panel split (step list width vs. form width)
- Inline confirmation dialog implementation for Reset to defaults and delete actions

## Deferred Ideas

- Making tree panel fully dynamic (JS-generated) for add/delete of card categories → v2 milestone
- Undo/redo in the editor → v2; "Reset to defaults" is the v1 safety net
- Drag-and-drop step reordering → v2; ▲/▼ buttons are the v1 approach (no new dependencies)
