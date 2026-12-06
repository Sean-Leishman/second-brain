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

These are small exercises in the style of the Counter question. Each one tests a single C++ mechanism (static members, RAII, the rule of five, static initialisation, atomics) and can be written in a few minutes. Use one as a warm-up before the main exercise, or chain two or three of them for a level A candidate instead of a core exercise. Every reference solution below compiles with -Wall -Wextra -Werror and passes its tests under AddressSanitizer and UndefinedBehaviorSanitizer. The threaded ones also pass ThreadSanitizer.

| Question | Best for | Time | What it tests |
| --- | --- | --- | --- |
| Counter: count live objects | A | 5 min | Static members, the copy constructor, RAII |
| ScopeGuard: run code at scope exit | A–B | 7 min | RAII beyond memory, move-only types, noexcept destructors |
| UniqueFd: own a file descriptor | A–B | 8 min | Rule of five, move semantics, self-move |
| Singleton and static initialisation order | B | 5 min | Magic statics, the initialisation order fiasco |
| Mini shared\_ptr | B–C | 10 min | Reference counting, atomics, memory ordering |
| Spot the bug (snippets) | A–C | 1–2 min each | Reading code: lifetimes, iterators, RAII mistakes |

## 11.1 Counter: count live objects (level A)

**Prompt:** "Write a class that always knows how many of its objects currently exist."

**Listen for:** a static counter, incremented in every constructor and decremented in the destructor.

**Traps**

- **Forgetting the copy constructor.** The compiler-generated copy doesn't increment, so the count drifts and can go negative. Test it with `std::vector` growth, which copies elements and then destroys the old ones.
- **Changing the count in operator=.** Assignment doesn't create an object, so the count must not change.
- **Before C++17,** a static data member needs a definition in exactly one .cpp file. Ask: "Where does the storage for count\_ live?"

**Continuations**

1. "Make it thread-safe." Listen for: std::atomic\<int>. Relaxed ordering is enough, because only the count itself matters.
2. "I want a separate count for Order and for Trade without writing it twice." Listen for: CRTP, `template <class T> class Counted`, and `struct Order : Counted<Order>`.
3. "Does a moved-from object count?" Yes, it still exists until its destructor runs.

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

## 11.2 ScopeGuard: run code at scope exit (level A–B)

**Prompt:** "Write something that runs a piece of code when the current scope ends, however it ends." Example use: rolling back a half-written file.

**Listen for:** a class template that stores a callable and calls it in its destructor, plus a dismiss() method for the success path.

**Traps**

- **A copyable guard** runs the action twice. Copies must be deleted, and moves must deactivate the source.
- **An action that throws.** Destructors are noexcept by default, so this calls std::terminate. Ask: "What if the rollback itself fails?"

**Continuations**

1. "Only roll back if we left because of an exception." Listen for: std::uncaught\_exceptions() recorded at construction and compared in the destructor. The code is below as ScopeFail.
2. "Where would you use this in a real system?" Listen for: deleting a temp file if publishing fails, releasing a lock, restoring state.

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

## 11.3 UniqueFd: own a file descriptor (level A–B)

**Prompt:** "Write a class that owns a Linux file descriptor and closes it exactly once."

**Listen for:** close in the destructor, copying deleted, moves that transfer ownership, and release() and reset().

**Traps**

- **Default copy or move.** Both objects then hold the same int, so it's closed twice. The second close may hit an fd number that was reused, closing someone else's file.
- **Self-move assignment** (`a = std::move(a)`) closing its own descriptor.
- **Moves not marked noexcept.** A std::vector\<UniqueFd> then can't move its elements when it grows.

**Continuations**

1. "Can you use unique\_ptr instead?" Listen for: yes for FILE\* with a custom deleter (`std::unique_ptr<FILE, decltype(&fclose)>`), but awkward for an int fd, because unique\_ptr expects a pointer type.
2. "close() returns an error. What do you do in a destructor?" Listen for: you can't throw, so log it. Offer an explicit close() that reports errors for callers who care. Bonus: credit only if unprompted. To probe, ask:
   - **Ask:** "close() fails with EINTR. Do you retry?"
     - **Answer:** not on Linux. Linux frees the descriptor number before anything can fail, so after close() returns EINTR the number is already free. Another thread may have opened a file and been given the same number, and a retry would close that file instead: a rare, hard-to-find bug. Other systems behaved differently, which is why POSIX left it unclear. Separately, close() can report an earlier write error (EIO, especially on NFS), which is why code that needs durability calls fsync before close.
     - **Leads to:** "So what should UniqueFd's destructor do with a close() error?" → log it, never retry or throw, and offer an explicit close() that returns the error for callers who need it.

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

## 11.5 Singleton and static initialisation order (level B)

**Prompt:** "We need exactly one Registry, created the first time someone uses it, safe to call from any thread."

**Listen for:** the Meyers singleton, a function-local static returned by reference, with copying deleted.

**Traps**

- **Double-checked locking by hand** with a plain pointer. It's a data race without atomics, and the function-local static already solves it.
- **A global object instead.** Ask: "A global in a.cpp uses a global in b.cpp from its constructor. What can happen?" Listen for: the static initialisation order fiasco. The order across translation units is unspecified, so it may use an unconstructed object. A function-local static fixes this.

**Continuations**

1. "What about destruction order at exit?" Listen for: statics are destroyed in reverse order of construction, so a later destructor may use one that's already gone.
2. "Why do people dislike singletons?" Listen for: hidden global state, hard to test, and hard to replace with a mock. Better to pass dependencies in.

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

## 11.6 Mini shared\_ptr (level B–C)

**Prompt:** "Write a simple shared\_ptr: copying shares ownership, and the object is deleted when the last copy goes away."

**Listen for:** a pointer plus a heap-allocated count, incremented on copy and decremented in the destructor, with delete when it reaches zero.

**Traps**

- **The count stored inside the SharedPtr object** rather than shared on the heap.
- **Self-assignment** releasing the object before copying it. Copy-and-swap avoids this.
- **A non-atomic count.** Two threads copying the same pointer corrupt it. Then ask: "Which memory order?" Listen for: relaxed for the increment, acq\_rel for the decrement. The last owner must see every other owner's writes before it deletes the object.
- **Forgetting to delete the count** as well as the object.

**Continuations**

1. "Add weak\_ptr." Listen for: a second weak count in the control block. The object is deleted at strong count 0, and the control block at weak count 0.
2. "Why does make\_shared exist?" Listen for: one allocation for the object and the control block together, which is better for the cache. The cost: memory stays allocated until the last weak\_ptr is gone.
3. "Is shared\_ptr itself thread-safe?" Listen for: the count is, but the object isn't. Two threads assigning the same shared\_ptr variable is a race. That's what std::atomic\<std::shared\_ptr> (C++20) is for.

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

## 11.7 Spot the bug (level A–C)

Show one snippet on screen and ask: "What's wrong, and how would you fix it?" Each takes 1–2 minutes. They're ordered roughly from easiest to hardest.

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
