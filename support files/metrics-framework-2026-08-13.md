# Metrics Framework: SMART Target Setting Tool

**Skill:** `/metrics-framework` | **Date:** August 13, 2026 | **North Star source:** `outputs/analyses/north-star-q3-2026.md`

Builds the full Lagging → Leading → Input hierarchy under the two-metric North Star constellation (Cycle Time, Adoption Rate). Extends the summary table already in PRD Section 6 with dashboard design, alert thresholds, and correlation validation — the parts a results-focused PRD section doesn't have room for.

## Metric Hierarchy

| Tier | Metric | Baseline | Target | Cadence | Owner |
|---|---|---|---|---|---|
| Lagging (quarterly) | Target-setting cycle time (business days) | Unconfirmed — pull from Sales Ops in Discovery | <5 business days by cycle 2 post-national-rollout | Per cycle | Sales Director / PM |
| Lagging (quarterly) | Active compliant usage rate | 0% (pre-launch) | >90% by cycle 3 | Per cycle | PM |
| Lagging (quarterly) | Forecast accuracy (variance vs. final approved target) | Unconfirmed | Improve vs. cycle-1 measurement | Quarterly | Sales Ops |
| Lagging (quarterly) | Compliance audit findings tied to target-setting | Unconfirmed | 0 | Quarterly | Compliance |
| Leading (weekly, in-cycle) | % of nodes auto-cascaded without manual override | N/A pre-launch | Track and trend, no fixed target (see note below) | Weekly during cycle | PM |
| Leading (weekly) | Average approval turnaround time | N/A | <24 hours | Weekly | PM |
| Leading (weekly) | SLA breach rate (approvals >48h) | N/A | <10%, escalate if >25% | Weekly | PM |
| Leading (weekly) | % eligible managers logged in during cycle | N/A | >90% by cycle 3 | Weekly | PM |
| Input (daily) | Manual overrides submitted | N/A | Monitor for spikes | Daily | Sales Ops |
| Input (daily) | Approvals completed | N/A | Monitor volume | Daily | PM |
| Input (daily) | Audit log events written | N/A | 1:1 with every state change, zero gaps | Daily | Compliance / Eng |
| Input (daily) | System uptime | N/A | ≥99.5% during cycle window | Daily | IT Ops |

**Note on override rate:** deliberately not given a fixed target. A rising override rate could mean the auto-cascade logic is miscalibrated (bad) or that local market judgment is legitimately needed more this cycle (fine). Treat it as a diagnostic signal to investigate, not a KPI to minimize by policy.

## Correlation Validation Plan

| Hypothesis | Test Method | Data Needed | Timeline |
|---|---|---|---|
| Low SLA breach rate predicts short cycle time | Time-series: does breach rate spike precede cycle time overruns within the same cycle? | Full pilot cycle + at least 1 national cycle | Validate after cycle 2 |
| High adoption rate predicts low audit findings | Cohort: compare regions with high vs. low adoption on audit-finding rate | 2+ full cycles across multiple regions | Validate after national rollout stabilizes |

Flagged honestly: with only one pilot region running one cycle at launch, we don't yet meet the metrics-framework skill's own minimum data-quality bar (6+ weeks, 1,000+ observations) for trusting any correlation. Treat early readings as directional only until national rollout produces enough cycles and regions to validate for real.

## Alert Thresholds

| Metric | Green | Yellow | Red — Action |
|---|---|---|---|
| SLA breach rate | <10% | 10-25% | >25% for 2 consecutive cycles: PM + Eng Lead investigate threshold calibration and escalation timer settings; pause expansion to new regions until resolved |
| Cycle time | On/under target | Within 20% of target | >20% over target: Sales Director + PM review — is it a tooling problem or a people/process bottleneck? |
| Audit log completeness | 100% | N/A — no acceptable partial state | Any gap: Compliance + Eng treated as a P0 incident, not a metric miss |
| System uptime (in-cycle) | ≥99.5% | 99.0-99.5% | <99.0%: IT Ops invokes documented manual fallback (PRD Section 9) |

## Dashboard Design

**Section 1 (top):** the two North Star metrics — Cycle Time and Adoption Rate — shown as large numbers with cycle-over-cycle trend, current cycle vs. target.

**Section 2 (middle):** the four weekly leading indicators as sparklines during an active cycle, with green/yellow/red status per the thresholds above.

**Section 3 (bottom):** daily input metrics as a table grouped by owner (Sales Ops sees override volume, IT Ops sees uptime, Compliance sees audit event count), so each stakeholder has a home view instead of one undifferentiated firehose.

## Metric Retirement Note
None of these metrics have run long enough to need retirement yet. Flag for review after 2 full national cycles: if override rate flatlines near zero, that's worth checking — it could mean the auto-cascade is genuinely well-calibrated, or that managers have stopped bothering to exercise local judgment at all, which is a different problem worth a targeted check-in with Regional Heads.
