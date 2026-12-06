---
title: Concurrency and Hardware
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Concurrency chain plus CPU-level model answers: coherence, atomics, store buffers, barriers, mutexes, false sharing.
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

# Concurrency and Hardware

C++ level down to the CPU. Best chain for low-latency CVs; a common gap even for senior candidates. Model answers: [[Concurrency and Hardware|Section 12]].
Arc: thread vs process (4.0) → shared counter (4.1–4.2) → hardware (4.3–4.5) → waiting for work or a result (4.6–4.8) → read-mostly data (4.9).

### 4.0 Threads and processes
*Entry step for everyone · leads into 4.1*
**Ask:** "What's the difference between a process and a thread?"
**Open with:** "Four pieces of work at once: processes or threads, and what decides it?"
**Callback to 3.1:** if the OS chain already asked "thread instead of fork?", skip to 4.1: "You said threads share memory. Let's see what that costs."
**Want to hear:**
- Process: own address space, open files, resources
- Threads share all that; own stack, registers, thread-local storage only

**Follow-ups:**
- "When threads, when processes?" → threads: parallel work on shared data, cheap create/switch; processes: isolation, crash/leak contained, cost is IPC (pipes, sockets, shared memory)
- "Threads share memory. Danger?" → two threads changing same data at once (4.1)
- "A thread is a lightweight process" → "Lighter how? What doesn't a thread get?"

**If stuck:** "Two threads each set a global. See each other's change? Two separate programs?"
**Bonus (credit only unprompted):**
- "Concurrency vs parallelism?" → concurrency: tasks in progress at once, possible on one core; parallelism: same instant on several cores (1000 sockets vs 16-core matmul). **then:** "Threads for CPU-bound job?" → ~one per core; I/O-bound can use more, or an event loop
- "Coroutines/async vs threads?" → many tasks on few threads, yield at await; switch costs a function call, no preemption; suits many I/O-bound tasks; a blocking task stalls its thread. **then:** "How does Linux implement threads?" → clone(), sharing address space and file table; both scheduled as tasks (3.1)

### 4.1 The race
*Leads into 4.2*
**Ask:** "Two threads each add 1 to the same int a million times. Result?"
**Open with:** "Would you expect it to be right?" then "How would you show it's wrong?"
**Want to hear:**
- Not always 2 million
- count++ is load, add, store; they interleave

**Follow-ups:**
- "2 million" → "What does count++ turn into at the CPU level?" Let them reach load/add/store

**If stuck:** "What does count++ turn into at the CPU level?"

### 4.2 The fix
*Level A stop point*
**Ask:** "How do you fix it?"
**Open with:** "Which fix at 10 million increments a second, and why?"
**Want to hear:**
- Mutex or atomic, with why it works
- Atomic faster: one instruction, no kernel; contended mutex may sleep via futex

**Follow-ups:**
- "Mutex" → "Can you make it faster?" → atomic branch
- "Atomic" → "Which is faster, and why?"

**Level A stop:** fixed with either and explained. Bridge out.

### 4.3 False sharing
*C-entry*
**Ask:** "Each thread now has its own counter, side by side in an array. Still slow. Why?"
**Open with:** "How would you prove that's the cause?"
**Want to hear:**
- Both counters in one 64-byte cache line; line bounces between cores
- Fix: alignas(64) or padding

**If stuck:** "Smallest unit the cache moves between cores?"

### 4.4 Atomics in hardware
*Leads into 4.5*
**Ask:** "What does fetch\_add actually do in the CPU?"
**Open with:** "Atomic counter, still slow with 16 threads. Why, and what would you try?"
**Callback to 4.2:** "You fixed the race with an atomic. What does fetch\_add do in the CPU?" (mutex users: "A mutex is built on an atomic. What does that atomic do?")
**Want to hear:**
- Cache coherence (MESI); core takes line exclusive
- Locked instruction (lock xadd on x86); no other core steps in
- Contended atomics slow: line keeps moving between cores

**Follow-ups:**
- "No fetch\_max. Build an atomic max?" → CAS loop with compare\_exchange\_weak
- "It locks the bus" → "Modern CPUs lock the cache line. What protocol keeps caches agreeing?"

**If stuck:** "Each core has its own cache. How do they agree on a value?"

