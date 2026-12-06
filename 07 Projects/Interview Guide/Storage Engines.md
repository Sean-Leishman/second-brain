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

This chain tests what the candidate knows about how databases store, protect and spread data. It's theory, not design: the tech screen never asks them to design a system, and it needs no time-series experience. Time-series questions come only at the end, as a stretch for strong candidates. [[General Databases|Section 6]] covers using a database (query plans, indexes, SQL), so the two don't overlap. The story: one machine first (2.1–2.4: a log, then an LSM tree, then making it durable), then many machines (2.5–2.6: splitting and copying the data), then transactions across them (2.7). Each step starts from the store the candidate just built.

**2.1. The simplest store.** "You need a key-value store on one machine. What's the simplest thing that works?"

- **Right (append every write to a log file, and keep an in-memory hash map from key to file offset) →** "Why append instead of updating in place?" Listen for: sequential writes are much faster than random ones, and a crash can't leave a half-overwritten record. Go to 2.2.
- **"A hash map in memory" →** "The process restarts. Where's the data?"
- **They name a product (Redis, RocksDB) →** "What does it do underneath?"

**2.2. From a log to an LSM tree.** "The log grows forever, and now you also need range queries. What do you change?"

- **Right (split the log into segments and compact them, dropping overwritten keys; keep recent writes in a sorted in-memory table, the memtable, and flush it as a sorted file, an SSTable. That's an LSM tree) →** "The machine crashes before the memtable is flushed. What's lost?"
  - **Right (nothing, if every write first goes to a write-ahead log that's replayed on restart) →** go to 2.3.
  - **Stuck →** "What could you write cheaply to disk first, so you can rebuild memory after a crash?"
- **Stuck on range queries →** "The hash map finds one key. How would you find every key between A and F?" (keep the data sorted)
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "How do you delete a key in an append-only store?"
    - **Answer:** you can't remove it in place, so you append a tombstone, a record that says "this key is deleted". A read that meets the tombstone first returns "not found". Compaction later drops the old values and the tombstone, but it may drop the tombstone only when it's merging the oldest file that could still hold the key. Drop it earlier and the old value comes back to life.
    - **Leads to:** "After lots of deletes, range scans got slow. Why?" → a scan has to step over every tombstone until compaction removes them.
  - **Ask:** "Size-tiered or levelled compaction?"
    - **Answer:** size-tiered waits for several files of similar size and merges them into one bigger file. Each byte is rewritten about once per tier, so write amplification is low, but several files overlap at any time, so a read may check many of them, and a big merge temporarily needs as much free space as its inputs. Levelled keeps each level as one sorted run, split into small files with non-overlapping key ranges, each level about 10 times bigger than the one above. A read checks at most one file per level and the space overhead is about 10%, but data is rewritten roughly 10 times for every level it moves down.
    - **Leads to:** "Which would you pick for a write-heavy log that's rarely read, and which for a read-heavy store?" → size-tiered for the first, levelled for the second (RocksDB defaults to levelled).

**2.3. LSM tree vs B-tree. (C-entry)** "Most relational databases use B-trees. RocksDB and Cassandra use LSM trees. What's the trade-off?"

- **Right →** a B-tree updates fixed-size pages in place, so reads are predictable (a few page reads) but each write is a random page rewrite. An LSM tree turns writes into sequential appends and pays later: a read may check several files (read amplification), and compaction rewrites the same data many times (write amplification). LSM trees suit write-heavy loads; B-trees suit read-heavy loads. Follow-up: "How does an LSM read avoid opening every file?" Listen for: a Bloom filter per file, plus the min and max key of each file.
- **They treat "LSM vs WAL" as the choice →** "Does a B-tree need a log too?" Listen for: yes. Both designs use a WAL. A B-tree needs one because a crash can tear a page write halfway through. The WAL is part of each design, not an alternative to either.
- **Stuck →** "Which one writes to disk sequentially, and what does it pay for that later?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Is there a structure that's best at reads, writes and memory all at once?"
    - **Answer:** no. The RUM conjecture: of read overhead, update overhead and memory (space) overhead, lowering two raises the third. A B-tree reads cheaply but pays random page writes and keeps pages partly empty. An LSM tree writes cheaply but pays on reads and in temporary space. A hash index has fast point reads and writes but needs memory for every key and can't do ranges. A Bloom filter spends memory to save reads.
    - **Leads to:** "How big must a Bloom filter be for a 1% false-positive rate?" → about 10 bits per key, with about 7 hash functions.
  - **Ask:** "Can a B-tree avoid updating pages in place?"
    - **Answer:** yes, a copy-on-write B-tree (LMDB, Btrfs). A change writes new copies of the leaf and every page on its path to the root, then switches the root pointer with one small atomic write. A crash before the switch leaves the old tree intact, and after it the new tree is complete, so pages can't be torn and no WAL is needed. Readers holding the old root keep a consistent snapshot for free. The costs: every write rewrites about log n pages, old pages must be reclaimed, and writers are usually serialised (LMDB allows one writer at a time).
    - **Leads to:** "How does that relate to MVCC?" → it's MVCC at page level: old versions live until no reader needs them.
  - **Ask:** "Why does write amplification matter more on SSDs?"
    - **Answer:** flash can't overwrite a page; it must erase a whole block (megabytes) first, and each cell survives only a limited number of erase cycles (a few thousand on consumer TLC drives). The SSD's own garbage collection already multiplies writes, and an LSM tree that rewrites data 10–30 times multiplies that again. The drive wears out sooner, and compaction uses bandwidth that new writes need, which shows up as write stalls.
    - **Leads to:** "How would you cut write amplification in an LSM tree?" → size-tiered or hybrid compaction, bigger memtables, or storing large values outside the tree so compaction moves only keys (WiscKey, RocksDB BlobDB).

**2.4. Durability.** "write() returned. Is the data on disk?"

**Callback to 2.2:** "You said every write goes to the write-ahead log first. The write() to the log returned. Is the data on disk?"

- **Right (no, it's in the page cache until fsync forces it out) →** "fsync takes about a millisecond. How do you get 100,000 durable writes a second?" Listen for: group commit, one fsync per batch of writes, trading a little latency for throughput.
- **"Yes" →** "The power goes off a millisecond later. What survives?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "You create a file, write it and fsync it. The power goes off. Is the file there?"
    - **Answer:** not necessarily. fsync made the file's data and inode durable, but its name lives in the directory, which is a separate inode. Until the directory is fsynced too, the entry can be lost and the file orphaned. To replace a file atomically: write a temporary file, fsync it, rename() it over the old name (atomic, so readers see the old or the new file, never half of one), then fsync the directory so the rename survives.
    - **Leads to:** "Why not just overwrite the old file in place?" → a crash halfway leaves a mix of old and new bytes.
  - **Ask:** "What does O\_DIRECT do?"
    - **Answer:** reads and writes go straight between your buffer and the device by DMA, skipping the page cache. Buffers, offsets and sizes must be aligned to the device's block size (usually 512 bytes or 4 KB). Databases such as InnoDB and ScyllaDB use it because they keep their own cache and don't want every page cached twice. It doesn't make writes durable: the drive's own cache can still hold them, so you still need fsync or fdatasync.
    - **Leads to:** "When is the page cache the better choice?" → for most programs: the kernel does read-ahead and write-back for you, and the cache survives a process restart.
  - **Ask:** "fsync returned success. Can the data still be lost?"
    - **Answer:** yes, if the drive's volatile write cache acknowledges the flush without honouring it. Some consumer drives, some virtual disks and RAID controllers without a battery do this. Server SSDs have power-loss protection: capacitors that hold enough charge to write the cache out when power fails.
    - **Leads to:** "How would you check a drive?" → cut the power while a test program writes and fsyncs in a loop, then compare what survived with what was acknowledged.
  - **Ask:** "fsync fails with EIO. Can you just retry it?"
    - **Answer:** no. On Linux, after a write-back error the kernel may mark the failed pages clean or drop them, and reports the error once. A second fsync then succeeds because nothing is dirty any more, though the data never reached the disk. PostgreSQL assumed a retry was safe until 2018 ("fsyncgate"); now an fsync failure makes it crash and replay its WAL.
    - **Leads to:** "What does that mean for your own code?" → treat an fsync failure as losing that data: stop and recover from a log, never retry and carry on.

**2.5. Why key-value stores scale.** "Why is a key-value store easier to spread over 100 machines than a relational database?"

**Callback to 2.1–2.4:** "Your store is durable now, but the data no longer fits on one machine. Why is a key-value store easier to spread over 100 machines than a relational database?"

- **Right (each operation touches one key, with no joins and no transactions across keys, so the data splits cleanly by key and each machine works alone) →** "Do you split by a hash of the key, or by key range?"
  - **Right (hashing spreads load evenly but loses range scans; ranges keep scans cheap but risk hot spots, for example timestamp keys all landing in the newest range) →** "You add a machine. How much data moves?" Listen for: with hash mod N, almost all of it; with consistent hashing or many fixed partitions, only about 1/N.
  - **Stuck →** "Keys are user IDs. How do you decide which machine holds user 42?"
- **"They're just faster" →** "What does a join across two machines have to do?"
- **Level C:** "One key gets 30% of all traffic. Now what?" Listen for: split the key (add a suffix and fan out reads), cache it, or add read replicas for it.

**2.6. Replication and consistency.** "Each partition now has three copies. A client writes, reads straight away, and doesn't see its own write. Why?"

- **Right (the read went to a follower that hasn't received the write yet: asynchronous replication lag) →** "How do you fix it?" Listen for: read your own recent writes from the leader, or remember the write's version and only read from a copy that has it. Then: "Leaderless systems such as Cassandra have no leader. How do they decide a write succeeded?"
  - **Right (quorums: N copies, a write waits for W acknowledgements and a read asks R copies; if R + W > N, every read overlaps the latest write) →** "The network splits the copies into two groups. What does each side do?" Listen for: CAP. Either keep answering and risk stale or conflicting data, or refuse writes on the minority side. **Bonus:** credit only if unprompted. To probe, ask:
    - **Ask:** "With no network partition, is there still a trade-off?"
      - **Answer:** yes. PACELC: if there's a Partition, choose Availability or Consistency; Else, choose Latency or Consistency. Even on a healthy network, a strongly consistent write has to wait for a quorum or for synchronous replicas, often in another data centre, so it's slower. Cassandra and DynamoDB default to fast, eventually consistent reads; Spanner chooses consistency and pays the latency.
      - **Leads to:** "Where does a store you've used sit on that scale?"
    - **Ask:** "Two clients write the same key on different replicas at the same moment. Who wins?"
      - **Answer:** with last-write-wins, the write with the later timestamp wins and the other is silently thrown away. Clocks on different machines drift by milliseconds or more, so the write that really came second can lose. Vector clocks keep one counter per replica, so the store can tell "B happened after A" from "A and B were concurrent". Concurrent writes are both kept, and the application or a CRDT merges them (the shopping cart in Amazon's Dynamo paper).
      - **Leads to:** "When is last-write-wins good enough?" → when values are never updated, or losing an overwrite doesn't matter, as in a cache.
    - **Ask:** "The leader dies. How is a new one chosen safely?"
      - **Answer:** in Raft, a follower that stops hearing heartbeats waits a random timeout, becomes a candidate, increments the term number and asks for votes. Each node votes once per term, and only for a candidate whose log is at least as up to date as its own, so the winner, holding a majority, already has every committed entry. The term number fences off the old leader: if it comes back, the first message with a higher term makes it step down. Random timeouts make split votes rare.
      - **Leads to:** "Why do clusters have 3 or 5 nodes, not 4?" → a majority of 4 is 3, so 4 nodes survive only one failure, the same as 3, at higher cost.
  - **Stuck →** "Three copies. A write reaches two of them, and a read asks two. Must they overlap?"
- **Stuck →** "Which copy did the read go to, and has it heard about the write yet?"

**2.7. Transactions and MVCC. (level C)** "Readers and writers hit the same rows all day. How does a database stop readers blocking writers?"

**Callback to 2.2:** "Your LSM tree never overwrites a value in place: old versions sit in older files until compaction. How could a database use that to stop readers blocking writers?" That's MVCC, reached from their own design.

- **Right (MVCC: a write creates a new version of the row, and each transaction reads a snapshot as of when it started; old versions are cleaned up later) →** "What anomaly does snapshot isolation still allow?" Listen for: write skew. Two transactions each check a condition, then update different rows, and together they break it (two on-call doctors both go off call at once).
  - **Then:** "The two rows are on different machines. How do you commit both atomically?" Listen for: two-phase commit, and why it's expensive: two round trips, locks held throughout, and participants stuck if the coordinator dies after the prepare phase. Alternatives: choose partition keys so most transactions stay on one partition, sagas with compensating actions, or replicating each participant with consensus so a failure doesn't block (Spanner).
- **"Locks" →** "A report reads every row for ten minutes. What happens to writers meanwhile?"
- **Stuck →** "What if a write kept the old value instead of overwriting it?"

**Stretch: time-series (strong candidates only, 2–3 minutes).** Use one or two of these if they finish the chain. They're knowledge questions, not design.

- "The data is time-ordered and almost all appends. LSM tree or B-tree?" Listen for: an LSM tree, or plain sorted immutable files, because writes arrive roughly in key order and old data is never updated.
- "Queries want two columns out of twenty. Row or column layout?" Listen for: columnar, because it reads only the columns needed and similar values compress well. Then: "Why does a column of timestamps compress so well?" (delta encoding, and delta-of-delta is often 0. **Bonus:** credit only if unprompted; the probe questions are below.)
  - **Ask:** "Besides deltas, what else shrinks a time-series column?"
    - **Answer:** Gorilla (Facebook, 2015) XORs each float with the previous value. Consecutive values usually share the sign, exponent and leading digits, so the XOR is mostly zero bits; it's stored as a count of leading and trailing zeros plus the few bits in between, about 1.4 bytes per point in their data. Varints store a small integer in as few 7-bit groups as it needs, so a delta of 3 takes one byte instead of eight; zigzag encoding first maps small negative deltas to small positive numbers. Run-length encoding stores a repeated value once with a count, ideal for symbols or flags that rarely change. A general compressor (Zstd, Snappy) usually runs on top.
    - **Leads to:** "Why does sorting by symbol and time before writing help?" → similar values end up next to each other, so deltas and runs get much smaller.
- "There are 100,000 files and a query wants one hour. How do you avoid opening them all?" Listen for: an index of min and max time per file (a metadata database), and min/max statistics per row group inside each Parquet file.
- "How do you combine many small sorted files into one?" That's a k-way merge, and the bridge to coding.

**Bridges out:** to coding, "Let's write the merge that compaction uses" (the k-way merge). To concurrency, "Many threads write into the memtable. What breaks?" To OS, "You said the page cache. What is it?" To C++, "How would you hold the memtable in memory?"

## Model answer: how key-value databases work

This is the full picture behind 2.1–2.7, for interviewers. Most key-value stores are built from the same layers.

**1. The interface.** get, put and delete, plus scan(start, end) for stores that keep keys sorted, and sometimes batches or transactions. Keys and values are plain bytes. That small interface is what makes them fast and easy to spread across machines.

**2. The storage engine on one machine**

| Design | How it works | Examples |
| --- | --- | --- |
| Log plus hash index | Append every write to a log; an in-memory hash map from key to file offset; compact old segments | Bitcask (Riak) |
| LSM tree | Write to a WAL and a sorted in-memory table (memtable); flush it as an immutable sorted file (SSTable); merge files in the background (compaction) | RocksDB, LevelDB, Cassandra, ScyllaDB |
| B-tree | Sorted fixed-size pages updated in place, with a WAL, or copy-on-write pages, for crash safety | LMDB, BoltDB, WiredTiger |
| In memory | A hash table in RAM, with optional snapshots and an append-only log | Redis, Memcached (no persistence) |

The LSM write path: append to the WAL (fsync per batch), insert into the memtable, flush full memtables as level-0 files, and let compaction merge them down the levels, dropping overwritten values and deletion markers. The read path: memtable first, then files from newest to oldest, skipping files with a Bloom filter per file and finding the block with each file's index; the block cache and the OS page cache keep hot blocks in memory. Deletes write a tombstone that compaction removes later.

**3. Many machines**

- **Partitioning.** By hash of the key (consistent hashing: Cassandra, DynamoDB, Riak) spreads load evenly but loses range scans across partitions. By key range (TiKV, HBase, Bigtable, CockroachDB) keeps scans cheap, and ranges are split when they grow hot or big.
- **Replication**, usually 3 copies. Leader-based with consensus (Raft in etcd, TiKV, CockroachDB): writes go to the leader and commit once a majority has them. Leaderless (Cassandra, Riak, the Dynamo design): write to any replica and wait for W acknowledgements, read from R replicas, with R + W > N for overlap; disagreements are repaired on read and in the background (Merkle trees), and concurrent writes are resolved by last-write-wins or vector clocks.
- **Membership.** Gossip, or a coordinator such as ZooKeeper, etcd or TiKV's placement driver.

**4. Consistency and transactions.** Single-key operations are atomic almost everywhere, often with compare-and-set. Multi-key transactions vary: Redis MULTI/EXEC on one node; full serialisable transactions across shards in FoundationDB and TiKV (two-phase commit with timestamps and MVCC); single-partition lightweight transactions in Cassandra (Paxos); limited multi-item transactions in DynamoDB. MVCC fits LSM trees naturally, because they never overwrite in place.

**5. Why they scale better than a relational database.** Each operation touches one key, with no joins or queries across tables, so data splits cleanly by key and each machine answers on its own. Distributed SQL databases (Spanner, CockroachDB, Vitess) exist, but joins and transactions across partitions are what make them hard.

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
