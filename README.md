# Ramon Cortez AI — AI Systems Demo Suite

Live browser demos showcasing autonomous AI agents for cybersecurity operations. Built with vanilla HTML/CSS/JS — no frameworks, no backends, no dependencies. Open any file directly in a browser.

**Live:** [ramoncortezai-demos.vercel.app](https://ramoncortezai-demos.vercel.app)

---

## Demos

### ⬡ ARS — Autonomous Reasoning System
**`ars-demo.html`**

The ceiling-level demo. An AI that reasons through cybersecurity threats step by step — out loud, in real time — then makes autonomous decisions with zero human input.

**What it shows:**
- 5-step reasoning chain per threat: Domain Age → DKIM → SPF → Payload Analysis → Confidence Score
- Autonomous verdicts: **BLOCK / QUARANTINE / ESCALATE / CLEAR**
- Full explainability — every decision shows its reasoning trail
- Simulated reasoning ledger at the bottom (the hashes shown are random demo values, not a real chain)
- 5 scripted threat templates cycling every 8.5 seconds (nothing is analyzed live)
- Live stats: threats analyzed, blocks, clears, avg confidence, ledger entries

**Design:** Deep space black + electric gold. Deliberately minimal — the reasoning chain IS the UI.

---

### 🛡 Avengers SOC — Security Operations Dashboard
**`avengers-soc.html`**

Three AI systems unified into one live command center. Real-time threat feed, live chart, and audit trail — all running autonomously.

**What it shows:**
- **Email Threat Detector** (cyan) — classifies inbound email threats
- **Sentinel Guard Engine** (pink) — behavioral anomaly detection
- **Immutable State Ledger** (lime) — append-only audit chain
- Live threat severity chart (canvas)
- Hash-chain audit trail updating every 2.5 seconds

**Design:** High-contrast, colorful, eye-catching. Built to stop a decision-maker mid-scroll.

---

### 🔗 GitBridge AI — Natural Language GitHub Interface
**`gitbridge-demo.html`**

Talk to your repo like it's a teammate. Ask in plain English — the agent parses intent, routes the query, and shows the action log live.

**What it shows:**
- Natural language query interface for GitHub repos
- Intent parsing and routing (commits, diffs, branches, issues)
- Live action log showing agent reasoning steps
- Simulated mode (no token required for demo)

**Design:** Dark terminal aesthetic with green accent.

---

### 👁 UNIT-01 — Agent Face
**`agent-face.html`**

An interactive wireframe mesh AI face with cursor-tracking pupils, animated circuit traces, and a state machine. Pure SVG — zero frameworks, zero canvas.

**What it shows:**
- Cursor-tracking pupils in real time
- Animated circuit trace patterns
- State machine: **IDLE / THINKING / ALERT**
- Zero-dependency SVG rendering

**Design:** Minimal dark field, electric blue mesh — built to feel alive.

---

### 🔒 Airlock — Egress & API Action Firewall
**`airlock-demo.html`**

Intercepts every outbound agent API call before it fires — scoring it against a threat rules engine. Every verdict is logged to a tamper-evident immutable ledger.

**What it shows:**
- Real-time interception of outbound API calls
- Threat scoring rules engine: **BLOCK / QUARANTINE / ALLOW**
- SHA-256 hash-chained immutable verdict ledger
- Live call feed with risk scores and action log

**Design:** Dark background, red/orange accent — urgency and control.

---

### 📋 Public Ledger Verifier — Transparency Portal
**`public-ledger.html`**

External-facing audit interface. Clients, compliance reviewers, and grant auditors can verify any claim hash against the tamper-evident SHA-256 hash-chained immutable ledger in real time.

**What it shows:**
- Paste any claim hash → instant chain verification with full record
- Live audit ledger with rolling entries (BLOCK / ALLOW / QUARANTINE)
- Chain integrity banner — confirms no tampering detected
- Stats: total entries, blocked, allowed, quarantined, integrity %
- Click any hash in the table to auto-load it into the verify input

**Design:** Lime (#b8ff00) accent on deep black — trust, transparency, and precision.

---

## How to Run

Just open the HTML files. No build step, no server, no install.

```bash
open index.html
```

Or visit the live suite at [ramoncortezai-demos.vercel.app](https://ramoncortezai-demos.vercel.app).

---

## Tech Stack

- Vanilla HTML5 / CSS3 / JavaScript (ES6+)
- Google Fonts (Space Grotesk, JetBrains Mono)
- Zero external dependencies beyond fonts
- Canvas API for the SOC threat chart
- CSS custom properties for theming
- SHA-256 hash-chain simulation for audit ledgers

---

## About

**Ramon Cortez — AI Architect**

I build structured, scalable AI systems for real-world operations. My focus is autonomous agent infrastructure — multi-agent pipelines, state management, threat reasoning, and tamper-evident audit systems — deployed as production-ready demos and client-facing tools.

Based in San Diego. 60+ agents built on Relevance AI. 22+ live demos. Certifications across Microsoft, Google, IBM, and NVIDIA.

Everything in this suite runs entirely in the browser — no backend, no server, no install. The goal is to show what autonomous AI infrastructure looks like in practice, not in theory.

Connect: [linkedin.com/in/ramon-cortez-a227a2112](https://linkedin.com/in/ramon-cortez-a227a2112)
