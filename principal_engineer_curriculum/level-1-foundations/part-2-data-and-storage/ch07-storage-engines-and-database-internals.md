# Chapter 7 — Storage Engines and Database Internals

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 7. It leans on a few earlier chapters, but the boxes like this one re-explain every term so you can read it on its own.

**Advanced** — A difficulty label. It means the material goes into fine detail that even many working programmers have never learned properly. Do not be discouraged: every unfamiliar word is explained from scratch in these boxes, and it is normal to read tricky parts twice.
</details>

Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One lesson of the curriculum. This is Chapter 7; the text also mentions Chapters 8, 12, 13 and 14 as lessons that come after it. *(explained fully in "Difficulty" above)*

**"Must Know"** — The curriculum's highest importance rating: you should not skip this chapter, because later chapters assume you understand it.

**Data** — Any information a computer keeps: names, prices, photos, messages, bank balances. Computers store data as numbers (ultimately as 0s and 1s).

**Memory (RAM — Random Access Memory)** — The computer's fast, short-term workspace. Programs keep the data they are using right now in RAM because it can be read in about a hundred-millionth of a second. The catch: RAM forgets everything when the power goes off.
- *Analogy:* the top of your desk. Fast to grab things from, but small, and it gets cleared every night.

**Disk** — The computer's long-term storage. Data on a disk survives a power cut. There are two common kinds: an *HDD* (hard disk drive — a spinning metal platter with a moving read arm, like a tiny record player) and an *SSD* (solid-state drive — no moving parts, built from memory chips that keep their contents without power). Disks hold far more than RAM and cost much less per gigabyte, but are much slower to access.
- *Analogy:* a filing cabinet in the basement. It holds everything and never forgets, but each trip to it takes time.

**Database** — A program whose job is to store lots of data on disk safely and let other programs ask for it quickly ("give me all orders for customer 42"). Online shops, banks and social networks all rely on databases.
- *Example:* when you log in to a website, a database looks up your username and checks your password record.

**Storage engine** — The part *inside* a database that decides exactly how data is laid out on disk and how it is found again. The database's front door (the language you use to ask questions) can look the same while the storage engine underneath works very differently.
- *Analogy:* a restaurant's menu is the same for every table, but the kitchen's method (cook to order versus batch-cook ahead) decides what is fast and what is slow.
- *Why it matters:* this whole chapter is about storage engines.

**Architecture / architectural decision** — *Architecture* is the high-level design of a software system: which big pieces exist and how they connect. An *architectural decision* is a big design choice (for example, "which database do we build on?") that is expensive to change later.

**Principal Engineer** — A very senior software engineer (above "senior" and "staff") who makes and guides the biggest technical decisions across many teams. The curriculum is written to teach the thinking of that level.

**PostgreSQL** — A very popular, free, open-source database that stores data in tables of rows and columns and is queried with SQL. Often nicknamed "Postgres". It uses a B-Tree storage engine (explained below).

**Cassandra (Apache Cassandra)** — A free, open-source database built to accept enormous numbers of writes spread across many computers. It uses an LSM-Tree storage engine (explained below).

**MongoDB** — A popular database that stores data as flexible "documents" (JSON-like records) instead of rigid tables.

**RocksDB** — A free, open-source storage engine (a library, not a standalone server) created by Facebook. Many other databases embed it inside themselves. It is an LSM-Tree engine.

**OLTP (Online Transaction Processing)** — The workload of everyday applications: huge numbers of small, quick operations such as "add this order", "update this address", "fetch this user". Each touches only a few rows.
- *Example:* every tap on "Buy" in a shop app is OLTP.

**OLAP (Online Analytical Processing)** — The workload of reporting and analysis: a few big questions that scan millions or billions of rows, such as "average order value by country for the last year".
- *Example:* a manager's monthly sales dashboard is OLAP.

**B-Tree** — A way of organising sorted data into a shallow, wide tree of fixed-size blocks so any item can be found in just a few disk reads. Used by PostgreSQL, MySQL and many others. *(full explanation in "B-Tree Structure" and "3. The B-Tree in Depth" below)*

**LSM-Tree (Log-Structured Merge-Tree)** — A way of storing data that first collects new writes in memory and then writes them to disk in big sorted batches, instead of updating data in place. Used by Cassandra, RocksDB and others. *(full explanation in "LSM-Tree Structure" and "4. The LSM-Tree in Depth" below)*

**Database selection** — Choosing which database product to use for a project.

**"Physics" (as used here)** — A figure of speech. The author means the unavoidable physical facts of hardware — how long a disk takes to find data, how fast memory is — that limit every design, the way gravity limits every building.

**Consistency, Consensus, SQL databases, NoSQL, Caching** — Titles of upcoming chapters. *Consistency and Consensus*: how several computers keep copies of data in agreement. *SQL databases* (relational, table-based, such as PostgreSQL). *NoSQL*: databases that are not table-based (such as Cassandra and MongoDB). *Caching*: keeping a copy of frequently used data in a faster place to avoid repeated slow lookups.

**Foundation** — Something other things are built on. Here: storage-engine knowledge is the base for the later database chapters.
</details>

**Must Know** — Every architectural decision about databases flows from one fact: how that database stores and retrieves data on disk. The difference between PostgreSQL and Cassandra, between MongoDB and RocksDB, between OLTP and OLAP — all of it is determined by the storage engine. A Principal Engineer who doesn't understand B-Trees and LSM-Trees is making database selection decisions without understanding the physics. This chapter is the foundation for Chapters 8 (Consistency and Consensus), 12 (SQL Databases), 13 (NoSQL), and 14 (Caching).

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One lesson of the curriculum. This section lists which earlier chapters (1 and 6) you were expected to have read. You do not need them: the terms are explained here. *(explained fully in "Difficulty" above)*

**Computer system** — A computer taken as a whole: the processor, memory (RAM), disk, and the operating system that manages them. Chapter 1 explains how these fit together.

**Operating system (OS)** — The master program (Windows, macOS, Linux) that runs all other programs and manages the hardware for them.

**I/O (Input/Output)** — Any movement of data between a program and something outside the processor — reading from or writing to a disk, a network, a keyboard. *Disk I/O* means reading or writing data on the disk.
- *Analogy:* walking to the basement filing cabinet to fetch or store a paper.

**Page cache** — A part of RAM that the operating system uses to remember recently read disk contents, so asking for them again does not need a slow disk trip. It is managed automatically.
- *Example:* you open a large file twice; the second time is much faster because the OS kept a copy in RAM.

**File descriptor** — A small number the operating system hands a program when it opens a file. The program uses that number as a "ticket" for every later read or write on that file.
- *Analogy:* a coat-check ticket: you do not carry the coat, you show the number.

**Message queue** — A program that holds messages (small pieces of data) in order so one program can drop them off and another can pick them up later. It lets two programs work at different speeds. Chapter 6 covers it.
- *Analogy:* a mailbox between two people.

**Log / append-only log / commit log** — A file where new records are only ever added at the very end and old records are never changed. Reading it back in order replays history. A *commit log* is such a log of every change made.
- *Analogy:* a ship's logbook: you write new lines at the bottom, you never erase old ones.

**Kafka (Apache Kafka)** — A very popular message-queue / event-streaming system. It stores messages in append-only log files on disk, which is why this chapter links it to "log" ideas.
- *Note:* the chapter says Kafka's storage model is "an LSM-Tree variant". That is not quite accurate: Kafka writes append-only log segments, which shares the sequential-write idea with LSM-Trees but has no sorting or merging into levels.

**LSM-Tree** — A storage design that buffers writes in memory and writes sorted files to disk in batches. *(explained fully in "Importance" above, and in detail later in the chapter)*
</details>

