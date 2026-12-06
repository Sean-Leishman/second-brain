---
title: Record Reader
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Storage exercise: replay a write-ahead log safely; byte order, checksums, torn tails after a crash.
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

# Record Reader

**Alternative exercise, the most specific to a storage team. 15–20 minutes.**

**Say:** "A database appends every change to a log file before applying it. Each record is a 4-byte length, a 4-byte checksum of the payload, then the payload, all little-endian. On restart we read the log back. Write the reader." Later: "The machine lost power while writing."

**Give them:** a starter file It provides the plumbing, so the candidate only writes the loop: ReadU32(log, pos) to read a little-endian length, Crc32(payload), an AppendRecord writer, an empty Parse, and a test with two records. Byte decoding and CRC tables aren't what we're testing.

**Why this exercise:** this is exactly what crash recovery does. Stage A tests careful byte-level C++ (bounds, byte order, overflow); stage C asks the question that matters for durability: what does a half-written record look like, and what should the reader do with it? It follows naturally from Storage engines 2.2–2.4.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Split the log into records, checking every bound | 0–8 | Target | Quick | Quick |
| B | Verify each record's checksum | 8–12 | Stretch | Target | Quick |
| C | The power failed mid-write: recover what's valid | 12–20 | — | Stretch | Target |
| Extension | Read a large file in chunks; records span chunks | Spare time | — | Talk | Talk or code |

## What the candidate actually writes

With the helpers provided, the whole answer is about ten lines. Stage A is the loop, stage B is one line, and stage C is mostly a conversation about the last two lines.

```cpp
struct Result { std::vector<std::string> records; size_t valid_bytes = 0; };

Result Parse(std::string_view log) {
  Result r;
  size_t pos = 0;
  while (log.size() - pos >= 8) {                        // A: room for a header?
    uint32_t len = ReadU32(log, pos);
    if (len > log.size() - pos - 8) break;               // A: payload cut off (torn tail)
    std::string_view payload = log.substr(pos + 8, len);
    if (Crc32(payload) != ReadU32(log, pos + 4)) break;  // B: damaged record
    r.records.emplace_back(payload);
    pos += 8 + len;
  }
  r.valid_bytes = pos;  // C: truncate the file here before appending again
  return r;
}
```

Tested with the starter file's helpers: a clean log, a crash at every byte of the last record, and a flipped bit at the end.

- **Stage A, what to watch:** the bounds check written as subtraction (len ≤ size − pos − 8), not pos + 8 + len ≤ size, which can overflow; and checking there are 8 bytes before reading the header. Most candidates first return an empty result or crash on a truncated log, which leads straight into stage C.
- **Stage C, in words:** "What should happen when the loop stops early?" Keep the records before it, report where the valid data ends so the file can be truncated there, and tell a torn tail (expected after a crash, never acknowledged) from damage in the middle (stop and alert). The fuller reference below adds that distinction and a size limit; level C candidates may write it, everyone else can talk it through.

The longer code in the stages below is the reference version, for interviewers. Don't expect it all from a candidate.

## Stage A: split into records

```cpp
static uint32_t LoadLE32(const unsigned char* p) {  // explicit byte order: same result on any CPU
  return uint32_t(p[0]) | uint32_t(p[1]) << 8 | uint32_t(p[2]) << 16 | uint32_t(p[3]) << 24;
}
constexpr size_t kHeader = 8;
constexpr uint32_t kMaxRecord = 16 << 20;  // anything bigger is garbage, not a record

std::optional<std::vector<std::string>> Parse(std::string_view buf) {
  std::vector<std::string> out;
  size_t pos = 0;
  while (pos < buf.size()) {
    if (buf.size() - pos < kHeader) return std::nullopt;  // not even a header left
    auto* p = reinterpret_cast<const unsigned char*>(buf.data() + pos);
    uint32_t len = LoadLE32(p);
    if (len > kMaxRecord || len > buf.size() - pos - kHeader) return std::nullopt;  // subtract, don't add
    out.emplace_back(buf.substr(pos + kHeader, len));
    pos += kHeader + len;
  }
  return out;
}
```

**Other designs that are fine:** std::memcpy into a uint32\_t plus a byte swap on big-endian machines (std::endian, std::byteswap in C++23); returning offsets or string\_views instead of copies; an iterator or callback per record instead of a vector.

**Traps:** reading the length with *reinterpret\_cast of uint32\_t* (unaligned access and a strict-aliasing violation: undefined behaviour); ignoring byte order; checking pos + 8 + len ≤ size, which can overflow; trusting a garbage length and allocating 4 GB.

**What to ask**

- **Ask:** "Why not just cast the bytes to a uint32\_t pointer and read it?"
  - **Answer:** the address may not be 4-byte aligned, and reading a char buffer through a uint32\_t pointer breaks strict aliasing: both are undefined behaviour, even if x86 usually tolerates it. memcpy, or assembling the bytes with shifts as above, is defined and compiles to the same single load. The byte order must be explicit too, or the file means something different on a big-endian machine.
  - **Leads to:** "Why the 16 MB limit?" → a corrupt length field could be 4 billion; without a sanity limit the reader tries to allocate 4 GB or reads far past the buffer. Never trust lengths read from disk or the network.

