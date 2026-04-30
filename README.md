# Mom Test Questions — Agent Skill

A skill for generating, evaluating, and improving customer interview questions based on **The Mom Test** by Rob Fitzpatrick.

> *"Talk about their life instead of your idea. Ask about specifics in the past instead of generics or opinions about the future. Talk less and listen more."*
> — The Mom Test, Rob Fitzpatrick

---

## Install

```bash
npx skills add galnaaman/mom-test-questions-skill
```

---

## What This Skill Does

Once installed, this skill enables your AI agent to:

1. **Generate** a structured question set for any customer segment and problem domain — Opening, Core, Digging, and Closing questions, each annotated with the signal it surfaces.
2. **Evaluate** an existing list of interview questions and rate each one as `PASS`, `FLUFF RISK`, or `FAIL`, with improved rewrites for every bad question.
3. **Prepare** a full conversation brief — learning goals, best guesses, a casual opener, tailored questions, and a target commitment to aim for.

---

## Example Usage

**Prompt:** *"Help me prepare questions to interview small business owners about their invoicing pain points."*

Your agent will generate a structured question set like:

**Opening**
- "Walk me through how you typically handle invoicing for a new client." *(maps baseline workflow)*
- "Tell me about the last time an invoice caused you a headache." *(anchors to past specifics)*

**Core**
- "Why do you handle it that way instead of using software?" *(surfaces root motivation)*
- "What are the implications when an invoice goes unpaid or delayed?" *(separates real pain from tolerable annoyance)*
- "What else have you tried to fix this?" *(reveals commitment level)*
- "How much time per week does invoicing take, and what does that cost you?" *(price anchor)*

**Closing**
- "Who else should I talk to about this?"
- "Is there anything else I should have asked?"

---

## The Mom Test — Core Rules

1. Talk about **their life**, not your idea
2. Ask about **specifics in the past**, not generics or opinions about the future
3. **Talk less, listen more**

---

## Skill Structure

```
skills/mom-test-questions/
├── SKILL.md                          # Core skill: workflows and rules
└── references/
    ├── question-bank.md              # Good/bad questions, digging patterns, fluff anchoring
    └── cheatsheet.md                 # Full process checklist, signal symbols, meeting framing
```

---

## Credits

Based on **The Mom Test** by [Rob Fitzpatrick](https://twitter.com/robfitz) — [momtestbook.com](http://momtestbook.com).
