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

**Give them:** a starter file (a plain deque wrapper with no locking, and a test with one consumer thread).

**Why this exercise:** everyone has used a queue, so stage A is quick, and every ingest pipeline is built from one. The interesting part is shutdown: what happens to threads blocked in push() and pop() when you close, and whether queued items are still delivered. That's where real bugs live, and it separates levels well.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Thread-safe push; pop waits for an item | 0–8 | Target | Quick | Quick |
| B | A maximum size: push waits while full | 8–14 | Stretch | Target | Quick |
| C | close(): wake everyone, drain what's left, then report "closed" | 14–22 | — | Stretch | Target |
| Extension | pop with a timeout; batching; lock-free | Spare time | — | Talk | Talk or code |

## Stage A: wait for an item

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

**Other designs that are fine:** while (q\_.empty()) cv.wait(lk); instead of the predicate overload (the same thing written out); notifying while still holding the lock (correct, slightly slower).

**Traps:** wait() without a predicate or loop, so a spurious wake-up pops from an empty deque; busy-waiting (a loop that sleeps or spins instead of a condition variable); checking empty() and popping under two separate lock acquisitions.

**What to ask**

- **Ask:** "Why does wait() take a predicate?"
  - **Answer:** a condition variable can wake up with nothing to do (spurious wake-ups), and another consumer may have taken the item first. The predicate is re-checked under the lock after every wake-up. It also handles a notify sent before this thread started waiting: the predicate is already true, so it doesn't wait at all.
  - **Leads to:** "Why does wait() need the lock?" → it atomically releases the mutex and goes to sleep, then re-acquires it before returning. Otherwise a push could slip in between checking the queue and sleeping, and its notify would be lost.

## Stage B: a maximum size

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

**Other designs:** one condition variable with notify\_all (correct, but wakes producers and consumers that can't proceed); a fixed-size ring buffer instead of a deque (no allocation per item).

**What to ask**

- **Ask:** "Why two condition variables?"
  - **Answer:** producers wait for "not full" and consumers wait for "not empty". With one condition variable, notify\_one might wake a thread of the wrong kind, which goes back to sleep while the right thread keeps waiting; notify\_all fixes that by waking everyone, at the cost of many useless wake-ups.
  - **Leads to:** "What's the alternative to blocking a full queue's producers?" → drop and count (try\_push returning false), drop the oldest item, or push back to the source. Which is right depends on whether losing data is acceptable: for market data, often it isn't.

## Stage C: close()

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

The tests run 4 producers × 1,000 items into a queue of capacity 8 with 3 consumers, close after the producers finish, and check every item arrived exactly once. They also check that close() wakes a producer blocked on a full queue and a consumer blocked on an empty one, and that an item queued before close() is still delivered.

**Other designs**

| Design | Trade-off |
| --- | --- |
| pop returns optional (ours) | Clear and cheap; the caller's loop condition says when to stop |
| pop throws a QueueClosed exception | Can't be ignored, but exceptions for normal shutdown are heavy-handed |
| A "poison pill" item pushed once per consumer | No change to the queue's interface, but needs a special value and knowing how many consumers there are |
| close() discards queued items | Faster shutdown, but loses data: say so explicitly if you choose it |

**What to ask**

- **Ask:** "Why notify\_all in close(), when everywhere else is notify\_one?"
  - **Answer:** every waiting thread must wake and see closed\_; with notify\_one, all but one would sleep forever and the program would hang on join().
  - **Leads to:** "Is setting closed\_ without the lock OK if it were atomic?" → no: a thread could check the predicate (false), then closed\_ is set and notified, then the thread goes to sleep and misses the wake-up forever. The flag must change under the same mutex the waiters use.
- **Ask:** "What should pop() return for a closed queue that still has items?"
  - **Answer:** the items, until it's empty, then "closed". Dropping them on close loses data; it's a valid design only if stated.
  - **Leads to:** "Who calls close()?" → usually the owner, after all producers have finished (join them first), so consumers drain everything and exit.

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

- **Ask:** "16 consumers are slow because they fight over one lock. What would you do?"
  - **Answer:** take many items per lock (pop\_all swaps the whole deque out, as in the async logger); one queue per consumer with producers spreading work; or a lock-free queue (one producer and one consumer: a ring buffer with atomic head and tail; many of each: much harder, use a proven library).
  - **Leads to:** "Where do acquire and release go in a single-producer, single-consumer ring buffer?" → the producer writes the item, then stores the tail with release; the consumer loads the tail with acquire before reading the item. Head and tail go on separate cache lines (4.3, 4.5).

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
