---
title: Interview Guide
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
status: Active
summary: Branching interview script for C++ roles on a data-infrastructure team, all levels.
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

Branching interview for C++ candidates at every level on a team that builds data infrastructure (storage, middleware, databases). Every chain has entry levels A/B/C and branches on the candidate's answers and CV.

## Notes in this project

| Note | Guide sections | What's in it |
| --- | --- | --- |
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

## Start here: how the interview runs

Every candidate gets the same parts in the same order. You make only two choices: the candidate's **level** (A, B or C), which sets where each chain starts, and their **second chain**. Everything else is fixed, so scores are comparable across interviewers.

**Before the interview (5 minutes)**

1. **Set a provisional level from the CV:** A for 0–2 years, B for 2–6 years, C for 6+ years or a systems-heavy CV.
2. **Pick the second chain** with the routing table at the end of [[07 Projects/Interview Guide/Notes|Section 1]].
3. **Pick one project** to dig into, and **one vague claim** to ask numbers for ("low latency", "40% faster").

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

Inside every chain: **Right** → next step · **Stuck** → one rescue question, then the chain ends · **Finished** → stretch question · **Time up** → move on. Record the last step reached and the hints needed.

**Running order**

| Time | Part | What you do |
| --- | --- | --- |
| 0–5 min | Intro | The 90-second pitch and the format (Selling the role, below). Say: "I'll keep pushing deeper until we hit something you don't know. That's normal." |
| 5–13 min | 1. CV | Dig into the project. At the end, confirm or change the level (rule below). |
| 13–22 min | 2. Storage engines | Always run. Start at the level's entry step (table below). It can come before or after the second chain: see The story, below. |
| 22–30 min | Second chain | One of Sections 3–6, chosen before the interview. Add one Python or Rust question (Section 7) only if the CV shows it. |
| 30–55 min | Coding (Section 8) | The timer scheduler for every level (Coding exercises pages); its stages scale from A to C. |
| 55–60 min | Their questions | — |

**Confirming the level after Section 1**

- **Move down one level** if they still can't say what they built themselves after the 1a follow-up, or have no numbers for any claim in 1c.
- **Move B up to C** if they give real numbers with a method in 1c and a full bug story in 1d.
- **Otherwise keep the provisional level.** Don't change it again during the chains: the last step reached does the levelling from here.

**Where each chain starts, and how far each level should get**

| Chain | A starts | B starts | C starts | A should reach | B should reach | C should reach |
| --- | --- | --- | --- | --- | --- | --- |
| 2. Storage engines | 2.1 | 2.2 | 2.3 | 2.3 | 2.5 | 2.7, then the stretch |
| 3. OS and Linux | 3.1 | 3.2 | 3.3 | 3.3 | 3.4 and 3.5 | 3.5 and the level C extras |
| 4. Concurrency | 4.0 | 4.2 | 4.3 | 4.3 | 4.4 | 4.5 |
| 5. C++ | 5A.1 | 5A.1 | 5A.2 | 5A.1, then 5B.1 or 5C.0 | 5A.2, then 5B.2 or 5C.1 | 5A.3, then 5C.2 or 5B.3–5B.4 |
| 6. Databases | 6.0 | 6.2 | 6.3 | 6.3, plus 6.6 | 6.4 | 6.5 level C |
| Coding (timer scheduler) | Stage A | Stage A | Stage A | Stage A, perhaps with a hint | Stages A and B on their own | Through stage C, and talks through the worker thread |

Steps marked **alternate** (3.6, 3.7, 3.8, 4.6–4.9) replace the chain's last step when the CV fits them better, or fill spare time. In Section 6, skip 6.3 if Section 2 already reached 2.3.

**Moving through a chain**

Each step is a bold question followed by one branch per kind of answer. Find the branch that matches what they said and ask the question in it.

