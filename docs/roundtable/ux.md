# UX Researcher POV — Susun Jadual plan-001

Compiled 2026-05-19. Lens: a 50-year-old senior teacher (Cikgu Besar / GPK Kurikulum) handed the admin chore for the third year running, evaluating whether to abandon a 15-year-old Excel sheet or an aging copy of iLeague. Mid digital literacy. Comfortable with WhatsApp + simple browser tasks; uncomfortable with anything that smells like enterprise software.

---

## Findings

### 1. [BLOCKER] Period-allocation matrix (Cycle 3.3) is the single highest-risk drop-off screen, and the plan underspecifies the affordance

**Claim.** A 60×26 = 1,560-cell input grid is the moment where every non-CS Cikgu Besar quietly closes the tab. Plan-001 §3.3 names virtualisation, sticky headers, and a bulk-fill modal, but treats them as a refactor afterthought rather than the central design problem.

**Reasoning.** For a 30-class primary school, the matrix is 30 × 14 = 420 cells. Pre-fill from KSSR templates covers maybe 90% of cells when classes within a level group are uniform — but the bulk-fill control is described as a single "fill all Std 4 classes from KSSR template" button inside a modal. That's an expert-mode affordance. The non-expert mental model is "I have 6 Std 4 classes that are identical and 1 'Kelas Pemulihan' that is different." That requires per-row pattern affordances (copy this row across the level group; lock a row from bulk-fill; "this row is special — leave alone"), not a modal. Incumbent ASc Timetables loses users exactly here; replicating its modal pattern inherits its drop-off.

**Remediation.**
- Add a UX research spike BEFORE Cycle 3.3 RED. Even 3 pilot-school interviews with the current Excel sheet open will reveal whether allocation is row-clone-driven, column-clone-driven, or template-driven.
- Cycle 3.3 architect verdict (currently `sonnet, uiux-expert`) should explicitly produce three matrix-interaction states: (a) "pristine — show me the template-applied result"; (b) "I've made overrides — show me what's overridden vs template"; (c) "everything's manual — get out of my way". Without this, the architect will lock the wrong shape.
- Bulk-fill should be inline (right-click row → "apply Std 4 template to this row") not modal. Modal = context switch = lost place in a 30-row grid.
- Validation feedback model needs explicit spec: row total vs `periods_per_day × days` should be a persistent live-counter at end-of-row, not just a colour. Cikgu Besar with mild presbyopia will not see a red border.

### 2. [BLOCKER] Failure-mode UX is the product's truth-telling moment, and `infeasibility_hint` is currently unreadable

**Claim.** Cycle 5.1's `infeasible job shows infeasibility_hint with suggested relaxations` test treats infeasibility as a solved problem. The hint format `["teacher_AHMAD_load_bound", "PI_PM_parallel_split_room_conflict"]` is a CS-engineer artefact. A school admin will read this and conclude the software is broken.

**Reasoning.** Infeasibility is the most common outcome on the first 2–3 runs of any real school's setup, per the research report §6 risk register. This means the very first thing a pilot user sees after the long setup wizard is, statistically, an infeasibility screen. If that screen reads like a stack trace, the pilot churns within the first session. ASc Timetables loses users here too — its infeasibility dialogue is famously cryptic. This is our differentiation moment, not our edge case.

**Reasoning continued.** The plan needs a translation layer between solver-emitted constraint refs and human-readable English (and ideally BM) with deep-links: "Cikgu Ahmad is requested to teach 999 periods but the maximum is 30. Reduce his load on [link to teachers page]." Plus a "relax this constraint" affordance per item (e.g. lift the load cap to 35, retry).

**Remediation.**
- Add Cycle 5.1a or expand 5.1 scope: `InfeasibilityExplainer` — a server-side mapper from raw constraint refs to localised, actionable English/BM strings with deep-link routes to the editing page.
- Architect verdict on Cycle 2.2 should require the solver to return *structured* infeasibility data (constraint type + entity refs + suggested-relaxation range), not just opaque string IDs. Without structured data, the web layer cannot translate.
- Add an `infeasibility_hint` quality test: every solver-returned hint must round-trip through the explainer and produce a sentence with (a) a noun the admin recognises, (b) a verb the admin can act on, (c) a deep-link. Test the explainer with the actual solver fixture, not a mocked hint.

### 3. [RISK] English-default UI is a soft-launch hazard that the plan does not gate

**Claim.** Plan-001 ships English-only UI. The target user is BM-dominant in daily life. The honesty framing ("AI-assisted setup — describe rules in your own words") is in English. The wizard labels, error messages, and (per Finding 2) infeasibility explanations will all be in English.

