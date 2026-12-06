---
title: Python and Rust
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: One optional Python or Rust question when the CV shows it.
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

# Python and Rust

Ask only if the CV lists real Python or Rust work. Ask one question, with a follow-up. Each question is chosen to connect back to C++ concepts, so it still tells you something about the C++ role.

## Python (choose one)

**P1. The GIL.** "Your Python job uses 8 threads to crunch numbers, but it's no faster than 1. Why?"

- **Right (the GIL lets only one thread run bytecode at a time) →** "What would you use instead?" Listen for: multiprocessing, NumPy or C extensions that release the GIL, and asyncio only for I/O. **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Is the GIL going away?"
    - **Answer:** partly. Since Python 3.13 there's an optional free-threaded build (PEP 703) in which threads run Python code in parallel, and from 3.14 it's officially supported. It uses biased reference counting and per-object locks, costs some single-threaded speed, and C extensions must declare that they're thread-safe. The default build still has the GIL.
    - **Leads to:** "Would you move a CPU-bound service to it today?" → only if every C extension it uses supports it; otherwise use multiprocessing.
  - **Ask:** "Why did CPython have a GIL at all?"
    - **Answer:** every object has a reference count that changes on almost every operation (passing an argument, putting it in a list). Making each change atomic, or giving each object a lock, slowed single-threaded code badly in earlier attempts. One global lock made reference counts, the memory allocator and C extensions safe at almost no cost, and made extensions easy to write. The price is that only one thread runs Python bytecode at a time. The GIL is released during blocking I/O and by C code such as NumPy, so I/O-bound threads still work well.
    - **Leads to:** "So when do Python threads help?" → for I/O-bound work, and for calling C code that releases the GIL.
- **Stuck →** "What if the threads were waiting on the network instead?"

**P2. Memory.** "How does Python know when to free an object?"

- **Right (reference counting, plus a cycle collector) →** "How is that like shared\_ptr, and what problem do they share?" (cycles)

**P3. Generators (good for data CVs).** "You need the average of a 50 GB file of numbers. How do you avoid loading it all?"

- **Right (a generator or iterator with a running sum) →** "Pick one random line from a file of unknown length in a single pass." Listen for: reservoir sampling.

## Rust (choose one)

**R1. Ownership vs C++.** "What does the borrow checker stop that C++ lets you do?"

- **Right (use-after-free, dangling references, and data races at compile time) →** "How does Rc\<RefCell\<T>> differ from Arc\<Mutex\<T>>?" Listen for: one is single-threaded with run-time borrow checks, the other is thread-safe with locking. That maps to shared\_ptr plus a mutex.
- **Stuck →** "Can you have two mutable references to the same thing in Rust?"

**R2. Send and Sync.** "What do Send and Sync mean, and why isn't Rc Send?" Listen for: Send means it can move to another thread, Sync means it can be shared between threads. Rc's count isn't atomic, which is the same reason shared\_ptr's count must be.

**Scoring:** note this as context only. Don't weight it against the C++ chains.

---

← [[General Databases|General Databases]] | [[Coding Exercises|Coding Exercises]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · **Python and Rust** · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
