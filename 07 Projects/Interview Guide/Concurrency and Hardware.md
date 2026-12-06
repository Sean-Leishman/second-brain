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

This chain starts at the C++ level and goes down to what the CPU does. It's the best one for low-latency CVs, and it was the biggest gap in recent senior candidates. Full model answers, down to the CPU instructions, are in [[Concurrency and Hardware|Section 12]]. The story: what a thread is (4.0), two threads share a counter (4.1–4.2), what the hardware does underneath (4.3–4.5), then threads that wait for work or for a result (4.6–4.8), and data that's mostly read (4.9).

**4.0 (entry step for everyone). Threads and processes.** "What's the difference between a process and a thread?"

**Callback to 3.1:** if the OS chain already asked "when would you use a thread instead of fork?", skip to 4.1 with: "You said threads share memory. Let's see what that costs."

- **Right (a process has its own address space, open files and resources; threads inside one process share all of that and each has only its own stack, registers and thread-local storage) →** "When would you choose threads, and when processes?" Listen for: threads for parallel work on shared data, because sharing is just using the same memory and creating or switching them is cheap; processes for isolation, because one can crash or leak without taking the others down, at the cost of communicating through pipes, sockets or shared memory.
  - **Then:** "Threads share memory. What's the danger?" → two threads changing the same data at once: that's 4.1.
- **"A thread is a lightweight process" →** "Lighter in what way? What does a thread not get that a process does?"
- **Stuck →** "Two threads in one program each set a global variable. Do they see each other's change? What about two separate programs?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "What's the difference between concurrency and parallelism?"
    - **Answer:** concurrency is structuring a program as several tasks in progress at once, which can run on one core by switching between them; parallelism is actually running at the same instant on several cores. A web server waiting on a thousand sockets is concurrent; a matrix multiply split over 16 cores is parallel.
    - **Leads to:** "How many threads should a CPU-bound job use?" → about one per core; more just adds switching. I/O-bound work can use many more, or an event loop.
  - **Ask:** "What are coroutines or async/await, compared with threads?"
    - **Answer:** many tasks share a few threads and give up the CPU at well-defined points (await), so switching costs a function call rather than a kernel context switch, and there's no preemption in the middle of your code. They suit thousands of I/O-bound tasks. A task that blocks or computes for a long time stalls everything else on its thread.
    - **Leads to:** "How does Linux implement threads?" → with clone(), like fork, but sharing the address space and file table. The kernel schedules both as tasks (the threads vs processes follow-up in 3.1).

**4.1. The race.** "Two threads each add 1 to the same int a million times. What's the result?"

- **"Not always 2 million" →** "Why?"
  - **Right (count++ is a load, an add and a store, and they interleave) →** go to 4.2.
- **"2 million" →** "What does count++ turn into at the CPU level?" Let them reason their way to load, add, store.

**4.2. The fix.** "How do you fix it?"

- **"Mutex" →** "Can you make it faster?" Then go to the atomic branch.
- **"Atomic" →** "Which is faster, and why?" Listen for: an atomic is a single instruction with no kernel involvement, while a contended mutex may sleep through a futex.
- **Level A stop point:** they fix it with either one and can explain why. Bridge out.

**4.3. False sharing. (C-entry)** "Each thread now has its own counter, side by side in an array. It's still slow. Why?"

- **Right (both counters sit in one 64-byte cache line, which bounces between cores) →** "Fix?" Listen for: alignas(64) or padding.
- **Stuck →** "What's the smallest unit the cache moves between cores?"

**4.4. Atomics in hardware.** "What does fetch\_add actually do in the CPU?"

**Callback to 4.2:** "You fixed the race with an atomic. What does fetch\_add actually do in the CPU?" If they used a mutex: "A mutex is built on an atomic too. What does that atomic do in the CPU?"