**Reasoning.** Pilot schools will be drawn from sekolah kebangsaan (national stream), where BM is the operational language. The Cikgu Besar can read English but writes WhatsApp messages and admin reports in BM. Reading an English wizard is a tax — manageable for one screen, exhausting across 6 screens of setup. International school admins (the 6% segment per research report §1.1) are English-comfortable, but they're not the primary target — and they already have Untis budget.

**Reasoning continued.** Plan-001 ships English. Plan-002 deferred items don't list i18n. That suggests the team is treating it as an "obvious later." It isn't. Every UI string written in plan-001 cycles without an i18n key creates technical debt that grows quadratically across screens. shadcn + Next.js makes i18n cheap if introduced at Cycle 3.1; expensive if retrofitted at Cycle 5.x.

**Remediation.**
- Add explicit i18n decision to plan-001 §"Open questions" — *not* "ship i18n" but "introduce i18n scaffolding (next-intl or LinguiJS) in Cycle 3.1 with English-only string table". Cost: ~2 hours added to Cycle 3.1. Benefit: every later string lands keyed; plan-002 BM translation is one PR by the technical writer, not a sweep across 18 files.
- BM translation does NOT need to ship in plan-001. The plan should acknowledge that pilot schools will get an English UI and the trust loss this implies, and explicitly schedule BM in plan-002 ahead of any monetisation gate.
- Add `[[i18n]]` placeholder linked from the wiki for future ingestion.

### 4. [RISK] Setup wizard cognitive load is the second drop-off surface, with no explicit "save my progress" gate

**Claim.** Phase 3.1–3.4 = org create → teachers list → subjects list → classes list → allocation matrix → time grid → click "Generate". For a school with 50 teachers and 30 classes, this is 1–2 hours of data entry across 6 distinct screens, in one sitting, by a user who is interrupted constantly (school is a noisy place).

**Reasoning.** Plan-001 Cycle 3.1 REFACTOR mentions "persist last-visited /setup/<step> for resume-where-you-left-off." Good. But that's resume-screen, not resume-form-data. The risk: an admin half-fills the teachers list, gets called to handle a parent complaint, returns 3 hours later, browser tab has been killed by macOS Memory Pressure, and they've lost 30 partial teacher entries.

**Reasoning continued.** TanStack Query cache is in-memory and dies on tab close. The plan needs explicit local-persistence for in-progress entity creation. Either (a) every form auto-saves to server as draft, (b) local-storage backed react-hook-form state. Without one of these, a single browser kill = wizard restart = trust destroyed.

**Remediation.**
- Cycle 3.2 should ship draft-state persistence in the REFACTOR pass. Either server-side `teachers_draft` table OR localStorage-backed form state with server sync on submit. Decide in architect verdict.
- Add a "what's done / what's left" progress indicator across the wizard. Six steps with check marks visible at all times. The Cikgu Besar's mental model is "where am I in the form" — incumbents fail here too because they hide the structure.
- Each step should be re-enterable without data loss. Visiting `/setup/teachers` after completing it shows the persisted list, not a re-entry form.

### 5. [RISK] Trust-building onboarding gates are entirely missing from plan-001

**Claim.** First-time user lands on `/login` → email OTP → org bootstrap → teachers form. Zero context about: who runs this service, where is the data stored, what happens to my school's roster if the service shuts down, can I export my data, who else can see this, is this approved by KPM.

**Reasoning.** A school admin uploading the full teacher roster (including names, qualifications, IC-adjacent identifiers) is making a non-trivial trust commitment. The roster is internally sensitive — pay grades, posting status, disciplinary notes implicit in load assignments. The product currently provides no signal that this trust is reciprocated.

**Reasoning continued.** Incumbent ASc Timetables sidesteps this — data stays on the local PC. Our value prop is "no more single-PC binding" — but to a paranoid Cikgu Besar that translates to "your data is on someone else's computer in Singapore." The plan needs to address this *before* the wizard starts collecting data, not as a post-hoc Privacy page.

**Remediation.**
- Add Cycle 3.0a (pre-Cycle 3.1, in Phase 3): `/onboarding` static-content page surfaced after first login, before the org-create form. Content: "where your data lives (Hetzner SG)", "what we do with it (only solve your timetable)", "how to export (button on every list page)", "what happens if Susun Jadual shuts down (export-now-or-die affordance + 30-day grace via Supabase backup)".
- The technical writer should draft this copy in concert with the legal/operational reality.
- Every entity-list page should have a permanent "Export all to CSV/Excel" button. Cheap to ship; expensive (in trust) to omit.
- Add an explicit ADR for data-residency commitment: `docs/decisions/0002-data-residency-sg.md`. Plan-001 ships the commitment; plan-002 documents it on the marketing site.

