---
title: OS and Linux
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: One story from ./app to a segfault: process start, syscalls, virtual memory, crashes, debugging.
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

# OS and Linux

Arc: start a program (3.1) → ask the kernel (3.2) → memory (3.3) → crash (3.4) → debug (3.5).
- Copy-on-write appears in 3.1 early; 3.3 returns to it once page tables are in play
- Alternates: 3.7 kernel protection (builds on 3.2, 3.3); 3.8 read() through the caches (builds on 2.4 if [[Storage Engines|Section 2]] got there)
- Level A starts at 3.1. Level C starts at 3.3, then crash or debugging branch

### 3.1 Starting a program
*Level A entry · leads into 3.2*
**Ask:** "You type ./app in bash and press Enter. Step by step, what happens before main() runs? Start with: which program creates the new process?"
**Open with:** "Go as deep as you like; I'll stop you." then "Which step would you expect to be slowest?"
**Want to hear:**
- The shell creates it: fork, then exec
- Fork is cheap: copy-on-write, pages shared until written

**Follow-ups:**
- "The shell" → "How, exactly?"
- "Fork copies the whole process. Isn't that slow?" → copy-on-write
- "The OS" → "Who asks the OS to do it?"
- Threads vs processes: "fork gave you a second process. When a thread instead?" → threads share heap, globals, code, open files; own stack, registers, TLS only
  - Threads: cheaper create, no page-table change on switch (TLB warm), share data via memory plus locks/atomics; no isolation, one bad thread kills/corrupts process
  - Processes: separate address spaces, crash/leak contained, restart alone; IPC needs copying or setup
  - Threads for parallel shared-data work; processes for isolation, failure domains, privileges (Chrome per-site processes)
  - **then:** "How does Linux create a thread?" → clone(), like fork, with CLONE\_VM, shared files and signal handlers; both scheduled as tasks. Bonus: Python GIL makes processes the CPU-bound choice

