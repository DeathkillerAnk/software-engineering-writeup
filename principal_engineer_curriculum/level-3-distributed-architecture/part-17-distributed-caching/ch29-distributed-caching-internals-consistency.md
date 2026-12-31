# Chapter 29 — Distributed Caching Internals & Consistency: Redis, Memcached, and Cache Invalidation at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 29. It builds on earlier chapters, but the boxes like this one re-explain every term so you can read it on its own.

**Computer, program, data** — A *computer* is a machine that stores information and follows exact instructions to change it. A *program* is a set of such instructions (a web browser, a shopping website's code). *Data* is any stored information: names, prices, photos, orders.
- *Analogy:* the computer is a very fast clerk, the program is the instruction sheet, the data is the paperwork the clerk works on.

**Memory (RAM) versus disk** — A computer keeps data in two broad places. *Memory* (RAM, "Random Access Memory") is the computer's desk: small, extremely fast to reach, but its contents vanish when the power goes off. A *disk* (hard drive or SSD) is the filing cabinet: much bigger and permanent, but much slower to reach.
- *Example:* reading a number from memory takes about 0.0001 milliseconds; reading it from an old spinning disk can take 10 milliseconds. That is roughly 100,000 times slower.
- *Why it matters:* the entire chapter exists because "slow place" and "fast place" for data exist, and we want popular data in the fast place.

**Server** — A computer whose job is to wait for requests from other computers or programs and answer them, usually without a screen. Companies rent or own thousands of them in buildings called data centers.
- *Analogy:* a bank teller who sits at a window waiting for customers to ask for something.

**Request and response** — A *request* is a message asking a server for something ("give me product number 42's price"). The *response* is the answer. One server may receive thousands of requests every second.

**Database** — A program that stores data in an organised way on disk (and uses memory to speed things up) and lets other programs add, find, change and delete it safely. PostgreSQL and MySQL are two popular databases named in this chapter.
- *Analogy:* a strict, huge filing cabinet with a clerk who guards it and finds things for you.
- *Why it matters:* the database is usually the slow, precious part of a system that the cache is meant to protect.

**Cache / caching** — A *cache* is a small, fast storage area that keeps copies of recently or frequently used data so that you do not have to fetch it from the slow original place each time. *Caching* is the practice of using one.
- *Analogy:* keeping the salt on the kitchen counter instead of walking to the basement pantry every time you cook.
- *Example:* a shop's website needs product 42's price. The first time, it asks the database (50 milliseconds). It then remembers the answer in the cache. The next 10,000 requests get the answer from the cache in a fraction of a millisecond.

**Key and value (key-value store)** — A *key-value store* is the simplest kind of storage: you save a *value* (the thing you want to remember) under a *key* (a label to find it again), like a dictionary of word to definition.
- *Example:* key = `product:42`, value = `{"name": "Mug", "price": 9.99}`.

**Redis** — A very popular free program that works as an in-memory key-value store. It keeps data in RAM (so it is fast), supports richer values than plain text (lists, sets, sorted collections), and is used by countless companies as a cache. Its name stands for "REmote DIctionary Server".

**Memcached** — Another popular in-memory key-value cache. It is simpler than Redis (it only stores plain strings of bytes) but is very fast and uses several CPU cores at once. The chapter compares the two throughout.

**Distributed (system) / distributed cache** — A *distributed system* is many computers cooperating over a network so that they look like one service. A *distributed cache* is a cache spread across many machines because one machine's RAM is too small or too busy for all the data and traffic.
- *Analogy:* instead of one giant pantry, a chain of restaurants each with its own pantry, plus rules about which pantry holds which ingredient.

**Consistency and stale data** — *Consistency* means that different places that hold a copy of the same fact agree with each other. Data is *stale* when a copy is out of date compared with the original (the cache still says the price is 100 but the database now says 200).
- *Analogy:* you wrote a friend's phone number on a sticky note, then they changed numbers. The sticky note is now stale.

**Cache invalidation** — Removing or updating a cached copy when the original changes, so people stop receiving stale data. It is famously hard because the cache and the original are separate places and cannot change at the exact same instant.

**Internals** — How something works on the inside (its data layout and algorithms), as opposed to how you use it from the outside.

**At scale** — "When the numbers get very large" (millions of users, hundreds of thousands of requests per second). Many tricks that are fine for 100 requests per second break completely at that size.

**Advanced** — A difficulty label meaning the material goes into fine detail that many working programmers have never needed. Expect to read tricky parts twice; that is normal.

**Importance ★★★★★** — A rating out of five stars. Five stars means the chapter is very important; do not skip it.

**Estimated Reading Time: 4.5 hours** — A rough guess of how long a careful read takes. Including this glossary, plan for longer.

**The `>` and `|` characters in the line "Difficulty: ... | Importance: ..."** — The `>` at the start of a line marks a quoted note in Markdown (the text format of this document), and `|` is just a separator between the three labels.

</details>

> **Difficulty:** Advanced | **Importance:** ★★★★★ | **Estimated Reading Time:** 4.5 hours

---

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. This section lists the earlier chapters whose ideas this chapter builds on. Every idea listed is also explained below, so you can still follow along without having read them.

**Cache, key, value, node, TTL (the basics)** — A *cache* is a small fast store of copies of data kept near where it is needed. Data is saved under a *key* (its label) with a *value* (the content). A *node* is one machine (or one running server program) in a group of machines. *TTL* ("Time To Live") is a countdown attached to a cached item: when it reaches zero the item is thrown away automatically.
- *Example:* store key `price:42` with TTL 300 seconds. After 5 minutes it disappears, so a fresh price must be fetched.

**Caching pattern** — A named recipe describing who is responsible for filling the cache and keeping it up to date: the application, the cache, or the database layer. The chapter reviews four.

**Cache-aside (lazy loading)** — The application itself manages the cache. To read: look in the cache; if it is missing (a *miss*), read from the database, put the answer into the cache, then return it. To write: change the database and then delete (or update) the cached copy.
- *Analogy:* you check the fridge first (cache); if the milk is not there you go to the shop (database), and put a bottle in the fridge for next time.

**Write-through** — Every write goes to the cache and to the database together, before the write is confirmed. The cache therefore always matches the database, at the cost of slower writes.

**Read-through** — Like cache-aside, but the *cache itself* fetches missing data from the database; the application only ever talks to the cache.

**Eviction, LRU, LFU** — *Eviction* is throwing items out of a cache that has become full, to make room. *LRU* (Least Recently Used) throws out the item that was used longest ago. *LFU* (Least Frequently Used) throws out the item used the fewest times.
- *Example:* a cache holds 3 items. A was used 100 times but not today; B was used twice today. LRU evicts A (oldest use). LFU evicts B (fewest uses).

**Hash function and hash table** — A *hash function* turns any input (like a text key) into a number in a predictable way: the same input always gives the same number, but different inputs usually give different numbers. A *hash table* uses that number as a shelf position so a key can be found almost instantly instead of searching through everything.
- *Analogy:* a library where the book title is converted by a formula into a shelf number. You go straight to the shelf.

**Shard / sharding** — Splitting a big collection of data into pieces (shards) and putting each piece on a different machine, so no single machine must hold or serve everything.

**Consistent hashing and virtual nodes** — A clever way to decide which machine owns which key so that adding or removing a machine moves only a small fraction of the keys (instead of reshuffling almost everything). Imagine machines placed on a circle and each key going to the next machine clockwise. *Virtual nodes* are many imaginary copies of each machine placed around the circle so the load spreads evenly.

**Storage engine** — The part of a database or store that decides how data is physically laid out in memory and on disk and how it is read and written.

**Skip list** — A data structure that keeps items in sorted order and finds things quickly by having "express lanes" (extra links that skip many items). Think of a train line with local and express trains.

**Memory layout** — How the bytes of a data structure are arranged in memory (side by side or scattered). Compact layouts use less memory and are faster for the processor to read.

**CAP theorem** — A rule from distributed-systems theory: when the network between machines breaks (a *partition*), a system must choose between staying *consistent* (all copies agree) and staying *available* (still answering requests). It cannot have both during the break.

**Linearizability** — The strictest kind of consistency: the system behaves as if there were a single copy of the data and every operation took effect at one instant between its start and end. Once a write finishes, every later read sees it.

**Messaging and Kafka** — *Messaging* means programs communicate by posting messages to a shared queue or log instead of calling each other directly. *Kafka* is a widely used program that stores these messages as an ordered, durable log and lets many programs read them at their own speed.

**CDC (Change Data Capture)** — A technique that watches a database's internal record of changes and publishes each change (row updated, row deleted) as an event that other systems can react to. This chapter uses it to know exactly when to clear cached data.

</details>

- Chapter 14 (Caching Patterns — cache-aside, write-through, read-through, LRU/LFU)
- Chapter 24 (Consistent Hashing and Virtual Nodes)
- Chapter 7 (Storage Engines — skip lists, hash tables, memory layout)
- Chapter 8 (Consistency, CAP Theorem, linearizability)
- Chapter 27 (Messaging & Kafka — for CDC-driven invalidation)

---

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A sentence stating what you will be able to do after finishing. Use the list as a checklist when you finish.

**Algorithm** — A step-by-step procedure for solving a problem, like a recipe. **Production code** means code good enough to run for real users (handling errors, load and failures), not just a demo.

**Probabilistic** — Using chance (random numbers) on purpose. A probabilistic algorithm may behave slightly differently each time but works well on average. It is like each person in a crowd flipping a coin to decide whether to leave a bit early, so the whole crowd does not leave at the same instant.

**XFetch** — A published algorithm for avoiding stampedes (many requests rebuilding the same expired cached item at once). Each request randomly decides to refresh the item slightly *before* it expires, with higher odds the closer expiry is. It is explained fully in section 2.

**Multi-tier cache (L1 + L2)** — Using two or more caches in layers. *L1* is the small, fastest layer inside each application's own memory; *L2* is the bigger shared layer (for example Redis) reached over the network. A request tries L1, then L2, then the database.
- *Analogy:* your pocket (L1), your backpack (L2), the storage unit across town (database).

**Hot key** — One cache key that receives a huge share of all traffic (for example a celebrity's profile). The machine holding it gets overloaded even if the rest of the system is idle.

**Race condition / concurrent writes** — A *race condition* is a bug that appears when two actions happen at nearly the same time and the result depends on which one wins the "race". *Concurrent* means overlapping in time. *Concurrent writes* are two updates to the same data happening together.
- *Example:* two people editing the same cell of a shared spreadsheet and one overwriting the other without noticing.

**Mitigation** — A measure that reduces the damage or likelihood of a problem without necessarily removing it entirely.

**CDC, Debezium, Kafka** — *CDC* (Change Data Capture) turns database changes into events. *Debezium* is an open-source tool that reads a database's change log and publishes those events into *Kafka*, a system that stores messages as an ordered log. Here they are used to clear cached copies when data changes. *(CDC and Kafka were introduced in the "Prerequisites" section above.)*

**Data structure encoding** — Redis can store the same logical thing (say a list of 10 items) in different internal layouts called *encodings*. Small collections use a compact layout; large ones switch to a faster but bigger layout.

**Threshold / encoding promotion** — A *threshold* is a size limit. *Promotion* is Redis converting a collection from the compact encoding to the bigger one once the limit is crossed (for example, a hash that grows past 128 fields).
- *Why it matters:* the switch can suddenly multiply memory use.

**Slab allocator and jemalloc** — An *allocator* is the part of a program that hands out chunks of memory on request. Memcached's *slab allocator* pre-cuts memory into fixed-size slots. *jemalloc* is a general-purpose allocator that Redis uses; it is more flexible but can leave unusable gaps over time (*fragmentation*).

**Failure mode** — A particular way a system can go wrong.

**Cache stampede, penetration, avalanche, hot key** — The four failure patterns the chapter organises itself around.
- *Stampede:* a popular item expires and thousands of requests all rebuild it at the same moment.
- *Penetration:* requests for keys that exist nowhere, so every one slips past the cache to the database.
- *Avalanche:* lots of items expire at the same moment, flooding the database.
- *Hot key:* one item is so popular that its machine is overwhelmed.

**Sharding with consistent hashing and virtual nodes** — Splitting cached data across machines using the circle-based method from the "Prerequisites" section above, so that adding a machine only moves a small part of the data.

</details>

By the end of this chapter, you will be able to:

1. Explain the XFetch probabilistic early expiration algorithm and implement it in production code
2. Design a multi-tier (L1 + L2) caching architecture that survives hot key attacks
3. Describe the cache consistency race condition under concurrent writes and propose three mitigation strategies
4. Implement CDC-driven cache invalidation using Debezium and Kafka
5. Explain Redis internal data structure encodings and the thresholds that trigger encoding promotion
6. Analyze the Memcached slab allocator vs Redis jemalloc and their production failure modes
7. Design a cache sharding strategy using consistent hashing with virtual nodes
8. Identify all four cache failure patterns (stampede, penetration, avalanche, hot key) and their mitigations

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Phil Karlton's quote** — Phil Karlton was a well-known software engineer. His joke "there are only two hard things in computer science: cache invalidation and naming things" is quoted because deciding when a cached copy is no longer valid is surprisingly difficult. *Computer science* is the study of how to process information with computers.

**Senior engineer / principal engineer** — Job levels for software engineers. Roughly: junior, mid-level, senior, staff, principal. A principal engineer is among the most experienced and makes decisions affecting many teams and years.

**Stale cache data at 2am** — Engineers on call are woken at night when a system breaks. *Stale* data (out of date, see the first block in this file) is a common cause.

**Database melting down** — Informal for a database overloaded so badly that it slows to a crawl or crashes.

**Simultaneous requests** — Requests arriving at essentially the same moment.

**RPS (requests per second)** — How many requests a system handles each second. 100 RPS is a small site; 500,000 RPS is a huge one. A related unit is *QPS* (queries per second), used mostly for databases.

**TTL (Time To Live)** — A countdown attached to a cached item; when it hits zero the item disappears. A "five-minute TTL" means the item is kept for 5 minutes. After that, the next request must fetch fresh data.

**Cache-aside** — The application checks the cache first and, on a miss, loads from the database and fills the cache. *(Explained fully in "Prerequisites" above.)*

**Scale (the numbers)** — At 100 RPS a slow-but-correct approach works. At 500,000 RPS tiny weaknesses are multiplied 5,000 times and become outages. Facebook's social graph (the web of who is connected to whom), Twitter's timeline fan-out (copying a new post into every follower's feed), and Shopify's busy Black Friday shopping day are used as examples of such sizes. *Black Friday* is the US shopping day after Thanksgiving, famous for huge online traffic spikes.

**Cache stampede** — A popular cache item expires; thousands of requests all notice at once and all rebuild it from the database at the same moment. Also called the *thundering herd*.
- *Analogy:* a shop opens its doors and the whole crowd rushes the single till.

**Cache avalanche** — Many cache items expire at nearly the same time, so a huge flood of requests lands on the database together. It can *cascade*, meaning one failure triggers the next like falling dominoes.

**Outage** — A period when a service is down or unusable for users.

**Cache penetration** — Requests for keys that exist nowhere (not in the cache and not in the database) always go all the way to the database because there is nothing to cache. Attackers can deliberately do this to *bypass* (skip around) the cache.

**Hot key contention** — Too many requests fighting over one cache item. In the text, one Redis machine ends up carrying 40% of all traffic because the popular key lives there. *Serialize* here means requests have to queue up and go through one at a time.

**Consistency window** — The time period during which a cache and the database disagree. During that window users can see stale prices, wrong inventory counts, or even deleted accounts.

**Data structure / "internal data structures"** — A *data structure* is a way of organising data in memory (list, table, tree). "Redis's internal data structures" are the actual layouts Redis uses.

**Coordination** — Making machines or processes agree or take turns. "Without coordination" means each request decides for itself, with no locks or messages between them, which is cheaper and faster.

**Eventual consistency** — A promise that if no new changes occur, all copies will *eventually* agree, though for a short time they may differ.
- *Example:* you change your profile photo; friends in another country see the old one for a few seconds and then the new one.

**Dual-write race** — When code must write the same fact to two places (database and cache) in two separate steps, another request can sneak in between and leave the two places disagreeing. CDC avoids this by writing only once, to the database.

**Facebook TAO** — Facebook's custom-built cache for its social graph (name explained in "Real-World Example: Facebook TAO"). **Purpose-built** means designed from scratch for one specific job, rather than a general-purpose tool.

</details>

Phil Karlton's famous observation — "There are only two hard things in Computer Science: cache invalidation and naming things" — is funny precisely because it is true. Every senior engineer has been bitten by stale cache data at 2am. Every principal engineer has stared at a database melting down because 50,000 simultaneous requests decided the cache was wrong at the same instant.

Caching is deceptively simple at the surface and catastrophically complex at scale. At 100 requests per second, cache-aside with a five-minute TTL is perfectly adequate. At 500,000 requests per second — the scale of Facebook's social graph, Twitter's timeline fan-out, or Shopify's product catalog during Black Friday — the same naive approach produces:

- **Cache stampedes** that kill your database during recovery
- **Cache avalanches** that cascade into total service outages
- **Cache penetration** attacks that bypass your cache entirely
- **Hot key contention** that serializes 40% of your traffic through a single Redis node
- **Consistency windows** that serve stale prices, wrong inventory counts, or deleted users

This chapter goes significantly deeper than Chapter 14's introduction. We examine the internal data structures Redis uses, how XFetch solves the thundering herd probabilistically without coordination, how CDC-driven invalidation achieves eventual consistency without dual-write races, and why Facebook built TAO — a purpose-built distributed cache — rather than tolerating Redis at social-graph scale.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. This section gives you one picture to hang the whole chapter on.

**Source of truth** — The one place whose data is considered correct and final (usually the database). Everything else (a cache) is a copy that might be out of date.
- *Analogy:* the original signed contract versus photocopies of it.

**Acceleration layer** — An extra layer whose only job is to make things faster. If it vanished, the system would still be correct, just slower.

**Probabilistic bet** — The cache gambles that an answer computed a moment ago is still right. Usually that bet pays off; sometimes it does not.

**Trade-off** — Getting more of one good thing means giving up some of another. Here: faster reads versus freshness of data.

**Memory hierarchy** — The ladder of storage from very fast and tiny (inside the processor) to slow and huge (disks and other computers). Explained in the next sections.

**Staleness window** — The length of time a cache may serve out-of-date data. The goal is to make it wide enough that the cache protects the database but narrow enough that users do not notice wrong data.

**Reliable store** — A place you can trust not to lose or change data. The text says a cache is *not* one, because it may be emptied or may hold old copies.

</details>

***A cache is not a reliable store of truth. It is a probabilistic acceleration layer — a bet that recently-computed answers will remain valid long enough to serve future requests. Every caching decision is a trade-off between read performance and consistency, bounded by the physics of memory hierarchies. The art of distributed caching is precisely managing the window of staleness: wide enough to absorb traffic, narrow enough to prevent user-visible inconsistency.***

---

## The Physics That Make Caching Necessary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**"Physics"** — Used loosely: the hard, unavoidable limits of hardware, such as how long electricity or light takes to move data from one place to another. No amount of clever coding removes them; you can only work around them.

**Latency** — The time between asking for something and getting it. Low latency means fast. It is measured in tiny units of time defined in the next block.
- *Analogy:* the delay between ordering a pizza and it arriving.

**Physical level** — The real hardware (chips, cables, disks), as opposed to the software ideas built on top.

**Design decision** — A choice about how to build something. The author says every caching design choice later in the chapter follows from these hardware speed differences.

</details>

Before examining strategies and algorithms, we must understand *why* caches exist at a physical level. This is not mere background — it explains every design decision that follows.

### Memory Hierarchy Latencies (2024 Numbers)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CPU (Central Processing Unit)** — The "brain" of a computer: a small chip that carries out instructions one tiny step at a time (add these numbers, copy this value). It performs billions of steps per second.

**Byte, KB, MB, GB, TB** — A *byte* holds one small piece of data (roughly one letter). Bigger units: 1 KB (kilobyte) = about a thousand bytes, 1 MB (megabyte) = a million, 1 GB (gigabyte) = a billion, 1 TB (terabyte) = a trillion.
- *Example:* a short text message is a few hundred bytes, a photo a few MB, a movie a few GB.

**Time units: ns, µs, ms** — *Nanosecond (ns)* = one billionth of a second. *Microsecond (µs)* = one millionth of a second (1,000 ns). *Millisecond (ms)* = one thousandth of a second (1,000 µs). A blink of an eye is about 100–400 ms.
- *Analogy:* if 1 ns were 1 second, then 1 µs would be about 17 minutes, 1 ms about 11.5 days and 10 ms nearly 4 months. That is how huge the gaps below are.

**Latency** — The delay before data arrives. *(Explained fully in "The Physics That Make Caching Necessary" above.)*

**Bandwidth and GB/s, Gbps** — *Bandwidth* is how much data can flow per second once it has started, like the width of a pipe. *GB/s* means gigabytes per second. *Gbps* means gigabits per second; a bit is one-eighth of a byte, so 25 Gbps is about 3 GB/s. Latency is how long the first drop takes to arrive; bandwidth is how much water flows per second afterward.

**Capacity** — How much a storage layer can hold.

**CPU cache (L1, L2, L3)** — Tiny, extremely fast memory built into the CPU chip to hold data the CPU is about to need. There are layers: L1 is the smallest and fastest, L2 is larger and slower, L3 is larger still and shared among the CPU's workers. The hardware manages it automatically; programmers do not.
- *Analogy:* the stuff on your desk (L1), in your desk drawer (L2), on the shelf behind you (L3).
- *Note:* this table uses "L1/L2/L3" for CPU caches. Later in the chapter "L1" and "L2" are re-used to mean *application caches* (in-process and Redis). Same letters, different layers; the text itself shows the second meaning in the later diagrams.

**DRAM (RAM)** — Dynamic Random Access Memory: the main memory of a computer, explained earlier. It is about 100–300 times slower than the CPU's own caches but vastly bigger.

**NVMe SSD** — A *Solid State Drive* stores data on flash chips (no moving parts) and *NVMe* is a fast way of connecting it to the computer. It is much faster than an old disk but still around 1,000 times slower than RAM.

**HDD (hard disk drive)** — A disk with a spinning metal platter and a moving read arm, like a record player. Cheap and large but slow because the arm must physically move (about 10 ms).

**Network (same DC) and cross-region** — Sending data to another computer over cables. *DC* means data center, a building full of servers; inside one, a round trip takes about 100–500 µs. *Cross-region* means to another part of the world (say US to Europe) and takes 30–150 ms because light and routers cannot be hurried.

**Network hop** — One trip across the network from one machine to another. Each hop adds delay. "Zero network hops" means the data is in the same process's own memory.

**Disk I/O** — "Input/Output": reading from or writing to a disk, which is slow compared to memory.

**PostgreSQL** — A very popular free database program. Mentioned as an example of a database that reads from disk.

**Redis GET/SET** — `GET key` asks Redis for a stored value; `SET key value` stores one. They are the two most basic Redis commands.

**"~" and "x" (100x, 10x)** — `~` means "approximately". "100x" means "100 times as much". The text compares ~100 µs for Redis with 10–100 ms for the database, which is about 100 to 1,000 times. *(The text rounds to "100x".)*

**Why a cheaper cache saves servers (the arithmetic)** — If each database server handles roughly 1,000 queries per second and you need 500,000 RPS (requests per second), you would need 500 database servers, but a cache can answer most of those requests, so a few database servers suffice. *RPS* is defined in "Why This Matters".

**Cache topology / tier** — *Topology* means the shape of how the pieces connect. A *tier* is one layer. The final paragraph names four: CPU cache (hardware), in-process memory (the application's own memory, zero network hops), a shared distributed cache such as Redis (one hop), and the database. *In-process* means inside the same running program.

**Workload** — The kind and amount of work a system must handle (e.g., 90% reads, 10% writes, 10,000 RPS).

</details>

```
Storage Layer          Latency        Bandwidth     Capacity
─────────────────────────────────────────────────────────────
L1 Cache (CPU)         0.3 ns         1,000 GB/s    256 KB
L2 Cache (CPU)         1.0 ns         400 GB/s      1 MB
L3 Cache (CPU)         10 ns          200 GB/s      32 MB
DRAM (RAM)             60-100 ns      50 GB/s       512 GB
NVMe SSD               100 µs         7 GB/s        8 TB
Network (same DC)      100-500 µs     25 Gbps       —
HDD                    10 ms          200 MB/s      20 TB
Network (cross-region) 30-150 ms      Variable      —
─────────────────────────────────────────────────────────────
```

A Redis GET/SET hitting DRAM costs ~100 µs. A PostgreSQL query hitting disk costs 10-100 ms. A 100x difference. At 10,000 RPS, that difference means the choice between 10 database servers or 1. At 500,000 RPS, it means the choice between 500 database servers (infeasible) or a caching tier (necessary).

The hierarchy explains cache topology: L1 (CPU cache, managed by hardware), L2 (in-process application memory, 0 network hops), L3 (shared distributed cache like Redis, one network hop), persistent store (database, potentially disk I/O). Every tier exists because the tier below it is too slow or too expensive for the workload above it.

---

## Visual Explanation: Cache Architecture Tiers

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**How to read the diagram** — The boxes and lines (┌ ─ │ ▼) are *ASCII art*: pictures drawn with text characters. Arrows `▼` show the direction a request travels. Read from top to bottom.

**Client and request path** — The *client* is whoever asks (a user's phone or browser). The *request path* is the route the request follows through the system's layers to get an answer; a *read* request is one that only fetches data.

**Application instance** — One running copy of the application program. Big sites run many identical copies (instances) on different servers to share the work.

**L1 cache (in-process)** — A small cache stored inside each application instance's own memory, in a data structure called a *HashMap* (a key-value table, the "hash table" idea). Reaching it needs no network, so it takes less than 1 µs. The diagram says about 10,000 entries and 100 MB at most, so it cannot grow without bound.

**Caffeine / Guava (Java), lru-cache** — *Java* is a programming language widely used for company servers. *Caffeine* and *Guava* are free Java libraries (reusable code packages) that provide in-process caches. *Go* is another programming language. *Note:* `lru-cache` is actually a package from the JavaScript world; Go has several similar libraries, so treat the name as an example, not a specific recommendation.

**Hit and miss** — A *hit* means the cache had the item. A *miss* means it did not and you must go further down. The diagram labels the miss arrows.

**Redis Cluster (L2 cache)** — Redis running as a group of machines that share the data. The data is divided into 16,384 numbered buckets called *hash slots*; here three nodes each own about a third (0–5460, 5461–10922, 10923–16383). Slots are explained in "8. Distributed Cache Sharding". L2 is shared by all application instances and costs one network hop (~200 µs).

**Source of truth (PostgreSQL / MySQL)** — The database holding the official data. *MySQL* is another popular free database. *Primary* is the copy that accepts writes; *replicas* are read-only copies that follow the primary, spreading read load and giving backups.

**Index** — A sorted lookup structure inside a database, like a book's index, that lets it find rows without scanning everything. "With index" is the fast case (10–50 ms); a *disk I/O* case (about 100 ms) is slower.

**Write the result back** — After a miss is solved by the database, the answer is saved into the faster tiers so the next request is quick.

**Hit rate and what the numbers mean** — The *hit rate* is the fraction of requests answered by a cache. "L1 hit saves ~200 µs + up to 50 ms" means skipping both the Redis trip and the database trip. *Saves* are times you avoid, not times you spend.
- *Note:* here "L1" is the in-process cache and "L2" is Redis, a different numbering from the CPU cache table above.

</details>

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Request Path (Read)                           │
│                                                                     │
│  Client Request                                                     │
│       │                                                             │
│       ▼                                                             │
│  ┌─────────────┐                                                    │
│  │ Application │  L1 Cache: In-process HashMap                     │
│  │  Instance   │  - 0 network hops, <1 µs access                   │
│  │  [L1 Cache] │  - ~10,000 entries, 100 MB max                    │
│  └──────┬──────┘  - Caffeine/Guava (Java), lru-cache (Go)          │
│         │ Miss                                                      │
│         ▼                                                           │
│  ┌─────────────────────────────────────────────────────┐           │
│  │              Redis Cluster (L2 Cache)               │           │
│  │                                                     │           │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐         │           │
│  │  │ Node 1   │  │ Node 2   │  │ Node 3   │         │           │
│  │  │ Slots    │  │ Slots    │  │ Slots    │         │           │
│  │  │ 0-5460   │  │ 5461-    │  │ 10923-   │         │           │
│  │  │          │  │ 10922    │  │ 16383    │         │           │
│  │  └──────────┘  └──────────┘  └──────────┘         │           │
│  │                                                     │           │
│  │  ~200 µs access, 100 GB capacity per node          │           │
│  └──────────────────────┬──────────────────────────────┘           │
│                         │ Miss                                      │
│                         ▼                                           │
│  ┌─────────────────────────────────────────────────────┐           │
│  │           PostgreSQL / MySQL (Source of Truth)      │           │
│  │                                                     │           │
│  │  Primary ──── Replica ──── Replica                 │           │
│  │                                                     │           │
│  │  ~10-50 ms access (with index), ~100 ms (disk I/O) │           │
│  └─────────────────────────────────────────────────────┘           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Cache Hit Rates and Impact:
  L1 Hit:  saves ~200 µs (Redis hop) + up to 50 ms (DB) per request
  L2 Hit:  saves up to 50 ms (DB) per request
  Miss:    full 50 ms DB path, write result back to L2 (and L1)
```

---

## Core Concepts

### 1. Cache Topology Patterns (Review + Depth)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Topology / pattern** — *Topology* means the shape of how components connect; a *pattern* is a reusable, named design recipe. A "cache topology pattern" is a named recipe saying who talks to whom when reading or writing data through a cache.

**Cache, database, key, miss, hit** — The *cache* is the fast copy store, the *database* the permanent original. A *miss* means the cache lacked the item; a *hit* means it had it. *(Explained fully in the title block of this chapter, "Why This Matters" and "Prerequisites".)*

**Read and write** — A *read* fetches data without changing it. A *write* changes (creates, updates or deletes) data.

**Arrows (→) and the Read:/Write: notation** — In the small diagrams, `A → B` means "then do B". `Read: Check cache → Miss → Read DB → Write cache → Return` means: look in the cache, find nothing, read the database, save the answer to the cache, return the answer.

**Invalidate** — To mark a cached copy as no longer trustworthy, usually by deleting it, so the next read fetches the fresh version from the database. *(Introduced in the title block.)*

**Cache-aside (lazy loading)** — The application checks the cache, loads from the database on a miss and fills the cache itself. It is "lazy" because data is only loaded when somebody asks for it. On writes the application updates the database and then invalidates (or updates) the cached copy. *(Explained in "Prerequisites".)*

**Thread** — One independent line of work inside a running program. A program can run many threads at once, like several cooks in one kitchen. "Thread A" and "Thread B" in the example are two such cooks working at the same time.

**Race condition** — A bug where the outcome depends on the unlucky timing of two actions. In the example, Thread A reads the old value, then Thread B writes a new value and clears the cache, and finally Thread A (slowly) puts the old value into the cache. The cache now permanently holds the old value even though the database holds the new one.
- *Analogy:* two people check a notice board for a meeting time. One goes off to photocopy the old notice; meanwhile the notice is replaced; the person comes back and pins the old copy back up.
- *Why it matters:* this is "the fundamental cache consistency race" of the chapter.

**Stale / TTL / bounded staleness** — *Stale* means out of date. *TTL* is the cache countdown after which an item vanishes. *Bounded staleness* means you accept out-of-date data, but only for a known maximum time (the TTL).

**Compare-and-swap (CAS)** — An operation that says "change this value only if it is still what I last saw". It checks and updates in one indivisible step, so nobody can sneak in between. The text suggests writing into the cache only if the key is still absent.
- *Analogy:* "I will sign this form only if the version number at the top is still 7."

**Version-tagged writes** — Every database row carries a version number that grows with each change. A cache write carries its version, and the cache refuses anything older than what it already holds.

**CDC (Change Data Capture) driven invalidation** — Clearing cache items based on the database's own change events instead of the application remembering to do it. *(Explained fully in "9. Cache Consistency".)*

**Write-through** — Each write goes to both the cache and the database, synchronously, before the write is confirmed. *Synchronously* means "wait until it is done before moving on" (the opposite of *asynchronously*, where you carry on without waiting). That makes the cache always match, but each write takes about double the time because two places must be updated.
- *Cold data:* items that are rarely read. Write-through caches them anyway on every update, wasting memory. *Hot data* is read often.

**Read/write ratio (reads >> writes)** — How many reads happen per write. `>>` means "far more than". Heavy-read workloads (like a product catalog viewed millions of times and edited rarely) benefit most from caching.

**Write-behind (write-back)** — The application writes only to the cache, which immediately *acknowledges* (confirms) the write, and the cache saves to the database *later* in the background, often in a *batch* (many writes grouped into one). It is very fast, but if the cache crashes before the background save (*flush*), the writes are lost forever (*data loss*).
- *Analogy:* a waiter who tells you "order received" and writes it on his hand, planning to give it to the kitchen later. If he faints first, the order is lost.
- *Example uses where small loss is acceptable:* *session state* (a logged-in user's temporary info), *analytics counters* (page-view tallies), *recommendation scores* (suggested-item rankings).

**Redis Streams** — A Redis feature that stores a log of messages in order (see Kafka in "Prerequisites"). The "production trick" uses it as a durable waiting line: each write is appended to the stream and a *background consumer* (a program that reads and processes messages) writes them to the database in batches. *Durability* means data survives crashes; Redis Streams can be saved to disk so a stream outlives an application crash.

**Read-through** — The cache itself loads missing items from the database. The application only calls the cache, which keeps application code simpler. *(Explained in "Prerequisites".)*

**Framework / Spring Cache / AWS ElastiCache with DAX** — A *framework* is ready-made code that gives your program a structure. *Spring Cache* is the caching support of Spring, a popular Java framework. *AWS* (Amazon Web Services) is Amazon's cloud-computing service. *ElastiCache* is its managed Redis/Memcached service, and *DAX* (DynamoDB Accelerator) is a managed cache in front of DynamoDB, Amazon's database. All three can do read-through for you.

*Note:* the text puts "AWS ElastiCache with DAX" together as if one product; strictly, DAX is a separate cache just for DynamoDB, while ElastiCache is for Redis/Memcached.

</details>

Chapter 14 introduced the four patterns. Here we examine their consistency properties and failure modes in depth.

#### Cache-Aside (Lazy Loading)

```
Read:   Check cache → Miss → Read DB → Write cache → Return
Write:  Write DB → Invalidate (or update) cache
```

**Race condition under concurrent writes:**

```
Thread A                          Thread B
─────────────────────────────────────────────
1. Read DB → value = "old"
                                  2. Write DB → value = "new"
                                  3. Invalidate cache key
4. Write cache → value = "old"   ← STALE DATA written AFTER invalidation
```

This is the fundamental cache consistency race. Thread A's cache write happens *after* Thread B's invalidation, leaving a permanently stale entry until TTL expiry. Solutions:
- **Short TTL** (accept bounded staleness)
- **Compare-and-swap on cache write** (only write if cache key still absent)
- **Version-tagged cache writes** (include DB row version, cache rejects older versions)
- **CDC-driven invalidation** (discussed in depth later)

#### Write-Through

```
Write:  Write cache + Write DB (synchronously) → Return
Read:   Check cache → Miss → Read DB → Return (no write-back)
```

**Problem:** Every write hits both cache and DB. Write latency doubles. Cache fills with cold data (infrequently-read keys still written to cache on every update). Cache memory is wasted.

**When appropriate:** Heavy read/write ratio (reads >> writes), strong consistency requirement, predictable access patterns.

#### Write-Behind (Write-Back)

```
Write:  Write cache → Acknowledge → Async batch write to DB
Read:   Check cache → Miss → Read DB → Return
```

**Risk:** Cache crash before async flush = data loss. Only suitable for workloads where occasional loss is acceptable (session state, analytics counters, recommendation scores).

**Production trick:** Use Redis Streams as the write-behind queue. Each write appends to a stream; a background consumer batch-flushes to the database. Stream provides durability even if the application crashes.

#### Read-Through

```
Read:   Check cache → Miss → Cache fetches from DB → Return
Write:  Write DB only (cache will self-populate on next read)
```

**Benefit:** Cache itself manages DB loading logic. Application code simplified.  
**Implementation:** Most caching frameworks (Spring Cache, AWS ElastiCache with DAX) implement this natively.

---

### 2. Cache Stampede: The Thundering Herd Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache stampede / thundering herd** — A popular cached item expires, and thousands of waiting requests all see the miss at once and all hit the database together. Like a herd of animals that all bolt at the same instant. *(Introduced in "Why This Matters".)*

**Expire** — The cache deletes an item when its TTL countdown reaches zero.

**Timeline notation (t=0:01)** — `t=1:00` means "one minute after the start". The timeline lists what happens minute by minute.

**SQL and `SELECT * FROM products WHERE id=42`** — *SQL* (Structured Query Language) is the language used to ask relational databases for data. This command means: from the table named `products` return every column (`*` means "all columns") of the row whose `id` equals 42. It is the "query" that each of the 10,000 requests would fire.

**CPU load 0% → 100%** — CPU load is how busy the processor is. 100% means it has no spare capacity left, so new work queues up and everything slows.

**Connection pool** — A database can only talk to a limited number of programs at once, and opening a connection is costly. A *connection pool* is a fixed set of already-open connections that requests borrow and return. When all are in use (*exhausted*), new requests must wait in a queue.
- *Analogy:* a restaurant with 100 tables; once full, new guests wait at the door.

**Queue** — A line of waiting items served in order.

**Timeout** — A limit on how long to wait. If an answer has not arrived in time, the request gives up with an error.

**HTTP 503** — A web error code meaning "Service Unavailable": the server is too overloaded to answer. (503 and the 404 seen later belong to *HTTP status codes*.)

**Monitoring alert / on-call engineer** — *Monitoring* tools watch numbers like error rate and *alert* (send a notification) when they cross a limit. The *on-call engineer* is the person whose turn it is to respond, even in the middle of the night.

**Post-mortem** — A written report after an outage describing what happened and how to prevent it. The text says DoorDash, Reddit and Slack published such reports about this exact problem. *DoorDash* is a food-delivery company, *Reddit* a discussion site and *Slack* a workplace chat product.

**Singleflight (request coalescing)** — When many requests ask for the same thing at the same time, only the first one actually does the expensive work; the others wait and share its result. *Coalescing* means merging many into one.
- *Analogy:* ten people ask the receptionist the same question; she asks the manager once and tells all ten.

**Go and its keywords** — *Go* is a programming language created at Google, popular for servers. In the Go code:
- `package cache` names the group of code this file belongs to.
- `import ( ... )` lists outside code libraries to use.
- `type ProductCache struct { ... }` defines a new kind of record bundling named fields (here the Redis client, the singleflight group and the database).
- `func (c *ProductCache) GetProduct(...)` defines a function (reusable named procedure) attached to that record; `c` is the record it works on, `*` means it works on the original, not a copy (a *pointer*).
- `ctx context.Context` carries cancellation and deadline information through a chain of calls. `productID int64` is a whole number up to about 9 quintillion. `(*Product, error)` means the function returns either a product or an error.
- `key := fmt.Sprintf("product:%d", id)` creates a variable (`:=`) holding a formatted string: `%d` is replaced by the number, giving `product:42`.
- `cached, err := ...Bytes()`; `if err == nil { ... }` Go reports failures by returning an `err` value. `nil` means "nothing / no error".
- `json.Unmarshal` converts JSON text (a common text format for data, like `{"name":"Mug"}`) into a program object; `json.Marshal` does the reverse. `_` throws away a value you do not need.
- `c.sfg.Do(sfKey, func() (interface{}, error) { ... })` is the singleflight call: it runs the small unnamed function it is given only once per key at a time and hands the same result to every waiting caller; `interface{}` means "any type". `shared` tells you whether the result was shared with others. `result.(*Product)` converts it back to a product.
- `c.redis.SetEx(ctx, key, data, 5*time.Minute)` stores `data` in Redis under `key`, expiring after 5 minutes.
- `goroutine` (in the comment) is Go's lightweight thread (see "Thread" in section 1).
- `metrics.Increment(...)` adds 1 to a counter that a monitoring system displays.
- *Note:* this snippet is abbreviated; a real file would also import `fmt` and define `Product`, `ProductRepository` and `metrics`.

**Limitation: single process** — A *process* is one running copy of a program with its own memory. Singleflight only merges requests inside one process, so 100 application instances still send 100 database queries.

**Distributed lock** — A lock is a flag that says "I am working on this; wait". A *distributed* lock lives in a shared place (such as Redis) so that machines everywhere respect it.

**`SET NX EX` (atomic)** — A Redis command variant. `NX` ("not exists") means "set this key only if it does not already exist", `EX` sets an expiry time in seconds. *Atomic* means it is done as one indivisible step, so exactly one caller can win the lock. A lock with its own expiry (`lock TTL` of 10 s) will be released even if its owner crashes.

**Python and its keywords** — *Python* is a very readable programming language.
- `import redis` loads a library; `r = redis.Redis()` connects to Redis.
- `def get_product_with_lock(product_id: int) -> dict:` defines a function; `: int` and `-> dict` are *type hints* saying it takes a whole number and returns a dictionary (key-value table).
- `f"product:{product_id}"` is an *f-string*: the part in braces is replaced by the variable's value.
- `if cached: return json.loads(cached)`: if the cache returned something, turn the JSON text into a dictionary and return it.
- `r.set(lock_key, "1", nx=True, ex=10)` is the atomic lock described above. `try: ... finally: r.delete(lock_key)` runs the `finally` part no matter what, releasing the lock.
- `else:` is the branch when the condition is false; `time.sleep(0.05)` pauses 50 ms; the function *calls itself* (*recursion*) to try again.
- `r.setex(cache_key, 300, json.dumps(product))` stores the value with a 300-second TTL (`dumps` turns an object into JSON text).
- *Polling* means checking repeatedly. It "burns CPU" (wastes processor work) and adds delay.

**XFetch (probabilistic early expiration)** — From the research paper "Optimal Probabilistic Cache Stampede Prevention" (by Vattani, Chierichetti and Lowenstein). Instead of everyone noticing the expiry at the same instant, each request independently rolls a random number and sometimes refreshes the item slightly early. The more expensive the item is to rebuild, the earlier it may refresh.
- *Analogy:* every guest at a party decides randomly when to start leaving between 10 and 11 pm instead of everyone leaving at 11 sharp.

**Math symbols in the XFetch formula** — $T$ is the current time. $\text{expiry}$ is when the item truly expires. $\delta$ (delta) is how long it took to compute the value (say 0.05 s). $\beta$ (beta) is a tuning knob: bigger means more eager refreshing. `random()` returns a random number between 0 and 1. $\ln$ is the *natural logarithm*, a function that turns numbers between 0 and 1 into negative numbers (for example ln(0.5) ≈ -0.69, ln(0.01) ≈ -4.6). `∈ (0, 1]` means "in the range greater than 0 up to and including 1". $\times$ is multiplication. The `$$ ... $$` and `$ ... $` are just ways of writing math in Markdown.
- *Reading the formula:* the minus sign cancels ln's negative, so "recompute if the time left is less than δ × β × (a random positive number)". Most of the time that random number is small (so no refresh), but occasionally it is large (so the refresh starts early). The nearer the expiry, the more often it is enough.

**Exponential distribution** — The shape of random numbers produced by `-ln(random())`: many small values, rarely large ones, with the chance of large values dropping off very quickly.

**Pipeline** — Sending several Redis commands in one batch so you pay the network trip only once. `transaction=False` means "just batch them" (no all-or-nothing guarantee); `transaction=True` wraps them in `MULTI/EXEC`, where they run as one unit. The comment "atomically" in the first pipeline is not strictly right: without a transaction the two reads are not guaranteed to be a consistent pair.

**Unix timestamp** — A time written as the number of seconds since 1 January 1970. Handy for comparing times with simple maths (`time.time()` returns it).

**Metadata key** — An extra Redis key (`key:meta`) storing facts about the main value (compute time and expiry time).

**`lambda`** — A tiny unnamed function: `lambda: compute_product(product_id)` means "a function with no inputs that calls compute_product".

**Why XFetch is superior (terms)** — *No coordination*: instances never need to message each other. *Self-tuning*: it adapts by itself to each item's rebuild cost. *Stampede impossible*: probably better read as "extremely unlikely". *Mathematical guarantee*: the paper proves the chance of many simultaneous refreshes shrinks rapidly. The text's "1–2 recomputations" is a typical expectation, not an absolute bound.

</details>

When a high-traffic key expires, every thread waiting for that key simultaneously discovers a cache miss and simultaneously fires a database query. If 10,000 threads are waiting for a cache key that expires every 60 seconds, all 10,000 simultaneously hit the database.

```
Timeline of a Cache Stampede:
─────────────────────────────────────────────────────────────────
t=0:00  Cache key "product:42" cached by first request. TTL = 60s
t=0:01  10,000 concurrent readers, all served from cache (fast)
t=1:00  Key expires. 10,000 readers simultaneously discover MISS
t=1:00  All 10,000 readers fire SELECT * FROM products WHERE id=42
t=1:00  Database CPU: 0% → 100% in 50ms
t=1:01  Database connection pool exhausted. Requests queue up.
t=1:02  Requests timeout. Service returns 503.
t=1:03  Monitoring alert fires. On-call engineer wakes up.
─────────────────────────────────────────────────────────────────
```

**This is not a theoretical scenario.** DoorDash, Reddit, and Slack have all published post-mortems describing exactly this failure.

#### Solution 1: Singleflight (Request Coalescing)

The singleflight pattern deduplicates concurrent identical requests: the first request fires the expensive operation, all subsequent concurrent requests wait for the same result.

```go
// Go implementation using golang.org/x/sync/singleflight
package cache

import (
    "context"
    "encoding/json"
    "time"
    
    "golang.org/x/sync/singleflight"
    "github.com/redis/go-redis/v9"
)

type ProductCache struct {
    redis  *redis.Client
    sfg    singleflight.Group
    db     ProductRepository
}

func (c *ProductCache) GetProduct(ctx context.Context, productID int64) (*Product, error) {
    key := fmt.Sprintf("product:%d", productID)
    
    // Try L1 local cache first (not shown for brevity)
    
    // Try Redis L2 cache
    cached, err := c.redis.Get(ctx, key).Bytes()
    if err == nil {
        var product Product
        if err := json.Unmarshal(cached, &product); err == nil {
            return &product, nil
        }
    }
    
    // Cache miss: use singleflight to deduplicate concurrent DB fetches
    // The key "sf:product:42" ensures all concurrent requests for productID=42
    // share exactly one DB query.
    sfKey := fmt.Sprintf("sf:product:%d", productID)
    
    result, err, shared := c.sfg.Do(sfKey, func() (interface{}, error) {
        // This function executes exactly ONCE per unique sfKey,
        // even if 10,000 goroutines call it concurrently.
        product, err := c.db.GetProduct(ctx, productID)
        if err != nil {
            return nil, err
        }
        
        // Populate cache for future requests
        data, _ := json.Marshal(product)
        c.redis.SetEx(ctx, key, data, 5*time.Minute)
        
        return product, nil
    })
    
    if err != nil {
        return nil, err
    }
    
    // Log whether this request was deduplicated
    if shared {
        metrics.Increment("cache.singleflight.coalesced")
    }
    
    return result.(*Product), nil
}
```

**Limitation of singleflight:** It only coalesces requests *within a single process*. If you have 100 application instances, all 100 still hit the database simultaneously on cache expiry. You need distributed singleflight or a different approach.

#### Solution 2: Distributed Lock + Early Lease

```python
import redis
import time
import json

r = redis.Redis()

def get_product_with_lock(product_id: int) -> dict:
    cache_key = f"product:{product_id}"
    lock_key = f"lock:product:{product_id}"
    
    # Try cache first
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)
    
    # Try to acquire lock (SET NX EX pattern — atomic)
    # Only ONE process across all instances acquires this lock
    lock_acquired = r.set(lock_key, "1", nx=True, ex=10)  # 10s lock TTL
    
    if lock_acquired:
        try:
            # This instance wins the lock: fetch from DB
            product = db.get_product(product_id)
            r.setex(cache_key, 300, json.dumps(product))  # 5 min TTL
            return product
        finally:
            r.delete(lock_key)
    else:
        # Lost the lock: brief sleep + retry (poll for cache population)
        # Problem: this burns CPU and adds latency
        time.sleep(0.05)  # 50ms
        return get_product_with_lock(product_id)  # Retry
```

**Problem:** The polling retry adds latency and the recursive retry can stack up. Better alternatives exist.

#### Solution 3: XFetch — Probabilistic Early Expiration

XFetch (from the paper "Optimal Probabilistic Cache Stampede Prevention" by Vattani, Chierichetti, Lowenstein) is the most elegant stampede prevention mechanism. Instead of expiring all at once, keys begin expiring probabilistically *before* their actual TTL, proportional to how expensive they are to recompute.

**The Algorithm:**

Let:
- $T$ = current time
- $\text{expiry}$ = actual cache expiry timestamp  
- $\delta$ = computation time for the cached value (in seconds)
- $\beta$ = tuning constant (default 1.0, higher = more aggressive early expiration)

**XFetch recompute condition:**

$$T - \delta \times \beta \times \ln(\text{random}()) > \text{expiry}$$

Note: $\ln(\text{random}())$ where `random()` ∈ (0, 1] produces values in $(-\infty, 0]$, so $-\ln(\text{random}())$ is always positive. Thus the formula is equivalent to:

$$\text{expiry} - T < \delta \times \beta \times (-\ln(\text{random}()))$$

When remaining TTL is small, the right side (exponentially distributed) is likely to exceed it, triggering early recomputation. When TTL is large, this is nearly impossible, so no unnecessary early fetches occur.

```python
import math
import random
import time
import json
import redis

r = redis.Redis()

def xfetch_get(
    key: str, 
    compute_fn,           # The expensive DB query
    beta: float = 1.0,
    ttl_seconds: int = 300
) -> any:
    """
    XFetch: Get value from cache with probabilistic early expiration.
    
    Stores TWO values in Redis:
      key        → the cached value
      key:meta   → {"delta": <compute_time>, "expiry": <unix_timestamp>}
    """
    
    # Fetch cached value and metadata atomically
    pipe = r.pipeline(transaction=False)
    pipe.get(key)
    pipe.get(f"{key}:meta")
    cached_value, cached_meta = pipe.execute()
    
    if cached_value and cached_meta:
        meta = json.loads(cached_meta)
        delta = meta["delta"]      # How long the original compute took
        expiry = meta["expiry"]    # When the cache entry actually expires
        
        # XFetch recompute condition
        # random() ∈ (0,1], -ln(random()) > 0 always
        now = time.time()
        recompute_threshold = delta * beta * (-math.log(random.random()))
        remaining_ttl = expiry - now
        
        if remaining_ttl > recompute_threshold:
            # Cache is valid and we're not in the early expiration window
            return json.loads(cached_value)
        # else: fall through to recompute (early expiration triggered)
    
    # Cache miss OR early expiration: recompute
    start = time.time()
    value = compute_fn()
    delta = time.time() - start  # Measure actual compute time
    
    expiry = time.time() + ttl_seconds
    
    # Store value and metadata
    pipe = r.pipeline(transaction=True)
    pipe.setex(key, ttl_seconds, json.dumps(value))
    pipe.setex(f"{key}:meta", ttl_seconds + 10, json.dumps({
        "delta": delta,
        "expiry": expiry
    }))
    pipe.execute()
    
    return value

# Usage
def compute_product(product_id):
    return db.get_product(product_id)  # 50ms DB query

product = xfetch_get(
    key=f"product:{product_id}",
    compute_fn=lambda: compute_product(product_id),
    beta=1.0,
    ttl_seconds=300
)
```

**Why XFetch is superior:**
- **No coordination:** No distributed lock, no network round-trip for lock acquisition
- **Self-tuning:** Keys that are expensive to compute (large δ) get earlier probabilistic recomputation
- **Stampede impossible:** At any given instant, at most a few instances will trigger early recomputation; most continue serving the cached value
- **Zero impact on cache hits:** The math ensures the early expiration window is negligible for keys with large remaining TTL

**Mathematical guarantee:** The probability of two instances simultaneously triggering early expiration decreases exponentially as TTL increases. In practice, with β=1.0 and 300s TTL, you'll see at most 1-2 early recomputations, vs 10,000 stampede queries with naive TTL.

---

### 3. Cache Penetration: The Null Key Attack

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache penetration** — Requests for keys that exist in neither the cache nor the database. Each one misses the cache and finds nothing in the database, so the cache never fills and the database is hit every time. *(Introduced in "Why This Matters".)*

**Null key attack** — "Null" means "nothing". An attacker sends requests for IDs that do not exist, on purpose, to bypass the cache and overload the database.

**Request lines like `GET /product/9999999999999`** — *HTTP* is the language web browsers and servers use. `GET` means "fetch", and `/product/9999999999999` is the *path* (address on the server). The server answers `404`, the code for "Not Found". Each line is a request for a non-existent product.

**Attack vs accident** — An *attacker* is someone who deliberately causes harm. The problem can also appear accidentally (for example a buggy app asking for deleted items).

**Negative caching** — Storing "this does not exist" as a cached answer. A repeat request for the same missing ID is then answered by the cache and never reaches the database.

**Python bits in this block** — `NEGATIVE_CACHE_TTL = 60` creates a named constant (a value that is not meant to change). `dict | None` is a type hint meaning "returns a dictionary or nothing". `None` is Python's "no value". `is not None` tests that a value exists. `b"__NULL__"` is a *byte string* (the `b` prefix); `__NULL__` is a made-up marker meaning "known not to exist" (a *sentinel value*). `json.loads` turns JSON text into a dictionary. `r.setex(key, ttl, value)` stores a value with an expiry.

**Why a short TTL for negative results** — The item may be created later; a short TTL (1 minute) ensures a newly created product becomes visible soon.

**Limitation: millions of unique random IDs** — Negative caching only helps if the same missing ID is repeated. An attacker using a new random ID every time never hits the stored "null" entries and merely fills the cache with junk.

**Bloom filter** — A compact data structure that answers "is this item in the set?" in a constant, very small amount of time. It uses a long row of on/off switches (bits) and several hash functions (see "Prerequisites"): to add an item you switch on the spots its hashes point to; to check an item you test those same spots. If any spot is off, the item is definitely *not* in the set. If all are on, it is *probably* in the set, because other items may have switched them on (a *false positive*). It never gives a *false negative*: an item that was added is never reported missing.
- *Analogy:* a bouncer with a rough list. "Not on the list" is always right; "on the list" is almost always right.
- *Example:* load all real product IDs. A request for ID 9999999999999 is rejected immediately, without touching Redis or the database.

**O(1)** — "Order one": the time needed does not grow when the data grows. Checking a Bloom filter takes the same tiny time whether it holds ten items or ten million.

**Guard** — A quick check placed in front of something expensive to protect it.

**Python class pieces** — `from pybloom_live import BloomFilter` loads a ready-made Bloom filter library. `class ProductCache:` defines a blueprint for objects; `def __init__(self):` runs when an object is created, and `self` means "this object". `BloomFilter(capacity=10_000_000, error_rate=0.001)` sizes it for 10 million items with a 0.1% false-positive rate (underscores in numbers are just for readability). `for ... in ...:` repeats for every item; `if str(product_id) not in self.bloom` tests membership; `return None` gives back "nothing". `metrics.increment(...)` adds one to a monitoring counter. `# ...` comments are notes ignored by the computer. `"""..."""` is a docstring (a description).

**Rebuild periodically / pre-populate** — Bloom filters cannot easily remove items, so the filter is refilled from the database now and then (for example nightly). Items created after the last build must be added by hand (`add_product`).

**Sizing formula** — $m = -n \ln p / (\ln 2)^2$ gives the number of bits $m$ for $n$ items at false-positive probability $p$. With n = 10,000,000 and p = 0.001, m ≈ 143.8 million *bits*. $k = (m/n)\ln 2 \approx 10$ is the number of hash functions.
- *Note:* the text says 143 MB. Dividing by 8 bits per byte, 143.8 million bits is about 18 MB, not 143 MB. The "fits comfortably in memory" conclusion is still right (and even more so).

**Distributed Bloom filter with RedisBloom** — *RedisBloom* is an add-on *module* (optional extension) for Redis that supplies Bloom filters shared by all applications. In the commands, `BF.RESERVE product:bloom 0.001 10000000` creates one with a 0.1% error rate for 10 million items; `BF.MADD` adds many items; `BF.EXISTS key item` returns 1 (probably there) or 0 (definitely not). The `...` is "and so on" and `# Returns 0` is a comment.

**"1 in 1000" false positive rate** — With p = 0.001, about one in a thousand non-existent IDs slips through to a database query, which the text calls acceptable.

</details>

Cache penetration occurs when requests deliberately (or accidentally) query keys that never exist in the cache AND never exist in the database. Every such request bypasses the cache and hits the database directly.

```
Attack Pattern:
  GET /product/9999999999999  → Cache miss → DB miss → 404
  GET /product/9999999999998  → Cache miss → DB miss → 404
  GET /product/9999999999997  → Cache miss → DB miss → 404
  (100,000 requests/second, all different non-existent IDs)
  
Result: 100,000 full DB queries/second for keys that don't exist
        Database overloaded, legitimate traffic fails
```

#### Solution 1: Negative Caching (Cache Null Results)

```python
NEGATIVE_CACHE_TTL = 60  # Short TTL for null results (1 minute)
POSITIVE_CACHE_TTL = 300  # Longer TTL for real results

def get_product(product_id: int) -> dict | None:
    key = f"product:{product_id}"
    
    cached = r.get(key)
    if cached is not None:
        if cached == b"__NULL__":
            return None  # Cached negative result
        return json.loads(cached)
    
    # Cache miss: query DB
    product = db.get_product(product_id)
    
    if product is None:
        # Cache the null result to prevent repeated DB queries
        r.setex(key, NEGATIVE_CACHE_TTL, "__NULL__")
        return None
    
    r.setex(key, POSITIVE_CACHE_TTL, json.dumps(product))
    return product
```

**Problem with negative caching:** If an attacker generates millions of unique random IDs, they never hit the negative cache (each ID is different). The cache fills with useless null entries.

#### Solution 2: Bloom Filter Guard

A Bloom filter at the cache layer provides O(1) existence checks with zero false negatives. If the Bloom filter says "key does not exist," we can skip the cache AND the database entirely.

```python
from pybloom_live import BloomFilter

class ProductCache:
    def __init__(self):
        self.bloom = BloomFilter(capacity=10_000_000, error_rate=0.001)
        self.redis = redis.Redis()
        self._load_bloom_from_db()
    
    def _load_bloom_from_db(self):
        """Pre-populate Bloom filter with all valid product IDs."""
        # Run at startup; rebuild periodically (e.g., nightly)
        for product_id in db.get_all_product_ids():
            self.bloom.add(str(product_id))
    
    def get_product(self, product_id: int) -> dict | None:
        # Step 1: Bloom filter check (O(1), in-process, ~0 µs)
        if str(product_id) not in self.bloom:
            # Guaranteed NOT in database (zero false negatives)
            metrics.increment("cache.bloom.reject")
            return None  # Skip cache AND database entirely
        
        # Step 2: Check Redis cache
        key = f"product:{product_id}"
        cached = self.redis.get(key)
        if cached:
            return json.loads(cached)
        
        # Step 3: DB query (now guaranteed to find the product, or it was deleted)
        product = db.get_product(product_id)
        if product:
            self.redis.setex(key, 300, json.dumps(product))
            return product
        
        # Product was deleted after Bloom filter was built
        # Add negative cache entry (small set, only recently-deleted products)
        self.redis.setex(key, 60, "__NULL__")
        return None
    
    def add_product(self, product: dict):
        """Called on product creation — add to Bloom filter."""
        self.bloom.add(str(product["id"]))
        # ... save to DB and cache
```

**Bloom filter sizing for 10 million products at 0.1% false positive rate:**
- $m = -n \ln p / (\ln 2)^2 = -10,000,000 \times \ln(0.001) / (0.693)^2 \approx 143 \text{ MB}$
- $k = (m/n) \ln 2 \approx 10$ hash functions
- 143 MB in process — fits comfortably in application memory
- False positive rate: 0.1% — 1 in 1000 non-existent IDs triggers a DB query (acceptable)

**Distributed Bloom filter in Redis (using RedisBloom module):**

```bash
# Create Bloom filter
BF.RESERVE product:bloom 0.001 10000000

# Add valid product IDs
BF.MADD product:bloom 1001 1002 1003 ...

# Check before cache lookup
BF.EXISTS product:bloom 9999999999999
# Returns 0 → skip cache and DB, return 404 immediately
```

---

### 4. Cache Avalanche: Mass TTL Expiry

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache avalanche** — Lots of cache items expire at about the same time, so a huge wave of requests lands on the database together. Different from a stampede, which is one popular item. *(Introduced in "Why This Matters".)*

**TTL (Time To Live) and expiry** — The countdown after which a cached item is deleted. If you give 10,000 items exactly "300 seconds" at the same moment, they all die at the same moment.

**Jitter** — A small amount of deliberate randomness. "TTL = 300s ± random(0, 60s)" means each item gets 300 seconds plus or minus up to 60, so expirations spread out. `±` means "plus or minus".
- *Analogy:* instead of every class in a school ending at 3:00 exactly, each class ends at a slightly different time so the hallway does not jam.

**QPS (queries per second) and overload** — The rate of database questions per second. *Overload* means more arrive than it can answer. "50,000 QPS → overload → cascade failure" means the database fails, then the services depending on it fail too (a *cascade*).

**Timeline math in the diagram** — "10,000 × (read concurrency) = ~50,000 DB queries" means each expired item can be asked for by several simultaneous readers (about five on average here), and `×` is multiplication. "Peak load reduced by 10x" means ten times lower at the worst moment.

**Go code constructs** — `const ( ... )` defines fixed values; `5 * time.Minute` is five minutes (`time.Duration` is Go's type for lengths of time). `func JitteredTTL(base time.Duration) time.Duration` takes a base time and returns a randomised one. `rand.Int63n(n)` returns a random whole number from 0 up to n-1; `int64(...)` converts a number to a 64-bit whole number; `if ttl < 30*time.Second { ... }` sets a *floor* (a minimum) so a TTL never gets absurdly short. `json.Marshal` turns an object into JSON text. `c.redis.SetEx(ctx, key, data, ttl).Err()` stores with expiry and returns any error. `interface{}` means "any type". `return err` passes an error back to the caller. *Note:* the snippet omits some imports (such as `json`) and is a simplified excerpt.

**Cache warming** — Filling a cache with the data you expect to need *before* real users arrive, so it does not start empty.

**Cache restart / flush (`FLUSHALL`)** — `FLUSHALL` is a Redis command that deletes every key in every database. After a restart or flush the cache is empty ("cold"), so everything misses and goes to the database at once.

**Staggered** — Spread out over time rather than all at once.

**Python warming code** — `class CacheWarmer:` is a blueprint; `def warm_products(self, product_ids: list[int], batch_size: int = 100)` takes a list of whole numbers and a *batch size* (how many to process per round; the `= 100` is a default). `range(0, len(product_ids), batch_size)` counts 0, 100, 200,...; `product_ids[i:i + batch_size]` takes a *slice* (that chunk of the list). `db.get_products_batch(batch)` fetches many rows in one query. `pipe = r.pipeline()` batches Redis commands (see "Pipeline" in section 2). `random.randint(-60, 60)` picks a random whole number in that range. `time.sleep(0.1)` pauses 100 ms. `print(...)` writes text to the screen.

**Rate limiting** — Deliberately capping how fast something happens. 100 products every 100 ms is about 1,000 per second, so the database is never swamped while warming.

**Readiness probe** — In systems that run many copies of a program (such as Kubernetes, a popular container manager), a *probe* is a periodic check the platform runs. A *readiness* probe reports "I am ready for traffic". The text's advice is to keep it failing until the cache is warm so no real traffic reaches a cold cache.

</details>

Cache avalanche occurs when a large number of cache keys expire simultaneously, causing a flood of DB queries that overwhelms the database.

```
Without Jitter:
  t=0:00  10,000 products cached with TTL = 300s (exactly)
  t=5:00  All 10,000 keys expire simultaneously
  t=5:00  10,000 × (read concurrency) = ~50,000 DB queries in 1 second
  t=5:01  Database: 50,000 QPS → overload → cascade failure

With TTL Jitter:
  t=0:00  10,000 products cached with TTL = 300s ± random(0, 60s)
  t=4:00  First keys expire: ~500 DB queries (steady trickle)
  t=4:30  More keys expire: ~1000 DB queries
  t=5:00  More keys expire: ~1000 DB queries
  t=5:30  Last keys expire: ~500 DB queries
  Result: Peak load reduced by 10x, database stable
```

#### TTL Jitter Implementation

```go
package cache

import (
    "context"
    "math/rand"
    "time"
)

const (
    BaseTTL    = 5 * time.Minute
    JitterRange = 60 * time.Second  // ±60s jitter
)

// JitteredTTL returns a TTL with uniform random jitter applied.
// Prevents thundering-herd on mass cache population events.
func JitteredTTL(base time.Duration) time.Duration {
    jitter := time.Duration(rand.Int63n(int64(JitterRange*2))) - JitterRange
    ttl := base + jitter
    if ttl < 30*time.Second {
        ttl = 30 * time.Second  // Minimum TTL floor
    }
    return ttl
}

func (c *ProductCache) Set(ctx context.Context, key string, value interface{}) error {
    data, err := json.Marshal(value)
    if err != nil {
        return err
    }
    return c.redis.SetEx(ctx, key, data, JitteredTTL(BaseTTL)).Err()
}
```

#### Staggered Cache Warming

The other avalanche scenario: cache restart after a full flush (Redis restart, deployment with `FLUSHALL`). The cache is empty, all requests hit the DB simultaneously.

```python
class CacheWarmer:
    """Warm cache from DB before serving traffic."""
    
    def warm_products(self, product_ids: list[int], batch_size: int = 100):
        """
        Warm cache in small batches with rate limiting.
        Prevents overwhelming the DB with all-at-once reads.
        """
        for i in range(0, len(product_ids), batch_size):
            batch = product_ids[i:i + batch_size]
            
            # Fetch batch from DB
            products = db.get_products_batch(batch)
            
            # Write to cache with jitter
            pipe = r.pipeline()
            for product in products:
                key = f"product:{product['id']}"
                ttl = 300 + random.randint(-60, 60)
                pipe.setex(key, ttl, json.dumps(product))
            pipe.execute()
            
            # Rate limit: 100ms between batches = 1000 products/second max
            time.sleep(0.1)
        
        print(f"Cache warmed: {len(product_ids)} products")
```

**Production pattern:** Use readiness probes that only return healthy *after* cache warm completes. Don't route production traffic to a cold cache.

---

### 5. Hot Key Problem: When One Key Becomes a Bottleneck

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hot key** — One cache key that receives a huge share of requests. In Redis Cluster each key lives on exactly one node, so one popular key can overload one node while the others idle. *(Introduced in "Learning Objectives".)*

**Bottleneck** — The one part of a system that limits the speed of the whole thing, like the narrowest point of a funnel.

**Disproportionate traffic and examples** — "Disproportionate" means unfairly large. Examples: celebrity profiles, a *hero product* (the main advertised item in a sale, such as a new iPhone), a *PS5 restock* (a game console going back on sale), Super Bowl live scores, and exchange rates when currencies swing wildly.

**Operations per second / saturate** — Redis can perform roughly 100,000 simple operations per second per node. To *saturate* is to fill capacity completely; past that point everything on that node gets slow. A *shard* in this sense is one node's slice of the data.

**Latency spike** — A sudden jump in response time.

**Normal vs hot key diagram** — `K1: 1,000 RPS` means key 1 receives 1,000 requests per second. `K_celebrity: 500,000 RPS` dwarfs everything. `ops/s` is operations per second and `→ SATURATED` marks the overload.

**L1 local cache (multi-tier)** — Keeping a copy of hot items in each application's own memory so most reads never reach Redis. *(Multi-tier explained in "Learning Objectives".)*

**Java constructs** — *Java* is a widely used programming language. `import ...;` loads libraries. `public class MultiTierProductCache { ... }` defines a blueprint (`public` = usable from anywhere). `private final Cache<Long, Product> l1Cache` is a field (stored variable) only visible inside the class (`private`) that is assigned once (`final`); `Cache<Long, Product>` means a cache from `Long` (large whole number) keys to `Product` values. `Caffeine.newBuilder().maximumSize(10_000).expireAfterWrite(10, SECONDS).recordStats().build()` is a *builder chain*: each call adds a setting (at most 10,000 entries, entries expire 10 seconds after being written, collect statistics) and `build()` creates the cache. `getIfPresent(id)` returns the stored value or `null` (nothing). `byte[]` is a list of raw bytes. `if (product != null) { ... }` runs when a value exists. `return` hands back a result. `l1Cache.put(id, product)` stores one. `metrics.increment("cache.l1.hit")` counts an event. `deserialize`/`serialize` convert between stored bytes and objects.
- *JVM heap:* the *JVM* (Java Virtual Machine) is the program that runs Java code; its *heap* is the memory region where objects live. "Pure JVM memory" means no network and no disk are involved.

**Promote** — Copying an item found in a slower tier into a faster tier so next time it is quicker.

**Traffic math** — 500,000 requests per second spread over 100 application instances is 5,000 RPS each, and each instance fetches the key from Redis only about once per 10-second TTL, so Redis receives about 100 ÷ 10 = 10 requests per second for it, instead of 500,000.

**Key salting (fan-out replication)** — Making many copies of a hot key under different names (`profile:7:shard:0` ... `shard:15`) so the copies land on different Redis nodes and each handles a fraction of the traffic. *Salting* means adding a small extra part to a name. *Fan-out* means spreading one thing out to many places. *Replication* means keeping copies.
- *Analogy:* instead of one popular book on one shelf, buy 16 copies and put them in 16 rooms.
- *Trade-off:* every write must update or delete all 16 copies.

**Python bits** — `import hashlib` (unused here) loads hashing tools. `HOT_KEY_SHARDS = 16` is a constant. `random.randint(0, 15)` chooses a random number. `-> str` says the function returns text. `pipe.delete(key)` queues a deletion. `pipe.execute()` sends the queued batch. *Update the DB first, then invalidate all copies* is the same safe write order as in section 1.

**Result math** — 500,000 RPS ÷ 16 copies ≈ 31,250 RPS per copy, comfortably below a node's roughly 100,000 operations/second limit.

**Hot key detection and automatic promotion** — Software measures per-key request rates and, when a key's rate crosses a threshold, automatically starts keeping it in local memory.

**Adaptive cache code** — `defaultdict(int)` is a dictionary that starts any missing key at 0. `self.request_counts[key] += 1` adds one each time the key is requested. `entry['expires_at'] > time.time()` checks whether the local copy is still fresh. `HOT_KEY_THRESHOLD = 5000` is a limit in RPS; `DETECTION_WINDOW = 1` is a one-second measuring window. `json.loads(cached) if cached else None` means "convert if something was found, otherwise nothing". `any` (as a type) is a loose way to say "anything".
- *Note:* in this simplified code the counters are never reset each second, so the "rate" would grow forever; a real implementation resets or slides the window. Also `defaultdict` must be imported.

</details>

At scale, certain keys receive disproportionate traffic:
- Celebrity profiles on social networks
- Hero products during a sale (iPhone launch, PS5 restock)
- Real-time scores for the Super Bowl
- Exchange rates during currency volatility

A single Redis node handles ~100,000 operations/second. A single hot key can receive 500,000+ reads/second during peak events, saturating the node and causing latency spikes for all other keys on that shard.

```
Normal Distribution:        Hot Key Distribution:
  K1: 1,000 RPS               K_celebrity: 500,000 RPS
  K2: 800 RPS                 K1: 2,000 RPS
  K3: 1,200 RPS               K2: 1,500 RPS
  ...                         ...
  
Redis Node: 100,000 ops/s   Redis Node: 600,000 ops/s → SATURATED
```

#### Solution 1: Local L1 Cache (Multi-Tier Caching)

```java
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.Cache;

public class MultiTierProductCache {
    // L1: In-process Caffeine cache (JVM heap, 0 network hops)
    private final Cache<Long, Product> l1Cache = Caffeine.newBuilder()
        .maximumSize(10_000)           // 10K entries max
        .expireAfterWrite(10, SECONDS) // Short TTL (hot data only)
        .recordStats()
        .build();
    
    // L2: Redis distributed cache (shared across instances)
    private final RedisClient l2Cache;
    
    public Product getProduct(long productId) {
        // L1 lookup (0 µs — pure JVM memory)
        Product product = l1Cache.getIfPresent(productId);
        if (product != null) {
            metrics.increment("cache.l1.hit");
            return product;
        }
        
        // L2 lookup (~200 µs — one Redis network hop)
        String key = "product:" + productId;
        byte[] cached = l2Cache.get(key);
        if (cached != null) {
            product = deserialize(cached);
            l1Cache.put(productId, product);  // Promote to L1
            metrics.increment("cache.l2.hit");
            return product;
        }
        
        // DB lookup (~10-50 ms)
        product = db.getProduct(productId);
        if (product != null) {
            l2Cache.setex(key, 300, serialize(product));
            l1Cache.put(productId, product);
            metrics.increment("cache.db.hit");
        }
        return product;
    }
}
```

**Traffic math with L1 cache:**
- Celebrity key: 500,000 RPS
- With L1 cache at 100 application instances: each instance handles 5,000 RPS locally
- Redis sees: 100 instances × (1 cache miss per 10s TTL) = 10 requests/second to Redis
- Redis load for the hot key: 10 RPS (down from 500,000 RPS)

#### Solution 2: Key Salting (Fan-Out Replication)

For even higher-cardinality traffic, replicate the hot key across N "shards":

```python
import hashlib

HOT_KEY_SHARDS = 16  # Replicate across 16 logical keys

def get_hot_key(base_key: str) -> str:
    """
    Fan out reads across N shards to distribute Redis load.
    All shards hold the same value; writes update all shards.
    """
    shard_index = random.randint(0, HOT_KEY_SHARDS - 1)
    return f"{base_key}:shard:{shard_index}"

def get_celebrity_profile(user_id: int) -> dict:
    # Read from random shard → distributed across 16 Redis slots
    shard_key = get_hot_key(f"profile:{user_id}")
    cached = r.get(shard_key)
    if cached:
        return json.loads(cached)
    
    profile = db.get_user(user_id)
    
    # On cache miss: populate ALL shards
    pipe = r.pipeline()
    for i in range(HOT_KEY_SHARDS):
        key = f"profile:{user_id}:shard:{i}"
        pipe.setex(key, 60, json.dumps(profile))
    pipe.execute()
    
    return profile

def update_celebrity_profile(user_id: int, profile: dict):
    # Update DB first
    db.update_user(user_id, profile)
    
    # Invalidate ALL shards
    pipe = r.pipeline()
    for i in range(HOT_KEY_SHARDS):
        key = f"profile:{user_id}:shard:{i}"
        pipe.delete(key)
    pipe.execute()
```

**Result:** 500,000 RPS hot key distributed across 16 shards = ~31,250 RPS per key, well within Redis single-node capacity.

#### Solution 3: Hot Key Detection + Automatic Promotion

```python
class AdaptiveCache:
    """Automatically detects hot keys and promotes them to local cache."""
    
    HOT_KEY_THRESHOLD = 5000  # RPS
    DETECTION_WINDOW = 1       # Second
    
    def __init__(self):
        self.request_counts = defaultdict(int)
        self.local_hot_cache = {}
        self.redis = redis.Redis()
    
    def get(self, key: str) -> any:
        # Track request rate for this key
        self.request_counts[key] += 1
        
        # Check if key is promoted to local hot cache
        if key in self.local_hot_cache:
            entry = self.local_hot_cache[key]
            if entry['expires_at'] > time.time():
                return entry['value']
        
        # Standard Redis lookup
        cached = self.redis.get(key)
        
        # Check if this key should be promoted to local cache
        rps = self.request_counts[key] / self.DETECTION_WINDOW
        if rps > self.HOT_KEY_THRESHOLD:
            self.local_hot_cache[key] = {
                'value': json.loads(cached) if cached else None,
                'expires_at': time.time() + 5  # 5s local TTL
            }
        
        return json.loads(cached) if cached else None
```

---

### 6. Redis Internal Data Structures

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Data structure** — A way of organising data in memory so that certain operations are quick: a list, a table, a sorted collection, a tree. Different structures trade memory for speed in different ways.
- *Analogy:* a shopping list (simple list), a phone book (sorted), a coat-check with numbered tickets (table).

**Capacity planning** — Working out in advance how much memory and how many machines you will need, so you do not run out. *Diagnosing memory issues* means finding out why memory is unexpectedly full.

**Encoding (in Redis)** — Redis stores one logical type (string, list, hash...) in several possible internal layouts. Small collections use a compact layout; big ones switch to a faster but bulkier layout. You can ask Redis which one is in use.

**Byte, allocation, inline** — A *byte* is one small unit of storage. An *allocation* is a request to the operating system or memory manager for a block of memory; each allocation has bookkeeping overhead. *Inline* means stored directly in the same place, with no extra pointer to follow.

**Pointer** — A stored memory address that says where another piece of data lives, like a page reference "see page 40". Following pointers costs time and each pointer costs 8 bytes.

**String encodings: INT, EMBSTR, RAW** — Redis "strings" are really any bytes. `INT`: if the value is a whole number, Redis stores it as a number right inside its bookkeeping record (small and quick). `EMBSTR` (embedded string): short text (44 bytes or fewer) is stored in one single memory block together with its record. `RAW`: longer text needs two blocks, one for the record and one for the text. The table's byte counts (16, 48, 64+) are approximate.
- *Note:* the table says integers up to 10,000 are "inline". Redis in fact shares pre-built objects for 0–9,999, and any integer that fits in 64 bits can use the `int` encoding. The main message (numbers are cheap, long text is costly) still holds.

**redis-cli and its commands** — *redis-cli* is Redis's command-line tool (you type commands, it prints replies). `redis-cli>` is its prompt. `SET key1 12345` stores a value; `OBJECT ENCODING key1` shows which internal layout is used (`"int"`, `"embstr"` or `"raw"`). Lines starting with `#` are comments.

**Counter / ID / JSON blob** — *Counters* are numbers that go up and down (page views). *IDs* are identifying numbers. A *JSON blob* is a bulky chunk of JSON text stored as one value.

**Linked list and doubly-linked list** — A *linked list* chains items by pointers: each item says where the next one is. *Doubly* linked means each item also points back. Easy to insert at the ends, but each item wastes pointer space.

**Quicklist** — Redis's list layout: a doubly-linked list whose items are not single elements but small compact blocks (listpacks) each holding many elements. It gets cheap insertion at both ends and far fewer pointers.

**Listpack (formerly ziplist)** — A compact block of memory where elements are written one after another with no pointers between them ("contiguous memory"). Very small, but changing the middle means rewriting the block, so it is only used for small collections. `zlbytes`, `zltail`, `zllen` and `0xFF` in the diagram are header fields (total size, offset of last entry, entry count) and an end marker; the picture borrows ziplist names, and a real listpack header differs slightly. `<→` in the diagram means "links in both directions".

**Configuration thresholds** — *Config* settings tune a program. `list-max-listpack-size 128` means each listpack node holds at most 128 entries (positive numbers count entries; negative numbers mean a byte size). `list-max-ziplist-size` is the older name of the same setting.

**Hash (Redis type)** — A *Redis hash* stores many named fields under one key, like a small record: `user:7` with fields `name`, `age`, `city`. `HSET myhash field1 val1 field2 val2` writes fields. *(Not to be confused with a hash function.)*

**Hashtable encoding** — The larger layout: a hash table (see "Prerequisites") giving constant-time lookups but using several times more memory per field.

**Encoding promotion for hashes** — While a hash has at most 128 fields *and* each value is at most 64 bytes, Redis uses listpack. Cross either limit and it converts to hashtable. `hash-max-listpack-entries` and `hash-max-listpack-value` are the two settings. The conversion is abrupt: the text's illustration says 100 fields ≈ 2 KB versus 129 fields ≈ 10 KB (illustrative numbers, not exact).
- *Why it matters:* millions of small hashes (user sessions) can cost up to 5 times more memory if they cross the limits.

**Sorted set (zset)** — A Redis collection of unique *members*, each with a numeric *score*, always kept ordered by score. Used for leaderboards and "top N" lists. It uses a listpack while small (`zset-max-listpack-entries 128`, `zset-max-listpack-value 64`) and a skiplist + hashtable when large.

**Skip list** — A sorted linked list with extra "express lane" links at several levels so that searching skips ahead. To find 25, start on the top level, jump forward while the next stop is not past 25, then drop a level and repeat. Each node is randomly given a number of levels (here up to 32; each extra level has probability 0.25, written `p=0.25`). Search time is $O(\log n)$, meaning it grows only slowly as the list grows: doubling the data adds one more step, not twice the steps.
- *Analogy:* a subway with local and express lines.
- *HEAD/TAIL:* special start and end nodes.

**Range query** — "Give me everything with a score between 100 and 200." The sorted order makes this a sequential walk.

**Hash table for O(1) lookup by member** — Beside the skip list, Redis keeps a hashtable so that "what is this member's score?" is answered in constant time ($O(1)$). The two structures share the same string objects through pointers to avoid duplicates.

**Why skip lists over balanced trees?** — A *balanced tree* (AVL, Red-Black) is another sorted structure that keeps itself level by performing *rotations* (local rearrangements). The text lists reasons skip lists are preferred: no rotations, simple code, easy range scans. It also says skip lists support "lock-free" concurrent updates using *CAS* (compare-and-swap, see section 1). *Note:* that is true of skip lists in general but not of Redis itself, which runs commands on a single thread, so it does not need lock-free tricks; its reason is simplicity.

**Set (Redis type) and intset** — A *Redis set* is an unordered collection of unique items. When every member is an integer and there are at most 512 members, Redis uses an *intset*: a sorted array of integers. Finding a member uses *binary search* (repeatedly halving the range, like guessing a number by "higher/lower"), which costs $O(\log n)$. It uses about a tenth of the memory of a hashtable. Small string sets use listpack; bigger ones use hashtable.

**redis.conf and its keys** — *redis.conf* is Redis's settings file. The block lists the thresholds above plus `maxmemory 50gb` (the most RAM Redis may use for data) and `maxmemory-policy allkeys-lfu` (what to do when full).

**Eviction policies** — `noeviction` returns an error (OOM, "out of memory") when full; `allkeys-lru` evicts the least recently used key among all keys; `allkeys-lfu` the least frequently used; `volatile-lru`/`volatile-lfu` do so only among keys that have a TTL; `volatile-ttl` evicts the keys closest to expiring; `allkeys-random` picks at random. *"volatile"* here means "has an expiry".

**LRU vs LFU in detail** — *LRU* looks only at when a key was last used, so a very popular key that was quiet today can be evicted. *LFU* counts uses, so persistently popular keys survive. (Redis's LRU is an approximation based on sampling a few keys.)

**Morris counter / probabilistic counter** — A way to count large numbers in very few bits by incrementing only *sometimes*, with a chance that shrinks as the count grows. Redis keeps an 8-bit counter (0–255) per key. The text's formula `1 / (current_value * lfu_log_factor + 1)` is that chance; with `lfu_log_factor` = 10 the counter saturates (reaches its maximum) at about a million accesses. *Decay* means the counter is lowered as time passes without use (controlled by `lfu_decay_time`, in minutes). *Note:* decay is applied based on elapsed minutes, not after every access as the text phrases it, and the real formula subtracts a small starting value from the counter first.

</details>

Understanding Redis internals is critical for capacity planning and diagnosing memory issues in production.

#### String Encoding Internals

Redis stores strings in three encodings depending on the value:

```
Value                       Encoding           Memory
─────────────────────────────────────────────────────
Integer ≤ 10000             INT (stored inline) 16 bytes
Short string (≤ 44 bytes)   EMBSTR (single alloc) 48 bytes  
Long string (> 44 bytes)    RAW (two allocations) 64+ bytes
```

```bash
redis-cli> SET key1 12345
redis-cli> OBJECT ENCODING key1
"int"

redis-cli> SET key2 "hello"
redis-cli> OBJECT ENCODING key2
"embstr"

redis-cli> SET key3 "this is a longer string that exceeds 44 chars"
redis-cli> OBJECT ENCODING key3
"raw"
```

**Practical implication:** Storing millions of integer-valued keys (counters, IDs) is extremely memory-efficient. Storing long JSON strings as values uses raw encoding and substantially more memory per key.

#### List Encoding: quicklist

Redis Lists use **quicklist** — a doubly-linked list of **listpack** (formerly ziplist) nodes:

```
quicklist:
  [listpack: A B C D E] <→ [listpack: F G H I J] <→ [listpack: K L M]
  
Each listpack: contiguous memory block, entries stored back-to-back
  ┌────┬────┬────┬────────────────────────────────────┐
  │ zlbytes │ zltail │ zllen │ entry1 │ entry2 │ 0xFF │
  └────┴────┴────┴────────────────────────────────────┘
```

**Configuration thresholds:**
```
list-max-listpack-size: 128    # Max entries per listpack node
list-max-ziplist-size: 128     # (legacy config name, same thing)
```

When a list exceeds `list-max-listpack-size` entries per node, a new listpack node is created. Lists with few entries use compact listpack encoding. Large lists use linked quicklist nodes.

#### Hash Encoding: listpack → hashtable

```
Hash encoding promotion:
  ≤ 128 fields AND all field values ≤ 64 bytes → listpack (compact)
  Either threshold exceeded → hashtable (sparse, higher memory)

Configured by:
  hash-max-listpack-entries 128
  hash-max-listpack-value   64
```

**Why this matters:** A hash with 100 fields uses ~2 KB in listpack encoding. The same hash with 129 fields uses ~10 KB in hashtable encoding. The jump is abrupt. If you're storing millions of small hashes (user sessions, metadata objects), staying under the thresholds can save 5x memory.

```bash
redis-cli> HSET myhash field1 val1 field2 val2
redis-cli> OBJECT ENCODING myhash
"listpack"  # compact

# Add 129th field...
redis-cli> OBJECT ENCODING myhash
"hashtable"  # promoted, more memory
```

#### Sorted Set Encoding: listpack → skiplist

```
Sorted Set encoding promotion:
  ≤ 128 members AND all members ≤ 64 bytes → listpack
  Either threshold exceeded → skiplist + hashtable

Configured by:
  zset-max-listpack-entries 128
  zset-max-listpack-value   64
```

**The Redis skip list:** When promoted to skiplist encoding, Redis uses a probabilistic skip list for $O(\log n)$ range queries, combined with a hash table for $O(1)$ score lookups by member name.

```
Skip List Structure (simplified):
Level 3: HEAD ────────────────────────────────── 42 ───── TAIL
Level 2: HEAD ─────── 10 ──────── 25 ─────────── 42 ───── TAIL
Level 1: HEAD ── 4 ── 10 ── 17 ── 25 ── 31 ──── 42 ───── TAIL
Level 0: HEAD ─ 2 ─ 4 ─ 7 ─ 10 ─ 14 ─ 17 ─ 21 ─ 25 ─ 28 ─ 31 ─ 38 ─ 42 ─ TAIL

Each node stores: score, member string, forward pointers per level
Each node randomly assigned 1-32 levels (p=0.25 per additional level)
```

**Why skip lists over balanced trees?**
- Skip lists support lock-free concurrent operations via CAS on forward pointers
- No rotations required (unlike AVL/Red-Black trees)
- Range scans are sequential memory traversal at the lowest level
- Simpler implementation, fewer bugs

Redis Sorted Sets store member → score in a hashtable (O(1) by member) and maintain the skip list for O(log n) by-score range queries. Both structures share the same underlying string objects via pointers (no duplication).

#### Set Encoding: listpack → intset → hashtable

```
Set encoding:
  All members are integers AND ≤ 512 members → intset (sorted integer array)
  Members are strings AND ≤ 128 members → listpack
  Either threshold exceeded → hashtable

set-max-intset-entries  512
set-max-listpack-entries 128
```

**Intset** is a sorted integer array. Membership tests use binary search: $O(\log n)$. This is 10x more memory-efficient than hashtable for integer-only sets.

#### Memory Optimization Configuration

```redis.conf
# Encoding thresholds (tune for your data shapes)
hash-max-listpack-entries 128
hash-max-listpack-value   64
zset-max-listpack-entries 128
zset-max-listpack-value   64
list-max-listpack-size    128
set-max-intset-entries    512

# Memory management
maxmemory 50gb
maxmemory-policy allkeys-lfu   # Evict least-frequently-used keys globally

# Available policies:
# noeviction     → return OOM error (production default for databases)
# allkeys-lru    → evict any key LRU (good for general caching)
# allkeys-lfu    → evict any key LFU (better for skewed distributions)
# volatile-lru   → evict only keys with TTL set, LRU order
# volatile-lfu   → evict only keys with TTL set, LFU order
# volatile-ttl   → evict shortest-TTL keys first
# allkeys-random → random eviction (rarely useful)
```

**LRU vs LFU at scale:**
- **LRU (Least Recently Used):** Evicts the key that hasn't been accessed in the longest time. Problem: a key accessed 1 million times yesterday but not today gets evicted the same as a key accessed once yesterday.
- **LFU (Least Frequently Used):** Evicts the key accessed fewest times. Better for skewed distributions (hot keys stay; cold keys evict). Redis LFU uses a probabilistic counter that decays over time.

**Redis LFU implementation detail:** Redis uses a Morris counter (logarithmic counting) with decay. Each key has an 8-bit frequency counter. Increment probability: `1 / (current_value * lfu_log_factor + 1)`. At lfu_log_factor=10, the counter saturates at ~1 million accesses. After each access, the counter decays by `(current_time - last_decrement_time) / lfu_decay_time`.

---

### 7. Memcached vs Redis: Architectural Deep Dive

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall design: which parts exist and how they fit together. "Architectural choices" are design decisions at that level.

**Memcached and Redis** — Two in-memory key-value caches. *Redis* offers richer data types and features; *Memcached* is simpler and uses all CPU cores. *(Explained in the title block.)*

**Thread / single-threaded / multi-threaded** — A *thread* is one line of work inside a program. A *single-threaded* program does one thing at a time; a *multi-threaded* one runs several in parallel on different CPU cores. A *core* is one worker inside a CPU chip; a 32-core machine has 32 workers.
- *Analogy:* one chef versus a kitchen with 32 chefs.
- *Why it matters:* Redis runs commands on one core; Memcached can use all of them.

**Execution model** — How a program organises its work (one thread, many threads). The first row of the table.

**Data structures: string, hash, list, set, zset, stream, HLL** — The value types Redis supports. A *string* is any bytes; a *hash* is named fields; a *list* is an ordered sequence; a *set* is unique unordered items; a *zset* (sorted set) is items with scores; a *stream* is an append-only message log; *HLL* (HyperLogLog) is a probabilistic structure that estimates how many different items you have seen in only 12 KB. Memcached stores strings only.

**Persistence: RDB and AOF** — *Persistence* means data survives a restart. *RDB* writes a full *snapshot* (photograph) of memory to disk now and then. *AOF* (Append-Only File) logs every write command so they can be replayed after a restart. Memcached has no persistence: a restart empties it.

**Replication** — Keeping copies of data on other machines. Redis has it built in through *Sentinel* and *Cluster* (explained in "10. Redis Deployment Topologies"). Memcached relies on an outside tool, *mcrouter* (a proxy made at Facebook that routes and replicates Memcached traffic).

**Pub/Sub** — "Publish/Subscribe": programs *subscribe* to a named channel and receive each message that anyone *publishes* to it, like a radio broadcast.

**Lua scripting** — Redis can run small programs written in *Lua* (a tiny scripting language) inside the server, and each script runs as one uninterrupted step.

**Memory allocator** — The component that hands out chunks of memory to a program. Redis uses *jemalloc*; Memcached uses its own *slab allocator*.

**Max value size** — The biggest single value allowed: 512 MB for Redis, 1 MB (by default) for Memcached.

**Clustering / horizontal scaling / client-side sharding** — *Horizontal scaling* means adding more machines rather than a bigger one. *Client-side sharding* means the application (the client) decides which Memcached machine holds each key, because the machines do not coordinate. Redis Cluster does that through hash slots (see section 8).

**CPU utilization: "1 core (I/O bound)" vs "N cores (compute)"** — *I/O bound* means mostly waiting for the network rather than computing; *compute bound* means limited by processor work. Redis commands on a single core are usually fast enough because they wait for the network.

**Slab allocator** — Memcached cuts its memory into large *pages* of 1 MB, assigns each page to a *slab class* (a size category), and splits it into equal *chunks* of that class's size. A value is placed in the smallest chunk that fits.
- *Analogy:* a parking garage with separate floors for motorbikes, cars and lorries: you never get awkward gaps, but one floor can be full while another is empty.
- *Example:* class 1 has 96-byte chunks (88 bytes of data + 8 bytes of header); one 1 MB page holds 10,922 of them (1,048,576 ÷ 96). Class N has one 1 MB chunk, the biggest allowed value.

**Fragmentation** — Wasted memory made of unusable gaps between used pieces. A slab allocator wastes the unused tail of each chunk; a general allocator wastes gaps.

**Slab imbalance** — If your values suddenly change size, one slab class fills up and evicts while others sit empty, and memory cannot easily move between them. `slab_reassign` is Memcached's feature that moves pages between classes (modern versions also have an automatic mover, so the "restart" remedy is often not needed any more).

**memcached-tool / port 11211 / STAT** — *memcached-tool* is a script that prints Memcached statistics. `localhost:11211` means "this computer, port 11211" (11211 is Memcached's standard port, a numbered door that a network program listens on). `STAT` lines are statistics; `evicted` counts items thrown out.

**jemalloc / arenas / size-class binning** — *jemalloc* is a general-purpose memory allocator with per-thread *arenas* (private memory pools to avoid contention) and *size classes* (rounding requests up to standard sizes, grouped into "bins"). More flexible than slabs, but fragmentation can build up.

**`INFO memory`, RSS, `mem_fragmentation_ratio`** — `redis-cli INFO memory` prints memory statistics. *RSS* (Resident Set Size) is the physical RAM the operating system has given Redis; `used_memory` is what Redis believes it stores. The ratio RSS ÷ used_memory above 1.5 means a lot of waste; below 1.0 means parts of Redis were moved to disk (*swapping*), which is a catastrophe for speed.

**Defragmentation commands** — `CONFIG SET activedefrag yes` turns on background compaction (available since Redis 4.0). `active-defrag-ignore-bytes 100mb` means "do nothing until at least 100 MB are wasted"; `active-defrag-threshold-lower 10` means "start when waste is at least 10%".

**Choosing Memcached: reasons** — Multi-core usage; simple GET/SET throughput; predictable memory (slabs), useful where a *container memory limit* (a strict RAM cap given to a program running in a *container*, an isolated packaged environment) is enforced; and large objects up to 1 MB. *Serialization* means converting objects to bytes, which can use lots of CPU.

**Redis I/O threads** — Extra threads that handle reading and writing network data while command execution stays on one thread. The text says Redis 7.0 introduced them. *Note:* I/O threads arrived in Redis 6.0; 7.0 improved things further.

</details>

Chapter 14 noted the surface-level differences. Here we examine the architectural choices and their production failure modes.

```
Feature                    Redis                  Memcached
──────────────────────────────────────────────────────────────────
Execution model            Single-threaded        Multi-threaded
Data structures            Rich (string, hash,    Strings only
                           list, set, zset,
                           stream, HLL, etc.)
Persistence                RDB + AOF              None
Replication                Built-in (Sentinel,    External (mcrouter)
                           Cluster)
Pub/Sub                    Yes                    No
Lua scripting              Yes                    No
Memory allocator           jemalloc               Slab allocator
Max value size             512 MB                 1 MB
Clustering                 Native Redis Cluster   Consistent hashing
                                                  at client layer
Horizontal scaling         Cluster mode           Client-side sharding
                           (hash slots)
Memory efficiency          Varies by encoding     Predictable (slabs)
CPU utilization            1 core (I/O bound)     N cores (compute)
Typical use case           Cache + data store     Pure cache, high-
                           + pub/sub + queues     concurrency, simple
──────────────────────────────────────────────────────────────────
```

#### Memcached Slab Allocator

Memcached pre-allocates memory in fixed-size "slabs" to avoid heap fragmentation:

```
Slab Classes:
  Class 1: 96 bytes    (for values 0-88 bytes + 8 byte header)
  Class 2: 120 bytes   (for values 89-112 bytes)
  Class 3: 152 bytes
  ...
  Class N: 1 MB        (max value size)

Each class has a fixed number of "pages" (1 MB each), divided into "chunks"

         Slab Page (1 MB)
  ┌─────┬─────┬─────┬─────┬─────┬─────┐
  │ 96B │ 96B │ 96B │ 96B │ ... │ 96B │ ← 10,922 chunks of 96B each
  └─────┴─────┴─────┴─────┴─────┴─────┘
```

**Slab imbalance failure mode:** If your workload shifts (e.g., suddenly storing large values instead of small), the "wrong" slab classes are full while others are empty. Memcached cannot reclaim memory from overfull classes for underfull classes without `slab_reassign` or restart.

```bash
# Monitor slab utilization
memcached-tool localhost:11211 stats
# Look for: STAT slab_reassign_running, evicted counts per class
```

**Redis jemalloc:** Redis uses jemalloc, a general-purpose allocator with thread-local arenas and size-class binning. More flexible than slab allocation but can develop fragmentation over time. Monitor with:

```bash
redis-cli INFO memory
# mem_fragmentation_ratio: ratio of RSS to used_memory
# > 1.5 indicates significant fragmentation
# < 1.0 indicates memory swapping (catastrophic)

# Force memory defragmentation (Redis 4.0+)
CONFIG SET activedefrag yes
CONFIG SET active-defrag-ignore-bytes 100mb
CONFIG SET active-defrag-threshold-lower 10
```

#### When to Choose Memcached Over Redis

Despite Redis's richer feature set, Memcached remains relevant in specific scenarios:

1. **Multi-threaded CPU utilization:** Redis is single-threaded for command processing. On a 32-core machine, Redis uses one core effectively. Memcached uses all 32 cores. For CPU-bound workloads (complex serialization), Memcached scales linearly with CPU count.

2. **Simple string-only cache with maximum throughput:** Memcached's threading model achieves higher raw throughput for simple GET/SET workloads on multi-core hardware.

3. **Memory predictability:** Slab allocation prevents memory fragmentation. In environments where memory budgeting must be exact (container memory limits), Memcached is more predictable.

4. **Large object caching:** If you're caching serialized objects up to 1 MB and don't need TTL granularity or pub/sub, Memcached's simpler model is adequate.

**Modern reality:** Redis 7.0+ introduced I/O threads that handle network read/write on multiple threads, with command execution remaining single-threaded. This narrows the threading gap significantly. Most new projects choose Redis for its richer feature set.

---

### 8. Distributed Cache Sharding: Consistent Hashing in Practice

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sharding** — Splitting data across several machines so each holds and serves only a part. *(Introduced in "Prerequisites".)*

**Consistent hashing** — A method that decides which machine owns which key such that adding or removing a machine moves only a small part of the keys. *(Explained in "Prerequisites".)* This section shows both Redis's fixed-slot variant and a ring in code.

**Hash slot (Redis Cluster)** — Redis Cluster divides all possible keys into 16,384 numbered slots. Each key's slot is `CRC16(key) % 16384`, and each node owns a range of slots.
- *CRC16* is a hash function (see "Prerequisites") that produces a 16-bit number (0–65,535) from the key.
- `%` is *modulo*: the remainder after division. 7832 % 16384 = 7832 because 7832 is smaller than 16384; 20000 % 16384 = 3616.
- *Example:* three nodes own 0–5460, 5461–10922 and 10923–16383, about 33.3% each. Key `product:42` hashes to slot 7832, which belongs to Node B, so every client sends it there. (The CRC16 values in the text are illustrative.)
- `–` and "Slots 0–5460" are just ranges.

**Hash tag** — If a key contains `{something}`, only the part inside the first braces is hashed. All keys sharing the tag land in the same slot (and therefore on the same node).
- *Example:* `{user:17}:product:42` and `{user:17}:session:abc` both hash `user:17`.

**Multi-key operation, `MGET`, pipeline, `MULTI/EXEC`, CROSSSLOT** — `MGET k1 k2` reads many keys in one command. A *pipeline* batches commands (see section 2). `MULTI ... EXEC` wraps commands into one all-or-nothing *transaction*. Redis Cluster refuses single commands or transactions that mention keys from different slots, replying `CROSSSLOT`. *Note:* plain pipelines of single-key commands can span nodes in most cluster-aware client libraries, which split them behind the scenes, so the text is stricter than needed for pipelines but correct for `MGET`, transactions and Lua scripts.

**Python lines** — `r.pipeline()` starts a batch; `pipe.get(key)` queues a read; `pipe.execute()` sends all of them. `product_key = "{user:17}:product:42"` assigns a text value to a variable.

**Slot migration, reshard, ASK/MOVED** — Adding a node means moving some slots to it (*resharding*). Data in moving slots is copied key by key. Clients that ask the wrong node get a redirect: `MOVED` (permanent: "that slot now lives elsewhere") or `ASK` (temporary, during migration). Cluster-aware clients follow redirects automatically.

**Shell commands** — `redis-cli --cluster add-node new-node:6379 existing-node:6379` adds a machine to the cluster; `new-node:6379` is `machine-name:port` (6379 is Redis's standard port). `redis-cli --cluster reshard existing-node:6379` starts slot movement; `\` at the end of a line means "the command continues on the next line"; `--cluster-from all` takes slots from every current node; `--cluster-to <new-node-id>` names the receiving node's ID; `--cluster-slots 1365` is how many slots to move. *Note:* 1,365 slots is about 8.3% of 16,384, whereas a fourth node in a cluster of four should take about 25% (about 4,096 slots); the number in the example is smaller than the comment suggests.

**Twemproxy / mcrouter pattern** — Memcached cannot coordinate machines by itself, so a *proxy* (a middleman program such as Twemproxy or mcrouter) or the client library chooses the machine. *Twemproxy* is a proxy from Twitter.

**Consistent hash ring code** — This Python class implements the circle:
- `class ConsistentHashRing:` is a blueprint; `__init__` sets up empty `ring` (dictionary from position to machine), `sorted_keys` (sorted list of positions) and `virtual_nodes` (how many copies per machine, 150).
- `nodes: list[str]` is a list of machine names.
- `f"{node}:vnode:{i}"` builds names like `cache1:11211:vnode:7`. `self._hash(...)` converts a name to a position; a leading underscore means "internal helper".
- `bisect.insort(list, x)` inserts into a sorted list while keeping it sorted. `bisect.bisect(list, x)` finds where `x` would go (binary search, see "Set Encoding" in section 6).
- `get_node` hashes the key, finds the first position at or after it, and wraps to the start (`idx = 0`) when it falls off the end, like a circle.
- `hashlib.md5(key.encode()).hexdigest()` computes the MD5 hash (another hash function) of the text as hexadecimal digits; `int(..., 16)` turns it into a big number. `raise Exception(...)` signals an error. `del` removes an entry. `range(n)` counts 0..n-1.
- *Why virtual nodes:* 150 positions per machine spread load more evenly than one.

</details>

Chapter 24 covered consistent hashing theory. Here we apply it specifically to Redis cache sharding.

#### Redis Cluster: Hash Slots

Redis Cluster uses a predefined 16,384 hash slot space. Each key maps to a slot via `CRC16(key) % 16384`. Slots are distributed across nodes.

```
3-node Redis Cluster:
  Node A: Slots 0–5460     (33.3% of slots)
  Node B: Slots 5461–10922 (33.3% of slots)  
  Node C: Slots 10923–16383 (33.3% of slots)

Key "product:42":
  CRC16("product:42") = 7832
  7832 % 16384 = 7832
  7832 falls in Node B's range → Route to Node B
```

**Hash tags for multi-key operations:** Redis Cluster requires all keys in a pipeline or MULTI/EXEC transaction to be on the same slot. Use hash tags to force co-location:

```python
# Without hash tags: keys may land on different nodes
# MGET product:42 user:17 session:abc → Error: CROSSSLOT

# With hash tags: all keys with same {tag} land on same slot
# CRC16 is computed only on the part inside the first {}: {user:17}
product_key = "{user:17}:product:42"   # Slot = CRC16("user:17") % 16384
session_key = "{user:17}:session:abc"  # Same slot

# Now safe for pipeline/transaction
pipe = r.pipeline()
pipe.get(product_key)
pipe.get(session_key)
pipe.execute()
```

**Adding a node to Redis Cluster:** Redis Cluster uses slot migration (not full resharding). Only the slots being moved to the new node experience a brief redirect overhead. Clients automatically follow ASK/MOVED redirections.

```bash
# Add new node and migrate slots
redis-cli --cluster add-node new-node:6379 existing-node:6379
redis-cli --cluster reshard existing-node:6379 \
  --cluster-from all \
  --cluster-to <new-node-id> \
  --cluster-slots 1365  # ~8.3% of 16384 = 4th of the slots
```

#### Client-Side Consistent Hashing (Twemproxy / mcrouter pattern)

For Memcached (which has no native clustering), consistent hashing is implemented client-side or in a proxy:

```python
import hashlib
import bisect

class ConsistentHashRing:
    def __init__(self, nodes: list[str], virtual_nodes: int = 150):
        self.ring = {}
        self.sorted_keys = []
        self.virtual_nodes = virtual_nodes
        
        for node in nodes:
            self.add_node(node)
    
    def add_node(self, node: str):
        for i in range(self.virtual_nodes):
            # Create virtual node key
            vnode_key = f"{node}:vnode:{i}"
            hash_key = self._hash(vnode_key)
            self.ring[hash_key] = node
            bisect.insort(self.sorted_keys, hash_key)
    
    def remove_node(self, node: str):
        for i in range(self.virtual_nodes):
            vnode_key = f"{node}:vnode:{i}"
            hash_key = self._hash(vnode_key)
            del self.ring[hash_key]
            self.sorted_keys.remove(hash_key)
    
    def get_node(self, key: str) -> str:
        if not self.ring:
            raise Exception("No nodes in ring")
        
        hash_key = self._hash(key)
        # Find first node at or after hash_key on the ring
        idx = bisect.bisect(self.sorted_keys, hash_key)
        if idx == len(self.sorted_keys):
            idx = 0  # Wrap around
        return self.ring[self.sorted_keys[idx]]
    
    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)

# Usage
ring = ConsistentHashRing(["cache1:11211", "cache2:11211", "cache3:11211"])

def get_memcached_node(cache_key: str) -> str:
    return ring.get_node(cache_key)
```

---

### 9. Cache Consistency: The Core Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Consistency (cache vs database)** — The cache and the database should agree. The hardest case is when both are being changed by several programs at once. *(Basic idea in the title block.)*

**Concurrent / formally** — *Concurrent* means overlapping in time. *Formally* means precisely, with careful steps and logic.

**Dual-write race condition** — Updating two places (database and cache) as two separate steps lets another request slip in between so the two disagree. See the timelines: `T1, T2, ...` are time order labels, `Write A`/`Write B` are two competing updates, and `price=200 (was 100)` is the changed value.
- *The bad ordering:* Write A (200) hits the DB, then Write B (150) hits the DB (so 150 is correct), then B updates the cache to 150, then A's slower cache write arrives and sets 200. The cache now says 200, the database says 150, until the TTL expires.
- `BEGIN UPDATE` starts a database change; `commits` means makes it permanent; `HIT`/`MISS` are cache outcomes; `✓` means correct.

**Why delete beats update** — If you *delete* the cache key rather than writing a value, the worst outcome of a race is an extra cache miss, which simply reloads the correct value. If you *update* the key, a stale writer can leave wrong data.

**Strategy 1: Invalidate-on-write** — After changing the database, delete the cached key. *Python bits:* `db.execute("UPDATE products SET price = %s WHERE id = %s", (new_price, product_id))` runs the SQL command that changes the `price` column of the matching row; `%s` placeholders are filled safely from the tuple on the right (this prevents *SQL injection*, a security attack through crafted input). `r.delete(key)` removes the cache entry. *Residual risk* is the small remaining chance of error; *safety net* means TTL will eventually clear a wrong entry.

**Strategy 2: Versioned cache writes** — Each database row has a number `version` that increases on every update. The cache writer sends its version, and the cache accepts it only if it is newer than what it holds.
- SQL: `UPDATE ... SET price = %s, version = version + 1 WHERE id = %s RETURNING version` changes the price, adds one to the version and returns the new version in a single step. `result.fetchone()[0]` picks the first column of the first result row.
- `{"id": ..., "price": ..., "version": ...}` creates a dictionary (a key-value table).
- *Lua script (runs inside Redis):* `local current = redis.call('HGET', KEYS[1], 'version')` reads the field `version` of the hash stored at the first key (`KEYS[1]`). `ARGV[1]` and `ARGV[2]` are extra arguments passed in (new version, new price). `current == false` means "no such field". `tonumber(x)` converts text to a number. `redis.call('HSET', key, 'price', ..., 'version', ...)` writes both fields; `EXPIRE key 300` gives a 300-second TTL. `return 1 -- updated` ends the script; `--` begins a Lua comment. `r.eval(lua_script, 1, cache_key, new_version, new_price)` runs the script, where `1` says "one of the following arguments is a key".
- *Atomic:* Redis runs a script as one uninterrupted step, so check-and-update cannot be interleaved with anything else.
- *Result:* an older update arriving late is ignored.

**Strategy 3: CDC-driven invalidation** — The application writes only to the database. A separate pipeline watches the database's change log and deletes the right cache keys. Because there is only one write, there is nothing to race against.

**WAL (Write-Ahead Log)** — Before a database changes its tables, it first appends a description of the change to a log on disk. This protects against crashes and, as a bonus, provides a precise ordered record of every change. `LSN` (Log Sequence Number) is the position in that log. `{op:"u", before:{...}, after:{...}}` is one change event: `op` is the operation (`c` create, `u` update, `d` delete), `before` the old row, `after` the new row.

**Debezium** — An open-source tool that reads the database's WAL and publishes each change as a message to Kafka. It is the "connector" between PostgreSQL and Kafka here.

**Kafka topic, offset, consumer group** — A *topic* is a named stream of messages in Kafka (`pg.public.products`). Every message has an *offset* (its position). A *consumer* is a program that reads messages; a *consumer group* is a team of consumers sharing the work, and each remembers its *committed offset* (how far it has read) so that it can resume after a crash.

**Cache invalidation service** — A small program that consumes the topic and deletes `product:<id>` from Redis for each change it sees.

**Debezium connector configuration (JSON)** — *JSON* is a text format of `"name": value` pairs inside braces. Keys: `connector.class` (which Debezium component to use), `database.hostname/port/user/password/dbname` (how to reach the database; the password shown is a placeholder), `topic.prefix` (start of topic names), `table.include.list` (which tables to watch), `plugin.name: pgoutput` (PostgreSQL's built-in change-decoding plugin), `publication.autocreate.mode: filtered` (create a PostgreSQL *publication* automatically for only those tables), `slot.name` (a named *replication slot*, a bookmark that stops the database deleting log entries Debezium has not yet read), `heartbeat.interval.ms: 5000` (send a keep-alive record every 5,000 ms so the slot keeps advancing).

**Go consumer code** — ``type DebeziumEvent struct { Op string `json:"op"` ... }`` defines a record whose field names are mapped to JSON names by the tag in backticks. `json.RawMessage` keeps part of a JSON message unparsed until needed. `s.reader.ReadMessage(ctx)` waits for the next Kafka message. `for { ... }` loops forever; `continue` skips to the next loop round; `return err` stops with an error. `log.Printf(...)` writes a log line. `source := event.After` picks the row state to read (for a delete `Op == "d"`, the "before" row is used because "after" is empty). `s.redis.Del(ctx, cacheKey).Err()` deletes the key. *Note:* the snippet omits the `fmt` import.

**Exactly-once, idempotent, at-least-once** — *Idempotent* means doing it twice has the same effect as once (deleting an already-deleted key is harmless). *At-least-once* delivery means a message may arrive more than once but never zero times. *Exactly-once* means precisely once. *Note:* the text claims "exactly-once semantics"; in practice Debezium and a simple consumer give at-least-once delivery, which is fine here because invalidation is idempotent.

**Audit trail** — A permanent record of who/what changed which data when; the Kafka topic doubles as one.

**Invalidation lag** — The delay between a database change and the cache deletion: WAL → Debezium → Kafka → consumer → Redis, often 10–500 ms. During it, stale data may be served.

**Operational complexity** — The extra effort of running, monitoring and fixing more systems.

**`wal_level = logical`** — A PostgreSQL setting that makes the WAL contain enough detail for *logical decoding* (turning raw log records into row-level changes). It makes the log bigger (the text says about 30%).

</details>

The hardest problem in distributed caching is keeping the cache consistent with the database when both are being written concurrently. This section examines the problem formally and presents the three production-grade solutions.

#### The Dual-Write Race Condition

```
Timeline:
  T1: Write Request arrives → BEGIN UPDATE
  T2: Read Request → Cache HIT → returns old value (acceptable, bounded staleness)
  T3: Write commits to DB → product.price = 200 (was 100)
  T4: Write invalidates cache key "product:42"
  T5: Another Read Request → Cache MISS → queries DB → gets price=200 ✓
  T6: Write confirms to client → SUCCESS

But consider this race:
  T1: Write A (price=200) → Write to DB ✓
  T2: Write B (price=150) → Write to DB ✓ (B wins in DB, price=150)
  T3: Write B invalidates cache
  T4: Write A invalidates cache (already empty, no-op)
  T5: Read → Cache MISS → DB → price=150 ✓ (correct)

  vs.
  T1: Write A (price=200) → Write to DB
  T2: Write B (price=150) → Write to DB (B wins in DB, price=150)
  T3: Write B writes cache: price=150
  T4: Write A writes cache: price=200  ← WRONG! A's cache write happens after B's
  T5: Read → Cache HIT → price=200 ← STALE for up to TTL duration
```

This race is the reason "invalidate on write" is safer than "update on write" for cache-aside. If you delete the key rather than updating it, the worst case is a cache miss (correct DB read). If you update the key, you can write stale data.

#### Strategy 1: Invalidate-on-Write (Safe but Incomplete)

```python
def update_product_price(product_id: int, new_price: float):
    # Write to DB
    db.execute("UPDATE products SET price = %s WHERE id = %s", 
               (new_price, product_id))
    
    # DELETE cache key (not update) — avoids stale-write race
    r.delete(f"product:{product_id}")
    
    # Problem: the window between DELETE and next cache population
    # can still have concurrent writers that write stale data.
    # The fundamental race is: DB write → cache delete → cache refill.
    # Another writer can update DB+delete cache between our delete and refill.
```

**Residual risk:** Near-concurrent writes can still lose cache invalidations if both writers race on the same key. Acceptable for most workloads with bounded TTL as safety net.

#### Strategy 2: Versioned Cache Writes

```python
def update_product_price(product_id: int, new_price: float) -> int:
    # DB update returns the row version (RETURNING version or sequence number)
    result = db.execute(
        "UPDATE products SET price = %s, version = version + 1 "
        "WHERE id = %s RETURNING version",
        (new_price, product_id)
    )
    new_version = result.fetchone()[0]
    
    product = {"id": product_id, "price": new_price, "version": new_version}
    cache_key = f"product:{product_id}"
    
    # Lua script: only update cache if new version > stored version
    # Atomic compare-and-update via Lua (runs atomically on Redis)
    lua_script = """
    local current = redis.call('HGET', KEYS[1], 'version')
    if current == false or tonumber(current) < tonumber(ARGV[1]) then
        redis.call('HSET', KEYS[1], 'price', ARGV[2], 'version', ARGV[1])
        redis.call('EXPIRE', KEYS[1], 300)
        return 1  -- updated
    end
    return 0  -- stale, ignored
    """
    
    r.eval(lua_script, 1, cache_key, new_version, new_price)
```

**Result:** Even if Write A's cache update arrives after Write B's, the Lua script rejects it because `new_version(A) < new_version(B)`. The cache always reflects the highest-version DB state.

#### Strategy 3: CDC-Driven Cache Invalidation (Production-Grade)

The dual-write problem is fundamental: any approach that writes to the DB and the cache in two separate operations has a consistency window. The solution is to write to the DB *only*, and derive the cache invalidation from the DB's change log — eliminating the dual-write race entirely.

**Change Data Capture (CDC) with Debezium:**

```
Architecture:

  Application          PostgreSQL            Debezium            Kafka
  ──────────          ─────────────         ─────────           ─────────
  UPDATE price  ──→  WAL (Write-Ahead   →   Debezium      →   Topic:
  WHERE id=42        Log) entry:             reads WAL         pg.public.
                     {op:"u",                                  products
                     before:{price:100},
                     after:{price:200},
                     lsn:12345}

  Cache Invalidation Service
  ──────────────────────────
  Consumes pg.public.products
  Extracts: key_id = message.after.id
  DELETEs: redis.delete(f"product:{key_id}")
```

**Debezium PostgreSQL Connector configuration:**

```json
{
  "name": "postgres-products-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres-primary",
    "database.port": "5432",
    "database.user": "debezium_user",
    "database.password": "secret",
    "database.dbname": "product_db",
    "topic.prefix": "pg",
    "table.include.list": "public.products",
    "plugin.name": "pgoutput",
    "publication.autocreate.mode": "filtered",
    "slot.name": "debezium_products",
    "heartbeat.interval.ms": "5000"
  }
}
```

**Cache invalidation consumer:**

```go
package invalidation

import (
    "context"
    "encoding/json"
    "log"
    
    "github.com/segmentio/kafka-go"
    "github.com/redis/go-redis/v9"
)

type DebeziumEvent struct {
    Op     string          `json:"op"`    // "c"=create, "u"=update, "d"=delete
    Before json.RawMessage `json:"before"`
    After  json.RawMessage `json:"after"`
}

type ProductRecord struct {
    ID int64 `json:"id"`
}

type CacheInvalidationService struct {
    reader *kafka.Reader
    redis  *redis.Client
}

func (s *CacheInvalidationService) Run(ctx context.Context) error {
    for {
        msg, err := s.reader.ReadMessage(ctx)
        if err != nil {
            return err
        }
        
        var event DebeziumEvent
        if err := json.Unmarshal(msg.Value, &event); err != nil {
            log.Printf("Failed to parse Debezium event: %v", err)
            continue
        }
        
        // Extract product ID from the changed record
        var record ProductRecord
        source := event.After
        if event.Op == "d" {
            source = event.Before  // On delete, use "before" state
        }
        
        if err := json.Unmarshal(source, &record); err != nil {
            log.Printf("Failed to parse product record: %v", err)
            continue
        }
        
        // Invalidate cache
        cacheKey := fmt.Sprintf("product:%d", record.ID)
        if err := s.redis.Del(ctx, cacheKey).Err(); err != nil {
            log.Printf("Failed to invalidate cache key %s: %v", cacheKey, err)
            // Don't fail — stale cache will expire via TTL
            continue
        }
        
        log.Printf("Invalidated cache key: %s (op=%s)", cacheKey, event.Op)
    }
}
```

**CDC advantages:**
1. **No dual-write race:** Application writes to DB only. Cache invalidation is derived from DB's WAL, which is the authoritative record.
2. **Works for all writers:** Even DB migrations, admin SQL updates, or batch jobs trigger invalidation automatically.
3. **Exactly-once semantics (with Kafka):** Debezium uses Kafka partition + offset for idempotent delivery. Cache invalidation service uses Kafka consumer groups with committed offsets.
4. **Audit trail:** The Kafka topic is a full audit log of all DB changes.

**CDC limitations:**
1. **Invalidation lag:** WAL → Debezium → Kafka → consumer → Redis delete. Typically 10-500ms. Cache may serve stale data during this window.
2. **Operational complexity:** Requires Debezium, Kafka, and consumer services as additional infrastructure.
3. **PostgreSQL WAL overhead:** Logical decoding requires `wal_level = logical`, which increases WAL volume by ~30%.

---

### 10. Redis Deployment Topologies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deployment topology** — How you arrange and connect your running Redis machines (one, a primary with copies, a group of groups...).

**Primary and replica (read/write vs read)** — The *primary* is the one copy that accepts writes. *Replicas* are copies that continually receive the primary's changes and can answer reads. The diagram shows one primary with three read-only replicas.

**Asynchronous replication** — The primary confirms a write to the client without waiting for replicas to copy it. Fast, but a replica can lag behind.

**Replication lag** — How far behind a replica is. Normally 0–100 ms, but it can grow to seconds under heavy writes, so a read from a replica may return stale data.
- *Example:* you change your display name; the next page load hits a replica that has not caught up and still shows the old name.

**When to use standalone + replica** — The whole dataset fits in one machine's RAM, you want read scaling, and you want a simple setup.

**High availability (HA)** — Designing so that the service keeps working when a machine fails.

**Sentinel** — Extra Redis processes that watch the primary and replicas. Three are typical: if the primary stops responding, they vote, promote a replica to primary, and tell clients the new address.
- *Quorum:* the minimum number of Sentinels that must agree. "Majority quorum = 2/3" means 2 of 3. (In real Redis the *quorum* setting is configurable; a majority of all Sentinels is also needed to authorise a failover.)
- *SDOWN → ODOWN:* "Subjectively down" (one Sentinel thinks the primary is dead) becomes "Objectively down" once enough Sentinels agree.
- *Failover:* switching from the failed primary to a new one. *Promote* means upgrading a replica to primary.
- *Clients redirected via Sentinel API:* programs ask Sentinel "who is primary now?".
- *Failover window:* the 10–30 seconds in which writes fail. *Retry logic with exponential backoff* means retrying with waits that double (1 s, 2 s, 4 s...) so you do not hammer a struggling system.

**Redis Cluster (horizontal scaling)** — Data split across several primaries (shards by hash slot), each with its own replicas. `Slots 0-5460` and so on are hash slot ranges (see section 8). "N primaries, M replicas each" is a sizing description. *Client-side routing via `CLUSTER SLOTS`:* the client asks the cluster for the slot map and sends each request to the right node.

**Cluster limitations** — Commands that touch several keys, Lua scripts and transactions can only involve keys in the same slot (use hash tags). There are *no cross-slot transactions*.

**When to use Cluster** — When the data is larger than one machine's RAM, or writes exceed one node's capacity, or you must scale out live.

</details>

#### Standalone + Replica

```
                    ┌───────────────┐
                    │  Primary      │
                    │  (Read/Write) │
                    └──────┬────────┘
                     Async │ replication
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
     ┌──────────┐   ┌──────────┐   ┌──────────┐
     │ Replica 1│   │ Replica 2│   │ Replica 3│
     │ (Read)   │   │ (Read)   │   │ (Read)   │
     └──────────┘   └──────────┘   └──────────┘
```

**Replication lag:** Redis replication is asynchronous. Replicas may lag behind primary by 0-100ms under normal conditions. Under high write load, lag can grow to seconds. Reads from replicas may return stale data.

**When to use:** Single dataset that fits on one machine. Read replicas for read-heavy workloads. Simple operations team.

#### Redis Sentinel (High Availability)

```
     ┌───────────────────────────────────────────┐
     │              Sentinel Cluster             │
     │  [Sentinel1] [Sentinel2] [Sentinel3]      │
     │         (majority quorum = 2/3)           │
     └─────────────┬────────────┬────────────────┘
                   │ Monitor    │ Failover
                   ▼            ▼
          ┌──────────────┐  ┌──────────┐
          │  Primary     │  │ Replica  │
          │  (current)   │  │          │
          └──────────────┘  └──────────┘
          
Failover: Sentinel detects primary down (SDOWN → ODOWN with quorum)
          Sentinel promotes a replica to primary
          Clients redirected via Sentinel API
          Typical failover time: 10-30 seconds
```

**Failover window:** During the 10-30 second failover, writes are rejected. Applications must implement retry logic with exponential backoff. This is the key operational risk with Sentinel.

#### Redis Cluster (Horizontal Scaling)

```
          ┌─────────────────────────────────────────────┐
          │              Redis Cluster                  │
          │                                             │
          │  ┌─────────────┐  ┌─────────────┐          │
          │  │  Node A     │  │  Node B     │          │
          │  │  Primary    │  │  Primary    │   ...    │
          │  │  Slots 0-   │  │  Slots      │          │
          │  │  5460       │  │  5461-10922 │          │
          │  │  + Replica  │  │  + Replica  │          │
          │  └─────────────┘  └─────────────┘          │
          │                                             │
          │  Data sharded across N primaries             │
          │  Each primary has M replicas                 │
          │  Client-side routing via CLUSTER SLOTS       │
          └─────────────────────────────────────────────┘
```

**Cluster limitations:**
- Multi-key commands require hash tags for co-location
- Lua scripts must only access keys on the same slot
- No cross-slot transactions

**When to use Cluster:** Dataset exceeds single-machine RAM. Write throughput exceeds single-node capacity. Horizontal scaling is required.

---

## Step-by-Step Execution: Cache Stampede Under Load

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trace / step-by-step execution** — To "trace" something is to follow it one moment at a time, like replaying a film frame by frame. This section replays one expiry with and without protection.

**Cache stampede** — A popular cached item expires and thousands of requests all rebuild it from the database at once. *(Explained fully in "2. Cache Stampede".)*

**Naive TTL** — "Naive" means simple and unprotected: the item just lives for its TTL (countdown) and everyone rebuilds it the moment it is gone.

**XFetch** — The probabilistic early-refresh trick from section 2: each request occasionally refreshes slightly before expiry. *(Explained fully in "2. Cache Stampede".)*

**Load** — The amount of work arriving at a system, here measured in requests per second.

</details>

Let's trace exactly what happens without and with XFetch protection during a product cache expiry.

### Without Protection (Naive TTL)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**State and load lines** — `State:` describes the starting situation: Redis key `product:1001` was stored with a 300-second TTL. `Load: 5000 concurrent requests/second` means about five thousand requests arrive every second, overlapping each other.

**Timestamps like `t=0:05:00.010`** — Hours:minutes:seconds.milliseconds since the start. `0:05:00.010` is 5 minutes and 10 milliseconds in.

**Hit, miss, response time, QPS** — A *hit* is answered from the cache; a *miss* must go to the database. *Response time* is how long the user waits (1 ms from Redis). *DB: 0 QPS* means the database receives zero queries per second. *(Explained in earlier sections.)*

**Concurrent / simultaneously** — At the same moment or overlapping in time.

**SQL query `SELECT * FROM products WHERE id=1001`** — Asks the database for every column of the product row whose id is 1001. *(Explained in "2. Cache Stampede".)*

**Connection pool (100 connections)** — The database lets only 100 requests work at once. The other 4,900 wait in line. *(Explained in "2. Cache Stampede".)*

**CPU 0% → 98%** — The processor's busy share rose from idle to almost fully used in 10 ms.

**Backlog and queue drain time** — The *backlog* is the pile of waiting work. *Drain time* is how long until it is cleared. Arithmetic: 5,000 queries × 50 ms each = 250,000 ms of work, divided over 100 parallel connections = 2,500 ms = 2.5 seconds.
- *Analogy:* 5,000 customers, 100 tills, each customer takes 50 ms: the last waits 2.5 s.

**Application timeout (2 s) → 503 errors** — The application stops waiting after 2 seconds and tells the user "503 Service Unavailable". Because the drain takes 2.5 s, many requests fail. *(503 explained in "2. Cache Stampede".)*

**Monitoring alert: error rate > 5%** — The alarm rule: notify the on-call engineer when more than 5 out of every 100 requests fail.

**On-call engineer** — The person responsible for responding to problems right now.

**Related keys / follow-on stampedes** — Pages usually need many cache keys (recommendations, reviews). When the main one misses, the related ones tend to miss too, so the problem spreads: `product_recommendations:1001`, `reviews:1001`.

**Normalizes** — Returns to normal.

</details>

```
State: Redis key "product:1001" set with TTL=300s
Load: 5000 concurrent requests/second for product:1001

t=0:00:00  TTL = 300s
           5000 req/s: all HIT Redis → 1ms response time, DB: 0 QPS

t=0:05:00  TTL expires
           5000 req/s hit Redis simultaneously → ALL MISS
           5000 req/s fire DB query: SELECT * FROM products WHERE id=1001
           
t=0:05:00.010  DB receives 5000 queries simultaneously
               Connection pool (100 connections) → 4900 requests queue
               DB CPU: 0% → 98% in 10ms
               
t=0:05:00.050  DB query backlog: 5000 queries × 50ms each ÷ 100 concurrent
               = 2.5 second queue drain time
               Application timeout (2s) fires → 503 errors
               
t=0:05:02  Monitoring alert: error rate > 5%
t=0:05:10  On-call engineer wakes up, finds DB at 100% CPU
t=0:05:30  First cache key populated. Load normalizes.
           But now cache miss triggered additional stampedes on
           related keys (product_recommendations:1001, reviews:1001, etc.)
```

### With XFetch Protection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**XFetch** — Each request randomly decides to refresh the item slightly before it expires; the closer to expiry, the more likely. *(Explained fully in "2. Cache Stampede".)*

**`delta=0.05`** — δ (delta), the time it takes to rebuild the item from the database: 0.05 seconds = 50 ms.

**`recompute_threshold = 0.05 × 1.0 × (-ln(random()))`** — Multiply δ (0.05) by β (1.0, the tuning knob) by a random number that is always positive. If the *remaining TTL* (time left) is smaller than the result, this request refreshes the item. `×` means multiply and `ln` is the natural logarithm. *(Explained in "2. Cache Stampede".)*

**Worked numbers** — `random() = 0.5`: -ln(0.5) ≈ 0.693, so the threshold is 0.05 × 0.693 ≈ 0.035 s (35 ms). `random() = 0.1`: -ln(0.1) ≈ 2.303, threshold ≈ 0.115 s. `random() = 0.01`: ≈ 4.605, threshold ≈ 0.230 s. `random() = 0.0001`: ≈ 9.21, threshold ≈ 0.461 s. `≈` means "approximately equal".
- *Reading the timeline:* with 10 s remaining, even the biggest threshold (0.23 s) is far smaller, so nobody refreshes. At 0.5 s remaining, only a request that draws a very small random number (below about 0.00005) crosses the threshold. So early refreshes are rare events, and when one happens the item is renewed for another 300 seconds so the others never see a miss.

**TTL reset** — After refreshing, the new copy gets a full TTL again, so the original expiry never causes a miss.

**NO STAMPEDE / "DB: 1 query total"** — The idea is that roughly one request does the database work. *Note:* with 5,000 requests per second a few more than one might occasionally roll a small number in the same instant, and the text's "≈ 0.1%" for one request is a rounded illustration; the real probability per request near expiry is smaller, but with so many requests per second it is still very likely that one triggers the refresh in time. The key point stands: a handful of queries instead of 5,000.

</details>

```
State: Redis key "product:1001" set with TTL=300s, delta=0.05 (50ms DB query)
Load: 5000 concurrent requests/second

t=0:04:50  TTL remaining: 10 seconds
           XFetch check per request:
             recompute_threshold = 0.05 × 1.0 × (-ln(random()))
             
           For random() = 0.5:  threshold = 0.05 × 0.693 = 0.035s (35ms)
           For random() = 0.1:  threshold = 0.05 × 2.303 = 0.115s (115ms)
           For random() = 0.01: threshold = 0.05 × 4.605 = 0.230s (230ms)
           
           Remaining TTL = 10s >> all thresholds → NO early recompute
           
t=0:04:57  TTL remaining: 3 seconds
           For random() = 0.01: threshold = 0.230s < 3s → still no recompute
           For random() = 0.0001: threshold = 0.461s < 3s → still no recompute
           
t=0:04:59.5  TTL remaining: 0.5 seconds
             For random() = 0.01: threshold = 0.230s < 0.5s → no recompute
             For random() = 0.0001: threshold = 0.461s ≈ 0.5s → triggers!
             ONE request fires early DB query (probability ≈ 0.1%)
             
t=0:04:59.55  DB query returns (50ms). Cache updated. TTL reset to 300s.

t=0:05:00  Key's original TTL would have expired.
           But key was already refreshed by early recomputation.
           5000 req/s continue hitting cache → NO STAMPEDE
           DB: 1 query total (not 5000)
```

---

## Real-World Example: Facebook TAO

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Facebook** — A giant social network (now run by Meta). It stores a huge amount of data about people and how they are connected, which makes it a famous test of caching at extreme size.

**Social graph** — The data of who is connected to whom and how. A *graph* here means points (users, photos, pages) linked by lines (friendships, likes, comments).
- *Analogy:* a giant web of strings between everyone you know and everything they have shared.

**Nodes and edges** — The points of a graph are *nodes* (here also called objects: a user, a photo). The lines between them are *edges* (a friendship, a like). Billions of nodes and trillions of edges is far more than any single machine can hold.

**Caching workload** — The pattern and volume of cache traffic. "The most demanding in the world" means it needs the most extreme engineering.

**Global deployment** — The system runs in data centers all around the world, each serving nearby users.

**Billions of reads per second** — Compared with this chapter's 500,000 RPS, a thousand to ten thousand times more.

</details>

Facebook's social graph is the most demanding caching workload in the world: billions of nodes (users, pages, photos), trillions of edges (friendships, likes, comments), and billions of reads per second across the global deployment.

### Why Redis Was Insufficient

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Insufficient** — Not good enough for the need.

**Redis and Memcached (generic caches)** — Ready-made, general-purpose key-value caches. *(Explained in the title block.)* "Generic" means they do not understand your particular kind of data.

**Graph traversal and locality** — *Traversal* means walking through a graph by following edges (my friends, then their photos). *Locality* means related data stored close together so it can be fetched in one go.
- *Example:* a news feed for someone with 1,000 friends needs 1,000 edges and 1,000 profiles. With a generic cache that is 2,000 separate lookups, each paying a network trip (*round trip*: going and coming back).

**Timeline** — A user's feed of recent posts.

**Write fan-out and DEL** — *Fan-out* means one action spreading into many. When a celebrity posts, the cached lists of their 50 million followers all need to change: 50 million deletions. `DEL` is Redis's delete command, issued one key at a time here, which is far too slow.

**Invalidating** — Clearing cached copies that are no longer valid. *(Explained in the title block.)*

**Read-your-writes consistency** — A guarantee that after you make a change, you see your own change on your next read, even if other people see it a little later.
- *Example:* you post a status; if you refresh and it is missing, you would think the post failed.
- *Eventual consistency:* copies agree *eventually* but may differ for a short time, so generic caches do not guarantee read-your-writes. *(Introduced in "Why This Matters".)*

**Geographic distribution / data centers / replicating** — Facebook serves 3 billion users from 15+ data centers in many countries. Keeping data and consistency rules identical in all of them is hard, hence a purpose-built design.

*Note:* the chapter presents TAO as a response to Redis's limits, but TAO was built around 2009–2013, when Redis was young; the real motivation was Memcached's lack of graph awareness. The reasoning listed is still a fair explanation of why generic caches fall short.

</details>

Facebook evaluated Redis (and Memcached) for social graph caching and found critical limitations:

1. **Graph traversal locality:** A timeline fetch for a user with 1,000 friends requires fetching 1,000 edges and 1,000 profile nodes. With generic caching, this requires 2,000 independent cache lookups with no locality optimization.

2. **Write fan-out:** When a celebrity posts, the edge cache for their 50 million followers must all be invalidated. Invalidating 50 million keys in generic Redis requires 50 million individual DEL commands — too slow.

3. **Read-your-writes consistency:** After posting a status update, the posting user must see their own post immediately (even if their friends see it asynchronously). Generic eventual-consistency caches don't provide this.

4. **Geographic distribution:** Facebook serves 3 billion users across 15+ global data centers. Replicating all caching logic and consistency guarantees globally required a purpose-built solution.

### TAO Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TAO ("The Associations and Objects")** — Facebook's custom distributed data store and cache for the social graph. *Objects* are the nodes (users, pages, photos, comments); *associations* are the edges (friendships, likes, taggings).
- *Analogy to databases:* objects are like rows in a table; edges are like a table recording which row is linked to which (a *join table*).

**Region** — A geographic area containing one or more data centers, such as the US, Europe or Asia.

**Leader and follower** — A *leader* is the authoritative cache tier of a group that talks to the database and handles writes; *followers* are cache tiers in other places that serve reads and are kept up to date by the leader.
- Diagram: the *Leader Region (US)* contains the TAO leader tier and MySQL, the *source of truth* (the original data, see title block). Followers in Europe, Asia and US West replicate from it. *(Some TAO papers call the follower tier "L1" and the leader tier "L2".)*

**MySQL** — A popular free database, used here as TAO's permanent storage.

**Replication** — Copying data to other machines so that they stay in step. *(Explained in "Prerequisites" and section 10.)*

**TAO cache tiers (L1 / L2)** — In this diagram, *L1* caches are many and close to users (absorbing over 99% of reads); *L2* caches are fewer and take what L1 cannot answer. *Rack* means a physical frame of servers in a data center. *(Note: these L1/L2 are TAO's own tiers, again different from the CPU and application tiers in earlier sections.)*

**Refill invalidation / read-your-writes within a region** — When a write is accepted, the leader sends invalidation messages to every L1 cache in the region and only then confirms. The writer's next read finds the entry cleared and fetches the fresh version from the leader.

**Cross-region eventual consistency** — Other regions are updated after a replication delay, so users there may briefly see older data. *(Note: the text says TAO shows users a "you may be seeing an older version" message; Facebook's published design does not describe such a message, so treat that line as illustration.)*

**Graph-aware operations** — Queries that understand the graph, such as "all edges of type 'friend' of object X" or "count the likes". A generic key-value cache would need multiple round trips.

**Domain-specific cache** — A cache designed for one kind of data. *Domain semantics* means the meaning of the data in your business area. The text's guideline of "approximately 1 million QPS" is a rule of thumb, not a law.

</details>

```
TAO = The Associations and Objects

Objects:   Users, pages, photos, comments (like DB rows)
Edges:     Friendships, likes, taggings (like DB join tables)

Architecture:
                 ┌─────────────────────────────────────────┐
                 │           Leader Region (US)            │
                 │                                         │
                 │  ┌───────────┐    ┌────────────────┐   │
                 │  │ TAO Leader │←→  │   MySQL        │   │
                 │  │  Tier      │    │  (Source of    │   │
                 │  │            │    │   Truth)       │   │
                 │  └──────┬────┘    └────────────────┘   │
                 │         │ Replication                   │
                 └─────────┼───────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
  ┌───────────┐    ┌───────────┐    ┌───────────┐
  │TAO Follower│   │TAO Follower│   │TAO Follower│
  │  Europe    │   │  Asia     │   │  US West   │
  │            │   │           │   │            │
  │ TAO Cache  │   │ TAO Cache │   │ TAO Cache  │
  │ TAO Cache  │   │ TAO Cache │   │ TAO Cache  │
  └───────────┘    └───────────┘    └───────────┘
  
TAO Cache Tier per region:
  ┌──────────────────────────────────────┐
  │  L1 Caches (many, per server rack)  │  ← Absorbs >99% of reads
  │  L2 Cache  (few, per datacenter)    │  ← Absorbs overflow from L1
  └──────────────────────────────────────┘
```

**TAO's consistency model:**

TAO provides read-your-writes consistency within a region using **refill invalidation**: when a write is accepted, the TAO leader sends invalidation messages to all L1 caches in the region before acknowledging the write. The user's next read hits the freshly-invalidated cache and re-fetches from the leader.

Cross-region reads are eventually consistent (follower regions lag by replication delay). TAO explicitly shows users "you may be seeing an older version of this page" in some regions.

**Key design insight:** TAO is not a generic key-value cache. It understands the graph data model (objects and edges) and provides graph-aware operations (get all edges of type X for object Y, count edges, etc.) that would require multiple round-trips with generic caching.

**Lesson for engineers:** At sufficient scale, domain-specific caches that understand your data model outperform generic caches. The threshold is approximately 1 million QPS with complex read patterns.

---

## Failure Scenarios

### Scenario 1: Cache Avalanche During Black Friday Product Launch

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A story of how a system broke, used to teach lessons. This one is described as a "composite of multiple real incidents": blended from several true events and not a report about one named company.

**E-commerce platform and GMV** — An *e-commerce platform* is an online store system. *GMV* (Gross Merchandise Value) is the total value of goods sold through it, here $500 million per year.

**Black Friday** — The big US shopping day known for huge traffic. *(Explained in "Why This Matters".)*

**UTC** — Coordinated Universal Time, the world's standard clock (about the same as London in winter). Engineers use it to avoid time-zone confusion.

**Pre-warming** — Loading data into a cache before the sale starts. *(Explained under "Cache warming" in section 4.)*

**2 million product keys / TTL = 3600 s** — Two million cached products, each given a TTL of 3,600 seconds (one hour). Identical TTLs created at the same moment make them all expire together: an avalanche. *(Explained in "4. Cache Avalanche".)*

**Homepage carousel / category service / workers** — A *carousel* is the sliding row of products on a page. A *service* is a separate program that provides one capability (here, product categories). *Workers* are the individual processes in that service that do the jobs.

**Million queries / numbers** — The story says 20 workers each issued 10 queries per product (20 million queries in under a second). The exact multiplication is a loose illustration: the point is "millions of queries in a second".

**PostgreSQL cluster (3 primary + 6 read replicas)** — A database set-up with three writing machines and six read-only copies. *(Primary/replica explained in section 1 and 10.)* *100% CPU* means no spare processing power; *connection pool exhausted* means no free database connections (see "2. Cache Stampede").

**HTTP 500** — The web error code "Internal Server Error": the server failed. 90% of requests returning 500 means a near-total outage.

**Manually flushing partial caches** — Engineers deleted parts of the cache by hand, which is a drastic emergency step.

**Root cause** — The deepest reason a failure happened. Listed: synchronised expiry, no jitter, ignoring the XFetch method, and no circuit breaker.

**Circuit breaker** — A safety switch for calls to a struggling dependency: after too many failures it "opens" and stops sending requests for a while, failing fast or serving a fallback instead, so the sick service can recover. Like an electrical circuit breaker that trips to stop damage.

**Retry storm** — When failed requests are retried automatically, the retries add more load and make the failure worse, like everyone redialing a busy phone line.

**Python fix code** — `def warm_cache(products):` defines a function. `for product in products:` loops over each item. `r.setex(f"product:{product.id}", 3600, serialize(product))` stores the product for 3,600 seconds (`serialize` converts to storable bytes). `enumerate(products)` yields a counter `i` with each item. `random.randint(-600, 600)` is the jitter (±10 minutes). `if i % 10000 == 0:` uses *modulo* (remainder) to act every 10,000th item; `time.sleep(1)` pauses one second, limiting warming to about 10,000 sets per second. `#` marks comments.

**Serving stale cache data / HTTP 206** — Serving old data while the database is struggling is a *graceful degradation* (working worse instead of failing). *Note:* the text suggests returning status 206 "Partial Content", but 206 is meant for downloading part of a file; a normal 200 with a "data may be stale" indicator (or a 503 with a retry hint) would be the conventional choice.

</details>

**Date:** November 2022 (composite of multiple real incidents).  
**Company:** E-commerce platform, $500M GMV/year.

**What Happened:**

The team launched a major Black Friday sale at midnight UTC. At 23:59:00, they pre-warmed the cache by loading all 2 million product keys into Redis. All keys were set with TTL = 3600 seconds (1 hour) to match the "sale ends at midnight" business requirement.

At 01:00:00 UTC (exactly 1 hour later), all 2 million keys expired simultaneously. The homepage loaded product carousels from a category service that had 20 workers. All 20 workers simultaneously fired queries for all 2 million products (10 queries each = 20 million DB queries in under 1 second).

The PostgreSQL cluster (3 primary + 6 read replicas) immediately saturated at 100% CPU. Connection pool exhausted in 200ms. 90% of requests returned 500 errors. The outage lasted 18 minutes while engineers manually flushed partial caches and reduced DB query volume.

**Root Cause:**

1. All keys set with identical TTL → synchronized expiry
2. No TTL jitter applied during pre-warming
3. Cache pre-warming script ignored XFetch patterns
4. Application had no circuit breaker: DB failures caused retry storms

**Fix Applied:**

```python
# Before: All keys same TTL
def warm_cache(products):
    for product in products:
        r.setex(f"product:{product.id}", 3600, serialize(product))

# After: TTL jitter + splay across time window
def warm_cache(products):
    for i, product in enumerate(products):
        # Base TTL 3600s + random jitter ±600s (10 minutes)
        ttl = 3600 + random.randint(-600, 600)
        r.setex(f"product:{product.id}", ttl, serialize(product))
        
        # Rate limit warming: 10,000 sets/second
        if i % 10000 == 0:
            time.sleep(1)
```

Additionally added a circuit breaker: if DB error rate exceeded 20% in 10 seconds, serve stale cache data and return 206 (Partial Content) rather than 500.

---

### Scenario 2: Hot Key Saturation During Celebrity Streaming Launch

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hot key saturation** — One key receives so much traffic that the single Redis node holding it is completely overloaded. *(Explained in "5. Hot Key Problem".)*

**Streaming platform** — A service that plays music or video over the Internet on demand.

**EST** — Eastern Standard Time, a US time zone.

**Requests/second across 200 application servers** — 850,000 RPS came in through 200 copies of the application. *(RPS explained in "Why This Matters".)*

**Redis Cluster node and slots** — One machine in a Redis Cluster, owning slots 9000–9500 (a numbered range of hash slots, see section 8). All keys in that range share its fate.

**Key name `artist:profile:12345678`** — A naming convention using colons to organise key names: type, kind, ID.

**CPU 100% / latency spikes** — The node's processor is fully used so every request on it queues. *(Explained in "2. Cache Stampede".)*

**p99** — The "99th percentile": the response time that 99 out of 100 requests beat. If p99 = 4,000 ms, then 1% of requests are even slower than 4 seconds, so a typical busy user feels it. It shows the unlucky tail that averages hide. Here p99 went from 1 ms to 4,000 ms.

**Application timeout / 40% of requests** — The application gave up after 2 seconds; with p99 at 4 s many (40%) of requests were beyond that limit and failed.

**Root causes** — No detection system for hot keys, no L1 local cache, one node serving all the traffic for the key (saturated at about 100,000 RPS), and no key salting. All three techniques were described in section 5.

**Three-layer defence code** — This is *pseudo-Python*, illustrative code that mixes ideas:
- `class ArtistProfileService:` is a blueprint. Variables declared directly inside (`local_cache`, `redis_client`, `HOT_ARTISTS`, `SHARD_COUNT`) are shared settings. `Caffeine(max_size=1000, ttl=10)` imitates the Java in-process cache from section 5 (Caffeine is really a Java library; the Python call is not real).
- `load_hot_artists_from_config()` loads a list of known popular artists from a settings file, "updated daily".
- `def get_artist_profile(self, artist_id: int) -> dict:` takes a number and returns a dictionary. `if profile: return profile` returns early when the local cache had it.
- `if artist_id in self.HOT_ARTISTS:` tests membership; `random.randint(0, self.SHARD_COUNT - 1)` picks one of 32 salted copies; `f"artist:{artist_id}:shard:{shard}"` builds the key name; `else:` handles normal artists.
- `deserialize(cached)` turns stored bytes into an object; `.put(...)` stores into the local cache.
- *DB fallback (singleflight-protected)* means that on a full miss only one request per process asks the database. *(Singleflight explained in "2. Cache Stampede".)*
- `_write_to_cache` (leading underscore = internal helper) writes all 32 copies for hot artists via a *pipeline* and one key for others. `self.redis_client.setex(key, 60, serialize(profile))` stores with a 60-second TTL.

**Result math** — 850,000 ÷ 32 ≈ 26,562 RPS per key, and the L1 cache absorbs most requests so only about 200 RPS per application server reach Redis.

**Composite** — Blended from several real events (see Scenario 1).

</details>

**Date:** March 2023 (composite of real streaming incidents).  
**Company:** Music streaming platform.

**What Happened:**

A major artist released an album at 12:00 AM EST. Within 90 seconds, the artist's profile key (`artist:profile:12345678`) received 850,000 requests/second across 200 application servers. The artist's profile was stored in Redis Cluster Node 7 (slots 9000–9500).

Node 7 CPU hit 100%. All keys in Node 7's slot range (not just the hot key, but thousands of other artists) began experiencing latency spikes: p99 went from 1ms to 4,000ms. The application timeout of 2 seconds was breached for 40% of requests. The release was partially inaccessible for 7 minutes.

**Root Cause:**

1. No hot key detection system
2. No L1 local cache for artist profiles
3. Single Redis node serving 850,000 RPS for one key (saturated at ~100,000 RPS)
4. Key salting not implemented for celebrity profiles

**Fix Applied:**

Implemented three-layer defense:
```python
class ArtistProfileService:
    
    # Layer 1: Process-local Caffeine cache (JVM), 10s TTL
    local_cache = Caffeine(max_size=1000, ttl=10)
    
    # Layer 2: Redis (shared L2)
    redis_client = RedisClusterClient()
    
    # Layer 3: Key salting for known hot artists
    HOT_ARTISTS = load_hot_artists_from_config()  # Updated daily
    SHARD_COUNT = 32
    
    def get_artist_profile(self, artist_id: int) -> dict:
        # L1: local cache
        profile = self.local_cache.get(artist_id)
        if profile:
            return profile
        
        # Redis key: salted for hot artists
        if artist_id in self.HOT_ARTISTS:
            shard = random.randint(0, self.SHARD_COUNT - 1)
            redis_key = f"artist:{artist_id}:shard:{shard}"
        else:
            redis_key = f"artist:{artist_id}"
        
        cached = self.redis_client.get(redis_key)
        if cached:
            profile = deserialize(cached)
            self.local_cache.put(artist_id, profile)
            return profile
        
        # DB fallback (singleflight-protected)
        profile = self.db_service.get_artist(artist_id)
        self._write_to_cache(artist_id, profile)
        self.local_cache.put(artist_id, profile)
        return profile
    
    def _write_to_cache(self, artist_id: int, profile: dict):
        if artist_id in self.HOT_ARTISTS:
            # Populate all shards
            pipe = self.redis_client.pipeline()
            for i in range(self.SHARD_COUNT):
                key = f"artist:{artist_id}:shard:{i}"
                pipe.setex(key, 60, serialize(profile))
            pipe.execute()
        else:
            self.redis_client.setex(f"artist:{artist_id}", 300, serialize(profile))
```

Result: 850,000 RPS distributed across 32 shards = 26,562 RPS per key, with the vast majority absorbed by the L1 local cache (only ~200 RPS reaching Redis per application instance).

---

## Performance Considerations

### Redis Throughput Benchmarks (2024 Hardware)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance / benchmark** — *Performance* is how fast and how much a system can do. A *benchmark* is a standard measurement test, run to compare speeds on fixed hardware.

**Throughput and ops/s** — The number of operations completed per second. 100,000 ops/s means a hundred thousand reads or writes each second. *(Latency, the delay of one operation, is explained in "The Physics That Make Caching Necessary".)*

**p50 and p99** — *Percentiles*. p50 (the median) is the time that half of all requests beat. p99 is the time that 99 of 100 requests beat, showing the slower tail. p50 = 200 µs and p99 = 1 ms means half of requests take under 200 µs but one in a hundred takes more than 1 ms. *(µs and ms are explained under "Memory Hierarchy Latencies".)*

**GET, SET, HGETALL, ZRANGEBYSCORE, LPUSH/RPUSH** — Redis commands: `GET`/`SET` read and write a string; `HGETALL` returns all fields of a hash (here with 10 fields); `ZRANGEBYSCORE` returns members of a sorted set whose scores fall in a range; `LPUSH`/`RPUSH` add an item to the left/right end of a list.

**Pipeline (pipeline=10, pipeline=100)** — Sending 10 or 100 commands together in one batch so that you pay for the network trip only once. *(Explained in "2. Cache Stampede" and below.)* It improves throughput from 100,000 to 800,000 and 2,000,000 ops/s in the table; the latency per command is the batch time shared among them.

**Hardware line** — "16-core, 64GB RAM, 25Gbps NIC, Redis 7.2": a 16-core processor, 64 GB of memory, and a *NIC* (Network Interface Card) giving 25 gigabits per second of network, running Redis version 7.2. Benchmarks only mean something with the machine described.

**RTT (round-trip time)** — The time for a message to go to a machine and the reply to come back.

**Amortizing** — Spreading a fixed cost over many items: one network trip shared by 100 commands makes each command's share tiny.

</details>

```
Operation         Throughput        p50          p99
─────────────────────────────────────────────────────────────
GET (no pipeline)  100,000 ops/s    200 µs       1 ms
SET (no pipeline)  100,000 ops/s    200 µs       1 ms
GET (pipeline=10)  800,000 ops/s    25 µs        100 µs
GET (pipeline=100) 2,000,000 ops/s  10 µs        50 µs
HGETALL (10 fields) 80,000 ops/s   250 µs       2 ms
ZRANGEBYSCORE      50,000 ops/s    400 µs       5 ms
LPUSH/RPUSH        100,000 ops/s   200 µs       1 ms
─────────────────────────────────────────────────────────────
Hardware: 16-core, 64GB RAM, 25Gbps NIC, Redis 7.2
Pipeline reduces per-command overhead by amortizing RTT.
```

### Memory Overhead Per Data Type

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Overhead** — The extra memory used beyond the actual data, for bookkeeping (pointers, headers, padding). A 3-byte string using 72 bytes has 69 bytes of overhead.

**Overhead factor** — Redis memory divided by data size. 3 bytes → 72 bytes is 24 times ("24x"). `x` means "times" and `1.76x` means 1.76 times.

**Redis memory vs size of data** — "Size of Data" is the raw payload; "Redis Memory" is what Redis really consumes. These figures are illustrative; they vary with version and settings.

**Data types in the table** — *String*, *Hash*, *Sorted Set*, *listpack*, *hashtable* and *skiplist* encodings: the layouts described in "6. Redis Internal Data Structures". Listpack is compact; hashtable and skiplist trade memory for speed on large collections.

**Key insight / promotion thresholds** — Keeping collections small enough to stay in listpack can roughly halve memory. *Promotion thresholds* are the size limits that trigger the switch to the larger layout. *(Explained in section 6.)*

**Fields, KB** — A *field* is a named slot inside a hash; KB is kilobytes, units explained under "Memory Hierarchy Latencies".

</details>

```
Data Type    Size of Data    Redis Memory    Overhead Factor
──────────────────────────────────────────────────────────────
String "abc" 3 bytes         72 bytes        24x
String (100B) 100 bytes      176 bytes       1.76x
Hash (10 fields, listpack) 200 bytes  280 bytes   1.4x
Hash (200 fields, hashtable) 4KB      8KB        2x
Sorted Set (100 members, skiplist) 2KB  6KB      3x
Sorted Set (100 members, listpack) 2KB  2.5KB    1.25x
──────────────────────────────────────────────────────────────
```

**Key insight:** Small hashes in listpack encoding are extremely memory-efficient. Large sorted sets in skiplist encoding have 3x overhead. Keeping data structures below encoding promotion thresholds can halve memory requirements.

### Pipeline vs Single-Command Throughput

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Round trip (RTT) and sequential** — Asking, waiting for the reply, then asking the next thing is *sequential*. Each question costs one round trip; here 200 µs.

**TCP** — "Transmission Control Protocol": the reliable, ordered way computers send data to each other over a network. One "TCP write" is sending one chunk of data; one "TCP read" is receiving one chunk.

**Without pipeline arithmetic** — 100 commands × 200 µs = 20,000 µs = 20 ms. 100 keys ÷ 20 ms = 5 keys per millisecond = 5,000 keys per second.

**With pipeline arithmetic** — All 100 commands travel in one message, so the wait is about one round trip: 0.2 ms. 100 keys ÷ 0.2 ms = 500,000 keys per second. That is 100 times better. *(The 0.2 ms ignores the time Redis spends executing 100 commands, so the real gain is a little smaller, but still very large.)*
- *Analogy:* handing the waiter your whole order at once instead of one dish at a time.

**Batch size rule** — 50–500 commands per pipeline is the sweet spot. Beyond about 10,000, both client and Redis must buffer huge queues in memory, and a long batch also holds up other clients, since Redis does one command at a time.

**`→`, `[...]`, `...`** — Symbols in the pseudo-diagram: arrows mean "then", brackets enclose the batch, dots mean "and so on".

</details>

```
Without Pipeline (sequential):
  Client → [GET k1 → wait → GET k2 → wait → ... → GET k100]
  100 commands × 200µs RTT = 20ms total
  Throughput: 100 keys / 20ms = 5,000 keys/second

With Pipeline (batch):
  Client → [GET k1, GET k2, ..., GET k100] → single TCP write
  Redis processes all 100 commands
  Client reads 100 responses in single TCP read
  Throughput: 100 keys / 0.2ms = 500,000 keys/second

Rule: Pipeline any group of independent Redis commands. 
      Batch sizes of 50-500 commands are optimal.
      Beyond 10,000 commands/pipeline, memory overhead outweighs gains.
```

---

## Trade-offs

### Cache Strategy Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off table** — A comparison of options on several criteria. "Trade-off" means improving one quality usually worsens another. *(Explained in "Mental Model".)*

**Markdown table notation** — The `|` characters and `---` row form a table in Markdown. Read each row as one option and each column as one property.

**The four strategies** — *Cache-aside*, *Read-through*, *Write-through* and *Write-behind*, described in "1. Cache Topology Patterns".

**Columns** — *Read latency:* how long a read takes (fast on a hit, slow on a miss). *Write latency:* how long a write takes. *Consistency:* how well the cache agrees with the database. *Failure mode:* the typical way it goes wrong.

**Eventual vs Strong consistency** — *Eventual* means copies may disagree briefly but will agree later. *Strong* means they always agree at the moment you read. *(Introduced in "Why This Matters" and "Prerequisites".)*

**"Stale data until TTL"** — Wrong (old) data can stay until the countdown ends.

**"Doubled (cache + DB sync)"** — Each write does two synchronous updates, roughly twice the delay.

**"Writes fail if cache down"** — With write-through, if the cache is unavailable the write cannot complete.

**"Cache crash = data loss"** — With write-behind, unsaved writes disappear if the cache dies. *(Explained in section 1.)*

**"Dependent on cache availability"** — With read-through the application relies on the cache being up.

</details>

| Strategy | Read Latency | Write Latency | Consistency | Failure Mode |
|---|---|---|---|---|
| Cache-Aside | Fast (hit) / Slow (miss) | DB only, fast | Eventual | Stale data until TTL |
| Read-Through | Fast (hit) / Medium (auto-fetch) | DB only, fast | Eventual | Dependent on cache availability |
| Write-Through | Fast | Doubled (cache + DB sync) | Strong | Writes fail if cache down |
| Write-Behind | Fast | Fast (async) | Eventual + data loss risk | Cache crash = data loss |

### Invalidation Strategy Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Invalidation strategy** — The method for removing or refreshing stale cache entries. *(Invalidation explained in the title block.)*

**TTL-only** — Rely only on the countdown. Simplest, but data may be wrong for up to the whole TTL (*bounded staleness*, see section 1). Costs nothing extra (0 ms overhead).

**Invalidate-on-write** — Delete the cache key after each database write. *(Section 9, Strategy 1.)* "Dual-write window" is the short gap in which a race can still leave stale data (see "9. Cache Consistency"). It only covers changes made by the application, not, say, a manual database fix: *app writes only*.

**Versioned writes** — Cache entries carry a version; older versions are rejected. This uses *CAS* (compare-and-swap, section 1) and about 2 ms.

**CDC-driven** — Cache invalidation derived from the database's change log (*WAL*). *(Section 9, Strategy 3.)* It covers *all writers* (the app, migrations, admins) but costs 10–500 ms of lag and a lot of infrastructure.

**Write-through** — The cache is updated together with the database, synchronously. *(Section 1.)* Strong consistency for app writes, with about double the write latency.

**Complexity column** — How hard the approach is to build and operate (Low, Medium, High).

**"Works for all writers"** — Whether changes made by *anything* (not only your application code) lead to invalidation.

</details>

| Strategy | Consistency | Complexity | Works for all writers | Latency |
|---|---|---|---|---|
| TTL-only | Weak (bounded staleness) | Low | Yes | 0ms overhead |
| Invalidate-on-write | Good (dual-write window) | Low | App writes only | ~1ms |
| Versioned writes | Better (CAS prevents overwrites) | Medium | App writes only | ~2ms |
| CDC-driven | Best (derived from WAL) | High | All writers | 10-500ms |
| Write-through | Strong (synchronous) | Low | App writes only | 2x write latency |

### Redis vs Memcached Deployment Decision

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deployment decision** — Choosing which technology to run in production. *(Redis and Memcached explained in the title block and section 7.)*

**Data structures (sorted sets, hashes)** — Redis supports richer types than plain strings. *(Explained in section 6.)* "Strings only" refers to Memcached.

**Persistence** — Surviving a restart by saving to disk. Redis can (RDB/AOF); Memcached cannot. *(Section 7.)*

**Pub/Sub or queues** — Broadcast messaging and work lines, which Redis offers natively. *(Section 7.)*

**Multi-core CPU bottleneck** — When the single processor core that Redis uses for commands becomes the limiting factor. The table says this is unlikely below about 1 million RPS; above that with simple operations, Memcached's multi-threading helps. *(Core and threads explained in section 7.)*

**Memory predictability (slabs)** — Memcached's fixed slab classes make memory use easy to forecast. Redis is "flexible" meaning less predictable. *(Section 7.)*

**Replication / HA** — Copies and automatic failover. Built into Redis (Sentinel, Cluster), external (mcrouter) for Memcached. *(Sections 7 and 10.)*

**Lua scripting** — Running small programs inside Redis atomically. *(Section 7 and 9.)*

</details>

| Factor | Choose Redis | Choose Memcached |
|---|---|---|
| Data structures needed | Yes (sorted sets, hashes) | No — strings only |
| Persistence required | Yes | No |
| Pub/Sub or queues | Yes | No |
| Multi-core CPU bottleneck | Unlikely (<1M RPS) | Yes (>1M RPS, simple ops) |
| Memory predictability | Flexible | Strict (slabs) |
| Replication/HA | Built-in | External (mcrouter) |
| Lua scripting needed | Yes | No |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system that real users depend on, as opposed to a developer's laptop or a test setup. "Production considerations" are the practical lessons for running something safely there.

**`maxmemory` and OOM kill** — `maxmemory` is the Redis setting for the largest amount of RAM Redis may use for data. Without it Redis grows until the machine's memory is exhausted and the operating system's *OOM killer* (Out Of Memory killer) forcibly stops the program. The advice is to set it to 80% of RAM, because Redis also needs spare room for *replication buffers* (temporary storage of changes waiting to be sent to replicas) and for *AOF rewrites* (periodic compaction of the append-only log, see below). *(Eviction policy explained in section 6.)*

**Fragmentation ratio and `activedefrag`** — `mem_fragmentation_ratio` above 1.5 means a lot of wasted memory; `activedefrag` makes Redis compact it in the background; a *rolling restart* restarts nodes one at a time so the service stays up. *(Explained in section 7.)*

**Pipelining and `MGET`** — Batching many commands into one network trip. `MGET key1 key2 ...` reads many keys in a single command. The *anti-pattern* (a common bad habit) is a loop doing one `GET` per ID; the fix is `redis.mget([...])`. *(Pipelines explained in "2. Cache Stampede".)* The Python `[f"product:{id}" for id in ids]` is a *list comprehension*: build a list by applying an expression to each `id`.

**`KEYS *`, `SMEMBERS` and `SCAN`** — `KEYS *` returns every key in the database and `SMEMBERS` returns every member of a set. Because Redis executes commands one at a time, a command that takes 10 seconds on 100 million keys freezes every other client for those 10 seconds (it *blocks*). `SCAN` instead returns a few keys per call along with a *cursor* (a bookmark) to continue, so other commands can interleave.

**Persistence: RDB, AOF and `appendfsync`** — *RDB* snapshots and *AOF* command logs (explained in section 7). `appendfsync` controls how often the AOF is forced onto the physical disk (`fsync`): `everysec` once a second (good compromise, at most about a second of data lost), `always` after every write (safest, but about 10 times slower). A *pure cache* may disable both, because lost data can be rebuilt from the database.

**Connection pool sizing and Little's Law** — A *connection pool* is a set of reusable connections. Too few makes requests wait; too many wastes memory (each connection uses 10–40 KB on Redis). The text's rule is `pool_size = (max_rps × avg_latency_ms) / 1000`. This is *Little's Law*: the average number of requests in flight equals arrival rate × time each spends. At 100,000 RPS with each taking 1 ms (0.001 s): 100,000 × 0.001 = 100 connections.
- *Analogy:* a till serving customers who each take 1 minute and arrive 10 per minute needs about 10 tills.

**Slow log** — A Redis feature that records commands that took longer than a limit. `CONFIG SET slowlog-log-slower-than 10000` sets the limit to 10,000 *microseconds* (10 ms); `SLOWLOG GET 10` shows the ten most recent entries. `LRANGE` reads a range of a list; reading an entire huge list or set is a typical culprit.

**Failover testing, staging, network partition** — *Failover* is switching to a standby when something fails. *Staging* is a test environment that imitates production. A *network partition* is a break in the network that splits machines into groups that cannot talk. Testing these on purpose, under realistic *load* (traffic), shows what really happens.

**Redis Cluster thresholds (25 GB, 50K RPS)** — Rules of thumb for when one node is no longer enough. *(Cluster explained in section 10.)* *Live horizontal scaling* means adding machines without shutting down.

**Circuit breaker and degraded mode** — A switch that stops calling a failing dependency. If Redis is down, send requests straight to the database at a reduced rate (*degraded mode*), rather than letting everything fail. *(Circuit breaker explained in "Scenario 1".)*

</details>

1. **Always set maxmemory and eviction policy.** Without `maxmemory`, Redis will consume all available RAM and trigger OOM kills. Set `maxmemory` to 80% of available RAM, leaving headroom for replication buffers and temporary AOF rewrites.

2. **Monitor fragmentation ratio.** `mem_fragmentation_ratio > 1.5` indicates significant memory fragmentation. Enable `activedefrag` and consider a rolling restart if fragmentation persists after defragmentation.

3. **Use pipelining for batch operations.** Any code path that issues 5+ Redis commands in sequence should use pipelines. A common antipattern: `for id in ids: redis.get(f"product:{id}")` — replace with `redis.mget([f"product:{id}" for id in ids])`.

4. **Never use KEYS or SMEMBERS on large sets in production.** `KEYS *` blocks Redis's single thread for the entire key scan duration. At 100M keys, this can block for 10+ seconds. Use `SCAN` with cursor iteration instead.

5. **Configure Redis persistence based on durability requirements.** Pure cache: disable AOF and RDB (data loss on restart is acceptable). Cache-database hybrid: enable RDB snapshots hourly + AOF with `appendfsync everysec`. Avoid `appendfsync always` — it reduces throughput by 10x.

6. **Set connection pool size carefully.** Too few connections → request queuing. Too many connections → Redis memory exhaustion (each connection consumes 10-40 KB). Rule: `pool_size = (max_rps × avg_latency_ms) / 1000`. At 100K RPS with 1ms latency: `100K × 0.001 = 100` connections per Redis node.

7. **Monitor slow log regularly.** `CONFIG SET slowlog-log-slower-than 10000` (10ms). `SLOWLOG GET 10` shows the 10 slowest recent commands. A full LRANGE, SMEMBERS, or KEYS on large data structures will appear here.

8. **Test failover scenarios quarterly.** Sentinel failover, Cluster node failure, and network partition behavior should be tested in staging under realistic load. Untested failover = unknown failover.

9. **Use Redis Cluster for datasets > 25 GB or write throughput > 50K RPS.** Single-node Redis is simpler but hard to scale without downtime. Cluster mode allows live horizontal scaling.

10. **Implement circuit breakers around all cache interactions.** If Redis is unavailable, fallback to direct DB access with reduced throughput (degraded mode). Never let cache failure cause total service failure.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Primary database vs cache** — A *primary database* is where data permanently and officially lives (also called the system of record). A cache is a disposable copy-holder: a Redis restart without persistence leaves it empty. *Backups* are separate saved copies to restore from. *Persistence* is saving memory contents to disk. *(Explained in sections 7 and 1.)*

**Business data** — Information the company must not lose: user accounts, order history.

**TTL and the `EX` parameter** — `SET key value EX 300` stores a value with a 300-second TTL; without `EX` the key lives until evicted or deleted. Under *memory pressure* (memory nearly full), Redis evicts keys according to the eviction policy. *(Section 6.)* *Staleness tolerance* means how long out-of-date data is acceptable for this kind of data.

**Compression (gzip, LZ4)** — Shrinking data by encoding repeated patterns compactly, for example turning 100 KB of JSON into 10 KB. *gzip* compresses better; *LZ4* is faster. Decompressing costs a little CPU (about 1 ms here) but saves memory and network. *JSON blob* is explained in section 6.

**`MULTI/EXEC` transaction** — A Redis feature that runs a group of commands as one unit. It is atomic only inside Redis; it cannot also include a change to PostgreSQL. A crash after `UPDATE products` and before `redis.delete(key)` leaves them out of step.

**Compensating logic** — Extra code that repairs or reverses a half-done operation (for example retrying a failed cache delete). *CDC* is the cleaner fix. *(Explained in section 9.)*

</details>

1. **Using Redis as a database without persistence.** Storing critical business data (user accounts, order history) in Redis with no persistence and no backups. Redis restart = total data loss. Redis is a *cache* with optional persistence, not a primary database.

2. **Not setting TTLs.** Caching data with `SET key value` (no `EX` parameter) causes keys to live forever, consuming memory until Redis evicts them under memory pressure. Always set TTLs appropriate to the data's staleness tolerance.

3. **Caching large objects without compression.** Storing 100 KB JSON blobs in Redis directly. At 1 million keys, this consumes 100 GB RAM unnecessarily. Compress with gzip or LZ4 before storing: 100 KB → 10 KB = 10x capacity improvement. Decompress on read (CPU cost: ~1ms, negligible vs. network RTT).

4. **Using MULTI/EXEC as transactions for cache-database consistency.** Redis MULTI/EXEC provides atomicity within Redis, but not across Redis + database. A failure between `UPDATE products` and `redis.delete(key)` leaves them inconsistent. This is not solvable with Redis transactions alone — use CDC or compensating logic.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Invalidate-on-write and the dual-write race** — After a database write, delete the cached key; but the cache and database are two writes that other writers can interleave with. *(Both explained in section 9.)*

**Versioned writes and CDC** — Two fixes from section 9: reject older versions, or derive invalidation from the database's change log.

**Performance model / capacity model** — A calculation of how much traffic a system can handle. *Steady-state* means the normal, settled condition. The mistake is assuming the cache always hits; at a restart, deployment or mass expiry, misses approach 100% for a moment. *The database must be sized for that peak*, not the happy case.

**Cache miss rate** — Fraction of requests that miss: 100% minus the hit rate.

**L1 cache as a reliability mechanism** — An in-process cache is not just a speed-up: it shields Redis from hot-key overload. But it needs explicit bounds (a maximum number of entries and a TTL) or it can grow until the application runs out of memory (*OOM*). *(L1 explained in section 5.)*

**Read replicas and replication lag** — Reading from a replica spreads the load, but replicas may be 10–500 ms behind, so a user may not see what they just wrote. *(Explained in section 10.)* *Read-your-writes consistency* means you always see your own changes; for it, read from the *primary*.

</details>

1. **Implementing invalidate-on-write without addressing the dual-write race.** Adding cache invalidation after DB writes but not handling the race where another writer's invalidation happens between your DB write and your cache delete. Fixing this requires versioned writes or CDC.

2. **Not accounting for cache stampede in performance models.** Calculating system capacity assuming cache always hits. During restart, deploy, or TTL mass-expiry, the cache miss rate approaches 100% momentarily. The DB must be sized for this peak, not steady-state cache-hit throughput.

3. **Treating L1 local cache as a performance optimization instead of a reliability mechanism.** Adding L1 cache "for speed" but not recognizing it protects Redis from hot key saturation. Without L1 limits (max size, TTL), the L1 cache can grow unboundedly and cause application OOM. Define explicit bounds.

4. **Ignoring replication lag in read-from-replica patterns.** Routing reads to Redis replicas for load distribution, then not accounting for replication lag. After a write, reads from replicas may see stale data for 10-500ms. For use cases where read-your-writes consistency matters (e.g., user updates their own profile), always read from primary.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a system's design that does not prove a bug but suggests something is wrong, like a funny smell in a kitchen.

**Cache hit rate** — The share of requests answered from the cache. Below 80% often means the cache is not populated well, TTLs are too short, or the data is not cacheable. Adding capacity will not help until you know why.

**No TTL on any key** — Without TTLs, entries live forever, memory grows without limit and stale answers persist. The TTL is the final safety net on consistency.

**Warming the entire database / lazy loading / top-N** — *Cache warming* pre-loads data. Loading all of it delays deployments and fills the cache with rarely used data. *Lazy loading* fills the cache only when asked. *Top-N* means only the N most accessed items.

**Business-logic state in the cache: distributed lock, leader election, workflow state** — A *distributed lock* guarantees one holder at a time across machines; *leader election* picks one machine to be in charge; *workflow state* is progress through a multi-step process. If Redis evicts such a key under memory pressure, two machines may both believe they hold the lock. *(Locks explained in "2. Cache Stampede".)*

**Homogeneous TTL** — Using the same TTL for every kind of data. Descriptions that change weekly and inventory counts that change every second need different TTLs. An *inventory count* is how many units of a product are in stock.

</details>

- **Cache hit rate < 80%:** Either the cache is not being populated correctly, TTLs are too short, or the data access pattern is not suitable for caching. Investigate before adding more cache capacity.
- **No TTL on any cache keys:** Time-to-live is the last-resort consistency guarantee. Keys without TTLs grow unboundedly and serve stale data indefinitely.
- **Cache warming the entire database on startup:** Warming all data from DB before serving traffic blocks deployments for minutes-to-hours and doesn't focus cache resources on hot data. Use lazy loading (populate on first request) or targeted warming of top-N most-accessed items.
- **Storing business logic state in cache:** Using Redis as the source of truth for distributed locks, leader election, or workflow state without compensating for cache eviction. If Redis evicts the lock key due to memory pressure, two processes simultaneously hold the lock.
- **Homogeneous TTL across all data types:** Product descriptions (change weekly) should not have the same TTL as inventory counts (change per-second). TTL must match the data's change frequency and staleness tolerance.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer / architectural vs implementation** — A principal engineer is a very senior engineer. *Architectural* decisions concern the overall design and long-term consequences; *implementation-level* decisions concern the code details.

**Liability** — Something that costs more than it gives. A cache becomes a liability when the effort of keeping it correct outweighs the speed it brings.

**Operational complexity / deployment coordination** — The extra work of running, monitoring and releasing a system with more moving parts.

**SLO and error budget** — An *SLO* (Service Level Objective) is a measurable target for a service, such as "99.9% of requests succeed". The *error budget* is the permitted amount of failure (0.1%). Teams track these separately for each component such as the cache.

**Break-even and read-to-write ratio** — The *break-even point* is where a thing starts to pay off. The *read-to-write ratio* is reads per write; the text's rule of thumb is about 20 reads per write. This is a heuristic, not an exact law.

**Circuit breaker open / degraded throughput** — With the breaker *open* the cache is bypassed and the database serves traffic at a fraction of normal rate (10–20%). The database must therefore be sized for a world without a cache. *(Explained in "Scenario 1" and "Production Considerations".)*

**Invalidation strategy audit** — A review listing for each cached item: what changes it, how fast the cache must reflect changes, how bad a stale read is (*blast radius*: how much damage one failure causes), and who owns the invalidation code.

**Purpose-built cache** — A cache built for one data model. Examples: *graph traversal* (Facebook TAO, section "Real-World Example"), *inverted indexes* (the lookup tables search engines use to map each word to the documents containing it), *columnar access* (data stored column by column, typical of analytics), and *hierarchical aggregations* (totals rolled up by group, such as sales by region by month). The payoff the text cites is 10–100 times better efficiency.

**Consistency, latency, complexity trade-off / "no free lunch"** — You cannot improve all three at once. TTL accepts staleness for simplicity; CDC achieves near-real-time consistency with infrastructure cost; synchronous write-through achieves strong consistency with slower writes. *"No free lunch"* means every benefit has a cost.

**Distributed systems problem** — Cache consistency is the general problem of copies on several machines agreeing; it is not specific to caches.

</details>

The principal engineer's cache decisions are architectural, not implementation-level. Here are the questions at that level:

**When does the cache become a liability?**  
Caches add operational complexity (invalidation, stampede protection, deployment coordination), serve stale data (bounded by TTL or invalidation latency), and require separate SLOs and error budget tracking. The breakeven point is approximately 20x read-to-write ratio. Below that, the complexity of maintaining cache consistency may exceed the performance benefit.

**How do you design for cache failure as a primary failure mode?**  
Many systems are designed assuming cache availability. The correct posture: the database must be able to serve production traffic at 10-20% of normal throughput without the cache (circuit breaker open). This means the database must be provisioned for cache-absent load, not just cache-hit load. Most engineering teams discover this only during their first major cache failure.

**What is your invalidation strategy audit?**  
For every cached entity, answer: (1) What changes this data? (2) How quickly does the cache need to reflect changes? (3) What is the blast radius of a stale read? (4) Who owns the invalidation logic? A surprising number of production systems have no documented answers to these questions for significant portions of their cached data.

**When should you build a purpose-built cache instead of using Redis/Memcached?**  
When your access patterns have strong domain semantics that generic key-value caches cannot express efficiently: graph traversal (Facebook TAO), inverted indexes (search caches), columnar access (analytics result caches), or hierarchical aggregations (reporting caches). The cost of a purpose-built cache is high (engineering time, operational overhead). The payoff is 10-100x better resource efficiency and correctness guarantees that generic caches cannot provide.

**Cache consistency is a distributed systems problem, not a cache problem.**  
Every cache consistency strategy is ultimately a trade-off between consistency, latency, and complexity. TTL accepts bounded staleness for simplicity. CDC achieves near-real-time consistency at infrastructure cost. Synchronous write-through achieves strong consistency at write latency cost. There is no free lunch. The principal engineer chooses the strategy by examining the business requirement for staleness tolerance, not by defaulting to "what Redis supports."

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or document where engineers examine a design and ask hard questions to find weaknesses before building. These questions are study prompts for that skill.

**Catalog, reads/second, updates/day** — A *product catalog* is the list of products with their details. "2 million product reads per second" is 2,000,000 RPS (explained in "Why This Matters"). "10,000 updates per day" is a very low write rate, so reads vastly outnumber writes.

**Staleness requirement ("accurate within 30 seconds")** — The maximum allowed age of out-of-date data. It guides the TTL and invalidation choice. *(Bounded staleness explained in section 1.)*

**p99 latency spikes every 60 minutes** — Recurring slow moments at a regular interval. *(p99 explained in "Scenario 2".)* A regular schedule hints at a periodic background task. Typical suspects are a Redis *snapshot* (RDB) that forks the process, an AOF rewrite, or a job that expires or reloads many keys together. You would diagnose by lining up the spike times with logs and Redis `INFO` statistics.

**L1 in-process cache parameters** — The key settings are maximum size, TTL, and what is cached; misconfiguring them causes memory exhaustion, stale data, or no relief for Redis. *(Explained in section 5.)*

**Dual-write race with concurrent writers** — *(Explained in section 9.)* Two mitigations asked for: versioned writes and CDC (or invalidate-on-write).

**`trending:products` hot key** — A key named by convention, holding a 2 KB JSON array (a list written in JSON), read 1 million times per second and updated every 30 seconds. A multi-layer answer combines an in-process L1 with a short TTL, key salting, and possibly refresh-ahead. *(All in section 5.)*

**CDC in a microservices architecture** — A *microservice* is a small independent program that owns one business capability (Service A, Service B). The question: Service A writes to PostgreSQL, Service B's Redis must be invalidated. *(CDC explained in section 9.)* Operational risks asked about: lag, connector failure, replication slot backlog, ordering.

**Redis Cluster vs single instance with replicas** — Cluster shards data over several primaries; a single instance with replicas has one writer. Factors: dataset size (10 GB), write throughput (50,000 writes/s), read throughput (500,000 reads/s). *(Section 10.)*

**`noeviction` with no TTL on sessions** — Sessions pile up forever and Redis refuses writes once full. *Session data* is information about a logged-in user's visit. Mitigations: set TTLs, raise memory, change eviction policy, and in the long run separate cache from persistent session storage. *(Eviction policies explained in section 6.)*

**XFetch β parameter and probabilistic guarantee** — β scales how early refreshing starts; larger β means earlier and more frequent early refreshes. *(Explained in "2. Cache Stampede".)* The question asks for the mathematical relationship.

**Hit rate dropping from 99.9% to 60%** — The miss rate goes from 0.1% to 40%, a 400-fold increase in database load. *Cascading effects* are chain reactions through dependent services. *Downstream services* are those that depend on the failing one.

</details>

1. You are designing a product catalog cache for an e-commerce platform. The catalog has 5 million products, with ~10,000 product updates per day (primarily pricing) and 2 million product reads per second. Product prices must be accurate within 30 seconds of an update. What invalidation strategy would you choose, and why? What TTL would you set?

2. A caching layer using Redis Cluster is experiencing p99 latency spikes of 500ms every 60 minutes, consistently. What is the most likely cause? How would you diagnose and fix it?

3. Your team wants to add a local in-process L1 cache to reduce Redis load. What are the three most important parameters to configure, and what are the consequences of misconfiguring each?

4. Describe the dual-write race condition in cache-aside pattern with concurrent writers. Under what conditions does it cause incorrect cache state, and for how long? What are two strategies to mitigate it?

5. Your Redis Cluster node is experiencing hot key contention on key `trending:products` which receives 1 million reads per second. The key holds a 2 KB JSON array updated every 30 seconds. Design a multi-layer solution that eliminates Redis saturation without sacrificing consistency beyond 30 seconds.

6. CDC-driven cache invalidation is proposed for a microservices architecture. Service A writes to PostgreSQL, and Service B's Redis cache needs to be invalidated on every A write. What are three operational risks of this approach, and how would you mitigate each?

7. You are asked to choose between Redis Cluster (3 primaries, 3 replicas) and a single Redis instance with replicas for a 10 GB dataset with 50K writes/second and 500K reads/second. What factors drive the decision? Which would you choose?

8. A team is storing user session data in Redis with `noeviction` policy and no TTLs on session keys. Sessions accumulate indefinitely. Redis runs out of memory. What are three immediate mitigations, and what is the long-term architectural fix?

9. Explain why XFetch is probabilistically guaranteed to prevent stampedes while naive TTL guarantees stampedes at scale. What is the mathematical relationship between the XFetch β parameter and stampede prevention probability?

10. Your system serves data at 99.9% cache hit rate normally. After a deployment that doubles the number of cache keys (new feature), the hit rate drops to 60%. Describe the cascading effects on the database, application response times, and downstream services. How would you prevent this during future deployments?

---

## Visual/Animation Specification

### Animation 1: XFetch Probabilistic Early Expiration

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an interactive picture someone could build to teach the idea. It says what is on screen, what the viewer can change and what to observe.

**X-axis and Y-axis** — The horizontal and vertical lines of a graph. Here the X-axis is time left until expiry (300 s at the left, 0 at the right) and the Y-axis is the probability that XFetch triggers an early refresh.

**Probability curve** — A line showing how a chance changes. It starts near zero and rises sharply as expiry nears.

**Slider for β and δ** — A draggable control. *β (beta)* is the aggressiveness knob; *δ (delta)* is the rebuild time. Higher β or δ makes the early window wider (the curve moves left). *(Explained in "2. Cache Stampede".)*

**Simulated requests as dots** — 1,000 pretend requests, colour-coded: green means cache hit, yellow means an XFetch early recompute, red means a miss after real expiry.

**Counter "DB queries without XFetch: 1000, with: 3"** — A live comparison of database queries in the two designs.

**TTL** — The cache countdown. *(Explained in "Why This Matters".)*

</details>

An interactive timeline visualization showing:
- X-axis: Time remaining until key expiry (from 300s on left to 0 on right)
- Y-axis: Probability that XFetch triggers early recomputation
- A curve showing exponentially increasing probability as TTL approaches 0
- Interactive slider for β (0.1 to 5.0): higher β = more aggressive early expiration = curve shifts left
- Interactive slider for δ (0.01s to 1.0s): higher δ (slower compute) = wider early expiration window
- Animation: 1000 simulated requests shown as dots, colored green (cache hit), yellow (XFetch early recompute), red (expired miss)
- Counter showing: "DB queries without XFetch: 1000, DB queries with XFetch: 3"

### Animation 2: Cache Stampede vs. Protected Recovery

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Split-screen simulation** — A screen divided in two to show the unprotected system next to the protected one under identical conditions.

**Particle stream** — Many small moving dots, each representing a request, flowing from clients toward the cache and database.

**Naive TTL cache vs XFetch-protected** — Unprotected expiry causes every request to hit the database at once. XFetch causes one or two to refresh early. *(Both explained in "2. Cache Stampede".)*

**Database node turns red / overloads / queue / timeouts** — The visual cues for a database at its limit: requests pile up (*queue*) and time out. *(Explained in section 2.)*

**Timeline slider (scrub)** — A control to drag back and forth through time in the animation.

**Metrics panel: p50/p99, QPS, error rate** — *p50* and *p99* are percentile response times (see "Scenario 2"), *DB QPS* is database queries per second, and *error rate* is the fraction of requests that fail. "Real-time" means they update as the animation plays.

</details>

Split-screen simulation:
- Left: Naive TTL cache. Show 5000 concurrent requests as particle stream. At expiry, all particles simultaneously hit the database node (turns red), database overloads, particles queue up, timeouts appear.
- Right: XFetch-protected cache. Same 5000 particles. As expiry approaches, 1-2 particles probabilistically trigger early recompute (small green flash). Key is refreshed. All 5000 particles continue flowing smoothly. Database shows zero spike.
- Timeline slider to scrub through the event
- Metrics panel: Request latency p50/p99, DB QPS, Error rate — updating in real-time during animation

---

## Hands-On Tutorial: Production-Ready Multi-Tier Cache

### Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Command line / shell / terminal** — A text window where you type commands to the computer instead of clicking. Lines beginning with `#` are *comments*: notes for humans that the computer ignores.

**`pip install`** — `pip` is Python's package installer. `pip install redis==5.0.1` downloads the library named `redis` at exactly version 5.0.1 (`==` pins the version so results are repeatable). The `\` at the end of a line means the command continues on the next line.
- *Packages:* `redis` lets Python talk to Redis; `pybloom-live` provides Bloom filters; `prometheus-client` lets a program publish numbers (metrics) to *Prometheus*, a popular monitoring system.

**Dependency** — A piece of outside code your program needs in order to work.

**Docker, container, image** — *Docker* is a tool that runs programs inside *containers*: sealed, lightweight, self-contained environments that behave the same on any computer. An *image* is the recipe/package a container is started from. `redis:7.2-alpine` is the official Redis image, version 7.2, built on *Alpine*, a very small Linux. *Linux* is a widely used operating system for servers.

**`docker run -d --name redis-demo -p 6379:6379 redis:7.2-alpine redis-server --maxmemory 256mb --maxmemory-policy allkeys-lfu`** — Start a container. `-d` runs it in the background (*detached*). `--name redis-demo` gives it a friendly name. `-p 6379:6379` connects port 6379 of your computer to port 6379 inside the container (a *port* is a numbered door used by network programs; 6379 is Redis's standard). Everything after the image name is the command run inside: `redis-server` starts Redis, `--maxmemory 256mb` limits data to 256 megabytes, and `--maxmemory-policy allkeys-lfu` evicts the least frequently used key when full. *(Policies explained in section 6.)*

**`redis-cli PING` → `PONG`** — A health check. You say `PING`; a working Redis replies `PONG`.

</details>

```bash
# Install dependencies
pip install redis==5.0.1 pybloom-live==4.0.0 \
    prometheus-client==0.19.0

# Start Redis (Docker)
docker run -d --name redis-demo \
  -p 6379:6379 \
  redis:7.2-alpine \
  redis-server --maxmemory 256mb --maxmemory-policy allkeys-lfu

# Verify
redis-cli PING
# PONG
```

### Complete Implementation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**What this code is** — A complete Python program that combines everything in the chapter: a small in-process cache (L1), Redis (L2), XFetch early refresh, a Bloom filter guard, jitter on TTLs, compression and monitoring counters. *(Each of these ideas was explained in sections 2–5.)*

**Docstring `"""..."""`** — A text description placed at the start of a file, class or function that documents what it does.

**`import` and `from ... import`** — Load outside code. `import json` loads tools for JSON text; `math` has maths functions; `random` random numbers; `time` clocks and pauses; `gzip` compression; `threading` tools for programs that do several things at once; `collections.OrderedDict` is a dictionary that remembers insertion order; `typing` provides names for type hints (`Optional[x]` means "x or nothing", `Callable` means "a function"); `redis` is the Redis client library; `prometheus_client` publishes monitoring numbers.

**Prometheus metrics: Counter, Histogram, Gauge** — *Prometheus* is a monitoring system. A *Counter* only goes up (hits, misses). A *Histogram* records how long things take, in buckets (latency). A *Gauge* can go up and down (current size). `Counter("cache_hits_total", "Cache hits", ["tier"])` makes a counter with a help text and a *label* called `tier` so values can be split by `l1` or `l2`. `.labels(tier="l1").inc()` adds 1 for that label. `with cache_latency.labels(op="l1_get").time():` measures how long the indented block takes.

**`class`, `__init__`, `self`** — A *class* is a blueprint for objects bundling data and functions. `__init__` runs when an object is made; `self` is the object itself; `self.max_size = max_size` stores a setting on the object. Parameters like `max_size: int = 10_000` have a type hint and a *default value* (underscores in numbers are just visual separators).

**L1Cache class** — An in-process LRU cache with TTL, built from `OrderedDict`. `self._cache` maps key → `(value, expiry)` (a *tuple*, a fixed pair). `threading.Lock()` is a *lock*: only one thread at a time may hold it, so two threads cannot corrupt the cache while changing it. `with self._lock:` takes the lock for the indented block and releases it automatically. `if key not in self._cache: return None` returns "nothing" for a miss. `time.time()` returns the current time in seconds. `del self._cache[key]` removes an entry. `self._cache.move_to_end(key)` marks it most recently used. `self._cache.popitem(last=False)` removes the oldest (least recently used) entry. `while len(self._cache) > self.max_size:` keeps removing until under the size limit; that is the *bound* that prevents out-of-memory. `ttl = ttl or self.default_ttl` uses the default when no TTL is given. `.pop(key, None)` removes without error if missing. *Note:* `Optional[any]` should strictly be `Optional[Any]` from `typing`; lowercase `any` is a built-in function, though Python does not complain at run time.

**SimpleBloomFilter class** — A hand-made Bloom filter. `self.num_bits = int(-capacity * math.log(error_rate) / (math.log(2) ** 2))` applies the sizing formula from section 3 (`**` is power, `math.log` the natural logarithm). `self.num_hashes` is the number of hash functions. `bytearray(n)` creates a block of n modifiable bytes, used as a row of bits (`num_bits // 8 + 1` bytes; `//` is whole-number division).
- `_get_bit_positions(item)`: for `i` in range of the number of hashes, compute `hashlib.md5(f"{item}:{i}".encode()).hexdigest()` (a fingerprint of the item with the number `i` mixed in), convert to a number and take `% self.num_bits` (remainder) to get a bit position. *Hashing* and *modulo* were explained in sections 3 and 8. `.encode()` turns text into bytes.
- `add`: `byte_index, bit_index = pos // 8, pos % 8` finds which byte and which bit within it; `self.bit_array[byte_index] |= (1 << bit_index)` switches that bit on (`<<` shifts a 1 left by `bit_index` places; `|=` is bitwise OR-assign, "turn on without disturbing the others").
- `might_contain`: `self.bit_array[byte_index] & (1 << bit_index)` tests whether the bit is on (`&` is bitwise AND); if any bit is off, return `False` (definitely absent), otherwise `True` (probably present). *(`import hashlib` inside the function works but is normally placed at the top.)*

**MultiTierCache class** — Ties it together.
- Constructor settings: `l1_max_size`, `l1_ttl`, `l2_base_ttl`, `l2_jitter`, `xfetch_beta`, `bloom_capacity`, `compress_threshold_bytes` (compress values larger than 1 KB).
- `_jittered_ttl`: base TTL plus a random number between -jitter and +jitter. *(Jitter explained in section 4.)*
- `_compress`: if data is bigger than the threshold, `gzip.compress(data, compresslevel=6)` shrinks it (level 1–9: higher is smaller but slower); it keeps the compressed version only if it is actually smaller and marks it by prefixing `b"\x1f\x8b"`, the two *magic bytes* gzip files start with (`\x1f\x8b` is hexadecimal notation for two bytes). `_decompress` checks for that prefix: `data[:2] == b"\x1f\x8b"`, a *slice* of the first two bytes. (The compressed data already starts with those same bytes, so the extra prefix is redundant but harmless.)
- `_xfetch_should_recompute(expiry, delta)`: `remaining = expiry - time.time()`; if no time remains return `True`; otherwise `threshold = delta * beta * (-math.log(random.random()))` and recompute when `remaining < threshold`. *(The XFetch formula is explained in section 2.)*
- `get(key, entity_type)`: step 1, if the Bloom filter says "definitely not present", count a reject and return `None`. Step 2, look in L1. Step 3, look in Redis: `pipe = self.redis.pipeline(transaction=False)` then `pipe.get(key)` and `pipe.get(f"{key}:xmeta")` fetch the value and its XFetch metadata in one trip (`l2_value, xmeta_raw = pipe.execute()` unpacks the two results). If the metadata says "not yet time to refresh early", decompress and parse the value (`json.loads`), put it in L1 and return it. If there is no metadata, serve as-is. Otherwise count an L2 miss and return `None`, meaning the caller must fetch from the database.
- `set(key, value, entity_type, compute_time)`: compute a jittered TTL and an absolute expiry time; store in L1 (`min(10, ttl)`: never longer than 10 s); serialise with `json.dumps(value).encode()`; compress; build the metadata dictionary `{"delta": ..., "expiry": ...}`; write both Redis keys inside `pipeline(transaction=True)` (a `MULTI/EXEC` block) using `setex` (value with TTL); the metadata is kept 30 seconds longer than the value ("meta outlives value slightly"); finally register the key in the Bloom filter.
- `delete(key)`: remove from L1 and from Redis (value and metadata). *(Invalidation across all tiers.)*
- `get_or_compute(key, compute_fn, entity_type)`: try `get`; on a miss, call `compute_fn()` (a function passed in as an argument), time how long it took (`compute_time`, the δ for XFetch) and store the result if it is not `None`. The comment says it does **not** merge simultaneous misses; use *singleflight* (section 2) for that.
- `-> Optional[any]`, `Callable`, `entity_type: str = "default"`: type hints and defaults, as above.

**Demo function `simulate_cache_workload`** — `redis.Redis(host="localhost", port=6379, db=0)` connects to the local Redis (`db=0` is its first numbered database). `list(range(1, 10_001))` makes the list 1..10,000. `cache.bloom.add(f"product:{pid}")` fills the filter. `def fake_db_fetch(product_id: int) -> dict:` pretends to be a database: `time.sleep(0.050)` waits 50 ms, then returns a dictionary with a random price (`round(random.uniform(9.99, 999.99), 2)` picks a decimal in that range and rounds to 2 places). The loop `for i in range(500):` simulates 500 requests: `random.random() < 0.8` is true 80% of the time, then `random.choice(valid_ids[:100])` picks a "hot" product among the first 100 (`[:100]` is a slice); otherwise `random.randint(1_000_000, 9_999_999)` picks an ID that does not exist (a penetration attempt). `continue` skips to the next loop round. `lambda: fake_db_fetch(product_id)` wraps the call as a function with no arguments. `stats` is a dictionary of counters, `stats['bloom_rejects'] += 1` adds one. `r.dbsize()` returns the number of keys in Redis. `if __name__ == "__main__": simulate_cache_workload()` means "run the demo only when this file is started directly".

**Comment banners `# ─────`** — Just decorative lines separating the sections of the file.

</details>

```python
"""
Production-ready multi-tier cache implementation demonstrating:
- L1 in-process cache (with bounded size + TTL)
- L2 Redis cache (with jitter + compression)
- XFetch stampede prevention
- Bloom filter penetration guard
- Prometheus metrics
"""

import json
import math
import random
import time
import gzip
import threading
from collections import OrderedDict
from typing import Optional, Callable

import redis
from prometheus_client import Counter, Histogram, Gauge

# ─────────────────────────────────────────────────────────────────────────────
# Metrics
# ─────────────────────────────────────────────────────────────────────────────
cache_hits = Counter("cache_hits_total", "Cache hits", ["tier"])
cache_misses = Counter("cache_misses_total", "Cache misses", ["tier"])
cache_latency = Histogram("cache_operation_seconds", "Cache operation latency", ["op"])
bloom_rejects = Counter("bloom_filter_rejects_total", "Bloom filter rejects")

# ─────────────────────────────────────────────────────────────────────────────
# L1 In-Process LRU Cache
# ─────────────────────────────────────────────────────────────────────────────
class L1Cache:
    """
    Thread-safe in-process LRU cache with TTL.
    Bounded by max_size to prevent OOM.
    """
    
    def __init__(self, max_size: int = 10_000, default_ttl: int = 10):
        self.max_size = max_size
        self.default_ttl = default_ttl
        self._cache: OrderedDict = OrderedDict()  # key → (value, expiry)
        self._lock = threading.Lock()
    
    def get(self, key: str) -> Optional[any]:
        with self._lock:
            if key not in self._cache:
                return None
            value, expiry = self._cache[key]
            if time.time() > expiry:
                del self._cache[key]
                return None
            # Move to end (most recently used)
            self._cache.move_to_end(key)
            return value
    
    def set(self, key: str, value: any, ttl: Optional[int] = None):
        ttl = ttl or self.default_ttl
        with self._lock:
            if key in self._cache:
                self._cache.move_to_end(key)
            self._cache[key] = (value, time.time() + ttl)
            # Evict oldest if over capacity
            while len(self._cache) > self.max_size:
                self._cache.popitem(last=False)
    
    def delete(self, key: str):
        with self._lock:
            self._cache.pop(key, None)
    
    def size(self) -> int:
        with self._lock:
            return len(self._cache)


# ─────────────────────────────────────────────────────────────────────────────
# Simple Bloom Filter (in-process)
# ─────────────────────────────────────────────────────────────────────────────
class SimpleBloomFilter:
    """
    Simple Bloom filter for cache penetration prevention.
    In production, use RedisBloom module or pybloom_live.
    """
    
    def __init__(self, capacity: int = 1_000_000, error_rate: float = 0.001):
        self.capacity = capacity
        self.error_rate = error_rate
        # Calculate bit array size and hash count
        self.num_bits = int(-capacity * math.log(error_rate) / (math.log(2) ** 2))
        self.num_hashes = int((self.num_bits / capacity) * math.log(2))
        self.bit_array = bytearray(self.num_bits // 8 + 1)
        self._lock = threading.Lock()
    
    def _get_bit_positions(self, item: str) -> list[int]:
        import hashlib
        positions = []
        for i in range(self.num_hashes):
            digest = hashlib.md5(f"{item}:{i}".encode()).hexdigest()
            position = int(digest, 16) % self.num_bits
            positions.append(position)
        return positions
    
    def add(self, item: str):
        with self._lock:
            for pos in self._get_bit_positions(item):
                byte_index, bit_index = pos // 8, pos % 8
                self.bit_array[byte_index] |= (1 << bit_index)
    
    def might_contain(self, item: str) -> bool:
        """Returns False if DEFINITELY not in set. True if PROBABLY in set."""
        for pos in self._get_bit_positions(item):
            byte_index, bit_index = pos // 8, pos % 8
            if not (self.bit_array[byte_index] & (1 << bit_index)):
                return False
        return True


# ─────────────────────────────────────────────────────────────────────────────
# Multi-Tier Cache with XFetch
# ─────────────────────────────────────────────────────────────────────────────
class MultiTierCache:
    """
    Production-ready multi-tier cache implementing:
    - L1 in-process cache (0 µs access)
    - L2 Redis cache with compression (~200 µs access)
    - XFetch probabilistic stampede prevention
    - Bloom filter penetration guard
    - TTL jitter for avalanche prevention
    """
    
    def __init__(
        self,
        redis_client: redis.Redis,
        l1_max_size: int = 10_000,
        l1_ttl: int = 10,
        l2_base_ttl: int = 300,
        l2_jitter: int = 60,
        xfetch_beta: float = 1.0,
        bloom_capacity: int = 1_000_000,
        compress_threshold_bytes: int = 1024  # Compress values > 1KB
    ):
        self.redis = redis_client
        self.l1 = L1Cache(max_size=l1_max_size, default_ttl=l1_ttl)
        self.l2_base_ttl = l2_base_ttl
        self.l2_jitter = l2_jitter
        self.xfetch_beta = xfetch_beta
        self.bloom = SimpleBloomFilter(capacity=bloom_capacity)
        self.compress_threshold = compress_threshold_bytes
    
    def _jittered_ttl(self) -> int:
        return self.l2_base_ttl + random.randint(-self.l2_jitter, self.l2_jitter)
    
    def _compress(self, data: bytes) -> bytes:
        if len(data) > self.compress_threshold:
            compressed = gzip.compress(data, compresslevel=6)
            if len(compressed) < len(data):
                return b"\x1f\x8b" + compressed  # Magic header: gzip
        return data
    
    def _decompress(self, data: bytes) -> bytes:
        if data[:2] == b"\x1f\x8b":
            return gzip.decompress(data[2:])
        return data
    
    def _xfetch_should_recompute(
        self, expiry: float, delta: float
    ) -> bool:
        """XFetch probabilistic early expiration check."""
        remaining = expiry - time.time()
        if remaining <= 0:
            return True  # Already expired
        threshold = delta * self.xfetch_beta * (-math.log(random.random()))
        return remaining < threshold
    
    def get(self, key: str, entity_type: str = "default") -> Optional[any]:
        # Step 1: Bloom filter — reject non-existent keys immediately
        bloom_key = f"{entity_type}:{key}"
        if not self.bloom.might_contain(bloom_key):
            bloom_rejects.inc()
            return None
        
        # Step 2: L1 cache (in-process)
        with cache_latency.labels(op="l1_get").time():
            l1_value = self.l1.get(key)
        if l1_value is not None:
            cache_hits.labels(tier="l1").inc()
            return l1_value
        cache_misses.labels(tier="l1").inc()
        
        # Step 3: L2 Redis cache with XFetch
        with cache_latency.labels(op="l2_get").time():
            pipe = self.redis.pipeline(transaction=False)
            pipe.get(key)
            pipe.get(f"{key}:xmeta")
            l2_value, xmeta_raw = pipe.execute()
        
        if l2_value is not None:
            # Check XFetch early expiration
            if xmeta_raw:
                xmeta = json.loads(xmeta_raw)
                if not self._xfetch_should_recompute(
                    expiry=xmeta["expiry"],
                    delta=xmeta["delta"]
                ):
                    # Cache is valid, no early recomputation needed
                    value = json.loads(self._decompress(l2_value))
                    self.l1.set(key, value)
                    cache_hits.labels(tier="l2").inc()
                    return value
            else:
                # No XFetch metadata: serve as-is (for backward compat)
                value = json.loads(self._decompress(l2_value))
                self.l1.set(key, value)
                cache_hits.labels(tier="l2").inc()
                return value
        
        cache_misses.labels(tier="l2").inc()
        return None  # Full cache miss — caller must fetch from DB and call set()
    
    def set(
        self,
        key: str,
        value: any,
        entity_type: str = "default",
        compute_time: float = 0.0  # Time taken to compute this value (for XFetch)
    ):
        """Store value in both L1 and L2 cache."""
        ttl = self._jittered_ttl()
        expiry = time.time() + ttl
        
        # L1 set
        self.l1.set(key, value, ttl=min(10, ttl))
        
        # L2 Redis set with compression and XFetch metadata
        serialized = json.dumps(value).encode()
        compressed = self._compress(serialized)
        
        xmeta = json.dumps({
            "delta": compute_time,
            "expiry": expiry
        })
        
        pipe = self.redis.pipeline(transaction=True)
        pipe.setex(key, ttl, compressed)
        pipe.setex(f"{key}:xmeta", ttl + 30, xmeta)  # meta outlives value slightly
        pipe.execute()
        
        # Register in Bloom filter
        self.bloom.add(f"{entity_type}:{key}")
    
    def delete(self, key: str):
        """Invalidate key from all tiers."""
        self.l1.delete(key)
        pipe = self.redis.pipeline(transaction=False)
        pipe.delete(key)
        pipe.delete(f"{key}:xmeta")
        pipe.execute()
    
    def get_or_compute(
        self,
        key: str,
        compute_fn: Callable,
        entity_type: str = "default"
    ) -> any:
        """
        Cache-aside with XFetch: get from cache or compute from source.
        Handles full cache miss by calling compute_fn() and caching result.
        Does NOT deduplicate concurrent misses (use singleflight for that).
        """
        cached = self.get(key, entity_type)
        if cached is not None:
            return cached
        
        # Cache miss: compute value and measure time (for XFetch δ)
        start = time.time()
        value = compute_fn()
        compute_time = time.time() - start
        
        if value is not None:
            self.set(key, value, entity_type=entity_type, compute_time=compute_time)
        
        return value


# ─────────────────────────────────────────────────────────────────────────────
# Demo / Integration Test
# ─────────────────────────────────────────────────────────────────────────────
def simulate_cache_workload():
    r = redis.Redis(host="localhost", port=6379, db=0)
    
    cache = MultiTierCache(
        redis_client=r,
        l1_max_size=1000,
        l1_ttl=5,
        l2_base_ttl=30,
        l2_jitter=10,
        xfetch_beta=1.0,
        bloom_capacity=100_000
    )
    
    # Pre-populate Bloom filter with "valid" product IDs
    valid_ids = list(range(1, 10_001))  # Products 1-10000 exist
    for pid in valid_ids:
        cache.bloom.add(f"product:{pid}")
    
    # Simulate mixed read workload
    stats = {"l1_hits": 0, "l2_hits": 0, "db_hits": 0, "bloom_rejects": 0}
    
    def fake_db_fetch(product_id: int) -> dict:
        time.sleep(0.050)  # Simulate 50ms DB query
        return {
            "id": product_id,
            "name": f"Product {product_id}",
            "price": round(random.uniform(9.99, 999.99), 2)
        }
    
    print("Running 500 simulated requests...")
    
    for i in range(500):
        # 80% valid products, 20% non-existent (penetration attempt)
        if random.random() < 0.8:
            product_id = random.choice(valid_ids[:100])  # Hot 100 products
        else:
            product_id = random.randint(1_000_000, 9_999_999)  # Non-existent
        
        key = str(product_id)
        entity_type = "product"
        
        # Check Bloom filter manually to count stats
        if not cache.bloom.might_contain(f"{entity_type}:{key}"):
            stats["bloom_rejects"] += 1
            continue
        
        result = cache.get_or_compute(
            key=key,
            compute_fn=lambda: fake_db_fetch(product_id),
            entity_type=entity_type
        )
    
    print(f"\nCache Statistics:")
    print(f"  Bloom filter rejects: {stats['bloom_rejects']}")
    print(f"  L1 size: {cache.l1.size()} entries")
    print(f"  Redis keys: {r.dbsize()}")

if __name__ == "__main__":
    simulate_cache_workload()
```

### Running the Tutorial

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shell commands** — Typed instructions to the computer. `#` starts a comment.

**`docker run ...`** — Starts a Redis container with a memory limit and eviction policy. *(All flags explained in the "Prerequisites" subsection of the tutorial.)*

**`python cache_demo.py`** — Runs the Python program saved in a file named `cache_demo.py` (the demo code from the previous step).

**`redis-cli monitor | head -50`** — `monitor` prints every command Redis receives, live. The vertical bar `|` is a *pipe*: it sends one command's output to the next command. `head -50` shows only the first 50 lines, then stops. *(Note: `monitor` slows Redis down, so use it only briefly and never on a busy production server.)*

**`redis-cli info memory` / `info stats`** — `INFO` sections print statistics: memory use, and request statistics including `keyspace_hits` (reads that found a key) and `keyspace_misses` (reads that did not).

**`| grep keyspace`** — `grep` filters text, showing only lines that contain the word `keyspace`.

**Hit rate formula `X / (X + Y)`** — Hits divided by total lookups (hits + misses). With 900 hits and 100 misses: 900 ÷ 1,000 = 0.9 or 90%.

**`redis-cli slowlog get 10`** — Shows the ten most recent slow commands. *(Explained in "Production Considerations".)*

**`redis-cli object encoding product:42`** — Shows which internal layout (`int`, `embstr`, `raw`, `listpack`...) the key uses. *(Section 6.)*

**`redis-cli info memory | grep mem_fragmentation_ratio`** — Prints only the fragmentation ratio line. *(Explained in section 7.)*

**Keyspace** — All the keys stored in Redis.

</details>

```bash
# Start Redis
docker run -d --name redis-demo -p 6379:6379 redis:7.2-alpine \
  redis-server --maxmemory 128mb --maxmemory-policy allkeys-lfu

# Run the cache simulation
python cache_demo.py

# Monitor Redis during the run
redis-cli monitor | head -50    # Watch real-time commands
redis-cli info memory           # Check memory usage
redis-cli info stats            # Check hit rate

# Check Redis keyspace hits/misses
redis-cli info stats | grep keyspace
# keyspace_hits: X
# keyspace_misses: Y
# Hit rate = X / (X + Y)

# Check slow log for any slow commands
redis-cli slowlog get 10

# Check memory encoding of a key
redis-cli object encoding product:42

# Monitor fragmentation
redis-cli info memory | grep mem_fragmentation_ratio
```

---

## Exercises

### Conceptual Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question to test your understanding. "Conceptual" exercises ask you to reason with ideas and rough numbers rather than to write code.

**Cache stampede at 100,000 RPS (exercise 1)** — RPS = requests per second. A cached key with a 60-second TTL that costs 200 ms to recompute leaves a *window* (200 ms) during which every arriving request still misses. Without protection, the number of simultaneous database queries is roughly the request rate × the recompute time: 100,000 × 0.2 s = 20,000 at once. With XFetch (β = 1.0) a refresh starts a little early so that only a handful of requests need to recompute. *(Stampede, XFetch, δ and β are explained in section 2.)*

**Avalanche probability (exercise 2)** — One million keys all given TTL = 3,600 s at the same moment expire together. If each miss triggers one database query, the database sees a huge instant spike. *Jitter* (a random ±X seconds added to each TTL, see section 4) spreads the expirations across a 2X-second window, so the peak rate is about (number of keys) ÷ (2X seconds). You are asked how large X must be to keep that peak under 1,000 QPS (queries per second).

**Bloom filter over capacity (exercise 3)** — A *Bloom filter* is sized for a number of items n and an error rate p (see section 3). If more than n items are inserted, more bits are switched on, so more "not present" checks find all bits on by accident: the *false-positive rate* rises. The standard estimate is $p \approx (1 - e^{-kn/m})^k$, where $m$ is the number of bits, $k$ the number of hash functions and $e$ is Euler's number (about 2.718). The *operational impact* is more requests passing the guard and reaching the database, so the filter must be rebuilt larger.

**Encoding threshold impact (exercise 4)** — Redis stores a hash compactly (*listpack*) up to `hash-max-listpack-entries` fields and in a bigger *hashtable* beyond that. With 130 fields and a limit of 128, each hash is stored as a hashtable. Raising the limit to 150 makes them listpack again, cutting memory, but at the cost of slower operations on big listpacks (they are scanned linearly and rewritten as a block on updates) and more CPU. *(Explained in section 6.)*

**Multi-tier consistency (exercise 5)** — A request can see stale data until every tier has dropped the old value. The *worst case* adds the delay before invalidation starts (CDC lag, about 500 ms) and the time an L1 copy lives (10 s), because an L1 copy fetched just before invalidation is not touched by the invalidation (it is only in that server's memory) and lasts its full TTL. *(CDC and L1/L2 explained in sections 9 and 5.)* The question asks you to work out the maximum and the scenario that produces it.

**Quantity words** — *Maximum duration* is the longest possible delay. A *scenario* is a specific sequence of events.

</details>

1. **Stampede analysis:** A cache serves 100,000 RPS. The cached key has a 60-second TTL and costs 200ms to recompute from the database. Without XFetch, how many simultaneous DB queries will the cache stampede generate at expiry? With XFetch (β=1.0), approximately how many?

2. **Avalanche probability:** A service caches 1 million keys, all set with TTL=3600s at the same time during a batch pre-warming operation. If the service processes 200,000 requests/second and each cache miss triggers one DB query, what DB query rate will occur at TTL expiry? How much jitter (±X seconds) would reduce the peak DB query rate to below 1,000 QPS?

3. **Bloom filter trade-offs:** A Bloom filter is sized for 10 million products with a 0.1% false positive rate. The product catalog grows by 20% to 12 million products without the filter being rebuilt. What happens to the false positive rate? What is the operational impact?

4. **Encoding threshold impact:** A service stores 5 million Redis hashes, each with 130 fields of 32-byte values. The `hash-max-listpack-entries` threshold is 128. What happens to memory consumption if the threshold is raised to 150? What are the trade-offs of this configuration change?

5. **Multi-tier cache consistency:** A system uses L1 (10s TTL) + L2 Redis (300s TTL) + CDC invalidation (500ms lag). A product price is updated in the database. What is the maximum duration that a request may see the stale price? In which scenario is the maximum duration reached?

### Architecture Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture exercise** — A design task: you sketch components and explain your reasoning rather than calculating one number.

**Rate limiter** — A mechanism that restricts how many requests a user may make in a period (for example 100 per minute) to prevent abuse. A *counter* tracks how many requests each user has made.

**Sliding window** — A rate-limiting method counting requests in the last 60 seconds *continuously* (the window moves with time), as opposed to a *fixed window* that resets on the minute and permits bursts at its edges. A common Redis design uses a *sorted set* (see section 6) per user holding request timestamps as scores: remove entries older than 60 s, count the rest, add the new one, all inside one Lua script so it is atomic. *(Lua explained in sections 7 and 9.)*

**Accurate within 5%** — A tolerance: the count may be off by at most 5%. It permits cheaper approximations such as splitting the window into small buckets.

**1 million unique user IDs / must not fail when a node fails** — A scale requirement and a *fault-tolerance* requirement (the system keeps working despite failures). It hints at Redis Cluster or Sentinel, with replicas and failover. *(Section 10.)*

**Failover strategy** — A plan for who takes over when a node dies and how clients find the new one. *(Section 10.)*

**Cache-aside with CDC for a financial platform** — *(Cache-aside and CDC explained in "Prerequisites" and section 9.)* *Financial services* means banks, trading and payments, where wrong data is costly. Requirement: prices change 1,000 times per second, reads occur 500,000 times per second and a price must be accurate within 100 ms. CDC alone has 10–500 ms lag, so you must discuss whether it meets the target.

**SLA (Service Level Agreement) and SLA risks** — A promise to customers about service quality (for example "prices at most 100 ms old"). *SLA risks* are the ways the design could break that promise. *Monitoring* means measuring things like lag so you can notice before customers do.

**Multi-region cache** — Cache clusters in several geographic areas. The question uses US, EU (Europe) and APAC (Asia-Pacific) *regions* (areas with data centers). An update made in the *primary write region* (the one region that accepts writes, here the US) must clear stale entries in the other two within 500 ms. *Propagate* means to send the change onward.

**Consistency model** — The precise promise a system makes about what readers see. The answer here is a form of *eventual consistency* across regions. *(Explained in "Why This Matters".)*

</details>

1. **Design a distributed rate limit counter** using Redis that supports 1 million unique user IDs with a 60-second sliding window. The counter must be accurate within 5% and must not fail when a single Redis node fails. Sketch the data structure, the Redis commands, and the failover strategy.

2. **Cache-aside with CDC:** Design a caching system for a financial services platform where product prices change 1,000 times/second and reads happen 500,000 times/second. The price must be accurate within 100ms. Which invalidation strategy would you use? Draw the architecture, identify the SLA risks, and describe the monitoring you would put in place.

3. **Multi-region cache:** A global e-commerce platform has data centers in US, EU, and APAC. Each region has its own Redis cluster. When a product is updated in the US (primary write region), how would you propagate the cache invalidation to EU and APAC caches within 500ms? What consistency model does this provide?

### Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative exercise** — A question answered with numbers and arithmetic.

**Memory sizing** — Estimating how much RAM a system needs. 50 million user sessions, each a JSON object with 20 fields of about 20 bytes (about 400 bytes of data), stored as Redis hashes. *(Session explained in "Architecture Review Questions"; hash and listpack/hashtable encodings explained in section 6.)* You are asked which encoding applies, the total memory, and what changes if the threshold is 15, which makes a 20-field hash use hashtable.

**Overhead and "approximate total"** — Real memory = data + bookkeeping (*overhead*). *(Explained in "Memory Overhead Per Data Type".)*

**Throughput calculation and L1 hit rate** — A Redis node serves 50,000 reads per second at p99 = 1 ms. An *L1 hit rate* of h means a fraction h of reads is answered locally and never reaches Redis, so Redis load = 50,000 × (1 − h). *(Hit rate explained in "Visual Explanation".)* *p99* is the 99th percentile latency (see "Scenario 2").

**Algebra: "x" as the unknown** — To find when load drops below 10,000 solve 50,000 × (1 − x) < 10,000.

**Bullet notation** — Lines starting with `-` are sub-questions to answer in order.

</details>

1. **Memory sizing:** A Redis cluster stores 50 million user sessions. Each session is a JSON object with 20 fields of average 20 bytes each (total ~400 bytes). Sessions are stored as Redis hashes.
   - If `hash-max-listpack-entries = 128` and all hashes have 20 fields, which encoding will Redis use?
   - What is the approximate total memory usage for 50 million sessions?
   - If the encoding changes to hashtable (threshold = 15), how does memory change?

2. **Throughput calculation:** A Redis single node serves 50,000 reads/second at p99 = 1ms. You add an L1 in-process cache with a 10% hit rate. What is the new Redis throughput requirement? If you increase the L1 hit rate to 70%, what is the Redis throughput requirement? At what L1 hit rate does Redis throughput drop below 10,000 reads/second?

### Solutions to Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked answer to an exercise. Try the exercise first, then compare.

**Listpack encoding and bytes per session** — With 20 fields, below the 128-field limit, a hash uses the compact *listpack* layout. The estimate adds about 400 bytes of data, about 50 bytes of listpack bookkeeping and about 64 bytes of Redis object overhead (≈ means "approximately equal") for about 514 bytes per session. *(Layouts explained in section 6.)*

**Total memory** — 50,000,000 × 514 bytes = 25,700,000,000 bytes ≈ 25.7 GB (a GB is a billion bytes, see "Memory Hierarchy Latencies").

**Hashtable alternative** — With a threshold of 15, a 20-field hash is converted to hashtable layout. The solution estimates 64 bytes per field entry × 20 = 1,280 bytes plus overhead ≈ 1,500 bytes per session, so 50,000,000 × 1,500 = 75 GB, about three times more.

**Throughput solution** — No L1: 50,000 reads/s reach Redis. 10% L1 hit rate: 50,000 × (1 − 0.10) = 45,000. 70% hit rate: 50,000 × (1 − 0.70) = 15,000. To get below 10,000 solve 50,000 × (1 − x) < 10,000: divide by 50,000 to get 1 − x < 0.2, so x > 0.8 (written `x > 0.80`): the L1 hit rate must exceed 80%. `→` in the working means "which gives".

**Bold numbers** — The final answers are shown in bold.

</details>

**Exercise 1 — Memory Sizing:**
- With 20 fields < 128 threshold: **listpack** encoding
- Memory per session: ~400 bytes data + ~50 bytes listpack overhead + ~64 bytes Redis object overhead ≈ **514 bytes per session**
- Total: 50,000,000 × 514 bytes ≈ **25.7 GB**
- With hashtable encoding (threshold = 15, 20 fields > 15):
  Each field becomes a separate hashtable entry: ~64 bytes per entry × 20 fields = 1,280 bytes + overhead ≈ **1,500 bytes per session**
  Total: 50,000,000 × 1,500 bytes ≈ **75 GB** (≈3x more memory)

**Exercise 2 — Throughput Calculation:**
- Baseline: 50,000 reads/second to Redis (no L1 cache)
- With 10% L1 hit rate: 50,000 × (1 - 0.10) = **45,000 reads/second to Redis**
- With 70% L1 hit rate: 50,000 × (1 - 0.70) = **15,000 reads/second to Redis**
- For Redis throughput < 10,000: 50,000 × (1 - x) < 10,000 → x > 0.80 → **L1 hit rate must exceed 80%**

---

## Interview Questions

### Beginner Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question asked by an employer when hiring an engineer. They are listed by seniority so you can see what each level is expected to know. Practise answering aloud in your own words.

**Cache-aside vs read-through** — In cache-aside the *application* fills the cache after a miss; in read-through the *cache itself* loads the data from the database. *(Both explained in "Prerequisites".)*

**Why set TTLs?** — A *TTL* (countdown) removes old entries automatically, limits staleness and prevents memory filling with unused data. Without TTLs keys live until evicted. *(Explained in "Why This Matters" and "Common Beginner Mistakes".)*

**Cache miss and performance implication** — A miss means the cache lacks the item, so the slow database or computation must be used. Each miss costs the full slow path (tens of milliseconds instead of under a millisecond). *(Hit/miss explained in section 1.)*

**LRU vs LFU eviction** — LRU evicts the least recently used key; LFU evicts the least frequently used. *(Explained in "Prerequisites" and section 6.)*

**How Redis Cluster distributes keys** — By hash slot: `CRC16(key) % 16384` picks one of 16,384 slots and each node owns a range of slots. *(Explained in section 8.)*

</details>

1. What is the difference between cache-aside and read-through caching patterns?
2. Why do we set TTLs on cache keys? What happens if we don't?
3. What is a cache miss? What are the performance implications?
4. What is the difference between Redis LRU and LFU eviction policies?
5. How does Redis Cluster distribute keys across nodes?

### Senior Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior level** — Questions for experienced engineers; they expect trade-offs and failure modes rather than definitions.

**Cache stampede and two prevention approaches** — Many requests rebuilding an expired popular key at once. Approaches: *singleflight* (merge identical requests into one) and *XFetch* (probabilistic early refresh); others are distributed locks and TTL jitter. *(All explained in section 2.)*

**Cache penetration and Bloom filters** — Requests for keys that exist nowhere bypass the cache. A *Bloom filter* answers "definitely not present" cheaply, letting the system reject them early. *(Section 3.)*

**Dual-write race** — Updating a database and a cache as two separate steps lets another writer interleave and leave the cache stale. *(Section 9.)*

**Pipeline mode** — Sending many commands in one network trip, which greatly raises throughput for independent commands such as many `GET`s. *(Explained in sections 2 and "Pipeline vs Single-Command Throughput".)*

**Redis Sentinel vs Redis Cluster** — *Sentinel* adds automatic failover to one primary with replicas (high availability); *Cluster* splits data across many primaries (horizontal scaling) and also fails over. Choose Sentinel when the data fits one machine; choose Cluster when it does not or writes exceed one node. *(Section 10.)*

</details>

1. Explain the cache stampede problem. What are two approaches to prevent it?
2. What is cache penetration? How does a Bloom filter prevent it?
3. Describe the dual-write race condition in cache-aside pattern. Under what conditions does it produce incorrect cache state?
4. How does pipeline mode improve Redis throughput? What operations benefit most?
5. Compare Redis Sentinel and Redis Cluster. When would you choose each?

### Staff Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A job level above senior. Staff engineers design systems across teams and are expected to analyse deeply, which is why these questions ask for designs, math and failure analysis.

**Social feed at 1M reads/second globally** — A *feed* is the scrolling list of posts a user sees. "1M reads/second" is 1,000,000 RPS. *Globally* means users on every continent. You are asked to give the *consistency model* (what readers see), *invalidation strategy* and *failure modes* (ways it fails). *(Explained in sections 1, 9 and the "Real-World Example".)*

**XFetch mathematically; δ and stampede protection** — δ (delta) is the measured time to recompute the value; the formula is `recompute if expiry − now < δ × β × (−ln(random()))`. A larger δ widens the early-refresh window, so expensive values are refreshed earlier and protected more strongly. *(Explained in section 2.)*

**99% hit rate and a deployment doubling the keys** — If a new feature doubles the number of cache keys, the cache (with fixed memory) can no longer hold them all and the hit rate drops, so the miss traffic hits the database and may cause a *cascading failure* (one failure causes the next). *Architectural safeguards* include sizing the database for cache-miss load, circuit breakers and gradual rollouts.

**CDC-driven invalidation and operational limitations** — Deleting cached items based on database change events, avoiding the dual-write race, at the cost of lag, extra infrastructure and WAL volume. *(Section 9.)*

</details>

1. Design a multi-tier caching architecture for a social feed that handles 1M reads/second globally. Include consistency model, invalidation strategy, and failure modes.
2. Explain the XFetch algorithm mathematically. How does the δ parameter relate to stampede protection strength?
3. A service has 99% cache hit rate normally. A deployment doubles the number of cache keys (new feature). Describe the cascading failure that occurs and the architectural safeguards that would prevent it.
4. How does CDC-driven cache invalidation eliminate the dual-write race condition? What are its operational limitations?

### Principal Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal level** — The most senior level; questions are open-ended and about judgement and trade-offs.

**Purpose-built cache** — A cache designed for one data model (graph, search index...), justified only when generic caches cannot express your access patterns efficiently. *(Explained in "Principal Engineer Perspective".)*

**Facebook TAO vs naive cache-aside** — *TAO* adds graph-aware operations, read-your-writes within a region through refill invalidation, and leader/follower tiers, while a plain Redis cache-aside offers only eventual consistency per key. *(Explained in "Real-World Example: Facebook TAO" and "Why Redis Was Insufficient".)*

**Read-your-writes within a region, eventual across regions** — Locally you see your own changes immediately; other regions catch up after replication delay. You are asked for the *minimum infrastructure* (the least set of components) and the *consistency window* (how long copies can disagree).

**Redis as the source of truth for a distributed lock** — A *distributed lock* gives one holder at a time across machines. *(Explained in section 2.)* Failures to consider:
- *Eviction or restart:* the lock key can vanish and a second holder is granted the lock.
- *Failover:* replication is asynchronous, so after the primary dies the new primary may not know the lock existed.
- *Network partition:* a break splits machines into groups that cannot communicate, so two sides may each think they hold it.
- *Process pause:* a program freezes (for example during *garbage collection*, when a language runtime stops to clean memory), its lock expires, another process takes it, and the first wakes up still believing it holds the lock.
- *Clock skew:* clocks on different machines disagree, which breaks expiry-based reasoning.
- *Fencing token:* a number that increases with every lock grant. The protected resource (for example a database) rejects requests carrying an older number, so a delayed old holder is blocked. *Redlock* is Redis's published multi-node locking algorithm, widely debated. *Consensus systems* such as ZooKeeper and etcd (programs whose members agree on a decision even when some fail) are the usual safer basis for strict locks. These ideas are developed in the distributed-consensus chapters of this curriculum.

</details>

1. When would you design a purpose-built cache instead of using Redis? What domain characteristics justify the engineering investment?
2. Compare Facebook TAO's consistency model to a naive Redis cache-aside implementation. What specific guarantees does TAO provide that Redis cannot? What trade-offs does TAO make?
3. A global caching system must provide read-your-writes consistency within each region and eventual consistency across regions. Design the architecture, identify the minimum infrastructure required, and characterize the consistency window.
4. An engineering team proposes using Redis as the source of truth for a distributed locking system. Under what conditions does this fail? Design a locking system that is correct under network partition, node failure, and process pause scenarios.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Multidimensional problem** — A problem with many different aspects at once: data layout, theory, correctness and operations.

**Failure modes: stampede, penetration, avalanche, hot key** — The four ways a cache goes wrong, with their mitigations: *stampede* (many requests rebuild one expired item) → XFetch; *penetration* (non-existent keys bypass the cache) → Bloom filter guard; *avalanche* (many keys expire together) → TTL jitter; *hot key* (one key overloads one node) → multi-tier L1 + L2 (and key salting). *(All defined in sections 2–5.)*

**Mitigation** — A measure that reduces a problem's damage or chance.

**Bounded staleness / TTL / dual-write window** — Accepting out-of-date data up to a known time limit; the countdown that enforces it; and the small time gap in which two separate writes can interleave. *(Section 1 and 9.)*

**Write-ahead log (WAL)** — The database's ordered record of every change, written before the tables change. CDC reads it. *(Section 9.)*

**Infrastructure complexity** — The extra systems (Debezium, Kafka, consumers) you must run.

**Redis internals: listpack, quicklist, skip list, intset** — Compact or fast internal layouts Redis picks by collection size and type. *Thresholds* are size limits that trigger a switch to a bigger layout. *(Section 6.)*

**`maxmemory-policy allkeys-lfu`** — Setting that evicts the least frequently used key among all keys when memory is full; best when some keys are far more popular than others (*skewed distribution*). *OOM* (out of memory) events are crashes or errors from running out of RAM.

**Purpose-built caches (TAO, graph caches, columnar result caches)** — Caches designed for one data shape. *Columnar* means stored column by column, as in analytics. *(Principal Engineer Perspective.)* *Domain structure* means the data has a clear shape such as a graph. *1M+ RPS* is one million requests per second or more.

</details>

Distributed caching is a multidimensional engineering problem that spans data structures, distributed systems theory, consistency models, and operational reliability.

The four fundamental failure modes — **stampede** (thundering herd), **penetration** (non-existent key bypass), **avalanche** (synchronized TTL expiry), and **hot key** (single-key saturation) — each require specific mitigation strategies: XFetch probabilistic early expiration, Bloom filter guards, TTL jitter, and multi-tier L1+L2 architecture respectively.

Cache consistency is fundamentally a distributed systems challenge. Simple TTL accepts bounded staleness. Invalidate-on-write improves consistency but leaves a dual-write race window. CDC-driven invalidation eliminates the race by deriving cache state from the database's write-ahead log, at the cost of infrastructure complexity.

Redis's internal data structures — listpack, quicklist, skip list, intset — have encoding thresholds that dramatically affect memory consumption. Understanding these thresholds and tuning `maxmemory-policy` for your access pattern (allkeys-lfu for skewed distributions) is the difference between efficient cache operation and surprise OOM events.

At sufficient scale, purpose-built caches (Facebook TAO, custom graph caches, columnar result caches) outperform generic key-value stores for domain-specific access patterns. The threshold is typically 1M+ RPS with strong domain structure.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each bullet is something you should be able to explain in your own words. If one is unclear, return to the section named.

**XFetch formula** — $T - \delta \times \beta \times \ln(\text{random}()) > \text{expiry}$: refresh now if the current time $T$ plus a random positive amount (scaled by compute time δ and aggressiveness β) passes the expiry. Most of the time the added amount is small, so refreshes only happen near expiry; sometimes it is larger, spreading refreshes in time. *(Symbols explained in section 2.)* *Tune β and δ* means choose how eager refreshing is.

**CDC-driven invalidation with Debezium, WAL, Kafka** — Debezium reads PostgreSQL's WAL and publishes changes to Kafka; a consumer deletes the matching cache keys. It removes the dual-write race but adds lag. *(Section 9.)*

**Encoding promotion thresholds** — The size limits at which Redis converts listpack to hashtable or skiplist; staying under them can cut memory 3–5 times. *(Section 6.)*

**Multi-tier caching economics** — A short-TTL in-process L1 absorbs most reads of hot keys (70–90% fewer Redis requests) but needs strict size bounds. *(Section 5.)*

**Cache consistency spectrum** — From weakest and simplest to strongest and most complex: TTL only → invalidate-on-write → versioned writes → CDC. *(Section 9 and "Invalidation Strategy Comparison".)*

**Operational failure modes** — The four failure patterns above with their remedies.

</details>

- **The XFetch algorithm:** Why $T - \delta \times \beta \times \ln(\text{random}()) > \text{expiry}$ prevents stampedes probabilistically, and how to tune β and δ for your workload
- **CDC-driven cache invalidation:** How Debezium reads PostgreSQL's WAL and publishes invalidation events to Kafka, eliminating the dual-write race condition at the cost of invalidation lag
- **Redis encoding internals:** The listpack→hashtable and listpack→skiplist promotion thresholds, and why staying under those thresholds can reduce Redis memory by 3-5x
- **Multi-tier caching economics:** Why L1 in-process cache at 10s TTL reduces Redis RPS requirements by 70-90% for hot-key scenarios, and why it must have strict size bounds to prevent application OOM
- **Cache consistency spectrum:** TTL (weakest, simplest) → invalidate-on-write (better, dual-write risk) → versioned writes (good, requires DB versioning) → CDC (best, highest complexity)
- **Operational failure modes:** Cache avalanche from synchronized TTL, hot key saturation from celebrity data, stampede from naive expiry, penetration from non-existent key attacks — and the specific mitigation for each

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 30 — Database Replication Internals** — *Replication* means keeping copies of a database on other machines. The next chapter studies how a database does this internally. *(Replication explained in "Prerequisites" and section 10.)*

**Write-Ahead Log (WAL), "at the byte level"** — The WAL is the database's change log (see section 9). Studying it "at the byte level" means examining the exact binary format of each record.

**Streaming replication and standbys** — The primary sends its WAL records continuously to *standby* servers (replicas kept ready to take over), which replay them to stay in step.

**Logical replication** — Instead of copying raw disk changes, it decodes the WAL into row-level changes ("row 42 now has price 200") that other systems (even different databases) can use. It is the same mechanism Debezium uses for CDC. *(Section 9.)*

**MVCC (Multi-Version Concurrency Control)** — The database keeps several versions of a row so that readers see a consistent older version while writers create a newer one; readers never wait for writers.
- *Analogy:* a shared document where everyone reads from the version that existed when they opened it, while editors write new versions.

**Row versions, visibility rules and transactions** — A *transaction* is a group of changes that succeed or fail together. *Visibility rules* decide which row version a given transaction may see.

**VACUUM and dead tuples** — A *tuple* is a stored row version in PostgreSQL. Old versions that nobody can see any more are *dead tuples*. `VACUUM` is PostgreSQL's cleanup process that reclaims their space.

**Replication lag, promotion, topologies** — *Lag* is how far a replica is behind. *Promotion* makes a replica the new primary. *Topologies* are arrangements of primaries and replicas. *(Section 10.)*

**High availability, read scaling, zero-downtime migrations** — Staying available through failures; spreading reads across replicas; moving to a new database version or machine without stopping service.

**GitLab, Shopify, Instagram** — Companies named as real-world examples of running PostgreSQL at large scale. *GitLab* is a software-development platform, *Shopify* an online-store platform, *Instagram* a photo-sharing app.

</details>

**Chapter 30 — Database Replication Internals: WAL, Logical Replication, and MVCC at Scale**

Having mastered the caching tier — how data is accelerated from the storage tier to the read path — Chapter 30 examines how databases themselves maintain consistency across multiple copies. We will dissect PostgreSQL's Write-Ahead Log (WAL) at the byte level: how WAL records are structured, how streaming replication transmits them to standbys, how logical replication decodes row-level changes for cross-system replication (the same mechanism Debezium uses for CDC). We will explore Multi-Version Concurrency Control (MVCC), how PostgreSQL maintains multiple row versions to support concurrent readers without blocking writers, the visibility rules that determine which version a transaction sees, and how `VACUUM` reclaims dead tuple storage. We will examine replication lag causes and measurement, promotion procedures, and the replication topologies that support high availability, read scaling, and zero-downtime migrations at companies like GitLab, Shopify, and Instagram.