### 6. [RISK] Result-viewing and PDF output (Cycles 5.1 + 5.2) assume desktop-first; the headmaster reviews on phone in a corridor

**Claim.** Cycle 5.1 mentions mobile via "horizontal-scroll grid with sticky day column" in REFACTOR. Cycle 5.2's PDF spec produces a per-class table per page, fine on A4 print but heavy on phone PDF preview. Neither cycle treats mobile as a primary viewing context. It will be.

**Reasoning.** The wizard data entry is desktop work — 2 hours typing on a laptop. But the *review* is phone work. Headmaster gets a WhatsApp message "draft timetable ready" while walking between blocks. Opens link. Phone. Mobile broadband. Slow. Either the grid renders responsively or the headmaster waits until back at desk — which means review feedback lags by hours or days, killing iteration cadence.

**Reasoning continued.** Per-class single-page PDFs are the right print format for staffroom noticeboards. But a single-class A4 timetable on a phone is illegible without pinch-zoom. We need a mobile-native view mode that's NOT just a print PDF in the browser. The print stylesheet referenced in Cycle 5.1 REVIEW is for print, not phone screens.

**Remediation.**
- Cycle 5.1 architect verdict (currently `sonnet, uiux-expert`) should explicitly require a mobile-first grid mode tested on a 390px-wide viewport, not a desktop-grid-with-horizontal-scroll afterthought.
- Add a "share via WhatsApp" affordance per class — generates a public read-only URL (signed, 7-day expiry) that opens a phone-optimised view. This is THE feature that converts "AI scheduler" into "the thing the GPK Kurikulum sends to colleagues." Cycle 5.2 ADR should record the decision to ship the share-URL pattern (or defer it to plan-002 explicitly).
- PDF format: ship one-page-per-class (current spec). Add the school-wide book PDF (current spec). Add a third format: the full master sheet (all classes × all periods on one large landscape page) for staffroom noticeboard. Three formats; one extra QuestPDF template.

### 7. [RISK] Recovery + iteration loop has no first-class affordance

**Claim.** A finished timetable is the start of negotiation, not the end of work. "Cikgu Ahmad needs Tuesday off because of his Masters classes" surfaces after a teacher sees the draft. The plan handles this as: edit the constraint on the teachers page → re-run job → wait → review again. Plan-001 does not surface this as a primary user flow.

**Reasoning.** Incumbent flows treat each generation as one-shot. Real life: 3–10 iterations before sign-off. If our iteration loop is "navigate back to wizard, find the right teacher, edit unavailable slots, navigate back to jobs, click generate, wait 5 minutes, navigate to result page" — that's 7 clicks + 5 min wait per iteration. By iteration 5, the admin has memorised the path and resents it.

**Reasoning continued.** Worse: there's no diff between iteration N and iteration N+1. The admin can't tell whether the change they wanted actually happened, or whether other unrelated slots churned. CP-SAT search is non-deterministic across small input changes — visible-diff matters.

**Remediation.**
- Add Cycle 5.1b or scope-expand 5.1: from the result view, every cell should have a right-click "lock this assignment" + "swap this teacher for re-run" affordance. Surface constraint editing inline, not by leaving the page.
- Plan-002 has "compare two runs" diff view deferred. Move a minimal version of it forward to plan-001: side-by-side or overlay diff of two job results for the same term. Without this, the iteration loop is opaque.
- Lock deterministic re-runs in solver config: `solver.parameters.random_seed = <job_id_hash>` for reproducibility on identical input. Documented in Cycle 2.2 architect locks.

### 8. [RISK] Honesty framing as UX — the explicit "deterministic solver" copy may erode the buyer's narrative

**Claim.** The CLAUDE.md and wiki are emphatic that customer copy must NOT imply LLM scheduling. Approved framings: "AI-assisted setup — describe rules in your own words, we handle the maths." The honesty is correct and load-bearing for credibility. But: the buyer wants "do my timetable." Over-explaining the solver-vs-LLM split during onboarding will confuse them.

**Reasoning.** A 50-year-old Cikgu Besar does not have a mental model of "constraint solver" vs "language model." They have a mental model of "AI" (good, magic) vs "Excel macros" (bad, technical). Telling them "Powered by Google's constraint solver, the same engine behind Google Maps" is *fine on the marketing page* — but inserted into the wizard ("we will now run the OR-Tools CP-SAT solver on your inputs") is friction.

**Reasoning continued.** The forbidden framings (per CLAUDE.md §"Honesty boundary") are right. But the approved framings need refinement for in-product copy: terse, action-oriented, no jargon. Plan-001 does not specify *where* the honesty framing appears — only that it must not be violated. The technical writer needs explicit copy-deck spec.

