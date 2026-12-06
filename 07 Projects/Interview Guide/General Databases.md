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

This chain is for backend or SQL-heavy CVs. [[Storage Engines|Section 2]] already covers storage engines and distributed data, so this chain stays on using a database: query plans, indexes, transactions and SQL. The story starts with which kind of database to choose (6.0) and what they have used (6.1), then follows one slow query: find out why (6.2), what the index underneath is (6.3), keep its writes safe (6.4), then scale it (6.5).

**6.0 (entry step for everyone). Relational or NoSQL.** "What's the difference between a relational database and a NoSQL database, and when would you choose each?"

**Callback to 2.5:** if [[Storage Engines|Section 2]] got there, open with: "You said a key-value store scales because each operation touches one key. What do you give up compared with a relational database?"

- **Right →** a relational database stores rows in tables with a fixed schema, queried with SQL: it joins tables, enforces constraints and foreign keys, offers ACID transactions across many rows, and has a query planner that answers questions you didn't plan for. Data is normalised (each fact stored once). It traditionally scales up, plus read replicas. NoSQL is a family: key-value (Redis, DynamoDB), document (MongoDB), wide-column (Cassandra, Bigtable), graph (Neo4j), search (Elasticsearch), and time-series stores. Most give up joins and some transactions in exchange for a flexible schema and partitioning by key across many machines, so you design your data around the queries you'll run (often denormalised, one table per access pattern), and consistency is often tunable. Then: "So when would you choose which?" Listen for: relational by default, when data is related, queries will change, or integrity matters (money, orders); NoSQL when the access pattern is known and simple and the scale or write rate is beyond one machine, or the data fits a model naturally (documents, graphs, time series).
- **"NoSQL has no schema" →** "If the database doesn't enforce one, where does the schema live?" (in the application code that reads the data: schema-on-read)
- **"NoSQL is faster" →** "Faster at what? Write me a query that joins orders to customers in a key-value store."
- **Stuck →** "A bank's accounts and a website's session cache: which would you put where, and why?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "Isn't the line blurring?"
    - **Answer:** yes. PostgreSQL stores and indexes JSON documents (JSONB), MongoDB and DynamoDB have multi-document transactions, and distributed SQL databases (Spanner, CockroachDB, YugabyteDB) partition and replicate like NoSQL while keeping SQL and transactions. The real choice is the data model and access pattern, and how much consistency you need at what scale.
    - **Leads to:** "Where would a market-data store sit?" → typically immutable columnar files (Parquet), a relational metadata database saying which files hold what, and a column-oriented time-series database for querying. Each part is chosen for its access pattern.

**6.1. Warm-up.** "Which databases have you used, and why was that one chosen?"

- **A clear reason (consistency, query shape, scaling) →** go to 6.2.
- **"It was already there" →** "If you were starting again, would you choose it?"

**6.2. Finding rows.** "A query got slow. What's the first thing you check?"

- **"EXPLAIN" →** "What would you look for in the plan?" Listen for: full scans, bad row estimates, stale statistics, a nested loop on a large join.
- **"Indexes" →** "Why not index every column?" Listen for: slower writes, more space, and little gain on low-selectivity columns.
- **Stuck →** "How would you find one row in a billion without reading them all?" They'll often describe an index without the name.
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "A status column has three values. Would you index it?"
    - **Answer:** it depends on how many rows the query matches, not on the column. A B-tree index pays a random read per matching row, so once a query matches more than a few percent of the table a sequential scan is cheaper, and the planner ignores the index (while every write still pays for it). But if the data is skewed, status = 'failed' may match 0.1% of rows and be very selective. Alternatives: a partial (filtered) index on just the rare value; a combined index with a selective column first, (customer\_id, status); partitioning by the column; sorting or clustering the table by it so matches are contiguous; a bitmap index on read-mostly warehouse data; block min/max indexes (PostgreSQL BRIN) or columnar storage, where few distinct values compress very well; or precomputed counts if the real question is "how many in each status?"
    - **Leads to:** "How would you check whether the index is used?" → EXPLAIN (ANALYZE): look at the estimated against the actual row counts, and whether it chose a sequential scan, an index scan or a bitmap scan.

