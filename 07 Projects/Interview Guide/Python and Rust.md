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

Only if the CV shows real Python or Rust work. One question plus a follow-up; each links back to C++ concepts.

## Python
*Choose one*

### P1 The GIL
**Ask:** "8 threads crunching numbers in Python, no faster than 1. Why?"
**Want to hear:**
- GIL: one thread runs bytecode at a time
- Instead: multiprocessing, NumPy or C extensions that release the GIL; asyncio only for I/O

**Follow-ups:**
- Right → "What would you use instead?" → as above

**If stuck:** "What if the threads were waiting on the network instead?"
**Bonus (credit only unprompted):**
- "Is the GIL going away?" → partly: optional free-threaded build since 3.13 (PEP 703), officially supported from 3.14; biased refcounting and per-object locks; some single-thread cost; C extensions must declare thread-safety; default build keeps the GIL. **then:** "Move a CPU-bound service to it today?" → only if every C extension supports it; else multiprocessing
- "Why did CPython have a GIL?" → refcounts change on almost every operation; atomic or per-object locking slowed single-threaded code badly in earlier attempts; one lock made refcounts, allocator and C extensions safe and cheap, extensions easy. Released during blocking I/O and by C code like NumPy. **then:** "When do Python threads help?" → I/O-bound work, and C code that releases the GIL

### P2 Memory
**Ask:** "How does Python know when to free an object?"
**Want to hear:**
- Reference counting plus a cycle collector

**Follow-ups:**
- Right → "Like shared\_ptr how, and what problem do they share?" → cycles

### P3 Generators
*Good for data CVs*
**Ask:** "Average of a 50 GB file of numbers without loading it all?"
**Want to hear:**
- Generator or iterator with a running sum

**Follow-ups:**
- Right → "One random line from a file of unknown length, single pass?" → reservoir sampling

## Rust
*Choose one*

### R1 Ownership vs Cpp
**Ask:** "What does the borrow checker stop that C++ lets you do?"
**Want to hear:**
- Use-after-free, dangling references, data races, at compile time
- Rc\<RefCell\<T>>: single-threaded, run-time borrow checks
- Arc\<Mutex\<T>>: thread-safe, locking; maps to shared\_ptr plus a mutex

**Follow-ups:**
- Right → "Rc\<RefCell\<T>> vs Arc\<Mutex\<T>>?" → as above

**If stuck:** "Two mutable references to the same thing in Rust?"

### R2 Send and Sync
**Ask:** "What do Send and Sync mean, and why isn't Rc Send?"
**Want to hear:**
- Send: can move to another thread
- Sync: can be shared between threads
- Rc's count isn't atomic; same reason shared\_ptr's count must be

**Scoring:** context only. Don't weight against the C++ chains.

---

← [[General Databases|General Databases]] | [[Coding Exercises|Coding Exercises]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · **Python and Rust** · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
