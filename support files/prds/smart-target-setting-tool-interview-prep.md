# Interview Prep: Decision-by-Decision Trade-off Analysis
### SMART Target Setting Tool Case Study

**How to use this doc:** don't recite it. Each decision below is written so you can rehearse the tension out loud in under 60 seconds, why you'd pick your answer, what it costs you, what the honest case for the other side is, and the one fact that would flip your mind. That last part is what separates a memorized answer from a real one under interviewer pressure, so don't skip it when you practice.

---

## Part 1: Every Real Decision Point, Both Directions

### 1. Cascade timing: gate on approval, or let it flow and reconcile after?

**What's actually being decided:** when a manager submits a manual override that needs approval, does the value stay pending until approved, or does it propagate downstream immediately and get corrected later if rejected? (Note: this only applies to overrides. Pure auto-cascaded math from an already-approved parent number flows freely either way, there's nothing to gate.)

| | Approval-gated (my pick) | Provisional/flow-then-reconcile |
|---|---|---|
| **Why** | A bad override at Region level shouldn't reach hundreds of DC reps before a human catches it. Once a rep sees a number, correcting it has a real trust cost even if it's fixed same-day. | Feels faster and more real-time. Area/Zone Managers below the edit aren't blocked waiting on someone else's approval to keep working. |
| **Cost of choosing it** | Every override adds approval latency to its entire subtree. If approvers are slow, this is exactly what drives the SLA-breach and adoption risk named in the PRD's risk register. | If rejected, you're now reconciling a number reps already saw and possibly acted on. Support/trust cost, and it undermines the whole "audit trail as source of truth" pitch to Compliance. |
| **What would flip it** | If real pilot data shows approval turnaround is consistently under a few hours (not the 48h SLA ceiling), the latency cost shrinks and a hybrid, provisional for low-value/low-risk overrides only, gated for threshold breaches, becomes defensible. |
| **60-second defense** | "I'd rather a manager wait a few hours than have Compliance ask me why a wrong number reached 200 reps before anyone approved it." |

---

### 2. Trickle-down allocation basis: proportional share, trailing actuals, or equal split?

