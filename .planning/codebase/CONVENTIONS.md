# Coding Conventions

**Analysis Date:** 2026-06-15

## Project Architecture Note

This is a **single-file static web application** — the entire codebase lives in `index.html` (1,865 lines). All HTML, CSS, and JavaScript are co-located in one file with no build step, no bundler, and no external JS dependencies. All conventions below apply within that single file.

---

## Naming Patterns

**CSS Classes:**
- kebab-case for all class names: `.nav-item`, `.chat-panel`, `.guide-step-title`, `.node-badge`
- BEM-like prefixes for component groups: `.guide-*` (guided overlay), `.ollama-*` (Ollama modal), `.msg-*` (chat messages), `.hw-*` / `.sw-*` / `.n-*` (tree nodes)
- State classes appended directly: `.active`, `.open`, `.expanded`, `.light`
- Utility variants use suffix: `.cols-2`, `.cols-3`, `.badge-teal`, `.badge-blue`, `.badge-amber`, `.badge-red`, `.badge-gray`, `.badge-orange`

**HTML Element IDs:**
- camelCase for JavaScript-targeted elements: `chatInput`, `chatMessages`, `sendBtn`, `statusDot`, `guideOverlay`
- Kebab-case for content IDs driven by `applyLang()`: `chat-header-title`, `empty-title`, `modal-cancel`
- Prefixed by section: `guide*` (guide overlay), `ollama*` (Ollama modal), `hw-*` / `sw-*` / `n-*` (tree content), `form-*` (modal forms)

**JavaScript Variables:**
- camelCase for all variables and function names: `chatHistory`, `sessionHistory`, `isLoading`, `currentProvider`, `runbookMode`
- PascalCase for data constants: `GUIDES`, `I` (i18n object)
- Short utility functions use single-letter helpers: `L()` (get current language object), `$t()`, `$h()`, `$s()`

**JavaScript Functions:**
- camelCase throughout: `sendMessage`, `addMessage`, `renderHistory`, `applyLang`, `toggleTheme`, `switchProvider`
- Boolean-toggling functions prefixed with `toggle`: `toggleCard`, `toggleLang`, `toggleTheme`, `toggleRunbookMode`, `toggleGuideTech`, `toggleSidebar`
- Lifecycle/init functions prefixed with `apply`: `applyLang`, `applyTheme`, `applyRunbookMode`
- DOM render functions prefixed with `render`: `renderHistory`, `renderGuideStep`
- Modal actions prefixed with `open`/`close`: `openModal`, `closeModal`, `closeGuide`
- API call functions prefixed with `call`: `callLLM`, `callClaude`, `callGemini`, `callOpenAI`, `callOllama`
- Switch/tab functions prefixed with `switch`: `switchProvider`, `switchSection`, `switchModalTab`, `switchOllamaTab`

**LocalStorage Keys:**
- All prefixed with `it_`: `it_lang`, `it_theme`, `it_runbook`, `it_provider`, `it_hist`
- Provider-specific keys use double prefix: `it_key_claude`, `it_model_claude`, `it_ep_openai`

---

## Code Style

**Formatting:**
- No formatter configured (no `.prettierrc`, `.eslintrc`, `biome.json`, or similar)
- CSS is heavily minified on single lines (all properties for a rule on one line): `:root{--bg:#0d0f12;--bg2:#13161b;...}`
- JavaScript uses compact style — multiple statements per line where terse, omitting unnecessary whitespace
- HTML attributes are unquoted when single-word values, quoted with double quotes otherwise

**Linting:**
- No linting tooling configured; no `eslint.config.*` detected
- Code relies on implicit globals (`document`, `window`, `localStorage`, `fetch`)

**CSS Custom Properties:**
- All design tokens declared on `:root` in minified format
- Token names use two-letter shorthand: `--bg`, `--bg2`, `--bg3`, `--border`, `--border2`, `--accent`, `--accent2`, `--accent3`, `--text`, `--text2`, `--text3`, `--warn`, `--danger`, `--mono`, `--sans`, `--radius`, `--radius-lg`
- Light theme overrides all tokens by re-declaring on `body.light { ... }`

---

## i18n / Localization Pattern

**Pattern:** Centralized string object with language keys.

All UI strings live in a top-level object `I` with keys `zh` and `en`. Each language object carries every string the UI needs:

```javascript
const I = {
  zh: { lang:'zh', next:'EN', statusNo:'未設定 API Key', ... },
  en: { lang:'en', next:'中', statusNo:'API Key not set', ... }
};
```

Current language is retrieved with `L()`:
```javascript
function L(){ return I[lang]; }
```

DOM updates are applied via three helper functions:
```javascript
function $t(id, v) { const e = document.getElementById(id); if(e) e.textContent = v; }  // text content
function $h(id, v) { const e = document.getElementById(id); if(e) e.innerHTML = v; }   // HTML content
function $s(id, arr) { const e = document.getElementById(id); if(e) e.innerHTML = arr.map(s=>`<li>${s}</li>`).join(''); }  // step list
```

