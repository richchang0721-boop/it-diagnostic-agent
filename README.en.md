**English** | [繁體中文](README.md)

# IT Diagnostic Agent — Smart IT Troubleshooting Assistant

> Interactive decision tree + guided deep diagnosis + AI — free, open-source, built for IT engineers

![License](https://img.shields.io/badge/license-MIT-green)
![Static](https://img.shields.io/badge/deploy-static%20HTML-blue)
![Multi-LLM](https://img.shields.io/badge/LLM-Claude%20%7C%20Gemini%20%7C%20OpenAI%20%7C%20Ollama-orange)

---

## Features

- **Interactive Decision Tree** — Network, Hardware, Software diagnostic modules
- **Guided Deep Diagnosis** — Step-by-step YES/NO flow, perfect for 3am troubleshooting
- **Decision Tree Editor** — Add/edit diagnostic content via forms, no coding required
- **Runbook Mode** — Hide AI panel, pure decision tree for enterprise SOP demos
- **Multi-Model Support** — Claude, Gemini, OpenAI-compatible, Ollama local models
- **Ollama Setup Guide** — Confirmation checklist when switching to local model
- **Dark / Light Theme** — One-click toggle, saved automatically
- **Zero-dependency** — Pure static HTML, no backend required
- **Traditional Chinese / English** bilingual interface

---

## Guided Deep Diagnosis

Click the **🔍 Deep Diagnosis** button to enter guided step mode:

- **Step-by-step YES/NO questions** — one question at a time, no information overload
- **Expandable technical details** — commands, cable color codes, beep codes, etc.
- **Three result types**:
  - ✓ **Resolved** — Root cause found, fix steps provided
  - → **Recommended Action** — Intermediate result, continue or Ask AI
  - ⚠ **Escalate** — Beyond L1 scope, includes what to prepare for L2
- **Back button** — Step back if you went the wrong way
- **Ask AI button** — Sends current diagnostic context directly to AI chat

### Supported Deep Diagnosis Scenarios

| Scenario | Steps | Coverage |
|----------|-------|----------|
| 🖥️ PC/Server Won't Boot | 8 steps | Power → PSU → POST/Beep → RAM → Board visual → Minimal config → CMOS reset |
| 🌐 Network Disconnection | 8 steps | Scope → Link light → Cable tester/568B → IP → Ping gateway → Ping 8.8.8.8 → DNS |
| 🖨️ Printer Not Printing | 8 steps | Power → Jam/supplies → Ping IP → Print queue → Test from other PC → Self-test → Driver → GPO |

---

## Decision Tree Editor

Click the **Editor** button in the topbar to edit all diagnostic content directly in the browser — **no code changes required**. This lets any IT staff maintain and extend the diagnostic flows without relying on a developer.

### Editor Interface

In editor mode, the main view switches to an editor on the left + live preview on the right, with two tabs:

- **GUIDES Editor** — edit the guided deep-diagnosis steps
- **Node Cards Editor** — edit the text content of decision tree cards

### GUIDES Step Editing

- **Add, delete, and rename GUIDES Books**, no longer limited to server, network, and printer
- Customize bilingual Book titles and device labels
- **Add / delete / reorder** steps (▲▼ move up/down)
- Edit each step's question, description, and technical details in both zh and en
- **Routing via dropdown** (go to next step / jump to a specific step / show result) — prevents typos
- Technical details edited in a textarea, one item per line

### Node Card Editing

- **Add, delete, and reorder** Network / Hardware / Software nodes
- Edit badges, colors, titles, descriptions, and step lists in both languages
- Add or remove detail groups for cards with multiple troubleshooting sections
- Create **directed connections** between nodes with bilingual labels
- Link any node to any GUIDES Book
- Click a connection in the main decision tree to jump to its target node
- Reflected instantly in the preview pane

### Linking a Decision-Tree Node to a GUIDES Book

1. Click **Editor** in the top-right corner.
2. Open **GUIDES Editor** and create or select a Book. Set its bilingual title and edit its steps.
3. Switch to **Node Cards** and select the decision-tree node from the left-hand list.
4. In the right-hand form, find the **Deep Diagnosis / Guide** dropdown and select the target GUIDES Book.
5. The change is saved automatically. Exit editor mode and expand the node to see the **🔍 Deep Diagnosis** button.
6. Click the button to begin at the first step of the selected Book.

> Linking a node to a GUIDES Book is different from creating a directed node connection: the former starts a guided diagnosis workflow, while the latter navigates to another tree node.

### Live Preview

- The right pane shows the **actual rendered output** (WYSIWYG)
- **Updates on every keystroke** — no save button needed
- Follows the current language toggle (zh / en)

### Safety Features

- All edits **auto-save** to browser localStorage — survive page refresh
- **Deleting steps** requires confirmation (destructive action)
- **"Reset to Defaults"** button: one-click clear all custom content and restore the original
- Editor content can be **exported as versioned JSON** for backup or sharing (current format: version 2; version 1 imports remain supported)

### Export / Import (Settings → Data tab)

- **Export JSON** — download all current diagnostic content as `it-diagnostic-data.json`
- **Import JSON** — upload a JSON file to replace existing content, with filename confirmation and validation (format / version / fields)

> Design principle: users can only edit "diagnostic content" (card text, steps); UI strings and button labels stay locked to prevent accidental interface breakage.

---

## Supported AI Models

| Provider | Notes | API Key |
|----------|-------|---------|
| Claude (Anthropic) | Default, best diagnostic quality | ✅ Required |
| Gemini (Google) | Fast, cost-efficient | ✅ Required |
| OpenAI-compatible | Works with Kimi, Groq, DeepSeek, etc. | ✅ Required |
| **Ollama (Local)** | Fully offline, zero cost, data stays on-premise | ❌ Not needed |

### Recommended Local Models

| Model | Params | Use Case |
|-------|--------|----------|
| Gemma 3 12B | 12B | Personal use, fast |
| Gemma 3 72B | 72B | High quality, needs more VRAM |
| Gemma 4 E2B / E4B | 2B / 4B | Low-resource, lightweight |
| Qwen3 8B | 8B | Chinese-optimized |
| Qwen3.6 35B-A3B | 35B | High quality MoE, efficient |

---

## Enterprise Deployment — 3 Phases

### Phase 1: Runbook Mode Only
Click the 📋 button to enable Runbook Mode — hides AI panel.
- Zero security risk, no external connections
- Pair with Guided Deep Diagnosis for new staff independence

### Phase 2: Cloud LLM (Low-sensitivity cases)
Good for: Printers, Outlook, DNS, Wi-Fi, NAS.
**Never input**: passwords, IP tables, AD admin accounts, VPN configs.

### Phase 3: Local Model (High-security environments)
Run Ollama on-premise — data never leaves the company network.

---

## Quick Start

### GitHub Pages (Recommended)
1. Fork this repository
2. Settings → Pages → Source: `main` branch
3. Visit `https://your-username.github.io/it-diagnostic-agent`

### Run Locally
```bash
git clone https://github.com/richchang0721-boop/it-diagnostic-agent.git
open index.html
```

---

## Ollama Setup

### Local Deployment
```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull models
ollama pull gemma3:12b
ollama pull qwen3:8b
ollama pull gemma4:e2b

# Start service
ollama serve
# Endpoint: http://localhost:11434
```

### LAN Deployment (Company-wide)
```bash
# Allow external connections
export OLLAMA_HOST=0.0.0.0
ollama serve

# Client endpoint: http://192.168.x.x:11434
```

### Access Control Options

| Method | Description | Complexity |
|--------|-------------|------------|
| Network isolation | Bind Ollama to internal IP only | ⭐ Easy |
| VPN control | Requires VPN, integrates with AD | ⭐⭐ Medium |
| Nginx + Basic Auth | Reverse proxy with password | ⭐⭐ Medium |
| OpenID / LDAP | AD account integration, enterprise-grade | ⭐⭐⭐ Complex |

---

## Coverage

### Network
- CCTV / IP Camera / NVR (PoE, offline cameras, remote access)
- Wi-Fi / AP / 802.1X authentication
- DNS resolution failures
- ISP outages and failover

### Hardware
- Server / PC (POST failures, boot issues, performance)
- NAS (RAID degradation, SMB/NFS access)
- Printers (network printing, drivers, Print Spooler)

### Software
| System | Coverage |
|--------|----------|
| Active Directory | Account lockout, GPO, DC replication, FSMO transfer |
| SQL Server | Connection failures, performance, backup/restore |
| Exchange Server | Mail queue, SPF/DKIM, migration to M365 |
| Office | Deployment, KMS licensing, repair |
| Outlook | Autodiscover, OST repair, OAuth 2.0 |

---

## Troubleshooting

### Ollama `Failed to fetch`

This is caused by Ollama's CORS (Cross-Origin Resource Sharing) restriction. By default Ollama blocks cross-origin requests, so when the browser (especially an HTTPS GitHub Pages page) tries to call the local Ollama API, it gets blocked.

**Solution**: Set the `OLLAMA_ORIGINS` environment variable to allow cross-origin connections.

**Windows (PowerShell)**
```powershell
# Temporary
$env:OLLAMA_ORIGINS="*"
ollama serve

# Permanent
[System.Environment]::SetEnvironmentVariable('OLLAMA_ORIGINS', '*', 'User')
```

**macOS / Linux**
```bash
OLLAMA_ORIGINS="*" ollama serve
```

**macOS (permanent)**
```bash
launchctl setenv OLLAMA_ORIGINS "*"
```

Restart the Ollama service after setting it.

> Security note: `OLLAMA_ORIGINS="*"` allows all origins, fine for personal or internal network use. For production, specify the origin instead, e.g. `OLLAMA_ORIGINS="https://your-domain"`.

### Local Ollama blocked over HTTPS

GitHub Pages serves over HTTPS, and browser security blocks HTTPS pages from calling HTTP local endpoints (Mixed Content).

**Solution**:
- Download `index.html` and open it locally (`file://` or `http://localhost`)
- Or set up an HTTPS reverse proxy for your Ollama server

---

## License

MIT License — free to use, modify, and use commercially

---

## Resources

- [Anthropic API](https://console.anthropic.com)
- [Gemini API](https://aistudio.google.com)
- [Ollama](https://ollama.com)
- [Live Demo](https://richchang0721-boop.github.io/it-diagnostic-agent)
