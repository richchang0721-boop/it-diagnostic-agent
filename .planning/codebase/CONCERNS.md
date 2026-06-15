# Codebase Concerns

**Analysis Date:** 2026-06-15

---

## Tech Debt

**Monolithic single-file architecture:**
- Issue: The entire application — HTML structure, CSS styles (~350 lines), JavaScript logic (~1050 lines), and all data content (~750 lines of bilingual i18n strings and guided-step trees) — is in a single `index.html` file (1865 lines total).
- Files: `index.html`
- Impact: Any change touches all concerns simultaneously. Diffing PRs is difficult. Adding new modules (e.g., a fourth diagnostic category) requires editing multiple unrelated sections in sequence. No bundling, minification, or tree-shaking is possible without refactoring.
- Fix approach: Separate into at least `app.js` (logic), `i18n.js` (strings), `guides.js` (GUIDES data), and `style.css`. A minimal `index.html` shell would remain.

**Duplicated CSS blocks — `.guide-overlay` block repeated verbatim:**
- Issue: The CSS rules for `.guide-overlay`, `.guide-box`, `.guide-header`, `.guide-device`, `.guide-step-count`, `.guide-progress`, `.guide-progress-bar`, `.guide-body`, `.guide-step-title`, `.guide-step-desc`, `.guide-tech-toggle`, `.guide-tech-detail`, `.guide-choices`, `.guide-btn-no`, `.guide-btn-yes`, `.guide-result`, `.guide-footer`, `.guide-btn-back`, `.guide-btn-close`, `.guide-btn-askAI`, `.deep-diag-btn`, and the light-theme overrides for `.guide-box/.guide-tech-detail/.guide-result` are copy-pasted identically at lines 252–350.
- Files: `index.html` lines 252–301 and 302–350
- Impact: Any style change to the guide overlay must be made in two places; one copy is silently ignored by the cascade (the second declaration wins), but both copies must be kept in sync manually. This is a maintainability trap.
- Fix approach: Remove one of the two duplicated blocks entirely. The second block (lines 302–350) overrides the first, so removing the first (lines 252–301) is the safe removal.

**Hardcoded model identifiers inside provider defaults:**
- Issue: Default model strings (`claude-sonnet-4-20250514`, `gemini-2.5-flash`, `gpt-4o-mini`, `gemma3:12b`) are scattered across the `providers` object initialization, the settings modal HTML input `value` attributes, and `localStorage` keys. When a model is deprecated, three separate locations must be updated.
- Files: `index.html` lines 788, 796, 804, 814 (HTML `value`), and lines 979–982 (JS `providers` object)
- Impact: Stale default model names cause API errors silently on fresh installs. The Claude model `claude-sonnet-4-20250514` in particular is a dated snapshot identifier that will become invalid without a code edit.
- Fix approach: Define a single `DEFAULT_MODELS` constant object at the top of the `<script>` block and reference it from both the `providers` initialization and the modal HTML via `applyLang()`/`openModal()`.

**`window._pendingProvider` global for inter-function state:**
- Issue: `switchProvider()` writes `window._pendingProvider` as a cross-function side channel to pass the pending Ollama provider value to `confirmOllamaSwitch()`.
- Files: `index.html` lines 1233–1261
- Impact: This is implicit global state. Any other code can read or clobber `window._pendingProvider`. If `switchProvider` is called a second time before the modal closes, the first pending value is lost with no error.
- Fix approach: Use a module-scoped `let pendingProvider = null` variable inside the `<script>` block instead of attaching to `window`.

**`$h()` / `innerHTML` used for i18n modal note (XSS surface):**
- Issue: `$h('modal-note', T.modalNote)` at line 1062 sets `innerHTML` from the language string object, which contains an `<a>` tag. The content is static and author-controlled, but the pattern of setting `innerHTML` from a data object is a footgun if future i18n strings include user-influenced content.
- Files: `index.html` lines 993, 1062
- Impact: Low risk today (source is static), but the pattern is unsafe by default. Future contributors may add user-facing strings to the `I` object that get rendered via `innerHTML`.
- Fix approach: Use `$h()` only for known-safe HTML fragments; add a comment marking it as trusted-HTML-only. Or use `DOMParser` / template literals with explicit element creation for external links.

