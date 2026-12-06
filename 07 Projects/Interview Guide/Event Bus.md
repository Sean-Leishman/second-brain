---
title: Event Bus
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Alternative exercise built around changing a container while iterating it, and RAII subscriptions.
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

# Event Bus

**Alternative exercise, good for a fresh question in a second round. 25 minutes.**

**Say:** "Write an event bus. Code subscribes a handler; publish(event) calls every handler that's subscribed."

**Give them:** a starter file (empty subscribe and publish, and one test).

**Why this exercise:** stage B hides a bug that passes every test: do they reason or just run it? 5D.4 ("is subscribe/unsubscribe a good API?") leads straight into it.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | subscribe and publish | 0–5 | Target | Quick | Quick |
| B | unsubscribe, including from inside a handler during publish | 5–15 | Stretch | Target | Quick |
| C | An RAII Subscription that unsubscribes on destruction | 15–22 | — | Stretch | Target |
| Extension | publish and subscribe from many threads | Spare time | — | Talk | Talk or code |

## Stage A subscribe and publish

```cpp
void subscribe(std::function<void(const Event&)> fn) { handlers_.push_back(std::move(fn)); }
void publish(const Event& e) { for (auto& h : handlers_) h(e); }
// std::vector<std::function<void(const Event&)>> handlers_;
```

**What to ask**
- "A handler subscribes a new handler while publish is running. What happens?" → push\_back may reallocate: invalidates loop iterator, moves the running std::function. UB; **then:** "Should a handler added during publish receive the current event?" → a choice; most say no, falls out of looping over a snapshot

## Stage B unsubscribe from inside a handler

**Say:** "subscribe returns an id; add unsubscribe(id). A handler may unsubscribe itself, or another handler, while publish is running."

```cpp
Id subscribe(std::function<void(const Event&)> fn) { handlers_.emplace(next_, std::move(fn)); return next_++; }
void unsubscribe(Id id) { handlers_.erase(id); }
void publish(const Event& e) {
  std::vector<Id> ids;  // loop over a copy of the ids, not the map that may change
  for (auto& [id, h] : handlers_) ids.push_back(id);
  for (Id id : ids) {
    auto it = handlers_.find(id);
    if (it == handlers_.end()) continue;  // removed earlier in this publish
    auto fn = it->second;  // COPY before calling (see below)
    fn(e);
  }
}
// std::map<Id, std::function<void(const Event&)>> handlers_;
```

**The bug this stage is built around:**
- Most write it->second(e), calling the handler in place in the map
- Self-unsubscribe: erase destroys the running std::function and its captures
- Handler then reads captures from freed memory
- Usually works by luck (freed bytes linger), so every test passes
- AddressSanitizer: heap-use-after-free
- Fix: copy the function first, or hold handlers by shared\_ptr

**Other designs**

| Design | Trade-off |
| --- | --- |
| Loop over a copy of the ids (ours) | Removed during publish: skipped; added during publish: wait for next |
| Loop over a copy of the handlers | Simplest; a removed handler may be called once more this round |
| Mark and sweep: unsubscribe during publish only marks; publish erases afterwards | No copying; needs a depth counter for nested publish |
| std::list with stable iterators | Erasing another handler fine; erasing the current one still breaks the loop |

**What to ask**
- (show them it->second(e)) "This passes the tests. Is it correct?" → no: self-unsubscribe use-after-free. Strong: walks through what erase destroys and what the handler touches after; **then:** "Why did the tests pass?" → freed memory not cleared, old values remain until reused. Why sanitizers matter
- "A handler throws. What should publish do?" → make it explicit: stop and propagate (later handlers miss it), or catch, continue, report after; **then:** "A handler calls publish from inside a handler. Is that allowed?" → works with a snapshot, but deep recursion possible; some buses queue nested publishes

## Stage C RAII subscription

**Say:** "Callers forget to unsubscribe, and then a handler runs after the object it captured is gone. Make that hard to get wrong."

```cpp
class Subscription {
 public:
  Subscription(std::weak_ptr<State> s, uint64_t id) : s_(std::move(s)), id_(id) {}
  Subscription(Subscription&& o) noexcept : s_(std::move(o.s_)), id_(o.id_) { o.s_.reset(); }
  Subscription& operator=(Subscription&& o) noexcept {
    if (this != &o) { reset(); s_ = std::move(o.s_); id_ = o.id_; o.s_.reset(); }
    return *this;
  }
  Subscription(const Subscription&) = delete;
  Subscription& operator=(const Subscription&) = delete;
  ~Subscription() { reset(); }
  void reset();  // if the bus still exists (s_.lock()), remove id_ from it
 private:
  std::weak_ptr<State> s_;  // safe even if the bus is destroyed first
  uint64_t id_ = 0;
};
// [[nodiscard]] Subscription subscribe(Fn fn);
```

**What to ask**
- "A class captures this in its handler and stores the Subscription as a member. Where should the member go?" → last: destroyed first (reverse declaration order), so handler can't run during teardown; **then:** "Why weak\_ptr to the bus, not a raw pointer?" → Subscription can outlive the bus; destructor finds it gone, does nothing

## Extension many threads

```cpp
void publish(const Event& e) {
  std::shared_ptr<const Map> snap;
  { std::lock_guard lk(s_->m); snap = s_->handlers; }  // take a snapshot under the lock
  for (auto& [id, h] : *snap) (*h)(e);                 // call handlers without it
}
// subscribe and unsubscribe: lock, copy the map, change the copy, swap it in (copy-on-write).
```

**What to ask**
- "Why not just hold the lock while calling the handlers?" → handler that subscribes, unsubscribes or publishes retakes the lock: deadlock (UB with non-recursive mutex); also serialises publishers; **then:** "After unsubscribe() returns, can another thread still call that handler?" → yes, if its snapshot predates it. Real fix: unsubscribe waits for in-flight publishes. Good talk-only level C question

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working; once asked, sees adding during publish is a problem |
| B | Stage B with safe iteration; finds self-unsubscribe bug when asked "is it correct?" |
| C | Finds the bug unprompted, move-only Subscription, explains member order, talks threading |

**Red flags:**
- Erases from the container inside the loop walking it
- Calls handlers while holding a lock
- Can't say what a lambda's captures are or where they live

---

← [[Object Cache|Object Cache]] | [[Rate Limiter|Rate Limiter]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · **Event Bus** · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