- **Right →** cache coherence (MESI): the core takes the line in exclusive state and runs a locked instruction (lock xadd on x86), so no other core can step in. Contended atomics are slow because the line keeps moving between cores.
  - Then ask: "There's no fetch\_max. How would you build an atomic max?" Listen for: a compare-and-swap loop using compare\_exchange\_weak.
- **Partly ("it locks the bus") →** "Modern CPUs lock the cache line, not the bus. What protocol keeps caches in agreement?"
- **Stuck →** "Each core has its own cache. How do they agree on a value?"

**4.5. Memory ordering (level C).** "Thread A writes some data, then sets ready = true. Thread B sees ready. Is the data guaranteed to be visible?"

**Callback to 4.4:** "An atomic makes one variable safe. Now there are two: the data, and a flag saying it's ready."

- **Right →** only with release on the store and acquire on the load (or seq\_cst). Relaxed only guarantees atomicity. **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Would the relaxed version actually fail on your laptop?"
    - **Answer:** on an x86 laptop, rarely, because of the hardware: x86 uses total store order, so it never reorders a store with an earlier store, or a load with an earlier load, and a reader that sees ready = true also sees the data. It's still a bug, because the compiler may reorder or cache relaxed accesses. ARM and POWER can reorder both, so on an Apple M-series laptop or an ARM server it really fails. Release and acquire cost nothing extra on x86 (plain mov instructions) and use stlr and ldar on ARM.
    - **Leads to:** "How do you test for this kind of bug?" → ThreadSanitizer, running the tests on ARM machines too, and stress or litmus tests like the one in [[Concurrency and Hardware|Section 12]].
- **Stuck →** "Can the compiler or CPU reorder those two writes?"

**4.6. Waiting (alternate, leads into the logger or a queue).** "How does a worker thread sleep until there's work, without spinning?"

**Callback to 4.2:** "With your mutex, a thread waits for a lock. Now a thread has to wait for work instead."

- **Right →** a condition variable with a predicate. Then ask: "Why the predicate?" Listen for: spurious wakeups, and a notify that fires before the thread starts waiting.
- **Level C: "Readers far outnumber writers. What would you use?"** Listen for: shared\_mutex, a seqlock, RCU, double-buffered snapshots, or sharding by symbol so there's nothing to share.

**4.7. Deadlock (alternate).** "Two threads each need two locks. What can go wrong, and how do you prevent it?" Listen for: a fixed lock order, std::scoped\_lock, and no callbacks while holding a lock.

**4.8. Waiting for a result (alternate, leads into the object cache exercise).** "Thread A starts a slow load. Threads B and C need the same result. How do they wait for it without loading it again?"

- **Right (a future: A holds a promise, and B and C wait on a shared future; or a mutex, a condition variable and a "done" flag) →** "What if A's load throws?" Listen for: promise.set\_exception, so every waiter's get() rethrows the error, and removing the "loading" marker so a later call can try again.
- **"Each thread loads it" →** "The load takes a second and 100 threads ask at once. What does the database see?" (100 identical queries at once: a thundering herd)
- **Stuck →** "How could A tell the others 'it's ready, here it is'?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "What's the difference between std::future and std::shared\_future?"
    - **Answer:** a future is move-only and can be read once: get() moves the value out. A shared\_future can be copied, and every copy's get() returns a reference to the same stored value, so many threads can wait on one result. std::async returns a future; promise.get\_future().share() gives a shared\_future.
    - **Leads to:** "Does a future's destructor ever block?" → yes: a future returned by std::async blocks in its destructor until the task finishes, which surprises people who ignore the return value.

**4.9. Readers and writers (alternate).** "A table is read by many threads all the time and updated rarely. With a plain mutex, readers queue behind each other. What would you use?"

**Callback to 4.2:** "Your mutex lets one thread in at a time, but most of these threads only read."