- **Right →** they gave the answer in brackets. Ask the follow-up under it, then go to the next step.
- **A named wrong answer** (for example **"Yes, every update" →**) asks a question that lets them correct themselves. If they do, treat it as Right.
- **Stuck →** ask the rescue question once. If they get there, carry on. If not, that chain ends: record the last step reached and move to the next part.
- **Bonus** is detail beyond the level. It counts only when they say it unprompted, since that's the strongest signal. Each bonus lists probe questions in order: Ask is the question, Answer is what a strong answer covers, and Leads to is the follow-up it opens. A prompted answer counts as an ordinary step, not a bonus.

**When to leave a chain**, whichever comes first:

1. **Stuck after the rescue question** (above).
2. **Time's up** for that part. Record the last step reached and move on.
3. **They finish the chain.** Use that topic's stretch question (table below) until the time runs out.

If a level C candidate misses the C-entry step, drop back one step without comment and carry on from there. Record **the last step reached** and **which steps needed a hint**. That's the levelling signal, and the scorecard (Section 9) asks for exactly that.

**The story: how the parts connect**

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

Only two chains run: Storage engines (always) plus the CV-chosen one. In the program story the second chain goes **before** Storage engines if it's OS, C++ or Concurrency, and **after** it if it's Databases. Skip the boxes you aren't running.

Each part should feel like the next question in one conversation, not a new topic.

1. **Start from their project.** [[07 Projects/Interview Guide/Notes|Section 1]] tells you what they built. Open each chain from it with the hook in the table below ("You said your service kept its data in Postgres..."). If their project touches both chains, run them in whatever order it suggests.
2. **If their project gives you nothing, tell the life of a program instead.** This is for a grad, or someone whose work is far from ours. Run the chains in this order: start the program (3. OS) → its objects (5. C++) → its threads (4. Concurrency) → its data has to survive (2. Storage engines) → querying that data (6. Databases) → build a piece of it (coding). Storage engines always runs, so the second chain goes before it if it's OS, C++ or Concurrency, and after it if it's Databases.
3. **Inside each chain,** steps marked Callback reuse the candidate's earlier answers.

| Chain | Hook from their project | Opener from the program story |
| --- | --- | --- |
| 2. Storage engines | "What did your service keep its data in, and why that one? Let's look at how a store like that works underneath." | "The program's data has to survive a restart. What's the simplest way to keep it?" (2.1) |
| 3. OS and Linux | "How was your service started and deployed? What happened when it crashed?" | "Let's start the program. You type ./app and press Enter..." (3.1) |
| 4. Concurrency | "How many threads did it run, and what did they share?" | "The program now has two threads, and both add to one counter." (4.1) |
| 5. C++ | "Which part was C++, and how did you manage memory there?" | "The program creates objects as it runs. How do you make sure they're freed?" (5A.1) |
| 6. Databases | "What database did it use, and was a query ever slow?" | "The program's data is now in a SQL database, and one query got slow." (6.2) |

**Handing over between chains in the program story**

| From → to | Say |
| --- | --- |
| OS → C++ | "The program is running and has its memory. Now it creates objects in that memory. How do you make sure they're freed?" |
| C++ → Concurrency | "Two threads now use those objects at the same time. Start simple: they both add to one counter." |
| OS or Concurrency or C++ → Storage | "All of this lives in memory and dies with the process. The data has to survive a restart. What's the simplest way to keep it?" |
| Storage → Databases | "Your key-value store can only look things up by key. Now the data is in a SQL database, and one query got slow." |
| Any chain → coding | "Programs like this need things to happen later: timeouts, retries, expiry. Let's build the piece that does that." (the timer scheduler) |

**Rules while running it**

- One question at a time, spoken, with nothing on screen until coding.
- Use concrete numbers ("two threads, a million times each"), not abstract wording.
- Reuse their words in your next question: "You mentioned locks. When would a lock be slow?"
- Give credit for working something out. Reasoning your way to copy-on-write beats naming it.
- Record the **last step reached** and **whether it needed a hint**. That's the levelling signal.
- **Follow the story.** When a candidate mentions something a later step covers (copy-on-write during fork in 3.1, say), reply "good, we'll come back to that" and note their words. The later step opens with them: "Earlier you said...". Steps marked **Callback** do this.
- **Tell them the shape at the start.** "We'll talk about your project, then two technical topics, then write some code." Keep your time boxes firm but hide the edges: end each part on a handover line, not "let's stop there". Mark one switch out loud, the move to coding, because the mode changes. If they take you somewhere interesting but off the plan, note it and come back.

