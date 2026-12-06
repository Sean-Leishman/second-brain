---
title: Interview Process — Short Version
created: 2026-12-06
tags:
  - project
  - interview
visibility: public
summary: One page to run the interview - prepare from the CV, discuss rather than quiz (a prompt, then why / what else / what it costs / what if), calibrate by experience, and write up decisions and trade-offs rather than impressions.
links:
  - "[[07 Projects/Interview Guide/Notes|Interview Guide]]"
  - "[[Quick Script]]"
  - "[[Coding Exercises]]"
cssclasses:
  - center-images
  - status-tag
---
> [!note]+ **Properties**
> **Created:** 2026-12-06
> **Status:** #Working
> **Tags:** #interview

# Interview process: short version

One-page version of [[07 Projects/Interview Guide/Notes|Notes]].

## Before
*15 minutes*
1. CV: **one project** to go deep on; **two vague phrases** to quantify ("improved performance 40%")
2. **Entry level** (A/B/C) per chain and **second chain**, from what the CV shows and doesn't
3. **What can't the CV tell me, and does it matter for this role?** Spend time there; confirm known strengths fast
4. Short private prep note per candidate (route, CV prompts, what to watch). Never commit it anywhere public

## Format
*About 55 minutes*

| Time | Part | Prompt style |
| --- | --- | --- |
| 2 min | Intro and team pitch | |
| 12 min | **Their design** | "Walk me through how it was designed and the main decisions. Which were yours?" |
| 15 min | **A scenario or a chain** | Small concrete job, constraints given ("2 TB of logs, one machine, 64 GB of RAM: count per customer"), or a guide chain via its discussion openers |
| 20 min | **Coding** ([[Coding Exercises]]) | "How would you design it, and why that data structure?" Then code |
| 5 min | Their questions, closing pitch | |

## Discussion not a quiz
- Ask for a **decision in a situation**, not a definition
- Each chain step: *Discussion opener*; bullets under it = what a good discussion covers
- After any decision, pick a lever:
  - **"What else did you consider? Why not that?"**
  - **"What did that cost you?"**
  - **"What breaks first?"** / "What happens if it fails halfway?"
  - **"What would change if…"** 10× the data · much fresher results · one machine instead of a cluster · no framework available
  - **"What would you do differently now?"**

**Theory question → discussion:**

| Pattern | Theory | Discussion |
| --- | --- | --- |
| Definition → situation | "What is a WAL?" | "Power fails halfway through a write. What do you want to be true afterwards, and how?" |
| Compare → choose | "LSM vs B-tree?" | "A firehose of writes, and a read-mostly catalogue: what for each, and what do you give up?" |
| Mechanism → experience | "How does the page cache work?" | "Your job ran in 10 minutes the second time and an hour the first. Why?" |
| One answer → change a constraint | "Which isolation level stops lost updates?" | "Two withdrawals hit one account at once. What goes wrong?" Then: "a million a second" |
| Code → decide first | "Implement X." | "How would you design X?" Then code |

- **Keep the depth:** one thread down, "why" on whatever they skim
- **Stuck:** narrow to a choice ("memory or disk here?"), don't give the answer
- **Small scenarios:** constraints up front, spoken, no boxes and arrows

## Calibrating by experience

| | Early career | ~5–10 years | 15+ years, several companies |
| --- | --- | --- | --- |
| Their own work | Explains their part clearly | Knows the numbers, failure modes and why it was built that way | Same, across more systems |
| Trade-offs | Reasons out loud when prompted | **Names the rejected option and its cost unprompted** | Compares approaches from different places |
| Scope | A component | A system or project; maybe led a migration | Several teams; sets direction |
| Don't penalise | Gaps outside their work | Having seen one company's way of doing things | |

- ~5–10 years at one large company: **"what would you do without your company's framework?"**

## Scoring and write-up
Score what they **reached**, not overall impression (scorecard: [[07 Projects/Interview Guide/Notes|Notes]] section 9).
- **Route taken**
- **Decisions they owned**, with the rejected option
- **Trade-offs raised unprompted**
- **Needed a lever or hint for** (which, how fast used)
- **Never reached** (next step in each part)
- **Coding:** stage reached; ownership, copies, locking
- **Outcome, one line per level:** "Senior: No. Mid: Yes, because…"

## Watch for in yourself
- Hinting too early; steering back to theory; big-company halo; the clock
- Note where they stopped, not right/wrong ticks
