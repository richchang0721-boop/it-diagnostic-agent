---
plan: 01-PLAN-03
status: completed
completed_at: "2026-06-15"
---

# Plan 03 Summary — serializeNodes(), exportJSON(), Data Tab UI

## What was done

Completed the remaining three pieces that deliver the user-visible export feature:

1. **`serializeNodes()`** — copies 37 node-card string values (nIpTitle, nIpSub, nDnsTitle, nDnsSub, nCctvTitle, nWifiTitle, nWifiSub, nIspTitle, nIspSub, and 9 hardware + 18 software card keys) from `I.zh` and `I.en` into `{ zh: {...}, en: {...} }`.
2. **`exportJSON()`** — calls `buildExportData()`, JSON-stringifies with 2-space indent, creates a Blob, and triggers an `<a download="it-diagnostic-data.json">` programmatic click to download the file.
3. **Data tab HTML** — added fifth tab button (`id="modal-tab-data"`) to the Settings modal tab row; added `<div id="form-data">` panel containing the Export JSON button (`id="btn-export-json"`).
4. **i18n keys** — added `dataTab` and `exportBtn` to both `I.zh` and `I.en`; wired both via `$t()` in `applyLang()` so language toggle updates the tab label and button text.

## Key changes in index.html

| Location | Change |
|----------|--------|
| `I.zh` (after `quickKeys`) | `dataTab:'資料匯出', exportBtn:'匯出 JSON'` |
| `I.en` (after `quickKeys`) | `dataTab:'Data Export', exportBtn:'Export JSON'` |
| Modal tab row | Fifth `<button id="modal-tab-data">` |
| Modal panels | `<div id="form-data">` with export button |
| Script (near buildExportData) | `serializeNodes()` + `exportJSON()` |
| `applyLang()` | `$t('modal-tab-data', T.dataTab); $t('btn-export-json', T.exportBtn);` |

## Verification checks

- `grep -c "function serializeNodes" index.html` → 1 ✓
- `grep -c "function exportJSON" index.html` → 1 ✓
- `grep -c "it-diagnostic-data.json" index.html` → 1 ✓
- `grep -c "form-data" index.html` → 2 (HTML id + switchModalTab pattern) ✓
- `grep -c "modal-tab-data" index.html` → 2 (HTML + applyLang) ✓
- `grep -c "btn-export-json" index.html` → 2 (HTML + applyLang) ✓
- No new `<script src=` or `import` statements ✓
