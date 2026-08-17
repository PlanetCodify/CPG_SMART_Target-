> **Framework compliance note (meta, not part of the case study itself):** this piece was built against `PM_Portfolio_Framework.md` v4. Section references below (§3, §8, §9, etc.) point back to that framework so the structural choices are traceable, not just asserted.

---

# Homepage Card (5-Second Version, §2)

**SMART Target Setting Tool: Governance System Design, CPG Sales Hierarchy**
*Case study exercise. Designed the governance layer for cascading sales targets across a 6-level, thousands-strong field hierarchy. Projected cycle time drop from weeks to under 5 business days, with a zero-gap compliance audit trail by design. (Concept, not shipped)*

---

# Case Study: The System Nobody Asked to See Ships With a Blind Spot

**MVS (§8a):** *Every role in a six-level sales hierarchy got a voice in the governance system I designed. The person the number actually lands on almost didn't.*

## Context (§3.1)

Take-home case study exercise: a CPG company's Sales Director allocates national sales targets down a six-level hierarchy (Sales Director → Region → Area → Zone → Distribution Centre → DC Sales Rep) by hand, and the brief asked for a governance tool to replace it. I ran this as a real PM engagement end to end: PRD, strategy, metrics, competitive research, journey mapping, experiment design, launch planning, and a formal multi-perspective review, rather than a single spec document. Full artifact set below and linked at the end.

**Labeling, up front, per the framework's own rule against implying proof that doesn't exist (§3, new failure mode):** this is a case-study response, not a shipped product. Every number below is a *projected* or *target* figure, not a measured outcome. Where I say "impact," I mean "what I designed the system to achieve," not "what it achieved."

## The Problem (§3.2)

The brief's framing was thin on its own: "manual, inefficient, lacks visibility." I didn't take that at face value. Restated concretely: a target change at the top has to be re-typed by hand at five sequential layers before it reaches a rep, with no proportional cascade logic, no enforced sign-off trail, and no way for Compliance to reconstruct who changed a number and why if it's ever disputed. Two failure modes live inside that one sentence, not one, speed and trust, and most first-draft responses to this brief (mine included, on the first pass) treat it as a single problem and under-design for the second half.

## Why This Approach (§3.3)

Three judgment calls carried real weight, and I want to show the trade-off, not just the conclusion:

**Build vs. buy.** The market has real, mature options (Anaplan, Varicent, Xactly, SAP Commissions). I didn't default to "build because it's more impressive to design." I ran a comparative matrix (full version in `competitor-analysis-spm-tools.md`) and concluded build wins on hierarchy-depth fit and native LDAP/DMS integration, but I kept a build-vs-buy spike as a mandatory Discovery gate rather than treating build as decided. My own Skeptic review later caught that the analysis still read as build-favoring from the start, which is a fair hit, more on that in the Turn below.

**Cascade timing.** When a manual override changes a number partway down the hierarchy, does it cascade to descendants immediately, or only after approval clears? I chose approval-gated: nothing propagates until it's signed off.

```
new_target(child_i) = current_target(child_i) × (new_parent_total / old_parent_total)
```

That's the proportional cascade formula, and it's the easy part. The real decision was refusing to let an unapproved number touch a single rep's screen, even provisionally, because a bad edit at Region level would otherwise reach thousands of reps before anyone caught it. Slower, on purpose.

**Experimentation approach.** I went in assuming I'd A/B test the riskier design choices, the standard PM instinct. Running the actual decision framework against three real choices (cascade timing, allocation-basis default, SLA escalation timer) told me something different: none of them supported a real randomized test, because you can't split one Regional Head's one real quarterly target into treatment and control. I documented that finding instead of forcing a framework that didn't fit (`experiment-decision-log.md`).

## What I Built (§3.4)

Not a single spec. A working artifact set, each one doing a distinct job a hiring manager can independently verify:

