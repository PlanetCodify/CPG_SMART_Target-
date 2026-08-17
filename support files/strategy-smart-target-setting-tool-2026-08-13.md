# 1-Day Strategy: SMART Target Setting Tool

**Skill:** `/strategy-sprint` (1-Day tier) | **Date:** August 13, 2026

**Why 1-day, not 1-week or 1-month:** the escalation triggers for going bigger are "problem is not well-defined," "stakeholders disagree on direction," or "competitive landscape shifted." None apply — the case study brief already defines the problem tightly, and the PRD (`outputs/prds/smart-target-setting-tool-solution-review.md`) already did the JTBD and competitive-positioning work that a 1-week sprint would normally produce fresh. This document exists to give the Sales Director a 1-page strategic POV they can read before opening the full PRD.

## 1. Problem/Opportunity
The Sales Director's team allocates national sales targets across a six-level hierarchy by hand, with no proportional cascade logic, no enforced approval trail, and no real-time visibility. As the field organization grows, that doesn't scale, and Compliance has no defensible record if a target or a comp payout gets disputed. This matters now because the cost compounds every quarter the manual process continues — each cycle adds more nodes, more email threads, more reconciliation risk.

## 2. Target Customer
Primary: the Sales Director, who owns the outcome and is accountable for target accuracy and fairness across the org. Secondary: every manager in the Region → Area → Zone → DC chain, who currently re-key numbers by hand and have no visibility into where their pending edits sit. Their current pain: hours lost per cycle to manual reconciliation, no trust that a number wasn't silently changed somewhere in the chain.

## 3. Hypothesis
If we build a hierarchy-aware trickle-down and approval engine, then target-setting cycle time drops from weeks to single-digit days and Compliance gets a zero-gap audit trail, because the manual re-keying and email-based sign-off chain — the actual bottleneck today, not the math — is removed.

## 4. Success Metric
Target-setting cycle time: from an unconfirmed multi-week baseline to under 5 business days by the second full national cycle. (See `outputs/analyses/north-star-q3-2026.md` for the full two-metric constellation — cycle time pairs with adoption rate so we don't just optimize for speed at the expense of real usage.)

## 5. Key Risks
- **Adoption:** managers keep using Excel in parallel because it's faster than learning a new approval workflow, especially in week one of the pilot.
- **Threshold miscalibration:** bands set too tight create approval fatigue that looks like adoption failure but is actually a config problem.
- **Assumption we haven't validated:** that LDAP/AD integration and hierarchy master data are as clean and ready as the case study brief assumes. If they're not, Discovery timelines slip before development even starts.

## 6. Next Steps
- [ ] Confirm actual current-state cycle time baseline with Sales Ops — @Sales Ops, before Discovery ends
- [ ] Run the build-vs-buy spike against one SPM vendor demo (Anaplan/Varicent/Xactly/SAP) — @PM + IT Ops, Discovery Week 1
- [ ] Nominate the pilot region — @Sales Director, before Design starts

---
**One-line takeaway for the Sales Director:** this isn't a spreadsheet-replacement project — it's a governance project that happens to need software. The software is the easy part; adoption in Regions/Areas/Zones is the real risk, and it's what most of the PRD's Phase 1 scope (bulk import bridge, delegation, SLA escalation) is built to de-risk.