**If stuck:** "How would one program create another?" Credit for reasoning it out.
**Bonus (credit only unprompted):**
- "Cheaper than fork then exec?" → fork still copies page tables, marks pages read-only (ms for many GB), parent then faults on writes; vfork: child runs in parent memory, parent suspended until exec/\_exit, child does almost nothing; posix\_spawn same speed, safe interface, glibc uses clone with CLONE\_VM, CLONE\_VFORK, separate stack. **then:** "Why is fork risky multithreaded?" → only calling thread copied; a lock held elsewhere (malloc's) stays locked forever; only async-signal-safe calls before exec
- "What's in the ./app file?" → ELF; header: magic, arch, entry point; program headers: PT\_LOAD (code/data + perms), PT\_INTERP (loader), PT\_DYNAMIC; section headers (.text, .data, .bss, .symtab) for linker/debugger; exec maps PT\_LOAD segments, doesn't read whole file. **then:** "How to look inside?" → file, readelf -l and -S, objdump -d, ldd
- "Who loads libc before main?" → kernel maps program + PT\_INTERP loader (/lib64/ld-linux-x86-64.so.2), starts loader; ld.so finds needed libs (RPATH, LD\_LIBRARY\_PATH, ldconfig cache), maps, relocates, sets up PLT/GOT (lazy, or BIND\_NOW); jumps to \_start → \_\_libc\_start\_main → global ctors → main. **then:** "'cannot open shared object file'. Check?" → ldd ./app, library search path, LD\_DEBUG=libs
- "Why shared libraries?" → one RAM copy of libc code across processes; security fix = library update, no relink; costs: ld.so start-up, PLT indirect calls, PIC, version mismatches; static: self-contained, faster start, easy deploy, common in low-latency servers. **then:** "Static or shared for a trading server?" → the 5B level C question
- "Ctrl-C: which process gets the signal?" → terminal driver sends SIGINT to the foreground process group; shell gives each job (whole pipeline) its own group, so pipeline gets it, shell survives; default terminates, can be caught for cleanup. **then:** "Ctrl-C does nothing. Why?" → SIGINT ignored/blocked, background, or D state; try SIGTERM, then SIGKILL

### 3.2 Syscalls
*Leads into 3.3*
**Ask:** "What is a syscall, and why does it cost more than a normal function call?"
**Open with:** "40% of time in the kernel reading small records. What's going on; what would you change?"
**Want to hear:**
- Controlled switch into kernel mode
- Function call: a jump, a few cycles; syscall instruction: kernel mode, one fixed entry point
- Kernel saves all user registers, switches to own stack, syscall table lookup
- Checks every argument, copies data in/out (copy\_from\_user); user memory untrusted
- Returns via sysret; KPTI switches page tables each way (TLB cost), Spectre barriers
- Kernel code displaces caches and branch predictor
- A few ns for a call vs ~100 ns+ for cheapest syscall, before real work

**Follow-ups:**
- "How do you make fewer syscalls?" → more per call (bigger buffers, writev, sendmmsg), io\_uring (shared queues), vDSO (clock\_gettime with no kernel entry). Bonus: kernel bypass (DPDK, OpenOnload) in trading

**If stuck:** "Can your program write to the disk directly?"

### 3.3 Virtual memory
*C-entry · callback to 3.1*
**Ask:** "Two processes both use address 0x1000. How do they not clash?"
**Open with:** "Service uses 30 GB on a 16 GB machine and still runs. How; when does it stop being fine?"
**Want to hear:**
- Own virtual address space each; MMU translates via per-process page tables
- malloc(1 GB) uses RAM on first touch of each page

**Follow-ups:**
- "So when does malloc(1 GB) use RAM?" → first touch; **then:** "What's the TLB; why do huge pages help?"
- "Straight away" → "Run it and check top. What would RES show?"
- Callback to 3.1: "How does fork's copy-on-write actually work?" → copies page tables not memory; writable pages marked read-only in both, refcount per physical page; first write faults, kernel copies that 4 KB page, remaps writer with write perm, restarts instruction; unwritten pages never copied
  - **then:** "What does fork cost at 50 GB?" → ~100 MB of page tables, plus a fault per first write; why vfork/posix\_spawn before exec; fork-snapshotting DB (Redis) can need ~2x memory under heavy writes
- Layout: "Address space, low to high?" → .text and rodata; .data, .bss; heap growing up; mmap region (files, shared libs, big mallocs); stack at top growing down with guard page; kernel above, unreachable from user mode
  - **then:** "Which come from the executable?" → ELF holds code and initialised data; exec maps, pages read on first touch (100 MB binary ≠ 100 MB RAM); code pages shared; .data mapped copy-on-write; .bss only a size, zero-filled; heap and stack memory-only
  - **then:** "See it for a running process?" → /proc/PID/maps or pmap; addresses change per run: ASLR randomises stack, heap, libs, code (PIE). Bonus: each thread's stack is a separate mapping
  - Stuck on layout → "Where do globals live, and where do locals live?"

**If stuck:** "Is the address your program uses the real RAM address?"

### 3.4 Crash branch
*Branch · level C picks 3.4 or 3.5 after 3.3*
**Ask:** "What happens when a program touches memory it shouldn't?"
**Open with:** "Service occasionally dies with 'Segmentation fault'. What happened, and who stops it?"
**Want to hear:**
- MMU: no valid entry or permission violation → page fault
- Kernel checks process memory map, sends SIGSEGV if not allowed
- "Is every page fault a segfault?" No: lazy allocation, swap, copy-on-write handled silently

**Follow-ups:**
- "Segfault" → "How does the OS know it was a bad access?"
- "Undefined behaviour" → "Why might it not crash?" → address still mapped: freed memory malloc owns, next array element
- Level C extras (pick one): "Why does stack overflow segfault?" → guard page; "Catch SIGSEGV?" → yes, only log and exit; "SIGBUS vs SIGSEGV?"

**If stuck:** "Dereference null: why does that always crash?" → page 0 unmapped on purpose

### 3.5 Debugging branch
*Branch · level C picks 3.4 or 3.5 after 3.3*
**Ask:** "It segfaulted overnight in production. What do you do?"
**Open with:** "Can't reproduce locally. What would you set up so the next crash tells you more?"
**Want to hear:**
- Core dump, gdb bt
- Reproduce with AddressSanitizer or Valgrind

**Follow-ups:**
- "Stack trace is inside malloc. Is malloc broken?" → no, earlier overflow or double free corrupted the heap; crash shows later elsewhere

**If stuck:** "What could the program leave behind to help you?"

### 3.6 Linux in practice
*Alternate · good for on-call CVs*
**Ask:** "A process runs slowly but sits at 10% CPU. What does that tell you?"
**Open with:** "What would you look at first, and what would change your mind?"
**Want to hear:**
- Waiting on I/O, locks or network
- Tools: strace, perf, iostat, vmstat, pidstat, /proc/PID/stack

**Follow-ups:**
- "Hung and eating memory. How do you stop it?" → SIGTERM first, SIGKILL if that fails; D-state process can't even be killed

### 3.7 Kernel protection
*Alternate · level C · builds on 3.2 and 3.3*
**Ask:** "Kernel is mapped into every process's address space. What stops your program reading kernel memory?"
**Open with:** "Program and kernel share one address space. What stops you reading kernel memory; has that ever not been enough?"
**Want to hear:**
- Kernel pages supervisor-only in page tables; ring 3 access faults
- Only ring 0 loads CR3 / changes page tables
- Entry only via fixed gates: syscall jumps to address kernel set at boot; interrupts via kernel's table; CPU switches to ring 0 and kernel stack
- Kernel must check a user pointer's whole range is user memory, copy via copy\_from\_user; else caller gets kernel to touch kernel memory

**Follow-ups:**
- Order to ask: "How does your program ever get into the kernel?" then "A syscall takes your pointer. What must the kernel check?"
- Stuck on gates → "Could you just call a kernel function by its address?"
- "The OS checks every access" → "In software, every load? What does the checking?" → MMU, page-table entry bits

**If stuck:** "What does the CPU know about the code running now?" → privilege level, ring 0 or 3
**Bonus (credit only unprompted):**
- "Rings; which does Linux use?" → x86 levels 0–3 in low two bits of CS; ring 3 can't run cli, hlt, mov to CR3, wrmsr, in/out (GP fault); Linux/Windows use 0 and 3; hypervisor "ring −1", SMM "ring −2"; ARM: EL0 user, EL1 kernel, EL2 hypervisor, EL3 secure monitor. **then:** "Ring 3 runs cli?" → GP fault, kernel sends SIGSEGV
- "Meltdown and its fix?" → supervisor bit enforced only at retire; speculative kernel read used as array index, value recovered by cache timing; KPTI: second page-table set with kernel mostly unmapped in user mode, switched on every entry/exit; PCID avoids full TLB flush. **then:** "Cost?" → slower syscalls/interrupts, noticeable on older CPUs; newer CPUs fixed in hardware
- "Can the kernel accidentally use user memory?" → SMEP faults ring 0 executing user pages; SMAP faults ring 0 access to user pages outside stac/clac window (copy\_from\_user opens it); IOMMU limits device DMA. **then:** "Can your C++ memory bug break another process?" → no; only own address space; needs a kernel bug

### 3.8 Files and caches
*Alternate · good for storage CVs · callback to 2.4*
**Ask:** "You call read() on the same file twice. What's different the second time?"
**Open with:** "Job twice as fast on the second run. Which run would you trust for a benchmark, and why?"
**Callback to 2.4:** if [[Storage Engines|Section 2]] reached durability: "Earlier you said write() only puts the data in the page cache. Let's follow a read() through that cache."
**Want to hear:**
- Second read from the page cache in RAM, not disk
- write() copies into page cache, marks dirty; writeback after ~30 s by default unless fsync
- Inode: type, permissions, owner, size, timestamps, link count, data location; not the name
- Names live in directories: name → inode number

**Follow-ups:**
- Order to ask: "And write()? When does data reach disk?" then "What's in an inode?" then bonus questions
- Stuck on inode → "Where is the file's name stored?"
- "Straight away" → "Then why is write() so much faster than fsync()?"

**If stuck:** "First read 5 ms, second 5 µs. Where did the data come from?"
**Bonus (credit only unprompted):**
- "Page cache, exactly?" → kernel RAM cache of file contents, 4 KB pages by inode+offset; read() copies out (fill on miss, read-ahead); write() copies in, dirty; mmap maps same pages, no copy; uses free RAM ("buff/cache"), reclaimed on demand; shared across processes. **then:** "Benchmark cold reads?" → echo 3 > /proc/sys/vm/drop\_caches, or O\_DIRECT
- "Open /home/me/data/x.parquet: how is it found?" → component by component in parent dirs; dentry cache holds name→inode lookups incl. negative entries (cheap PATH/library misses); inode cache beside it; kernel memory, freed under pressure. **then:** "What does an fd point to?" → fd → open file (offset, flags) → dentry → inode → page cache → disk
- "fd vs open file description vs inode?" → fd: per-process table index, only flag close-on-exec; points to open file description (kernel-wide, one per open()): offset, access mode, status flags (O\_APPEND, O\_NONBLOCK); that points via dentry to inode: metadata, cached pages; dup()/fork() share a description and offset; two open()s = independent offsets on one inode; checked on Linux: after read(a, 4) a dup is at 4, second open() at 0, forked child's read moves parent's offset
  - **then:** "Parent and forked child write one log; lines interleave/overwrite. Why?" → shared description and offset race; O\_APPEND writes to end atomically. Bonus: POSIX fcntl F\_SETLK locks per process+inode, closing any fd drops all (classic trap); flock() and F\_OFD\_SETLK per description; unlinked file readable until last description closed
- "Delete 50 GB log, df shows nothing freed. Why?" → unlink removes a name, drops link count; freed only at link count 0 and not open; writing process keeps it alive; lsof +L1, restart or truncate; hard links = two names, one inode; explains atomic rename() and inode exhaustion (df -i). **then:** "Why fsync the directory after creating a file?" → name lives in the directory; file fsync doesn't cover it (2.4)
- "Files in /dev?" → device inodes (block/char) with major/minor naming a driver; read/write/ioctl go to driver; block (/dev/nvme0n1, /dev/sda) random-access, kernel-cached; char (/dev/null, /dev/zero, /dev/urandom, /dev/tty) byte streams; ls -l shows b/c and numbers; devtmpfs + udev create at boot; /dev/shm is tmpfs; /proc, /sys virtual. **then:** "Write to /dev/nvme0n1 directly?" → overwrites raw disk under the filesystem, corrupts it; some DBs use raw block devices on purpose

### 3.9 Killed overnight
*New · alternate, good for on-call CVs*
**Ask:** "A service dies overnight. No core dump, no error in its log. Where do you look?"
**Open with:** "The process was simply gone in the morning. What could kill a process without it noticing?"
**Want to hear:**
- dmesg / journalctl: the OOM killer, sent SIGKILL so no handler, no core
- Linux overcommits: malloc succeeds, the kill comes on first touch
- RSS vs virtual size; which one matters
- Containers: the cgroup memory limit (page cache is charged to it too)
- Fixes: find the growth (heap profile), set limits, oom\_score\_adj for what must survive

**If stuck:** "Which signals can a process not catch?"
**Bonus (credit only unprompted):**
- "malloc never returned null, yet memory ran out. How?" → overcommit; pages only get backed when touched

**Bridges out:**
- To C++: "How would you stop use-after-free in the first place?"
- To concurrency: "Could a data race cause a segfault?"

---

← [[Storage Engines|Storage Engines]] | [[Concurrency and Hardware|Concurrency and Hardware]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · **OS and Linux** · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
