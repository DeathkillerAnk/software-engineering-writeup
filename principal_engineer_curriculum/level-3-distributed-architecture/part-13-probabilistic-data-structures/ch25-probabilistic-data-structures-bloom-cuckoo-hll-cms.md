# Chapter 25 — Probabilistic Data Structures at Scale: Bloom Filters, Cuckoo Filters, HyperLogLog, and Count-Min Sketch

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 25. It builds on earlier chapters, but the boxes here re-explain every term so you can read it on its own.

**Difficulty label** — A rating of how hard the material is. It tells you how slowly to read, not whether you are "smart enough".

**Advanced / Expert** — Levels of skill. *Advanced* means the ideas go into fine detail that many working programmers never meet. *Expert* means the kind of knowledge people gain after years of working with a topic and its sharp edges. "Advanced → Expert" means the chapter starts hard and gets harder.

**Arrow notation (→)** — Here it just means "going up to": a range from one level to another. (In code and diagrams an arrow usually means "points to" or "becomes".)

</details>

Advanced → Expert

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer / program / data** — A *computer* follows precise instructions. A *program* is a set of such instructions. *Data* is the information a program works with: names, numbers, web addresses, photos, and so on.

**Bit / byte** — A *bit* is a single 0 or 1, the smallest piece of information. A *byte* is 8 bits — enough for one English letter or a number from 0 to 255.
- *Analogy:* a bit is one light switch (on/off); a byte is a row of 8 switches.

**64-bit (e.g. "64-bit user ID")** — A number stored using 64 bits. With 64 switches you can write about 18 billion billion different numbers, so a 64-bit number can give every user on Earth a unique label. It takes 8 bytes (64 ÷ 8) to store one.

**User ID** — A number or code that uniquely identifies one user of a service (like a membership card number).

**KB, MB, GB, TB (units of size)** — Kilobyte (about a thousand bytes), Megabyte (about a million), Gigabyte (about a billion), Terabyte (about a thousand billion). The chapter also writes "12 KB" or "16 GB" with these units.
- *Example:* a short text message is a few hundred bytes; a photo is a few MB; a movie is a few GB.

**RAM / memory** — The computer's fast, short-term workspace where running programs keep the data they are using right now. It is quick but expensive and limited, and it forgets everything when power is lost.
- *Analogy:* the top of your desk. Fast to reach, but small.
- *Example:* "16 GB of RAM" means about 16 billion byte-sized boxes of workspace.

**Disk / SSD** — Long-term storage that keeps data even without power. It is much bigger and cheaper than RAM but much slower to read.
- *Analogy:* the filing cabinet in the basement.

**Disk I/O (input/output)** — Any time a program reads from or writes to the disk. Because disks are slow compared with RAM, avoiding disk I/O is one of the biggest ways to make software fast.

**Data structure** — A particular way of organising data in memory so that certain jobs are quick, such as finding an item or counting items.
- *Analogy:* a recipe box sorted alphabetically is a data structure for finding recipes quickly. A pile of loose cards is a different (worse) one.

**Hash set / hash map** — Two common data structures built on hashing. A *hash set* remembers a collection of items and answers "is this item in here?" very quickly. A *hash map* does the same but also stores a value next to each item (like a phone book mapping names to numbers). Both keep every item, so their memory use grows with the number of items.
- *Example:* a hash set of user IDs `{17, 42, 99}` can instantly answer "is 42 in the set?" — yes.

**B-Tree** — A data structure that keeps items sorted in a tree of "pages", so a disk can find any item with only a few reads. Most traditional databases use it for their indexes.
- *Analogy:* a library's catalogue drawers: first-letter drawer, then second-letter section, and so on.

**Exact (deterministic) data structure** — One that always gives the 100% correct answer. *Deterministic* means "no randomness or guessing: same input, same answer".

**Scale / "at scale"** — Handling very large amounts of data or traffic. A method that works fine for 1,000 items may be impossible for 1 billion.

**Billion / million / "millions of events per second"** — 1 million = 1,000,000; 1 billion = 1,000,000,000. An *event* is one thing that happened (a click, a purchase, a network packet). *Stream throughput* is how many events arrive each second.

**Stream** — Data that keeps arriving non-stop (like water through a pipe) instead of sitting in a file waiting to be read. You usually see each item once and cannot store it all.

**Distinct count / cardinality** — The number of *different* items, ignoring repeats. If 5 people visited a site 100 times total, the distinct count (cardinality) is 5.
- *Example in SQL:* `COUNT(DISTINCT user_id)` asks a database "how many different users are there?".

**Ad campaign** — One advertising effort (for example "summer sale banners"). Ad companies need to count how many different people saw each one.

**Trending search queries** — The searches that are suddenly being typed a lot right now.

**Malicious URL** — A web address that leads to a harmful site (for instance a fake login page that steals passwords).

**Time complexity and Big-O — O(1), O(N)** — A way of describing how the work or memory needed grows as the data grows. *O(1)* ("constant") means it stays the same no matter how big the data is. *O(N)* ("linear") means it grows in step with N, the number of items.
- *Example:* looking up one word in a dictionary by flipping to the right page is nearly O(1); reading the whole dictionary to find it is O(N).

**Constant / sub-kilobyte memory** — Memory that does not grow with the data and is smaller than 1 KB (under about a thousand bytes). Note: this chapter's own structures actually use anywhere from kilobytes to megabytes — see the sections ahead for exact figures; "constant" is the key idea.

**Probabilistic data structure** — A data structure that gives *approximately* right answers, and its error is small and can be calculated with maths. In exchange it uses far less memory and is very fast.
- *Analogy:* a weather forecast: "70% chance of rain" is not exact, but it is very useful and takes far less effort than tracking every raindrop.

**Trade-off (trading precision for space)** — Giving up one good thing to gain another. Here: a little accuracy is traded away for huge savings in memory and time. *Precision* here means "being 100% exact".

**Error bounds / mathematically provable** — A guaranteed limit on how wrong an answer can be (for example "never off by more than 1%"), proven with mathematics rather than hoped for.

**Bloom filter** — A tiny structure that answers "have I seen this item before?". It can say "definitely not" or "probably yes". It never forgets an item that was added. *(Built up in detail in "Core Concepts" below.)*

**Cuckoo filter** — A cousin of the Bloom filter that can also *remove* items. *(Explained in "Core Concepts" below.)*

**HyperLogLog** — A structure that estimates the number of different items in a huge collection using only about 12 KB. *(Explained in "Core Concepts" below.)*

**Count-Min Sketch** — A structure that estimates *how many times* each item has appeared in a stream. *(Explained in "Core Concepts" below.)*

**Heavy hitters** — The items that appear most often in a stream (the "top talkers"), such as the IP addresses sending the most traffic.

**Skip list** — A sorted list with extra "express lane" pointers, built with random coin flips, that lets many threads work on it at once. *(Explained in "Core Concepts" below.)*

**Cassandra / RocksDB** — *Apache Cassandra* is a popular database built to spread huge amounts of data across many computers. *RocksDB* is a fast storage engine (the part of a database that actually stores bytes on disk) used inside many other databases. Both use the filters in this chapter to avoid slow disk reads.

**Redis** — A very fast in-memory database often used as a cache or counter. It has built-in HyperLogLog commands.

**BigQuery** — Google's cloud service for running questions (queries) over giant tables. It offers an "approximate distinct count" that uses HyperLogLog.

**LSM-tree / MemTable** — *LSM-tree* (Log-Structured Merge-tree) is a way databases store data: new writes first go into a sorted in-memory table called the *MemTable*, then are saved to disk in sorted files. *(Explained in "Prerequisites" below.)*

**Lock-free / ordered index** — *Lock-free* means many threads (parallel workers inside one program) can use a structure without taking turns holding a "do not touch" lock. An *ordered index* is a lookup structure that keeps items in sorted order.

**DDoS attack (Distributed Denial of Service)** — An attack where many computers flood a service with fake traffic so real users cannot get through.
- *Analogy:* a thousand people crowding a shop doorway so real customers cannot enter.

**Principal Engineer** — One of the most senior engineering roles. Someone who designs big systems and guides many teams.

**Math notation ($…$, ≥, $\text{…}$)** — Dollar signs mark a mathematical formula. `\ge` means "greater than or equal to" (≥). `\text{GB}` just prints the words "GB" inside a formula. `\times` means multiplication (×). `≈` means "approximately equal".

**Must Know** — This curriculum's highest importance label: do not skip the chapter.

</details>

**Must Know** — When data volume reaches billions of items or stream throughput reaches millions of events per second, exact deterministic data structures become physically and economically impossible. Storing 1 billion 64-bit user IDs in an in-memory hash set requires $\ge 16\text{ GB}$ to $32\text{ GB}$ of RAM. Calculating distinct counts across millions of ad campaigns, tracking top trending search queries in real time, or verifying whether a URL is malicious before disk access cannot be solved with traditional hash maps or B-Trees. Probabilistic data structures make an explicit, mathematically sound compromise: **they trade 100% precision for constant $O(1)$ time complexity and constant sub-kilobyte $O(1)$ memory consumption with mathematically provable error bounds.** A Principal Engineer must understand how Bloom filters eliminate 99% of disk I/O in Cassandra and RocksDB, how Cuckoo filters enable dynamic deletions, how HyperLogLog estimates cardinalities of billions in 12 KB in Redis and BigQuery, how Count-Min Sketch tracks heavy hitters under DDoS attacks, and how Skip Lists provide lock-free ordered indices in LSM-tree MemTables.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. The list below names earlier chapters of this curriculum. You do not need to have read them: the boxes in this chapter re-explain everything.

**Memory hierarchy** — Computers have several kinds of storage arranged from tiny-and-lightning-fast to huge-and-slow: CPU registers, then CPU caches (L1, L2, L3), then RAM, then SSD/disk.
- *Analogy:* things in your hand (instant), on your desk (a second), in a drawer (a minute), in a warehouse across town (hours).

**CPU (Central Processing Unit) / CPU cache** — The *CPU* is the chip that carries out a program's instructions, billions of tiny steps per second. A *CPU cache* is a very small, very fast memory right inside the CPU holding copies of recently used data so it need not fetch from slower RAM.
- *Analogy:* the CPU is a cook; the cache is the cutting board holding the ingredients you are using right now.

**Bitwise arithmetic** — Doing calculations directly on the individual bits (0s and 1s) of numbers: shifting them left or right, combining them with AND, OR or XOR. It is very fast.
- *Example:* shifting the bits of 0001 (the number 1) left by 2 gives 0100 (the number 4).

**Storage engine / database internals** — The *storage engine* is the part of a database that decides how bytes are laid out on disk and in memory. "Internals" means how that machinery works inside.

**LSM-tree (Log-Structured Merge-tree)** — A way of organising a database for fast writes. New data is written to memory first (the *MemTable*). When the MemTable fills up, it is saved to disk as a sorted, never-edited file (an *SSTable*). Background jobs merge the files over time.
- *Analogy:* jot new notes on a sticky pad (fast); when the pad is full, copy it neatly into a numbered binder.

**SSTable (Sorted String Table)** — One of those immutable (cannot be changed once written) sorted files on disk.

**MemTable** — The in-memory sorted table that collects the newest writes before they reach disk.

**NoSQL database** — A database that stores data in ways other than the classic rows-and-columns tables of "SQL" databases, usually to spread data across many computers easily.

**Cassandra, MongoDB, DynamoDB** — Three popular NoSQL databases. *Cassandra* spreads data over many machines; *MongoDB* stores flexible document-like records; *DynamoDB* is Amazon's managed cloud database.

**Read path** — The sequence of places a database looks when you ask for a record (memory first, then the disk files, and so on). A long read path means slow reads.

**Cache / Redis / Memcached** — A *cache* is a small fast store of recently used results so repeated questions are answered quickly. *Redis* and *Memcached* are two popular in-memory systems used as caches.
- *Analogy:* keeping the answers to common homework questions on a sticky note instead of re-deriving them.

**Cache penetration** — Requests for things that are *not* in the cache and *do not exist* in the database either, so every one of them falls all the way through to the database. Attackers can use this to overload it.

**Rate limiting / throttling / backpressure** — *Rate limiting* caps how many requests one user may make per minute. *Throttling* deliberately slows traffic down. *Backpressure* is a system telling its senders "slow down, I'm overloaded".
- *Analogy:* a bouncer letting people in one at a time; a "please wait" sign at a full restaurant.

**High-throughput request tracking** — Keeping a count of requests per user or per address when millions arrive every second. (It is exactly what Count-Min Sketch is good at.)

**Partitioning / sharding / consistent hashing** — *Partitioning* (or *sharding*) splits a huge dataset into pieces (shards) stored on different computers. *Consistent hashing* is a clever way of assigning items to computers so that adding or removing a computer moves only a few items.

**Hash distribution** — How evenly a hash function (a scrambling formula, explained later in "Core Concepts") spreads items across its possible outputs. A good one spreads them evenly.

</details>

- Chapter 01 — Computer Systems and Hardware Foundations (Memory hierarchy, CPU caches, bitwise arithmetic)
- Chapter 07 — Storage Engines and Database Internals (LSM-Trees, SSTables, MemTables)
- Chapter 13 — NoSQL Databases: Cassandra, MongoDB, DynamoDB (SSTable read paths)
- Chapter 14 — Caching: Redis, Memcached, and Cache Design Patterns (Redis data structures, cache penetration)
- Chapter 19 — Rate Limiting, Throttling, and Backpressure (High-throughput request tracking)
- Chapter 24 — Data Partitioning, Sharding, and Consistent Hashing at Scale (Hash distributions)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A goal sentence describing what you will be able to do after the chapter. "Analyze", "Apply", "Compare", "Explain" are verbs that say how deeply.

**Set membership** — The question "is this item in this collection?" A Bloom filter and a Cuckoo filter both answer it approximately.

**Bloom filter** — A compact structure for set membership. It is a long row of bits (switches) that starts all-off. To add an item, you flip a few switches on. To check an item, you look at those same switches. If any is off, the item is definitely not there; if all are on, it is probably there. It can be wrong by saying "probably yes" for something never added, but it never says "no" for something that was added.
- *Analogy:* a coat-check with a small board of lights: it can tell you "definitely nobody checked that coat" quickly.

**Bit array** — A long row of single bits, each 0 or 1.

**Hash function** — A formula that turns any input (a name, a URL, a number) into a seemingly random-looking number, always the same number for the same input.
- *Example:* `hash("alice")` might always give 3, and `hash("bob")` might always give 7. You cannot work backwards from 7 to "bob".

**Independent hash functions** — Several different hash functions whose outputs do not predict one another. A Bloom filter uses several to pick several switches per item.

**False positive** — The structure says "yes, it's there" when it is not. A **false negative** is the opposite (says "no" when it is there). Bloom filters have false positives but never false negatives.

**Capacity equations** — Formulas that tell you how big the structure must be (how many bits) for a number of items and a chosen error rate.

**Kirsch-Mitzenmacher optimization** — A 2006 trick (named after its two inventors) showing that you only need two hash functions and some simple arithmetic to imitate as many hash functions as you want. It saves CPU time.

**Counting Bloom filter** — A Bloom filter where each switch is replaced by a small counter, so items can be removed by subtracting 1. Costs more memory.

**Memory overhead / lookup efficiency / deletion capabilities** — The *extra* memory a structure needs; how fast it answers a question; whether it can remove items. These are the three axes the chapter uses to compare structures.

**HyperLogLog (HLL)** — A structure that estimates the number of different items in a huge collection using a tiny fixed amount of memory. It watches the hash values for rare patterns (many leading zeros) to guess how many items there were.

**Register** — A tiny numbered storage cell. In HLL each register stores one small number.

**Leading zeros** — The 0s at the *start* of a binary number. `0001011` has three leading zeros. The rarer a long run of leading zeros, the more items you must have seen to run into one.

**Harmonic mean** — A kind of average that is not thrown off by a few very big numbers. Computed as the number of values divided by the sum of their reciprocals (1/x).
- *Example:* the ordinary average of 1, 1 and 100 is 34; the harmonic mean is about 1.5. It stays close to the small, typical values.

**Bias correction** — Adding a fixed adjustment so an estimate is not systematically too high or too low.

**Count-Min Sketch (CMS)** — A grid of counters used to estimate how many times each item has appeared. It never undercounts; it can overcount because of collisions (two items landing on the same counter). *(Details in "Core Concepts".)*

**Frequency distribution** — Which items appear how many times (for example, "a few IPs appear a million times, most appear once").

**Unbounded streaming data** — A stream that never ends and is too large to store, so you must process it using fixed memory.

**Skip list** — A sorted linked list with random "express lanes" above it, so you can search in O(log N) steps (the search time grows very slowly: roughly 1 more step each time the data doubles).

**Balanced tree / Red-Black tree / AVL tree** — Sorted tree structures that constantly reshuffle themselves ("rotations") so that no branch gets too long. Red-Black and AVL are two specific recipes for that.

**Concurrent / in-memory storage engine** — *Concurrent* means many threads (parallel workers) use it at the same time. *In-memory* means the data lives in RAM.

**LevelDB / RocksDB** — Two key-value storage engines (made by Google and Facebook respectively), both built on LSM-trees.

**Redis Sorted Sets** — A Redis feature that keeps items ordered by a score (for example, a leaderboard). It is internally built on a skip list.

**Failure mode / saturation** — A *failure mode* is a particular way something can go wrong. *Saturation* here means a Bloom filter has so many bits switched on that it almost always answers "probably yes", making it useless.

**Adversarial collision attack** — An attacker deliberately choosing inputs that collide (land on the same slots) to confuse or overload the structure.

**Hash function bias** — A hash function that spreads items unevenly (favouring some outputs), which breaks the statistical guarantees.

</details>

By the end of this chapter you will be able to:

1. Analyze the mathematical foundations, capacity equations, and false-positive probabilities of **Bloom Filters**.
2. Apply the **Kirsch-Mitzenmacher optimization** to simulate $k$ independent hash functions using only two base hashes.
3. Compare and contrast standard Bloom Filters, **Counting Bloom Filters**, and **Cuckoo Filters** across memory overhead, lookup efficiency, and deletion capabilities.
4. Deconstruct **HyperLogLog (HLL)** down to register bits, leading-zero estimation, and harmonic mean bias correction.
5. Implement a **Count-Min Sketch (CMS)** to detect heavy hitters and frequency distributions in unbounded streaming data.
6. Explain why **Skip Lists** are preferred over balanced trees (Red-Black / AVL) for concurrent in-memory storage engines (LevelDB, RocksDB MemTables, Redis Sorted Sets).
7. Diagnose and prevent failure modes: Bloom filter saturation degradation, Count-Min Sketch adversarial collision attacks, and hash function bias.

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed storage engine** — Database software that spreads its data over many computers. (A *storage engine* is the part that actually stores and retrieves the bytes.)

**Key / key-value store** — A *key* is the label you use to look something up (like `user_999888`). A *key-value store* is a database that maps keys to values, like a giant dictionary.

**Apache Cassandra / RocksDB** — A distributed NoSQL database and an embeddable storage engine. *(explained fully in "Importance" above)*

**NVMe SSD** — A very fast type of solid-state disk (no moving parts) that plugs directly into the computer's fast data bus. Fast for a disk, but still thousands of times slower than RAM.

**SSTable / MemTable** — The sorted files on disk and the sorted table in RAM that hold a database's data. *(explained fully in "Prerequisites" above)*

**Client / query / read** — A *client* is a program that asks a server for something. A *query* is a question asked to a database; a *read* is a query that fetches data.

**Binary search** — A fast way to find an item in a sorted list: look in the middle, decide which half the item is in, repeat. 1 billion items need only about 30 steps.
- *Analogy:* guessing a number between 1 and 100: "50? higher. 75? lower..."

**Index (of an SSTable)** — A small table that tells you where in the file each key lives, like the index at the back of a book.

**Authoritatively** — With the final, certain answer. "Authoritatively conclude key not found" means the system must check everything before it is allowed to say no.

**Queries per second / UUID** — *Queries per second (QPS)* is how many questions arrive every second. A *UUID* is a long random-looking identifier such as `3f2b…` designed to be unique.

**Cache penetration / DoS (Denial of Service)** — Requests for non-existent keys that skip the cache and hit the database; a *DoS attack* tries to overwhelm a service so it stops responding. *(cache penetration explained fully in "Prerequisites" above)*

**Saturate / collapse** — To *saturate* a resource is to use 100% of it so nothing is left. The system then *collapses*: it becomes so slow it effectively stops.
- *Analogy:* a road so jammed with cars that nothing moves.

**Bits per key / ~600 MB for 500M keys** — "9.6 bits per key" means each stored item costs 9.6 switches. "500M" = 500 million. 500,000,000 × 9.6 bits ≈ 4.8 billion bits ≈ 600 million bytes = 600 MB.

**Nanosecond (ns) / "< 50 ns"** — One billionth of a second. Light travels only 30 cm in one ns. A CPU can do a handful of steps in 50 ns; a disk read takes tens of thousands of ns or more.

