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

If asked the name: interning. Same as KDB's symbol type, Python's sys.intern, a compiler's identifier table.

**Give them:** a starter file (intern and name with empty bodies, and one test).

**Why this exercise:** easy stage A; stage B is the set's best lifetime trap: vector-of-strings views pass with long names, fail with short tickers.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | intern and name | 0–5 | Target | Quick | Quick |
| B | Don't store each string twice or allocate on every lookup | 5–10 | Stretch | Target | Quick |
| C | A Symbol type instead of a raw integer | 10–15 | — | Stretch | Target |
| Extension | Many threads, mostly lookups | Spare time | — | Talk | Talk |

## Stage A intern and name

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
- "What does each call to intern cost, even when the string is already known?" → std::string(s) allocates just to look up (beyond the small-string buffer); every name stored twice, key and vector; **then:** "How would you avoid both?" → leads into stage B

## Stage B the trap and the fix

Most try storing each string once, keying the map by views into it:

```cpp
std::vector<std::string> names_;
std::unordered_map<std::string_view, Id> ids_;  // BUG: views into names_
```

- Vector growth moves its strings to a new buffer
- Long string: characters on the heap, view survives
- Short string (≤ 15 chars in libstdc++): characters inside the object (SSO), move too, views dangle
- Tickers are short; ASan: heap-use-after-free on next lookup
- Fix: storage that never moves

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

**Other fixes that work:**
- std::vector\<std::unique\_ptr\<std::string>>: strings never move
- reserve() when symbol count is known up front
- Keep unordered\_map\<std::string, Id>, look up by string\_view via transparent hash (C++20 heterogeneous lookup)

**What to ask**
- (show the buggy version) "This passes a test with long names. Is it correct?" → no: growth moves strings, short ones carry their characters, views dangle; **then:** "Why do long names survive?" → move copies only the heap pointer, characters stay. Why the bug hides in tests
- "How long is the string\_view from name() valid?" → as long as the interner: deque never moves or frees strings. Promise belongs in the comment on name(); **then:** "A million symbols: what does each cost in memory?" → string object (32 bytes), heap storage if > 15 chars, hash node, deque slot. Packing characters into big blocks cuts it, only matters at that scale

## Stage C Symbol type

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

**Other designs:**
- enum class Symbol : uint32\_t {}: simplest strong type, no conversions, cheap, no name() of its own
- Struct holding just the id, explicit construction

**What to ask**
- "Why make the constructor private?" → only a table makes Symbols, so every Symbol refers to a real string; **then:** "Can you compare Symbols from two different tables?" → defaulted comparison includes table pointer, so different tables compare unequal: safe. Symbol outliving its table holds a dangling pointer: lifetime again
- (if they used std::size\_t for the id) "Why size\_t and not uint32\_t?" Either is fine; grade the reason →
  - size\_t: matches container sizes, no cast or narrowing warning, never overflows in practice
  - uint32\_t: ~4 billion symbols, plenty; halves id size
  - Matters in bulk: {int64 ts; double price; id; uint32 qty} is 24 bytes with uint32\_t, 32 with size\_t: a third more memory and cache traffic
  - With uint32\_t: explicit static\_cast from names\_.size(), ideally check or assert below the limit
  - **then:** "How big is your Symbol object?" → 16 bytes either way (8-byte pointer plus id, padded). Without the pointer (enum class Symbol : uint32\_t, name() on the table): 4 bytes. Type hides representation, so it can change without touching callers. (std::size without \_t: a function returning a container's size, different thing)

## Extension many threads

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

**Why two kinds of lock:**
- std::shared\_mutex: shared mode (shared\_lock, many readers, no writer) or exclusive (unique\_lock, one thread, no readers)
- Lookups only read: parallel under shared locks; insert changes deque and map: exclusive
- Almost every call is a hit (same few thousand tickers), so readers rarely wait
- Plain std::mutex: simpler, correct, but lookups take turns
- No in-place upgrade (two upgrading readers deadlock), so release then relock; that gap is why it re-checks
- Cost: shared\_mutex dearer per lock; its counter is one cache line every reader writes
- Very short sections, heavy contention: sharded plain mutexes or read-mostly copy-on-write snapshot (4.9) may win. Measure

**What to ask**
- "Why check twice?" → another thread may intern the same string between the locks; without it, two ids for one string; **then:** "Is the string\_view from name() still safe after unlocking?" → yes, deque elements never move: stage B choice paying off

## What good looks like

| Level | Expect |
| --- | --- |
| A | Stage A working; explains the extra allocation when asked |
| B | Finds or fixes the dangling views, explains why short strings break |
| C | Designs the Symbol type, reasons about its lifetime and comparisons |

**Red flags:**
- Returns a string\_view into a temporary
- Can't explain why the vector version breaks even after the sanitizer error

---

← [[Rate Limiter|Rate Limiter]] | [[Bounded Queue|Bounded Queue]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · **String Interner** · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
