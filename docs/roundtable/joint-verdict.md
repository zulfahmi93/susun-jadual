# Roundtable joint verdict — plan-001

> Authored by the architect (Marcus) on behalf of the roundtable. Compiled 2026-05-19 after two debate rounds across `architect.md`, `pm.md`, `ux.md`. PM's final round-3 confirmations not yet returned at write-time; defaults captured where noted. Caveman mode OFF for this document.

---

## Executive summary

Plan-001 is technically competent but commercially and experientially undercooked. The three reviewers (architect, PM, UX) converged on a consistent picture: the engineering scaffolding is sound, the cycle ordering is defensible, the verifier pattern is exemplary, but several load-bearing surfaces are silently missing — pilot acquisition path, failure-mode UX, PDPA posture, payload-snapshot reproducibility, structured infeasibility output, allocation-matrix interaction model. Most of these compound non-linearly if discovered post-Phase-2.

We recommend shipping plan-001 substantially as drafted, with **one new pre-phase** (Phase 0.5 Discovery), **one new post-phase** (Phase 7 Pilot launch readiness), **schema additions to Cycle 1.1**, **a unified failure-mode contract locked in Cycle 2.2**, and **several mid-phase cycle inserts/expansions** (3.0a, 3.1.5, 4.4, 5.1 split, 6.2). Total added scope: ~25–30 hours; preserves the alpha-launch trajectory while closing the gaps that would otherwise sink the first pilot.

Hosting: **Hetzner CPX31 SG** unanimously.

---

## Consensus findings

All three reviewers agreed on the following, ordered by severity.

### `[BLOCKER]` C1 — Phase 0.5 Discovery before Phase 1

Real Malaysian school constraint *shape* is currently inferred from research-report §3 and synthetic fixtures. PM, UX, and architect all flagged this independently:

