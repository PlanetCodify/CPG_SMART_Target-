# North Star Validation: SMART Target Setting Tool

**Skill:** `/define-north-star` | **Date:** August 13, 2026 | **Related:** `outputs/prds/smart-target-setting-tool-solution-review.md`

## Step 0: Does This Product Even Need a Single North Star?

Per the skill's own guidance, a single North Star metric works well for PLG/consumer products with a clear activation moment and network effects. It can mislead for **complex B2B enterprise products with multiple stakeholders** — which is exactly what this is. Sales Director, Regional/Zone Managers, DC Reps, Threshold/Skip-Level approvers, IT Ops, and Compliance all care about different things: speed, fairness, low friction, and audit defensibility respectively.

**Decision: use a 2-metric constellation, not a single North Star.** Forcing one metric here would optimize for one stakeholder's win at another's expense (e.g., pure speed could tempt shortcuts around approval, which Compliance would rightly reject).

## The Constellation

### 1. Governance Speed — Target-Setting Cycle Time
**Core Action:** Full national target set cascades from Sales Director input to 100% approved at DC Rep level
**Frequency:** Per quarterly cycle (the business's natural rhythm)
**Breadth:** All hierarchy nodes, national

**Formula (adapted):** Business days from national number published → last DC Rep target approved

### 2. Trust/Adoption — Active Compliant Usage Rate
**Core Action:** Eligible manager logs in and completes their target-setting actions inside the tool (not via a shadow spreadsheet)
**Frequency:** Per cycle
**Breadth:** % of eligible managers (Regional/Area/Zone/DC) who are LDAP-active users of the tool that cycle

**Formula (adapted):** % of eligible managers with zero out-of-tool target changes during the cycle

**Why two, not one:** Cycle Time can be gamed by rushing approvals (bad for Compliance); Adoption can be gamed by logging in without real engagement. Together, they check each other — a fast cycle with low adoption means people are still working around the tool, not through it.

## Validation Against Criteria

| Criterion | Cycle Time | Adoption Rate |
|---|---|---|
| Measurable | Yes — timestamped by the audit trail itself | Yes — LDAP session logs + audit trail authorship |
| Actionable | Yes — SLA timers, escalation, threshold calibration are direct levers | Yes — training, bulk-import bridge, exec sponsorship are direct levers |
| Leading indicator | Predicts the real business goal (governance + performance tracking, per the case study background) | Predicts whether the tool becomes real infrastructure or shelfware |
| Understandable ("grandma test") | "How many days did it take to set everyone's target this quarter?" — passes | "How many managers actually used the system instead of email?" — passes |
| Captures sustainable value, not gameable | Needs a guardrail (see below) to prevent rushing approvals for speed | Needs a guardrail (see below) to prevent hollow logins |

## Guardrails Against Gaming
- **Audit trail completeness = 100%**, non-negotiable — a fast cycle achieved by skipping logged approval is a governance failure, not a win.
- **SLA breach rate < 25%** — if cycle time drops only because approvers are rubber-stamping without review, breach rate alone won't catch it; pair with a **spot-audit sample** of approval decisions each cycle (Compliance owns this).

## Input Metrics Feeding the Constellation
See `outputs/metrics-framework-2026-08-13.md` for the full leading/lagging/input hierarchy that ladders up to these two metrics.

## Tradeoff Test (per the skill's Step 3)
**Scenario:** Engineering can either (A) speed up the cascade computation by 2 seconds, or (B) build the bulk Excel import/export bridge.
**Which moves the North Star more?** (B), decisively — it's a direct lever on Adoption Rate (Section 7 of the PRD already prioritizes it into Phase 1 for exactly this reason), while (A) is imperceptible to users. This is the kind of hard call a North Star should resolve, and it does.

## Baseline
Unconfirmed for both metrics — this is a net-new tool, there's no "before" data inside the system. The pilot cycle (Section 13 of the PRD) is the first real baseline. Manual-process baseline (today's Excel-based cycle time) needs to come from Sales Ops in Discovery Week 1, not be assumed here.