**`renderHistory()` uses `innerHTML` with `JSON.stringify` embedded in onclick:**
- Issue: History item click handlers are injected as inline `onclick` attributes using `JSON.stringify(item.q)` at line 1196. While `JSON.stringify` escapes most dangerous characters, the question text is user-typed and injected into an `onclick` string attribute.
- Files: `index.html` line 1196
- Impact: A crafted question containing `"` followed by JavaScript could break out of the JSON string in the attribute context. Browsers that parse `onclick` as HTML attribute value before JS execution are exposed.
- Fix approach: Replace the `innerHTML` history render with `document.createElement` + `addEventListener('click', ...)` pattern that avoids `onclick` string injection entirely.

---

## Known Bugs

**`guideAnswer()` / `handleOpt()` — duplicated result-rendering logic:**
- Symptoms: The result-display block (lines 1689–1714 in `handleOpt` and lines 1802–1841 in `guideAnswer`) is nearly identical, including the "Continue →" inline button. If one block is patched, the other is not.
- Files: `index.html` lines 1674–1715 (`handleOpt`), 1781–1846 (`guideAnswer`)
- Trigger: Clicking the third option on a `type3` step goes through `handleOpt`; clicking Yes/No on a normal step goes through `guideAnswer`. Both produce result UI.
- Workaround: Currently both paths render the same output; bugs appear when one copy is updated without the other.

**`guideTechList` uses the wrong element ID for its `<ul>`:**
- Symptoms: At line 699, the `<ul>` inside `.guide-tech-detail` has `id="guideTechList"` but also the class `guide-tech-detail`. The CSS rule `.guide-tech-detail.open` on line 269/319 would match this `<ul>` too, causing double-application of the open display rule.
- Files: `index.html` line 699
- Trigger: Always active; the `<ul>` picks up `.guide-tech-detail` styles including `display:block` on `.open`, which it inherits from its container toggle.
- Workaround: Functionally harmless today since the `<ul>` never needs `display:none`, but it is a structural bug.

**`applyLang()` is called before `applyTheme()` at init (line 1199–1200):**
- Symptoms: `applyTheme()` is defined below `applyLang()` in the script but called after it at lines 1199–1200. `applyLang()` itself calls `renderHistory()` which accesses DOM elements. If JS execution order were altered (e.g., deferred), theme class may not be present during `applyLang()` DOM reads.
- Files: `index.html` lines 1199–1203
- Trigger: Not triggered in current synchronous inline-script execution, but fragile if script is ever moved to a deferred/module context.

---

## Security Considerations

**API keys stored in `localStorage` in plaintext:**
- Risk: Claude, Gemini, and OpenAI API keys are stored in `localStorage` via `localStorage.setItem('it_key_claude', ...)`, etc. Any JavaScript on the same origin (including browser extensions or future injected scripts) can read them via `localStorage.getItem`.
- Files: `index.html` lines 1380–1388
- Current mitigation: The tool is a single-file app typically opened from the local filesystem (`file://`), which gives it a unique origin. On `file://`, other pages cannot share the origin. However, when served via GitHub Pages or any HTTPS host, all JS on that origin shares localStorage.
- Recommendations: Display a clear persistent warning when the app is detected to be served from a non-`file://` origin. Consider `sessionStorage` as a slightly shorter-lived alternative. Document the risk prominently in the settings modal.

**Direct browser-to-API calls expose keys in network traffic headers:**
- Risk: The `callClaude()` function passes the API key in the `x-api-key` request header directly from the browser. This is visible in browser DevTools Network tab to anyone with physical or remote access to the machine.
- Files: `index.html` lines 1278–1286
- Current mitigation: Anthropic officially supports browser-direct calls and requires `anthropic-dangerous-direct-browser-access: true` header, which is present. The risk is user-awareness, not a code defect.
- Recommendations: Add a one-time notice in the UI explaining the key is sent in browser network requests.

**Ollama HTTP endpoint callable from HTTPS page (mixed content):**
- Risk: When the app is served over HTTPS (e.g., GitHub Pages), browsers block `fetch()` to `http://localhost:11434` as mixed content.
- Files: `index.html` lines 759–761 (warning box in modal), 1327–1340 (`callOllama`)
- Current mitigation: The Ollama confirmation modal already contains a warning about this at lines 759–761.
- Recommendations: The warning is adequate, but it could be surfaced earlier — e.g., detecting `location.protocol === 'https:'` at startup and showing a persistent banner if Ollama is the selected provider.

