---
title: Short C++ Questions
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Seven 5-10 minute C++ mechanism questions, each with prompt, traps, continuations and reference code.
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

# Short C++ Questions

- Small exercises like the Counter question; one C++ mechanism each, a few minutes to write
- Warm-up before the main exercise, or chain two or three for level A instead of a core exercise
- Reference solutions: -Wall -Wextra -Werror, pass ASan and UBSan; threaded ones also TSan

| Question | Best for | Time | What it tests |
| --- | --- | --- | --- |
| Counter: count live objects | A | 5 min | Static members, the copy constructor, RAII |
| ScopeGuard: run code at scope exit | A–B | 7 min | RAII beyond memory, move-only types, noexcept destructors |
| UniqueFd: own a file descriptor | A–B | 8 min | Rule of five, move semantics, self-move |
| Singleton and static initialisation order | B | 5 min | Magic statics, the initialisation order fiasco |
| Mini shared\_ptr | B–C | 10 min | Reference counting, atomics, memory ordering |
| Spot the bug (snippets) | A–C | 1–2 min each | Reading code: lifetimes, iterators, RAII mistakes |

## 11.1 Counter count live objects
*Level A*
**Ask:** "Write a class that always knows how many of its objects currently exist."
**Want to hear:**
- Static counter: ++ in every constructor, -- in destructor

**Traps:**
- Missing copy constructor: count drifts, can go negative; test with vector growth
- Changing count in operator=: assignment creates no object
- Pre-C++17 static member needs one .cpp definition: "Where does count\_'s storage live?"

**Follow-ups:**
- "Make it thread-safe" → std::atomic\<int>, relaxed (only the count matters)
- "Separate counts for Order and Trade, written once" → CRTP: `template <class T> class Counted`, `struct Order : Counted<Order>`
- "Does a moved-from object count?" → yes, exists until destroyed

```cpp
#include <atomic>

// Stage 1: count live objects of one class.
class Counter {
 public:
  Counter() { ++count_; }
  Counter(const Counter&) { ++count_; }             // trap: forget this and the count drifts
  Counter& operator=(const Counter&) = default;     // assignment creates no new object
  ~Counter() { --count_; }
  static int count() { return count_; }
 private:
  inline static int count_ = 0;                     // C++17; before that, define it in one .cpp
};

// Continuations 1 and 2: thread-safe, with a separate count per type (CRTP).
template <class T>
class Counted {
 public:
  static int alive() { return alive_.load(std::memory_order_relaxed); }
 protected:                                         // only usable as a base class
  Counted() { alive_.fetch_add(1, std::memory_order_relaxed); }
  Counted(const Counted&) : Counted() {}
  Counted(Counted&&) noexcept : Counted() {}        // a moved-from object still exists
  Counted& operator=(const Counted&) = default;
  Counted& operator=(Counted&&) = default;
  ~Counted() { alive_.fetch_sub(1, std::memory_order_relaxed); }
 private:
  inline static std::atomic<int> alive_{0};
};

struct Order : Counted<Order> {};
struct Trade : Counted<Trade> {};
```

## 11.2 ScopeGuard run code at scope exit
*Level A–B*
**Ask:** "Run a piece of code when the current scope ends, however it ends." (e.g. roll back a half-written file)
**Want to hear:**
- Class template storing a callable, called in the destructor
- dismiss() for the success path

**Traps:**
- Copyable guard runs twice: delete copies, moves deactivate source
- Throwing action: destructors noexcept, std::terminate. "What if the rollback fails?"

**Follow-ups:**
- "Roll back only on exception" → std::uncaught\_exceptions() at construction vs destructor (ScopeFail below)
- "Where in a real system?" → delete temp file on failed publish, release a lock, restore state

