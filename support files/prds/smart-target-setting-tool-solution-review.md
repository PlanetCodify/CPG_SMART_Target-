# SMART Target Setting Tool — PRD (Comprehensive Edition)

| Field | Value |
|---|---|
| **Feature/Initiative** | SMART Target Setting Tool |
| **DRI (PM)** | Pranav Gupta |
| **Stage** | Solution Review — comprehensive case-study edition, covers Discovery through Launch |
| **Version** | v2 — full rewrite against the original case-study brief, with every assumption and trade-off justified explicitly and web-researched market evidence incorporated |
| **Last Updated** | August 17, 2026 (v1: August 13, 2026) |
| **Status** | Draft — for stakeholder review |
| **Stakeholders** | Sales Director (exec sponsor), Regional/Area/Zone Heads, DC Sales Reps, Threshold Managers, Skip-Level Managers, IT Ops, Compliance |
| **Source** | Case-study brief, verbatim extraction: "SMART Target Setting Tool — CPG Giant" (3-page brief; company deliberately anonymized as "CPG Giant" — no real company identified, confirmed with the requester, so all market research below is general CPG/FMCG and SPM-industry evidence, not company-specific) |

**What changed in this revision, and why it matters:** the brief itself asks for seven deliverables — project plan, team plan, tech stack, feature prioritization, risk management, KPIs, and additional feature recommendations — and every one of those already existed in v1. This revision doesn't add new sections so much as it removes every unsupported assertion and replaces it with either a cited external source or an explicit, reasoned trade-off. Where v1 said "my working assumption is X," this version says why, what the alternative would have looked like, what it costs to be wrong, and what evidence would change the call. That distinction — assumption vs. justified position — is the actual point of this rewrite.

---

## TL;DR

A CPG company sets and cascades sales targets manually today, through spreadsheets, across six hierarchy levels (Sales Director → Region → Area → Zone → DC → DC Sales Rep). It's slow, error-prone, and nobody can reconstruct who changed what or why. This PRD specs a tool that auto-cascades target changes down the hierarchy, enforces threshold-based and skip-level approvals on manual edits, and logs everything for audit — exactly the five capabilities named in the brief, plus two additions justified in Section 9 (bulk Excel import/export, approval delegation).

**The single load-bearing judgment call in this entire document:** build in-house rather than buy. Section 2 now backs that with live market research across two vendor categories (horizontal SPM/ICM platforms and CPG-native distribution management systems) instead of asserting it, and still keeps the decision open pending a Discovery-stage spike — not because the research is inconclusive, but because a decision this consequential shouldn't be closed by a PRD author alone.

**The single biggest risk isn't the engineering, it's adoption.** Industry data on enterprise software rollouts backs this concern with real numbers, not just PM instinct (Section 11) — roughly 70% of software rollouts underperform their adoption goals, and shadow-spreadsheet processes are a well-documented failure mode specifically in the first 90 days post-launch. Everything in the rollout plan is built around proving speed and trust in that window before compliance is forced.

**Phase 1** (≈7.5 months to national rollout) ships the five brief-specified features plus the two justified additions. **Phase 2** closes the loop on the brief's stated "performance tracking" goal with a real-time attainment dashboard and a what-if simulator. **Phase 3** adds AI-assisted target suggestions (as a copilot, not an autopilot) and the dynamic hierarchy engine needed for the brief's stated global-scale ambition.

---

## 1. Problem Statement, Restated

**As given in the brief (verbatim, condensed):** "A CPG Giant's Sales Director is responsible for defining and distributing sales targets across the entire national sales hierarchy. The current process is manual, inefficient, and lacks real-time visibility. To improve governance and performance tracking, the organization is developing a SMART Target Setting Tool."

**Why restating it matters, and what changes if you don't:** the brief's own three adjectives — "manual, inefficient, lacks real-time visibility" — read as one complaint but actually describe two independent failure modes, and treating them as one is the most common shallow response to this brief:

| Failure mode | What it actually means | Who cares most | What happens if only this half gets solved |
|---|---|---|---|
| **Speed** (manual, inefficient) | A target change has to be re-typed by hand at up to five sequential layers before it reaches a rep. Every re-key is a chance for a transcription error and adds calendar days. | Sales Director, Regional/Area/Zone Managers — they feel this as lost weeks every cycle | You ship something fast but ungoverned — an Excel macro or a simple spreadsheet-import tool would solve this alone, and Compliance would rightly reject it |
| **Trust** (lacks visibility, governance) | Nobody can reconstruct who changed a number, when, or why, if a target or a downstream comp payout is disputed. | Compliance, and — critically, a persona the brief itself never names, see Section 3's flagged gap — the DC Sales Rep whose comp depends on the final number | You ship a fully audited, glacially slow approval chain that nobody uses, because it's slower than the email process it replaced |

This PRD is built to solve both simultaneously, which is *why* five of the seven brief-specified deliverable areas (trickle-down, threshold approval, skip-level approval, audit trail, RBAC) exist as a bundle rather than a phased list — removing any one of them re-creates one of the two failure modes above.

**Business cost of the status quo, quantified where possible:** the brief doesn't supply a real baseline (flagged as an explicit open question — Section 19), so no cycle-time number in this document should be read as measured. What can be quantified from research instead: quota-setting cadence should generally track sales-cycle length (monthly for sub-3-month cycles, quarterly for 4–12 month cycles), which supports treating this as a quarterly-rhythm product rather than a continuous one — a design assumption used throughout this PRD (Sections 6, 7, and the linked `activation-analysis` and `retention-analysis` documents).

---

## 2. Strategic Fit: Build vs. Buy

This is the single most consequential judgment call in the PRD, so it gets the most rigorous treatment. Full supporting research lives in `research-synthesis/competitor-analysis-spm-tools.md` (revised Aug 17, 2026 with live G2/Capterra data); this section summarizes the decision logic.

### 2.1 What the market actually offers — two categories, not one

The first pass at this research (v1 of this PRD) compared only horizontal Sales Performance Management (SPM) / Incentive Compensation Management (ICM) platforms. That was an incomplete comparison set, and this revision closes the gap.

**Category 1 — Horizontal SPM/ICM platforms** (Anaplan, Varicent, Xactly, SAP SuccessFactors Incentive Management, Salesforce Spiff, Performio, Everstage): comp-plan-first tools built for flatter B2B sales orgs. Live research findings that matter for this decision:

- **Xactly Incent's average implementation time is ~5 months** per aggregated G2 reviews, and reviewers specifically flag it as "very challenging to configure and maintain for mid-large size companies" — real evidence, not assumption, for the concern that retrofitting a six-level CPG hierarchy onto a comp-plan-first data model is slow.
- **Camunda-class workflow engines run $50K–$200K+/year in enterprise contracts** with a "steep" learning curve for non-technical stakeholders per aggregated reviews — relevant because several SPM vendors' "configurable approval workflows" claims still require this class of underlying engine or professional-services configuration to reach CPG-specific skip-level logic.
- **None of the seven vendors' public materials describe a skip-level approval requirement — sign-off by the manager one level above the editor's direct manager — as a first-class, named capability.** This is the sharpest evidence for the build case: it's not that vendors do this differently, it's that the primitive itself doesn't appear to be productized anywhere in this category.

**Category 2 — CPG-native Distribution Management Systems (DMS/SFA)**, e.g., **FieldAssist**, **Bizom**: this category didn't appear in the original research pass because the search terms were scoped to "SPM vendor," not "CPG distribution software" — a real gap in v1's methodology, worth naming honestly. These platforms are purpose-built for exactly this hierarchy shape (CFA → super stockist → distributor → sub-distributor → wholesaler, structurally close to Region→Area→Zone→DC) because that's the CPG go-to-market model their whole product is designed around. They have real approval-workflow and audit-trail infrastructure — but it's wired to *pricing updates and outlet master data*, not to a *target/quota value with skip-level governance*. Extending either platform to do what this brief needs means building the actual differentiating feature as custom configuration on top of someone else's platform — which doesn't avoid the engineering effort, it just adds a licensing cost on top of it.

### 2.2 The decision matrix

| Criterion | Build | Buy (Category 1: SPM/ICM) | Buy (Category 2: CPG DMS/SFA) |
|---|---|---|---|
| Hierarchy-depth fit | Purpose-built to our exact 6-level structure | Medium — configurable but generalist, retrofitting costs professional-services money | High structural fit, but wrong object (pricing/outlet data, not target cascade) |
| Skip-level approval as a named primitive | Purpose-built (PRD 4.3) | Not found in any of 7 vendors' public materials | Not found — approval depth exists for a different object |
| Time to value | ~7.5 months to national rollout | Xactly: ~5 months average implementation (real data point); others unconfirmed but enterprise-typical 3-6 months | Faster if only distribution features needed; slower once skip-level target governance is custom-built on top |
| Ongoing cost model | Engineering + maintenance, no per-seat licensing | Per-seat, e.g. Spiff $75/user/year entry tier + onboarding surcharges + per-user fees; scales badly at thousands of DC reps | Per-seat/per-outlet, typically bundled with distribution-ops features we don't need |
| Vendor lock-in / roadmap dependency | None | Real — core sales governance now depends on a vendor's roadmap | Real, same concern |
| LDAP/DMS/ERP integration depth | Native, designed for our stack from day one | Configurable, but a services cost | Configurable, but a services cost |
| Differentiated IP retained | Yes — encodes our specific threshold/skip-level policy as owned business logic | No | No |

