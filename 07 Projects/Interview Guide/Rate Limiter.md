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

**Why this exercise:** everyone understands the problem, the core is ten lines, and every stage asks them to reason about time and memory rather than recall an API. Stage B's "which clients can I safely forget?" is exactly the think-about-what-you're-doing moment.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | One limiter | 0–7 | Target | Quick | Quick |
| B | One limit per client, without memory growing forever | 7–14 | Stretch | Target | Quick |
| C | Compare with an exact sliding window | 14–18 | — | Talk | Target |
| Extension | Many threads | Spare time | — | Talk | Talk or code |

## Stage A: a token bucket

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
| Fixed window: count requests per whole second | Simplest, but allows twice the limit around a window boundary (a full window's worth at 0.99 s and again at 1.01 s) |
| Sliding window log: keep every request time | Exact, but memory grows with the limit (stage C) |
| Sliding window counter: weight the previous window's count | Close to exact with two numbers |
| Token bucket (ours) | Two numbers, allows controlled bursts |
| Leaky bucket: queue requests and release them at a fixed rate | Smooths the output instead of rejecting, but adds a queue and latency |

**What to ask**

- **Ask:** "Why not a timer that adds a token every 100 ms?"
  - **Answer:** a timer per limiter costs a thread or timer wheel entry each. Computing the refill from the elapsed time when a request arrives gives the same answer with no background work.
  - **Leads to:** "What if now goes backwards?" → with this code, tokens shrink and could go negative. Use a monotonic clock (std::chrono::steady\_clock, never the wall clock), and ignore negative elapsed time defensively.
- **Ask:** "Is double a good type for the tokens?"
  - **Answer:** fine here, but floating-point rounding means tiny amounts can be lost or gained over millions of calls. Integer micro-tokens avoid it.
  - **Leads to:** "How do you test this without sleeping?" → pass the time in, as the stub does, so tests are instant and repeatable.

## Stage B: one bucket per client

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

- **Ask:** "Which clients can you safely forget?"
  - **Answer:** any client whose bucket has refilled completely: a new bucket starts full, so recreating it later behaves exactly the same. Nothing is lost by evicting it.
  - **Leads to:** "Sweeping millions of entries every few seconds is slow. Alternatives?" → an LRU list ordered by last request (evict from the old end), or a timer wheel by idle time.
- **Ask:** "try\_emplace or operator\[\]?"
  - **Answer:** operator\[\] needs a default constructor and would build a bucket with no rate. try\_emplace constructs in place with arguments, only if the key is missing.
  - **Leads to:** "What's the memory cost per client?" → the key string, the bucket (two doubles and a time), and the hash node: roughly 64–100 bytes.

## Stage C: compare with an exact sliding window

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

- **Ask:** "A million clients, each allowed 1,000 requests a minute. Bucket or window?"
  - **Answer:** the window stores up to 1,000 times per client, about 8 KB each and 8 GB in total. The bucket needs about 24 bytes per client. Exactness rarely matters enough to pay for that.
  - **Leads to:** "When would you need the exact one?" → billing or hard contractual limits, where every request must be counted.

## Extension: many threads

```cpp
bool allow(const std::string& client, Time now) {
  Shard& s = shards_[std::hash<std::string>{}(client) % shards_.size()];
  std::lock_guard lk(s.m);  // threads on different shards don't contend
  return s.limiter->allow(client, now);
}
```

**What to ask**

- **Ask:** "Why shard instead of one lock?"
  - **Answer:** one lock serialises every request on every core. N shards, each with its own lock, let threads working on different clients run in parallel.
  - **Leads to:** "The limit must hold across ten servers. Now what?" → keep the buckets in a shared store with an atomic update (Redis with a script, for example), or give each server a tenth of the limit and accept some unfairness.

## What good looks like

| Level | Expect |
| --- | --- |
| A | A working token bucket or fixed window, and can explain its weakness |
| B | Per-client map with a correct eviction rule they can justify |
| C | Compares the designs with numbers, handles the clock properly, and shards for concurrency |

**Red flags:** a sleeping thread per client; a map that only ever grows; using the wall clock.

---

← [[Event Bus|Event Bus]] | [[String Interner|String Interner]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · **Rate Limiter** · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