**When they don't know a subject**

- **Don't react.** The intro already said it's normal. Your face and tone carry into the next answer.
- **Tell apart "never seen it", "rusty" and "bluffing".** Never seen it: note the step and move on. Rusty: one nudge (the rescue question) often brings it back. Bluffing: one concrete follow-up ("How would you check that?"); a bluff falls apart, honest uncertainty doesn't.
- **Invite reasoning.** "No problem. How would you guess it works?" Credit them for reasoning their way towards the answer; it's often a better signal than recall.
- **Teach one fact, then test it.** "A B-tree keeps sorted keys in wide nodes, one disk page each. Given that, why is it good for range queries?" This measures how fast they learn.
- **One rescue, then move on.** Record the last step reached. If the whole chain is unfamiliar, switch to the chain the route table suggests: the aim is to find where their knowledge stops, not to make them fail one topic again and again.
- **Reward honesty.** "I don't know, but I'd check X" is a good answer. A confident wrong answer is the real red flag.
- **Score fairly.** Gaps in specialist topics are how levels are set. Gaps in the core for the role (basic ownership in C++, what a race is) are real signal.
- **Move on positively.** "That's past what we need here. Let's look at..." rather than silence or "OK, never mind".

**When a candidate finishes a topic early.** Don't move on while there's time left. Ask that topic's stretch question below. These go past the senior bar, so reaching one is a strong signal. Not answering one is never held against the candidate.

| Topic | Stretch question | Listen for |
| --- | --- | --- |
| 2. Storage engines | "An LSM store's reads got slow after a burst of writes. Why, and what do you tune?" | Compaction fell behind, so each read checks many files. Bloom filters and their false-positive rate, levelled vs size-tiered compaction, compaction throughput, write stalls |
| 2. Storage engines | "How does Raft elect a leader, and why can't an old leader commit once a new one is elected?" | Terms and majority votes. An entry is committed once a majority stores it, and any majority overlaps the voters who elected the new leader, so a stale leader can't reach one |
| 3. OS and Linux | "You mmap a file and another process truncates it. What happens when you read it?" | SIGBUS, because the page is mapped but has nothing behind it |
| 3. OS and Linux | "Walk me through a context switch." | Timer interrupt, saving registers, the scheduler, switching page tables (CR3), TLB cost, and why threads switch more cheaply than processes |
| 4. Concurrency | "Design a lock-free single-producer, single-consumer queue. Where do acquire and release go?" | The head is written only by the consumer and the tail only by the producer; release on publish, acquire on read; keep head and tail on separate cache lines |
| 4. Concurrency | "What is the ABA problem?" | A compare-and-swap succeeds on a value that changed and changed back. Fixes: tagged pointers, hazard pointers, epochs |
| 5. C++ | "make\_shared does one allocation. What's the downside?" | The object's memory isn't freed until the last weak\_ptr is gone too |
| 6. Databases | "How do readers avoid blocking writers?" | MVCC: versioned rows, snapshot reads, vacuum or garbage collection. |

## Selling the role: the introduction and the close

Candidates are judging us as much as we're judging them, and the good ones have other offers. Selling happens in three places: a short pitch at the start, a longer one at the end, and how well the interview itself is run. **Fill in every \[bracketed\] item once, as a team, so every interviewer tells the same true story.**

**Principles**

- **Short at the start, longer at the end.** 90 seconds before the CV questions, so you don't eat into the interview. Save the detail for their questions at the end, when you know what they care about and they've seen the real problems.
- **Specific beats impressive-sounding.** Numbers and real problems ("\[2 TB\] a day, queries that must answer in \[50 ms\]") sell far better than "cutting-edge" or "fast-paced".
- **Tailor to the candidate.** Use what the CV tells you (table below).
- **Be honest about the hard parts.** Strong candidates trust a team that names its problems. Never overpromise on scope, promotion or tech choices.
- **The interview is part of the pitch.** Start on time, be prepared, keep it a conversation, and give credit for good reasoning. A well-run, respectful interview is the strongest evidence of a good team.

