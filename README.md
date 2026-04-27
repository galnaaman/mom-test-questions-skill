# Mom Test Questions — Manus Skill

A [Manus](https://manus.im) skill for generating, evaluating, and improving customer interview questions based on **The Mom Test** by Rob Fitzpatrick.

> *"Talk about their life instead of your idea. Ask about specifics in the past instead of generics or opinions about the future. Talk less and listen more."*
> — The Mom Test, Rob Fitzpatrick

---

## What This Skill Does

Once installed, this skill enables Manus to:

1. **Generate** a structured question set for any customer segment and problem domain — Opening, Core, Digging, and Closing questions, each annotated with the signal it surfaces.
2. **Evaluate** an existing list of interview questions and rate each one as `PASS`, `FLUFF RISK`, or `FAIL`, with improved rewrites for every bad question.
3. **Prepare** a full conversation brief — learning goals, best guesses, a casual opener, tailored questions, and a target commitment to aim for.

---

## How to Install

### Option 1 — Install via Manus UI
Download the `.skill` file from the [Releases](../../releases) page and add it to your Manus skills library.

### Option 2 — Clone and add manually
```bash
git clone https://github.com/galnaaman/mom-test-questions-skill.git
cp -r mom-test-questions-skill/skills/mom-test-questions ~/.manus/skills/
```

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

## The Mom Test — Core Rules

1. Talk about **their life**, not your idea
2. Ask about **specifics in the past**, not generics or opinions about the future
3. **Talk less, listen more**

---

## Example Usage

**Prompt:** *"Help me prepare questions to interview small business owners about their invoicing pain points."*

Manus will generate a structured question set like:

**Opening**
- "Walk me through how you typically handle invoicing for a new client." *(maps baseline workflow)*
- "Tell me about the last time an invoice caused you a headache." *(anchors to past specifics)*

**Core**
- "Why do you handle it that way instead of using software?" *(surfaces root motivation)*
- "What are the implications when an invoice goes unpaid or gets delayed?" *(separates real pain from tolerable annoyance)*
- "What else have you tried to fix this?" *(reveals commitment level)*
- "How much time per week does invoicing take you, and what does that cost?" *(price anchor)*

**Closing**
- "Who else should I talk to about this?"
- "Is there anything else I should have asked?"

---

## Credits

Based on **The Mom Test** by [Rob Fitzpatrick](https://twitter.com/robfitz) — [momtestbook.com](http://momtestbook.com).
Skill created with [Manus](https://manus.im).
