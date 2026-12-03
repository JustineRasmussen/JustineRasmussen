# Justine Rasmussen | Professional portfolio

**Turning strategy into delivery and technology into impact.**

[Open the portfolio](https://justinerasmussen.github.io/JustineRasmussen/) · [LinkedIn](https://www.linkedin.com/in/justine-rasmussen/)

This portfolio demonstrates technical program delivery, continuous improvement, servant leadership, product decision-making and enterprise AI. The interactive applications illustrate how coordinated execution, clear reporting and practical workflow improvements can help teams deliver better outcomes.

## Interactive demonstrations

| Project | Focus |
| --- | --- |
| [Delivery Pulse](https://justinerasmussen.github.io/JustineRasmussen/delivery-pulse.html) | Sprint analytics, delivery intelligence and leadership reporting |
| [AI Impact Report](https://justinerasmussen.github.io/JustineRasmussen/ai-impact-report.html) | AI portfolio visibility, strategic alignment, efficiency and modeled business value |
| [Bug Intake Workflow](https://justinerasmussen.github.io/JustineRasmussen/bug-intake-workflow.html) | Process improvement, structured bug intake and traceable ticket creation |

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

## AI Impact Report

[Open the interactive application](https://justinerasmussen.github.io/JustineRasmussen/ai-impact-report.html).

A public adaptation of an executive reporting application personally designed and built to connect AI initiatives to delivery progress, engineering effort and business impact. The public edition replaces enterprise data and integrations with a fictional portfolio.

### Explore the report

- Switch between annual reporting snapshots and filter the portfolio by function and status.
- Compare modeled year-to-date savings, current-year opportunity and full-year projections. Review value across Engineering, Business and Operations.
- Explore the strategic M1 → M2 → M3 hierarchy, with expandable supporting delivery records, leadership targets and progress rollups.
- Compare manual and AI-assisted effort, weighted efficiency, quarterly launch timelines and cumulative value trends.
- Switch between initiative cards and table views; consult the report guide for calculation definitions and carryover treatment.

### Implementation and scope

The portfolio edition is a standalone browser report with embedded fictional records and deterministic calculations. The browser hierarchy interactions were recreated from the report's design specification; live integrations, internal identifiers and token-based refresh were removed. Savings are modeled illustrations rather than independently verified realized financial benefits. No live AI model or credentials are required.

## Bug Intake Workflow

[Open the interactive application](https://justinerasmussen.github.io/JustineRasmussen/bug-intake-workflow.html).

A simulation of a Slack-to-Jira workflow designed to improve manual bug intake, reduce missed reports, and produce more consistent data for trend analysis. It showcases process improvement and workflow design, not AI engineering.

### Explore the workflow

- Post a message with a bug-related keyword in the mock Slack channel.
- Accept the bot's prompt and complete a structured intake form.
- Review a possible duplicate when matching fictional records exist. Duplicate detection is a proposed enhancement demonstrated here, not a claim of live implementation.
- Create a new ticket or link a matching existing ticket; see confirmation in the original thread.
- Review the mock Jira queue and dynamic reporting by product area and severity.

The simulation uses rule-based keyword matching and fictional ticket data. There are no live Slack or Jira connections, and session changes reset on reload.

## Run locally and publish

Open `index.html` in a browser and choose **Explore interactive demos**, or open a demo HTML file directly. This site lives in `docs/` in the existing `JustineRasmussen/JustineRasmussen` public profile repository. GitHub Pages source remains `main` / `/docs`.

| File | Purpose |
| --- | --- |
| `index.html` | Portfolio homepage, professional approach and guiding principle |
| `delivery-pulse.html` | Delivery Pulse interactive dashboard and case study |
| `ai-impact-report.html` | AI Impact Report portfolio edition |
| `bug-intake-workflow.html` | Interactive bug intake simulation |
| `README.md` | This technical overview in `docs/` |
| `.nojekyll` | Static GitHub Pages marker; retain when publishing |

Upload individual changed files directly into `docs/`, keeping their existing names. Do not upload a containing folder into `docs/`. The root `README.md` is the separate GitHub profile introduction.

## Scope and privacy

All demonstration records are fictional. The public editions operate without live employer connections or credentials, and any modeled results are illustrative rather than actual enterprise outcomes. Proposed functionality is identified separately from the workflows and reporting applications that inspired the demonstrations.

[Portfolio homepage](https://justinerasmussen.github.io/JustineRasmussen/) · [LinkedIn](https://www.linkedin.com/in/justine-rasmussen/) · [GitHub](https://github.com/JustineRasmussen)
