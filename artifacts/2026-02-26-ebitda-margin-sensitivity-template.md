# EBITDA & Margin Sensitivity — template (2026-02-26)

## Purpose
Fast decision support for pricing / staffing / utilization changes before committing to offers.

## 1) Inputs (monthly)
- Revenue (€)
- COGS production (€)
- Gross profit (€) = Revenue - COGS
- Gross margin (%) = Gross profit / Revenue
- Opex fixed (€)
- Opex variable (€)
- EBITDA (€) = Gross profit - Opex fixed - Opex variable
- EBITDA margin (%) = EBITDA / Revenue

## 2) Scenario levers
Use ± changes against baseline:
- Average project price (%): -15 / -10 / -5 / 0 / +5 / +10 / +15
- Project volume (#): -20% / -10% / 0 / +10% / +20%
- Utilization (% of billable capacity): 55 / 65 / 75 / 85 / 90
- COGS efficiency (%): -10 / -5 / 0 / +5 (negative means better efficiency)
- Freelance dependency (% of COGS): 20 / 30 / 40 / 50

## 3) Google Sheets layout (copy/paste)

### Sheet: `baseline`
Columns:
- A: Metric
- B: Value

Rows:
- Revenue
- Project volume
- Avg project price
- COGS
- Opex fixed
- Opex variable
- Gross profit
- Gross margin %
- EBITDA
- EBITDA margin %

### Sheet: `scenarios`
Columns:
- A: Scenario name
- B: Price delta %
- C: Volume delta %
- D: Utilization %
- E: COGS delta %
- F: New revenue
- G: New COGS
- H: New gross profit
- I: New gross margin %
- J: New EBITDA
- K: New EBITDA margin %

Core formulas (row 2 example):
- F2 = baseline!B3*(1+B2)*baseline!B2*(1+C2)/baseline!B2
- G2 = baseline!B4*(1+E2)
- H2 = F2-G2
- I2 = IFERROR(H2/F2,0)
- J2 = H2-baseline!B5-baseline!B6
- K2 = IFERROR(J2/F2,0)

## 4) Decision thresholds (traffic-light)
- **Green:** EBITDA margin >= 22% and gross margin >= 45%
- **Amber:** EBITDA margin 15–21%
- **Red:** EBITDA margin < 15% or gross margin < 40%

## 5) How to use in sales/ops decisions
Before sending any major proposal variant:
1. Run baseline + 2 variants (aggressive win-rate vs margin-safe).
2. Pick one recommended variant + one fallback variant.
3. If recommended lands in Amber/Red, add explicit scope guardrails.

## 6) Weekly operating ritual (20 min)
- Update baseline with latest real month.
- Re-run top 5 active proposal scenarios.
- Flag any deal shape that pushes EBITDA margin below threshold.

## Next decision needed
Confirm target thresholds for 2026 (keep 22% green threshold or adjust by quarter/seasonality).