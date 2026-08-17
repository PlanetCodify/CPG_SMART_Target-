# Expansion Strategy: Applicability Check

**Skill:** `/expansion-strategy` | **Date:** August 13, 2026

## Honest Reframe

This skill is built around SaaS revenue expansion mechanics: upsell, cross-sell, seat expansion, NRR, pricing tiers. None of that maps to an internal, mandated-adoption governance tool with no pricing model and no paying customers to expand revenue from. Forcing the NRR/pricing-tier framework onto this product would produce noise, not insight — so this document says what doesn't apply and why, then redirects to what the real equivalent question is.

## What Doesn't Apply
- Net Revenue Retention, upsell/cross-sell playbooks, tiered pricing — no revenue model exists for an internal tool.
- "Stuck segment" diagnosis assumes a customer base with usage tiers to move between — doesn't map to a captive, LDAP-authenticated internal user base.

## What the Real Equivalent Question Is
For an internal tool, "expansion" means footprint and capability growth, not revenue growth. That's already covered properly elsewhere:
- **Footprint expansion** (more hierarchy levels, more countries, dynamic global structure) is addressed in PRD Section 12 (Global Scale Extensibility) and the Phase 3 roadmap in PRD Section 7.
- **Capability expansion** (from target-setting into performance tracking, then AI-assisted recommendations) is addressed in PRD Section 15.

## The One Genuinely Transferable Idea
The expansion-strategy skill's "value ladder" concept — don't ask users to adopt everything at once, prove value at one tier before asking for more — does transfer. It's the same logic behind not launching AI-assisted recommendations or the dynamic hierarchy engine until Phase 3, after Phase 1's governance core has earned trust. That's the one place this skill's thinking genuinely informed the roadmap, and it already shows up in PRD Section 7 rather than needing a separate expansion strategy document.

## Recommendation
No standalone expansion strategy needed beyond what's already in the PRD's Phase 2/3 roadmap and Section 12. Re-run this skill for real if the tool ever becomes a product sold externally (e.g., if the CPG Giant decides to license it to other companies) — that's the scenario where NRR and pricing tiers would become real questions.
