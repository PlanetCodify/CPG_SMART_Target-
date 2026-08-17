# SMART Target Setting Tool: Case Study Response (2-Hour Version)

**Format:** built as slide-outline content, ready to paste into a 9-10 slide deck for a live walkthrough, or hand over as-is. This is the realistic scope for an actual 2-hour take-home, not the exhaustive multi-document version.

**How I'd spend the 2 hours:** 10 min reading and reframing the brief, 20 min deciding the 3-4 design calls that actually matter, 70 min building this out, 20 min cutting anything that doesn't earn its place and rehearsing the walkthrough.

---

### Slide 1: The Problem, Restated
A CPG Sales Director cascades targets down a 6-level hierarchy (Sales Director → Region → Area → Zone → DC → Rep) by hand today. That's really two problems, not one: **speed** (manual re-keying at every layer) and **trust** (no audit trail, no visibility into who changed what). Most solutions optimize for one and miss the other. This one has to do both.

### Slide 2: The Three Decisions That Actually Matter
Everything else in this deck is detail. These three calls are the ones I'd defend in the room:

1. **Approval-gated cascade, not provisional.** A target change doesn't reach descendants until it's approved. Slower, on purpose, because a bad edit at Region level shouldn't reach thousands of reps before anyone catches it.
2. **Proportional trickle-down as the default:** `new_target = current_target × (new_parent_total / old_parent_total)`. Preserves each node's relative share instead of splitting deltas evenly, so it doesn't quietly punish high performers.
3. **Build, not buy, but keep it honest.** Anaplan/Varicent/Xactly exist and do parts of this. They're comp-plan-first, not built for a 6-level CPG field hierarchy with deep LDAP/DMS integration needs. I'd still run a 2-day vendor-demo spike in week one before committing, not assume build and skip the check.

### Slide 3: Feature Phasing, and Why

| Phase 1 (ships first) | Why |
|---|---|
| All 5 core features from the brief (trickle-down, threshold approval, skip-level approval, audit trail, RBAC) | These aren't separable, a governance tool that's missing one is a governance gap Compliance won't accept |
| + Bulk Excel import/export | Not in the brief. Without it, Sales Ops runs a shadow spreadsheet process in parallel and the tool doesn't get adopted |
| + Approval delegation (out-of-office proxy) | An unavailable manager stalling a whole subtree is the single biggest adoption risk. Cheap to build, expensive to skip |

| Phase 2+ | Why it waits |
|---|---|
| Real-time target-vs-actual dashboard | Closes the "performance tracking" half of the brief's goal, but target-setting has to work first |
| What-if simulator, mobile approval app | Value-add, not governance-critical |
| AI-assisted target recommendations, dynamic global hierarchy | Needs a trusted, adopted Phase 1 underneath it before augmenting it |

### Slide 4: Team & Resource Plan (condensed)
PM (1), Solution Architect (1), Eng Manager (1), Backend (2-3), Frontend (2), QA (1-2), Designer (1), Sales Ops SME (1, as critical as any engineer, owns the actual threshold policy), DevOps (0.5-1), plus fractional IT Ops and Compliance liaisons. ~9-11 people for Phase 1.

**Key assumption to flag out loud:** LDAP/AD integration exists (per the brief), but org hierarchy master data being clean and exportable is not confirmed, that's the first thing I'd check in week one, because it's a common silent timeline-killer.

### Slide 5: Tech Stack (condensed)
- **Frontend:** React + a data-grid component (hierarchy editing is a grid problem)
- **Backend:** Java/Spring Boot or Node/NestJS, whichever matches existing enterprise standards
- **Workflow engine:** Camunda, specifically because the brief asks for configurable approval workflows, and BPMN gives Sales Ops that without a code deploy
- **Database:** PostgreSQL with a closure-table hierarchy model (not fixed columns), so "all descendants of node X" stays fast and the schema survives a future country with a different hierarchy depth
- **Identity:** existing LDAP/AD via OIDC, no new IAM system
- **Audit:** append-only event log, built in sprint 0, not retrofitted later

### Slide 6: Timeline (high level)
Discovery (3 wk) → Design (3 wk, overlapping) → Build (10 wk) → UAT (3 wk) → Pilot, one region, live in parallel with Excel (4 wk) → National rollout, phased by region (5 wk) → Hypercare (4 wk). **About 7-7.5 months to full national rollout.** Timed so the pilot and national go-live both land at the start of a real quarterly cycle, not mid-quarter.

### Slide 7: Biggest Risks

| Risk | Mitigation |
|---|---|
| Approval bottlenecks (unavailable manager stalls a subtree) | SLA timer + auto-escalation + delegation (already in Phase 1) |
| Shadow Excel process persists | Bulk import bridge + visible exec sponsorship from the Sales Director |
| Hierarchy master data drift mid-cycle | Effective-dated hierarchy versioning, not manual admin edits |
| A bad high-level override compounds before anyone catches it | Approval-gated cascade (Slide 2, decision 1) |
| Tool goes down during the time-boxed target-setting window | Documented manual fallback, tested before each major cycle |

### Slide 8: KPIs
**North Star (two metrics, not one, since a single one would let one stakeholder win at another's expense):**
- **Cycle time:** days from national number to 100% approved at rep level. Target: under 5 business days by cycle 2.
- **Adoption rate:** % of eligible managers using the tool, not email/Excel, that cycle. Target: 90%+ by cycle 3.

**Guardrail:** audit trail completeness, 100%, non-negotiable, a fast cycle achieved by skipping logged approval is a failure, not a win.

### Slide 9: What I'd Add Beyond the Brief
1. Real-time attainment dashboard, closes the "performance tracking" half of the stated goal that pure target-setting doesn't touch
2. Exception-based alerts for targets that deviate from trend even inside the approval threshold
3. AI-assisted target suggestions, shown as a copilot with reasoning visible, not autopilot, human decides, given how high-stakes a wrong number is for comp and morale

### Slide 10: Open Questions I'd Ask in the Room
- Is the "Threshold Manager" always the Skip-Level Manager, or a separate role? Changes the approval state machine.
- What's the actual current cycle time today? I don't have a real baseline to target against yet.
- Does target data feed into incentive compensation downstream? Changes the compliance bar significantly.

---

**What got cut to fit 2 hours, on purpose:** detailed edge-case specs for the cascade algorithm, a full competitive matrix, persona-level journey mapping, and a formal multi-perspective review. All of that exists in the deeper version of this response if there's time to go further, it's just not what a 2-hour window can responsibly produce, and padding it out would have meant less rigor on the decisions that actually matter.
