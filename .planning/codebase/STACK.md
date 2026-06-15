# Technology Stack

**Analysis Date:** 2026-06-15

## Languages

**Primary:**
- HTML5 - Structure, markup, and semantic layout (`index.html`)
- CSS3 - All styling, theming, responsive layout, animations (`index.html` `<style>` block, lines 10–351)
- JavaScript (ES2017+) - All application logic, LLM adapters, state management (`index.html` `<script>` block, lines 826–1865)

**Secondary:**
- None — single-language frontend stack

## Runtime

**Environment:**
- Browser (any modern browser supporting ES2017+ and `fetch` API)
- No Node.js, no server process — pure client-side execution

**Package Manager:**
- None — zero npm/yarn/pnpm dependencies
- No lockfile (no package manager used at all)

## Frameworks

**Core:**
- None — vanilla HTML/CSS/JavaScript only; no UI framework (no React, Vue, Angular, Svelte, etc.)

**Testing:**
- None detected — no test framework configured

**Build/Dev:**
- None — no build step required; `index.html` is deployed as-is
- No bundler (Webpack, Vite, Rollup, etc.)
- No transpiler (Babel, TypeScript, etc.)

## Key Dependencies

**External fonts (CDN, no JS logic):**
- `IBM Plex Mono` (weights 400, 500) — loaded from `https://fonts.googleapis.com`
- `IBM Plex Sans TC` (weights 300, 400, 500) — loaded from `https://fonts.googleapis.com`

**No runtime JS libraries** — all logic is hand-written vanilla JS inside `index.html`

## Configuration

**Environment:**
- No environment variables; no `.env` file is read at runtime
- All user configuration (API keys, model selection, theme, language, runbook mode) is persisted to **`localStorage`** in the browser
- `localStorage` keys used:
  - `it_lang` — UI language (`zh`/`en`)
  - `it_theme` — UI theme (`dark`/`light`)
  - `it_runbook` — Runbook mode toggle (`true`/`false`)
  - `it_provider` — Active LLM provider (`claude`/`gemini`/`openai`/`ollama`)
  - `it_key_claude`, `it_model_claude` — Claude credentials
  - `it_key_gemini`, `it_model_gemini` — Gemini credentials
  - `it_key_openai`, `it_model_openai`, `it_ep_openai` — OpenAI credentials and endpoint
  - `it_model_ollama`, `it_ep_ollama` — Ollama local model config
  - `it_hist` — Session chat history (JSON, last 20 items)
  - `it_key` — Legacy key (migrated to `it_key_claude` on first load)

**Build:**
- No build config files — the single `index.html` is the deployable artifact

## Platform Requirements

**Development:**
- Any text editor; no toolchain required
- Open `index.html` directly in a browser (`file://` protocol works)

**Production:**
- Any static file host (GitHub Pages, S3, Netlify, Nginx, Apache)
- No server-side runtime required
- HTTPS recommended for cloud LLM providers; `file://` or `http://localhost` required for Ollama (mixed-content restriction)

## Default Model Values (hardcoded in `index.html` line ~979–982)

| Provider | Default Model | Default Endpoint |
|----------|--------------|-----------------|
| Claude   | `claude-sonnet-4-20250514` | `https://api.anthropic.com` |
| Gemini   | `gemini-2.5-flash` | (built into URL) |
| OpenAI   | `gpt-4o-mini` | `https://api.openai.com/v1` |
| Ollama   | `gemma3:12b` | `http://localhost:11434` |

---

*Stack analysis: 2026-06-15*
