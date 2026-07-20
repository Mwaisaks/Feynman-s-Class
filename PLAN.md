# PLAN.md — ELI5: Teach Benji

**OpenAI Build Week 2026 · Education Track · Target: 1st Place ($15,000)**

---

## 0. The One-Liner

**ELI5 flipped: the student is the teacher.** Benji is a curious, animated 10-year-old powered by GPT-5.6 who knows *nothing* about the topic. The student must teach him — explain it like he's 5. Benji is the default of a small roster of learner characters the student can pick from — and each character stress-tests the explanation differently (see §4, role 1). GPT-5.6 evaluates every explanation against a rubric, detects the specific misconception behind each error, and makes Benji ask exactly the naive question that exposes the gap. At the end, Benji sits a mini-exam **armed only with what the student taught him** — if Benji fails, the student sees precisely where their own understanding broke down.

This is the Feynman technique ("if you can't explain it simply, you don't understand it") turned into a product, grounded in the Kenyan KCSE/CBC syllabus, and piloted with real Tukuze Afrika mentees.

**Why this wins over 1,000 "AI tutor" submissions:** every other Education entry will have AI explaining to students. Ours has students explaining to AI — which is what the learning science actually supports (self-explanation and retrieval practice are two of the most robustly evidenced study techniques). The direction flip is the novelty; the "Benji only knows what you taught him" exam is the moment judges remember.

---

## 1. Hard Constraints (non-negotiable, from the rules/FAQ)

| Constraint | Our compliance move |
|---|---|
| Must use **Codex** for the build, verified via `/feedback` Session ID | ONE primary Codex thread for all core work. Run `/feedback` in it at submission time. Side threads only for throwaway experiments. |
| Must **meaningfully use GPT-5.6 in the product** (not decorative) | Four distinct GPT-5.6 roles (see §4). Model name pinned and visible in code + README. |
| Pre-existing project rule | Not applicable — clean-slate build. Fresh repo, first commit after July 13, 100% of code written in-period via Codex. No prior codebase exists; the old ELI5 was a no-code concept only. |
| Demo video ≤3 min, public YouTube, **voiceover mandatory**, must cover what we built + how Codex was used + how GPT-5.6 is used | Script written in Phase 3, recorded in Phase 4. Record Codex clips *as we build*, not at the end. |
| Repo public (or shared with testing@devpost.com + build-week-event@openai.com), README with setup, sample data, Codex/GPT-5.6 usage narrative | `README.md` + `CODEX_LOG.md` maintained per-phase, not written retroactively. |
| One track only | Education. Locked. |
| No edits after **July 21, 5:00 PM PDT = July 22, 3:00 AM EAT** | Internal deadline: **submit by Tue July 21, 11:00 PM EAT** (4-hour buffer). |

---

## 2. Tooling & Compliance — who builds what

**Codex is the builder. Claude is the advisor. This split is a compliance requirement, not a preference.**

