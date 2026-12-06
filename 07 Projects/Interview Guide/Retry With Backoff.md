---
title: Retry With Backoff
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Exercise: retries with exponential backoff, jitter, a deadline, retryable errors, cancellation.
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

# Retry With Backoff

**Alternative exercise, practical and good for level A–B. 15–20 minutes.**

**Say:** "A call to another service sometimes fails because it's busy. Write a function that retries it." Then add requirements one at a time: wait between attempts, give up after a deadline, and don't retry errors that can't succeed.

**Give them:** a starter file (an Error type, Result = std::expected of int or Error, an empty Retry, and a test with an operation that fails twice).

**Why this exercise:** every system has this code, and naive versions cause real outages (retry storms). It tests careful loops, time, error classification, and testability: a strong candidate makes time and sleeping injectable so tests don't wait.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Up to N attempts | 0–5 | Target | Quick | Quick |
| B | Exponential backoff with jitter | 5–10 | Stretch | Target | Quick |
| C | Overall deadline; only retry retryable errors | 10–16 | — | Stretch | Target |
| Extension | Cancellation from another thread | Spare time | — | Talk | Talk or code |

## Stage A: N attempts

```cpp
Result Retry(const std::function<Result()>& op, int attempts) {
  Result r = op();
  for (int i = 1; i < attempts && !r; ++i) r = op();
  return r;  // success, or the last error
}
```

**What to ask**

- **Ask:** "If every attempt fails, what should it return?"
  - **Answer:** the last error, so the caller sees why it failed. Returning a bare false loses that.
  - **Leads to:** "The service is overloaded and 1,000 clients each retry instantly. What happens?" → they hammer it harder (a retry storm), so wait between attempts: stage B.

## Stage B: exponential backoff with jitter

```cpp
struct Backoff {
  ms base{100}, cap{10'000};
  ms delay(int attempt, std::mt19937& rng) const {   // attempt 0, 1, 2, ...
    auto exp = std::min<long long>(cap.count(), base.count() << std::min(attempt, 30));
    std::uniform_int_distribution<long long> d(0, exp);  // "full jitter": anywhere in [0, exp]
    return ms(d(rng));
  }
};
// In the loop: sleep(b.delay(i - 1, rng)); then try again.
// sleep is a parameter, so tests record the delays instead of waiting.
```

**Traps:** no cap, so the delay grows to hours or the shift overflows; no jitter, so clients that failed together retry together; calling std::this\_thread::sleep\_for directly, so the tests take minutes.

**What to ask**

- **Ask:** "Why the randomness?"
  - **Answer:** clients that failed at the same moment would otherwise retry at the same moments too, in synchronised waves. Jitter spreads them out. "Full jitter" (uniform between 0 and the backoff) spreads load best.
  - **Leads to:** "How do you test this without waiting?" → pass the sleep function (and the clock, and the random generator) in, as here; tests record what it would have slept.

## Stage C: a deadline, and errors that aren't worth retrying

```cpp
Result Retry(const Op& op, const Backoff& b, std::mt19937& rng, const Sleep& sleep,
             const std::function<ms()>& now, ms deadline) {
  for (int attempt = 0;; ++attempt) {
    Result r = op();
    if (r || !r.error().retryable) return r;   // success, or retrying can't help
    ms wait = b.delay(attempt, rng);
    if (now() + wait >= deadline) return r;    // the next try would land past the deadline
    sleep(wait);
  }
}
```

**What to ask**

- **Ask:** "Which errors should you retry?"
  - **Answer:** ones that might succeed later: timeouts, "busy" or "unavailable", a dropped connection. Not ones that will fail the same way: bad input, permission denied, not found. Retrying those just wastes time and load.
  - **Leads to:** "Is it safe to retry a request that timed out?" → only if it's idempotent: the first attempt may have succeeded and only the reply was lost. Retrying "debit £100" could debit twice; fix it with an idempotency key the server deduplicates on.
- **Ask:** "Why a deadline as well as an attempt limit?"
  - **Answer:** the caller cares about total time, not attempt counts; backoff makes later attempts slower. Many systems pass the deadline down to the service so it can give up too.

## Extension: cancellation

```cpp
std::mutex m;
std::condition_variable_any cv;
// ... in the loop, instead of sleep(wait):
std::unique_lock lk(m);
cv.wait_for(lk, stop_token, wait, [] { return false; });  // returns early when stop is requested
if (stop_token.stop_requested()) return std::unexpected(Error{false, "cancelled"});
```

Listen for: a sleep that can be woken (a condition variable, std::stop\_token in C++20), not a plain sleep\_for that blocks shutdown for seconds. The test requests a stop during a 5-second backoff and checks it returns at once.

## What good looks like

| Level | Expect |
| --- | --- |
| A | Correct retry loop that returns the last error |
| B | Backoff with a cap and jitter, and can explain why each is there |
| C | Deadline, retryable vs permanent errors, idempotency, and injectable time for testing |

**Red flags:** retrying everything forever; no jitter or cap; a test that really sleeps; never asking whether the operation is safe to repeat.

---

← [[Join Two Inputs|Join Two Inputs]] | [[Write All and Read Full|Write All and Read Full]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · **Retry With Backoff** · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
