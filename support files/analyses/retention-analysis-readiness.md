# Retention Analysis: Readiness Note (Not Yet Executable)

**Skill:** `/retention-analysis` | **Date:** August 13, 2026

## Honest Status
This skill diagnoses cohort retention curves (D1/D7/D14/D30) from real usage data. We're pre-launch — there is no usage data, no cohorts, nothing to analyze. Running this skill for real right now would mean fabricating numbers, which isn't something to do even for a case study exercise.

## What "Retention" Even Means for This Product
Worth naming explicitly: this tool's natural usage cadence is quarterly (bound to the target-setting cycle), not daily/weekly like the consumer products this skill's examples are drawn from. The real retention question is cycle-over-cycle: does a manager who used the tool in cycle 1 use it again in cycle 2, or revert to Excel? That's already the exact definition of the Adoption Rate North Star metric in `outputs/analyses/north-star-q3-2026.md` — retention analysis for this product isn't a separate exercise, it's the same metric viewed as a cohort curve once enough cycles exist.

## What's Ready to Go the Moment Data Exists
- **Cohort definition:** by pilot-vs-national cohort, and by hierarchy level (Regional/Area/Zone/DC Manager), since adoption likely varies meaningfully by how close a role is to the Sales Director versus the field.
- **Churn reason capture:** the qualitative debrief already planned after the pilot cycle (`outputs/launches/smart-target-setting-tool-launch-checklist.md`, Phase 3) is the mechanism for capturing *why* a manager reverted to Excel, not just that they did.
- **Correlation to watch once 2+ cycles exist:** does high override rate in cycle 1 predict lower cycle-2 retention (a signal the auto-cascade math didn't earn trust)? Flagged as a hypothesis to test, per the metrics-framework's correlation validation plan.

## Recommendation
Re-run `/retention-analysis` for real after the pilot region completes 2 full cycles — that's the earliest point with enough repeated-usage data to produce anything more than a guess.
