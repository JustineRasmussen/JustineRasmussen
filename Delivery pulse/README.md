# Justine Rasmussen | Professional portfolio

An independent professional portfolio for technical product management, technical program management, Scrum leadership, fintech, and enterprise AI.

## Delivery Pulse 2.3

[Open the interactive application](https://justinerasmussen.github.io/JustineRasmussen/delivery-pulse.html).

Delivery Pulse is an interactive sprint analytics product with six fictional sprint snapshots, three teams, nine developers, and 298 generated tickets. It combines planning, execution, time tracking, and quality data. No sign-in or API keys are needed.

### Explore the dashboard

- Start with six headline sprint metrics immediately below the scope filters. Review compact, full-width Top successes (completed increments grouped by six fictional project epics). After delivery signals and the leadership update, review ranked Next focus rows (unfinished work, forward backlog and epic deadline checks) directly above the product case study. Expand additional projects and supporting evidence when needed.

- Switch sprints, teams, and developers; compare committed points, delivered velocity, and say/do ratio across sprints.
- Review individual planned and logged utilization, and change net capacity to simulate PTO or availability changes.
- Inspect estimated vs. logged hours, average days in the exact In Progress state, status distribution, open bugs by priority, and open/closed SLA breaches.
- Filter and sort the issue explorer by status, type, priority, SLA, and search terms. Open a ticket to inspect dates and status history. Export filtered issues or capacity as CSV.
- Generate, edit, and approve an evidence-backed leadership update. Scope or capacity changes invalidate prior approval.

### Metric decisions

- Velocity includes all completed points. Say/do includes only original commitments completed divided by original commitments. Added scope is separate.
- Planned load uses full sprint net available hours; actual utilization uses elapsed weekday-adjusted net capacity. This is a planning signal, not an employee score.
- Completed effort variance compares logged hours to estimates for completed issues only. Unfinished work is separate.
- In Progress time uses the actual synthetic status history, excluding blocked/review intervals. Sprint snapshots use calendar-day dates and are independent. Unfinished tickets are carryover candidates, not a guarantee of future assignment; in-flight candidates can still complete.
- Fictional bug resolution SLAs: P1 1 calendar day, P2 3 days, P3 7 days. The due date is inclusive. Misses include open overdue and resolved late bugs. Open bugs not yet due are excluded from the due/closed SLA denominator.
- Six fictional epics map all existing tickets to a project and due date. Each snapshot has 18 distinct future planned records (two upcoming sprints, scoped by team and developer); these are separate from actual sprint metrics and never use future actual ticket statuses. Successes rank by completed points, then ticket count. Next focus ranks overdue P1, deadline by current sprint end, other unresolved P1/overdue bugs, deadline by next sprint end, blockers, unfinished work, then planned work; ties use due date, planned priority, remaining points and name. Both summaries are included in the editable leadership draft. Timing checks flag planned sprint starts after an epic due date or sprint windows spanning it; a human must validate whether those items are milestone scope or post-release work.
- Sprint/team/developer filters scope all metrics and the overview; issue filters scope the detail table and its export only. Historical velocity trends keep the team/developer scope across sprints.

### Implementation and validation

Static HTML, CSS and JavaScript. Calculations are deterministic and explainable; no live AI model, external data connectors, tracking, or persistent storage. Local what-if edits reset on reload. Test reconciliation between ticket and sprint totals, history ordering, filters, report review state, downloads, and responsive layout.

### Run locally and publish

Open `index.html` in a browser and choose **Try Delivery Pulse**, or open `delivery-pulse.html` directly. This site lives in `docs/` in the existing `JustineRasmussen/JustineRasmussen` public profile repository. Preserve the root profile `README.md`. GitHub Pages source remains `main` / `/docs`. Upload the updated `docs` folder contents in their existing paths.

- `index.html`: portfolio homepage
- `delivery-pulse.html`: standalone dashboard and case study
- `README.md`: project documentation
- `.nojekyll`: static Pages marker

[Portfolio homepage](https://justinerasmussen.github.io/JustineRasmussen/)

### Scope and privacy

All records are fictional and the code is independently developed with AI assistance. No employer code, private APIs, customer records, screenshots, or proprietary business rules are included. The demo is rules-based, not a live AI agent; no real delivery outcomes are claimed.

[LinkedIn](https://www.linkedin.com/in/justine-rasmussen/) | [GitHub](https://github.com/JustineRasmussen)
