---
title: Undo and Redo
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Exercise: undo/redo stacks, merging typing, variant vs inheritance, bounded history.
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

# Undo and Redo

**Alternative exercise, strongest on design. Good for SDK and library CVs. 20–25 minutes.**

**Say:** "A text editor supports insert(pos, text) and erase(pos, length). Add undo() and redo()." Later: "Undoing letter by letter is annoying: make one undo remove a whole word", then "history uses too much memory".

**Give them:** a starter file (an Editor with insert and erase working, undo and redo returning false, and a test).

**Why this exercise:** stage A is a neat idea (store each edit with enough to reverse it) that most candidates reach quickly. The later stages are design decisions with no single answer: when to merge edits, how to represent them (inheritance or std::variant), and what to forget when memory runs out.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | undo and redo | 0–8 | Target | Quick | Quick |
| B | One undo per word, not per letter | 8–15 | Stretch | Target | Quick |
| C | Representing edits; a memory cap on history | 15–22 | — | Stretch | Target |

## Stage A: two stacks

```cpp
struct Edit { bool is_insert; size_t pos; std::string s; };   // erase records the text it removed

void erase(size_t pos, size_t len) {
  Edit e{false, pos, text_.substr(pos, len)};  // remember what's erased, to put it back
  apply(e);
  push_undo(e);
}
bool undo() {
  if (undo_.empty()) return false;
  Edit e = undo_.back(); undo_.pop_back();
  apply(inverse(e));                           // undoing an insert is an erase, and vice versa
  redo_.push_back(e);
  return true;
}
bool redo() {
  if (redo_.empty()) return false;
  Edit e = redo_.back(); redo_.pop_back();
  apply(e);
  undo_.push_back(e);
  return true;
}
void push_undo(Edit e) { undo_.push_back(std::move(e)); redo_.clear(); }  // a new edit ends redo
```

**Other designs that are fine:** storing a full copy of the text after every edit (simple, but memory grows with document size × edits: ask what that costs for a 10 MB file); the command pattern with execute and undo methods.

**Traps:** an erase that doesn't record the erased text (so it can't be undone); forgetting to clear redo after a new edit; undo and redo that don't move the edit between the two stacks.

**What to ask**

- **Ask:** "Why does a new edit clear the redo stack?"
  - **Answer:** redo entries were recorded against a text that no longer exists; re-applying them after a different edit would put text in the wrong place. (Some editors keep an undo tree instead of discarding the branch.)

## Stage B: one undo step per word

```cpp
void insert(size_t pos, const std::string& s) {
  text_.insert(pos, s);
  if (!undo_.empty() && merge_open_) {
    // Typing right after the previous insert extends it.
    if (auto* last = std::get_if<Insert>(&undo_.back()); last && last->pos + last->s.size() == pos && s != " ") {
      last->s += s;
      redo_.clear();
      return;
    }
  }
  record(Insert{pos, s});
  merge_open_ = (s != " ");  // a space ends the word: the next letter starts a new step
}
```

**What to ask**

- **Ask:** "What should end a merge?"
  - **Answer:** a design choice to state: a space or punctuation, moving the cursor (an insert that isn't right after the last one), a pause in typing (a timestamp on the step), or any other kind of edit. Real editors combine several.
  - **Leads to:** "How would you group a find-and-replace of 500 matches into one undo?" → begin\_group() and end\_group() that collect edits into one compound step.

## Stage C: representing edits, and a memory cap

```cpp
struct Insert { size_t pos; std::string s; };
struct Erase { size_t pos; std::string s; };   // the removed text
using Edit = std::variant<Insert, Erase>;
std::deque<Edit> undo_, redo_;                 // deque: cheap to drop the oldest

void record(Edit e) {
  undo_.push_back(std::move(e));
  if (undo_.size() > max_) undo_.pop_front();  // cap memory: forget the oldest step
  redo_.clear();
}
bool step(std::deque<Edit>& from, std::deque<Edit>& to, bool reverse) {
  if (from.empty()) return false;
  Edit e = std::move(from.back()); from.pop_back();
  std::visit([&](const auto& op) {
    using T = std::decay_t<decltype(op)>;
    bool insert_now = std::is_same_v<T, Insert> != reverse;  // undoing an insert erases, and so on
    if (insert_now) text_.insert(op.pos, op.s); else text_.erase(op.pos, op.s.size());
  }, e);
  to.push_back(std::move(e));
  return true;
}
// undo() = step(undo_, redo_, true); redo() = step(redo_, undo_, false);
```

**Other designs**

| Design | Trade-off |
| --- | --- |
| std::variant of edit structs (ours) | Closed set of edit types, no heap allocation per edit, all handling visible in one visit |
| Base class with virtual apply and revert, held by unique\_ptr | Open to new edit types without touching existing code; one allocation per edit and a virtual call |
| Cap by bytes rather than steps | Fairer when some edits are huge (pasting a 50 MB file); needs a running byte count |

**What to ask**

- **Ask:** "Variant or inheritance: which would you choose here?"
  - **Answer:** the set of edit kinds is small and fixed, so a variant is simpler and avoids an allocation per keystroke. If plugins needed to add their own edit types, inheritance would be the better fit.
  - **Leads to:** "Two people edit the same document at once. Does undo still work?" → not as written: positions shift under each other's edits. Collaborative editors transform positions (operational transformation) or use CRDTs. Talk only.

## What good looks like

| Level | Expect |
| --- | --- |
| A | Two stacks, erase records the removed text, redo cleared on a new edit |
| B | Merging consecutive typing, with a clear rule for when a merge ends |
| C | A reasoned choice of representation and a memory cap; discusses grouping |

**Red flags:** storing the whole text per edit without seeing the cost; erase that can't be undone; no opinion when asked to choose between designs.

---

← [[Write All and Read Full|Write All and Read Full]] | [[Short C++ Questions|Short C++ Questions]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · **Undo and Redo** · [[Short C++ Questions|Short C++ Questions]]
