# User Journey Map: Quarterly Target-Setting (Regional Head)

**Skill:** `/journey-map` (Mode 1: User Journey Map) | **Persona:** Regional Head | **Goal:** Receive the national cascade, adjust for regional market reality within authority, and get final numbers to Area Managers | **Duration:** Currently ~2-3 weeks; target <5 business days post-launch

**Note on data:** built from the case study brief and the process pain it describes (manual, inefficient, no real-time visibility), not from real interviews yet — see the honesty caveat in `outputs/research-synthesis/user-research-synthesis-target-setting.md`. Treat this as a hypothesis map to validate with a real Regional Head during Discovery, not as researched fact.

## Journey Overview
National number published → Regional target received → Local adjustment (if needed) → Approval wait → Cascade to Areas → Confirm receipt down the chain

---

## Phase 1: National Number Received
**Duration:** Day 1 | **Goal:** Understand what changed and why

| Element | Details |
|---|---|
| Touchpoints (today) | Email from Sales Director's office with an attached spreadsheet |
| Touchpoints (with tool) | In-app notification + dashboard view showing exactly what changed at the Regional level and the auto-calculated cascade preview |
| Actions | Opens spreadsheet / opens dashboard; checks own region's new number against last quarter |
| Thoughts | "Is this number even right for my market conditions?" |
| Emotions | 😐 Neutral → 🤔 Uncertain (today, because there's no context for *why* the number changed) |
| Pains | 🔴 No visibility into the reasoning behind the number (today) |
| Opportunities | 💡 Show the calculation basis (proportional share vs. trailing actuals) directly in the UI, not just the final number |

## Phase 2: Local Adjustment Decision
**Duration:** Days 2-5 (today) / Day 1 (with tool) | **Goal:** Decide whether the auto-cascaded number needs a manual override

| Element | Details |
|---|---|
| Touchpoints | Today: re-type numbers into a new spreadsheet, email Area Managers for input. With tool: edit inline in the hierarchy tree UI |
| Actions | Consults with Area Managers informally; decides to override or accept |
| Thoughts | "If I change this, am I going to get flagged for going around the process?" |
| Emotions | 😟 Frustrated (today — re-keying is tedious and error-prone) → 😊 (with tool — editing is fast, and the workflow makes the override legitimate rather than something to hide) |
| Pains | 🔴 Re-keying introduces transcription errors (today); 🟡 Uncertainty about whether an override will be seen as insubordination rather than legitimate judgment |
| Opportunities | 💡 Make the override flow feel like "exercising judgment with a paper trail," not "breaking a rule" — copy and UI tone matter here as much as the workflow logic |

## Phase 3: Approval Wait
**Duration:** Days 6-14 (today, informal email chains) / Hours, SLA-bound (with tool) | **Goal:** Get sign-off without becoming a bottleneck for people downstream

| Element | Details |
|---|---|
| Touchpoints | Today: waits for an email reply, sometimes chases by phone. With tool: approval inbox, SLA timer, auto-escalation |
| Actions | Waits; if urgent, calls or messages the approver directly |
| Thoughts | "I don't want to be the reason my Area Managers are stuck." |
| Emotions | 🔴 Anxious (today — no visibility into where the approval sits) → 😊 Reassured (with tool — SLA timer + escalation means it can't silently stall) |
| Pains | 🔴 No visibility into approval status; 🔴 an unavailable approver can block the whole chain for days (today) |
| Opportunities | 💡 This phase is exactly why approval delegation (PRD Section 7) is a Phase 1 "should-have," not a nice-to-have — it's the single biggest gap this journey exposes |

## Phase 4: Cascade to Areas
**Duration:** Days 15-18 (today) / Minutes after approval (with tool) | **Goal:** Get final numbers to Area Managers without another round of manual re-keying

| Element | Details |
|---|---|
| Touchpoints | Today: another round of spreadsheets and emails down the chain. With tool: automatic cascade, in-app notification to Area Managers |
| Actions | Forwards final numbers manually (today) vs. nothing — system does it (with tool) |
| Emotions | 😩 Exhausted (today, having done this 3+ times through the chain already) → 😊 Done (with tool) |
| Pains | 🔴 The exact same manual re-keying repeats at every level, compounding error risk each time |
| Opportunities | 💡 This is the core value proposition of trickle-down logic — eliminate the repeated manual step at every layer of the hierarchy |

---

## Summary

### Biggest Pain Points
1. 🔴 No visibility into approval status while waiting — Phase 3
2. 🔴 Manual re-keying repeats at every hierarchy level, compounding transcription-error risk — Phase 4
3. 🟡 Uncertainty about whether a manual override will be perceived as going around the process — Phase 2

### Top Opportunities
1. 💡 Approval delegation and SLA escalation — directly fixes the worst pain point (Phase 3)
2. 💡 Show calculation reasoning, not just final numbers — reduces the "why did this change" confusion in Phase 1
3. 💡 Frame manual overrides as sanctioned judgment with a paper trail, not a workaround — a UX/copy opportunity, not just a workflow one

### Emotional Journey
```
😐 Neutral → 😟 Frustrated → 🔴 Anxious → 😩 Exhausted   (today)
😐 Neutral → 😊 Reassured  → 😊 Reassured → 😊 Done      (with tool)
   Phase 1       Phase 2         Phase 3       Phase 4
```

### Next Steps
- [ ] Validate this map with a real Regional Head during Discovery — this is currently a hypothesis, not research @PM
- [ ] Design the override UI to explicitly reinforce "sanctioned judgment," per Phase 2 opportunity @Design
- [ ] Confirm SLA/escalation timer default (48h) against how this persona actually experiences waiting today @Sales Ops