### 2.3 Why build wins, using two lenses from the framework library

- **Switching costs / process power:** a tool built natively on our org hierarchy, LDAP, and DMS becomes progressively more embedded and harder to displace, and it encodes our specific approval policy as configurable business logic, not a workaround bolted onto someone else's data model.
- **Counter-positioning:** SPM vendors are built to serve horizontal B2B sales orgs profitably; retooling their product for a CPG DC-hierarchy isn't a business model they're incentivized to chase — that gap is exactly where an internal build has room to win without competing head-on. CPG-native DMS vendors are built to serve distribution and retail execution profitably; retrofitting governed target-cascade logic onto their platform isn't their business model either. **Build sits in the intersection neither category is built to serve.**

### 2.4 What would change the recommendation

Stated honestly, not as a formality: if the build-vs-buy spike (mandatory Discovery gate, not optional) surfaces an underused Anaplan, SAP, or Varicent license already inside the enterprise agreement, or if a live FieldAssist/Bizom demo shows skip-level target governance as an actual configurable capability (not just pricing/master-data approval), the calculus changes and this recommendation should be revisited in writing, not quietly overridden. My own Skeptic review of v1 (see `prds/smart-target-setting-tool-review-panel.md`) correctly flagged that this analysis read as pre-decided from the start. Adding real market data in this revision is a partial answer to that critique, but it doesn't fully resolve it — the spike, run by someone other than the PM who wrote this recommendation, is what actually resolves it.

**A finding that complicates the recommendation, kept in rather than smoothed over:** a documented case study (via Anaplan implementation partner Accelytics) describes a real, named-industry CPG beverage manufacturer that built "a hierarchy-based adjustment tool" in Anaplan where "higher-level adjustments automatically cascaded down for subsequent review" — eliminating manual file distribution. That's a real precedent for close-to-our-spec cascade-with-review behavior being achievable on a Category 1 platform, which is a stronger buy-side data point than the original version of this PRD had when it claimed no vendor "productizes" this. The honest, narrower version of the claim still holds: it's an achievable *configuration outcome* on a flexible modeling platform, not an out-of-the-box feature, and the case study doesn't describe skip-level approval (sign-off from one level above the direct manager) or threshold-band-triggered routing — this brief's two most CPG-specific governance primitives. The gap narrows; it doesn't close. Full writeup in `research-synthesis/competitor-analysis-spm-tools.md`, Category 3.

**The strongest evidence found for why the adoption risk in Section 9 is worth this much mitigation effort:** a Harvard Business School case, "Reimagining Hindustan Unilever (A)" (HBS #524020), documents that HUL — a real, top-tier CPG giant — spent three years pushing a retailer-facing digitization app before it saw real traction, with the documented failure mode being "installations, not adoption": high app installs that didn't convert into actual usage, because users preferred the human relationships the tool was meant to replace. This is a materially stronger anchor than an industry-average statistic because it's the exact failure mode (login/install ≠ real usage) this PRD's Adoption Rate metric (Section 6) is deliberately designed around, at a real, named CPG company.

### 2.5 Non-Goals for V1

- Not a compensation/payout calculation engine — target-setting only; ties to ICM systems are a Phase 3 consideration (Section 12).
- Not replacing the DMS or ERP; it consumes and feeds them via integration, not a system of record for distributor or SKU-level data.
- Not a dynamic, fully configurable global hierarchy in Phase 1 — V1 hard-codes the given six-level structure, though the data model is designed to scale later without a rebuild (Section 13).

---

## 3. Users, Jobs to Be Done, and the Persona Gap

### 3.1 Persona table (JTBD framing)

| Persona | Job to Be Done | Sees | Can Edit | Approves |
|---|---|---|---|---|
| **Sales Director** (primary) | When I set the national number for the quarter, I want it to cascade fairly and immediately to every rep, so I can trust the numbers in the field without spending weeks reconciling spreadsheets. | Full hierarchy | National target | N/A (top of chain) |
| **Regional/Area/Zone Manager** | When my target changes or I need to adjust for local market reality, I want to edit within my authority and know exactly what happens next, so my change doesn't look like I went around the process. | Own subtree + descendants | Next-level-down targets within scope | Threshold/skip-level approvals if configured as approver |
| **DC Sales Rep** | When my target is set, I want to see what it is and trust it was derived fairly relative to my peers, so I can plan territory coverage and trust my incentive payout. | Own target only (read-only) | None | None |
| **Threshold Manager** | When someone edits a target beyond policy, I want to be notified with full context and a fast way to approve or reject, so I'm not a bottleneck and nothing risky reaches the field silently. | Configurable scope (typically Sales Ops / a named controller role) | Approval decisions only | Threshold-breach edits |
| **Skip-Level Manager** | Same as above, one level up | One level above the direct manager of the edited node (system-derived) | Approval decisions only | Any manual override, regardless of size |
| **IT Ops** | When this tool goes live, I want it to plug into existing LDAP/AD and downstream systems with minimal bespoke integration, so I'm not maintaining a fragile one-off. | Admin console | Hierarchy master data, integration config | N/A |
| **Compliance** | When a target is disputed or audited, I want a complete, immutable record of who changed what, when, and who approved it, so we can defend the number without reconstructing it from email threads. | Full audit log (read-only) | None | N/A |

### 3.2 The gap this document names on purpose, rather than quietly patching

Every persona above who has read/edit/approve rights on a target has a fully specified experience in this PRD. **The DC Sales Rep — the person the final number actually lands on, and whose comp is downstream of it — has exactly one row in the table above, and it's entirely passive.** This was surfaced by a formal multi-perspective review (`prds/smart-target-setting-tool-review-panel.md`), specifically the UX Research and simulated Customer Voice agents, deliberately included to stress-test this document rather than rubber-stamp it:

> **UXR reviewer:** "Has anyone talked to a DC Sales Rep specifically? Every persona above them has a voice in this document; the rep, who's most affected by the final number, currently doesn't."

> **Simulated DC Rep:** "I just want to know my number is fair and I want to see it as early as possible so I can plan my month. Nothing in here tells me when *I* find out my target, only when the managers above me finish approving it."

**What this PRD commits to concretely, not just as a flag:** a read-only in-app notification the moment a rep's target clears final approval, showing the number, the calculation basis (proportional vs. trailing-actuals — Section 6.1), and a link to the audit event that finalized it. This is scoped into Phase 1 as a small addition to the notification feature (Section 9's build order, Sprint 3), not deferred to Phase 2 — the gap is real, so the fix ships with the rest of the governance core, not after it. What remains genuinely open is *how early* a rep should see a pending (not-yet-approved) number — showing an unapproved number risks confusing "your target" with "your target as of right now, subject to change," which cuts against the trust half of the problem statement (Section 1). That trade-off is logged in Section 16, Decision 11, as unresolved pending real Discovery interviews with DC Sales Reps specifically (not yet conducted — see `research-synthesis/user-research-synthesis-target-setting.md`).

### 3.3 Open question flagged for Discovery, not assumed

Is "Threshold Manager" always the same person as the node's Skip-Level Manager, or a separate governance role (e.g., a Sales Ops controller)? The brief lists them as two distinct approval requirements. This PRD assumes they're independently configurable and can be the same or different people per hierarchy level — this materially affects the approval state machine (Section 5) and needs confirmation with the Sales Director and Compliance before Design sign-off (tracked in Section 19).

---

## 4. Solution Overview: Core Feature Specs

All five features below are named directly in the brief. None are separable without leaving a governance gap Compliance would reasonably block on — this is why they ship together in Phase 1 rather than being spread across phases (justified further in Section 9).

### 4.1 Trickle-Down Logic

**Default behavior:** when a target changes at any node by delta Δ (new value minus old value), the system distributes Δ across that node's direct children in proportion to each child's current share of the parent's total. For a parent with old total `T_old` and new total `T_new`, each child `i` with current target `t_i` gets:

```
new_t_i = t_i × (T_new / T_old)
```

This preserves each child's relative share rather than splitting the delta evenly, avoiding punishing high performers or over-rewarding low performers purely because of where they sit in the tree.

**Trade-off: allocation basis (proportional share vs. trailing-actuals vs. equal split) — justified in full:**

