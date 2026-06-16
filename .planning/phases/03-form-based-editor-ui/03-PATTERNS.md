# Phase 3: Form-based Editor UI - Pattern Map

**Mapped:** 2026-06-16
**Files analyzed:** 1 (index.html — all integration points within one file)
**Analogs found:** 8 / 8 integration points mapped

---

## File Classification

All work targets a single file. Integration points are classified by role and data flow within index.html.

| Integration Point | Role | Data Flow | Closest Analog (in index.html) | Match Quality |
|-------------------|------|-----------|-------------------------------|---------------|
| Editor topbar toggle button | topbar entry point | event-driven | `btn-theme`, `btn-runbook` (lines 383–392) | exact |
| Editor panel (forms area) | panel layout | request-response | `guide-overlay` + `guide-box` (lines 682–722) | role-match |
| Editor tabs (GUIDES / Node Cards) | tab switcher | event-driven | `.tab-row` + `showTab()` (lines 442–445, 1130–1135) | exact |
| GUIDES step editor form | CRUD form | CRUD | `form-data` provider forms (lines 820–833) | role-match |
| Node card editor form | CRUD form | CRUD | `form-data` provider forms (lines 820–833) | role-match |
| Inline confirmation dialog (Reset/Delete) | confirmation UI | event-driven | `import-confirm-area` (lines 824–831) | exact |
| i18n — new editor strings | i18n injection | request-response | `applyLang()` + `$t()` pattern (lines 1033–1107) | exact |
| localStorage save/restore | persistence | CRUD | `toggleTheme()` / `restoreImportedData()` (lines 1003–1006, 1854–1875) | exact |
| Live preview — GUIDES | read-only render | event-driven | `renderGuideStep()` (lines 1934–1996) | exact |
| Live preview — node cards | read-only render | event-driven | `applyLang()` (lines 1033–1107) | exact |
| Editor export button | utility | request-response | `exportJSON()` / `buildExportData()` (lines 1506–1517) | exact |
| Editor save-on-change | persistence | event-driven | `applyImportData()` (lines 1571–1588) | exact |

---

## Pattern Assignments

### Topbar Toggle Button (editor entry point)

**Analog:** Lines 383–392 — existing `btn-runbook`, `btn-theme`, `btn-lang`, `btnApiKey`

**Pattern** (lines 383–392):
```html
<button class="btn-topbar btn-runbook" onclick="toggleRunbookMode()" id="runbookBtn" title="Runbook 模式">
  <span id="runbookIcon">📋</span>
</button>
<button class="btn-topbar btn-theme" onclick="toggleTheme()" id="themeBtn" title="切換主題">
  <span id="themeIcon">☀️</span>
</button>
<button class="btn-topbar btn-lang" onclick="toggleLang()">
  <span>&#127760;</span><span id="langLabel"></span>
</button>
<button class="btn-topbar" onclick="openModal()" id="btnApiKey"></button>
```

**Insertion point:** Inside `<div class="topbar-right">` (line 372), add the editor toggle button BEFORE the existing buttons or between them. Follow the exact same `class="btn-topbar"` pattern with an `id="btnEditor"` and `onclick="toggleEditorMode()"`.

**Toggle state JS pattern** (lines 1109–1122 — `toggleRunbookMode`/`applyRunbookMode`):
```javascript
function toggleRunbookMode(){
  runbookMode = !runbookMode;
  localStorage.setItem('it_runbook', runbookMode);
  applyRunbookMode();
}
function applyRunbookMode(){
  document.body.classList.toggle('runbook-mode', runbookMode);
  const btn = document.getElementById('runbookBtn');
  const icon = document.getElementById('runbookIcon');
  if(btn) btn.classList.toggle('active', runbookMode);
  if(icon) icon.textContent = runbookMode ? '🤖' : '📋';
  if(btn) btn.title = runbookMode ? 'AI 模式' : 'Runbook 模式';
}
```

**Copy this pattern for `toggleEditorMode()` / `applyEditorMode()`:** flip a `let editorMode = false` global, toggle `active` class on `#btnEditor`, show/hide the editor panel vs tree-panel and chat-panel vs preview-panel using `element.style.display`.

---

### Editor Panel Layout (forms area + preview pane)

**Analog:** Lines 682–722 — guide overlay structure (shows how a full-screen panel is structured with header, body sections, footer)