- **Right (a readers-writer lock, std::shared\_mutex: many readers holding shared\_lock at once, or one writer holding unique\_lock) →** "Can a writer starve?" Listen for: yes, if readers keep arriving, depending on the implementation. Also, a shared\_mutex is itself a shared counter, so under heavy reading its cache line bounces between cores.
  - **Then:** "Can readers avoid locking altogether?" Listen for: copy-on-write snapshots. The writer builds a new copy and publishes it by swapping a pointer (std::atomic\<std::shared\_ptr>); readers load the pointer and use their snapshot; an old version is freed when its last reader lets go. The cost is a full copy per write.
- **Stuck →** "Do two readers ever need to block each other?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Is std::atomic\<std::shared\_ptr> actually lock-free?"
    - **Answer:** usually not. The standard allows a lock, and the main standard libraries use a tiny internal one (is\_lock\_free() returns false). It's held only for a pointer swap, so readers still never wait for a writer's copy. Truly lock-free schemes use RCU, hazard pointers or epoch-based reclamation.
    - **Leads to:** "What does the Linux kernel use for read-mostly data?" → RCU: readers take no locks at all; a writer publishes a new version and waits for a grace period, until every reader that might hold the old version has finished, before freeing it.

**Bridges out:** to coding, "Let's build something that waits for work: the timer scheduler, which ends with a worker thread." To storage ([[Storage Engines|Section 2]]), "Your memtable has one flusher and many writers. Which of these apply?"

---

# Model answers: CPU level

This section gives the strong answers to topics that even experienced candidates often can't explain: atomics, mutexes, cache coherence and memory barriers at the CPU level, plus binary parsing, padding, endianness and std::map. Interviewers can use it to judge answers to [[Concurrency and Hardware|Section 4]]. I checked the instruction mappings against clang's output for x86-64 and ARMv8, and measured the numbers on an Intel Core i5-14400 (16 threads). Treat the timings as orders of magnitude. They vary between machines and runs.

## 12.1 Caches and coherence: what the hardware does

- Each core has private L1 and L2 caches, and the cores share an L3. Data moves between them in **64-byte cache lines**, never single variables.
- A **coherence protocol** keeps every core's copy of a line consistent. The textbook one is **MESI**. Intel uses a variant called MESIF and AMD uses MOESI, but the idea is the same.

| State | Meaning | Can read | Can write without asking other cores |
| --- | --- | --- | --- |
| Modified | Only this core has it, and it's changed from memory | Yes | Yes |
| Exclusive | Only this core has it, unchanged | Yes | Yes (silently becomes Modified) |
| Shared | Several cores have read-only copies | Yes | No: must invalidate the others first |
| Invalid | Not present or out of date | No | No |

- **A write to a Shared or Invalid line** sends a "read for ownership" request. Every other core's copy becomes Invalid, and the writer waits for their acknowledgements before the line is Modified in its cache.
- **This is why contention is slow.** When two cores keep writing the same line, it moves back and forth between them ("cache-line ping-pong"), and each transfer costs tens of nanoseconds instead of about 1 ns for an L1 hit.
- **Strong answer includes:** cache lines, MESI or a named variant, invalidation on write, and that the cost comes from moving lines between cores, not from "locking memory".

## 12.2 Atomics: what fetch\_add actually does

- **On x86, a read-modify-write is a lock-prefixed instruction:** `lock xadd` for fetch\_add and `lock cmpxchg` for compare\_exchange. The core gets the line in Modified state and holds it for the whole read-modify-write, so no other core can take the line in between. This is a **cache lock**, not a bus lock. A real bus lock only happens for an atomic that is misaligned across two cache lines, and it's very slow.
- **On x86, even a relaxed fetch\_add uses `lock xadd`.** Relaxed ordering doesn't make it cheaper on x86, though it does on ARM.
- **On ARMv8,** a read-modify-write is a load-exclusive/store-exclusive loop (`ldxr` and `stxr`, retried if another core touched the line in between), or a single LSE instruction (`ldaddal`) on ARMv8.1 and later. This is why compare\_exchange\_weak exists: on load-exclusive/store-exclusive machines it can fail spuriously, which is fine inside a loop.
- **An aligned atomic load or store of 8 bytes or less is a plain `mov` on x86.** The hardware already makes it indivisible. What std::atomic adds is that the compiler can't tear it, cache it in a register or reorder it, plus whatever ordering you ask for.
- **Atomic max** (no fetch\_max before C++26) is a compare-and-swap loop. compare\_exchange\_weak reloads `cur` on failure, so the loop checks again:

