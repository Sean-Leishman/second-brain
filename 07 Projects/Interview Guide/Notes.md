---
title: Interview Guide
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
status: Active
summary: Branching interview script for C++ roles on the time-series DB team, all levels.
links:
  - "[[Storage Engines]]"
  - "[[OS and Linux]]"
  - "[[Concurrency and Hardware]]"
  - "[[C++ Memory and Language]]"
  - "[[General Databases]]"
  - "[[Python and Rust]]"
  - "[[Coding Exercises]]"
  - "[[Short C++ Questions]]"
cssclasses:
  - center-images
  - status-tag
---
> [!note]+ **Properties**
> **Created:** 2026-12-05
> **Status:** #Working
> **Tags:** #interview
---

# Interview Guide

## Overview

- C++ candidates, every level; team builds data infrastructure (storage, middleware, databases)
- Every chain has entry levels A/B/C and branches on answers and CV

## Notes in this project

| Note | Guide sections | What's in it |
| --- | --- | --- |
| [[Interview Process — Short Version]] | All | The process on one page: prepare, discuss rather than quiz, calibrate by experience, write up |
| [[Quick Script]] | All | The whole interview (no coding) on one page, for use in the room |
| [[Storage Engines]] | 2 | Storage engines and distributed data chain (always run) |
| [[OS and Linux]] | 3 | ./app to segfault chain |
| [[Concurrency and Hardware]] | 4, 12 | Race to memory order chain, plus CPU-level model answers with code |
| [[C++ Memory and Language]] | 5 | Ownership, build and link, object model |
| [[General Databases]] | 6 | Indexes, B-trees, transactions, scale |
| [[Python and Rust]] | 7 | One optional question if the CV shows it |
| [[Coding Exercises]] | Exercise pages | Our own exercises: which to use, level targets |
| [[Timer Scheduler]] · [[Object Cache]] · [[Event Bus]] · [[Rate Limiter]] · [[String Interner]] · [[Bounded Queue]] · [[Record Reader]] · [[Join Two Inputs]] · [[Retry With Backoff]] · [[Write All and Read Full]] · [[Undo and Redo]] | Exercise pages | One note each: what to say, our solution per stage, other designs, what to ask |
| [[Short C++ Questions]] | 11 | Counter, ScopeGuard, UniqueFd, Singleton, mini shared_ptr, spot the bug |

**Code:** every exercise page has the full solution for each stage, written and tested under ASan, UBSan and TSan with clang++.

## Start here how the interview runs

- Same parts, same order, every candidate: scores comparable across interviewers
- Only two choices: **level** (A/B/C, sets chain entry) and **second chain**

### Before the interview
*5 minutes*
1. **Provisional level from CV:** A 0–2 years, B 2–6, C 6+ or systems-heavy CV
2. **Second chain:** routing table in [[07 Projects/Interview Guide/Notes|Section 1]]
3. **One project** to dig into; **one vague claim** to get numbers for ("low latency", "40% faster")

```mermaid
flowchart TD
  P["Before: provisional level A/B/C from CV years,<br/>pick second chain, project, vague claim"] --> I[Intro 0-5 min]
  I --> CV["1. CV 5-13 min"]
  CV --> L{"Confirm level"}
  L -->|"only 'we' or no numbers"| D[Down one level]
  L -->|"B with real numbers + full bug story"| U[B up to C]
  L -->|otherwise| K[Keep level]
  D & U & K --> S["2. Storage engines 13-22 min<br/>start at level's entry step"]
  S --> C2["Second chain 22-30 min<br/>Sections 3-6"]
  C2 --> X["Coding 30-55 min<br/>A QueryTable, B k-way merge, C async logger"]
  X --> Q[Their questions]
```

- In a chain: **Right** → next step · **Stuck** → one rescue question, then chain ends · **Finished** → stretch question · **Time up** → move on
- Record last step reached and hints needed

### Running order

