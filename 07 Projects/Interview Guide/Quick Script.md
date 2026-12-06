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

The whole interview on one page, for use in the room. Step ids link to the full step: what to listen for, follow-ups, bonus. **(C)** = level C starts here. ★ = new question, not yet tried in an interview.

## Before and around the questions

**Prepare (5 min)** · details in [[07 Projects/Interview Guide/Notes#Before the interview|Before the interview]]
- Provisional level from the CV: A 0–2 years, B 2–6, C 6+
- Second chain from [[07 Projects/Interview Guide/Notes#Choosing the route|the route table]]
- One project to go deep on, one vague claim to quantify

| Time | Part | Do |
| --- | --- | --- |
| 0–5 | [[07 Projects/Interview Guide/Notes#Selling the role the introduction and the close\|Pitch and format]] | Company, team, why it's interesting, first project; "we'll go until you don't know something, that's normal" |
| 5–13 | [[07 Projects/Interview Guide/Notes#1. CV and routing\|CV]] | One project, deep. Then confirm the level |
| 13–30 | Two chains | Storage engines plus one more. Open from their project; otherwise the program story: OS → C++ → Concurrency → Storage → Databases |
| 30–55 | [[Coding Exercises\|Coding]] | [[Timer Scheduler]] at their level |
| 55–60 | Their questions, close | Next steps and when they'll hear; one specific thing you liked |

**Level after the CV** · [[07 Projects/Interview Guide/Notes#Confirming the level after Section 1|details]]
- Down one: only "we", or no numbers
- B up to C: real numbers with a method, plus a full bug story
- Otherwise keep it

**In every chain** · [[07 Projects/Interview Guide/Notes#Moving through a chain|details]]
- One question at a time; right → next step
- Stuck → one rescue question, then move on
- Bonus counts only if unprompted
- Record the last step reached and the hints needed

**CV questions** · [[07 Projects/Interview Guide/Notes#Probing the CV|details]]
- "Which part did you build?"
- "Walk one request through it"
- "What were the numbers, and how measured?"
- "What else did you consider?"
- "Hardest bug?"
- One question on a listed skill

## 2. Storage engines (always run)

| Step | Ask | Listen for | If stuck |
| --- | --- | --- | --- |
| [[Storage Engines#2.1 The simplest store\|2.1]] | Simplest key-value store? | Append-only log + in-memory hash index | "Process restarts: where's the data?" |
| [[Storage Engines#2.2 From a log to an LSM tree\|2.2]] | Log grows forever; need ranges | Segments + compaction; memtable → sorted SSTables (LSM); WAL for crashes | "How find all keys A–F?" |
| [[Storage Engines#2.3 LSM tree vs B-tree\|2.3]] (C) | LSM vs B-tree? | Write vs read amplification; Bloom filters; both use a WAL | "Which writes sequentially?" |
| [[Storage Engines#2.4 Durability\|2.4]] | write() returned: on disk? | Page cache; fsync; group commit | "Power cut a ms later?" |
| [[Storage Engines#2.5 Why key-value stores scale\|2.5]] | Why key-value scales | One key per op; hash vs range partitions; consistent hashing | "Which machine holds user 42?" |
| [[Storage Engines#2.6 Replication and consistency\|2.6]] | Replica doesn't see your write | Async lag; read-your-writes; quorums R + W > N; CAP | "Has that copy heard the write?" |
| [[Storage Engines#2.7 Transactions and MVCC\|2.7]] (C) | Readers vs writers | MVCC snapshots; write skew; two-phase commit cost | "Keep the old value?" |
| [[Storage Engines#2.8 Backing up a live store\|2.8]] ★ | Back up a store that never stops writing | Immutable SSTables → hard-link checkpoint + WAL; snapshots; base backup + WAL = point-in-time; test restores | "Which files never change once written?" |
| [[Storage Engines#Stretch time-series\|Stretch]] | Time-series, if time is left | | |

## 3. OS and Linux

| Step | Ask | Listen for | If stuck |
| --- | --- | --- | --- |
| [[OS and Linux#3.1 Starting a program\|3.1]] | ./app: what happens before main? | fork + exec; copy-on-write; ld.so; threads vs processes | "How does one program create another?" |
| [[OS and Linux#3.2 Syscalls\|3.2]] | Why is a syscall costly? | Mode switch, save registers, check args; KPTI; vDSO | "Can you write to disk directly?" |
| [[OS and Linux#3.3 Virtual memory\|3.3]] (C) | Two processes, same address? | Per-process page tables; RAM on first touch; layout; ELF mapped; how CoW works | "Is it the real RAM address?" |
| [[OS and Linux#3.4 Crash branch\|3.4]] | Touch bad memory? | Page fault → SIGSEGV; not every fault is a segfault | "Why does null always crash?" |
| [[OS and Linux#3.5 Debugging branch\|3.5]] | Segfault overnight? | Core dump, gdb bt, ASan; crash in malloc = earlier corruption | "What could it leave behind?" |
| [[OS and Linux#3.6 Linux in practice\|3.6]] alt | Slow at 10% CPU | Waiting on I/O or locks; strace, perf; SIGTERM before SIGKILL | |
| [[OS and Linux#3.7 Kernel protection\|3.7]] alt | What protects kernel memory? | Supervisor-only pages; only ring 0 loads CR3; syscall gate; Meltdown/KPTI | "What does the CPU know about running code?" |
| [[OS and Linux#3.8 Files and caches\|3.8]] alt | read() twice? | Page cache; dirty pages + writeback; inode vs name; fd → open file description → inode | "5 ms then 5 µs: from where?" |
| [[OS and Linux#3.9 Killed overnight\|3.9]] alt ★ | Gone overnight, no core, no log | dmesg: OOM killer, SIGKILL; overcommit; RSS; cgroup limits | "Which signals can't be caught?" |

## 4. Concurrency and hardware

| Step | Ask | Listen for | If stuck |
| --- | --- | --- | --- |
| [[Concurrency and Hardware#4.0 Threads and processes\|4.0]] | Process vs thread? | Own address space vs shared; own stack; isolation vs cheap sharing | "Do they see each other's globals?" |
| [[Concurrency and Hardware#4.1 The race\|4.1]] | Two threads ++ a million times | Lost updates: read-modify-write isn't atomic | "What does ++ do in steps?" |
| [[Concurrency and Hardware#4.2 The fix\|4.2]] | Fix it | Mutex or atomic; cost of each | |
| [[Concurrency and Hardware#4.3 False sharing\|4.3]] (C) | Own counters, still slow | False sharing; one cache line; alignas(64) | "How does the cache move data?" |
| [[Concurrency and Hardware#4.4 Atomics in hardware\|4.4]] | fetch\_add in the CPU? | lock xadd; own the cache line (MESI) | |
| [[Concurrency and Hardware#4.5 Memory ordering\|4.5]] | Data, then ready = true | Release store, acquire load; relaxed isn't enough | |
| [[Concurrency and Hardware#4.6 Waiting\|4.6]] alt | Sleep until work | Condition variable with a predicate | |
| [[Concurrency and Hardware#4.7 Deadlock\|4.7]] alt | Two locks each | Deadlock; fixed order; std::scoped\_lock | |
| [[Concurrency and Hardware#4.8 Waiting for a result\|4.8]] alt | Wait for one slow load | shared\_future; load once; set\_exception | |
| [[Concurrency and Hardware#4.9 Readers and writers\|4.9]] alt | Read-mostly table | shared\_mutex; copy-on-write snapshot; atomic shared\_ptr | |
| [[Concurrency and Hardware#4.10 Sizing a thread pool\|4.10]] alt ★ | 200 threads on 8 cores? | CPU-bound ≈ cores; I/O-bound more or async; separate pools; measure | "While a thread waits on disk, what's its core doing?" |
| [[Concurrency and Hardware#4.11 Lock-free and ABA\|4.11]] alt ★ (C) | CAS lock-free stack: what breaks? | ABA; tagged pointers; memory reclamation (hazard pointers, epochs); not always faster | "Same address reused before the CAS?" |

Hardware model answers: [[Concurrency and Hardware#Model answers CPU level|caches, atomics, store buffers, mutexes]].

## 5. C++

Run 5A for everyone. Then one of 5B (build-system CV) or 5C (framework or library CV). 5D and 5E suit any level and lead into the coding.

### 5A. Ownership and memory

| Step | Ask | Listen for |
| --- | --- | --- |
| [[C++ Memory and Language#5A.1 Avoiding leaks\|5A.1]] | Avoid leaks? | RAII; unique\_ptr by default; shared\_ptr cycles → weak\_ptr |
| [[C++ Memory and Language#5A.2 std move\|5A.2]] (C) | What does std::move do? | Just a cast; noexcept move matters for vector |
| [[C++ Memory and Language#5A.3 Writing shared ptr\|5A.3]] | Write your own shared\_ptr | Control block, atomic count, make\_shared one allocation, weak count |
| [[C++ Memory and Language#5A.4 weak ptr\|5A.4]] | What is weak\_ptr for? | lock(); strong vs weak count; caches, observers, cycles |
| [[C++ Memory and Language#5A.5 Rule of zero and five\|5A.5]] ★ | Class owns a raw buffer: which special members? | Double delete; rule of five; rule of zero; dtor suppresses move |

### 5B. Compilation and linking

| Step                                                               | Ask                                       | Listen for                                                                                   |
| ------------------------------------------------------------------ | ----------------------------------------- | -------------------------------------------------------------------------------------------- |
| [[C++ Memory and Language#5B.1 Compile and link\|5B.1]]            | .cpp to program?                          | Preprocess, compile, assemble, link; undefined symbols; link order, mangling                 |
| [[C++ Memory and Language#5B.2 Build systems\|5B.2]]               | One of 2,000 files changed                | Dependency graph; header deps (-MD); CMake generates, Ninja runs                             |
| [[C++ Memory and Language#5B.3 Slow builds\|5B.3]]                 | 40-minute clean build                     | Headers re-parsed; ccache, PCH, unity builds, faster linker, modules                         |
| [[C++ Memory and Language#5B.4 Templates and the ODR\|5B.4]] (C)   | Why templates in headers?                 | Instantiated at use; ODR; inline vs static inline; anonymous namespace; no static in headers |
| [[C++ Memory and Language#5B.5 Pimpl\|5B.5]] (C)                   | Change privates without recompiling users | Pimpl; stable ABI; cost: indirection, allocation                                             |
| [[C++ Memory and Language#5B.6 Works at O0 breaks at O2\|5B.6]] ★  | Passes at -O0, fails at -O2               | UB the optimiser assumes away; UBSan/ASan; aliasing, overflow, races                         |
| [[C++ Memory and Language#5B.7 Debugging a release build\|5B.7]] ★ | Release crash, useless stack              | -g with -O; split debug info by build-id; frame pointers; addr2line                          |

### 5C. Object model

| Step | Ask | Listen for |
| --- | --- | --- |
| [[C++ Memory and Language#5C.0 Object size\|5C.0]] | sizeof an empty class? | 1; padding; EBO, no\_unique\_address; vptr adds 8 |
| [[C++ Memory and Language#5C.1 Virtual calls\|5C.1]] | Class grew 8 bytes with a virtual: what's in them? | vptr → vtable; indirect branch, no inlining; templates, CRTP, variant as alternatives |
| [[C++ Memory and Language#5C.2 Structs off the wire\|5C.2]] | Struct straight from the network | Padding, endianness, alignment; memcpy parsing |
| [[C++ Memory and Language#5C.3 Exceptions or error codes\|5C.3]] ★ | Exceptions in the hot path? | Zero-cost until thrown; throw is slow; std::expected; noexcept |

### 5D. Lambdas, closures and auto

| Step | Ask | Listen for |
| --- | --- | --- |
| [[C++ Memory and Language#5D.1 Lambdas and closures\|5D.1]] | Lambda vs closure | Closure = object of an unnamed class; one member per capture; init-capture for move-only |
| [[C++ Memory and Language#5D.2 Capture bugs\|5D.2]] | When does a capture become a bug? | Reference or [this] capture outlives the object; [=] in a member captures this |
| [[C++ Memory and Language#5D.3 auto\|5D.3]] | What does auto deduce? | Drops references and top-level const; auto& keeps it; auto&& in range-for |
| [[C++ Memory and Language#5D.4 Event bus API\|5D.4]] | subscribe returns an id: good API? | Misuse cases; move-only RAII Subscription, \[\[nodiscard\]\]; leads into [[Event Bus]] |
| [[C++ Memory and Language#5D.5 call later\|5D.5]] | Write call\_later(f, args...) | Forward into a lambda; std::function needs copyable → move\_only\_function; leads into [[Timer Scheduler]] |

### 5E. Containers

| Step | Ask | Listen for |
| --- | --- | --- |
| [[C++ Memory and Language#5E.1 Iterator invalidation\|5E.1]] | Pointer into a vector after push\_back | Reallocation invalidates; string\_view + short-string trap; choose containers by operations |

Short coding-style C++ questions (ScopeGuard, UniqueFd, mini shared\_ptr, spot the bug): [[Short C++ Questions]].

## 6. General databases

| Step | Ask | Listen for |
| --- | --- | --- |
| [[General Databases#6.0 Relational or NoSQL\|6.0]] | Relational vs NoSQL? | Schema, joins, ACID vs partitioned by key, designed per query; when each |
| [[General Databases#6.1 Warm-up\|6.1]] | Which have you used, and why? | A real reason |
| [[General Databases#6.2 Finding rows\|6.2]] | Query got slow | EXPLAIN; index trade-offs; low selectivity → partial index, partitioning |
| [[General Databases#6.3 Inside an index\|6.3]] (C) | What is an index? | B+tree, wide pages, ranges; covering index, INCLUDE |
| [[General Databases#6.4 Transactions\|6.4]] | Crash mid-transfer | Transaction, WAL; isolation, lost update |
| [[General Databases#6.4b Isolation consistency models and CAP\|6.4b]] bonus | They say "ACID" | Isolation levels and anomalies; linearizable vs serializable; CAP |
| [[General Databases#6.5 Scale\|6.5]] | Scaled out, still slow | Partition by query pattern; cache; columnar |
| [[General Databases#6.6 Quick SQL check\|6.6]] | Count per species | GROUP BY, HAVING |
| [[General Databases#6.7 How storage engines look inside\|6.7]] | Engines in code | Log + hash, LSM, Bloom, B-tree, rows vs columns |
| [[General Databases#6.8 Deep pagination\|6.8]] ★ | OFFSET page 10,000 is slow | OFFSET reads skipped rows; keyset pagination on an index |
| [[General Databases#6.9 Changing a big table live\|6.9]] ★ | NOT NULL column on 2 billion rows, live | Rewrite/lock risk; nullable + backfill + constraint; expand-contract; online tools |

## 7. Python and Rust (only if on the CV)

| Step | Ask |
| --- | --- |
| [[Python and Rust#P1 The GIL\|P1]] | 8 threads crunching numbers, no faster than 1. Why? |
| [[Python and Rust#P2 Memory\|P2]] | How does Python know when to free an object? |
| [[Python and Rust#P3 Generators\|P3]] | Average of a 50 GB file without loading it all? |
| [[Python and Rust#R1 Ownership vs Cpp\|R1]] | What does the borrow checker stop that C++ allows? |
| [[Python and Rust#R2 Send and Sync\|R2]] | What do Send and Sync mean; why isn't Rc Send? |

## Write-up

[[07 Projects/Interview Guide/Notes#9. Scorecard and levelling|Scorecard]]
- Per chain: entry level, last step reached, hints needed, any unprompted bonus, one line of evidence
- One outcome line per level: "Senior: no. Mid: yes, because..."

---

← [[07 Projects/Interview Guide/Notes|Overview]] | [[Storage Engines|Storage Engines]] →

[[07 Projects/Interview Guide/Notes|Overview]] · **Quick Script** · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