**6.3. Inside an index. (C-entry)** "What data structure is a typical index, and why that one?"

**Callback to 6.2:** "You said the fix was an index. What is that index underneath?"

- **Right (a B-tree or B+tree: wide nodes match disk pages, few levels, supports range scans) →** "Why not a hash index?" Listen for: hashes can't do range queries. If [[Storage Engines|Section 2]] already reached step 2.3 (LSM tree vs B-tree), skip to 6.4.
- **"A binary tree" →** "A billion rows, one disk read per level. How many reads is that?"
- **Bonus:** credit only if unprompted. To probe, ask:
  - **Ask:** "This query uses an index but is still slow, and the plan shows a table lookup for every row. What would you change?"
    - **Answer:** make the index cover the query, so the table is never visited. INDEX (A, B, C) INCLUDE (D): A, B and C are key columns, kept in sorted order at every level of the tree, so the index can search on them (left to right) and return rows in that order. D is stored only in the leaf entries: the index can't search or sort on it, but a query that only selects D gets it straight from the index (an index-only scan). Making D a fourth key, (A, B, C, D), also covers the query and can search and sort on D, but it copies D into every level of the tree (fewer keys per page), re-sorts the entry when D changes, and changes what a UNIQUE index enforces.
    - **Leads to:** "When would you not add it?" → when few rows match (the lookups are cheap anyway) or D is large, since every included column makes the index bigger and every write slower. Supported in SQL Server and PostgreSQL 11+; MySQL's InnoDB has no INCLUDE, but every secondary index already carries the primary key.

**6.4. Transactions.** "Money moves between two accounts and the server crashes halfway. What protects you?"

**Callback to 2.2:** if [[Storage Engines|Section 2]] got there, open with "You described a write-ahead log for your key-value store. Where does it come in when money moves between two accounts?"

- **Right (a transaction, so atomicity, backed by a write-ahead log) →** "How does the WAL let you recover?" Listen for: log first, then data, replay committed records on restart, discard uncommitted ones.
- **Level C:** "Two transactions read and then update the same row. What isolation level stops a lost update?" Listen for: SELECT FOR UPDATE, or serializable or repeatable read depending on the engine, or optimistic version columns.

**6.5. Scale.** "Indexes are perfect and you've already scaled out. It's still slow. Now what?"

**Callback to 2.5:** if [[Storage Engines|Section 2]] got there, open with "You split your key-value store across machines by key. This table holds 10 TB of trades. How would you split it?", then carry on with 6.5.

- **Listen for:** caching, partitioning by the query pattern, pre-aggregation, read replicas, and columnar storage with compression.
- **Level C:** "Your table is 10 TB of trades queried by date and symbol. How do you lay it out?" Listen for: partition by date, sort or cluster by symbol and time, and a columnar format. That's our own design.

**6.6. Quick SQL check (level A or B, 30 seconds, spoken).** "Table pets with a species column. How do you count each species?" Answer: SELECT species, COUNT(\*) FROM pets GROUP BY species. Follow-up: "Only species with more than 10?" (HAVING)

**6.7 (level B–C, talk through code). How storage engines look inside.** "Let's sketch how a database stores data, in a few lines of C++ per stage. You don't need to write it all: talk me through what each piece does and why." Show each sketch, or ask them to write the core lines. Full tested versions: candidates/engines.cpp.

**Stage 1: append-only log plus hash index (Bitcask).** "Simplest durable store?"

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

- **Listen for:** one sequential write per put, one seek per get; but every key must fit in RAM, there are no range queries, and the log grows forever until old segments are compacted.
- **Leads to:** "How do you rebuild index\_ after a restart?" → scan the log from the start (or save a hint file with the index). Then: "We also need range queries." → stage 2.

**Stage 2: LSM tree.** "Keep keys sorted, and keep writes sequential."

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