**Key pattern for panel show/hide** — the guide overlay uses `.classList.add('open')` / `.classList.remove('open')` on an absolutely-positioned overlay. The editor panel approach differs: it hides `.tree-panel` and `.chat-panel` and shows a new `#editor-panel` div inline within `.content`. Follow the inline-style show/hide pattern used everywhere else:

```javascript
// Show editor mode
document.querySelector('.tree-panel').style.display = 'none';
document.querySelector('.chat-panel').style.display = 'none';
document.getElementById('editor-panel').style.display = 'flex';
document.getElementById('preview-panel').style.display = 'flex';

// Exit editor mode
document.querySelector('.tree-panel').style.display = '';
document.querySelector('.chat-panel').style.display = '';
document.getElementById('editor-panel').style.display = 'none';
document.getElementById('preview-panel').style.display = 'none';
```

**Content area grid pattern** (line 45):
```css
.content{display:grid;grid-template-columns:1fr 380px;flex:1;overflow:hidden}
```
The editor-panel + preview-panel replace the left and right columns. Add them as siblings of `.tree-panel` and `.chat-panel` within `.content`. Use `style="display:none"` initially and set `style="display:flex;flex-direction:column;overflow:hidden"` when active.

---

### Editor Tabs (GUIDES Editor / Node Cards Editor)

**Analog:** Lines 442–445 (HTML tab-row) + lines 1130–1135 (JS `showTab`)

**HTML pattern** (lines 442–445):
```html
<div class="tab-row">
  <button class="tab active" onclick="showTab('net',this)" id="tab-net"></button>
  <button class="tab" onclick="showTab('hw',this)" id="tab-hw"></button>
  <button class="tab" onclick="showTab('sw',this)" id="tab-sw"></button>
</div>
```

**JS pattern** (lines 1130–1135):
```javascript
function showTab(id,btn){
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  document.querySelectorAll('.tree-section').forEach(s=>s.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById('section-'+id).classList.add('active');
}
```

**For editor tabs:** Create a scoped version — `switchEditorTab(tabId, btn)` — that only targets tabs and sections within `#editor-panel`. The `.tab-row` / `.tab` / `.tab.active` CSS classes already exist at lines 48–50 and are reusable verbatim.

**CSS already defined** (lines 48–50):
```css
.tab-row{display:flex;gap:6px;margin-bottom:18px}
.tab{padding:5px 14px;border-radius:var(--radius);border:1px solid var(--border2);font-family:var(--mono);font-size:11px;color:var(--text3);cursor:pointer;transition:all .15s;background:transparent}
.tab.active{background:var(--bg3);color:var(--accent);border-color:var(--accent)}
```

**Sub-tab pattern for GUIDES tree selector (server/network/printer):** Same `.tab-row` structure nested inside the GUIDES Editor tab content area, with a separate `switchGuideDevice(device, btn)` function following the same show/hide pattern.

---

### Inline Confirmation Dialog (Reset to Defaults / Delete step / Delete card field)

**Analog:** Lines 824–831 — `import-confirm-area`

**Pattern** (lines 824–831):
```html
<div id="import-confirm-area" style="display:none;margin-top:10px;padding:10px;border:1px solid rgba(255,200,0,0.3);border-radius:6px;background:rgba(255,200,0,0.05)">
  <div id="import-filename" style="font-size:12px;color:var(--text2);margin-bottom:4px;word-break:break-all"></div>
  <div id="import-warning" style="font-size:12px;color:#ffca28;margin-bottom:8px"></div>
  <div style="display:flex;gap:8px">
    <button id="btn-import-confirm" onclick="confirmImport()" style="flex:1;padding:7px 0;background:rgba(255,200,0,0.15);color:#ffca28;border:1px solid rgba(255,200,0,0.4);border-radius:6px;cursor:pointer;font-size:13px"></button>
    <button id="btn-import-cancel" onclick="cancelImport()" style="flex:1;padding:7px 0;background:transparent;color:var(--text2);border:1px solid var(--border2);border-radius:6px;cursor:pointer;font-size:13px"></button>
  </div>
</div>
```

**JS show/hide pattern** (lines 1535–1554):
```javascript
// Show:
pendingImportData = data;
document.getElementById('import-confirm-area').style.display = 'block';
// Confirm:
applyImportData(pendingImportData);
pendingImportData = null;
document.getElementById('import-confirm-area').style.display = 'none';
// Cancel:
pendingImportData = null;
document.getElementById('import-confirm-area').style.display = 'none';
```