**The 90-second opener** (say it in your own words)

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

**Answers to have ready for their questions** (agree these as a team)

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

**Don't:** overpromise scope, titles or timelines; criticise other teams or companies; share confidential numbers beyond what's agreed above; discuss salary (send it to the recruiter).

**The close (the last 2–3 minutes).** Thank them; say what happens next and roughly when they'll hear \[timeline\]; and if they were strong, say something specific you liked ("your answer on fsync was exactly the thinking we need"). People remember how an interview ended.

## 1. CV and routing (8 minutes)

This section has two jobs: find out what the candidate really built, and pick their entry level and second chain. Before the interview, read the CV and choose one project and two vague phrases to quantify.

**Opener:** "Pick the project you're proudest of. In one minute, what did it do and who used it?"

**1a. Ownership.** "Which part did you build yourself?"

- **Clear "I" answer with a specific component →** go to 1b.
- **Only "we" →** "If you'd left the team, what wouldn't exist?" If it's still vague, cap the entry level at B.

**1b. Data flow.** "Talk me through it: where does the data come in, and where does it go?"

- **Clear pipeline with components named →** go to 1c.
- **Vague →** "What's the first thing that happens when a request arrives?"

**1c. Numbers.** Pick one phrase from the CV: "You wrote '\[low latency / 40% faster / large scale\]'. What were the numbers, and how did you measure them?"

- **Real figures plus a method (for example, p99 measured in production with a histogram) →** a strong sign for level C.
- **"It felt faster" or no numbers →** note it. That's a warning sign for C.

**1d. Hardest bug.** "What was the hardest bug you fixed there?"

- **A full story (symptom, guess, tool, root cause) →** ask: "What would you do differently now?"
- **Generic answer →** "What tool did you use to find it?"

**1e. Reflection (level C only).** "What design decision would you change, and what did it cost you?"

### Probing the CV

**Before the interview:** pick one project to go deep on; circle the vague phrases ("involved in", "helped with", "worked on", numbers with no method, long lists of technologies); pick one claim with a number and one listed skill to check.

- **Depth over breadth.** Four or five follow-ups on the same project, until you reach something concrete or the edge of what they know. Rehearsed answers run out about two levels down.
- **"I" vs "we".** "Which part did you build yourself?" If still vague: "If you'd left the team, what wouldn't exist?"
- **Specifics.** Component names, data sizes, rates, latency, team size, how long it took. People who built something know its numbers, at least roughly.
- **Test the numbers.** "40% faster: measured how? p50 or p99? Compared with what? What changed?"
- **Decisions.** "What else did you consider? Why not that? What would you do differently now?" The clearest difference between senior and junior answers.
- **Failure.** The hardest bug, an outage, something that broke in production: a real story has a symptom, a wrong guess, a tool and a root cause.
- **Listed skills are fair game.** "You list Kafka. What happens when a consumer in a group dies?" One concrete question per skill tells real use from padding.
- **Reuse their words.** "You said 'eventually consistent'. Eventually how long, and what did a reader see meanwhile?"
- **Signs of an inflated CV:** still vague after two follow-ups on their own project, no numbers even roughly, a story that changes when asked again, everything credited to "the team" or blamed on others.
- **Be fair.** For confidential work, accept orders of magnitude ("about a terabyte a day"). For juniors, a university or side project is fine: probe it just as deeply. Keep the tone curious: "Help me understand..." works better than "Prove it".

### When they describe a system

Pick whatever follows from what they just said; you won't need all of these.

