---
title: Storage Engines
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: Storage chain: log and hash index, LSM vs B-tree and the WAL, durability, why key-value scales, replication, MVCC; time-series stretch.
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

# Storage Engines

How databases store, protect and spread data. Theory, not design: no system design, no time-series experience needed (time-series only as a final stretch). [[General Databases|Section 6]] covers using a database. Story: one machine (2.1–2.4: log, LSM tree, durability), many machines (2.5–2.6: split and copy), transactions across them (2.7). Each step builds on the candidate's own store.

### 2.1 The simplest store
*Leads into 2.2*
**Ask:** "Key-value store on one machine. Simplest thing that works?"
**Open with:** "Store key-value pairs on one machine, survive a restart. What first, and what are you leaving out?"
**Want to hear:**
- Append every write to a log; in-memory hash map key → file offset
- Append, not in place: sequential writes much faster; crash can't half-overwrite a record

**Follow-ups:**
- Right → "Why append instead of update in place?" → as above; go to 2.2
- "A hash map in memory" → "The process restarts. Where's the data?"
- Names a product (Redis, RocksDB) → "What does it do underneath?"

### 2.2 From a log to an LSM tree
*Leads into 2.3*
**Ask:** "The log grows forever, and now you need range queries. What do you change?"
**Open with:** "File keeps growing; people want all keys between A and F. What changes, what does it cost?"
**Want to hear:**
- Segment the log, compact, drop overwritten keys
- Sorted in-memory memtable, flushed as a sorted SSTable: an LSM tree
- Crash before flush loses nothing: every write goes to a WAL first, replayed on restart

**Follow-ups:**
- Right → "Crash before the memtable is flushed. What's lost?" → nothing, with a WAL → go to 2.3
- Stuck on WAL → "What could you write cheaply to disk first, to rebuild memory after a crash?"

**If stuck:** "The hash map finds one key. How would you find every key between A and F?" (keep data sorted)
**Bonus (credit only unprompted):**
- "Delete in an append-only store?" → append a tombstone; read meeting it first returns not found; compaction drops old values and tombstone, but the tombstone only when merging the oldest file that could hold the key, else the old value resurrects. **then:** "After lots of deletes, range scans slow. Why?" → scans step over every tombstone until compaction
- "Size-tiered or levelled compaction?"
  - Size-tiered: merge several similar-size files; ~one rewrite per tier, low write amp; overlapping files so reads check many; big merge needs free space equal to inputs
  - Levelled: each level one sorted run of small non-overlapping files, ~10x per level; reads one file per level, ~10% space overhead; ~10x rewrite per level moved
  - **then:** "Write-heavy rarely-read log vs read-heavy store?" → size-tiered, levelled (RocksDB default levelled)

### 2.3 LSM tree vs B-tree
*C-entry · leads into 2.4*
**Ask:** "Relational databases use B-trees; RocksDB and Cassandra use LSM trees. The trade-off?"
**Open with:** "Two jobs: a firehose of writes, and a mostly-read catalogue. Which design each, what do you give up?"
**Want to hear:**
- B-tree: fixed pages updated in place; predictable reads (few pages), random page rewrite per write
- LSM: sequential appends, pays later: read amplification (several files), write amplification (compaction)
- LSM for write-heavy, B-tree for read-heavy
- LSM read avoids files via per-file Bloom filter plus min/max key
- Both use a WAL: B-tree page writes can tear on crash

**Follow-ups:**
- Right → "How does an LSM read avoid opening every file?" → Bloom filter per file, min/max key
- Treats "LSM vs WAL" as the choice → "Does a B-tree need a log too?" → yes; WAL is part of each design, not an alternative

