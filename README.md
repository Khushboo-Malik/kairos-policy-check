# Inline Payer Policy Check & Source Proof Highlighting

> **Live Demo:** https://khushboo-malik.github.io/kairos-policy-check/

> **Unofficial concept by Khushboo Malik for Kairos Health.** Built with synthetic sample data only (no real PHI or live credentials).

> I was checking out Kairos Health's prior auth workflows and HealthOpsBench demos and realized staff still have to verify if a packet meets every payer rule before submitting. So I built a quick prototype adding an inline payer criteria check with chart proof right inside the packet view. Runs on sample data. Would love your thoughts!

## What It Demonstrates
- **Direct enhancement inside the PA packet view:** Evaluates each assembled packet against 4 payer medical-necessity rules alongside an animated readiness ring (`3/4` gap → `4/4` ready).
- **Interactive source proof linking:** Hovering or clicking any criterion highlights the supporting clinical note, card scan, or PBM fill excerpt directly beside it.
- **Before / With Enhancement toggle:** Instantly compares the plain unverified packet against the policy-checked packet on two synthetic outpatient neurology cases (`PA-2026-0412 · Brain MRI` and `PA-2026-0419 · Aimovig 70mg`).

## Run Locally
Open `index.html` directly in any browser (zero build steps or external dependencies).
