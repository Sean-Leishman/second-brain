---
title: Timer Scheduler
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Default coding exercise: stages A to C with our solution, other designs and what to ask.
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

# Timer Scheduler

**Default exercise for every level. 25 minutes.**

**Say:** "Write a class that runs callbacks at a given time. schedule(due, fn) registers fn to run once, at or after time due, and returns an id. run\_due(now) runs everything that's due by now, earliest first. Time is just a number we pass in, so the tests don't need a real clock."

**Give them:** a starter file (empty bodies, one test); build with clang++ -std=c++20 -Wall -Wextra -g scheduler.cpp && ./a.out.

**Why this exercise:** each stage forces revisiting an earlier choice; several designs are correct, so grade the reasoning.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | schedule and run\_due | 0–8 | Target | Quick | Quick |
| B | cancel(id), and callbacks that cancel or schedule while running | 8–15 | Stretch | Target | Quick |
| B+ | Callbacks that take parameters | 15–19 | — | Stretch | Target |
| C | An RAII handle that cancels on destruction | 19–25 | — | Stretch | Target |
| Extension | A worker thread that sleeps until the next deadline | Spare time | — | Talk | Talk or code |

## Stage A schedule and run

```cpp
class Scheduler {
 public:
  Id schedule(Time due, std::function<void()> fn) {
    q_.push({due, next_, std::move(fn)});
    return next_++;
  }
  void run_due(Time now) {
    while (!q_.empty() && q_.top().due <= now) {
      auto fn = q_.top().fn;  // top() is const, so this copies the function
      q_.pop();
      fn();
    }
  }
 private:
  struct Timer { Time due; Id id; std::function<void()> fn; };
  struct Later {
    bool operator()(const Timer& a, const Timer& b) const {
      return std::tie(a.due, a.id) > std::tie(b.due, b.id);  // ties run in schedule order
    }
  };
  std::priority_queue<Timer, std::vector<Timer>, Later> q_;
  Id next_ = 0;
};
```

**Other designs that are fine:**
- Sorted std::vector, insert at lower\_bound: O(n) insert, fine for a few hundred (ask when it stops being fine)
- std::multimap\<Time, Fn>
- std::map keyed by (due, id): stage B needs it anyway

**Traps:**
- Comparator direction: priority\_queue is a max-heap; needs std::greater or reversed comparator
- Forgetting the tie-break

**What to ask**
- "Two timers have the same due time. Which runs first?" → bare heap: unspecified; id in the comparison makes ties run in schedule order; **then:** "Why does that matter?" → repeatable tests; no starvation by later same-time timers
- "top() returns a const reference. What does that cost you here?" → can't move the std::function out, so copied before pop(); copy may allocate. Fixes: functions in a separate map by id; std::map::extract; or vector with std::pop\_heap then move from back(); **then:** "Why is the heap a good choice at all?" → O(log n) schedule, O(1) peek earliest, O(log n) remove, one contiguous array

## Stage B cancel and reentrant callbacks

**Say:** "Add bool cancel(Id). Then: a callback, while it runs, cancels another timer and schedules a new one."

```cpp
std::map<std::pair<Time, Id>, std::function<void()>> q_;  // ordered by (due, id)
std::unordered_map<Id, Time> due_;                        // id -> due, to find the entry again

bool cancel(Id id) {
  auto it = due_.find(id);
  if (it == due_.end()) return false;  // already ran, already cancelled, or unknown
  q_.erase({it->second, id});
  due_.erase(it);
  return true;
}
void run_due(Time now) {
  while (!q_.empty() && q_.begin()->first.first <= now) {
    auto node = q_.extract(q_.begin());  // take it out BEFORE calling: the callback may cancel or schedule
    due_.erase(node.key().second);
    node.mapped()();
  }
}
```

**Other designs**

| Design | Trade-off |
| --- | --- |
| Heap plus a set of cancelled ids ("lazy cancel") | O(1) cancel; cancelled entries use memory until they reach the top; run\_due skips them |
| map keyed by (due, id) plus an id-to-due index | Ours: cancel really removes; every op O(log n) |
| A heap that tracks each entry's position | Fastest in practice, fiddly |
| Timing wheel: a ring of buckets, one per tick | O(1) everything; huge timer counts, fixed tick. Linux kernel, Kafka |

**What to ask**
- "Your loop calls each callback while iterating the map. A callback cancels the next timer. What happens?" → iterator invalidation, UB; fix: take earliest out before calling, re-read begin() each loop; **then:** "A callback schedules a new timer due right now. Does it run in this same call?" → yes here; self-rescheduling-for-now callback means run\_due never returns. Fix: only run ids below next id at run\_due start
- "What would you need to know before choosing between these designs?" (strong candidates ask unprompted) → timer count, cancel rate, timing precision; rare cancels → lazy cancel; millions with coarse tick → timing wheel; **then:** "When does cancel return false, and should it?" → already ran, already cancelled, unknown id; bool tells "I stopped it" from "too late"

## Stage B-plus callbacks with parameters

*Stage B+*

**Say:** "Let schedule take any callable and its arguments: schedule(t, f, a, b) later calls f(a, b)."