- **PM lens (Finding #5):** WTP signal collection requires real schools; risk register's "real pilot data" mitigation is referenced but no cycle gathers it.
- **UX lens (Finding #10):** wizard cycles 3.1–3.4 assume school-admin user model without research; matrix interaction model needs validation.
- **Architect lens:** constraint-shape changes are non-linearly expensive to retrofit. Discovering KAFA religious sessions or mixed-stream classes at Cycle 4.x means redoing schema (Phase 1), solver (Phase 2), API (Phase 4), UI (Phase 3) — effectively plan-001-redux. Cost at Cycle 2.2 is ~30 min/constraint; at Cycle 4.x is ~4h/constraint.

**Amendment:** add Phase 0.5 Discovery (≤ 8h, no TDD, owned by PM + UX) — see §"Recommended plan-001 amendments" below.

### `[BLOCKER]` C2 — Unified failure-mode output schema

The current plan-001 cycles encode 5 distinct outcomes (`done | partial | timeout | failed | infeasible`) with inconsistent output shapes. PM #2, UX #2, and architect #10 all converged on this surface being underspecified. The strongest path is a single unified contract:

```
{
  status: "done" | "partial" | "timeout" | "failed" | "infeasible",
  slots?: [...],
  objective?: number,
  verification?: { passed: bool, checks_run: int, conflicts: int },
  recovery_hints?: [{
    type: "teacher_load_bound" | "parallel_conflict" | "qualification_gap"
        | "time_exhausted" | "room_shortage" | ...,
    entity_refs: [...],
    suggested_relaxation: { field, current, suggested },
    human_message_en: "Cikgu Ahmad is requested to teach 32 periods but max is 30.",
    human_message_bm: "Cikgu Ahmad ditugaskan 32 waktu tetapi maksimum 30."
  }],
  error_code?: string,
  retry_after_seconds?: number
}
```

Locks Cycle 2.2 solver contract, Cycle 4.2 worker output shape, Cycle 5.1 UI rendering. The human-readable strings are produced by a server-side `InfeasibilityExplainer` (UX #2 framing) backed by structured solver output (architect framing).

### `[BLOCKER]` C3 — `generation_jobs.input_payload` snapshot column

Without a snapshot, re-opening a Jan job after Feb edits shows a re-materialised result that no longer matches what the pilot admin saw in Jan. Architect #1 raised; PM confirmed it's load-bearing for Phase 7's "this is what we generated for you" pilot conversation.

**Amendment:** Cycle 1.1 schema adds `generation_jobs.input_payload JSONB NOT NULL`. Cycle 4.1 writes the materialised payload at submit-time. Cycle 4.2 worker reads from `input_payload`, never live tables.

### `[BLOCKER]` C4 — Cross-language API contract artifact

Pydantic ↔ .NET DTO drift will surface as a runtime 422 mid-Cycle 4.2. Architect #2 raised; no contradiction from peers.

**Amendment:** add Cycle 2.5 (or fold into 2.4 REFACTOR) — OpenAPI generation from FastAPI committed to repo; .NET integration test posts a hand-built DTO and asserts 200. Architect locks the (a) generator-driven vs (b) hand-mirrored decision at Cycle 2.1 architect-gate. Joint recommendation: (a) for fewer maintenance surfaces.

### `[BLOCKER]` C5 — Solver determinism + multi-worker config

CP-SAT non-determinism with `num_search_workers > 1` regardless of `random_seed`. Architect #3 raised; UX #7 originally proposed `random_seed = job_id_hash` for reproducible re-runs — that conflicts with production-fast multi-worker, and we've converged on:

- **Production:** `num_search_workers = 4`, no bit-identical re-runs guaranteed.
- **Unit tests:** `num_search_workers = 1`, fixed seed; assertions on time + verifier-pass + bounded objective gap, NOT on exact slot placements.
- **UX consequence:** "Each run may explore a different valid timetable" — documented honestly. **Lock-this-cell affordance becomes the iteration mechanism** (see C7).

### `[BLOCKER]` C6 — Period-allocation matrix (Cycle 3.3) interaction model

UX #1 identified this as the highest-risk drop-off screen. The plan treats virtualisation + bulk-fill modal as refactor afterthoughts; this is the wrong shape. Architect endorsed and surfaced the schema implications.

**Three interaction states the UI must support:**
- "Pristine" — template-applied, no overrides shown.
- "Overridden" — visually distinguishes template-derived from user-edited cells.
- "Manual" — user has explicitly taken over; template applies to nothing.

**Schema piece:** Cycle 1.1 adds `period_allocations.override_source` with CHECK constraint `{'template', 'user', 'bulk_fill'}`. Cycle 3.3 architect verdict locks the inline (not modal) bulk-fill affordance.

### `[BLOCKER]` C7 — Lock-this-cell + CP-SAT assumptions architecture

Originated from UX #7 (right-click → lock + re-run). Architect responded with the architectural shape: CP-SAT *assumptions* (`solver.AddAssumption(...)`) are the right primitive. Locked cells go into the failure-mode pipeline cleanly — if a lock is incompatible with other constraints, the user gets back a structured recovery hint.

**Amendments:**
- Cycle 1.1: `timetable_slots.locked_by_user BOOLEAN DEFAULT false`.
- Cycle 2.2: solver accepts `locked_assignments: [{class, day, period, subject, teacher}]` payload field; converts to assumptions.
- Cycle 5.1: right-click cell → lock UI; "Re-run with locks" button.

This pulls forward a slice of the plan-002 "compare two runs" feature (minimal diff view) — load-bearing because re-runs are non-deterministic per C5.

### `[BLOCKER]` C8 — PDPA schema posture + consent/export/delete cycle structure

PM #3 flagged the compliance gap; architect refined into three touch points:

- **Cycle 1.1 (schema):** adds `organisations.pdpa_consent_at TIMESTAMP NULL`, `<every-tenant-table>.deleted_at TIMESTAMP NULL` for soft-delete, ADR documenting cascade strategy.
- **Cycle 3.1.5 (new, consent UI):** PDPA notice page + first-login modal, security-tier, opus architect + security-reviewer second pass.
- **Cycle 4.4 (new, data subject rights):** `GET /api/orgs/{id}/export` + `DELETE /api/orgs/{id}` (soft-delete + 30-day grace window).

Defer LHDN e-invoicing (MyInvois) to plan-003 — only triggers on first paid invoice.

### `[BLOCKER]` C9 — `infeasibility_hint` translation layer (folded into C2)

UX #2 + PM #2 both flagged that raw constraint IDs (`["teacher_AHMAD_load_bound"]`) destroy pilot conversion at the failure moment. Resolved by C2's unified schema carrying human-readable strings; concretely the server-side `InfeasibilityExplainer` lives in the .NET worker (Cycle 4.2) and translates structured solver output into BM/EN sentences with deep-links.

### `[ACTION]` C10 — Verifier-banner surfaced to UI

UX #9 raised; architect confirmed zero architectural cost. `verify.py` output bubbles up via the unified failure-mode schema's `verification` field. Cycle 5.1 renders "Verified clear — 0 teacher conflicts, 0 class conflicts, all curriculum hours met" banner. Trust-load-bearing for pilot conversion.

### `[ACTION]` C11 — Phase 7 Pilot launch readiness

PM #1 raised; architect supports. Plan-001's gate cannot be `docker compose up returns 200` — it must be "first pilot booked + onboarding script written + support model defined." Phase 7 (≤ 4h, non-TDD, owned by PM + uiux-expert) — see amendments below.

### `[ACTION]` C12 — Backup + monitoring (Cycle 6.2)

PM #9 raised; architect supports. Single-Hetzner-instance loses data on instance failure. New Cycle 6.2 (sonnet, devops-engineer): Supabase daily snapshot policy verified, Uptime-Robot pinging `/health`, Sentry free-tier error tracking, weekly restore-from-snapshot drill documented.

### `[ACTION]` C13 — Onboarding trust page (Cycle 3.0a)

UX #5 raised; architect endorsed. Pre-Cycle-3.1 static-content page (`/onboarding`) covering data residency (Hetzner SG), data usage, export affordance, shutdown grace window. Surfaced after first login, before org-create form. Also drives ADR `docs/decisions/0002-data-residency-sg.md`.

### `[ACTION]` C14 — Mobile-first result view (Cycle 5.1 spec tightening)

UX #6 raised; architect endorsed (minus the share-URL pattern, which carries PDPA + signed-URL infrastructure too heavy for plan-001 — deferred to plan-002). Cycle 5.1 architect verdict requires a 390px viewport test as primary acceptance criterion, not a desktop-grid afterthought.

### `[ACTION]` C15 — Alpha-tier schema column

Architect proposal; PM agreed implicitly. Cycle 1.1 adds `organisations.plan_tier TEXT DEFAULT 'alpha'` + `organisations.alpha_started_at TIMESTAMP DEFAULT now()`. No paywall code in plan-001 — just the data shape so plan-002 monetisation doesn't re-touch Cycle 1.1.

### `[ACTION]` C16 — Hangfire dashboard auth (Cycle 6.1 refinement)

PM #Q2 asked; architect proposed `IDashboardAuthorizationFilter` checking `profiles.is_internal_support` + Caddy basic-auth + IP allowlist. PM accepted shape. Adds one column to `profiles` in Cycle 1.1; wired in Cycle 6.1 REFACTOR.

### `[ACTION]` C17 — Solver multi-tenant isolation test

Architect #5 raised. Statelessness is asserted in research-report but never tested. New test in Cycle 2.2: back-to-back POSTs with different org payloads; assert no ID from request A appears in response B. Cheap; protects a load-bearing claim.

### `[ACTION]` C18 — Verifier-itself tests

Architect #7 raised. Verifier currently audited by eyeball. New tests in Cycle 2.2 RED: `verifier_accepts_known_good_fixture` + `verifier_rejects_known_bad_<H>_fixture` for each of 11 hard constraints (12 tests, ~1h fixture authoring).

### `[ACTION]` C19 — `period_allocation_templates` RLS policy

Architect #4 raised. Global reference table needs explicit `FOR SELECT TO authenticated USING (true)` RLS policy or it returns zero rows under Supabase default-deny. Cycle 1.1 RED asserts.

### `[ACTION]` C20 — Hangfire schema isolation

Architect #6 raised. `UsePostgreSqlStorage(o => o.SchemaName = "hangfire")` in Cycle 4.2; `CREATE SCHEMA IF NOT EXISTS hangfire` in Cycle 1.1.

### `[ACTION]` C21 — Honesty-boundary regression test

Architect #11 raised. Cheap CI grep over compiled bundle for forbidden phrases (`"AI generates"`, `"Gemini schedules"` etc.). Fold into Cycle 5.1 or standalone CI step. ~5 min CI time.

### `[ACTION]` C22 — Alpha-exit criteria added to plan-001

PM #6 raised; architect supports the schema piece (C15). Plan-001 §"Open questions" gains an §"Alpha exit criteria" with PM's three-pilot graduation gate, MOU template note, pricing-data-capture mechanism.

### `[ACTION]` C23 — Cross-language smoke test cycle (Cycle 2.5)

Architect #9 raised; folds into C4. New Cycle 2.5 or 2.4 REFACTOR: integration test spinning up solver via Testcontainers, POSTing a C# DTO, asserting 200 + valid `SolveResponse`. Catches contract drift before Phase 4.

### `[PRAISE]` C24 — Stack discipline + verifier pattern + honesty boundary + security-tier flagging

All three reviewers independently praised:

- **Stack mirrors ballot-counter conventions** (PM #12) — team-velocity dividend is real.
- **Verifier-over-solver pattern** (PM #11, UX #9, architect #12) — exemplary defensive engineering; trust-load-bearing.
- **Honesty boundary** (PM #7, UX #8, architect #12) — competitive moat if marketed; needs copy-deck spec (UX #8) but core discipline is right.
- **Security-tier flagging on Cycles 1.1, 3.1, 4.1** (architect #12) — correctly applied.
- **Architect-gate field on every cycle** (architect #12) — no STOP risk; bounded architect cost via "deferred to Cycle X.Y" pattern.

Keep all of the above; market the verifier more aggressively in pilot conversations.

---

## Disagreements

Items where the three reviewers landed differently. Listed with each position briefly.

### D1 — i18n scaffolding in Cycle 3.1

- **UX position (Finding #3):** Add next-intl scaffolding at Cycle 3.1 with English-only string table. BM ships in plan-002. Reason: retrofit cost is quadratic across screens.
- **Architect position:** Conditional on PM commitment. ~6-8h cost across Phase 3 + 5 (UX understated as ~2h). Worth it only if PM commits to BM as plan-002 deliverable before paid pilots.
- **PM position:** Not explicitly stated as of round 3 close. Defaulting to NO commitment.

**Resolution recommended to team-lead:** ASK PM directly for the BM commitment. If yes → adopt UX's amendment; if no → defer entirely (do not half-ship a scaffold). Binary decision; flag in plan-001 §"Open questions" as #7.

### D2 — Teacher unavailability UI in plan-001

- **PM position (Finding #4):** "Plan-001 is demoware without it" — top-3 incumbent pain point.
- **Architect position:** CP-SAT *model* supports it from Cycle 2.2 (H7 in timetable-csp.md). Data shape is one schema column. Calendar UI is the missing piece; capture demand signal from pilots before investing.
- **UX position:** Not directly addressed, but UX #4 (cognitive load) implies any added UI surface needs research backing.

**Resolution recommended:** Adopt architect's stance — ship API + schema support in plan-001, defer calendar UI to plan-002 unless Discovery (C1) surfaces unavailability as a top-3 setup pain. Discovery output gates this.

### D3 — Share-via-WhatsApp public read-only URL

- **UX position (Finding #6):** Headmaster reviews on phone; signed share URL is the conversion feature for "AI scheduler → thing the GPK Kurikulum sends to colleagues."
- **Architect position:** Defer to plan-002. Signed URLs are security-tier work (signature verification, rate-limit, revoke-on-demand, PDPA exposure of teacher names in URL response). The mobile grid view itself (390px) ships in plan-001; the share URL doesn't.
- **PM position:** Not raised.

**Resolution recommended:** Architect's stance. Mobile-first grid view in Cycle 5.1 (C14); share URL deferred to plan-002 with a clear security-tier sub-cycle.

### D4 — Save-and-resume implementation (server-side draft vs localStorage)

- **PM position (Finding #8):** Either (a) server-side draft table OR (b) localStorage backed form state — equivalent.
- **Architect position:** Not equivalent. Our user (Cikgu Besar, multiple devices, browser-killable by macOS) needs (a). localStorage = device-binding = demoware-feel safety.
- **UX position (Finding #4):** Echoes need but does not specify mechanism.

**Resolution recommended:** Architect's stance. Cycle 3.2 architect verdict locks server-side draft table. Adds ~1 cycle of scope but covers the device-switch case that defines our wedge over .exe incumbents.

### D5 — Lock-this-cell feature scope (plan-001 vs plan-002)

- **UX position (Finding #7):** Move minimal lock-this-cell + diff view into plan-001 because non-deterministic re-runs need a pin mechanism.
- **Architect position:** Agreed; architecturally clean via CP-SAT assumptions (~2–3h spread over 3 cycles). Promote to plan-001 amendment.
- **PM position:** Not raised.

**Resolution recommended:** Adopt — C7 above is the joint position. PM should weigh in on whether the 2–3h is acceptable scope creep; default ACCEPT given the iteration UX it enables.

---

## DigitalOcean vs Hetzner — joint recommendation

**Hetzner CPX31 SG.** Unanimous across architect, PM, UX.

| Lens | Argument |
|---|---|
| **Cost** (PM) | DO `s-4vcpu-8gb` ≈ $48/mo vs Hetzner CPX31 ≈ €12/mo (~4× cost). At RM10/class pricing, that's 16% of marginal cost on a 30-class school's annual spend — 1.5 months extra runway/year at 100 schools. |
| **CPU/core** (architect) | Hetzner CPX31 (AMD Epyc shared cores) marginally outperforms DO equivalent on CPU-bound CP-SAT workloads per Phoronix-class benchmarks. Marginal Hetzner win where it matters most. |
| **Latency** (UX) | SG→KL ≤ 25ms RTT on both; TLS handshake dominates page load; solver round-trip is 1-20 min anyway — network jitter invisible. |
| **Currency** (PM) | EUR/MYR less volatile than USD/MYR over the last 24 months. Marginal Hetzner win. |
| **Bandwidth** | Hetzner CPX31 = 20 TB/mo included; DO = 5 TB. Both vastly over-provisioned for our workload (PDFs <500KB). |
| **Managed Postgres** | DO has it; Hetzner doesn't. Neutral — Supabase covers DB. |
| **Operational polish** | DO nicer dashboards; we're an SSH-and-Caddy shop. Not load-bearing. |

**Revisit at:** 50+ paying schools, or if MYR/EUR weakens >15%, or if CDN-edge SSE for solver streaming becomes load-bearing. For plan-001 and the first 1-2 years of operation: Hetzner.

---

## Recommended plan-001 amendments

Concrete cycle/section/text changes for the team lead to make. Ordered by where they land in the plan file.

### A1 — Insert new Phase 0.5 Discovery before Phase 1

Add after §"Phase 0 — Repo scaffold":

```markdown
## Phase 0.5 — Discovery (≤ 8 h)

**Gate:** real constraint shape locked before Cycle 2.2 architect-gate; pilot candidate list ≥ 3.

**Agent:** `pm` + `ux-researcher` | **No TDD cycles.**

Steps:
1. Recruit 3 pilot-candidate schools (1 small primary, 1 typical primary, 1 secondary) via warm intro or PPD contact.
2. 30-min admin interview each (mostly WhatsApp voice). Show me your current timetable + constraint list.
3. Anonymise and commit to `docs/fixtures/<school>-<id>.json` (gitignored per CLAUDE.md §"Data rules").
4. Write `docs/research/constraint-taxonomy-v2.md` augmenting research §3 with observed edge cases (KAFA sessions, mixed-stream, co-curricular blocks, part-time teachers).
5. Output: 5 admin interviews + 1 school-visit field-note (optional, time-permitting) + taxonomy doc.

**Gates Phase 2.2 (CP-SAT hard constraints):** Cycle 2.2 architect verdict references the taxonomy doc; constraint shapes not in v2 taxonomy are deferred to plan-002.

**Gates Phase 3 (wizard UX):** Cycle 3.3 + 3.4 architect verdicts reference interview observations on matrix interaction patterns.
```

### A2 — Insert new Phase 7 Pilot launch readiness after Phase 6

Add at end of plan, before §"Open questions":

```markdown
## Phase 7 — Pilot launch readiness (≤ 4 h)

**Gate:** first pilot school onboarded; success criteria written; support channel live.

**Agent:** `pm` + `uiux-expert` | **No TDD cycles.**

Steps:
1. Pilot brief doc: 3 named schools from Phase 0.5 list, MOU template ("free for 90 days; pricing discussed thereafter").
2. Onboarding runbook: 30-min screen-share script; success criteria "admin completes setup unaided in ≤ 45 min".
3. Support model: WhatsApp/email channel, alpha response-time commitment, P0/P1/deferred classification.
4. Success metrics per pilot: (i) admin completed setup unaided, (ii) admin considers solver result usable without intervention, (iii) admin says "yes I would pay X" at exit interview.
5. Light analytics (PostHog or Plausible, Singapore region, free tier): events `setup_step_complete`, `job_submitted`, `job_status_<status>`, `pdf_downloaded`, `hint_clicked`.
6. Landing-page copy framework: "Battle-tested solver — never hallucinates teachers" (positive); "AI helps you describe rules" (LLM auxiliary). Demo video of verifier confirming results.

**Gates `[BLOCKER]` C11; depends on C12 (Cycle 6.2 deployed first).**
```

### A3 — Cycle 1.1 schema additions

Append to Cycle 1.1 RED:

```sql
-- C3: payload snapshot
SELECT has_column('generation_jobs', 'input_payload');
SELECT col_type_is('generation_jobs', 'input_payload', 'jsonb');
SELECT col_not_null('generation_jobs', 'input_payload');

-- C6: matrix interaction model
SELECT has_column('period_allocations', 'override_source');
SELECT col_has_check('period_allocations', 'override_source'); -- {'template','user','bulk_fill'}

-- C7: cell locking
SELECT has_column('timetable_slots', 'locked_by_user');
SELECT col_default_is('timetable_slots', 'locked_by_user', 'false');

-- C8: PDPA posture
SELECT has_column('organisations', 'pdpa_consent_at');
SELECT col_is_null('organisations', 'pdpa_consent_at'); -- nullable: NULL = not yet consented
SELECT has_column('organisations', 'deleted_at');
SELECT has_column('teachers', 'deleted_at');
SELECT has_column('classes', 'deleted_at');
-- … one per tenant table

-- C15: alpha tier
SELECT has_column('organisations', 'plan_tier');
SELECT col_default_is('organisations', 'plan_tier', 'alpha');
SELECT has_column('organisations', 'alpha_started_at');

-- C16: support role
SELECT has_column('profiles', 'is_internal_support');
SELECT col_default_is('profiles', 'is_internal_support', 'false');

-- C19: global templates RLS
SELECT policies_are('public', 'period_allocation_templates', ARRAY['allocation_templates_read_all']);

-- C20: hangfire schema isolation (precondition for Cycle 4.2)
-- GREEN: CREATE SCHEMA IF NOT EXISTS hangfire;
```

Append to Cycle 1.1 REFACTOR: ADR `docs/decisions/0003-soft-delete-cascade-strategy.md` documenting cascade choices.

### A4 — Cycle 2.1 architect lock additions

Append to Cycle 2.1 §"Architect locks (must appear in cycle notes)":

- **C2:** Unified failure-mode schema as defined in joint verdict §C2.
- **C4:** OpenAPI generation strategy — generator-driven (FastAPI `/openapi.json` committed; `Refitter` or `NSwag` for .NET client). Alternative (hand-mirror) recorded + rejected with reason.

### A5 — Cycle 2.2 architect lock additions

Append to Cycle 2.2 §"Architect locks":

- **C5:** Production `num_search_workers = 4`; test `num_search_workers = 1`. Determinism guarantee = "feasibility + bounded objective gap", NOT bit-identical placements.
- **C7:** Solver accepts `locked_assignments: [...]` payload; converts to CP-SAT assumptions; assumption violations surface via the structured infeasibility hint path.
- **C9:** Structured infeasibility output (constraint type + entity refs + suggested-relaxation range); human-readable strings produced by `.NET InfeasibilityExplainer` in Cycle 4.2.
- **C17:** Multi-tenant isolation — no module-level state, no caches keyed by anything not in the request payload.

Append to Cycle 2.2 RED:

```python
def test_solver_isolation_between_back_to_back_requests(): ...  # C17
def test_solver_run_is_deterministic_with_single_worker_and_seed(): ...  # C5
def test_solver_accepts_locked_assignments_and_includes_in_result(): ...  # C7
def test_solver_returns_infeasible_when_locked_assignment_conflicts(): ...  # C7
def test_verifier_accepts_known_good_fixture(): ...  # C18
# + 11 more: test_verifier_rejects_known_bad_H{1..11}_fixture
```

### A6 — Insert Cycle 2.5 — Cross-language contract smoke (or fold into 2.4 REFACTOR)

```markdown
### CYCLE 2.5 — Cross-language contract smoke (≤ 1 h)

**Primary:** `dotnet-expert` + `python-expert` | **Architecture review:** deferred to Cycle 2.1.

Scope: integration test in `apps/api/tests/Integration/SolverContractTests.cs` spinning up solver via Testcontainers, POSTing a hand-built C# DTO mirroring `tiny-school.json`, asserting 200 + valid `SolveResponse` + verifier passes. Catches Pydantic ↔ .NET DTO drift the moment it appears.

RED (`haiku` - `dotnet-expert`):
```csharp
[Fact] async Task SolverContract_AcceptsCSharpDto_AndReturnsValidResponse() { /* … */ }
[Fact] async Task SolverContract_ReturnsStructuredInfeasibility_OnOverbookedPayload() { /* … */ }
```

GREEN (`sonnet` - `dotnet-expert`): minimal DTO mirror; Testcontainers spins solver image.

REVIEW + REFACTOR per usual.
```

### A7 — Insert Cycle 3.0a — Onboarding trust page

Place between Phase 2 close and Cycle 3.1:

```markdown
### CYCLE 3.0a — Onboarding trust page (≤ 1.5 h)

**Primary:** `react-expert` + `uiux-expert` | **Architecture review:** none — static-content page; no architectural surface beyond schema locked in 1.1.

Scope: `/onboarding` static page surfaced after first login, before `/setup/org` form. Covers data residency (Hetzner SG + Supabase Singapore), data usage (only solve your timetable), export affordance (link to per-page export buttons), shutdown grace window (30-day Supabase backup before purge).

RED (`haiku` - `react-expert`):
```tsx
test('first-login user lands on /onboarding before /setup/org', async () => { /* … */ });
test('onboarding page displays all four trust commitments', async () => { /* … */ });
test('user must click "I understand" before proceeding to org create', async () => { /* … */ });
```

REVIEW: copy reviewed by uiux-expert + technical-writer; no Lorem ipsum; aria-labels.

**ADR:** `docs/decisions/0002-data-residency-sg.md` filed in GREEN.
```

### A8 — Insert Cycle 3.1.5 — PDPA consent UI

Place between Cycle 3.1 and Cycle 3.2:

```markdown
### CYCLE 3.1.5 — PDPA notice + consent capture (≤ 2 h)

**Primary:** `react-expert` + `security-reviewer` | **Architecture review:** required (opus, `software-architect` — PDPA Section 7 + Section 17 obligations).

Scope: PDPA notice page accessible from setup wizard footer; first-login modal blocks `/setup/org` until user clicks "I consent"; writes `organisations.pdpa_consent_at = now()`. DPA template (one page, plain BM) downloadable for pilot schools.

RED:
```tsx
test('first-login user sees PDPA modal before any data entry', async () => { /* … */ });
test('consent click writes organisations.pdpa_consent_at timestamp', async () => { /* … */ });
test('declining consent redirects to /login with explanation', async () => { /* … */ });
test('DPA download link returns PDF with correct school placeholder', async () => { /* … */ });
```

**Security-tier gate:** `security-reviewer` second pass mandatory.
```

### A9 — Cycle 3.3 architect verdict + spec additions

Amend Cycle 3.3 §"Architecture review" line:

```
**Architecture review:** required (opus, `uiux-expert` — matrix interaction model locks affordance shape; THREE explicit states: pristine / overridden / manual; bulk-fill is inline right-click, NOT modal).
```

Append to Cycle 3.3 §"Scope":

> Three interaction states must be visually distinct: (1) pristine — template-derived, no overrides; (2) overridden — visually distinguishes which cells were edited vs which remain template-derived; (3) manual — user has opted out of template. State per row tracked via `period_allocations.override_source` column.
>
> Per-row validation feedback: persistent live-counter at end-of-row showing `sum(periods_per_week) / capacity` — not a transient colour state. Cikgu Besar with mild presbyopia must see the count.

Append to Cycle 3.3 RED:

```tsx
test('row marked overridden when user edits any cell after template apply', async () => { /* … */ });
test('right-click row offers inline "apply Std 4 template" without modal', async () => { /* … */ });
test('row live-counter shows current/capacity with red text on overflow', async () => { /* … */ });
```

### A10 — Insert Cycle 4.4 — Data subject rights endpoints

Place after Cycle 4.3:

```markdown
### CYCLE 4.4 — Data subject rights endpoints (≤ 3 h)

**Primary:** `dotnet-expert` + `security-reviewer` | **Architecture review:** required (opus, `software-architect` — PDPA Section 17 obligations + soft-delete grace window).

Scope: `GET /api/orgs/{id}/export` returns ZIP containing all org-scoped data as JSON + CSV (teachers, subjects, classes, period_allocations, time_grids, generation_jobs, timetable_slots). `DELETE /api/orgs/{id}` performs soft-delete via `deleted_at` timestamp; 30-day grace before Supabase cron purges. RLS scope enforced on both.

RED:
```csharp
[Fact] async Task GetExport_ReturnsZipWithAllOrgScopedData() { /* … */ }
[Fact] async Task GetExport_CrossOrgRequest_Returns404() { /* RLS scope */ }
[Fact] async Task DeleteOrg_SoftDeletes_SetsDeletedAt() { /* … */ }
[Fact] async Task DeleteOrg_AfterSoftDelete_Returns410GoneOnRead() { /* … */ }
[Fact] async Task DeleteOrg_DuringGraceWindow_CanBeRestored() { /* admin tool only */ }
```

**Security-tier gate:** `security-reviewer` second pass mandatory.
```

### A11 — Cycle 4.2 amendments

Append to Cycle 4.2 §"Architect locks":

- **C9 + C2:** `.NET InfeasibilityExplainer` service translates structured solver hints into BM/EN sentences with deep-links. Lives in `apps/api/Services/InfeasibilityExplainer.cs`; loaded with a localised string table.
- **C20:** Hangfire configured with `o.SchemaName = "hangfire"`; schema pre-created by Cycle 1.1 migration.
- **Solver-side time limit:** request includes `max_time_in_seconds = 1080` (18 min); .NET HttpClient timeout = 20 min; partial-result path is solver-self-aborts, NOT HTTP-aborts.

Replace Cycle 4.2 RED with split tests (architect Finding #10 resolution):

```csharp
[Fact] async Task Worker_HappyPath_PersistsSlotsAndMarksDone() { … }
[Fact] async Task Worker_SolverReturnsPartial_PersistsPartialSlotsAndMarksPartial() { … }
[Fact] async Task Worker_SolverReturnsInfeasible_PersistsStructuredHintsAndMarksInfeasible() { … }
[Fact] async Task Worker_SolverHangsPastHttpDeadline_MarksTimeoutNoSlotsWritten() { … }
[Fact] async Task Worker_SolverCrash_RetryOnceThenMarksFailed() { … }
[Fact] async Task Worker_AllSlotsTransactional_NoPartialWriteOnDbError() { … }
[Fact] async Task Worker_VerifierFails_MarksFailed_DoesNotSurfaceVerifierFailureToUser() { … }  // C10 paranoid corner
[Fact] async Task Worker_LockedAssignmentsHonoured_OrSurfaceConflictHint() { … }  // C7
```

### A12 — Cycle 5.1 split + spec tightening

Split Cycle 5.1 into 5.1a + 5.1b:

```markdown
### CYCLE 5.1a — Timetable grid view UI + verifier banner + mobile-first (≤ 3 h)

**Primary:** `react-expert` | **Architecture review:** required (opus, `uiux-expert` — mobile-first 390px viewport is primary acceptance criterion; verifier-banner copy).

Scope: per-class grid view; class selector; verifier-banner ("Verified clear — 0 teacher conflicts, 0 class conflicts"); 390px viewport tested as PRIMARY layout; lock-this-cell right-click affordance; legend; print stylesheet for `Cmd+P`.

RED:
```tsx
test('done job renders verified-banner with hard-constraint counts', async () => { /* C10 */ });
test('mobile 390px viewport renders single-day grid; horizontal-scroll between days', async () => { /* C14 */ });
test('right-click cell offers lock affordance', async () => { /* C7 */ });
test('locked cells visually distinguished from solver-placed cells', async () => { /* C7 */ });
test('Re-run with locks button submits new job with locked_assignments', async () => { /* C7 */ });
test('compiled bundle contains no forbidden honesty-boundary phrases', async () => { /* C21 */ });
```

### CYCLE 5.1b — Failure-mode recovery UX (≤ 3 h)

**Primary:** `react-expert` + `uiux-expert` | **Architecture review:** required (opus, `uiux-expert` — failure-mode UX is product's truth-telling moment; relaxation flow shape locked here).

Scope: distinct render paths for `partial | timeout | failed | infeasible`. Each `recovery_hint` rendered as: (a) human_message_bm or human_message_en (i18n-aware if C-D1 lands), (b) deep-link to editing page with offending field pre-focused, (c) "Apply suggested relaxation" affordance that opens edit-in-modal + re-submits.

RED:
```tsx
test('infeasible job renders structured recovery hints with deep-links', async () => { /* C2 + C9 */ });
test('partial job renders best-so-far slots + unplaced-cells list', async () => { /* C2 */ });
test('timeout job offers Retry-with-extended-time affordance', async () => { /* C2 */ });
test('failed job shows machine error_code; never user stack traces', async () => { /* C2 */ });
test('clicking recovery hint deep-link focuses offending field on edit page', async () => { /* C9 */ });
test('Apply suggested relaxation re-submits with the relaxation patched in', async () => { /* C7 + C9 */ });
```
```

### A13 — Insert Cycle 6.2 — Backup + monitoring

Place after Cycle 6.1:

```markdown
### CYCLE 6.2 — Backup + monitoring + restore drill (≤ 2 h)

**Primary:** `devops-engineer` | **Architecture review:** required (sonnet, `devops-engineer` lead — DR posture; restore drill documented + tested once).

Scope: Supabase native daily snapshot confirmed; Uptime-Robot SG pinging `/api/health` + `/_solver/health` at 1-min intervals; Sentry free-tier (or self-hosted GlitchTip) error tracking wired into .NET + Python + Next.js; weekly restore-from-snapshot drill documented in `infra/restore-runbook.md` + executed once before Phase 7 sign-off.

RED:
```bash
test_snapshot_exists() { … }
test_health_pings_configured() { … }
test_sentry_dsn_set_in_all_three_services() { … }
test_restore_runbook_executed_at_least_once() { /* by inspecting deploy-log.md */ }
```

GREEN: configuration + initial drill execution.

REVIEW: drill artefacts committed; no secrets in committed configs.
```

### A14 — Cycle 6.1 amendments

Append to Cycle 6.1 §"Scope":

> Hangfire dashboard auth: `IDashboardAuthorizationFilter` checks `profiles.is_internal_support = true` claim from JWT; Caddy basic-auth as second layer; optional IP allowlist via Caddy.

Append to Cycle 6.1 REFACTOR:

> Wire `IDashboardAuthorizationFilter` (C16); document basic-auth credentials in `infra/secrets-runbook.md` (gitignored).

### A15 — Open questions updates

Replace plan-001 §"Open questions" with:

```markdown
## Open questions

To resolve **before** the dependent cycle starts:

1. ~~Cycle 1.1 — parallel-slot encoding.~~ **Resolved by C2:** single `timetable_slots` row pair linked by `parallel_partner_id`.
2. **Cycle 2.2 — variable encoding.** Boolean `assigned[c,d,p,sub,t]` vs integer `subject[c,d,p] + teacher[c,d,p]`. Architect locks during cycle; default recommendation boolean for AllDifferent ergonomics.
3. **Cycle 2.4 — CI runner CPU class.** Resolution: PR CI uses `CI_TIME_MULTIPLIER=2.0` relaxed caps; nightly job on self-hosted Hetzner runner enforces production caps. Open question: who provisions the nightly runner? Defaults to architect at deploy time.
4. ~~Cycle 4.2 — solver-side time limit.~~ **Resolved by A11:** 18-min solver-side cap; 20-min HTTP cap; partial-result is solver self-abort.
5. **Cycle 5.2 — QuestPDF community-licence revenue gate.** Free below RM 1M annual revenue; plan-002 monetisation must re-check before paid-tier launch.
6. **Cycle 6.1 — pilot domain.** `susun.tech` available? Or sub-domain under `rintis.tech`? Decide before deploy.
7. **NEW — i18n scaffolding commitment (D1).** Does PM commit to BM as plan-002 deliverable before paid pilots? If yes → next-intl scaffolding lands in Cycle 3.1; if no → defer all i18n to plan-002. Binary decision required before Cycle 3.1 RED.

## Alpha exit criteria (NEW)

After **N ≥ 3** pilot schools have:
- Completed Phase 0.5 setup unaided (≤ 45 min);
- Submitted ≥ 2 successful generation cycles;
- Provided exit-interview signal on (i) usability, (ii) WTP, (iii) per-result-vs-annual preference, (iv) cancel triggers;

…alpha closes. Plan-002 monetisation cycles (Billplz, paywall, refund-on-infeasible) activate. MOU signed with each pilot upfront: "free for 90 days; pricing discussed thereafter."

Pricing-data-capture: PostHog events tagged with `plan_tier='alpha'` per organisation; exit interviews recorded (with consent) and transcribed in `docs/research/exit-interviews/`.
```

### A16 — Add reviewer mention in §"TDD cycle format"

Append to plan-001 §"Agent roles":

```markdown
| `pm` | Discovery interviews; pilot acquisition; alpha-exit criteria steward |
| `ux-researcher` | Discovery interviews; matrix-interaction-model architect-co-lead on Cycle 3.3 |
```

### A17 — File ADRs as part of corresponding cycles

- `docs/decisions/0001-pdf-no-encryption.md` (already in plan, Cycle 5.2)
- `docs/decisions/0002-data-residency-sg.md` (NEW — Cycle 3.0a)
- `docs/decisions/0003-soft-delete-cascade-strategy.md` (NEW — Cycle 1.1)
- `docs/decisions/0004-three-runtime-stack.md` (NEW — captures the Next.js + .NET + Python decision and why we're not collapsing; architect commits this in Phase 0)
- `docs/decisions/0005-openapi-driven-contract.md` (NEW — Cycle 2.1)

---

## Summary table — net scope impact

| Amendment | Phase | Added cycles | Hours added |
|---|---|---|---|
| A1 — Phase 0.5 Discovery | new | 0 (no TDD) | 8 |
| A2 — Phase 7 Pilot launch | new | 0 (no TDD) | 4 |
| A3 — Cycle 1.1 schema additions | 1 | 0 (expansion) | +1.5 |
| A4 — Cycle 2.1 architect locks | 2 | 0 (expansion) | +0.5 |
| A5 — Cycle 2.2 lock + new tests | 2 | 0 (expansion) | +2 |
| A6 — Cycle 2.5 cross-lang smoke | 2 | 1 new | 1 |
| A7 — Cycle 3.0a onboarding | 3 | 1 new | 1.5 |
| A8 — Cycle 3.1.5 PDPA consent | 3 | 1 new | 2 |
| A9 — Cycle 3.3 spec tightening | 3 | 0 (expansion) | +1 |
| A10 — Cycle 4.4 data rights | 4 | 1 new | 3 |
| A11 — Cycle 4.2 amendments | 4 | 0 (expansion) | +1 |
| A12 — Cycle 5.1 split into a + b | 5 | +1 (split) | +2 |
| A13 — Cycle 6.2 backup + monitoring | 6 | 1 new | 2 |
| A14 — Cycle 6.1 amendments | 6 | 0 (expansion) | +0.5 |
| A15 — Open questions + alpha-exit | doc | — | 0.25 |
| A16 — Agent roles | doc | — | 0.1 |
| A17 — ADRs (4 new) | various | — | 1 |
| **TOTAL** | | **+6 cycles + 2 phases** | **~31 h** |

Original plan: ~26 h (17 cycles + Phase 0). New total: ~57 h. **Roughly 2x.** Worth it: each amendment closes a `[BLOCKER]` that would otherwise surface mid-Phase-4 at much higher cost.

---

## What the team-lead does next

1. Decide on **D1 (i18n / BM commitment)** — binary, blocks Cycle 3.1.
2. Decide on **D2 (teacher unavailability UI in plan-001 vs plan-002)** — default ARCHITECT (data-shape only, UI deferred).
3. Decide on **D3 (share-via-WhatsApp URL)** — default ARCHITECT (defer to plan-002).
4. Decide on **D4 (server-side draft vs localStorage)** — default ARCHITECT (server-side draft table).
5. Decide on **D5 (lock-this-cell scope)** — default JOINT (adopt; ~3h spread cost).
6. Once D1–D5 resolved, apply amendments A1–A17 to `docs/plan-001.md` (or fork as `plan-001-v2.md` if user prefers an audit trail).
7. Re-sequence `docs/progress.md` to include Phase 0.5 + Phase 7 + new cycles.
8. Update `wiki/projects/susun-jadual.md` cycle table.
9. Optionally ingest this verdict into wiki as `wiki/projects/susun-jadual-roundtable-2026-05.md`.

---

## Sign-off

- **Architect (Marcus):** consensus items C1–C24 stand; disagreements D1–D5 resolved per recommendations above.
- **PM (Alex):** consensus items C1–C24 stand pending round-3 confirmations on D1, A14, A15; defaults applied where silent at write-time.
- **UX (—):** consensus items C1–C24 stand; round-3 closing confirmation received (task #10 completed).

Compiled by Marcus (architect), 2026-05-19.
