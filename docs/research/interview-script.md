# Phase 0.5 — Discovery Interview Script (30 min)

> Target: 3 pilot-candidate schools (1 small primary, 1 typical primary, 1 secondary). Interviewer: PM + UX. Mode: WhatsApp voice call (preferred — low friction, BM-comfortable). Recording: with explicit verbal consent only, transcribed to `docs/research/exit-interviews/<school-id>.md` (gitignored — PII). Anonymised summary lands in `docs/research/admin-interviews-2026.md` (committed).
>
> **Goals of the call:**
> 1. Capture real constraint shapes (gates Cycle 2.2 architect verdict).
> 2. Validate matrix interaction model assumptions (gates Cycle 3.3).
> 3. Validate iteration cadence + recovery flow assumptions (gates Cycle 5.1a/b).
> 4. Assess pilot fit + willingness.
>
> **What NOT to do:**
> - Don't pitch the product in the first 25 min. They will downplay pain if they think we're selling.
> - Don't read questions verbatim. Hold the structure; let the conversation breathe.
> - Don't lead ("Isn't iLeague terrible?"). Use open prompts ("Apa pengalaman dengan iLeague?").
> - Don't promise features. We don't know yet.

---

## Pre-call prep (5 min before)

- Confirm interviewee role: must be the person who actually *runs* the timetable (typically GPK Kurikulum, Penolong Kanan, or appointed Penyelaras Jadual Waktu — NOT the headmaster unless they personally do it).
- Confirm consent for recording + anonymised use of constraint data.
- Have the school's website open (you'll want to refer to "your school's Std 4 enrolment" etc. naturally).
- Have a blank capture template open (§"Post-call capture" below).

---

## Section 0 — Opening (2 min)

**Bilingual rapport opener:**

> "Terima kasih cikgu sebab sudi luangkan masa. Kami sedang kaji macam mana cikgu-cikgu yang uruskan jadual waktu sekolah buat kerja tu — ada banyak benda yang software sekarang tak boleh handle dengan baik, dan kami nak faham betul-betul apa yang cikgu rasa susah. Tak perlu jawab sempurna, kami nak dengar pengalaman sebenar cikgu."

**Recording consent:**

> "Boleh kami rakam perbualan ni untuk rujukan internal kami sahaja? Maklumat cikgu akan kami anonymise — nama sekolah, nama cikgu, tak akan muncul di mana-mana. Boleh berhenti rakaman bila-bila kalau cikgu rasa tak selesa."

(Wait for explicit yes.)

---

## Section A — Current workflow (~8 min)

Goal: understand the **actual** day-to-day setup process, not the imagined one. Listen for: tools used, hand-offs, common interrupts, time spent.

### A.1 — Open prompt

> "Boleh cikgu cerita, last time cikgu siapkan jadual waktu untuk tahun ni — proses tu macam mana? Mula dari mana sampai siap?"

