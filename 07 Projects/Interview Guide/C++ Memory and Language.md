---
title: C++ Memory and Language
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Ownership, build and link, and object model questions.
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

# C++ Memory and Language

- **5A** ownership: everyone
- Then by CV: build systems → **5B**; framework or library → **5C**
- **5D** lambdas and auto: any level; leads into a callback exercise (scheduler or event bus)
- **5E** containers: any level; sets up the interner and event bus exercises
- Arc: who frees an object (5A), how it's built (5B), laid out and called (5C), functions as objects (5D), life in a container (5E)

## 5A. Ownership

*Everyone*

### 5A.1 Avoiding leaks
**Ask:** "How do you avoid leaking memory in C++?"
**Open with:** "Code full of new and delete. What would you change, and why?"
**Want to hear:**
- RAII
- unique\_ptr by default; shared\_ptr only for genuinely shared ownership
- shared\_ptr cycles leak; break with weak\_ptr
- RAII beyond memory: locks, files, sockets, transactions

**Follow-ups:**
- "Call delete" → "Exception thrown before the delete?" → RAII
- "Smart pointers" → "Which by default, when the other?"; then "Can shared\_ptr still leak?"
- "RAII" → skip ahead: "Anything besides memory?"

### 5A.2 std move
*C-entry · callback to 5A.1*
**Ask:** "You said unique\_ptr: move-only. What does std::move actually do?"
**Open with:** "Colleague adds std::move everywhere 'for speed'. Where does it help, where hurt?"
**Want to hear:**
- Only a cast to rvalue reference; the move constructor does the work
- vector grows by copying unless move is noexcept (strong exception guarantee)

**Follow-ups:**
- Right → "Why does vector care if your move constructor is noexcept?"
- "It moves the object" → "Machine code from std::move alone?" → none

**Bonus (credit only unprompted):**
- "return std::move(local);?" → no: blocks NRVO, forces a move (-Wpessimizing-move); returned locals auto-move anyway. Exception: members, return std::move(member\_). **then:** "Copy elision guaranteed when?" → C++17, returning a temporary; named locals optional
- "Moved-from std::string?" → valid but unspecified: no-precondition ops fine (destroy, assign, clear, size, empty); not front or \[\]; usually empty, not guaranteed. **then:** "Your move ctor leaves?" → working destructor and assignment; null the source handle (UniqueFd, 11.3)

### 5A.3 Writing shared ptr
*Level C · talk only*
**Ask:** "How would you write your own shared\_ptr?"
**Open with:** "Building ref-counted ownership: what to decide? What's tricky with threads?"
**Want to hear:**
- Control block; atomic reference count; weak count
- make\_shared: one allocation

### 5A.4 weak ptr
*Leads into the object cache exercise*
**Ask:** "What is weak\_ptr for?"
**Open with:** "Cache holds objects callers also hold; entries vanish when unused. Ownership design?"
**Want to hear:**
- Observes without keeping alive; lock() gives shared\_ptr or null
- Breaks cycles; caches, observers
- Control block: strong and weak counts; object dies at strong 0, block at weak 0

**Follow-ups:**
- Right → "How does lock() know it's gone?" → control block counts. Leads into the make\_shared stretch question in Start here

**If stuck:** "Parent and children hold shared\_ptrs to each other. When is anything freed?" → never: cycle

### 5A.5 Rule of zero and five
*New · alternate, level A–B · leads into 11.3 UniqueFd*
**Ask:** "Your class owns a raw buffer from new[]. Which special member functions do you write?"
**Open with:** "Code review: a class with a raw pointer member and only a destructor. What could go wrong?"
**Want to hear:**
- Default copy copies the pointer: two owners, double delete
- Rule of three/five: destructor, copy ctor and assignment, move ctor and assignment
- Better, rule of zero: hold a vector or unique\_ptr, write none
- Declaring a destructor suppresses the implicit move: "moves" quietly copy
- Self-assignment safety; copy-and-swap is one way

**If stuck:** "Copy the object, then both copies are destroyed. What happens to the buffer?"
**Bonus (credit only unprompted):**
- "= default vs writing an empty destructor?" → = default keeps the type trivially destructible where possible; a user-provided body never is

## 5B. Build and link

### 5B.1 Compile and link
*Callback to 3.1*
**Ask:** "When you build, what happens to your .cpp file?"
**Open with:** "'undefined reference to foo()'. Where do you look, what causes it?"
**Callback to 3.1:** if ELF or ld.so came up: "How did the file know which libraries ld.so loads?" → linker recorded them in the ELF needed list
**Want to hear:**
- Preprocess, compile, assemble, link
- .o has undefined symbols and relocations
- Undefined reference with library present: link order, missing extern "C", mangling, ABI mismatch

