---
title: Object Cache
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Alternative exercise on shared_ptr/weak_ptr ownership and loading once under concurrency.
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

# Object Cache

**Alternative exercise, strongest on ownership and concurrency. 25 minutes.**

**Say:** "Loading an object is expensive: think of parsing a file's metadata. Many parts of the program ask for the same key and only read the result. Write get(key, loader) that loads each key once and gives everyone the same object."

**Give them:** a starter file (get() that loads every time, and a test that expects one load).

**Why this exercise:** quick stage A, then every stage is an ownership decision; stage C is real load-once, not "add a mutex".

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Load each key once and share it | 0–8 | Target | Quick | Quick |
| B | Free objects nobody uses any more | 8–15 | Stretch | Target | Quick |
| C | Many threads call get() at once; still load each key once | 15–25 | — | Talk | Target |

## Stage A load once and share

```cpp
std::shared_ptr<const V> get(const K& k, const std::function<V(const K&)>& load) {
  if (auto it = m_.find(k); it != m_.end()) return it->second;
  auto p = std::make_shared<const V>(load(k));
  m_.emplace(k, p);
  return p;
}
// std::unordered_map<K, std::shared_ptr<const V>> m_;
```

**What to ask**
- "Why return shared\_ptr\<const V> rather than a V or a V&?" → V copies the expensive object each time; V& dangles if the entry is removed; shared\_ptr shares one object, keeps it alive; const means concurrent reads without a data race; **then:** "What's wrong with this cache after a day of running?" → nothing freed, memory only grows. Leads into stage B

## Stage B free what nobody uses

**Say:** "The cache shouldn't keep objects alive by itself. When nobody holds an object any more, it should go."

```cpp
std::shared_ptr<const V> get(const K& k, const std::function<V(const K&)>& load) {
  if (auto it = m_.find(k); it != m_.end()) {
    if (auto p = it->second.lock()) return p;  // someone still holds it: share it
    m_.erase(it);                              // expired: drop the stale entry
  }
  auto p = std::make_shared<const V>(load(k));
  m_.emplace(k, p);
  return p;
}
// std::unordered_map<K, std::weak_ptr<const V>> m_;  // weak: doesn't keep objects alive
```

**Other designs**

| Design | Trade-off |
| --- | --- |
| weak\_ptr entries (ours) | Frees on last release; a key asked for a second later is reloaded |
| Fixed-size LRU of shared\_ptrs | Keeps recent objects with no holders, so gapped re-reads stay fast. Needs size limit and eviction policy |
| Both: weak map plus a small LRU of strong references | Shares everything in use, keeps hottest few warm |
| Custom deleter that removes the entry when the object dies | No stale entries; but runs on whichever thread drops the last ref, needs the cache lock, must cope with cache already destroyed |

**What to ask**
- "Expired entries stay in the map until someone asks for that key again. Does that matter?" → yes for many never-repeated keys: map fills with dead entries. Clean on lookup, periodic sweep, or erasing deleter; **then:** "The objects were made with make\_shared. When is their memory actually freed?" → one allocation for object and control block; object destroyed at last shared\_ptr, memory freed only at last weak\_ptr. Cache holds one, so expired entry keeps the memory until erased. Callback to the make\_shared stretch question in Start here
- "When would you choose LRU instead?" → same keys return after short gaps with no holders, so freeing immediately means reloading repeatedly; **then:** "How would you implement the LRU?" → std::list in recency order plus unordered\_map key → list iterator; O(1) lookup, move-to-front, eviction

## Stage C many threads load once

**Say:** "Now many threads call get() at once. Two threads asking for the same missing key should cause one load, not two."

Usual three attempts:
1. One lock around get(): correct, but a slow load blocks every key
2. Unlock while loading: two missers both load
3. First misser leaves a "loading" marker others wait on:

```cpp
Ptr get(const K& k, const std::function<V(const K&)>& load) {
  std::unique_lock lk(m_);
  if (auto it = ready_.find(k); it != ready_.end()) {
    if (auto p = it->second.lock()) return p;
    ready_.erase(it);
  }
  if (auto it = loading_.find(k); it != loading_.end()) {
    auto f = it->second;  // copy the future before unlocking
    lk.unlock();
    return f.get();       // waits for the loader; rethrows if it failed
  }
  std::promise<Ptr> promise;
  loading_.emplace(k, promise.get_future().share());
  lk.unlock();            // never hold the lock during the slow load
  try {
    Ptr v = std::make_shared<const V>(load(k));
    lk.lock(); ready_[k] = v; loading_.erase(k); lk.unlock();
    promise.set_value(v);
    return v;
  } catch (...) {
    lk.lock(); loading_.erase(k); lk.unlock();  // a later call can try again
    promise.set_exception(std::current_exception());
    throw;
  }
}
// std::unordered_map<K, std::weak_ptr<const V>> ready_;
// std::unordered_map<K, std::shared_future<Ptr>> loading_;
```

Tests: 8 threads on one key → exactly one load, same object; throwing loader → every waiter sees the error, a later call retries.

**Other designs:**
- Mutex per key: extra map of mutexes; when do you delete them?
- Condition variable plus per-entry "loading" flag instead of a future
- Shard into N maps with own locks: less contention, still needs one of the above for load-once

**What to ask**
- "Why not hold the lock while loading? It's much simpler." → load is the slow part; every thread waits, even for cached keys; **then:** "The loader for key X calls get(X) itself. What happens?" → waits on its own future forever: deadlock. Detecting needs loader thread id stored with the marker
- "What if the load throws?" → set exception on the promise so every waiter rethrows; remove the marker so the next call retries rather than waiting forever; **then:** "Should a failure be cached?" → sometimes: brief negative cache stops a retry flood for a missing file

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working, explains why shared\_ptr, spots memory only grows |
| B | weak\_ptr version unaided, plan for stale entries; compares with LRU |
| C | Load-once with future or CV, load outside the lock, handles throwing loader |

**Red flags:**
- Returns a reference into the map
- Holds the lock across the load, can't see why that's bad
- Waiting thread never wakes when the load fails

---

← [[Timer Scheduler|Timer Scheduler]] | [[Event Bus|Event Bus]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · **Object Cache** · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
