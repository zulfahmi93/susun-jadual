# Software Architect POV — Susun Jadual plan-001

> Reviewer: Marcus (Software Architect). Pass 1, 2026-05-19. Caveman mode OFF for this document.

## Summary

Plan-001 is structurally sound: three-runtime stack is defensible, cycle ordering proves the deterministic core before UI, security-tier flags land on the right cycles (1.1, 3.1, 4.1), and the verifier pattern is good paranoia. The architect-gate field is consistently applied (good — no STOP risk per cycle-orchestration §"Architect gate"). However, several load-bearing details are silently missing from the cycle specs, and one or two `[BLOCKER]`-class gaps could derail Phase 4. Findings below in priority order.

---

## Findings

### 1. [BLOCKER] `generation_jobs` lacks a payload snapshot column — reproducibility broken

**Claim.** Cycle 1.1's schema does not include `generation_jobs.input_payload` (jsonb) or any snapshot mechanism. Cycle 4.2 worker re-reads teachers/subjects/classes/etc from current DB rows at solve-time. If a user edits a teacher between submit (`POST /jobs`) and worker pickup (could be seconds later, could be minutes if queue depth grows), the result is non-reproducible — the user sees output that no longer matches the inputs they "submitted".

**Reasoning.** This is the classic "what was the input at the time of the job?" question. Without a snapshot, audit trails are broken (admin: "why did the Jan generation place Cikgu Aminah in P3? I never said she was qualified for Sains" — turns out she was, when the job ran, but then someone removed Sains from her qualified set), and re-running the same job ID against new code produces drift. For a school timetable that's binding for 6 months, this matters.

**Remediation.** Amend Cycle 1.1 RED with:
```sql
SELECT has_column('generation_jobs', 'input_payload');
SELECT col_type_is('generation_jobs', 'input_payload', 'jsonb');
SELECT col_not_null('generation_jobs', 'input_payload');
```
Amend Cycle 4.1 GREEN: `JobsService.MaterialisePayload` writes the materialised JSON into `generation_jobs.input_payload` at insert time; worker reads from `input_payload` not from live tables. Add a Cycle 4.1 RED case: `PostJob_FreezesPayload_NotAffectedByLaterEdits()`.

---

### 2. [BLOCKER] No cross-language API contract artifact — Pydantic ↔ .NET DTO drift risk

**Claim.** Cycle 2.1 locks the FastAPI `SolveRequest` / `SolveResponse` in Pydantic. Cycle 4.2 has the .NET `ISolverClient` posting to `/solve`. The plan has no mechanism to keep these two type definitions in lockstep. A field rename in Cycle 2.3 (e.g. adding `soft_constraint_weights.consecutive_periods_threshold`) without coordinated .NET-side updates becomes a runtime 422 days later.

**Reasoning.** This is exactly the "API contract-first discipline" failure mode that compounds. The plan-001 §"TDD cycle format" notes "the implementer in GREEN cannot author untested branches" — fair — but it doesn't address the cross-service contract surface. Three options ranked by cost:
  - (a) Export OpenAPI from FastAPI; generate .NET client via `Refitter` or `NSwag` at build time. ~2h setup; one source of truth.
  - (b) Hand-mirror Pydantic ↔ C# records; add a cross-validation test that POSTs a serialised .NET DTO to FastAPI and asserts 200. ~30min setup, manual maintenance.
  - (c) Status quo — drift discovered at integration time.

**Remediation.** Add a sub-cycle (Cycle 2.1.1 or fold into 2.1 REFACTOR) that ships OpenAPI generation: FastAPI's `/openapi.json` is committed to repo (or generated at build); .NET adds an integration test (`SolverContract_MatchesPublishedOpenAPI`). Lock the architect verdict on which approach (a/b) in Cycle 2.1 §"Architect locks". If (a) chosen, add `services/solver/scripts/dump-openapi.py` to the GREEN scope.

---

### 3. [BLOCKER] Solver determinism not actually locked — `num_search_workers` unspecified

**Claim.** Cycle 2.2 REVIEW says "deterministic mode for tests (`solver.parameters.random_seed = 1`)". CP-SAT's documented behaviour is that multi-threaded search is *non-deterministic* even with a fixed random seed unless `num_search_workers=1` (single-worker). The benchmark tests in Cycle 2.4 will be flaky on CI runners with variable core counts.

**Reasoning.** CP-SAT runs multiple search strategies in parallel by default (LNS + portfolio); the order in which workers report improvements is non-deterministic. `random_seed` only seeds the within-worker random choices. For unit tests asserting `objective_value == 17`, this matters. For unit tests asserting `objective_value <= 20`, it doesn't — but the plan's RED specs (2.3 `test_solver_prefers_no_pe_last_period_when_possible`) assert exact counts. Flakiness will appear as "passes locally, fails on CI" — the classic time sink.