**Follow-ups:**
- Right → "What's unfinished in a .o?"; then "'undefined reference' but library is on the command line?"
- Level C: "Static or shared library for a trading server, and why?"

**If stuck:** "What does #include do?" (pastes the file) "Two .cpp files define the same function?"

### 5B.2 Build systems
*Callback to 5B.1*
**Ask:** "2,000 .cpp files; change one and rebuild. What's rebuilt, what decides?"
**Open with:** "Header included by half the files changes. How to make that hurt less?"
**Want to hear:**
- That .o recompiled, then relink; dependency graph, rebuild what's stale
- Header change: every direct or indirect includer; compiler emits deps (-MD)
- CMake builds nothing: reads CMakeLists.txt, finds tools, generates build files (Ninja, Make, VS, Xcode)
- Ninja or Make runs compiles and links in parallel, only stale ones

**Follow-ups:**
- Right → "Now change a header?"; then "What do CMake and Ninja each do?"
- Stuck on headers → "Header pasted into each includer. It changes: which .o files are wrong?"
- "Everything rebuilt" → "Then why is the second build so much faster?"

**If stuck:** "Choosing by hand, what would you look at?" → files changed since their .o
**Bonus (credit only unprompted):**
- "Make vs Ninja?" → Make: hand-written, timestamps, extra header rules. Ninja: generated, fast start, parallel default, compiler header deps, rebuilds on flag change. **then:** "compile\_commands.json?" → per-file commands (CMAKE\_EXPORT\_COMPILE\_COMMANDS) for clangd, clang-tidy, IDEs
- "PUBLIC vs PRIVATE in target\_link\_libraries?" → PRIVATE: own .cpp only; PUBLIC: in headers too, propagated to users; INTERFACE: users only (header-only). Targets over global vars. **then:** "All PUBLIC?" → leaks deps: longer commands, slower builds, hidden coupling

### 5B.3 Slow builds
*Level B–C*
**Ask:** "Clean build takes 40 minutes. Where does the time go, what would you do?"
**Open with:** "One week to fix it. What first, how do you measure?"
**Want to hear:**
- Headers re-parsed per .cpp; big common headers dominate
- Templates re-instantiated per file; big links are slow too
- Include less: forward declarations, pimpl, drop unused
- ccache, precompiled headers, unity builds
- lld or mold; more or distributed jobs
- C++20 modules: parsed once

**Follow-ups:**
- "Faster machine" → "All 32 cores busy, each file 20 s. Why?"

**If stuck:** "50,000-line header in 2,000 files: how much is read?" → 100 million lines
**Bonus (credit only unprompted):**
- "How does ccache know to reuse?" → hash of preprocessed source, compiler version, command line; match → stored .o. **then:** "Why do absolute paths or \_\_DATE\_\_ hurt?" → identical compiles hash differently across machines and builds

### 5B.4 Templates and the ODR
*Level C*
**Ask:** "Why do templates usually live in header files?"
**Open with:** "Moved template members into a .cpp, build breaks. Why, which fix?"
**Want to hear:**
- Definition needed at each use to generate code; other .cpp invisible
- Identical template and inline definitions allowed in many files; linker keeps one (ODR)
- Different same-named structs: ODR violation, UB, usually undetected, corruption far away; LTO or sanitizers catch some
- Credit: explicit instantiation in one .cpp; extern template

**Follow-ups:**
- Right → "Compiled in 50 .o files; why no linker error?"; **then:** "Two files, same struct name, different members?"

