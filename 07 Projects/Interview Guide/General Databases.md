---
title: General Databases
created: 2026-12-05
tags:
  - project
  - interview
visibility: public
summary: General database chain: finding rows, B-trees, transactions, scale.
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

# General Databases

For backend or SQL-heavy CVs. Using a database (plans, indexes, transactions, SQL); [[Storage Engines|Section 2]] covers engines and distribution. Story: choose a database (6.0), what they used (6.1), one slow query: why (6.2), the index (6.3), safe writes (6.4), scale (6.5).

### 6.0 Relational or NoSQL
*Entry step for everyone · leads into 6.1*
**Ask:** "Relational vs NoSQL: the difference, and when would you choose each?"
**Open with:** "New service: user accounts and an activity feed. Where does each go, and why?"
**Callback to 2.5** (if [[Storage Engines|Section 2]] got there): "Key-value scales because each op touches one key. What do you give up vs relational?"
**Want to hear:**
- Relational: tables, fixed schema, SQL, joins, constraints, foreign keys
- ACID transactions across many rows; planner answers unplanned questions
- Normalised (each fact once); scales up plus read replicas
- NoSQL is a family: key-value (Redis, DynamoDB), document (MongoDB), wide-column (Cassandra, Bigtable), graph (Neo4j), search (Elasticsearch), time-series
- Most give up joins and some transactions for flexible schema and partitioning by key
- Design data around queries: often denormalised, one table per access pattern; consistency often tunable
- Choose relational by default: related data, changing queries, integrity matters (money, orders)
- Choose NoSQL: known simple access pattern, scale or write rate beyond one machine, or natural model (documents, graphs, time series)

**Follow-ups:**
- "NoSQL has no schema" → "Where does the schema live then?" → in the reading application code (schema-on-read)
- "NoSQL is faster" → "Faster at what? Join orders to customers in a key-value store."

**If stuck:** "A bank's accounts and a website's session cache: which goes where?"
**Bonus (credit only unprompted):**
- "Isn't the line blurring?" → yes: PostgreSQL JSONB; MongoDB and DynamoDB multi-document transactions; Spanner, CockroachDB, YugabyteDB partition like NoSQL with SQL and transactions. Real choice: data model, access pattern, consistency at scale. **then:** "Where does our system sit?" → immutable columnar Parquet files, relational-style metadata DB of which files hold what, KDB (columnar time-series) for queries; each part chosen for its access pattern.

### 6.1 Warm-up
*Leads into 6.2*
**Ask:** "Which databases have you used, and why was that one chosen?"
**Open with:** add "Would you choose it again? What would make you switch?"
**Want to hear:**
- A clear reason: consistency, query shape, scaling → go to 6.2

**Follow-ups:**
- "It was already there" → "Starting again, would you choose it?"

### 6.2 Finding rows
*Leads into 6.3*
**Ask:** "A query got slow. What's the first thing you check?"
**Open with:** add "Your fix has a cost. What is it, and is it worth paying?"
**Want to hear:**
- EXPLAIN: full scans, bad row estimates, stale statistics, nested loop on a large join
- Indexes, but not on every column: slower writes, more space, little gain on low-selectivity columns

**Follow-ups:**
- "EXPLAIN" → "What would you look for in the plan?" → as above
- "Indexes" → "Why not index every column?" → as above

**If stuck:** "Find one row in a billion without reading them all?" (often describe an index unnamed)
**Bonus (credit only unprompted):**
- "Status column, three values. Index it?" → depends on rows matched, not the column
  - B-tree pays a random read per match; past a few percent a seq scan wins and the planner ignores the index (writes still pay)
  - Skewed data: status = 'failed' at 0.1% is very selective
  - Alternatives: partial index on the rare value; composite with selective column first, (customer\_id, status); partition by it; cluster/sort by it; bitmap index on read-mostly warehouse data; BRIN or columnar (few values compress well); precomputed counts if the question is "how many per status"
  - **then:** "How would you check the index is used?" → EXPLAIN (ANALYZE): estimated vs actual rows; seq scan, index scan or bitmap scan