```cpp
template <class F, class... Args>
Id schedule(Time due, F&& f, Args&&... args) {
  return add(due, [f = std::forward<F>(f), ... args = std::forward<Args>(args)]() mutable {
    std::invoke(std::move(f), std::move(args)...);  // runs once, so it may move the args out
  });
}
// The stored task type is std::move_only_function<void()> (C++23), so move-only
// arguments such as std::unique_ptr work. With std::function<void()> they don't compile.
```

**Other designs that are fine:**
- std::bind\_front (C++20) or std::bind
- std::tuple plus std::apply (usual before C++20 pack capture)
- Push back: "callers can use a lambda, keep the API small". Good judgement from a senior, if they can still write the template

**What to ask**
- "Why std::forward and not std::move?" → Args&& is a forwarding reference; forward moves temporaries, copies named variables; move would steal the caller's variables; **then:** "I pass a std::unique\_ptr. What happens with std::function?" → doesn't compile, needs copyable callable; use std::move\_only\_function or hand-written type-erased task
- "I pass std::ref(x) where x is a local. Is that safe?" → only if x outlives the timer; task stores a reference. Stage C's lifetime problem; **then:** "Can I schedule a member function?" → yes, schedule(t, &Order::expire, &order, 42) via std::invoke; same lifetime question for &order

## Stage C RAII handle

**Say:** "Callbacks often capture this. If the object is destroyed before its timer fires, the callback uses a dead object. Make that hard to get wrong."

```cpp
class TimerHandle {
 public:
  TimerHandle(std::weak_ptr<SchedulerImpl> s, Id id) : s_(std::move(s)), id_(id) {}
  TimerHandle(TimerHandle&& o) noexcept : s_(std::move(o.s_)), id_(o.id_) { o.s_.reset(); }
  TimerHandle& operator=(TimerHandle&& o) noexcept {
    if (this != &o) { cancel(); s_ = std::move(o.s_); id_ = o.id_; o.s_.reset(); }
    return *this;
  }
  TimerHandle(const TimerHandle&) = delete;  // two handles would cancel one timer twice
  TimerHandle& operator=(const TimerHandle&) = delete;
  ~TimerHandle() { cancel(); }
  void cancel() { if (auto s = s_.lock()) s->cancel(id_); s_.reset(); }
  void release() { s_.reset(); }  // let the timer fire even after the handle goes
 private:
  std::weak_ptr<SchedulerImpl> s_;  // safe even if the scheduler is destroyed first
  Id id_ = 0;
};
// The scheduler keeps its state in a shared_ptr<SchedulerImpl>, and schedule() is
// [[nodiscard]] and returns a TimerHandle.
```

**Other designs, weakest first:**
- Comment: "cancel your timers in your destructor"
- Handle with raw Scheduler\*: fine if scheduler outlives handles (ask what if not)
- weak\_ptr handle (ours)
- Callbacks capture weak\_ptr to owner (enable\_shared\_from\_this), check before running

**What to ask**
- "Why is the copy constructor deleted?" → two handles would both cancel; unique ownership, move-only like unique\_ptr; **then:** "What does \[\[nodiscard\]\] buy you on schedule()?" → warns if handle dropped, which cancels the timer immediately
- "A class stores its TimerHandle as a member and captures this in the callback. Where should the member go?" → last: reverse destruction order, so timer cancelled before members it uses die; **then:** "What if the scheduler dies before the handle?" → raw pointer: calls into dead object; weak\_ptr: lock() null, no-op

## Extension worker thread

**Say:** "Run the timers on a real clock, on a background thread." Talk it through, or code it if there's time.

```cpp
void run() {  // worker thread
  std::unique_lock lk(m_);
  while (!stop_) {
    if (auto next = s_.next_due()) cv_.wait_until(lk, ToTimePoint(*next));
    else cv_.wait(lk);
    auto due = s_.take_due(Now());
    lk.unlock();                // never run user callbacks while holding the lock:
    for (auto& fn : due) fn();  // a callback that calls schedule() would deadlock
    lk.lock();
  }
}
// schedule() calls cv_.notify_one(): the new timer may be sooner than the one being waited for.
// The destructor sets stop_, notifies and joins; std::thread worker_ is the last member.
```

**What to ask**
- "The worker is sleeping until 10:00. Someone schedules a timer for 09:59. What happens?" → nothing unless schedule() notifies the CV so the worker recomputes its deadline; **then:** "Why loop instead of trusting the wake-up?" → spurious wake-ups; earliest timer may be cancelled; always re-check
- "A callback throws. What happens to the scheduler?" → leaves thread function, std::terminate; catch per callback and log, or report to scheduler of it; **then:** "How would you shut down cleanly?" → stop flag under lock, notify, join; decide run or drop pending timers

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working, test passing, maybe after comparator hint. Can explain why a heap |
| B | Stage A quickly. Stage B with take-out-before-calling, explains iterator invalidation. Talks cancel trade-offs |
| C | Through stage C. Asks timer and cancel counts first. Spots reentrancy unprompted. Correct move-only handle. Leads threading discussion |

**Red flags:**
- Can't get stage A compiling and running
- After a hint, still iterates while the container changes
- Holds a lock while running callbacks

---

← [[Coding Exercises|Coding Exercises]] | [[Object Cache|Object Cache]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · **Timer Scheduler** · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