1. **Boundaries.** "Where does the data come from, and who uses the result?"
2. **Follow one piece of data.** "Take one message or request and walk it through, step by step." Every step should name a real component and format; this exposes hand-waving fastest.
3. **Their part.** "Which box did you build? What did you inherit, and what did you change?"
4. **Numbers.** Volume, rate and peak; p50 and p99 latency; machines; team size. "Where's the bottleneck?"
5. **Why this design.** "Why Kafka, not a database table? Why that format? What else did you consider? What would you change?"
6. **Failure.** "This box dies. What happens to data in flight? How would you notice? What was the worst outage?" Listen for retries, idempotency, replay, alerts.
7. **Consistency.** "Can a reader see half an update, or the same message twice? What if two writers touch the same thing?"
8. **Growth.** "What breaks first at ten times the load?"
9. **Running it.** "How is it deployed and rolled back? What do you monitor?"
10. **Hand over to a chain.** Their answers are your hooks: batching and crashes lead to Storage engines 2.2–2.4, a lock to Concurrency, a crash story to OS 3.4.

**Signs they really know it:** numbers without being asked, trade-offs they rejected, a specific failure, and "I don't know, that was another team" when it's true. **Signs they don't:** it stays at "microservices and Kafka", they can't follow one piece of data end to end, and the design was "just how it was done".

### If they mostly built SDKs or libraries

Their users are other programmers, so ask the same depth about different things.

1. **Users.** "Who called your library, how many, and how did you learn what they needed?"
2. **Follow one call.** "Walk one API call from the user's code to the result."
3. **API decisions.** Why that signature; who allocates and who frees across the boundary; how errors are reported (exceptions, error codes, std::expected, and what if the caller is C or Python); which thread calls the user's callbacks, and can a callback call back in.
4. **Compatibility (the senior question).** "How did you version it, and what counts as a breaking change? What breaks binary compatibility without breaking the source?" Listen for: adding a data member or a virtual function, changing an inline function, standard library types across libraries built with different versions; avoided with pimpl (5B.5), an extern "C" boundary, hidden symbols (-fvisibility=hidden), and deprecating before removing.
5. **Shipping.** Static or shared; how users consume it (a CMake package via find\_package, vcpkg, Conan); which compilers and platforms, and how all of them were tested.
6. **Performance.** "What does one call cost? Does it allocate on the hot path? How did you measure?"
7. **Bugs from the field.** "The hardest bug a user reported: how did you reproduce it without their code?"

**Routing:** second chain C++ (5A ownership across a boundary, 5B build and ABI, 5C vtables, 5D.4 API design). Storage engines still runs, usually from the program-story opener. For coding, the event bus suits them best: it is a small library.

### Choosing the route

| CV signal | Entry level | Second chain after [[Storage Engines|Section 2]] |
| --- | --- | --- |
| Grad, or less than 2 years | A | C++ memory ([[C++ Memory and Language|Section 5]]) |
| Low-latency, trading or embedded work | B or C | Concurrency ([[Concurrency and Hardware|Section 4]]) |
| Systems, Linux, infra or on-call | B or C | OS / Linux ([[OS and Linux|Section 3]]) |
| Backend services with SQL or NoSQL | B | Databases ([[General Databases|Section 6]]) |
| Mostly Python or Rust, some C++ | A or B | C++ memory ([[C++ Memory and Language|Section 5]]), plus one question from [[Python and Rust|Section 7]] |
| SDKs or libraries used by other developers | B or C | C++ ([[C++ Memory and Language|Section 5]]: 5B build and ABI, 5D.4 API design); event bus for coding |

**Bridge into the chains.** Open each chain from their project, using the hooks in Start here (The story). If the project gives you nothing to hold on to, use the program-story openers and run the chains in that order.

## 9. Scorecard and levelling

Score what the candidate reached, not your overall impression. Copy this table for each candidate and fill it in during the interview.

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

**Red flags at any level:** can't explain their own past work, talks in circles, stays vague after two follow-ups on their own project, or blames others for every problem.

**Write-up template**

1. **Route:** entry level, chains run, coding exercise.
2. **Did on their own:** the steps reached without help.
3. **Did after a hint:** which hint, and how quickly they used it.
4. **Never reached:** the next step in each chain.
5. **Instead of vague grades:** say what a strong answer would have been ("partition by query pattern, by day", not "fine but not amazing").
6. **Outcome, one line per level:** "Senior: No. Mid: Yes, because…"

---

[[Quick Script|Quick Script]] →

**Overview** · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