### 4.5 Memory ordering
*Level C*
**Ask:** "A writes data, then ready = true. B sees ready. Is the data guaranteed visible?"
**Open with:** "A fills a buffer, sets a flag; B sees flag, reads buffer, occasionally garbage. How, and fix?"
**Callback to 4.4:** "An atomic makes one variable safe. Now there are two: the data and a ready flag."
**Want to hear:**
- Only with release store + acquire load (or seq\_cst)
- Relaxed guarantees atomicity only

**If stuck:** "Can the compiler or CPU reorder those two writes?"
**Bonus (credit only unprompted):**
- "Would relaxed fail on your laptop?" → x86 rarely: TSO, no store-store or load-load reordering; still a bug, compiler may reorder/cache relaxed; ARM/POWER reorder both, really fails on M-series or ARM server; release/acquire are plain mov on x86, stlr/ldar on ARM. **then:** "How to test for it?" → ThreadSanitizer, run tests on ARM, stress/litmus tests as in [[Concurrency and Hardware|Section 12]]

### 4.6 Waiting
*Alternate · leads into the logger or a queue*
**Ask:** "How does a worker sleep until there's work, without spinning?"
**Open with:** "Worker idle mostly, must react within 1 ms. How should it wait; trade-offs?"
**Callback to 4.2:** "With your mutex a thread waits for a lock. Now it waits for work."
**Want to hear:**
- Condition variable with a predicate
- Predicate because: spurious wakeups; notify before the wait starts

**Follow-ups:**
- Level C: "Readers far outnumber writers?" → shared\_mutex, seqlock, RCU, double-buffered snapshots, or shard by symbol

### 4.7 Deadlock
*Alternate*
**Ask:** "Two threads each need two locks. What can go wrong; how to prevent it?"
**Open with:** "Service froze, every thread stuck; two threads each needed two locks. What happened; design so it can't recur?"
**Want to hear:**
- Fixed lock order
- std::scoped\_lock
- No callbacks while holding a lock

### 4.8 Waiting for a result
*Alternate · leads into the object cache exercise*
**Ask:** "A starts a slow load; B and C need the same result. How do they wait without reloading?"
**Open with:** "What if the load fails? What do B and C see?"
**Want to hear:**
- Future: A holds a promise, B and C wait on a shared future
- Or mutex + condition variable + "done" flag
- Load throws: promise.set\_exception, every waiter's get() rethrows
- Remove the "loading" marker so a later call retries

**Follow-ups:**
- "Each thread loads it" → "1 s load, 100 threads at once. What does the DB see?" → 100 identical queries: thundering herd

**If stuck:** "How could A tell the others 'it's ready, here it is'?"
**Bonus (credit only unprompted):**
- "future vs shared\_future?" → future move-only, get() once, moves value out; shared\_future copyable, every get() returns ref to same value; std::async returns future, promise.get\_future().share() gives shared\_future. **then:** "Does a future's destructor ever block?" → yes, std::async's future blocks until the task finishes

### 4.9 Readers and writers
*Alternate*
**Ask:** "Table read constantly by many threads, rarely updated. Plain mutex queues readers. What instead?"
**Open with:** "Updates now every millisecond. Does your choice hold?"
**Callback to 4.2:** "Your mutex lets one thread in at a time, but most threads only read."
**Want to hear:**
- Readers-writer lock: std::shared\_mutex, many shared\_lock or one unique\_lock
- Writer can starve if readers keep arriving (implementation-dependent)
- shared\_mutex is itself a shared counter; line bounces under heavy reading
- Lock-free reads: copy-on-write snapshots, writer swaps pointer (std::atomic\<std::shared\_ptr>)
- Readers keep their snapshot; old version freed when last reader lets go; cost is a full copy per write

**Follow-ups:**
- "Can a writer starve?" / "Can readers avoid locking altogether?" → bullets 2–5 above

**If stuck:** "Do two readers ever need to block each other?"
**Bonus (credit only unprompted):**
- "Is std::atomic\<std::shared\_ptr> lock-free?" → usually not; main stdlibs use a tiny internal lock (is\_lock\_free() false), held only for the swap; truly lock-free: RCU, hazard pointers, epochs. **then:** "Kernel's read-mostly scheme?" → RCU: readers lock-free; writer publishes new version, waits a grace period before freeing old

