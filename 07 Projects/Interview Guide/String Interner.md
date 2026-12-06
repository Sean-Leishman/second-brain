---
title: String Interner
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Warm-up exercise with the dangling string_view trap and a Symbol type.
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

# String Interner

**Warm-up, or a short exercise for level A. 10–15 minutes.**

**Say:** "We receive millions of messages that each carry a ticker like "AAPL". Comparing, hashing and storing those strings over and over is slow and wastes memory. Write a class that gives each distinct string a small number the first time it's seen, returns the same number every time after that, and can turn the number back into the string."

If they ask what that's called: interning. KDB's symbol type works exactly this way; so do Python's sys.intern and a compiler's table of identifiers.

**Give them:** a starter file (intern and name with empty bodies, and one test).

**Why this exercise:** stage A is easy, and stage B hides the best lifetime trap in the whole set: views into a vector of strings that pass tests with long names and fail with short tickers.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | intern and name | 0–5 | Target | Quick | Quick |
| B | Don't store each string twice or allocate on every lookup | 5–10 | Stretch | Target | Quick |
| C | A Symbol type instead of a raw integer | 10–15 | — | Stretch | Target |
| Extension | Many threads, mostly lookups | Spare time | — | Talk | Talk |

## Stage A: intern and name

```cpp
Id intern(std::string_view s) {
  auto [it, inserted] = ids_.try_emplace(std::string(s), static_cast<Id>(names_.size()));
  if (inserted) names_.push_back(it->first);  // a second copy of the string
  return it->second;
}
std::string_view name(Id id) const { return names_.at(id); }
// std::unordered_map<std::string, Id> ids_;  std::vector<std::string> names_;
```

**What to ask**

- **Ask:** "What does each call to intern cost, even when the string is already known?"
  - **Answer:** std::string(s) allocates a new string just to look it up (for anything longer than the small-string buffer), and every name is stored twice, once as the key and once in the vector.
  - **Leads to:** "How would you avoid both?" → stage B.

## Stage B: the trap, and the fix

Most candidates try to store each string once and key the map by views into it:

```cpp
std::vector<std::string> names_;
std::unordered_map<std::string_view, Id> ids_;  // BUG: views into names_
```

When the vector grows it moves its strings to a new buffer. A long string keeps its characters on the heap, so a view into it survives the move. A short string (up to 15 characters in libstdc++) keeps its characters inside the string object, the small-string optimisation, so its characters move too and every view dangles. Tickers are short. AddressSanitizer reports heap-use-after-free on the next lookup. The fix is storage that never moves:

```cpp
std::deque<std::string> names_;                 // push_back never moves existing elements
std::unordered_map<std::string_view, Id> ids_;  // views into names_: safe now

Id intern(std::string_view s) {
  if (auto it = ids_.find(s); it != ids_.end()) return it->second;  // hit: no allocation
  const std::string& stored = names_.emplace_back(s);
  Id id = static_cast<Id>(names_.size() - 1);
  ids_.emplace(stored, id);
  return id;
}
```

**Other fixes that work:** std::vector\<std::unique\_ptr\<std::string>> (the strings themselves never move); reserve() when the number of symbols is known up front; or keep unordered\_map\<std::string, Id> and look it up with a string\_view without allocating, using a transparent hash (C++20 heterogeneous lookup).

**What to ask**

- **Ask:** (show the buggy version) "This passes a test with long names. Is it correct?"
  - **Answer:** no: vector growth moves the strings, and short strings carry their characters with them, so the views dangle.
  - **Leads to:** "Why do long names survive?" → moving a long string moves only its heap pointer, so the characters stay put. That difference is exactly why the bug hides in tests.
- **Ask:** "How long is the string\_view from name() valid?"
  - **Answer:** as long as the interner lives, because the deque never moves or frees its strings. That promise belongs in the comment above name().
  - **Leads to:** "A million symbols: what does each cost in memory?" → a string object (32 bytes), heap storage if longer than 15 characters, a hash node and a deque slot. Packing all the characters into a few big blocks would cut it, but only matters at that scale.

## Stage C: a Symbol type

**Say:** "Callers keep mixing up symbol ids with ordinary integers. Make that impossible."

```cpp
#include <compare>
#include <cstdint>
#include <deque>
#include <functional>
#include <string>
#include <string_view>
#include <unordered_map>

class SymbolTable;

class Symbol {
 public:
  std::string_view name() const;                    // "AAPL"
  auto operator<=>(const Symbol&) const = default;  // compares table, then id: integer compares
  bool operator==(const Symbol&) const = default;
  uint32_t id() const { return id_; }
 private:
  friend class SymbolTable;
  Symbol(const SymbolTable* t, uint32_t id) : table_(t), id_(id) {}  // only the table creates them
  const SymbolTable* table_;
  uint32_t id_;
};

template <>
struct std::hash<Symbol> {  // lets Symbol be a key in unordered_map / unordered_set
  size_t operator()(Symbol s) const noexcept { return std::hash<uint32_t>{}(s.id()); }
};

class SymbolTable {
 public:
  Symbol intern(std::string_view s) {
    if (auto it = ids_.find(s); it != ids_.end()) return Symbol(this, it->second);
    const std::string& stored = names_.emplace_back(s);  // deque: never moves existing strings
    auto id = static_cast<uint32_t>(names_.size() - 1);
    ids_.emplace(stored, id);                            // key is a view into names_
    return Symbol(this, id);
  }
  std::string_view name(uint32_t id) const { return names_.at(id); }
 private:
  std::deque<std::string> names_;
  std::unordered_map<std::string_view, uint32_t> ids_;
};

// Defined after SymbolTable, because it calls into it.
inline std::string_view Symbol::name() const { return table_->name(id_); }

// Usage
int main() {
  SymbolTable t;
  Symbol a = t.intern("AAPL"), m = t.intern("MSFT");
  bool same = (a == t.intern("AAPL"));               // true: same id
  std::string_view n = a.name();                     // "AAPL"
  std::unordered_map<Symbol, double> last_price{{a, 189.5}, {m, 415.2}};
  // Symbol x = 3;      // doesn't compile: no conversion from int
  // uint32_t i = a;    // doesn't compile: no silent conversion back
  // Symbol y;          // doesn't compile: no default constructor
  return same && n == "AAPL" && last_price.size() == 2 ? 0 : 1;
}
```