**FALSE / TRUE (boolean)** — The two possible answers to a yes/no question in programming: `TRUE` = yes, `FALSE` = no.

**Google BigQuery, Snowflake, Datadog** — Three companies' cloud services: BigQuery and Snowflake run questions over very large datasets; Datadog collects monitoring data from many servers.

**Real-time analytics platform** — A service that computes statistics on data as it arrives, rather than overnight.

**DAU (Daily Active Users)** — The number of *different* people who used a product on a given day. A classic distinct-count metric.

**Enterprise customer** — A large organisation (as opposed to an individual) paying for a service.

**Unique devices** — Different phones/computers, counted once each no matter how many times they connect.

**Standard error** — A measure of how far an estimate typically is from the truth. "0.81%" means a typical estimate is within about 1 percent of the real value.

**VM (Virtual Machine)** — A rented slice of a computer that behaves like its own computer. "A single small VM" means one cheap rented computer.

**Memory reduction "133,000×"** — The memory shrinks to 1/133,000 of the original. 8 TB ÷ 60 MB ≈ 133,000.

**Cluster / node** — A *cluster* is a group of computers cooperating; each computer in it is a *node*. "Multi-node distributed cluster" = many computers working together.

**Formula notation (∑, ×, ≈, \text{…})** — `\times` means ×; `\approx` means ≈ (approximately equal). The chapter's block equations are written in LaTeX, a math typesetting language; you can read them as ordinary maths.

</details>

Consider a distributed storage engine like Apache Cassandra or RocksDB holding 500 million keys across dozens of SSTables on NVMe SSDs. A client issues a read for key `user_999888`:
- Key `user_999888` does not exist in the database.
- Without probabilistic data structures, the storage engine must search the active MemTable, then open and perform binary search on the index of **every single SSTable on disk** before it can authoritatively conclude: *"Key not found"*.
- If an attacker sends 50,000 queries per second for non-existent random UUIDs (Cache Penetration / DoS attack), the database server saturates its disk I/O and collapses within seconds.

**With a Bloom Filter:**
- An in-memory bit array requiring only **9.6 bits per key (~600 MB of RAM for 500M keys)** sits in front of each SSTable.
- The Bloom filter inspects `user_999888` in CPU cache in **$< 50$ nanoseconds**.
- In **99% of cases**, the Bloom filter authoritatively returns `FALSE` ("Definitely does not exist").
- **Zero disk reads occur.** The system survives the attack with virtually no load on the storage subsystem.

Or consider a real-time analytics platform like Google BigQuery, Snowflake, or Datadog tracking **Daily Active Users (DAU)** across 5,000 enterprise customers:
- A large customer has 200 million unique devices connecting daily.
- Storing exact 64-bit device IDs in a hash set per customer requires:
  $$200,000,000 \times 8 \text{ bytes} \approx 1.6 \text{ GB of RAM per customer}$$
  Across 5,000 customers, this requires **$8\text{ Terabytes}$ of memory** solely to count unique visitors!
- With **HyperLogLog**, each customer's unique device count is tracked in **12 Kilobytes of memory with a standard error of $0.81\%$**:
  $$5,000 \times 12 \text{ KB} = \mathbf{60 \text{ Megabytes of RAM total}}$$
  A **$133,000\times$ memory reduction**, turning an impossible multi-node distributed cluster into a workload that fits on a single small VM.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that lets you reason about something complicated. A good one lets you predict what will happen without calculating everything.

**Unique elements / linearly** — *Unique elements* are the distinct items stored. *Linearly* means growing in a straight line: double the items, double the memory. Written $O(N)$ (*O of N*, where N is the number of items).

**Discarding the original data** — The trick of the whole chapter: throw away the actual items and keep only a small "fingerprint" (summary) of them. You can no longer list the items, but you can still answer certain questions about them.
- *Analogy:* keeping only the final score of a football match instead of a recording of the whole game.

**Structural patterns / hash projections** — *Hash projection* = a number produced by a hash function that stands in for the original item. *Structural patterns* are features of those numbers (for instance, "the longest run of leading zeros").

**False positive / false negative** — A wrong "yes" and a wrong "no". Bloom filters can give the first, never the second. *(explained fully in "Learning Objectives" above)*

**Estimate / bounded statistical guarantee** — An *estimate* is a close-but-not-exact answer. A *bounded guarantee* says exactly how close, and how often: "the estimate is within ±ε of the truth with probability 1 − δ".

**ε (epsilon) and δ (delta)** — Greek letters used as tiny numbers. ε is the allowed size of the error (e.g. 0.01 = 1%). δ is the allowed chance that the guarantee fails (e.g. 0.001 = 0.1%), so 1 − δ is the confidence (99.9%).
- *Example:* "within ±1% with probability 99.9%".

**± (plus-or-minus)** — "Up or down by". 100 ± 5 means anywhere from 95 to 105.

**Probability** — A number between 0 (impossible) and 1 (certain) saying how likely something is. 0.5 means a fair coin flip.

**Statistical certainty** — Being sure about the *pattern* of many events (a coin lands heads about half the time) even though you are unsure about any single event.

</details>

> **Exact data structures require memory that scales linearly with the number of unique elements ($O(N)$). Probabilistic data structures break this law by discarding the original data and storing only structural patterns, leading-zero frequencies, or hash projections. They trade exact answers for bounded statistical guarantees: they can return False Positives, but NEVER False Negatives (Bloom), or guarantee that their estimate is within $\pm \epsilon$ with probability $1 - \delta$ (Count-Min Sketch, HyperLogLog). At scale, precision is a luxury; statistical certainty is engineering.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy / intuition** — An *analogy* explains something unfamiliar by comparing it to something familiar. *Intuition* is the gut-level feel for why an idea works.

**Bloom filter** — A row of switches (bits), all off at the start. Adding an item flips on a few switches chosen by hash functions. Checking an item looks at those switches: any off → definitely absent; all on → probably present. *(explained fully in "Learning Objectives" above)*

**Bouncer / VIP list** — The story's doorman checks guests against a VIP list. The Bloom filter plays the role of a cheap shortcut that avoids reading the whole list at the door.

**Light switch / flipping ON** — Each bit in the bit array is a switch. "Flipped ON" means the bit was changed from 0 to 1.

**Mathematical transformation (of a name)** — A calculation (a hash) that turns the name into a number. The same name always gives the same number.

**False positive / no false negatives** — A wrong "yes" (a stranger whose switches all happen to be on because of other guests) and never a wrong "no". *(explained fully in "Learning Objectives" above)* "1% of cases" means roughly 1 in 100 strangers is wrongly waved in.

**Fair coin / streak of heads** — A *fair coin* lands on heads half the time and tails half the time. A *streak* is a run of the same result in a row (H, H, H…). H = heads, T = tails.

**Probability of a streak ($(1/2)^{10} = 1/1024$)** — Each flip has a 1/2 chance of heads. For ten in a row you multiply 1/2 ten times: 1/1024. So you would need to try about 1,024 times before you expect to see it once.
- *Example:* flipping 2 heads in a row happens 1 in 4 tries; 3 in a row, 1 in 8.

**Statistical confidence** — How sure you can be that your estimate is close to the truth. One lucky streak could be a fluke; averaging many gives high confidence.

**HyperLogLog and registers** — HLL turns each item into random-looking bits (like coin flips), records the longest run of leading zeros ("streak"), and keeps a separate record in thousands of *registers* (little storage cells), then averages them to estimate the number of different items. *(explained fully in "Learning Objectives" above)*

**Cardinality** — The count of different items. *(explained fully in "Importance" above)*

**Binary pattern / bit pattern** — A number written with 0s and 1s, like 00101101.

**Parallel runs** — Many independent small experiments done side by side; their results are averaged so a single freak outcome does not mislead.

</details>

Think of probabilistic data structures through everyday physical analogies:

**The Bloom Filter (The Club Bouncer with a Memory Palette):**
- A nightclub has 10,000 VIP guests. Instead of carrying a 500-page guest list and reading every name at the door, the bouncer uses a sheet with 100,000 light switches.
- When a VIP registers, 5 switches corresponding to mathematical transformations of their name are flipped ON.
- At the door, when someone claims to be a VIP, the bouncer checks those 5 switches.
- If **even one switch is OFF**, the bouncer says with 100% certainty: *"You are definitely not on the list. Get out."* (No False Negatives).
- If **all 5 switches are ON**, the bouncer lets them in. In 1% of cases, other VIPs happened to flip those exact 5 switches by coincidence (False Positive). But the line moves 1,000 times faster.

**HyperLogLog (The Coin Toss Run):**
- You want to estimate how many times someone flipped a fair coin without counting every flip.
- You ask them: *"What was the longest continuous streak of HEADS you saw at the start of a flip sequence?"*
- If their longest streak was **1 head** ($H, T$), they probably flipped the coin 2 or 3 times.
- If their longest streak was **10 heads in a row** ($H, H, H, H, H, H, H, H, H, H, T$), the probability of that sequence is:
  $$\left(\frac{1}{2}\right)^{10} = \frac{1}{1024}$$
  You can estimate with high statistical confidence that they flipped the coin roughly **$1,000$ times**.
- HyperLogLog hashes incoming keys into random bit patterns, tracks the maximum run of leading zeros, and averages thousands of parallel runs (registers) to estimate cardinalities in the billions.

---

## Visual Explanation

### 1. The Bloom Filter Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bit / bit array** — A *bit* is one 0 or 1. A *bit array* is a long row of bits, numbered from 0 (the first) onward. "Size m = 16" means 16 bits, numbered 0 to 15 (not 1 to 16 — computers count from 0).
- *Analogy:* a strip of 16 light switches, labelled 0 to 15, all starting OFF.

**Index** — The number that says which position you mean. "Index 3" is the fourth switch (because counting starts at 0).

**`m`, `h1`, `h2`, `h3` (names)** — Short labels used in the diagram. `m` is the length of the bit array. `h1`, `h2`, `h3` are three different hash functions.

**Hash function** — A fixed formula that turns an input such as `"alice"` into a number. The same input always gives the same number; different inputs usually give different numbers that look random.
- *Example in the diagram:* `h1("alice") = 3` means "feed alice into formula 1 and out comes 3, which we use as a switch position". (The diagram uses invented small numbers; real hash functions output huge numbers that are then squeezed into the range 0–15, as you will see later.)

**Insertion / insert** — Adding an item to the structure. To insert "alice" we compute her three hash values (3, 7, 12) and flip bits 3, 7 and 12 to 1.

**Collision** — Two different items producing the same number. Here `h1("bob") = 7` lands on bit 7, which "alice" had already switched on. Collisions are normal and are exactly why false positives exist.
- *Analogy:* two guests who happen to be assigned the same coat hook.

**Query / look-up** — Asking "is this item in the set?". We compute the same hash values and look at those bits.

**Negative result / "DEFINITELY NOT PRESENT"** — If even one of the checked bits is 0, the item cannot have been inserted (insertion would have switched all its bits on). So the answer "no" is 100% reliable. This is called having **zero false negatives**.
- *Example:* "charlie" checks bits 3, 5, 12. Bit 5 is 0, so charlie was never inserted.

**False positive** — A wrong "probably yes". "eve" was never inserted, but her three bits (3, 10, 12) were all switched on by *other* items ("alice" and "bob"), so the filter wrongly says "PROBABLY PRESENT".
- *Why it matters:* this is the price paid for the tiny memory. The chapter later shows how to make this chance as small as you like.

**Diagram symbols (▲ │ ◄──)** — Just drawing characters: the arrows point at which bits were changed or which bit is the key one in the explanation.

**Initialised to 0** — "Initialised" means given a starting value before use. Starting every bit at 0 means "no item has been added yet".

</details>

```
Bit Array of Size m = 16 (All bits initialized to 0)

Index:   0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15
Bits:   [0] [0] [0] [0] [0] [0] [0] [0] [0] [0] [0] [0] [0] [0] [0] [0]

--- INSERTION OF "alice" ---
h1("alice") = 3
h2("alice") = 7
h3("alice") = 12

Bits:   [0] [0] [0] [1] [0] [0] [0] [1] [0] [0] [0] [0] [1] [0] [0] [0]
                     ▲               ▲                       ▲
                     │               │                       │
                  h1=3            h2=7                   h3=12

--- INSERTION OF "bob" ---
h1("bob") = 7  (Shared bit collision!)
h2("bob") = 10
h3("bob") = 15

Bits:   [0] [0] [0] [1] [0] [0] [0] [1] [0] [0] [1] [0] [1] [0] [0] [1]
                                     ▲           ▲                   ▲
                                    h1=7       h2=10               h3=15

--- QUERY 1: "charlie" (Negative Result) ---
h1("charlie") = 3 (Bit is 1)
h2("charlie") = 5 (Bit is 0!) ◄── Bit 5 is ZERO!
h3("charlie") = 12 (Bit is 1)
CONCLUSION: "charlie" is DEFINITELY NOT PRESENT (100% Certain, Zero False Negatives).

--- QUERY 2: "eve" (False Positive Event) ---
h1("eve") = 3  (Bit is 1, set by "alice")
h2("eve") = 10 (Bit is 1, set by "bob")
h3("eve") = 12 (Bit is 1, set by "alice")
CONCLUSION: "eve" is PROBABLY PRESENT! 
(Even though "eve" was NEVER inserted! This is a False Positive).
```

### 2. The Cuckoo Filter: Fingerprint Hashing & Eviction

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cuckoo filter** — A structure for "is this item in the set?" (like a Bloom filter) that stores a tiny *fingerprint* of each item and, unlike a Bloom filter, can delete items. It is named after the cuckoo bird, which pushes other birds' eggs out of the nest to make room for its own.

**Fingerprint** — A very short number (say 8 bits) computed from an item with a hash function. It is far smaller than the item itself, and many different items can share one fingerprint, but it is enough to say "probably the same item".
- *Analogy:* remembering only the first initial and shoe size of each guest instead of their whole file.

**Bucket / slot** — A *bucket* is a small box in an array; a *slot* is one space inside the box. "4 slots per bucket" means each box can hold up to 4 fingerprints.
- *Analogy:* a row of parking lots (buckets), each with 4 parking spaces (slots).

**Array** — A numbered row of items; position 0, 1, 2, … A "bucket array" is a row of buckets.

**Hexadecimal (0x4A)** — A way of writing numbers using 16 digits (0–9 and A–F). The prefix `0x` announces it. Two hex digits make exactly one byte (8 bits). `0x4A` is 74 in ordinary decimal and `01001010` in binary.

**Byte** — 8 bits. "1 byte" fingerprint = 8 bits = a number from 0 to 255.

**`hash_fingerprint(x)` / `hash(x)`** — Pseudo-code names (made-up function names in the diagram) for "compute the fingerprint of x" and "compute the hash of x".

**`b1`, `b2` — the two candidate buckets** — Each item may live in *either* of two buckets. `b1` is chosen by hashing the item; `b2` is computed from `b1` and the fingerprint.

**XOR (`^`, ⊕)** — A bit-level operation: compare two bits; the result is 1 if they are *different*, 0 if the same. Applied to whole numbers it works bit by bit.
- *Example:* 0110 XOR 0011 = 0101.
- *Key property:* doing the same XOR twice undoes it: `(a ^ b) ^ b = a`. That is why from `b1` you can reach `b2` and from `b2` you can get back to `b1` using only the fingerprint, never the original item.

**Partial-key cuckoo hashing** — The trick of finding the alternate bucket using only the *fingerprint* (a "partial key") rather than the full original key, thanks to XOR. This matters because the filter does not keep the original items.

**Eviction / victim / displaced** — When both candidate buckets are full, the filter kicks out an existing fingerprint (the *victim*) to make room for the new one. The victim is *displaced* and must move to its own alternate bucket. This may cause a chain of moves.
- *Analogy:* musical chairs where the person pushed out of a seat goes to their backup seat, pushing out someone else if it is also taken.

**`b_alt`** — The diagram's name for "the alternate bucket" of the displaced fingerprint.

**Bucket array with 4 slots** — The table has a fixed size; if it fills completely, new insertions fail.

**Diagram symbols (┌ ─ ┐ │ ▼)** — Box-drawing characters that draw the buckets and arrows; `[  ]` means an empty slot.

</details>

```
Bucket Array with 4 slots per bucket.

Item x:
  Fingerprint: f = hash_fingerprint(x) (e.g., 1 byte: 0x4A)
  Bucket 1: b1 = hash(x)
  Bucket 2: b2 = b1 ^ hash(f)  (Partial-Key Cuckoo Hashing!)

Case: Both Bucket b1 and Bucket b2 are FULL!
                    ┌────────────────────────┐
                    │ Bucket b1 (FULL)       │
                    │ [f1] [f2] [f3] [f4]    │
                    └───────────┬────────────┘
                                │ Kicks out victim (f3)!
                                ▼
                       [ Displaced f3 ]
                                │
                                ▼
            Calculates alternate bucket for f3:
                 b_alt = b_current ^ hash(f3)
                                │
                                ▼
                    ┌────────────────────────┐
                    │ Bucket b_alt           │
                    │ [  ] [f8] [f9] [  ]    │ ◄── Places f3 into empty slot!
                    └────────────────────────┘
```

---

## Core Concepts

### 1. Bloom Filters: Mathematics, Sizing, and Optimizations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bloom filter (Burton Howard Bloom, 1970)** — A space-efficient structure for approximate set membership (asking "is this item in the collection?"). A row of bits starts at all-0. Adding an item switches on several bits chosen by hash functions; checking looks at those same bits. Named after its inventor.
- *Analogy:* a rough sign-in sheet: you can tell quickly that someone *did not* sign in, but a yes might be a coincidence.

**Set** — A collection of distinct items where order does not matter, e.g. `{"alice", "bob"}`.

**Probability / probabilistic** — A number from 0 (never) to 1 (always) giving how likely something is. *Probabilistic* means results come with a chance of being wrong.

**Symbols m, n, k, p** — Single-letter names for numbers, as in algebra:
- `m` = how many bits the filter has,
- `n` = how many items you expect to add,
- `k` = how many hash functions (so how many bits per item),
- `p` = the false-positive probability (e.g. 0.01 = 1%).

**Hash function / independent / uniform / pseudo-random** — A *hash function* scrambles an input into a number. *Uniform* means every output is equally likely. *Independent* means one function's output does not predict another's. *Pseudo-random* means "behaves randomly even though it is fully determined by the input". The maths assumes this idealised behaviour.

**Probability that a bit is not set: 1 − 1/m** — There are `m` bits and a hash picks one of them at random, so the chance it picks one *particular* bit is 1/m, and the chance it *misses* it is 1 − 1/m.
- *Example:* with m = 100, a single hash misses bit 7 with probability 0.99.

**Exponent / $x^{kn}$** — Raising to a power means multiplying by itself that many times. `(1 − 1/m)^{kn}` multiplies the miss-probability `kn` times, once for each of the `k` hash functions of each of the `n` inserted items, so it is the chance a bit is *never* hit.

**Euler's number *e* (≈ 2.718) and $e^{-kn/m}$** — A special constant, about 2.71828, that shows up whenever something grows or decays continuously. For large m the exact expression `(1 − 1/m)^{kn}` is extremely close to `e^{-kn/m}`; the "≈" sign means "approximately equal". This is the standard shortcut mathematicians use.

**Natural logarithm (`ln`)** — The opposite of *e* raised to a power: `ln(e^x) = x`. Roughly: "what power of e gives this number?". `ln 2 ≈ 0.693`, and `ln` of a number smaller than 1 (like 0.01) is negative.
- *Example:* `ln(0.01) ≈ −4.605`.

**Log base 2 (`log₂`)** — "What power of 2 gives this number?". `log₂ 8 = 3` because 2³ = 8.

**Differentiate / minimise** — *Differentiating* (from calculus) finds the point where a formula stops going down and starts going up: its lowest point. The chapter does this to find the best `k` (not too few hash functions — filter lets in strangers; not too many — it fills with 1s too fast). You do not need to redo the calculus; just use the resulting formula.

**False positive probability ($p \approx (1 - e^{-kn/m})^k$)** — The chance that a never-inserted item looks present. The chance that one bit is on is `1 − e^{-kn/m}`; the item must have *all* `k` bits on, so you multiply that chance by itself `k` times.

**Optimal $k = (m/n)\ln 2 ≈ 0.693 × m/n$** — The best number of hash functions for the given size. *Optimal* means "the best possible".

**Required bit array size $m = −n \ln p / (\ln 2)^2$** — The formula that tells you how many bits you need for `n` items and a target error `p`. About `1.44 × log₂(1/p)` bits per item.
- *Example:* for p = 1% you need about 9.6 bits per item.

**Production sizing table** — "Production" means real, live systems used by real customers. The table lists the memory required for 10 million items at different error rates.
- *Bits per element (m/n)* — bits spent per stored item.
- *MB (Megabyte)* — here 1 MB = 1,048,576 bytes (the table divides bits by 8 and then by 1024×1024). For 10 M items at 1%: 96 million bits ÷ 8 ÷ 1,048,576 ≈ 11.44 MB.
- *10% (0.1)* — one wrong "yes" in every 10 non-members.

