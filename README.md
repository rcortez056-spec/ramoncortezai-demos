# Ramon Cortez AI — Cybersecurity Demo Suite

Live browser demos showcasing autonomous AI agents for cybersecurity operations. Built with vanilla HTML/CSS/JS — no frameworks, no backends, no dependencies. Open any file directly in a browser.

---

## Demos

### ⬡ ARS — Autonomous Reasoning System
**`ars-demo.html`**

The ceiling-level demo. An AI that reasons through cybersecurity threats step by step — out loud, in real time — then makes autonomous decisions with zero human input.

**What it shows:**
- 5-step reasoning chain per threat: Domain Age → DKIM → SPF → Payload Analysis → Confidence Score
- Autonomous verdicts: **BLOCK / QUARANTINE / ESCALATE / CLEAR**
- Full explainability — every decision shows its reasoning trail
- Immutable reasoning ledger at the bottom (append-only, hash-chained)
- 5 real threat templates cycling every 8.5 seconds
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

## How to Run

Just open the HTML files. No build step, no server, no install.

```bash
# Open in your default browser
open avengers-soc.html
open ars-demo.html
```

Or drag either file into any browser window.

---

## Tech Stack

- Vanilla HTML5 / CSS3 / JavaScript (ES6+)
- Google Fonts (Space Grotesk, Inter, JetBrains Mono)
- Zero external dependencies beyond fonts
- Canvas API for the SOC threat chart
- CSS custom properties for theming

---

## About

Built by Ramon Cortez — systems architect building autonomous AI infrastructure for cybersecurity and digital security operations.

Connect: [linkedin.com/in/ramon-cortez-a227a2112](https://linkedin.com/in/ramon-cortez-a227a2112)
