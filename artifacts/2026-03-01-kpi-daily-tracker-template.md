# KPI Daily Tracker — March revenue target (template)

## Purpose
Keep daily control over monthly close target with zero dashboard friction.

## Inputs
- Monthly target ($): `115,284`
- Closed-to-date ($): `40,564`
- Remaining gap ($): `= target - closed_to_date`

## Daily table (copy to Notion/Sheet)
| Date | Starting gap | Closed today | New committed (verbal/PO) | Slipped out | Ending gap | Top 3 deal blockers | Action owner |
|---|---:|---:|---:|---:|---:|---|---|
| 2026-03-02 | 74,720 |  |  |  |  |  |  |
| 2026-03-03 |  |  |  |  |  |  |  |
| 2026-03-04 |  |  |  |  |  |  |  |
| 2026-03-05 |  |  |  |  |  |  |  |

Formula:
- `Ending gap = Starting gap - Closed today - New committed + Slipped out`
- Next day `Starting gap = previous Ending gap`

## Weekly control gates
- Monday 10:00: set week close target
- Wednesday 18:00: recovery plan if <40% of week target hit
- Friday 17:00: rollover decision (what stays live vs what is parked)

## Traffic lights
- Green: ending gap trajectory on or ahead of plan
- Amber: behind by <=15%
- Red: behind by >15% (must drop low-probability work, focus only on top closeable deals)

## Non-negotiable rule
Every deal in Negotiation / Contract stages must have:
1) next step date,
2) explicit owner,
3) binary status update every 72h: live or parked.

## Next decision needed
Choose tracker home: Notion page vs Google Sheet (single source of truth).