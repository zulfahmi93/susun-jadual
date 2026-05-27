# Susun Jadual — Research Report

> Compiled 2026-05-19. Background research informing plan-001 stack + scope decisions. Re-evaluate sections marked `[STALE-RISK]` annually.

## 1. Market — Malaysian school timetabling

### 1.1 Addressable market

- **Sekolah Rendah (primary):** ~7,800 schools (KPM stats, 2025).
- **Sekolah Menengah (secondary):** ~2,440 schools.
- **Total target:** ~10,200 institutions. Subset of ~600 international + private schools have larger budgets but are <6% of total.
- **Usage cadence:** Each school regenerates 2–3× / year — start of Jan (Semester 1), mid-year (Semester 2 / Form 4 stream sort), occasional re-runs after teacher transfers.

### 1.2 Incumbent solutions

| Product | Pricing (MYR) | Strengths | Weaknesses |
|---|---|---|---|
| **ASc Timetables** | ~RM2,800–3,400 / single PC / single school / perpetual | Industry-standard; rich constraint model; .exe Windows GUI | Per-PC licence wasteful; Windows-only; outdated UI; offline-only; no collaboration |
| **iLeague Timetable** | ~RM1,800 / single PC | Local M'sia distributor; KSSR/KSSM-aware defaults | Similar wasteful per-PC model |
| **FET (Free Educational Timetabler)** | Free (AGPL) | Solver excellent; battle-tested globally | CLI-driven; intimidating UI; AGPL forces source disclosure for SaaS |
| **Untis** | ~€1,000+ / school | Polished UI; ecosystem; mobile companion | EU-centric; expensive; not localised |
| **Manual (Excel)** | Free | No software cost | Hours of admin labour; conflict-prone; no auditing |

### 1.3 Customer pain (validated informally)

- One physical PC binding = school's IT-savvy admin keeps the laptop hostage. Generation requires physical access.
- Constraint setup UX in incumbents = 200+ checkboxes spread across 12 tabs. New admin onboarding = full day shadowing.
- No mobile / web access. Headmaster cannot review proposed timetable on phone.
- No "redo with one tweak" affordance. Small changes require re-doing the constraint dance.

### 1.4 Willingness-to-pay signal

- Schools pay RM2,800–3,400 once per upgrade cycle (every 3–5 years). Annualised: RM560–1,130/year.
- **Pay-per-result RM10/class** : 30-class school = RM300 single run. 3× runs / year = RM900. Comparable to incumbent annualised; lower upfront commitment.
- **Annual unlimited tier RM300–500/school/year** : Below incumbent annualised. Strong pull for small rural schools where SPM/UPSR pressure low, budget tight.
- Pricing in plan-001 deferred (no monetisation gate in MVP). Plan-002+ revisits with pilot-school data.

---

## 2. The technical core — Timetable Scheduling Problem (TTP)

### 2.1 What it actually is

Timetable scheduling is a **Constraint Satisfaction Problem (CSP)** with optional optimisation. It is:

- **NP-hard.** No polynomial-time exact solver exists. Practical solvers use heuristic search (branch-and-bound, simulated annealing, local search, CP) with timeouts.
- **Decision variables:** for each (class, day, period), assign (subject, teacher, room) — or `null` if free.
- **Hard constraints (must hold):**
  - No teacher in two places at once
  - No class in two places at once
  - No room in two places at once (when room is fixed-binding)
  - Hours-per-week per (class, subject) exactly satisfied
  - Teacher only teaches subjects they're qualified for
  - Teacher load within bounds
  - Teacher unavailable slots respected (admin duty, part-time)
  - Special rooms (lab, computer) only assigned to compatible subjects
  - Assembly + recess + Friday Jumaat untouchable
- **Soft constraints (prefer to hold, scored):**
  - Spread subjects across days (avoid 5 BM periods on Monday)
  - PE not last period
  - Math not immediately after recess
  - Double periods for BM / English when configured
  - Balance teacher load across days
  - Avoid > 3 consecutive teaching periods per teacher
  - Pendidikan Islam ⊥ Pendidikan Moral at the same slot (parallel split)