- **Listen for:** why get() searches newest first (a newer value or tombstone hides older ones); why a delete must be a tombstone rather than a removal (an older run still holds the key); and what compaction costs (rewriting data: write amplification).
- **Leads to:** "A key doesn't exist. How many runs does get() search?" → all of them, which is why stage 3 exists.

**Stage 3: Bloom filter.** "Answer 'definitely not here' without reading the run."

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

- **Listen for:** no false negatives, some false positives; about 10 bits per key with 7 hashes gives about 1% false positives; you can't delete from it (bits are shared).
- **Leads to:** "Why can't the filter help a range query?" → it hashes whole keys, so it says nothing about which keys lie between A and F; per-file min and max keys do that instead.

**Stage 4: B-tree.** "Now the read-optimised design: sorted pages updated in place."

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

- **Listen for:** why nodes are wide (one page per node, hundreds of keys, so a billion keys is about four levels); why splits keep the tree balanced; and what an in-place update risks (a torn page on a crash, hence the WAL from 2.3).
- **Leads to:** "Which would you pick for a write-heavy log, and which for a read-heavy catalogue?" → LSM for the first, B-tree for the second: the trade-off from 2.3, now with code behind it.

**Stage 5: rows vs columns.** "Average the price over a billion trades."

```cpp
struct TradeRow { int64_t ts; double price; int32_t qty; char symbol[8]; };  // 32 bytes
double AvgRows(const std::vector<TradeRow>& t) { double s = 0; for (auto& r : t) s += r.price; return s / t.size(); }

struct TradeColumns { std::vector<int64_t> ts; std::vector<double> price; std::vector<int32_t> qty; };
double AvgCols(const TradeColumns& t) { double s = 0; for (double p : t.price) s += p; return s / t.price.size(); }
```

- **Listen for:** the row version reads 32 bytes per trade to use 8; the column version reads only the prices, contiguously, so it moves a quarter of the data, uses every byte of each cache line, vectorises with SIMD, and compresses well (similar values sit together). The cost: inserting or updating one whole row touches every column.
- **Leads to:** "Which do OLTP and analytics databases use?" → row stores (PostgreSQL, MySQL) for transactions on single rows; column stores (ClickHouse, KDB, Parquet files) for scans over a few columns.

## Model answer for 6.7: what each design looks like in pages and on disk

**Probe for any stage:** "Where does this live on disk, and what has to be in memory for a lookup to cost one disk read?"

**Pages are the shared foundation.** SSDs read and write in 4 KB pages and the OS page cache holds 4 KB pages of files. Databases choose a multiple: PostgreSQL 8 KB, InnoDB 16 KB, SQLite and LMDB 4 KB, RocksDB about 4 KB blocks inside much larger files. One read brings in a whole page, so every design tries to put related keys in the same page.

**1. Log plus hash index (Bitcask)**

```
data dir/
  000001.data   [crc|ts|klen|vlen|key|value][crc|ts|klen|vlen|key|value]...   (closed, immutable)
  000002.data   ...
  000003.data   ... the only file being appended to
  000002.hint   [key|offset|...]...   one per closed segment: rebuild the index without reading values
```

Records sit back to back, each with a CRC so a half-written last record is detected after a crash. The index lives only in RAM and is rebuilt from the hint files on restart. Compaction merges old segments, keeping the latest record per key.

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

Keys in a data block share prefixes with the previous key, with restart points every 16 keys so the block can be binary searched. A lookup reads the footer, binary searches the index for the right block, checks the Bloom filter, then reads one data block. The index and filter blocks usually stay in the block cache, so each file costs at most one disk read. Files are never modified: compaction writes new files, records them in the MANIFEST, then deletes the old ones, which keeps crash recovery simple.

**3. Bloom filter.** Not a separate file: it's the filter block inside each SSTable, a bit array of about 10 bits per key plus the number of hash functions, loaded into memory with the index block. That small amount of memory is what saves disk reads for keys that aren't there.

**4. B-tree (PostgreSQL indexes, InnoDB, SQLite)**