**`$h()` sets `innerHTML` with trusted-but-unescaped content:**
- Risk: See "Tech Debt" section above. The `modalNote` HTML string and `guideResultBody.innerHTML = outcome[L2]` (line 1700, 1814) render author-controlled HTML into the DOM. Future localization or guide data edits could accidentally introduce tags.
- Files: `index.html` lines 993, 1062, 1700, 1814
- Current mitigation: All content is currently static and author-controlled.
- Recommendations: Add a lint comment or code review checklist item noting that `$h()` and direct `innerHTML` assignments require trusted-HTML review.

---

## Performance Bottlenecks

**Entire i18n data object loaded on every page init:**
- Problem: The `I` constant (lines 827–966) is a ~140-line bilingual object containing all UI strings, all pre-canned question texts, and all quick-key mappings for both languages. It is fully parsed on page load regardless of the user's language preference.
- Files: `index.html` lines 827–966
- Cause: No lazy loading or code-splitting is possible in a single-file architecture.
- Improvement path: Low priority in current scope, but if content grows, splitting `I` into `I_zh` and `I_en` and loading only the active one via a small loader script would halve the parse cost.

**`applyLang()` touches ~80 DOM elements on every language toggle:**
- Problem: `applyLang()` (lines 996–1065) calls `$t()`, `$h()`, and `$s()` on approximately 80 element IDs sequentially via `document.getElementById`. Each call forces a separate DOM lookup.
- Files: `index.html` lines 996–1065
- Cause: No caching of DOM references; every call to `$t(id, v)` calls `document.getElementById(id)` fresh.
- Improvement path: Cache all stable element references at init time into a lookup map. This is low impact at current content volume but becomes noticeable if the DOM grows.

**`GUIDES` data embedded inline (~460 lines) never tree-shaken:**
- Problem: The three guide trees (`server`, `network`, `printer`) total approximately 460 lines of structured data embedded in the script. This data is parsed on every page load even if the user never opens a guided diagnosis.
- Files: `index.html` lines 1398–1658
- Cause: Single-file architecture precludes lazy loading.
- Improvement path: If guides are moved to a separate `guides.js`, it could be loaded on first `startGuide()` call.

---

## Fragile Areas

**Guide step navigation uses magic string `'step5'` for jump targets:**
- Files: `index.html` lines 1436, 1684, 1796
- Why fragile: The `server` guide step 3 result `res3: 'step5'` is a hardcoded string referencing step index 4 (1-based step 5). If steps are reordered or inserted before step 5, the jump target silently becomes wrong with no runtime error.
- Safe modification: When reordering guide steps, search for all `'stepN'` string literals and update them to match the new step positions. A safer approach would be named step IDs (e.g., `{ id: 'minimal-system', ... }`) with jump targets referencing IDs.
- Test coverage: None — there are no automated tests.

**`$s()` renders step lists using `innerHTML` with raw HTML from the i18n data:**
- Files: `index.html` lines 994, 1012–1047
- Why fragile: `$s(id, arr)` joins array items with `<li>` tags and sets `innerHTML`. Several step items contain `<code>...</code>` tags (e.g., `nIpSteps`, `nDnsSteps`). If any step text accidentally contains unescaped `<` or `>`, it would break the list rendering silently.
- Safe modification: Review all step arrays in `I.zh` and `I.en` when adding new steps. Only `<code>` tags are currently used; do not introduce other tags without auditing `$s`.

**`handleKey()` / `sendMessage()` guard only on `isLoading` boolean:**
- Files: `index.html` lines 1111, 1165–1184
- Why fragile: `isLoading` is a module-scope boolean. If `sendMessage()` throws before setting `isLoading = false` (e.g., if the `try` block throws synchronously before `addTyping()`), the input is permanently locked. The `catch` block at line 1178 does call `removeTyping()` but `isLoading` and `sendBtn.disabled` are reset at lines 1182–1183 which are outside the `try/catch`, so a synchronous exception in `addMessage('user', text)` or `chatHistory.push()` would leave `isLoading = true` forever.
- Safe modification: Move `isLoading = false` and `sendBtn.disabled = false` into a `finally` block.

**Chat history capped at 20 items but rendered as 8 in sidebar:**
- Files: `index.html` lines 1189, 1196
- Why fragile: `sessionHistory` is sliced to 20 items on save (line 1189) but only the first 8 are rendered in the sidebar (line 1196 `slice(0,8)`). The cap is silently different in the two locations. If the render cap is increased past the storage cap without updating both, items appear to disappear.
- Safe modification: Define a single constant (e.g., `const HIST_MAX = 20; const HIST_SHOW = 8;`) used in both locations.