**Remediation.** Lock in Cycle 2.2 §"Architect locks":
- Unit tests: `num_search_workers=1`, deterministic seed.
- Benchmark tests (Cycle 2.4): production-realistic `num_search_workers=4` (matches CPX31 vCPU count); assertions on time-bound + verifier-pass, NOT exact objective values. Make the contract: benchmarks check feasibility + time-cap, not optimal-value reproducibility.
- Production: `num_search_workers=4` on CPX31.

Cycle 2.2 RED must include `test_solver_run_is_deterministic_with_single_worker_and_seed`.

---

### 4. [RISK] `period_allocation_templates` RLS omitted — global read access not asserted

**Claim.** Cycle 1.1 RED asserts RLS on `teachers`, `classes`, `generation_jobs`. It does NOT assert any policy on `period_allocation_templates` (KSSR/KSSM defaults). Supabase defaults to RLS-on with deny-all when no policy exists. The Cycle 3.3 web wizard ("matrix pre-fills from KSSR template") will return zero rows for every authenticated user.

**Reasoning.** Global reference tables in Supabase need an explicit `FOR SELECT TO authenticated USING (true)` policy. Easy to miss; the failure mode is silent (empty matrix, "why isn't pre-fill working?").

**Remediation.** Amend Cycle 1.1 RED:
```sql
SELECT policies_are('public', 'period_allocation_templates', ARRAY['allocation_templates_read_all']);
```
Cycle 1.1 GREEN: `CREATE POLICY allocation_templates_read_all ON period_allocation_templates FOR SELECT TO authenticated USING (true);`.

---

### 5. [RISK] Solver multi-tenant isolation asserted but not tested

**Claim.** research-report §6 and CLAUDE.md §"Security-sensitive cycles" both claim "the solver service is stateless; receives one full problem JSON per request, returns one result; no cross-request memory." This is the right architecture. But no test in Cycle 2.1 / 2.2 / 2.3 exercises it. If a future GREEN pass introduces a module-level cache (`@functools.lru_cache` on a helper that hashes-by-class-name only — boom, cross-org cache hit) the only catch is code review.

**Reasoning.** Multi-tenant isolation claims need test coverage at the boundary that enforces them. The solver service is a particularly tempting place to add "harmless" caches.

**Remediation.** Add to Cycle 2.2 RED (or fold into 2.4):
```python
def test_solver_isolation_between_back_to_back_requests():
    res_a = client.post("/solve", json=payload_org_a)
    res_b = client.post("/solve", json=payload_org_b)
    # request B's response must not contain any IDs from payload_org_a
    assert not any(slot.teacher_id in payload_org_a.teacher_ids for slot in res_b.json()["slots"])
```
Lock isolation as a `[BLOCKER]`-class category in Cycle 2.2 §"Architect locks": "No module-level state, no caches keyed by anything not in the request, no LRU caches on solver helpers."

---

### 6. [RISK] Hangfire schema isolation on Supabase Postgres unspecified

**Claim.** Cycle 1.1 creates the `public` schema tables. Hangfire (added in Phase 0 NuGet but not configured until 4.2) writes ~10 of its own tables. Plan doesn't specify whether Hangfire goes into a `hangfire` schema or pollutes `public`. Hangfire's default is `HangFire` schema (CamelCase), which is fine on case-sensitive Postgres but worth pinning.

**Reasoning.** Schema separation matters for: (a) backup/restore filtering, (b) RLS — Hangfire tables don't need RLS but if they're in `public` they sit alongside tenant tables, confusing migration tooling, (c) future schema introspection (Supabase Studio shows all `public` tables).