```cpp
#include <exception>
#include <utility>

// Stages 1-2: run a callable when the scope ends, unless dismissed.
template <class F>
class ScopeGuard {
 public:
  explicit ScopeGuard(F f) : f_(std::move(f)) {}
  ScopeGuard(ScopeGuard&& o) noexcept : f_(std::move(o.f_)), active_(std::exchange(o.active_, false)) {}
  ScopeGuard(const ScopeGuard&) = delete;           // a copy would run the action twice
  ScopeGuard& operator=(const ScopeGuard&) = delete;
  ScopeGuard& operator=(ScopeGuard&&) = delete;
  ~ScopeGuard() { if (active_) f_(); }              // destructors are noexcept: f must not throw
  void dismiss() noexcept { active_ = false; }      // "commit": skip the rollback
 private:
  F f_;
  bool active_ = true;
};

// Continuation: run only if the scope is left by an exception.
template <class F>
class ScopeFail {
 public:
  explicit ScopeFail(F f) : f_(std::move(f)), entered_(std::uncaught_exceptions()) {}
  ScopeFail(const ScopeFail&) = delete;
  ScopeFail& operator=(const ScopeFail&) = delete;
  ~ScopeFail() { if (std::uncaught_exceptions() > entered_) f_(); }
 private:
  F f_;
  int entered_;
};
```

## 11.3 UniqueFd own a file descriptor
*Level A–B*
**Ask:** "A class that owns a Linux file descriptor and closes it exactly once."
**Want to hear:**
- Close in destructor; copy deleted; moves transfer ownership
- release() and reset()

