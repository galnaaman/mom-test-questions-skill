---
name: mom-test-questions
description: "Generate, evaluate, and improve customer interview questions using the Mom Test framework by Rob Fitzpatrick. Use when: crafting questions for customer discovery conversations, validating startup ideas, evaluating whether existing interview questions are biased or leading, preparing for user research sessions, or coaching founders on how to avoid false positives in customer conversations."
---

# Mom Test Questions

Generate and evaluate customer interview questions using the Mom Test framework. The core insight: **never ask about your idea — ask about their life**.

## The 3 Mom Test Rules (Apply Always)
1. Talk about **their life**, not your idea
2. Ask about **specifics in the past**, not generics or opinions about the future
3. **Talk less, listen more**

## Workflow

Determine the user's intent and follow the appropriate path:

**Generating questions?** → Follow "Generate Questions" below
**Evaluating existing questions?** → Follow "Evaluate Questions" below
**Preparing for a specific conversation?** → Follow "Conversation Prep" below

---

### Generate Questions

1. Ask the user: what problem/domain are they exploring, and who is the customer segment?
2. Read `references/question-bank.md` for the full question bank and digging patterns.
3. Generate a question set structured as:
   - **Opening** (2–3 questions): Get them talking about their life and current behaviour
   - **Core** (4–6 questions): Dig into the specific problem domain — past specifics, workflow, pain, workarounds, cost
   - **Digging** (2–3 follow-ups): Prepared follow-ups for emotional signals and feature requests
   - **Closing** (2 questions): Always end with "Who else should I talk to?" and "Is there anything else I should have asked?"
4. For each question, briefly note what signal it is designed to surface.

**Output example:**

> **Opening**
> - "What does a typical [relevant task] look like for you?" *(maps baseline workflow)*
> - "Walk me through the last time [problem scenario] came up." *(anchors to past specifics)*
>
> **Core**
> - "Why do you bother doing it that way?" *(surfaces root motivation)*
> - "What are the implications when that goes wrong?" *(separates real pain from tolerable annoyance)*
> - "What else have you tried?" *(reveals commitment level and existing solutions)*
> - "How are you dealing with it now, and what does that cost you?" *(price anchor)*
>
> **Digging (if they mention a feature or react emotionally)**
> - "Why do you want that?" / "Tell me more about that."
>
> **Closing**
> - "Who else should I talk to?"
> - "Is there anything else I should have asked?"

---

### Evaluate Questions

1. Take the user's list of questions.
2. For each question, apply the Mom Test rules and flag:
   - **FAIL** — Asks for opinion, hypothetical, or future intent (e.g., "Would you buy…?", "Do you think it's a good idea?")
   - **FLUFF RISK** — Uses generic or future-tense framing (e.g., "Do you usually…?", "Would you ever…?")
   - **PASS** — Asks about past behaviour, specific events, workflow, cost, or motivation
3. For every FAIL or FLUFF RISK, provide a rewritten version that passes.
4. Read `references/question-bank.md` for bad→good rewrite patterns if needed.

**Output format:**

| # | Original Question | Rating | Issue | Improved Version |
|---|---|---|---|---|
| 1 | "Would you pay $10/month for this?" | FAIL | Hypothetical future intent | "How much do you currently spend solving this problem?" |
| 2 | "Do you usually struggle with X?" | FLUFF RISK | Generic, not past-specific | "When's the last time X came up? Can you walk me through it?" |
| 3 | "Talk me through the last time that happened." | PASS | — | — |

---

### Conversation Prep

1. Ask: Who is the customer segment? What is the top learning goal for this conversation?
2. Generate a short pre-conversation brief:
   - **Top 3 learning goals** (what must be answered by the end)
   - **Best guesses** about what this person cares about (to be tested, not confirmed)
   - **Conversation starter** (casual, not formal — no "thanks for agreeing to this interview")
   - **5–7 core questions** tailored to the segment and goals
   - **Commitment to aim for** (what next step would prove genuine interest?)
3. Read `references/cheatsheet.md` for the full before/during/after process checklist.

---

## Key Rules of Thumb (from the book)

- Opinions are worthless. Only facts and commitments count.
- Anything involving the future is an over-optimistic lie.
- People know what their problems are, but not how to solve them.
- If they haven't looked for a solution already, they won't look for yours.
- Compliments are the fool's gold of customer learning: shiny, distracting, and entirely worthless.
- If you've mentioned your idea, people will try to protect your feelings.
- Ideas and feature requests should be understood, but not obeyed.
- Learning about a customer works better as a quick, casual chat than a long, formal meeting.

## Reference Files

- `references/question-bank.md` — Full question bank: good questions, bad→good rewrites, digging questions, fluff anchoring patterns, commitment signals
- `references/cheatsheet.md` — Full process checklist, signal symbols, meeting framing guide, signs of a good vs. wasted meeting