```cpp
void AtomicMax(std::atomic<int64_t>& mx, int64_t v) {
  int64_t cur = mx.load(std::memory_order_relaxed);
  while (v > cur && !mx.compare_exchange_weak(cur, v, std::memory_order_relaxed)) {}
}
```

## 12.3 Store buffers: why reordering happens

- **A store doesn't go straight to the cache.** It goes into the core's **store buffer**, and the core carries on without waiting to get ownership of the line. The store becomes visible to other cores only when it drains to L1.
- **The core's own later loads see their own buffered stores** (store forwarding), but other cores don't see them yet.
- **The result is store-to-load reordering.** In the code below, each thread's load can run before its own earlier store is visible to the other thread, so both can read 0. That's impossible under the naive "one instruction at a time" model.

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

Each core's store sits in its own buffer while its next load reads the cache, so both loads see the old value.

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

- **Release and acquire don't prevent this.** They only order a store with *earlier* operations and a load with *later* ones. Only seq\_cst, or a full fence, stops a store being passed by a later load.
- **x86 uses total store order (TSO):** store-to-load is the only reordering the hardware does. **ARM and POWER are weaker**, and can also reorder load-load, load-store and store-store. That's why code that "works on x86" breaks on ARM.
- **The compiler reorders too.** Without atomics or fences, it may move or remove memory accesses. `volatile` is not a fix, because it gives no ordering between threads and no atomicity.

## 12.4 Memory orders and barriers, down to the instructions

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

- **On x86, acquire and release are free.** They compile to plain `mov`, and only stop the compiler from reordering. The expensive one is a **seq\_cst store**, because it has to drain the store buffer.
- **On ARM, every ordering is a real instruction,** so choosing the weakest correct order matters more.
- **The pattern to know is release/acquire publishing:** write the data, then do a release store of `ready = true`. A reader that sees `ready == true` through an acquire load is guaranteed to see the data. This is how a single-producer, single-consumer queue, shared\_ptr's count and mutexes all work.
- **Strong answer includes:** what the store buffer is, that x86 only reorders store-to-load, that acquire/release is free on x86 but seq\_cst stores aren't, and naming `lock` / `mfence` / `ldar` / `stlr` / `dmb`.

## 12.5 How a mutex works

- **On Linux, std::mutex is a pthread mutex built on a futex** (a "fast userspace mutex"). The lock is an integer in your own memory: 0 means unlocked, 1 locked, and 2 locked with waiters.
- **Uncontended lock:** one compare-and-swap from 0 to 1 (`lock cmpxchg`) entirely in user space, with no system call. **Unlock:** one atomic exchange back to 0. An uncontended mutex therefore costs about the same as one atomic (see the table in 12.6).
- **Contended lock:** the thread sets the state to 2 and calls futex(FUTEX\_WAIT), so the kernel puts it to sleep. Unlock sees the 2 and calls futex(FUTEX\_WAKE) to wake a waiter. Those system calls and context switches are where the cost comes from.
- **Ordering:** lock is an acquire and unlock is a release. That's why writes made inside a critical section are visible to the next thread that takes the lock. It's the same publishing pattern as in 12.4.
- **Spinlock vs mutex:** spinning (with the `pause` instruction) wins only when the critical section is a handful of instructions and threads have their own cores. With more threads than cores, a spinning thread can burn its whole time slice waiting for a thread that isn't running.
- **When to use a mutex over atomics:** when an invariant spans several variables (for example, a price and its timestamp together). Atomics only protect one variable at a time.
- **Strong answer includes:** futex, user-space fast path, syscall only under contention, acquire on lock and release on unlock, and that contention is the real cost, not the mutex itself.

