# Justine Rasmussen | Professional portfolio

An independent professional portfolio for technical product management, technical program management, Scrum leadership, fintech, and enterprise AI.

## Delivery Pulse

[Open the interactive application](https://justinerasmussen.github.io/JustineRasmussen/delivery-pulse.html) (available after GitHub Pages is enabled).

Delivery Pulse demonstrates a product approach to sprint intelligence and human-reviewed leadership reporting. It uses three fictional engineering teams and twelve synthetic work items. Try a healthy sprint, a critical cross-team dependency, or a capacity-constrained scenario. Change team capacity, item estimates, statuses and sprint day to explore how risk signals and portfolio metrics respond. Regenerate, edit and review the leadership summary before copying or exporting it.

### Design choices

- Static HTML, CSS and JavaScript: no dependencies, server, account, API keys or installation.
- Explicit, explainable calculations; this version does not call an AI model.
- Human review is required before export. A metrics change invalidates the current summary.
- No real-world delivery forecasts, financial transactions, or individual performance ratings.
- Local state resets on reload. No analytics or data collection.

### Run locally

Open `index.html` in a browser, then click **Try Delivery Pulse**. You can also open `delivery-pulse.html` directly. For a local HTTP server, run `python -m http.server 8000` in this directory, then open `http://localhost:8000`.

### Publishing

This website lives in `docs/` inside the existing `JustineRasmussen/JustineRasmussen` profile repository. Preserve the root `README.md`. In Settings > Pages, choose Deploy from a branch, `main`, and `/docs`.

[Portfolio homepage](https://justinerasmussen.github.io/JustineRasmussen/) (available after deployment).

### Project files

- `index.html`: professional landing page
- `delivery-pulse.html`: standalone interactive demo and case study
- `README.md`: project documentation

### Scope and privacy

This is an independent, AI-assisted development demonstration inspired by professional experience. All data and scenarios are fictional. No employer-owned source, private APIs, customer records, screenshots, or proprietary business rules are included. The initial version is a rules-based prototype. Potential future secure connectors and LLM-supported drafting are not implemented.

[LinkedIn](https://www.linkedin.com/in/justine-rasmussen/) | [GitHub](https://github.com/JustineRasmussen)
