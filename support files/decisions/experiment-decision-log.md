# Experiment Decision Log: SMART Target Setting Tool

**Skill:** `/experiment-decision` | **Date:** August 13, 2026

Applying the decision tree (reversibility → hypothesis → detectable impact → risk) to three real open decisions from the PRD, rather than treating every design choice as needing this analysis — most of the PRD's decisions are one-way doors decided by governance requirements, not by testing.

---

## Decision 1: Approval-Gated Cascade Timing (PRD Section 4.1)

**What we're considering:** should an edit cascade downstream immediately (provisionally) or only after all required approvals clear?

**Reversibility:** No — once a provisional cascade reaches thousands of DC reps, you can't cleanly un-ring that bell if the edit gets rejected.
**Hypothesis:** N/A in the traditional sense — this isn't an optimization question with a measurable lift, it's a governance design choice.
**Risk:** High — affects core trust in the numbers and is exactly the kind of decision Compliance would care about.

**This is a "skip the framework" case:** it maps to the framework's own "regulatory/compliance requirement" and "CEO/board-adjacent mandate" exceptions — Compliance's expectations are the deciding input, not a statistical test. **Decision: Just ship** the approval-gated design as specified, but document the reasoning (already done in PRD 4.1) and monitor cascade-error incidents post-launch as the success signal, not a controlled experiment.

---

## Decision 2: Trickle-Down Allocation Basis (proportional share vs. trailing-actuals weighting)

**What we're considering:** default the auto-cascade math to proportional-share (current design) vs. weighted-by-trailing-3-month-actuals.
**Reversibility:** Yes — it's a configurable setting (PRD 4.1), not hardcoded.
**Hypothesis:** If we weight by trailing actuals instead of current share, then perceived fairness of auto-cascaded targets improves, because it accounts for recent performance trend rather than freezing in whatever skew already existed.
**Detectable impact:** Uncertain without real usage — "perceived fairness" isn't something we can power-calculate a sample size for; it's better suited to qualitative signal (override rate as a proxy: if managers frequently override auto-cascaded numbers, that's a signal the default basis isn't landing well) than a classic A/B split.
**Risk:** Medium — reversible, but a bad default in cycle 1 could sour the pilot region's first impression.

**Per the decision matrix (Medium risk, uncertain-but-plausible impact, reversible = Yes): Ship + Monitor**, not a formal A/B test. There's no clean way to randomize the same manager into two allocation bases in the same real cycle without confusing them — this is a case where the framework itself (statistical power section) says: if you can't reach a real control group, don't force a test structure onto it. Ship the proportional-share default, watch override rate closely in the pilot region as the leading signal, and be ready to flip the config if override rate stays high past cycle 2.

---

## Decision 3: SLA Escalation Timer Default (48 hours)

**What we're considering:** is 48 hours the right default before an unresolved approval auto-escalates?
**Reversibility:** Yes — pure config value.
**Hypothesis:** If the timer is too long, approval bottlenecks (PRD's #1 risk) persist; if too short, it escalates prematurely and annoys approvers who were about to act.
**Detectable impact:** Small, and low-stakes to get slightly wrong.
**Risk:** Low.

**Per the matrix (Low risk, small-to-uncertain impact, reversible = Yes): Just ship** the 48-hour default, monitor SLA breach rate (already an alert-thresholded metric in `outputs/metrics-framework-2026-08-13.md`), and tune based on the pilot region's real data. No test infrastructure investment justified for a config value this cheap to adjust after the fact.

---

## Summary
None of the three decisions warrant a formal randomized experiment — this tool's user base is too small and too governance-constrained (you can't randomly split a Regional Head's real quarterly target into "treatment" and "control") for classic A/B testing to be the right tool. That's a legitimate finding, not a cop-out: it means the pilot region itself (PRD Section 13) functions as our primary learning vehicle, and `outputs/analyses/experiment-metrics-pilot-evaluation.md` defines what "trustworthy signal" looks like from that pilot in the absence of a control group.
