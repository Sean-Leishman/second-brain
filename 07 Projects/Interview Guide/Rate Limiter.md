---
title: Rate Limiter
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Alternative exercise on time and memory trade-offs: token bucket, per-client eviction, sharding.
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

# Rate Limiter

**Alternative exercise, lighter on C++ and heavier on reasoning. 20 minutes.**

**Say:** "Write a rate limiter. allow(now) returns true if a request may go ahead. Allow bursts of up to burst requests, refilling at rate requests per second. Time is a number of milliseconds we pass in."

**Give them:** a starter file (allow() that always says yes, and a test for a 10-per-second limiter with bursts of 3).

**Why this exercise:** ten-line core; every stage is reasoning about time and memory, peaking at stage B's "which clients can I safely forget?".

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | One limiter | 0–7 | Target | Quick | Quick |
| B | One limit per client, without memory growing forever | 7–14 | Stretch | Target | Quick |
| C | Compare with an exact sliding window | 14–18 | — | Talk | Target |
| Extension | Many threads | Spare time | — | Talk | Talk or code |

## Stage A token bucket

```cpp
class TokenBucket {
 public:
  TokenBucket(double rate_per_sec, double burst, Time now = 0)
      : rate_(rate_per_sec / 1000.0), burst_(burst), tokens_(burst), last_(now) {}
  bool allow(Time now) {
    tokens_ = std::min(burst_, tokens_ + (now - last_) * rate_);  // refill lazily: no timer thread
    last_ = now;
    if (tokens_ < 1.0) return false;
    tokens_ -= 1.0;
    return true;
  }
 private:
  double rate_, burst_, tokens_;  // rate_ is tokens per millisecond
  Time last_;
};
```

**Other designs**

| Design | Trade-off |
| --- | --- |
| Fixed window: count requests per whole second | Simplest; allows 2x the limit at a boundary (full window at 0.99 s and again at 1.01 s) |
| Sliding window log: keep every request time | Exact; memory grows with the limit (stage C) |
| Sliding window counter: weight the previous window's count | Near exact with two numbers |
| Token bucket (ours) | Two numbers, controlled bursts |
| Leaky bucket: queue requests and release them at a fixed rate | Smooths instead of rejecting; adds a queue and latency |

**What to ask**
- "Why not a timer that adds a token every 100 ms?" → thread or timer-wheel entry per limiter; computing refill from elapsed time on arrival gives the same answer, no background work; **then:** "What if now goes backwards?" → tokens shrink, may go negative. Monotonic clock (std::chrono::steady\_clock, never wall clock); ignore negative elapsed defensively
- "Is double a good type for the tokens?" → fine here; rounding can lose or gain tiny amounts over millions of calls; integer micro-tokens avoid it; **then:** "How do you test this without sleeping?" → pass time in, as the stub does: instant, repeatable tests

## Stage B one bucket per client

**Say:** "Each client gets its own limit. There are millions of clients, and most come and go."

```cpp
bool allow(const std::string& client, Time now) {
  auto it = buckets_.try_emplace(client, rate_, burst_, now).first;  // a new client starts full
  return it->second.allow(now);
}
// Call every few seconds: a bucket that has been idle long enough is full again,
// so forgetting it changes nothing.
size_t evict_idle(Time now) {
  return std::erase_if(buckets_, [&](const auto& kv) { return kv.second.idle_and_full(now); });
}
```

**What to ask**
- "Which clients can you safely forget?" → any whose bucket has fully refilled: new buckets start full, so recreating behaves identically; **then:** "Sweeping millions of entries every few seconds is slow. Alternatives?" → LRU list by last request (evict old end), or timer wheel by idle time
- "try\_emplace or operator\[\]?" → operator\[\] needs a default constructor, builds a bucket with no rate; try\_emplace constructs in place with args, only if key missing; **then:** "What's the memory cost per client?" → key string, bucket (two doubles and a time), hash node: roughly 64–100 bytes

## Stage C exact sliding window

```cpp
// At most limit requests in any window of window_ ms.
bool allow(Time now) {
  while (!times_.empty() && times_.front() <= now - window_) times_.pop_front();
  if (times_.size() >= limit_) return false;
  times_.push_back(now);
  return true;
}
// std::deque<Time> times_;
```

**What to ask**
- "A million clients, each allowed 1,000 requests a minute. Bucket or window?" → window: up to 1,000 times per client, ~8 KB each, 8 GB total; bucket ~24 bytes per client; exactness rarely worth it; **then:** "When would you need the exact one?" → billing or hard contractual limits, every request counted

## Extension many threads

```cpp
bool allow(const std::string& client, Time now) {
  Shard& s = shards_[std::hash<std::string>{}(client) % shards_.size()];
  std::lock_guard lk(s.m);  // threads on different shards don't contend
  return s.limiter->allow(client, now);
}
```

**What to ask**
- "Why shard instead of one lock?" → one lock serialises every request on every core; N locked shards let different clients run in parallel; **then:** "The limit must hold across ten servers. Now what?" → shared store with atomic update (e.g. Redis with a script), or each server gets a tenth of the limit, accept some unfairness

## What good looks like

| Level | Expect |
| --- | --- |
| A | Working token bucket or fixed window; can explain its weakness |
| B | Per-client map with a justified, correct eviction rule |
| C | Compares designs with numbers, handles the clock, shards for concurrency |

**Red flags:**
- A sleeping thread per client
- A map that only ever grows
- Using the wall clock

---

← [[Event Bus|Event Bus]] | [[String Interner|String Interner]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · **Rate Limiter** · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