**Traps:**
- Default copy or move: double close, may close a reused fd (someone else's file)
- Self-move (`a = std::move(a)`) closing its own fd
- Moves not noexcept: vector\<UniqueFd> can't move on growth

**Follow-ups:**
- "Use unique\_ptr instead?" → yes for FILE\* (`std::unique_ptr<FILE, decltype(&fclose)>`); awkward for int fd, expects a pointer
- "close() errors in a destructor?" → can't throw: log; offer explicit close() returning the error

**Bonus (credit only unprompted):**
- "close() gives EINTR. Retry?" → not on Linux: fd already freed, may be reused by another thread, retry closes its file; POSIX unclear as systems differed. close() can report earlier write errors (EIO, NFS): fsync first for durability. **then:** "Destructor on close() error?" → log, never retry or throw; explicit close() for callers who care

```cpp
#include <unistd.h>
#include <utility>

// Own a file descriptor: closed exactly once, move-only.
class UniqueFd {
 public:
  UniqueFd() = default;
  explicit UniqueFd(int fd) noexcept : fd_(fd) {}
  ~UniqueFd() { reset(); }

  UniqueFd(const UniqueFd&) = delete;               // two owners -> double close
  UniqueFd& operator=(const UniqueFd&) = delete;
  UniqueFd(UniqueFd&& o) noexcept : fd_(o.release()) {}
  UniqueFd& operator=(UniqueFd&& o) noexcept {
    if (this != &o) reset(o.release());             // self-move must not close our own fd
    return *this;
  }

  int get() const noexcept { return fd_; }
  explicit operator bool() const noexcept { return fd_ >= 0; }
  int release() noexcept { return std::exchange(fd_, -1); }
  void reset(int fd = -1) noexcept {
    if (fd_ >= 0) ::close(fd_);                     // discuss: close() errors are ignored here
    fd_ = fd;
  }
 private:
  int fd_ = -1;
};
```

## 11.5 Singleton and static initialisation order
*Level B*
**Ask:** "Exactly one Registry, created on first use, safe from any thread."
**Want to hear:**
- Meyers singleton: function-local static returned by reference, copy deleted

**Traps:**
- Hand-rolled double-checked locking on a plain pointer: data race; local static already solves it
- Global instead: "Global in a.cpp uses one in b.cpp from its constructor?" → static initialisation order fiasco: unspecified cross-TU order, may use unconstructed object; local static fixes it

**Follow-ups:**
- "Destruction at exit?" → reverse construction order; a later destructor may use a dead static
- "Why dislike singletons?" → hidden global state, hard to test or mock; pass dependencies in

```cpp
class Registry {
 public:
  static Registry& instance() {
    static Registry r;                               // built on first call, thread-safe since C++11
    return r;
  }
  Registry(const Registry&) = delete;
  Registry& operator=(const Registry&) = delete;
 private:
  Registry() = default;
};
```

## 11.6 Mini shared ptr
*Level B–C*
**Ask:** "Simple shared\_ptr: copies share ownership, delete when the last goes."
**Want to hear:**
- Pointer plus heap-allocated count; ++ on copy, -- in destructor, delete at zero

**Traps:**
- Count stored in the SharedPtr, not shared on the heap
- Self-assignment frees before copying; copy-and-swap avoids it
- Non-atomic count: concurrent copies corrupt it. "Which memory order?" → relaxed increment, acq\_rel decrement (last owner sees all writes before delete)
- Forgetting to delete the count

**Follow-ups:**
- "Add weak\_ptr" → weak count in control block; object deleted at strong 0, block at weak 0
- "Why make\_shared?" → one allocation, cache-friendlier; memory held until last weak\_ptr goes
- "Is shared\_ptr thread-safe?" → count yes, object no; two threads assigning one variable race: std::atomic\<std::shared\_ptr> (C++20)

```cpp
#include <atomic>
#include <utility>

template <class T>
class SharedPtr {
 public:
  SharedPtr() = default;
  explicit SharedPtr(T* p) : ptr_(p), cnt_(p ? new std::atomic<long>(1) : nullptr) {}
  SharedPtr(const SharedPtr& o) noexcept : ptr_(o.ptr_), cnt_(o.cnt_) {
    if (cnt_) cnt_->fetch_add(1, std::memory_order_relaxed);   // relaxed is enough to increment
  }
  SharedPtr(SharedPtr&& o) noexcept
      : ptr_(std::exchange(o.ptr_, nullptr)), cnt_(std::exchange(o.cnt_, nullptr)) {}
  SharedPtr& operator=(SharedPtr o) noexcept {      // copy-and-swap: handles self-assignment
    swap(o);
    return *this;
  }
  ~SharedPtr() {
    // acq_rel: the last owner must see every other owner's writes before deleting.
    if (cnt_ && cnt_->fetch_sub(1, std::memory_order_acq_rel) == 1) {
      delete ptr_;
      delete cnt_;
    }
  }
  void swap(SharedPtr& o) noexcept { std::swap(ptr_, o.ptr_); std::swap(cnt_, o.cnt_); }
  T* get() const noexcept { return ptr_; }
  T& operator*() const noexcept { return *ptr_; }
  T* operator->() const noexcept { return ptr_; }
  long use_count() const noexcept { return cnt_ ? cnt_->load(std::memory_order_relaxed) : 0; }
 private:
  T* ptr_ = nullptr;
  std::atomic<long>* cnt_ = nullptr;
};
```

## 11.7 Spot the bug
*Level A–C · 1–2 min each, roughly easiest first*
**Ask:** show one snippet: "What's wrong, and how would you fix it?"

| Snippet | Bug | Fix |
| --- | --- | --- |
| `const std::string& name() { std::string s = load(); return s; }` | Returns a reference to a local, which dangles | Return by value. Copy elision makes it cheap |
| `for (size_t i = v.size() - 1; i >= 0; --i)` | size\_t is unsigned, so i >= 0 is always true; also underflows when v is empty | Loop with `for (size_t i = v.size(); i-- > 0;)` or use reverse iterators |
| `for (auto it = v.begin(); it != v.end(); ++it) if (*it % 2 == 0) v.erase(it);` | erase invalidates it, then ++it is undefined behaviour | `it = v.erase(it)` without the ++, or `std::erase_if(v, pred)` (C++20) |
| `int& first = v[0]; v.push_back(42); first = 7;` | push\_back can reallocate, so first dangles | Take the reference after the push\_back, or keep an index |
| `Base* b = new Derived; delete b;` where Base has no virtual destructor | Undefined behaviour, and Derived's destructor never runs | Make `~Base()` virtual, or use unique\_ptr\<Derived> |
| `const std::string s = make(); std::string t = std::move(s);` | Moving from const silently copies | Don't make s const if you intend to move from it |
| `std::thread t([&] { use(buf); }); t.detach();` inside a function with local buf | The thread can outlive buf, so it reads freed stack memory | Capture by value, join before returning, or use std::jthread |
| `std::lock_guard<std::mutex>{m_}; ++count_;` | Creates a temporary that unlocks at the semicolon, so ++count\_ is unprotected | Name it: `std::lock_guard lk(m_);` |
| `std::shared_ptr<Node> self() { return std::shared_ptr<Node>(this); }` | Creates a second control block, so the object is deleted twice | Inherit from `std::enable_shared_from_this<Node>` and return `shared_from_this()` |
| `class Logger { std::thread worker_; std::mutex m_; std::deque<Msg> q_; ... }` | The thread starts before m\_ and q\_ are constructed, because members are initialised in declaration order | Declare worker\_ last |


---

← [[Undo and Redo|Undo and Redo]]

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · **Short C++ Questions**
