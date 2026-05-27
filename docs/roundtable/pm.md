# Product Manager POV — Susun Jadual plan-001

**Reviewer:** Alex (Product Manager)
**Date:** 2026-05-19
**Subject:** Plan-001 (web-only MVP, 17 cycles + Phase 0)
**Lens:** commercial viability, customer fit, go-to-market readiness, honesty discipline

---

## TL;DR

Plan-001 is a **technically competent build plan that is commercially undercooked**. The deterministic-solver-over-LLM framing is the right wedge, and the honesty boundary is the single most defensible commercial decision in the doc. But plan-001 ships a polished engineering artefact to nobody — there is no pilot acquisition plan, no onboarding documentation cycle, no infeasibility-recovery UX worth shipping in front of an RM-pinched senior teacher, and no compliance posture for PDPA. The MVP scope is also undershooting in two specific places (unavailability UI, infeasibility recovery flow) that will get plan-001 rejected during the first pilot demo. The deferred-monetisation decision is correct but the "when does paying re-enter" gate is undefined, which is how alphas turn into permanent freebies.

Recommendation: ship plan-001 substantially as drafted, but **add a Phase 0.5 (Discovery)** of 3–5 pilot interviews to lock real constraint shape BEFORE Phase 2.2, and **add a Phase 7 (Pilot launch readiness)** before Phase 6 deploy can be called done.

---

## Findings

### 1. `[BLOCKER]` Pilot acquisition is a gap, not a deferral

Plan-001 ends at Cycle 6.1 "deploy to Hetzner" with zero path to a first paying school. No pilot list, no outreach script, no onboarding doc, no support model, no success-criteria definition for what "plan-001 worked" means commercially. The plan reads as if the technical gate (`docker compose up` returns 200 on `/health`) is the project gate — it isn't. A deployed product with no users is a sunk infrastructure cost.

**Reasoning:** Research §1.4 sketches WTP but flags pricing as "deferred to plan-002 with pilot-school data" — yet plan-001 has no mechanism to *collect* pilot-school data. The risk register (research §6) mentions "Pricing model rejected by pilots" but offers no plan to *get* pilots in the first place. This is the kind of gap that turns a 6-month MVP into a 12-month MVP with no learning attached.

**Remediation:** Add a **Phase 7 — Pilot launch readiness** (≤ 4 h, non-TDD, owned by PM + uiux-expert):
- Pilot brief doc: target 3 schools (1 small primary, 1 typical primary, 1 secondary), defined acquisition channel (warm intro from founder network or PPD contact, NOT cold outreach).
- Onboarding runbook: 30-min screen-share session script, success criteria ("admin can complete setup wizard unaided in ≤ 45 min").
- Support model: WhatsApp or email channel, response-time commitment for alpha, what counts as a P0 bug vs deferred.
- Success metric per pilot: (i) admin completed setup unaided, (ii) solver returned a result the admin considers usable without intervention, (iii) admin says "yes I would pay X for this" at exit interview.
- Gate this BEFORE Cycle 6.1 ships to production — no point deploying to a domain with no pilots queued.

---

### 2. `[BLOCKER]` Solver-infeasibility-recovery UX is underspecified and is the single most product-critical screen

Cycle 5.1 mentions "infeasible job shows `infeasibility_hint` with suggested relaxations" as one test among five. The hint is `["teacher_AHMAD_load_bound", "PI_PM_parallel_split_room_conflict"]` — opaque tokens from the solver. For an RM-pinched senior teacher with limited patience, "your timetable can't be made; here's a list of constraint IDs" is the exact moment they close the tab and never return.

**Reasoning:** Infeasibility is the predicted failure mode for ~30% of real-world first-runs (incumbent industry signal — schools chronically overcommit teacher loads). Research §6 correctly flags solver-infeasibility as a product-death risk. The plan mitigates the *technical* surface (Cycle 2.4 benchmark fixtures) but not the *recovery* surface (what the user does when their data is infeasible). This is product-level whiplash: we built the hard engineering correctly, then dropped the user off a cliff at the failure point.