| Time | Part | What you do |
| --- | --- | --- |
| 0–5 min | Intro | 90-second pitch and format (Selling the role). "I'll keep pushing deeper until we hit something you don't know. That's normal." |
| 5–13 min | 1. CV | Dig into the project; confirm or change level (rule below) |
| 13–22 min | 2. Storage engines | Always; level's entry step; order vs second chain: The story |
| 22–30 min | Second chain | One of Sections 3–6, chosen beforehand; + one Section 7 question only if CV shows Python/Rust |
| 30–55 min | Coding (Section 8) | Timer scheduler, every level; stages scale A to C |
| 55–60 min | Their questions | — |

### Confirming the level after Section 1
- **Down one:** still can't say what they built after the 1a follow-up, or no numbers for any claim in 1c
- **B up to C:** real numbers with a method in 1c and a full bug story in 1d
- **Otherwise keep it.** No more changes during chains: last step reached does the levelling

### Where each chain starts and how far each level should get

| Chain | A starts | B starts | C starts | A should reach | B should reach | C should reach |
| --- | --- | --- | --- | --- | --- | --- |
| 2. Storage engines | 2.1 | 2.2 | 2.3 | 2.3 | 2.5 | 2.7, then the stretch |
| 3. OS and Linux | 3.1 | 3.2 | 3.3 | 3.3 | 3.4 and 3.5 | 3.5 and the level C extras |
| 4. Concurrency | 4.0 | 4.2 | 4.3 | 4.3 | 4.4 | 4.5 |
| 5. C++ | 5A.1 | 5A.1 | 5A.2 | 5A.1, then 5B.1 or 5C.0 | 5A.2, then 5B.2 or 5C.1 | 5A.3, then 5C.2 or 5B.3–5B.4 |
| 6. Databases | 6.0 | 6.2 | 6.3 | 6.3, plus 6.6 | 6.4 | 6.5 level C |
| Coding (timer scheduler) | Stage A | Stage A | Stage A | Stage A, perhaps with a hint | Stages A and B on their own | Through stage C, and talks through the worker thread |

- **Alternate** steps (3.6, 3.7, 3.8, 4.6–4.9): replace the chain's last step when the CV fits better, or fill spare time
- Section 6: skip 6.3 if Section 2 already reached 2.3

### Moving through a chain
- Each step: bold question, one branch per kind of answer; ask the question in the matching branch
- **Right →** gave the bracketed answer: ask its follow-up, then next step
- **Named wrong answer** (e.g. **"Yes, every update" →**): question that lets them self-correct; if they do, treat as Right
- **Stuck →** rescue question once. Got there: carry on. Not: chain ends, record last step, next part
- **Bonus:** detail beyond the level; counts only unprompted (strongest signal)
  - Probes in order: Ask = question, Answer = what a strong answer covers, Leads to = follow-up it opens
  - Prompted answer = ordinary step, not bonus

**Leave a chain**, whichever comes first:
1. Stuck after the rescue question
2. Time's up for that part: record last step, move on
3. Chain finished: stretch question (table below) until time runs out

- Level C misses the C-entry step: drop back one step without comment, carry on
- Record **last step reached** and **which steps needed a hint**: the levelling signal, and what the scorecard (Section 9) asks for

### The story how the parts connect

```mermaid
flowchart TD
  CV["1. CV: what did they build?"] --> Q{"Does their project<br/>give a hook for the chain?"}
  Q -->|yes| P["Open from their project<br/>(hook table below)<br/>order = whatever the project suggests"]
  Q -->|no| OS
  subgraph PS["Program story (fallback order)"]
    direction TB
    OS["3. OS<br/>start the program"] -->|"it's running and has memory:<br/>now it creates objects"| CPP["5. C++<br/>its objects"]
    CPP -->|"two threads use<br/>those objects"| CON["4. Concurrency<br/>its threads"]
    CON -->|"it all dies with the process:<br/>the data must survive"| ST["2. Storage engines<br/>its data survives"]
    ST -->|"lookups by key only:<br/>now a slow SQL query"| DB["6. Databases<br/>querying the data"]
  end
  P --> CODE
  DB --> CODE["Coding: timer scheduler<br/>'things need to happen later'"]
  ST -.->|"if Databases isn't the second chain"| CODE
```

