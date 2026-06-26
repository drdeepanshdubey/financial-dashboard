# DELTA — SaaS Financial Intelligence Dashboard

An interactive, single-file dashboard analysing 12 SaaS companies across 60
months (2021–2025). Built from the DELTA financial dataset. No build step —
open `index.html` in any browser.

## What it shows
- **Rule-of-40 leaderboard** — growth + profitability against the 40-line.
- **Growth × EBITDA quadrant** — efficient growers vs cash-burners.
- **Net Revenue Retention** and **EBITDA margin** by company.
- **ARR time-series** (log scale) with per-company toggles.
- **Sortable KPI matrix** across all companies.
- A **data-quality panel** and three prioritised recommendations.

## Headline findings
- **Only 1 of 12 companies clears Rule-of-40** (CloudNest, 47.2; EBITDA 20.6%).
- Median NRR 105.7%; median gross margin 77.8%; **5 of 12 are EBITDA-negative.**
- **GridSecure** shows the sharpest EBITDA compression (−8.2 pp).
- **EduSphere** is the weakest composite (Rule-of-40 −2.0).

## Honest data-quality note (this is a feature, not a bug)
Following the DELTA framework's "flag data quality first" mandate, the dashboard
leads with the metrics that are **trustworthy** and explicitly flags those that
are **not**:
- **Absolute ARR is unreliable** in the source data — it compounds
  synthetically and diverges from MRR × 12 (one company reaches an implausible
  multi-trillion figure). ARR is shown for *shape/trend only*, on a log axis.
- **CAC is understated**, which inflates LTV:CAC to absurd magnitudes — so
  LTV:CAC is treated as a **relative ranking signal only**, never an absolute.

Leading with these caveats is deliberate: a credible analyst states what the
data can and cannot support before drawing conclusions.

## Deploy on GitHub Pages
```bash
git init
git add index.html README.md
git commit -m "DELTA financial dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then **Settings -> Pages -> Deploy from branch -> main -> / (root)**.
Or drag the folder onto https://app.netlify.com/drop for an instant URL.

## Stack
Hand-authored HTML/CSS + **Chart.js** (CDN). Fonts: Space Grotesk / IBM Plex
Mono / Inter. All chart data is embedded in the file — fully self-contained and
portable.
