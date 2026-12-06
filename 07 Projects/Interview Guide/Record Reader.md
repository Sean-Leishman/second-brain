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

**Give them:** a starter file: ReadU32(log, pos) (little-endian), Crc32(payload), AppendRecord writer, empty Parse, test with two records. Candidate writes only the loop; byte decoding and CRC tables aren't tested.

**Why this exercise:** it is crash recovery: careful byte-level C++, then what to do with a half-written record. Follows Storage engines 2.2–2.4.

## Stages and level targets

| Stage | What you ask for | Minutes | Level A | Level B | Level C |
| --- | --- | --- | --- | --- | --- |
| A | Split the log into records, checking every bound | 0–8 | Target | Quick | Quick |
| B | Verify each record's checksum | 8–12 | Stretch | Target | Quick |
| C | The power failed mid-write: recover what's valid | 12–20 | — | Stretch | Target |
| Extension | Read a large file in chunks; records span chunks | Spare time | — | Talk | Talk or code |

## What the candidate actually writes

About ten lines: stage A the loop, B one line, C mostly talk about the last two lines.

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

Tested: clean log, crash at every byte of the last record, flipped bit at the end.

- **Stage A, watch for:** bounds as subtraction (len ≤ size − pos − 8), not pos + 8 + len ≤ size (overflows); 8 bytes checked before reading the header. Most first return empty or crash on a truncated log → stage C.
- **Stage C, in words:** "What should happen when the loop stops early?" → keep earlier records; report where valid data ends (truncate there); torn tail (expected, never acknowledged) vs damage in the middle (stop and alert). Level C may write the fuller reference; others talk it through.

Code in the stages below is the interviewer's reference; don't expect it all.

## Stage A split into records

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

**Other designs (fine):** std::memcpy into uint32\_t + byte swap on big-endian (std::endian, std::byteswap in C++23); offsets or string\_views instead of copies; iterator or callback per record.

**Traps:** *reinterpret\_cast of uint32\_t* (unaligned + strict aliasing: UB); ignoring byte order; pos + 8 + len ≤ size (overflows); trusting a garbage length, allocating 4 GB.

**What to ask**
- "Why not just cast the bytes to a uint32\_t pointer and read it?" → may be unaligned; breaks strict aliasing; both UB even if x86 tolerates it; memcpy or shifts are defined, same single load; byte order must be explicit (big-endian); **then:** "Why the 16 MB limit?" → corrupt length could be 4 billion: 4 GB allocation or read past buffer; never trust lengths from disk or network

## Stage B checksums

**Say:** "Disks and memory occasionally flip bits. Check every record's CRC-32." (Give them a Crc32 function if they don't want to write one; a table-driven version is in the reference file.)

Loop: stored CRC from bytes 4–7, compare with Crc32(payload).

**What to ask**
- "Why a checksum per record rather than one for the whole file?" → says which record is bad, keep everything before it; whole-file checksum rewritten every append, can't locate damage; **then:** "CRC or a cryptographic hash?" → CRC: accidental corruption, cheap (CPU CRC-32C instructions); SHA-256: deliberate tampering, far costlier

## Stage C the power failed mid-write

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

**Tests:** cut at every byte of the last record → first three records recovered, torn tail at the right offset; bad checksum on last record = torn, in the middle = corrupt.

**Other designs**

| Policy | When it fits |
| --- | --- |
| Stop at the first bad record, truncate there (ours, for the tail) | The usual choice: a torn tail is expected after a crash, and those writes were never acknowledged as durable |
| Stop and refuse to start on corruption in the middle (ours) | Safest: someone must look before data is silently lost |
| Skip the bad record and carry on | Only if records are independent and losing one is acceptable; needs a way to find the next record (fixed-size blocks, as LevelDB does, or a magic marker) |

**What to ask**
- "Is it safe to drop the torn record?" → yes, if success reported only after fsync; never acknowledged; order is append, fsync, reply; **then:** "Why truncate to valid\_bytes before appending again?" → else new records land after the garbage; next replay stops there and loses them
- "How can a complete-looking record have a bad checksum at the end of the file?" → pages of one write reach disk out of order: length lands, payload part doesn't; hence checksum over payload, last-record bad CRC = torn

## Extension a large file in chunks

"The log is 50 GB. Read it with a fixed 4 KB buffer." →
- Keep unfinished bytes of a record spanning the boundary; append next chunk; parse again
- At EOF, leftover is the tail
- Alternatives: mmap and parse in place (truncated file → SIGBUS); read header, then exactly the payload
- Reference ReplayFile tested with a 7-byte buffer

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
