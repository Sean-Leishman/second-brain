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

There are five short sub-chains: ownership, build and link, object model, lambdas and auto, and containers. Run ownership for everyone. Then pick one of the other two based on the CV (build systems work → 5B, framework or library work → 5C). 5D suits any level and leads straight into a callback-based coding exercise (a scheduler or an event bus). 5E (containers and iterators) suits any level too, and sets up the interner and event bus exercises. The story is an object's life: who owns and frees it (5A), how its code is built (5B), how it's laid out and called (5C), functions as objects (5D), and what happens to it inside a container (5E).

## 5A. Ownership (everyone)

**5A.1.** "How do you avoid leaking memory in C++?"

- **"Call delete" →** "An exception is thrown before the delete. What happens?" That leads to RAII.
- **"Smart pointers" →** "Which one by default, and when do you need the other?" Listen for: unique\_ptr by default, shared\_ptr only for genuinely shared ownership.
  - Then ask: "Can shared\_ptr still leak?" Listen for: a reference cycle, fixed with weak\_ptr.
- **"RAII" →** skip ahead: "Does RAII apply to anything besides memory?" Listen for: locks, files, sockets, transactions.

**5A.2. (C-entry)** "What does std::move actually do?"

**Callback to 5A.1:** "You said unique\_ptr. It can't be copied, only moved. What does std::move actually do?"