Chapter 1 — Computer Systems (disk I/O, page cache, file descriptors)
Chapter 6 — Message Queues (commit log / append-only log — Kafka's storage model is an LSM-Tree variant)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A sentence stating what you will be able to do after finishing the chapter. Treat the list as a checklist.

**Random I/O vs sequential I/O** — *Sequential I/O* reads or writes data stored one piece right after another, in order. *Random I/O* jumps to scattered locations. On a spinning disk each jump means physically moving the read arm, which is slow. Even on SSDs, jumping around is slower than streaming in order.
- *Analogy:* reading a book page after page (sequential) versus opening it at a random page for every sentence (random).
- *Why it matters:* the whole chapter is about designing storage that turns random disk access into sequential access.

**Performance** — How fast and how much a system can do: how quickly it answers one request, and how many requests it handles per second.

**Data structure** — A particular way of organising data in memory or on disk so that certain operations (find, insert, delete) are fast. A phone book sorted by name is a data structure that makes "find by name" fast.

**B-Tree** — A balanced tree-shaped data structure of fixed-size blocks that keeps data sorted and finds any item in a few steps. *(explained fully in "Importance" above and in "3. The B-Tree in Depth")*

**Invariant** — A rule that must always be true for a structure to be valid, no matter how many changes are made. Example for a sorted list: "each item is not smaller than the one before it". Code is written so every operation preserves it.

**Reads / writes** — A *read* fetches existing data. A *write* adds or changes data.

**Page split** — What a B-Tree does when a block ("page") is full and a new item must fit: it divides the page into two and tells the parent. This is an expensive step. *(explained fully in "Page Splits — The Expensive Write Path")*

**Write-Ahead Log (WAL)** — A file where the database first writes a note describing every change, *before* touching the real data. If the computer crashes, the notes are replayed to recover. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Durability** — The promise that once the database says "saved", the data will still be there even if the power fails one second later.

**Crash** — A sudden stop of a program or computer (power loss, bug, hardware fault), leaving work half-finished.

**Production database** — A database serving real users of a live system (as opposed to a practice copy on a developer's laptop).

**MemTable** — In an LSM-Tree, the sorted in-memory area where new writes are collected first. *(explained fully in "The MemTable")*

**SSTable (Sorted String Table)** — In an LSM-Tree, a file on disk holding data sorted by key that is never modified once written. *(explained fully in "The SSTable (Sorted String Table)")*

**Compaction** — The background job that merges several sorted files into fewer, cleaner ones. *(explained fully in "Compaction — Converting Random Reads to Sequential Writes")*

**Access pattern** — The way an application typically reads and writes data (many small lookups? big scans? mostly writes?).

**Database index** — An extra, separate structure that lets the database jump straight to matching rows instead of checking every row, like the index at the back of a book. *(explained fully in "6. Database Indexes")*

**Clustered vs non-clustered index; composite index; covering index** — Different kinds of index. *Clustered*: the table's rows live inside the index itself. *Non-clustered*: the index just points to rows stored elsewhere. *Composite*: built on several columns together. *Covering*: contains every column a query needs. *(each explained fully in "6. Database Indexes")*

**MVCC (Multi-Version Concurrency Control)** — A technique where the database keeps several versions of a row so readers and writers do not have to wait for each other. *(explained fully in "7. MVCC")*

**Non-blocking** — Not forced to wait. A non-blocking read can proceed while someone else is changing the data.

**Buffer pool / page cache** — The database's own cache in RAM of recently used disk pages. *(explained fully in "8. The Buffer Pool")*

**Workload** — The mix of operations a system is asked to do (for instance "90% reads, 10% writes, small rows").

**Physical characteristics** — The real hardware-level behaviour (disk speed, memory size) that determines which design is best.
</details>

By the end of this chapter you will be able to:

1. Explain why random I/O is the fundamental enemy of database performance and how storage engines work around it.
2. Describe the B-Tree data structure: its invariants, how it handles reads, writes, and the page split operation.
3. Explain the Write-Ahead Log (WAL) and why it is the basis of durability in nearly every production database.
4. Describe the LSM-Tree architecture: MemTable → SSTable → compaction, and why it converts random writes to sequential writes.
5. Compare B-Tree and LSM-Tree access patterns: when each wins and when each loses.
6. Explain how database indexes work: clustered vs non-clustered, composite indexes, covering indexes.
7. Describe MVCC (Multi-Version Concurrency Control) and how it enables non-blocking reads.
8. Explain the buffer pool / page cache and its role in database performance.
9. Choose the right storage engine for a given workload based on its physical characteristics.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**"It depends"** — A common non-answer to engineering questions. The author's point: a good engineer can *explain* what it depends on, using how storage physically works.

**PostgreSQL / Cassandra** — Two popular databases: PostgreSQL stores data in tables and is queried with SQL; Cassandra is built for huge write volumes across many computers. *(explained fully in "Importance" above)*

**B-Tree storage engine / LSM-Tree engine** — The data-layout designs inside PostgreSQL and Cassandra respectively. *(explained fully in "Importance" above)*

**Optimised for (X)** — Designed so X is especially fast, usually at the cost of something else.

**Random reads / sequential disk access** — Jumping around the disk versus reading or writing in order. *(explained fully in "Learning Objectives" above)*

**Mixed reads/writes** — A workload containing both fetches and updates in similar amounts.

**ACID transactions** — A *transaction* is a group of changes treated as one unit (all happen or none do). ACID lists four guarantees: **A**tomicity (all-or-nothing), **C**onsistency (rules are never broken), **I**solation (simultaneous transactions don't interfere), **D**urability (saved data survives crashes).
- *Example:* moving $50 between bank accounts must never end with the money subtracted but not added.

**Eventual consistency** — A guarantee used by many distributed databases: if copies of data are updated on different computers, they may briefly disagree but will all agree *eventually*, once the updates finish spreading.
- *Analogy:* a rumour spreading through a town: for a while some people have heard it and some haven't.

**Write-heavy / read-heavy** — A workload with far more writes than reads, or far more reads than writes.

**Write-to-read ratio (10:1)** — How many writes happen for each read. "10:1" means ten writes per one read.

**Data volume** — How much data there is in total (gigabytes, terabytes).

**Amortize** — Spread one expensive cost across many operations so each pays only a small share.
- *Example:* a delivery truck costs the same whether it carries 1 parcel or 1,000, so per-parcel cost drops as it fills up.

**Complex queries** — Questions that combine multiple tables, filters and calculations. A *query* is a request to a database.

**Strong consistency** — Every reader always sees the most recent write, as if there were only one copy of the data.

**Transactional semantics** — The exact rules for how transactions behave (what is visible to whom, what happens on failure).

**"Physics-based answer"** — An answer grounded in the hardware facts that limit performance. *(explained fully in "Importance" above)*
</details>

When someone asks "should we use PostgreSQL or Cassandra?" the answer is not "it depends" without explanation. The answer is:

- PostgreSQL uses a B-Tree storage engine — optimized for random reads, mixed reads/writes, ACID transactions
- Cassandra uses an LSM-Tree engine — optimized for write-heavy workloads, sequential disk access, eventual consistency

If your workload is write-heavy (10:1 write-to-read ratio) with large data volumes and simple access patterns, Cassandra's LSM-Tree amortizes the write cost dramatically. If your workload is read-heavy with complex queries and strong consistency requirements, PostgreSQL's B-Tree provides better read performance and transactional semantics.

That is a physics-based answer. Making it requires understanding the internals.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. The boxed paragraph is the one-paragraph picture to carry through the chapter.

**Storage engine** — The part of a database that decides how data sits on disk. *(explained fully in "Importance" above)*

**Disk vs RAM, "1,000× slower"** — "1,000×" means "a thousand times". Reading a random spot on a fast SSD takes tens of microseconds, whereas RAM takes about a hundred nanoseconds — roughly a thousand times faster. *Note:* the exact ratio depends on the disk: for a spinning HDD the random-access gap to RAM is closer to 100,000×. "1,000×" is a round-number illustration.
- *Units:* a *nanosecond* (ns) is a billionth of a second; a *microsecond* (µs) a millionth; a *millisecond* (ms) a thousandth.

**Random vs sequential I/O** — Scattered disk access versus in-order disk access. *(explained fully in "Learning Objectives" above)*

**Organising data in sorted pages** — A *page* is a fixed-size block of storage (a few KB). B-Trees keep data sorted inside pages and link pages into a tree so a lookup needs few page reads.

**Buffering writes in memory and flushing sequentially** — *Buffering*: collecting items temporarily in memory. *Flushing*: writing that collected data out to disk. LSM-Trees gather many small writes in RAM, then write them in one big in-order batch.

**WAL (Write-Ahead Log) / durability primitive** — The log file written before any change, used to survive crashes. A *primitive* is a basic building block other features are made from. *(explained fully in "Learning Objectives" above)*

**Optimise for different workloads** — Neither design is "best"; each makes some operations fast by making others slower. That is a *trade-off*: gaining one benefit costs another.
</details>

> **Every database storage engine is solving the same fundamental problem: disk is 1,000× slower than RAM for random I/O but nearly as fast for sequential I/O. B-Trees minimize random reads by organizing data in sorted pages. LSM-Trees minimize random writes by buffering writes in memory and flushing sequentially. Both are correct — they optimize for different workloads. The WAL (Write-Ahead Log) is the universal durability primitive that both use to survive crashes.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — A gut-level, everyday-picture understanding, as opposed to formal definitions. This section uses a filing-cabinet analogy (a comparison to something familiar).

**Page** — A fixed-size block of storage (4–16 KB here) that is the smallest chunk a disk reads or writes at a time. The cabinet's "drawer" stands for it. *(explained fully in "1. The Page — The Universal Unit of I/O")*

**KB (kilobyte)** — About a thousand bytes. A *byte* is one small unit of data (roughly one letter of text). 4 KB is about a page of plain text.

**Record** — One stored item, such as one customer's details.

**log(N) / "log(N) drawer opens"** — The *logarithm* answers "how many times can I divide N in half (or in B pieces) before I reach 1?". For N = 1,000,000 and halving, that is about 20; with 200 branches per step, only about 3. It grows extremely slowly, which is why tree lookups stay fast on huge data.

**Naive approach** — The simplest, first-thought solution, usually inefficient.

**Index (guide drawer)** — A lookup aid listing where things are. In the B-Tree story each upper drawer says "A–M this way, N–Z that way".

**Page splits** — When a drawer is full, an extra drawer is added and half the content moved. *(explained fully in "Page Splits — The Expensive Write Path")*

**MemTable ("desk")** — The in-memory sorted collection area for fresh writes. *(explained fully in "The MemTable")*

**SSTable flush ("dump into a new drawer")** — Writing the full memory table to disk as a new sorted file. *(explained fully in "The SSTable (Sorted String Table)")*

**Compaction ("merge and reorganise the drawers")** — Background merging of those files. *(explained fully in "Compaction — Converting Random Reads to Sequential Writes")*

**Sequential writes** — Always adding at the end, in order. *(explained fully in "Learning Objectives" above)*

**Write-Ahead Log (the "notebook")** — The log written before changing real data, replayed after a crash. *(explained fully in "Learning Objectives" above)*

**Power cut / recover** — If electricity stops, RAM is wiped but disk survives; recovery means rebuilding the correct state from what is on disk.

**Cassandra, RocksDB, PostgreSQL** — Real databases named as examples of each approach. *(explained fully in "Importance" above)*
</details>

Imagine you're managing a giant filing cabinet (your disk) where each drawer is a "page" (4–16 KB).

**Without a storage engine (naive approach):** Every time you add a record, you open a random drawer and stuff it in. Finding any record requires searching every drawer. 10,000 records = 10,000 drawer opens = slow.

**B-Tree approach (PostgreSQL):** The cabinet is organized like an index — the top drawer has a guide ("A-M in left side, N-Z in right side"). Each guide narrows the search. Finding a record takes log(N) drawer opens. But inserting a record in the middle of a sorted cabinet sometimes requires shuffling entire drawers to make room (page splits) — expensive.

**LSM-Tree approach (Cassandra, RocksDB):** You never insert into the middle of the cabinet. You have a desk (MemTable). You write everything to the desk first. When the desk fills up, you dump it into a new drawer at the back of the cabinet in perfectly sorted order (SSTable flush). Periodically you merge and reorganize the drawers (compaction). Writes are always sequential. But reads may need to check multiple drawers if the key is distributed across them.

**Write-Ahead Log (WAL):** Before touching any drawer, you write a note to a special notebook at the front. If the power cuts out, you replay the notebook to recover. The notebook is always written sequentially — fast.

---

## Visual Explanation

### Disk I/O: The Fundamental Constraint

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bit and byte** — A *bit* is the smallest unit of data: a single 0 or 1. A *byte* is 8 bits, enough for one letter of text. Everything a computer stores is built from bytes.

**KB, MB, GB, TB (kilobyte, megabyte, gigabyte, terabyte)** — Units of amount of data. 1 KB ≈ 1,000 bytes; 1 MB ≈ 1,000 KB; 1 GB ≈ 1,000 MB; 1 TB ≈ 1,000 GB.
- *Examples:* a text email is a few KB; a song is a few MB; a movie is a few GB; a big disk holds several TB.

**Time units: ns, µs, ms** — A second is split into smaller pieces. A *millisecond* (ms) is one thousandth of a second. A *microsecond* (µs) is one millionth. A *nanosecond* (ns) is one billionth. Each step down is 1,000 times smaller.
- *Example:* a human blink lasts roughly 100–400 ms; in 1 ns light travels only about 30 centimetres.

**CPU (Central Processing Unit)** — The "brain" chip of a computer that carries out instructions one tiny step at a time, billions of times per second.

**Server** — A computer that runs continuously to serve other computers or users (for instance, to run a database). "Modern server" here means a typical current data-centre machine.

**Memory (RAM) and DRAM** — The computer's fast, short-term workspace; it forgets everything at power-off. *DRAM* (Dynamic RAM) is the technical name of the chips normally used as RAM.

**Cache (L1, L2, L3)** — A tiny, extremely fast memory built right next to the CPU that keeps copies of data it used recently, so the CPU rarely has to wait for slower RAM. There are levels: *L1* is smallest and fastest, *L2* bigger and slower, *L3* bigger still and shared between CPU cores.
- *Analogy:* things in your pocket (L1), on your desk (L2), in your room (L3), in the basement (RAM, then disk).

**Storage hierarchy** — The ladder of storage types ordered from small-fast-expensive (CPU cache) down to large-slow-cheap (HDD). Each rung is roughly 10× to 1,000× slower and bigger than the one above it. The table at the start of this section is that ladder.

**Latency** — The time one operation takes from the moment you ask until you get the answer (here, reading one piece of data).

**Throughput** — How much data can be moved per second once things are flowing (for example 150 MB/s). *Seq* means "sequential" (reading in order).
- *Analogy:* latency is how long one car takes to cross a bridge; throughput is how many cars cross per hour.

**GB/s, MB/s** — Gigabytes (or megabytes) transferred per second.

**IOPS (I/O Operations Per Second)** — How many separate small reads or writes a disk can perform each second. "1M IOPS" means one million; "150 IOPS" means only 150.
- *Why it matters:* for jumping around the disk (random access), IOPS is the number that limits you.

**NVMe SSD** — A very fast kind of solid-state drive that plugs directly into the computer's fast internal data connection. SSD = solid-state drive: storage made of memory chips with no moving parts, so there is no waiting for a mechanical arm.

**SATA SSD** — An SSD that uses an older, slower connection standard (SATA). Cheaper and slower than NVMe.

**HDD (Hard Disk Drive)** — A disk with spinning magnetic platters and a moving read/write arm. Cheap and big, but slow for scattered access.

**Seek time and rotational latency** — Two delays inherent to an HDD. *Seek time* is the time to physically swing the arm over the right ring (track) of the platter. *Rotational latency* is the wait for the spinning platter to bring the right spot under the arm. Together they make each random access cost 5–10 ms.

**Random vs sequential read** — Random: jump to a scattered location (pay the seek each time). Sequential: read neighbouring data in one smooth sweep.

**The arithmetic in "Key insight"** — At 150 MB/s, a 4 KB page needs 4 KB ÷ 150 MB/s ≈ 0.026 ms when read as part of a sequential stream, versus 5–10 ms for a random read. 5 ms ÷ 0.026 ms ≈ 200 and 10 ms ÷ 0.026 ms ≈ 380, hence "200–400× slower".

**"×" (as in "200–400×")** — Means "times": "400× slower" means 400 times slower.

**Page (4 KB)** — A fixed-size block of storage that disks and databases read at once. *(explained fully in "1. The Page — The Universal Unit of I/O")*

**Notation in the table** — `—` means "not applicable"; `1-8 TB` is a range; `≈` (used later) means "approximately equal". The box characters (┌ │ ├) are just a text-drawn table.

**Why it matters** — Every storage-engine design in this chapter exists because of this table. Memory is about 100–1,000× faster than SSD and 100,000× faster than HDD for single random accesses, so engines try hard to avoid random disk accesses.
</details>

```
Storage Hierarchy (modern server):
┌──────────────────────────────────────────────────────────────────────┐
│ Level     │ Size        │ Latency      │ Throughput (seq) │ IOPS     │
├───────────┼─────────────┼──────────────┼──────────────────┼──────────┤
│ L1 Cache  │ 32-64 KB    │ 0.3 ns       │ —                │ —        │
│ L2 Cache  │ 256 KB-1 MB │ 3 ns         │ —                │ —        │
│ L3 Cache  │ 8-64 MB     │ 10 ns        │ —                │ —        │
│ DRAM      │ 16-512 GB   │ 60-100 ns    │ 50 GB/s          │ —        │
│ NVMe SSD  │ 1-8 TB      │ 20-100 µs    │ 7 GB/s           │ 1M IOPS  │
│ SATA SSD  │ 1-8 TB      │ 100-200 µs   │ 500 MB/s         │ 100K IOPS│
│ HDD       │ 1-20 TB     │ 5-10 ms      │ 150 MB/s         │ 150 IOPS │
└───────────┴─────────────┴──────────────┴──────────────────┴──────────┘

Key insight:
  HDD random read: 5-10 ms (seek time + rotational latency)
  HDD sequential read: 150 MB/s → reading 4KB page sequentially: 0.026 ms
  Random I/O is 200-400× slower than sequential I/O on HDD
  NVMe SSD narrows this gap but sequential is still 5-10× faster than random
```

### B-Tree Structure

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tree (data structure)** — A way to organise data like an upside-down family tree: one *root* at the top, which points to *children*, which point to their own children, and so on down to the *leaves* that have no children. Each box in the tree is a *node*. Finding something means walking from the root down one path.
- *Analogy:* a company org chart, or the directories-within-directories of a file system.

**Key** — The value used to identify and sort a record, such as a user ID or a name. "Find the record whose key is 55."

**Row** — One record in a table, e.g. one customer with all their details.

**Page** — A fixed-size block of disk storage (several KB). In a B-Tree every node is one page. *(explained fully in "1. The Page — The Universal Unit of I/O")*

**Pointer (ptr)** — A stored reference to where something else lives, like "see page 1043". It does not contain the data, just directions to it.
- *Analogy:* a signpost, or the page number in a book's index.

**Root page / internal page / leaf page** — In a B-Tree: the *root page* is the top page where every search starts. *Internal pages* sit in the middle and only contain keys and pointers that say which child to visit. *Leaf pages* are at the bottom and contain the actual data rows.

**Sorted order and routing keys** — The keys in each page are kept in order. In the diagram the root holds 20, 50, 80: "keys below 20 go left, 20–50 next, 50–80 next, above 80 last". Each step discards most of the data.
- *Example:* searching for 65: root says between 50 and 80 → third child → page [55, 65] → found, in 3 page reads.

**Branching factor / fanout (B)** — How many children each page can have. B = 4 in the sketch means up to 4 children. Real databases use ~200, which makes the tree very wide and very shallow.

**Depth** — The number of levels from root to leaf. Fewer levels means fewer disk reads per lookup.

**Linked leaves (◄─▶)** — Each leaf page keeps pointers to the leaf on its left and right, so after finding the start, you can walk along them.

**Range scan** — A query for a whole range, like "all orders from January 1 to January 31". Because the leaves are linked in sorted order, you find the first one and then just follow the links, without climbing back up the tree (*backtracking*).

**Big-O notation: O(log_B(N))** — Describes how the cost grows as the data grows. *N* is the number of items. *log_B(N)* ("log base B of N") is how many times you must divide N by B to get to 1; the *O(...)* means "grows roughly like this". With B = 200 and N = 100 million: 200 × 200 × 200 = 8,000,000 and 200⁴ = 1.6 billion, so the depth is only 3–4. Even a 1,000× larger table adds just one more level.

**Page read** — Reading one page from disk; the standard unit of cost for B-Tree operations.

**In place** — Changing existing data right where it already sits, rather than writing a new copy elsewhere.

**Page split** — Dividing a full page in two when one more item must be added. *(explained fully in "Page Splits — The Expensive Write Path")*

**PostgreSQL** — A popular open-source database that uses this design. *(explained fully in "Importance" above)*

*Note:* strictly, "all values in leaves, linked leaves" is a *B+Tree*, a common variant of the B-Tree. Databases generally use B+Trees but still call them B-Trees.
</details>

```
B-Tree (branching factor B=4, depth 3):

Root Page:
┌────────────────────────────────────────┐
│  [ptr][20][ptr][50][ptr][80][ptr]      │
└──┬─────────┬─────────┬─────────┬──────┘
   │         │         │         │
   ▼         ▼         ▼         ▼
Internal pages (one level):
┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐
│10│15  │  │25│35  │  │55│65  │  │85│90  │
└───────┘  └───────┘  └───────┘  └───────┘
   │           │           │           │
   ▼           ▼           ▼           ▼
Leaf pages (actual data rows):
┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐
│ Rows  │  │ Rows  │  │ Rows  │  │ Rows  │
│ 10,15 │◄─▶│ 25,35 │◄─▶│ 55,65 │◄─▶│ 85,90 │
└───────┘  └───────┘  └───────┘  └───────┘
              (leaf pages linked for range scans)

Properties:
  - All values stored in leaf pages
  - Internal pages contain only keys + pointers
  - Leaf pages linked in sorted order (range scan: follow links, no backtracking)
  - Depth = O(log_B(N)) — with B=200 (real PostgreSQL), 100M rows = depth 3-4
  - Read: O(log_B(N)) page reads
  - Write: Find leaf, update in place (may cause page split)
```

### LSM-Tree Structure

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**LSM-Tree (Log-Structured Merge-Tree)** — A storage design that never updates data in place. New writes first go into an in-memory sorted area, and are later written to disk as new, sorted, never-modified files. Background work merges those files. *(introduced in "Importance" above)*

**Write / read paths ("WRITES:", "READS:")** — The sequence of steps the system performs for one write or for one read.

**Key (K)** — The identifier of the record you are storing or looking up. "Read key K" = "look up the record with key K".

**WAL (Write-Ahead Log)** — A file to which each change is appended before anything else happens, so the change can be recovered after a crash. "Sequential write to disk" means it is added at the end. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**MemTable** — A sorted collection of recent writes kept in RAM. *(explained fully in "The MemTable")* "Sorted in-memory" means kept in key order while still in RAM.

**MB (64MB)** — Megabytes. A MemTable "fills up" when it reaches its size limit, e.g. 64 MB.

**Immutable (Immutable MemTable)** — "Cannot be changed". When the current MemTable is full it is frozen as read-only, and a fresh empty one takes new writes. This lets the frozen one be saved to disk without anyone modifying it meanwhile.

**Background thread** — A *thread* is one stream of work inside a running program. A *background thread* does its job quietly alongside the main work (here, saving the frozen MemTable to disk) so writers are not held up.

**Flush** — Write what is in memory out to disk.

**SSTable (Sorted String Table)** — An immutable file of key-sorted records on disk. *(explained fully in "The SSTable (Sorted String Table)")*

**Level (L0, L1, L2, L3)** — SSTables are organised into numbered tiers. New ones land in Level 0. Each later level holds about 10× more data than the one before it. Data moves toward higher levels over time.

**Overlap** — Two files "overlap" if their key ranges share some keys (for example both contain keys between 20 and 30). Level 0 files may overlap, so a read might have to look in several of them; below Level 0, files do not overlap, so only one file per level can hold a given key.

**Binary search** — A fast way of finding a value in a sorted list by repeatedly looking at the middle and discarding the wrong half.
- *Example:* guessing a number 1–100: "50? higher. 75? lower…" finds it in about 7 guesses.

**Read order: newest first** — A key may exist in several places (an old and a new version). Checking MemTable first and then newer files first guarantees you meet the latest version before an outdated one.

**Compaction (background)** — Merging several sorted files into fewer new sorted files, throwing away outdated versions. *(explained fully in "Compaction — Converting Random Reads to Sequential Writes")*

**Tombstones** — A special marker meaning "this key has been deleted". Because files are never edited, a delete is itself a new record; the real removal happens later during compaction. *(explained fully in "Compaction — Converting Random Reads to Sequential Writes")*

**Tiered** — Levels arranged in tiers of growing size.

**LevelDB / RocksDB / Cassandra** — Real systems that use this design. *LevelDB* is Google's small storage library; RocksDB is Facebook's improved version; Cassandra is a distributed database. *(RocksDB and Cassandra explained fully in "Importance" above)*

**Notation** — `──▶` means "then goes to". `→` in "Freeze current MemTable → becomes Immutable MemTable" means "turns into". "e.g." means "for example". "10× larger" means ten times larger.
</details>

```
LSM-Tree (LevelDB/RocksDB/Cassandra model):

WRITES:
  New write ──▶ WAL (sequential write to disk) ──▶ MemTable (sorted in-memory)

  MemTable fills up (e.g., 64MB):
    Freeze current MemTable → becomes Immutable MemTable
    Start fresh MemTable for new writes
    Background thread flushes Immutable MemTable to disk as SSTable (Level 0)

READS:
  Read key K:
    1. Check MemTable (in-memory, fast)
    2. Check Immutable MemTable (if exists)
    3. Check Level 0 SSTables (newest first, may overlap)
    4. Check Level 1 SSTables (no overlap within level, binary search)
    5. Check Level 2 SSTables
    ...

DISK LAYOUT:
  Level 0 (L0):  [SST1][SST2][SST3][SST4]   (may overlap, up to 4-8 files)
  Level 1 (L1):  [     ][     ][     ] ...   (no overlap, sorted key ranges)
  Level 2 (L2):  [   ][   ][   ][   ] ...   (10× larger than L1)
  Level 3 (L3):  [  ][  ][  ][  ][  ] ...   (10× larger than L2)

COMPACTION (background):
  Merge L0 → L1: Sort and merge L0 files with L1 files → new L1 files (no overlaps)
  Merge L1 → L2: Similarly tiered
  Old versions discarded, tombstones applied (deletes)
```

---

## Core Concepts

### 1. The Page — The Universal Unit of I/O

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Page (block)** — A fixed-size chunk of storage — 4 KB, 8 KB or 16 KB — that is the smallest unit the disk and the database move at a time. You cannot ask a disk for just one byte; it hands you the whole chunk containing it.
- *Analogy:* a shop sells eggs only by the carton of 12; if you want one egg you still carry home a carton.
- *Why it matters:* storage engines pack as much useful data as possible into each page so each carton fetched is full of things you need.

**Byte-addressable** — Memory that lets you read or write any single byte by its address. RAM is byte-addressable; disks are not (they work in pages).

**I/O (Input/Output)** — Reading from or writing to the disk (or network). *(explained fully in "Prerequisites" above)*

**OS (operating system) page cache** — A part of RAM the operating system uses to hold recently used disk pages. *(explained fully in "Prerequisites" above)*

**Virtual memory** — A trick by which the operating system gives each program the illusion of a large, private, continuous memory space and manages real RAM behind the scenes in fixed-size chunks, also called pages (commonly 4 KB).

**Fixed-size** — Always the same size. A page-based design is simple: any page can be found by number × page size.

**Page layout** — How the bytes inside one page are arranged. The diagram shows PostgreSQL's:
- **Page Header (24 bytes)** — Bookkeeping at the top of the page.
- **LSN (Log Sequence Number)** — A number identifying a position in the write-ahead log. Stored in the page header it says "this page already includes all changes up to this log position". Used for crash recovery. *(WAL explained fully in "2. The Write-Ahead Log (WAL)")*
- **Checksum** — A small number calculated from the page's contents. If a disk fault flips some bits, recalculating gives a different number, so corruption is detected.
- **Item pointers (4 bytes each)** — A small array at the front, one entry per row, giving that row's *offset* (distance in bytes from the start of the page) and *length*. Other parts of the database refer to a row by its pointer number, so the row itself can be moved within the page.
- **Free space** — Unused bytes between the pointers (which grow forward) and the row data (which grows backward from the end). When they meet, the page is full.
- **Row data / tuples** — The actual rows. *Tuple* is the formal word for a row. They are packed from the end of the page backwards (Row 0 last, Row N-1 near the middle).

**Critical for crash recovery** — After a crash the database compares each page's LSN with the WAL to know which logged changes were already applied and which must be redone.
</details>

All database storage engines operate on **pages** (also called blocks). A page is a fixed-size chunk of disk — typically 4 KB, 8 KB, or 16 KB.

**Why pages?**
- Disk I/O is not byte-addressable — minimum read/write unit is a page.
- The OS page cache (virtual memory) manages memory in pages.
- Reading one byte from disk costs the same as reading an entire 4KB page.
- Storage engines exploit this: pack as much useful data into one page as possible.

**PostgreSQL page layout (8KB):**
```
┌──────────────────────────────────────────┐
│ Page Header (24 bytes)                   │
│   LSN (Log Sequence Number), checksum    │
├──────────────────────────────────────────┤
│ Item Pointers (4 bytes each)             │
│   Array of (offset, length) for each row │
├──────────────────────────────────────────┤
│                                          │
│         Free Space (grows from both ends)│
│                                          │
├──────────────────────────────────────────┤
│ Row Data (tuples, packed from the end)   │
│   Row N-1 │ Row N-2 │ ... │ Row 1 │Row 0│
└──────────────────────────────────────────┘
```

The page header contains the LSN — the position in the WAL of the last change applied to this page. This is critical for crash recovery.

### 2. The Write-Ahead Log (WAL)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Write-Ahead Log (WAL)** — A file where the database writes down a description of every change *before* making the change in the main data. The log is only ever added to at the end. If the computer crashes mid-way, the database re-reads the log and finishes or undoes whatever was in progress.
- *Analogy:* a pilot's checklist journal, or a bank teller writing "about to move $50" in a ledger before touching the cash drawers.

**Durability primitive** — *Durability* is the promise that saved data survives crashes; a *primitive* is a basic building block. The WAL is the building block nearly every database uses for that promise.

**Append / sequential file** — To *append* is to add data at the very end of a file. Because the disk head or SSD controller just keeps writing forward, it is fast.

**UPDATE** — A database command that changes an existing row. Related commands: *INSERT* adds a new row; *DELETE* removes one.
- *Example:* `UPDATE orders SET status="shipped" ...` changes an order's status from pending to shipped.

**Table / column / row** — A table is a grid of data (like a spreadsheet): each *row* is one record, each *column* one attribute. The `orders` table might have columns `order_id`, `status`, `amount`.

**Transaction** — A group of changes treated as one all-or-nothing unit. Each gets a number called its *transaction ID* (e.g. 12345). To *commit* a transaction means to declare it finished and permanent.

**WAL record fields** — In the example: `LSN` (position in the log), `Transaction ID` (who made the change), `Operation` (what kind of change), `Table`/`Page`/`Offset` (where the change is), `Before`/`After` (old and new values; `{order_id=99, ...}` is just a way of writing a row as name=value pairs). *Note:* real PostgreSQL WAL records store mainly the new ("after") data, not the old; the "Before" image here is a teaching simplification (and some databases like MySQL InnoDB keep old values in a separate *undo log*).

**WAL buffer** — A small area in RAM where log records are first collected before being written to the log file.

**fsync()** — A command that tells the operating system "really write this to the physical disk now, and don't return until it is safe". Without it, the OS may keep data in RAM for a while (see *write-back cache*), and a power cut would lose it.
- *Why it matters:* fsync is the moment of durability; everything else can be lazy.

**Write-back cache** — A cache (in the OS or the disk hardware) that accepts writes quickly into memory and writes them to the permanent storage a little later. Fast but risky unless forced to flush.

**Durability point** — The moment after which the data is guaranteed safe: here, when fsync of the WAL finishes.

**Buffer pool** — The database's own RAM cache of data pages. Changes are made to pages there first. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Client** — The program that sends requests to the database (for example a web application). "Return success to client" means telling the application "your change is saved".

**Checkpoint / checkpointer** — A *checkpoint* is a moment when the database makes sure all changes up to a certain point are written to the main data files. The *checkpointer* is the background process that does it periodically. After a checkpoint, recovery only needs to replay the log from that point onward.

**Crash recovery: redo and undo** — On restart the database reads the WAL: *redo* means re-applying changes of committed transactions that never reached the data files; *undo* (roll back) means reversing changes of transactions that never committed. *Rollback* = cancel a transaction's changes. Result: a *consistent* database (no half-finished changes).
- *Note:* PostgreSQL's WAL is redo-only: uncommitted row versions simply stay invisible to everyone and are cleaned up later (see MVCC). Databases like MySQL InnoDB do perform undo.

**Committed vs uncommitted** — A transaction is *committed* once the database has promised it is permanent; before that it is *uncommitted*.

**Lazy / batched writes** — The data pages can be saved to disk later, and many at once, because the WAL already protects the change. Page writes are random (scattered) but are done in the background in groups, so they don't slow the user.

**Group commit** — When many transactions commit at nearly the same instant, the database performs one fsync that covers all their log records, so they share the cost.
- *Analogy:* one elevator trip for ten passengers instead of ten trips.

**Amortize / OLTP** — To spread one expensive cost over many operations. OLTP: workload of many small quick transactions. *(both explained fully in "Why This Matters" / "Importance" above)*

**Notation** — `←` marks an annotation; `→` means "leads to"; `—` introduces a clarification.
</details>

The WAL is the universal durability primitive. Before any change is applied to a data page, a record describing the change is appended to the WAL (a sequential log file on disk).

**WAL record for an UPDATE:**
```
LSN: 45,678,901
Transaction ID: 12345
Operation: UPDATE
Table: orders
Page: 1043
Offset: 144
Before: {order_id=99, status="pending", amount=50.00}
After:  {order_id=99, status="shipped", amount=50.00}
```

**The durability guarantee:**
```
Write process:
  1. Write WAL record to WAL buffer (memory)
  2. fsync() WAL buffer to disk ← DURABILITY POINT
     (fsync forces OS to flush disk write-back cache to actual storage)
  3. Apply change to data page (in buffer pool, may not be on disk yet)
  4. Return "success" to client

Crash recovery:
  On restart, read WAL from last checkpoint to end:
    - For COMMITTED transactions: redo any changes not yet on disk
    - For UNCOMMITTED transactions: undo (roll back) any partial changes
  Database is consistent at the end of recovery
```

**Why WAL enables performance:** Data pages can be written to disk lazily (in the background by a checkpointer process). Only the WAL must be durable before acknowledging a commit. WAL writes are sequential (always append) — fast. Data page writes are random but can be deferred and batched.

**Group commit:** If many transactions commit at nearly the same time, one `fsync()` can durably commit all of them. This amortizes the expensive `fsync()` cost across multiple transactions — a critical optimization for high-throughput OLTP.

### 3. The B-Tree in Depth

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**B-Tree** — A balanced tree of fixed-size pages that keeps data sorted and finds items in a few page reads. *(explained fully in "B-Tree Structure" above)*

**Mixed read/write workload** — Usage with roughly similar amounts of reading and writing. The B-Tree is good at this. *(workload explained fully in "Learning Objectives" above)*

**PostgreSQL, MySQL InnoDB, SQLite, LMDB** — Real systems built on B-Trees. *MySQL* is another very popular open-source relational database; *InnoDB* is its default storage engine. *SQLite* is a tiny database that lives inside an application as a single file (used in phones and browsers). *LMDB* is a small, very fast embedded key-value store. *(PostgreSQL explained fully in "Importance" above)*

**Node, children, subtree, "order B"** — A *node* is one box in the tree (here, a page). Its *children* are the nodes directly beneath it. A *subtree* is a node together with everything beneath it. The *order B* is the maximum number of children a node may have.

**⌈B/2⌉ (ceiling)** — Round up to the next whole number. For B = 5, ⌈5/2⌉ = ⌈2.5⌉ = 3. The rule says a non-root node must be at least about half full, which keeps the tree efficient.

**Balanced / "all leaves at the same depth"** — Every path from the root to a leaf has the same length, so every lookup costs the same.

**The ordering rule** — For a key K in an internal node, everything in its left subtree is smaller than K and everything in its right subtree is larger. This is what lets you decide which child to follow.

**Fanout calculation** — A page of 8 KB = 8,192 bytes; each key+pointer entry ≈ 40 bytes; 8,192 ÷ 40 ≈ 200 children per page. Notation "200⁴" means 200 × 200 × 200 × 200 = 1.6 billion. So four levels can index 1.6 billion entries, and a lookup needs only about 4 disk reads.
- *I/Os* here means disk reads.

**Shallow** — Having few levels.

**Page split** — When a leaf is full and a new key arrives, the database allocates a new page and divides the keys between the two.
- *Example from the diagram:* full leaf [10, 15, 20, 25, 30, 35], insert 22: new page gets [25, 30, 35]; old page keeps [10, 15, 20] and receives 22.

**Median / promote** — The *median* is the middle value. *Promoting* a key means copying it up into the parent page so the parent knows how to route to the two pages (here 25 goes up).

**Cascading splits** — If the parent is also full, it must split, and so on up the tree, possibly all the way to the root.

**Lock / lock escalation** — A *lock* stops other work from changing the same data at the same moment (like a "do not disturb" sign). The parent page may need to be locked while a key is promoted, which can make other writers wait; "escalation" means the locking spreads to larger pieces of data.

**Allocate** — Reserve a fresh page of space.

**WAL records for the split** — The split is logged to the write-ahead log first for crash safety. *(WAL explained fully in "2. The Write-Ahead Log (WAL)")*

**Write amplification** — Writing more bytes to storage than the application actually asked to write. A single row update may rewrite a whole 8 KB page, plus the log, plus parents after a split. "10–30×" means the real disk writes are 10–30 times the logical data changed.
- *Why it matters:* extra writes consume disk speed and wear out SSDs.

**Fragmentation** — Pages becoming half-empty or scattered after many splits and deletes, wasting space and slowing scans.

**Defragmentation / VACUUM** — Cleaning-up that reclaims wasted space. PostgreSQL's *VACUUM* command removes dead rows (old versions left by MVCC), tidies index pages, and updates the *visibility map* (a compact record of which pages contain only rows visible to everybody, which lets some queries skip the page). *(MVCC explained fully in "7. MVCC — Multi-Version Concurrency Control")*

**Bloat** — A table or index taking much more disk space than its live data needs.
</details>

The B-Tree is the dominant data structure for storage engines that handle mixed read/write workloads (PostgreSQL, MySQL InnoDB, SQLite, LMDB).

#### B-Tree Properties

A B-Tree of order B satisfies:
- Every node except the root has between ⌈B/2⌉ and B children
- The root has between 2 and B children (or is a leaf)
- All leaves are at the same depth
- Keys within each node are sorted
- For key K in internal node: all keys in the left subtree < K < all keys in the right subtree

**Real-world numbers (PostgreSQL):**
- Page size: 8 KB
- Key + pointer in index page: ~40 bytes
- Fanout (B): 8,192 / 40 ≈ **200 children per internal page**
- At depth 4: 200⁴ = 1.6 billion index entries fit in 4 I/Os from root to leaf

This is why B-Tree indexes are "shallow" — typical production databases have 3–5 levels regardless of data size.

#### Page Splits — The Expensive Write Path

When a leaf page is full and a new key must be inserted:

```
Before split (leaf page full):
┌─────────────────────────────────────────┐
│ Key: 10, 15, 20, 25, 30, 35 (FULL)     │
└─────────────────────────────────────────┘

Insert key=22:
1. Allocate a new page
2. Move upper half of keys to new page:
   Old page: 10, 15, 20
   New page: 25, 30, 35
3. Insert 22 into old page:
   Old page: 10, 15, 20, 22
4. Promote the median key (25) up to parent
5. Parent must insert the promoted key (may itself split → cascading splits)

After split:
┌──────────────────┐   ┌──────────────────┐
│ Key: 10,15,20,22 │   │ Key: 25,30,35    │
└──────────────────┘   └──────────────────┘
                ↑ Parent now has one more key pointing to both pages
```

**Cost of splits:**
- WAL records for the split (before the physical change)
- 2+ page writes (old page + new page + parent page update)
- Lock escalation (parent page may need to be locked to insert promoted key)

**Write amplification in B-Trees:** For every logical write (one row update), multiple pages may be read and written (the data page + potentially parent pages on splits + WAL). For a heavily fragmented table, write amplification can be 10–30×.

**Defragmentation (VACUUM):** PostgreSQL's VACUUM reclaims space from dead rows (old versions under MVCC), rebuilds index pages to reduce fragmentation, and updates the visibility map. Without regular VACUUM, a heavily written table bloats on disk.

### 4. The LSM-Tree in Depth

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**LSM-Tree (Log-Structured Merge-Tree)** — A storage design that collects writes in memory, saves them to disk as sorted never-changed files, and merges those files in the background. *(explained fully in "Importance" and "LSM-Tree Structure" above)*

**HBase, InfluxDB, LevelDB** — More systems built on LSM-Trees. *HBase* is a big-data database that runs on many computers; *InfluxDB* is a database specialised for time-series data (measurements stamped with time, such as sensor readings); *LevelDB* is Google's small LSM storage library. *(RocksDB and Cassandra explained fully in "Importance" above)*

**Data structure: skip list / red-black tree** — Two ways to keep items sorted in memory while still inserting quickly. A *skip list* is a sorted linked list with extra "express lane" shortcuts; a *red-black tree* is a self-balancing tree. You do not need the details: both give fast sorted insert and lookup.

**Big-O: O(log N)** — Cost grows very slowly with the number N of items: doubling the data adds only one extra step. *(explained fully in "B-Tree Structure" above)*

**The pseudo-code block** — Not real runnable code, but "code-like" notes labelled `java`:
- `write(key, value):` — defines an operation named *write* that takes two inputs: the key (identifier) and the value (data).
- `wal.append(key, value)` — calls the *append* action on the object called `wal`: adds the record to the end of the write-ahead log.
- `wal.fsync()` — forces the log to the physical disk (durability guarantee). *(fsync explained fully in "2. The Write-Ahead Log (WAL)")*
- `memtable.put(key, value)` — inserts into the in-memory sorted table.
- `// ...` — a *comment*: text for humans that the computer ignores.
- *Why it matters:* during a write, the only disk work is one sequential append to the WAL. No random disk writes.

**MemTable** — The in-memory sorted table where recent writes wait. *Frozen / immutable* means it is made read-only when full so it can be saved to disk. 64 MB–512 MB is the usual size. Because a fresh MemTable takes over immediately, incoming writes do not have to pause ("no write stall").

**Background thread** — A parallel stream of work that does a job quietly (here, flushing). *(explained fully in "LSM-Tree Structure" above)*

**SSTable (Sorted String Table)** — A file on disk holding key-value pairs sorted by key, written once and never edited ("immutable"). Because it is sorted, you can find a key by binary search, and merging two SSTables is easy.

**SSTable parts** —
- *Data blocks:* the records, grouped into ~4 KB blocks. *Key-value pair:* a key (like `user:001`) with its value (like "Alice").
- *Index block / sparse index:* a short list giving only the first key of each data block ("block 2 starts at user:004"). *Sparse* means it does not list every key, just enough to jump to the right block.
- *Bloom filter:* see below.
- *Metadata block:* facts about the file itself (its level, smallest and largest key, when created).

**Bloom filter** — A compact structure that answers "is key K in this file?" with either "definitely not" or "possibly yes". It never wrongly says "no" for a key that is there, but may occasionally say "yes" for a key that is not (a *false positive*). It is *probabilistic* (it deals in chances, not certainties), and it uses very little memory.
- *Analogy:* a bouncer with a rough guest list who can instantly say "you are definitely not on it", but for "maybe", you must still check the real list.
- *Example numbers:* "~10 bits per key" gives about 1% false positives.
- *Why it matters:* it lets a read skip most files without touching the disk. Without it, a read might need N SSTable reads ("O(N SSTables) disk reads").

**Read amplification** — How many extra reads are needed to answer one read request (for example, checking several files).

**Compaction** — Merging several SSTables into one with a *merge sort* (merging already-sorted lists into one sorted list, like zipping together two sorted decks of cards), keeping only the newest version of each key.
- *Example from the diagram:* `user:001` exists as `Alice_v1` in SST1 and `Alice_v2` in SST2, and only `Alice_v2` survives. (`_v1`, `_v2` mean version 1 and 2.)
- The section title says "Converting Random Reads to Sequential Writes"; more precisely it converts *random writes* into sequential writes (while keeping reads manageable).

**Tombstone** — A marker written for a deleted key. Files cannot be edited, so a delete is a new "this key is gone" record. When compaction meets both the tombstone and the old value, it drops both.

**Compaction strategies** (table) — *Size-Tiered (STCS)*: merge files of similar size together; cheap in writes but uses extra disk space. *Leveled (LCS)*: keep each level under a strict size cap with no overlaps; fewer files to read but much more rewriting. *FIFO* ("first in, first out"): simply delete the oldest files once the data is too big; good only when old data is meant to expire (time-series).
- *Time-series data:* measurements arriving continuously with a timestamp, e.g. temperature every second.

**Write amplification** — Writing more physical bytes than the application wrote. In LSM-Trees one byte may be rewritten at every level during compaction, so total writes are 10–30× the original. *(explained fully in "3. The B-Tree in Depth" above)*
- *SSD wear:* flash memory cells survive only a limited number of rewrites, so heavy write amplification shortens an SSD's life.

**Space amplification** — Using more disk space than the data itself needs. During a compaction the old and new files coexist (up to 2×), and tombstones occupy room until compacted away.
</details>

The LSM-Tree (Log-Structured Merge-Tree) is the engine behind RocksDB, LevelDB, Cassandra (SSTables), HBase, InfluxDB, and many others.

#### The MemTable

The MemTable is an in-memory, sorted data structure (typically a skip list or red-black tree). All writes go to:
1. The WAL (for durability)
2. The MemTable (for fast in-memory access)

```java
// Conceptually:
write(key, value):
    wal.append(key, value)         // Sequential disk write: fast (< 0.1ms)
    wal.fsync()                    // Durability guarantee
    memtable.put(key, value)       // In-memory sorted insert: O(log N)

// No random disk I/O during writes at all!
```

**MemTable size:** Typically 64 MB – 512 MB. When it fills:
1. The current MemTable is frozen (becomes immutable)
2. A new empty MemTable takes over incoming writes (no write stall)
3. A background thread flushes the immutable MemTable to disk as an **SSTable**

#### The SSTable (Sorted String Table)

An SSTable is an **immutable**, sorted file on disk:

```
SSTable structure:
┌────────────────────────────────────────────────────────────────┐
│ Data Blocks (sorted key-value pairs, grouped into 4KB blocks)  │
│  Block 1: [user:001, "Alice"] [user:002, "Bob"] [user:003,...] │
│  Block 2: [user:004, "Dave"]  [user:005, "Eve"] ...           │
│  ...                                                           │
├────────────────────────────────────────────────────────────────┤
│ Index Block (sparse index: one entry per data block)           │
│  Block 1 starts at: user:001                                   │
│  Block 2 starts at: user:004                                   │
│  ...                                                           │
├────────────────────────────────────────────────────────────────┤
│ Bloom Filter (probabilistic: "is key K in this SSTable?")      │
│  Returns: definitely NOT present / possibly present            │
├────────────────────────────────────────────────────────────────┤
│ Metadata Block (SSTable level, key range, creation time)       │
└────────────────────────────────────────────────────────────────┘
```

**Bloom Filter:** A space-efficient probabilistic data structure.
- "Is `user:999` in this SSTable?" → Bloom filter: "NO" → skip the SSTable entirely (save disk I/O)
- "Is `user:001` in this SSTable?" → Bloom filter: "MAYBE" → read the SSTable to confirm
- False positive rate: tunable (e.g., 1% false positives with ~10 bits per key)

Without Bloom filters, every read would need to check every SSTable — O(N SSTables) disk reads. With Bloom filters, only SSTables that plausibly contain the key are read — dramatically reducing read I/O.

#### Compaction — Converting Random Reads to Sequential Writes

As more SSTables accumulate, reads get slower (must check more SSTables). Compaction merges multiple SSTables into one, discarding old versions:

```
Before compaction (Level 0, multiple overlapping SSTables):
  SST1: user:001="Alice_v1"  user:005="Eve_v1"
  SST2: user:001="Alice_v2"  user:003="Charlie_v1"
  SST3: user:003="Charlie_v2" user:007="Grace_v1"

After compaction (merge sort, keep only latest version):
  SST_merged: user:001="Alice_v2"  user:003="Charlie_v2"
              user:005="Eve_v1"    user:007="Grace_v1"

Tombstones (deletes) are applied during compaction:
  SST4: user:005=TOMBSTONE
  After compaction: user:005 is gone (tombstone + Eve_v1 both discarded)
```

**Compaction strategies:**

| Strategy | How | Best for | Trade-off |
|----------|-----|---------|----------|
| **Size-Tiered (STCS)** | Merge SSTables of similar size | Write-heavy; low write amplification | High space amplification (2× data during compaction); read amplification |
| **Leveled (LCS)** | Maintain strict size limits per level, no overlaps within a level | Read-heavy; low space/read amplification | High write amplification (~10–30×) |
| **FIFO** | Delete oldest SSTables when size limit exceeded | Time-series (data expires naturally) | Data loss (just drops old data) |

**Write amplification in LSM-Trees:** Every byte written once to the MemTable may be rewritten multiple times during compaction as data moves from L0 → L1 → L2 → L3. With leveled compaction, write amplification is 10–30×. This accelerates SSD wear.

**Space amplification:** During compaction, the old SSTables and new merged SSTable coexist temporarily — up to 2× space. Tombstones also consume space until compaction removes them.

### 5. B-Tree vs LSM-Tree: The Physics-Based Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**B-Tree / LSM-Tree** — The two storage designs being compared. *(explained fully in "3. The B-Tree in Depth" and "4. The LSM-Tree in Depth" above)*

**Physics-based comparison** — A comparison based on hardware facts (random versus sequential disk access) rather than opinion. *(explained fully in "Importance" above)*

**Read-modify-write on a page** — To change one row in a B-Tree the database must read the whole page, change a bit of it, and write the whole page back.

**Append** — Add at the end. LSM writes only append (to the WAL and MemTable).

**Write / read amplification** — Extra bytes written, or extra files/pages read, compared with what the application needed. *(write amplification explained fully in "3. The B-Tree in Depth"; read amplification in "4. The LSM-Tree in Depth")*

**Space amplification** — Extra disk space used relative to the real data. *(explained fully in "4. The LSM-Tree in Depth" above)* A B-Tree's ~2× comes from pages that are only partly full.

**O(log N) page reads** — Cost grows very slowly as data grows. *(explained fully in "B-Tree Structure" above)*

**Point lookup** — Fetching one specific key ("user 42"). **Range scan** — fetching all keys in a range ("users 100 to 200"). *(range scan explained fully in "B-Tree Structure" above)*

**Bloom filters** — Tiny structures that let an LSM-Tree skip files that cannot contain the key. *(explained fully in "4. The LSM-Tree in Depth" above)*

**Delete semantics** — How deleting works: B-Tree rewrites the page without the row ("in-place"); LSM writes a *tombstone* and cleans up *lazily* (later, during compaction).

**Best workload** — The kind of usage where it shines: B-Trees for read-heavy and *mixed OLTP*; LSM for write-heavy loads and time-series. *(OLTP and time-series explained fully in "Importance" and "4. The LSM-Tree in Depth" above)*

**Examples (PostgreSQL, MySQL, SQLite, Cassandra, RocksDB, HBase)** — Real products using each design. *(explained in "Importance" and "3."/"4." above)*

**Break-even point / write-to-read ratio** — The point at which one design starts beating the other; "4:1" means four writes for every read.
- *Note:* the "Dostoevsky" paper (from Harvard researchers) is about tuning LSM-Trees, and the specific "~4:1" threshold stated here is a rough rule of thumb, not a precise published constant. Real break-even points depend on hardware, key sizes and tuning.

**Harvard / research paper** — Universities publish studies describing experiments; engineers cite them as evidence.

**Notation** — `5-15×` means "five to fifteen times"; `~2×` means "about two times".
</details>

```
┌──────────────────────────┬──────────────────────────────┬──────────────────────────────┐
│ Characteristic           │ B-Tree                       │ LSM-Tree                     │
├──────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│ Write path               │ Read-modify-write on page    │ Append to WAL + MemTable     │
│ Write I/O type           │ Random                       │ Sequential                   │
│ Write amplification      │ 5-15× (page + WAL + splits) │ 10-30× (compaction)          │
│ Read path                │ O(log N) page reads          │ Check MemTable + SSTables    │
│ Read I/O type            │ Random (page lookup)         │ Sequential (SSTable scan)    │
│ Read amplification       │ Low (1 path)                 │ High (must check N levels)   │
│ Space amplification      │ ~2× (free space in pages)   │ 1.1-2× (during compaction)   │
│ Range scan               │ Excellent (linked leaves)    │ Good (sorted within SSTable) │
│ Point lookup             │ Excellent                    │ Good (with Bloom filters)    │
│ Delete semantics         │ In-place (page rewrite)      │ Tombstone (lazy delete)      │
│ Best workload            │ Read-heavy, mixed OLTP       │ Write-heavy, time-series     │
│ Examples                 │ PostgreSQL, MySQL, SQLite     │ Cassandra, RocksDB, HBase    │
└──────────────────────────┴──────────────────────────────┴──────────────────────────────┘
```

**The break-even point:** Research (from the "Dostoevsky" paper from Harvard) shows LSM-Trees outperform B-Trees when the write-to-read ratio exceeds ~4:1. Below that, B-Trees win on read performance.

### 6. Database Indexes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Index** — A separate data structure (usually a B-Tree) that maps a column's values to the rows that contain them, so the database can jump directly to matching rows.
- *Analogy:* the index at the back of a textbook: instead of reading every page to find "photosynthesis", you look it up and go to page 112.
- *Why it matters:* it is typically the biggest speed-up available to a database user.

**Table / row / column** — A table is a grid of records: each *row* is one record and each *column* one attribute (name, email, ...).

**Full table scan** — Reading every row of a table to find matches. Fine for small tables; painfully slow for millions of rows. Also called a *sequential scan* or *Seq Scan*.

**Primary key** — A column (often `id`) whose value is different for every row and uniquely identifies it. *PK* is shorthand for primary key.

**Secondary index** — Any additional index on a column other than the primary key (for instance on `email`).

**Clustered index** — An index in which the table's rows are physically stored in the index itself, in key order (in the leaves). A table can have only one, because rows can only be sorted one way on disk. MySQL InnoDB does this by default with the primary key. PostgreSQL can do a one-time reorder with the `CLUSTER` command but does not keep it ordered afterwards.

**Non-clustered (heap) index** — An index that holds each key plus a pointer to where the row lives in a separate unordered file called the *heap*. *Heap* means rows are stored in no particular order. *TID (tuple identifier) / ROWID* is that pointer, shown as `(page number, position in page)` — `(1,2)` means page 1, slot 2.
- *Example:* looking up `bob@example.com` finds `(1,2)` in the index; then the database fetches heap page 1 and reads slot 2.

**"Double dip"** — With InnoDB, a lookup through a secondary index finds the primary key first, then needs a second traversal of the main B-Tree to get the row: two tree walks instead of one.

**Random I/O** — A jump to a scattered disk page. The heap fetch counts as one. *(explained fully in "Learning Objectives" above)*

**Index-only scan / covering index** — If an index already contains every column the query asks for, the database can answer from the index alone without visiting the table (the heap). That removes the second I/O. An index that includes all needed columns is called *covering*.

**SQL (Structured Query Language)** — The standard language for talking to relational databases. Pieces seen here:
- `SELECT email, name` — "give me these columns".
- `FROM users` — "from the table called users".
- `WHERE user_id = 42` — "only rows where the user_id column equals 42" (a *filter*).
- `;` — ends the statement.
- `-- text` — a *comment*; ignored by the database.
- `CREATE INDEX idx_orders_status_created ON orders(status, created_at);` — build an index named `idx_orders_status_created` on the `orders` table, using the two columns in that order.
- `AND` — both conditions must be true. `>` — greater than. `'2024-01-01'` — a text-written date.

**Composite index** — An index built on two or more columns together, sorted by the first column, then by the second within equal first values (like a phone book sorted by last name, then first name).

**Left-prefix rule** — A composite index on (status, created_at) helps queries that filter on `status` alone, or `status` plus `created_at`, but *not* on `created_at` alone, just as a phone book sorted by last name is useless for finding everyone named "Anna". ✓ and ✗ mean "works" and "doesn't work".

**Equality vs range condition** — *Equality*: `status = 'pending'` (exact match). *Range*: `created_at > '2024-01-01'` (everything after). Put equality columns first: the index first narrows to the "pending" block, then scans that block's dates in order.

**Selectivity / cardinality** — *Cardinality* is the number of distinct values in a column (gender: 2; user_id: millions). *Selectivity* is how much of the table a filter throws away. High cardinality gives high selectivity. An index on a column with just 2 values rarely helps, since each value matches ~50% of rows, and bouncing between index and table for half the data is slower than a straight full scan.
- *Note:* the sentence "Put the most selective column first" in the text is a rule of thumb that is partly self-contradicted by its own example. The more reliable guideline is: equality-filtered columns first, then the range column. Selectivity is the tie-breaker among equality columns.

**Predicate** — A condition in a WHERE clause (such as `status = 'pending'`).

**InnoDB / PostgreSQL / MySQL** — Database products. *(explained fully in "Importance" and "3. The B-Tree in Depth" above)*

**Notation** — `→` ("leads to"); `↑` points at the thing mentioned; `...` means "more".
</details>

An index is a separate data structure that allows the database to find rows without a full table scan.

#### Clustered vs Non-Clustered (Heap) Index

**Clustered index (InnoDB default, PostgreSQL with CLUSTER):**
The table data rows are physically stored in the index itself (in the leaf pages). There is only one clustered index per table (typically the primary key).

```
Clustered B-Tree (InnoDB primary key):
  Leaf page: [PK=1, row data...] [PK=2, row data...] [PK=3, row data...]
                ↑ The actual row is HERE in the index leaf

Lookup by PK: 1 B-Tree traversal → row data directly. Fast.
Lookup by email (secondary index): 2 traversals:
  1. Secondary index B-Tree: find PK for email
  2. Primary B-Tree: look up row by PK (extra step = "double dip")
```

**Non-clustered index (heap table, PostgreSQL default):**
Table data is stored separately (the heap). Indexes contain key + a pointer (TID/ROWID) to the heap location.

```
Heap file (PostgreSQL):
  Page 1: [Row A at (1,0)] [Row B at (1,1)] [Row C at (1,2)]
  Page 2: [Row D at (2,0)] ...

Index on email:
  Leaf: [alice@example.com → (1,0)] [bob@example.com → (1,2)] ...

Lookup by email:
  1. Index B-Tree: find TID for email → (1,2)
  2. Fetch heap page 1 at offset 2 → Row C (one random I/O)
```

**Index-Only Scan (covering index):** If the index contains all columns the query needs, the heap page doesn't need to be fetched. This eliminates the second I/O:

```sql
-- Covering index: (user_id, email, name) on users table
SELECT email, name FROM users WHERE user_id = 42;
-- Index contains user_id, email, name → no heap fetch needed
-- Index-only scan: 1 B-Tree traversal, 0 heap reads
```

#### Composite Indexes and Selectivity

```sql
-- Composite index: (status, created_at) on orders table
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
```

**Left-prefix rule:** This index can satisfy queries on:
- `WHERE status = 'pending'` ✓ (leftmost column)
- `WHERE status = 'pending' AND created_at > '2024-01-01'` ✓ (full composite)
- `WHERE created_at > '2024-01-01'` ✗ (rightmost column alone — can't use index)

**Column order matters:** Put the most selective column first (fewest distinct values? no — most selective = highest cardinality). Put the column used in equality conditions before range conditions:
```sql
-- Query: WHERE status = 'pending' AND created_at > '2024-01-01'
-- Good: index on (status, created_at) → equality on status narrows B-Tree, range on created_at scans within that subset
-- Bad: index on (created_at, status) → range on created_at can't narrow using status
```

**Index selectivity:** The fraction of rows a predicate eliminates. An index on `gender` (2 values) has low selectivity — the database may prefer a full table scan (scanning 50% of rows is faster than 50% of index lookups + heap fetches). An index on `user_id` (millions of unique values) has high selectivity — always useful for point lookups.

### 7. MVCC — Multi-Version Concurrency Control

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrency** — Many users or programs working at the same time. A database must handle many at once without mixing up their changes.

**Lock / blocking** — A *lock* is a "do not touch" sign on data being changed. *Blocking* means being forced to wait because someone else holds a lock.
- *Analogy:* only one person may edit a shared document at a time while others wait.

**MVCC (Multi-Version Concurrency Control)** — Instead of making readers wait for writers, the database keeps several versions of a row. A writer creates a new version; readers keep seeing the older version that was current when they started. Nobody waits.
- *Analogy:* a shared document with version history: you can read last night's version while a colleague is editing the new one.

**Reader / writer** — A reader only fetches data; a writer changes it.

**Tuple** — The formal word for a row (one stored version of it).

**xmin / xmax** — Hidden bookkeeping columns PostgreSQL adds to every row version. `xmin` = ID of the transaction that created this version; `xmax` = ID of the transaction that deleted or replaced it (0 if nobody has: it is current).

**Transaction ID** — A number identifying one transaction; larger numbers are newer.

**INSERT / UPDATE / SET** — `INSERT` creates a row; `UPDATE user SET name="Alicia" WHERE id=1` changes the `name` column of row 1.
- *Why it matters in MVCC:* an UPDATE never overwrites. It marks the old version dead (sets xmax=200) and writes a new version (xmin=200).

**Timeline reading** — At T=3, transaction 300 began before the update committed, so it still sees "Alice". At T=4, transaction 400 began after the commit and sees "Alicia".
- *Note:* the text says "TXN 300 started before TXN 200". Transaction IDs are handed out in order of start, so what actually matters is whether transaction 200 had *committed* before 300's snapshot was taken, not which ID is larger.

**Snapshot / snapshot isolation** — A *snapshot* is a frozen view of "which transactions had committed" at one instant. Under *snapshot isolation* each transaction reads only that view, so it never sees half-done work by others.
- *Analogy:* taking a photograph of the whiteboard before anyone starts rewriting it.

**Consistent read** — A read showing the data as of one single moment, with no mix of old and new.

**Long-running analytical query** — A big question that takes minutes or hours to run (see OLAP). MVCC lets it run without stopping OLTP writes. *(OLTP/OLAP explained fully in "Importance" above)*

**Dead tuples / table bloat** — Old row versions nobody can see any more are *dead*. Until cleaned they take up disk space, making tables and indexes bigger and slower. *VACUUM* is PostgreSQL's cleaner. *(bloat and VACUUM explained fully in "3. The B-Tree in Depth" above)*

**Undo log (MySQL InnoDB)** — A separate place where old row versions are kept, instead of leaving them inside the table as PostgreSQL does.

**Last-writer-wins (LWW)** — When two conflicting updates arrive, the one with the later timestamp is kept and the other discarded. Cassandra's approach: simple, but can lose an update.

**Timestamp-based reconciliation** — Using timestamps to decide which version is right.

**FoundationDB / optimistic concurrency control** — FoundationDB is a distributed database from Apple. *Optimistic* concurrency assumes conflicts are rare: transactions proceed without locks and, at the end, are rejected and retried if they did conflict.

**Notation** — `{id=1, name="Alice", ...}` writes one row as name=value pairs; `←` marks a comment on a line.
</details>

MVCC allows readers and writers to operate simultaneously without blocking each other. Instead of locking rows being read, the database maintains multiple versions of each row.

**How PostgreSQL implements MVCC:**

Every row (tuple) has two system columns:
- `xmin`: Transaction ID that created this row version
- `xmax`: Transaction ID that deleted/updated this row version (0 if still current)

```
Timeline:
  T=1: INSERT user (id=1, name="Alice")
       Row: {id=1, name="Alice", xmin=100, xmax=0}

  T=2: UPDATE user SET name="Alicia" WHERE id=1
       Old row: {id=1, name="Alice",  xmin=100, xmax=200}  ← marked dead
       New row: {id=1, name="Alicia", xmin=200, xmax=0  }  ← new version

  T=3: Transaction 300 reads user id=1 (started before T=2 committed)
       Sees: name="Alice" (xmax=200, but TXN 300 started before TXN 200)
       
  T=4: Transaction 400 reads user id=1 (started after T=2 committed)
       Sees: name="Alicia" (latest committed version)
```

**Snapshot isolation:** Each transaction reads from a "snapshot" of the database at the start of the transaction. It sees only rows committed before its snapshot was taken. Writers create new row versions; old versions persist for readers that might need them.

**Benefits:**
- Readers never block writers; writers never block readers
- Long-running analytical queries don't block OLTP writes
- Consistent reads without taking locks

**Cost — table bloat:** Dead row versions accumulate until VACUUM reclaims them. A table with heavy UPDATE/DELETE workload that isn't VACUUMed regularly bloats — both disk space and B-Tree index pages fill with dead pointers.

**MVCC in other databases:**
- **MySQL InnoDB:** Stores old versions in a separate "undo log" (not in-place like PostgreSQL)
- **Cassandra:** No traditional MVCC — uses a last-writer-wins (LWW) with timestamp-based reconciliation
- **FoundationDB:** Uses MVCC with optimistic concurrency control

### 8. The Buffer Pool (Buffer Cache)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache** — A fast storage area keeping copies of data you are likely to need again, so you avoid slow trips to the original. *(explained fully in "Disk I/O: The Fundamental Constraint" above)*

**Buffer pool (buffer cache)** — The database's own cache in RAM for disk pages. Reads and writes go through it. It sits between the storage engine and the operating system's own page cache.
- *Analogy:* the stack of files you keep on your desk instead of walking to the filing cabinet each time.

**Page** — A fixed-size block (e.g. 8 KB) of disk data. *(explained fully in "1. The Page — The Universal Unit of I/O")*

**Clean / dirty pages** — A *clean* page in the pool is identical to what is on disk. A *dirty* page has been modified in RAM and not yet written back. Dirty pages are protected by the WAL until flushed.

**Hash table** — A structure that finds an item almost instantly by calculating where it must be from its name/number. The pool uses one to see if page P is in memory.

**Hit / miss** — A *hit* means the page was already in the cache (fast, no disk read). A *miss* means it had to be read from disk first (slow).

**Checkpointer** — Background process that periodically writes dirty pages out. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**WAL buffer, fsync** — The in-memory staging area for log records, and the command that forces them to disk. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Eviction / replacement policy** — The cache is finite, so to load a new page an old one must be *evicted* (thrown out). The *policy* decides which one:
- **LRU (Least Recently Used)** — evict the page unused for the longest time. Weakness: one big full-table scan touches every page once and pushes out all the genuinely hot ones.
- **Clock** — a cheaper approximation of LRU: pages sit on a circular "clock face" with a use-flag bit; a hand sweeps round, clearing flags and evicting pages whose flag is already clear.
- **ARC (Adaptive Replacement Cache)** — balances "recently used" and "frequently used" automatically. Used by ZFS (a file system) and some databases.

**Sizing the buffer pool** — Config settings in the three systems:
- `shared_buffers = 25% of RAM` (PostgreSQL; it also relies on the OS cache).
- `innodb_buffer_pool_size = 70-80% of RAM` (MySQL InnoDB).
- `block_cache_size` (RocksDB's block cache).
- Settings are written `name = value`.

**RAM percentage** — Share of the machine's memory set aside, e.g. 25% of a 64 GB machine is 16 GB.

**Working set** — The pages used frequently during normal operation (the "hot" data). If the working set fits in the pool, almost every access is a hit.

**Hit rate** — `hits ÷ (hits + misses)`. With 990 hits and 10 misses: 990 ÷ 1000 = 99%.
- *Why it matters:* the chapter calls it the single most important database metric. A *metric* is a measured number you watch to judge health.

**`SELECT * FROM pg_stat_bgwriter;` and `pg_buffercache`** — `SELECT *` means "all columns". `pg_stat_bgwriter` and `pg_buffercache` are built-in PostgreSQL *views* (read-only virtual tables) with statistics about checkpoint/background-writer activity and about what is currently in the buffer pool.

**Targets: >99%, <95%, <90%** — Rules of thumb for OLTP databases: above 99% is healthy; below 95% add memory or shrink the working set; below 90% expect severe slowness. *OLTP explained fully in "Importance" above.*

**"Double-buffer"** — PostgreSQL pages can sit in both its own pool and the OS page cache, so the same data may be cached twice. *(OS page cache explained fully in "Prerequisites" above)*

**Notation** — `→` leads to, `×`/`%` multiply/percent, `—` aside.
</details>

The buffer pool is the database's own memory cache for disk pages. It sits between the storage engine and the OS.

```
Database Memory Layout:
┌─────────────────────────────────────────────────────────┐
│ Buffer Pool (configured: e.g., 75% of RAM)              │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐             │
│  │ P1  │ │ P2  │ │ P3  │ │ P4  │ │ P5  │ ... (pages) │
│  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘             │
│  Clean pages: matches on-disk content                   │
│  Dirty pages: modified, not yet written to disk         │
└─────────────────────────────────────────────────────────┘

Read path:
  Request for page P:
    Buffer pool lookup (hash table): HIT → return page (no disk I/O)
    Buffer pool lookup: MISS → read from disk → store in buffer pool → return

Write path:
  Modify page P in buffer pool (now "dirty")
  Write WAL record to WAL buffer + fsync (durability)
  Dirty page flushed to disk by background checkpointer (later, batched)
```

**Buffer pool replacement policies:**
- **LRU (Least Recently Used):** Evict the page accessed longest ago. Simple but suffers from sequential scans (a full table scan evicts all hot pages)
- **Clock (LRU approximation):** Circular buffer with reference bits — faster than pure LRU
- **ARC (Adaptive Replacement Cache):** Balances recency and frequency; used by ZFS, some databases

**Sizing the buffer pool:**
```
PostgreSQL: shared_buffers = 25% of RAM (OS page cache handles the rest)
MySQL InnoDB: innodb_buffer_pool_size = 70-80% of RAM
RocksDB: block_cache_size = whatever RAM is available after other needs

Working set: The pages frequently accessed. If working set fits in buffer pool:
  Hit rate → 99%+, near-memory performance
If working set exceeds buffer pool:
  Hit rate drops, performance collapses (disk I/O for most queries)
```

**Buffer pool hit rate** is the single most important metric for database performance:
```
hit_rate = buffer_pool_hits / (buffer_pool_hits + buffer_pool_misses)

PostgreSQL query:
SELECT * FROM pg_stat_bgwriter;  -- checkpoints, buffers written
SELECT * FROM pg_buffercache;    -- current buffer pool state

Target: hit_rate > 99% for OLTP workloads
Below 95%: add RAM or reduce working set size
Below 90%: severe performance degradation expected
```

### 9. Column-Oriented Storage (OLAP)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**OLAP vs OLTP** — OLAP: few big analytical questions over lots of data. OLTP: many small transactions on single rows. *(both explained fully in "Importance" above)*

**Row-oriented storage** — All the values of one row sit together on disk: `[id, user_id, amount, region, ...]`. Great when you need a whole row at once (OLTP). B-Trees and LSM-Trees both store rows this way.

**Column-oriented (columnar) storage** — All the values of one column sit together: all `amount`s together, all `region`s together.
- *Analogy:* rows are index cards for each customer; columns are separate lists, one for all the names, one for all the ages. For "average age" you read only the ages list.

**Analytics / aggregate query** — Questions that summarise lots of data. In the example SQL:
- `AVG(amount)` — compute the average of the `amount` column.
- `GROUP BY region` — compute it separately per region.
- `WHERE created_at > NOW() - INTERVAL '30 days'` — `NOW()` is the current time; `INTERVAL '30 days'` is a 30-day span; so "created within the last 30 days".
- `FROM orders`, `SELECT`, `WHERE` and `--` comments. *(explained fully in "6. Database Indexes" above)*

**Wasted I/O** — Reading data from disk only to discard it. With 50 columns and 3 needed, 47 columns are read for nothing (the text says 48, counting loosely). Across 1 billion rows ("1B") this is huge.

**Contiguous** — Stored side by side in one unbroken run.

**Parquet, Apache Arrow, ClickHouse, Redshift, BigQuery** — *Parquet*: a very common columnar file format. *Apache Arrow*: a columnar in-memory data format. *ClickHouse*: an open-source analytics database. *Amazon Redshift* and *Google BigQuery*: cloud analytics warehouses.

**Benefits** —
1. *I/O reduction:* read only the 3 needed columns = 3/50 = 6% of the data.
2. *Compression:* making data smaller on disk. A column contains similar values, which compress far better. *Run-length encoding* stores "shipped ×1,000" instead of the word 1,000 times. *Homogeneous* = all the same kind.
3. *Vectorised execution:* the CPU processes whole arrays of same-type values with *SIMD* (Single Instruction, Multiple Data) instructions that do the same operation on several numbers at once. *AVX* is Intel/AMD's family of such instructions. *Struct* is a program's grouped record of fields (the thing it must unpack in row stores).
- *Note:* the text says "summing 256 doubles in one AVX instruction". A 256-bit AVX register holds only 4 doubles (64-bit numbers), or 8 with AVX-512; the 256 refers to bits, not numbers. The idea (several values per instruction) is still right.

**Why columnar is bad for OLTP** — Inserting a single row requires touching one file per column (N writes), and updating a row rewrites pieces of many column files. It is built for large batch appends and scans, not for frequent single-row changes.

**Random-write / append-heavy** — Random writes land at scattered places; append-heavy workloads add to the end.
</details>

Row-oriented storage (B-Tree, LSM-Tree) stores all columns of a row together. This is optimal for OLTP (read/write whole rows). It is terrible for analytics.

**The analytics problem:**
```sql
-- Analytical query: average order amount by region, last 30 days
SELECT region, AVG(amount)
FROM orders
WHERE created_at > NOW() - INTERVAL '30 days'
GROUP BY region;

-- This query reads only: region, amount, created_at
-- But row-oriented storage forces reading: ALL columns per row
-- In a table with 50 columns: 48 columns read and discarded per row
-- If orders table has 1B rows: massive wasted I/O
```

**Columnar storage (Parquet, Apache Arrow, ClickHouse, Redshift, BigQuery):** Stores each column as a contiguous file on disk:

```
Row store (each row is contiguous):
  [id=1, user_id=42, amount=50.00, region="US",  created_at=2024-01-01, status="shipped", ...]
  [id=2, user_id=99, amount=12.50, region="EU",  created_at=2024-01-02, status="pending", ...]

Column store (each column is contiguous):
  id column:         [1][2][3][4]...(1B values)
  user_id column:    [42][99][7][...]
  amount column:     [50.00][12.50][99.99][...]  ← Query reads only this
  region column:     ["US"]["EU"]["US"]["..."]   ← And this
  created_at column: [2024-01-01][2024-01-02]... ← And this
  status column:     ["shipped"]["pending"]...   ← NOT read (not in query)
```

**Benefits of columnar storage:**
1. **I/O reduction:** Only read columns referenced in query — 3 of 50 columns = 6% of data
2. **Compression:** A column has homogeneous data type (all numbers, all strings of similar format) — compresses 5–20× better than mixed-row data (e.g., run-length encoding for `status` with few distinct values)
3. **Vectorized execution:** CPU can apply SIMD instructions on arrays of homogeneous values (e.g., summing 256 doubles in one AVX instruction) rather than extracting fields from heterogeneous row structs

**Column storage is terrible for OLTP:**
- Inserting one row requires writing to N column files (one per column)
- Updating one row requires rewriting multiple column files
- Optimized for append-heavy analytics, not random-write transactional workloads

---

## Step-by-Step Execution

### A Write in PostgreSQL: From SQL to Disk

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**SQL statement** — A command in the database language. `UPDATE orders SET status='shipped' WHERE order_id=99;` means: in the `orders` table, find the row whose `order_id` column is 99, and change its `status` column to the text "shipped". `UPDATE` changes rows, `SET` names the new values, `WHERE` picks which rows. *(SQL explained fully in "6. Database Indexes" above)*

**Parser / parse tree** — The *parser* reads the SQL text and checks it is valid, converting it into a structured internal form called a *parse tree* (like diagramming a sentence into subject, verb, object).

**Planner (query planner)** — The part of the database that decides *how* to carry out the request most cheaply: use an index or scan the whole table, which order to do things in. The chosen how-to is the *query plan*. *Index scan* means "look the row up through an index".

**Buffer pool read (HIT / MISS)** — Look in the RAM cache of pages first. HIT: already there, no disk access. MISS: read the page from disk (a *random I/O*, ~100 µs on an SSD; a µs is a millionth of a second) and keep it in the pool. *(buffer pool, hit and miss explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Row-level lock** — A "do not touch" sign on just one row, so two transactions cannot change the same row simultaneously while others can still change different rows. *(lock explained fully in "7. MVCC")*

**MVCC new row version** — PostgreSQL does not overwrite the old row: it sets `xmax` on the old version to the current transaction ID (marking it "dead to future readers") and writes a new version with `xmin` = current transaction and `xmax=0`. *(explained fully in "7. MVCC — Multi-Version Concurrency Control")*

**VACUUM'd space** — Space inside a page freed earlier by the cleaner process, reusable for new row versions.

**WAL write** — The change is described in a log record `{LSN=xyz, txn=current, table=orders, page=1043, old_row=..., new_row=...}` and added to the WAL buffer (RAM staging area). *(WAL, LSN, buffer explained fully in "2. The Write-Ahead Log (WAL)")*

**COMMIT** — The command that finishes a transaction and makes its changes permanent. Here: write a COMMIT record, run `fsync()` so the WAL is on disk (**the durability point**), release the lock, then tell the client `UPDATE 1` (meaning "1 row was updated"). "< 1ms for NVMe" means it takes under one millisecond on a fast SSD.

**Client** — The application that sent the SQL.

**Background processes (async)** — Work done later, without making the user wait (*asynchronous*, "async").
- *Checkpointer:* periodically writes modified ("dirty") pages to disk.
- *Autovacuum:* an automatic cleaner that removes dead row versions (the "xmax'd" ones) so the table doesn't swell.

**Total time 1–5 ms** — The whole write normally completes in a few thousandths of a second when the disk is an NVMe SSD and the needed pages are already cached ("hot").

**Notation** — `→` means "turns into" ("SQL → parse tree"); `←` marks a comment; `...` means "details omitted"; `txn` is short for transaction.
</details>

```
SQL: UPDATE orders SET status='shipped' WHERE order_id=99;

Step 1: Parse & Plan
  Parser: SQL → parse tree
  Planner: choose index scan on (order_id) → fetch page containing order 99

Step 2: Buffer Pool Read
  Check buffer pool for the page containing order_id=99
  HIT: page already in memory (no disk I/O)
  MISS: read page from disk into buffer pool (1 random I/O: ~100µs)

Step 3: Lock Acquisition
  Acquire row-level lock on the row with order_id=99

Step 4: MVCC — Create New Row Version
  Mark current row: xmax = current_transaction_id (now "dead" to future readers)
  Create new row version in the page: {order_id=99, status='shipped', xmin=current_txn, xmax=0}
  If no free space in page: request new page or use VACUUM'd space

Step 5: WAL Write
  WAL record: {LSN=xyz, txn=current, table=orders, page=1043, old_row=..., new_row=...}
  Append to WAL buffer (memory)

Step 6: COMMIT
  Write COMMIT record to WAL buffer
  fsync() WAL buffer to disk  ← DURABILITY POINT (< 1ms for NVMe)
  Release row lock
  Return "UPDATE 1" to client

Step 7: Background Processes (async)
  Checkpointer: periodically flushes dirty buffer pool pages to disk
  Autovacuum: reclaims dead row versions (old xmax'd rows)

Total time: typically 1-5ms for simple OLTP with NVMe SSD and hot buffer pool
```

---

## Deep Dive

### RocksDB — The Universal Embedded Storage Engine

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RocksDB** — A storage engine packaged as a library: other programs include it inside themselves to store data on disk, rather than running it as a separate server. That is what *embedded* means. Created at Facebook as a fork (modified copy) of Google's LevelDB. It is an LSM-Tree engine. *(LSM explained fully in "4. The LSM-Tree in Depth" above)*

**Systems that embed it** —
- *Kafka:* a message/event streaming platform. *Note:* Kafka itself does not use RocksDB for its logs (it writes append-only log segments, which is the sequential-write principle the text refers to). Only *Kafka Streams*, a separate Kafka library for processing data, uses RocksDB for local state.
- *MyRocks:* MySQL with RocksDB as the storage engine, chosen for write-heavy loads.
- *TiKV:* a distributed key-value store (data stored as simple key → value pairs on many computers) that underlies *TiDB*, a distributed SQL database.
- *CockroachDB:* a distributed SQL database. Early versions used RocksDB; now its own *Pebble*, a rewrite in *Go* (a programming language made by Google).
- *Flink state backends:* *Apache Flink* is a system for processing continuous streams of data; a "state backend" is where it keeps its working memory, and RocksDB is a common choice.

**Tuning / knobs** — *Tuning* is adjusting settings to match a workload; settings are called *knobs*.

**Configuration lines (`name = value`, `//` comment)** — `//` begins a human-readable comment. Each line sets one option:
- `write_buffer_size = 64 MB` — size of the MemTable before it is flushed.
- `max_write_buffer_number = 3` — how many MemTables may exist at once (the active one plus frozen ones waiting to flush).
- `level0_file_num_compaction_trigger = 4` — start compacting Level 0 into Level 1 when 4 files have piled up.
- `target_file_size_base = 64 MB` — the intended size of each SSTable file.
- `max_bytes_for_level_base = 256 MB` — the capacity of Level 1; deeper levels are multiples of it.
- `block_cache = 512 MB` — memory for caching file blocks (like a buffer pool) with LRU eviction.
- `bloom_filter_bits_per_key = 10` — 10 bits per key in each Bloom filter gives about 1% false positives.
- `compression = LZ4` — shrink each block with *LZ4*, a very fast compression method.
- *Note:* these names are simplified for teaching. Real RocksDB option names differ slightly (for example the Bloom filter is set through a "filter policy").

**Write stall** — When background compaction cannot keep up, RocksDB deliberately slows or pauses all writes so the pile of unmerged files stops growing. Users see a sudden spike in write latency (delay). Giving compaction more parallel threads and a larger disk-speed budget prevents it. *(SSTables, compaction and levels explained fully in "4. The LSM-Tree in Depth" above)*

**Compaction parallelism / I/O budgets** — How many compaction jobs run at once, and how much disk bandwidth they are allowed to use.
</details>

RocksDB (Facebook's fork of LevelDB) is the storage engine embedded in many modern systems:
- **Kafka** (log segment management uses similar sequential append principles)
- **MyRocks** (MySQL with RocksDB backend for write-heavy workloads)
- **TiKV** (distributed key-value store underlying TiDB)
- **CockroachDB** (early versions used RocksDB; now Pebble, their Go rewrite)
- **Flink state backends**

**RocksDB tuning is a discipline in itself:**
```
// Key configuration knobs:
write_buffer_size = 64 MB           // MemTable size before flush
max_write_buffer_number = 3         // Number of MemTables (current + immutable)
level0_file_num_compaction_trigger = 4  // Trigger L0→L1 compaction
target_file_size_base = 64 MB       // SSTable target size
max_bytes_for_level_base = 256 MB   // L1 max size
block_cache = 512 MB                // LRU block cache (like buffer pool)
bloom_filter_bits_per_key = 10      // ~1% false positive rate
compression = LZ4                   // Per-block compression
```

**Write stall:** If compaction can't keep up with write rate (L0 files accumulate faster than they can be compacted), RocksDB throttles or **stalls** writes — all writes pause until compaction catches up. This manifests as a sudden spike in write latency. Tuning compaction parallelism and I/O budgets prevents stalls.

### WAL Modes and Performance Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**WAL / fsync / durability** — The log written before a change, the command forcing it to disk, and the promise that saved data survives crashes. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Trade-off** — Getting something good by giving up something else. Here: more speed in exchange for a risk of losing recent data.

**`synchronous_commit` (PostgreSQL)** — A setting for when the database tells the client "committed":
- `on` (default): wait for the WAL to be fsynced to disk. Safe; about 1 ms.
- `remote_write`: also send the WAL to a *standby* (a backup copy of the database that follows the main one) but wait only until the standby has received it, not until it is on disk. A little faster; tiny risk if the standby crashes.
- `local`: only the main machine's (*primary's*) disk is waited for, not the standby's. Faster.
- `off`: don't wait for fsync at all. Fastest. If the machine crashes you may lose the last few commits (the text says up to 200 ms; *`wal_writer_delay`* is a setting for how often the background log writer runs, default 200 ms, and the PostgreSQL docs say the loss window can be up to about three times that). The database itself is *not* corrupted, only recent commits vanish.

**Primary / standby / replication** — The *primary* is the main database machine handling writes; a *standby* is a copy that continuously receives the primary's changes (*replication*), ready to take over.

**MySQL `innodb_flush_log_at_trx_commit`** — InnoDB's equivalent knob:
- `1`: fsync at every commit. Safe (default).
- `2`: write to the OS's memory buffer at commit; the OS saves it to disk about once per second. Survives a crash of MySQL alone, but an OS or power crash loses up to ~1 second.
- `0`: write to MySQL's own buffer and flush once per second. A crash of MySQL itself can lose up to ~1 second.

**Latency numbers** — *fsync latency* is how long one forced save takes: ≈20–100 µs on NVMe (µs = millionth of a second), ≈200 µs on SATA SSD, ≈5–10 ms on HDD. Since commits wait for fsync, one at a time you can only do 1 ÷ latency per second: 1 s ÷ 100 µs = 10,000 commits/s; 1 s ÷ 10 ms = 100 commits/s. "≈" means about.

**Group commit** — Many transactions sharing one fsync. If 1,000 commit in the same window, each pays only 1/1,000 of the cost. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**OS buffer / crash** — The OS's memory staging area for file writes; lost if the whole machine loses power.
</details>

```
PostgreSQL synchronous_commit settings:
  on (default): fsync WAL on commit. Durable. ~1ms latency.
  remote_write:  WAL written to standby but not fsync'd. Faster. Risk: 1 commit loss on standby crash.
  local:         Only local WAL fsync'd, not standby. Fastest. Risk: 1 commit loss on primary crash.
  off:           No fsync. Fastest. Risk: up to wal_writer_delay (200ms) of commits lost on crash.

MySQL InnoDB:
  innodb_flush_log_at_trx_commit=1:  fsync on commit (default, durable)
  innodb_flush_log_at_trx_commit=2:  Write to OS buffer, OS flushes per second. 1 second data loss on OS crash.
  innodb_flush_log_at_trx_commit=0:  Write to buffer, flush per second. 1 second data loss on any crash.
```

**The performance impact of `fsync`:**
- NVMe SSD: fsync latency ≈ 20–100 µs → supports ~10,000–50,000 commits/second
- SATA SSD: fsync latency ≈ 200 µs → supports ~5,000 commits/second
- HDD: fsync latency ≈ 5–10 ms → supports ~100–200 commits/second

This is why "group commit" is so important: if 1,000 transactions commit within the same fsync window, the fsync cost is shared across all 1,000.

---

## Real-World Example

### Why Cassandra Beat PostgreSQL at 1M Writes/Second

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**IoT (Internet of Things)** — Everyday physical devices (thermostats, factory sensors, cars) connected to the Internet and sending data. An *IoT platform* collects and stores that data.

**Sensor reading / time-series** — One measurement from a device (like a temperature), stamped with a time. Millions of devices produce a never-ending stream. *(time-series explained fully in "4. The LSM-Tree in Depth" above)*

**1M writes/second ("1 million per second")** — A very high write rate, a typical stress test.

**Insert** — Add a brand-new row. A *fresh insert* is not an update of an old row.

**Write throughput / MB/s, GB/s** — How much data is written per second. 1M inserts × ~200 bytes = 200,000,000 bytes/s = 200 MB/s. If each insert caused a full 8 KB page write: 1M × 8 KB = 8 GB/s, which no disk can do. *(throughput explained fully in "Disk I/O: The Fundamental Constraint")*

**Sequential vs random I/O; B-Tree; LSM-Tree; WAL; MemTable; SSTable; buffer pool; checkpointer** — All defined earlier. *(see "Learning Objectives", "3.", "4.", "2." and "8." above)* In short: B-Tree inserts scatter writes to many pages; LSM-Tree inserts only append to the log and memory and later flush big sorted files.

**Index maintenance** — Updating the index every time rows are added.

**Contention** — Many workers competing for the same resource, so they spend time waiting. Here: many writers all needing the same top-of-tree pages.

**Root pages / propagating page splits** — The upper levels of a B-Tree are touched by every insert; when splits happen below, their effects ripple upward through those same busy pages. *(page splits explained fully in "Page Splits — The Expensive Write Path")*

**Aurora PostgreSQL / sharding** — *Amazon Aurora PostgreSQL* is Amazon's cloud database compatible with PostgreSQL. *Sharding* means splitting a table across several machines, each holding part of the rows. The quoted 200–300K inserts/s limit is an illustrative figure, not a benchmark you can rely on.

**Linear horizontal scaling** — Adding more machines ("nodes") increases capacity in direct proportion: each Cassandra node handles ~100–150K writes/s, so 7 nodes ≈ 1M/s. *Horizontal* means adding machines; *vertical* means making one machine bigger.

**Node** — One computer in a cluster (group) of cooperating computers.

**"Physics-based answer"** — An answer grounded in hardware behaviour. *(explained fully in "Importance" above)*
</details>

**Context:** A time-series IoT platform receiving 1 million sensor readings per second, each row being a fresh insert.

**PostgreSQL with B-Tree:**
```
1M inserts/second:
  Each insert: find leaf page, write new row, update indexes, write WAL
  Random I/O pattern (rows go to various pages based on primary key hash)
  WAL writes: 1M × ~200 bytes = 200 MB/s WAL throughput (sequential — OK)
  Data page writes: 1M × ~8KB (page-level) = 8 GB/s... impossible on any disk
  (Actually: buffer pool absorbs most; checkpointer flushes in background)
  
Real limit: B-Tree index maintenance under 1M insert/sec causes contention
  at the index root pages (many writers competing for the same upper B-Tree
  pages to propagate page splits). Aurora PostgreSQL with sharding maxes at
  ~200-300K inserts/sec before write amplification becomes critical.
```

**Cassandra with LSM-Tree:**
```
1M inserts/second:
  Each insert: WAL append + MemTable in-memory write
  WAL: 200 MB/s sequential write (fine for NVMe)
  MemTable: in-memory, no disk I/O
  Flush (every ~64MB): sequential write of full SSTable to disk

  Disk I/O for inserts: ONLY the WAL + periodic SSTable flushes
  No random writes during inserts at all!
  
Result: Linear horizontal scaling. Each Cassandra node handles ~100-150K 
writes/sec. 7 nodes = 1M writes/sec. Add nodes to scale.
```

This is the physics-based answer to "why Cassandra for write-heavy workloads."

---

## Failure Scenarios

### Scenario 1: Buffer Pool Eviction Storm

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A walk-through of how a system breaks, so you can recognise and prevent it.

**Buffer pool, hit rate, hot working set, eviction** — The database's RAM cache of pages; the share of page requests it can answer from memory; the pages in everyday use; and the removal of pages to make room. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**RAM sizes** — "64GB RAM, buffer_pool=48GB, working set=45GB" means a 64-gigabyte machine gives 48 GB to the cache, and the pages in everyday use total 45 GB, so they fit.

**Analyst / `SELECT * FROM events;`** — A person running analysis. `SELECT *` means "all columns"; with no `WHERE` it returns every row of the 500 GB `events` table.

**Full table scan** — Reading the entire table sequentially. Every page it passes is loaded into the pool, pushing the useful "hot" pages out. *(explained fully in "6. Database Indexes" above)*

**Eviction storm** — A wave of evictions that wipes the cache of useful data, so every normal query suddenly misses.

**Numbers** — Hit rate 99% → 40%: the share of requests answered from memory falls drastically. Latency: a disk read is ~100 µs (NVMe) versus ~100 ns for memory (a nanosecond is a billionth of a second; so 1,000× slower). The query latency rises from 0.5 ms to 50 ms ("100× degradation"). *Timeouts* are requests that give up after waiting too long: error rate climbs 0% → 30%. *(units explained fully in "Disk I/O: The Fundamental Constraint")*

**OLTP vs OLAP** — Quick-transaction workload versus big-analysis workload; mixing them on one database is the root cause. *(explained fully in "Importance" above)*

**Fixes** —
1. *Read replica:* a copy of the database that only serves reads and is kept in sync with the main one; run analytics there so the main database is untouched.
2. *Ring buffer:* PostgreSQL already limits big sequential scans to a small circular portion of the pool, which is why they don't evict as much as in other systems. `pg_prewarm` is an extension to reload chosen tables into the cache. `effective_cache_size` only tells the planner how much cache exists (a hint), it does not allocate memory.
3. *InnoDB "young/old" zones:* InnoDB's LRU list is split into a young (hot) and old (new arrivals) region so scanned pages must prove themselves before replacing hot ones.
4. *Columnar store (Redshift, BigQuery):* a separate analytics system. *(explained fully in "9. Column-Oriented Storage (OLAP)")*

**MySQL InnoDB, Redshift, BigQuery** — Products. *(explained fully in "3." and "9." above)*
</details>

```
OLTP database: 64GB RAM, buffer_pool=48GB, hot working set=45GB (fits comfortably)

Analyst runs: SELECT * FROM events; (table is 500GB, not in buffer pool)
Full table scan reads every page in sequence → evicts hot OLTP pages from buffer pool

OLTP hit rate drops: 99% → 40%
Every OLTP query now hits disk: 100µs (NVMe) instead of 100ns (memory)
OLTP latency: 0.5ms → 50ms (100× degradation)
OLTP error rate (timeouts): 0%  → 30%

Fix:
  1. Separate OLAP and OLTP databases (read replica for analytics)
  2. PostgreSQL ring buffer for sequential scans (pg_prewarm, effective_cache_size hints)
  3. MySQL InnoDB buffer pool LRU "young" zone — sequential scans use "old" zone, don't evict hot pages
  4. Columnar store (Redshift, BigQuery) for analytics — separate system entirely
```

### Scenario 2: LSM-Tree Write Stall Under Compaction Debt

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**LSM-Tree, RocksDB, compaction, write stall** — The write-buffering storage design, the engine using it, the background merging, and the forced pause in writes. *(explained fully in "4. The LSM-Tree in Depth" and "RocksDB — The Universal Embedded Storage Engine" above)*

**Compaction debt** — Unmerged files piling up because merging is slower than writing, like unpaid bills.

**Sustained heavy write load** — Writes arriving continuously at a high rate.

**MB/sec** — Megabytes per second. Writes at 500 MB/s versus compaction at 200 MB/s means a backlog grows by 300 MB each second.

**L0 files** — Level-0 SSTables. Their count (4 → 8 → 12 → 20) is the warning gauge. At the threshold (20 in this example) RocksDB blocks writes. *(levels explained fully in "LSM-Tree Structure" above)* *Note:* real RocksDB first *slows* writes at a "slowdown" trigger (default 20) and fully *stops* them at a higher "stop" trigger (default 36).

**Application behaviour** — Writes return an *error* or *hang* (wait without finishing) until compaction catches up.

**Fixes** —
1. `max_background_compactions = 8` — allow up to 8 compaction jobs at once, using all CPU cores. (Newer RocksDB versions use `max_background_jobs` instead.) *CPU = the processor.*
2. Raise the compaction *I/O rate limit* (how much disk bandwidth compaction may use).
3. *Throttle* (deliberately limit) the application's write rate to what compaction can sustain.
4. Switch to *tiered* (size-tiered) compaction, which rewrites data less. *(compaction strategies explained fully in "4. The LSM-Tree in Depth")*
5. Faster NVMe storage — compaction is *I/O bound* (its speed is limited by disk speed, not CPU).
</details>

```
RocksDB under sustained heavy write load:
  Writes: 500 MB/sec
  Compaction throughput: 200 MB/sec (can't keep up)
  
L0 file count grows: 4 → 8 → 12 → 20 files (threshold=20)
  At 20 L0 files: RocksDB triggers write stall
  All writes blocked until compaction reduces L0 to < 20 files
  
Application: all writes return error or hang
Duration: could be minutes under severe compaction debt

Fix:
  1. Increase compaction threads: max_background_compactions = 8 (use all CPU)
  2. Set compaction I/O rate limit higher
  3. Throttle write rate to sustainable level (match write rate to compaction capacity)
  4. Use tiered compaction for write-heavy workloads (lower write amplification)
  5. Upgrade to faster NVMe storage (compaction is I/O bound)
```

### Scenario 3: PostgreSQL Table Bloat from Missed VACUUM

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Table bloat** — A table taking far more disk space than its live data needs because dead row versions pile up. *(explained fully in "3. The B-Tree in Depth" and "7. MVCC" above)*

**VACUUM / autovacuum** — PostgreSQL's cleaner (manual) and its automatic background version. Autovacuum "disabled (misconfiguration)" means someone switched it off by mistake. *(explained fully in "3. The B-Tree in Depth" above)*

**Dead tuples** — Row versions no transaction can see any more. 500,000 updates/day × 30 days = 15 million dead rows left behind. *(explained fully in "7. MVCC" above)*

**Table size / index size** — Space used on disk; here the table grows 5 GB → 22 GB and the index 2 GB → 8 GB.

**Sequential scan 4.4× slower** — 22 GB ÷ 5 GB = 4.4: scanning must read 4.4× more bytes while skipping dead rows.

**VACUUM FULL** — A heavier command that rewrites the entire table into a fresh compact file. It takes an *exclusive lock*: nobody else can read or write that table while it runs, which causes *downtime* (the application is unavailable). Plain `VACUUM` only makes space reusable and does not shrink the file. *(lock explained fully in "7. MVCC" above)*

**I/O-intensive** — Spends most of its time reading and writing the disk.

**Fixes** —
1. Never disable autovacuum on busy tables.
2. `autovacuum_vacuum_cost_delay=2ms` — autovacuum pauses 2 milliseconds each time it uses up its I/O budget; a smaller value means less throttling and faster cleaning. (2 ms is the default in current PostgreSQL versions.)
3. *Monitor* using `pg_stat_user_tables` (a PostgreSQL statistics view): `n_dead_tup` = number of dead rows, `n_live_tup` = number of live rows. The ratio above 20% should raise an *alert* (an automatic warning to the engineers). *(pg_stat views explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Notation** — `→` means "grows to"; `×` means "times"; `GB` gigabytes; `M` million.
</details>

```
Table: events (10M rows, 5GB)
Update rate: 500,000 rows/day
Autovacuum: disabled (misconfiguration)

After 30 days:
  Dead rows accumulated: 15M dead tuples (30 days × 500,000)
  Table size: 5GB → 22GB (dead rows still occupy space)
  B-Tree index size: 2GB → 8GB (dead pointers in index pages)
  Sequential scan: 4.4× slower (must skip dead rows in pages)
  Vacuum run (to reclaim space): 45 minutes of I/O-intensive work

Emergency VACUUM FULL:
  Rewrites entire table (100% I/O, takes exclusive lock)
  Application downtime during VACUUM FULL

Fix:
  1. Never disable autovacuum on write-heavy tables
  2. Tune autovacuum: autovacuum_vacuum_cost_delay=2ms (less I/O throttling)
  3. Monitor table bloat: pg_stat_user_tables.n_dead_tup / n_live_tup > 20% → alert
```

---

## Performance Considerations

### Index Design Is the Highest-Leverage Optimization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Leverage / optimisation** — *Optimisation*: making something faster or cheaper. *High-leverage*: a small effort giving a very large payoff.

**Query** — A request to the database. *(explained fully in "Why This Matters" above)*

**SQL pieces used** — `SELECT * FROM orders` (all columns from the orders table), `WHERE user_id = 42 AND status = 'pending'` (filter), `ORDER BY created_at DESC` (sort newest first; `DESC` = descending), `LIMIT 10` (return only 10 rows). `--` starts a comment. *(SELECT/FROM/WHERE explained fully in "6. Database Indexes" above)*

**Full table scan / O(N rows)** — Checking every row; cost grows in direct proportion to table size N. *(full table scan explained fully in "6. Database Indexes"; Big-O in "B-Tree Structure")*

**Progressively better indexes** — The ladder in the comments:
- Index on `(user_id)`: jump to that user's orders, then check status on each.
- On `(user_id, status)`: jump straight to that user's pending orders.
- On `(user_id, status, created_at)`: rows come out already sorted by date, so no separate sort is needed.
- Adding `INCLUDE (order_id, amount)`: stores two extra columns in the index entries so more queries can be answered from the index alone.

**CREATE INDEX ... ON orders(user_id, status, created_at DESC) INCLUDE (order_id, amount);** — builds a composite, covering-style index with the date column sorted newest-first. *(composite and covering explained fully in "6. Database Indexes")*

**Index-only scan / heap page reads** — Answering from the index without fetching table pages. *(explained fully in "6. Database Indexes")*
- *Note:* the sample query uses `SELECT *` (all columns), but the index only holds `user_id, status, created_at, order_id, amount`. If the table has other columns, the query is not fully covered, so heap reads would still happen. The covering benefit applies only when the query selects just the indexed columns.

**Estimated speedup 10–1000×** — A rough range: the larger the table, the bigger the gain.
</details>

```sql
-- Query: Find recent pending orders for a user
SELECT * FROM orders
WHERE user_id = 42 AND status = 'pending'
ORDER BY created_at DESC
LIMIT 10;

-- Without index: Full table scan → O(N rows)
-- With index on (user_id): Narrow to user's orders, then filter status
-- With index on (user_id, status): Narrow to user's pending orders (much better)
-- With index on (user_id, status, created_at): Covers ORDER BY, no sort needed
-- With INCLUDE (order_id, amount): Covers SELECT, no heap fetch at all

-- Covering index (best):
CREATE INDEX idx_orders_user_status_date
ON orders(user_id, status, created_at DESC)
INCLUDE (order_id, amount);

-- Index-only scan: 0 heap page reads for this query
-- Estimated speedup: 10-1000× vs full table scan depending on data size
```

### The Cost of Too Many Indexes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Secondary index** — An extra index beyond the primary key. *(explained fully in "6. Database Indexes" above)*

**INSERT** — Add a new row. Every index on the table must also be updated for it.

**B-Tree traversal** — Walking from root to leaf to place the new entry. *(explained fully in "B-Tree Structure" above)*

**Page write / WAL record** — Saving a changed page, and writing a log note about the change. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Write amplification** — Writing more bytes than the application asked for. "9×" here: one table write + 8 index writes = 9 writes for one row. *(explained fully in "3. The B-Tree in Depth")*

**Records per second** — At 100,000 inserts/s you need 100K log records/s with no extra index but ~900K/s with 8 indexes, which hits hardware limits sooner.

**Principle** — "Every index speeds reads and slows writes. Index only columns that are actually queried. Drop unused indexes. Measure before adding." *Measure* = test with real numbers rather than guess.
</details>

```
Table: orders (10M rows)
Indexes: 8 secondary indexes

INSERT one row:
  Write to table: 1 page write
  Update 8 indexes: 8 B-Tree traversals + potential 8 page writes
  Write to WAL: 1 WAL record per index update
  Total: 9× the write amplification of having 0 secondary indexes

At 100,000 inserts/second:
  Without extra indexes: 100K WAL records/sec
  With 8 extra indexes: 900K WAL records/sec (effective throughput limit hit sooner)

Principle: Every index speeds reads and slows writes. Index only columns that
           are actually queried. Drop unused indexes. Measure before adding.
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Every design choice buys a benefit at a cost; the table lists pairs. *(explained fully in "Mental Model" above)*

**Decision / Benefit / Cost (table columns)** — The choice, what you gain, what you pay. *(table cells use the terms below)*

**B-Tree vs LSM-Tree** — Two storage designs. B-Tree: better reads, in-place updates, simpler; LSM: better write speed through sequential writes, but more checking on reads and background compaction. *(explained fully in "5. B-Tree vs LSM-Tree" above)*

**Write latency / read amplification / compaction overhead** — Delay on a write; extra reads per query; and the extra CPU and disk work compaction consumes. *(explained fully in "4. The LSM-Tree in Depth")*

**Clustered vs non-clustered (heap) index; PK lookup; heap fetch** — Rows inside the index versus rows stored separately. *(explained fully in "6. Database Indexes")*

**UUID anti-pattern** — A *UUID* (Universally Unique Identifier) is a long random-looking ID such as `f47ac10b-58cc-...`. Using random UUIDs as the clustered key scatters inserts across the tree instead of appending at the end, causing splits and fragmentation. An *anti-pattern* is a commonly used approach that tends to cause trouble.

**Large buffer pool** — More RAM for caching pages, leaving less for other programs. *(buffer pool explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Columnar storage** — Data stored column by column; 10–100× faster for analytics, bad for row updates. *(explained fully in "9. Column-Oriented Storage (OLAP)")*

**MVCC; table bloat; VACUUM** — Keeping multiple row versions so reads don't block; dead versions accumulate; cleaning job. *(explained fully in "7. MVCC")*

**`acks=all` + `fsync`** — `acks` is a producer setting in Kafka (a message system) meaning how many replica copies must confirm receipt of a message before it is called successful. `all` waits for all in-sync copies. Combined with fsync (forced disk write) this gives strongest durability but longer waits. *(Kafka explained fully in "Prerequisites" above)*

**`synchronous_commit=off`** — PostgreSQL setting that doesn't wait for the log to be fsynced; lower latency, small window of data loss on a crash. *(explained fully in "WAL Modes and Performance Trade-offs")*

**More indexes** — Faster reads for those queries, slower writes, more storage and more VACUUM work. *(explained fully in "The Cost of Too Many Indexes")*
</details>

| Decision | Benefit | Cost |
|----------|---------|------|
| B-Tree over LSM-Tree | Better read performance, simpler | Higher write amplification under heavy writes |
| LSM-Tree over B-Tree | Lower write latency, sequential writes | Higher read amplification, compaction overhead |
| Clustered index | Faster PK lookup, no heap fetch | Slow inserts on non-sequential PK (UUID anti-pattern) |
| Non-clustered (heap) | Fast inserts, flexible | Double-fetch for non-index-only reads |
| Large buffer pool | High hit rate, fast reads | Less RAM for other processes |
| Columnar storage | 10–100× faster analytics | Terrible for OLTP writes/updates |
| MVCC | Non-blocking reads | Table bloat (dead rows), VACUUM cost |
| `acks=all` + `fsync` | Durability | Higher write latency |
| `synchronous_commit=off` | Lower write latency | Up to 200ms of data loss on crash |
| More indexes | Faster reads for those queries | Slower writes, more storage, more VACUUM work |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alternative** — Another option you could pick instead. This table matches workloads to engines.

**Workload / storage engine** — The kind of usage and the data-layout design best suited. *(explained fully in "Learning Objectives" and "Importance" above)*

**Rationale** — The reasoning behind a choice.

**OLTP (mixed)** — Everyday app traffic: PostgreSQL and MySQL InnoDB, both B-Tree engines supporting *ACID* (safe transactions). *(explained fully in "Importance" and "Why This Matters" above)*

**Write-heavy (IoT, logging)** — Cassandra, *ScyllaDB* (a faster Cassandra-compatible database written in C++), InfluxDB: LSM-Tree designs that scale writes by adding machines. *(explained fully in "4. The LSM-Tree in Depth" and "Why Cassandra Beat PostgreSQL" above)*

**Logging** — Recording events a system generates (errors, requests), usually in huge volumes.

**Analytics** — ClickHouse, BigQuery, Redshift and Parquet files: columnar storage plus *vectorised execution*. *(explained fully in "9. Column-Oriented Storage (OLAP)")*

**Key-value (cache)** — A *key-value* store is the simplest database: you store a value under a name (key) and fetch it by that name. RocksDB is a persistent (saved to disk) one; *Redis* is a very popular one that keeps everything in memory (RAM) and is typically used as a cache. *(RocksDB explained fully in "RocksDB — The Universal Embedded Storage Engine")*

**Graph database** — Stores things (*nodes*) and the links between them (*edges*), good for questions like "friends of friends". *Neo4j* and *Amazon Neptune* are examples. *Adjacency list* means each node stores a direct list of the nodes it connects to, so following links is quick.

**Full-text search** — Searching words inside large amounts of text. *Elasticsearch* is a search engine built on the *Lucene* library. An *inverted index* maps each word to the documents containing it, like a book's back-of-book index.
- *Note:* the text calls this "a specialised B-Tree variant". In practice Lucene stores its inverted index in immutable *segments* that are periodically merged — closer in spirit to an LSM-Tree than to a B-Tree.
</details>

| Workload | Recommended Storage Engine | Rationale |
|----------|---------------------------|----------|
| OLTP (mixed) | PostgreSQL (B-Tree), MySQL InnoDB | Proven, ACID, good read/write balance |
| Write-heavy (IoT, logging) | Cassandra, ScyllaDB, InfluxDB | LSM-Tree, horizontal write scaling |
| Analytics | ClickHouse, BigQuery, Redshift, Parquet | Columnar storage, vectorized execution |
| Key-value (cache) | RocksDB, Redis | RocksDB: persistent LSM; Redis: in-memory |
| Graph | Neo4j, Amazon Neptune | Adjacency list storage optimized for traversal |
| Full-text search | Elasticsearch (Lucene) | Inverted index (a specialized B-Tree variant) |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system serving real users. *(explained fully in "Learning Objectives" above)*

**Monitor / alert** — To *monitor* is to watch measured numbers continuously; an *alert* is an automatic notification when a number crosses a limit. *(metric explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Buffer pool hit rate** — Share of page requests served from RAM. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**UUID, UUID v4 / v7, ULID, auto-increment** — IDs for rows. *UUID v4* is fully random. *UUID v7* and *ULID* (Universally Unique Lexicographically Sortable Identifier) start with a timestamp so new IDs sort after older ones. *Auto-increment sequence* hands out 1, 2, 3, ... in order. Sequential IDs make B-Tree inserts land at the right edge of the tree (cheap), while random IDs scatter inserts everywhere (many splits). *(UUID and clustered keys explained fully in "Trade-offs" and "6. Database Indexes")*

**Clustered index key** — The column the table's rows are physically ordered by. *(explained fully in "6. Database Indexes")*

**Working set vs table size** — The pages you actually touch often versus all your data. Size the cache from the former: if the hot set is 40 GB, a >40 GB pool is needed even if the table is 2 TB. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**VACUUM, VACUUM ANALYZE, autovacuum, bloat** — `VACUUM` reclaims dead rows. `VACUUM ANALYZE` also refreshes the table statistics (counts and value distributions) the query planner uses to pick plans. `n_dead_tup / n_live_tup` in `pg_stat_user_tables` is the dead-to-live ratio; above 20% is a bloat warning. *(explained fully in "3. The B-Tree in Depth" and "Scenario 3" above)*

**Compaction strategy (Leveled / Size-Tiered, LCS / STCS)** — How an LSM database decides which files to merge. Leveled suits read-heavy loads, size-tiered suits write-heavy ones; the wrong pick can cost ~10× in write amplification or read speed. *(explained fully in "4. The LSM-Tree in Depth")*

**Foreign key (FK)** — A column in one table that holds the ID of a row in another (for example `orders.user_id` refers to `users.id`). *JOIN* combines rows from two tables via such a link. PostgreSQL does not automatically index foreign-key columns. Without an index, joins and parent-row deletes can scan the whole child table. *O(N²)* means cost grows with the square of the data, so doubling data quadruples the time.
- *Note:* the problem occurs when the child (referencing) table's FK column is unindexed, which affects joins from the parent and deletes on the parent.
</details>

1. **Monitor buffer pool hit rate.** Alert if below 99% for OLTP. Buffer pool hit rate is the single most predictive metric of database performance degradation.
2. **Never use random UUIDs as clustered index keys.** UUID primary keys scatter inserts randomly across B-Tree pages — every insert is a random write, causing maximum fragmentation. Use `UUID v7` (time-ordered UUIDs), `ULID`, or auto-increment sequences for clustered index keys.
3. **Size buffer pool from working set, not table size.** If the hot working set (frequently accessed pages) is 40GB, the buffer pool must be > 40GB. Total data size is irrelevant if cold data is rarely touched.
4. **Run VACUUM regularly and monitor bloat.** `n_dead_tup / n_live_tup` in `pg_stat_user_tables` > 20% is a bloat warning. `VACUUM ANALYZE` weekly minimum; autovacuum tuned for high-write tables.
5. **Understand your compaction strategy before choosing an LSM-Tree database.** Leveled compaction (Cassandra LCS) is right for read-heavy workloads. Size-Tiered (STCS) is right for write-heavy. Wrong choice = 10× higher write amplification or 10× worse read performance.
6. **Index every foreign key.** Missing FK indexes cause full table scans on every JOIN to the parent table — a common source of O(N²) query performance in production.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Index on every column "just in case"** — Each index must be updated on every write (log records, page writes) and takes disk space, so unused indexes are pure cost. *(explained fully in "The Cost of Too Many Indexes")*

**`pg_stat_user_indexes.idx_scan = 0`** — A PostgreSQL statistics view lists each index with `idx_scan`, the number of times it was used. Zero means it was never used and is a candidate for removal. *(pg_stat views explained fully in "8. The Buffer Pool (Buffer Cache)")*

**`SELECT *`** — Asks for every column of a row. It forces the database to fetch the entire row from the table, which defeats covering-index (index-only) optimisation. *(explained fully in "6. Database Indexes" and "Index Design Is the Highest-Leverage Optimization")*

**`fsync=off`** — A PostgreSQL setting that turns off forced disk writes. Very fast but unsafe: a crash can corrupt the database. Developers get used to the speed and are surprised in production, where `fsync=on` is required. *(fsync explained fully in "2. The Write-Ahead Log (WAL)")*

**Development vs production** — The developer's own test environment versus the live one.

**Tombstones in LSM databases** — A DELETE writes a *tombstone* marker instead of removing data; space is reclaimed only at compaction. In *Cassandra*, deleting lots of data (such as old time-series rows) piles up tombstones that every read must skip, so reads slow down until compaction removes them. *(tombstone, compaction explained fully in "4. The LSM-Tree in Depth")*
</details>

1. **Adding an index on every column "just in case."** Every unused index slows writes (WAL records, page writes) and wastes disk. Use `pg_stat_user_indexes.idx_scan = 0` to find unused indexes.
2. **Using `SELECT *` with large rows.** Forces reading full row from heap even when an index exists, bypassing covering index optimizations.
3. **Treating `fsync=off` as safe in development.** Getting used to `fsync=off` performance and then deploying with `fsync=on` to production — and being surprised by the latency difference.
4. **Forgetting that deletes in LSM-Tree databases are tombstones, not actual deletes.** A Cassandra `DELETE` doesn't free space — it writes a tombstone. The space is only reclaimed during compaction. Over-deleting (e.g., deleting time-series data by key) causes tombstone accumulation, degrading read performance until compaction runs.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer; these are subtler errors even experienced people make.

**Clustered index with UUIDs** — Switching from sequential integer IDs to random UUID v4 makes each insert land on a random leaf page, so the tree fragments and writes become random, often making inserts around 10× slower. *(explained fully in "Trade-offs" and "Production Considerations")*

**Migrating** — Moving a system from one design/version to another.

**`shared_buffers`** — PostgreSQL's buffer pool size setting. Setting it near 75% of RAM starves the OS (which also caches the files — "double buffering") and connections; the usual advice is ~25%. **`effective_cache_size`** tells the query planner how much total cache (database + OS) is probably available; it allocates nothing. *(buffer pool and double buffering explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Heap files / connection overhead** — The table files on disk, and the memory each client connection uses.

**Cassandra secondary index** — An index on a column that is not the partition key. *Partition key* decides which machine holds a row. A *local* index covers only that machine's data, so a query on the indexed column has to be *broadcast* (sent) to every node and the answers collected. *High cardinality* (very many distinct values) makes this inefficient. *(cardinality explained fully in "6. Database Indexes")*
</details>

1. **Not understanding the clustered index anti-pattern with UUIDs.** Migrating from integer IDs to UUIDs and wondering why PostgreSQL insert performance dropped 10×. UUID v4 scatters B-Tree leaf inserts across all pages → random writes → no sequential write benefit.
2. **Setting `shared_buffers` to 75% of RAM in PostgreSQL.** PostgreSQL also uses the OS page cache (the double-buffer). Setting `shared_buffers=75%` leaves 25% for OS, heap files, and connection overhead. Recommended: 25% for `shared_buffers`, rely on OS page cache for the rest. `effective_cache_size` tells the planner how much total cache exists.
3. **Enabling too many Cassandra secondary indexes.** Cassandra secondary indexes are local (per node) — a query on a non-partition-key indexed column broadcasts to all nodes, collecting local index results. Under high cardinality, this is slower than a full scan.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design: not a proven bug, but a pattern that usually leads to trouble (like a funny smell in a kitchen).

**UUID primary keys on high-write OLTP tables** — Random keys scatter inserts causing fragmentation. *(explained fully in "Production Considerations")*

**Code review** — Colleagues reading each other's code changes before they are merged.

**`EXPLAIN ANALYZE`** — A PostgreSQL command placed before a query that actually runs it and reports the plan the planner chose, with real timings. Reviewing it shows if an index is used or a full scan is happening. *(planner explained fully in "A Write in PostgreSQL: From SQL to Disk")*

**Tables > 1M rows** — Tables with more than one million rows, where bad plans hurt.

**Autovacuum disabled** — Guarantees bloat; fixing it later needs `VACUUM FULL` and downtime. *(explained fully in "Scenario 3")*

**Time-series at scale (> 100M rows/day)** — Using PostgreSQL for it hurts due to B-Tree insertion cost. *Table partitioning* (splitting a big table into smaller pieces, e.g. one per day) helps, but a purpose-built database such as *TimescaleDB* (a PostgreSQL extension specialised for time-series) or InfluxDB is better. *(time-series explained fully in "4. The LSM-Tree in Depth")*

**Analytics on the OLTP primary** — Running big reports on the main transactional database causes buffer pool eviction storms and slows normal users. *(explained fully in "Scenario 1")*
</details>

- **UUID primary keys on high-write OLTP tables** — random B-Tree writes, fragmentation, slow inserts
- **No query plan review in code review** — `EXPLAIN ANALYZE` should be required for every query touching tables > 1M rows
- **Autovacuum disabled on production PostgreSQL** — guaranteed table bloat, VACUUM FULL emergency downtime eventually
- **Using PostgreSQL for time-series data at scale (> 100M rows/day)** — B-Tree insertion cost, table partitioning helps but TimescaleDB or InfluxDB is the right tool
- **Running analytics queries on the OLTP primary** — buffer pool eviction storms, OLTP latency degradation

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — A very senior engineer who makes company-wide technical decisions. *(explained fully in "Importance" above)*

**Storage engine selection** — Choosing the data-layout design for a system. *Hardest to reverse* because moving to a different one forces rewriting the code that reads and writes data, changing how consistent the data is, copying terabytes (TB = trillions of bytes) of it, and retraining people. *(storage engine explained fully in "Importance" above)*

**Distributed system** — Many computers cooperating over a network to behave as one service. *Consistency model*: the promises about what different readers see when data lives on several machines (explored in Chapter 8).

**Read-to-write ratio / access pattern** — How many reads for each write; and the typical lookup style: *point lookups* (by primary key), *range scans* (by time range), *full-text search*, *graph traversals* (following links). Each favours a different data structure. *(explained fully in "Learning Objectives", "5." and "Alternatives" above)* ">4:1" is the rule of thumb threshold from "5. B-Tree vs LSM-Tree" (see the note there).

**Write amplification and its downstream effects** — Extra writes cause: faster *SSD wear* (flash cells survive only a limited number of rewrites, so drives die earlier — "surprise hardware failure at 2 years"); a higher *I/O budget* (more disk speed needed, hence more expensive hardware or cloud bill); and *compaction contention* (compaction competing with user traffic, causing write stalls at peak load). *(explained fully in "3." and "4." above)*

**Operational failure modes** — Ways a system fails while *operating* in real life: compaction falling behind, the buffer pool hit rate dropping, VACUUM unable to keep up. "Predictable consequences of growth" means they will happen as data and traffic increase, so plan for them.

**WAL uses** —
- *Crash recovery:* replay the log after a crash. *(explained fully in "2. The Write-Ahead Log (WAL)")*
- *Replication:* keeping copies of the database on other machines. PostgreSQL *streaming replication* sends the WAL stream to standbys that replay it. *(replication and standby explained fully in "WAL Modes and Performance Trade-offs")*
- *Point-in-time recovery (PITR):* restore a backup, then replay archived WAL up to an exact chosen moment (e.g. just before someone deleted a table by accident).
- *Logical replication / CDC (Change Data Capture):* decoding WAL records into row-level "insert/update/delete" events that other systems (search indexes, caches, analytics) subscribe to.
- *Online schema changes:* altering a table's structure without taking it offline. `pg_repack` (PostgreSQL) rebuilds bloated tables with minimal locking. `gh-ost` is GitHub's online-migration tool for *MySQL*.
- *Note:* `gh-ost` reads MySQL's *binary log* (its own change log), not PostgreSQL's WAL, and `pg_repack` uses triggers; so they illustrate the same family of log-based/online techniques rather than WAL decoding specifically.

**Backup strategies / zero-downtime migrations** — Copying data for safety, and changing systems without any outage.
</details>

Storage engine selection is the most consequential and hardest-to-reverse architectural decision in a distributed system. Migrating from PostgreSQL to Cassandra (or vice versa) requires rewriting data access layers, changing consistency models, migrating terabytes of data, and retraining engineers. Getting it right from the start requires understanding the physics.

**The two questions that determine storage engine selection:**
1. **What is the read-to-write ratio?** If writes dominate (> 4:1), LSM-Tree engines (Cassandra, RocksDB) win. If reads dominate, B-Tree engines (PostgreSQL, MySQL) win.
2. **What is the access pattern?** Point lookups (by primary key), range scans (by time range), full-text search, graph traversals — each favors a different data structure.

**What Principal Engineers see that seniors miss:**

Seniors think about query performance. Principals think about **write amplification** and its downstream effects:
- High write amplification → accelerated SSD wear → surprise hardware failure at 2 years
- High write amplification → higher I/O budget → more expensive hardware/cloud
- High write amplification → compaction contention → write stalls at peak load

Principals also think about **operational failure modes**: what happens when compaction falls behind? When the buffer pool hit rate drops? When VACUUM can't keep up with writes? These are not edge cases — they are predictable consequences of growth.

**The WAL is the single most important primitive in database engineering.** It enables: crash recovery, replication (PostgreSQL streaming replication ships the WAL), point-in-time recovery, logical replication (decoding the WAL for CDC), and online schema changes (pg_repack, gh-ost). Understanding the WAL opens up everything from backup strategies to zero-downtime migrations.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers examine a proposed design and ask hard questions before it is built. This list is a checklist of questions to ask about any data store.

**Read-to-write ratio; storage engine** — How many reads per write, and the layout design chosen. *(explained fully in "Principal Engineer Perspective" and "Importance")*

**Buffer pool hit rate / latency** — Share of page requests served from RAM, and how fast requests complete. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**`idx_scan`** — A PostgreSQL counter of how many times an index was used. *(explained fully in "Common Beginner Mistakes")*

**Clustered index key: sequential (int/ULID) vs random (UUID v4)** — Whether new row IDs always increase (cheap appends) or are random (scattered, fragmenting inserts). *(explained fully in "Production Considerations")*

**Compaction strategy; VACUUM (or equivalent); dead tuple ratio** — How an LSM database merges its files and how PostgreSQL cleans up old row versions; the fraction of dead rows. *(explained fully in "4." and "3." above)*

**`fsync` / `synchronous_commit` / maximum data loss exposure** — How strictly the database forces writes to disk, and thus how much recent data could be lost in a crash. *(explained fully in "WAL Modes and Performance Trade-offs")*

**Read replica / separate OLAP store** — A read-only copy, or a dedicated analytics database, so reports do not slow the main OLTP database. *(explained fully in "Scenario 1")*

**Write amplification; P/E (program-erase) cycle budget** — An SSD's flash cells can be *programmed* (written) and *erased* only a limited number of times (the P/E cycle count) before they wear out. The question asks whether your total writes (including amplification) will exhaust that rating before the planned life of the drive. *(write amplification explained fully in "3. The B-Tree in Depth")*

**Backup / WAL archiving / PITR** — A *backup* is a safe copy. *WAL archiving* continuously copies finished WAL files to a safe location. With a base backup plus the archived WAL you can do *point-in-time recovery* to any moment. *(explained fully in "Principal Engineer Perspective")*
</details>

1. What is the read-to-write ratio for this table/workload? Does the chosen storage engine optimize for the dominant operation?
2. What is the buffer pool hit rate? When was it last measured? What happens to latency if it drops below 95%?
3. What indexes exist on high-traffic tables? When were they last reviewed for usage (`idx_scan` count)?
4. What is the clustered index key? Is it sequential (int/ULID) or random (UUID v4)?
5. For Cassandra/LSM workloads: what is the compaction strategy and has it been validated for the actual workload?
6. How is VACUUM (or equivalent compaction) monitored? Alert thresholds on dead tuple ratio?
7. What is the `fsync`/`synchronous_commit` setting? What is the maximum data loss exposure on a crash?
8. Are analytics queries isolated from the OLTP primary (read replica, separate OLAP store)?
9. What is the estimated write amplification? For SSDs: is the P/E (program-erase) cycle budget within the SSD's rated lifetime?
10. What is the backup strategy? Is WAL archiving enabled for point-in-time recovery (PITR)?

---

## Visual / Animation Specification

### Animation 1: B-Tree Page Split

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written script describing an animated teaching diagram, frame by frame, for a designer or programmer to build. *Frame*: one still step of the animation.

**Leaf page / entries / FULL** — The bottom page of a B-Tree holding data keys; here with 7 entries, the maximum. *(explained fully in "B-Tree Structure" above)*

**Highlight** — Colouring something to draw the eye.

**Page split sequence** — New key 22 arrives; no room; the page divides: left keeps [10, 15, 20, 22], right gets [25, 30, 35, 40]; the middle key 25 *floats up* to the *parent* (the page above) with a pointer to the new right page. *(explained fully in "Page Splits — The Expensive Write Path")*

**Balanced** — Both new pages hold about half a page of data, so the tree stays even.

**WAL record "SPLIT: page 1043 → pages 1043, 2108"** — A log entry noting that page number 1043 was divided, producing pages 1043 and a new page 2108. "3 page writes + 1 WAL record": old page, new page, parent page, plus the log note. *(WAL explained fully in "2. The Write-Ahead Log (WAL)")*

**Scroll** — Here, a graphic of a paper roll showing the log entry.
</details>

**Frame 1:** Show a B-Tree leaf page with 7 entries (nearly full). Highlight: "Leaf Page: [10][15][20][25][30][35][40] — FULL."

**Frame 2:** New key "22" arrives. Red highlight on the full page. "No room — split required!"

**Frame 3:** Animate the split: left page keeps [10][15][20][22], right page gets [25][30][35][40]. A new page box appears.

**Frame 4:** Animate the median key (25) floating upward to the parent. Parent page inserts "25" with pointer to right page.

**Frame 5:** Two balanced leaf pages shown. WAL record appears as a scroll: "SPLIT: page 1043 → pages 1043, 2108." "Data written: 3 page writes + 1 WAL record."

### Animation 2: LSM-Tree Write vs B-Tree Write

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Split screen** — A display divided into a left and a right half, showing two processes side by side.

**B-Tree write (left)** — Key `user:5001` arrives. The database *traverses* (walks down) root → internal → leaf page, which may mean up to 3 disk reads (the arrows to the disk). If the leaf has space, the row is written *in place*. A WAL record is appended. On the disk drawing this appears as a *random write* marker in the middle of the disk. *(explained fully in "B-Tree Structure" and "3. The B-Tree in Depth")*

**LSM-Tree write (right)** — The key goes straight to the in-memory MemTable (instant). A WAL record is appended at the end of the log file (*sequential write*, a marker at the far right). When the MemTable fills, it is flushed as a new SSTable at the end of the disk. All writes are at the end. *(explained fully in "4. The LSM-Tree in Depth")*

**Key `user:5001`** — A name-like identifier for one record (user number 5001).

**Footer** — The closing caption: "B-Tree: Random I/O, lower write amplification for small data. LSM: Sequential I/O, enables 1M+ writes/sec". *(random and sequential I/O explained fully in "Learning Objectives" above; write amplification in "3.")*
</details>

**Split screen comparison.**

**Left (B-Tree / PostgreSQL):**
- Key "user:5001" arrives
- Animation: traverse root → internal → leaf page (3 disk reads shown as animated arrows to disk)
- Check if page has space: YES. Write row in-place.
- WAL record appended.
- Show disk: random write marker at a middle location in the disk diagram.

**Right (LSM-Tree / Cassandra):**
- Key "user:5001" arrives
- Animation: arrow goes directly to MemTable (memory, instant)
- WAL record appended at the end of WAL file (sequential write, disk marker at far right)
- MemTable fills up: animate flush → new SSTable appears at the bottom of the disk (sequential write, appended at end)
- Show disk: sequential write markers always at the end of the log.

**Footer:** "B-Tree: Random I/O, lower write amplification for small data. LSM: Sequential I/O, enables 1M+ writes/sec."

---

## Hands-On Tutorial

### Observing PostgreSQL Buffer Pool and Index Usage

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**SQL** — The database query language. *(explained fully in "6. Database Indexes" above)* Comments start with `--`.

**Statistics views (`pg_statio_user_tables`, `pg_stat_user_indexes`, `pg_stat_user_tables`)** — Built-in read-only virtual tables in PostgreSQL that expose counters about disk/cache activity, index usage, and row counts. *(views explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Query 1 — buffer pool hit rate** —
- `sum(heap_blks_read)` — add up (`sum` is an *aggregate function*: combine many rows into one number) the number of table blocks read from disk. `AS heap_read` gives the result the label `heap_read`.
- `heap_blks_hit` — blocks found already in the cache.
- `sum(hit) / (sum(hit) + sum(read))::float` — hits divided by all requests. `::float` converts to a decimal number so the division gives 0.995 rather than being rounded to a whole number (0).
- `FROM pg_statio_user_tables` — read these counters from that view.
- Result is the *hit rate*. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Query 2 — find unused indexes** — Shows each index's name, how many times it was used (`idx_scan`; 0 = never) and its size. `pg_relation_size(indexrelid)` returns bytes on disk; `pg_size_pretty` turns it into readable text ("128 MB"); `WHERE idx_scan = 0` keeps only unused indexes; `ORDER BY ... DESC` lists the biggest first, so you remove the most wasteful ones.
- *Note:* in the real PostgreSQL view `pg_stat_user_indexes`, the columns are named `relname` (table) and `indexrelname` (index), not `tablename` and `indexname`. As written, the query would fail with "column does not exist"; use `relname` and `indexrelname`.

**Query 3 — table bloat** — `n_live_tup` and `n_dead_tup` count live and dead row versions. `ROUND(n_dead_tup::numeric / NULLIF(n_live_tup, 0) * 100, 2)` computes the dead-to-live percentage rounded to 2 decimals; `::numeric` converts to an exact decimal number; `NULLIF(x, 0)` returns "nothing" (NULL) instead of 0, so the division doesn't crash with *division by zero*. `last_vacuum` / `last_autovacuum` show when the cleaners last ran. *(dead rows and VACUUM explained fully in "7. MVCC" and "3. The B-Tree in Depth")*

**Query 4 — `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)`** — Runs the query and prints the plan used. `ANALYZE` = actually execute and time it. `BUFFERS` = also report page-cache usage. `FORMAT TEXT` = plain-text output. What to look for: *Index Only Scan* (good: answered from the index), *Seq Scan* (sequential scan: reads the entire table; bad on large tables), and `Buffers: hit=N read=M` — `hit` pages came from the cache, `read` pages from disk (high `read` = cache misses). *(index-only scan and full scan explained fully in "6. Database Indexes")*

**Aggregate vs row query** — Aggregate queries (sum, ROUND) summarise many rows. Others list rows.

**`SELECT`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT`, `DESC`** — *(explained fully in "6. Database Indexes" and "Index Design Is the Highest-Leverage Optimization")*
</details>

```sql
-- 1. Check buffer pool hit rate (should be > 99%)
SELECT
  sum(heap_blks_read) AS heap_read,
  sum(heap_blks_hit) AS heap_hit,
  sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read))::float AS hit_rate
FROM pg_statio_user_tables;

-- 2. Find unused indexes (candidates for removal)
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan,           -- Number of index scans (0 = never used)
  pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;

-- 3. Check table bloat (dead tuple ratio)
SELECT
  relname AS table_name,
  n_live_tup,
  n_dead_tup,
  ROUND(n_dead_tup::numeric / NULLIF(n_live_tup, 0) * 100, 2) AS dead_ratio,
  last_vacuum,
  last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- 4. Use EXPLAIN ANALYZE to understand query plans
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders
WHERE user_id = 42 AND status = 'pending'
ORDER BY created_at DESC
LIMIT 10;

-- Look for: "Index Only Scan" (good), "Seq Scan" (bad on large tables),
-- "Buffers: hit=N read=M" (high read = buffer pool miss)
```

### Observing RocksDB/Cassandra Compaction Stats

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shell / command line / bash** — A text window in which you type commands to a computer instead of clicking. *Bash* is the most common shell on Linux. The code block is labelled `bash`.

**Comment (`#`)** — In shell scripts, text after `#` is a note for humans and not executed.

**`nodetool`** — Cassandra's command-line administration tool. `nodetool compactionstats` prints currently running compactions: how many, how many bytes remain, and the estimated time left. If compaction cannot keep up, read and write amplification grow. *(Cassandra and compaction explained fully in "Importance" and "4. The LSM-Tree in Depth")*

**`nodetool tablestats keyspace.table`** — Shows statistics for one table. A *keyspace* is Cassandra's word for a collection of tables (like a database). The `.` joins keyspace and table names.

**`| grep "SSTable"`** — The `|` (*pipe*) sends the output of the left command into the right command. `grep` filters lines, keeping only those containing the given text (here "SSTable"). So only the lines about SSTable counts are shown. *(SSTable explained fully in "4. The LSM-Tree in Depth")*

**Too many L0 files = compaction debt** — If Level-0 file count is high, compaction is behind. *(explained fully in "Scenario 2")*

**RocksDB LOG file** — RocksDB writes a text *log* (diagnostic record) of what it does. `grep "Compaction" /path/to/rocksdb/LOG | tail -20` keeps lines containing "Compaction" and then `tail -20` prints only the last 20 of them. `/path/to/rocksdb/LOG` is a placeholder path you replace with your real directory. Messages such as "write stall" mean RocksDB is throttling writes. *(explained fully in "RocksDB — The Universal Embedded Storage Engine")*

**Admin endpoint** — A network address on a server that returns internal statistics.
</details>

```bash
# Cassandra nodetool compactionstats
nodetool compactionstats
# Shows: active compactions, bytes to compact, estimated time remaining
# Alert: if compaction can't keep up → read/write amplification growing

# Check SSTable count per level (too many L0 files = compaction debt)
nodetool tablestats keyspace.table | grep "SSTable"

# RocksDB: check via admin endpoint or LOG file
grep "Compaction" /path/to/rocksdb/LOG | tail -20
# Look for: "L0 files accumulating" or "write stall"
```

---

## Failure Injection Lab

### Lab: Inducing and Observing Buffer Pool Eviction

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection / lab** — Deliberately causing a problem in a safe test environment to watch how the system behaves and practise the fix. Never do it on a production system.

**`shared_buffers=256MB`** — PostgreSQL's buffer pool size: 256 megabytes. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Hot vs cold table** — A *hot* table is accessed constantly (users, 100 MB); a *cold* one rarely (events, 10 GB).

**Baseline** — A measurement taken before changing anything, to compare with later.

**Connection** — One open session between a client and the database. Two terminals = two connections.

**"Buffers: hit=N, read=0"** — From `EXPLAIN ANALYZE`: all pages came from the cache, none from disk (100% hit rate). *(explained fully in "Observing PostgreSQL Buffer Pool and Index Usage")*

**Full 10 GB scan (`SELECT * FROM events`)** — Reads the entire cold table, flooding the cache. *(explained fully in "Scenario 1")*

**Hit rate via `pg_statio_user_tables`** — The statistics view used to compute the hit rate. *(explained fully in "Observing PostgreSQL Buffer Pool and Index Usage")*

**`pg_prewarm('users')`** — A function from the `pg_prewarm` extension (an optional add-on you must install with `CREATE EXTENSION pg_prewarm`) that loads a table's pages into the buffer pool again.

**`SET enable_seqscan=off`** — Tells the planner to avoid sequential scans where it can use an index. *Seqscan* = sequential (full-table) scan. It's a diagnostic tool and doesn't actually isolate analytics.

**Read replica** — A read-only copy used for analytics. *(explained fully in "Scenario 1")*

*Note:* PostgreSQL protects its cache from big scans by reading them through a small *ring buffer* (a few hundred KB), so the eviction in this lab may be much milder than "Scenario 1" suggests; the damage shows up more in the operating system's page cache.
</details>

1. **Setup:** PostgreSQL with `shared_buffers=256MB`. Create a `users` table (100MB, hot) and an `events` table (10GB, cold).
2. **Baseline:** Run 1,000 user lookups. Measure: `EXPLAIN ANALYZE` shows "Buffers: hit=N, read=0" (100% hit rate).
3. **Inject:** Run `SELECT * FROM events` (full 10GB table scan) from a second connection.
4. **Observe:** While scan is running, run user lookups again. Measure hit rate via `pg_statio_user_tables`. Observe hit rate drops and read latency spikes.
5. **Recover:** Wait for scan to finish. Run `pg_prewarm('users')` to reload users table into buffer pool.
6. **Fix:** Add `SET enable_seqscan=off` or use a separate read replica for analytics. See hit rate stabilize.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice problem. *Conceptual*: explain in words. *Architecture*: design and justify. *Quantitative*: calculate with numbers.

**Sequential vs random I/O on HDD and SSD** — On an HDD, random means moving the arm; on an SSD there is no arm, but reading or writing in larger, in-order chunks lets the drive and OS use prefetching (reading ahead), internal parallelism, and avoid rewriting whole erase blocks. *(explained fully in "Learning Objectives" and "Disk I/O: The Fundamental Constraint")*

**Page split, cascade** — *(explained fully in "Page Splits — The Expensive Write Path")*

**WAL** — Log written before data. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Bloom filter / SSTable reader** — *(explained fully in "4. The LSM-Tree in Depth")*

**MVCC; read-only transaction; snapshot; without locks** — *(explained fully in "7. MVCC")*

**Real-time bidding (RTB)** — Online advertising auctions where a bid for an ad slot must be placed in milliseconds. *Advertiser*: who pays for the ad. *Auction*: the competition for one slot. *Archive*: move old data to cheap long-term storage. 500,000 events/s is write-heavy; you are asked to pick an engine from the physical properties (write-heavy, little reading, short life → LSM-style engines with expiry such as FIFO compaction). *(FIFO compaction explained fully in "4. The LSM-Tree in Depth")*

**`bid_id, advertiser_id, amount, timestamp`** — Column names of a bid record.

**`notifications` table with 1 billion rows** — Query: `SELECT * FROM notifications WHERE user_id = ? AND created_at > ? ORDER BY created_at DESC LIMIT 50`. The `?` characters are *placeholders* (parameters to be filled in at run time). A good design is a composite index `(user_id, created_at DESC)`. *Index-only scan?* `SELECT *` needs all columns, so unless every column is in the index, no. *(composite index, index-only scan explained fully in "6. Database Indexes")*

**Fanout, depth, 8 KB, pages per scan (Exercise 8)** — Number of children per page; levels of the tree; page size; and the count of pages a full scan reads. *(fanout explained fully in "3. The B-Tree in Depth")*

**Leveled compaction numbers (Exercise 9)** — `max_bytes_for_level_base=256MB` is the size cap of Level 1, and `level_multiplier=10` says each deeper level is 10× bigger (2.56 GB, 25.6 GB, ...). The question: how many times is one byte rewritten as it moves L0→L1→L2→L3. *(explained fully in "RocksDB — The Universal Embedded Storage Engine" and "4. The LSM-Tree in Depth")*

**Justify** — Give reasons for your choice.
</details>

**Conceptual:**
1. Why is sequential I/O faster than random I/O on both HDDs and SSDs?
2. Explain the B-Tree page split process. Why does it sometimes cascade up the tree?
3. What is the Write-Ahead Log? Why must it be written before the data page?
4. Why does Cassandra use a Bloom filter in its SSTable reader?
5. Explain MVCC: how does a read-only transaction see a consistent snapshot without taking any locks?

**Architecture:**
6. You are building a real-time bidding system processing 500,000 bid events per second. Each bid is a simple key-value insert (bid_id, advertiser_id, amount, timestamp). The data is queried only once (to find the winning bid per auction) and then archived after 1 hour. Choose a storage engine and justify based on its physical characteristics.
7. You have a `notifications` table in PostgreSQL with 1 billion rows. The common query is: `SELECT * FROM notifications WHERE user_id = ? AND created_at > ? ORDER BY created_at DESC LIMIT 50`. Design the optimal index. Will it be an index-only scan?

**Quantitative:**
8. A PostgreSQL table has 50 million rows, 8KB per page, and a B-Tree index of depth 4 with fanout 200. How many page reads does a point lookup by primary key require? How many page reads does a full table scan require?
9. An LSM-Tree database uses leveled compaction with `max_bytes_for_level_base=256MB` and `level_multiplier=10`. A write generates 1 byte in L0. Estimate the write amplification (how many times that byte is rewritten) as it compacts through L1, L2, and L3.

---

## Solutions

### Exercise 8

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Point lookup by primary key** — Fetching one row via its key. *(explained fully in "5. B-Tree vs LSM-Tree")*

**Depth 4 = 4 page reads** — root → internal 1 → internal 2 → leaf. With a heap table, one more read to fetch the actual row page from the heap = 5 I/Os. *(heap explained fully in "6. Database Indexes")*

**Full table scan arithmetic** — 8 KB page ÷ ~80 bytes per row ≈ 100 rows per page; 50,000,000 rows ÷ 100 = 500,000 pages to read. 500,000 ÷ 5 = 100,000, so the lookup is ~100,000× cheaper. *(full table scan explained fully in "6. Database Indexes")*

**Notation** — `**5 total I/Os**` is bold text; `×` times; `~` about; `M` million.
</details>

B-Tree point lookup: depth = 4 page reads (root → internal 1 → internal 2 → leaf). Actually in PostgreSQL with heap storage: 4 page reads for the index + 1 heap page read = **5 total I/Os**.

Full table scan: 50M rows × 1 row / ~100 rows per page (8KB page, ~80 bytes per row) = **500,000 page reads**. Point lookup is ~100,000× more efficient than a full scan for this query.

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Leveled compaction** — Each level has a strict size cap, ~10× the one above, with no overlapping files within a level. *(explained fully in "4. The LSM-Tree in Depth")*

**Level multiplier / level base** — How much bigger each level is (10×) and the size of L1 (256 MB); so L2 = 2.56 GB, L3 = 25.6 GB.

**Write amplification of a byte** — How many times the byte gets rewritten to disk on its way down the levels. When a file moves down, it is merged with all overlapping files of the next level; because the next level is ~10× bigger, the merge rewrites about 10 bytes for every byte moved down. *(write amplification explained fully in "3. The B-Tree in Depth")*

**Worst case** — The most pessimistic outcome.

- *Note:* The solution multiplies 10 × 10 × 10 = 1,000×. That is not how it adds up: a byte is rewritten once per level it passes through, and each of those merges costs ~10× its size, so the costs *add* (≈10 + 10 + 10 ≈ 30×), not multiply. This agrees with the "10–30×" figure the same solution quotes as the realistic range, so treat 1,000× as an error.

**Realistic vs B-Tree** — 10–30× for leveled LSM versus 5–15× for B-Tree. The trade: LSM turns random writes into sequential ones at the cost of rewriting data several times. *(explained fully in "5. B-Tree vs LSM-Tree")*
</details>

Write amplification in leveled compaction:
- L0 → L1: A byte in L0 is merged with all overlapping L1 data. L1 size = 256MB. Each L0 file overlaps ~all of L1. Amplification ≈ `level_multiplier` = **10×**.
- L1 → L2: L2 = 2.56GB (10× L1). Each L1 file compacted into L2: amplification ≈ **10×**.
- L2 → L3: L3 = 25.6GB. Amplification ≈ **10×**.

Total write amplification from L0 to L3: **10 × 10 × 10 = 1,000×** in the worst case. In practice, with partial overlaps, real-world write amplification is typically **10–30×** for leveled compaction — still significantly higher than B-Tree's 5–15×. This is the core trade-off: LSM-Trees convert random writes to sequential writes, but at the cost of rewriting data multiple times during compaction.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question hiring engineers ask to test knowledge. These are grouped by seniority: Beginner, Senior, Staff, Principal.

**Database index; when would you not use one?** — An extra structure that speeds lookups. Skip it on tiny tables, on columns with very few distinct values, or on tables with heavy writes where it would slow inserts. *(explained fully in "6. Database Indexes")*

**Primary key vs secondary index** — The primary key uniquely identifies each row (one per table); a secondary index is an extra lookup structure on other columns (many per table, not necessarily unique). *(explained fully in "6. Database Indexes")*

**What if the database crashes mid-write?** — The write-ahead log lets it recover: committed changes are redone, uncommitted ones are discarded. *(explained fully in "2. The Write-Ahead Log (WAL)")*
</details>

- What is a database index? When would you not use one?
- What is the difference between a primary key and a secondary index?
- What happens if a database crashes in the middle of a write?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**B-Tree vs LSM-Tree** — Two storage designs: read-optimised in-place pages versus write-optimised append-and-merge. *(explained fully in "5. B-Tree vs LSM-Tree")*

**MVCC; concurrent reads and writes** — Keeping several row versions so readers never wait for writers. *(explained fully in "7. MVCC")*

**WAL; `fsync`** — The pre-change log, and the command that forces it onto the disk. *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Covering index** — An index containing every column a query needs, avoiding table access. *(explained fully in "6. Database Indexes")*

**Senior / Staff** — Seniority levels. A *Senior* engineer designs features independently; a *Staff* engineer leads across several teams. *(Principal explained fully in "Importance")*
</details>

- Compare B-Tree and LSM-Tree storage engines. When would you choose each?
- What is MVCC? How does it enable concurrent reads and writes?
- What is the WAL? Why is `fsync` important?
- What is a "covering index" and when does it help?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**UUID v4 as clustered key** — Random IDs scatter inserts over the B-Tree, causing splits and random writes. *(explained fully in "Production Considerations")*

**LSM compaction, write amplification, SSD longevity** — Merging files rewrites data repeatedly, using up flash write cycles. *(explained fully in "4. The LSM-Tree in Depth" and "Principal Engineer Perspective")*

**Table grew from 10 GB to 80 GB with no schema changes** — Most likely cause: *bloat* — dead row versions accumulating because VACUUM/autovacuum isn't keeping up (possibly blocked by long-running transactions). Fix: tune/enable autovacuum; for reclaiming already-wasted space, use `VACUUM FULL` or `pg_repack`. *(explained fully in "Scenario 3")*

**Schema** — The definition of a database's tables and columns. "No schema changes" means the table's structure stayed the same, so growth is not from new columns.
</details>

- Explain why using UUID v4 as a clustered primary key in PostgreSQL hurts write performance.
- Walk through the LSM-Tree compaction process. What is write amplification and how does it affect SSD longevity?
- A PostgreSQL table has grown from 10GB to 80GB over 6 months without any schema changes. What is the most likely cause and how do you fix it?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Financial transaction ledger** — A permanent record of money movements (like a bank's books). It must never lose or alter entries.

**Requirements in the question** — *500,000 inserts/second* (write-heavy); *sub-5ms read latency* (answers in under 5 milliseconds) for *recent* transactions (hot data, likely cached); *7-year retention* (keep data for 7 years, so huge volume and archiving); *point-in-time recovery to any second in the last 30 days* (WAL archiving plus base backups). *(PITR explained fully in "Principal Engineer Perspective"; retention below)*

**Retention** — How long data must be kept before it may be deleted.

**Justify your storage engine choices** — Explain, using physical characteristics, why each engine fits. A typical answer splits hot recent data (fast engine) from cold history (cheap, compressed storage).

**Cassandra read latency degraded from 2 ms to 150 ms** — Common causes: tombstone accumulation; too many SSTables per read (compaction falling behind, wrong strategy); Bloom filters mis-sized; wide partitions; cache no longer fitting. Remedies: fix compaction, repair data model, add nodes. *(tombstone, compaction, Bloom filter explained fully in "4. The LSM-Tree in Depth")*

**TimescaleDB** — A PostgreSQL extension for time-series data. It automatically splits a table into time-based chunks ("hypertables") so inserts hit only a small, recent, cache-resident chunk with a small index, rather than one giant B-Tree. *(time-series explained fully in "4. The LSM-Tree in Depth"; partitioning in "Architecture Smells")*

**Notation** — `ms` milliseconds; `7-year`; `500,000 inserts/second`.
</details>

- Design the storage architecture for a financial transaction ledger system that must support: 500,000 inserts/second, sub-5ms read latency for recent transactions, 7-year retention, and point-in-time recovery to any second within the last 30 days. Justify your storage engine choices.
- A Cassandra cluster's read latency has degraded from 2ms to 150ms over 6 months without traffic growth. Diagnose the most likely causes and describe the remediation for each.
- Explain the physical reason why PostgreSQL performs poorly for time-series insert workloads compared to TimescaleDB, even though both use B-Tree indexes. What specific optimizations does TimescaleDB apply?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter; each bullet restates one idea. Terms recapped below.

**Storage engines as "the physics layer"** — The hardware-bound design underneath all distributed data systems. *(explained fully in "Importance" above)*

**Random I/O 200–400× slower on HDD; 5–10× on NVMe** — Scattered disk accesses are hundreds of times costlier than ordered ones on spinning disks, and several times costlier on fast SSDs. *(explained fully in "Disk I/O: The Fundamental Constraint")*

**WAL, PITR, CDC, `fsync`** — The pre-change log; restoring to an exact moment; streaming row changes to other systems; forced disk write. *(explained fully in "2." and "Principal Engineer Perspective")*

**B-Trees (O(log N), page splits, 5–15×)** — Balanced sorted pages with cheap reads. *(explained fully in "3. The B-Tree in Depth")*

**LSM-Trees (MemTable, SSTables, 10–30×, Bloom filters, tombstones, compaction debt)** — Write-buffering design. *(explained fully in "4. The LSM-Tree in Depth")*

**MVCC** — Multiple row versions for non-blocking reads, at the price of dead tuples and VACUUM. *(explained fully in "7. MVCC")*

**Buffer pool hit rate / working set** — The cache's success rate and the hot data that must fit. *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Column-oriented storage (ClickHouse, Parquet, BigQuery), compression 5–20×, vectorised execution** — Storage by column, best for analytics. *(explained fully in "9. Column-Oriented Storage (OLAP)")*
</details>

Storage engines are the physics layer of distributed systems:

- **The fundamental constraint:** Random I/O is 200–400× slower than sequential I/O on HDDs; 5–10× slower on NVMe SSDs. All storage engine design is an attempt to convert random access patterns into sequential ones.

- **The WAL** is the universal durability primitive. It enables crash recovery, replication, PITR, and CDC. `fsync` on commit is the durability guarantee — everything else is a performance trade-off.

- **B-Trees** (PostgreSQL, MySQL) organize data in sorted, balanced pages. O(log N) reads, in-place writes with page splits, good for mixed OLTP workloads. Write amplification: 5–15×. Suffer from fragmentation under heavy writes (VACUUM required).

- **LSM-Trees** (Cassandra, RocksDB) buffer writes in memory (MemTable), flush to immutable sorted files (SSTables), and periodically compact. Sequential writes always, no random write I/O. Write amplification: 10–30×. Read amplification mitigated by Bloom filters. Suffer from tombstone accumulation and compaction debt.

- **MVCC** enables non-blocking reads by maintaining multiple row versions. Cost: dead tuple accumulation and VACUUM overhead.

- **Buffer pool hit rate** is the single most predictive performance metric. Working set must fit in buffer pool for OLTP performance.

- **Column-oriented storage** (ClickHouse, Parquet, BigQuery) is the correct choice for analytics: reads only queried columns, compresses homogeneous data 5–20×, vectorized CPU execution. Incompatible with OLTP write patterns.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**"What You Should Now Be Able To Explain"** — A self-check list (✅ = checkmark): if you can explain each line in your own words, you have understood the chapter. If not, re-read the named section.

**Random I/O as the enemy** — *(explained fully in "Learning Objectives" and "Disk I/O: The Fundamental Constraint")*

**WAL and `fsync`** — *(explained fully in "2. The Write-Ahead Log (WAL)")*

**Why Cassandra handles 1M writes/s where PostgreSQL struggles** — LSM sequential writes versus B-Tree random writes. *(explained fully in "Why Cassandra Beat PostgreSQL at 1M Writes/Second")*

**UUID v4 primary keys hurt inserts** — *(explained fully in "Production Considerations")*

**MVCC, table bloat** — *(explained fully in "7. MVCC")*

**Buffer pool hit rate above 99%** — *(explained fully in "8. The Buffer Pool (Buffer Cache)")*

**Columnar vs row storage** — *(explained fully in "9. Column-Oriented Storage (OLAP)")*
</details>

- ✅ Why random I/O is the fundamental performance enemy and how B-Trees and LSM-Trees each address it
- ✅ How the WAL enables crash recovery and why `fsync` is the durability guarantee
- ✅ Why Cassandra handles 1M writes/sec where PostgreSQL struggles (LSM sequential writes vs B-Tree random writes)
- ✅ Why UUID v4 primary keys hurt PostgreSQL insert performance
- ✅ How MVCC enables non-blocking reads and why it creates table bloat
- ✅ The buffer pool hit rate and why it must stay above 99% for OLTP
- ✅ When to use columnar storage vs row storage

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 8** — The next lesson: Consistency, Consensus and the CAP Theorem. *(chapter explained fully in "Difficulty" above)*

**Single database vs multiple copies** — So far one database machine; next, the same data on many machines. *Replication* keeps copies; *distributed* means spread across machines; the *network* connecting them can fail.

**Consistency** — Whether all copies agree. *(introduced in "Why This Matters" above)*

**CAP theorem** — A famous result: when the network between machines *Partitions* (splits so they can't talk), a system must choose between *Consistency* (all copies agree) and *Availability* (always answering). You cannot have both during a split.

**PACELC model** — Extends CAP: if there's a **P**artition choose A or C, **E**lse (when the network is fine) choose between **L**atency and **C**onsistency.

**Linearizability** — The strongest consistency: the system behaves as if there is one copy of the data and each operation takes effect instantly at one moment.

**Consensus algorithms: Raft and Paxos** — Procedures by which several computers agree on a single value (such as who is leader) even when some crash. *Raft* is the easier-to-understand one; *Paxos* is the older, harder one.

**Kafka, etcd** — *Kafka* (message/event streaming; see "Prerequisites"); *etcd* is a small, reliable distributed key-value store (used by Kubernetes) built on Raft.

**Fundamental theoretical constraints** — Limits proven by mathematics that no engineering can bypass.
</details>

**Chapter 8 — Consistency, Consensus, and the CAP Theorem.** You now understand how a *single* database stores data reliably. The next question is: what happens when you have *multiple* copies of that data across multiple machines? How do you keep them in sync? What guarantees can you provide when the network between them fails? This chapter covers the fundamental theoretical constraints of distributed data: the CAP theorem, the PACELC model, linearizability, and the Raft and Paxos consensus algorithms that underpin every distributed database, Kafka, and etcd.
