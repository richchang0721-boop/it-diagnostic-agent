# Testing Patterns

**Analysis Date:** 2026-06-15

## Test Framework

**Runner:** None
**Assertion Library:** None
**Config:** Not applicable

There is no test framework, test runner, or test configuration file in this repository. No `jest.config.*`, `vitest.config.*`, `mocha.*`, `cypress.*`, `playwright.*`, or similar files exist. No `*.test.*` or `*.spec.*` files exist anywhere.

**Run Commands:**
```bash
# No test commands available
# package.json does not exist
# No npm/yarn/pnpm scripts configured
```

---

## Project Context

This is a **zero-dependency single-file static web application** (`index.html`, 1,865 lines). The entire application — HTML structure, CSS styling, JavaScript logic, i18n strings, and guided-steps data — exists in one file. There is no build pipeline, no module bundler, no package manager, and no backend.

Because the app runs entirely in the browser and has no installable dependencies, traditional unit/integration testing infrastructure has not been set up.

---

## Test File Organization

**Location:** Not applicable — no test files exist.

**Pattern if added:**
Given the single-file architecture, tests would need to either:
1. Extract JavaScript logic into separate `.js` modules that can be imported into test files, or
2. Use browser-based testing tools (Playwright, Cypress) that launch the HTML file directly.

---

## What Exists Instead of Automated Tests

**Manual verification approach:** The application has been developed and maintained via manual browser testing. Evidence from commit history:
- `fix: switch currentProvider after saving settings (fix #1)` — bug found and fixed manually
- `fix: runbook mode CSS override with !important` — visual regression caught manually
- `docs: add troubleshooting for Ollama CORS (fix #2)` — user-reported issue

**Inline backward-compatibility guard:**
```javascript
// Backward compat: migrate old single apiKey
if(!providers.claude.key && localStorage.getItem('it_key')) {
  providers.claude.key = localStorage.getItem('it_key');
  localStorage.setItem('it_key_claude', providers.claude.key);
}
```
This is the only defensive coding pattern present — a one-time migration for localStorage schema changes.

---

## Coverage

**Requirements:** None enforced.
**Coverage tooling:** None present.
**Estimated coverage:** 0% automated test coverage.

---

## Test Types

**Unit Tests:** Not used.

**Integration Tests:** Not used.

**E2E Tests:** Not used (no Cypress, Playwright, Puppeteer, or Selenium configuration).

---

## Testable Logic Inventory

The following functions contain pure or near-pure logic that could be unit tested if extracted:

**i18n / language switching:**
- `L()` — returns `I[lang]`, trivially pure
- `applyLang()` — side-effectful DOM update; testable if DOM is mocked

**LLM provider adapters** (`index.html` lines 1265–1340):
- `callClaude(messages, systemPrompt)` — async, calls `fetch`, returns string
- `callGemini(messages, systemPrompt)` — async, converts message format, calls `fetch`
- `callOpenAI(messages, systemPrompt)` — async, calls `fetch`
- `callOllama(messages, systemPrompt)` — async, calls `fetch`
- All four follow the same contract: `(Array<{role, content}>, string) => Promise<string>`

**Text formatting:**
- `fmt(t)` — pure function, converts markdown-like syntax to HTML:
  ```javascript
  function fmt(t){
    return t
      .replace(/```(\w*)\n?([\s\S]*?)```/g,'<code>$2</code>')
      .replace(/`([^`]+)`/g,'<code>$1</code>')
      .replace(/\*\*(.+?)\*\*/g,'<strong>$1</strong>')
      .replace(/\n\n/g,'</p><p>')
      .replace(/\n- /g,'\n• ')
      .replace(/\n/g,'<br>')
      .replace(/^/,'<p>')
      .replace(/$/,'</p>');
  }
  ```
  This is the easiest candidate for unit testing — pure string in, string out.

**Guided steps state machine:**
- `guideAnswer(answer)` — reads `GUIDES[guideState.device]`, updates `guideState`, calls `renderGuideStep()`
- `guideBack()` — pops `guideState.history` stack
- `handleOpt(outcome)` — interprets step outcome (`'next'`, `'stepN'`, or result object)
- The `GUIDES` data structure is a pure data object that can be inspected independently

**History persistence:**
- `saveToHistory(q, a)` — writes to `sessionHistory` and `localStorage`
- `renderHistory()` — reads `sessionHistory`, renders HTML

---

## If Tests Were Added: Recommended Approach

**Recommended framework:** Vitest (lightweight, no bundler needed for browser-like globals with jsdom)

**Extraction pattern:** Move pure functions and data into a `src/` directory:
- `src/i18n.js` — exports `I` object and `L()` helper
- `src/fmt.js` — exports `fmt()` text formatter
- `src/llm.js` — exports the four `call*` adapter functions
- `src/guides.js` — exports `GUIDES` data and state machine functions

**Test file location:** Co-located `*.test.js` next to each module, or in a `/tests/` directory.

**Highest-value first tests:**
1. `fmt()` — pure function, many edge cases (nested backticks, multiline code blocks)
2. LLM adapter message format conversion (especially `callGemini` which transforms the message schema)
3. `GUIDES` step navigation logic (`guideAnswer`, `guideBack`, `handleOpt`) — stateful but deterministic
4. `saveToHistory` localStorage persistence
5. `switchProvider` Ollama confirmation gate

**E2E testing:** Use Playwright with `file://` protocol to load `index.html` directly. Key user flows to cover:
- Language toggle (zh → en → zh)
- Theme toggle (dark → light → dark)
- Runbook mode toggle (hides/shows chat panel)
- Navigation between Network / Hardware / Software sections
- Expanding/collapsing node cards
- Guided steps walkthrough (yes/no paths, back navigation, result display)
- Provider switching with Ollama confirmation modal
- API key settings modal open/save/cancel

---

## Mocking

No mocking framework present. If tests are added:

**What to mock:**
- `fetch` — for all LLM adapter tests (avoid real API calls)
- `localStorage` — use `jsdom`'s built-in or a simple in-memory mock
- `window._pendingProvider` — for Ollama confirmation flow tests

**What NOT to mock:**
- `GUIDES` data — test against real data structure
- `I` i18n object — test against real translations
- `fmt()` — pure function, no mocking needed

---

## Fixtures and Factories

No test fixtures exist. If added, representative message arrays for LLM adapter tests:

```javascript
// Example fixture for LLM adapter tests
const sampleMessages = [
  { role: 'user', content: 'Server won\'t boot.' },
  { role: 'assistant', content: 'Check the power cable.' },
  { role: 'user', content: 'Cable is fine, no POST.' }
];
```

---

*Testing analysis: 2026-06-15*