### 4.10 Sizing a thread pool
*New · alternate, level A–B*
**Ask:** "How many threads should a worker pool have?"
**Open with:** "Your service runs jobs on a pool of 200 threads on an 8-core box. Good choice?"
**Want to hear:**
- CPU-bound: about one per core; more adds context switches and cache thrashing
- I/O-bound: more threads, or async I/O so threads don't block
- Separate pools so blocking work can't starve CPU work
- Measure: throughput and latency against pool size

**If stuck:** "While a thread waits on disk, what is its core doing?"
**Bonus (credit only unprompted):**
- "Unbounded job queue in front of the pool?" → memory grows under overload; bound it and push back (leads into [[Bounded Queue]])

### 4.11 Lock-free and ABA
*New · alternate, level C*
**Ask:** "You write a lock-free stack with compare-and-swap on the head pointer. What can go wrong?"
**Open with:** "A colleague replaced a mutex with a lock-free stack. What would you check in review?"
**Want to hear:**
- ABA: head popped and re-pushed between your read and CAS; CAS succeeds on stale state
- Fixes: tagged pointer or counter with double-width CAS
- Real difficulty is freeing nodes: hazard pointers, epoch-based reclamation, RCU
- Lock-free is not automatically faster; contended CAS still bounces the cache line (4.4)
- Benchmark against a mutex first

**If stuck:** "Thread A reads head = X. Before its CAS, X is popped, freed and a new node gets the same address. What does the CAS see?"

**Bridges out:**
- To coding: "Let's build something that waits for work: the timer scheduler, which ends with a worker thread."
- To storage ([[Storage Engines|Section 2]]): "Your memtable has one flusher and many writers. Which of these apply?"

---

# Model answers CPU level

Strong answers to what even experienced candidates often can't explain; use to judge [[Concurrency and Hardware|Section 4]]. Instruction mappings checked against clang (x86-64, ARMv8); numbers measured on Intel Core i5-14400 (16 threads). Timings are orders of magnitude only.

## 12.1 Caches and coherence

- Private L1/L2 per core, shared L3; data moves in **64-byte cache lines**, never single variables
- **Coherence protocol** keeps copies consistent: textbook **MESI**; Intel MESIF, AMD MOESI

| State | Meaning | Can read | Can write without asking other cores |
| --- | --- | --- | --- |
| Modified | Only this core has it, and it's changed from memory | Yes | Yes |
| Exclusive | Only this core has it, unchanged | Yes | Yes (silently becomes Modified) |
| Shared | Several cores have read-only copies | Yes | No: must invalidate the others first |
| Invalid | Not present or out of date | No | No |

- **Write to Shared/Invalid line:** read-for-ownership; others go Invalid; writer waits for acks, then Modified
- **Why contention is slow:** line ping-pongs between cores; tens of ns per transfer vs ~1 ns L1 hit
- **Strong answer:** cache lines, MESI or variant, invalidation on write, cost is moving lines, not "locking memory"

## 12.2 Atomics what fetch add does

- **x86 RMW = lock-prefixed instruction:** `lock xadd` (fetch\_add), `lock cmpxchg` (compare\_exchange); line held Modified for the whole RMW
- **Cache lock, not bus lock;** bus lock only for misaligned atomic across two lines, very slow
- **x86 relaxed fetch\_add is still `lock xadd`;** relaxed is cheaper on ARM, not x86
- **ARMv8:** `ldxr`/`stxr` loop (retry if line touched), or LSE `ldaddal` on ARMv8.1+
- Hence compare\_exchange\_weak: may fail spuriously on LL/SC machines, fine in a loop
- **Aligned load/store ≤ 8 bytes is plain `mov` on x86;** std::atomic adds no tearing, no register caching, no reordering, plus requested ordering
- **Atomic max** (no fetch\_max before C++26): CAS loop; compare\_exchange\_weak reloads `cur` on failure:

```cpp
void AtomicMax(std::atomic<int64_t>& mx, int64_t v) {
  int64_t cur = mx.load(std::memory_order_relaxed);
  while (v > cur && !mx.compare_exchange_weak(cur, v, std::memory_order_relaxed)) {}
}
```