**Remediation.** Amend Cycle 4.2 GREEN to configure Hangfire with `SchemaName = "hangfire"` in `UsePostgreSqlStorage(options => { options.SchemaName = "hangfire"; })`. Add to Cycle 1.1 GREEN: `CREATE SCHEMA IF NOT EXISTS hangfire;` (so the migration is the single owner of schema creation, not Hangfire's bootstrap). Document in cycle notes.

---

### 7. [RISK] Verifier itself untested — single point of trust

**Claim.** The plan correctly mandates an independent `verify.py` (Cycle 2.2). But Cycle 2.2 RED only uses the verifier to check the solver's output. If the verifier has a bug (e.g. forgets to check H6 teacher load bounds), every "passing" cycle is a false negative.

**Reasoning.** The verifier is < 200 lines per research-report §2.5, which makes it eyeball-reviewable — but it's also the load-bearing piece of trust in the entire system. "Audit by eyeball" is not a test. The standard pattern: ship the verifier with two test fixtures:
- `known-good.json` (hand-built, all hard constraints satisfied) → verifier MUST return PASS.
- `known-bad-<H>.json` for each hard constraint H1–H11 (hand-corrupted to violate exactly that constraint) → verifier MUST return FAIL identifying H.

**Remediation.** Amend Cycle 2.2 RED to include `test_verifier_accepts_known_good_fixture` and `test_verifier_rejects_known_bad_<H>_fixture` for each of the 11 hard constraints. That's 12 new tests; ~1h of fixture authoring; locks the verifier as ground truth.

---

### 8. [RISK] Solve-time benchmarks (Cycle 2.4) — CI runner CPU class unresolved

**Claim.** Open question #3 calls this out but doesn't propose a resolution. Cycle 2.4's hard caps (tiny ≤ 5s, small ≤ 30s, typical ≤ 180s) assume CPX31 CPU class. GitHub Actions shared 2-vCPU runners are ~50% the per-core throughput. Cycle 2.4 will flake on PR CI ("solver took 195s on CI, ≤ 180s on Hetzner — is this a regression or just CI?").

**Reasoning.** Two clean resolutions:
- (a) **Self-hosted runner on the Hetzner staging box** (or a sibling CPX21 dedicated to CI). ~€5/mo extra; deterministic timing. Adds devops overhead.
- (b) **CI-relaxed caps + production-strict caps.** PR CI uses `CI_TIME_MULTIPLIER=2.0` to relax (tiny ≤ 10s, typical ≤ 360s). A nightly job on a tagged self-hosted runner enforces production caps. Cheaper; introduces "passes on PR, fails on nightly" — but nightly catches it.

**Remediation.** Resolve open question #3 BEFORE Cycle 2.4 starts. My recommendation: (b) for plan-001 simplicity, with the env-var multiplier wired into the fixture parametrize. If pilot data later shows the solver is borderline on CPX31, escalate to (a).

---

### 9. [RISK] No integration smoke cycle between Phase 2 and Phase 4

**Claim.** Phase 2 ends with a solver that works against committed Python fixtures. Phase 4 (Cycle 4.2) is the first cycle where .NET talks to Python with a real materialised payload from the DB. If the Pydantic schema doesn't match the .NET DTO shape exactly (see Finding #2), the integration breaks at Cycle 4.2 with no diagnostic — could be a serialisation issue, an RLS issue, a Hangfire issue, or a solver issue.

**Reasoning.** End-to-end integration risk is highest at the *first* boundary crossing. Surfacing it earlier (e.g. as a single integration test in Phase 2.x) cuts the debugging blast radius.

**Remediation.** Add **Cycle 2.5 — Cross-language contract smoke** (or fold into 2.4 REFACTOR):
- `apps/api/tests/Integration/SolverContractTests.cs`: spins up the solver via Testcontainers, POSTs a hand-built C# DTO mirroring `tiny-school.json`, asserts 200 + valid `SolveResponse`. Verifier runs.
- This catches contract drift the moment it appears; gives Phase 4 a clean slate.

Cost: 1h. Saves potentially days of triage at Cycle 4.2.

---

### 10. [RISK] No `partial`-vs-`timeout` boundary lock — Cycle 4.2 ambiguous

**Claim.** Cycle 4.2 RED has `Worker_SolverTimesOut_MarksTimeoutAndPreservesPartialIfAvailable`. What does "preserves partial if available" mean concretely? If the .NET HTTP client times out at 20:00 with no response, there's no partial. If the solver returns at 18:00 with `status: partial`, that's a normal 200. The plan conflates two failure modes.

**Reasoning.** Three distinct paths:
- (A) Solver self-aborts at 18 min, returns 200 with `{status: "partial", slots: [...best so far...], objective: 45}`. Worker marks `partial`, persists slots.
- (B) Solver hangs; .NET HTTP client aborts at 20 min. Worker has no response. Marks `timeout`. No slots.
- (C) Solver crashes / 5xx. Worker marks `failed`.

Cycle 4.2's RED needs three distinct tests. The architect verdict on Cycle 4.2 should lock the **solver-side time limit at 18 min** (research-report §2.4 says "20 min ceiling" — this is the API ceiling) so path (A) is the common case, (B) is the rare safety net.

**Remediation.** Resolve open question #4 in Cycle 4.2 architect-gate. Split Cycle 4.2 RED:
- `Worker_SolverReturnsPartial_PersistsPartialSlotsAndMarksPartial`
- `Worker_SolverHangsPastHttpDeadline_MarksTimeoutNoSlotsWritten`
- `Worker_SolverCrash_RetryOnceThenMarksFailed` (already present)

Lock solver `max_time_in_seconds = 1080` (18 min) in the request payload sent from .NET.

---

### 11. [NIT] Honesty-boundary copy not regression-tested

**Claim.** CLAUDE.md §"Honesty boundary" is well-written and reviewer-enforced as `[BLOCKER]`. But no automated test scans the compiled web bundle for forbidden phrases ("AI generates your timetable" etc.). Reviewer is a human; humans miss things.

**Reasoning.** Cheap to add; protects a load-bearing positioning claim.

**Remediation.** Add to Cycle 5.1 RED (or as a standalone CI step):
```bash
forbidden=("AI generates your timetable" "Gemini schedules" "GPT schedules" "AI-powered scheduling")
for phrase in "${forbidden[@]}"; do
  if grep -ri "$phrase" apps/web/.next/server apps/web/.next/static; then
    echo "BLOCKER: forbidden honesty-boundary phrase found"
    exit 1
  fi
done
```
Adds 5 min of CI time; catches future copy regressions.

---

### 12. [PRAISE] Verifier pattern, security-tier flagging, architect-gate discipline

**Claim.** Three things plan-001 gets unusually right for a first-cut MVP plan:
- **Independent verifier as a first-class deliverable in every solver cycle.** Most MVPs trust the solver; this one doesn't. That paranoia will pay off the first time CP-SAT produces a silently-wrong schedule (it will, eventually).
- **Security-tier flagging is correctly applied** to Cycles 1.1 (RLS), 3.1 (auth), 4.1 (job submission). `security-reviewer` second pass mandated. This is exactly the discipline `cycle-orchestration.md §Security tier` calls for.
- **Architect-gate field on every cycle.** No STOP risk. The "deferred to Cycle X.Y" pattern (Cycles 1.2, 3.2, 4.3) keeps architect cost bounded without skipping the gate.

**Reasoning.** These three together give plan-001 a measurably-lower probability of a Phase 4–6 surprise than a typical MVP plan. No remediation needed.

---

## DigitalOcean vs Hetzner verdict

**Hetzner CPX31 SG.** DO equivalent (`s-4vcpu-8gb`, SG region) is ~4× the cost ($48 vs €12) for marginally worse per-core CPU throughput on CP-SAT workloads. SG→KL latency is equivalent on both. Bandwidth budgets are vastly over-provisioned on both for our workload (PDFs < 500KB). DO's marginal wins (managed snapshots, polished console, USD billing if your accounts run USD) don't justify 4× cost at alpha scale. Managed Postgres is irrelevant because Supabase covers DB. Revisit at plan-003 if MYR/EUR weakens >15% or if Spaces-style object store becomes load-bearing. For plan-001: Hetzner CPX31 SG, ~€12/mo.

---

## Open questions for peers

**For `pm` (Product Manager):**

1. **Snapshot-vs-live payload** (Finding #1) has a customer-trust angle: when a school re-opens a 3-month-old job, should they see "this is what we generated for the inputs as of Jan 15" or "this would be the result if we re-ran today with your current inputs"? Architecturally the snapshot is the only reproducible answer, but I want to confirm PM agrees that's the right product semantic. Affects pricing too (per-result tier: what is "the result" we charge for?).

2. **Plan-002 monetisation note in plan-001** — research-report §1.4 sketches WTP at RM10/class or RM300–500/school/year. Plan-001 ships free during alpha. But Cycle 5.2's PDF export currently has NO watermark / NO usage cap. Should plan-001 add an alpha-watermark on PDFs ("Alpha — Susun Jadual") so the first 5 pilots know they're on alpha + we have a built-in upgrade hook for plan-002? Cheap to add in Cycle 5.2; impossible to retrofit gracefully.

**For `ux` (UX Researcher):**

3. **Infeasibility-as-first-class** (timetable-csp.md §Infeasibility) is well-architected (`SufficientAssumptionsForInfeasibility` produces a hint list). Cycle 5.1 RED says "infeasible job shows infeasibility_hint with suggested relaxations". But the hint format is `["teacher_AHMAD_load_bound", "PI_PM_parallel_split_room_conflict"]` — machine-readable, not human-readable. What's the UX expectation for surfacing this? Inline links to the specific teacher's edit page? A modal with "these 3 constraints conflict — try one of: increase Cikgu Ahmad's max load to X, OR drop parallel PI/PM for class 1B"? Affects Cycle 5.1 scope.
