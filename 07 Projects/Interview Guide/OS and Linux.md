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

One story runs through this chain: start a program (3.1), ask the kernel for things (3.2), give it memory (3.3), watch it crash (3.4), then debug it (3.5). Copy-on-write comes up in 3.1 before memory has been explained. That's fine: 3.3 comes back to it once page tables are on the table. The alternates continue the same story: 3.7 asks how the kernel protects itself (building on 3.2 and 3.3), and 3.8 follows a read() through the caches (building on 2.4 if [[Storage Engines|Section 2]] got there). Level A starts at 3.1. Level C starts at 3.3, then picks the crash or the debugging branch.

**3.1. Starting a program.** "You type ./app into a bash terminal and press Enter. Step by step, what happens before the first line of main() runs? Start with: which program creates the new process?"

- **"The shell" →** "How, exactly?"
  - **Right (fork, then exec) →** "Fork copies the whole process. Isn't that slow?" Listen for: copy-on-write, so pages are shared until someone writes. **Bonus:** credit only if unprompted. To probe, ask:
    - **Ask:** "Is there a cheaper way than fork then exec?"
      - **Answer:** even with copy-on-write, fork still copies the page tables and marks every page read-only, which takes milliseconds for a process using many gigabytes, and the parent then takes page faults when it writes. vfork skips all of that: the child runs in the parent's memory and the parent is suspended until the child calls exec or \_exit, so the child must do almost nothing else. posix\_spawn gives the same speed through a safe interface; glibc builds it on clone with CLONE\_VM and CLONE\_VFORK and a separate stack.
      - **Leads to:** "Why is fork risky in a multithreaded program?" → only the calling thread is copied. If another thread held a lock (malloc's, say), the child inherits it locked forever, so the child should call only async-signal-safe functions before exec.
    - **Then, threads vs processes. Ask:** "fork gave you a second process. When would you use a thread instead?"
      - **Answer:** threads in one process share its address space: the heap, globals, code and open files. Each thread has only its own stack, registers and thread-local storage. So threads are cheaper to create, switching between them needs no page-table change (the TLB stays warm), and they share data just by using the same memory, with locks or atomics to stay safe. The cost is no isolation: a segfault or a stray write in one thread takes down or corrupts the whole process. Processes have separate address spaces, so one can crash or leak without hurting the others, and you can restart it alone, but they communicate through IPC (pipes, sockets, shared memory), which means copying or explicit setup. Use threads for parallel work on shared data; use processes for isolation, separate failure domains or different privileges (Chrome runs each site in its own process for this reason).
      - **Leads to:** "How does Linux actually create a thread?" → with clone(), the same call it uses for fork, but with flags to share memory (CLONE\_VM), open files and signal handlers. The kernel schedules both as tasks. **Bonus:** in Python the GIL makes processes the choice for CPU-bound work.
  - **Stuck →** "How would one program create another?" Give credit for reasoning it out.
- **"The OS" →** "Who asks the OS to do it?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "What's actually in the ./app file?"
    - **Answer:** an ELF file. The ELF header holds the magic bytes, the architecture and the entry point. Program headers list segments for loading: PT\_LOAD entries for code and data with their permissions, PT\_INTERP naming the dynamic loader, and PT\_DYNAMIC with linking information. Section headers (.text, .data, .bss, .symtab) are for tools such as the linker and debugger. exec reads the program headers and maps each PT\_LOAD segment; it doesn't read the whole file into memory.
    - **Leads to:** "How would you look inside it?" → file, readelf -l and -S, objdump -d, ldd.
  - **Ask:** "Who loads libc before main runs?"
    - **Answer:** the kernel maps the program and the loader named in PT\_INTERP (/lib64/ld-linux-x86-64.so.2), then starts the loader, not the program. ld.so reads the program's list of needed libraries, finds each one (RPATH, LD\_LIBRARY\_PATH, then the ldconfig cache) and maps it, applies relocations, and sets up the PLT and GOT so functions are resolved on first call (or all at start with BIND\_NOW). Then it jumps to the program's \_start, which calls \_\_libc\_start\_main, which runs global constructors and finally calls main.
    - **Leads to:** "A program fails at start with 'cannot open shared object file'. What do you check?" → ldd ./app, the library search path, and LD\_DEBUG=libs.
  - **Ask:** "Why use shared libraries at all?"
    - **Answer:** libc's code pages are mapped from the same file in every process, so there's one copy in RAM, and a security fix in a library needs only a library update, not a relink of every program. The costs: start-up work in ld.so, calls through the PLT (an indirect jump), position-independent code, and version mismatches between machines. Static linking gives one self-contained file that starts faster and deploys easily, which is why low-latency servers often use it.
    - **Leads to:** "Static or shared for a trading server?" → the 5B level C question.
  - **Ask:** "You press Ctrl-C. Which process gets the signal?"
    - **Answer:** the terminal driver turns Ctrl-C into SIGINT and sends it to every process in the terminal's foreground process group. The shell puts each job, such as a whole pipeline (cat | grep | sort), in its own group, so the whole pipeline gets it, while the shell is in a different group and survives. The default action terminates the process; a program can catch SIGINT to clean up first.
    - **Leads to:** "Ctrl-C does nothing. Why?" → the process ignores or blocks SIGINT, runs in the background, or is stuck in uninterruptible sleep (D state). Try SIGTERM, then SIGKILL.

**3.2. Syscalls.** "What is a syscall, and why does it cost more than a normal function call?"

- **Right →** a controlled switch into kernel mode: saving registers, checking arguments, cache and TLB effects (plus extra cost from Spectre and Meltdown mitigations). Go to 3.3.
  - **Ask:** "Why exactly does a syscall cost more than a normal function call?"
    - **Answer:** a function call is a jump inside your own code: push a return address, maybe save a few registers, a few cycles in all. A syscall has to cross into the kernel. The syscall instruction switches the CPU to kernel mode and jumps to one fixed kernel entry point. The kernel saves all the user registers, switches to its own stack, finds the handler in the syscall table, and checks every argument and copies data in and out (copy\_from\_user), because nothing in user memory can be trusted. On the way back it restores everything and returns with sysret. Since the Meltdown fixes (KPTI), each entry and exit also switches page tables, which can cost TLB entries, and Spectre fixes add barriers. Running kernel code also displaces your data from the caches and branch predictor. The result is a few nanoseconds for a call against roughly 100 nanoseconds or more for even the cheapest syscall, before any real work such as I/O.
    - **Leads to:** "How do you make fewer syscalls?" → do more per call (bigger buffers, writev, sendmmsg), io\_uring (request and completion queues shared with the kernel), and the vDSO, which runs calls like clock\_gettime in user space with no kernel entry. **Bonus:** kernel-bypass networking (DPDK, OpenOnload) in trading systems.
- **Stuck →** "Can your program write to the disk directly?"

**3.3. Virtual memory. (C-entry)** "Two processes both use address 0x1000. How do they not clash?"

- **Right (each has its own virtual address space; the MMU translates through per-process page tables) →** "So when does malloc(1 GB) actually use RAM?"
  - **Right (on first touch of each page) →** "What's the TLB, and why do huge pages help?"
  - **"Straight away" →** "Run it and check top. What would RES show?"
- **Callback to 3.1. Ask:** "Earlier you said fork uses copy-on-write. Now that we have page tables, how does that actually work?"
  - **Answer:** fork copies the parent's page tables, not its memory, and marks every writable page read-only in both processes, keeping a count of how many processes share each physical page. Reads use the shared pages. The first write by either process causes a page fault; the kernel sees it's a copy-on-write page, copies just that 4 KB page, points the writer's page-table entry at the copy with write permission, and restarts the instruction. Pages nobody writes are never copied.
  - **Leads to:** "So what does fork still cost for a process using 50 GB?" → copying around 100 MB of page tables, then a page fault on every first write. That's why big processes use vfork or posix\_spawn before exec, and why a database that snapshots with fork (Redis does) can need up to twice the memory under heavy writes.
- **Then, the layout. Ask:** "What does that address space look like, from low addresses to high?"
  - **Answer:** code (.text) and read-only data at the bottom; then initialised globals (.data) and zero-initialised globals (.bss); then the heap, growing up; then a large region for memory-mapped files and shared libraries (and big malloc allocations); then the stack at the top, growing down, with a guard page below it. The kernel's own memory sits above all of it and is out of reach in user mode.
  - **Leads to:** "Which of those come from the executable on disk?"
    - **Answer:** the ELF file holds the code and the initialised data. exec maps those segments from the file rather than copying them, and pages are read in on first touch, so a 100 MB binary doesn't cost 100 MB of RAM to start. Code pages are shared by every process running that program. .data is mapped copy-on-write, so a process that writes a global gets a private copy of that page. .bss is only a size in the file and is filled with zeros. The heap and the stack exist only in memory.
    - **Leads to:** "How would you see this for a running process?" → cat /proc/PID/maps (or pmap). Ask why the addresses change on each run: ASLR randomises where the stack, heap, libraries and, for position-independent executables, the code are placed, so exploits can't hard-code addresses. **Bonus:** each thread gets its own stack as a separate mapping in the same address space.
  - **Stuck →** "Where do your global variables live, and where do your local variables live?"
- **Stuck →** "Is the address your program uses the real RAM address?"

**3.4. Crash branch.** "What happens when a program touches memory it shouldn't?"

- **"Segfault" →** "How does the OS know it was a bad access?"
  - **Right →** the MMU finds no valid entry or a permission violation, the CPU raises a page fault, the kernel checks the process's memory map, and sends SIGSEGV if the access isn't allowed. Then ask: "Is every page fault a segfault?"
    - **Right →** no: lazy allocation, swap and copy-on-write faults are handled silently.
  - **Stuck →** "What happens if you dereference a null pointer? Why does that always crash?" (page 0 is left unmapped on purpose)
- **"Undefined behaviour" →** "Why might it not crash?" Listen for: the address can still be mapped, such as freed memory malloc still owns, or the next array element.
- **Level C extras (pick one):** "Why does a stack overflow segfault?" (guard page). "Can you catch SIGSEGV?" (yes, but only log and exit). "SIGBUS vs SIGSEGV?"

**3.5. Debugging branch.** "It segfaulted overnight in production. What do you do?"

- **Right →** a core dump, gdb with bt, then reproduce with AddressSanitizer or Valgrind.
  - Then ask: "The stack trace is inside malloc. Is malloc broken?" Listen for: no, an earlier overflow or double free corrupted the heap, so the crash shows up later somewhere else.
- **Stuck →** "What could the program leave behind to help you?"

**3.6. Linux in practice (alternate, good for on-call CVs).** "A process runs slowly but sits at 10% CPU. What does that tell you?"

- **Right (it's waiting on I/O, locks or the network) →** "Which tools would you use?" Listen for: strace, perf, iostat, vmstat, pidstat, or /proc/PID/stack.
- Then ask: "It's hung and eating memory. How do you stop it?" Listen for: SIGTERM first, SIGKILL only if that fails, and a process stuck in D state can't even be killed.

**3.7. Kernel protection (alternate, level C).** "You said a syscall switches the CPU into kernel mode, and that every process has its own page tables. The kernel is mapped into every process's address space too. What stops your program reading kernel memory?"

- **Right (kernel pages are marked supervisor-only in the page tables, so an access from ring 3 faults; only ring 0 can load CR3 and change the page tables) →** "So how does your program ever get into the kernel?"
  - **Right (only through fixed gates: the syscall instruction jumps to an address the kernel stored in a register at boot, and interrupts go through the kernel's interrupt table; the CPU switches to ring 0 and the kernel's stack) →** "A syscall takes a pointer from you. What must the kernel check?" Listen for: that the whole range is user memory, and copying through copy\_from\_user. Otherwise a caller could get the kernel to read or write kernel memory on its behalf.
  - **Stuck →** "Could you just call a kernel function by its address?"
- **"The OS checks every access" →** "In software, on every load? What actually does the checking?" (the MMU, using bits in each page-table entry)
- **Stuck →** "What does the CPU know about the code that's running right now?" (its privilege level: ring 0 or ring 3)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "What are rings, and which ones does Linux use?"
    - **Answer:** x86 has four privilege levels, 0 to 3, held in the low two bits of the CS register. Ring 0 can run every instruction and touch supervisor pages. Ring 3 can't run privileged instructions (cli, hlt, mov to CR3, wrmsr, in and out) and gets a general-protection fault if it tries. Linux and Windows use only ring 0 for the kernel and ring 3 for user code. People call the hypervisor "ring −1" and System Management Mode "ring −2". ARM uses exception levels instead: EL0 user, EL1 kernel, EL2 hypervisor, EL3 secure monitor.
    - **Leads to:** "What happens if ring 3 runs cli?" → a general-protection fault, and the kernel sends the process SIGSEGV.
  - **Ask:** "What was Meltdown, and how was it fixed?"
    - **Answer:** the CPU enforced the supervisor bit only when an instruction retired, but ran instructions speculatively before that. A program could speculatively read a kernel byte, use it as an index into its own array, and then recover the value by timing which cache line had been loaded, even though the CPU cancelled the read. The fix, KPTI, gives each process a second set of page tables with almost all of the kernel unmapped while user code runs, and switches between them on every kernel entry and exit. PCID tags TLB entries so the switch doesn't flush everything.
    - **Leads to:** "What did the fix cost?" → every syscall and interrupt got slower, which hurt syscall-heavy workloads noticeably on older CPUs. Newer CPUs fixed it in hardware.
  - **Ask:** "Can the kernel accidentally use user memory?"
    - **Answer:** hardware stops it. SMEP makes the CPU fault if ring 0 tries to execute a user page, and SMAP faults if ring 0 reads or writes a user page outside an explicit window (opened with stac and closed with clac, which copy\_from\_user does). Both block exploits that trick the kernel into jumping to, or trusting, attacker-controlled memory. Devices are fenced off the same way: the IOMMU limits which memory a device can reach by DMA.
    - **Leads to:** "So can a memory bug in your C++ program break another process?" → no. Undefined behaviour can corrupt only its own address space; reaching another process or the kernel needs a kernel bug.

**3.8. Files and caches (alternate, good for storage CVs).** "You call read() on the same file twice. What happens differently the second time?"

**Callback to 2.4:** if [[Storage Engines|Section 2]] reached durability, open with their own words instead: "Earlier you said write() only puts the data in the page cache. Let's follow a read() through that cache."

- **Right (the second read comes from the page cache in RAM, not from disk) →** "And write()? When does the data reach the disk?"
  - **Right (write() copies into the page cache and marks the pages dirty; background writeback flushes them later, after about 30 seconds by default, unless fsync forces it) →** "What's in an inode?"
    - **Right →** the file's type, permissions, owner, size, timestamps, link count and where its data lives on disk, but not its name. Names live in directories, which map names to inode numbers. Go to the bonus questions.
    - **Stuck →** "Where is the file's name stored?"
  - **"Straight away" →** "Then why is write() so much faster than fsync()?"
- **Stuck →** "The first read took 5 ms and the second took 5 µs. Where did the data come from?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "What is the page cache, exactly?"
    - **Answer:** the kernel's cache of file contents in RAM, in 4 KB pages indexed by inode and offset. read() copies out of it, filling it from disk on a miss, with read-ahead for sequential reads. write() copies into it and marks pages dirty. mmap maps the same pages straight into your address space with no copy. It uses all otherwise-free RAM ("buff/cache" in free) and is reclaimed as soon as programs need memory, so it isn't wasted. It's shared by every process, so a file one process read is already warm for the next.
    - **Leads to:** "How do you benchmark cold reads?" → drop the cache first (echo 3 > /proc/sys/vm/drop\_caches), or read with O\_DIRECT.
  - **Ask:** "You open /home/me/data/x.parquet. How does the kernel find it?"
    - **Answer:** it resolves the path one component at a time, looking up each name in its parent directory. The dentry cache keeps those name-to-inode lookups in RAM, including negative entries for names that don't exist, so repeated opens never touch the disk and searches for missing files (PATH and library lookups) stay cheap. An inode cache sits beside it. Both live in kernel memory and are freed under memory pressure.
    - **Leads to:** "What does a file descriptor actually point to?" → fd → open file (offset, flags) → dentry (the name) → inode (metadata) → page cache → disk.
  - **Ask:** "What's the difference between a file descriptor, an open file description and an inode?"
    - **Answer:** three levels. A **file descriptor** is a small integer, an index into the process's own descriptor table; its only per-descriptor flag is close-on-exec. Each entry points to an **open file description** in a kernel-wide table, created by each open() call: it holds the current offset, the access mode and status flags such as O\_APPEND or O\_NONBLOCK. That points to the **inode** (through its dentry): the file itself, with its metadata and its pages in the page cache. dup() and fork() copy descriptors that point to the same description, so they share one offset; calling open() twice on the same path gives two descriptions with independent offsets on one inode. Checked on Linux: after read(a, 4), a dup of a is also at offset 4, a second open() is still at 0, and a forked child's read moves the parent's offset too.
    - **Leads to:** "A parent and a forked child both write to the same log file. Why do lines interleave or overwrite?" → they share one description and one offset, so writes race on it; O\_APPEND makes each write go to the current end atomically. Bonus: POSIX record locks (fcntl F\_SETLK) belong to the process and inode, so closing any descriptor to that file drops all the process's locks on it, a classic trap; flock() and Linux open-file-description locks (F\_OFD\_SETLK) belong to the description instead. And an unlinked file stays readable through an open descriptor until the last description referring to it is closed.
  - **Ask:** "You delete a 50 GB log file, but df shows no space freed. Why?"
    - **Answer:** deleting removes a name (a directory entry) and lowers the inode's link count. The data is freed only when the link count is 0 and no process has the file open, so a running process still writing the log keeps it alive. lsof +L1 finds such files; restarting the process or truncating the file frees the space. Hard links are the same idea: two names for one inode. The same model explains why rename() is atomic (it only edits directory entries) and why a disk can be "full" with space left when it runs out of inodes (df -i).
    - **Leads to:** "Why must you fsync the directory after creating a file?" → the name is stored in the directory, which fsync on the file doesn't cover (2.4).
  - **Ask:** "What are the files in /dev?"
    - **Answer:** device files: inodes whose type is block or character device, with a major and minor number that name a kernel driver. Opening one sends read, write and ioctl calls to that driver instead of reading data from a filesystem. Block devices (/dev/nvme0n1, /dev/sda) are random access in fixed-size blocks and cached by the kernel. Character devices (/dev/null, /dev/zero, /dev/urandom, /dev/tty) are byte streams. ls -l shows b or c and the two numbers. devtmpfs and udev create them at boot. Two lookalikes differ: /dev/shm is a RAM filesystem (tmpfs) for shared memory, and /proc and /sys are virtual filesystems whose files the kernel generates on demand.
    - **Leads to:** "What happens if you write to /dev/nvme0n1 directly?" → you overwrite the raw disk underneath the filesystem and corrupt it. Some databases deliberately use raw block devices to skip the filesystem.

**Bridges out:** to C++, "How would you stop use-after-free in the first place?" To concurrency, "Could a data race cause a segfault?"

---

← [[Storage Engines|Storage Engines]] | [[Concurrency and Hardware|Concurrency and Hardware]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · **OS and Linux** · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