(Let them talk for 2–3 min. Don't interrupt. Take notes on the tools they mention.)

### A.2 — Tool inventory probes

> "Cikgu guna apa untuk siapkan? Excel? Software lain? Tulis dulu atas kertas?"

If iLeague / ASc / Untis: "Lama dah guna? Beli baru atau dah lama? Ada masalah tak dengan software tu?"

If Excel: "Cikgu ada template Excel sendiri, atau warisan dari cikgu sebelum ni? Boleh tunjuk kami nanti?"

### A.3 — Time-cost probe

> "Berapa lama cikgu spend untuk siapkan satu round jadual? Dari mula sampai siap, termasuk semua kena ubah-ubah?"

(Capture the *first attempt* time AND the *total including iterations* time. They will conflate.)

### A.4 — Pain spike probe

> "Bahagian mana yang paling mencabar atau paling lama? Kalau ada satu langkah yang cikgu rasa 'aduh, langkah ni susah betul' — yang mana satu?"

(This usually surfaces: constraint conflicts, teacher unavailability handling, recess + assembly + Jumaat alignment, parallel Islam/Moral split.)

### A.5 — Frequency probe

> "Setahun berapa kali cikgu kena buat ni? Ada masa-masa kena ubah tengah tahun?"

---

## Section B — Constraints inventory (~10 min)

Goal: extract **real-school constraint shapes** that augment `research-report.md §3`. This is the load-bearing section. Listen for shapes that *aren't already in the taxonomy* — KAFA, mixed-stream, co-curricular blocks, "Cikgu X juga penyelaras jadi block hari ni", etc.

### B.1 — Walk through the constraints they remember

> "Boleh cikgu cerita jenis rules atau peraturan yang cikgu kena follow bila susun jadual? Contoh — siapa yang ajar apa, masa rehat bila, ada cikgu yang available pada hari tertentu sahaja..."

(Open prompt. Let them list whatever they remember. Don't lead.)

### B.2 — Targeted probes (use the ones they haven't mentioned)

For each below — if they didn't bring it up, ask: "Sekolah cikgu macam mana dengan benda ni?"

| Probe | What to listen for |
|---|---|
| **Teacher load bounds** | "Cikgu di sekolah, berapa periods minimum dan maximum seminggu? Ada cikgu junior dengan senior beza tak?" |
| **Teacher qualifications** | "Cikgu mana ajar subjek mana — fixed atau ada flexibility? Ada cikgu yang ajar lebih dari satu subjek?" |
| **Part-time / unavailability** | "Ada cikgu yang part-time? Atau ada hari tertentu mereka tak boleh — contoh kursus Khamis, atau cikgu agama Wed-Thu sahaja?" |
| **Pendidikan Islam vs Moral** | "Macam mana cikgu handle Pendidikan Islam dan Pendidikan Moral untuk kelas yang sama? Diasingkan, atau parallel?" |
| **Wali Kelas / homeroom** | "Ada slot Wali Kelas atau Perhimpunan yang fixed? Bila biasanya?" |
| **Friday Jumaat** | "Jadual Jumaat sama atau lain? Ada rehat Jumaat besar untuk sembahyang?" |
| **State/region quirks** | "Sekolah cikgu di mana? Hari sekolah Isnin-Jumaat ke Ahad-Khamis?" |
| **Special rooms** | "Ada bilik khas — makmal Sains, makmal Komputer, bilik Muzik — yang kena book? Berapa banyak?" |
| **Double-periods** | "BM atau Math biasanya double-period berturut-turut ke? Subjek mana yang prefer double?" |
| **Co-curricular / assembly** | "Ada slot Kokurikulum, Perhimpunan Mingguan, slot khas yang fixed dalam jadual mingguan?" |
| **Mixed-stream / streaming** | "Untuk Tingkatan 4-5, ada kelas streaming (Sains/Sastera)? Macam mana share cikgu antara stream?" |
| **KAFA / sesi agama** | "Sekolah ada sesi KAFA atau program agama berasingan?" |
| **Co-taught classes** | "Ada kelas yang dua cikgu ajar serentak — contoh PJ atau Muzik?" |
| **Multi-session** | "Sekolah ada sesi pagi sahaja, atau ada sesi petang juga?" |
| **Soft preferences** | "Ada peraturan 'lebih baik' tapi bukan keras — contoh PJ jangan period terakhir, atau Math jangan lepas rehat?" |

### B.3 — Constraint conflict story probe

> "Pernah tak cikgu cuba siapkan jadual tapi tak boleh — sebab rules dia clash? Macam mana cikgu selesaikan? Buang rule mana? Tukar cikgu mana?"

(This surfaces *which constraints are negotiable* in practice. Loadbearing for the relaxation-suggestion UX in Cycle 5.1b.)

---

## Section C — Iteration + review cadence (~5 min)

Goal: validate UX Finding #7 assumption — schools iterate 3–10 times before sign-off.

### C.1 — Iteration count

> "Bila cikgu dah siap draft pertama, biasanya kena ubah berapa kali sebelum semua orang setuju?"

### C.2 — Who reviews

> "Siapa lagi yang tengok draft? Guru besar? Cikgu individu? PIBG? Berapa lama biasanya feedback masuk?"

### C.3 — Change shape

> "Kalau ada perubahan — biasanya jenis apa? Tukar cikgu kelas? Tukar slot? Tambah constraint baru yang cikgu tak ingat awal?"

### C.4 — Phone vs desktop

> "Bila tengok draft jadual — cikgu tengok kat laptop, atau handphone? Guru besar pula?"

(This validates UX Finding #6 — mobile-first result view.)

---

## Section D — Pilot fit + willingness (~3 min)

Goal: assess whether they're a viable pilot candidate. *Only enter this section if A–C went well.*

### D.1 — Tool currently used pain confirmation

> "Kalau ada software baru yang boleh selesaikan masalah-masalah yang cikgu sebut tadi — dan boleh guna dari web browser, tak perlu install — cikgu rasa berguna tak untuk sekolah cikgu?"

### D.2 — Pilot offer (carefully)

> "Kami sedang bina sesuatu yang macam tu. Belum sempurna lagi, dan kami cari 2–3 sekolah untuk cuba dengan kami secara percuma — 90 hari, tiada caj. Cikgu akan jadi orang yang shape produk ni dari awal. Selepas 90 hari, kalau cikgu nak teruskan, kita boleh bincang. Kalau cikgu rasa tak sesuai, cikgu boleh berhenti — kami akan return semua data sekolah cikgu. Apa pendapat cikgu?"

### D.3 — Decision-maker probe

> "Untuk cuba, cikgu perlu kebenaran siapa? Guru besar? PPD? Atau cikgu boleh decide sendiri?"

(Captures the buying-decision flow — important for plan-002 pricing conversation.)

### D.4 — Timeline

> "Bila cikgu plan nak siapkan jadual untuk tahun depan / semester depan?"

(If they say "this December", that's an excellent pilot window.)

---

## Section E — Closing (2 min)

### E.1 — Anything we missed

> "Sebelum kita habis — ada apa-apa lagi tentang proses jadual ni yang cikgu rasa kami patut tahu, tapi kami tak tanya?"

(Often the most valuable answer of the whole call.)

### E.2 — Permission to share artefact

> "Kalau boleh, kami nak request satu — boleh cikgu kongsi jadual waktu sekolah tahun ini (PDF, gambar, atau Excel)? Akan kami anonymise — buang nama cikgu, nama sekolah — sebelum guna untuk testing. Ini akan tolong kami pastikan software kami boleh handle bentuk sebenar jadual sekolah cikgu."

### E.3 — Follow-up

> "Terima kasih banyak cikgu. Kami akan email summary apa yang kami dengar — kalau ada salah faham, cikgu boleh betulkan. Kalau cikgu setuju jadi pilot, kita boleh setup call lagi minggu depan untuk demo software stage awal."

---

## Post-call capture (do within 1 hour)

Don't trust memory. Open `docs/research/exit-interviews/<school-id>.md` (gitignored) and fill:

```markdown
# Interview — <School ID>

**Date:** YYYY-MM-DD
**Interviewee:** <role only, no name in committed notes>
**Duration:** XX min
**Recording:** yes/no, location

## A — Workflow
- Tool: <Excel | iLeague | ASc | Untis | other>
- Time for first attempt: X hours
- Total time including iterations: X hours
- Frequency per year: X
- Biggest pain step: <quote or paraphrase>

## B — Constraints captured
For each — note YES/NO + any unusual shape:
- Teacher load bounds (min, max):
- Teacher qualifications (subset per teacher):
- Part-time / unavailability:
- PI vs Moral parallel:
- Wali Kelas slot:
- Friday Jumaat policy:
- State weekend pattern:
- Special rooms (count, type):
- Double-period preferences:
- Co-curricular blocks:
- Mixed-stream / streaming (secondary only):
- KAFA / religion sessions:
- Co-taught classes:
- Multi-session:
- Soft preferences observed:
- **Anything NOT in the existing taxonomy (research-report §3) — flag here:**

## C — Iteration cadence
- Iterations to sign-off: X
- Reviewer chain:
- Common change shapes:
- Review device (laptop vs phone):

## D — Pilot fit
- Pain confirmation: <quote>
- Willingness signal: yes/no/maybe
- Decision-maker:
- Pilot window (when they need a new timetable):

## E — Quotes worth keeping
- <verbatim BM/EN quotes — these go in research-report §6 risk register or §7 sources>

## Anonymised constraint fixture
- Convert into `docs/fixtures/<school-id>.json` if they shared an artefact in E.2.
- Anonymise: replace real names with `Cikgu A1, A2…`; real subjects with KSSR codes; real classes with `1A, 2B…`.
```

After 3 schools done, aggregate into `docs/research/admin-interviews-2026.md` (committed, anonymised summary only) and `docs/research/constraint-taxonomy-v2.md` (committed, augments `research-report.md §3`).

---

## Calibration notes

- **Soft-spoken interviewees**: 10–15 sec silence after a question is FINE. Don't fill it. They are thinking.
- **Detail dumping**: if they go deep on one constraint for 5 min, let them — that's signal that constraint is operationally heavy.
- **"It's fine"**: if they shrug off a pain point, probe: "Pernah tak ada yang complain pasal ni?" — surfaces externally-held pains they've normalised.
- **Time-checking**: at ~22 min, signal "kita ada lebih kurang 8 minit lagi" — don't shock-end at 30.

---

## After 3 interviews

Run a synthesis session (PM + UX, 2 hours):
1. Compare constraints across schools. Note which shapes are universal vs school-specific.
2. List constraints **not in the existing taxonomy** — these are plan-002 candidates (or plan-001 expansions, if architect approves at 2.2 gate).
3. Identify the matrix-interaction pattern observed (row-clone vs column-clone vs template-driven). Feed to Cycle 3.3 architect verdict.
4. Identify pilot candidates (yes/maybe). Schedule MOU conversations.
5. Update `research-report.md §1.3` risk register with pains observed; update §3 with constraint additions.
6. Write `docs/research/constraint-taxonomy-v2.md` — gates Cycle 2.2.

Then Phase 1 can start.
