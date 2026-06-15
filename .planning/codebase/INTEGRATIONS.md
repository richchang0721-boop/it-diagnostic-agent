# External Integrations

**Analysis Date:** 2026-06-15

## APIs & External Services

All LLM calls are made directly from the browser via the native `fetch` API. There is no backend proxy. The adapter dispatch lives in `callLLM()` at `index.html` line ~1265.

**Anthropic Claude:**
- What it does: Primary LLM for IT diagnostic chat
- Endpoint: `https://api.anthropic.com/v1/messages` (POST)
- SDK/Client: Raw `fetch` — no SDK
- Auth: User-supplied API key, stored in `localStorage` key `it_key_claude`; sent as HTTP header `x-api-key`
- Special headers: `anthropic-version: 2023-06-01`, `anthropic-dangerous-direct-browser-access: true`
- Max tokens: 1024
- Adapter: `callClaude()` at `index.html` line ~1275

**Google Gemini:**
- What it does: Alternative LLM provider (fast, low-cost)
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={apiKey}` (POST)
- SDK/Client: Raw `fetch` — no SDK
- Auth: User-supplied API key appended as URL query param; stored in `localStorage` key `it_key_gemini`
- Max tokens: 1024
- Message role mapping: `assistant` → `model` (Gemini format)
- Adapter: `callGemini()` at `index.html` line ~1288

**OpenAI-compatible API:**
- What it does: OpenAI and compatible providers (Kimi, Groq, DeepSeek, etc.)
- Endpoint: User-configurable; defaults to `https://api.openai.com/v1`; stored in `localStorage` key `it_ep_openai`
- Path appended at call time: `/chat/completions`
- SDK/Client: Raw `fetch` — no SDK
- Auth: User-supplied API key sent as `Authorization: Bearer {key}`; stored in `localStorage` key `it_key_openai`
- Max tokens: 1024
- Adapter: `callOpenAI()` at `index.html` line ~1310

**Ollama (local):**
- What it does: Fully offline, local LLM inference — no API key required
- Endpoint: User-configurable; defaults to `http://localhost:11434`; stored in `localStorage` key `it_ep_ollama`
- Path appended at call time: `/v1/chat/completions` (OpenAI-compatible interface)
- SDK/Client: Raw `fetch` — no SDK
- Auth: None
- CORS requirement: Ollama must be started with `OLLAMA_ORIGINS="*"` (or a specific origin) for browser access to work
- Adapter: `callOllama()` at `index.html` line ~1327

## Data Storage

**Databases:**
- None — no database of any kind

**Browser Storage:**
- `localStorage` is the only persistence layer
- Stores: LLM provider settings (keys, models, endpoints), UI preferences (theme, language, runbook mode), and chat session history (last 20 entries as JSON)
- History written in `saveToHistory()` at `index.html` line ~1186
- History is session-scoped, not cross-device

**File Storage:**
- None — no file uploads or downloads; no server-side storage

**Caching:**
- None beyond browser-native HTTP caching of the static `index.html` file and Google Fonts assets

## Authentication & Identity

**Auth Provider:**
- None — no user authentication or identity system
- API keys are the only credential mechanism; they belong to the end user's own LLM provider accounts
- Keys never leave the browser (no server receives them); they are stored in `localStorage` and sent directly from the browser to each LLM provider

## Monitoring & Observability

**Error Tracking:**
- None — no Sentry, Datadog, or similar service integrated

**Logs:**
- No logging infrastructure; errors surface directly in the chat panel as inline messages (e.g., `⚠️ {error.message}`) via `addMessage('agent', '⚠️ '+e.message)` at `index.html` line ~1179

## CI/CD & Deployment

**Hosting:**
- GitHub Pages (documented deployment target: `https://richchang0721-boop.github.io/it-diagnostic-agent`)
- Any static host works (S3, Netlify, Nginx, direct file open)

**CI Pipeline:**
- None detected — no `.github/workflows/` directory, no CI config files

## Environment Configuration

**Required env vars:**
- None — the application has no server process and reads no environment variables
- All configuration is entered by the user in the browser settings modal and persisted to `localStorage`

**Secrets location:**
- API keys live exclusively in browser `localStorage` under keys prefixed `it_key_*`
- The `gitignore` file excludes `.env` and `config.local.js` as a precaution, but neither file exists or is used

## Webhooks & Callbacks

**Incoming:**
- None — the app makes outbound calls only; no webhook endpoints

**Outgoing:**
- All outbound calls are user-initiated LLM requests (see APIs section above)
- No background polling, no scheduled callbacks

## External Asset Dependencies

**Google Fonts CDN:**
- `https://fonts.googleapis.com` and `https://fonts.gstatic.com`
- Loaded via `<link>` tags at `index.html` lines 7–9
- Required for correct typography (`IBM Plex Mono`, `IBM Plex Sans TC`); app is functional but visually degraded without internet access to this CDN

---

*Integration audit: 2026-06-15*
