# Launch Checklist: SMART Target Setting Tool

**Skill:** `/launch-checklist` | **Launch Type:** Major internal product launch (phased: pilot region → national) | **Launch Owner (PM):** Pranav Gupta | **Target Pilot Go-Live:** Jan 12, 2027 | **Target National Go-Live:** Feb 9, 2027

Adapted from the standard launch-checklist template for an internal, mandated-adoption enterprise tool — there's no "Sales Enabled" or "Marketing Ready" workstream in the usual sense, so those sections are replaced with what actually matters here: stakeholder readiness, data readiness, and compliance sign-off.

## Phase 1: Pre-Launch (Discovery through UAT)

### 1. Problem & Fit Validation
- [ ] Current-state cycle time baseline confirmed with Sales Ops (not yet — open question, PRD Section 16)
- [ ] Threshold policy workshop complete, bands documented and signed off by Sales Ops + Compliance
- [ ] Build-vs-buy spike complete and documented as a decision (feeds `outputs/decisions/`)
- [ ] Pilot region nominated by Sales Director

### 2. Launch Goals
**Objective:** Prove the tool can run one real quarterly target-setting cycle for the pilot region without falling back to Excel.
- KR 1: SLA breach rate <25% for the pilot cycle (see `outputs/analyses/experiment-metrics-pilot-evaluation.md`)
- KR 2: Zero audit trail gaps
- KR 3: >70% of pilot-eligible managers log in and complete their actions inside the tool (lower bar than the 90% national target — first cycle, first tool, expect a ramp)

### 3. Product Ready
- [ ] PRD approved (Solution Review stage complete, `outputs/prds/smart-target-setting-tool-solution-review.md`)
- [ ] Architecture/security review signed off (closure-table hierarchy model, RBAC via policy engine, Camunda workflow config)
- [ ] Engineering complete for all 5 core features + Phase 1 additions (bulk import/export, approval delegation)
- [ ] QA passed, including cascade-math edge cases (zero-base nodes, simultaneous edits, mid-cascade org changes)
- [ ] UAT complete with pilot region users on shadow/real data

### 4. Stakeholder Readiness (replaces "Sales Enabled")
- [ ] Sales Director briefed and visibly sponsoring the pilot (adoption risk mitigation — PRD Section 9)
- [ ] Pilot region's Regional/Area/Zone/DC Managers trained on the hierarchy tree UI and approval inbox
- [ ] Delegation-of-approval-authority process explained to all pilot approvers before cycle start, not discovered mid-cycle
- [ ] IT Ops has production support runbook and on-call coverage for the pilot window

### 5. Compliance & Data Readiness (replaces "Marketing Ready")
- [ ] Audit log retention period confirmed by Compliance (currently a placeholder assumption — PRD Section 16)
- [ ] Hierarchy master data audited and confirmed clean/exportable for the pilot region specifically
- [ ] LDAP/AD integration tested end-to-end for pilot region's user set
- [ ] Manual fallback ("break-glass") procedure documented and shared with IT Ops and the pilot region

### 6. Support Ready
- [ ] Hypercare coverage plan defined for pilot window (who's on call, escalation path)
- [ ] Help documentation for the approval inbox and override flow written and reviewed by a pilot-region manager for clarity, not just by the team that built it

## Phase 2: Pilot Launch Day (Jan 12, 2027)

**War room:** dedicated Slack channel + daily 15-min sync during pilot week 1
- [ ] Systems check (uptime, LDAP connectivity, Camunda workflow deploy verified)
- [ ] Feature flag / access enabled for pilot region only
- [ ] Kickoff message sent to pilot region stakeholders with what changed and where to get help
- [ ] Monitoring dashboard live and being watched (metrics-framework alert thresholds active)

## Phase 3: Post-Pilot Review (End of Pilot Cycle, ~Feb 6, 2027)

- [ ] Pilot metrics reviewed against KRs above — go/no-go for national rollout
- [ ] Qualitative debrief with pilot Regional Head on market conditions that quarter (isolation-risk check from experiment-metrics doc)
- [ ] Threshold bands recalibrated if override rate signals miscalibration
- [ ] Retro: what broke, what surprised us, what changes before national rollout

## Phase 4: National Rollout (Feb 9 - Mar 13, 2027, phased by region cohort)

- [ ] Each region cohort gets its own mini go-live checklist (data audit, LDAP test, training) before activation — don't assume pilot learnings generalize without verification
- [ ] Legacy Excel process formally sunset per region as it goes live, with an explicit communication, not a quiet fade-out
- [ ] Hypercare coverage scaled to match cohort size

## Phase 5: Post-Launch (First 30 Days of Full National Operation)

- [ ] Day 7: metrics review against Section 6/metrics-framework targets
- [ ] Week 2: retrospective with Sales Director, Compliance, IT Ops
- [ ] Week 4: first improvement shipped based on real national-scale data (not pilot-scale guesses)

## Go/No-Go Decision Gate
**Pilot → National:** requires SLA breach rate and audit-completeness KRs met, Sales Director sign-off, and Compliance sign-off on the retention-period and audit-completeness questions being closed (not just "in progress").
**Decision owner:** Sales Director, informed by PM recommendation.