- **Codex (primary thread — CLI or IDE extension in Antigravity, both count):** authors ALL implementation code — backend, prompt-chain plumbing, AND the frontend. The `/feedback` Session ID must come from the thread where the majority of core functionality was built, and judging criterion #1 scores how thoroughly Codex was used. Feed Codex this PLAN.md, DESIGN.md, and the `/prompts` specs; work in reviewable chunks; commit constantly.
- **Claude (conversation/terminal):** strategy, plan and architecture review, prompt-spec drafting, debugging *analysis*, README and video-script editing. Claude does not author application code for this project.
- **No v0.** The frontend is built by Codex from `DESIGN.md` (layout, Benji's character states, mobile-first flow, color/type direction). A generated-elsewhere UI would undercut the Codex criterion on the most visible layer of the app.
- **Provenance hygiene:** every significant Codex contribution gets one line in `CODEX_LOG.md` (what it built, what decision was made). Screen-record impressive Codex moments immediately — this is the video's B-roll bank.

---

## 3. Phases

Phases are sequential gates, not calendar days. Each has entry criteria, exit criteria, and a pre-decided fallback — if exit criteria aren't met by the phase's calendar anchor (§3.6), the fallback triggers automatically. No renegotiating at midnight.

### Phase 0 — Foundations
**Entry:** Devpost registration + Codex credits confirmed (done).
**Work:**
- Install Codex; open and name the **primary Codex thread**.
- Fresh GitHub repo `teach-benji`. MIT license. First commit immediately.
- Codex scaffolds: Next.js 15 (App Router) + TypeScript + Tailwind, OpenAI SDK, one `/api/benji` route returning a GPT-5.6 structured-output response. Deploy skeleton to Vercel (deploy early, deploy often).
- Draft the 4 prompt architectures (§4) as markdown specs in `/prompts`; draft `DESIGN.md`.
- Message Tukuze Afrika guardians re: pilot consent (they need lead time — students are minors).

**Exit criteria:** repo live, Vercel deploy green, one real GPT-5.6 structured-output round-trip working end-to-end.
**Fallback:** GPT-5.6 API access blocked → test in the Codex thread + post in #build-week-chat on the OpenAI Discord immediately; do not silently lose a phase.

### Phase 1 — Core Teach Loop
**Entry:** Phase 0 exit criteria met.
**Work:**
- The loop, end to end, ugly: pick topic → Benji introduces himself → student types explanation → Evaluator scores (structured output) → Misconception Detector classifies the gap → Benji asks one targeted naive follow-up → repeat until sub-concept mastered → next concept.
- **Persona as config from the start:** the learner role takes a character profile (name, voice, probing style, vocabulary level) as injected configuration — Benji is just the default profile. Build only Benji in this phase, but the seam exists so Phase 2's roster is a content addition, not a refactor.
- Seed **3 topics** only (e.g., Osmosis — KCSE Biology; Pressure — Physics; The Mole Concept — Chemistry). Each = concept map (4–6 sub-concepts) + curated misconception list. GPT-5.6 drafts them; **Athena reviews and corrects** — that review IS the pedagogical credibility.
- Mastery state per sub-concept, server-side (Neon Postgres free tier; anonymous session ID, no auth).

**Exit criteria:** full loop runs on all 3 topics without crashing; a wrong explanation produces a *specific* misconception-targeted question, never a generic "not quite!"
**Fallbacks:** misconception classification unreliable → merge Detector into the Evaluator call (one structured output with a `misconception` field). Postgres friction >1 hr → in-memory + localStorage for the demo, noted in README.

### Phase 2 — Killer Feature + Character
**Entry:** Phase 1 exit criteria met.
**Work:**
- **Benji's Exam:** Benji answers 3–5 exam-style questions using ONLY the student's transcript as knowledge (hard persona constraint + Exam Verifier pass that strikes any answer not supported by the transcript). Results screen: "Benji scored 3/5 — he couldn't answer Q4 because you never explained why concentration gradients matter." The emotional core of the demo.
- Benji persona polish: consistent curious-kid voice; 4–6 character states (idle, confused, lightbulb, proud, sleepy, exam-nervous) as SVG/Lottie states — not full animation.
- **Character roster + picker (default: Benji).** Each character is a different explanation stress test, not a skin:
  - **Benji** (default) — curious 10-year-old; endless "why?"; forces causal depth and simple words.
  - **Tibo the Robot** — hyper-literal; takes every word exactly as said; catches vague, imprecise, or ambiguous language.
  - **Shosho Grace** — a warm grandmother relearning school topics; needs everyday analogies (cooking, farming, matatus); rewards relatable examples.
  - *(Optional 4th, only if time allows: Zuri, a distracted younger sister — short attention span; forces concision.)*
  Each = one persona profile (voice, probing style, vocab level) + one SVG state set. Evaluator/Detector/Verifier are shared — only the learner role changes.
- Session Report Card: mastery map, misconceptions caught, Benji's exam result, "what to revise." Printable/shareable — the teacher/parent artifact.
- Expand to **8–10 topics** across KCSE Bio/Chem/Phys/Math.

**Exit criteria:** Benji's Exam is *demonstrably* constrained to taught knowledge — the test is: teach him wrongly → he answers wrongly.
**Fallback (the most important gate in this plan):** if the transcript-only constraint is leaky at the calendar anchor → downgrade to "Benji's Recap Quiz": Evaluator scores Benji-style recap answers against the transcript instead of Benji answering live. Same pedagogy, simpler mechanics. Decision is automatic, no debate.

### Phase 3 — Pilot, Polish, Proof
**Entry:** Phase 2 exit (or fallback) locked.
**Work:**
- **Tukuze Afrika pilot:** 2–3 mentees use it on a topic they're actually studying. Guardian consent for anonymized recordings/quotes. Fix what they break — kids will type things we didn't anticipate; that's the point.
- UI polish pass via Codex: loading states, mobile layout (students are on phones).
- `README.md` done properly: setup, sample session, architecture diagram, explicit Codex narrative (where it accelerated, key decisions), explicit GPT-5.6 integration map (four roles, why structured outputs, why the verifier). Finalize `CODEX_LOG.md`.
- Draft the 3-minute video script (§6).
- Stretch (ONLY if all above is done): Whisper voice input so students speak their explanations.

**Exit criteria:** a stranger can clone the repo, follow the README, and run a session; at least one genuine pilot clip captured; video script done.
**Fallback:** no mentee reachable → an honestly-labeled walkthrough session; framing becomes "designed with Tukuze Afrika mentees."

### Phase 4 — Ship
**Entry:** Phase 3 exit criteria met. **NO new features in this phase.**
**Work:**
- Record demo video (your own voice — an authentic Kenyan mentor beats AI narration for this track). ≤3 min, public YouTube.
- `/feedback` in the primary Codex thread → Session ID. Final commit. Verify Vercel prod + a judge-ready test path (no signup needed).
- Complete the Devpost form: Education track, description, video link, repo URL, Session ID.

**Exit criteria: SUBMITTED by Tue July 21, 11:00 PM EAT.** The 4-hour buffer to the real deadline is for Devpost hiccups, not more coding.

### 3.6 Calendar anchors (deadline is immovable, so phases get latest-finish dates)

| Phase | Latest finish (EAT) |
|---|---|
| Phase 0 — Foundations | Fri July 17, end of night |
| Phase 1 — Core Teach Loop | Sat July 18, end of day |
| Phase 2 — Killer Feature (fallback gate: **Sun 6 PM**) | Sun July 19, end of day |
| Phase 3 — Pilot, Polish, Proof | Mon July 20, end of day |
| Phase 4 — Ship | Tue July 21, 11:00 PM |

Finishing a phase early rolls time forward into the next phase. Finishing late eats the stretch goals first, never the exit criteria of later phases.

---

## 4. GPT-5.6 Architecture — the "not decorative" proof

Four distinct model roles, each a separately prompted, separately testable component:

1. **Learner persona (Benji + roster)** — chat completion with a hard constraint: the character knows nothing beyond the session transcript; asks persona-authentic naive questions; the follow-up is *injected* with the misconception target from role 3, so the "innocent" question is precision-guided. The character profile (voice, probing style, vocabulary level) is injected config — same role, different stress test: Benji probes causal depth, Tibo the Robot punishes imprecise language, Shosho Grace demands relatable analogies. This makes persona a demonstrable *parameter* of the architecture, not a cosmetic.
2. **Evaluator** — structured output (JSON schema via SDK): per-sub-concept scores {accuracy, completeness, clarity-for-a-child}, evidence quotes from the student's text, confidence. A rubric, not vibes.
3. **Misconception Detector** — classifies errors against the topic's curated misconception list (e.g., osmosis: "water moves toward more water" vs "toward higher solute concentration"), or flags `novel_misconception` with a description. Output drives Benji's next question.
4. **Exam Verifier** — checks each of Benji's exam answers cites only transcript-supported knowledge; leaked answers get struck ("Benji guessed this — you never taught it").

Supporting: session state machine (concept progression + mastery thresholds), report generator. Stretch: Whisper voice input.

**README framing:** "GPT-5.6 is not a chatbot here — it is simultaneously the student's pupil, examiner, and diagnostician, and the product only works because those roles are kept honest against each other."

---

## 5. Judging Criteria → Feature Map

| Criterion | Our answer |
|---|---|
| **Technological Implementation** | Entire codebase built in one Codex thread with documented decision points (`CODEX_LOG.md`); 4-role GPT-5.6 architecture with structured outputs and a verifier chain — visibly non-trivial. |
| **Design** | Complete product: onboarding → teach loop → Benji's Exam → Report Card. Benji's character states make it feel finished, not a proof of concept. Mobile-first. |
| **Potential Impact** | Specific audience + problem: KCSE candidates in classrooms of 50+ where no teacher can check individual understanding by having each student explain back. Named syllabus topics, real examiner-report misconceptions, piloted with Tukuze Afrika mentees. |
| **Quality of the Idea** | Inverts the saturated "AI explains to you" pattern; operationalizes the Feynman technique; "Benji only knows what you taught him" is a mechanic judges won't have seen. |

---

## 6. Demo Video Skeleton (3:00)

- 0:00–0:20 — Problem, in your voice: "In a Kenyan classroom of fifty, no teacher can ask every student to explain a concept back. But that explaining is where learning actually happens."
- 0:20–1:20 — Live demo: flash the character picker (2 seconds — "pick who you'll teach"), then student teaches Benji osmosis, gets it subtly wrong, Benji asks the devastating naive question, student self-corrects. Misconception named on screen. If time allows, one 5-second cut of Tibo the Robot catching vague wording — instantly communicates the roster idea.
- 1:20–1:50 — **Benji's Exam.** Benji fails a question → "you never taught me this part." Report Card.
- 1:50–2:20 — Codex: 2–3 real clips recorded during the build ("here Codex scaffolded the evaluator schema; here's the decision where we…"). Say "Codex" and "GPT-5.6" explicitly.
- 2:20–2:50 — GPT-5.6 architecture in 30 seconds (four roles, one diagram).
- 2:50–3:00 — Pilot clip / mentee quote + close.

---

## 7. Scope Guards (things we are NOT building)

No auth/accounts. No multi-language (English only; Swahili noted as roadmap). No teacher dashboard (roadmap; class-level misconception heatmap is the obvious v2). No mobile app. No fine-tuning. No more than 10 topics. No v0 or externally generated UI. Voice input is a Phase 3 stretch ONLY. **Characters: fixed roster of 3 (max 4) presets — NO user-created custom personas** (free-text personas open safety/prompt-injection surface we can't harden in 4 days; roadmap item, and the README should say exactly that — judges reward safety awareness under the Design criterion).

## 8. Risks & Pre-decided Responses

- **Credits run out** → check Settings → Usage daily; Auto top-up OFF; if low by Phase 2, merge Evaluator + Detector into one call rather than stop building.
- **Structured outputs misbehave** → JSON mode + zod validation + one retry; log failures.
- **Codex thread gets long/messy** → acceptable; the rule is core functionality stays in the primary thread. Significant side threads get a CODEX_LOG.md note.
- **Scope creep** (known personal risk) → any feature not in this file requires deleting one that is.
- **Pilot consent friction** → guardians asked in Phase 0, not Phase 3.

## 9. Per-Phase Rituals

Commit at least every 2 hours with descriptive messages (in-period evidence). One CODEX_LOG.md paragraph per Codex session. Screen-record impressive Codex moments immediately.
