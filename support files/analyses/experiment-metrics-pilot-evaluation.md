# Pilot Evaluation Metrics: STEDII Analysis

**Skill:** `/experiment-metrics` | **Date:** August 13, 2026 | **Context:** none of the three decisions in `outputs/decisions/experiment-decision-log.md` warranted a true randomized A/B test, but the pilot region rollout still needs trustworthy metrics to judge success before national rollout. STEDII applies to "is this signal real" even without a control group.

## Candidate Metrics Scored

| Metric | Sensitive | Timely | Efficient | Debuggable | Interpretable | Isolated | Total /18 |
|---|---|---|---|---|---|---|---|
| Cycle time (days) | 2 | 2 (only 1 reading per cycle — slow) | 3 | 3 (timestamped by audit log) | 3 | 2 (regional market conditions could confound) | 15 |
| SLA breach rate | 3 | 3 (daily signal within the cycle) | 3 | 3 | 3 | 3 (isolated to the approval workflow itself) | 18 |
| Override rate | 3 | 3 | 3 | 2 (multiple causes: threshold miscalibration, legitimate local judgment, user confusion — need segmentation to debug) | 3 | 2 (confounded by real market variance) | 16 |
| Adoption rate (logins vs. eligible managers) | 2 (binary per user, slow-moving within one cycle) | 2 | 3 | 3 | 3 | 3 | 16 |
| Audit log completeness | 3 | 3 | 3 | 3 | 3 | 3 | 18 |

## Primary + Guardrails

**Primary metric for pilot go/no-go: SLA breach rate.** Highest STEDII score, and it's the most direct proxy for the #1 named risk (approval bottlenecks). If pilot SLA breach rate stays under 25% for two consecutive cycles, that's the strongest available signal the workflow design is sound before committing to national rollout.

**Guardrails (must not degrade during pilot):**
- Audit log completeness — 100%, zero tolerance, matches PRD Section 6.
- Override rate — not a target to minimize, but a spike above the pilot region's own baseline (once established) triggers a threshold-calibration review before national rollout, not a "did we pass or fail" judgment.
- Cycle time — tracked, but explicitly not the primary go/no-go metric for the pilot, because with only one reading per cycle it's too slow and too confounded by real regional conditions to trust after a single pilot cycle. Two cycles minimum before treating it as reliable signal.

## Pre-Pilot Checks
- **No A/A test possible** — there's no "before" state inside the tool to compare against, since this is greenfield. Substitute: run the full workflow against last cycle's *already-known* real target numbers in UAT (shadow mode) before the pilot region goes live, to catch integration and cascade-math bugs before they show up as a "bad SLA breach rate" in real pilot data.
- **Sample size reality check:** one pilot region, one cycle, is a small sample by the metrics-framework skill's own data-quality bar (Section on minimum thresholds). Treat pilot-cycle-1 results as directional only — this is stated explicitly here so nobody over-reads a single good or bad cycle as proof either way.

## Isolation Risk Worth Naming
Regional market conditions (a distributor issue, a competitor promotion, a genuine demand shift) could move cycle time and override rate independent of anything the tool does. Recommend a short qualitative debrief with the pilot region's Regional Head after cycle 1, specifically asking what happened in the market that quarter — otherwise a real market event risks getting misread as a tool problem.
