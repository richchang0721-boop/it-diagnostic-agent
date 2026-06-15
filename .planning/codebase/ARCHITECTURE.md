<!-- refreshed: 2026-06-15 -->
# Architecture

**Analysis Date:** 2026-06-15

## System Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     Browser (Single HTML Page)                  │
│                        index.html                               │
├──────────────┬──────────────────┬───────────────────────────────┤
│   Topbar     │    Sidebar       │    Main Content               │
│  (provider   │  (nav + history) │  (tree-panel + chat-panel)    │
│   select,    │                  │                               │
│   settings)  │                  │                               │
└──────┬───────┴────────┬─────────┴──────────────┬────────────────┘
       │                │                         │
       ▼                ▼                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    JavaScript Logic Layer                       │
│  (inline <script> at bottom of index.html, lines 826–1864)     │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │ i18n Engine │  │ LLM Adapter  │  │ Guide Engine          │  │
│  │ (I object,  │  │ (callLLM +   │  │ (GUIDES data +        │  │
│  │  applyLang) │  │  4 providers)│  │  state machine)       │  │
│  └─────────────┘  └──────────────┘  └───────────────────────┘  │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │ UI State    │  │ Chat Engine  │  │ Settings/Storage      │  │
│  │ (tabs, nav, │  │ (sendMessage,│  │ (providers obj,       │  │
│  │  runbook)   │  │  history)    │  │  localStorage)        │  │
│  └─────────────┘  └──────────────┘  └───────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│                  External LLM APIs (via fetch)                  │
│  Anthropic Claude │ Google Gemini │ OpenAI (+ compatible) │ Ollama │
└─────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│           Browser localStorage (persistent state)               │
│  it_lang, it_theme, it_runbook, it_provider,                   │
│  it_key_claude, it_key_gemini, it_key_openai,                  │
│  it_model_*, it_ep_*, it_hist                                   │
└─────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

| Component | Responsibility | Location in file |
|-----------|----------------|-----------------|
| i18n Engine | Bilingual string lookup (zh/en), DOM injection via `applyLang()` | `index.html` lines 826–1065 |
| LLM Adapter | Provider routing (`callLLM`), 4 provider implementations | `index.html` lines 1264–1340 |
| Guide Engine | Branching step-by-step diagnosis wizard (state machine) | `index.html` lines 1397–1862 |
| Chat Engine | Message send/receive, history tracking, typing indicator | `index.html` lines 1143–1197 |
| UI State | Tab switching, sidebar, runbook mode, theme toggle | `index.html` lines 1067–1228 |
| Settings/Storage | Provider config persistence to/from `localStorage` | `index.html` lines 977–990, 1341–1394 |
| Diagnostic Tree HTML | Static decision tree markup rendered via `applyLang()` | `index.html` lines 449–643 |
| Modals | Settings modal, Ollama confirm modal, Guide overlay | `index.html` lines 681–823 |

## Pattern Overview

**Overall:** Single-File Application (SFA) — all HTML, CSS, and JavaScript live in one file (`index.html`). There is no build system, no modules, no bundler, and no server-side component.

**Key Characteristics:**
- All logic is imperative vanilla JavaScript in a single inline `<script>` block
- The DOM is the single source of truth for UI state (CSS class toggling: `.active`, `.open`, `.expanded`)
- Data is stored entirely in `localStorage`; there is no backend or database
- API calls are made directly from the browser using `fetch()` — no proxy server
- Internationalization is a data-driven string lookup (not a library)

## Layers

**Presentation Layer:**
- Purpose: HTML structure + CSS styling (dark/light themes, responsive layout)
- Location: `index.html` lines 1–825
- Contains: HTML markup, `<style>` block with CSS custom properties, responsive breakpoints
- Depends on: JavaScript layer to inject localized strings
- Used by: End users via browser