**Regardless of key size** — Only the bits per item matter. A Bloom filter does not store the items, so a 256-byte URL costs the same ~1.2 bytes (9.6 bits) as a short ID. **UUID** = a long random-looking unique ID; **JSON payload** = a block of structured text data such as `{"name":"Ann"}`.

**Cryptographic hash (SHA-256, MD5)** — A hash function designed to be hard to reverse or fake, used for security (passwords, signatures). That extra work makes it slow. *SHA-256* is a modern one; *MD5* is an old one that is now considered broken for security use.

**Non-cryptographic hash (MurmurHash3, xxHash64)** — Very fast hash functions that scramble well but are not designed to resist attackers. Perfect for Bloom filters.
- *Analogy:* a quick shuffle of a card deck versus sealing a bank vault.

**Kirsch-Mitzenmacher optimisation** — A 2006 result: compute just two hashes, h₁(x) and h₂(x), then produce as many "virtual" hashes as needed with `g_i(x) = h₁(x) + i·h₂(x)`, for i = 0, 1, …, k − 1. It is as good as `k` independent hashes.

**Modulo (`mod m`, `% m`)** — The remainder after division. `17 mod 5 = 2`. Using `mod m` squeezes any big number into the range 0 to m − 1, i.e. a valid bit position.
- *Example:* clock arithmetic: 15 o'clock is 3 o'clock (15 mod 12).

**`i ∈ [0, k−1]`** — "for i from 0 up to k − 1" (∈ means "is a member of").

**Overhead / asymptotic** — *CPU overhead* is the extra processor work. *Asymptotic* describes behaviour as the data gets very large; "no asymptotic loss" means the accuracy is no worse for big data.

**64-bit hash and "32-bit halves"** — A 64-bit hash is a 64-bit number; split it into two 32-bit numbers (the upper and lower halves) to get `h₁` and `h₂` from a single computation.

**CPU registers / arithmetic in registers** — *Registers* are the CPU's tiniest, fastest storage cells. Basic arithmetic (add, multiply, mod) on values already in registers takes about a nanosecond.

</details>

A Bloom filter (Burton Howard Bloom, 1970) is a space-efficient probabilistic data structure representing set membership.

#### Mathematical Foundation
Let:
- $m$: length of the bit array
- $n$: number of expected inserted elements
- $k$: number of independent hash functions

Assuming a uniform, independent pseudo-random hash distribution:
The probability that a specific bit is **not** set to 1 by a given hash function during one insertion is:
$$1 - \frac{1}{m}$$

After inserting $n$ elements, each using $k$ hash functions, the probability that a specific bit remains 0 is:
$$\left(1 - \frac{1}{m}\right)^{kn} \approx e^{-\frac{kn}{m}}$$

Therefore, the probability that a bit is 1 is:
$$1 - e^{-\frac{kn}{m}}$$

For an element not in the set, the probability that all $k$ hash functions map to bits that are already set to 1 (the **False Positive Probability** $p$) is:
$$p \approx \left(1 - e^{-\frac{kn}{m}}\right)^k$$

#### Optimal Number of Hash Functions ($k$)
To minimize the false-positive rate $p$ for a given $m$ and $n$, differentiate with respect to $k$:
$$k = \frac{m}{n} \ln 2 \approx 0.693 \times \frac{m}{n}$$

#### Required Bit Array Size ($m$)
To achieve a target false positive rate $p$ for $n$ elements:
$$m = -\frac{n \ln p}{(\ln 2)^2} \approx -1.44 \times n \log_2 p$$

#### Production Sizing Table ($n = 10,000,000$ elements)

| Target False Positive Rate ($p$) | Bits Per Element ($m/n$) | Optimal Hashes ($k$) | Total RAM for 10M Keys |
| :--- | :--- | :--- | :--- |
| **10% (0.1)** | 4.8 bits | 3 | **5.72 MB** |
| **1% (0.01)** | 9.6 bits | 7 | **11.44 MB** |
| **0.1% (0.001)** | 14.4 bits | 10 | **17.16 MB** |
| **0.01% (0.0001)** | 19.2 bits | 13 | **22.88 MB** |

*Notice:* Achieving a **1% false positive rate requires only 1.2 bytes per key**, regardless of how large the key itself is (UUID, 256-byte URL, or customer JSON payload).

#### The Kirsch-Mitzenmacher Optimization
Computing 7 to 10 independent cryptographic hashes (SHA-256, MD5) per key imposes severe CPU overhead.
In 2006, Adam Kirsch and Michael Mitzenmacher proved that **two hash functions are sufficient to simulate $k$ independent hash functions** without any asymptotic loss in false-positive performance:

$$g_i(x) = \left( h_1(x) + i \cdot h_2(x) \right) \pmod m \quad \text{for } i \in [0, k-1]$$

A single pass of a 64-bit non-cryptographic hash (e.g., **MurmurHash3** or **xxHash64**) produces two 32-bit halves ($h_1$ and $h_2$). All $k$ bit positions are calculated via basic arithmetic in CPU registers with zero additional hashing overhead.

---

### 2. Cuckoo Filters: Dynamic Deletions with Constant Space

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bloom filter** — A row of bits; adding an item turns a few on, checking looks at those bits. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Deletion** — Removing an item from the structure. A Bloom filter cannot do it safely: switching a bit from 1 to 0 might also erase evidence of *other* items that share that bit, causing false negatives.
- *Analogy:* two people share a coat hook; if you remove the hook, you lose both coats.

**Counting Bloom filter** — A Bloom filter where each bit is replaced by a small counter (here 4 bits, which can count 0–15). Adding increments the counters; deleting decrements them. It costs 4× the memory.

