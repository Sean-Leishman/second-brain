---
title: Coding Exercises
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Overview of the coding exercises: which to use for which level, and how they run.
links:
  - "[[07 Projects/Interview Guide/Notes|Interview Guide]]"
cssclasses:
  - center-images
  - status-tag
---
> [!note]+ **Properties**
> **Created:** 2026-12-05
> **Status:** #Working
> **Tags:** #interview
---

# Coding Exercises

- One exercise per page: what to say, starter file, tested solution per stage, other correct designs, what to ask per stage
- Every reference solution: -Wall -Wextra -Werror, clean under ASan, UBSan, TSan

| Exercise                        | Use it for                                            | Time      | What it shows best                                                                  |
| ------------------------------- | ----------------------------------------------------- | --------- | ----------------------------------------------------------------------------------- |
| Timer scheduler                 | **Default for every level.** Stages scale from A to C | 25 min    | Choosing containers for the real operations, callbacks that change state, lifetimes |
| Object cache                    | Alternative, strongest on ownership and concurrency   | 25 min    | shared\_ptr and weak\_ptr, loading once under concurrency                           |
| Event bus                       | Alternative, for a fresh question in a second round   | 25 min    | Changing a container while iterating it, RAII subscriptions                         |
| Rate limiter                    | Alternative, lighter on C++, heavier on reasoning     | 20 min    | Time and memory trade-offs, knowing when state is safe to drop                      |
| String interner                 | 10-minute warm-up, or a short exercise for level A    | 10–15 min | Why storage choice matters: the dangling string\_view trap                          |
| Bounded queue with close()      | Second core exercise, strongest on concurrency        | 25 min    | Condition variables and predicates, shutdown semantics, no thread left blocked      |
| Record reader (write-ahead log) | Alternative, the most specific to a storage team      | 15–20 min | Byte-level parsing done safely, checksums, torn writes after a crash                |
| Join two inputs                 | Alternative; ties into the Databases chain            | 15–20 min | Two-pointer loops, duplicate keys, choosing hash vs sort-merge by cost              |
| Retry with backoff              | Alternative, good for A–B                             | 15–20 min | Careful loops, time, error classification, idempotency, testable design             |
| write\_all / read\_full         | Short exercise for systems CVs                        | 15–20 min | Short writes, EINTR, error handling, RAII files, durable file replacement           |
| Undo and redo                   | Alternative, strongest on design; good for SDK CVs    | 20–25 min | Reversible operations, merge rules, variant vs inheritance, bounded history         |

## How every exercise runs
- Read the prompt aloud; hand over the starter file with its one test; build stage by stage
- Ask for tests as they go
- Stop a stage when it works and they can explain it, not when perfect
- Several designs correct per stage: grade reasoning. Chose for the operations that matter? Can say what the choice costs?

## Level targets
- **A:** stage A working, perhaps with a hint
- **B:** stages A and B on their own
- **C:** through stage C; asks about scale before choosing; talks through the concurrency extension

---

← [[Python and Rust|Python and Rust]] | [[Timer Scheduler|Timer Scheduler]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · **Coding Exercises** · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