| | Proportional share (default) | Trailing-3-month-actuals weighted | Equal split |
|---|---|---|---|
| **Why choose it** | Simple, explainable, preserves relative position, no historical data dependency to bootstrap | Corrects for stale skew — a node underperforming for two quarters shouldn't keep an inflated share just because its target was set high once | Only defensible option for brand-new, zero-base nodes |
| **Cost of choosing it** | Freezes in whatever skew already existed; if Region A got an inflated target three cycles ago for reasons no longer valid, proportional math perpetuates it forever | Needs clean trailing-actuals data — a real dependency risk if DMS/ERP integration isn't solid; harder to explain to a manager who sees "why is my number different from what I expected" | Ignores performance entirely; unfair to strong performers outside the zero-base case |
| **What would flip the default** | If Discovery reveals the current manual process has known, long-standing skew stakeholders want corrected, default to trailing-actuals instead | — | — |
| **Decision** | **Ship proportional-share as default, but make it configurable** (see below) — not a fixed A/B test candidate; see `decisions/experiment-decision-log.md` Decision 2 for why a randomized test doesn't fit here | | |

**Configurable allocation basis:** proportional to current target share (default), proportional to trailing 3-month actual sales, or equal split. Configurable because pure share-based cascading amplifies existing skew over multiple cycles — Sales Ops should be able to reset the basis periodically.

**Edge case — zero-base node:** if `T_old = 0` (new DC or territory with no prior target), proportional math is undefined. Falls back to equal split across siblings with the same zero-base condition, flagged for manual review before publish.

**Manual override:** any user can enter a value at their node directly instead of accepting the auto-cascaded number. The override becomes the new anchor for that subtree — cascading below it uses the override value, not the system-calculated one.

**Trade-off: cascade timing (approval-gated vs. provisional-then-reconcile) — the highest-stakes call in this document:**

| | Approval-gated (chosen) | Provisional / flow-then-reconcile |
|---|---|---|
| **Why choose it** | A bad override at Region level shouldn't reach hundreds of DC reps before a human catches it. Once a rep sees a number, correcting it has a real trust cost even if fixed same-day | Feels faster and more real-time; managers below the edit aren't blocked waiting on someone else's approval |
| **Cost of choosing it** | Every override adds approval latency to its entire subtree — if approvers are slow, this directly drives the SLA-breach and adoption risk in Section 11 | If rejected, you're reconciling a number reps already saw and possibly acted on — a support/trust cost that undermines the "audit trail as source of truth" pitch to Compliance |
| **What would flip it** | If real pilot data shows approval turnaround is consistently under a few hours (not the 48h SLA ceiling), a hybrid — provisional for low-value/low-risk overrides only, gated for threshold breaches — becomes defensible | — |
| **Reversibility** | **No** — once a provisional cascade reaches thousands of DC reps, you can't cleanly un-ring that bell if the edit gets rejected. Per the decision framework's own exception list (regulatory/compliance-driven decisions skip the statistical-test process), this is a **skip-the-framework, just-ship** case, not an experiment candidate | |
| **Decision** | **Approval-gated.** An edit does not propagate to descendants until it clears required approvals. Until then, descendants keep their last approved value and the UI shows the parent node as "pending." | |

| Scenario | Input | Expected Behavior |
|---|---|---|
| Happy path | Sales Director raises national target 8% | All descendant nodes auto-recalculate proportionally; no approval needed, no manual override occurred |
| Manual override within threshold | Area Manager sets a Zone target 4% above auto-calculated value, threshold band ±5% | Requires Skip-Level approval only (no threshold breach); cascades once approved |
| Manual override beyond threshold | Zone Manager sets a DC target 15% above auto-calculated value, threshold band ±5% | Requires both Threshold Manager and Skip-Level Manager approval; cascades once both clear |
| Zero-base node | New DC added mid-cycle with no prior target | System flags for manual entry; equal-split fallback shown as a suggestion, not auto-applied |
| Simultaneous conflicting overrides | Two managers at different levels submit conflicting overrides in the same short window, before either is approved | **Open gap, flagged by Engineering review** (`prds/smart-target-setting-tool-review-panel.md`) — not yet specified. Proposed resolution: last-submitted-wins at the API layer with the earlier submission auto-rejected and the submitter notified with a diff, rather than silent overwrite. Needs a dedicated technical design session before Sprint 1 (Section 9) |
| Reject | User attempts to edit a node outside their assigned hierarchy scope | Blocked at the API layer (403), logged as an access-control audit event |

### 4.2 Threshold-Based Approval Logic

