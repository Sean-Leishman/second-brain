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

**Give them:** a starter file (the class with empty bodies and one test) and the build command clang++ -std=c++20 -Wall -Wextra -g scheduler.cpp && ./a.out.

**Why this exercise:** stage A shows quickly whether they can write working C++. Every later stage adds a requirement that makes them revisit an earlier choice, so you see how they think rather than whether they've memorised an algorithm. Several designs are correct at every stage: grade the reasoning.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | schedule and run\_due | 0–8 | Target | Quick | Quick |
| B | cancel(id), and callbacks that cancel or schedule while running | 8–15 | Stretch | Target | Quick |
| B+ | Callbacks that take parameters | 15–19 | — | Stretch | Target |
| C | An RAII handle that cancels on destruction | 19–25 | — | Stretch | Target |
| Extension | A worker thread that sleeps until the next deadline | Spare time | — | Talk | Talk or code |

## Stage A: schedule and run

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

**Other designs that are fine:** a sorted std::vector with insertion at lower\_bound (O(n) per insert, fine for a few hundred timers: ask when it stops being fine); std::multimap\<Time, Fn>; or std::map keyed by (due, id), which stage B needs anyway.

**Traps:** the comparator direction (priority\_queue is a max-heap by default, so it needs std::greater or a reversed comparator), and forgetting the tie-break.

**What to ask**

- **Ask:** "Two timers have the same due time. Which runs first?"
  - **Answer:** with a bare heap it's unspecified. Adding a sequence number (the id) to the comparison makes ties run in the order they were scheduled.
  - **Leads to:** "Why does that matter?" → tests become repeatable, and nothing can be starved by later timers with the same time.
- **Ask:** "top() returns a const reference. What does that cost you here?"
  - **Answer:** you can't move the std::function out, so it's copied before pop(), and copying a std::function may allocate. Fixes: keep the functions in a separate map keyed by id; or use a container you can take elements out of, such as std::map::extract, or a vector managed with std::pop\_heap and then moved from back().
  - **Leads to:** "Why is the heap a good choice at all?" → O(log n) schedule, O(1) to look at the earliest, O(log n) to remove it, in one contiguous array.

## Stage B: cancel, and callbacks that change the scheduler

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
| Heap plus a set of cancelled ids ("lazy cancel") | Cancel is O(1), but cancelled entries stay in the heap until they reach the top, using memory; run\_due skips them |
| map keyed by (due, id) plus an id-to-due index | Our solution: cancel really removes the entry; every operation O(log n) |
| A heap that tracks each entry's position | Fastest in practice, fiddly to get right |
| Timing wheel: a ring of buckets, one per tick | O(1) for everything, for huge numbers of timers with a fixed tick. Used by the Linux kernel and by Kafka |

**What to ask**

- **Ask:** "Your loop calls each callback while iterating the map. A callback cancels the next timer. What happens?"
  - **Answer:** iterator invalidation: the loop's iterator, or the one it moves to next, may point at an erased element, which is undefined behaviour. The fix is to take the earliest entry out of the container before calling it, and look at begin() again each time round the loop.
  - **Leads to:** "A callback schedules a new timer due right now. Does it run in this same call?" → with this loop, yes, so a callback that keeps rescheduling itself for now never lets run\_due return. One fix: only run timers whose id is below the next id at the moment run\_due started.
- **Ask:** "What would you need to know before choosing between these designs?" (a strong candidate asks this unprompted)
  - **Answer:** how many timers, how often they're cancelled, and how precise the timing must be. Rare cancels favour lazy cancel; millions of timers with a coarse tick favour a timing wheel.
  - **Leads to:** "When does cancel return false, and should it?" → already ran, already cancelled or unknown id; returning bool lets callers tell "I stopped it" from "too late".

## Stage B+: callbacks that take parameters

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

**Other designs that are fine:** std::bind\_front (C++20) or std::bind; storing a std::tuple and calling std::apply (the usual way before C++20's pack capture); or pushing back: "callers can already do this with a lambda, so keep the API small". From a senior, that last answer is good judgement, as long as they can still write the template when asked.

**What to ask**

- **Ask:** "Why std::forward and not std::move?"
  - **Answer:** Args&& here is a forwarding reference. std::forward moves only what the caller passed as a temporary and copies the caller's named variables; std::move would steal from the caller's variables.
  - **Leads to:** "I pass a std::unique\_ptr. What happens with std::function?" → it doesn't compile, because std::function needs a copyable callable. Use std::move\_only\_function or a hand-written type-erased task.
- **Ask:** "I pass std::ref(x) where x is a local. Is that safe?"
  - **Answer:** only if x outlives the timer: the task stores a reference. That's the lifetime problem stage C deals with.
  - **Leads to:** "Can I schedule a member function?" → yes, schedule(t, &Order::expire, &order, 42), because std::invoke handles member pointers. Same lifetime question for &order.

## Stage C: an RAII handle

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

**Other designs, weakest first:** a comment saying "cancel your timers in your destructor"; a handle holding a raw Scheduler\* (fine if the scheduler always outlives its handles: ask what happens if it doesn't); a weak\_ptr handle (ours); or callbacks that capture a weak\_ptr to their owner (via enable\_shared\_from\_this) and check it before running.

**What to ask**

- **Ask:** "Why is the copy constructor deleted?"
  - **Answer:** two handles to one timer would both cancel it. Ownership of the timer should be unique, so the handle is move-only, like unique\_ptr.
  - **Leads to:** "What does \[\[nodiscard\]\] buy you on schedule()?" → a warning if the caller drops the handle, which would cancel the timer immediately.
- **Ask:** "A class stores its TimerHandle as a member and captures this in the callback. Where should the member go?"
  - **Answer:** last. Members are destroyed in reverse order of declaration, so the handle is destroyed first and the timer is cancelled before the members the callback uses are gone.
  - **Leads to:** "What if the scheduler dies before the handle?" → with a raw pointer, the handle's destructor calls into a dead object; with a weak\_ptr, lock() returns null and it does nothing.

## Extension: a worker thread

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

- **Ask:** "The worker is sleeping until 10:00. Someone schedules a timer for 09:59. What happens?"
  - **Answer:** nothing, unless schedule() wakes the worker. It must notify the condition variable so the worker recomputes its deadline.
  - **Leads to:** "Why loop instead of trusting the wake-up?" → spurious wake-ups, and the earliest timer may have been cancelled meanwhile, so always re-check.
- **Ask:** "A callback throws. What happens to the scheduler?"
  - **Answer:** the exception leaves the thread function and std::terminate kills the program. Catch around each callback and log, or report the error to whoever scheduled it.
  - **Leads to:** "How would you shut down cleanly?" → set a stop flag under the lock, notify, join; decide whether pending timers run or are dropped.

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working with its test passing, perhaps after a hint on the comparator. Can explain why a heap |
| B | Stage A quickly. Stage B with the take-out-before-calling fix, explaining iterator invalidation. Talks through the cancel trade-offs |
| C | Through stage C. Asks how many timers and cancels before choosing. Spots the reentrancy problem unprompted. Writes a correct move-only handle. Leads the threading discussion |

**Red flags:** can't get stage A compiling and running; after a hint, still iterates while the container changes; holds a lock while running callbacks.

---

← [[Coding Exercises|Coding Exercises]] | [[Object Cache|Object Cache]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · **Timer Scheduler** · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