| Artifact | What it proves |
|---|---|
| Full PRD, 6,200 words, functional + non-functional specs, edge cases | Can I write a spec an engineering team could actually build from |
| RICE-scored feature breakdown, Phase 1/2/3 | Can I prioritize with reasoning, not gut feel, and defend two features I added myself (bulk import bridge, approval delegation) that weren't in the original brief |
| Two-metric North Star constellation (cycle time + adoption rate), full leading/lagging/input metric hierarchy | Do I know the difference between a metric that looks good and one that predicts the outcome |
| Risk register, 9 named risks with owners and mitigations | Do I think about what breaks, before it breaks |
| Hypothesis journey map, Regional Head persona | Can I put myself in a user's seat, and did I flag it as unvalidated rather than dressing it up as research |
| 7-perspective formal review panel (Engineering, Design, Executive, Legal, UXR, Skeptic, Customer Voice) | Will I subject my own work to real scrutiny, or just present the version that looks finished |
| Launch checklist, phased pilot-to-national rollout | Do I think past "ship it" into how it actually goes live |

## The Turn (§8, and §3a's failure-analysis equivalent)

Here's the moment that actually mattered. I ran a formal review panel against my own PRD, deliberately including a UX Research perspective and a Skeptic, specifically to stress-test the work rather than rubber-stamp it. Two things came back that I hadn't caught writing the PRD itself:

> **UXR reviewer:** "Has anyone talked to a DC Sales Rep specifically? Every persona above them has a voice in this document; the rep, who's most affected by the final number, currently doesn't."

> **Customer Voice (simulated DC Rep):** "I just want to know my number is fair and I want to see it as early as possible so I can plan my month. Nothing in here tells me when *I* find out my target, only when the managers above me finish approving it."

I'd built a five-layer approval chain and detailed personas for every manager in it, Sales Director, Regional, Area, Zone, DC, and never once specified when or how the actual rep sees their own number. That's not a small gap. It's the exact kind of blind spot that happens when you're solving for the stakeholders who are in the room (Sales Director, Compliance, IT Ops, per the brief) and forget the one who isn't. I didn't fix it by quietly patching the PRD and pretending I'd caught it myself. I left the review's finding in the artifact set, unresolved, flagged as an open question for real Discovery interviews, because that's a more honest signal than a tidy save.

Second, smaller turn: my own Skeptic reviewer directly challenged the build-vs-buy conclusion as reading pre-decided rather than genuinely open. I kept that critique in the record instead of rewriting the strategy doc to sound more neutral after the fact.

## Impact (§3.5, labeled as projected, per §3's rule)

**Projected, not measured:**
- Target-setting cycle time: from an unconfirmed multi-week manual baseline to under 5 business days by the second full national cycle
- Adoption rate: over 90% of eligible managers using the tool (not the Excel workaround) by the third cycle
- Audit trail completeness: 100%, zero tolerance, treated as a compliance guardrail rather than a metric to trade off

**Actually verifiable right now, because these artifacts exist and can be read in full:** a governance-grade PRD, a formal build-vs-buy decision with sourced competitive research, a two-metric North Star with a documented validation plan, a 9-item risk register, a phased launch checklist, and a self-critical review that caught a real gap in my own thinking before anyone else had to. That's the part of this case study I'd actually stand behind in an interview without hedging.

## Reflection (§8's "Outcome" beat)

What I'd do differently: run the UXR and Skeptic review *before* drafting the full PRD, not after, so the DC Rep gap shapes the design instead of getting caught as a post-hoc finding. And I'd push harder on the build-vs-buy spike being genuinely reversible in the document's own language, not just in intent, since my own reviewer read it as decided when I didn't mean it to be.

---

## How I Used AI on This (workspace-agent proof point, §4, v4)

Disclosure, since the framework treats this as required, not optional: I built this entire artifact set, PRD through review panel, using an AI-assisted PM workflow (Claude, operating as a PM copilot inside a structured "PM Operating System" workspace with reusable frameworks, templates, and skill definitions). That's not a product-agent story (I didn't design AI into the target-setting tool itself, it isn't the core mechanic of that product), it's a workspace-agent one: I used agentic AI tooling to run discovery, drafting, competitive research, and a formal multi-perspective review at a depth and speed that would take a solo PM considerably longer manually. The underlying judgment, what to build, what to defer, what the review panel should be honest about, was mine to direct; the AI executed the workflow and, notably, is what surfaced the DC Rep gap in the Turn above, because I explicitly asked it to run a real review, not a friendly one.