**Other designs:** enum class Symbol : uint32\_t {} is the simplest strong type: no conversions, cheap, but no name() of its own. A struct holding just the id, with explicit construction, is another.

**What to ask**

- **Ask:** "Why make the constructor private?"
  - **Answer:** so the only way to get a Symbol is from a table, which guarantees every Symbol refers to a real string.
  - **Leads to:** "Can you compare Symbols from two different tables?" → the defaulted comparison compares the table pointer too, so symbols from different tables compare unequal, which is safe. And a Symbol that outlives its table holds a dangling pointer: the same lifetime question again.
- **Ask:** (if they used std::size\_t for the id) "Why size\_t and not uint32\_t?" Either is fine; what matters is the reason.
  - **Answer:** size\_t matches what containers return, so there's no cast or narrowing warning, and it can never overflow in practice. uint32\_t allows about 4 billion symbols, far more than exist, and halves the id's size. That matters wherever ids are stored in bulk: a message struct of {int64 ts; double price; id; uint32 qty} is 24 bytes with a uint32\_t id and 32 with a size\_t one, a third more memory and cache traffic per message. With uint32\_t the cast from names\_.size() should be explicit (static\_cast), ideally with a check or assert that the count stays below the limit.
  - **Leads to:** "How big is your Symbol object?" → 16 bytes either way, because the table pointer (8 bytes) plus the id is padded to 16. A Symbol without the pointer (enum class Symbol : uint32\_t, with name() on the table) is 4 bytes. Hiding the representation behind a type is what lets you change this later without touching callers. (std::size, without the \_t, is a different thing: a function that returns a container's size.)

## Extension: many threads

```cpp
#include <cstdint>
#include <deque>
#include <mutex>
#include <shared_mutex>
#include <string>
#include <string_view>
#include <unordered_map>

class ConcurrentInterner {
 public:
  uint32_t intern(std::string_view s) {
    {
      std::shared_lock lk(m_);  // shared: any number of readers at once
      if (auto it = ids_.find(s); it != ids_.end()) return it->second;  // the common case: a hit
    }                           // shared lock released here
    std::unique_lock lk(m_);    // exclusive: waits until no reader or writer holds m_
    // Check again: another thread may have added s between the two locks.
    if (auto it = ids_.find(s); it != ids_.end()) return it->second;
    const std::string& stored = names_.emplace_back(s);
    auto id = static_cast<uint32_t>(names_.size() - 1);
    ids_.emplace(stored, id);
    return id;
  }
  std::string_view name(uint32_t id) const {
    std::shared_lock lk(m_);
    return names_.at(id);  // still valid after unlocking: deque elements never move
  }
 private:
  mutable std::shared_mutex m_;  // mutable: name() is const but must lock
  std::deque<std::string> names_;
  std::unordered_map<std::string_view, uint32_t> ids_;
};
```

**Why two kinds of lock.** A std::shared\_mutex can be held in two modes. shared\_lock takes it in shared mode: many threads can hold it at once, but no writer can get in. unique\_lock takes it in exclusive mode: only one thread, and no readers. Lookups only read the map, so they can run in parallel under shared locks; inserting changes the deque and the map, so it needs the exclusive lock. Almost every call is a hit (the same few thousand tickers, millions of times), so readers almost never wait. A plain std::mutex would be simpler and correct, but would make every lookup take turns. You can't upgrade a shared lock to an exclusive one in place (two readers trying to upgrade would wait for each other forever), so the code releases the shared lock and takes the exclusive one, and that gap is why it checks again. The trade-off: a shared\_mutex costs more per lock than a plain mutex, and its internal counter is one cache line every reader writes to, so for very short critical sections under heavy contention a sharded set of plain mutexes, or a read-mostly copy-on-write snapshot (4.9), can be faster. Measure before choosing.

**What to ask**

- **Ask:** "Why check twice?"
  - **Answer:** between releasing the shared lock and taking the exclusive one, another thread may have interned the same string. Without the second check you'd hand out two ids for one string.
  - **Leads to:** "Is the string\_view from name() still safe after unlocking?" → yes, because deque elements never move; that's the stage B choice paying off again.

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working; can explain the extra allocation when asked |
| B | Finds or fixes the dangling views and explains why short strings break |
| C | Designs the Symbol type and reasons about its lifetime and comparisons |

**Red flags:** returns a string\_view into a temporary; can't explain why the vector version breaks even after seeing the sanitizer error.

---

← [[Rate Limiter|Rate Limiter]] | [[Bounded Queue|Bounded Queue]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · **String Interner** · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