**If stuck:** "Which writes sequentially, and what does it pay later?"
**Bonus (credit only unprompted):**
- "A structure best at reads, writes and memory at once?" → no: RUM conjecture, lower two and the third rises. B-tree: cheap reads, random writes, partly empty pages. LSM: cheap writes, pays on reads and temp space. Hash index: fast point ops, memory per key, no ranges. Bloom filter: memory to save reads. **then:** "Bloom filter size for 1% false positives?" → ~10 bits per key, ~7 hashes
- "Can a B-tree avoid in-place updates?" → copy-on-write B-tree (LMDB, Btrfs): new copies of leaf and path to root, then one atomic root-pointer switch; no torn pages, no WAL; old-root readers get free snapshots. Costs: ~log n pages per write, reclaim old pages, writers usually serialised (LMDB one writer). **then:** "Relation to MVCC?" → page-level MVCC: old versions live until no reader needs them
- "Why does write amp matter more on SSDs?" → flash erases whole blocks (MBs) before rewrite; limited erase cycles (few thousand on consumer TLC); SSD GC already multiplies writes, LSM 10–30x on top; faster wear, compaction steals bandwidth → write stalls. **then:** "Cut LSM write amp?" → size-tiered or hybrid compaction, bigger memtables, large values outside the tree (WiscKey, RocksDB BlobDB)

### 2.4 Durability
*Callback to 2.2 · leads into 2.5*
**Ask:** "write() returned. Is the data on disk?"
**Open with:** "You tell a client 'saved', then power fails. What should be true after, and what does guaranteeing it cost?"
**Callback to 2.2:** "Every write goes to the WAL first. write() to the log returned. On disk?"
**Want to hear:**
- No: in the page cache until fsync
- fsync ~1 ms; 100,000 durable writes/s via group commit: one fsync per batch, a little latency for throughput

**Follow-ups:**
- Right → "fsync takes ~1 ms. 100,000 durable writes a second?" → group commit
- "Yes" → "Power goes off a millisecond later. What survives?"

**Bonus (credit only unprompted):**
- "Create, write, fsync a file. Power off. File there?" → not necessarily: name lives in the directory, a separate inode; fsync the directory too. Atomic replace: write temp, fsync, rename() over old (atomic), fsync directory. **then:** "Why not overwrite in place?" → crash leaves mixed old and new bytes
- "What does O\_DIRECT do?" → DMA between your buffer and device, skipping page cache; buffers, offsets, sizes aligned to block size (512 B or 4 KB); InnoDB, ScyllaDB use it to avoid double caching; not durable: drive cache, still need fsync/fdatasync. **then:** "When is the page cache better?" → most programs: kernel read-ahead and write-back; cache survives process restart
- "fsync returned success. Can data still be lost?" → yes, if the drive's volatile cache acks a flush without honouring it (some consumer drives, virtual disks, RAID without battery); server SSDs have power-loss protection capacitors. **then:** "How would you check a drive?" → cut power during a write+fsync loop, compare survived vs acknowledged
- "fsync fails with EIO. Retry?" → no: Linux may mark failed pages clean or drop them, reports once; second fsync succeeds with data lost. PostgreSQL assumed retry safe until 2018 (fsyncgate); now crashes and replays WAL. **then:** "Meaning for your code?" → treat as data lost: stop and recover from a log, never retry and carry on

### 2.5 Why key-value stores scale
*Callback to 2.1–2.4 · leads into 2.6*
**Ask:** "Why is a key-value store easier to spread over 100 machines than a relational database?"
**Open with:** "Data outgrew one machine. What do you give up or change to spread it over 100?"
**Callback to 2.1–2.4:** "Your store is durable, but no longer fits one machine. Why is key-value easier to spread?"
**Want to hear:**
- One key per op, no joins or cross-key transactions: splits cleanly, machines work alone
- Hash: even load, no range scans. Range: cheap scans, hot spots (timestamp keys in newest range)
- Adding a machine: hash mod N moves almost everything; consistent hashing or fixed partitions ~1/N

**Follow-ups:**
- Right → "Split by hash of key or key range?" → as above; **then:** "Add a machine. How much data moves?" → as above
- Stuck on split → "Keys are user IDs. Which machine holds user 42?"
- "They're just faster" → "What does a join across two machines have to do?"
- Level C: "One key gets 30% of traffic?" → split key (suffix, fan out reads), cache it, read replicas for it

### 2.6 Replication and consistency
*Leads into 2.7*
**Ask:** "Three copies per partition. Client writes, reads straight away, doesn't see its write. Why?"
**Open with:** add "User saves a setting, refreshes, sees the old value. Which fix, what does it cost?"
**Want to hear:**
- Read hit a lagging follower: async replication lag
- Fix: read own recent writes from leader, or read only from a copy with the write's version
- Leaderless: quorums; N copies, write waits W acks, read asks R; R + W > N overlaps latest write
- Partition: CAP; keep answering (stale/conflicts) or minority refuses writes

