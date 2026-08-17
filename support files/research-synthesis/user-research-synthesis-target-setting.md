# Research Synthesis: Target-Setting Pain Points

**Skill:** `/user-research-synthesis` | **Date:** August 13, 2026

## An Honest Caveat Before Anything Else

This skill is designed to synthesize real interview transcripts, survey data, and support tickets into validated themes. **We don't have any of that yet.** No interviews have been conducted for this initiative — everything below is synthesized from the case study brief's problem statement and the hypothesis journey map (`outputs/journey-maps/regional-manager-target-setting-journey.md`), not from real users.

Per the PM OS's own data-quality standard: presenting this as validated research would be dishonest. What follows is a **structured statement of assumptions to validate**, formatted like a synthesis so it's easy to convert into one once real interviews happen — not a synthesis of real findings.

## What the Brief Tells Us (Directly Stated, Not Inferred)
- The process is "manual, inefficient, and lacks real-time visibility" (stated directly in the case study background).
- Governance and performance tracking are both named as goals, meaning the pain isn't just speed — it's also trust in the numbers.
- Five stakeholder groups are named: Sales Director, Regional Heads, IT Ops, Compliance, plus the implied Area/Zone/DC layers.

## What We're Assuming (and Need to Validate)
| Assumed theme | Why we think this | How to validate |
|---|---|---|
| Approval bottlenecks from unavailable managers are a major source of delay | Standard pattern in any manual multi-level sign-off chain; consistent with why the case study explicitly calls out configurable approval workflows | Ask Regional/Area Managers directly: "What's the longest you've waited on a sign-off, and why?" |
| Re-keying the same numbers at each level introduces errors | Direct consequence of a spreadsheet-and-email process with no single source of truth | Ask Sales Ops: "How often do you catch a transcription error, and how do you catch it today?" |
| Managers don't trust that a number wasn't changed without visibility | Follows from "lacks real-time visibility" in the brief | Ask: "Have you ever been surprised by a target you didn't know had changed?" |

## Recommended Next Step
Run `/interview-guide` to build a proper JTBD-style interview guide before Discovery ends, and get 5-8 real conversations with Regional/Area/Zone Managers and at least one DC Sales Rep. Until that happens, treat every persona-level claim in the PRD and journey map as a hypothesis, not a fact — and don't let the polish of these documents create false confidence that real research already happened.

## What This Unblocks Once Real Data Exists
Once interviews are done, this file is where the real synthesis goes — replace the assumption table above with actual quotes and themes, then flow validated pain points back into the PRD's Section 1 (currently framed as JTBD hypotheses) and the journey map's pain points.