**Logic Layer:**
- Purpose: All application behavior
- Location: `index.html` lines 826–1864 (the single `<script>` block)
- Contains: i18n, LLM adapter, guide state machine, chat engine, UI controllers, localStorage I/O
- Depends on: Browser APIs (`fetch`, `localStorage`, `document`), external LLM APIs
- Used by: User interactions (clicks, keypresses)

**Data Layer:**
- Purpose: Configuration and session persistence
- Location: Browser `localStorage`
- Contains: Provider API keys, model names, endpoints, language/theme preferences, chat history (last 20 items)
- Depends on: Nothing
- Used by: Logic layer on page load and on every setting change

## Data Flow

### Chat / AI Query Path

1. User types in `#chatInput` or clicks a quick-action button → `sendMessage()` / `askQ(key)` (`index.html:1113–1183`)
2. `askQ(key)` pre-fills the input with a canned question from `L().q[key]`, then calls `sendMessage()`
3. `sendMessage()` reads `chatHistory`, appends user message, calls `addTyping()`, then `callLLM(chatHistory, L().sys)`
4. `callLLM()` dispatches to the active provider (`callClaude` / `callGemini` / `callOpenAI` / `callOllama`) via `switch(currentProvider)` (`index.html:1265–1273`)
5. Provider function makes a `fetch()` POST to the external API, parses JSON, returns assistant reply text
6. `addMessage('agent', reply)` renders the reply; `saveToHistory()` persists to `localStorage`

### Guided Diagnosis (Deep Diagnosis) Path

1. User clicks "Deep Diagnosis" button on a node card → `startGuide('network'|'server'|'printer')` (`index.html:1663`)
2. `guideState` is initialized: `{ device, step: 0, history: [] }`
3. `renderGuideStep()` reads `GUIDES[device].steps[step]` and populates the overlay DOM (`index.html:1717–1779`)
4. User answers Yes/No → `guideAnswer('yes'|'no')` (`index.html:1781`)
5. Outcome is either `'next'` (advance step), `'stepN'` (jump to step N), or an object `{ type, zh, en }` (show result)
6. On action/escalate result, "Ask AI" button bridges to chat: pre-fills `chatInput` and calls `sendMessage()` (`index.html:1828–1835`)

### Settings / Provider Switch Path

1. User opens Settings modal → `openModal()` populates form fields from `providers` object
2. User saves → `saveProviderSettings()` writes to `providers` object and `localStorage`, then calls `updateStatus()`
3. Provider select dropdown → `switchProvider(value)` — Ollama triggers confirmation modal first

**State Management:**
- Module-level `let` variables hold runtime state: `lang`, `theme`, `runbookMode`, `currentProvider`, `chatHistory`, `sessionHistory`, `isLoading`, `modalTab`
- Provider configuration lives in the `providers` object (module-level `const`)
- `guideState` is a module-level `let` object reset on each guide start
- All persistent state is explicitly written to `localStorage` on change

## Key Abstractions

**`I` (i18n data object):**
- Purpose: All user-visible strings in both zh and en, including canned AI prompts (`q.*`) and the system prompt (`sys`)
- Location: `index.html` lines 827–965
- Pattern: `I.zh.*` and `I.en.*` accessed via `L()` helper which returns `I[lang]`

**`providers` (provider config object):**
- Purpose: Runtime configuration for all four LLM providers (key, model, endpoint)
- Location: `index.html` lines 978–983
- Pattern: Read from `localStorage` on page load; written back on save

**`GUIDES` (guided diagnosis data):**
- Purpose: Bilingual step trees for server, network, and printer deep diagnosis
- Location: `index.html` lines 1398–1657
- Pattern: Each guide has a `steps[]` array; each step has `zh`/`en` content, `tech` details, and `yes`/`no` outcomes. Outcomes are `'next'`, `'stepN'` strings, or `{ type, zh, en }` terminal objects.

**LLM Adapter functions:**
- `callClaude` — Uses Anthropic Messages API with `anthropic-dangerous-direct-browser-access` header
- `callGemini` — Uses Google Generative Language API; maps `assistant` role to `model`
- `callOpenAI` — Supports OpenAI and compatible endpoints (configurable base URL)
- `callOllama` — Calls local Ollama instance at configurable endpoint using OpenAI-compatible `/v1/chat/completions`