**Follow-ups:**
- Right → "How do you fix it?" → as above; **then:** "Leaderless (Cassandra): how is a write successful?" → quorums; **then:** "Network splits copies in two. Each side does?" → CAP
- Stuck on quorums → "Three copies; write reaches two, read asks two. Must they overlap?"

**If stuck:** "Which copy did the read go to, and has it heard the write yet?"
**Bonus (credit only unprompted, after quorums):**
- "No partition: still a trade-off?" → PACELC: Else Latency or Consistency; strong write waits for quorum/sync replicas, often cross-DC. Cassandra, DynamoDB default fast eventual reads; Spanner pays latency. **then:** "Where does a store you've used sit?"
- "Two clients write the same key on different replicas at once. Who wins?" → LWW: later timestamp wins, other silently dropped; clock drift lets the true second write lose. Vector clocks (counter per replica) tell "after" from "concurrent"; keep both, app or CRDT merges (Dynamo shopping cart). **then:** "When is LWW enough?" → values never updated, or lost overwrite harmless (cache)
- "Leader dies. Choose a new one safely?" → Raft: no heartbeats, random timeout, candidate bumps term, asks votes; one vote per term, only for logs at least as up to date, so the majority winner has all committed entries; higher term fences old leader; random timeouts avoid split votes. **then:** "Why 3 or 5 nodes, not 4?" → majority of 4 is 3: tolerates one failure like 3, costs more

### 2.7 Transactions and MVCC
*Level C · callback to 2.2*
**Ask:** "Readers and writers hit the same rows all day. How do you stop readers blocking writers?"
**Open with:** "Long reports and constant updates on one table; reports block updates. Options, and your pick?"
**Callback to 2.2:** "Your LSM never overwrites in place: old versions sit in older files. How could a database use that?" → MVCC from their own design
**Want to hear:**
- MVCC: writes create new versions; transactions read a snapshot from start; old versions cleaned later
- Snapshot isolation still allows write skew (two on-call doctors both go off)
- Cross-machine atomic commit: two-phase commit
- 2PC cost: two round trips, locks held throughout, stuck if coordinator dies after prepare
- Alternatives: keep transactions on one partition; sagas with compensation; consensus-replicated participants (Spanner)

**Follow-ups:**
- Right → "What anomaly does snapshot isolation still allow?" → write skew; **then:** "Two rows on different machines. Commit both atomically?" → 2PC, costs, alternatives
- "Locks" → "A report reads every row for ten minutes. What happens to writers?"

**If stuck:** "What if a write kept the old value instead of overwriting it?"

### 2.8 Backing up a live store
*New · alternate, level B–C*
**Ask:** "How do you back up a store that never stops taking writes?"
**Open with:** "We need yesterday's state back after a bad deploy. What do you have to have done beforehand?"
**Want to hear:**
- Copying files while writes continue gives an inconsistent mix
- LSM: SSTables are immutable; checkpoint = hard-link current files plus the WAL
- Otherwise a filesystem or volume snapshot, crash-consistent like a power cut
- Point-in-time recovery: base backup plus archived WAL replayed to a chosen time
- A backup never restored is not a backup: test restores

**If stuck:** "Which of your files never change once written?"

## Stretch time-series
*Strong candidates only · 2–3 minutes · knowledge, not design · one or two if they finish the chain*
- "Time-ordered, almost all appends. LSM or B-tree?" → LSM or plain sorted immutable files: writes arrive roughly in key order, old data never updated
- "Two columns of twenty. Row or column layout?" → columnar: reads only needed columns, similar values compress. **then:** "Why do timestamps compress so well?" → delta encoding; delta-of-delta often 0
  - **Bonus (credit only unprompted):** "Besides deltas, what shrinks a time-series column?" → Gorilla (Facebook, 2015) XORs float with previous: mostly zero bits, stored as leading/trailing zero counts plus middle bits, ~1.4 bytes/point in their data. Varints: 7-bit groups, delta of 3 in one byte; zigzag maps small negatives to small positives. RLE for rarely changing symbols/flags. Zstd or Snappy on top. **then:** "Why sort by symbol and time before writing?" → similar values adjacent: smaller deltas and runs