## 12.3 Store buffers

- **Stores go into the core's store buffer,** core continues without waiting for ownership; visible to others only after draining to L1
- **Own later loads see buffered stores** (store forwarding); other cores don't
- **Result: store-to-load reordering;** below, both loads can read 0, impossible in the naive model

```mermaid
flowchart LR
  subgraph C1[Core 1]
    T1["x.store(1)"] --> SB1[(store buffer:<br/>x = 1)]
    L1["r1 = y.load()"]
  end
  subgraph C2[Core 2]
    T2["y.store(1)"] --> SB2[(store buffer:<br/>y = 1)]
    L2["r2 = x.load()"]
  end
  CACHE[("L1/L2/L3, coherent<br/>x = 0, y = 0")]
  L1 -- reads y = 0 --> CACHE
  L2 -- reads x = 0 --> CACHE
  SB1 -. drains later .-> CACHE
  SB2 -. drains later .-> CACHE
```

Each core's store sits in its buffer while its next load reads the cache, so both see the old value.

```cpp
// x = y = 0 at the start
// Thread 1:            Thread 2:
x.store(1, order);      y.store(1, order);
r1 = y.load(order);     r2 = x.load(order);
// Can r1 == 0 && r2 == 0?
```

| Memory order used | Runs with r1 == r2 == 0 (out of 2,000,000, 5 repeats) |
| --- | --- |
| relaxed | 6 to 529 |
| release store, acquire load | 5 to 24,606 |
| seq\_cst | 0 in every run |

- **Release/acquire don't prevent it:** they order a store with *earlier* ops, a load with *later* ones; only seq\_cst or a full fence stops it
- **x86 TSO:** store-to-load is the only hardware reordering; **ARM/POWER** also reorder load-load, load-store, store-store; why "works on x86" breaks on ARM
- **Compiler reorders too;** `volatile` is no fix: no inter-thread ordering, no atomicity

## 12.4 Memory orders and barriers down to the instructions

| C++ operation | Guarantee | x86-64 | ARMv8 |
| --- | --- | --- | --- |
| relaxed load or store | Atomic only, no ordering | `mov` | `ldr` / `str` |
| acquire load | Later reads and writes can't move before it | `mov` | `ldar` |
| release store | Earlier reads and writes can't move after it | `mov` | `stlr` |
| seq\_cst load | Acquire, plus one global order for all seq\_cst operations | `mov` | `ldar` |
| seq\_cst store | Release, plus a store-load barrier | `xchg` (one instruction that drains the store buffer) | `stlr` |
| fetch\_add (any order) | Atomic read-modify-write | `lock xadd` | `ldxr`/`stxr` loop, or `ldaddal` with LSE |
| seq\_cst fence | Full barrier | `lock or [rsp], 0` (current gcc and clang; older compilers emit `mfence`) | `dmb ish` |
| acq\_rel fence | Acquire plus release | No instruction, compiler barrier only | `dmb ish` |

- **x86: acquire/release free** (plain `mov`, compiler barrier only); **seq\_cst store expensive**, drains store buffer
- **ARM: every ordering is a real instruction;** weakest correct order matters more
- **Release/acquire publishing:** write data, release-store `ready = true`; acquire-load seeing `ready == true` sees the data
- Same pattern underlies SPSC queues, shared\_ptr's count, mutexes
- **Strong answer:** store buffer, x86 only reorders store-to-load, acq/rel free on x86 but seq\_cst stores not, names `lock` / `mfence` / `ldar` / `stlr` / `dmb`

## 12.5 How a mutex works

- **Linux std::mutex = pthread mutex on a futex;** integer in your memory: 0 unlocked, 1 locked, 2 locked with waiters
- **Uncontended lock:** one CAS 0→1 (`lock cmpxchg`) in user space, no syscall; **unlock:** atomic exchange to 0; costs ~one atomic (12.6)
- **Contended:** set 2, futex(FUTEX\_WAIT) sleeps; unlock sees 2, futex(FUTEX\_WAKE); syscalls and context switches are the cost
- **Ordering:** lock = acquire, unlock = release; critical-section writes visible to next locker (12.4 pattern)
- **Spinlock vs mutex:** spin (`pause`) only for a few instructions with threads on own cores; oversubscribed, spinner burns its slice waiting on a descheduled thread
- **Mutex over atomics:** invariant spans several variables (price + timestamp); atomics protect one
- **Strong answer:** futex, user-space fast path, syscall only under contention, acquire/release, contention is the cost