- **Right (it's only a cast to an rvalue reference; the move constructor does the real work) →** "Why does vector care whether your move constructor is noexcept?" Listen for: when it grows, it copies instead of moving unless the move can't throw (the strong exception guarantee).
- **"It moves the object" →** "What machine code does std::move produce on its own?" (none)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Should you write return std::move(local);?"
    - **Answer:** no. With return local; the compiler can build the value directly in the caller's storage (named return value optimisation), so there's no copy and no move. Even when it can't, a returned local is treated as an rvalue and moved automatically. Writing std::move turns the expression into something other than a plain name, which rules out the optimisation and forces a move. Compilers warn: -Wpessimizing-move. The exception is returning a data member, which is never moved automatically: return std::move(member\_).
    - **Leads to:** "When is copy elision guaranteed?" → since C++17, when you return a temporary (return T{...};). Eliding a named local is still optional.
  - **Ask:** "What can you do with a moved-from std::string?"
    - **Answer:** the standard library leaves a moved-from object "valid but unspecified": its invariants hold, so any operation with no preconditions is fine (destroy it, assign to it, clear(), size(), empty()). Operations with preconditions, like front() or operator\[\], aren't safe until you check. In practice a moved-from string is usually empty, but nothing guarantees it, so code that assumes empty is wrong.
    - **Leads to:** "What must your own move constructor leave behind?" → an object whose destructor and assignment still work, usually by nulling the source's pointers or handle (as UniqueFd does in 11.3).

**5A.3 (level C).** "How would you write your own shared\_ptr?" Talk only. Listen for: a control block, an atomic reference count, make\_shared doing one allocation, and a weak count.

**5A.4 (leads into the object cache exercise).** "What is weak\_ptr for?"

- **Right (watching an object without keeping it alive: lock() returns a shared\_ptr if the object still exists, or null; used to break shared\_ptr cycles, and for caches and observers) →** "How does lock() know the object is gone?" Listen for: the control block keeps a strong count and a weak count. The object is destroyed when the strong count reaches 0, but the control block lives on until the weak count reaches 0 as well, so a weak\_ptr can still ask it. That leads into the make\_shared stretch question in Start here.
- **Stuck →** "A parent holds shared\_ptrs to its children, and each child holds a shared\_ptr back to its parent. When is anything freed?" (never: it's a cycle)

## 5B. Build and link

**5B.1.** "When you build, what happens to your .cpp file?"

**Callback to 3.1:** if the OS chain ran first and they mentioned ELF or ld.so, open with: "You said ld.so loads the shared libraries before main. How did the program file know which libraries it needs?" (the linker recorded them in the ELF file's list of needed libraries when it built the program)

- **Right (preprocess, compile, assemble, link) →** "What's in a .o file that isn't finished yet?" Listen for: undefined symbols and relocations.
  - Then ask: "You get 'undefined reference', but the library is on the command line. Why?" Listen for: link order, a missing extern "C", name mangling, or an ABI mismatch.
- **Stuck →** "What does #include actually do?" (it pastes the file in) "So two .cpp files define the same function. What happens?"
- **Level C:** "Static or shared library for a trading server, and why?"

**5B.2. Build systems.** "A project has 2,000 .cpp files. You change one of them and build again. What gets rebuilt, and what decides that?"

**Callback to 5B.1:** "You said each .cpp file is compiled to its own .o file and then everything is linked..."

- **Right (only that file's .o is recompiled, then the program is relinked; the build system keeps a graph of which outputs depend on which inputs and rebuilds whatever is out of date) →** "Now you change a header. What gets rebuilt?"
  - **Right (every .cpp file that includes it, directly or through other headers; the compiler reports each file's headers in a dependency file, -MD, and the build system reads those) →** "So what do CMake and Ninja each do?" Listen for: CMake doesn't build anything. It reads CMakeLists.txt, finds compilers and libraries, and generates build files for another tool (Ninja, Make, Visual Studio, Xcode). Ninja (or Make) then runs the actual compiler and linker commands, in parallel, rebuilding only what's out of date.
  - **Stuck →** "A header is pasted into every file that includes it. If the header changes, which .o files are now wrong?"
- **"Everything gets rebuilt" →** "Then why is the second build after a one-line change so much faster than the first?"
- **Stuck →** "If you had to decide by hand which files to recompile, what would you look at?" (which files changed since their .o was built)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Make or Ninja: what's the difference?"
    - **Answer:** both run a dependency graph. Make is meant to be written by hand, decides what's stale by comparing file timestamps, and needs extra rules to learn about header dependencies. Ninja is deliberately minimal and meant to be generated by tools like CMake: it starts much faster on big projects, builds in parallel by default, records header dependencies from the compiler itself, and rebuilds when a command line changes (a new compiler flag), not just when a file changes.
    - **Leads to:** "What's compile\_commands.json for?" → CMake can write out the exact compiler command for every file (CMAKE\_EXPORT\_COMPILE\_COMMANDS), so tools like clangd, clang-tidy and IDEs see the same flags and include paths as the real build.
  - **Ask:** "In CMake, what's the difference between PUBLIC and PRIVATE in target\_link\_libraries?"
    - **Answer:** PRIVATE means only this target uses the dependency in its own .cpp files. PUBLIC means it also appears in this target's headers, so anything that links to this target needs its include paths and libraries too: CMake passes them on. INTERFACE means only the users need it, not the target itself (common for header-only libraries). Modern CMake is built around targets and these usage requirements rather than global include and flag variables.
    - **Leads to:** "What goes wrong if everything is PUBLIC?" → every dependency leaks to every user: longer compile commands, slower builds, and hidden coupling between libraries.

**5B.3. Slow builds (level B–C).** "A clean build takes 40 minutes. Where does the time go, and what would you do about it?"

- **Right (each .cpp file re-reads and re-parses every header it includes, so big headers included everywhere dominate; templates are instantiated again in every file that uses them; and linking a large program takes time of its own) →** "What would you change?" Listen for: include less (forward declarations, the pimpl idiom, removing unused includes); a compiler cache (ccache) so unchanged files are never recompiled; precompiled headers; unity builds that compile several .cpp files as one; a faster linker (lld or mold); more parallel jobs or a distributed build; and C++20 modules, which are parsed once instead of in every file.
- **"Buy a faster machine" →** "It's already using all 32 cores. Each file still takes 20 seconds. Why might one file take that long?"
- **Stuck →** "A header that's 50,000 lines once all its own includes are pasted in is included by 2,000 files. How much does the compiler read in total?" (100 million lines)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "How does ccache know it can reuse an old result?"
    - **Answer:** it hashes everything that could change the output: the preprocessed source (or the source plus every header it read), the compiler version and the full command line. If the hash matches an earlier compile, it copies the stored .o file instead of compiling. Any change to a header or flag changes the hash.
    - **Leads to:** "Why can absolute paths or **DATE** hurt the hit rate?" → they make otherwise identical compiles produce different input or output, so the hashes stop matching across machines and builds.

**5B.4 (level C). Templates and the one-definition rule.** "Why do templates usually live in header files?"

- **Right (the compiler needs the full template definition wherever it's used, because it generates the code for each set of template arguments at that point; a .cpp file elsewhere is invisible to it) →** "The same template function is then compiled in 50 .o files. Why doesn't the linker complain about 50 definitions?" Listen for: template instantiations and inline functions may be defined in many files, as long as every definition is identical; the linker keeps one copy and discards the rest. That's the one-definition rule.
  - **Then:** "What if two files define a struct with the same name but different members?" → an ODR violation: undefined behaviour that the compiler and linker usually don't detect. Code compiled against one layout can read memory laid out by the other, giving corrupted values far from the cause. Link-time optimisation and some sanitizer options can catch some cases.
- **Stuck →** "A .cpp file calls max(a, b) on two Price objects, and the template's body lives in another .cpp file. What can the compiler generate?" (only a call to code that was never generated: a link error)
- **Other answers worth credit:** explicit instantiation in one .cpp file for a fixed set of types, which keeps the template's body out of the header; extern template to stop every file instantiating the same thing.
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "In a header, what's the difference between inline and static inline?"
    - **Answer:** inline (with external linkage) means one function, defined identically in every file that includes the header; the linker keeps one copy. If the definitions differ, that's an ODR violation: undefined behaviour, where in practice one build uses a single copy everywhere and an optimised build inlines each file's own version, so results change with the optimisation level. static inline gives the function internal linkage instead: each file gets its own separate function, so the ODR doesn't apply, but the code is duplicated, its address differs per file, and a static local variable inside it is a separate variable in every file (a per-file counter where you expected one). In C++, use plain inline for header functions; static inline is the C idiom.
    - **Leads to:** "An inline function in a header calls a static helper from the same header. Is that safe?" → no: each file's copy of the inline function now refers to a different helper, so the definitions aren't the same, which is an ODR violation again. The same happens when an inline function uses assert and files are compiled with and without -DNDEBUG.
  - **Ask:** "What does an anonymous namespace do?"
    - **Answer:** namespace { ... } gives everything inside internal linkage, visible only in that .cpp file, as if the namespace had a unique hidden name per file. It's like static, but it also works for types: two files that each define a helper struct Node inside an anonymous namespace don't collide, whereas without it they would be an ODR violation. That's why C++ style guides prefer it to static for file-private code.
    - **Leads to:** "Should you ever put one in a header?" → no: every file that includes it gets its own private copy of everything inside, with duplicated code, separate globals, and the same ODR trap when an inline function or template in the header uses it. GCC warns in some of these cases (-Wsubobject-linkage), and clang-tidy's google-build-namespaces check flags anonymous namespaces in headers.

**Follow-up to 5B.4: "So should a header ever contain a static variable?"** The same word means different things depending on where it sits:

| Where | What you get | OK? |
| --- | --- | --- |
| static int counter = 0; at namespace scope in a **.cpp file** | Private to that one file | Yes. An anonymous namespace does the same and is the usual C++ style |
| static int counter = 0; at namespace scope in a **header** | A separate copy in every file that includes it; a change in one file is invisible to the others | No, almost always a bug. For one shared variable use inline int counter = 0; (C++17), or extern int counter; in the header and the definition in one .cpp file |
| const int or constexpr int kMax = 64; at namespace scope in a header | Implicitly internal: a copy per file, but it's a constant, so nobody can tell | Yes. Prefer inline constexpr (C++17) for large constants, or if anything takes its address |
| A static data member of a class: struct S { static int n; }; | One variable for the whole program | Yes. Define it in one .cpp file, or write inline static int n = 0; in the class (C++17) |
| A static local variable inside an inline function | One variable shared by every file | Yes. This is the Meyers singleton (11.5) |
| A static local variable inside a static inline function | One per file | No, usually a surprise |

Listen for: "never static at namespace scope in a header; inline or extern for one shared global; constants are fine". **Bonus:** even done right, mutable globals are shared state (a data race once threads use them, and hard to test), and globals in different files have no guaranteed initialisation order (the static initialisation order fiasco, 11.5). constexpr or constinit globals are initialised at compile time, so the order problem can't happen.

**5B.5 (level C, good for SDK CVs). Pimpl.** "How would you change a class's private members without forcing every user of its header to recompile?"

- **Right (pimpl, "pointer to implementation": the header declares a private struct Impl and holds only a unique\_ptr to it; Impl is defined in the .cpp file, so its members and their headers can change freely) →** "What else does that buy you, and what does it cost?" Listen for: faster builds, because users no longer include the private dependencies; a stable ABI, because the class is always one pointer in size, so a new shared library works without users recompiling; and private details stay hidden. The costs: a heap allocation per object, an extra pointer hop on every call, no inlining across the boundary, and copying written by hand.
  - **Then:** "You declared the unique\_ptr to Impl and didn't write a destructor. Why doesn't it compile?" → the compiler generates the destructor inline in the header, where Impl is still incomplete, and unique\_ptr can't delete a type it can't see. Declare the destructor in the header and define it, even as = default, in the .cpp file after Impl; the same for the move operations.
- **Stuck →** "The header has to show the private members. Could it show something smaller instead?"
- **Other answers worth credit:** an abstract interface plus a factory function (hides everything, costs a virtual call), or a "fast pimpl" that builds Impl inside a fixed-size aligned buffer in the class (no heap allocation, but the size must be kept in step with a static\_assert).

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

## 5C. Object model

**5C.0 (entry step for everyone). Object size.** "What's sizeof of an empty class, struct Empty {};?"

- **Right (1, not 0: every object must have its own address, so two Empty objects, or an array of them, can't share one) →** "A class holds an Empty member and an int. How big is it?" Listen for: 8, not 5. The Empty member takes its 1 byte, then 3 bytes of padding so the int starts on a 4-byte boundary.
  - **Then:** "Can you make the empty part free?" Listen for: inherit from it instead (struct D : Empty { int x; } is 4 bytes: the empty base optimisation, EBO, lets an empty base take no space), or C++20's \[\[no\_unique\_address\]\] on the member (also 4 bytes on GCC and Clang). EBO is blocked when it would put two objects of the same type at one address, so a class with an Empty base and an Empty first member stays at 8.
  - **Then:** "Where does that matter in the standard library?" → a unique\_ptr with the default deleter or a captureless lambda deleter is 8 bytes, because the stateless deleter is stored as an empty base or with no\_unique\_address; with a function-pointer deleter it's 16. Containers store stateless allocators and comparators the same way, so they cost nothing.
  - **Then:** "Why does the language need EBO at all?" Listen for: because every object must have its own address, an empty class costs at least 1 byte, and as a member that byte is padded up to the next member's alignment, usually 8 bytes on 64-bit. Templates store empty "policy" objects everywhere (comparators, allocators, hash functions, deleters), so without EBO every unique\_ptr would be 16 bytes instead of 8 and every container would carry wasted bytes. A three-word structure with a comparator as a member is 24 bytes; with the comparator as an empty base it's 16. EBO is the exception that lets a base class share an address with the first member, and \[\[no\_unique\_address\]\] extends it to members without inheriting (MSVC needs \[\[msvc::no\_unique\_address\]\]). Inheriting has catches that the attribute avoids: you can't inherit from a final class, and the policy's member names can clash with yours.
- **"0" →** "Then make an array of ten. What are the addresses of the first and second element?"
- **Stuck →** "If two different objects had the same address, what would == on their pointers say?"
- **Hand over to 5C.1:** "Add one virtual function to Empty. Now how big is it?" (8 on a 64-bit machine: the hidden vptr. With an int as well, 16: the vptr, the int and padding.) "What is that hidden pointer for?" leads straight into 5C.1, and padding leads into 5C.2 (struct {char; int64; char} is 24 bytes; ordering the fields largest first makes it 16).

**5C.1.** "How does a virtual function call work underneath?"

**Callback to 5C.0:** "You found the class grew by 8 bytes when it got a virtual function. What's in those 8 bytes, and how does a call use them?"

- **Right (a vptr in each object points to the class's vtable, and the call jumps through it) →** "What does that cost on a hot path?" Listen for: an indirect branch, no inlining, cache misses. Alternatives: templates, CRTP, std::variant.
- **Stuck →** "Your Base\* points at a Derived. How does the call know which function to run?"
- Follow-ups: "When do you need a virtual destructor?" (when deleting through a base pointer) "Can a virtual function be static?" (no, because there's no this pointer)

**5C.2 (level C, ties to binary feeds).** "You read a struct {char; int64; char} straight from a network feed. What goes wrong?"

- **Right →** padding (24 bytes, not 10) and byte order (feeds are often big-endian, x86 is little-endian). Then ask: "Best fix?" Listen for: parse field by field with memcpy at known offsets. #pragma pack works, but brings unaligned access.
- **Partly (padding only) →** "The exchange is a Solaris box from 1998. Anything else?"

## 5D. Lambdas, closures and auto

**5D.1.** "What is a lambda, and what is a closure? How are they related?"

- **Right (the lambda is the expression you write; evaluating it creates a closure, an object of a unique, unnamed class the compiler generates, with an operator() and one member per capture) →** "What can a lambda capture, and how?"
  - **Right →** by copy (\[x\]) or by reference (\[&x\]), everything used by copy or by reference (\[=\], \[&\]), this (a pointer, so the object isn't copied) or \*this (a copy, C++17), and init-captures such as \[p = std::move(ptr)\] for move-only values (C++14). Globals and statics aren't captured; they're used directly. Then ask: "Why does modifying a by-copy capture fail to compile?" (operator() is const by default; add mutable).
  - **Stuck →** "If you wrote this lambda by hand as a class, what would its members be?"
- **"A lambda is an anonymous function" →** "Then where does the value it captured live?" (in the closure object)
- **Stuck →** "auto f = \[x\] { return x + 1; }; What is the type of f?" (a unique compiler-generated class)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Why is a lambda usually faster than a function pointer or a std::function?"
    - **Answer:** every lambda has its own type, so when it's passed to a template (std::sort, std::for\_each) the compiler knows exactly which operator() is called and can inline it. A function pointer is an indirect call the compiler often can't see through. std::function erases the type: one indirect call, and possibly a heap allocation if the closure is too big for its small internal buffer. A lambda with no captures also converts to a plain function pointer, for C APIs.
    - **Leads to:** "So when do you need std::function?" → to store callables of different types in one place, such as a container of callbacks in a scheduler or event bus. Otherwise prefer auto or a template parameter.

**5D.2.** "When does a lambda capture become a bug?"

**Callback to 5A:** "In 5A, ownership decided when an object dies. A lambda that captures by reference doesn't own anything. When is that a problem?"

- **Right (a reference capture, or a captured this, outlives the object: the lambda is stored or run later, after the scope or object is gone) →** "Show me an example." Listen for: returning \[&\] { return local; } from a function, or a member function giving \[this\] or \[=\] to a timer or thread that runs after the object is destroyed. **Bonus:** \[=\] in a member function silently captures this, not a copy of the members, which is why C++20 deprecates that implicit capture.
- **Stuck →** "A function returns \[&\] { return x; } where x is its local variable. What happens when you call it?"

**5D.3.** "What does auto do? auto x = expr;"

- **Right (it deduces the type from the initialiser, using the template deduction rules) →** "const int& r = n; auto a = r; What's the type of a?"
  - **Right (int: plain auto drops references and top-level const, so a is a copy) →** "How do you keep the reference?" Listen for: auto& or const auto&. Then: "What is auto&& in a range-for?" (a forwarding reference: it binds to anything, lvalues and temporaries, without copying).
  - **"const int&" →** "If you write auto a = r; a = 5; does n change?"
- **Stuck →** "for (auto s : names) where names is a vector\<string>. What happens on each iteration?" (each string is copied)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Where does auto surprise people?"
    - **Answer:** for (auto x : v) copies every element; use const auto&. auto x = {1}; is a std::initializer\_list\<int>, not an int. auto b = bits\[0\]; for a vector\<bool> is a proxy object that refers back into the vector, not a bool, so it dangles if the vector is a temporary. And decltype(auto) keeps references and const exactly, which matters when returning what another function returns.
    - **Leads to:** "What does auto mean as a lambda parameter, \[\](auto x) { ... }?" → a generic lambda: its operator() is a template, instantiated once per argument type.

**5D.4 (API design, leads into coding).** "An event bus has b.subscribe(fn) returning an id, and b.unsubscribe(id). Is that a good API?"

- **Right (it works but is easy to misuse: forget to unsubscribe and the handler keeps running after the objects it captured are gone; unsubscribe twice; pass an id from another bus) →** "How would you make it hard to misuse?" Listen for: subscribe returns a move-only RAII Subscription that unsubscribes in its destructor, marked \[\[nodiscard\]\], with reset() for unsubscribing early.
  - **Then:** "A class captures this in its handler and stores the Subscription as a member. Where in the class should that member go?" Listen for: last, because members are destroyed in reverse order of declaration, so the subscription goes first and the handler can't run on half-destroyed members.
- **"It's fine" →** "A handler captures this, and the object is destroyed without calling unsubscribe. What happens on the next publish?"

**5D.5 (level B–C, leads into the scheduler exercise).** "Write call\_later(f, args...): it stores f and its arguments and calls f(args...) later." Talk it through, or a few lines.

- **Right (a variadic template taking forwarding references, Args&&..., captured with std::forward into a lambda and stored in a std::function\<void()>) →** "I pass a std::unique\_ptr as one of the arguments. What breaks?" Listen for: std::function needs a copyable callable, so a lambda holding a unique\_ptr doesn't compile. Use std::move\_only\_function (C++23) or your own type-erased wrapper.
  - **Then:** "I pass a local variable with std::ref. Is that safe?" → only if the variable outlives the call: the stored task holds a reference, the same dangling problem as 5D.2.
- **Stuck →** "How would you write a function that takes any number of arguments of any types?" (template \<class... Args>)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "What does std::forward do, and why not just std::move?"
    - **Answer:** in a template taking T&&, the parameter is a forwarding reference: it binds to lvalues (T is deduced as X&) and to temporaries (T is deduced as X). Inside the function the parameter has a name, so it's an lvalue either way. std::forward\<T>(x) casts it back to an rvalue only if the caller passed one, so the caller's variables are copied and temporaries are moved. std::move would always move, stealing from the caller's variable.
    - **Leads to:** "What is type erasure, and how does std::function do it?" → hiding a concrete type behind a fixed interface. std::function stores the callable (inside itself if it's small, otherwise on the heap) plus pointers to functions that call, copy and destroy it, so any callable with the right signature fits one type.

## 5E. Containers and iterators

**5E.1.** "You keep a pointer to an element of a std::vector, then push\_back more elements. Is the pointer still valid?"

**Callback to 5A.2:** "You said a vector moves its elements when it grows, if their move constructor is noexcept. So what happens to a pointer you kept to one of them?"

- **Right (not necessarily: when the size passes the capacity, the vector allocates a new buffer and moves every element, so pointers, references and iterators into it dangle) →** "Which containers keep elements in place?" Listen for: std::list, std::map and std::set never move elements (erasing an element invalidates only that one); std::deque keeps references valid on push\_back and push\_front but invalidates iterators; unordered\_map keeps references valid, but a rehash invalidates iterators.
  - **Then:** "You erase elements from a vector while looping over it. What goes wrong?" → erase invalidates the iterator. Use it = v.erase(it), or std::erase\_if (C++20).
- **"Yes" →** "Where does a vector keep its elements, and what happens when it's full?"
- **Stuck →** "A vector has room for 4 elements and holds 4. You add a fifth. Where does it go?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "You store std::string\_views that point into a std::vector\<std::string>. The vector grows. Are the views still valid?"
    - **Answer:** no, and it's subtler than it looks. A long string keeps its characters on the heap, and moving it moves just the pointer, so views into long strings happen to survive. A short string (up to 15 characters in libstdc++, 22 in libc++) keeps its characters inside the string object itself, the small-string optimisation, so when the vector moves the objects the characters move too, and those views dangle. It passes tests with long names and fails with short tickers. This is the interner exercise's main trap.
    - **Leads to:** "How would you fix it?" → keep the strings somewhere they never move: std::deque\<std::string> (push\_back never moves existing elements), unique\_ptr\<std::string>, or reserve() when the final size is known.
  - **Ask:** "map, unordered\_map or priority\_queue: how do you choose?"
    - **Answer:** by the operations you need. unordered\_map: O(1) average lookup by key, no order. map: O(log n) lookup, keys kept sorted, so you can take the smallest key, iterate in order and erase any key, and its nodes never move. priority\_queue: O(log n) push and pop of the top element only, with no lookup and no erasing from the middle, but compact and fast. Memory layout matters too: node-based containers (map, list) chase pointers, while vector-based ones are contiguous and cache-friendly.
    - **Leads to:** "A timer scheduler needs 'earliest first' and 'cancel by id'. Which would you use?" → a map keyed by (time, id) plus an id-to-time index, or a heap with lazy cancellation. That's the scheduler exercise.

**Bridges out:** to coding, "We talked about lambdas and RAII. Let's build a timer scheduler that stores callbacks." To concurrency, "Your shared\_ptr's count is shared across threads. What does it need?"

---

← [[Concurrency and Hardware|Concurrency and Hardware]] | [[General Databases|General Databases]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · **C++ Memory and Language** · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
