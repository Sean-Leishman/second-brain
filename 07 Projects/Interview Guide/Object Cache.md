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

**Why this exercise:** the purpose is easy to explain, stage A takes five minutes, and from there every stage is an ownership decision: who keeps the object alive, and for how long? The concurrency stage is a real problem (loading once), not just "add a mutex".

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Load each key once and share it | 0–8 | Target | Quick | Quick |
| B | Free objects nobody uses any more | 8–15 | Stretch | Target | Quick |
| C | Many threads call get() at once; still load each key once | 15–25 | — | Talk | Target |

## Stage A: load once, share it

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

- **Ask:** "Why return shared\_ptr\<const V> rather than a V or a V&?"
  - **Answer:** returning V copies the expensive object every time. A V& dangles if the cache ever removes the entry. shared\_ptr shares one object and keeps it alive while anyone uses it, and const means readers can't change it, so several threads can read it at once without a data race.
  - **Leads to:** "What's wrong with this cache after a day of running?" → nothing is ever freed: memory only grows. That's stage B.

## Stage B: free what nobody uses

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
| weak\_ptr entries (ours) | Frees an object the moment its last user lets go. A key that's asked for again a second later is loaded again |
| Fixed-size LRU of shared\_ptrs | Keeps recently used objects even when nobody holds them, so repeated reads with gaps stay fast. Needs a size limit and an eviction policy |
| Both: weak map plus a small LRU of strong references | Shares everything in use, and keeps the hottest few warm |
| Custom deleter that removes the entry when the object dies | No stale entries, but the deleter runs on whichever thread drops the last reference, needs the cache's lock, and must cope with the cache already being destroyed |

**What to ask**

- **Ask:** "Expired entries stay in the map until someone asks for that key again. Does that matter?"
  - **Answer:** for many keys that are never asked for again, yes: the map grows with dead entries. Clean up on lookup (as above), with a periodic sweep, or with a deleter that erases the entry.
  - **Leads to:** "The objects were made with make\_shared. When is their memory actually freed?" → make\_shared puts the object and the control block in one allocation. The object is destroyed when the last shared\_ptr goes, but the memory is freed only when the last weak\_ptr goes too, and the cache holds one. So an expired entry keeps the whole object's memory until it's erased. That's the make\_shared stretch question in Start here.
- **Ask:** "When would you choose LRU instead?"
  - **Answer:** when the same keys come back after short gaps with nobody holding them in between, so freeing immediately means loading again and again.
  - **Leads to:** "How would you implement the LRU?" → a std::list in recency order plus an unordered\_map from key to list iterator: O(1) lookup, move-to-front and eviction.

## Stage C: many threads, load once

**Say:** "Now many threads call get() at once. Two threads asking for the same missing key should cause one load, not two."

Candidates usually go through three attempts. **1:** one lock around the whole get(): correct, but a slow load blocks every other key. **2:** unlock while loading: now two threads that miss the same key both load it. **3:** the first thread to miss leaves a "loading" marker that others wait on:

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

The tests check that 8 threads asking for one key at once cause exactly one load and all get the same object, and that when the loader throws, every waiting caller sees the error and a later call retries.

**Other designs:** a mutex per key (an extra map of mutexes, and when do you delete them?); a condition variable with a "loading" flag per entry instead of a future; or sharding the cache into N maps, each with its own lock, which reduces contention but still needs one of the above to load once.

**What to ask**

- **Ask:** "Why not hold the lock while loading? It's much simpler."
  - **Answer:** the load is the slow part. Holding the lock makes every thread wait, even for keys that are already cached.
  - **Leads to:** "The loader for key X calls get(X) itself. What happens?" → it waits on its own future forever: a deadlock. Detecting it needs the loading thread's id stored with the marker.
- **Ask:** "What if the load throws?"
  - **Answer:** set the exception on the promise so every waiter's get() rethrows it, and remove the "loading" marker so the next call tries again instead of waiting on a failed load forever.
  - **Leads to:** "Should a failure be cached?" → sometimes: caching "this key doesn't exist" briefly (a negative cache) stops a flood of retries for a missing file.

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working, explains why shared\_ptr, and spots that memory only grows |
| B | weak\_ptr version on their own, with a plan for stale entries; can compare with LRU |
| C | Reaches load-once with a future or a condition variable, keeps the load outside the lock, handles a throwing loader |

**Red flags:** returns a reference into the map; holds the lock across the load and doesn't see why that's a problem; a waiting thread never wakes when the load fails.

---

← [[Timer Scheduler|Timer Scheduler]] | [[Event Bus|Event Bus]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · **Object Cache** · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
