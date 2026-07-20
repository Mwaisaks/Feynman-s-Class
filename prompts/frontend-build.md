# Codex Prompt — Feynman's Class: Frontend Build

Build the complete frontend for **Feynman's Class**, a web app where students learn by teaching. Everything below describes what the product is and how it must function. Visual design decisions (layout aesthetics, colors, typography, illustration style) are yours to make — choose what best serves the experience described.

## What this product is

Feynman's Class inverts tutoring: instead of an AI explaining things to a student, the **student teaches an AI learner character who knows nothing about the topic**. The character asks naive questions, gets confused by unclear explanations, and only "learns" what the student successfully teaches. Behind the scenes, AI evaluates each explanation, detects the specific misconception behind errors, and steers the character's next question to expose gaps. The session ends with the character sitting a mini-exam **using only what the student taught** — if the character fails a question, the student sees exactly where their own understanding was incomplete. It operationalizes the Feynman technique: you only truly understand what you can explain simply.

Primary audience: Kenyan secondary-school students (KCSE/CBC syllabus), mostly on mobile phones. No accounts — a student lands and starts teaching within seconds.

## Screens and flows

**1. Landing.** Communicates the flip ("Don't get taught. Teach.") and lets the user start immediately — one primary action, no signup.

**2. Character select.** A roster of three learner characters, each with a name, short personality description, and a hint at how they challenge you differently:
- **Benji** (default) — a curious 10-year-old who asks "why?" endlessly; forces causal depth and simple words.
- **Tibo the Robot** — hyper-literal; takes every word exactly as said; catches vague or imprecise language.
- **Shosho Grace** — a warm grandmother relearning school topics; needs everyday, relatable analogies.

**3. Topic select.** Topics grouped by subject (Biology, Chemistry, Physics, Mathematics). Each topic shows its title and how many sub-concepts it contains (e.g., "Osmosis — 5 concepts"). Selecting a topic starts a session with the chosen character.

**4. Teaching session (the core screen).** A conversation between the character and the student:
- The character opens by introducing themselves and asking to be taught.
- The student writes explanations in a multi-line input and sends them.
- The character responds in persona: follow-up questions, confusion, delight when something clicks.
- A **progress indicator** shows sub-concepts for this topic and each one's mastery state (not started / in progress / mastered).
- The character has a visible **emotional state** that changes with the conversation: idle, confused, lightbulb (got it!), proud, sleepy, exam-nervous.
- When a misconception is detected, it is surfaced explicitly and distinctly from normal chat — a callout naming the misconception (e.g., "Misconception spotted: water moves toward more water") alongside the character's in-persona confused question.
- When all sub-concepts are mastered (or the student chooses to stop), the student can send the character to their exam.

**5. The character's exam.** A transition ("Benji is walking to the exam room…"), then the character answers 3–5 exam-style questions one at a time. Each question resolves to a verdict the student can see:
- answered correctly, citing what the student taught;
- answered wrongly (because the student taught it wrongly — show the link);
- couldn't answer ("you never taught me this part");
- answer struck by a verifier because the character used knowledge the student never provided.
Ends with the character's score.

**6. Report card.** A summary the student could show a teacher or parent: mastery map of sub-concepts, misconceptions caught during the session (each named, with the student's own phrase that triggered it), the exam result question-by-question, and a "what to revise" list. Include actions to share a link to the report and to print it. From here: teach the same topic again, pick a new topic, or try a different character.

## Functional requirements

- **Mock everything behind a typed API layer.** No real AI calls yet. Create a single client module (e.g., `lib/api.ts`) with typed functions for: fetching topics, starting a session, submitting an explanation (returns character reply + evaluation + optional misconception + updated mastery), running the exam (returns per-question verdicts), and fetching the report. Return realistic hard-coded mock data with simulated latency (500–1500 ms) so all loading states are real. **The TypeScript interfaces in this layer are the API contract** — the backend will be built to match them, so make them thoughtful and complete.
- **Mobile-first, responsive.** Most users are on low-end Android phones; the teaching session must be fully usable one-handed on a small screen, and it should also look intentional on desktop.
- **Loading, error, and retry states** for every mocked call; the app must never dead-end on a failure.
- **Session state** held client-side (anonymous session ID; no auth anywhere).
- **Accessibility basics:** keyboard navigable, labeled inputs, sensible focus handling in the conversation flow, character emotional states conveyed by text as well as imagery.
- **Character visuals:** each character needs a visual representation with the six emotional states listed above. Implement these as lightweight inline SVG (or similar) with a simple state-switching mechanism — expressive but not heavy animation.

## Stack

Next.js 15 (App Router), TypeScript, Tailwind CSS. No additional UI component libraries unless there's a strong functional reason. Keep the bundle lean for slow connections.

## Explicitly out of scope for this build

Real API/AI calls, authentication, teacher dashboards, user-created custom characters, voice input, multi-language. Do not build placeholders for these.

## Done means

`npm run dev` gives a working app where I can go landing → pick Tibo → pick Osmosis → teach through a mocked conversation with mastery progress and at least one mocked misconception callout → send him to the exam → watch mocked verdicts resolve → see the full report card — all with real loading states, on a phone-sized viewport, with zero console errors.