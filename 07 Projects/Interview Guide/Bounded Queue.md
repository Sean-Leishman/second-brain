---
title: Bounded Queue
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Second core exercise: a bounded blocking queue with close(); condition variables and shutdown semantics.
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

# Bounded Queue

**Second core exercise, strongest on concurrency. 25 minutes.**

**Say:** "Write a queue that producer threads push into and consumer threads pop from. pop() waits until there's an item." Later: "Now it has a maximum size, and we need to shut it down cleanly."

**Give them:** a starter file (plain deque wrapper, no locking; test with one consumer thread).

**Why this exercise:** every ingest pipeline is a queue; shutdown (blocked threads, queued items on close) is where real bugs live and levels separate.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Thread-safe push; pop waits for an item | 0–8 | Target | Quick | Quick |
| B | A maximum size: push waits while full | 8–14 | Stretch | Target | Quick |
| C | close(): wake everyone, drain what's left, then report "closed" | 14–22 | — | Stretch | Target |
| Extension | pop with a timeout; batching; lock-free | Spare time | — | Talk | Talk or code |

## Stage A wait for an item

```cpp
template <class T>
class Queue {
 public:
  void push(T v) {
    { std::lock_guard lk(m_); q_.push_back(std::move(v)); }
    not_empty_.notify_one();  // after unlocking, so the woken thread can take the lock at once
  }
  T pop() {
    std::unique_lock lk(m_);
    not_empty_.wait(lk, [this] { return !q_.empty(); });  // predicate: spurious wake-ups, missed notifies
    T v = std::move(q_.front());
    q_.pop_front();
    return v;
  }
 private:
  std::mutex m_;
  std::condition_variable not_empty_;
  std::deque<T> q_;
};
```

**Other designs (fine):** while (q\_.empty()) cv.wait(lk); (same as predicate overload); notify while holding the lock (slightly slower).

**Traps:** wait() without predicate or loop (spurious wake-up pops empty deque); sleep or spin instead of a CV; empty() and pop under separate lock acquisitions.

**What to ask**
- "Why does wait() take a predicate?" → spurious wake-ups; another consumer took the item; re-checked under the lock; notify before waiting means no wait; **then:** "Why does wait() need the lock?" → atomically unlocks and sleeps, relocks before return; else a push between check and sleep loses its notify

## Stage B a maximum size

**Say:** "Producers are faster than consumers and memory is growing. Give the queue a capacity: push waits while it's full."

```cpp
void push(T v) {
  {
    std::unique_lock lk(m_);
    not_full_.wait(lk, [this] { return q_.size() < cap_; });
    q_.push_back(std::move(v));
  }
  not_empty_.notify_one();
}
T pop() {
  T v;
  {
    std::unique_lock lk(m_);
    not_empty_.wait(lk, [this] { return !q_.empty(); });
    v = std::move(q_.front());
    q_.pop_front();
  }
  not_full_.notify_one();  // a slot is free: wake one waiting producer
  return v;
}
// std::condition_variable not_full_, not_empty_;  // two conditions, so each side wakes the other
```

**Other designs:** one CV + notify\_all (correct, wakes threads that can't proceed); fixed-size ring buffer (no allocation per item).

**What to ask**
- "Why two condition variables?" → producers wait "not full", consumers "not empty"; one CV + notify\_one may wake the wrong kind while the right one sleeps; notify\_all fixes it with useless wake-ups; **then:** "Alternative to blocking a full queue's producers?" → drop and count (try\_push returns false), drop oldest, or push back to source; depends on whether data loss is acceptable (market data: often not)

## Stage C close

**Say:** "The program is shutting down. Add close(). After it, push fails, consumers get everything still queued, then learn the queue is finished. No thread may stay blocked."

```cpp
bool push(T v) {
  {
    std::unique_lock lk(m_);
    not_full_.wait(lk, [this] { return closed_ || q_.size() < cap_; });
    if (closed_) return false;  // closed before, or while we waited
    q_.push_back(std::move(v));
  }
  not_empty_.notify_one();
  return true;
}
std::optional<T> pop() {
  std::optional<T> v;
  {
    std::unique_lock lk(m_);
    not_empty_.wait(lk, [this] { return closed_ || !q_.empty(); });
    if (q_.empty()) return std::nullopt;  // closed and drained: stop
    v = std::move(q_.front());
    q_.pop_front();
  }
  not_full_.notify_one();
  return v;
}
void close() {
  { std::lock_guard lk(m_); closed_ = true; }
  not_full_.notify_all();   // every blocked producer must see closed_
  not_empty_.notify_all();  // and every blocked consumer
}
// Consumer loop: while (auto v = q.pop()) handle(*v);
```

**Tests:** 4 producers × 1,000 items, capacity 8, 3 consumers, every item exactly once; close() wakes producer blocked on full and consumer blocked on empty; item queued before close() still delivered.

**Other designs**

| Design | Trade-off |
| --- | --- |
| pop returns optional (ours) | Clear and cheap; the caller's loop condition says when to stop |
| pop throws a QueueClosed exception | Can't be ignored, but exceptions for normal shutdown are heavy-handed |
| A "poison pill" item pushed once per consumer | No change to the queue's interface, but needs a special value and knowing how many consumers there are |
| close() discards queued items | Faster shutdown, but loses data: say so explicitly if you choose it |

**What to ask**
- "Why notify\_all in close(), when everywhere else is notify\_one?" → every waiter must see closed\_; notify\_one leaves the rest asleep, hang on join(); **then:** "Set closed\_ without the lock if it were atomic?" → no: thread checks predicate (false), flag set + notify, thread sleeps, misses wake-up forever; change the flag under the waiters' mutex
- "What should pop() return for a closed queue that still has items?" → the items until empty, then "closed"; dropping loses data, valid only if stated; **then:** "Who calls close()?" → usually the owner, after joining all producers, so consumers drain and exit

## Extension

```cpp
// Give up after a timeout; tells timeout apart from closed.
std::optional<T> pop_for(std::chrono::milliseconds d, bool* closed = nullptr) {
  std::optional<T> v;
  {
    std::unique_lock lk(m_);
    bool ready = not_empty_.wait_for(lk, d, [this] { return closed_ || !q_.empty(); });
    if (closed) *closed = closed_ && q_.empty();
    if (!ready || q_.empty()) return std::nullopt;
    v = std::move(q_.front());
    q_.pop_front();
  }
  not_full_.notify_one();
  return v;
}
```

**What to ask**
- "16 consumers are slow because they fight over one lock. What would you do?" → many items per lock (pop\_all swaps the deque, as in the async logger); one queue per consumer; lock-free: SPSC ring buffer with atomic head/tail, MPMC much harder, use a proven library; **then:** "Where do acquire and release go in an SPSC ring buffer?" → producer writes item, then stores tail with release; consumer loads tail with acquire before reading item; head and tail on separate cache lines (4.3, 4.5)

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A with a condition variable and a predicate; explains why the predicate is there |
| B | Bounded version with two conditions; discusses block vs drop when full |
| C | Correct close(): notify\_all, drain then nullopt, flag changed under the mutex; no thread left blocked |

**Red flags:** sleeping or spinning instead of waiting; wait() without a predicate; notifying one thread on close; a design that silently drops queued items.

---

← [[String Interner|String Interner]] | [[Record Reader|Record Reader]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · **Bounded Queue** · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