### 6.3 Inside an index
*C-entry · callback to 6.2 · skip to 6.4 if Section 2 reached 2.3*
**Ask:** "What data structure is a typical index, and why that one?"
**Open with:** "Index added; query fast, writes slower. Why, and how do you decide to keep it?"
**Callback to 6.2:** "You said the fix was an index. What is it underneath?"
**Want to hear:**
- B-tree or B+tree: wide nodes match disk pages, few levels, range scans
- Not hash: hashes can't do range queries

**Follow-ups:**
- Right → "Why not a hash index?" → no range queries. If [[Storage Engines|Section 2]] reached 2.3 (LSM vs B-tree), skip to 6.4
- "A binary tree" → "A billion rows, one disk read per level. How many reads?"

**Bonus (credit only unprompted):**
- "Uses an index, still slow, plan shows a table lookup per row. Change?" → covering index, table never visited
  - INDEX (A, B, C) INCLUDE (D): A, B, C are sorted keys at every level, searchable left to right, return rows in order
  - D only in leaves: not searchable or sortable, but selecting D is an index-only scan
  - D as fourth key (A, B, C, D) also covers and can search/sort D, but copies D into every level (fewer keys per page), re-sorts on D change, changes what UNIQUE enforces
  - **then:** "When would you not add it?" → few rows match (lookups cheap anyway) or D large: every included column bloats the index and slows writes. SQL Server and PostgreSQL 11+; InnoDB has no INCLUDE but secondary indexes carry the primary key

### 6.4 Transactions
*Leads into 6.4b*
**Ask:** "Money moves between two accounts and the server crashes halfway. What protects you?"
**Open with:** add "What does that guarantee cost per transaction?"
**Callback to 2.2** (if [[Storage Engines|Section 2]] got there): "You described a WAL for your key-value store. Where does it come in when money moves?"
**Want to hear:**
- A transaction: atomicity, backed by a write-ahead log
- Recovery: log first, then data; replay committed records, discard uncommitted

**Follow-ups:**
- Right → "How does the WAL let you recover?" → as above
- Level C: "Two transactions read then update the same row. What isolation stops a lost update?" → SELECT FOR UPDATE; serializable or repeatable read depending on engine; optimistic version columns

### 6.4b Isolation consistency models and CAP
*Level B–C · bonus · use after 6.4 when they say "ACID" or name a distributed DB (Spanner, Cassandra, DynamoDB)*
Tests whether they know what each loosely-used word promises.
**Open with:** "Two people withdraw from the same account at the same moment. What goes wrong, how do you stop it?" Then: "Now replicated across three data centres. What changes?"

**Anomalies**

| Anomaly | What happens |
| --- | --- |
| Dirty read | You see another transaction's uncommitted write, which may be rolled back |
| Non-repeatable read | You read a row twice and get different values, because someone committed in between |
| Phantom | The same WHERE query run twice returns different rows |
| Lost update | Two transactions read, modify and write the same row; one write overwrites the other |
| Write skew | Two transactions read overlapping data, then write different rows. Each is fine alone; together they break a rule (two doctors both go off call, each seeing the other still on) |
| Stale read | You commit, then someone reading on another server doesn't see it |