**For editor:** Create `id="editor-reset-confirm"` (Reset to defaults), `id="editor-step-delete-confirm"` (delete step), `id="editor-card-delete-confirm"` (delete card field) — each is a hidden div that becomes `display:block` on trigger and `display:none` on confirm/cancel. No browser `confirm()` — always use this inline pattern.

**Danger-level styling:** Use `var(--danger)` / `rgba(255,68,68,...)` for Reset and Delete confirmations (more severe than import's amber). Pattern: `border:1px solid rgba(255,68,68,0.3)` / `background:rgba(255,68,68,0.05)` / button `color:var(--danger)`.

---

### i18n — New Editor Strings

**Analog:** Lines 912–921 (end of I.zh) and lines 991–999 (end of I.en)

**Addition pattern — where to insert:**
- New keys go at the end of `I.zh` before the closing `}` (after line 921)
- Same keys go at the end of `I.en` before the closing `}` (after line 999)

**Injection pattern** (lines 1029–1031 — helper functions):
```javascript
function L(){ return I[lang]; }
function $t(id,v){ const e=document.getElementById(id); if(e) e.textContent=v; }
function $h(id,v){ const e=document.getElementById(id); if(e) e.innerHTML=v; }
```

**applyLang() extension pattern** (lines 1101–1105 — last block added in Phase 2):
```javascript
$t('modal-tab-data', T.dataTab); $t('btn-export-json', T.exportBtn);
$t('btn-import-json', T.importBtn);
$t('import-warning', T.importWarn);
$t('btn-import-confirm', T.importConfirmBtn);
$t('btn-import-cancel', T.importCancelBtn);
```

**For editor:** Append new `$t('btnEditor', T.editorBtn)` calls after line 1105, before `renderHistory()`. New i18n keys to add (both zh and en):
- `editorBtn` — topbar toggle label ("編輯模式" / "Editor")
- `editorTabGuides` — "GUIDES 編輯" / "GUIDES Editor"
- `editorTabCards` — "節點卡片" / "Node Cards"
- `editorReset` — "重設為預設" / "Reset to Defaults"
- `editorResetWarn` — "此操作將清除所有自訂內容，無法復原" / "This will clear all custom content and cannot be undone"
- `editorConfirm` — "確認重設" / "Confirm Reset"
- `editorCancel` — "取消" / "Cancel"
- `editorAddStep` — "新增步驟" / "Add Step"
- `editorDeleteStep` — "刪除步驟" / "Delete Step"
- `editorDeleteWarn` — "確認刪除此步驟？" / "Delete this step?"
- `editorSaveOk` — "✓ 已儲存" / "✓ Saved"

---

### localStorage Pattern

**Analog:** Lines 1003–1006 (global state reads) + `toggleTheme` (lines 1261–1264) + `restoreImportedData` IIFE (lines 1854–1875)

**Global state declaration pattern** (lines 1003–1006):
```javascript
let lang = localStorage.getItem('it_lang') || 'zh';
let theme = localStorage.getItem('it_theme') || 'dark';
let runbookMode = localStorage.getItem('it_runbook') === 'true';
let currentProvider = localStorage.getItem('it_provider') || 'claude';
```

**Save on change pattern** (lines 1261–1264):
```javascript
function toggleTheme(){
  theme = theme === 'dark' ? 'light' : 'dark';
  localStorage.setItem('it_theme', theme);
  applyTheme();
}
```

**For editor state:** Add `let editorMode = false;` in the global state block (after line 1012). Editor changes persist via the existing `applyImportData()` which calls `localStorage.setItem('it_import_data', JSON.stringify(data))` — no new key needed. The existing `restoreImportedData()` IIFE already handles page-load restore.

**it_ prefix convention:** All project localStorage keys use `it_` prefix: `it_lang`, `it_theme`, `it_runbook`, `it_provider`, `it_import_data`, `it_hist`, `it_key_*`, `it_model_*`.

---

### applyImportData() — Editor Save-on-Change

**Analog:** Lines 1571–1588 — `applyImportData(data)` (the canonical write path)

**Full function** (lines 1571–1588):
```javascript
function applyImportData(data) {
  activeGuides = data.guides;
  const nodeKeys = [
    'nIpTitle','nIpSub','nDnsTitle','nDnsSub','nCctvTitle',
    'nWifiTitle','nWifiSub','nIspTitle','nIspSub',
    'hwSTitle','hwSSub','hwNTitle','hwNSub','hwPTitle','hwPSub',
    'hwRmaTitle','hwRmaSub','hwMaintTitle','hwMaintSub','hwAssetTitle','hwAssetSub',
    'swAdTitle','swAdSub','swSqlTitle','swSqlSub','swExTitle','swExSub',
    'swOfficeTitle','swOfficeSub','swOlTitle','swOlSub',
    'swLogTitle','swLogSub','swEscTitle','swEscSub','swTicketTitle','swTicketSub'
  ];
  nodeKeys.forEach(function(k) {
    if (data.nodes.zh[k] !== undefined) I.zh[k] = data.nodes.zh[k];
    if (data.nodes.en[k] !== undefined) I.en[k] = data.nodes.en[k];
  });
  applyLang();
  localStorage.setItem('it_import_data', JSON.stringify(data));
}
```

**Editor save pattern:** On every `input` event in the editor forms, call `applyImportData(buildExportData())`. This reuses the existing write path verbatim — `buildExportData()` already reads from `activeGuides` and the current `I` object, so mutations made by the editor forms are captured automatically.

**Reset to defaults pattern** (from CONTEXT.md specifics):
```javascript
function editorResetToDefaults() {
  localStorage.removeItem('it_import_data');
  activeGuides = GUIDES;  // restore built-in reference
  // restore all node card I keys from GUIDES-era initial values
  // (built-in I.zh / I.en already have defaults; no mutation needed if we reload)
  applyLang();
  renderEditorPreview();
}
```

---

### Live Preview — GUIDES

**Analog:** Lines 1934–1996 — `renderGuideStep()`

**Core render pattern** (lines 1934–1945):
```javascript
function renderGuideStep() {
  const g = activeGuides[guideState.device];
  const step = g.steps[guideState.step];
  const total = g.steps.length;
  const cur = guideState.step + 1;
  const L2 = lang === 'zh' ? 'zh' : 'en';

  document.getElementById('guideDevice').textContent = g[L2].device;
  document.getElementById('guideStepCount').textContent = `Step ${cur} / ${total}`;
  document.getElementById('guideProgressBar').style.width = `${(cur/total)*100}%`;
  document.getElementById('guideStepTitle').textContent = step[L2].q;
  document.getElementById('guideStepDesc').textContent = step[L2].desc;
  // ...
}
```

**For GUIDES preview pane:** Create `renderGuidePreview(device, stepIndex)` that reads from `activeGuides[device].steps[stepIndex]` and writes into preview-panel DOM elements. This is a read-only variant of `renderGuideStep()` — same data path, different target element IDs. Call it on every form `input` event.

**Step structure to read from** (from GUIDES data at lines 1592+):
```javascript
// Each step: { zh:{q,desc}, en:{q,desc}, tech:{zh:[],en:[]}, no:..., yes:... }
// type3 step adds: type3:true, opt1, opt2, opt3, res1, res2, res3
// actionObj: { type:'action'|'resolved'|'escalate', zh:string, en:string }
```

---

### Live Preview — Node Cards

**Analog:** Lines 1033–1107 — `applyLang()` (already re-renders all node card text from current `I` object)

**Pattern:** After each `input` event in the node card editor forms, update `I.zh[key]` and `I.en[key]` directly, then call `applyLang()`. Since `applyLang()` already targets all node card DOM elements (e.g. `$t('n-ip-title', T.nIpTitle)` at line 1048), the tree panel is updated in real time.

The preview pane for node cards can simply be the actual `.tree-panel` shown in a read-only-styled container, or a scrollable mirror of it — `applyLang()` keeps it current with zero extra work.

---

### Export Button (reuse verbatim)

**Analog:** Lines 1506–1517 — `exportJSON()` and `buildExportData()`

**Full functions** (lines 1457–1517):
```javascript
function buildExportData() {
  const guidesData = typeof serializeGuides === 'function' ? serializeGuides() : null;
  const nodesData  = typeof serializeNodes  === 'function' ? serializeNodes()  : null;
  return { version: 1, guides: guidesData, nodes: nodesData };
}

function exportJSON() {
  const data = buildExportData();
  const json = JSON.stringify(data, null, 2);
  const blob = new Blob([json], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'it-diagnostic-data.json';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(a.href);
}
```

**For editor Export button:** `onclick="exportJSON()"` — call verbatim. No changes to these functions. Button styling: copy the `btn-export-json` button pattern from line 821.

---

### serializeNodes() — Node Card Key Scope

**Analog:** Lines 1491–1503 — `serializeNodes()` defines the exact 38 keys the editor must expose as form fields

**Complete key list** (lines 1492–1500):
```javascript
const keys = [
  'nIpTitle','nIpSub','nDnsTitle','nDnsSub','nCctvTitle',
  'nWifiTitle','nWifiSub','nIspTitle','nIspSub',
  'hwSTitle','hwSSub','hwNTitle','hwNSub','hwPTitle','hwPSub',
  'hwRmaTitle','hwRmaSub','hwMaintTitle','hwMaintSub','hwAssetTitle','hwAssetSub',
  'swAdTitle','swAdSub','swSqlTitle','swSqlSub','swExTitle','swExSub',
  'swOfficeTitle','swOfficeSub','swOlTitle','swOlSub',
  'swLogTitle','swLogSub','swEscTitle','swEscSub','swTicketTitle','swTicketSub'
];
```

**For node card editor forms:** Generate one form row per key (both zh + en text inputs). The node card editor must cover all 38 keys above. Group by tree section (Network: `nIp*`, `nDns*`, `nCctv*`, `nWifi*`, `nIsp*`; Hardware: `hwS*`, `hwN*`, `hwP*`, `hwRma*`, `hwMaint*`, `hwAsset*`; Software: `swAd*`, `swSql*`, `swEx*`, `swOffice*`, `swOl*`, `swLog*`, `swEsc*`, `swTicket*`).

Note: Array-type keys (`nIpSteps`, `nDnsSteps`, etc.) are NOT in `serializeNodes()` — those are stored separately in the full `I` object. Phase 3 CONTEXT D-13 says step-list arrays are edited via textarea (one line per bullet). These array keys DO need editor form fields but are NOT in the `serializeNodes` key list; they require separate handling in the editor's save path (mutate `I.zh[key]` / `I.en[key]` directly as arrays, then call `applyLang()`).

---

## Shared Patterns

### Modal Tab Pattern (provider tabs — for reference only)

**Source:** Lines 1383–1409 — `switchModalTab(tab, btn)` and lines 776–782 (HTML)

**Pattern** (lines 1383–1391):
```javascript
function switchModalTab(tab, btn){
  modalTab = tab;
  document.querySelectorAll('.provider-form').forEach(f=>f.style.display='none');
  document.querySelectorAll('.modal-tab').forEach(b=>b.classList.remove('active'));
  // ... set active
}
```

Note: The editor uses `.tab-row` / `.tab` (not `.modal-tab`) as decided in D-03. The `showTab()` at lines 1130–1135 is the closer analog.

### Inline Style Convention

**Source:** Lines 820–832 (form-data panel), line 824 (import-confirm-area)

All new elements use `style=""` attributes, not new CSS classes. The only CSS classes reused are pre-existing ones: `.btn-topbar`, `.tab-row`, `.tab`, `.tab.active`, `.tree-section`, `.tree-section.active`.

Exception: Truly new layout elements (editor-panel, preview-panel split) may add minimal CSS in the `<style>` block (line 11) only if inline styles cannot express the layout (e.g., CSS grid for the editor split).

### Global State Block

**Source:** Lines 1003–1012

New global variables for the editor follow the same declaration style:
```javascript
let editorMode = false;          // after line 1012
let editorDevice = 'server';     // active GUIDES sub-tree selector
let editorStepIndex = 0;         // currently selected step in GUIDES editor
```

---

## No Analog Found

All integration points have close analogs in the existing codebase. No files or patterns require falling back to RESEARCH.md.

| Pattern | Reason for close analog |
|---------|------------------------|
| Step list + side form layout | The guide overlay (lines 682–722) uses a similar left-list / right-detail split conceptually; adapt with inline flex styling |
| Routing dropdown (yes/no outcomes) | No existing dropdown with dynamic options; populate using `activeGuides[device].steps` keys at render time — straightforward JS, no external pattern needed |

---

## Metadata

**Analog search scope:** index.html (single file; all CSS lines 11–365, HTML lines 366–841, JS lines 843–end)
**Sections scanned:** topbar HTML (~line 372–393), tab-row HTML+JS (~442–445, 1130–1135), form-data panel (~820–833), I.zh/I.en (~844–1001), global state (~1003–1031), applyLang (~1033–1107), toggleTheme/toggleRunbookMode (~1109–1122, 1261–1270), buildExportData/serializeNodes/exportJSON (~1440–1517), applyImportData (~1571–1588), GUIDES const (~1591+), restoreImportedData IIFE (~1854–1875), renderGuideStep (~1934–1996)
**Pattern extraction date:** 2026-06-16
