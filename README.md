# AI Transformation Center

An interactive, single-file demo that shows how **redesigning core workflows around AI**
drives measurable business outcomes — not just "add a chatbot," but re-architecting
who does what so AI handles the routine 80% and people own judgment, exceptions, and
relationships.

Open [index.html](index.html) in any browser. No build, no dependencies, works offline.

## What it demonstrates

Six high-volume workflows from a mid-market enterprise —
**plus your own** (see the custom builder below):

| Workflow | Function | Before → AI-mature |
|---|---|---|
| **Customer Support** | Service Ops | 26 hr → 3.2 hr cycle, CSAT 74 → 89 |
| **Invoice Processing** | Finance / AP | 72 hr → 6 hr cycle, on-time pay 82% → 98% |
| **Proposal Generation** | Sales / RevOps | 40 hr → 5 hr cycle, win rate 22% → 31% |
| **Candidate Screening** | HR / Talent | 96 hr → 8 hr cycle, quality-of-hire 61 → 78 |
| **Contract Review** | Legal / Procurement | 120 hr → 14 hr cycle, clause accuracy 80% → 96% |
| **Content Production** | Marketing / Brand | 56 hr → 6 hr cycle, engagement 48 → 64 |

### Build your own scenario

Click **＋ Add your own workflow** to open the builder. Enter just the four numbers you
already know — workflow name, monthly volume, today's cycle time, and today's cost per
case (function/team is optional). The model infers the AI-mature targets — quality,
error rate, team size, and investment — from the ratios that hold across the built-in
workflows, then constructs the entire dashboard: KPIs, charts, step timeline, investment
roadmap, and business case. Drag the adoption dial to explore. A **Fill sample values**
button seeds a Claims Processing example to try it instantly.

Drag the **AI adoption dial** (or use the presets: Today / Pilot / Scaled / Mature)
and watch everything recompute live:

- **KPI tiles** — cycle time, cost per case, quality, error rate, annual savings, capacity redeployed
- **Rollout line chart** — an S-curve adoption ramp over 12 months
- **Before-vs-after bars** — per-case cost, quality, and error rate
- **Workflow step timeline** — each step shows its duration collapsing and its owner shifting
  from *human → hybrid → AI* as adoption rises
- **Investment roadmap** — the four phases (Foundation → AI-Assisted → AI-Owned →
  Self-Improving) with the specific investments each requires; the active phase lights
  up based on where the adoption dial lands
- **Business case** — gross savings, net year-1 return, payback period, and ROI multiple

## The point

The story isn't automation for its own sake. It's that workflow-level AI transformation
**compounds**: faster cycles *and* lower cost *and* higher quality *and* freed human
capacity — all at once, and all traceable to a transparent model rather than a slide.

## How it's built

- Single `index.html`, ~500 lines, vanilla JS + hand-authored SVG charts.
- Every number is derived live from a small model (`WORKFLOWS`): a pre-AI baseline
  and an AI-mature target per workflow, interpolated by adoption with a mild ease curve.
- Charts, colors, and dark mode follow a validated, colorblind-safe data-viz palette
  (single axis, direct labels, legend + hover on every chart).
- Toggle light/dark with the **◐ Theme** button.

Figures are illustrative and reflect typical mid-market ranges — the goal is to convey
the *shape and magnitude* of the opportunity, not to quote a guarantee.
