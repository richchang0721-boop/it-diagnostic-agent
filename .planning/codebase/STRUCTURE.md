# Codebase Structure

**Analysis Date:** 2026-06-15

## Directory Layout

```
it-diagnostic-agent/          # Project root — also the deployable artifact root
├── index.html                # Entire application (HTML + CSS + JS, ~1866 lines)
├── README.md                 # Documentation in Traditional Chinese
├── README.en.md              # Documentation in English
├── LICENSE                   # License file
├── gitignore                 # Git ignore rules (named without leading dot)
└── .planning/                # GSD planning directory (not shipped)
    └── codebase/             # Codebase analysis documents
        ├── ARCHITECTURE.md
        └── STRUCTURE.md
```

## Directory Purposes

**Project Root:**
- Purpose: The entire application; there are no subdirectories for source code
- Contains: One HTML file, documentation, license
- Key files: `index.html` (the complete app)

**`.planning/codebase/`:**
- Purpose: GSD codebase map documents
- Contains: Architecture and structure analysis
- Generated: By GSD `/gsd:map-codebase`
- Committed: Yes (planning artifacts)

## Key File Locations

**Entry Points:**
- `index.html`: The entire application. Open directly in a browser or serve via any static host. No build required.

**All Sections Within `index.html`:**

| Lines | Section |
|-------|---------|
| 1–10 | `<head>` — charset, viewport, Google Fonts link |
| 10–351 | `<style>` — all CSS (CSS custom properties, layout, components, light theme, modals, guide overlay) |
| 353–676 | `<body>` — app shell HTML (topbar, sidebar, main content with tree-panel and chat-panel) |
| 681–722 | Guided Steps overlay markup (`#guideOverlay`) |
| 724–768 | Ollama confirm modal markup (`#ollamaModalOverlay`) |
| 770–824 | API Key / provider settings modal markup (`#modalOverlay`) |
| 826–965 | `const I` — complete i18n data object (zh and en strings, canned questions, system prompts) |
| 966–990 | Runtime state variables (`lang`, `theme`, `runbookMode`, `currentProvider`, `providers` object) |
| 991–1065 | DOM helper functions (`$t`, `$h`, `$s`) and `applyLang()` |
| 1067–1137 | UI controllers: runbook mode, language toggle, tab switching, sidebar, theme, provider switching |
| 1138–1197 | Chat engine: `addMessage`, `fmt`, `addTyping`, `removeTyping`, `sendMessage`, `saveToHistory`, `renderHistory` |
| 1199–1202 | Bootstrap: `applyLang()`, `applyTheme()`, `applyRunbookMode()`, `updateStatus()` |
| 1204–1228 | Sidebar mobile handlers and theme toggle |
| 1229–1262 | Provider switching and Ollama confirmation modal handlers |
| 1264–1340 | LLM Adapter: `callLLM`, `callClaude`, `callGemini`, `callOpenAI`, `callOllama` |
| 1341–1394 | Modal tab switching and `saveProviderSettings` |
| 1397–1657 | `const GUIDES` — guided diagnosis step data (server, network, printer) |
| 1660–1862 | Guide engine: `startGuide`, `closeGuide`, `handleOpt`, `renderGuideStep`, `guideAnswer`, `guideBack`, `toggleGuideTech` |

**Documentation:**
- `README.md`: Feature list, usage instructions, local model setup — Traditional Chinese
- `README.en.md`: Same content in English

## Naming Conventions

**Files:**
- Single-word lowercase: `index.html`, `LICENSE`
- Note: `.gitignore` is named `gitignore` without a leading dot (uncommon — this means it is not treated as a standard gitignore by git by default unless configured)

**CSS Classes:**
- BEM-lite kebab-case: `.chat-panel`, `.msg-avatar`, `.node-card`, `.guide-step-title`
- State modifiers as additional classes: `.active`, `.open`, `.expanded`
- Variant modifiers: `.cols-2`, `.cols-3`, `.badge-teal`, `.badge-blue`, `.badge-amber`, `.badge-red`, `.badge-gray`, `.badge-orange`

**JavaScript:**
- Module-level state: camelCase `let`/`const` (`lang`, `runbookMode`, `currentProvider`, `chatHistory`)
- Functions: camelCase verbs (`sendMessage`, `applyLang`, `toggleCard`, `renderGuideStep`)
- DOM helper shorthands: `$t` (textContent), `$h` (innerHTML), `$s` (list rendering)
- Constants: SCREAMING_SNAKE_CASE for data objects (`GUIDES`, `I`)
- Provider keys in `localStorage`: prefixed with `it_` (`it_lang`, `it_key_claude`, `it_model_gemini`)

**HTML IDs:**
- Kebab-case, semantically named: `chatInput`, `chatMessages`, `guideOverlay`, `statusDot`
- Section-specific prefixes: `n-` (network nodes), `hw-` (hardware nodes), `sw-` (software nodes), `guide*` (guide overlay elements)

## Where to Add New Code

**New Diagnostic Category (e.g., "Security"):**
- Add i18n strings to both `I.zh` and `I.en` objects in `index.html` around line 828–965
- Add sidebar nav item HTML in the `<aside class="sidebar">` section around line 396
- Add tree section HTML in `<div class="tree-panel">` around line 440
- Add canned questions to `I.zh.q` and `I.en.q`

**New Guided Diagnosis Flow:**
- Add a new key to `const GUIDES` in `index.html` at line 1398
- Follow the existing step schema: each step needs `zh`, `en`, `tech`, and outcome keys (`yes`, `no`, or `type3` with `opt1/2/3` + `res1/2/3`)
- Add a "Deep Diagnosis" button in the tree panel HTML with `onclick="startGuide('yourKey')"`

**New LLM Provider:**
- Add provider config to the `providers` object (line 978)
- Add a `callYourProvider(messages, systemPrompt)` function after line 1340
- Add a `case 'yourprovider':` in `callLLM()` (line 1266)
- Add a tab to the settings modal HTML (around line 776) and a form block (after line 810)
- Add `<option>` to the `#modelSelect` dropdown (line 378)
- Update `saveProviderSettings()` and `openModal()` to persist/populate the new provider fields

**New i18n Strings:**
- Add keys to both `I.zh` and `I.en` objects (they must be parallel)
- Inject via `applyLang()` using `$t(id, T.yourKey)` for text or `$h(id, T.yourKey)` for HTML

**Styling Changes:**
- Dark theme: edit CSS custom properties in `:root` (line 11)
- Light theme: edit overrides in `body.light` (lines 163–225)
- New component: add CSS class definitions within the `<style>` block before `</style>` (line 351)

**Tests:**
- Not applicable — there is no test infrastructure. The app has no test files.

## Special Directories

**`.planning/`:**
- Purpose: GSD planning artifacts (phases, codebase maps)
- Generated: By GSD commands
- Committed: Yes

## Deployment

The app deploys as a single static file. Supported deployment methods:
1. Open `index.html` directly in a browser (`file://` protocol — works for all providers except Ollama from HTTPS origins)
2. Serve via any static host (GitHub Pages, Netlify, local HTTP server)
3. No build, no dependencies to install, no server required

The `gitignore` file (note: missing leading dot) lists standard exclusions. The `.planning/` directory is committed as part of the repository.

---

*Structure analysis: 2026-06-15*