---

## Portfolio-Level Positioning Notes (§9, §9a)

**Archetype check:** Ruler, primarily. The actual product is about bringing order and enforceable process to a hierarchy that had outgrown ad hoc management, thresholds, approval chains, audit trails. Sage is the visible secondary trait, the depth of framework use (JTBD, RICE, STEDII, metrics hierarchy) is a research-and-insight signal, not just a process one.

**StoryBrand check:** the hiring team's problem (governance and visibility breaking down as a field org scales) is named before my solution is. Reread the Problem section above against that rule; it holds.

**Level fit (§5):** this reads as a Senior PM story, 0→1 system design, cross-functional governance (Sales, IT Ops, Compliance), a real build-vs-buy strategic call, not a discovery-only or single-feature-ownership story.

---

## Self-Audit Against §6 and §12 (run honestly, not for show)

| Check | Status |
|---|---|
| Headline about a real decision, not just "I used data" | ✅ Build vs. buy, cascade timing |
| Real artifacts shown, not prose describing them | ✅ Formula, RICE table, review quotes |
| Impact measurable with a stated before-state | ⚠️ Partial, baseline is explicitly unconfirmed and labeled as such, not invented |
| The *why* behind key decisions, not just what shipped | ✅ Section 3 above |
| One clear problem per case study | ✅ Cascading + governance, framed as one system, not a bundle |
| Captured close to the event or reconstructed from memory | ✅ Same session, no reconstruction |
| First person, active voice, visibly the hero | ✅ |
| A genuine Turn, not a clean line from problem to success | ✅ The DC Rep gap |
| Outcome includes reflection, not just a metric | ✅ |
| Concept/pre-launch labeled explicitly, not implied as shipped | ✅ Throughout |
| AI use disclosed | ✅ Dedicated section above |
| Soft/hedging words scanned out of the headline | ✅ "Almost didn't" is deliberate, not hedged |

**What's still missing before this could honestly drop the "projected" label:** real interviews with a Regional Head and a DC Sales Rep (already queued in `user-research-synthesis-target-setting.md`), and one real pilot cycle's data. That gap is named on purpose. A portfolio piece that pretends a case-study exercise is proven, shipped work is exactly the failure mode this framework warns against, and it's an easy thing for an interviewer to probe and catch.

---

## 60-Second Spoken Version (§10, Present to Past to Future)

*"I'm a PM who's spent most of my time on internal, high-governance systems, places where the hard part isn't the UI, it's getting five layers of stakeholders to trust a number. On a recent case study exercise, I designed a target-cascading system for a CPG sales hierarchy, and the most useful thing I did wasn't the spec, it was forcing a formal review of my own work that caught a real gap: I'd designed approval chains for every manager and forgot to design visibility for the rep at the bottom. That's the habit I bring, build the thing, then make yourself find out what's wrong with it before someone else has to."*

---

**Source artifacts (all produced in this engagement):** `smart-target-setting-tool-solution-review.md`, `north-star-q3-2026.md`, `metrics-framework-2026-08-13.md`, `strategy-smart-target-setting-tool-2026-08-13.md`, `competitor-analysis-spm-tools.md`, `regional-manager-target-setting-journey.md`, `user-research-synthesis-target-setting.md`, `activation-analysis-smart-target-tool.md`, `experiment-decision-log.md`, `experiment-metrics-pilot-evaluation.md`, `pm-execution-plan-discovery-week1.md`, `smart-target-setting-tool-launch-checklist.md`, `smart-target-setting-tool-review-panel.md`, `expansion-strategy-smart-target-tool.md`, `retention-analysis-readiness.md`, `feature-results-template-smart-target-tool.md`.
