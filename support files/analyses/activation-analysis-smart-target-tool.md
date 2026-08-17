# Activation Design: Setup → Aha → Habit

**Skill:** `/activation-analysis` | **Date:** August 13, 2026

**Framing note:** this skill is built for diagnosing a live activation funnel with real drop-off data. We're pre-launch — there's no funnel to diagnose yet. What's genuinely useful right now is using the framework to *design* the three stages intentionally, so instrumentation is built in from Sprint 0 instead of bolted on after we notice adoption is soft (Section 9 of the PRD names adoption as the #1 risk — this is where we get ahead of it).

## The Three Stages, Defined for This Product

### Stage 1: Setup
**What it is:** the minimum a manager needs to do before they can act on a real target.
**Definition here:** LDAP-authenticated login + first successful view of their own subtree in the hierarchy tree.
**Key principle still applies:** Setup should be the minimum required to reach Aha — there's no onboarding wizard to build, no workspace to configure. If login + first view takes more than a couple of clicks past SSO, that's already too much friction for a mandated tool used a handful of times per quarter.
**Metrics to instrument from day 1:** login success rate (LDAP integration risk shows up here first), time from login to first hierarchy view.

### Stage 2: Aha
**What it is:** the moment a manager experiences the tool's actual value over the old process.
**Candidate Aha, to validate once real usage exists:** the manager submits a manual override and sees it correctly route through threshold/skip-level approval — the moment the workflow visibly does the governance work they used to do by email. This is a hypothesis, not a validated Aha moment (we have no retained-vs-churned comparison to derive it from, since there's no usage yet) — flag for revisiting after the pilot cycle using the standard method (compare what pilot users who keep using the tool did differently from those who reverted to Excel).
**Metrics to instrument:** % of first-time users who complete at least one override-and-approval cycle within their first login session; time from first login to first completed approval action.

### Stage 3: Habit
**What it is:** the tool becomes the default, not the exception, every cycle.
**Definition here:** a manager logs into the tool for 2+ consecutive quarterly cycles without reverting to the Excel bridge for anything beyond the sanctioned bulk-import feature.
**Why quarterly, not weekly/daily:** unlike a consumer app, this product's natural usage frequency is bound to the business's quarterly target-setting rhythm — forcing a weekly/daily habit metric here would be measuring the wrong cadence entirely.
**Metrics to instrument:** cycle-over-cycle retention of active users (the Adoption Rate North Star metric from `outputs/analyses/north-star-q3-2026.md` is effectively this Habit-stage metric).

## Time-to-Value (TTV)
**Target:** a Regional/Area/Zone Manager should get from login to seeing their real, current-cycle target (auto-cascaded or override-pending) in under 2 minutes on first use. This is achievable mostly because there's no real "onboarding" to design around — the value is immediate if the hierarchy and cascade math are right, which is exactly why Sprint 0-2 of the PRD's build sequence (foundation + trickle-down engine) matters more to activation than any UI polish.

## What We're Explicitly Not Doing
No cohort analysis, no retention curve, no funnel diagnosis — there's no data. This document is a design spec for instrumentation, not an analysis. Revisit properly with `/activation-analysis` again after the pilot cycle completes and we have a real Setup → Aha → Habit funnel to diagnose.

## Dashboard Hook
Add Setup completion rate, Aha completion rate, and Habit (cycle-2 retention) as a dedicated section in the metrics-framework dashboard (`outputs/metrics-framework-2026-08-13.md`) once pilot data exists — currently absent because there's nothing to show yet.