**Remediation.**
- Add a copy deck task before Cycle 3.1 RED, owned by technical writer + UX. Two-column document: every user-facing string with (a) location (Cycle X.Y reference), (b) approved English copy. Spec what gets the "honest framing" disclaimer (settings / about page, never in-flow).
- Onboarding page (per Finding 5) is the right place for one paragraph of honesty framing. Wizard steps do not need it.
- "Generate" button copy: "Generate timetable" — not "Run solver", not "AI generate". The disclaimer "Powered by Google's constraint solver" sits in the footer or about page.

### 9. [PRAISE] The verifier-over-solver pattern is correct and trust-building, but invisible

**Claim.** Cycle 2.2's mandate that every solver output passes through an independent `verify.py` is excellent defensive engineering. But the verifier is server-internal — the user never knows it ran.

**Reasoning.** This is a missed trust-building opportunity. Schools who've been burned by "the software said it was fine but Cikgu X is teaching two classes at once" have a deep prior that scheduling software lies. Showing "Verified: no teacher conflicts, no class conflicts, all curriculum hours satisfied" as a banner on the result view converts internal correctness into external trust.

**Remediation.**
- Cycle 5.1 should include a verified-banner: post-solve, the server runs `verify.py`, and the response includes a `verified: true` flag with the count of constraints checked. The UI surfaces this. Cost: ~10 minutes added to Cycle 5.1.
- The banner copy: "Verified clear — 0 teacher conflicts, 0 class conflicts, all curriculum hours met." Simple. Bold. Comprehensible.

### 10. [NIT] Missing UX research before Cycle 3.1

**Claim.** Plan-001 ships 17 cycles without a single user-research touchpoint. The plan assumes the team understands the school-admin user well enough to design 6 screens of setup, an allocation matrix, and a result-review flow.

**Reasoning.** Two cheap research activities would de-risk most of the above findings:
1. **Five guerrilla interviews** with current Excel / ASc Timetables users (15 min each, mostly WhatsApp voice). Show me what you actually do. Watch the screen. Note what's hard.
2. **One contextual visit** to a pilot school during a real timetable revision week (Dec / June). Observe the actual workflow, not the imagined one.

Cost: 1–2 days of UX research time. Value: every assumption in this POV gets validated or invalidated *before* the team writes 17 cycles around it.

**Remediation.**
- Add a Phase -1 to plan-001: "Discovery (≤ 1 day)" — five admin interviews + one school visit. Output: a research note in `docs/research/admin-interviews-2026.md` that confirms or refutes the matrix-interaction model, the iteration cadence assumption, and the BM-vs-English language model.
- This research can run in parallel with Phase 0 scaffold. Architect gate for Cycles 3.1–3.4 should reference the research note.

---

## DigitalOcean vs Hetzner — UX POV

Pick **Hetzner CPX31 SG** (current plan). Hetzner Singapore vs DO Singapore: both ~15–25ms RTT to Malaysian Streamyx/Unifi broadband. Difference is imperceptible at page-load level — TLS handshake dominates, and Caddy handles that identically on both. For solver API round-trip the user is already waiting 1–20 minutes — 50ms of network jitter is invisible.

Hetzner's price-for-RAM (CPX31 = 8GB at €12) matters more than DO's marginally better regional edge: the solver needs RAM more than the user notices latency. UX-visible difference between the two: zero. Cost-to-feature ratio: Hetzner wins. Defer DO migration to plan-003 if/when CDN-edge SSE for solver progress streams becomes a real need.

(94 words.)

---

## Open questions for peers

1. **For `architect`:** The verifier-over-solver pattern (Finding 9) is internal correctness machinery. Is there an architectural reason it can't surface verification results to the user via the API response shape? If we make the verifier output structured (constraints-checked count + named-categories-passed list), does that constrain the solver service contract in a way that hurts future extensibility?

2. **For `pm`:** Findings 3 (English-default), 5 (trust-building), and 6 (mobile review) all push toward "feature creep" against the MVP discipline. From a commercial lens, which of these moves the conversion needle most for a pilot school in Dec–Jan 2027? If we can only fund ONE of (i18n scaffolding, onboarding trust page, mobile-first result view), which has the highest ROI for pilot conversion?

3. **For both:** Finding 10 proposes adding a Discovery phase (5 admin interviews + 1 school visit) before plan-001's 17 cycles begin. This delays Phase 0 scaffold by ~3 working days. Worth it, or do we ship plan-001 with current assumptions and treat the first 2 pilot schools as the discovery layer?
