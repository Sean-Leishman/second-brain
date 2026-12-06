---
title: Quick Script
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: The whole interview on one page (no coding): ask, listen for, if stuck.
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

# Quick Script

The whole interview on one page, for use in the room. Full answers, branches and bonus questions are in the main guide; coding is on the Coding exercises pages. **(C)** marks where level C starts a chain.

## Before and around the questions

**Prepare (5 min):** provisional level from the CV (A 0–2 years, B 2–6, C 6+); second chain from the route table; one project and one vague claim to dig into.

| Time | Part | Do |
| --- | --- | --- |
| 0–5 | Pitch and format | Company, team, why it's interesting, first project; "we'll go until you don't know something, that's normal" |
| 5–13 | CV | One project, deep. Then confirm the level |
| 13–30 | Two chains | Storage engines plus one more. Open from their project; otherwise the program story: OS → C++ → Concurrency → Storage → Databases |
| 30–55 | Coding | Timer scheduler at their level |
| 55–60 | Their questions, close | Next steps and when they'll hear; one specific thing you liked |

**Level after the CV:** down one if only "we" or no numbers; B up to C for real numbers with a method plus a full bug story; otherwise keep it.

**In every chain:** one question at a time. Right → next step. Stuck → one rescue question, then move on. Bonus counts only if unprompted. Record the last step reached and the hints needed.

**CV:** "Which part did you build?" · "Walk one request through it" · "What were the numbers, and how measured?" · "What else did you consider?" · "Hardest bug?" · one question on a listed skill.

## 2. Storage engines (always run)

| Step | Ask | Listen for | If stuck |
| --- | --- | --- | --- |
| 2.1 | Simplest key-value store? | Append-only log + in-memory hash index | "Process restarts: where's the data?" |
| 2.2 | Log grows forever; need ranges | Segments + compaction; memtable → sorted SSTables (LSM); WAL for crashes | "How find all keys A–F?" |
| 2.3 (C) | LSM vs B-tree? | Write vs read amplification; Bloom filters; both use a WAL | "Which writes sequentially?" |
| 2.4 | write() returned: on disk? | Page cache; fsync; group commit | "Power cut a ms later?" |
| 2.5 | Why key-value scales | One key per op; hash vs range partitions; consistent hashing | "Which machine holds user 42?" |
| 2.6 | Replica doesn't see your write | Async lag; read-your-writes; quorums R + W > N; CAP | "Has that copy heard the write?" |
| 2.7 (C) | Readers vs writers | MVCC snapshots; write skew; two-phase commit cost | "Keep the old value?" |

## 3. OS and Linux

| Step | Ask | Listen for | If stuck |
| --- | --- | --- | --- |
| 3.1 | ./app: what happens before main? | fork + exec; copy-on-write; ld.so; threads vs processes | "How does one program create another?" |
| 3.2 | Why is a syscall costly? | Mode switch, save registers, check args; KPTI; vDSO | "Can you write to disk directly?" |
| 3.3 (C) | Two processes, same address? | Per-process page tables; RAM on first touch; layout; ELF mapped; how CoW works | "Is it the real RAM address?" |
| 3.4 | Touch bad memory? | Page fault → SIGSEGV; not every fault is a segfault | "Why does null always crash?" |
| 3.5 | Segfault overnight? | Core dump, gdb bt, ASan; crash in malloc = earlier corruption | "What could it leave behind?" |
| 3.6 alt | Slow at 10% CPU | Waiting on I/O or locks; strace, perf; SIGTERM before SIGKILL |  |
| 3.7 alt | What protects kernel memory? | Supervisor-only pages; only ring 0 loads CR3; syscall gate; Meltdown/KPTI | "What does the CPU know about running code?" |
| 3.8 alt | read() twice? | Page cache; dirty pages + writeback; inode vs name; fd → open file description → inode | "5 ms then 5 µs: from where?" |

## 4. Concurrency and hardware

| Step | Ask | Listen for | If stuck |
| --- | --- | --- | --- |
| 4.0 | Process vs thread? | Own address space vs shared; own stack; isolation vs cheap sharing | "Do they see each other's globals?" |
| 4.1 | Two threads ++ a million times | Lost updates: read-modify-write isn't atomic | "What does ++ do in steps?" |
| 4.2 | Fix it | Mutex or atomic; cost of each |  |
| 4.3 (C) | Own counters, still slow | False sharing; one cache line; alignas(64) | "How does the cache move data?" |
| 4.4 | fetch\_add in the CPU? | lock xadd; own the cache line (MESI) |  |
| 4.5 | Data, then ready = true | Release store, acquire load; relaxed isn't enough |  |
| 4.6 alt | Sleep until work | Condition variable with a predicate |  |
| 4.7 alt | Two locks each | Deadlock; fixed order; std::scoped\_lock |  |
| 4.8 alt | Wait for one slow load | shared\_future; load once; set\_exception |  |
| 4.9 alt | Read-mostly table | shared\_mutex; copy-on-write snapshot; atomic shared\_ptr |  |

## 5. C++

| Step | Ask | Listen for |
| --- | --- | --- |
| 5A.1 | Avoid leaks? | RAII; unique\_ptr by default; shared\_ptr cycles → weak\_ptr |
| 5A.2 (C) | What does std::move do? | Just a cast; noexcept move matters for vector |
| 5A.3–5A.4 | Own shared\_ptr; weak\_ptr? | Control block, atomic count; lock() and the weak count |
| 5B.1–5B.2 | .cpp to program; one file changed? | Preprocess, compile, link; dependency graph; CMake generates, Ninja runs |
| 5B.3–5B.5 | Slow builds; templates in headers; pimpl | Headers re-parsed; ODR; inline vs static inline; anonymous namespace; no static in headers; stable ABI |
| 5C.0 | sizeof an empty class? | 1; padding; EBO, no\_unique\_address; vptr adds 8 |
| 5C.1–5C.2 | Virtual call; struct from the network | vptr → vtable; padding, endianness, memcpy parsing |
| 5D | Lambda vs closure; auto | Closure object holds captures; dangling captures; auto drops references; RAII subscription API |
| 5E | Pointer into a vector after push\_back | Reallocation invalidates; string\_view + short-string trap; choose containers by operations |

## 6. General databases

| Step | Ask | Listen for |
| --- | --- | --- |
| 6.0 | Relational vs NoSQL? | Schema, joins, ACID vs partitioned by key, designed per query; when each |
| 6.1 | Which have you used, and why? | A real reason |
| 6.2 | Query got slow | EXPLAIN; index trade-offs; low selectivity → partial index, partitioning |
| 6.3 (C) | What is an index? | B+tree, wide pages, ranges; covering index, INCLUDE |
| 6.4 | Crash mid-transfer | Transaction, WAL; isolation, lost update |
| 6.5 | Scaled out, still slow | Partition by query pattern; cache; columnar |
| 6.6 | Count per species | GROUP BY, HAVING |
| 6.7 | Engines in code | Log + hash, LSM, Bloom, B-tree, rows vs columns |

## Write-up

Per chain: entry level, last step reached, hints needed, any unprompted bonus, one line of evidence. Then one outcome line per level: "Senior: no. Mid: yes, because..."

---

← [[07 Projects/Interview Guide/Notes|Overview]] | [[Storage Engines|Storage Engines]] →

[[07 Projects/Interview Guide/Notes|Overview]] · **Quick Script** · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
