---
title: Join Two Inputs
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Exercise: merge join, duplicate keys, hash join; ties into the Databases chain.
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

# Join Two Inputs

**Alternative exercise, ties straight into the Databases chain. 15–20 minutes.**

**Say:** "Two lists of rows, each with a key and a value, both sorted by key. Return every pair of rows with equal keys, like a SQL join." Later: "Keys can repeat", then "the inputs aren't sorted".

**Give them:** a starter file (Row and Joined structs, an empty Join, and a test with unique keys).

**Why this exercise:** easy two-pointer start, duplicates catch most people, then choosing an algorithm by cost; how databases join (6.2–6.5).

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Sorted inputs, unique keys | 0–6 | Target | Quick | Quick |
| B | Keys repeat on both sides | 6–12 | Stretch | Target | Quick |
| C | Unsorted inputs: hash join | 12–18 | — | Stretch | Target |
| Extension | Left outer join; which algorithm when | Spare time | — | Talk | Talk |

## Stage A merge join unique keys

```cpp
std::vector<Joined> Join(const std::vector<Row>& l, const std::vector<Row>& r) {
  std::vector<Joined> out;
  size_t i = 0, j = 0;
  while (i < l.size() && j < r.size()) {
    if (l[i].key < r[j].key) ++i;          // advance whichever side is behind
    else if (r[j].key < l[i].key) ++j;
    else { out.push_back({l[i].key, l[i].val, r[j].val}); ++i; ++j; }
  }
  return out;
}
```

**Other designs (fine):** nested loop (O(n×m); then ask "both are sorted: can you do better?"); binary-search each left key in the right (O(n log m), one side tiny).

**What to ask**
- "What does this cost?" → O(n + m), pointers only move forward; constant memory beyond output; **then:** "Now a key appears twice on the left and three times on the right. What does your code output?" → stage B

## Stage B duplicate keys on both sides

**Say:** "Keys can repeat in both inputs. A join returns every combination."

```cpp
int k = l[i].key;                                  // equal keys found
size_t i_end = i, j_end = j;                       // find the end of each run
while (i_end < l.size() && l[i_end].key == k) ++i_end;
while (j_end < r.size() && r[j_end].key == k) ++j_end;
for (size_t a = i; a < i_end; ++a)                 // every pair from the two runs
  for (size_t b = j; b < j_end; ++b) out.push_back({k, l[a].val, r[b].val});
i = i_end;
j = j_end;
```

**Traps:** advancing both pointers after one match (one pair instead of six); advancing one side and rescanning without resetting the other; off-by-one at run end.

**What to ask**
- "Two runs of 10,000 equal keys each. How big is the output?" → 100 million rows; output can dwarf inputs; why databases estimate join sizes before planning; **then:** "How would you return results without holding them all in memory?" → iterator or callback per row, streaming

## Stage C hash join for unsorted inputs

**Say:** "Now the inputs arrive in any order."

```cpp
std::vector<Joined> HashJoin(const std::vector<Row>& l, const std::vector<Row>& r) {
  bool build_left = l.size() <= r.size();          // build the table on the smaller side
  const auto& build = build_left ? l : r;
  const auto& probe = build_left ? r : l;
  std::unordered_map<int, std::vector<const std::string*>> table;
  for (const auto& row : build) table[row.key].push_back(&row.val);
  std::vector<Joined> out;
  for (const auto& row : probe) {                  // stream the bigger side past it
    auto it = table.find(row.key);
    if (it == table.end()) continue;
    for (const std::string* v : it->second)
      out.push_back(build_left ? Joined{row.key, *v, row.val} : Joined{row.key, row.val, *v});
  }
  return out;
}
```

**Other designs:** sort both then merge (O(n log n); sorted output, small memory with external sort); std::unordered\_multimap for the table.

**What to ask**
- "Hash join or sort then merge: how do you choose?" → hash: O(n + m), smaller side in memory; sort-merge: O(n log n), little memory, sorted output, free if already sorted (index, sorted files); neither fits: grace hash join, external sort; **then:** "Why build the table on the smaller side?" → memory ∝ build side; probe streams the bigger one

## Extension left outer join

- "Keep left rows that have no match, with an empty right value." → std::optional right side; emit left row when its right run is empty; **then:** "Which join does SQL use for a query with WHERE on an indexed column?" → often index nested-loop: per row on one side, index lookup on the other

## What good looks like

| Level | Expect |
| --- | --- |
| A | Correct two-pointer merge with unique keys; knows it's O(n + m) |
| B | Handles runs of equal keys on both sides |
| C | Hash join built on the smaller side, and a reasoned choice between hash and sort-merge |

**Red flags:** can't move past the nested loop when told the inputs are sorted; outputs one pair per run of duplicates; no idea how big a join's output can be.

---

← [[Record Reader|Record Reader]] | [[Retry With Backoff|Retry With Backoff]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · **Join Two Inputs** · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