**Remediation:** Split Cycle 5.1 into 5.1a (happy-path grid view) and **5.1b (infeasibility recovery flow)**. Cycle 5.1b is a uiux-expert opus-tier architect review cycle:
- Hint tokens translated to plain BM/EN ("Cikgu Ahmad has 32 periods/wk but max is 30. Increase max load to 32 or reassign 2 periods.")
- Each hint is a deep-link to the editing page that caused the conflict, with the offending field pre-focused.
- "One-tweak retry" affordance: a single button that opens the editing page in a modal, lets the user change one value, and re-submits the job in place.
- Empty state for "we couldn't even start" (totally infeasible) vs "we got partial" (solver hit timeout).

---

### 3. `[BLOCKER]` PDPA compliance is silent, and Malaysian schools handle minor children's data

Plan-001 stores teacher rosters in Supabase (Singapore region, fine for residency). But there's nothing about PDPA notice-and-consent, data-retention policy, deletion-on-request, breach-notification, data-processing-agreement with Supabase, or processor identification. Research §6 omits compliance entirely. The wiki says nothing. The CLAUDE.md says nothing.

**Reasoning:** Malaysian schools are government-procurement-adjacent. The first time we sign a paid pilot, the school will ask for a PDPA notice + DPA. If we don't have one, we either fabricate it in a panic or lose the deal. This is also the kind of gap that becomes a national-press incident if a school dataset leaks. The cost of getting this right now (a 1-page PDPA notice + retention policy) is hours; the cost of getting it wrong is the company.

**Remediation:** Add **Cycle 3.1.5 — PDPA notice + privacy controls** (security-tier, opus architect, uiux-expert + security-reviewer):
- PDPA notice page accessible from setup wizard footer; user must accept on first login.
- `organisations.pdpa_consent_at` column + RLS-aware check on read.
- Data retention: defaults to retain forever, configurable per org; documented in the notice.
- "Export my data" + "Delete my org" endpoints — required by PDPA Section 17 (data subject rights).
- DPA template for pilot schools to sign (one page, plain BM, Supabase as sub-processor declared).
- Defer LHDN MyInvois (e-invoicing) to plan-003 monetisation cycles — only triggers when we issue first invoice.

---

### 4. `[RISK]` Setup wizard is a 4-cycle marathon with zero user-validated affordance

Cycles 3.1–3.4 ship four setup screens (auth, teachers/subjects, classes/allocations, time-grid) before the user gets any value. Incumbents' "200+ checkboxes across 12 tabs" pain (CLAUDE.md / wiki) is the customer-pain we're displacing — but plan-001 ships a 4-screen wizard with no validation that 4 screens is fewer than 12 tabs *from the user's perspective*. Per research §3.3, KSSR Tahun 4 alone has 11 subjects; a typical primary school has 30 classes; that's a 30×11 = 330-cell matrix screen (Cycle 3.3). Plan ships this without a UX research signal that any senior teacher will sit through it.

**Reasoning:** "Web replaces .exe" is the engineering wedge. "Less hostile setup" is the *user-experienced* wedge. Plan-001 ships the first but bets the second works without a single user-shadowed setup attempt. This is the moment a UX researcher should have weighed in before the cycles were sized.