- "100,000 files, query wants one hour. Avoid opening all?" → min/max time per file (a metadata database), plus per-row-group min/max in each Parquet file
- "Combine many small sorted files into one?" → k-way merge, the bridge to coding

**Bridges out:**
- Coding: "Write the merge compaction uses" (k-way merge)
- Concurrency: "Many threads write into the memtable. What breaks?"
- OS: "You said the page cache. What is it?"
- C++: "How would you hold the memtable in memory?"

## Model answer how key-value databases work

Full picture behind 2.1–2.7, for interviewers. Most key-value stores share these layers.

**1. The interface**
- get, put, delete; scan(start, end) if sorted; sometimes batches or transactions
- Keys and values are bytes; small interface makes them fast and easy to distribute

**2. The storage engine on one machine**

| Design | How it works | Examples |
| --- | --- | --- |
| Log plus hash index | Append every write to a log; an in-memory hash map from key to file offset; compact old segments | Bitcask (Riak) |
| LSM tree | Write to a WAL and a sorted in-memory table (memtable); flush it as an immutable sorted file (SSTable); merge files in the background (compaction) | RocksDB, LevelDB, Cassandra, ScyllaDB |
| B-tree | Sorted fixed-size pages updated in place, with a WAL, or copy-on-write pages, for crash safety | LMDB, BoltDB, WiredTiger |
| In memory | A hash table in RAM, with optional snapshots and an append-only log | Redis, Memcached (no persistence) |

- LSM write path: WAL (fsync per batch) → memtable → flush as level-0 files → compaction down levels drops overwritten values and tombstones
- Read path: memtable, then files newest to oldest; per-file Bloom filter skips, per-file index finds block; block cache and OS page cache hold hot blocks
- Deletes write a tombstone, removed by compaction

**3. Many machines**
- **Partitioning:** hash (consistent hashing: Cassandra, DynamoDB, Riak) evens load, loses cross-partition scans; range (TiKV, HBase, Bigtable, CockroachDB) cheap scans, split hot or big ranges
- **Replication**, usually 3 copies. Leader + consensus (Raft: etcd, TiKV, CockroachDB): commit at majority. Leaderless (Cassandra, Riak, Dynamo): W acks, R reads, R + W > N; read repair and background Merkle-tree repair; conflicts by LWW or vector clocks
- **Membership:** gossip, or a coordinator (ZooKeeper, etcd, TiKV's placement driver)

**4. Consistency and transactions**
- Single-key ops atomic almost everywhere, often compare-and-set
- Multi-key varies: Redis MULTI/EXEC on one node; serialisable cross-shard in FoundationDB and TiKV (2PC, timestamps, MVCC); single-partition lightweight transactions in Cassandra (Paxos); limited multi-item in DynamoDB
- MVCC fits LSM trees: they never overwrite in place

**5. Why they scale better than relational**
- One key per op, no joins or cross-table queries: split by key, each machine answers alone
- Distributed SQL (Spanner, CockroachDB, Vitess) exists; cross-partition joins and transactions are the hard part

| System | Engine | Distribution |
| --- | --- | --- |
| Redis | In-memory hash table, snapshots and an append-only log | One leader with replicas, or Redis Cluster with 16,384 hash slots |
| RocksDB | LSM tree | Embedded library on one machine; the engine under many distributed stores |
| Cassandra | LSM tree | Consistent-hash ring, leaderless quorums, gossip |
| DynamoDB | Managed | Hash partitions, three-zone replication, Paxos-based leaders |
| etcd | B-tree (bbolt) with MVCC | One Raft group: small, strongly consistent; Kubernetes' configuration store |
| TiKV / FoundationDB | RocksDB / custom | Ranges replicated with Raft, distributed transactions |

---

← [[Quick Script|Quick Script]] | [[OS and Linux|OS and Linux]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · **Storage Engines** · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · [[General Databases|General Databases]] · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
