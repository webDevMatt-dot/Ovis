# OVIS Living Property — Real Estate Intelligence Platform

A working prototype of a real estate intelligence platform for **OVIS Living Property**, built by **Neeps IT**. The demo covers property investment, client and investor management, and market-specific legal workflows across four African markets: Lagos 🇳🇬, Accra 🇬🇭, Nairobi 🇰🇪, and Johannesburg 🇿🇦.

> **Status: prototype / sample data.** Prices, yields, and legal terminology are grounded in 2026 market research, but every listing is illustrative. Not production data.

## What's here

| File | Description |
|------|-------------|
| `index.html` | The clickable prototype (single self-contained file — no build, no install) |

## Running the demo

Open `index.html` in any modern browser. Keep the machine online — property photos load from the web. Everything else runs locally with no backend.

### Modules

- **Dashboard** — portfolio value, pipeline, and market performance with live charts
- **CRM & Pipeline** — contacts with AI lead scoring, drag-and-drop deal kanban
- **Property Management** — listings with real market pricing, dual-currency display, title status
- **Due Diligence** — market-specific legal workflows (C of O / Governor's Consent, Article 266 leasehold caps, Ardhisasa searches, Deeds Office transfers)
- **Documents** — version control, permissions, audit trail
- **Investor Portal** — client-facing view with transaction tracking and document vault

### Deliberate demo scenarios

Two listings are flagged to show the platform catching real legal risk:

- **Eleko Plot 47 (Lagos)** — genuine title and gazette, but estate layout unverified against the state's approved schedule
- **Bogani Park House (Nairobi)** — freehold title with a non-citizen buyer, blocked under Article 65 of the Kenyan Constitution

## Tech

Single-file HTML, vanilla JavaScript, and Chart.js (via CDN). No framework, no build step.

## Publishing to GitHub Pages (optional)

With `index.html` at the repo root, enable Pages under **Settings → Pages → Deploy from branch → main / root**. The demo will be live at `https://webdevmatt-dot.github.io/Ovis/`.

---

© 2026 Neeps IT. Prototype prepared for OVIS Living Property.