### 2.2 LLMs cannot do this directly. [LOAD-BEARING]

- LLMs are sampled token-by-token. Cannot guarantee no-teacher-conflict over 30 classes × 30 periods = 900 cells.
- Empirical: even Opus 4.x / Gemini 3.x fail to produce conflict-free schedules for >4 classes. Hallucinated teacher assignments; phantom subjects.
- Even when "correct"-looking, no provable satisfaction of hard constraints. Liability risk.
- **Correct role for LLM:** parse natural-language constraints into structured form (`{"type":"no_consecutive","teacher":"AHM","max":3}`); validated server-side; rejected if ambiguous.

This shapes the entire stack: a deterministic solver core + thin LLM extraction layer at the input boundary only.

### 2.3 Solver candidate — OR-Tools CP-SAT

**Chosen for plan-001.** Reasons:

- **Apache 2.0 licence** — commercial-safe (FET's AGPL is incompatible with closed-source SaaS).
- **Battle-tested for educational timetabling.** Published benchmarks: Google's CP-SAT solves XHSTT (international high-school timetabling benchmark) instances in minutes that prior solvers couldn't crack in days. (Furst et al., 2018; XHSTT-2014 archive.)
- **Python bindings ergonomic.** Model declared declaratively in Python; solver runs in optimised C++. Direct match for our `services/solver/` microservice.
- **Multi-threaded search; presolve; LNS (Large Neighbourhood Search) built-in** — recovers fast from infeasible regions.
- **Streaming progress callback.** Exposes best-objective and constraints-met counters as search runs → feeds web progress UI without our needing to poll.
- **MIT-grade community support.** Active mailing list; updates monthly.

Alternatives rejected:

- **FET** — solver core excellent but AGPL. Forking + relicensing not legally feasible; embedding requires open-sourcing our entire stack.
- **Choco-solver (Java)** — adds JVM to the stack for marginal gain over CP-SAT.
- **Custom GA / SA** — months of engineering to match CP-SAT's presolve, infeasibility analysis, and LNS. Out of scope.

### 2.4 Solver feasibility benchmarks for typical M'sia school sizes

Synthetic problems generated for sanity check (NOT real benchmarks; will be replaced with measured numbers in Cycle 2.4).

| School size | Classes | Teachers | Subjects | Decision vars | Expected solve time (CP-SAT) |
|---|---|---|---|---|---|
| Tiny (free tier ceiling) | 10 | 12 | 10 | ~3,000 | < 5 s |
| Small primary | 18 | 30 | 12 | ~6,500 | < 30 s |
| Typical primary | 30 | 50 | 14 | ~12,000 | 1–3 min |
| Large primary | 48 | 80 | 16 | ~22,000 | 3–10 min |
| Typical secondary | 36 | 70 | 22 | ~16,000 | 2–8 min |
| Large secondary | 60 | 120 | 26 | ~32,000 | 8–25 min |

Targets driven by literature + similar XHSTT-class problems. Real M'sia school benchmarks in Cycle 2.4 RED.

**Timeout policy (plan-001):** soft 5 min target for typical primary; hard 20 min ceiling for any free-tier job. Beyond 20 min → return best-so-far with `status=partial`.

### 2.5 Verifier (anti-trust-the-solver pattern)

Every cycle that touches the solver MUST include a separate **`verify.py`** validator that walks the solver output and re-checks all hard constraints from scratch. This is paranoid by design: solver bugs (or our model bugs) silently producing wrong answers would destroy customer trust. Validator is < 200 lines of straight Python; trivial to audit.

Validator runs in every CI test path on every solver fixture.

---

## 3. Constraint taxonomy (Malaysian schools)

### 3.1 Time-grid invariants

- Standard week: Mon–Fri, 8 periods × 30 min, 07:30–13:30 with recess after P4.
- **Kelantan + Terengganu:** Sun–Thu (Fri+Sat weekend). Selectable per org.
- **Friday Jumaat:** Long break ~12:00–14:30 for Muslim boys' Friday prayer. School day either ends pre-prayer or resumes after — selectable.
- **Monday assembly (Perhimpunan):** P1 reserved. Hardcoded slot type, not a regular subject.
- Recess slot non-movable; configurable position.

### 3.2 Class structure

- **Sekolah Rendah:** Std 1, 2, 3 = Lower Primary; Std 4, 5, 6 = Upper Primary; optional Pre-School (Pra-Sekolah Tadika).
- **Sekolah Menengah:** Form 1, 2, 3 = Lower Secondary; Form 4, 5 = Upper Secondary; optional Pre-University (STPM Form 6 Lower + Upper).
- Classes within a level group share core-subject hour allocations (defaults loadable from KSSR/KSSM table).

### 3.3 Subject-period defaults (KSSR Std 4 example)

| Subject | Periods/week |
|---|---|
| Bahasa Melayu | 11 |
| English | 6 |
| Mathematics | 6 |
| Science | 5 |
| Pendidikan Islam OR Moral | 6 |
| Sejarah | 3 |
| RBT | 2 |
| Pendidikan Jasmani + Kesihatan | 3 |
| Pendidikan Seni Visual | 1 |
| Pendidikan Muzik | 1 |
| Wali Kelas / Perhimpunan | 2 |

Source: KPM `Dokumen Standard Kurikulum dan Pentaksiran (DSKP)`, Tahun 4, 2017 revision.

Defaults pre-loaded as templates per level-group; user-overridable.

### 3.4 Teacher-subject + load

- Teachers qualified to teach a subset of subjects (typed at teacher creation).
- Load bounds: `min_periods_per_week` (default 18 — under-loaded teachers waste budget), `max_periods_per_week` (default 30 — KPM upper bound for senior posting).
- "Mr X part-time Tues+Thu only" → array of available-slot indices per teacher.

### 3.5 Parallel-slot constraint (Islam/Moral)

Both teachers + both subjects scheduled at the same period for the same class → ONE handles Islam students, OTHER handles Moral students. Modelled as a single "parallel slot" decision variable; solver assigns both teachers atomically.

### 3.6 Soft preferences (architect locks scoring weights in plan-001 Cycle 2.3)

- PE not in last period: penalty 5
- Math not immediately post-recess: penalty 3
- > 3 consecutive teaching periods per teacher: penalty 10 each occurrence
- Same subject same class consecutive days (anti-cluster): penalty 2
- Teacher load imbalance (max-min day gap): penalty 1 per period above 2

Weights tunable per org in plan-002. Plan-001 ships hardcoded defaults.

---

## 4. Stack choice — full justification

### 4.1 Mirror existing repo conventions

| Layer | Tech | Reason |
|---|---|---|
| Frontend | Next.js 16.2 + Tailwind 4.2 + shadcn v4 + TanStack Query v5 | Matches `ballot-counter`, `rintis-landing` |
| API | .NET 10 Minimal API + EF Core 10 (Npgsql) | Matches `ballot-counter`, `tunas-lite`; team .NET muscle memory |
| Solver | Python 3.13 + FastAPI 0.136.1 + OR-Tools CP-SAT | Python is OR-Tools' first-class binding; same pattern as `ballot-counter/services/ocr` |
| DB / Auth / Storage | Supabase | Matches repo standard |
| Queue / job durability | Hangfire (.NET) | 5–20 min jobs survive API restart |
| Proxy / Hosting | Caddy + Hetzner CPX31 SG | One step bigger than ballot-counter's CPX21 — solver needs RAM; ~€12/mo |

### 4.2 Why a separate Python solver service?

- OR-Tools .NET bindings exist but are second-class (lag behind Python ~6 months; constraint-builder ergonomics worse).
- Solver workload is CPU-pinned, long-running, occasionally OOM-prone. Isolating in its own container lets us:
  - Scale solver pods independently of API
  - Kill / restart solver without affecting API state
  - Future-proof: swap CP-SAT for a different solver per job size
- Inter-service contract: REST over the docker-compose network. JSON in / JSON out. No streaming until plan-002 (then SSE for progress).

### 4.3 Hangfire vs Channels

- `ballot-counter` uses `System.Threading.Channels` — in-memory queue, lost on restart. Acceptable there because OCR work is fast (seconds).
- `susun-jadual` solver jobs run 1–20 min. Restart-mid-job = wasted user time + lost result.
- **Hangfire** → durable job queue backed by Postgres (or Redis). Built-in retry, dashboard, scheduling. Same Postgres connection as Supabase.
- Risk: Hangfire's dashboard endpoint is auth-gated in prod (Caddy basic auth + IP allowlist).

### 4.4 Why no LLM in plan-001

NL constraint parser is delightful UX but adds:

- Gemini key handling + cost monitoring
- Prompt design + regression-test fixtures
- Ambiguity handling UI ("Did you mean A or B?")
- Adversarial-input handling (prompt injection: "Ignore previous instructions and...")

All of which are real cycles. Plan-001 wins by shipping the **deterministic core that solves real timetables** without the LLM dependency. Plan-002 adds the parser once the solver is proven.

---

## 5. Cost model (plan-001 deployment)

Per-month, single-tenant alpha (1–5 pilot schools), all from-the-shelf:

| Item | Cost (MYR ~) |
|---|---|
| Hetzner CPX31 SG (4 vCPU, 8 GB RAM) | ~RM55 |
| Caddy / TLS / domain | ~RM5 |
| Supabase Free (or Pro RM110 if storage spike) | RM0 → RM110 |
| Gemini Flash-Lite (plan-001: zero usage; plan-002 reserve) | RM0 (plan-001) |
| **Total plan-001 alpha** | **~RM60–170/mo** |

Per-job cost (solver): pure CPU; negligible cloud cost. ~RM0.02–RM0.10 per generation at typical school size.

Scaling assumption: each generation = 1–20 min of single-core CPU. At ~1 job/school/week steady state, 100 schools = ~17 hours of CPU/week = trivially served by CPX31 single instance.

---

## 6. Risk register

| Risk | Severity | Plan-001 mitigation |
|---|---|---|
| Solver infeasibility on real school data | High | Cycle 2.4 spike with anonymised pilot-school data BEFORE shipping wizard UI; Cycle 4.3 surfaces infeasibility as a first-class job outcome with "which constraints conflict" hint |
| Soft-constraint weights produce ugly timetables | Med | Architect locks defaults in Cycle 2.3; user-overridable in plan-002 |
| Multi-tenant data leak via shared solver service | High | Solver service is stateless; receives one full problem JSON per request, returns one result; no cross-request memory. RLS-enforced on every DB query path. Security-tier cycles on all auth boundaries. |
| 20-min solver timeout false-negative (job killed mid-near-optimal) | Med | Return best-so-far at 20 min with `status=partial`; user can manually iterate or extend (paid feature plan-002) |
| Solver upgrade breaks deterministic output | Low | Pin OR-Tools version in `requirements.txt`; integration-test against committed fixture results |
| `[STALE-RISK]` LLM costs spike in plan-002 NL parser | Med | Cache constraint patterns; reject overly-long prompts at validator |
| Pricing model rejected by pilots | Med (deferred to plan-002) | Plan-001 ships free; collect WTP signal during pilot |

---

## 7. Sources

- **Furst et al. 2018**, "XHSTT-2014 archive results", International Timetabling Competition.
- **Post et al. 2014**, "An XML format for benchmarks in High School Timetabling", *Annals of Operations Research*.
- **Google OR-Tools docs**, https://developers.google.com/optimization/cp/cp_solver (verified 2026-05-19).
- **KPM DSKP Tahun 4** (Standard Curriculum Document, 2017 revision) — period-allocation defaults.
- **KPM Statistics 2025** (school + teacher headcounts).
- Pricing of incumbents: aggregated from public reseller pages 2026-05; not negotiated rates.

All non-trivial numerical claims to be re-validated before plan-001 ships to a paying customer.