---

## Scaling Limits

**`localStorage` as sole persistence layer:**
- Current capacity: `localStorage` is limited to ~5 MB per origin. The current app stores chat history (20 items × ~400 chars each ≈ ~8 KB), provider keys, and preferences — well within limits today.
- Limit: If chat history were extended to store full conversation threads (multi-turn messages), the storage would fill quickly.
- Scaling path: Truncate `content` fields of stored history or implement export-to-file functionality. No backend is currently possible without architectural change.

**Single `chatHistory` array — no per-session isolation:**
- Current capacity: All messages in the current page session accumulate in `chatHistory` (line 972). There is no way to start a fresh conversation without refreshing the page.
- Limit: Very long sessions (100+ messages) will cause the API payload to grow beyond model context windows (currently capped at `max_tokens: 1024` output but input grows unboundedly).
- Scaling path: Add a "New Chat" button that resets `chatHistory = []` without reloading the page.

---

## Dependencies at Risk

**No `package.json` or dependency manifest — zero external dependencies tracked:**
- Risk: The app uses zero npm packages; all code is inline. The only external dependencies are the Google Fonts CDN link (line 8–9) and the four LLM provider APIs. There is no lockfile or pinned version for any external resource.
- Impact: Google Fonts CDN outages cause the font to fall back silently (acceptable). LLM API breaking changes (e.g., Anthropic deprecating `anthropic-version: 2023-06-01` header) would silently break the Claude integration with no automated alert.
- Migration plan: Pin the `anthropic-version` header to a version that is confirmed supported and monitor Anthropic's deprecation announcements. Consider a `CHANGELOG` entry each time a model default is updated.

**Hardcoded `anthropic-version: 2023-06-01`:**
- Risk: The Anthropic API version header at line 1280 is a fixed string. If Anthropic deprecates this version, all Claude calls fail.
- Impact: Claude provider becomes non-functional until the file is manually edited.
- Migration plan: Update to the latest supported version string when deprecation is announced. No automated mechanism currently exists to detect this.

---

## Missing Critical Features

**No error retry or exponential backoff:**
- Problem: If an API call fails (rate limit 429, transient 5xx), the `catch` block at line 1178 displays `⚠️ ` + `e.message` and re-enables the input. There is no retry logic.
- Blocks: Users hitting rate limits get a one-time error message with no guidance or automatic retry.

**No input validation on model name and endpoint fields:**
- Problem: The settings modal allows free-text entry for model names and endpoint URLs with no format validation. An accidental trailing space or typo silently causes every API call to fail with an opaque error.
- Files: `index.html` lines 1369–1393
- Blocks: First-time users entering an incorrect endpoint format (e.g., missing `https://` or trailing slash difference) get an unhelpful network error.

**No way to clear or export chat history:**
- Problem: The `sessionHistory` array accumulates up to 20 items in `localStorage` with no UI to clear it. There is no export button.
- Blocks: Users wanting to start fresh must open DevTools and manually clear `localStorage`.

**Guide system has only three device types (`server`, `network`, `printer`):**
- Problem: The `GUIDES` constant has entries only for `server`, `network`, and `printer`. The `startGuide('network')` call on the Network root node uses the `network` key; however, there are no guides for `nas`, `cctv`, `ad`, `sql`, or any software category.
- Files: `index.html` lines 1398–1658 (GUIDES), line 454 (`startGuide('network')`), line 538 (`startGuide('server')`), line 562 (`startGuide('printer')`)
- Blocks: Clicking "Deep Diagnosis" on hardware/software categories beyond the three covered gives incomplete coverage of the advertised diagnostic scope.

---

## Test Coverage Gaps

**No automated tests of any kind:**
- What's not tested: All JavaScript logic — provider switching, guided step navigation, history save/load, language toggle, theme toggle, `fmt()` Markdown renderer, `$s()` HTML injection, LLM adapter functions, modal open/close, `guideAnswer`/`guideBack` state machine.
- Files: `index.html` (entire `<script>` block, lines 826–1864)
- Risk: Regressions in any function are invisible until manual testing. The guide step-jump logic (`'step5'` string parsing at line 1797) is particularly high-risk: an off-by-one in step indexing produces incorrect branching with no console error.
- Priority: High for `guideAnswer()`, `handleOpt()`, `guideBack()` (state machine); Medium for `fmt()`, `saveToHistory()`, `renderHistory()`.

---

*Concerns audit: 2026-06-15*