## 12.6 Measured costs and false sharing

4 threads × 10 million increments, i5-14400, median of 3. ns/op = wall time / 40 million.

| Setup | Wall time | ns per increment |
| --- | --- | --- |
| 1 thread, plain increment | — | 0.3 |
| 1 thread, atomic fetch\_add (uncontended) | — | 4.6–5.5 |
| 1 thread, mutex lock + unlock (uncontended) | — | 3.4–8.2 |
| 4 threads, one shared counter behind a mutex | 2,990 ms | 74.7 |
| 4 threads, one shared atomic counter | 519 ms | 13.0 |
| 4 threads, own atomic counter each, all in one cache line (false sharing) | 263 ms | 6.6 |
| 4 threads, own atomic counter each, padded to 64 bytes | 56 ms | 1.4 |

- **False sharing:** counters never shared but same 64-byte line bounces; padding gave 4.7x here
- **Fix:** `struct alignas(64) Counter { std::atomic<long> v; };` or `std::hardware_destructive_interference_size`; some pad to 128 (Intel prefetches line pairs)
- **Best fix: don't share;** per-thread counters, summed on read

## 12.7 The other gaps from the feedback

**Reading binary data**
- `std::ifstream f(path, std::ios::binary)`, `f.read(reinterpret_cast<char*>(buf), n)`
- `f.gcount() < n` on last record = truncated file; report, don't parse garbage

**Padding:** `struct { char type; int64_t price; uint32_t qty; }` is 24 bytes in memory, 13 on the wire (fields aligned to size). Preference order:
1. **memcpy field by field** from known offsets: portable, no alignment/aliasing issues; strong candidates reach here first
2. **Reorder fields largest to smallest** in own structs; doesn't match a fixed wire format
3. **`#pragma pack(1)` / `__attribute__((packed))`:** exact match; unaligned access, member pointers/references unsafe

**Endianness**
- x86 and most ARM little-endian; network protocols and many exchange feeds big-endian
- Convert: `std::byteswap` (C++23), `be64toh`, `ntohl`
- Asking "what byte order is the feed?" unprompted = senior signal

```cpp
// Read a big-endian integer from raw bytes, portably and without alignment issues.
template <class T>
T LoadBE(const unsigned char* p) {
  T v;
  std::memcpy(&v, p, sizeof v);                     // memcpy: no strict-aliasing or alignment UB
  if constexpr (std::endian::native == std::endian::little) v = std::byteswap(v);
  return v;
}

// Wire format: 1-byte type, 8-byte big-endian price, 4-byte big-endian qty = 13 bytes.
Tick Parse(const unsigned char* p) {
  return Tick{static_cast<char>(p[0]), LoadBE<int64_t>(p + 1), LoadBE<uint32_t>(p + 9)};
}
```

**std::map**
- `m[key]` inserts default if missing: not on const map, grows map on lookup; use `find` / `contains` (C++20)
- `map`: red-black tree, sorted, O(log n), iterators stay valid
- `unordered_map`: hash table, O(1) average, unordered, rehash invalidates iterators

**Sorted vs arrival order:** no need to choose; vector in arrival order plus separate sorted structure or running min/max; driven by the queries.

**Parallel price store, strongest first:**
1. **Shard by symbol:** each thread owns its data, nothing shared
2. **std::shared\_mutex:** one writer, many readers; watch for writer starvation
3. **Seqlock** for small hot values: writer bumps sequence before and after; readers retry if odd or changed; readers never block writer
4. **Snapshots:** writer publishes new immutable version via `std::atomic<std::shared_ptr<T>>` (C++20); readers load and read lock-free
5. **Atomic min/max** for running stats, CAS loop from 12.2

Tested: atomic max + parser, 8 threads under ThreadSanitizer, plus a truncated-final-record file under AddressSanitizer and UndefinedBehaviorSanitizer.

---

← [[OS and Linux|OS and Linux]] | [[C++ Memory and Language|C++ Memory and Language]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · **Concurrency and Hardware** · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
