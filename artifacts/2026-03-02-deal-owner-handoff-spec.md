# Deal Owner Handoff Spec (and action) — 2026-03-02

## Goal
Remove delays when a deal moves from outreach/qualification to estimate/production discussion.

## Trigger to hand off
Handoff is required when any of these is true:
1) Client asks for estimate/timeline.
2) Scope includes production complexity (2D/3D/live-action/AI mix).
3) Deal value expectation > $10k.

## Roles
- **Deal Owner (sales):** relationship, momentum, next step control.
- **Estimator/Producer Owner:** scope clarity, assumptions, estimate package.

## Mandatory handoff packet (single message)
1) Deal link (Pipedrive)
2) One-line objective (what client needs)
3) Scope draft (deliverables / format / markets / deadlines)
4) Budget signal (known / unknown / range)
5) Decision stakeholders (who signs off)
6) Deadline for first estimate draft

## SLA
- Handoff ack: within 2 business hours.
- First estimate draft: within 24 hours (or explicit ETA).
- Client-facing follow-up after estimate: same day.

## Status model (keep simple)
- `READY_FOR_ESTIMATE`
- `ESTIMATE_IN_PROGRESS`
- `ESTIMATE_SENT`
- `WAITING_CLIENT`
- `REVISION_REQUIRED`

## Escalation rule
If `ESTIMATE_IN_PROGRESS` > 24h with no draft, Deal Owner escalates in team chat with:
- deal link
- blocker
- exact needed support

## Weekly KPI to track
1) Avg handoff-to-first-draft time
2) % handoffs delivered <24h
3) Win rate of deals with compliant handoff packet

## Next decision needed
Confirm who owns SLA monitoring (sales ops vs deal owner) and where status is tracked (Pipedrive custom field vs team chat tag).