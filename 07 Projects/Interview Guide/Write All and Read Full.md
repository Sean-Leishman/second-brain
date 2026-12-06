---
title: Write All and Read Full
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Exercise: short writes, EINTR, an RAII file, and replacing a file durably.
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

# Write All and Read Full

**Alternative exercise, short and systems-focused. 15–20 minutes.**

**Say:** "write() can write fewer bytes than you asked for, or be interrupted. Write a function that writes all of a buffer to a file descriptor, or reports why it couldn't." Later: the read side, then a file class that writes durably.

**Give them:** a starter file (WriteAll calling write once; test whose fake write takes at most 3 bytes per call). The syscall is injected so tests simulate short writes and interruptions.

**Why this exercise:** short writes, EINTR, unchecked errors lose data in production and hide on fast local disks; small, suits a short slot or systems CV.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Write every byte despite short writes | 0–5 | Target | Quick | Quick |
| B | Interruptions and errors; read\_full | 5–10 | Stretch | Target | Quick |
| C | An RAII file; replace a file durably | 10–18 | — | Stretch | Target |

## Stages A and B write everything retry interruptions

```cpp
std::error_code WriteAll(int fd, std::string_view data, const WriteFn& write_fn = ::write) {
  while (!data.empty()) {
    ssize_t n = write_fn(fd, data.data(), data.size());
    if (n < 0) {
      if (errno == EINTR) continue;               // interrupted by a signal before writing: retry
      return {errno, std::generic_category()};    // a real error: report it
    }
    data.remove_prefix(static_cast<size_t>(n));   // a short write isn't an error: write the rest
  }
  return {};
}

// Read exactly `want` bytes unless the file ends first.
std::error_code ReadFull(int fd, std::string& out, size_t want, const ReadFn& read_fn = ::read) {
  out.resize(want);
  size_t got = 0;
  while (got < want) {
    ssize_t n = read_fn(fd, out.data() + got, want - got);
    if (n < 0) { if (errno == EINTR) continue; out.resize(got); return {errno, std::generic_category()}; }
    if (n == 0) break;                            // end of file: return what we have
    got += static_cast<size_t>(n);
  }
  out.resize(got);
  return {};
}
```

**Traps:** single write() call; short write treated as error; retrying every error forever (only EINTR); read loop spinning on 0 at EOF; losing errno by calling something else first.

**What to ask**
- "When does write() write less than you asked?" → nearly full pipe or socket buffer; disk fills mid-write; signal after some bytes; very large writes; rare on local files, so the bug survives testing; **then:** "What about a non-blocking socket?" → EAGAIN; wait for writable (poll or epoll), don't loop
- "What does it mean that write() returned success?" → in the page cache, not on disk; durability needs fsync (stage C, Storage engines 2.4)

## Stage C an RAII file and replacing a file durably

```cpp
class File {  // move-only; closes in its destructor; Close() reports errors
 public:
  static File Open(const std::string& path, int flags, std::error_code& ec, mode_t mode = 0644);
  std::error_code Write(std::string_view d) { return WriteAll(fd_, d); }
  std::error_code Sync();
  std::error_code Close();      // the error from close() can mean an earlier write failed
  ~File() { CloseQuietly(); }   // a destructor can't report errors: call Close() to check
  // move constructor and assignment transfer fd_; copying is deleted
 private:
  int fd_ = -1;
};

// Readers see the old contents or the new, never half, even after a crash.
std::error_code WriteFileAtomically(const std::string& dir, const std::string& name, std::string_view data) {
  std::error_code ec;
  std::string tmp = dir + "/." + name + ".tmp", final_path = dir + "/" + name;
  File f = File::Open(tmp, O_WRONLY | O_CREAT | O_TRUNC, ec);
  if (ec) return ec;
  if ((ec = f.Write(data)) || (ec = f.Sync()) || (ec = f.Close())) return ec;  // data durable first
  if (::rename(tmp.c_str(), final_path.c_str()) != 0) return {errno, std::generic_category()};
  File d = File::Open(dir, O_RDONLY | O_DIRECTORY, ec);  // then make the rename itself durable
  if (ec) return ec;
  if ((ec = d.Sync())) return ec;
  return d.Close();
}
```

**What to ask**
- "Why write to a temporary file and rename, instead of overwriting?" → crash mid-overwrite mixes old and new; rename() is atomic, one version or the other; fsync file before rename, fsync directory after; **then:** "close() returned EINTR. Retry it?" → not on Linux: fd already freed, retry could close another thread's new file (11.3)

## What good looks like

| Level | Expect |
| --- | --- |
| A | A loop that handles short writes |
| B | EINTR retried, other errors reported, a correct read\_full with end of file |
| C | Move-only RAII file, Close() that reports errors, and the write-temp, fsync, rename, fsync-directory sequence |

**Red flags:** one write() call; ignoring return values; retrying every error; believing write() means the data is on disk.

---

← [[Retry With Backoff|Retry With Backoff]] | [[Undo and Redo|Undo and Redo]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · **Write All and Read Full** · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