## Stage B: checksums

**Say:** "Disks and memory occasionally flip bits. Check every record's CRC-32." (Give them a Crc32 function if they don't want to write one; a table-driven version is in the reference file.)

In the replay loop: read the stored CRC from bytes 4–7, compute Crc32(payload), and compare.

**What to ask**

- **Ask:** "Why a checksum per record rather than one for the whole file?"
  - **Answer:** the log is appended forever and replayed record by record; a per-record checksum tells you exactly which record is bad and lets you keep everything before it. A whole-file checksum would need rewriting on every append and couldn't say where the damage is.
  - **Leads to:** "CRC or a cryptographic hash?" → a CRC detects accidental corruption cheaply (and CPUs have instructions for CRC-32C); a hash like SHA-256 is for deliberate tampering and costs far more.

## Stage C: the power failed mid-write

**Say:** "The machine lost power while appending. What can the end of the file look like, and what should the reader do?"

```cpp
enum class Status { Clean, TornTail, Corrupt };
struct ReplayResult {
  std::vector<std::string> records;
  size_t valid_bytes = 0;  // truncate the file here before appending again
  Status status = Status::Clean;
};

ReplayResult Replay(std::string_view buf) {
  ReplayResult r;
  size_t pos = 0;
  while (pos < buf.size()) {
    size_t left = buf.size() - pos;
    if (left < kHeader) { r.status = Status::TornTail; break; }          // crashed mid-header
    auto* p = reinterpret_cast<const unsigned char*>(buf.data() + pos);
    uint32_t len = LoadLE32(p), crc = LoadLE32(p + 4);
    if (len > kMaxRecord) { r.status = Status::Corrupt; break; }        // garbage length
    if (len > left - kHeader) { r.status = Status::TornTail; break; }   // crashed mid-payload
    std::string_view payload = buf.substr(pos + kHeader, len);
    if (Crc32(payload) != crc) {
      // Complete but wrong: at the very end it's most likely a torn write (pages
      // written out of order); in the middle the log is damaged and must not be skipped.
      r.status = (pos + kHeader + len == buf.size()) ? Status::TornTail : Status::Corrupt;
      break;
    }
    r.records.emplace_back(payload);
    pos += kHeader + len;
    r.valid_bytes = pos;
  }
  return r;
}
```

The tests cut the log at every byte inside the last record and check that each cut recovers the first three records and reports a torn tail at the right offset; a bad checksum on the last record counts as torn, and one in the middle as corrupt.

**Other designs**

| Policy | When it fits |
| --- | --- |
| Stop at the first bad record, truncate there (ours, for the tail) | The usual choice: a torn tail is expected after a crash, and those writes were never acknowledged as durable |
| Stop and refuse to start on corruption in the middle (ours) | Safest: someone must look before data is silently lost |
| Skip the bad record and carry on | Only if records are independent and losing one is acceptable; needs a way to find the next record (fixed-size blocks, as LevelDB does, or a magic marker) |

**What to ask**

- **Ask:** "Is it safe to drop the torn record?"
  - **Answer:** yes, if the writer only reported success after fsync returned. A torn record was never acknowledged, so no client was told it's durable. That's why the order is append, fsync, then reply.
  - **Leads to:** "Why truncate to valid\_bytes before appending again?" → otherwise new records are written after the garbage, and the next replay stops at the garbage and loses them all.
- **Ask:** "How can a complete-looking record have a bad checksum at the end of the file?"
  - **Answer:** the disk or page cache may write the pages of one write out of order, so the length can reach disk while part of the payload doesn't. That's why the checksum covers the payload, and why a bad checksum on the last record is treated as torn rather than corrupt.

## Extension: a large file in chunks

"The log is 50 GB. Read it with a fixed 4 KB buffer." Listen for: keep the unfinished bytes of a record that spans the chunk boundary, append the next chunk to them, parse again; at end of file whatever is left is the tail. Alternatives: mmap the file and parse it in place (simple, but a truncated file underneath can deliver SIGBUS), or read the header first and then exactly the payload size. The reference solution's ReplayFile is tested with a 7-byte buffer so records span many chunks.

## What good looks like

| Level | Expect |
| --- | --- |
| A | Correct parsing with every bound checked, explicit byte order |
| B | Checksums verified; can explain per-record checksums |
| C | Distinguishes torn tail from corruption, returns where to truncate, and connects it to fsync and acknowledgement |

**Red flags:** casting the buffer to a struct or uint32\_t pointer; no length sanity check; crashing or throwing away the whole log on a torn tail; silently skipping corruption in the middle.

---

← [[Bounded Queue|Bounded Queue]] | [[Join Two Inputs|Join Two Inputs]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · **Record Reader** · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