- Only two chains: Storage engines (always) plus the CV-chosen one; skip boxes you aren't running
1. **Start from their project.** [[07 Projects/Interview Guide/Notes|Section 1]] says what they built; open each chain with the hook below ("You said your service kept its data in Postgres..."). Project touches both chains: order it suggests
2. **Nothing to hook on (grad, or work far from this team's): life of a program.** 3. OS → 5. C++ → 4. Concurrency → 2. Storage engines → 6. Databases → coding. Second chain goes **before** Storage if OS, C++ or Concurrency; **after** if Databases
3. **Callback** steps reuse the candidate's earlier answers

| Chain | Hook from their project | Opener from the program story |
| --- | --- | --- |
| 2. Storage engines | "What did your service keep its data in, and why that one? Let's look at how a store like that works underneath." | "The program's data has to survive a restart. What's the simplest way to keep it?" (2.1) |
| 3. OS and Linux | "How was your service started and deployed? What happened when it crashed?" | "Let's start the program. You type ./app and press Enter..." (3.1) |
| 4. Concurrency | "How many threads did it run, and what did they share?" | "The program now has two threads, and both add to one counter." (4.1) |
| 5. C++ | "Which part was C++, and how did you manage memory there?" | "The program creates objects as it runs. How do you make sure they're freed?" (5A.1) |
| 6. Databases | "What database did it use, and was a query ever slow?" | "The program's data is now in a SQL database, and one query got slow." (6.2) |

**Handovers in the program story**

| From → to | Say |
| --- | --- |
| OS → C++ | "The program is running and has its memory. Now it creates objects in that memory. How do you make sure they're freed?" |
| C++ → Concurrency | "Two threads now use those objects at the same time. Start simple: they both add to one counter." |
| OS or Concurrency or C++ → Storage | "All of this lives in memory and dies with the process. The data has to survive a restart. What's the simplest way to keep it?" |
| Storage → Databases | "Your key-value store can only look things up by key. Now the data is in a SQL database, and one query got slow." |
| Any chain → coding | "Programs like this need things to happen later: timeouts, retries, expiry. Let's build the piece that does that." (the timer scheduler) |

### Rules while running it
- One question at a time, spoken; nothing on screen until coding
- Concrete numbers ("two threads, a million times each"), not abstractions
- Reuse their words: "You mentioned locks. When would a lock be slow?"
- Credit working it out: reasoning to copy-on-write beats naming it
- Record **last step reached** and **whether it needed a hint**
- **Discussion first (team guidance, 2026-12):** prefer each step's *Discussion opener* (a situation asking for a decision) to the quoted question
  - Then why, what else, what it costs, what if; bullets = what a good discussion covers
  - Score decisions and trade-offs, not terms
- **Follow the story:** they mention a later step's topic (copy-on-write in 3.1) → "good, we'll come back to that", note their words; later step opens "Earlier you said..." (**Callback** steps)
- **Tell them the shape:** "We'll talk about your project, then two technical topics, then write some code."
  - Firm time boxes, hidden edges: end each part on a handover line, not "let's stop there"
  - Mark one switch out loud: the move to coding
  - Off-plan but interesting: note it, come back

### When they do not know a subject
- **Don't react:** face and tone carry into the next answer
- **Never seen it / rusty / bluffing:** note and move on / one nudge (rescue question) / one concrete follow-up ("How would you check that?"): bluffs fall apart, honest uncertainty doesn't
- **Invite reasoning:** "No problem. How would you guess it works?" Often better signal than recall
- **Teach one fact, then test it:** "A B-tree keeps sorted keys in wide nodes, one disk page each. Given that, why is it good for range queries?" Measures learning speed
- **One rescue, then move on.** Whole chain unfamiliar: switch to the route table's chain; find where knowledge stops, don't fail them repeatedly
- **Reward honesty:** "I don't know, but I'd check X" is good; confident wrong answer is the red flag
- **Score fairly:** specialist gaps set the level; core gaps (basic C++ ownership, what a race is) are real signal
- **Move on positively:** "That's past what we need here. Let's look at..."

### Stretch questions when a topic finishes early
- Don't move on while time remains; past the senior bar, so reaching one is strong; missing one never counts against

| Topic | Stretch question | Listen for |
| --- | --- | --- |
| 2. Storage engines | "An LSM store's reads got slow after a burst of writes. Why, and what do you tune?" | Compaction behind → each read checks many files; Bloom filters and false-positive rate; levelled vs size-tiered; compaction throughput; write stalls |
| 2. Storage engines | "How does Raft elect a leader, and why can't an old leader commit once a new one is elected?" | Terms, majority votes; committed = stored on a majority; any majority overlaps the new leader's voters → stale leader can't reach one |
| 3. OS and Linux | "You mmap a file and another process truncates it. What happens when you read it?" | SIGBUS: page mapped, nothing behind it |
| 3. OS and Linux | "Walk me through a context switch." | Timer interrupt, save registers, scheduler, switch page tables (CR3), TLB cost; threads cheaper than processes |
| 4. Concurrency | "Design a lock-free single-producer, single-consumer queue. Where do acquire and release go?" | Head written only by consumer, tail only by producer; release on publish, acquire on read; head and tail on separate cache lines |
| 4. Concurrency | "What is the ABA problem?" | CAS succeeds on a value that changed and changed back; fixes: tagged pointers, hazard pointers, epochs |
| 5. C++ | "make\_shared does one allocation. What's the downside?" | Object memory not freed until the last weak\_ptr is gone too |
| 6. Databases | "How do readers avoid blocking writers?" | MVCC: versioned rows, snapshot reads, vacuum/GC |

## Selling the role the introduction and the close

- Candidates judge us too; good ones have other offers
- Three places: short pitch at start, longer at end, how well the interview is run
- **Fill in every \[bracketed\] item once, as a team**, so everyone tells the same true story

**Principles**
- **Short at start (90 s), longer at end** when you know what they care about
- **Specific beats impressive:** "\[2 TB\] a day, queries that must answer in \[50 ms\]", not "cutting-edge"
- **Tailor** to the CV (table below)
- **Honest about hard parts;** never overpromise scope, promotion or tech choices
- **The interview is the pitch:** on time, prepared, conversational, credit good reasoning

**The 90-second opener** (own words)
1. **Who we are.** "\[Company\] is \[one sentence: what the firm does, and how big it is\]."
2. **What the team does.** "Our team builds \[the system, in one sentence: what comes in, where it's stored, and who uses it\]."
3. **Why it's interesting.** "\[Scale: X TB a day, Y years of history, Z queries a day.\] \[Latency: what must be fast, and how fast.\] Our users sit \[down the corridor\], so you see your work used the same week."
4. **What you'd work on.** "In your first months you'd probably \[one concrete example: speed up compaction / build a feature in the query layer / ...\]."
5. **The format.** "Today: about 8 minutes on your experience, two technical topics, then some coding. I'll keep pushing deeper until we hit something you don't know. That's normal, and it's how we find your level."

**What to stress for different candidates**

| Their background | Lead with |
| --- | --- |
| Low-latency, trading, embedded | \[Latency targets, hot-path C++, measuring with real numbers\] |
| Distributed systems, infrastructure | \[Data volumes, how the system scales, running it in production\] |
| Databases and storage | \[Storage engine work: file formats, compaction, indexing\] |
| SDKs and libraries | \[The middleware's API and the number of teams that build on it\] |
| Graduates and juniors | \[Mentoring, code review, how fast new joiners ship to production\] |
| Mostly Python | \[Where Python sits in our stack, and the support for growing in C++\] |

**Answers to have ready** (agree as a team)

| They ask | Our answer |
| --- | --- |
| What does the team look like? | \[Size, roles, who they'd work with day to day\] |
| What's the tech stack? | C++ \[standard\], \[build system\], \[messaging, storage formats, databases\], \[Python where\], \[OS, cloud or on-premise\] |
| How is work planned and reviewed? | \[Planning cadence, code review, testing, CI\] |
| Is there on-call? | \[How it works, how often, how bad it really is\] |
| How do people grow here? | \[Levels, promotions, learning budget, who mentors\] |
| Remote or hybrid? | \[Policy\] |
| What's hard right now? | \[One or two honest, interesting problems\] |
| Why did you join, and why do you stay? | Each interviewer prepares their own true answer |

**Don't:** overpromise scope, titles or timelines; criticise other teams or companies; share confidential numbers beyond the above; discuss salary (recruiter).

**The close (last 2–3 min):** thank them; next steps and when they'll hear \[timeline\]; if strong, one specific thing you liked ("your answer on fsync was exactly the thinking we need").

## 1. CV and routing
*8 minutes*
- Two jobs: what they really built; entry level and second chain
- Before: one project, two vague phrases to quantify

**Opener:** "Pick the project you're proudest of. In one minute, what did it do and who used it?"

**1a. Ownership.** "Which part did you build yourself?"
- Clear "I", specific component → 1b
- Only "we" → "If you'd left the team, what wouldn't exist?" Still vague: cap entry at B

**1b. Data flow.** "Talk me through it: where does the data come in, and where does it go?"
- Clear pipeline, components named → 1c
- Vague → "What's the first thing that happens when a request arrives?"

**1c. Numbers.** "You wrote '\[low latency / 40% faster / large scale\]'. What were the numbers, and how did you measure them?"
- Real figures plus method (p99 in production with a histogram) → strong sign for C
- "It felt faster" / no numbers → note; warning sign for C

**1d. Hardest bug.** "What was the hardest bug you fixed there?"
- Full story (symptom, guess, tool, root cause) → "What would you do differently now?"
- Generic → "What tool did you use to find it?"

**1e. Reflection (level C only).** "What design decision would you change, and what did it cost you?"

### Probing the CV
**Before:** one project to go deep on; circle vague phrases ("involved in", "helped with", "worked on", numbers with no method, long tech lists); one numeric claim and one listed skill to check.
- **Depth over breadth:** 4–5 follow-ups on one project; rehearsed answers run out ~two levels down
- **"I" vs "we":** "Which part did you build yourself?" → "If you'd left the team, what wouldn't exist?"
- **Specifics:** component names, data sizes, rates, latency, team size, duration; builders know their numbers roughly
- **Test the numbers:** "40% faster: measured how? p50 or p99? Compared with what? What changed?"
- **Decisions:** "What else did you consider? Why not that? What would you do differently now?" Clearest senior/junior split
- **Failure:** hardest bug, outage; real story has symptom, wrong guess, tool, root cause
- **Listed skills fair game:** "You list Kafka. What happens when a consumer in a group dies?"
- **Reuse their words:** "You said 'eventually consistent'. Eventually how long, and what did a reader see meanwhile?"
- **Inflated CV signs:** vague after two follow-ups on own project; no numbers even roughly; story changes on re-ask; all credit to "the team" or blame on others
- **Be fair:** confidential work → orders of magnitude OK; juniors → university or side project, probed as deeply; "Help me understand..." not "Prove it"

### When they describe a system
Pick what follows from their last answer; not all needed.
1. **Boundaries.** "Where does the data come from, and who uses the result?"
2. **Follow one piece of data.** "Take one message or request and walk it through, step by step." Each step names a real component and format; exposes hand-waving fastest
3. **Their part.** "Which box did you build? What did you inherit, and what did you change?"
4. **Numbers.** Volume, rate, peak; p50 and p99; machines; team size. "Where's the bottleneck?"
5. **Why this design.** "Why Kafka, not a database table? Why that format? What else did you consider? What would you change?"
6. **Failure.** "This box dies. What happens to data in flight? How would you notice? What was the worst outage?" Want: retries, idempotency, replay, alerts
7. **Consistency.** "Can a reader see half an update, or the same message twice? What if two writers touch the same thing?"
8. **Growth.** "What breaks first at ten times the load?"
9. **Running it.** "How is it deployed and rolled back? What do you monitor?"
10. **Hand over to a chain.** Batching and crashes → Storage engines 2.2–2.4; a lock → Concurrency; crash story → OS 3.4

- **Really know it:** unasked numbers, rejected trade-offs, a specific failure, honest "that was another team"
- **Don't:** stays at "microservices and Kafka", can't follow one piece of data, design was "just how it was done"

### If they mostly built SDKs or libraries
Users are programmers: same depth, different things.
1. **Users.** "Who called your library, how many, and how did you learn what they needed?"
2. **Follow one call.** "Walk one API call from the user's code to the result."
3. **API decisions.** Why that signature; who allocates/frees across the boundary; error reporting (exceptions, error codes, std::expected; caller in C or Python?); which thread runs user callbacks, can a callback call back in
4. **Compatibility (senior).** "How did you version it, and what counts as a breaking change? What breaks binary compatibility without breaking the source?"
   - Breaks ABI: adding a data member or virtual function, changing an inline function, std types across libraries built with different versions
   - Avoided by: pimpl (5B.5), extern "C" boundary, hidden symbols (-fvisibility=hidden), deprecate before removing
5. **Shipping.** Static or shared; consumed how (CMake package via find\_package, vcpkg, Conan); which compilers and platforms, how all tested
6. **Performance.** "What does one call cost? Does it allocate on the hot path? How did you measure?"
7. **Bugs from the field.** "The hardest bug a user reported: how did you reproduce it without their code?"

**Routing:** second chain C++ (5A ownership across a boundary, 5B build and ABI, 5C vtables, 5D.4 API design). Storage engines still runs, usually from the program-story opener. Coding: event bus (a small library).

### Choosing the route

| CV signal | Entry level | Second chain after [[Storage Engines|Section 2]] |
| --- | --- | --- |
| Grad, or less than 2 years | A | C++ memory ([[C++ Memory and Language|Section 5]]) |
| Low-latency, trading or embedded work | B or C | Concurrency ([[Concurrency and Hardware|Section 4]]) |
| Systems, Linux, infra or on-call | B or C | OS / Linux ([[OS and Linux|Section 3]]) |
| Backend services with SQL or NoSQL | B | Databases ([[General Databases|Section 6]]) |
| Mostly Python or Rust, some C++ | A or B | C++ memory ([[C++ Memory and Language|Section 5]]), plus one question from [[Python and Rust|Section 7]] |
| SDKs or libraries used by other developers | B or C | C++ ([[C++ Memory and Language|Section 5]]: 5B build and ABI, 5D.4 API design); event bus for coding |

**Bridge into the chains:** open from their project (hooks in The story); nothing to hold on to → program-story openers, in that order.

## 9. Scorecard and levelling

Score what they reached, not overall impression. Copy per candidate, fill in during the interview.

| Section | Entry level used | Last step reached | Hints needed (which steps) | Bonus said unprompted | Evidence (one line) |
| --- | --- | --- | --- | --- | --- |
| 1. CV |  |  |  |  |  |
| 2. Storage engines |  |  |  |  |  |
| Second chain: |  |  |  |  |  |
| 7. Python or Rust (optional) |  |  |  |  |  |
| 8. Coding: |  | Stage 1 / 2 / 3 / 4 |  |  |  |

**Expected depth by level**

| Level | CV | Chains | Coding | Habits |
| --- | --- | --- | --- | --- |
| Junior | Can explain their own part clearly | Steps 1–3, reasons out loud when stuck | Stage 1, with hints | Picks a sensible simple version |
| Mid | Numbers for at least one claim | Steps 4–5 and knows the standard terms | Stages 1–3 on their own | Names structures (B-tree, WAL, heap) |
| Senior | Real numbers, trade-offs, what they'd change | Whole chain, adds bonus details unprompted (padding, endianness, MESI, page cache) | All four stages, leads the threading discussion | States trade-offs unprompted (write vs read amplification, consistency vs latency), handles failure and races without prompting |

**Red flags at any level:**
- Can't explain own past work; talks in circles
- Vague after two follow-ups on own project
- Blames others for every problem

**Write-up template**
1. **Route:** entry level, chains run, coding exercise
2. **Did on their own:** steps reached without help
3. **Did after a hint:** which hint, how quickly used
4. **Never reached:** next step in each chain
5. **Not vague grades:** what a strong answer would have been ("partition by query pattern, by day", not "fine but not amazing")
6. **Outcome, one line per level:** "Senior: No. Mid: Yes, because…"

---

[[Quick Script|Quick Script]] →

**Overview** · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