| Level | Prevents | Still allows |
| --- | --- | --- |
| Read uncommitted | Almost nothing | Everything below |
| Read committed (PostgreSQL default) | Dirty reads | Non-repeatable reads, phantoms, lost updates, write skew |
| Repeatable read / snapshot isolation | Above, plus non-repeatable reads (and phantoms in snapshot implementations); most detect lost updates | Write skew |
| Serializable | All of the above: same result as some one-at-a-time order | Real-time violations (the order needn't match the clock) |
| Strict serializable (Spanner's "external consistency") | Everything: the one-at-a-time order also matches real time | Nothing |

**Engine notes:**
- Names vary: Oracle SERIALIZABLE is really snapshot isolation; InnoDB default REPEATABLE READ adds gap locks
- PostgreSQL: `BEGIN ISOLATION LEVEL SERIALIZABLE` (or `SET TRANSACTION`, `default_transaction_isolation`); SSI aborts with 40001 on a possible cycle, so **the application must retry**
- Spanner picks transaction type, not level: read-write (locking, strict serializable), read-only strong or stale (lock-free snapshot at a timestamp), partitioned DML (bulk, not atomic as a whole); repeatable-read option added 2025 (preview at time of writing)
- Bigtable: single-row atomicity only

**ACID, BASE, CAP, PACELC**
- **ACID:** atomicity (WAL), consistency (your invariants, partly constraints), isolation (locks or MVCC, at a level), durability (fsync before OK, often replicas)
- **BASE:** basically available, soft state, eventually consistent; always answers, maybe stale; converges once writes stop. Cost: conflicts (LWW loses data; version vectors or CRDTs merge) and app-level anomalies
- **CAP:** in a partition, keep consistency (linearizability) or availability, not both. Real choice CP (minority refuses) or AP (both answer, reconcile). No "CA" for a distributed system
- **PACELC:** if Partition, A or C; Else, Latency or C. Strong consistency costs a majority round trip per write

| System | Partition | Normally | Notes |
| --- | --- | --- | --- |
| PostgreSQL / MySQL, one primary | CP-ish | EC on primary, EL on async replicas | Async failover can lose recent commits |
| Spanner | CP | EC | Strict serializable via Paxos and TrueTime; available in practice because partitions are rare |
| Cassandra, Dynamo-style | AP | EL | Tunable quorums; R+W>N still isn't full linearizability |
| DynamoDB | AP by default | EL by default | Strong reads and transactions opt-in |
| ZooKeeper, etcd | CP | EC | Consensus; for locks, leader election, config |
| Redis with replicas | AP-ish | EL | Async replication can lose acknowledged writes |
| Kafka | Depends | | acks=all, min.insync.replicas=2, no unclean election → CP-like |

**Linearizability vs serializability**

| | Linearizability | Serializability |
| --- | --- | --- |
| About | Single operations on one object | Transactions over many objects |
| Promise | Each operation takes effect at one instant between its start and end, so the order matches real time | The result equals some one-at-a-time order, any order |
| In practice | Once a write returns, every later read anywhere sees it | No staleness promise: a read-only transaction may be ordered in the past |
| Comes from | Distributed systems; the C in CAP | Databases; the strongest I in ACID |

- Example: Alice writes x = 1, gets OK, phones Bob, who reads on another server. Linearizable: Bob sees 1. Serializable only: Bob may see 0 (his read before her write is a valid order). Strict serializable is both
- C++ parallel: seq\_cst = sequential consistency (one agreed order, no real-time rule), the analogue of serializable (callback to 4.5 in [[Concurrency and Hardware]])

**Questions:**
- "C in ACID vs C in CAP?" → ACID: application invariants hold after a transaction; CAP: linearizability, replicas act as one copy. **then:** next question
- "Your database is ACID. Can two transactions still break a rule?" → yes, at read committed or snapshot: lost updates, write skew (on-call). Serializable or SELECT FOR UPDATE prevents. **then:** "What must the app do at SERIALIZABLE it didn't at read committed?" → retry on serialization failure; not everything serializable: more aborts under contention, lower throughput
- Level B: "Linearizable vs serializable?" → one object vs transactions; real-time vs any serial order. **then:** "Serializable DB with read replicas safe for read-after-write?" → no: no staleness promise, lagging replica misses your write
- Level C: "Spanner: externally consistent and highly available. Breaks CAP?" → CP; available in practice as Google's network rarely partitions. External consistency = strict serializable, paid by TrueTime commit-wait (a few ms per write). **then:** "Cassandra with R+W>N: strongly consistent?" → not fully: sloppy quorums, concurrent writes, read-repair timing

**Red flags:**
- "It's ACID so it's safe" without knowing the isolation level
- CA as a choice
- Eventual consistency as "a bit delayed" without saying what a reader can see

### 6.5 Scale
*Callback to 2.5*
**Ask:** "Indexes are perfect and you've already scaled out. Still slow. Now what?"
**Open with:** add "Which would you try first on a 10 TB time-series table, and why?"
**Callback to 2.5** (if [[Storage Engines|Section 2]] got there): "You split your key-value store by key. This table holds 10 TB of trades. How would you split it?", then continue.
**Want to hear:**
- Caching
- Partitioning by the query pattern
- Pre-aggregation
- Read replicas
- Columnar storage with compression

**Follow-ups:**
- Level C: "10 TB of trades queried by date and symbol. Layout?" → partition by date, sort/cluster by symbol and time, columnar.

### 6.6 Quick SQL check
*Level A or B · 30 seconds, spoken · skip in a discussion-only round*
**Ask:** "Table pets with a species column. How do you count each species?"
**Want to hear:**
- SELECT species, COUNT(\*) FROM pets GROUP BY species

**Follow-ups:**
- "Only species with more than 10?" → HAVING

### 6.7 How storage engines look inside
*Level B–C · talk through code*
**Ask:** "Sketch how a database stores data, a few lines of C++ per stage. Talk me through each piece and why." Show each sketch, or have them write the core lines.
**Open with:** add "Which design fits a write-heavy time-series workload, and what would you give up?"

#### Stage 1 Append-only log plus hash index
**Ask:** "Simplest durable store?" (Bitcask)

```cpp
void put(const std::string& k, const std::string& v) {
  index_[k] = log_.size();               // in-memory map: key -> offset of the newest record
  append_u32(k.size()); append_u32(v.size());
  log_ += k; log_ += v;                  // append only: never overwrite
}
Value get(const std::string& k) const {
  auto it = index_.find(k);
  if (it == index_.end()) return std::nullopt;
  uint32_t kl, vl;                       // read the record header, then the value
  std::memcpy(&kl, &log_[it->second], 4); std::memcpy(&vl, &log_[it->second + 4], 4);
  return log_.substr(it->second + 8 + kl, vl);
}
```

**Want to hear:**
- One sequential write per put, one seek per get
- Every key in RAM; no range queries; log grows until segments compacted

**then:** "Rebuild index\_ after restart?" → scan the log (or a hint file). "We also need range queries." → stage 2

#### Stage 2 LSM tree
**Ask:** "Keep keys sorted, keep writes sequential."

```cpp
void write(const std::string& k, Value v) {     // Value = optional<string>; nullopt = tombstone
  // real engines append to the write-ahead log here first
  memtable_[k] = std::move(v);                 // std::map: sorted, in memory
  if (memtable_.size() >= limit_) flush();     // write it out as one immutable sorted run
}
Value get(const std::string& k) const {
  if (auto it = memtable_.find(k); it != memtable_.end()) return it->second;
  for (auto t = runs_.rbegin(); t != runs_.rend(); ++t) {   // newest run first
    if (!t->bloom.may_contain(k)) continue;                 // stage 3: skip runs cheaply
    auto it = std::lower_bound(t->rows.begin(), t->rows.end(), k, KeyLess{});
    if (it != t->rows.end() && it->first == k) return it->second;
  }
  return std::nullopt;
}
void compact() {   // merge all runs: newer values win, tombstones and old versions go
  std::map<std::string, Value> merged;
  for (const auto& t : runs_) for (const auto& [k, v] : t.rows) merged[k] = v;  // oldest first
  // keep only live values, write them as one run
}
```

**Want to hear:**
- get() newest first: newer value or tombstone hides older ones
- Delete is a tombstone: an older run still holds the key
- Compaction rewrites data: write amplification

**then:** "Key doesn't exist. How many runs does get() search?" → all, hence stage 3

#### Stage 3 Bloom filter
**Ask:** "Answer 'definitely not here' without reading the run."

```cpp
void add(const std::string& key) { for (int i = 0; i < k_; ++i) bits_[slot(key, i)] = true; }
bool may_contain(const std::string& key) const {      // false means definitely absent
  for (int i = 0; i < k_; ++i) if (!bits_[slot(key, i)]) return false;
  return true;                                         // true means probably present
}
size_t slot(const std::string& key, int i) const {    // k positions from two hashes
  size_t h1 = std::hash<std::string>{}(key), h2 = (h1 >> 17) | 1;
  return (h1 + i * h2) % bits_.size();
}
```

**Want to hear:**
- No false negatives, some false positives
- ~10 bits per key, 7 hashes → ~1% false positives
- Can't delete (bits shared)

**then:** "Why can't it help a range query?" → hashes whole keys; per-file min/max keys do that

#### Stage 4 B-tree
**Ask:** "Read-optimised design: sorted pages updated in place."

```cpp
struct Node {                                   // a real node is one disk page
  std::vector<int> keys;                        // sorted, between T-1 and 2T-1 of them
  std::vector<std::unique_ptr<Node>> kids;      // empty for a leaf, else keys.size() + 1
};
bool contains(int key) const {
  for (const Node* n = root_.get(); n; ) {
    auto i = std::lower_bound(n->keys.begin(), n->keys.end(), key) - n->keys.begin();
    if (i < n->keys.size() && n->keys[i] == key) return true;
    n = n->kids.empty() ? nullptr : n->kids[i].get();   // one page read per level
  }
  return false;
}
// Insert: walk down; split any full child on the way (its middle key moves up into the
// parent, the rest becomes two half-full nodes). A full root splits and the tree grows
// a level at the top, so every leaf stays at the same depth.
```

**Want to hear:**
- Wide nodes: one page, hundreds of keys, a billion keys ≈ four levels
- Splits keep the tree balanced
- In-place update risks a torn page on crash, hence the WAL (2.3)

**then:** "Write-heavy log vs read-heavy catalogue?" → LSM, B-tree: the 2.3 trade-off with code behind it

#### Stage 5 Rows vs columns
**Ask:** "Average the price over a billion trades."

```cpp
struct TradeRow { int64_t ts; double price; int32_t qty; char symbol[8]; };  // 32 bytes
double AvgRows(const std::vector<TradeRow>& t) { double s = 0; for (auto& r : t) s += r.price; return s / t.size(); }

struct TradeColumns { std::vector<int64_t> ts; std::vector<double> price; std::vector<int32_t> qty; };
double AvgCols(const TradeColumns& t) { double s = 0; for (double p : t.price) s += p; return s / t.price.size(); }
```

**Want to hear:**
- Rows read 32 bytes per trade to use 8
- Columns: only prices, contiguous, a quarter of the data, full cache lines, SIMD, compress well
- Cost: insert/update of one row touches every column

**then:** "Which do OLTP and analytics use?" → row stores (PostgreSQL, MySQL) for single-row transactions; column stores (ClickHouse, KDB, Parquet) for few-column scans

### 6.8 Deep pagination
*New · alternate, level A–B*
**Ask:** "A UI pages through results with LIMIT 50 OFFSET n. Page 10,000 is very slow. Why, and what instead?"
**Open with:** "Users scroll far down a feed and it gets slower. What would you change?"
**Want to hear:**
- OFFSET still reads and throws away every skipped row
- Keyset pagination: WHERE (ts, id) > (last\_ts, last\_id) ORDER BY ts, id LIMIT 50
- Needs an index on the sort key; tie-breaker column for uniqueness
- Also stable when rows are inserted mid-scroll; cost: no "jump to page N"

**If stuck:** "To return rows 500,000 to 500,050, what does the database have to do first?"

### 6.9 Changing a big table live
*New · alternate, level B–C*
**Ask:** "Add a NOT NULL column to a 2-billion-row table without downtime."
**Open with:** "A schema change has to ship while the table serves traffic. How do you roll it out?"
**Want to hear:**
- Risk: a full table rewrite or a long lock blocks writes
- Add it nullable (or with a constant default: no rewrite in PostgreSQL 11+), backfill in batches, then add the constraint
- Expand and contract: new code writes both, migrate, then drop the old
- Online tools copy and swap tables (gh-ost, pt-online-schema-change)
- Watch replication lag and lock waits during the backfill

**If stuck:** "What does the database do to existing rows when the column appears?"

## Model answer for 6.7 pages and on disk

**Probe for any stage:** "Where does this live on disk, and what must be in memory for a lookup to cost one disk read?"

**Pages underneath everything**
- SSD and page cache work in 4 KB pages
- DB page sizes: PostgreSQL 8 KB, InnoDB 16 KB, SQLite and LMDB 4 KB, RocksDB ~4 KB blocks in larger files
- One read brings a whole page: put related keys together

**1. Log plus hash index (Bitcask)**

```
data dir/
  000001.data   [crc|ts|klen|vlen|key|value][crc|ts|klen|vlen|key|value]...   (closed, immutable)
  000002.data   ...
  000003.data   ... the only file being appended to
  000002.hint   [key|offset|...]...   one per closed segment: rebuild the index without reading values
```

- Records back to back, CRC each: half-written last record detected after crash
- Index only in RAM, rebuilt from hint files
- Compaction merges old segments, keeps latest record per key

**2. LSM tree (RocksDB, LevelDB)**

```
db/
  000123.log        WAL: [crc|len|type|batch of puts and deletes]...  replayed on restart
  MANIFEST-000045   which SSTable files exist at which level (a log of add/remove edits)
  CURRENT           names the live MANIFEST
  L0: 000130.sst 000131.sst      may overlap: freshly flushed memtables
  L1: 000101.sst 000102.sst ...  non-overlapping key ranges, about 10x larger per level

one SSTable file:
  [data block ~4 KB][data block]...[filter block (Bloom)][index block][meta index][footer]
   sorted k/v,                                             last key of   fixed size: says
   shared prefixes,                                        each block -> where the index
   optionally compressed                                   its offset    and filter are
```

- Keys prefix-compressed, restart points every 16 keys for binary search
- Lookup: footer → index → Bloom filter → one data block
- Index and filter blocks stay in block cache: at most one disk read per file
- Files never modified: compaction writes new files, records in MANIFEST, deletes old; simple crash recovery

**3. Bloom filter**
- Filter block inside each SSTable, not a separate file: ~10 bits per key plus hash count
- Loaded with the index block; small memory saves reads for absent keys

**4. B-tree (PostgreSQL indexes, InnoDB, SQLite)**

```
file:  [page 0: header/meta][page 1][page 2][page 3]...      page N is at offset N x page size

internal page:  [header][key1|child page#][key2|child page#]...   separator keys and child pointers
leaf page:      [header][key|value or row pointer]...[right-sibling page#]   (B+tree: leaves linked)

inside one page (slotted page):
  [header: LSN, count, free][slot array -> -> ->]  ...free space...  [<- <- <- cells written from the end]
```

- Slot array in key order; cells stay put: insert = cell at end of free space + one slot
- Full page splits: half cells move, separator goes to parent
- Linked leaves let range scans walk sideways
- Header LSN = last WAL record that changed the page; recovery replays only newer
- Torn pages: full-page images (PostgreSQL) or doublewrite buffer (InnoDB)
- Own buffer pool, or mmap (LMDB); upper levels in memory, so usually one read for the leaf
- InnoDB: table is a B+tree clustered on primary key, rows in leaves; secondaries store the PK
- PostgreSQL: rows in a separate heap; index leaves point to (page, slot)

**5. Columnar (Parquet)**

```
file.parquet
  row group 1 (e.g. ~128 MB of rows)
    column chunk ts:     [dictionary page][data page][data page]...
    column chunk price:  [data page][data page]...
    column chunk symbol: [dictionary page][data page]...
  row group 2 ...
  footer: schema; for every row group and column: offset, size, encoding, min/max/null count
  [footer length][magic "PAR1"]
```

- Pages (~1 MB default) are the encoding/compression unit
- Dictionary for repeats (symbols), RLE and bit-packing, delta for timestamps, then Zstd or Snappy
- Reader: footer first (last bytes), skip row groups by min/max, read only needed column chunks and pages
- A metadata database is the cross-file footer: which file and row group hold which symbol and time range

**6. Underneath all of them: the filesystem (ext4)**

```
inode table:  inode 1234 -> [mode, owner, size, timestamps, link count, extents: logical blocks 0..255 -> disk blocks 98304..]
directory:    "000131.sst" -> inode 1234     (a directory is a file of name -> inode-number entries)
data blocks:  4 KB blocks, found through the inode's extents
journal:      metadata changes (optionally data) written first, for crash consistency
```

- On disk: inodes (256 bytes default on ext4), directories, data blocks, journal
- In memory only: page cache (by inode and offset), dentry and inode caches, fds and open file descriptions; gone when process or machine stops
- Hence creating a file needs fsync of the file and its directory

| Design | Unit of I/O | Changed in place? | What stays in memory |
| --- | --- | --- | --- |
| Log plus hash index | Appended records | No | The whole key index |
| LSM tree | \~4 KB blocks in immutable files | No | Memtable, index and filter blocks, block cache |
| B-tree | 4–16 KB pages | Yes, protected by the WAL | Upper levels, buffer pool |
| Columnar | \~1 MB pages in row groups | No: files are written once | Footer metadata |

**Bridges out:**
- Time-series stretch at the end of [[Storage Engines|Section 2]]: "How would a time-series database change these choices?"
- Coding: "Let's build a tiny table and query it." → QueryTable

---

← [[C++ Memory and Language|C++ Memory and Language]] | [[Python and Rust|Python and Rust]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · **General Databases** · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