`applyLang()` is the single function that re-renders the entire UI from the `I[lang]` object. It is called on init and on every language toggle.

---

## Import Organization

**Not applicable.** There are no ES module imports. The file uses vanilla JavaScript with no `import`/`require` statements. External resources are limited to:
- Google Fonts via `<link>` in `<head>`
- LLM APIs called via `fetch()` directly in JavaScript

---

## State Management

**Pattern:** Module-level mutable variables with `localStorage` persistence.

All app state lives as module-level `let`/`const` variables in the `<script>` block:

```javascript
let lang = localStorage.getItem('it_lang') || 'zh';
let theme = localStorage.getItem('it_theme') || 'dark';
let runbookMode = localStorage.getItem('it_runbook') === 'true';
let currentProvider = localStorage.getItem('it_provider') || 'claude';
let chatHistory = [];
let sessionHistory = JSON.parse(localStorage.getItem('it_hist') || '[]');
let isLoading = false;
let modalTab = 'claude';
```

Provider configuration is a mutable object:
```javascript
const providers = {
  claude:  { key: ..., model: ..., endpoint: ... },
  gemini:  { key: ..., model: ..., endpoint: '' },
  openai:  { key: ..., model: ..., endpoint: ... },
  ollama:  { key: '', model: ..., endpoint: ... },
};
```

Pending state for async modal confirmation uses `window._pendingProvider` (global property on window).

---

## Error Handling

**Pattern:** try/catch with user-visible error messages appended to chat.

All LLM API calls are wrapped in try/catch inside `sendMessage()`:

```javascript
try {
  const reply = await callLLM(chatHistory, L().sys);
  removeTyping();
  addMessage('agent', reply);
  chatHistory.push({role:'assistant', content:reply});
  saveToHistory(text, reply);
} catch(e) {
  removeTyping();
  addMessage('agent', '⚠️ ' + e.message);
}
```

Individual API adapter functions (`callClaude`, `callGemini`, etc.) throw `Error` objects when the API returns an error field:
```javascript
if(data.error) throw new Error(data.error.message);
```

Loading state is always reset in both success and error paths via `isLoading = false` and `sendBtn.disabled = false` after the try/catch.

---

## Logging

No logging framework. No `console.log`, `console.error`, or similar calls exist in the codebase. Errors surface to the user through the chat UI.

---

## Comments

**Inline section separators** use `// ──` format with a description:
```javascript
// ── LLM Adapter ──────────────────────────────────────────────
// ── Guided Steps Data ────────────────────────────────────────────────────────
```

**Inline fix references** reference GitHub issues:
```javascript
// Fix #1: switch currentProvider to the tab being saved
// Backward compat: migrate old single apiKey
```

HTML section separators use `<!-- COMMENT -->` style:
```html
<!-- NETWORK -->
<!-- HARDWARE -->
<!-- SOFTWARE -->
<!-- CHAT -->
<!-- GUIDED STEPS OVERLAY -->
<!-- OLLAMA CONFIRM MODAL -->
```

JSDoc or TypeScript types are not used anywhere.

---

## Function Design

**Size:** Functions range from 1 line (`L()`, `$t()`) to ~50 lines (`renderGuideStep`, `applyLang`). `applyLang` is the largest single function (~70 lines) as it updates every DOM text element.

**Parameters:** Functions use direct DOM access rather than accepting DOM elements as parameters. State is read from module-level variables, not passed through function arguments.

**Return Values:** Async API functions return the text string response. DOM manipulation functions return nothing (void). `L()` returns the current language data object.

**Async Pattern:** All LLM calls use `async/await`:
```javascript
async function callClaude(messages, systemPrompt) { ... }
async function sendMessage() { ... const reply = await callLLM(...); }
```

---

## Data Structure Conventions

**Guided Steps (`GUIDES` object):**
Each guide entry follows a strict schema:
```javascript
{
  zh: { title: '...', device: '...' },
  en: { title: '...', device: '...' },
  steps: [
    {
      zh: { q: '...', desc: '...' },
      en: { q: '...', desc: '...' },
      tech: { zh: [...], en: [...] },
      no: 'next' | { type: 'resolved'|'action'|'escalate', zh: '...', en: '...' },
      yes: 'next' | { type: '...', zh: '...', en: '...' }
    }
  ]
}
```

Steps with three options use `type3: true` with `opt1`/`opt2`/`opt3` and `res1`/`res2`/`res3` instead of `yes`/`no`. Jump targets use string format `'step5'` (1-indexed).

---

## Module Design

**No modules.** Everything executes in the global scope of the `<script>` block. No IIFE, no ES modules, no CommonJS.

All functions are globally accessible. The `GUIDES` constant and `I` i18n constant are the primary data structures.

---

*Convention analysis: 2026-06-15*