```
file:  [page 0: header/meta][page 1][page 2][page 3]...      page N is at offset N x page size

internal page:  [header][key1|child page#][key2|child page#]...   separator keys and child pointers
leaf page:      [header][key|value or row pointer]...[right-sibling page#]   (B+tree: leaves linked)

inside one page (slotted page):
  [header: LSN, count, free][slot array -> -> ->]  ...free space...  [<- <- <- cells written from the end]
```

The slot array of offsets is kept in key order, so cells stay where they were written: an insert adds a cell at the end of the free space and one slot entry. When the free space runs out the page splits, half its cells move to a new page, and a separator key goes up into the parent. Linked leaves let a range scan walk sideways. The header's LSN is the log sequence number of the last WAL record that changed the page, so recovery replays only newer records; torn pages are handled by full-page images (PostgreSQL) or a doublewrite buffer (InnoDB). Pages are cached in the database's own buffer pool, or memory-mapped (LMDB); the root and upper levels are almost always in memory, so a lookup usually costs one disk read for the leaf. InnoDB's table is itself a B+tree clustered on the primary key, with whole rows in the leaves, and secondary indexes store the primary key. PostgreSQL keeps rows in a separate heap of pages, and index leaves point to a (page, slot) address in it.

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

Pages (about 1 MB by default) are the unit of encoding and compression: dictionary encoding for repeated values like symbols, run-length and bit-packing for repeats and small integers, delta encoding for timestamps, then Zstd or Snappy on top. A reader reads the footer first (the file's last bytes), skips row groups whose min/max can't match, then reads only the column chunks, and pages, it needs. A metadata database over many files is the cross-file version of that footer: which file and row group hold which symbol and time range.

**6. Underneath all of them: the filesystem (ext4)**

```
inode table:  inode 1234 -> [mode, owner, size, timestamps, link count, extents: logical blocks 0..255 -> disk blocks 98304..]
directory:    "000131.sst" -> inode 1234     (a directory is a file of name -> inode-number entries)
data blocks:  4 KB blocks, found through the inode's extents
journal:      metadata changes (optionally data) written first, for crash consistency
```

On disk: inodes (256 bytes each by default on ext4), directories, data blocks and the journal. In memory only: the page cache (file pages indexed by inode and offset), the dentry and inode caches, and file descriptors and open file descriptions, which vanish when the process or machine stops. Every database sits on this layer, which is why creating a file needs an fsync of the file and of its directory.

| Design | Unit of I/O | Changed in place? | What stays in memory |
| --- | --- | --- | --- |
| Log plus hash index | Appended records | No | The whole key index |
| LSM tree | \~4 KB blocks in immutable files | No | Memtable, index and filter blocks, block cache |
| B-tree | 4–16 KB pages | Yes, protected by the WAL | Upper levels, buffer pool |
| Columnar | \~1 MB pages in row groups | No: files are written once | Footer metadata |

**Bridges out:** to the time-series stretch at the end of [[Storage Engines|Section 2]], "How would a time-series database change these choices?" To coding, "Let's build a tiny table and query it." That's QueryTable.

---

← [[C++ Memory and Language|C++ Memory and Language]] | [[Python and Rust|Python and Rust]] →

[[07 Projects/Interview Guide/Notes|Overview]] · [[Quick Script|Quick Script]] · [[Storage Engines|Storage Engines]] · [[OS and Linux|OS and Linux]] · [[Concurrency and Hardware|Concurrency and Hardware]] · [[C++ Memory and Language|C++ Memory and Language]] · **General Databases** · [[Python and Rust|Python and Rust]] · [[Coding Exercises|Coding Exercises]] · [[Timer Scheduler|Timer Scheduler]] · [[Object Cache|Object Cache]] · [[Event Bus|Event Bus]] · [[Rate Limiter|Rate Limiter]] · [[String Interner|String Interner]] · [[Bounded Queue|Bounded Queue]] · [[Record Reader|Record Reader]] · [[Join Two Inputs|Join Two Inputs]] · [[Retry With Backoff|Retry With Backoff]] · [[Write All and Read Full|Write All and Read Full]] · [[Undo and Redo|Undo and Redo]] · [[Short C++ Questions|Short C++ Questions]]