| | Proportional share (my default) | Trailing-actuals weighted | Equal split |
|---|---|---|---|
| **Why** | Simple, explainable, preserves each node's relative position, doesn't require historical data to bootstrap. | Corrects for stale skew, a node that's been underperforming for two quarters shouldn't keep getting the same inflated share just because its target was set high once. | Only real option for brand-new nodes with zero base. |
| **Cost** | Freezes in whatever skew already existed. If Region A got an inflated target three cycles ago for reasons no longer valid, proportional math perpetuates it forever. | Needs clean trailing-actuals data (a real dependency risk if the DMS/ERP integration isn't solid yet) and is harder to explain to a manager who just sees "why is my number different from what I expected." | Ignores performance entirely, actively unfair to strong performers, only defensible for zero-base nodes. |
| **What would flip it** | If Discovery reveals the current manual process already has known, long-standing skew that stakeholders want corrected (not just inherited), I'd default to trailing-actuals instead and treat proportional as the fallback for nodes without enough history. |
| **60-second defense** | "I made it configurable specifically because I don't have enough information yet to know which basis is fairer for this org, that's a Discovery question, not something I should hardcode a guess into." |

---

### 3. Build vs. buy (Anaplan / Varicent / Xactly / SAP Commissions)

| | Build | Buy |
|---|---|---|
| **Why** | None of the vendors are built hierarchy-first for a 6-level CPG field structure, they're comp-plan-first. Deep LDAP/DMS integration is where custom vendor configuration gets expensive fast at field-force scale (thousands of reps). | Faster time-to-value (weeks, not months), someone else owns the maintenance burden, mature audit/compliance features already exist and are battle-tested across many customers. |
| **Cost** | 7+ months to national rollout, ongoing engineering maintenance forever, and real execution risk, this PRD's entire risk register is a build-risk register. | Per-seat licensing that scales badly at thousands of DC reps, retrofitting our specific hierarchy and approval logic likely means expensive professional services, and we're now dependent on a vendor's roadmap for something core to sales governance. |
| **What would flip it** | If the build-vs-buy spike (a real Discovery deliverable, not optional) shows the company already has an underused Anaplan or SAP license, or if a vendor demo shows out-of-the-box support for arbitrary hierarchy depth at a reasonable per-seat cost, buy wins outright. |
| **60-second defense** | "My honest answer is I don't know yet, that's exactly why the spike is a Discovery gate and not a foregone conclusion. If I had to bet today, hierarchy depth and integration cost tip it toward build, but I'd rather be proven wrong by a vendor demo in week one than be proven wrong by a stalled project in month five." |

**Interviewer pressure-test to expect:** "Isn't building this yourself just NIH bias?" Have an honest answer ready, not a defensive one. Mine: "Possibly. That's exactly why I didn't skip the spike, and why my own review of this work flagged that my build analysis read as pre-decided. I'd rather name that risk than pretend it isn't there."

---

### 4. Skip-level approval on every manual edit, or only above a materiality floor?

The brief specifies skip-level approval on *any* manual edit, regardless of size. Worth challenging that in the room, not just accepting it.

| | As specified (skip-level on every edit) | Materiality floor (skip-level only above, say, 2%) |
|---|---|---|
| **Why** | Governance intent is clear: any deviation from the system, however small, gets a second set of eyes. Removes any ambiguity about what needs sign-off. | Reduces approval volume and fatigue dramatically, most manual edits are small, local corrections (rounding, minor market adjustment) that don't need the same scrutiny as a 15% swing. |
| **Cost** | Approval fatigue at scale, thousands of tiny edits all requiring the same sign-off as a major one, which is exactly the kind of friction that pushes managers back to Excel. | You've now created a category of unreviewed manual changes, which is precisely the audit gap the whole project exists to close. Compliance is unlikely to accept "small edits don't need approval" without a very strong case. |
| **What would flip it** | Real pilot data on edit-size distribution. If 80%+ of manual edits are trivially small, I'd bring that data to Compliance and propose the floor as a Phase 2 refinement, not a Phase 1 default. Not something to decide unilaterally against a stated governance requirement. |
| **60-second defense** | "I built it exactly as specified because Compliance's intent was explicit, but I'd flag this as the first thing I'd revisit with real usage data, because approval fatigue is a real adoption risk, not a hypothetical one." |

---

### 5. Rollout: phased pilot region, or big-bang national?

| | Phased pilot (my pick) | Big-bang national |
|---|---|---|
| **Why** | Learn on a contained blast radius before the whole org depends on it. Threshold bands, SLA timers, and the allocation-basis default all need real tuning, better to tune on one region than on the whole company. | Faster to full value, avoids running two processes (legacy + new) in parallel for months, which itself has a coordination cost. |
| **Cost** | Roughly 4 extra weeks in the timeline just for the pilot window, plus the operational overhead of running old and new processes in parallel for the pilot region specifically. | If something's wrong (a threshold miscalibrated, a cascade edge case nobody caught in UAT), it's wrong everywhere at once, for a governance and compliance tool, that's a materially worse failure mode than a slow rollout. |
| **What would flip it** | If UAT with real shadow-mode data comes back clean with zero surprises, and the Sales Director has low risk tolerance for a multi-month parallel-process period, big-bang becomes defensible, but I'd still want at least one real cycle of shadow-mode validation first regardless. |
| **60-second defense** | "This is a governance tool. The cost of being wrong in production is a compliance incident, not a bad user review. I'll trade a few weeks of timeline for a contained blast radius on that risk profile." |

---

### 6. Hierarchy data model: closure table, or hardcoded columns?

| | Closure table | Fixed columns (region_id, area_id, zone_id, dc_id) |
|---|---|---|
| **Why** | "All descendants of node X" is the single most common query in this system (cascade math, RBAC scoping, audit filtering), a closure table makes it a fast indexed lookup regardless of hierarchy depth. Also the only realistic path to the case study's own global/dynamic-hierarchy scaling ask. | Simpler to build and reason about right now, faster initial development, the schema is self-documenting for a fixed 6-level hierarchy. |
| **Cost** | More upfront design and query complexity than a simple fixed-column table, slightly higher storage overhead (stores every ancestor-descendant pair, not just parent-child). | If global expansion ever happens with a different hierarchy depth, this is a full schema migration and rewrite of every query that touches hierarchy, not a config change. |
| **What would flip it** | If global scale is confirmed as a non-priority for 3+ years and the team explicitly wants to optimize for Phase 1 delivery speed over future-proofing, fixed columns is a legitimate, honest trade-off, just one I'd want in writing as a documented decision, not a default. |
| **60-second defense** | "This is the one piece of technical debt I'm not willing to take on quietly, because the case study explicitly asks about global scale, and retrofitting a hierarchy model later is one of the more expensive types of rework to do after a system's already live." |

---

### 7. Workflow engine: Camunda (BPMN), or a custom-built state machine?

| | Camunda | Custom state machine |
|---|---|---|
| **Why** | Directly answers the brief's "keep approval workflows configurable" requirement, Sales Ops or Compliance can adjust the flow visually without a code deploy. Mature audit/versioning built in. | No new infrastructure dependency, the team fully owns and understands every line of the approval logic, no license or platform lock-in. |
| **Cost** | A new piece of infrastructure to operate and for the team to learn, and Camunda's BPMN modeling has its own learning curve for whoever configures workflows going forward. | "Configurable" becomes a code change and a deploy, not a business-user-editable setting, which quietly breaks the brief's own stated requirement over time as the team optimizes for shipping speed. |
| **What would flip it** | If the approval logic turns out to be genuinely simple and static (unlikely, given threshold + skip-level + delegation + escalation), a lighter custom state machine could be faster to ship and still meet the letter of "configurable" via a settings table instead of a full BPMN engine. |
| **60-second defense** | "The brief was specific about configurability being a requirement, not a nice-to-have. I don't want to be the PM who quietly downgraded that to 'configurable by an engineer,' which is what a hand-rolled state machine tends to become in practice." |

---

### 8. RBAC: hierarchy-scoped policy engine, or flat role assignments?

| | Policy engine (OPA-style) | Flat roles |
|---|---|---|
| **Why** | Permission is really "edit rights for my subtree," which isn't expressible as a fixed role without either an explosion of per-node roles or a security hole. Survives org restructures without a code change. | Simpler mental model, faster to build a first version, easier for a new engineer to understand at a glance. |
| **Cost** | Another moving part in the architecture, and policy-as-code has its own debugging complexity when something's denied that shouldn't be. | Every org restructure (a DC opens, a Zone gets reassigned) risks becoming a manual permission-fixing exercise, exactly the kind of operational fragility a governance tool shouldn't have. |
| **What would flip it** | If the hierarchy is confirmed to be genuinely static (no restructures expected within the product's realistic lifespan), flat roles might be a defensible simplification, but that's a strong assumption to make about any real org over multiple years. |
| **60-second defense** | "I'm optimizing for the failure mode that actually happens in a field sales org, someone gets promoted, a territory gets redrawn, not for the failure mode that's easiest to build for." |

---

### 9. North Star: one metric, or a two-metric constellation?

| | Constellation (cycle time + adoption) | Single metric (cycle time only) |
|---|---|---|
| **Why** | A single speed metric can be gamed by rushing approvals, which is exactly the failure mode Compliance cares about most. Two metrics that check each other are harder to hollow out. | Simpler to communicate to leadership, "one number that matters" is an easier story to tell in a steering committee meeting. |
| **Cost** | More complexity in the dashboard and in explaining success criteria, "which number matters more this quarter" becomes a real conversation that has to happen. | Optimizing purely for cycle time risks exactly the rubber-stamping failure mode my own Skeptic review flagged, fast numbers that don't reflect real scrutiny. |
| **What would flip it** | If the org has a strong, well-understood cultural norm against gaming metrics (small, trusted team, high accountability), the single-metric simplicity might be worth the risk. For a national field org with thousands of managers, I wouldn't bet on that norm holding. |
| **60-second defense** | "I'd rather explain two metrics once than explain to Compliance later why a great cycle-time number came from approvers skimming instead of reviewing." |

---

### 10. Scope additions beyond the brief: bulk import/export and approval delegation in Phase 1, or stay strictly to the five named features?

**Expect this pushback directly: "You added scope the case study didn't ask for. Isn't that exactly the kind of feature creep a good PM should resist?"**

| | Include in Phase 1 | Stay strictly to the 5 named features |
|---|---|---|
| **Why** | Both are cheap (1.5-2 person-weeks each) relative to the specific adoption risks they close, an unavailable approver blocking a subtree, and Sales Ops running a shadow Excel process because there's no bridge. These aren't nice-to-haves, they're insurance against the project's #1 named risk. | Strict scope discipline, ship exactly what was asked, resist the PM instinct to always add "just one more thing." |
| **Cost** | Two extra weeks in the Phase 1 timeline, and a legitimate fair question about scope discipline that I need a good answer for. | Real risk that the tool gets built correctly and adopted poorly, which is a worse outcome than a two-week timeline hit, an unused governance tool doesn't govern anything. |
| **What would flip it** | If Discovery interviews show approver availability isn't actually a problem in this org (e.g., strong existing delegation culture already), I'd cut approval delegation from Phase 1 without hesitation, it's not scope for its own sake. |
| **60-second defense** | "I don't add scope by default, I added exactly two things, and I can tell you precisely which named risk each one closes. That's a different thing than feature creep, feature creep is adding things because they're interesting, this is adding things because I did the risk analysis and they were the cheapest insurance available." |

---

### 11. AI-assisted target recommendations: build it, or leave it out entirely?

| | Build it (Phase 3, copilot pattern) | Leave it out |
|---|---|---|
| **Why** | Genuine differentiation versus the SPM vendor landscape (none of the reviewed vendors do CPG-specific, hierarchy-aware target recommendations), and it's a real answer to "what would you add beyond the brief," which the case study explicitly asks for. | Governance tools that work well and stay simple are underrated. Adding a probabilistic, occasionally-wrong system to something whose entire value proposition is trust and auditability is a real tension worth taking seriously. |
| **Cost** | A wrong AI-suggested target is a much worse trust failure in this context than a wrong recommendation in a low-stakes consumer product, comp and morale are directly downstream of this number. | You cede a genuine competitive differentiator, and every SPM vendor is racing toward this exact capability, standing still isn't free either. |
| **What would flip it** | If Phase 1 and 2 haven't earned real trust yet (adoption rate below target, override rate still high), I would not introduce AI recommendations on schedule, I'd hold it until the deterministic parts of the system are trusted, exactly why it's sequenced last, not first. |
| **60-second defense** | "I sequenced it deliberately last, not because it's low priority, but because introducing a probabilistic system before the deterministic one has earned trust would be a mistake. Trust has to be built in the right order." |

---

## Part 2: Questions to Ask the Interviewer, Organized by What They'd Actually Change

**Tactical note before the list:** don't ask all of these. Pick 3-4 that would most change your actual approach, ask them in the first five minutes to frame your answer, and hold the rest in reserve to ask naturally when the relevant sub-topic comes up. Asking 12 questions upfront reads as stalling, not rigor. The goal is showing that your design changes based on the answer, not just that you know what to ask.

### Tier 1: Ask these first, they change the shape of the whole answer

| Question | What it resolves | How my approach changes based on the answer |
|---|---|---|
| "What does the manual process actually cost today, in cycle time, and do you have a number, or is 'slow' the only signal?" | The North Star baseline and target are currently placeholders | Without a real baseline, I can't credibly claim "under 5 days" as a target, I'd reframe the whole KPI section around "reduce by X%" instead of an absolute number until this is confirmed |
| "Is 'Threshold Manager' always the same person as the 'Skip-Level Manager,' or a genuinely separate role?" | The entire approval state machine depends on this | If they're always the same person, the dual-approval flow collapses into a single approval step, meaningfully simpler to build and faster for users. If they're different, I need the parallel/sequential approval design I proposed |
| "Does the target number that comes out of this system feed directly into incentive compensation calculations?" | Whether this needs SOX-adjacent controls, which is a materially bigger compliance scope than "just" an audit trail | If yes, I'd flag this as changing the Legal/Compliance review from a checklist item to a formal compliance sign-off gate before Design, not just before launch |
| "Has something like this been attempted before, and if so, why did it stall or fail?" | Nothing is worse than repeating a failure the organization already knows about | If there's a prior failed attempt, the adoption-risk mitigations become the most important part of the whole plan, not a supporting section |

### Tier 2: Ask when the relevant topic comes up naturally

| Question | What it resolves |
|---|---|
| "How clean is the current org hierarchy data, is Region/Area/Zone/DC mapping already in a system somewhere, or largely tribal knowledge?" | Whether Discovery needs a data-cleanup buffer, a common silent timeline killer I'd rather surface than assume away |
| "Does the company already have an enterprise agreement with any sales performance vendor we're not using?" | Could invalidate the build recommendation entirely before any engineering work starts |
| "What's the org's actual risk tolerance for running the legacy process and the new tool in parallel, weeks, or does leadership want this done in one cycle?" | Directly determines whether phased pilot or big-bang rollout is the right call |
| "Is global/multi-country expansion a near-term roadmap item, or a 3+ year aspiration mentioned to test how I think about scale?" | Changes how much I'd actually invest in the closure-table hierarchy model now versus documenting it as a future consideration |
| "What's the real approval SLA expectation, hours or days, and is there an existing escalation culture I should design around instead of inventing one?" | Directly informs whether 48 hours is a reasonable default or arbitrary |
| "Who is the actual budget and headcount owner for this, and is the 9-11 person team realistic, or am I sizing against a much smaller available team?" | If the real team is 3-4 people, the whole phasing and timeline needs to compress hard, this isn't a cosmetic detail |

### Tier 3: Save for the end, these test whether you're thinking past the build

| Question |
|---|
| "What does success look like to you personally in this role, six months in?" |
| "What's the biggest reason a project like this has failed at this company before, if anything?" |
| "Who on the Compliance or Legal side would actually need to sign off, and have they been part of scoping conversations like this before?" |

---

## Part 3: The Meta-Point, in Case You're Asked Directly

If an interviewer asks "which of these decisions are you least confident in?", the honest answer is the build-vs-buy call (decision 3) and the skip-level materiality question (decision 4). Say that. A candidate who claims total confidence in every call across a case this size is either not thinking hard enough or not being honest about it, and experienced interviewers can tell the difference.