**Cuckoo filter** — A set-membership structure that stores short *fingerprints* in a table of buckets and supports deletion. *(explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**Constant space** — Memory that stays fixed no matter how many lookups you do.

**False positive rate (3%)** — How often the filter wrongly says "yes". "< 3%" means a stricter target than 3 wrong yeses in 100.

**Fingerprint (8-bit / 16-bit)** — A short hash of a key: 8 bits is one byte, 16 bits is two bytes. *(explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**Table of buckets / bucket index / `M`** — The filter is a table of `M` buckets numbered 0 to M−1; "bucket index" is a bucket's number.

**`b₁ = h(x) mod M`** — Compute the hash of the key `x` and take the remainder after dividing by `M` to get the first candidate bucket. *(modulo explained in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**`b₂ = (b₁ ⊕ h(fingerprint(x))) mod M`** — Compute the second bucket by XOR-ing (⊕) the first bucket number with a hash of the fingerprint. XOR is a bitwise "different?" operation; doing it twice gives you the original back, so `b₁ = b₂ ⊕ h(fingerprint)` too.
- *Why it matters:* to move a fingerprint to its other bucket the filter needs only the fingerprint it is holding and the bucket it is in — not the original key, which was never stored.

**Pseudo-code (the "Insertion Algorithm" box)** — Informal, programming-style step-by-step instructions that are not in any real language. An *algorithm* is a precise recipe for solving a problem.
- Step 1–2: compute the fingerprint and two buckets.
- Step 3: if either has an empty slot, store it there.
- Step 4: otherwise *kick*: pick one of the two buckets and a random slot, put the new fingerprint there, and take out the old one (the *victim*); then compute the victim's alternate bucket and try to place it there; repeat.
- Step 5: if after `MAX_KICKS` (a limit, e.g. 500) attempts nothing fits, the filter is considered full.

**`^` in code** — In many programming languages the `^` symbol means XOR (not "power").

**Evict / resident** — To *evict* is to kick out. The *resident* is the fingerprint already sitting in the slot.

**Resize** — Build a bigger table and re-insert everything.

**`delete(x)`** — Remove one copy of the fingerprint of `x` from bucket `b₁` or `b₂`. It works because fingerprints are actually stored.
- *Caveat:* deleting an item that was never inserted could remove another item's matching fingerprint. Only delete items you know you inserted.

**CPU cache / cache line / cache miss / L3** — A *CPU cache* is a small fast memory inside the processor. Data is moved in blocks called *cache lines* (typically 64 bytes). A *cache miss* means the data was not there and must be fetched from slower memory — tens to hundreds of times slower. *L3* is the largest and slowest of the CPU's caches (after L1 and L2).
- *Analogy:* grabbing items from your pocket (hit) versus walking to the garage (miss).

**Locality / contiguous** — *Contiguous* means neighbouring in memory. *Cache locality* is good when the data a program needs sits together. A Bloom filter touches `k` random spots (up to `k` misses); a Cuckoo filter touches two nearby buckets (about two cache lines).

**Bounded space efficiency / bits per element** — "Bounded" = fixed upper limit. For very low error rates (p < 0.001) a Cuckoo filter needs fewer bits per item than a Bloom filter.

**Authors' names (Fan, Andersen, Kaminsky, Mitzenmacher, 2014)** — Researchers who invented it; shown for credit and so you can look up the paper.

</details>

Standard Bloom filters cannot delete elements. If you flip a bit from 1 to 0 on deletion, you break membership checks for every other key that hashed to that same bit.

While **Counting Bloom Filters** replace each bit with a 4-bit counter (consuming $4\times$ the memory), **Cuckoo Filters** (Fan, Andersen, Kaminsky, Mitzenmacher, 2014) solve deletion while using **less memory than Bloom filters** when the target false positive rate is $< 3\%$.

#### How Cuckoo Hashing Works
A Cuckoo filter stores small **fingerprints** (e.g., 8-bit or 16-bit hashes of the key) in a table of buckets.
Each key has two candidate bucket indices:
$$b_1 = h(x) \pmod M$$
$$b_2 = \left( b_1 \oplus h(\text{fingerprint}(x)) \right) \pmod M$$

**The Elegance of Partial-Key Cuckoo Hashing:**
Notice the XOR ($\oplus$) relationship:
$$b_1 = b_2 \oplus h(\text{fingerprint}(x))$$
To find an alternate bucket, **the filter does not need to know the original key $x$**. It only needs the current bucket index and the fingerprint stored inside that bucket!

```
Insertion Algorithm:
1. Compute fingerprint f = hash_fingerprint(x)
2. Compute bucket b1 = hash(x), b2 = b1 ^ hash(f)
3. If b1 or b2 has an empty slot:
     Store f in that slot. Return SUCCESS.
4. If both buckets are full:
     Pick random bucket (b1 or b2), pick random slot.
     Swap: Evict existing resident f_old, place new f into the slot.
     f = f_old
     b = b ^ hash(f)  (Find alternate bucket for the displaced victim!)
     Repeat swap up to MAX_KICKS (e.g., 500).
5. If MAX_KICKS reached: Filter is FULL. Resize or return Failure.
```

#### Why Cuckoo Filters Outperform Bloom Filters in Production
1. **True Deletions:** `delete(x)` simply checks $b_1$ and $b_2$, finds the fingerprint matching $f$, and removes it from the bucket slot.
2. **CPU Cache Locality:** A Bloom filter query reads $k$ random bit locations scattered across a large memory buffer, causing up to $k$ CPU L3 cache misses. A Cuckoo filter checks only **two contiguous buckets**, fitting within two CPU cache lines.
3. **Bounded Space Efficiency:** For small false positive targets ($p < 0.001$), Cuckoo filters require fewer total bits per element than Bloom filters.

---

### 3. HyperLogLog: Cardinality Estimation in 12 KB

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cardinality / distinct count** — How many *different* items are in a collection, ignoring repeats. `[a, b, a, c, b]` has 5 entries but cardinality 3.

**`COUNT(DISTINCT user_id)`** — A database (SQL) command meaning: "count the different values in the `user_id` column". `COUNT` counts rows; `DISTINCT` removes repeats. Doing this exactly on millions of rows is expensive because the database must remember every ID it has seen.

**Cardinality estimation / estimator** — Guessing the count approximately instead of computing it exactly. The formula that produces the guess is the *estimator*; the written hat symbol `N̂` means "estimated value of N".

**HyperLogLog (HLL)** — An algorithm by Philippe Flajolet and co-authors (2007) that estimates cardinality in a tiny, fixed amount of memory with typical error under 1%. "Hyper" for its improvement over earlier "LogLog" methods.

**Hash → random coin tosses** — A good hash turns each item into a long random-looking string of bits. Each bit is like an independent fair coin flip (heads = 0, tails = 1). The same item always yields the same bits, so repeats do not change anything — which is exactly why HLL counts *distinct* items.

**Leading zeros** — The 0s at the start of a binary string. `0001…` has 3. The chance of the first `p` bits all being 0 and the next being 1 is $(1/2)^{p+1}$, like flipping `p` heads then a tail.
- *Example:* 1 in 2 hashes start with `1` (zero leading zeros); 1 in 4 with `01`; 1 in 8 with `001`.

**$\hat{N} \approx 2^{p+1}$** — If the longest run of leading zeros you saw is `p`, the guess is that about `2^{p+1}` different items have been hashed, because you would need roughly that many tries to see such a rare pattern.
- *Example:* seeing 9 leading zeros suggests about 2¹⁰ = 1,024 items.

**$2^{p}$ (powers of two)** — 2 multiplied by itself `p` times: 2³ = 8, 2¹⁰ = 1,024, 2¹² = 4,096.

**Single estimator hazard / outlier** — An *outlier* is a result far from typical. One lucky hash with 12 leading zeros would make the guess 4,096 even if you saw one item. Relying on one number is fragile.

**Stochastic averaging / register / bucket** — Instead of one number, split items into many groups using part of the hash, and keep a separate longest-run record for each group, then average. *Stochastic* means "involving randomness". A *register* is one such stored number, one per bucket.

**Register index** — The first `b` bits of the hash say *which* register this item belongs to. With `b` bits there are $m = 2^b$ registers. Redis uses b = 14, so m = 2¹⁴ = 16,384.

**ρ(w) (rho of w)** — Notation for "position of the first 1-bit in the remaining bits `w`" (so the number of leading zeros plus one). `M[j]` is register number `j`, and `M[j] = max(M[j], ρ(w))` means "keep the larger of the old and new values".
- *Why max?* Repeats of the same item give the same ρ, so nothing changes, and only rarer patterns update the register.

**Arithmetic mean vs harmonic mean** — The ordinary average adds everything and divides by the count; a single huge number drags it up. The harmonic mean uses reciprocals (1/x) so big outliers matter little. For HLL: $Z = 1 / \sum 2^{-M[j]}$ where ∑ ("sigma") means "add up over all j from 1 to m".

**Raw estimate $E = \alpha_m \cdot m^2 \cdot Z$** — Combine the harmonic-mean quantity with the number of registers squared and a constant α (*alpha*) to get the cardinality guess. **α_m** is a *bias-correction constant* (about 0.7213/(1 + 1.079/m)) found by the authors via an integral (a calculus operation) so the estimate is not systematically off. The integral expression is shown for completeness; you just use the final approximation.

**Linear Counting (small-range correction)** — When the real count is small (below 2.5 × m), many registers are still 0, and the main formula overestimates. HLL then switches to a simpler formula: `E* = m · ln(m / V)` where `V` is the number of empty (zero) registers. `ln` is the natural logarithm.
- *Analogy:* judging how many people are in a room by counting the empty chairs.

**Large-range correction / 32-bit saturation** — With only a 32-bit hash there are about 4.3 billion possible hash values; when the count approaches that, different items collide too often and counts are underestimated, so a correction using `2^32` is applied. With a 64-bit hash (Redis, BigQuery) this never matters in practice.

**Standard error (SE) and $1.04/\sqrt{m}$** — How far estimates typically stray. √m is the square root of m (the number that multiplied by itself gives m). More registers → smaller error. For m = 16,384, √m = 128, so SE = 1.04 / 128 ≈ 0.8125%.

**6 bits per register / $2^6 = 64$** — 6 bits can represent 64 different values (0 to 63). A register only stores a leading-zero count, and with b = 14 index bits only 50 hash bits remain, so the biggest value ever needed is 51, which fits comfortably. *Note:* the chapter's "between 0 and 64" is a loose round number; the real range is 0–63.

**Total memory arithmetic** — 16,384 registers × 6 bits = 98,304 bits; ÷ 8 = 12,288 bytes = 12 KB (using 1 KB = 1,024 bytes).

**Redis / BigQuery** — An in-memory database and Google's analytics service, both of which use HLL for approximate distinct counts.

</details>

Counting distinct elements (e.g., `COUNT(DISTINCT user_id)`) across millions of records is one of the most resource-intensive database operations. HyperLogLog (Philippe Flajolet et al., 2007) estimates cardinality up to billions of elements with a typical error of **$< 1\%$** using a tiny fixed memory allocation.

#### The Core Principle: Leading Zeros
When a key is hashed through a uniform 64-bit hash function, the output is equivalent to a sequence of random coin tosses.
The probability of observing $p$ consecutive leading zeros at the beginning of a hash binary string is:
$$P(\text{leading zeros} = p) = \left(\frac{1}{2}\right)^{p+1}$$

If you observe an element whose hash starts with $p$ zeros, a crude estimate of the total number of unique elements processed is:
$$\hat{N} \approx 2^{p+1}$$

#### The Hazard of a Single Estimator
A single outlier hash can ruin the estimate. If the very first inserted key happens to hash to `000000000000...` (12 leading zeros), the system would immediately estimate $2^{12} = 4,096$ unique elements when only 1 element was added!

#### HyperLogLog Refinement 1: Stochastic Averaging (Registers)
HyperLogLog divides the hash output into two parts:
1. **Register Index:** The first $b$ bits select one of $m = 2^b$ registers (buckets).
   - In Redis, $b = 14 \implies m = 2^{14} = 16,384$ registers.
2. **Leading Zero Count:** The remaining $64 - b$ bits are used to count the position of the first `1` bit ($\rho(w)$).
3. Each register stores only the **maximum** leading zero count observed for that specific bucket:
   $$M[j] = \max(M[j], \rho(w))$$

#### HyperLogLog Refinement 2: The Harmonic Mean
Instead of the arithmetic mean (which is destroyed by outliers), Flajolet used the **Harmonic Mean** of the register values to cancel out extreme values:

$$Z = \frac{1}{\sum_{j=1}^m 2^{-M[j]}}$$

The raw cardinality estimate $E$ is:
$$E = \alpha_m \cdot m^2 \cdot Z$$
Where $\alpha_m$ is a bias-correction constant:
$$\alpha_m = \left( m \int_0^\infty \left( \log_2 \left( \frac{2 + u}{1 + u} \right) \right)^m du \right)^{-1} \approx \frac{0.7213}{1 + 1.079/m}$$

#### HyperLogLog Refinement 3: Small and Large Range Corrections
- **Small Cardinality ($E < \frac{5}{2}m$):** If many registers are still 0, the harmonic mean overestimates. HLL switches to **LinearCounting** (measuring the proportion of empty registers $V$):
  $$E^* = m \ln\left(\frac{m}{V}\right)$$
- **Large Cardinality ($E > \frac{1}{30} 2^{32}$ for 32-bit hashes):** Corrects for 32-bit hash collision saturation:
  $$E^* = -2^{32} \ln\left(1 - \frac{E}{2^{32}}\right)$$
  *(Modern 64-bit implementations, like Redis and BigQuery, do not require large-range corrections).*

#### Standard Error Formula
The standard error of HyperLogLog depends strictly on the number of registers $m$:
$$\text{SE} = \frac{1.04}{\sqrt{m}}$$

For Redis ($m = 16,384$ registers):
$$\text{SE} = \frac{1.04}{\sqrt{16384}} = \frac{1.04}{128} \approx \mathbf{0.8125\%}$$
Since each register must store a value between 0 and 64 (representing up to 64 leading zeros), **6 bits per register** is sufficient ($2^6 = 64$):
$$\text{Total Memory} = 16,384 \text{ registers} \times 6 \text{ bits} = 98,304 \text{ bits} = \mathbf{12,288 \text{ Bytes (12 KB)}}.$$

---

### 4. Count-Min Sketch: Streaming Frequency & Heavy Hitters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Frequency** — How many times an item has occurred. "Frequency of an IP address" = how many requests came from it.

**Stream / unbounded stream** — Data that keeps arriving and never ends; you cannot store it all. *(explained fully in "Importance" above)*

**Sketch** — A tiny summary of a huge dataset that can answer certain questions approximately. Like a pencil sketch: not every detail, but you recognise the picture.

**Count-Min Sketch (CMS)** — A 2-D grid of counters (Graham Cormode & S. Muthukrishnan, 2005). Each row has its own hash function. To record an item, hash it once per row and add 1 to the chosen counter in each row. To ask "how often has this item appeared?", look at the same counters and return the *smallest* one.

**2-D array / depth `d` × width `w`** — A grid: `d` rows ("depth") and `w` columns ("width"). `C[i][j]` means "row i, column j". Rows are numbered 0 to d−1, so the diagram's "Row d" is loosely labelled (it should read row d−1, the last one).
- *Analogy:* d separate scoreboards, each with w boxes.

**Counter / update** — A number that goes up by 1 (or by a given amount) each time an item arrives. `C[0][42] += 1` is code meaning "add 1 to the value in row 0, column 42".

**IP address** — A number-like label (e.g. 192.168.1.1) identifying a computer on a network. Used here as the items being counted.

**Collision (in the sketch)** — Two different items hashing to the same column in a row, so they share a counter and inflate each other's count.

**Overestimation / one-sided error** — Collisions only ever *add* to a counter, never subtract, so the counter is always at least the true count. The sketch can overestimate, never underestimate. Taking the minimum across rows picks the row with the fewest collisions, giving the closest answer.
- *Example:* true count 150; counters 150, 152, 150, 159 → minimum 150.

**$C[i][h_i(x)] \ge$ True Frequency** — In symbols: each counter is greater than or equal to the real count.

**Stream volume N** — The total number of events seen so far.

**Error threshold ε (epsilon)** — The sketch's answer is within `ε × N` of the truth. With ε = 0.0001 and N = 1 billion that is at most 100,000.

**Confidence 1 − δ (delta)** — The probability that the above guarantee holds. δ = 0.001 → 99.9% confidence.

**Ceiling ⌈x⌉ and *e*** — ⌈x⌉ means "round up to the next whole number". `e ≈ 2.718` is Euler's number; `ln(1/δ)` is the natural logarithm of 1/δ. So width `w = ⌈e/ε⌉` and depth `d = ⌈ln(1/δ)⌉`.
- *Example:* ε = 0.0001 → w = 27,180; δ = 0.001 → ln(1000) ≈ 6.9 → d = 7 rows.

**Total memory sizing** — 27,180 × 7 = 190,260 counters × 4 bytes (a 32-bit integer is 4 bytes) ≈ 761 KB.

**Top-k / Heavy Hitters** — The `k` most frequent items. (This `k` is unrelated to the Bloom filter's `k`.) *Heavy hitters* are items consuming a large share of the stream: top DDoS attacker IPs or top trending searches.

**DDoS (Distributed Denial of Service)** — A flood of fake traffic from many computers meant to overwhelm a service. Identifying the heaviest senders helps block them.

**Min-heap** — A data structure that always keeps its *smallest* item at the front and lets you remove/replace it quickly. A "min-heap of size K" holds at most K items.
- *Analogy:* a leaderboard of the top K scores that always knows who is in last place of the top K, so a new score only needs beating that one.

**Heavy-hitters algorithm steps** — For every item: update the sketch, ask the sketch for its estimate, update/insert it in the heap if it qualifies (evicting the smallest if the heap is full).

**Evict** — Remove an item to make room.

**$O(1)$ update time** — The chapter says per-item work is constant. *Note:* heap updates actually take O(log K) (grows slowly with K), and the sketch work is O(d); both are tiny and independent of stream length, which is the real point.

</details>

While HyperLogLog counts unique items, the **Count-Min Sketch** (Graham Cormode and S. Muthukrishnan, 2005) tracks the **frequency of individual items** in an unbounded stream.

```
2D Array of Depth d x Width w
Counters initialized to 0

Row 0: [ 0 ][ 0 ][ 0 ] ... [ 0 ]  <-- Hash function h_0(x)
Row 1: [ 0 ][ 0 ][ 0 ] ... [ 0 ]  <-- Hash function h_1(x)
...
Row d: [ 0 ][ 0 ][ 0 ] ... [ 0 ]  <-- Hash function h_{d-1}(x)

--- UPDATE(item="IP_192.168.1.1", count=1) ---
Row 0: h_0("IP...") = 42  --> C[0][42] += 1
Row 1: h_1("IP...") = 118 --> C[1][118] += 1
Row 2: h_2("IP...") = 7   --> C[2][7] += 1
Row 3: h_3("IP...") = 95  --> C[3][95] += 1

--- QUERY(item="IP_192.168.1.1") ---
Look up counter at corresponding column in each row:
  C[0][42]  = 150
  C[1][118] = 152  (Collision occurred with another IP!)
  C[2][7]   = 150
  C[3][95]  = 159  (Collision occurred!)

RETURN MINIMUM: min(150, 152, 150, 159) = 150.
```

#### Why Minimum? (The Overestimation Principle)
Collisions in a Count-Min Sketch can **only increment** counters. Therefore, every counter value is guaranteed to be:
$$C[i][h_i(x)] \ge \text{True Frequency}(x)$$
The error is one-sided: a Count-Min Sketch **never underestimates frequency; it only overestimates**. Taking the **minimum** across all rows yields the counter with the fewest collisions, producing the tightest mathematical upper bound.

#### Mathematical Error Guarantees
Given:
- Error threshold: $\epsilon$ (the estimate is within $\epsilon \cdot N$ of the truth, where $N$ is total stream volume)
- Confidence: $1 - \delta$ (the error guarantee holds with probability $1 - \delta$)

The required array dimensions are:
$$\text{Width } w = \left\lceil \frac{e}{\epsilon} \right\rceil \approx \left\lceil \frac{2.718}{\epsilon} \right\rceil$$
$$\text{Depth } d = \left\lceil \ln\left(\frac{1}{\delta}\right) \right\rceil$$

**Example Sizing:**
To track frequencies across 1 billion streaming events such that the error is at most $0.01\%$ of stream volume ($\epsilon = 0.0001$) with $99.9\%$ confidence ($\delta = 0.001$):
$$w = \frac{2.718}{0.0001} = 27,180 \text{ columns}$$
$$d = \ln\left(\frac{1}{0.001}\right) = \ln(1000) \approx 7 \text{ rows}$$
$$\text{Total Counters} = 27,180 \times 7 = 190,260 \text{ counters}$$
Using 32-bit (4-byte) integer counters:
$$\text{Total Memory} = 190,260 \times 4 \text{ bytes} \approx \mathbf{761 \text{ Kilobytes of RAM}}.$$

#### Heavy Hitters Algorithm
To find the top-$k$ most frequent items (e.g., top 10 DDoS attack IPs or top trending search queries):
1. Maintain a Count-Min Sketch.
2. In parallel, maintain an in-memory **Min-Heap of size $K$** storing `(item, estimated_frequency)`.
3. For every incoming item:
   - Update the Count-Min Sketch.
   - Query its updated frequency from the sketch.
   - If the item is in the heap, update its value.
   - If the item is not in the heap, and its estimate is greater than the heap's minimum element:
     - Evict the minimum element, insert the new item into the heap.
4. The Min-Heap contains the top-$k$ heavy hitters in $O(1)$ stream update time.

---

### 5. Skip Lists: The Concurrent In-Memory Engine

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Linked list** — A chain of nodes, each holding a value and a pointer ("arrow") to the next node. To find something you walk along the chain one node at a time.
- *Analogy:* a treasure hunt where each clue tells you where the next one is.

**Sorted list / search** — Keeping items in order (3, 8, 12, 15, …) so you can find them faster.

**Binary search tree / balanced tree** — A tree where each node's left side holds smaller values and the right side larger values; *balanced* means no branch is much longer than the others, so searching takes about log₂ N steps.
- *Example:* 1 million items need only about 20 steps.

**Red-Black tree / AVL tree** — Two specific self-balancing trees. After inserts or deletes they fix themselves with *rotations* (reshuffling several nodes' pointers). They keep strict rules ("invariants") about their shape.

**Geometric invariant / rotation / global subtree rotation** — An *invariant* is a rule that must always be true. A *rotation* rearranges a part of the tree (a *subtree*) to restore the rule. Rotations touch several nodes at once, which is awkward when many threads work simultaneously.

**Skip List (William Pugh, 1990)** — A linked list with extra "express lanes". Level 0 contains every item in sorted order. Each higher level contains a random subset (each item is promoted to the next level by a coin flip, with probability 1/2), letting a search jump far ahead and then drop down a level. Searches, inserts and deletes take **O(log N)** steps on average.
- *Analogy:* a subway map: local trains stop everywhere (level 0), express trains stop at a few stations (higher levels).

**Probabilistic alternative** — It stays balanced "on average" thanks to random coin flips instead of strict rules.

**O(log N)** — The work grows very slowly with the data: doubling N adds about one step. 1 billion items ≈ 30 steps.

**Forward pointers / level / Head / NIL** — Each node has several pointers, one per level it belongs to. *Head* is the starting dummy node; *NIL* (nothing/null) marks the end of a list. In the diagram, to find 22 you start at the top level of Head, move right while the next value is not too big, and drop down a level when you would overshoot.

**Coin flip / random level assignment** — Heads → add another level; tails → stop. About half of the items reach level 1, a quarter level 2, and so on.

**Concurrency / thread** — *Concurrency* is many tasks in progress at once. A *thread* is one stream of instructions inside a program; modern programs use many threads on many CPU cores (processors).

**MemTable / LSM-tree** — The in-memory sorted table in databases like RocksDB and LevelDB, where all new writes land first. *(explained fully in "Prerequisites" above)*

**Global write lock / lock coupling / contention** — A *lock* is a "one at a time" sign: while one thread holds it, others must wait. A *global write lock* blocks every writer. *Lock coupling* means holding a lock on a node while grabbing the next. *Contention* is threads waiting on each other. Heavy contention wastes the extra CPU cores.
- *Analogy:* a single-lane bridge versus many parallel lanes.

**Multi-core scaling** — Getting more total work done as you add CPU cores; locks hurt it.

**Lock-free / atomic / CAS (Compare-And-Swap)** — *Atomic* means indivisible: no other thread can see it half done. *CAS* is a special CPU instruction: "change this value to NEW only if it is still OLD; tell me whether it worked". A thread that loses the race just retries rather than waiting on a lock, so no one is ever blocked.
- *Example:* two threads both read `next = A`; both try CAS(A→B); only one wins; the other sees it failed and retries.

**`std::atomic<Node*>::compare_exchange_weak`** — The C++ way to do a CAS. `std::atomic<Node*>` is a pointer to a `Node` that is safe to change from several threads; `compare_exchange_weak` is the CAS operation (the "weak" version may occasionally fail for no reason, so it is used inside a retry loop).

**Predecessor / successor** — The node just before / just after a given node in the list. An insert only changes these neighbours' pointers at each level.

**RocksDB, LevelDB, Redis Sorted Sets** — Storage engines and a Redis feature that use skip lists. *Note:* LevelDB's skip list allows one writer at a time with lock-free readers; RocksDB offers a concurrent variant. So "lock-free for all writers" is true only in some implementations.

**Microsecond (µs)** — One millionth of a second; "the exact same fraction of a microsecond" means essentially at the same instant.

</details>

A Skip List (William Pugh, 1990) is a probabilistic alternative to balanced binary search trees (Red-Black trees, AVL trees). While balanced trees enforce strict geometric invariants that require global subtree rotations, Skip Lists achieve $O(\log N)$ search, insertion, and deletion by assigning multi-level forward pointers through random coin flips.

```
Level 3:  [Head] ───────────────────────────────────────────────► [30] ──────────────────────────► [NIL]
             │                                                      │
Level 2:  [Head] ────────────────────────► [15] ────────────────► [30] ───────────────► [50] ─────► [NIL]
             │                               │                      │                     │
Level 1:  [Head] ──────────► [8] ────────► [15] ────────► [22] ──► [30] ──────► [41] ─► [50] ─────► [NIL]
             │                │              │              │       │             │       │
Level 0:  [Head] ─► [3] ──► [8] ─► [12] ─► [15] ─► [19] ─► [22] ─► [30] ─► [37] ─► [41] ─► [50] ─► [55] ─► [NIL]
```

#### Why RocksDB, LevelDB, and Redis Sorted Sets Choose Skip Lists
In high-throughput storage engines (LSM-Tree MemTables), thousands of concurrent threads write simultaneously.
- **The Red-Black Tree Concurrency Bottleneck:** Inserting into a Red-Black tree requires rebalancing rotations. A rotation modifies pointers across multiple branches of the tree, requiring a **global write lock** or complex fine-grained lock coupling that destroys multi-core CPU scaling.
- **The Skip List Concurrency Advantage:** An insertion into a Skip List only modifies the immediate predecessors and successors at each level. It can be implemented **lock-free using standard atomic Compare-And-Swap (CAS) pointers** (`std::atomic<Node*>::compare_exchange_weak`). Readers never wait; writers only contend if inserting adjacent nodes at the exact same fraction of a microsecond.

---

## Step-by-Step Execution

### Production Python Implementations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Step-by-step execution** — Walking through the real code of an idea one step at a time, to see exactly how it runs, instead of just reading the theory.

**Production (code)** — Code good enough to run in real, live systems used by real customers (as opposed to a quick demo). The chapter's examples are *simplified* to teach the ideas; real production code adds many more safety checks.

**Programming language / Python** — A *programming language* is a precise way of writing instructions a computer can follow. *Python* is a popular, beginner-friendly language. The three programs below are written in it.

**Code / source code / implementation** — *Code* is the written instructions. An *implementation* is a working version of an idea written as code.

**Comment (`# ...`)** — In Python anything after `#` on a line is a note for humans; the computer ignores it.

**Docstring (`""" ... """`)** — A description written in triple quotes just under a function name explaining what the function does.

**Variable and assignment (`x = 5`)** — A *variable* is a named box that holds a value. `x = 5` puts the value 5 into the box named `x`.

**Function (`def name(...):`)** — A named, reusable mini-program. `def` introduces ("defines") it; the words in parentheses are its *parameters* (the inputs); `return` hands back a result.
- *Analogy:* a recipe card with a name, a list of ingredients (parameters) and a finished dish (return value).

**Class and object (`class BloomFilter:`)** — A *class* is a blueprint for creating *objects*, bundles of data plus the functions that work on that data. `BloomFilter` is the blueprint; each filter you create is one object.
- *Analogy:* a cookie cutter (class) and the cookies (objects).

**Method / `self` / `__init__`** — A *method* is a function inside a class. `self` is the name each method uses to refer to "this particular object". `__init__` is a special method that runs automatically when a new object is created, to set it up (the *constructor*). Writing `self.n = 5` stores a value inside the object.

**Type hints (`: int`, `: float`, `: str`, `-> bool`)** — Optional labels saying what kind of value is expected: `int` = whole number, `float` = number with a decimal point, `str` = text, `bool` = True/False. `->` shows what a function returns. They help readers; Python does not enforce them.

**`import`** — Brings in code that someone else already wrote. `import math` loads Python's maths functions (`math.log`, `math.exp`, `math.ceil`). `import mmh3` loads a third-party library that implements the MurmurHash3 hash function. `import heapq` loads a library for heaps.

**Operators** — `+ - *` add, subtract, multiply; `/` divides giving a decimal; `//` divides and drops the remainder; `%` gives the remainder (modulo); `**` raises to a power (`2 ** 3 = 8`); `+=` adds to the variable in place; `==` asks "are these equal?" (a single `=` assigns).

**Library / package** — A collection of ready-made code you can reuse.

</details>

#### 1. Scalable Bloom Filter with Kirsch-Mitzenmacher Double Hashing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bloom filter / Kirsch-Mitzenmacher double hashing** — A row of bits plus `k` hash positions per item, where the `k` positions are produced from just two hashes: position_i = (h1 + i × h2) mod m. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)* *Note:* despite the heading, this code is a plain fixed-size Bloom filter; a truly "scalable" one adds extra sub-filters as it fills (described later in "Scenario 1: The Saturated Bloom Filter Disaster").

**`import math` / `import mmh3`** — Load Python's maths functions and the MurmurHash3 hash library. MurmurHash3 is a fast non-cryptographic hash; `mmh3` is its Python package. *(Python basics explained fully in "Production Python Implementations" above)*

**`class BloomFilter:` and `def __init__(...)`** — The blueprint for a filter and its set-up method. It receives `expected_elements` (how many items you plan to add, i.e. `n`) and `false_positive_rate` (the error you can tolerate, `p`) and saves them as `self.n` and `self.p`.

**`self.m = int(-(self.n * math.log(self.p)) / (math.log(2) ** 2))`** — The sizing formula $m = -n \ln p / (\ln 2)^2$ in code. `math.log` is the natural log (`ln`); `** 2` squares; `int(...)` chops off the decimals so m is a whole number of bits.
- *Example:* n = 1,000,000 and p = 0.01 gives about 9.585 million bits.

**`self.k = int(round((self.m / self.n) * math.log(2)))`** — The optimal hash count formula $k = (m/n)\ln 2$; `round` rounds to the nearest whole number first (7 for 1%).

**`self.num_bytes = (self.m + 7) // 8`** — Bits must be stored in whole bytes (8 bits each). Adding 7 before the integer division `// 8` rounds *up* so no bits are left out. (e.g. 9 bits → (9+7)//8 = 2 bytes.)

**`bytearray(n)`** — A Python container of `n` bytes, all starting at 0. It is the "row of switches", packed 8 per byte.

**`self.count = 0`** — A counter of how many items have been added, used to calculate how full the filter is.

**`def _get_hashes(self, item: str):`** — A helper method (the leading underscore is a convention meaning "for internal use"). It produces the `k` bit positions for an item.
- `h1 = mmh3.hash(item, seed=0, signed=False)` and `h2 = ... seed=1 ...` — Compute two hash numbers. A *seed* is a starting value that makes the same hash function behave like a different one. `signed=False` asks for a non-negative number.
- `for i in range(self.k):` — A loop that repeats for i = 0, 1, …, k−1 (`range(k)` produces those numbers).
- `yield (h1 + i * h2) % self.m` — `yield` hands back one value at a time (making this a *generator*) instead of building a whole list. The formula is Kirsch-Mitzenmacher; `% self.m` squeezes the result into a valid bit position.

**`def add(self, item)`** — Inserts an item. For each position it finds which byte holds the bit and where inside that byte:
- `byte_idx = bit_idx // 8` — the byte number (integer division by 8).
- `offset = bit_idx % 8` — the bit's position (0–7) within that byte (the remainder).
- `self.bit_array[byte_idx] |= (1 << offset)` — `1 << offset` builds a byte with only that one bit on (shift 1 left `offset` places, e.g. 1 << 3 = 00001000). `|=` is a bitwise OR-assign: it switches that bit on without disturbing the others.
- `self.count += 1` — counts the insertion.

**`def contains(self, item: str) -> bool:`** — Checks an item.
- `if not (self.bit_array[byte_idx] & (1 << offset)):` — `&` (bitwise AND) with the one-bit mask tests whether that bit is on (non-zero) or off (zero). `not` flips the meaning, so the line says "if the bit is off…".
- `return False` — one off bit proves absence ("Guaranteed not in set"); the function stops immediately.
- `return True` — if the loop finishes with every bit on, the item is "Probably in set".

**`def current_false_positive_rate(self) -> float:`** — Applies the formula $p \approx (1 - e^{-kn/m})^k$ with the current `count`. `math.exp(x)` is *e*ˣ, and `** self.k` raises to the power k. This is the number you would monitor to see saturation.

**Return type `-> bool` / `-> float`** — Declares the function returns True/False or a decimal.

</details>

```python
import math
import mmh3

class BloomFilter:
    def __init__(self, expected_elements: int, false_positive_rate: float):
        self.n = expected_elements
        self.p = false_positive_rate

        # Optimal bit array size: m = -(n * ln(p)) / (ln(2)^2)
        self.m = int(- (self.n * math.log(self.p)) / (math.log(2) ** 2))
        
        # Optimal hash functions: k = (m / n) * ln(2)
        self.k = int(round((self.m / self.n) * math.log(2)))
        
        # Bit array implemented as Python bytearray
        self.num_bytes = (self.m + 7) // 8
        self.bit_array = bytearray(self.num_bytes)
        self.count = 0

    def _get_hashes(self, item: str):
        """Kirsch-Mitzenmacher: Simulates k hashes using two 32-bit Murmur3 halves."""
        h1 = mmh3.hash(item, seed=0, signed=False)
        h2 = mmh3.hash(item, seed=1, signed=False)
        for i in range(self.k):
            yield (h1 + i * h2) % self.m

    def add(self, item: str):
        for bit_idx in self._get_hashes(item):
            byte_idx = bit_idx // 8
            offset = bit_idx % 8
            self.bit_array[byte_idx] |= (1 << offset)
        self.count += 1

    def contains(self, item: str) -> bool:
        """Returns True if probably present, False if DEFINITELY not present."""
        for bit_idx in self._get_hashes(item):
            byte_idx = bit_idx // 8
            offset = bit_idx % 8
            if not (self.bit_array[byte_idx] & (1 << offset)):
                return False  # Guaranteed not in set
        return True  # Probably in set

    def current_false_positive_rate(self) -> float:
        """Calculates current theoretical false positive rate based on inserted count."""
        return (1.0 - math.exp(-self.k * self.count / self.m)) ** self.k
```

#### 2. HyperLogLog Cardinality Estimator

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HyperLogLog / cardinality / register** — An estimator of the number of different items using many small "longest run of leading zeros" registers. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**`b` and `m = 2^b`** — `b` is the number of hash bits used to choose a register (default 14); `m = 1 << b` is the number of registers. `1 << b` shifts 1 left by b places, which equals 2 to the power b (1 << 14 = 16,384).

**`self.registers = bytearray(self.m)`** — One byte per register, all starting at 0. *Note:* this teaching version uses a full byte (8 bits) per register, so it takes 16 KB; the "12 KB" figure refers to the 6-bit packing used by Redis.

**`if / elif / else`** — Choose which code to run: the first condition that is true wins (`elif` = "else if"); `else` is the fallback. The code picks the bias constant α: fixed values for the tiny sizes 16, 32 and 64 registers, otherwise the formula 0.7213/(1 + 1.079/m). *(α explained fully in "3. HyperLogLog" above)*

**`self.m == 16`** — `==` compares for equality.

**`_clz` (count leading zeros)** — A helper that counts the zeros at the start of a number's binary form.
- `if x == 0: return max_bits` — an all-zero string has no 1-bit at all, so a maximum is returned (strictly it should be max_bits + 1; harmless in practice).
- `while (x & (1 << (max_bits - 1))) == 0:` — A *loop* that repeats while the top bit is 0. `x & mask` tests that bit.
- `count += 1` / `x <<= 1` — count one zero and shift the number left (move every bit one place up) so the next bit becomes the top one.
- `return count + 1` — Returns the position of the first 1-bit (ρ).
- `max_bits: int = 50` — a *default argument*: used if the caller gives none.

**`def add(self, item)`** —
- `h = mmh3.hash64(item, seed=42, signed=False)[0]` — Produce a 64-bit hash. `hash64` returns a pair of numbers; `[0]` picks the first. *(`[ ]` after a value means "take the element at this position", counting from 0.)*
- `idx = h >> (64 - self.b)` — `>>` shifts bits right. Moving right by 64 − b places keeps only the top `b` bits: that is the register number.
- `remaining = h & ((1 << (64 - self.b)) - 1)` — `(1 << n) - 1` builds a mask of n ones; `&` with it keeps only the lowest `64 − b` bits, i.e. everything *except* the register-index bits.
- `leading_zeros = self._clz(remaining, 64 - self.b)` — count the leading zeros of that remainder.
- `if leading_zeros > self.registers[idx]: self.registers[idx] = leading_zeros` — Keep the maximum seen (the register update $M[j] = \max(M[j], \rho)$).

**`def count(self) -> int`** —
- `z = sum(2.0 ** (-reg) for reg in self.registers)` — A *generator expression* inside `sum(...)`: for each register value, compute 2 to the power of minus that value, and add them up. This is the sum in the harmonic-mean formula.
- `raw_estimate = self.alpha * (self.m ** 2) / z` — The formula $E = \alpha_m m^2 Z$ written out.
- `if raw_estimate <= 2.5 * self.m:` — Small-range check: `<=` means "less than or equal to".
- `empty_registers = self.registers.count(0)` — how many registers are still 0 (`V`).
- `return int(round(self.m * math.log(self.m / empty_registers)))` — the Linear Counting formula $m \ln(m/V)$, rounded to a whole number.
- `return int(round(raw_estimate))` — otherwise return the main estimate.

**Docstring and "~12KB memory"** — The note says 16,384 registers × 6 bits ≈ 12 KB in a bit-packed implementation.

</details>

```python
import math
import mmh3

class HyperLogLog:
    def __init__(self, b: int = 14):
        """
        b: Number of index bits.
        m = 2^b registers. (b=14 -> 16,384 registers, ~12KB memory)
        """
        self.b = b
        self.m = 1 << b
        self.registers = bytearray(self.m)

        # Alpha bias correction constant
        if self.m == 16:
            self.alpha = 0.673
        elif self.m == 32:
            self.alpha = 0.697
        elif self.m == 64:
            self.alpha = 0.709
        else:
            self.alpha = 0.7213 / (1.0 + 1.079 / self.m)

    def _clz(self, x: int, max_bits: int = 50) -> int:
        """Counts leading zeros in bitstring."""
        if x == 0:
            return max_bits
        count = 0
        while (x & (1 << (max_bits - 1))) == 0:
            count += 1
            x <<= 1
        return count + 1

    def add(self, item: str):
        # Generate 64-bit hash (signed=False)
        h = mmh3.hash64(item, seed=42, signed=False)[0]

        # Extract register index from first b bits
        idx = h >> (64 - self.b)

        # Remaining 64 - b bits for leading zero estimation
        remaining = h & ((1 << (64 - self.b)) - 1)
        leading_zeros = self._clz(remaining, 64 - self.b)

        # Update register with maximum
        if leading_zeros > self.registers[idx]:
            self.registers[idx] = leading_zeros

    def count(self) -> int:
        """Computes cardinality using Harmonic Mean with Small-Range Correction."""
        # Harmonic mean: Z = 1 / sum(2^-M[j])
        z = sum(2.0 ** (-reg) for reg in self.registers)
        raw_estimate = self.alpha * (self.m ** 2) / z

        # Small range correction (LinearCounting when estimate <= 2.5 * m)
        if raw_estimate <= 2.5 * self.m:
            empty_registers = self.registers.count(0)
            if empty_registers != 0:
                return int(round(self.m * math.log(self.m / empty_registers)))

        return int(round(raw_estimate))
```

#### 3. Count-Min Sketch with Heavy Hitter Detection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Count-Min Sketch / heavy hitters** — A grid of counters (d rows × w columns) that estimates how often each item appears (never too low, maybe too high), plus a list of the top K most frequent items. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

**Default arguments (`epsilon: float = 0.001, delta: float = 0.01`)** — Values used when the caller does not supply any. ε is the error size (as a fraction of stream volume), δ the failure probability. *(explained fully in "4. Count-Min Sketch" above)*

**`math.ceil` and `math.e`** — `math.ceil(x)` rounds up to a whole number; `math.e` is Euler's number 2.718…. So `w = ceil(e/ε)` and `d = ceil(ln(1/δ))` — the sizing formulas.

**List and list comprehension (`[[0] * self.w for _ in range(self.d)]`)** — A *list* is an ordered collection written with square brackets, e.g. `[0, 0, 0]`. `[0] * w` makes a list of w zeros. The *list comprehension* `[... for _ in range(d)]` repeats that d times, giving a list of d separate rows: the 2-D table of counters. `_` is a throw-away name meaning "I don't use this value".

**`self.table[row][col] += count`** — `table[row][col]` picks one counter (row, column); `+= count` increases it.

**`for row in range(self.d):`** — loop over each row 0 to d−1. **`col = mmh3.hash(item, seed=row, signed=False) % self.w`** — hash the item with a different seed per row (making each row use a "different" hash function) and take it modulo the width to get a column.

**`total_count`** — The total number of events added so far (`N`).

**`estimate(self, item)`** — Builds a list `estimates` (one counter value per row, using another list comprehension) and returns `min(estimates)`, the smallest. `min()` is a built-in function returning the smallest value.

**`class HeavyHittersTracker`** — Combines the sketch with a min-heap of the top K.
- `top_k: int = 10` — how many heavy hitters to keep.
- `self.heap = []` — an empty list used as a heap of `(estimated_count, item)` pairs. A *tuple* `(a, b)` is a fixed pair of values.
- `self.in_heap = {}` — an empty *dictionary* (dict): a table of key → value pairs, here item → latest estimated count; it answers "is this item in the heap?" instantly.

**`add(self, item, count=1)`** —
- `self.cms.add(item, count)` and `est = self.cms.estimate(item)` — record it and read back its estimated count.
- `if item in self.in_heap:` — the `in` operator asks whether the key exists in the dictionary.
- `self.in_heap[item] = est` — update its stored estimate.
- `self.heap = [(freq, name) for name, freq in self.in_heap.items()]` — rebuild the heap from the dictionary. `.items()` gives the key/value pairs; each pair is flipped to (count, name). *Note:* rebuilding costs time proportional to K per update, so the chapter's claim of constant-time updates is approximate; a production version would avoid the rebuild.
- `heapq.heapify(self.heap)` — rearranges a list into a valid min-heap in place.
- `else:` branch — a new item: `if len(self.heap) < self.top_k:` (`len` = the length/number of entries) just add it using `heapq.heappush(self.heap, (est, item))`.
- `elif est > self.heap[0][0]:` — if the heap is full, compare with the smallest entry. `self.heap[0]` is the root (the smallest pair) and `[0]` again picks its count.
- `evicted = heapq.heappushpop(self.heap, (est, item))` — push the new pair and pop the smallest in one step, returning the removed pair.
- `self.in_heap.pop(evicted[1], None)` — remove the evicted item from the dictionary; `None` is the "no value" default if it was missing.

**`get_top_k(self)`** — `sorted(self.heap, key=lambda x: x[0], reverse=True)` sorts from highest to lowest count. `lambda x: x[0]` is a one-line nameless function meaning "sort by the first element"; `reverse=True` flips the order.

**`return`** — gives the result back to whoever called the function.

</details>

```python
import math
import heapq
import mmh3

class CountMinSketch:
    def __init__(self, epsilon: float = 0.001, delta: float = 0.01):
        """
        epsilon: Error bound (factor of stream volume)
        delta: Error probability (confidence = 1 - delta)
        """
        self.w = int(math.ceil(math.e / epsilon))
        self.d = int(math.ceil(math.log(1.0 / delta)))
        self.table = [[0] * self.w for _ in range(self.d)]
        self.total_count = 0

    def add(self, item: str, count: int = 1):
        self.total_count += count
        for row in range(self.d):
            col = mmh3.hash(item, seed=row, signed=False) % self.w
            self.table[row][col] += count

    def estimate(self, item: str) -> int:
        """Returns the minimum count across all hash rows."""
        estimates = [
            self.table[row][mmh3.hash(item, seed=row, signed=False) % self.w]
            for row in range(self.d)
        ]
        return min(estimates)

class HeavyHittersTracker:
    def __init__(self, top_k: int = 10, epsilon: float = 0.0005, delta: float = 0.005):
        self.top_k = top_k
        self.cms = CountMinSketch(epsilon, delta)
        self.heap = []  # Min-heap of (estimated_count, item)
        self.in_heap = {}  # item -> estimated_count

    def add(self, item: str, count: int = 1):
        self.cms.add(item, count)
        est = self.cms.estimate(item)

        if item in self.in_heap:
            self.in_heap[item] = est
            # Reconstruct heap
            self.heap = [(freq, name) for name, freq in self.in_heap.items()]
            heapq.heapify(self.heap)
        else:
            if len(self.heap) < self.top_k:
                heapq.heappush(self.heap, (est, item))
                self.in_heap[item] = est
            elif est > self.heap[0][0]:
                evicted = heapq.heappushpop(self.heap, (est, item))
                self.in_heap.pop(evicted[1], None)
                self.in_heap[item] = est

    def get_top_k(self):
        return sorted(self.heap, key=lambda x: x[0], reverse=True)
```

---

## Deep Dive

### 1. Redis Memory Architecture: HLL Sparse vs. Dense Representation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Redis** — An in-memory database/cache that holds data in RAM for very fast access, often used for counters, caches and queues.

**Redis command (`PFADD hll:daily_users "user_123"`)** — A text instruction sent to Redis. `PFADD` ("PF" honours Philippe Flajolet) adds an element to a HyperLogLog; `hll:daily_users` is the *key*, the name of this counter (colons are just a naming habit); `"user_123"` is the element. `PFCOUNT` returns the estimated distinct count and `PFMERGE` combines HyperLogLogs.

**HyperLogLog (HLL)** — Estimates the number of different items using 16,384 small registers; each stores the longest run of leading zeros seen for its bucket. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Allocate** — Reserve a chunk of memory for use. Redis does not reserve the full 12 KB for a tiny set.

**Representation / encoding** — The way the same information is laid out in memory. Redis uses two layouts for one HLL.

**Sparse representation** — A compact layout used while most registers are still empty (0): rather than storing every zero, it stores only the interesting parts.

**Run-Length Encoding (RLE)** — A compression trick: instead of writing `0 0 0 0 0 0` you write "six zeros". Great when there are long runs of the same value.

**Opcode** — A short code (a byte or two) meaning an instruction or marker, here "a run of N zero registers" or "this register has value V".

**Hexadecimal and bit operators (`0x00`, `0x80`, `|`, `<<`)** — `0x00` and `0x80` are numbers in hexadecimal (base 16): 0x80 is 128, i.e. binary 10000000. `|` is bitwise OR (combine bits) and `<<` shifts bits left, so `0x80 | (run << 2) | value` packs a flag and two numbers into one byte.
- *Note:* the chapter's byte layouts are simplified; real Redis has three opcodes (ZERO, XZERO and VAL), but the idea is identical.

**Byte / bytes of memory / 100–500 bytes** — A byte is 8 bits. A small HLL can occupy only a few hundred bytes — roughly 25–100 times less than 12 KB.

**Promotion (sparse → dense)** — When the sparse form would use more space than the dense form (or a register value grows too big for it), Redis converts it.
- *Config key `hll-sparse-max-bytes`* — A Redis setting; its default 3,000 means "switch to dense when the sparse form exceeds 3,000 bytes". The "< 3,000 unique elements" in the chapter is a rough equivalent.

**Atomically** — As a single, uninterruptible step: other clients never see a half-converted state.

**Dense representation** — Always 16,384 registers × 6 bits = 12,288 bytes, regardless of how many items.

**Bit packing** — Squeezing values tightly with no wasted bits. Since 6 does not divide 8 evenly, a register's bits may spill across two bytes (e.g. R1 uses 2 bits of byte 0 and 4 of byte 1).

**Bit shifting and masking** — *Shifting* moves bits left/right; *masking* uses AND with a pattern to keep only certain bits. Together they extract a 6-bit value from the right place.

**O(1) CPU instructions** — A fixed, small number of processor steps, regardless of data size.

**Unique elements** — The distinct items added.

</details>

When you call `PFADD hll:daily_users "user_123"` in Redis, Redis does not immediately allocate the full 12 KB array.
Redis optimizes memory through two internal representations:

```
SPARSE REPRESENTATION (< 3,000 unique elements):
  - Uses Run-Length Encoding (RLE) to pack runs of empty (zero) registers.
  - If 500 contiguous registers have value 0, they are encoded as a 2-byte opcode:
    [0x00 | (run_length - 1)]
  - Single non-zero values are encoded as 1-byte or 2-byte opcodes:
    [0x80 | (run_length_zeros << 2) | value]
  - Memory consumption for a small set: ONLY 100 to 500 BYTES!

AUTOMATIC PROMOTION:
  - If a single register exceeds value 32 (requiring more bits than sparse opcode allows),
    OR if total sparse buffer exceeds `hll-sparse-max-bytes` (default 3,000 bytes):
  - Redis ATOMICALLY RE-ENCODES the data into DENSE REPRESENTATION.

DENSE REPRESENTATION (Fixed 12,288 Bytes):
  - Array of 16,384 6-bit registers tightly packed into 12 KB.
  - Since 6 bits does not align with 8-bit byte boundaries, registers span across byte borders:
    Byte 0: [R0: 6 bits][R1: 2 bits]
    Byte 1: [R1: 4 bits][R2: 4 bits]
    Byte 2: [R2: 2 bits][R3: 6 bits]
  - Bit shifting and bit masking extract register values in O(1) CPU instructions.
```

---

### 2. Adversarial Hash Collisions in Count-Min Sketches

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Count-Min Sketch** — A grid of counters that estimates item frequencies, always at or above the truth. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

**Cybersecurity** — Protecting computers and data from attackers.

**Network routing / gateway router** — *Routing* is deciding where network traffic should go. A *router* is a device that forwards traffic; a *gateway* sits at the edge of a network, the single door in and out.

**DDoS detection** — Recognising a flood of malicious traffic (a *Distributed Denial of Service* attack, many computers sending fake requests at once to knock a service over). *(explained fully in "Importance" above)*

**Per-IP rate limit** — A cap on how many requests a single IP address (a computer's network address) may send per time period. A Count-Min Sketch can cheaply count requests per IP.

**Adversarial / algorithmic complexity attack** — An *adversary* is an attacker. Such an attack deliberately feeds the system the exact inputs that make its algorithm behave badly (here, collide), rather than random ones.

**Reverse-engineering / seeds** — Discovering how something works by studying it. The hash functions are known if the attacker knows the algorithm (Murmur3) and the *seeds* (starting values `0, 1, 2, 3`).

**Colliding IPs / bucket coordinates** — Choosing fake addresses that map to exactly the same (row, column) counters as the victim.

**Math: $\{x_1, x_2, \dots, x_k\}$, $\forall i$, $h_i(x_1) = h_i(x_2) = h_i(x_{target})$** — Curly braces list a collection; `∀` means "for all"; the formula says every attacker address hashes to the same column as the target in every row `i`.

**Denial of Service via False Accusation** — The innocent user is blocked because the counters look high: the attacker made someone else look guilty.

**Random number generator / `/dev/urandom` / hardware true RNG** — A source of unpredictable numbers. `/dev/urandom` is a special file on Linux/macOS that returns cryptographically strong random bytes supplied by the operating system (seeded from hardware randomness). *Process startup* means when the program starts. Choosing random secret seeds each time makes the hash functions unpredictable to attackers. *(Strictly, `/dev/urandom` is the OS's secure generator rather than a raw hardware device.)* A keyed hash such as SipHash is the standard tool.

**Conservative Update** — An improvement: compute the item's current estimate $v_{\min} = \min_i C[i][h_i(x)]$ (the smallest of its counters), then only raise counters that currently equal that minimum. Counters already inflated by collisions are left alone. This sharply reduces overestimation, though it does not by itself stop a determined attacker, and it cannot support deletions. The secret seeds are the real defence.

**Architectural defense** — A protection built into the design of a system, not added afterwards.

</details>

In cybersecurity and network routing, Count-Min Sketches are deployed to detect DDoS attacks and enforce per-IP rate limits.
However, standard Count-Min Sketches are vulnerable to **Adversarial Algorithmic Complexity Attacks**:

1. An attacker discovers or reverse-engineers the hash functions used by the gateway router (e.g., standard Murmur3 with seeds `0, 1, 2, 3`).
2. The attacker crafts a collection of synthetic client IP addresses $\{x_1, x_2, \dots, x_k\}$ that **all hash to the exact same bucket coordinates** in the sketch:
   $$h_i(x_1) = h_i(x_2) = h_i(x_{\text{target}}) \quad \forall i$$
3. The attacker floods the gateway with low-volume traffic using these colliding IPs.
4. **The Result:** The counter for `x_target` reaches the rate limit threshold.
5. When the legitimate user at `x_target` sends a single valid request, the gateway inspects the sketch, sees an artificially inflated counter, and **blocks the innocent user** (`Denial of Service via False Accusation`).

#### Architectural Defenses:
1. **Secret Seed Randomization:** Randomize hash seeds using hardware true random number generators (`/dev/urandom`) on process startup. Hash seeds must remain strictly private.
2. **Conservative Update Optimization:** When updating the sketch for item $x$:
   - Do not increment all rows.
   - First query the current minimum: $v_{\min} = \min_i C[i][h_i(x)]$.
   - **Only increment counters that currently equal $v_{\min}$**.
   - Counters that are already higher due to past collisions are left unchanged. This drastically reduces overestimation error and mitigates collision attacks.

---

## Real-World Example

### Google Chrome Malicious URL Phishing Protection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Google Chrome** — The most widely used web browser (a program for visiting websites).

**Phishing** — A scam where a fake website imitates a real one (a bank or email login) to steal passwords.

**Malicious URL / domain** — A *URL* is a web address (like `http://example.com/page`). A *domain* is its name part (`example.com`). A malicious one leads to harmful content.

**Hybrid architecture** — A design combining two approaches: here a quick local check plus a slower authoritative remote check.

**Bloom filter (local, in-memory)** — Chrome keeps a compact Bloom filter of known-bad addresses on your own computer. *"FALSE"* = definitely not in the bad list → "Definitely Safe!". *"TRUE"* = maybe in the bad list. *(Bloom filter explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*
- *Note:* Chrome's Safe Browsing system has evolved; it now relies on hash-prefix lists and (optionally) real-time lookups. The Bloom-filter design here is a good illustration of the idea, not a precise description of today's implementation, and the figures (25 MB, 30 minutes) are illustrative.

**Client / client-side / synced** — The *client* is your own device; *synced* means kept up to date by downloading changes periodically ("every 30 minutes").

**Binary file / MB** — A file of raw bytes rather than readable text; "~25 MB" is about 25 million bytes.

**False positive / "Suspected Phishing"** — The filter might wrongly flag a safe site; hence the second check.

**Network call / API** — A *network call* sends a request over the Internet. An *API* (Application Programming Interface) is a defined way for one program to ask another for something. The *Safe Browsing API* is Google's service for authoritative verdicts.

**Truncated SHA-256 hash prefix** — SHA-256 is a cryptographic hash producing a 256-bit fingerprint of the URL; *truncated* means only the first few bytes (the *prefix*) are sent, so Google never sees the full address you are visiting. Several URLs share a prefix, which protects privacy.
- *Analogy:* telling a librarian only the first three letters of the book title.

**Authoritative verdict** — The final, trusted answer.

**Latency / "50 ms" / "< 1 µs"** — *Latency* is waiting time. A *millisecond (ms)* is a thousandth of a second; a *microsecond (µs)* a millionth. 50 ms delay on every page would be noticeable; under 1 µs is instant.

**Trillions of API calls** — A trillion is a million million (1,000,000,000,000).

**Benign** — Harmless, not malicious.

**Zero network traffic** — The common safe case needs no Internet request at all.

</details>

Google Chrome protects over 3 billion users from malicious phishing websites using a hybrid Bloom filter architecture:

```
[User Navigates to: "http://malicious-login-stealer.xyz"]
                           │
                           ▼
            [ Local Chrome In-Memory Bloom Filter ]
            (~25 MB binary file synced to client every 30 mins)
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
      [Returns FALSE]             [Returns TRUE]
     "Definitely Safe!"          "Suspected Phishing!"
     Proceed immediately.         (Could be False Positive!)
     Zero network call!                  │
                                         ▼
                          [ Full Safe Browsing API Check ]
                          Chrome sends truncated SHA-256 hash prefix
                          to Google Cloud API for authoritative verdict.
```

**Why this architecture is brilliant:**
- 99.9% of user web requests are for benign, safe domains.
- If Chrome queried Google's cloud API on every single hyperlink click, Google would receive trillions of API calls per hour, and every webpage load on Earth would be delayed by 50ms.
- The local client-side Bloom filter resolves **99.9% of safe URLs instantly on the user's laptop in $< 1\mu\text{s}$ with zero network traffic**.
- Only the microscopic fraction of suspected domains trigger a cloud API verification call.

---

## Failure Scenarios

### Scenario 1: The Saturated Bloom Filter Disaster

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario / incident / root cause** — A *failure scenario* is a story of how a system broke, told so you can avoid it. An *incident* is one real outage or slowdown. The *root cause* is the original reason behind it (not just the symptom).
- *Analogy:* a flooded kitchen (symptom) caused by a loose pipe (root cause).

**Apache Cassandra cluster / read latency** — A *cluster* is a group of computers running Cassandra (a distributed NoSQL database) together. *Read latency* is the waiting time for a read. "From 2 ms to 450 ms" means it became 225 times slower. (*ms* = millisecond = a thousandth of a second.)

**Bloom filter / saturation** — A row of bits where each added item switches on several; when too many items are added, almost every bit becomes 1 and the filter says "probably yes" to everything. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Batch ingestion / ETL (Extract, Transform, Load)** — *Ingestion* is loading data into a system; *batch* means a big chunk at once. *ETL* is a job that pulls data out of one place, reshapes it, and loads it into another (a "data migration").

**SSTable** — An immutable sorted file on disk holding part of a database. Each has its own Bloom filter. *(explained fully in "Prerequisites" above)*

**Provision / configured for N = 1,000,000** — To *provision* is to set up capacity in advance. The filter was sized for a million items, with a 1% error target, giving $m = 9.6$ million bits.

**Over capacity (15×)** — Receiving 15 times more than planned: 15,000,000 items in a filter built for 1,000,000.

**Formula $1 - e^{-7 \times 15{,}000{,}000 / 9{,}600{,}000}$** — The chance that a particular bit is on after n items with k = 7 hash functions. The exponent is −10.93, so $e^{-10.93}$ is about 0.00002 and the result is 0.99998, i.e. 99.998% of bits are 1. *(derivation in "1. Bloom Filters" above)*

**Disk read / NVMe / read queue / I/O wait** — A *disk read* fetches data from the SSD. *NVMe* is a fast SSD interface. The *read queue* is the line of waiting requests. *I/O wait* is the share of time the CPU just sits idle waiting for the disk (95% means it is almost always waiting).

**p99 latency** — The wait time that 99 out of 100 requests beat; only the slowest 1% are slower. It reveals how bad things are for unlucky users. "p99 collapses" means even the near-worst requests become very slow.

**Cluster-wide / collapse** — Happening on all machines of the cluster, not just one.

**Scalable Bloom Filter (Almeida et al.)** — A design that grows: when one filter reaches its planned capacity it is frozen (made *read-only*) and a new, bigger *sub-filter* is created for new items.

**Geometrically tighter error rate ($p \cdot r^k$)** — Each new sub-filter gets a stricter error target than the previous one, shrinking by a constant ratio `r` (a number below 1) each time, so the combined false-positive rate stays under control. (Here `k` is the sub-filter's index, not the hash count.)

**Query checks sub-filters in sequence** — To look up a key you ask each sub-filter. *Note:* the chapter says "If any sub-filter returns 0, the key is absent", but the correct rule is the opposite: the key is absent only if **every** sub-filter says no; if *any* says "probably present", the answer is "probably present".

**"Never allow a standard Bloom filter to accept writes past its design capacity"** — The core lesson: monitor how full it is and stop or grow it before it saturates.

</details>

```
Incident: Cassandra Cluster Read Latency Spikes from 2ms to 450ms.
Root Cause: Bloom Filter Saturation after Batch Ingestion.
```

**The Breakdown:**
1. A developer provisions an SSTable Bloom filter configured for $N = 1,000,000$ elements with target $p = 0.01$ ($m = 9.6\text{M bits}$).
2. An unexpected ETL data migration inserts **15,000,000 elements** into that table ($15\times$ over capacity!).
3. As $n$ increases while $m$ remains fixed, the probability of any bit being 1 approaches 100%:
   $$P(\text{bit is 1}) = 1 - e^{-\frac{7 \times 15,000,000}{9,600,000}} = 1 - e^{-10.93} = \mathbf{0.99998}$$
4. **The Collapse:** The Bloom filter bit array is nearly solid 1s.
5. The false positive rate surges from **1% to 99.9%**.
6. Every single query—whether the key exists or not—passes the Bloom filter and triggers physical disk reads across all SSTables on disk.
7. NVMe disk read queues saturate, I/O wait climbs to 95%, and database p99 latency collapses cluster-wide.

**The Fix: Scalable Dynamic Bloom Filters**
- Never allow a standard Bloom filter to accept writes past its design capacity $n$.
- Implement a **Scalable Bloom Filter** (Almeida et al.): When a sub-filter reaches capacity $n$, freeze it as read-only and instantiate a new sub-filter with an geometrically tighter error rate ($p \cdot r^k$).
- A query checks sub-filters in sequence. If any sub-filter returns 0, the key is absent.

---

### Scenario 2: The HyperLogLog Merge Collision Failure

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HyperLogLog (HLL)** — A fixed-size summary (an array of registers) that estimates the number of different items. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Cross-region / DAU report** — A *region* is a geographic cluster of data centres (US-East, EU-West). *Cross-region* means combining numbers from several. *DAU* = Daily Active Users, the number of different people who used the product that day. A *report* is a summary document or dashboard.

**Negative variance** — *Variance* here means the difference between two numbers (e.g. this week vs last). "Negative" means the numbers went down unexpectedly: a sign something is wrong.

**Precision `b` and registers `m = 2^b`** — `b` is the number of hash bits used to pick a register. Higher b = more registers = more accuracy and more memory: b = 14 → 16,384 registers; b = 12 → 4,096 registers.

**Microservice / Service A, Service B** — A *microservice* is a small program that does one job and talks to others over a network. A and B are two such programs, run in different regions.

**Bandwidth** — How much data can be sent over a network link per second; smaller HLLs use less when shipped between regions.

**Pipeline** — A chain of automated steps that moves and processes data (here: a nightly analytics job).

**Merge / union (`PFMERGE`)** — Combining two HLLs into one that estimates the number of different items across *both* (duplicates between them counted once). It works by taking, register by register, the larger of the two values. *PFMERGE* is the Redis command doing it.
- *Example:* register 5 holds 7 in one HLL and 9 in the other → merged value is 9.

**Geometrically identical / mismatched precision** — The registers must line up one to one, which requires the same `m`. Different sizes cannot be compared register by register without special conversion, which adds error. *(Note: some libraries can safely "fold" a larger HLL down to a smaller precision; the chapter describes the simple, safe rule of using the same precision everywhere.)*

**Re-folding / bias** — Squashing a bigger array into a smaller one; *bias* is a consistent error in one direction. The result here under-counted users by 42%.

**Standardise / data schema** — To *standardise* is to make everyone follow the same rule. A *schema* is a written definition of a dataset's structure and settings. `hll_precision_bits: 14` is a schema field meaning "always use 14 bits"; the colon pairs a name with its value, as in a configuration file.

**Executive reporting error** — A wrong number reaching company leaders who base decisions on it.

</details>

```
Incident: Cross-Region DAU Report Shows Negative Variance.
Root Cause: Merging HLL Registers with Mismatched Precision (b).
```

**The Breakdown:**
1. Service A in US-East implements HyperLogLog with $b = 14$ ($m = 16,384$ registers).
2. Service B in EU-West implements HyperLogLog with $b = 12$ ($m = 4,096$ registers) to save bandwidth.
3. The nightly analytics pipeline attempts to merge the two HLL buffers using Redis `PFMERGE` or custom union scripts.
4. **The Failure:** To merge two HLLs, their register arrays must be geometrically identical ($m_1 == m_2$). You cannot perform register-by-register maximum comparisons across arrays of different sizes without re-folding and introducing severe mathematical bias.
5. The resulting merged count underreported unique users by **$42\%$**, causing an executive reporting error.

**The Fix:**
- Standardize HLL precision across all microservices and pipeline consumers.
- Explicitly enforce in data schemas: `hll_precision_bits: 14` (fixed $b=14, m=16,384$).

---

## Performance Considerations

### CPU Cache Locality: Bloom vs. Cuckoo vs. Blocked Bloom Filters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance (considerations)** — How fast a system runs and what limits it.

**CPU cache** — A small, very fast memory inside the processor holding copies of recently used data. Data moves in fixed-size blocks called *cache lines* (usually 64 bytes = 512 bits). L1, L2 and L3 are successive levels: L1 is smallest and fastest, L3 largest and slowest of the three. *(Cuckoo filter cache lines were touched on in "2. Cuckoo Filters: Dynamic Deletions with Constant Space" above)*
- *Analogy:* your pocket (L1), your bag (L2), your car (L3), your home (RAM).

**Cache hit / cache miss** — A *hit* means the data was already in the cache (fast). A *miss* means it had to be fetched from slower memory, costing tens to hundreds of times longer.

**Locality** — Programs run faster when the data they need is stored close together. *Cache locality* is how well an algorithm obeys that.

**Standard Bloom filter** — Checks `k` random bit positions spread over a possibly huge array, so each check may cause its own cache miss.

**Blocked Bloom filter** — A variation: first choose one 64-byte block from the hash, then place all `k` bits *within that single block*, so one cache line holds everything needed.

**SIMD (Single Instruction, Multiple Data)** — CPU instructions that perform the same operation on many values at once (for example, check 8 or more bits in one step).
- *Analogy:* stamping eight forms at once with a multi-stamp instead of one by one.

**Cuckoo filter lookups** — Reads exactly two buckets, so at most two small memory touches.

**Nanosecond (ns)** — A billionth of a second. "~60–120 ns" versus "~10–18 ns" shows the blocked filter is roughly 5 to 10 times faster.

**"~" (tilde) and "–"** — "~" means approximately; "60–120" means a range from 60 to 120.

**Latency / lookup latency** — The time one lookup takes.

**Megabytes of RAM / bit indices span** — A big filter is many MB, so random bit positions are far apart in memory.

**"100% L1/L2 cache friendly"** — Marketing-style exaggeration; the point is that after the first cache line is loaded, the rest of the check needs no more slow fetches.

</details>

| Filter Type | Memory Lookups per Query | CPU Cache Behavior | Lookup Latency |
| :--- | :--- | :--- | :--- |
| **Standard Bloom Filter** | $k$ random bit indices (e.g., $k=7$). | High cache miss rate. Bit indices span megabytes of RAM; triggers multiple CPU L3 cache misses per query. | ~60–120 ns |
| **Blocked Bloom Filter (SIMD)** | Key hashes to a single 64-byte or 512-bit cache line. All $k$ bits fit inside that single block. | **100% L1/L2 Cache Friendly.** Fits within a single CPU cache line. SIMD instructions check all bits in parallel. | ~10–18 ns |
| **Cuckoo Filter** | Reads exactly 2 bucket locations ($b_1$ and $b_2$). | Excellent cache locality. Only touches two discrete memory words. | ~20–35 ns |

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Every design gives up something to gain something else. A *trade-off table* lists what each option gives and what it costs. There is rarely a perfect choice, only a better fit for the situation.
- *Analogy:* a small car is cheap to run but carries fewer people.

**Guarantee / sacrifice** — What the structure promises always, and what you give up to get it.

**Set membership** — "Is this item in the collection?" *(explained fully in "Learning Objectives" above)*

**No false negatives / false-positive probability p** — A Bloom filter never says "no" for an item that was added, but may say "yes" for one that was not, with probability p. *(explained fully in "Learning Objectives" above)*

**O(1) time and "bits/element memory"** — A constant (small, fixed) amount of work per lookup, and a few bits of memory per stored item. *(explained fully in "Importance" above)*

**Cuckoo filter** — Set membership plus deletions, using stored fingerprints. *Complex insertion (kicking loops)*: inserting may require moving other fingerprints around several times; *Can fail insertion when full* means that at some point an insert is rejected. *(explained fully in "2. Cuckoo Filters: Dynamic Deletions with Constant Space" above)*

**Routing table / network firewall / high-churn cache** — A *routing table* tells network devices where to send traffic; a *firewall* blocks unwanted traffic by rule; a *high-churn cache* is a cache whose contents are constantly added and removed (so deletion support matters).

**HyperLogLog / cardinality estimation** — Estimates the number of different items. *Standard error ≤ 1.04/√m* is how big the typical error is (m = number of registers); *12 KB fixed RAM* is its size in Redis. Exact membership is lost: you cannot ask "is user 42 counted?". *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**`APPROX_COUNT_DISTINCT`** — A BigQuery SQL function that returns an approximate distinct count (using HLL++, a refined HLL) much faster than `COUNT(DISTINCT ...)`. **`PFCOUNT`** is the Redis equivalent.

**Count-Min Sketch** — Estimates how often each item occurred; never underestimates; error at most ε × N with probability 1 − δ; cannot list the items it has seen. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

**Rate limiter / DDoS detection / trending tokens** — A *rate limiter* caps how many requests someone may make; DDoS detection spots floods of malicious traffic; *trending tokens* are words or terms suddenly being used a lot.

**Skip list** — A sorted linked list with random express lanes; O(log N) search, insert and delete, and can be updated by many threads without locks. *Probabilistic height balancing* means each node's height is picked by coin flips rather than strict rules. *(explained fully in "5. Skip Lists: The Concurrent In-Memory Engine" above)*

**Memory overhead over B-Trees** — Skip-list nodes carry extra pointers (the express lanes), so each item costs a bit more memory than in a B-Tree. A *B-Tree* is a sorted tree structure with wide pages, common in databases. *(see "Importance" above)*

**RocksDB / LevelDB MemTables / Redis ZSET** — Storage engines whose in-memory tables are skip lists, and Redis's Sorted Set type (`ZSET`: items kept ordered by a numeric score, e.g. a leaderboard).

**Primary production use** — The main real-world places each structure is used.

**Table notation (`$...$`, `≤`)** — `≤` means "less than or equal to"; `$...$` marks a formula.

</details>

| Structure | Solves | Guarantees | Sacrifices | Primary Production Use |
| :--- | :--- | :--- | :--- | :--- |
| **Bloom Filter** | Set membership | No false negatives. $O(1)$ time, bits/element memory. | Cannot delete items. False positive probability $p$. | Cassandra/RocksDB SSTable skip, Chrome Safe Browsing. |
| **Cuckoo Filter** | Set membership with deletions | No false negatives. Supports deletions. Higher lookup speed. | Complex insertion (kicking loops). Can fail insertion when full. | Dynamic routing tables, network firewalls, high-churn caches. |
| **HyperLogLog** | Cardinality estimation (`COUNT(DISTINCT)`) | Bounded standard error ($\le 1.04/\sqrt{m}$). 12 KB fixed RAM. | Exact item membership is lost. Returns estimate only. | Redis `PFCOUNT`, BigQuery `APPROX_COUNT_DISTINCT`. |
| **Count-Min Sketch** | Frequency estimation & Heavy Hitters | Never underestimates. Error bounded by $\epsilon N$ with probability $1 - \delta$. | Overestimation error due to hash collisions. Cannot enumerate unique items. | Rate limiters, DDoS detection, trending search tokens. |
| **Skip List** | Ordered in-memory key-value indexing | $O(\log N)$ search, insert, delete. Lock-free concurrency. | Probabilistic height balancing (slight memory overhead over B-Trees). | RocksDB/LevelDB MemTables, Redis Sorted Sets (`ZSET`). |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live environment serving real users. "Production considerations" are the practical lessons for running something reliably there.

**Pre-calculate sizing** — Work out the needed size with the formulas before building, instead of guessing. *Formulas:* $m = -n \ln p / (\ln 2)^2$ is the number of bits for n items and error p; $k = (m/n)\ln 2$ is the number of hash functions. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Saturation metric** — A number that measures how full the filter is (inserted items ÷ planned capacity). A *metric* is a measurement a program reports continuously so people can watch charts and set *alerts* (automatic warnings). "Alert when saturation exceeds 80%" means notify engineers when the filter is 80% full. *Emit* means to publish a metric. Names like `bloom_filter_inserted_count` are the metric names, written with underscores.

**32-bit vs 64-bit hash** — A 32-bit hash has only about 4.3 billion possible outputs; with more than 10 million items, collisions (different items with identical hashes) pile up, so use 64-bit (about 18 quintillion outputs).

**Premature saturation** — The filter becoming useless sooner than planned.

**Serialization** — Converting an in-memory structure into a sequence of bytes that can be saved or sent over a network, then rebuilt on the other side.

**Binary array / compatibility** — HLLs are stored as raw bytes; both ends must interpret those bytes identically.

**Endianness** — The order in which a multi-byte number's bytes are stored: "big-endian" puts the biggest byte first, "little-endian" the smallest first. Mixing them up makes numbers read wrongly.
- *Analogy:* writing the date as day/month/year versus month/day/year.

**Register bit-packing scheme** — How the 6-bit registers are squeezed into bytes. All systems exchanging HLLs must use the same layout.

**Programming languages (Python `mmh3` vs Go `cespare/xxhash`)** — *Go* is a language by Google. `mmh3` (Python) and `cespare/xxhash` (Go) are libraries implementing different hash functions; the same item gives different hashes in each, so services must agree on one.

**Hash function interoperability** — Ability of different programs to produce identical results.

</details>

1. **Pre-Calculate Filter Sizing:** Never guess Bloom filter sizes. Use exact mathematical formulas:
   $$m = -\frac{n \ln p}{(\ln 2)^2}, \quad k = \frac{m}{n} \ln 2$$
2. **Monitor Saturation Metrics:** Emit metrics tracking `bloom_filter_inserted_count / bloom_filter_capacity`. Alert when saturation exceeds **$80\%$**.
3. **Use 64-Bit Hashes for Large Sets:** Never use 32-bit hash functions if inserting $> 10$ million elements into a probabilistic structure. Hash collisions on the 32-bit boundary will cause premature saturation.
4. **Serialization and Compatibility:** HyperLogLog buffers are binary arrays. Ensure endianness and register bit-packing schemes are identical across different programming languages (e.g., Python `mmh3` vs. Go `cespare/xxhash`).

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**False negative** — Saying "no, not present" about an item that *was* added. A Bloom filter cannot do this: adding an item switches on all its bits and nothing switches them off. (Only memory corruption or deliberately clearing bits could.) *(explained fully in "Learning Objectives" above)*

**Corrupted** — Damaged by a fault (for example a hardware error flipping a bit).

**Hash set** — A structure that stores every item and answers "is it here?" quickly, using memory proportional to the number of items. *(explained fully in "Importance" above)*

**Redis `SADD`** — Adds an item to a Redis *Set* (an unordered collection of distinct values). `redisClient.sadd("dau:2026-09-12", userId)` is code in which `redisClient` is a connection to Redis, `.sadd(...)` is the method call, `"dau:2026-09-12"` is the key (one Set per day, DAU = Daily Active Users), and `userId` is the item. With 100 million users this takes gigabytes.

**OOM (Out Of Memory)** — The system runs out of RAM and the program is killed or the machine slows to a crawl. *Instance* means one running copy of Redis.

**`pfadd`** — The Redis HyperLogLog add command (12 KB regardless of the number of users). *(explained fully in "Deep Dive: 1. Redis Memory Architecture" above)*

**Deleting from a Bloom filter** — Setting a bit to 0 to "remove" an item also removes the evidence of other items sharing the bit, producing false negatives. Use a Cuckoo filter or a Counting Bloom filter if you need deletes. *(explained fully in "2. Cuckoo Filters: Dynamic Deletions with Constant Space" above)*

**Silently corrupts** — Breaks without any error message — the worst kind of bug.

**Standard Bloom filter** — The basic, add-only version.

</details>

1. **Assuming Bloom Filters Have False Negatives:** *"What if the Bloom filter forgets an item that exists?"* A Bloom filter mathematically **cannot produce a false negative**. If an element was inserted, all its corresponding bits were set to 1. They remain 1 unless corrupted.
2. **Using a Hash Set for High-Volume DAU Counting:** Writing `redisClient.sadd("dau:2026-09-12", userId)` for 100M daily users. The Redis memory climbs to 4 GB per day, eventually crashing the instance with OOM. Use `redisClient.pfadd()`.
3. **Attempting to Delete from a Standard Bloom Filter:** Setting bits to 0 to "remove" an item. This silently corrupts the membership verification of unrelated items. Use a Cuckoo filter if deletion is required.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer who leads technical decisions. Even experts repeat the mistakes listed here.

**Compaction (of an LSM-tree)** — A background job that merges several sorted files (SSTables) into fewer, bigger ones, discarding old or deleted data. *(LSM-tree and SSTable explained fully in "Prerequisites" above)*

**Bloom filter rebuild** — Each SSTable has its own Bloom filter. When compaction creates a new SSTable, a fresh filter should be built from the surviving keys. A filter that still includes purged keys causes needless disk reads.
- *Note:* with the usual design, each SSTable's filter is rebuilt with the new file automatically; the real mistake is keeping stale or oversized filters or reusing old ones.

**Tombstone** — A marker written when a record is deleted. Because SSTables are never edited, deletion is recorded as "this key is deleted" and the real removal happens later at compaction.

**LinearCounting / small-range correction** — The formula $m \ln(m/V)$ used when many HLL registers are still empty. Without it, small counts (below roughly 1,000) are badly wrong. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Harmonic mean** — An average that resists large outliers. *(explained fully in "Learning Objectives" above)*

**Custom implementation** — Writing your own version rather than using a well-tested library.

**Cryptographic hash (SHA-256)** — A hash designed to resist attackers (hard to reverse or forge), which makes it much slower. Bloom filters only need good *spreading*, which fast non-cryptographic hashes such as Murmur3 and xxHash provide. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Statistical uniformity** — Spreading outputs evenly across all possibilities.

**Orders of magnitude** — Factors of 10. "Orders of magnitude slower" means 10×, 100×, 1,000× slower.

</details>

1. **Ignoring the Compaction Lifecycle in SSTable Bloom Filters:** Failing to rebuild Bloom filters during background LSM-tree compactions. Deleted tombstones remain in the old Bloom filter, causing unnecessary disk reads for purged data.
2. **Neglecting LinearCounting in Custom HLL Implementations:** Implementing raw harmonic mean without small-range bias correction. Small cardinality estimates ($< 1,000$) will be wildly inaccurate.
3. **Using Cryptographic Hashes (SHA-256) Unnecessarily:** Calling SHA-256 for Bloom filter indexing. Cryptographic hashes are orders of magnitude slower than Murmur3 or xxHash and provide zero benefit for statistical uniformity.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The big-picture design of a software system: its parts and how they connect. **Architecture smell** — A hint (like a bad smell in a kitchen) that a design problem probably exists, even if nothing has visibly broken yet.

**Redis cache bloat / `SCARD`** — A *Set* in Redis keeps every item. `SCARD` returns the number of items in a Set (its *cardinality*). If you only need the count and 90% of memory goes to storing the items, an HLL would do it in 12 KB. *(Redis and cardinality explained fully in "Importance" above)*

**Disk I/O spike** — A sudden jump in reads from the disk. When clients request random or deleted IDs and the database does disk reads to answer "not found", a missing, too-small or saturated Bloom filter is the likely cause. *(explained fully in "Why This Matters" above)*

**Stream aggregator** — A program that continuously combines streaming data into summaries (counts, totals).

**Apache Flink / Kafka Streams** — Two frameworks for processing never-ending data streams on a cluster.

**In-memory HashMap** — A hash map (a table of key → value) kept in RAM. If it stores every unique user ID it grows without limit.

**Tumbling window (30-day)** — A fixed, non-overlapping time slice (e.g. each consecutive 30 days) over which results are computed. State for the whole window must be held until it closes, so unbounded memory is a problem.

**Unbounded memory growth** — Memory use that keeps rising with no upper limit, eventually crashing the program.

</details>

- **The Bloated Redis Cache:** Redis memory is 90% consumed by giant Sets used exclusively for `SCARD` (cardinality checks).
- **Disk I/O Spikes on Non-Existent Key Queries:** A database experiencing massive disk read spikes when clients request random or deleted IDs. The Bloom filter is missing, undersized, or saturated.
- **Unbounded Memory Growth in Stream Aggregators:** An Apache Flink or Kafka Streams job maintaining in-memory HashMaps of unique user IDs across tumbling 30-day windows.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — A very senior engineer who shapes system designs and technical direction across many teams. This section is their way of thinking.

**Architectural efficiency / brute-force hardware spending** — Solving a scaling problem with a clever design (maths) rather than simply buying more and bigger machines.
- *Analogy:* finding a shortcut instead of buying a faster car.

**Precision** — How exact a number is. Challenging absolute precision means asking whether a business decision really changes between 142,510,200 and 142,500,000 (a difference under 0.01%, well within HLL's ±0.8%).

**Product manager** — The person who decides what a product should do and which numbers matter.

**Probabilistic guard** — A cheap Bloom-filter-style check in front of an expensive system that rejects most unwanted requests early.

**API gateway / CDN edge worker** — An *API gateway* is the front door of a company's servers: it receives all outside requests and routes them. A *CDN (Content Delivery Network)* is a worldwide network of servers close to users; *edge workers* are small programs running on them. Placing filters there stops bad traffic before it reaches deeper systems.

**Connection pool** — A limited, reusable set of open connections to a database; if too many requests grab them, everything waits.

**Disk subsystem** — The storage hardware and software layer of a machine.

**Invalid, malicious, non-existent traffic** — Requests that are mistaken, hostile, or for things that do not exist.

**Non-cryptographic hash library / xxHash64 / Murmur3 / interoperability** — A shared, fast hash library used everywhere in a company so that services produce identical results; *interoperability* is the ability of different systems to work together. *Probabilistic tokens and sketches* are the compact summaries (Bloom filters, HLLs, sketches) that services exchange.

**Enterprise** — A large organisation; "across the enterprise" means company-wide.

**Cloud memory infrastructure** — Rented RAM in cloud data centres, paid for by the hour. Saving memory directly saves money.

</details>

Probabilistic data structures represent the pinnacle of architectural efficiency: solving problems with mathematics rather than brute-force hardware spending.

**The Principal Architect's Strategy:**
1. **Challenge Absolute Precision:** When product managers ask for exact metrics, ask: *"Does business decision-making change if today's active user count is 142,510,200 versus 142,500,000?"* If a $0.8\%$ variance has zero business impact, immediately deploy HyperLogLog and eliminate hundreds of thousands of dollars in cloud memory infrastructure.
2. **Layer Probabilistic Guards in Front of Expensive Systems:** Place Bloom filters at the outermost architecture layers (API Gateway, CDN edge workers, local memory) to drop 99% of invalid, malicious, or non-existent traffic before it ever touches database connection pools or disk subsystems.
3. **Standardize Hashing Primitives:** Mandate a uniform non-cryptographic hash library across the enterprise (e.g., xxHash64 or Murmur3) to ensure seamless cross-service interoperability of probabilistic tokens and sketches.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers inspect a proposed design and ask hard questions before it is built. This list is a checklist of such questions.

**Bits per element / theoretical false positive probability at maximum capacity** — How many bits the filter spends per stored item, and the error rate predicted by the formula when the filter holds exactly the planned number of items. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Operational alert** — An automatic warning to the on-call engineers. Question 2 asks whether one fires when the filter holds more items than planned (the design capacity `n`).

**Counting Bloom filter vs Cuckoo filter** — Two ways to support deletion: counters instead of bits (4× memory), or fingerprints in buckets. *(explained fully in "2. Cuckoo Filters: Dynamic Deletions with Constant Space" above)*

**Kirsch-Mitzenmacher** — Generating `k` hash values from two real hashes to save CPU time. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Memory footprint / standard error** — *Footprint* is how much memory it occupies (12 KB); *standard error* is the typical estimation error (about 0.81%). *(explained fully in "3. HyperLogLog" above)*

**Algorithmic complexity attack / seed protection** — An attacker crafting colliding inputs; keeping hash seeds secret prevents it. *(explained fully in "2. Adversarial Hash Collisions in Count-Min Sketches" above)*

**MemTable / concurrent skip list vs Red-Black tree** — The in-memory write buffer of an LSM database, built as a skip list because it needs fewer locks than a tree that rebalances itself. *(explained fully in "5. Skip Lists: The Concurrent In-Memory Engine" above)*

**Merging HLL buffers across regions** — Combining HyperLogLogs from different data centres; they must have the same number of registers and settings. *(explained fully in "Scenario 2: The HyperLogLog Merge Collision Failure" above)*

**Mathematically identical** — Exactly the same configuration, so the numbers are comparable.

</details>

1. Exactly how many bits per element are allocated in this Bloom filter, and what is the theoretical false positive probability at maximum capacity?
2. What operational alert fires when the number of items in the Bloom filter exceeds design capacity $n$?
3. If deletion of set elements is required, why was a Cuckoo filter or Counting Bloom filter chosen over a standard Bloom filter?
4. How is the Kirsch-Mitzenmacher optimization implemented to minimize CPU hashing overhead?
5. For unique user aggregation, what is the memory footprint and standard error percentage of the HyperLogLog registers?
6. Are Count-Min Sketch hash seeds protected against algorithmic complexity attacks?
7. In the storage engine MemTable, why is a concurrent Skip List used instead of a Red-Black tree?
8. When multiple HyperLogLog buffers are merged across regions, are their register counts and precision configurations mathematically identical?

---

## Visual / Animation Specification

### Animation 1: Bloom Filter Double Hashing Mapping

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Visual / animation specification** — A written description of how an animated explainer should look and what it should show, step by step. The text inside the box is a "storyboard" of one such animation.

**Input / `"order_12345"`** — The item being added to the filter: here an order number written as text (a *string*).

**Murmur3 64-bit hash** — A fast hash function producing a 64-bit number. `h1` and `h2` are the two base hashes (written in *hexadecimal*: `0x8F3A`; the `0x` prefix and digits 0–9, A–F mean base 16). *(Murmur3 and hexadecimal explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" and "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**`m = 10,000 bits`** — The filter has 10,000 switches, numbered 0–9,999.

**Double hashing formula `(h1 + i * h2) % 10000`** — For i = 0, 1, 2, 3, compute h1 + i×h2 and take the remainder after dividing by 10,000 (`%`, modulo) to get a valid bit position. `*` means multiply. That yields 4 bit positions for 4 hash functions. *Note:* the numbers in the box are illustrative, not exact: 0x8F3A is 36,666 and 0x4C12 is 19,474 in decimal, which would give different positions (6,666, 6,140, …).

**Set Bit [6650] = 1** — Switch bit number 6650 on.

**Verification query / mismatch** — Checking whether `"order_99999"` was inserted. Bit 2104 is on (a match), but bit 7831 is off — one mismatch proves absence. *(explained fully in "1. The Bloom Filter Architecture" above)*

**Terminate immediately / "0 Disk I/O"** — Stop checking right away; because the answer is "definitely absent" there is no need to read the disk at all.

**Leading zero in "0,486"** — Just formatting; the value is bit 486.

</details>

```
Input: "order_12345"
Murmur3 64-bit Hash -> h1 = 0x8F3A, h2 = 0x4C12, m = 10,000 bits

Calculating 4 Bit Indices:
i = 0: (h1 + 0 * h2) % 10000 = 6,650 ---> Set Bit [6650] = 1
i = 1: (h1 + 1 * h2) % 10000 = 1,262 ---> Set Bit [1262] = 1
i = 2: (h1 + 2 * h2) % 10000 = 5,874 ---> Set Bit [5874] = 1
i = 3: (h1 + 3 * h2) % 10000 = 0,486 ---> Set Bit [0486] = 1

Verification Query for "order_99999":
i = 0: Bit [2104] == 1 (Match)
i = 1: Bit [7831] == 0 (MISMATCH DETECTED!)
TERMINATE IMMEDIATELY. Output: DEFINITELY ABSENT. (0 Disk I/O).
```

### Animation 2: Cuckoo Filter Eviction Cascade

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cuckoo filter eviction cascade** — When a new fingerprint's two candidate buckets are full, it kicks one resident out; that fingerprint moves to its other bucket, possibly kicking another out, and so on. A chain of such moves is a *cascade*. *(explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**Fingerprint / bucket / slot** — A short hash of the item stored in one of 4 slots of a numbered bucket. `0x5B` is a fingerprint written in hexadecimal (one byte). *(explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**Resident / displaced** — The fingerprint already in a slot; the one pushed out and needing a new home.

**Alternate bucket `b_alt = 14 ^ hash(0x33) = 14 ^ 23 = 25`** — The `^` is XOR (a bit-by-bit "are they different?"). 14 in binary is 01110 and 23 is 10111; XOR gives 11001, which is 25. So the displaced fingerprint 0x33 moves from bucket 14 to bucket 25. *(XOR explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**Empty slot `[    ]`** — A blank space available for a fingerprint.

**Total Swaps: 1 / Zero Overwrites** — Only one eviction was needed, and no fingerprint was lost (an *overwrite* would mean destroying data).

</details>

```
Step 1: Insert Fingerprint 0x5B into Bucket 14
Bucket 14 Slots: [0x12][0x89][0x33][0x7A] (FULL!)

Step 2: Evict Resident 0x33
Bucket 14 updated: [0x12][0x89][0x5B][0x7A]
Displaced Fingerprint: 0x33

Step 3: Relocate 0x33
Calculate alternate bucket: b_alt = 14 ^ hash(0x33) = 14 ^ 23 = Bucket 25
Inspect Bucket 25 Slots: [0xFE][    ][    ][0x01] (EMPTY SLOTS AVAILABLE!)
Insert 0x33 into Bucket 25 Slot 1: [0xFE][0x33][    ][0x01]

Insertion Complete. Total Swaps: 1. Zero Overwrites.
```

---

## Exercises

### Conceptual

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise / conceptual question** — A practice problem. *Conceptual* ones ask you to explain ideas in words (or with a short proof) rather than to calculate or design something.

**Prove** — Show with logical steps that a statement is always true. For example: "if an item was inserted, all its bits were set to 1; bits are never changed back to 0; therefore a later check will see all 1s and say 'present'".

**Standard Bloom filter / false negative** — The basic add-only version, and the error of saying "absent" for an item that was added. *(explained fully in "Learning Objectives" above)*

**"No bits have been corrupted or cleared"** — The proof assumes that nothing external (a hardware error, a deletion) turned a 1 back into a 0.

**Kirsch-Mitzenmacher theorem / $g_i(x) = h_1(x) + i \cdot h_2(x) \pmod m$** — The result that two hashes combined as `h1 + i × h2` (then reduced modulo m, the remainder after dividing by m) behave like `k` independent hash functions. *Asymptotic performance* means how it behaves as the data grows very large. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Cuckoo filter vs Counting Bloom filter** — Both support deletion. A Counting Bloom filter replaces each bit by a 4-bit counter (4× memory); a Cuckoo filter stores short fingerprints in buckets and uses fewer bits at low error rates. *(explained fully in "2. Cuckoo Filters: Dynamic Deletions with Constant Space" above)*

**HyperLogLog, leading zeros, harmonic mean** — Estimating a distinct count from the longest runs of leading zeros in 16,384 registers, combined with an average that resists outliers; 16,384 registers × 6 bits ≈ 12 KB. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Skip list vs Red-Black tree / LSM-tree MemTable** — A skip list inserts by changing only nearby pointers and can use atomic Compare-And-Swap (CAS), whereas a Red-Black tree must rotate several nodes and typically needs broader locking. The *high-throughput* adjective means "very many operations per second". *(explained fully in "5. Skip Lists: The Concurrent In-Memory Engine" above)*

</details>

1. Prove why a standard Bloom filter cannot produce false negatives under any circumstances, provided no bits have been corrupted or cleared.
2. Explain the Kirsch-Mitzenmacher theorem. Why does $g_i(x) = h_1(x) + i \cdot h_2(x) \pmod m$ produce the same asymptotic performance as $k$ distinct hash functions?
3. What is the fundamental advantage of a Cuckoo filter over a Counting Bloom filter when implementing deletion capabilities?
4. How does HyperLogLog count unique items up to billions using only 12 KB of memory? Explain the role of leading zeros and the harmonic mean.
5. Why are Skip Lists preferred over Red-Black trees in high-throughput LSM-Tree MemTables like RocksDB?

### Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Design question** — Open-ended tasks asking you to propose a complete solution and justify the choices (sizes, algorithms, fallbacks).

**Edge tier / edge device / mobile client** — The *edge* is the outermost part of a system, closest to the user, here the phone itself. A *mobile client* is the app on the phone. An *edge-tier validator* is a check that runs on the phone rather than on a server.

**URL security validator** — A component that decides whether a web address is safe. The exercise is modelled on Google Chrome's Safe Browsing. *(explained fully in "Google Chrome Malicious URL Phishing Protection" above)*

**Memory budget (50 MB)** — The maximum RAM the app is allowed to use. You must pick a filter size that fits; a Bloom filter for 100 million URLs at 1% error needs about 9.6 bits × 100 M ≈ 120 MB, so you must choose a looser error rate or a different layout. *(sizing formulas explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Fallback cloud API** — A backup path: when the local check says "suspicious", the app asks a server in the cloud for the definitive answer.

**DDoS mitigation engine** — A system that detects and reduces the impact of a Distributed Denial of Service attack. *(explained fully in "Importance" above)*

**Packets per second (pps)** — A *packet* is a small chunk of data sent over a network. 40 million packets per second is an extremely high rate, so you cannot store a counter for each IP address; you need a Count-Min Sketch. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

**Top 100 / 1% of link bandwidth** — *Link bandwidth* is the total capacity of the network connection (how much data per second it can carry). The goal is to find IPs each using more than 1% of it, i.e. heavy hitters.

**Blacklisting dynamically** — Automatically adding offenders to a block list on the fly, without a human or restart. (A *blacklist* is a list of addresses to refuse.)

**Analytics platform / dimensions** — A service that computes statistics. *Dimensions* are the attributes you group by: Device Type (phone, laptop), Country, Subscription Tier (free, premium).

**Slice-and-dice / nested dimensions** — Looking at the same data grouped by many combinations (e.g. "premium users in Germany on phones").

**HyperLogLog union (`PFMERGE`) / raw event tables** — Because HLLs can be merged into one covering all their items, you can keep one small HLL per small slice and combine them on demand, instead of re-reading billions of rows of raw events (*raw event tables* are tables holding every individual event). *(explained fully in "Scenario 2: The HyperLogLog Merge Collision Failure" above)*

</details>

6. Design an edge-tier URL security validator (similar to Google Chrome Safe Browsing) that protects 500 million mobile devices from 100 million malicious URLs. The mobile client has a strict 50 MB memory budget and cannot make cloud API calls for safe URLs. Detail the sizing, hashing scheme, and fallback cloud API architecture.
7. Design a real-time DDoS mitigation engine capable of processing 40 million network packets per second, identifying the top 100 IP addresses consuming more than 1% of total link bandwidth, and blacklisting them dynamically.
8. An analytics platform must calculate distinct active users across three nested dimensions: `Device Type`, `Country`, and `Subscription Tier`. Detail how HyperLogLog union operations (`PFMERGE`) allow real-time slice-and-dice aggregations without re-scanning raw event tables.

### Quantitative

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative question** — A question answered by calculating with numbers and formulas.

**SKU (Stock Keeping Unit)** — A unique code for one product variant in a shop's catalogue (e.g. "blue shirt, size M"). 50 million SKUs = 50 million items to store in the filter.

**E-commerce catalogue** — A company's list of products for sale online.

**Bloom filter sizing** — Using the formulas $m = -n \ln p / (\ln 2)^2$ for bits and $k = (m/n) \ln 2$ for hash functions. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**False-positive rate 0.1% ($p = 0.001$)** — One wrong "yes" in a thousand non-members.

**Bits and Megabytes** — To convert bits to MB divide by 8 (bits per byte) and again by 1,048,576 (bytes per MB).

**HyperLogLog with $b = 14$ ($m = 16{,}384$ registers)** — 14 hash bits choose among 2¹⁴ registers. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Standard error (SE)** — $\text{SE} = 1.04/\sqrt{m}$, the typical size of the relative error, as a fraction (0.008125 = 0.8125%). *(explained fully in "3. HyperLogLog" above)*

**`PFCOUNT`** — The Redis command that returns the HLL's estimated count. *(explained fully in "Deep Dive: 1. Redis Memory Architecture" above)*

**Confidence interval (68% and 95%)** — A range likely to contain the true value. If errors follow a bell-shaped curve (the *normal distribution*), about 68% of estimates lie within ±1 standard error of the truth, and about 95% within ±2.
- *Example:* if the estimate is 50,000,000 and 1 SE = 406,250, then the true value is probably (68%) between 49,593,750 and 50,406,250.

**± 1 SE / ± 2 SE** — "Plus or minus one (or two) standard errors."

</details>

9. You are sizing a Bloom filter for an e-commerce catalog holding **50,000,000 product SKUs**. The target false-positive rate is **$0.1\%$ ($p = 0.001$)**.
   - Calculate the required bit array size $m$ in bits and Megabytes.
   - Calculate the optimal number of hash functions $k$.
10. A Redis instance uses HyperLogLog with $b = 14$ ($m = 16,384$ registers).
   - What is the theoretical standard error percentage of the cardinality estimates?
   - If `PFCOUNT` returns an estimate of $50,000,000$ unique users, what is the $68\%$ confidence interval ($\pm 1 \text{ SE}$) and the $95\%$ confidence interval ($\pm 2 \text{ SE}$)?

---

## Solutions

### Exercise 9 (Quantitative Solution)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution / worked solution** — The step-by-step answer to an exercise, written out so you can check your own work.

**Required bit array size $m = -n \ln p / (\ln 2)^2$** — The Bloom filter sizing formula. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)* Substituting n = 50,000,000 and p = 0.001 gives the numbers below.

**Natural log values** — `ln(0.001) ≈ −6.907755` (the power of *e* that gives 0.001), `ln 2 ≈ 0.693147`, and `(ln 2)² ≈ 0.480453` (squared). A negative sign in front cancels the negative log, so $m = 50{,}000{,}000 × 6.907755 / 0.480453 ≈ 718.9$ million bits.

**Bits → Megabytes** — $718{,}879{,}387 / (8 \times 1024 \times 1024)$: divide by 8 to get bytes, then by 1,024 to get KB, then by 1,024 to get MB (≈ 85.69 MB). *(Here 1 MB = 1,048,576 bytes.)*

**Optimal $k$ and the implication arrow ($\implies$)** — $k = (m/n)\ln 2 ≈ 14.377 × 0.693 ≈ 9.96$. `\implies` (⟹) means "therefore"; round to the nearest whole number of hash functions: 10.

**≈ / bold results** — "≈" means approximately; bold marks final answers.

**Why it matters** — 50 million products checkable with 99.9% accuracy in about 86 MB — less than a single phone photo library.

</details>

**1. Required Bit Array Size ($m$):**
$$m = -\frac{n \ln p}{(\ln 2)^2}$$
Given $n = 50,000,000$ and $p = 0.001$:
$$\ln(0.001) \approx -6.907755$$
$$(\ln 2)^2 \approx (0.693147)^2 \approx 0.480453$$
$$m = -\frac{50,000,000 \times (-6.907755)}{0.480453} = \frac{345,387,750}{0.480453} \approx \mathbf{718,879,387 \text{ bits}}$$

Convert to Megabytes:
$$\text{Total MB} = \frac{718,879,387}{8 \times 1024 \times 1024} \approx \mathbf{85.69 \text{ MB}}.$$
(Holding 50 million keys with 99.9% accuracy in only 85.7 MB of RAM!)

**2. Optimal Number of Hash Functions ($k$):**
$$k = \frac{m}{n} \ln 2 = \frac{718,879,387}{50,000,000} \times 0.693147 \approx 14.377 \times 0.693147 \approx 9.96 \implies \mathbf{k = 10 \text{ hash functions}}.$$

---

### Exercise 10 (Quantitative Solution)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Standard error of HyperLogLog** — A measure of the typical relative error of an estimate: $\text{SE} = 1.04/\sqrt{m}$ where m is the number of registers. With m = 16,384, √m = 128 (because 128 × 128 = 16,384), so SE = 1.04/128 ≈ 0.008125, which is 0.8125%. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Percentage / decimal conversion** — Multiply a decimal by 100 to get percent: 0.008125 × 100 = 0.8125%.

**One standard error in absolute terms** — 0.8125% of 50,000,000 = 406,250 users: the typical size of the error for that estimate.

**Confidence interval (68% / 95%)** — A range that probably contains the true value. About 68% of estimates fall within ±1 SE and 95% within ±2 SE (a property of the bell-shaped *normal distribution*). *(explained fully in "Quantitative" above)*
- *68% interval:* 50,000,000 ± 406,250 = 49,593,750 to 50,406,250.
- *95% interval:* 50,000,000 ± 812,500 = 49,187,500 to 50,812,500.

**Interval notation `[a, b]`** — A range from `a` to `b` including both ends.

</details>

**1. Standard Error Percentage:**
$$\text{SE} = \frac{1.04}{\sqrt{m}} = \frac{1.04}{\sqrt{16384}} = \frac{1.04}{128} \approx 0.008125 = \mathbf{0.8125\%}.$$

**2. Confidence Intervals for Estimate of 50,000,000:**
- 1 Standard Error $= 50,000,000 \times 0.008125 = \mathbf{406,250 \text{ users}}$.
- **68% Confidence Interval ($\pm 1\text{SE}$):**
  $$[50,000,000 - 406,250, \quad 50,000,000 + 406,250] = \mathbf{[49,593,750 \text{ to } 50,406,250]}.$$
- **95% Confidence Interval ($\pm 2\text{SE}$):**
  $$2 \times 406,250 = 812,500$$
  $$[50,000,000 - 812,500, \quad 50,000,000 + 812,500] = \mathbf{[49,187,500 \text{ to } 50,812,500]}.$$

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question asked in a job interview for a software-engineering role. The levels (Beginner, Senior, Staff, Principal) show the depth expected. Use them as self-tests.

**Bloom filter's two possible responses** — "Definitely not present" and "probably present". *(explained fully in "1. The Bloom Filter Architecture" above)*

**False negative** — Saying "not present" for an item that was added; a Bloom filter cannot do this because an item's bits are only ever switched on, never off.

**HyperLogLog** — Estimates the number of different items in about 12 KB of memory. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**HashSet (hash set)** — A collection that stores every item exactly so you can ask "is it in here?"; its memory grows with the number of different users (hundreds of MB to GB for millions), whereas HLL stays at 12 KB. *(explained fully in "Importance" above)*

**Counting distinct users** — The classic use: how many different people visited, ignoring repeat visits.

</details>

- What is a Bloom filter, and what are its two possible query responses?
- Can a Bloom filter ever return a False Negative? Why or why not?
- What problem does HyperLogLog solve, and why is it preferred over a traditional HashSet for counting distinct users?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior (level)** — An experienced engineer who owns designs and mentors others. Questions here ask you to explain *how* and *why*.

**Kirsch-Mitzenmacher optimisation** — Compute two hash values per item and derive all `k` positions with `h1 + i × h2` (mod m), saving the CPU cost of computing `k` separate hashes. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**High-throughput** — Handling a very large number of operations per second.

**Cuckoo filter deletion / Partial-Key Cuckoo Hashing** — A Cuckoo filter stores fingerprints, so deletion just removes a matching fingerprint from one of the item's two buckets. *Partial-key* hashing means the second bucket is computed from the first bucket and the fingerprint using XOR (`b₂ = b₁ ⊕ hash(fingerprint)`), so the filter can relocate fingerprints without knowing the original key. *(explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**Count-Min Sketch estimation** — Each row hashes the item to a counter; the estimate is the *minimum* across rows because collisions can only add to counters, so the smallest is the least inflated. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

</details>

- Explain the Kirsch-Mitzenmacher optimization. How does it reduce CPU hashing overhead in high-throughput Bloom filters?
- How does a Cuckoo filter support element deletions while standard Bloom filters cannot? What is Partial-Key Cuckoo Hashing?
- Walk me through how Count-Min Sketch estimates item frequency. Why does it take the minimum value across all hash rows?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff (level)** — A role above Senior: an engineer who designs systems across several teams and weighs big trade-offs.

**High-frequency trading platform** — A financial system where computers buy and sell stocks thousands of times per second using automated rules; speed is everything. *(The chapter uses it only as a source of extreme data rates.)*

**Market orders / order stream** — A *market order* is an instruction to buy or sell a stock immediately at the current price. 50 million per second is an extreme data stream.

**Stock symbol / trading volume** — A *ticker symbol* (like AAPL) names a stock; *trading volume* is how many shares were traded. The task is to find the 50 most-traded symbols live.

**Top-K with Count-Min Sketch and Min-Heap in < 5 MB** — Keep a Count-Min Sketch to estimate each symbol's volume and a min-heap of the 50 largest estimates. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)* The sketch for ε = 0.0001 takes ~761 KB, well under 5 MB.

**Redis HyperLogLog internals** — Redis starts with a compact *sparse* representation and switches to *dense* (12,288 bytes) when needed; in the dense form, 16,384 six-bit registers are packed tightly, crossing byte borders. *(explained fully in "Deep Dive: 1. Redis Memory Architecture" above)*

**Lock-free skip list vs balanced tree** — Skip lists can be updated with atomic CAS operations and little contention; a Red-Black tree's rebalancing rotations need wider locking. *Thread contention* is threads waiting on one another; *synchronization mechanics* are the tools (locks, atomic operations) used to coordinate threads. *(explained fully in "5. Skip Lists: The Concurrent In-Memory Engine" above)*

**Architectural design** — A written plan of the components, data flow, sizes and failure handling for a system.

</details>

- A high-frequency trading platform processes 50 million market orders per second. You must track the top 50 stock symbols by trading volume in real time using less than 5 MB of memory. Present the complete architectural design using Count-Min Sketch and a Min-Heap.
- Explain the internal implementation of Redis HyperLogLog. How does Redis transition from Sparse Representation to Dense Representation, and how are 6-bit registers packed into memory?
- Why do storage engines like RocksDB and LevelDB implement MemTables using lock-free Skip Lists rather than balanced Red-Black trees? Compare their thread contention and synchronization mechanics.

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal (level)** — The most senior level in this list: expected to judge whole system designs, spot hidden failure points and weigh cost against risk.

**Multi-tenant platform** — One system shared by many independent customers (*tenants*), each with their own data kept separate. Cost per tenant matters a lot.

**Ad-tech (advertising technology)** — Software that buys, sells and measures online advertising.

**10 billion events daily** — Ten thousand million user actions (ad views, clicks) per day, about 115,000 per second on average.

**Reach-and-frequency** — Two advertising measurements: *reach* = how many *different* people saw an ad (a distinct count); *frequency* = how many times each person saw it (a count per item).

**Campaign attributes** — Properties by which you slice results (country, device, age group, ad format…). 20 attributes means very many combinations.

**Redis Sets for user IDs** — A Redis *Set* stores every user ID exactly: memory grows with every distinct user across every slice, so it would consume terabytes and become the failure point. *(explained fully in "Common Beginner Mistakes" above)*

**HyperLogLog union (`PFMERGE`)** — Merging HLLs for small slices to answer questions about larger ones with no raw data. *(explained fully in "Scenario 2: The HyperLogLog Merge Collision Failure" above)*

**Pre-aggregated / bitmap sketches** — *Pre-aggregated* means results are computed ahead of time and stored, so queries are instant. A *bitmap sketch* represents a set of user IDs as a compressed row of bits, one per possible ID (a popular form is the *Roaring bitmap*), allowing fast exact unions and intersections for smaller sets.
- *Analogy:* a seating chart where a filled seat means "this user is in the set".

**Infrastructure cost reduction by 99%** — Cutting the cost of servers and memory to one hundredth.

**Defence against algorithmic complexity attacks** — Keeping hash seeds secret and randomised (ideally with a keyed hash such as SipHash), monitoring saturation, using conservative updates, and rate-limiting suspicious sources. *Blind a Count-Min Sketch* means making it useless by flooding it with colliding keys; *saturate a Bloom filter* means filling it with 1s. *(explained fully in "2. Adversarial Hash Collisions in Count-Min Sketches" and "Scenario 1: The Saturated Bloom Filter Disaster" above)*

**Probabilistic rate limiter** — A rate limiter (a cap on requests per user) that counts with a sketch instead of exact counters.

**Colliding hash signatures** — Inputs crafted so that their hash values clash.

**Malicious actor** — An attacker.

</details>

- You are reviewing an architectural design for a multi-tenant ad-tech platform handling 10 billion events daily. The team proposes storing individual user IDs in Redis Sets to power real-time reach-and-frequency queries across 20 campaign attributes. Critically evaluate this design, calculate the infrastructure failure points, and architect an alternative solution utilizing HyperLogLog unions (`PFMERGE`) and pre-aggregated bitmap sketches that reduces infrastructure cost by 99%.
- Design a defense mechanism against adversarial algorithmic complexity attacks targeting probabilistic rate limiters. How do you prevent a malicious actor from generating colliding hash signatures that blind a Count-Min Sketch or saturate a Bloom filter?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's main ideas.

**Trade-off of scale** — Exact structures need memory proportional to the number of items ($O(N)$); probabilistic ones need a small fixed amount ($O(1)$) by throwing away the raw data and keeping only a compact mathematical summary (a *signature*). *(explained fully in "Importance" and "Mental Model" above)*

**Bloom filters** — A row of bits and `k` hash positions per item: set membership with zero false negatives. Sizing: $m = -n \ln p/(\ln 2)^2$ bits and $k = (m/n)\ln 2$ hashes. Double hashing computes the `k` positions from just two base hashes. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Cuckoo filters** — Store short fingerprints in buckets of 4 slots, supporting deletion and good cache locality. The second bucket is $b_2 = b_1 \oplus h(f)$ (XOR of the first bucket and a hash of the fingerprint `f`). *(explained fully in "2. Cuckoo Filters: Dynamic Deletions with Constant Space" above)*

**HyperLogLog** — Estimates the number of different items by recording, in each of 16,384 registers, the longest run of leading zeros, and combining them with a harmonic mean. Uses 12 KB with 0.81% standard error. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Count-Min Sketch** — A grid of counters (rows = hash functions); each item adds 1 to one counter per row; its estimate is the minimum counter. Never underestimates; used to find heavy hitters in streams. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

**Concurrent skip lists** — Sorted linked lists with random express lanes; because inserts touch only a few neighbouring pointers, they can use atomic CAS (Compare-And-Swap) instead of the global write locks that rotating balanced trees need. *(explained fully in "5. Skip Lists: The Concurrent In-Memory Engine" above)*

**Signature / mathematical signature** — A compact value derived from data that stands in for it (a fingerprint, a bit pattern, a counter set).

</details>

- **The Trade-off of Scale:** Exact data structures scale linearly ($O(N)$ memory). Probabilistic data structures scale in constant space ($O(1)$ sub-kilobyte memory) by discarding raw data and retaining only mathematical signatures.
- **Bloom Filters:** Represent set membership. Guarantee **zero false negatives**. Sized via $m = -n \ln p / (\ln 2)^2$ and $k = (m/n) \ln 2$. Kirsch-Mitzenmacher double hashing eliminates multi-hash CPU overhead.
- **Cuckoo Filters:** Provide dynamic deletions and superior cache locality by storing fingerprints in 4-slot buckets with partial-key cuckoo hashing ($b_2 = b_1 \oplus h(f)$).
- **HyperLogLog:** Estimates cardinalities into the billions using leading-zero probabilities and harmonic mean averaging across 16,384 registers in **12 KB with $0.81\%$ standard error**.
- **Count-Min Sketch:** Tracks frequencies and heavy hitters in streaming data using a 2D counter grid. Always overestimates (never underestimates) due to collisions; extracts the **minimum** counter across rows.
- **Concurrent Skip Lists:** Enable lock-free, multi-threaded ordered indexing via probabilistic pointer levels and atomic CAS operations, avoiding the global write locks of balanced binary trees.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — A checklist of things you should be able to explain in your own words; if you cannot, re-read that section. The ✅ is a "done" tick mark.

**Mathematical proof of zero false negatives** — The argument: an inserted item switches on all its bits; bits are never switched off; therefore the item's bits are all on when checked. *(explained fully in "Conceptual" above)*

**Sizing a Bloom filter** — Using $m = -n\ln p/(\ln 2)^2$ (bits) and $k = (m/n)\ln 2$ (hash functions) for a given item count and error. *(explained fully in "1. Bloom Filters: Mathematics, Sizing, and Optimizations" above)*

**Cuckoo deletion and partial-key hashing** — Removing a stored fingerprint, and finding its other bucket by XOR with the fingerprint's hash so the original key is not needed. *(explained fully in "2. The Cuckoo Filter: Fingerprint Hashing & Eviction" above)*

**HyperLogLog calculation (12 KB)** — 16,384 registers × 6 bits = 98,304 bits = 12,288 bytes. *(explained fully in "3. HyperLogLog: Cardinality Estimation in 12 KB" above)*

**Heavy hitters under DDoS** — Finding the most frequent senders in a flood of traffic with a Count-Min Sketch plus a min-heap of size K. *(explained fully in "4. Count-Min Sketch: Streaming Frequency & Heavy Hitters" above)*

**LSM-Tree MemTables built on Skip Lists** — Because skip lists let many threads write at once with little locking, unlike a Red-Black tree that must rebalance. *(explained fully in "5. Skip Lists: The Concurrent In-Memory Engine" above)*

</details>

- ✅ The mathematical proof of why Bloom filters have zero false negatives
- ✅ How to size a Bloom filter for any given element count and false-positive target
- ✅ How Cuckoo filters execute deletions and why partial-key hashing allows bucket relocation without the original key
- ✅ The exact calculation proving how HyperLogLog estimates billions of unique keys in 12 KB
- ✅ How Count-Min Sketch detects streaming heavy hitters under DDoS conditions
- ✅ Why high-throughput LSM-Tree storage engines build MemTables using Skip Lists instead of Red-Black trees

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 26 — Distributed Transactions** — The next chapter. A *transaction* is a group of changes that must all happen or none at all (like transferring money: take $100 from A *and* add $100 to B). *Distributed* means the data lives on several computers, so the group of changes must be coordinated across them.

**Atomic state changes** — *Atomic* means indivisible: all-or-nothing, never half done.

**Heterogeneous, partitioned databases** — *Partitioned* databases split data over several servers (shards). *Heterogeneous* means they may be different products (e.g. one MySQL and one Oracle) with different rules, making coordination harder.

**Two-Phase Commit (2PC)** — A protocol (agreed set of message steps) where a *coordinator* asks every participant "can you commit?" (*Prepare* phase), and only if all say yes tells them "do it" (*Commit* phase). Written "Prepare → Commit" (the `\to` symbol is an arrow meaning "followed by").
- *Analogy:* a wedding officiant asking each party "do you?" before declaring them married.

**Coordinator crash / indefinite blocking** — If the coordinator fails after participants said yes but before telling them the verdict, they must hold their locks and wait, possibly forever.

**Three-Phase Commit (3PC)** — A variant adding a *pre-commit* phase and *timeouts* (time limits) so participants can make progress if the coordinator vanishes; it is more resilient but costs an extra round of messages and still has limits.

**XA standard** — A widely used specification (from X/Open) describing how a transaction manager coordinates several databases using 2PC.

**Dual-phase locking** — Locks are first only acquired and then only released, to keep concurrent transactions consistent (usually called two-phase locking).

**Saga / Outbox pattern** — *Sagas* replace one huge transaction with a series of small local transactions, each with an undo action ("compensation") if a later step fails. The *Outbox pattern* saves a message in the same local database transaction as the data change, then a separate process reliably sends it, avoiding the "saved but never announced" problem.

**Microservice architecture** — A design where an application is split into many small, separate services, each with its own database; this is why one all-or-nothing transaction across them is hard.

**Hardest problem in distributed data / coordination** — Making independent computers, which can crash and lose messages, agree on a single outcome.

**Having mastered...** — The chapter's pointer: after probabilistic structures and partitioning, learn how to keep changes consistent across partitions.

</details>

**Chapter 26 — Distributed Transactions: Two-Phase Commit (2PC), Three-Phase Commit (3PC), and XA.** Having mastered data structures and partitioning, Chapter 26 investigates the hardest problem in distributed data: coordinating atomic state changes across heterogeneous, partitioned databases. We will examine Two-Phase Commit (Prepare $\to$ Commit), why coordinator crashes cause indefinite blocking, Three-Phase Commit (pre-commit timeouts), XA standards, dual-phase locks, and why modern microservice architectures replace 2PC with Sagas and Outbox patterns.
