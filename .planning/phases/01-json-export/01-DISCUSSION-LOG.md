# Phase 1: JSON Export - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-06-15
**Phase:** 1-JSON Export
**Areas discussed:** Export button placement, Tree-section export scope, Downloaded file naming

---

## Export button placement

| Option | Description | Selected |
|--------|-------------|----------|
| Topbar — next to Settings button | Always visible, one click from anywhere in the app. Best discoverability for non-developer IT staff. | |
| Settings modal — new 'Data' tab | Grouped with configuration controls. Less discoverable but keeps the topbar clean. | ✓ |
| Main panel — near quick-action buttons | Visible only when main content area is in focus. Requires a new visual section. | |

**User's choice:** Settings modal — new 'Data' tab alongside provider tabs (Claude, Gemini, OpenAI, Ollama)

| Follow-up: Tab vs. bottom section | Selected |
|-----------------------------------|----------|
| New 'Data' tab alongside provider tabs | ✓ |
| Section at the bottom of the existing modal | |

| Follow-up: Bilingual? | Selected |
|-----------------------|----------|
| Bilingual — follow same i18n pattern as other tabs | ✓ |
| English-only for this tab | |

| Follow-up: Download behavior | Selected |
|-----------------------------|----------|
| Download immediately on click | ✓ |
| Show a brief confirmation before downloading | |

**Notes:** User preferred the Settings modal over the topbar, keeping the topbar uncluttered. Chose a new 'Data' tab (not a bottom section) to keep modal concerns separated. Bilingual by default to stay consistent with the rest of the app. Immediate download since export is read-only and the browser dialog already gives cancel opportunity.

---

## Tree-section export scope

| Option | Description | Selected |
|--------|-------------|----------|
| Only tree-section node card keys | Export just diagnostic card text (titles, descriptions). UI labels, prompts, modal text stay hardcoded. | ✓ |
| The entire I object (all UI strings) | Simpler to implement but Phase 2 import would replace button labels, AI prompts, and system prompt too. | |

**User's choice:** Only tree-section node card keys from the I object

| Follow-up: Include section headers? | Selected |
|------------------------------------|----------|
| Node cards only | ✓ |
| Node cards + section headers | |

| Follow-up: Include Deep Diagnosis button labels? | Selected |
|-------------------------------------------------|----------|
| Card title and description only | ✓ |
| Include button labels too | |

**Notes:** User wants a surgical export — only the content IT staff would actually edit. Section headers (Hardware/Software/Network) and "Deep Diagnosis" button labels are structural UI text, not diagnostic content. This keeps the export clean and aligns with the Phase 3 editor scope.

---

## Downloaded file naming

| Option | Description | Selected |
|--------|-------------|----------|
| Static: it-diagnostic-data.json | Same name every time. Predictable and easy to replace. | ✓ |
| Date-stamped: it-data-YYYY-MM-DD.json | Each export gets a unique name. Can accumulate multiple versions. | |
| Let Claude decide | Open to recommendation. | |

**User's choice:** Static name `it-diagnostic-data.json`

**Notes:** Predictability preferred — IT staff can consistently find and replace the file. Date-stamping would create confusion about which file is current.

---

## Claude's Discretion

- Exact i18n key names for the new Data tab strings (tab label, button label, any description text)
- Exact JSON key names for GUIDES and node card sections in the export schema (e.g., `"guides"` / `"nodes"`)
- Which specific keys in the `I` object correspond to tree-section node card titles and descriptions (requires reading `index.html:449–965`)
- Internal JSON schema structure beyond the top-level shape

## Deferred Ideas

None — discussion stayed within Phase 1 scope.