**If stuck:** "max(a, b) on two Prices, template body in another .cpp. What's generated?" → call to nothing: link error
**Bonus (credit only unprompted):**
- "inline vs static inline in a header?" → inline: one function, linker keeps one; mismatches are ODR UB, vary by opt level. static inline: copy per file, own address, per-file static locals. C++ uses inline; static inline is C. **then:** "Inline calls a static helper in the same header?" → ODR violation; likewise assert with mixed -DNDEBUG
- "Anonymous namespace?" → internal linkage, works for types too (no clash between files' struct Node); preferred over static. **then:** "In a header?" → no: per-includer copies, ODR trap; -Wsubobject-linkage, clang-tidy google-build-namespaces

**Follow-up: should a header ever contain a static variable?**

| Where | What you get | OK? |
| --- | --- | --- |
| static int counter = 0; at namespace scope in a **.cpp file** | Private to that one file | Yes. An anonymous namespace does the same and is the usual C++ style |
| static int counter = 0; at namespace scope in a **header** | A separate copy in every file that includes it; a change in one file is invisible to the others | No, almost always a bug. For one shared variable use inline int counter = 0; (C++17), or extern int counter; in the header and the definition in one .cpp file |
| const int or constexpr int kMax = 64; at namespace scope in a header | Implicitly internal: a copy per file, but it's a constant, so nobody can tell | Yes. Prefer inline constexpr (C++17) for large constants, or if anything takes its address |
| A static data member of a class: struct S { static int n; }; | One variable for the whole program | Yes. Define it in one .cpp file, or write inline static int n = 0; in the class (C++17) |
| A static local variable inside an inline function | One variable shared by every file | Yes. This is the Meyers singleton (11.5) |
| A static local variable inside a static inline function | One per file | No, usually a surprise |

**Want to hear:** never static at namespace scope in a header; inline or extern for one shared global; constants fine.
**Bonus:** mutable globals are shared state (races, hard to test); cross-file init order undefined (fiasco, 11.5); constexpr or constinit avoid it.

### 5B.5 Pimpl
*Level C · good for SDK CVs*
**Ask:** "Change a class's private members without recompiling every user of its header?"
**Open with:** "Run-time cost, and when is it worth it?"
**Want to hear:**
- Header declares struct Impl, holds unique\_ptr; Impl defined in .cpp
- Faster builds; stable ABI (one pointer); details hidden
- Costs: heap allocation, pointer hop, no inlining, hand-written copy
- Credit: interface plus factory (virtual call); fast pimpl in aligned buffer (static\_assert size)

**Follow-ups:**
- **then:** "No destructor written; why won't it compile?" → generated in header where Impl is incomplete; declare in header, define (= default) in .cpp; same for moves

**If stuck:** "Header shows private members. Could it show something smaller?"

```cpp
// widget.h
class Widget {
 public:
  Widget();
  ~Widget();                       // defined in widget.cpp, where Impl is complete
  Widget(Widget&&) noexcept;
  Widget& operator=(Widget&&) noexcept;
  void draw() const;
 private:
  struct Impl;                     // declared only
  std::unique_ptr<Impl> impl_;
};

// widget.cpp
struct Widget::Impl { HeavyThing thing; std::vector<int> cache; };
Widget::Widget() : impl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;
```

### 5B.6 Works at O0 breaks at O2
*New · alternate, level B–C*
**Ask:** "Tests pass in a debug build and fail at -O2. What are the likely causes?"
**Open with:** "A bug only shows up in the release build. How do you narrow it down?"
**Want to hear:**
- Usually undefined behaviour the optimiser assumes never happens
- Examples: signed overflow, uninitialised reads, out-of-bounds, strict aliasing via casts, data races
- Tools: -fsanitize=undefined,address; -Wall -Wextra; valgrind
- Narrow it: bisect flags, or optimisation level per file
- Data races: optimised code keeps values in registers, timing changes; TSan

**If stuck:** "The compiler sees `if (x + 1 < x)` with a signed int x. What may it do?" (delete the branch)
**Bonus (credit only unprompted):**
- "How to type-pun safely?" → memcpy or std::bit\_cast (C++20), not reinterpret\_cast or union reads in C++
- "-fwrapv, -fno-strict-aliasing?" → define the behaviour away, at some optimisation cost; masks bugs rather than fixing them

### 5B.7 Debugging a release build
*New · alternate, level B–C · links to 3.5*
**Ask:** "A release build crashes in production and the stack trace is useless. What should the build have done differently?"
**Open with:** "You ship optimised binaries. How do you still get usable crash reports?"
**Want to hear:**
- -g is independent of -O: build optimised with debug info
- Split debug info: strip the shipped binary, keep symbols by build-id (objcopy --only-keep-debug, debuginfod)
- Inlining and tail calls hide frames; -fno-omit-frame-pointer for profilers
- addr2line / gdb on the symbol file plus the core dump

**If stuck:** "What maps an instruction address back to a source line, and where does it live?"
**Bonus (credit only unprompted):**
- "Why are variables shown as `<optimized out>`?" → they live only in registers for part of the function, or were folded away

## 5C. Object model

### 5C.0 Object size
*Entry step for everyone · leads into 5C.1 and 5C.2*
**Ask:** "sizeof of struct Empty {};?"
**Open with:** "Why can a struct exceed the sum of its fields; when would you care?"
**Want to hear:**
- 1, not 0: distinct addresses
- Empty member plus int: 8 (1 plus 3 padding)
- Empty base: 4 (EBO); C++20 \[\[no\_unique\_address\]\] also 4 on GCC, Clang
- EBO blocked if two same-type objects would share an address: stays 8
- Library: unique\_ptr with stateless deleter 8 bytes, function-pointer deleter 16; containers store allocators, comparators this way
- Why EBO: empty member padded to alignment (usually 8); policy objects everywhere; 24 vs 16 for a three-word struct plus comparator
- MSVC: \[\[msvc::no\_unique\_address\]\]; attribute avoids final classes and name clashes

**Follow-ups:**
- Right → "Empty member plus int?"; then "Make the empty part free?"; "Where in the standard library?"; "Why does the language need EBO?"
- "0" → "Array of ten: first two addresses?"

**If stuck:** "Two objects, same address: what does == on their pointers say?"
**Hand over:** "Add a virtual function. Size?" → 8 on 64-bit (vptr); with int, 16. "What's that pointer for?" → 5C.1. Padding → 5C.2 ({char; int64; char} 24; largest first 16)

### 5C.1 Virtual calls
*Callback to 5C.0*
**Ask:** "Class grew 8 bytes with a virtual function. What's in them, how does a call use them?"
**Open with:** "Virtual calls in a hot loop. A problem? What to check, alternatives?"
**Want to hear:**
- vptr per object → class vtable; call jumps through it
- Cost: indirect branch, no inlining, cache misses
- Alternatives: templates, CRTP, std::variant

**Follow-ups:**
- "Virtual destructor when?" → deleting via base pointer
- "Virtual static?" → no, no this

**If stuck:** "Base\* at a Derived: how does the call pick?"

### 5C.2 Structs off the wire
*Level C · ties to binary feeds*
**Ask:** "Read struct {char; int64; char} straight off a feed. What goes wrong?"
**Open with:** "Parse field by field or cast the bytes? Defend it."
**Want to hear:**
- Padding: 24, not 10
- Byte order: feeds often big-endian, x86 little
- Fix: field by field, memcpy at known offsets
- #pragma pack works; unaligned access

**Follow-ups:**
- Padding only → "Exchange is a 1998 Solaris box. Anything else?"

### 5C.3 Exceptions or error codes
*New · alternate, level B–C*
**Ask:** "Exceptions or error codes in a latency-sensitive path?"
**Open with:** "Your team bans exceptions in the hot path. Reasonable? What do you use instead?"
**Want to hear:**
- Table-based "zero-cost" model: nothing paid unless a throw happens
- A throw is expensive: allocation, table lookup, unwinding; microseconds, unpredictable
- Fine for truly exceptional errors; bad for expected failures (parse miss, cache miss)
- Alternatives: error codes, std::optional, std::expected (C++23)
- noexcept lets the stdlib pick moves (callback to 5A.2); destructors are noexcept by default

**If stuck:** "How often does this error happen per second?"
**Bonus (credit only unprompted):**
- "Cost of -fno-exceptions?" → smaller code; but operator new and stdlib throws abort, so no RAII-based recovery

## 5D. Lambdas closures and auto

### 5D.1 Lambdas and closures
**Ask:** "What is a lambda, what is a closure, how related?"
**Open with:** "Hand a scheduler 'call this later, with these values'. How, at what cost?"
**Want to hear:**
- Lambda = expression; closure = resulting object of unique unnamed class
- operator() plus one member per capture
- \[x\], \[&x\], \[=\], \[&\], this (pointer), \*this (copy, C++17)
- Init-capture \[p = std::move(ptr)\] for move-only (C++14); globals, statics not captured
- By-copy capture immutable: const operator(); add mutable

**Follow-ups:**
- Right → "What can it capture, how?"; then "Why does modifying a copy capture fail?"
- Stuck on captures → "As a hand-written class, what members?"
- "Anonymous function" → "Where does the captured value live?" → closure object

**If stuck:** "auto f = \[x\] { return x + 1; }; type of f?" → unique generated class
**Bonus (credit only unprompted):**
- "Why faster than function pointer or std::function?" → unique type lets templates inline; pointer is opaque; std::function: indirect call, maybe heap. Captureless converts to function pointer. **then:** "When need std::function?" → storing mixed callables (scheduler, event bus); else auto or template

### 5D.2 Capture bugs
*Callback to 5A*
**Ask:** "A reference-capturing lambda owns nothing. When does a capture become a bug?"
**Open with:** "Callback runs after its registering object died. How, and what API prevents it?"
**Want to hear:**
- Reference or this capture outlives the object
- Returning \[&\] { return local; }
- \[this\] or \[=\] handed to a timer or thread outliving the object

**Bonus (credit only unprompted):**
- \[=\] in a member silently captures this; deprecated in C++20

**If stuck:** "Returns \[&\] { return x; } with x local. Call it?"

### 5D.3 auto
**Ask:** "What does auto do? auto x = expr;"
**Open with:** "auto everywhere: where do you stand, where does it bite?"
**Want to hear:**
- Template deduction from the initialiser
- Drops references and top-level const: a copy
- auto& or const auto& keeps the reference
- auto&& in range-for: forwarding reference, binds anything, no copy

**Follow-ups:**
- Right → "const int& r = n; auto a = r; type?" → int; then "Keep the reference?"; "auto&& in range-for?"
- "const int&" → "a = 5; does n change?"

**If stuck:** "for (auto s : names) over vector\<string>?" → copies each string
**Bonus (credit only unprompted):**
- "Surprises?" → for (auto x : v) copies; auto x = {1}; is initializer\_list; vector\<bool> bits\[0\] is a proxy (dangles on temporaries); decltype(auto) keeps refs and const. **then:** "\[\](auto x)?" → generic lambda, templated operator()

### 5D.4 Event bus API
*API design · leads into coding*
**Ask:** "subscribe(fn) returns an id; unsubscribe(id). Good API?"
**Open with:** "Callback unsubscribes itself mid-run?"
**Want to hear:**
- Misuse: forget unsubscribe (dangling captures), double unsubscribe, foreign id
- Move-only RAII Subscription; \[\[nodiscard\]\]; reset() for early
- Subscription member declared last: destroyed first

**Follow-ups:**
- Right → "Make it hard to misuse?"; **then:** "Captures this, Subscription is a member: where?"
- "It's fine" → "Captures this, object dies without unsubscribe. Next publish?"

### 5D.5 call later
*Level B–C · leads into the scheduler exercise · talk or a few lines*
**Ask:** "Write call\_later(f, args...): store, call f(args...) later."
**Open with:** "std::function or keep the template type? What changes?"
**Want to hear:**
- Variadic Args&&..., std::forward into a lambda, std::function\<void()>
- unique\_ptr arg: std::function needs copyable; std::move\_only\_function (C++23) or own wrapper
- std::ref local: only if it outlives the call (5D.2)

**Follow-ups:**
- Right → "Pass a unique\_ptr?"; **then:** "Local via std::ref?"

**If stuck:** "Any number of args, any types?" → template \<class... Args>
**Bonus (credit only unprompted):**
- "std::forward vs std::move?" → T&& binds lvalues (T = X&) and temporaries; named param is an lvalue; forward restores rvalue only if passed one; move steals the caller's variable. **then:** "Type erasure in std::function?" → callable stored inline or heap, plus call, copy, destroy pointers

## 5E. Containers and iterators

### 5E.1 Iterator invalidation
*Callback to 5A.2*
**Ask:** "Pointer into a vector, then push\_back. Still valid?"
**Open with:** "Redesign so holding elements is safe?"
**Callback to 5A.2:** "Vector moves elements on growth. Your saved pointer?"
**Want to hear:**
- Not necessarily: past capacity, realloc; pointers, refs, iterators dangle
- list, map, set never move (erase invalidates only that one)
- deque: refs survive push at ends, iterators don't; unordered\_map: refs survive, rehash kills iterators
- Erase in loop: it = v.erase(it) or std::erase\_if (C++20)

**Follow-ups:**
- Right → "Which containers keep elements in place?"; **then:** "Erase while looping?"
- "Yes" → "Where are elements kept, what when full?"

**If stuck:** "Capacity 4, size 4, add a fifth?"
**Bonus (credit only unprompted):**
- "string\_views into vector\<string>, vector grows?" → SSO strings (≤15 libstdc++, 22 libc++) move inline chars, views dangle; long ones survive. Interner's main trap. **then:** "Fix?" → deque\<string>, unique\_ptr\<string>, or reserve()
- "map, unordered\_map or priority\_queue?" → unordered O(1) avg, unordered; map O(log n), sorted, any erase, stable nodes; pq top-only, compact; nodes chase pointers. **then:** "Scheduler: earliest first, cancel by id?" → map on (time, id) plus index, or heap with lazy cancel; the scheduler exercise

**Bridges out:**
- To coding: "We talked about lambdas and RAII. Let's build a timer scheduler that stores callbacks."
- To concurrency: "Your shared\_ptr's count is shared across threads. What does it need?"

---

← [[Concurrency and Hardware|Concurrency and Hardware]] | [[General Databases|General Databases]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · **C++ Memory and Language** · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