**Remediation:**
- Phase 0.5 (Discovery) — see Finding 5 — adds 3 setup-screen walkthroughs with real senior teachers using mocked screens (Figma click-through). Confirm 4 screens is the right cut, or split further, or merge.
- Cycle 3.3 (allocations matrix) needs an explicit "save and resume later" gate. A 330-cell matrix that loses state on browser crash is a non-starter.
- Defer "Teacher unavailable slots" UI explicitly from Cycle 3.2 (it's marked "placeholder UI for now") — but flag that this is one of the top-3 incumbent customer pains (research §3.4 mentions "Mr X part-time Tues+Thu only" as a load-bearing constraint). Without unavailability UI, plan-001 won't solve real schools' problems. Either add Cycle 3.2.5 (teacher unavailability calendar) or accept that plan-001 is demoware only.

---

### 5. `[RISK]` Pre-Phase-2 constraint collection from real schools is missing

Cycle 2.4 uses synthetic fixtures. Research §2.4 explicitly notes "Real M'sia school benchmarks in Cycle 2.4 RED" but doesn't say where they come from. Research §6 risk register lists "Solver infeasibility on real school data" as High severity with mitigation "Cycle 2.4 spike with anonymised pilot-school data BEFORE shipping wizard UI" — but Cycle 2.4 in the plan describes synthetic fixtures generated by `gen_fixture.py`, not real school data.

**Reasoning:** This is a planning inconsistency. The mitigation in the risk register references real pilot data; the actual cycle only generates synthetic. Real Malaysian school timetable inputs have weird shapes synthetic fixtures don't capture (rare subjects, mixed-stream classes, KAFA religious sessions, co-curricular periods, "Cikgu X is also penyelaras tingkatan 4 so block Mondays 9-10am"). Synthetic fixtures will return "OPTIMAL" cleanly; real data will surface infeasibilities we didn't model.

**Remediation:** Add a **Phase 0.5 — Discovery** before Phase 1 (≤ 8 h, no TDD, owned by PM + ux-researcher):
- Recruit 3 schools (founder network or PPD-warm-intro) to share anonymised current-year timetable + constraint list.
- Anonymise to `docs/fixtures/` (gitignored per CLAUDE.md §"Data rules").
- One synthesised "realistic constraint taxonomy" doc that augments research §3 with edge cases observed.
- Cycle 2.4 fixtures derived from these (still synthetic in structure, but informed by real shapes).
- Gates Phase 2.2 (CP-SAT hard constraints) — if we model constraints synthetic schools have but real schools don't, the model is wrong from cycle 1.

---

### 6. `[RISK]` Monetisation re-entry gate is undefined; "free during alpha" becomes "free forever"

Plan-001 ships free. Research §1.4 sketches RM10/class pay-per-result + RM300–500/yr annual but defers to plan-002. There is no defined trigger for "alpha is over, switch on payment." Free products attract weak-signal users (curious teachers, evaluation-only) who provide misleading feedback ("yes I love it" → never pays). Schools that would pay never feel the urgency.

**Reasoning:** Plan-001 success metric is implicit (engineering ships) but commercial success metric is absent. Without a "pilot graduates to paid at X" gate, the team will discover at month 9 that 12 schools are using it free and 0 are willing to pay — at which point the company has run out of runway. Free-tier-as-permanent-default is the #1 way Malaysian B2B SaaS dies.

**Remediation:** Define exit criteria for the free-alpha phase in plan-001 §"Open questions" or a new §"Alpha exit criteria":
- After N pilot schools (suggest 3) have completed 2+ generation cycles and provided exit-interview signal, alpha closes.
- Each pilot signs an MOU upfront: "free for 90 days; after that, we discuss pricing." Sets the expectation.
- Plan-002 cycles for monetisation are scoped (Billplz integration, paywall, refund-on-infeasible) but only triggered once pilots graduate.
- Pricing decision-data captured during alpha: per-school WTP, "would you prefer per-result or annual," "what would make you cancel."

---

### 7. `[RISK]` Honesty boundary is commercially defensible BUT under-marketed

CLAUDE.md §"Honesty boundary" is the right discipline. "AI-assisted setup, deterministic solver" is more credible than competitor claims. But the marketing narrative is also softer — "we use the same engine as Google Maps" is true but unsexy. There is no plan for how this gets translated into landing-page copy, sales conversation, or competitive differentiation versus a future LLM-marketing-heavy competitor.

**Reasoning:** Honesty is a competitive moat *if customers can tell the difference*. A school admin comparing us to a competitor that says "AI generates your timetable" will instinctively trust the AI claim more — until something goes wrong. Our honest positioning needs to be actively marketed as "we don't hallucinate teachers" not just refrained-from-overclaiming. The boundary is a constraint on what we say; we also need a positive story.

**Remediation:** Add to Phase 7 (Pilot launch readiness):
- Landing-page copy framework approved by PM: lead with "Battle-tested solver — never hallucinates teachers" (positive); follow with "AI helps you describe rules in plain BM/EN" (the LLM is auxiliary).
- Competitive comparison table for sales conversations: incumbent (offline, .exe, RM3,000), competitor LLM-only (hallucinates), us (web + solver + AI input help).
- One blog post + one demo video showing the verifier independently confirming the timetable is correct — proof-by-demonstration of the honesty claim.

---

### 8. `[RISK]` "Save and resume" / draft persistence missing from wizard cycles

Cycles 3.1–3.4 don't explicitly handle: user closes browser mid-setup, comes back tomorrow, where are they? Cycle 3.1 mentions "persist last-visited `/setup/<step>` for resume-where-you-left-off" in REFACTOR. Cycle 3.3 allocations matrix has 1,560 cells worst-case; no autosave. Cycle 3.4 grid editor is a single form-submit. School admins do setup over multiple days, in 15-min windows between classes. Losing 20 min of allocation-matrix work to a browser crash is the kind of incident that loses a pilot.

**Reasoning:** This is the difference between "tested on a fresh browser" and "used in the field." The TDD test cases all assume a single uninterrupted session. Real users will interrupt.

**Remediation:**
- Cycle 3.3 (allocations matrix) MUST have row-level autosave (debounced, optimistic, with offline-resilient queue).
- Cycle 3.4 (grid editor) should autosave on field blur.
- Add explicit acceptance criteria for "user closes tab mid-setup, returns later, sees their work" to every Phase 3 cycle's REVIEW checklist.

---

### 9. `[RISK]` Hetzner is the right choice but the operational story is too thin for production

Cycle 6.1 deploys to a single Hetzner CPX31 SG. No backup strategy, no DR plan, no monitoring/alerting cycle, no on-call rotation. Plan-001 deploys a multi-school multi-tenant database that loses data on a single-instance failure. The cost model (research §5) is RM60–170/mo — but doesn't include backup or monitoring tooling.

**Reasoning:** "Pilot alpha" is the right framing to keep ops light, but losing one pilot school's data is a reputational event that ends future sales conversations. Supabase managed backup covers DB; what about Hangfire job state? What about uploaded PDFs in Storage?

**Remediation:** Either (a) add Cycle 6.2 — Backup + monitoring (sonnet, devops-engineer): daily DB snapshot via Supabase native, Uptime-Robot pinging `/health`, error tracking via Sentry free tier, weekly restore-from-snapshot drill; OR (b) explicitly accept the risk in writing in the plan §"Risk register" with sign-off ("we acknowledge data loss is possible; pilots have been informed in writing"). Currently the plan is silent, which is the worst option.

---

### 10. `[NIT]` Plan-001 ships no analytics / instrumentation

How will we know if a pilot user dropped off mid-setup wizard? Or if the solver took 3 min vs 30 min for them? Or which constraint hint was clicked on which infeasibility result? Plan-001 has zero observability into actual usage behaviour.

**Reasoning:** We won't be able to write the plan-002 doc honestly without this data. The decision to invest in NL parser vs better unavailability UI vs better PDF should be data-informed — but data won't exist.

**Remediation:** Add a thin instrumentation pass to Phase 7 (or fold into Cycle 6.1 REFACTOR): basic page-view + event tracking via PostHog or Plausible (both have generous free tiers + Singapore region); key events: `setup_step_complete`, `job_submitted`, `job_status_<status>`, `pdf_downloaded`, `hint_clicked`. Anonymised by default.

---

### 11. `[PRAISE]` Honesty boundary + verifier-over-solver pattern is the right product discipline

The CLAUDE.md §"Honesty boundary" and research §2.5 verifier requirement are exemplary. These are the decisions that make the company defensible long-term. The independent `verify.py` over solver output is the kind of thing that pays compounding trust dividends as we sell to more schools — and is the kind of thing competitor LLM-only "AI timetable" companies will be physically unable to provide. This is also a great sales-conversation prop: "we re-check every result against the original constraints; the AI never gets the last word." Keep this discipline, market it harder.

---

### 12. `[PRAISE]` Stack choice mirrors ballot-counter conventions; team-velocity dividend is real

Reusing Next.js / .NET 10 / Supabase / Python solver / Hangfire pattern from ballot-counter is the right call. Cycle ramp-up cost is dramatically lower than greenfield stack. The .NET-for-API + Python-for-solver split is also commercially defensible — when we scale solver capacity later (multi-region, per-school dedicated solver pods), the architecture supports it without rewrites.

---

## DigitalOcean vs Hetzner — product POV

**Pick Hetzner.** From a PM lens:

1. **Margin matters at our price points.** RM10/class pay-per-result → 30-class school = RM300/run. If hosting eats RM48 vs RM55, that's 16% of marginal cost on a single school's annual spend. At 100 schools, that's RM500–700/mo saved → 1.5 months extra runway per year. DO's premium isn't justified by anything we'd actually use at this scale.
2. **Singapore-region story works for both.** "Hosted in Singapore for Malaysian schools, sub-50ms latency" is identical sales copy on Hetzner CPX31 SG and DO SGP1. Neither is a brand customers will recognise.
3. **Government-procurement preference:** none observed in the Malaysian school space; PPD doesn't care which cloud as long as data residency is Singapore + PDPA-compliant + we provide a DPA.
4. **Currency risk:** EUR/MYR less volatile than USD/MYR over the last 24 months. Marginal Hetzner win.
5. **Operational simplicity:** DO has nicer dashboards; Hetzner has cheaper raw compute. We're an SSH-and-Caddy operation, not a managed-Kubernetes shop. Hetzner is enough.

The cost difference compounds. Pick Hetzner; revisit at 50+ paying schools.

---

## Open questions for peers

### For `architect`:
1. **Pre-Phase-2 real-data spike** — do you agree we need real school constraints before Cycle 2.2 (CP-SAT hard constraints model), or is the synthetic fixture in research §2.4 sufficient to lock the constraint shape? My commercial risk lens says "real data first" but I want the architecture lens on whether constraint *shape* changes are cheap or expensive to retrofit.
2. **Hangfire dashboard exposure for pilots** — Cycle 6.1 hides Hangfire from the public. For pilot debugging, would you recommend an auth-gated pilot-admin dashboard so we can diagnose stuck jobs without SSH? This affects the support model.

### For `ux`:
1. **Setup wizard cycle splits** — Finding 4 argues Cycles 3.1–3.4 ship a 4-screen wizard without user-validated splits. Do you agree we need 3-school setup-screen walkthroughs in Phase 0.5 Discovery, or is the wizard structure standard enough to skip?
2. **Infeasibility recovery flow** — Finding 2 argues this is the load-bearing UX screen. What's your read on whether plain-language hint translation + deep-link-to-edit + one-tweak-retry is sufficient for plan-001, or whether we need a full "constraint relaxation wizard" (more complex)?
3. **Teacher unavailability UI** — currently deferred from Cycle 3.2 with "placeholder UI." Real schools have part-time teachers as a top-3 constraint. Is plan-001 demoware without it, or can we genuinely run pilots without unavailability and capture demand signal first?