Every node has a configurable upper/lower band (percentage or absolute, admin's choice) around the system-calculated value. An edit landing outside the band routes to the Threshold Manager for that node before it can cascade. Bands are set per hierarchy-level-type by default (e.g., "±5% for all Zones") with per-node override for known outliers (e.g., a DC with volatile seasonal demand).

**Trade-off: threshold band width is a policy decision, not an engineering one.** Too tight creates approval fatigue that looks like adoption failure but is actually a config problem; too loose creates a governance gap. This PRD does not set a default band value — that's owned by Sales Ops/Compliance in a dedicated Discovery workshop (Section 14), not invented here. What the metrics framework does specify: monitor override rate as the diagnostic signal for miscalibration (`metrics-framework-2026-08-13.md`), and recalibrate after the pilot cycle.

### 4.3 Skip-Level Approval Requirement

Any manual edit — inside or outside the threshold band — requires sign-off from the manager one level above the editor's direct manager, derived automatically from the hierarchy tree (not hardcoded per node, so it stays correct as the org changes). If a threshold breach also applies, both approvals are required; the system merges them into a single approval task if the same person holds both roles, otherwise runs them in parallel (configurable to sequential if Compliance prefers a stricter order).

**Trade-off: skip-level on every edit (as specified) vs. a materiality floor — worth challenging in the room, not just accepting:**

| | As specified (skip-level on every edit) | Materiality floor (e.g., skip-level only above 2%) |
|---|---|---|
| **Why choose it** | Governance intent is explicit: any deviation, however small, gets a second set of eyes. No ambiguity about what needs sign-off | Reduces approval volume/fatigue dramatically — most manual edits are small local corrections that don't need major-swing scrutiny |
| **Cost** | Approval fatigue at scale — thousands of tiny edits requiring the same sign-off as a major one, exactly the friction that pushes managers back to Excel | Creates a category of unreviewed manual changes — precisely the audit gap this project exists to close; Compliance is unlikely to accept this without a strong case |
| **What would flip it** | Real pilot data on edit-size distribution — if 80%+ of edits are trivially small, bring that data to Compliance and propose the floor as a **Phase 2 refinement**, not a Phase 1 default. Not a unilateral PM call against a stated governance requirement | |
| **Decision** | **Build exactly as specified for Phase 1** — Compliance's intent was explicit in the brief. Revisit with real usage data, flagged as the first thing to bring back to Compliance post-pilot, not something to quietly soften | |

### 4.4 Audit Trail & Logs

Append-only, immutable event log. Every state-changing action records: actor, timestamp, node, field, old value, new value, change type (auto-cascade vs. manual override), triggering approval chain, and each approver's identity and decision timestamp. Built as core platform infrastructure in Sprint 0, not bolted on later — retrofitting an audit trail after the fact always misses the first few weeks of real data, which is exactly when Compliance will ask for it.

**Open question for Compliance, not assumed:** retention period. This PRD uses 7 years as a placeholder (common for finance-adjacent enterprise records) pending confirmation — flagged as **blocking Design sign-off**, not a soft open item, per the Legal/Compliance review agent (`prds/smart-target-setting-tool-review-panel.md`).

### 4.5 Role-Based Access Control

RBAC scoped to hierarchy subtree, not flat roles. A Zone Manager's permission isn't "edit targets" — it's "edit targets for nodes in my subtree," computed dynamically from the hierarchy. Implemented via a policy engine (Section 12) rather than hardcoded checks, so it survives org restructures without a code change.

**Trade-off: policy engine (OPA-style) vs. flat role assignments:**

| | Policy engine (chosen) | Flat roles |
|---|---|---|
| **Why choose it** | "Edit rights for my subtree" isn't expressible as a fixed role without either an explosion of per-node roles or a security hole. Survives org restructures without a code change. Real-world precedent: Netflix uses OPA for context-aware access control across thousands of microservice instances; Pinterest's OPA-based Kafka access control handles ~400K QPS without caching at peak — evidence this pattern holds at real enterprise scale, not just in theory | Simpler mental model, faster first version, easier for a new engineer to understand at a glance |
| **Cost** | Another moving part in the architecture; policy-as-code has its own debugging complexity when something's denied that shouldn't be | Every org restructure (a DC opens, a Zone gets reassigned) risks becoming a manual permission-fixing exercise — operational fragility a governance tool shouldn't have |
| **What would flip it** | If the hierarchy is confirmed genuinely static (no restructures expected within the product's realistic lifespan) — a strong assumption to make about any real org over multiple years | |
| **Decision** | **Policy engine (OPA or equivalent).** Optimizing for the failure mode that actually happens in a field sales org — someone gets promoted, a territory gets redrawn — not the one that's easiest to build for | |

---

## 5. Approval State Machine

```
Draft → [Threshold breach? → Pending Threshold Approval] → [Pending Skip-Level Approval] → Approved → Cascaded
                                                                                          ↘ Rejected → Reverted to prior value
```

SLA timer starts when an approval task is created. If unresolved past a configurable window (default 48 hours), auto-escalate to the approver's own manager and notify via email + in-app.

**Trade-off: SLA escalation timer default (48 hours) — justified as a low-stakes, reversible config value:**

- **Reversibility:** Yes — pure config value.
- **Risk:** Low. If the timer is too long, approval bottlenecks (the #1 named risk in Section 11) persist; if too short, it escalates prematurely and annoys approvers who were about to act. Both failure directions are cheap to observe and cheap to fix.
- **Decision:** Ship the 48-hour default, monitor SLA breach rate (already an alert-thresholded metric — `metrics-framework-2026-08-13.md`), and tune based on the pilot region's real data. No test infrastructure investment justified for a config value this cheap to adjust after the fact — per the decision framework's statistical-power section, this doesn't clear the bar for a formal experiment (`decisions/experiment-decision-log.md`, Decision 3).

This SLA/escalation mechanism exists specifically to prevent the #1 adoption risk in Section 11: a slow approver silently stalling an entire subtree's targets — a risk the journey map (`journey-maps/regional-manager-target-setting-journey.md`) independently surfaces as the single worst pain point in the current manual process ("no visibility into approval status; an unavailable approver can block the whole chain for days").

---

## 6. Success Metrics (KPIs for Success — Brief Deliverable #6)

### 6.1 Why a two-metric constellation, not a single North Star

Per the `/define-north-star` framework's own guidance, a single North Star metric works well for PLG/consumer products with a clear activation moment. It can mislead for complex B2B enterprise products with multiple stakeholders — exactly the situation here. Sales Director, Regional/Zone Managers, DC Reps, Threshold/Skip-Level approvers, IT Ops, and Compliance all care about different things: speed, fairness, low friction, and audit defensibility, respectively. Forcing one metric would optimize for one stakeholder's win at another's expense — e.g., pure speed could tempt shortcuts around approval, which Compliance would rightly reject. Full validation against the standard North Star criteria (measurable, actionable, leading, understandable, ungameable) lives in `analyses/north-star-q3-2026.md`.

### 6.2 The constellation

| Metric | Core Action | Formula | Baseline | Target |
|---|---|---|---|---|
| **Cycle Time** (governance speed) | Full national target set cascades from Sales Director input to 100% approved at DC Rep level | Business days, national number published → last DC Rep target approved | Unconfirmed — must come from Sales Ops in Discovery Week 1, not invented here (see Section 19) | <5 business days by the second full national cycle |
| **Adoption Rate** (trust) | Eligible manager logs in and completes target-setting actions inside the tool, not via shadow spreadsheet | % of eligible managers with zero out-of-tool target changes during the cycle | 0% (pre-launch) | >90% by cycle 3 |

**Why two, not one:** cycle time can be gamed by rushing approvals (bad for Compliance); adoption can be gamed by logging in without real engagement. Together, they check each other — a fast cycle with low adoption means people are still working around the tool, not through it.

**Why Adoption Rate is defined as "zero out-of-tool changes," not "logged in":** this precise distinction is not a theoretical nicety. A real, named CPG giant's own documented experience (Hindustan Unilever's Shikhar retailer app, HBS case #524020 — full detail in Section 2.4 and `research-synthesis/competitor-analysis-spm-tools.md`) shows installs/logins can look healthy for years while real usage stays low — "installations signaled higher acquisition" but "didn't convert into adoption." Defining the metric around real compliant usage rather than access is a direct, evidence-backed response to that exact failure pattern, not a hypothetical concern.

**Why <5 business days is a credible target, not an invented one:** independent of this project, a documented Anaplan case reports planning cycles reduced "from weeks to days" through hierarchy-based planning transformation — external validation that this class of result is achievable for comparable planning workflows, even though the specific baseline for this brief's process remains unconfirmed (Section 19).

### 6.3 Full metric hierarchy

| Tier | Metric | Target | Cadence | Owner |
|---|---|---|---|---|
| Lagging (quarterly) | Target-setting cycle time | <5 business days by cycle 2 | Per cycle | Sales Director / PM |
| Lagging (quarterly) | Active compliant usage rate | >90% by cycle 3 | Per cycle | PM |
| Lagging (quarterly) | Forecast accuracy (variance vs. final approved target) | Improve vs. cycle-1 measurement | Quarterly | Sales Ops |
| Lagging (quarterly) | Compliance audit findings tied to target-setting | 0 | Quarterly | Compliance |
| Leading (weekly, in-cycle) | % of nodes auto-cascaded without manual override | Track and trend, no fixed target — a diagnostic signal, not a KPI to minimize by policy | Weekly | PM |
| Leading (weekly) | Average approval turnaround time | <24 hours | Weekly | PM |
| Leading (weekly) | SLA breach rate (approvals >48h) | <10%, escalate if >25% | Weekly | PM |
| Leading (weekly) | % eligible managers logged in during cycle | >90% by cycle 3 | Weekly | PM |
| Input (daily) | Manual overrides submitted | Monitor for spikes | Daily | Sales Ops |
| Input (daily) | Approvals completed | Monitor volume | Daily | PM |
| Input (daily) | Audit log events written | 1:1 with every state change, zero gaps | Daily | Compliance / Eng |
| Input (daily) | System uptime | ≥99.5% during cycle window | Daily | IT Ops |

**Guardrails against gaming:** audit trail completeness = 100%, non-negotiable — a fast cycle achieved by skipping logged approval is a governance failure, not a win. SLA breach rate <25% pairs with a Compliance-owned spot-audit sample of approval decisions each cycle, because breach rate alone won't catch rubber-stamping.

**Kill/escalate criteria:** if SLA breach rate exceeds 25% for two consecutive cycles post-launch, that's a signal the approval design — not the users — is the problem. Pause further rollout and revisit threshold bands and escalation timers before expanding to more regions.

**Pilot-specific metric selection, and why it differs from the national KPI set:** the pilot region needs metrics that produce a trustworthy go/no-go signal without a control group (a formal A/B test doesn't fit here — see Section 16, Decision 1). Running a STEDII scoring pass (`analyses/experiment-metrics-pilot-evaluation.md`) on the candidate metrics shows **SLA breach rate scores highest (18/18)** and is the most direct proxy for the #1 named risk — it's the primary pilot go/no-go metric, not cycle time, which scores lower (15/18) because a single pilot cycle gives only one reading and is confounded by real regional market conditions.

Full dashboard design, alert thresholds, and correlation-validation plan (including an honest note that a single pilot region/cycle doesn't meet the metrics-framework's own minimum data-quality bar for trusting correlations) live in `metrics-framework-2026-08-13.md`.

---

## 7. Feature Breakdown & Prioritization (Brief Deliverable #4)

### 7.1 Phase 1 — Governance MVP (national rollout)

All five brief-specified features ship together in Phase 1 — not separable without leaving a governance gap Compliance would reasonably block on (Section 4's framing). What's genuinely prioritized is **build sequence within Phase 1**, using RICE (Reach × Impact × Confidence ÷ Effort, illustrative scoring), plus two additions justified below.

| Feature | Reach | Impact | Confidence | Effort (person-wks) | RICE | Build order |
|---|---|---|---|---|---|---|
| RBAC + LDAP/SSO foundation | 5 | 3 | 100% | 4 | 3.8 | Sprint 0 |
| Hierarchy data model + admin CRUD | 5 | 3 | 100% | 5 | 3.0 | Sprint 0 |
| Audit trail infrastructure | 5 | 2 | 100% | 3 | 3.3 | Sprint 0-1 |
| **Bulk Excel import/export** *(addition)* | 4 | 2 | 90% | 2 | 3.6 | Sprint 1-2 |
| Trickle-down engine + hierarchy tree UI | 5 | 3 | 80% | 8 | 1.5 | Sprint 1-2 |
| Notifications (email + in-app, incl. DC Rep final-target notice, Section 3.2) | 5 | 1.5 | 90% | 2 | 3.4 | Sprint 3 |
| Threshold-based approval workflow | 5 | 2 | 90% | 5 | 1.8 | Sprint 3 |
| Skip-level approval workflow | 5 | 2 | 90% | 4 | 2.3 | Sprint 3-4 |
| **Approval delegation (out-of-office proxy)** *(addition)* | 3 | 2 | 80% | 1.5 | 3.2 | Sprint 4 |

### 7.2 Justifying the two additions beyond the brief — anticipating the "isn't this scope creep" pushback directly

**Expect this question in review: "You added scope the case study didn't ask for. Isn't that exactly the kind of feature creep a good PM should resist?"**

| | Include in Phase 1 (chosen) | Stay strictly to the 5 named features |
|---|---|---|
| **Why** | Both are cheap (1.5-2 person-weeks each) relative to the specific, named adoption risks they close — an unavailable approver blocking a subtree (Section 11's #1 risk), and Sales Ops running a shadow Excel process because there's no bridge (backed by real evidence: shadow-spreadsheet persistence is a documented failure mode in enterprise rollouts, not a hypothetical — see Section 11) | Strict scope discipline — ship exactly what was asked, resist the instinct to always add "just one more thing" |
| **Cost** | Two extra weeks in the Phase 1 timeline, and a legitimate question about scope discipline that needs a real answer | Real risk the tool gets built correctly and adopted poorly — a worse outcome than a two-week timeline hit, because an unused governance tool doesn't govern anything |
| **What would flip it** | If Discovery interviews show approver availability isn't actually a problem (e.g., strong existing delegation culture already exists), cut approval delegation from Phase 1 without hesitation — it's not scope for its own sake | |
| **The actual answer to the pushback** | "I didn't add scope by default — I added exactly two things, and I can name precisely which named risk each one closes. Feature creep is adding things because they're interesting; this is adding things because the risk analysis said they were the cheapest insurance available." | |

### 7.3 Phase 2 — Close the loop on "performance tracking" (the brief's second stated goal)

| Feature | Reach | Impact | Confidence | Effort (wks) | RICE |
|---|---|---|---|---|---|
| Real-time attainment dashboard (target vs. actual) | 5 | 3 | 90% | 6 | 2.25 |
| Exception-based alerts (deviation from historical trend, even within threshold) | 4 | 2 | 80% | 3 | 2.1 |
| What-if / scenario simulator | 4 | 3 | 70% | 6 | 1.4 |
| Mobile approval app (approve/reject only) | 4 | 2 | 80% | 5 | 1.3 |

**Why this waits:** the brief names both "governance" and "performance tracking" as goals. Closing the loop on performance tracking without a trusted, adopted governance core underneath it means building a dashboard nobody trusts the underlying numbers for. Sequencing matters here, not just scoping.

### 7.4 Phase 3 — Scale and augmentation

| Feature | Reach | Impact | Confidence | Effort (wks) | RICE |
|---|---|---|---|---|---|
| Dynamic/configurable hierarchy engine (global expansion) | 2 (only matters once global) | 3 | 60% | 12 | 0.3 |
| AI-assisted target recommendations | 3 | 3 | 50% | 10 | 0.45 |
| Natural-language query interface | 3 | 1.5 | 50% | 6 | 0.4 |
| Offline mode for low-connectivity DC reps | 2 | 1.5 | 60% | 5 | 0.4 |
| ICM/comp system integration | 2 | 2 | 50% | 10 | 0.2 (build-vs-buy candidate itself, see Section 2) |
| Gamification/leaderboards | 2 | 1 | 60% | 3 | 0.4 (culture call, not a default yes) |

**Why AI recommendations are sequenced last, not first, despite being a real differentiator (Section 2's gap analysis):** a wrong AI-suggested target is a much worse trust failure in this context than a wrong recommendation in a low-stakes consumer product — comp and morale are directly downstream of this number. If Phase 1/2 haven't earned real trust yet (adoption rate below target, override rate still high), AI recommendations should not ship on schedule regardless of engineering readiness. Trust has to be built in the right order.

---

## 8. Non-Functional Requirements

| Category | Requirement | Justification |
|---|---|---|
| Security | OAuth2/OIDC via existing LDAP/AD (per brief's assumption); TLS in transit, AES-256 at rest; hierarchy-scoped authorization enforced server-side, not just hidden in the UI | Server-side enforcement is non-negotiable for a policy-engine RBAC model (Section 4.5) — a client-side-only check is trivially bypassable and would fail any real Compliance review |
| Performance | Cascade recalculation for a single national-level change completes in <5s at current scale (~thousands of DC reps); approval inbox loads in <2s p95 | Directly protects the Adoption Rate North Star — a slow tool is exactly what pushes managers back to Excel (Section 11) |
| Availability | 99.5% uptime during active target-setting windows (2-week window around each quarter's cycle); documented manual export-based fallback ("break-glass" procedure) if down during that window | The tool is only mission-critical in a bounded window, not 24/7/365 — the SLA and the fallback plan should match that reality rather than over-engineering for constant load |
| Scalability | Hierarchy queries (subtree lookups, cascade computation) stay performant as node count grows 10x toward global scale | Drives the closure-table data model choice (Section 12) — validated by research showing closure tables trade storage overhead for O(1)-indexed ancestor/descendant queries, exactly this system's dominant access pattern |
| Data retention | Audit log retention period TBD with Compliance (placeholder: 7 years) | Open item, flagged blocking (Section 4.4, Section 19) |
| Integration | REST/event-based APIs for downstream ERP/DMS/BI consumption; no direct writes into upstream systems of record without an explicit integration contract | Protects existing systems of record from becoming implicitly dependent on this tool's write path, which would make this tool a single point of failure for systems it wasn't designed to be a system of record for |

---

## 9. Risk Management (Brief Deliverable #5)

| Risk | Likelihood | Impact | Mitigation | Owner | Evidence this is a real risk, not hypothetical |
|---|---|---|---|---|---|
| **Adoption resistance: shadow Excel process persists in parallel** | High | High | Bulk import/export bridge in Phase 1; phased pilot with visible exec sponsorship; adoption rate tracked as a leading metric, deliberately defined as real usage, not login (Section 6) | PM / Sales Director | Two layers of evidence, not just PM instinct: (1) documented industry pattern — three months after go-live, operations teams often maintain shadow spreadsheets, entering minimum required data into the new system for compliance while managing real work in Excel; (2) a real, named CPG giant's own experience — Hindustan Unilever spent three years on a retailer-digitization app that had high installs but low real adoption because users preferred the relationships the tool replaced (HBS case #524020, detailed in Section 2.4) |
| **Approval bottlenecks: an unavailable manager stalls an entire subtree** | High | High | SLA timers with auto-escalation (Section 5); approval delegation shipped in Phase 1 | PM / Eng | Independently surfaced as the #1 pain point in the hypothesis journey map (`journey-maps/regional-manager-target-setting-journey.md`) — "no visibility into approval status; an unavailable approver can block the whole chain for days" |
| **General rollout underperformance** | Medium-High | High | Aggressive first-90-days post-launch behavioral reinforcement (training refreshers, usage nudges), not just pre-launch training | PM | Roughly 70% of enterprise software rollouts fail to meet their adoption goals, and only ~49% of shipped features see real use; the first 90 days post-launch is the critical, most vulnerable window when user habits are still malleable — missing it lets shadow-process patterns become permanently embedded. Organizations with strong change management are ~6x more likely to meet rollout objectives than those with weak change management |
| **Hierarchy master data drift (org restructures, DC openings/closures mid-cycle)** | Medium | High | Effective-dated hierarchy versioning; change-management workflow tied to HR/ERP org feed rather than manual admin edits | IT Ops / PM | — |
| **Threshold miscalibration (too tight = approval fatigue, too loose = governance gap)** | Medium | Medium | Start conservative, tune from pilot data; quarterly threshold review with Sales Ops and Compliance | Sales Ops | — |
| **Compounding cascade errors from a bad high-level override** | Low | High | Approval-before-cascade design (Section 4.1); target-set versioning with rollback | Eng | — |
| **Integration risk with legacy LDAP/ERP/DMS (undocumented APIs, brittle endpoints)** | Medium | Medium | Technical integration spike in Discovery Week 1; IT Ops embedded in the team from day one | IT Ops / Eng | — |
| **Scope creep toward full dynamic global hierarchy derails Phase 1 timeline** | Medium | High | Explicitly scoped as a non-goal for V1 (Section 2.5); data model designed to be extensible without committing to the config UI now (Section 13) | PM | — |
| **Business continuity: tool goes down during the time-boxed target-setting window** | Low | High | Documented manual fallback (structured Excel export/import); business continuity plan tested before each major cycle | IT Ops | — |
| **Data/security breach of sales target and comp-adjacent data** | Low | High | Hierarchy-scoped RBAC, encryption, regular access reviews, Compliance sign-off before launch | Security / Compliance | — |
| **Build-vs-buy decision proves wrong after Phase 1 investment** | Low (mitigated by mandatory spike) | High | Spike run against both vendor categories (Section 2) before Design starts, documented regardless of outcome | PM / Sales Director | Named explicitly so it can't be quietly under-weighted — this is the risk a Skeptic review would press hardest on (Section 16) |

**What's different in this revision:** the adoption-risk row previously read as PM intuition ("managers will keep using Excel because it's faster"). It now cites the actual mechanism (shadow-spreadsheet persistence specifically in the 90-day post-launch window) and a quantified base rate (70% rollout failure, 6x change-management multiplier), which changes this from "a risk I believe is real" to "a risk with a documented failure pattern this plan is specifically designed against."

---

## 10. Suggested Tech Stack (Brief Deliverable #3)

| Layer | Recommendation | Why, with evidence |
|---|---|---|
| Frontend | React + TypeScript; AG Grid (or similar) for the hierarchy/target editing grid | Data-grid-heavy editing UX is the core interaction; AG Grid-class components are the standard pattern for this in FP&A-adjacent tools |
| Backend | Java (Spring Boot), or Node.js/NestJS if the org's stack favors it | Either works; Spring Boot is the safer default in a large enterprise IT environment already running Java-based systems — confirm against actual internal standards in Discovery, don't assume |
| Workflow/approval engine | Camunda (BPMN-based) | Directly answers the brief's "keep approval workflows configurable" requirement — Sales Ops/Compliance can adjust flows via a visual BPMN editor without a code deploy. **Trade-off, made explicit:** aggregated reviews put enterprise Camunda contracts at $50K–$200K+/year with a genuinely steep learning curve for non-technical stakeholders, and it's best suited to engineering-led orgs. That cost is accepted here because the alternative — a hand-rolled state machine — tends to quietly become "configurable by an engineer" rather than by a business user, which breaks the brief's explicit requirement over time as the team optimizes for shipping speed. If the approval logic turns out to be genuinely simple and static (unlikely, given threshold + skip-level + delegation + escalation), a lighter custom state machine with a settings table could still meet the letter of "configurable" at lower cost — worth a Design-stage cost check, not assumed away |
| Database | PostgreSQL as system of record; **closure table pattern** for the hierarchy | ACID guarantees needed for target values. Closure tables make "all descendants of node X" a fast indexed query — the single most common operation in this system (cascade math, RBAC scoping, audit filtering). **Trade-off, made explicit:** research confirms closure tables trade storage overhead (they store every ancestor-descendant pair, not just parent-child, so space grows faster with each hierarchy level) for consistently fast upward/downward queries, versus a simpler adjacency-list model that's cheaper to store but requires recursive queries for subtree lookups. General guidance favors starting with adjacency lists for simplicity — this system deliberately doesn't, because subtree queries aren't occasional here, they're the dominant, constant access pattern, and the brief explicitly asks for global-scale extensibility (Section 13), which a fixed-column model can't provide without a full rewrite |
| Audit/event log | Append-only event store (dedicated audit table or event-sourced via Kafka into a queryable sink) | Immutability matters more than query flexibility here; event sourcing also gives a natural rollback/versioning mechanism for target sets |
| Caching | Redis | Hierarchy lookups and session data are read far more than written |
| Identity | Existing LDAP/AD via SAML/OIDC (per brief's explicit assumption) | No new IAM system; this is explicitly assumed to exist already, per the brief's notes section |
| Authorization | Open Policy Agent (OPA) or equivalent policy engine | Hierarchy-scoped access can't be expressed cleanly as static roles. Real-world validation: Netflix runs OPA for context-aware microservice access control at thousands-of-instances scale; Pinterest's OPA-based Kafka authorization handles ~400K QPS without caching at peak — evidence this pattern holds under real enterprise load, not just architecturally clean on paper |
| Integration | REST/GraphQL APIs, Kafka (or existing enterprise service bus) for async events to ERP/DMS/BI, API gateway for governance | Downstream systems shouldn't poll; publish "target changed" / "approval completed" events |
| Infra | Docker + Kubernetes on the enterprise's existing cloud (confirm AWS/Azure/GCP with IT Ops), Terraform for IaC, CI/CD via existing enterprise pipeline tooling | Standard enterprise pattern; avoid introducing a new cloud vendor relationship for this alone |
| Observability | Centralized logging (whichever stack IT Ops already runs), APM, alerting on SLA breaches | Ties directly into the leading metrics in Section 6 |
| Mobile (Phase 2) | React Native or Flutter, approve/reject-only scope | Don't rebuild the full editing UX for mobile; the job on mobile is "clear my approval queue," not "edit targets" |

---

## 11. Team & Resource Plan (Brief Deliverable #2)

| Role | Phase 1 FTE | Notes |
|---|---|---|
| Product Manager (DRI) | 1.0 | Owns scope, stakeholder alignment, this PRD |
| Solution Architect | 1.0 | Hierarchy data model, workflow engine design, integration architecture |
| Engineering Manager / Tech Lead | 1.0 | |
| Backend Engineers | 2-3 | Cascade/approval engine, integrations |
| Frontend Engineers | 2 | Hierarchy tree UI, approval inbox, admin console |
| QA/Test Engineer | 1-2 | Cascade math has real edge cases (Section 4.1) — needs dedicated test automation, not just manual click-through |
| Product/UX Designer | 1.0 | Hierarchy visualization, approval workflows, and the override-flow copy/interaction work flagged by the journey map (Section 4's cross-reference) |
| Business Analyst / Sales Ops SME | 1.0 | Owns threshold policy definition, hierarchy mapping accuracy — as critical as any engineer; the system is only as good as the business rules fed into it |
| DevOps/Platform Engineer | 0.5-1.0 | CI/CD, environments, security hardening |
| IT Ops liaison | Fractional | LDAP/AD access, infra approvals, production support handoff |
| Compliance liaison | Fractional, advisory | Threshold policy sign-off, audit trail requirements, retention policy |

**Total core team:** ~9-11 FTE-equivalent for Phase 1, plus fractional IT Ops and Compliance support.

**Assumptions and dependencies, each justified:**

| Assumption | Why it's assumed this way | Risk if wrong | How it's being checked |
|---|---|---|---|
| LDAP/AD integration exists and IT Ops can provision access within Discovery | Stated directly in the brief's notes ("Assume that basic user directory/LDAP integration exists") — the one assumption the brief hands us rather than leaves open | Low — brief explicitly grants this | Not re-litigated; taken as given per the brief |
| Org hierarchy master data (Region/Area/Zone/DC mapping) exists in a reasonably stable, exportable form at kickoff | Common in mature CPG field orgs with established distribution hierarchies, but never actually confirmed in this brief | Medium-High — this is a well-documented "silent timeline killer" in enterprise rollouts generally | First Discovery Week 1 task (`weekly-plans/pm-execution-plan-discovery-week1.md`), delegated to IT Ops/Business Analyst SME, not assumed clean |
| A pilot region is nominated by the Sales Director before Design starts | Standard phased-rollout practice for a governance-critical system | Medium — blocks Design-phase UX testing with real users if delayed | Tracked as a Discovery-exit gate (Section 14) |
| Existing ERP/DMS/BI systems have documented (or discoverable) integration points | Necessary for the "downstream ERP/DMS/BI consumption" NFR (Section 8) | Medium | Discovery Week 1 technical integration spike, delegated to Solution Architect |
| Threshold policy (actual % bands) is a business decision owned by Sales Ops/Compliance, not engineering | The brief doesn't specify bands — deliberately left as a business decision, not an engineering default | Low if correctly routed; High if engineering invents a number that sticks by default | Dedicated Discovery workshop (Section 14), not left to whoever writes the config file first |

---

## 12. Global Scale Extensibility

The brief explicitly flags eventual global scale with a dynamic hierarchy ("Consider scaling up this product to Global Scale where the hierarchy would be dynamic"). Two design choices in Phase 1 make that possible without a rebuild, even though the Phase 3 config UI isn't built yet:

1. **Closure table (or materialized path) for the hierarchy**, not fixed columns like `region_id / area_id / zone_id / dc_id`. A closure table stores every ancestor-descendant pair with its depth, so "all descendants of node X" and "all ancestors of node Y" are both fast indexed lookups regardless of hierarchy depth. This is what lets a future country with a different structure (say, Country → Cluster → Distributor → Rep, four levels instead of six) reuse the same engine. Justified further, with citations, in Section 10.
2. **Level-type as configurable metadata, not hardcoded logic.** "Region," "Area," "Zone," and "DC" become rows in a level-type table with an order index, not hardcoded application logic. Approval role mapping (who is "skip-level" for a given level-type) references this table instead of a fixed "two levels up" assumption, so different countries can define different governance depth.

**What's explicitly deferred to Phase 3, and why deferring is the correct call, not laziness:** the admin UI for defining a new country's hierarchy from scratch, multi-currency/FX handling for consolidated global reporting, and localized threshold/approval policy per country. Building the data model right now and deferring the configuration surface avoids both failure extremes — a V1 that's hardcoded and expensive to extend, or a V1 that over-invests in configurability nobody uses yet. This is a direct application of the same "prove value at one tier before asking for more" logic used to sequence AI recommendations last in Section 7.4 (see `analyses/expansion-strategy-smart-target-tool.md` for the fuller treatment of why a SaaS-style expansion framework doesn't map to this internal tool, except for this one transferable idea).

---

## 13. Project Plan & Timeline (Brief Deliverable #1)

Illustrative dates assume a September 2026 start; actual dates should shift to align with the real quarterly target-setting calendar. The pilot and national rollout phases are deliberately timed to land at the start of an actual target-setting cycle rather than mid-quarter, so the first live test is real data, not a synthetic dry run.

| Phase | Duration | Window (illustrative) | Key Milestones |
|---|---|---|---|
| Discovery & Requirements | 3 weeks | Sep 1 – Sep 19, 2026 | Stakeholder interviews (Sales Director, sample Regional Heads, IT Ops, Compliance, and — per Section 3.2's flagged gap — at least one DC Sales Rep); hierarchy data audit; threshold policy workshop; **dual-category build-vs-buy spike** (Section 2); PRD sign-off |
| Design | 3 weeks (overlaps final week of Discovery) | Sep 15 – Oct 3, 2026 | Data model design (closure table); approval state machine design, including the conflict-resolution rule flagged in Section 4.1; UX wireframes (hierarchy tree, approval inbox, audit viewer, DC Rep notification view); architecture/security review sign-off |
| Development | 10 weeks (~5 sprints) | Oct 6 – Dec 11, 2026 | Sprint 0: platform foundation (auth, RBAC, audit infra, hierarchy CRUD). Sprints 1-2: trickle-down engine + tree UI + bulk import/export. Sprint 3: threshold approval + notifications (incl. DC Rep notice). Sprints 4-5: skip-level approval + delegation + polish |
| UAT | ~3.5 weeks (spans holiday period, expect slower pace) | Dec 15, 2026 – Jan 9, 2027 | Sales Ops + pilot region users run a full cycle end-to-end on shadow/real data; defect triage; go/no-go for pilot |
| Pilot Rollout | 4 weeks | Jan 12 – Feb 6, 2027 | One region live in parallel with the legacy process (shadow mode) for the Q1-close/Q2-setting cycle; accuracy validation; threshold tuning from real approval data |
| National Rollout | 5 weeks, phased by region cohort | Feb 9 – Mar 13, 2027 | Phased go-live timed to the Q2 2027 target-setting window; legacy process formally sunset per region as it goes live |
| Hypercare | 4 weeks | Mar 16 – Apr 10, 2027 | Elevated support coverage, daily metrics review against Section 6 thresholds, fast-follow fixes |

**Total: roughly 7.5 months to full national rollout**, then into Phase 2 planning informed by real usage data rather than assumptions.

Full launch-day operational detail (war room setup, go/no-go decision gate, cohort-by-cohort national rollout checklist) lives in `launches/smart-target-setting-tool-launch-checklist.md`.

---

## 14. Trade-off Register — every consequential decision, consolidated

This section exists because "justify each trade-off" deserves one place a reviewer can scan without hunting through every section. Each row links back to its full treatment above.

| # | Decision | Chosen | Reversibility | What would flip it | Full treatment |
|---|---|---|---|---|---|
| 1 | Cascade timing: approval-gated vs. provisional | Approval-gated | No | Consistently sub-few-hour approval turnaround in real pilot data | §4.1 |
| 2 | Trickle-down allocation basis | Proportional share (configurable) | Yes | Discovery reveals stakeholders want long-standing skew corrected | §4.1 |
| 3 | Build vs. buy | Build, spike stays mandatory | Effectively no, once Phase 1 ships | Underused enterprise license found, or a vendor demo closes the skip-level gap | §2 |
| 4 | Skip-level approval: universal vs. materiality floor | Universal (as specified) | Yes (config) | Real pilot data showing 80%+ of edits are trivially small | §4.3 |
| 5 | Rollout: phased pilot vs. big-bang national | Phased pilot | Partially (adds ~4 weeks) | Clean UAT + low Sales Director risk tolerance for parallel-process period | §13 |
| 6 | Hierarchy data model: closure table vs. fixed columns | Closure table | Yes, but expensive to change later | Global expansion confirmed a non-priority for 3+ years | §10, §12 |
| 7 | Workflow engine: Camunda vs. custom state machine | Camunda | Yes | Approval logic confirmed genuinely simple and static | §10 |
| 8 | RBAC: policy engine vs. flat roles | Policy engine (OPA-style) | Yes | Hierarchy confirmed genuinely static long-term | §4.5 |
| 9 | North Star: single metric vs. two-metric constellation | Constellation | Yes | Strong existing anti-gaming culture in a small, trusted team | §6.1 |
| 10 | Scope: add bulk-import + delegation, or stay strict to 5 named features | Add both | Yes | Discovery shows these risks aren't real in this org | §7.2 |
| 11 | DC Rep target visibility: notify only on final approval vs. show pending numbers earlier | Final-approval notification only (Phase 1); earlier visibility unresolved | Open | Real Discovery interviews with DC Sales Reps | §3.2 |
| 12 | SLA escalation timer default | 48 hours | Yes (config) | Real approval SLA culture surfaced in Discovery | §5 |

---

## 15. Multi-Perspective Review

Run per the `prd-review-panel` pattern before this goes to the Sales Director for sign-off. Full 7-perspective run (adding UX Research and Customer Voice to the condensed version below) lives in `prds/smart-target-setting-tool-review-panel.md`.

**Engineering:** the trickle-down math and approval state machine (Sections 4.1, 5) are the real technical risk, not the CRUD or UI. The simultaneous-conflicting-override edge case (Section 4.1) needs a dedicated design-review session before Sprint 1, not during it.

**Design/UX:** the hierarchy tree + approval inbox is dense and data-heavy for users who aren't power spreadsheet users at the DC level. Usability testing needs to include an actual Zone or DC Manager during Design, not just Sales Ops.

**Executive (Sales Director lens):** the 7.5-month timeline is reasonable, but confirm it doesn't straddle two live target-setting cycles in a way that forces running old and new processes in parallel for an uncomfortable stretch.

**Legal/Compliance:** audit trail retention period and comp-linkage (does target data feed incentive compensation, triggering SOX-adjacent controls?) are **blocking Design sign-off**, not soft open items.

**UX Research:** the entire persona/pain-point framing rests on an explicitly unvalidated synthesis (`research-synthesis/user-research-synthesis-target-setting.md`) — zero real interviews conducted. Treat the `/interview-guide` recommendation as a hard Discovery deliverable, 5-8 real conversations including at least one DC Sales Rep, not optional.

**Skeptic:** the biggest unstated assumption in this whole PRD is that Regional/Area/Zone Managers will actually use the approval workflow instead of emailing a spreadsheet. Nothing in the five core features forces that behavior change — only the adoption mitigations do that work. The 90% adoption target by cycle 3 is unvalidated against real change-management timelines for a mandated tool; there's no contingency plan in this PRD for cycle-3 adoption landing at, say, 60% instead.

**Customer Voice (simulated):** Regional Head — "I don't mind a new tool if it's actually faster than email, but I've seen governance tools before that just add another approval layer without removing the old ones. Show me it's net faster before you make me stop using my spreadsheet." DC Sales Rep (least represented voice) — "I just want to know my number is fair and I want to see it as early as possible so I can plan my month."

**Synthesis — highest priority fixes before Design sign-off:** (1) close the two Compliance open items (retention period, comp-linkage) as blocking, not noted; (2) run real interviews including at least one DC Sales Rep before Design sign-off; (3) add the missing cascade conflict-resolution rule to the technical design; (4) explicitly decide, in writing, how genuinely open the build-vs-buy decision still is, rather than letting the Executive and Skeptic/Engineering perspectives quietly disagree in different documents.

---

## 16. Additional Feature Recommendations (Brief Deliverable #7: "What more features would you recommend adding to add value for the customer")

- **Real-time attainment dashboard** closes the loop the brief's own background section names as a goal ("performance tracking"), not just target-setting. The single highest-leverage Phase 2 item — without it, the tool sets targets but tells nobody how the field is doing against them.
- **Exception-based alerts** flag targets that deviate meaningfully from historical trend even when within the approval threshold — catches the "technically compliant but probably wrong" case pure threshold logic misses.
- **What-if simulator** lets the Sales Director preview cascade impact before committing a national number, directly de-risking the "compounding cascade error" risk (Section 11).
- **AI-assisted target recommendations** (Phase 3): launches as a copilot pattern — the system suggests a starting number per node based on historical actuals and trend, with reasoning shown, not an autopilot that sets targets unsupervised. Human-in-the-loop by default, given how high-stakes a wrong target is for comp and morale (justified further in Section 7.4). This is also the one place the competitive research (Section 2) found genuine whitespace — no vendor across either researched category describes doing this for a field hierarchy this deep.
- **DC Sales Rep final-target notification** (Section 3.2): not a "nice to have" bolt-on but a direct fix for the persona gap this PRD's own review process caught. Pulled into Phase 1, not deferred.
- **Approval-authority delegation and bulk import/export** (Section 7.2): already pulled into Phase 1 because they address adoption risk directly.

**Explicitly not recommending, and why:** growth-loop or PLG-style virality mechanics (referral loops, activation funnels). Those frameworks assume a product competing for voluntary adoption in an open market. This is a mandated internal governance tool with a captive, LDAP-authenticated user base — the adoption problem here is compliance and usability, not acquisition, so those frameworks would produce noise, not insight, if forced onto this product.

---

## 17. Open Questions (Blocking vs. Non-Blocking, Explicit)

| Question | Owner | Blocking? |
|---|---|---|
| Is "Threshold Manager" a distinct role from "Skip-Level Manager," or can they be the same person depending on hierarchy level? | Sales Director / Compliance | **Blocking Design sign-off** — changes the approval state machine (Section 5) |
| What's the actual current cycle time for the manual process today? | Sales Ops | Blocking a credible North Star target (Section 6) — without it, the KPI section should read "reduce by X%," not an absolute "<5 days" number |
| What's the required audit log retention period? | Compliance | **Blocking Design sign-off** (Section 4.4, Section 15) |
| Does target data feed into incentive compensation downstream (SOX-adjacent control implications)? | Compliance / Legal | **Blocking Design sign-off** (Section 15) |
| Does the org hierarchy master data exist in a clean, exportable state today? | IT Ops | Blocking Discovery timeline — if not, add 1-2 weeks for data cleanup |
| Should the build-vs-buy spike run before or in parallel with Discovery? | Sales Director | Non-blocking, but affects whether the Section 13 timeline needs to shift |
| Do existing enterprise agreements with any SPM or DMS vendor already exist that aren't being used? | IT Ops / Procurement | **Blocking the build-vs-buy recommendation in Section 2** — the single fact most likely to overturn it |
| How does the cascade engine resolve simultaneous conflicting overrides at different levels? | Engineering / Solution Architect | Blocking Sprint 1 start (Section 4.1, Section 15) |
| How early should a DC Sales Rep see a pending (not-yet-approved) target number, if at all? | PM, pending real Discovery interviews | Non-blocking for Phase 1 (final-approval notification ships regardless), but should be resolved before Phase 2 |

---

## Appendix

### A. Glossary
- **DC:** Distribution Centre, the lowest hierarchy node above individual sales reps.
- **Trickle-down/cascade:** the automatic propagation of a target change from a parent node to its children.
- **Threshold Manager:** the approver triggered when an edit exceeds a configured deviation band.
- **Skip-Level Manager:** the approver one level above the editor's direct manager, required for any manual override regardless of size.
- **Closure table:** a hierarchy storage pattern that precomputes every ancestor-descendant pair, trading storage for fast subtree queries.

### B. Alternatives Considered
- **Buy an off-the-shelf SPM platform** (Anaplan, Varicent, Xactly, SAP Commissions, Spiff, Performio, Everstage): rejected as the default path pending the Section 2 spike — CPG-specific hierarchy depth, skip-level approval as an unproductized primitive, and internal system integration likely make configuration costs exceed build cost, to be validated, not assumed.
- **Buy a CPG-native DMS/SFA platform** (FieldAssist, Bizom): a newly researched alternative (this revision) — closer hierarchy-shape fit than horizontal SPM vendors, but the approval-workflow depth exists for pricing/master-data objects, not a governed target-cascade object. Rejected on the same "spike, don't assume" basis.
- **Allow provisional cascade before approval clears:** rejected in favor of approval-gated cascade (Section 4.1), trading speed for protection against compounding errors reaching the field.
- **Flat RBAC instead of hierarchy-scoped policy engine:** rejected — a flat role model can't express "edit rights for my subtree only" without an explosion of per-node role assignments that breaks the moment the org restructures.
- **Skip-level materiality floor instead of universal skip-level approval:** rejected for Phase 1 as inconsistent with the brief's explicit governance intent; kept open as a Phase 2 refinement pending real edit-size data.

### C. Sources Referenced

**Case study brief:** "Case Study: SMART Target Setting Tool – CPG Giant" (source PDF, 3 pages, anonymized — no real company identified).

**Vendor and market research (live web search, August 17, 2026):**
- [Anaplan Reviews — G2](https://www.g2.com/products/anaplan/reviews?page=2)
- [Anaplan Review 2026 — Research.com](https://research.com/software/reviews/anaplan)
- [Varicent: 15 Top Sales Performance Management Solutions](https://www.varicent.com/blog/15-top-sales-performance-management-solutions)
- [Xactly Incent Reviews — Capterra](https://www.capterra.com/p/41694/Xactly-Incent/reviews/)
- [SAP SuccessFactors Incentive Management — G2 Alternatives](https://www.g2.com/products/sap-successfactors-incentive-management-formerly-sap-commissions/competitors/alternatives)
- [Compare Salesforce Spiff and Xactly Incent — G2](https://www.g2.com/compare/salesforce-spiff-vs-xactly-incent)
- [FieldAssist: Sales Hierarchy Glossary](https://www.fieldassist.com/glossary/sales-hierarchy)
- [FieldAssist: Online Distributor Management System](https://www.fieldassist.com/online-distributor-management-system)
- [Everstage / Varicent: Top-Down vs. Bottom-Up Sales Planning](https://www.varicent.com/blog/top-down-bottom-up-sales-planning)
- [B EYE: Territory and Quota Planning best practices](https://b-eye.com/blog/territory-quota-planning/)
- [Camunda: What Is a Workflow Engine?](https://camunda.com/blog/2024/03/what-is-a-workflow-engine/)
- [SQL Server Closure Tables — Simple Talk / Red Gate](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/sql-server-closure-tables/)
- [Mastering SQL Trees: Adjacency Lists to Closure Tables — TeddySmith.IO](https://teddysmith.io/sql-trees/)
- [OPA Adopters — GitHub](https://github.com/open-policy-agent/opa/blob/main/ADOPTERS.md)
- [5 Open Policy Agent Examples and Use Cases — Oso](https://www.osohq.com/learn/open-policy-agent-examples-and-use-cases)

**Adoption/change-management research:**
- [Why Digital Adoption Fails after 90 Days Post-Launch — AppStudio](https://www.appstudio.ca/blog/why-digital-adoption-fails-after-90-days/)
- [The Spreadsheet That Survived the ERP Implementation — Gyan Solutions](https://gyansolutions.medium.com/the-spreadsheet-that-survived-the-erp-implementation-d8f91362de33)
- [Excel vs ERP: Why Spreadsheet Chaos Survives After Go-Live — Celeritech](https://celeritech.biz/blog/excel-vs-erp-why-spreadsheet-chaos-survives-after-go-live/)

**Real-world CPG company precedent (added Aug 17, 2026, second research pass):**
- [Harvard Business School: Reimagining Hindustan Unilever (A), #524020](https://www.hbs.edu/faculty/Pages/item.aspx?num=64409) — HUL's three-year struggle with retailer-app installs vs. real adoption
- [Accelytics: Use Case Expansion in Anaplan for Sales and Marketing Insights at a Leading CPG Beverage Manufacturer](https://www.accelytics.com/case-studies/use-case-expansion-in-anaplan-for-sales-and-marketing-insights-at-a-leading-cpg-beverage-manufacturer) — real precedent for hierarchy-based, cascade-with-review target adjustment on Anaplan
- [FieldAssist: FMCG Customer Success Stories & Case Studies](https://www.fieldassist.com/customer-story) — named-brand (Beiersdorf, Cello, Bisleri, Haldiram's, Mars Petcare) DMS/SFA adoption results
- [Profit &amp; Loss / Peloton Consulting: 5 Anaplan Success Stories](https://www.profitand.com/blog/5-anaplan-success-stories-that-prove-the-value-of-connected-planning) — "weeks to days" planning-cycle precedent, Vital Farms demand-planning case

**Full internal research trail:** `research-synthesis/competitor-analysis-spm-tools.md` (revised), `research-synthesis/user-research-synthesis-target-setting.md`, `journey-maps/regional-manager-target-setting-journey.md`, `analyses/north-star-q3-2026.md`, `metrics-framework-2026-08-13.md`, `decisions/experiment-decision-log.md`, `analyses/experiment-metrics-pilot-evaluation.md`, `prds/smart-target-setting-tool-review-panel.md`, `launches/smart-target-setting-tool-launch-checklist.md`.

### D. Changelog
| Date | Change | Who |
|---|---|---|
| Aug 13, 2026 | Initial comprehensive draft from case study brief | Pranav Gupta (with Claude) |
| Aug 17, 2026 | Full rewrite: extracted and verified against the actual source PDF (previously worked from a prior summary); every assumption and trade-off now justified explicitly with a reasoned cost/reversibility/flip-condition structure; added live web research across two vendor categories (horizontal SPM/ICM + CPG-native DMS/SFA), enterprise-adoption failure-rate evidence, and closure-table/OPA technical justification; closed the DC Sales Rep persona gap in Phase 1 scope rather than leaving it as a flagged-only item; added Section 14 consolidated trade-off register | Pranav Gupta (with Claude) |
| Aug 17, 2026 (later) | Second research pass: added real, named CPG-company precedent — a Harvard Business School case on Hindustan Unilever's three-year adoption struggle (now the primary evidence for Section 9's top risk and Section 6's Adoption Rate metric design), and a documented Anaplan case study of a real CPG beverage manufacturer building a close analog of this PRD's cascade-with-review design, which honestly narrows (without closing) the build-vs-buy gap claimed in Section 2 | Pranav Gupta (with Claude) |

---

## PM OS Frameworks Applied
JTBD Canvas (Section 3) · 7 Powers / Counter-Positioning (Section 2, build-vs-buy) · Metrics Framework leading/lagging hierarchy (Section 6) · RICE prioritization (Section 7) · AI Product Strategy principles (Section 16) · Multi-perspective review panel (Section 15) · Launch checklist structure (Section 13) · STEDII metric scoring for the no-control-group pilot (Section 6.3) · Decision-tree framework for experiment vs. ship-and-monitor calls (Section 14, cross-referenced to `decisions/experiment-decision-log.md`).