## 12.6 Measured costs and false sharing

These are from 4 threads each doing 10 million increments on the i5-14400, as the median of 3 runs. ns/op is total wall time divided by all 40 million increments.

| Setup | Wall time | ns per increment |
| --- | --- | --- |
| 1 thread, plain increment | — | 0.3 |
| 1 thread, atomic fetch\_add (uncontended) | — | 4.6–5.5 |
| 1 thread, mutex lock + unlock (uncontended) | — | 3.4–8.2 |
| 4 threads, one shared counter behind a mutex | 2,990 ms | 74.7 |
| 4 threads, one shared atomic counter | 519 ms | 13.0 |
| 4 threads, own atomic counter each, all in one cache line (false sharing) | 263 ms | 6.6 |
| 4 threads, own atomic counter each, padded to 64 bytes | 56 ms | 1.4 |

- **False sharing:** the threads never touch each other's counters, but the counters share a 64-byte line, so the line bounces between cores as if they did. Padding gave a 4.7x speedup here.
- **Fix:** `struct alignas(64) Counter { std::atomic<long> v; };`, or `std::hardware_destructive_interference_size`. Some code pads to 128 bytes, because Intel's prefetcher fetches lines in pairs.
- **The best fix is not sharing at all:** per-thread counters, summed when someone reads the total.

## 12.7 The other gaps from the feedback

**Reading binary data.** Open with `std::ifstream f(path, std::ios::binary)` and read with `f.read(reinterpret_cast<char*>(buf), n)`. A short final record leaves `f.gcount() < n`, which means the file is truncated, so report it rather than parsing garbage.

**Padding.** `struct { char type; int64_t price; uint32_t qty; }` is 24 bytes in memory but 13 on the wire, because each field is aligned to its size. In order of preference:

1. **Parse field by field with memcpy** from known offsets. This is portable, has no alignment or aliasing problems, and is what a strong candidate reaches for first.
2. **Reorder fields from largest to smallest** in your own structs to reduce padding. This doesn't help match a fixed wire format.
3. **`#pragma pack(1)` or `__attribute__((packed))`** matches the wire exactly. The costs: unaligned accesses, and taking a pointer or reference to a member is unsafe.

**Endianness.** x86 and most ARM systems are little-endian. Network protocols and many exchange feeds are big-endian. Convert with `std::byteswap` (C++23), `be64toh`, or `ntohl`. Asking "what byte order is the feed?" unprompted is a senior signal.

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

**std::map.** `m[key]` inserts a default value when the key is missing, so it can't be used on a const map and silently grows the map on lookups. Use `find` or `contains` (C++20) to look up without inserting. `map` is a red-black tree: sorted, O(log n), iterators stay valid. `unordered_map` is a hash table: O(1) on average, unordered, and a rehash invalidates iterators.

**Sorted vs arrival order.** You don't have to choose. Keep prices in arrival order in a vector, and keep a separate sorted structure or running min/max for the queries that need it. Choose based on the queries.

**Parallel price store, strongest answers first:**

1. **Shard by symbol** so each thread owns its data and nothing is shared.
2. **std::shared\_mutex** for one writer and many readers, while watching for writers waiting forever behind a stream of readers.
3. **A seqlock** for small, frequently read values. The writer increments a sequence number before and after writing. Readers retry if the number was odd or changed while they read. Readers never block the writer.
4. **Snapshots:** the writer builds a new immutable version and publishes it with `std::atomic<std::shared_ptr<T>>` (C++20). Readers load the pointer and read without locking.
5. **Atomic min/max** for running statistics, using the compare-and-swap loop in 12.2.

The atomic max and the parser were tested together: 8 threads under ThreadSanitizer, plus a file with a truncated final record, under AddressSanitizer and UndefinedBehaviorSanitizer.

---

← [[OS and Linux|OS and Linux]] | [[C++ Memory and Language|C++ Memory and Language]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · **Concurrency and Hardware** · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