## Entry Points

**Page Load:**
- Location: `index.html` lines 1199–1202
- Triggers: Browser loads the file (directly opened or served)
- Responsibilities: Calls `applyLang()`, `applyTheme()`, `applyRunbookMode()`, `updateStatus()` — no async work, all synchronous DOM setup

**User Interaction Entry Points:**
- `sendMessage()` — primary AI query trigger (`index.html:1165`)
- `startGuide(device)` — guided diagnosis trigger (`index.html:1663`)
- `openModal()` — settings modal trigger (`index.html:1349`)
- `switchProvider(p)` — provider change trigger (`index.html:1229`)
- `toggleLang()` — language toggle trigger (`index.html:1082`)

## Architectural Constraints

- **No build step:** The file is deployed as-is. All edits are directly to `index.html`.
- **No modules:** All JavaScript is in a single `<script>` block with no ES modules, no imports.
- **Global state:** All `let`/`const` declarations in the script block are effectively global to the page. No encapsulation.
- **Browser-only:** Cannot run server-side. All API calls originate from the user's browser, which requires CORS support from LLM providers (Claude requires the `anthropic-dangerous-direct-browser-access` header).
- **HTTPS/HTTP restriction:** When served from HTTPS (e.g., GitHub Pages), Ollama's default `http://localhost:11434` endpoint is blocked by mixed-content security. The app warns users of this.
- **localStorage limits:** Session history is capped at 20 items (`index.html:1189`). No server-side persistence.
- **No error boundaries:** API errors surface as chat messages prefixed with `⚠️` (`index.html:1180`).

## Anti-Patterns

### Inline event handlers in HTML

**What happens:** `onclick="sendMessage()"`, `onclick="toggleCard(this)"`, etc. are scattered throughout the HTML markup.
**Why it's wrong:** Tight coupling between markup and logic; functions must be globally scoped; hard to test or refactor.
**Do this instead:** Attach event listeners in the script block using `addEventListener`, keeping HTML free of JS references. (`index.html` lines 1213–1216 show the correct pattern already used for sidebar close.)

### Duplicated CSS blocks

**What happens:** The `.guide-overlay` CSS block is defined twice — lines 252–300 and again lines 302–350.
**Why it's wrong:** The second definition is a dead copy; any change must be made in two places.
**Do this instead:** Remove the duplicate block (lines 302–350).

### Inline styles in HTML

**What happens:** Many elements use `style="display:none"`, `style="margin-top:12px"`, etc. directly in markup.
**Why it's wrong:** Makes theming, responsive overrides, and maintenance harder.
**Do this instead:** Use utility CSS classes or existing CSS custom properties.

## Error Handling

**Strategy:** Catch-and-display — errors from LLM API calls are caught in `sendMessage()`'s try/catch and rendered as agent messages in the chat UI.

**Patterns:**
- API key not set: checked before fetch; if missing, `openModal()` is called instead of attempting the request (`index.html:1169`)
- API error responses: providers check `data.error` and throw with the error message (`index.html:1284, 1307, 1324, 1338`)
- Network/fetch errors: propagate to the outer try/catch in `sendMessage()` and display as `⚠️ <message>` in chat

## Cross-Cutting Concerns

**Logging:** None — no `console.log`, no logging service.
**Validation:** Minimal — API key presence is checked; form inputs are read with `.trim()`. No type validation.
**Authentication:** None server-side. API keys are stored in `localStorage` and sent directly in browser fetch headers. No server intermediary.
**Theme:** CSS custom properties on `:root` and `body.light` override set; toggled via `document.body.classList.toggle('light')`.
**i18n:** All text injected by `applyLang()` via `$t()` (textContent), `$h()` (innerHTML), `$s()` (list items) helpers.

---

*Architecture analysis: 2026-06-15*
