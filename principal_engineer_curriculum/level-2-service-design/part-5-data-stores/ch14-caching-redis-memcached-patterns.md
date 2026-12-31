# Chapter 14 — Caching: Redis, Memcached, and Cache Design Patterns

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 14. It leans on a few earlier chapters, but the boxes in this chapter explain every term again so you can read it on its own.

**Difficulty rating** — A label telling you how hard the material is, so you can set your expectations before you start.

**Intermediate** — Needs some background. You should be comfortable with the basics (what a database is, what a server is) before this chapter feels natural. Do not worry: every basic term is explained in these boxes.

**Advanced** — The ideas go into fine detail that even many working programmers do not fully know. It is normal to read the tricky parts twice.

**→ (arrow)** — In writing, an arrow means "goes to" or "becomes". Here, `Intermediate → Advanced` means "starts at intermediate level and climbs to advanced level by the end of the chapter". Later you will also see arrows describing how data moves: `Client → Cache` means "the client sends something to the cache".

</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Data** — Any information a computer stores: a username, a photo, a price, the number of times a page was viewed.

**Database** — A specialised program whose whole job is to store data safely and let other programs ask for it. It keeps data on disk so it survives power cuts, and it can answer questions like "give me the profile of user 789".
- *Analogy:* a huge, well-organised filing cabinet with a librarian who fetches folders on request.
- *Examples:* PostgreSQL, MySQL, MongoDB.

**Read / write** — A *read* means fetching data that is already stored ("show me this profile"). A *write* means storing or changing data ("update this profile"). Many systems read far more often than they write.

**Server** — A computer (or a program running on one) whose job is to answer requests sent by other computers or programs. Your web browser asks; the server answers.
- *Analogy:* a restaurant kitchen that answers orders from many tables.

**Request / response** — A *request* is a message asking a server to do something; the *response* is the answer. "Serving a response" means sending that answer back.

**Memory (RAM — Random Access Memory)** — The computer's short-term workspace: very fast storage that programs use for the data they are working on right now. It forgets everything when the power goes off.
- *Analogy:* the top of your desk — small, quick to reach, cleared at the end of the day.

**DRAM** — The actual electronic technology RAM is built from (Dynamic RAM). People use "DRAM" and "RAM" almost interchangeably.

**Disk / SSD / NVMe** — A *disk* stores data permanently, even with the power off, but is much slower than RAM. An *SSD* (Solid State Drive) is a disk made of flash chips with no moving parts. *NVMe* is a modern, fast way of connecting an SSD to the computer. "NVMe SSD" is therefore a fast permanent drive.
- *Analogy:* RAM is your desk; the SSD is a filing cabinet in the same room — slower to reach, but it keeps everything.

**Time units: second, millisecond (ms), microsecond (µs), nanosecond (ns)** — A *millisecond* is one thousandth of a second (0.001 s). A *microsecond* (written µs, the Greek letter "mu") is one millionth of a second. A *nanosecond* is one billionth of a second. Each unit is 1,000 times smaller than the one before.
- *Example:* if a nanosecond were one second long, a microsecond would be about 17 minutes and a millisecond about 11.5 days. Computers live in this tiny-time world.

**The `~` symbol** — Means "approximately". `~100ns` means "roughly 100 nanoseconds".

**Latency** — How long one thing takes from start to finish, for example how long you wait for an answer after asking. Lower is better.
- *Analogy:* the time between ordering a coffee and receiving it.

**Network** — Computers connected by cables or Wi-Fi so they can send each other messages. Every message takes some time to travel and be answered.

**Round trip (RTT)** — The full journey of sending a message and getting the reply back. A "network round trip to a database" is the time to ask the database a question across the network and get the answer.
- *Analogy:* posting a letter and waiting for the reply letter.

**Cache / caching** — A *cache* is a small, fast place where you keep copies of data that is expensive to fetch from its original, slow place. *Caching* is the act of using one. The original place is still the real, official copy; the cache is just a shortcut.
- *Analogy:* you keep the milk you drink every day on the kitchen counter instead of walking to the supermarket each time.
- *Why it matters:* the entire chapter is about doing this well.

**Cache hit / cache miss** — A *hit* means the data you wanted was found in the cache (fast). A *miss* means it was not there, so you must go to the slow original place.
- *Example:* looking for a book on your desk (hit) versus having to go to the library (miss).

**`×` after a number (like 100–500×)** — "Times". "100–500× faster" means somewhere between 100 and 500 times faster. The dash `–` between two numbers means "from … to …".

**Throughput / traffic / load** — *Traffic* is the amount of requests arriving. *Load* is how much work that traffic puts on a system. *Throughput* is how many requests a system can finish per second. "High-traffic" systems get a very large number of requests.

**Scale (at scale)** — How big the usage is. "At scale" means "when there are millions of users instead of a few", where problems that never showed up in small tests suddenly appear.

**Distributed system** — A system built from many computers working together over a network so they behave like one service. Netflix, Google Search, and your bank's app are examples.

**Load shedding** — Deliberately taking work away from an overloaded component so it doesn't collapse. A cache sheds load from the database because most questions are answered by the cache and never reach it.
- *Analogy:* a receptionist who answers common questions herself so the doctor only sees patients who truly need the doctor.

**Collapse (of a database under load)** — The database receives more requests than it can handle, becomes slower and slower, then stops responding.

**Stale / stale read** — *Stale* means out of date. A *stale read* is reading an old copy of data after the real data has already changed.
- *Example:* the cache still shows the old price $10 after the database changed it to $12.

**Inconsistency (between cache and database)** — The two disagree about what the correct value is.

**Cache stampede** — When a popular cache entry disappears, many requests miss at once and all rush to the database together, overwhelming it. *(Covered in detail in the "Cache Stampede" section below.)*
- *Analogy:* a shop's only checkout lane closes and the entire queue storms the manager's office instead.

**Cache poisoning** — Wrong or malicious data gets stored in the cache and is then served to many users. *(Covered in detail later.)*

**Redis** — A very popular program that keeps data in RAM and serves it extremely fast. It is mostly used as a cache. The name stands for "REmote DIctionary Server".

**Failure mode** — A specific way in which something can go wrong. Knowing the failure modes ahead of time lets you design around them.

**Optimisation** — A change that makes something faster or cheaper. The text says a cache is more than an optimisation: some systems simply cannot run without one.

**"Must Know"** — The curriculum's highest importance rating: do not skip this chapter.

</details>

**Must Know** — Caching is the single most powerful tool for improving performance in a distributed system. The physics are absolute: RAM access is ~100ns; NVMe SSD access is ~100µs; network round trip to a database is ~1ms–50ms. A cache hit serves a response 100–500× faster than a database read. At scale, caches are not an optimization — they are a load-shedding mechanism. Without caching, most high-traffic systems would collapse under database load within minutes. But caching is also the source of some of the most subtle bugs in distributed systems: stale reads, cache stampedes, cache poisoning, inconsistency between cache and database. "Just add Redis" without understanding the failure modes is how you accidentally serve wrong data to millions of users.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This section lists four earlier chapters; the boxes in this chapter re-explain everything you need from them.

**Database** — A specialised program that stores data safely and answers questions about it. It keeps data on disk so it survives power cuts.
- *Example:* PostgreSQL, MySQL. *(explained fully in "Importance" above)*

**Storage engine** — The part inside a database that decides exactly how data is laid out on disk and in memory, and how it is read and written. Think of it as the filing system inside the database.
- *Analogy:* the filing cabinet's internal organisation: alphabetical folders, index tabs, and so on.

**Database internals** — How a database works inside: how it stores rows, finds them fast, and recovers after crashes.

**Memory hierarchy** — The ladder of storage from tiny-and-fastest to huge-and-slowest: the CPU's own tiny registers, then small caches near the CPU, then RAM, then disks, then other computers over the network. Each step down is bigger but slower.
- *Analogy:* things in your hand (instant), on your desk (a second), in the filing cabinet (a minute), at the library across town (an hour).
- *Why it matters:* caching works because of this ladder. Keeping data one rung higher makes access much faster.

**RAM** — Fast, temporary memory a computer uses for data it is working on right now; emptied when power goes off. *(explained fully in "Importance" above)*

**Consistency** — Whether everyone who reads some data sees the same, correct value.

**Strong consistency vs eventual consistency** — *Strong consistency* means that once data is updated, every reader sees the new value immediately. *Eventual consistency* means readers may briefly see the old value, but if no more updates happen, everyone ends up seeing the new one "eventually".
- *Analogy:* a live scoreboard (strong) versus a newspaper printed in the morning that is correct by tomorrow's edition (eventual).
- *Why it matters:* a cache often serves slightly old data, so it is a form of eventual consistency.

**Consensus** — A way for several computers to agree on one value or decision even if some of them fail. Covered in Chapter 8.

**Freshness** — How up to date a piece of data is. "Cache freshness" is how close the cached copy is to the real value.

**SQL database** — A database where data lives in tables of rows and columns (like a spreadsheet) and you ask questions in a language called SQL (Structured Query Language). Examples: PostgreSQL, MySQL.
- *Example:* a `users` table with one row per user and columns `id`, `name`, `email`.

**"At scale"** — With very large amounts of data or users. Chapter 12 covers how SQL databases cope with that. A cache is one of the most important ways to reduce the load on them.

**Load (on a database)** — The amount of work the database is asked to do, such as how many questions per second it must answer.

**NoSQL database** — A family of databases that do not use the row-and-column table model; they store data in other shapes (key-value pairs, documents, graphs), usually to be simpler or to scale further. Chapter 13 covers them.

**Data structure store** — A database whose values are not just plain text but organised structures (lists, sets, sorted collections). Redis is one. *(The structures are explained later in this chapter.)*

**Primary database** — The main, official place where data lives, as opposed to a copy. "Redis as a primary database" means trusting Redis with the only copy of important data, instead of using it merely as a disposable cache.

</details>

Chapter 7 — Storage Engines and Database Internals (memory hierarchy, why RAM is fast)
Chapter 8 — Consistency, Consensus (strong vs eventual consistency, applies to cache freshness)
Chapter 12 — SQL Databases at Scale (what caching reduces load on)
Chapter 13 — NoSQL Databases (Redis is also a data structure store and primary database)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it gives a first, short definition of the main vocabulary of the whole chapter; later blocks go deeper on each one.

**Learning objective** — A statement of what you will be able to do after finishing the chapter. It is a checklist for yourself.

**Cache** — A small, fast place where copies of frequently needed data are kept so you don't have to fetch them from the slower original. *(explained fully in "Importance" above)*

**Physics of caching** — A figure of speech for the unchangeable hardware facts behind caching: reading from RAM takes about 100 nanoseconds, reading from a disk or across a network takes thousands of times longer. These are limits of nature and engineering, not opinions.

**Throughput multiplication** — Because each cached answer takes far less time, the same machine can answer many more requests per second. Its throughput is "multiplied".
- *Example:* if answering from the cache is 50 times quicker, one machine can do roughly 50 times as many such answers per second.

**Redis** — A program that keeps data in RAM and serves it very quickly; mostly used as a cache. *(explained fully in "Importance" above)*

**Data structure** — A specific way of organising a group of values so that certain operations are fast. A shopping list is a *list*; a collection of unique tags is a *set*; a spreadsheet row is like a *map of fields*.

**Redis data types (a one-line preview of each; full explanations come later):**
- **String** — A single value (text, number, or any bytes), like one cell in a spreadsheet.
- **Hash** — A small table of named fields for one object, like one row (name, email, age).
- **List** — Values kept in the order they were added, like a to-do list or a queue.
- **Set** — A bag of unique values with no order, like a list of tags.
- **Sorted Set** — A set where every value has a number (a score) and is kept in score order, like a leaderboard.
- **HyperLogLog** — A trick structure that estimates how many different items you have seen using very little memory.
- **Stream** — An ever-growing log of messages, like a chat history or a log book that you only add to.

**Cache design pattern** — A recipe for how your application, the cache, and the database should interact. The four in this chapter:
- **Cache-Aside** — The application checks the cache first; on a miss it asks the database and then puts the answer in the cache itself.
- **Write-Through** — When data changes, you write it to the cache and the database together, before saying "done".
- **Write-Behind (Write-Back)** — You write only to the cache and reply immediately; the database is updated a little later in the background.
- **Read-Through** — The application only ever talks to the cache; the cache itself goes to the database when it lacks something.

**Consistency (trade-off)** — Whether the cache and the database agree. Each pattern gives a different level of agreement and a different way to fail. *(explained fully in "Prerequisites" above)*

**Cache eviction** — Removing entries from a full cache to make room for new ones.

**LRU (Least Recently Used)** — An eviction rule: throw out the entry that was used longest ago.
- *Analogy:* tidying your desk by putting away whatever you haven't touched for the longest time.

**LFU (Least Frequently Used)** — An eviction rule: throw out the entry that has been used the fewest times overall.

**TTL (Time To Live)** — A countdown attached to a cache entry; when it reaches zero the entry is deleted automatically.
- *Example:* "keep this for 5 minutes" means TTL = 300 seconds.

**Cache invalidation** — Removing or updating a cached entry because the real data changed, so nobody keeps reading the old copy.

**Cache stampede** — Many requests all miss at once and flood the database together. *(explained fully in "Importance" above)*

**Cache avalanche** — Like a stampede, but across many different entries that all expire or vanish at the same moment, so the database is flooded with requests for lots of different data.

**Cache poisoning** — Wrong or malicious data stored in the cache and served to many users. *(explained fully in "Importance" above)*

**Redis Cluster** — Redis's built-in way of spreading data across several Redis computers so that together they hold more than one computer could.

**Horizontal scaling** — Handling more load by adding more computers rather than buying one bigger computer.
- *Analogy:* hiring more checkout staff instead of finding one superhuman cashier.

**Hash slot** — Redis Cluster splits the key space into 16,384 numbered buckets called slots. Each cluster member owns a range of slots, and a key's name decides which slot (and therefore which computer) it belongs to.

**Resharding** — Moving some slots (and the data in them) from one cluster member to another, for example when you add a new computer.

**Memcached** — Another popular cache program, simpler than Redis. It only stores plain values and has fewer features.

**Cache warming** — Filling a cache with the data you expect to need *before* real traffic arrives.

**Cold start / cold cache** — A cache that is empty (for example after a restart), so every request misses. The opposite is a *warm* cache.

</details>

By the end of this chapter you will be able to:

1. Explain the physics of caching — why memory access is fundamentally faster than disk or network, and how this translates to throughput multiplication.
2. Describe Redis's data structures (String, Hash, List, Set, Sorted Set, HyperLogLog, Stream) and the use case for each.
3. Implement the four cache design patterns — Cache-Aside, Write-Through, Write-Behind, and Read-Through — and explain the consistency and failure trade-offs of each.
4. Explain cache eviction policies (LRU, LFU, TTL) and choose the right one for a workload.
5. Design cache invalidation strategies — the hardest problem in caching — and understand why different invalidation approaches make different consistency guarantees.
6. Diagnose and prevent the three major cache failure modes: cache stampede, cache avalanche, and cache poisoning.
7. Explain how Redis Cluster achieves horizontal scaling (hash slots, resharding) and what it sacrifices.
8. Compare Redis and Memcached and know when to choose each.
9. Apply cache warming strategies for cold start prevention.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Timeline** — The scrolling list of posts you see when you open a social app such as Twitter (now X). It is assembled from posts written by the people you follow.

**Follower / following** — If you follow someone, you are their follower and their posts appear in your timeline.

**Service** — A program (or group of programs) that does one job for others, e.g. "the timeline service" produces timelines.

**Page view / request** — Each time someone opens or refreshes a page, the app sends one or more requests to servers. A "timeline request" means asking for one person's timeline.

**Database read** — One question asked of a database: "give me the data for X". Hundreds of reads for a single page is a heavy burden.

**Database cluster** — Several database computers working together as one. Even a cluster has a maximum number of questions it can answer per second.

**DAU (Daily Active Users) and M / B suffixes** — *DAU* is how many different people use a product on a day. *M* means million and *B* means billion, so "300M" is 300,000,000 and "1 billion photos" is 1,000,000,000.

**Mathematically impossible** — The author means: if you do the arithmetic (users × reads per page), the number of database reads needed is bigger than any database could handle.

**Pre-computed (precomputed)** — Calculated in advance and stored, so that when someone asks, you simply look up the ready answer instead of working it out on the spot.
- *Analogy:* a restaurant that preps sauces in the morning rather than cooking from raw ingredients per order.

**Redis (recap)** — A program that keeps data in RAM and serves it extremely fast, often used as a cache. *(explained fully in "Importance" above)*

**Cache lookup** — Checking the cache for a key. One lookup means one fast question to the cache.

**Photo metadata** — Information *about* a photo (who posted it, when, caption, number of likes) rather than the picture itself.

**"99% of requests served from cache"** — Out of every 100 requests, 99 find the answer in the cache. Only 1 reaches the database, so the database sees 100× fewer requests (100 ÷ 1).

**Outage** — A period when a service is down or too broken to be usable.

**E-commerce platform** — An online shopping website or app (Amazon, Shopify stores).

**PostgreSQL** — A very popular, free database that stores data in tables (a SQL database). Often shortened to "Postgres".

**Connection / connection exhaustion** — Before a program can talk to a database it must open a *connection*, like a phone line. A database can only handle a limited number of connections at once (for example 200). *Exhausted* means all the lines are in use, so new callers get an error or wait.

**Cascade (cascading failure)** — One part failing makes the next part fail, which makes the next fail, like falling dominoes. Here: cache down → all traffic to database → database down → website down.

**Sized for (capacity)** — Chosen to handle a certain amount of work. "Sized for 1% of traffic" means it was built assuming the cache would absorb the other 99%.

**"Understanding caching deeply — not just adding it"** — A reminder that bolting on a cache without understanding how it fails can cause outages like the one described.

</details>

Twitter's timeline service, before aggressive caching, would have required reading 100+ tweets from 100+ different users per timeline request — hundreds of database reads per page view. At 300M daily active users: mathematically impossible on any database cluster. The solution: pre-computed timelines cached per user in Redis. Timeline read = one cache lookup, regardless of follower count.

Instagram's photo feed: 1 billion photos, 100M daily users. Without caching, every feed render = dozens of database queries per user per session. With Redis caching of feed data, user counts, and photo metadata: 99% of requests served from cache, database load reduced by 100×.

The flip side: in 2019, a major e-commerce platform's Redis cache went down at 11pm. Suddenly, 100% of traffic hit PostgreSQL directly. Connections exhausted. Database overwhelmed. 90-minute outage. Every request that assumed cache availability cascaded into a database call — the database was sized for 1% of traffic, not 100%.

Both stories are about understanding caching deeply — not just adding it.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. This block of the chapter is the one-paragraph picture you should carry around.

**Trade (trade-off)** — Getting something good by giving up something else. You rarely get everything, so engineers choose what to pay with.
- *Example:* a faster car usually costs more fuel.

**Memory as a cost** — RAM is much more expensive than disk, so a big cache costs real money. That is the "memory (expensive)" the text mentions.

**Consistency complexity (bugs)** — The extra difficulty of keeping the cache and the database in agreement. Every disagreement is a potential bug.

**Latency** — How long one request takes to get its answer. Lower is better. *(explained fully in "Importance" above)*

**Throughput / scale** — How many requests per second the system can handle. *(explained fully in "Importance" above)*

**Contract** — An agreement about what is promised. The "cache contract" is: *the cache may give you a value that is not the newest one*. Once you accept the contract, you can design around it.

**Source of truth** — The one place whose data is treated as the official, correct version (usually the main database). Every cache holds copies of it.
- *Analogy:* the master copy of a document; photocopies may be out of date.

**Stale** — Out of date compared to the source of truth.

**Cold (cache is cold)** — Empty or nearly empty, so most requests miss. *(explained fully in "Learning Objectives" above)*

**Cache pattern** — A particular recipe for how the application, cache, and database interact. The four patterns are listed in "Learning Objectives" above.

**Staleness (how stale is acceptable)** — The maximum age you can tolerate for a value. A weather widget may be 10 minutes old; a bank balance may be 0 seconds old.

</details>

> **A cache is a trade: you pay with memory (expensive) and consistency complexity (bugs) to buy latency (fast) and throughput (scale). The fundamental cache contract is: the cache may serve a value that is not the latest value in the source of truth. Everything about cache design is managing this contract — choosing how stale is acceptable, for which data, for how long, and what happens when the cache is cold or wrong. The correct question before adding a cache is never "should we cache?" but rather: "What consistency contract can we accept for this data, and which cache pattern enforces that contract?"**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — The gut-feeling, everyday-life way to understand an idea before the technical details. This section uses an office as the picture.

**Analogy** — Explaining something unfamiliar by comparing it with something familiar. The chapter maps: filing cabinet = database, desk = cache, you = the application.

**Authoritative** — Official and trustworthy as the final word. The database is "authoritative" because it holds the real data.

**Cache (the desk)** — The small, close, fast copy of the things you use most. *(explained fully in "Importance" above)*

**Database (the filing cabinet)** — The big, complete, official store. *(explained fully in "Importance" above)*

**Stale copy** — A copy that no longer matches the original because the original changed. *(explained fully in "Importance" above)*

**Re-fetch** — Fetching again from the original. After the cache is lost (you "leave the office"), everything must be re-fetched.

**Write-through (update both simultaneously)** — When data changes, write the new value to the cache and the database at the same time, so the desk copy never falls behind.

**TTL (Time-To-Live)** — A countdown on a cache entry; when it hits zero, the entry is discarded and the next read fetches a fresh copy. The text's "discard and re-fetch after 5 minutes" means TTL = 5 minutes. *(explained fully in "Learning Objectives" above)*

**Stampede prevention** — Techniques so that when many people need the same missing item, only one fetches it from the database while the rest wait for that one result.
- *Analogy:* only one person walks to the filing cabinet and photocopies the document for everyone.

**Cache invalidation** — Explicitly deleting the desk copy when the cabinet version changes, so the next reader is forced to fetch the new version. *(explained fully in "Learning Objectives" above)*

</details>

Think of caching like a physical desk vs a filing cabinet.

**Filing cabinet (database):** Every document you ever created, perfectly organized, always up to date. To read a document: walk to the filing cabinet, find the folder, pull the document. Slow. But authoritative.

**Desk (cache):** The 5-10 documents you work with most frequently, right in front of you. Read time: 0 seconds. But: if someone updates the filing cabinet version while you're working with the desk copy, your desk version is now stale. And if you leave the office, someone must re-fetch documents from the cabinet before you can work.

**The cache design patterns answer:**
- When do you update the desk copy? (write-through: update both simultaneously)
- What if the desk copy gets outdated? (TTL: discard and re-fetch after 5 minutes)
- What if 100 people all need the same document and the desk is empty? (stampede prevention: only one person fetches, others wait)
- What if someone forgets to update the desk when the cabinet changes? (cache invalidation: explicitly remove the desk copy so the next reader gets fresh data)

---

## Visual Explanation

### Memory Hierarchy and Cache Physics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CPU (Central Processing Unit)** — The "brain" chip of a computer. It follows instructions one tiny step at a time (add these two numbers, copy this value), billions of steps every second.
- *Analogy:* a cook following a recipe line by line, extremely fast.

**Register** — A handful of tiny storage slots built inside the CPU itself. The CPU can use a value in a register almost instantly, because it needs no trip anywhere. "You are here when executing" means the data the CPU is actively working on lives here.

**CPU cache (L1, L2, L3)** — Small, very fast memory built into or right beside the CPU, holding copies of recently used data so the CPU rarely has to wait for RAM. There are levels: *L1* is smallest and fastest, *L2* is a bit bigger and slower, *L3* is bigger and slower again. (This is a hardware cousin of the caches this chapter is about, built on the same idea.)
- *Analogy:* tools on your belt (L1), on your workbench (L2), in the garage (L3).

**RAM / DRAM** — The main working memory of the computer, much larger than CPU caches but about 100 times slower than L1. *(explained fully in "Importance" above)*

**Nanosecond (ns), microsecond (µs), millisecond (ms)** — One billionth, one millionth, one thousandth of a second. *(explained fully in "Importance" above)*

**NVMe SSD / SATA SSD** — Two kinds of solid-state disk. NVMe talks to the computer over a faster connection than SATA (an older, slower connection standard). The numbers in the diagram show how they compare.

**Spinning HDD (Hard Disk Drive)** — An old-style disk with a metal platter that physically spins and a head that moves over it, like a record player. It is slow (about 10 ms) because of those moving parts.

**Data center (DC)** — A large building full of servers. "Network (same DC)" means a message that travels between two servers in the same building.

**Cross-region** — Between data centers in different parts of the world (e.g. Virginia and Singapore). Light and cables are limited by distance, so this is slower: about 50 ms or more.

**The bar chart (█)** — Each block character is just a visual length. More blocks = more time. The numbers are what matter: each step down the list is dramatically slower. Notice that RAM (~100 ns) vs NVMe (~100 µs) is a 1,000× gap.

**Why this is "physics, not opinion"** — These speed differences come from hardware realities (distance electrons travel, whether parts physically move, whether a message must cross a network), so they cannot be wished away. Caching wins by keeping data on a faster rung.

**Database read / request / latency** — A *database read* is one question to the database; a *request* is one incoming job; *latency* is how long each takes. *(explained fully in "Importance" above)*

**DB CPU load / DB connection use** — Every query uses the database's processor time (CPU load) and occupies one of its limited connections. A cache that avoids a query saves all three: time, CPU and a connection.

**Hit rate** — The percentage of requests that find their data in the cache. "Hit rate 95%" means 95 of every 100 requests are hits and 5 are misses.

**Redis network (100 µs)** — Even a cache hit has to cross the network to the Redis server; about 100 microseconds (0.1 ms).

**Weighted average (the arithmetic in the diagram)** — When some requests are fast and some are slow, the average latency adds up each group's time, weighted by how common the group is: `0.95 × 0.1 ms + 0.05 × 5 ms`.
- *Step by step:* 95% of requests take 0.1 ms, which contributes `0.95 × 0.1 = 0.095 ms`. 5% take 5 ms, contributing `0.05 × 5 = 0.25 ms`. Add them: `0.095 + 0.25 = 0.345 ms`.

**"20× reduction" in DB load** — Only 5% of the original requests reach the database; 100% ÷ 5% = 20, so it receives one twentieth of the work.

**Notation `×`, `≈`, `→`, `:`** — `×` means "times" (multiply). `→` here simply points to what happens next or to a result.

*Note:* The diagram says "50× improvement in average latency", but the arithmetic gives 5 ms ÷ 0.345 ms ≈ 14.5×. The 50× figure is the speed-up for each individual cache hit (5 ms vs 0.1 ms), not for the average that includes the misses. The conclusion (a cache helps enormously) still holds.

</details>

```
Memory Hierarchy (why caching works — physics, not opinion):

Register (CPU)        ~0.3 ns   ████ (you are here when executing)
L1 cache              ~1 ns     ████
L2 cache              ~4 ns     ████
L3 cache              ~10 ns    ████
DRAM (RAM)            ~100 ns   ████████
NVMe SSD              ~100 µs   ██████████████████████████████████████████
Network (same DC)     ~500 µs   ████████████████████████████████████████████████████████████████████
SATA SSD              ~500 µs   same
Spinning HDD          ~10 ms    (not pictured — off the chart)
Network (cross-region) ~50 ms   (not pictured — off the chart)

Cache effect on a database read that takes 5ms:
  Without cache: every request = 5ms latency + DB CPU load + DB connection use
  With cache (hit rate 95%):
    95% requests: 100µs (Redis network) = 50× faster
    5% requests: 5ms (cache miss → DB read)
    Average: 0.95 × 0.1ms + 0.05 × 5ms = 0.095 + 0.25 = 0.345ms
    50× improvement in average latency
    DB load: 5% of original → 20× reduction
```

### Cache Design Patterns — Side by Side

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Client** — The program or computer that asks for something. In these diagrams the *client* is your application code that wants data. (In other places "client" can also mean a web browser or a phone app.)

**Key** — The name (label) you give a piece of stored data so you can find it later, like the label on a folder. Example: `user:789`.

**Value** — The data stored under a key, like the folder's contents.

**Key-value pair / lookup** — A *key-value pair* is a label plus its contents. A *lookup* is asking the cache "do you have the value for this key?".

**Cache lookup / HIT / MISS** — Checking the cache. HIT = found (fast). MISS = not found. *(explained fully in "Importance" above)*

**Database** — The slow-but-official store. *(explained fully in "Importance" above)*

**Source of truth** — The official data copy. *(explained fully in "Mental Model" above)*

**Cache-Aside (Lazy Loading)** — The application is in charge. On a read: check the cache; if miss, read the database, put the result in the cache, and return it. On a write: update the database and then remove the cache entry (or let it expire). "Lazy" means data is only loaded into the cache when somebody actually asks for it.
- *Analogy:* you check your desk first; if the document isn't there you walk to the cabinet and then leave a copy on the desk.

**Invalidate / `Cache.delete(key)`** — Deleting a cache entry because its data changed. `delete(key)` means "remove the entry whose label is `key`". The next reader gets a miss and loads fresh data. The text says "OR: just let TTL expire" which means "don't bother deleting; the timer will remove it eventually".

**TTL (Time To Live)** — The automatic expiry timer on a cache entry. *(explained fully in "Learning Objectives" above)*

**Read-Through** — Like Cache-Aside, but the *cache itself* goes to the database on a miss. The application never talks to the database for reads; the cache is a go-between (a proxy).
- *Analogy:* a personal assistant who fetches files from the cabinet for you so you never visit it.

**Proxy** — An intermediary that sits between two parties and passes messages along.

**Write-Through** — On a write, update the cache, and the cache immediately updates the database. You are told "done" only after both succeed.
- *Result:* the cache never disagrees with the database; the cost is that every write must wait for the slower database.

**Synchronous (sync)** — Doing the steps one after another and waiting for each to finish before continuing. "Synchronous, before returning to client" means the client waits.

**Write-Behind (Write-Back)** — On a write, update the cache and reply "done" at once. The database update happens *later*, in the background.
- *Analogy:* a waiter writes your order on a notepad and says "got it!", then walks it to the kitchen when convenient.

**Asynchronous (ASYNC)** — Not waiting: starting a job and carrying on without waiting for the result. The job finishes later by itself.

**Batched** — Grouping many small jobs into one bigger job (e.g. 100 database writes sent together). It is more efficient than doing 100 separate trips.

**Flush** — Pushing buffered data to its permanent home (here, from cache to database).

**Data loss** — Information that existed but is now gone forever. In write-behind, if the cache crashes before flushing, the data not yet written to the database disappears.

**Consistency ("Cache always consistent with DB")** — Cache and database hold the same value. *(explained fully in "Prerequisites" above)*

**Write latency = cache write + DB write** — Total waiting time for a write equals the sum of both steps. Latency was defined in "Importance" above.

**Notation `→`, `HIT:`, `MISS:`** — An arrow shows who talks to whom (`Client → Cache` = the client sends a message to the cache). Capital words are just labels for the two outcomes of a lookup.

</details>

```
CACHE-ASIDE (Lazy Loading):

  Read:
    Client → Cache lookup
    HIT:  return value (fast)
    MISS: Client → Database → get value → write to cache → return value
  
  Write:
    Client → Database (write)
    Client → Cache.delete(key) (invalidate, OR: just let TTL expire)

  READ-THROUGH (Cache as proxy):

    Client → Cache lookup
    HIT:  return value
    MISS: Cache → Database → get value → cache stores it → return to client
    (Client never talks to database — cache is the proxy)

  WRITE-THROUGH:

    Client → Cache write
    Cache → Database write (synchronous, before returning to client)
    Client receives confirmation after BOTH writes succeed.
    → Cache always consistent with DB
    → Latency = cache write + DB write

  WRITE-BEHIND (Write-Back):

    Client → Cache write → immediate success returned to client
    Cache → Database write (ASYNC, batched, later)
    → Very fast writes (only cache latency, not DB latency)
    → Risk: if cache fails before async flush, data is lost
```

---

## Core Concepts

### 1. Redis — The Data Structure Server

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Redis** — A program that stores data in RAM and answers requests over the network extremely quickly. It is most often used as a cache. *(explained fully in "Importance" above)*

**In-memory** — Kept in RAM (fast, forgotten on power loss) rather than primarily on disk (slow, permanent). "In-memory data store" means a storage program whose working data lives in RAM.

**Data structure** — A specific way of organising a group of values so that certain operations are quick: a list keeps order, a set keeps uniqueness, a sorted collection keeps ranking. *(first preview in "Learning Objectives" above)*

**Data structure store** — A storage program where the stored values are such structures, not just plain text. In Redis you can ask "add this name to the set", "give me the top 10 scores" and Redis does it for you, instead of you downloading everything and doing it yourself.
- *Analogy:* a smart filing cabinet that can sort, count, and combine folders on request.

**Atomic operation** — A step that happens completely or not at all and cannot be interrupted halfway by anyone else. Two people adding 1 to a counter at the same moment will still produce +2, never +1.
- *Analogy:* dropping a coin into a vending machine and the machine either takes it and gives you a drink or does neither.
- *Why it matters:* many programs share Redis, so operations must not tread on each other.

**Distributed coordination** — Getting several computers or programs to agree on something or take turns, for example "only one of us should run this job".

**Rate limiting** — Restricting how many requests one user can make in a period (for example, 100 per minute) so that nobody overloads the system.
- *Analogy:* a bouncer letting in only a few people at a time.

**Leaderboard** — A ranking list, such as "top 10 players by score".

**Message stream** — A flow of messages from programs that send them (producers) to programs that read and process them (consumers).

**Key (recap)** — The name under which a value is stored. *(explained fully in "Cache Design Patterns — Side by Side" above)*

</details>

Redis is not just a cache — it is an in-memory data structure store. Every data type in Redis supports atomic operations, making it suitable for distributed coordination, rate limiting, leaderboards, message streams, and more.

#### String

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**String (Redis String)** — The simplest Redis type: one value stored under one key. In programming a "string" is a piece of text, but in Redis a String can hold any data, including numbers or images.
- *Example:* key `user:789:name` has the value `Alice`.

**Bit / byte / KB / MB / GB** — A *bit* is a single 0 or 1. A *byte* is 8 bits, enough for one letter. A *kilobyte (KB)* is about a thousand bytes (a short email). A *megabyte (MB)* is about a million bytes (a photo). A *gigabyte (GB)* is about a billion bytes (a movie).

**Binary-safe** — Able to store any bytes at all (text, images, compressed data) without misreading or altering them. "Up to 512 MB" is the size limit of one String.

**Command** — A one-line instruction you send to Redis. The general shape is `COMMAND key arguments...`. Commands are written in capital letters by convention (`SET`, `GET`).

**Syntax notation in this block** — In command summaries, `[ ... ]` means "optional", `|` means "or" (pick one), `...` means "can repeat", and `<...>` is a placeholder you replace with real data. The `--` after a command line starts a comment explaining it.

**Key naming with colons (`user:789:name`)** — Redis keys are plain text; people use colons to group them like folders: type, id, field. It is only a naming convention.

**`SET key value`** — Store a value under a key (overwrites an existing one).

**`GET key`** — Read the value stored under a key.

**`EX seconds`** — An option on `SET` that attaches a TTL (countdown) in seconds. `SET feature:dark_mode:enabled 1 EX 3600` stores `1` and deletes it after 3,600 seconds (1 hour).

**TTL / expiry** — The countdown after which a key is deleted automatically. *(explained fully in "Learning Objectives" above)*

**`NX` and `XX`** — Conditions on `SET`. `NX` means "only set if the key does **N**ot e**X**ist"; `XX` means "only set if it **does** exist". `SET ... NX` is therefore an atomic "claim this name if nobody else has" check.

**`SETNX key value`** — The older command meaning "set if not exists". The text notes it is legacy; `SET key value NX` does the same plus supports a TTL.

**`INCR` / `INCRBY` / `DECR` / `DECRBY`** — Add 1 / add a chosen number / subtract 1 / subtract a chosen number from a number stored in the key, atomically. If the key doesn't exist, Redis treats it as 0 first.
- *Example:* `INCR page:views:home` returns 1, then 2, then 3, even if thousands of people call it at the same instant.

**Counter** — A number that goes up (or down) as events happen: page views, likes.

**`EXPIRE key seconds`** — Attach (or reset) a TTL on an existing key.

**Rate-limit example** — `INCR rate:user:789` counts the user's requests; `EXPIRE rate:user:789 60` makes the count vanish after 60 seconds, so each minute the user starts at zero again.

**`GETSET key value`** — Atomically returns the old value and stores a new one in one step. *(Note: newer Redis versions deprecate it in favour of `SET key value GET`, which does the same.)*

**`GETDEL key`** — Atomically reads a value and deletes the key.

**Feature flag ("distributed flag")** — A switch stored centrally that turns a feature on or off for all servers at once, e.g. dark mode.

**Session / session storage** — A *session* is the server's memory of a logged-in user between requests ("this browser belongs to Alice"). It is stored under a random id such as `abc123`. `EX 1800` makes it disappear after 30 minutes of inactivity.

**Serialized JSON** — *Serialization* converts a structured object into plain text so it can be stored or sent. *JSON* (JavaScript Object Notation) is a common text format like `{"name":"Alice","age":30}`.

**Idempotency key** — A unique code attached to an action (like a payment) so that if the request is accidentally sent twice, the system can detect the duplicate and do it only once. *Idempotent* means "doing it twice has the same effect as once". `SET ... NX EX 86400` records "this payment id has been handled" for 24 hours (86,400 seconds), and NX makes the check-and-claim atomic.

**Check-and-set** — Test a condition and change something as one indivisible step, so nobody can sneak in between the test and the change.

</details>

The most fundamental type. Binary-safe — can store any byte sequence up to 512 MB.

```
Use cases:
  Simple key-value: SET user:789:name "Alice"
  Counters: INCR page:views:home → returns new value atomically
  Rate limiting: INCR rate:user:789 / EXPIRE rate:user:789 60
  Distributed flag: SET feature:dark_mode:enabled 1 EX 3600
  Session storage: SET session:abc123 <serialized_json> EX 1800
  Idempotency key: SET idempotency:payment:<key> <result> NX EX 86400
    (NX: set-if-not-exists, atomic check-and-set)

Commands:
  SET key value [EX seconds] [NX|XX]   -- set with TTL and conditional
  GET key                              -- get value
  GETSET key value                     -- get old value, set new (atomic)
  INCR / INCRBY / DECR / DECRBY       -- atomic integer arithmetic
  SETNX key value                      -- set if not exists (legacy; use SET NX)
  GETDEL key                           -- get and delete atomically
```

#### Hash

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hash (Redis Hash)** — A single Redis key whose value is a small table of *field → value* pairs. Think of one key as one record, and the fields as its columns.
- *Example:* key `user:789` with fields `name = Alice`, `email = alice@example.com`, `tier = premium`.
- *Analogy:* one row of a spreadsheet, or one index card with labelled lines.

**Map / dictionary** — The general name for a collection of name-to-value pairs (also called a dictionary or hash map). A Redis Hash is a map stored inside one key.

**Field** — One named slot inside a Hash (like a column name).

**Row in a table** — In a SQL database, one record in a table. The text says a Hash is "analogous" (similar) to that.

**O(1), O(N) ("Big-O")** — A way of describing how the work grows as the data grows. *O(1)* ("constant time") means it takes the same short time whether you have 10 items or 10 million. *O(N)* ("linear time") means the time grows in proportion to the number of items N: 10× more items, about 10× more time.
- *Analogy:* O(1) is opening a book to a bookmarked page; O(N) is reading every page to find a word.

**`HSET key field value [field value ...]`** — Set one or more fields in a Hash.

**`HGET key field` / `HMGET key field [field ...]`** — Read one field / read several fields at once.

**`HGETALL key`** — Read every field and value. O(N fields), so avoid it on huge hashes.

**`HINCRBY key field delta`** — Atomically add `delta` to a numeric field (e.g. a per-user counter).

**`HDEL key field`** — Delete one field.

**`HKEYS` / `HVALS` / `HLEN`** — List all field names / list all values / count the fields. The text calls these "introspection": commands that let you look at what's inside.

**Shopping cart / configuration / per-endpoint counters** — Typical Hash uses: a cart maps product ids to quantities; a config maps settings to values; a rate-limit hash maps URL paths (endpoints, like `/api/orders`) to how many times the user called each.

**API endpoint** — A specific address on a server that a program can call to ask for something, e.g. `/api/orders`. *(API = Application Programming Interface, a defined way for programs to talk to each other.)*

**Memory overhead per key** — Every key Redis stores carries some bookkeeping data (roughly 50–100 bytes). Packing many small values into one Hash pays that overhead once instead of N times.

</details>

A map of field-value pairs stored as a single key. Efficient for storing objects with multiple fields — analogous to a row in a table.

```
Use cases:
  User profile: HSET user:789 name "Alice" email "alice@example.com" tier "premium"
  Shopping cart: HSET cart:user789 product:p123 2 product:p456 1
  Configuration: HSET config:payment timeout 5000 retry_max 3
  Rate limit counters per endpoint: HSET rate:user789 /api/orders 42 /api/products 7

Commands:
  HSET key field value [field value ...]  -- set one or more fields
  HGET key field                          -- get one field
  HMGET key field [field ...]             -- get multiple fields
  HGETALL key                             -- get all fields and values
  HINCRBY key field delta                 -- atomic increment a numeric field
  HDEL key field                          -- delete a field
  HKEYS / HVALS / HLEN key               -- introspection

Performance: O(1) per field get/set. HGETALL is O(N fields).
Memory: significantly more efficient than N separate STRING keys (saves Redis overhead per key).
```

#### List

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**List (Redis List)** — An ordered collection of values: items are kept in the order you added them, and you can add or remove at either end.
- *Analogy:* a queue of people at a counter, where people can join or leave at the front or the back.

**Linked list / doubly-linked list** — A way of building a list where each item holds a pointer to the next item (and, in a *doubly*-linked list, to the previous one). Adding or removing at either end is quick because nothing else has to be shuffled.
- *Note:* modern Redis actually uses a more compact variant of this idea (a "quicklist" of small packed blocks), but behaviour is the same.

**O(1) vs O(N) (recap)** — O(1) = same fast time however big; O(N) = time grows with the number of items. Here: push/pop at the ends is O(1); fetching "the 5,000th element" is O(N) because Redis must walk along the chain. *(explained fully in "Hash" above)*

**Index access** — Fetching "the item at position 5". Positions start at 0, so position 0 is the first item.

**Push / pop** — *Push* adds an item to an end; *pop* removes and returns an item from an end. `LPUSH`/`LPOP` act on the left end, `RPUSH`/`RPOP` on the right end.

**Message queue** — A line of jobs waiting to be done. One program adds jobs (the *producer*), another takes them off and works on them (the *consumer*).
- *Example:* the "send welcome email" jobs wait in a queue for an email-sending worker.

**FIFO (First In, First Out)** — The first item added is the first removed, as in a real queue. `LPUSH` (add on left) + `BRPOP` (take from right) gives FIFO order.

**Blocking pop (`BRPOP key [key ...] timeout`)** — A pop that *waits* if the list is empty, until something arrives or the timeout (in seconds) passes. A timeout of `0` means "wait forever". It spares the consumer from repeatedly asking "anything yet?".

**`LPUSH queue:emails <job_json>`** — Put a job (written as JSON text) at the front of the list called `queue:emails`.

**`LTRIM key start stop`** — Cut the list down to only the items between positions `start` and `stop`. `LTRIM user:789:activity 0 99` keeps only the newest 100 events: a trick to cap a list's size.

**`LRANGE key start stop`** — Read a range of items without removing them. Position `-1` means "the last item". `LRANGE recent:searches 0 9` reads the first 10.

**`LLEN key`** — Count the items.

**Activity log / recent items** — Common uses: keep a user's latest actions or latest searches.

**Reliable queue / consumer crash** — A *reliable* queue never loses a job. A plain pop *removes* the job from Redis, so if the worker crashes before finishing, the job is gone. The text recommends `LMOVE` (move the job to a "being processed" list instead of deleting it) plus an *acknowledgement* (a message saying "done, you can forget it").

**Producer / consumer** — The program that creates work and the program that does it.

</details>

Doubly-linked list, ordered by insertion order. O(1) push/pop from both ends; O(N) for index access.

```
Use cases:
  Message queue: LPUSH queue:emails <job_json> / BRPOP queue:emails 0 (blocking pop)
  Activity log: LPUSH user:789:activity <event> / LTRIM user:789:activity 0 99 (keep last 100)
  Recent items: LPUSH recent:searches "macbook" / LRANGE recent:searches 0 9

Commands:
  LPUSH / RPUSH key value [value ...]    -- push to left/right
  LPOP / RPOP key [count]               -- pop from left/right
  BRPOP key [key ...] timeout            -- blocking pop (wait up to timeout seconds)
  LRANGE key start stop                  -- get elements in range (0-indexed, -1=last)
  LTRIM key start stop                   -- keep only elements in range
  LLEN key                               -- list length

List as queue: LPUSH (producer) + BRPOP (consumer) = reliable FIFO queue.
Warning: Redis List is not a reliable queue — items lost if consumer crashes after BRPOP but before processing. Use LMOVE + acknowledgment pattern for reliability.
```

#### Set

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Set (Redis Set)** — A collection of **unique** values with no particular order. Adding something that is already there changes nothing.
- *Analogy:* a guest list: a name is either on it or not; it cannot appear twice.

**Member** — One item inside a set.

**Unique visitors** — Counting each person once no matter how many times they visit. A set does this naturally: `SADD` the user id; repeats are ignored.

**O(1) (recap)** — Same short time no matter how big the set. *(explained fully in "Hash" above)* Adding, removing, and checking membership are O(1).

**Set operations** — Combining sets like in school mathematics:
- *Intersection* — items that appear in **all** sets (friends you both follow).
- *Union* — items that appear in **any** set (everyone either of you follows).
- *Difference* — items in the first set but not the others.
- *Example:* Alice follows {Bob, Carol, Dan}, Bob follows {Carol, Dan, Eve}. Intersection = {Carol, Dan}.

**Cardinality** — The number of members in a set (a mathematician's word for "count").

**`SADD key member [member ...]`** — Add members (duplicates ignored).

**`SREM key member [member ...]`** — Remove members.

**`SISMEMBER key member`** — Is this item in the set? Answer 1 (yes) or 0 (no). O(1).

**`SMEMBERS key`** — List every member. O(N): slow on a big set.

**`SCARD key`** — Return the count (the cardinality).

**`SINTER` / `SUNION` / `SDIFF`** — Intersection / union / difference of the sets named.

**Tags / mutual friends / likes** — Typical uses. "Users who liked post X" is a set of user ids stored under `likes:post:p123`.

**Followee** — Someone you follow (a "follower" follows; a "followee" is followed).

</details>

Unordered collection of unique strings. O(1) add/remove/check. Supports set operations.

```
Use cases:
  Unique visitors: SADD unique:visitors:2024-01-15 user:789 (user:789 added only once)
  Tags: SADD post:p123:tags "distributed-systems" "databases"
  Mutual friends: SINTER user:alice:following user:bob:following → common followees
  "Users who liked post X": SADD likes:post:p123 user:789

Commands:
  SADD key member [member ...]     -- add members (duplicates ignored)
  SREM key member [member ...]     -- remove members
  SISMEMBER key member             -- check membership (O(1))
  SMEMBERS key                     -- get all members (O(N))
  SCARD key                        -- set cardinality (count)
  SINTER key [key ...]             -- intersection
  SUNION key [key ...]             -- union
  SDIFF key [key ...]              -- difference
```

#### Sorted Set (ZSet)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sorted Set (ZSet)** — Like a Set (unique members), but every member carries a number called a **score**, and Redis keeps the members sorted by score at all times. The "Z" in the command names (ZADD…) is just a letter chosen for "sorted".
- *Analogy:* a leaderboard where each player's name is a member and their points are the score.

**Score / float** — The number attached to a member. A *float* is a number that may have a decimal point (9.5, 3.14).

**Rank** — A member's position in the sorted order. Rank 0 is the first place. `ZREVRANK` counts from the highest score downward, so the top scorer is rank 0.

**O(log N)** — A growth rate slower than O(N) but a bit slower than O(1). Doubling the number of items adds only one extra step. With a million members, a lookup takes about 20 steps. *(O(1) and O(N) are explained in "Hash" above)*
- *Analogy:* finding a word in a dictionary by repeatedly opening it in the middle.

**Leaderboard** — A ranking list; the standard use. `ZADD leaderboard 9500 "user:789"` gives user 789 a score of 9,500.

**Priority queue** — A to-do list where each job has a priority and the most important job is served first. Lower or higher scores can mean "more urgent".

**Sliding-window rate limiter** — A way of limiting how many requests a user can make in "the last 60 seconds", measured from right now (a window that slides forward), rather than in fixed calendar minutes. Each request is added to the sorted set with its timestamp as the score. Old requests are deleted (`ZREMRANGEBYSCORE ... 0 <60_seconds_ago>`), and `ZCARD` counts what's left.

**Timestamp / Unix timestamp** — A moment in time written as a single number. A *Unix timestamp* is the number of seconds since 1 January 1970 (UTC). It sorts naturally from oldest to newest.

**Chronological feed** — Posts arranged by time. Using the timestamp as the score makes `ZREVRANGE` return the newest posts first.

**`ZADD key [NX|XX] [GT|LT] score member ...`** — Add members with scores. `NX`/`XX` mean "only if new / only if existing" (see Strings). `GT`/`LT` mean "only update if the new score is Greater/Less Than the current one".

**`ZRANGE key min max [REV] [BYSCORE|BYLEX] [LIMIT offset count]`** — Read members in order. `min`/`max` are positions (or scores with `BYSCORE`, or alphabetical bounds with `BYLEX`). `REV` reverses the order. `LIMIT offset count` skips `offset` results and returns up to `count` (paging).

**`ZREVRANGE key 0 24`** — The older command for "positions 0 to 24 from the top" (the highest 25). `WITHSCORES` also returns the scores.

**`ZREVRANK key member`** — A member's rank from the top.

**`ZSCORE key member`** — The member's score.

**`ZINCRBY key delta member`** — Atomically add `delta` to the member's score (e.g. +500 points).

**`ZRANGEBYSCORE key min max`** — Members whose scores lie between `min` and `max`.

**`ZREMRANGEBYSCORE key min max`** — Delete members whose scores lie in that range.

**`ZCARD key`** — Count the members.

**Request id** — A unique label for one request, used here as the member so that each request is a distinct entry.

</details>

Like Set, but every member has a **score** (float). Members are ordered by score, with O(log N) add/remove/rank operations.

```
Use cases:
  Leaderboard: ZADD leaderboard 9500 "user:789" → ZREVRANK leaderboard "user:789"
  Priority queue: ZADD jobs:priority 10 high_priority_job / 1 low_priority_job
  Rate limiter (sliding window): ZADD rate:user:789 <timestamp> <request_id>
                                 ZREMRANGEBYSCORE rate:user:789 0 <60_seconds_ago>
                                 ZCARD rate:user:789 → request count in last minute
  Feed chronological sort: ZADD feed:user:789 <unix_timestamp> <post_id>
                            ZREVRANGE feed:user:789 0 24 → latest 25 post IDs

Commands:
  ZADD key [NX|XX] [GT|LT] score member [score member ...]
  ZRANGE key min max [REV] [BYSCORE|BYLEX] [LIMIT offset count]
  ZREVRANK key member                   -- rank (highest score = rank 0)
  ZSCORE key member                     -- get score of member
  ZINCRBY key delta member              -- atomic score increment
  ZRANGEBYSCORE key min max [LIMIT offset count]
  ZREMRANGEBYSCORE key min max          -- remove members by score range
  ZCARD key                             -- count of members
```

#### HyperLogLog (HLL)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HyperLogLog (HLL)** — A clever Redis structure that tells you roughly how many *different* items you have seen, using only about 12 KB of memory, no matter whether you counted a thousand or a billion items. The price is a small error.
- *Analogy:* estimating a crowd's size from a few statistics instead of counting every head.

**Probabilistic data structure** — One that uses mathematics of chance to give answers that are very close to right (not exact) in exchange for huge savings in memory or time.

**Approximate vs exact** — *Exact* gives the precise number; *approximate* gives a number very near it. For popularity statistics, approximate is fine; for money, it is not.

**Cardinality** — The number of *distinct* (different) items in a collection. If 100 visits came from 40 different people, the cardinality is 40.

**Standard error (~0.81%)** — A typical size of the error, here under 1% of the true count. At 1,000,000 distinct items the estimate is typically within about ±8,100 (that is 0.81% of 1,000,000).

**Memory comparison (the text's arithmetic)** — A Set that stores 100 million user ids at about 20 bytes each needs `100,000,000 × 20 = 2,000,000,000` bytes ≈ 2 GB. An HLL needs about 12 KB: roughly 170,000 times less.

**`PFADD key item`** — Tell the HLL "I saw this item". (The "PF" honours Philippe Flajolet, the inventor of the method.)

**`PFCOUNT key`** — Ask for the approximate number of distinct items seen so far.

**Analytics vs billing / access control** — *Analytics* means studying usage statistics: fine with a small error. *Billing* (charging money) and *access control* (deciding who may enter) require exact answers.

**Unique pageviews** — Number of different people who viewed a page on a given day.

</details>

A probabilistic data structure for approximate cardinality counting. Uses only 12 KB of memory regardless of the number of unique items counted, with ~0.81% standard error.

```
Use cases:
  Unique visitor count (don't care about exact number, approximate is fine):
    PFADD unique:pageviews:2024-01-15 user:789
    PFADD unique:pageviews:2024-01-15 user:123
    PFCOUNT unique:pageviews:2024-01-15 → approximately N unique visitors

  Compare: tracking 100M unique users with a Set = 100M × 20 bytes = 2GB RAM
           tracking 100M unique users with HLL  = 12KB RAM
           
  Error: PFCOUNT may be off by ~0.81% → for a 1M count: ±8,100 error
  Acceptable for analytics; NOT acceptable for billing or access control.
```

#### Stream

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stream (Redis Stream)** — An ever-growing log of messages where new messages are only ever added at the end. Readers can read from any point and each message gets an automatic, ordered id.
- *Analogy:* a ship's logbook: entries are added, never rewritten, and you can re-read from any date.

**Append-only log** — A record you can only add to, never edit in the middle.

**Message / event** — A small piece of data describing something that happened (e.g. "order o123 was placed").

**Kafka** — A much larger, separate system built for streaming huge numbers of messages across many machines. The text calls Redis Streams a "simpler" alternative for smaller needs.

**Event sourcing** — Designing a system so that every change is stored as an event in a log, and the current state can be rebuilt by replaying the events.
- *Example:* a bank account is its list of deposits and withdrawals, not just a balance.

**Producer / consumer** — The program that writes messages / the program that reads and processes them.

**Consumer group** — Several consumers sharing one stream so that each message goes to only one of them, letting the work be divided among workers. Each group has its own name and remembers how far it has read.

**Delivery guarantees ("at-least-once")** — *At-least-once* means every message will be delivered one or more times: nothing is lost, but a message may occasionally be delivered twice (for example after a crash), so the consumer must tolerate duplicates.

**Acknowledgement (ack)** — A consumer saying "I have finished this message, you can stop tracking it". Un-acked messages are "pending" and can be given to another consumer if the first one dies (*reclaimed*).

**`XADD key [MAXLEN count] * field value ...`** — Append a message made of field-value pairs. The `*` tells Redis "generate the message id for me" (it is based on the time). `MAXLEN count` caps how many messages are kept, deleting the oldest so memory doesn't grow forever.

**`XREAD COUNT n STREAMS key last-id`** — Read up to `n` messages newer than `last-id`.

**`XREADGROUP GROUP group consumer COUNT n STREAMS key >`** — Read as a member of a consumer group. The `>` means "only messages never delivered to anyone in this group".

**`XACK key group message-id`** — Acknowledge messages.

**`XPENDING key group`** — Show messages delivered but not yet acknowledged.

**`XLEN key`** — Count the messages.

</details>

Append-only log of messages with consumer groups — Redis's answer to Kafka for simpler use cases.

```
Use cases:
  Event sourcing: XADD events * userId 789 event "purchase" orderId "o123"
  Message queue with consumer groups (at-least-once delivery):
    Producer: XADD stream:orders * orderId o123 total 99.99
    Consumer: XREADGROUP GROUP fulfillment consumer1 COUNT 10 STREAMS stream:orders >
    Ack: XACK stream:orders fulfillment <message-id>
    (Unacked messages can be reclaimed if consumer dies)

Commands:
  XADD key [MAXLEN count] * field value [field value ...]  -- append message
  XREAD COUNT n STREAMS key last-id                        -- read N new messages
  XREADGROUP GROUP group consumer COUNT n STREAMS key >    -- consumer group read
  XACK key group message-id [message-id ...]               -- acknowledge processing
  XPENDING key group                                       -- see unacknowledged messages
  XLEN key                                                 -- number of messages
```

### 2. Redis Persistence — When Cache Becomes Database

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Persistence (durability)** — Making data survive a restart or power cut by writing it to a disk (disk storage is permanent, RAM is not).
- *Analogy:* writing notes in a notebook instead of just remembering them.

**Restart** — Stopping a program (or computer) and starting it again. Data held only in RAM is lost across a restart.

**Cold cache (recap)** — A cache that has just started and is empty, so every request misses. *(explained fully in "Learning Objectives" above)*

**Cache stampede (recap)** — The flood of requests that reach the database when a cold cache can't answer. *(explained fully in "Importance" above)*

**I/O (Input/Output) overhead** — The extra time spent reading from or writing to a disk or network. Persistence adds I/O, so it slows things a little.

**Source of truth (recap)** — The official copy of the data. A pure cache can be thrown away and rebuilt from it. *(explained fully in "Mental Model" above)*

**RDB (Redis Database snapshot)** — Persistence method 1: every so often, Redis writes a complete copy ("snapshot") of all its data to one file. After a restart it loads that file.
- *Analogy:* taking a photograph of your desk every 15 minutes: you can restore to the last photo, but anything you did after it is lost.

**Snapshot / point-in-time** — A frozen picture of all data at one particular moment.

**`SAVE 900 1` and friends** — Rules for when to snapshot: "if at least 1 key was changed within 900 seconds, snapshot". `SAVE 300 10` = at least 10 changes in 300 s. `SAVE 60 10000` = at least 10,000 changes in 60 s. If any rule is satisfied, a snapshot is taken.
- *Note:* in Redis's real configuration file the directive is written in lowercase (`save 900 1`); the `SAVE` command typed on its own means "take a blocking snapshot now". The idea in the text is correct.

**Data loss window** — Anything written after the last snapshot is lost in a crash; with these rules that can be several minutes of writes.

**AOF (Append-Only File)** — Persistence method 2: Redis logs every write command to a file, one after another. After a restart it replays the file to rebuild the data.
- *Analogy:* a bank ledger that lists every transaction instead of a single balance.

**WAL (Write-Ahead Log)** — The same idea used inside many databases: first record the change in a log, then apply it, so that after a crash the log can be replayed.

**Replay** — Re-running recorded commands in order to rebuild the state.

**Rewrite (AOF rewrite)** — The log grows forever, so Redis periodically compacts it into a shorter file that gives the same end result.

**`appendonly yes`** — A configuration line that turns AOF on. Redis configuration is a text file (redis.conf) of `setting value` lines; `#` begins a comment.

**`fsync`** — An operating-system instruction "really write the buffered data onto the physical disk now". Until fsync, data may only be sitting in the operating system's temporary buffer and could be lost in a power cut. *(The operating system (OS) is the master program, such as Linux, that manages the computer.)*

**`appendfsync everysec / always / no`** — How often to fsync. `everysec`: once a second (lose at most about 1 second of writes). `always`: after every write (no loss but slower; the text says "2× slower", in practice the slowdown can be larger). `no`: let the OS decide (fastest, most risk).

**Pros / Cons** — Advantages and disadvantages.

**RDB + AOF** — Using both: restart quickly from the snapshot, then top up with the log.

**Cache vs primary data store** — Pure cache: losing data is acceptable (reload from the database). Primary data store: Redis holds the only copy, so persistence settings must protect it.

**Session store** — A place that keeps login sessions. Losing a few minutes of sessions only logs some users out.

</details>

Redis offers persistence options for when data must survive restarts:

```
No persistence (pure cache):
  - Data lost on restart → cold cache → cache stampede risk
  - Fastest: no I/O overhead
  - Use when: cache of DB data, easily reloaded from source of truth

RDB (point-in-time snapshots):
  SAVE 900 1      # snapshot if 1 write in 900 seconds
  SAVE 300 10     # snapshot if 10 writes in 300 seconds
  SAVE 60 10000   # snapshot if 10K writes in 60 seconds
  
  Pros: compact file, fast restart (load snapshot), low I/O overhead
  Cons: data loss between snapshots (up to 5-15 minutes)
  Use when: acceptable to lose a few minutes of writes (caches, session stores)

AOF (Append-Only File — like WAL):
  appendonly yes
  appendfsync everysec   # fsync every second (up to 1 second data loss)
  # appendfsync always   # fsync every write (no data loss, 2× slower)
  # appendfsync no       # OS decides when to fsync (fastest, most data loss risk)
  
  Pros: near-zero data loss (everysec: max 1 second), can replay to exact state
  Cons: larger file, slower restart (replay all commands), needs periodic rewrite
  Use when: Redis is primary data store (not just cache)

RDB + AOF (recommended for primary Redis):
  Best of both: fast restart from RDB, catch-up via AOF since last RDB snapshot
  Use when: Redis is a primary data store with durability requirements
```

### 3. Cache Design Patterns — The Full Engineering Picture

#### Cache-Aside (Lazy Loading) — The Most Common

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache-Aside (Lazy Loading)** — The application checks the cache first; on a miss it loads from the database and then stores the result in the cache; on a write it updates the database and deletes the cache entry. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Python** — A popular, readable programming language. The code in this chapter is mostly Python. A *programming language* is a way of writing instructions that a computer can follow.

**Code comment (`#`)** — In Python, anything after `#` on a line is a note for humans, ignored by the computer. Lua uses `--`.

**Function (`def`)** — A named, reusable set of instructions. `def get_user(user_id: str) -> User:` defines a function called `get_user`. The word `def` means "define".

**Parameter and type hint (`user_id: str`)** — `user_id` is the input given to the function. `: str` is a hint that it is a string (text). `-> User` is a hint that the function returns a `User` object. Hints help readers; Python doesn't enforce them.

**Variable (`cached = ...`)** — A named box holding a value. `=` stores the value on the right into the name on the left.

**f-string (`f"user:{user_id}"`)** — Text with placeholders. The `f` before the quote means that `{user_id}` is replaced by the variable's value. If `user_id` is `789`, the result is `user:789`.

**`redis.get(cache_key)`** — Calls the Redis library's "get" command to read the key. `redis` here is an object connected to the Redis server (provided by a library such as `redis-py`). It returns nothing (`None`) on a miss.

**`if cached:` / `return`** — `if` runs the indented lines below only when the condition is true. A non-empty value counts as true. `return` ends the function and hands a value back to whoever called it.

**`User.from_json(cached)`** — Builds a `User` object from stored JSON text. *(JSON is explained in "String" above)* A *class* method that converts text into a structured object.

**`db.query("SELECT * FROM users WHERE id = ?", user_id)`** — Asks the database a question in SQL. `SELECT *` means "fetch all columns", `FROM users` names the table, `WHERE id = ?` filters to the row with the matching id. The `?` is a placeholder filled in safely from `user_id` (this prevents "SQL injection", where an attacker sneaks commands into input).

**`if not user:`** — True when the query returned nothing, i.e. the user doesn't exist.

**Negative caching** — Also caching the answer "this does not exist". Otherwise repeated requests for a non-existent id would hit the database every time.
- *Example:* `redis.setex(cache_key, 60, "__NOT_FOUND__")` stores a marker string for 60 seconds.

**`redis.setex(key, seconds, value)`** — "SET with EXpiry": store a value with a TTL in one atomic step. `3600` seconds = 1 hour.

**`raise UserNotFound(user_id)`** — Stop normally and signal an error (an *exception*) to the caller. `UserNotFound` is a custom error type.

**`dict` / `data: dict`** — A dictionary: a collection of named values like `{"name": "Alice"}`.

**`db.execute("UPDATE users SET ... WHERE id = ?", ...)`** — Runs a SQL statement that changes data. `UPDATE users SET ...` changes columns of matching rows.

**`redis.delete(...)`** — Removes a key. This is the *invalidation* step: delete rather than update, so the next read will load fresh data.

**Source of truth first** — The order matters: write the database first (the official copy), then touch the cache.

**Graceful degradation** — When a part fails, the system gets slower or loses a feature instead of crashing completely. If the cache dies, Cache-Aside still works by asking the database.

**Read-your-writes** — The expectation that after you change something, your next read shows your change. It can break when a stale copy is still cached or a database replica is behind.

**Replication lag** — A database *replica* is a copy kept in sync with the main database; *lag* is the delay before a change reaches it. Reading from a lagging replica returns old data.

**Round trip / hop** — One message out and back (a "hop" is one step between components). A miss costs several: cache, database, then the cache again.

**Race condition** — A bug that depends on unlucky timing between concurrent actions. *Concurrent* means happening during overlapping periods. Here two requests miss together and both fill the cache, which is harmless but wasteful.

**Thread** — One sequence of instructions being carried out; a server runs many at once to handle many requests.

**✅ / ⚠️ / ❌** — Visual markers: good point, caution, bad point.

*Note:* in this example the negative-cache marker `"__NOT_FOUND__"` is a non-empty string, so the `if cached:` check would treat it as a normal hit and try `User.from_json` on it. A real implementation must check for the marker *before* decoding. The later "Hands-On" version uses a similar marker and checks it first.

</details>

```python
def get_user(user_id: str) -> User:
    cache_key = f"user:{user_id}"
    
    # 1. Check cache
    cached = redis.get(cache_key)
    if cached:
        return User.from_json(cached)    # cache HIT: fast path
    
    # 2. Cache MISS: load from DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if not user:
        # Cache negative result too (prevent DB hammering for non-existent keys):
        redis.setex(cache_key, 60, "__NOT_FOUND__")  # 60-second TTL for negative
        raise UserNotFound(user_id)
    
    # 3. Populate cache
    redis.setex(cache_key, 3600, user.to_json())  # 1-hour TTL
    return user

def update_user(user_id: str, data: dict) -> User:
    # 1. Write to DB (source of truth first)
    updated = db.execute("UPDATE users SET ... WHERE id = ?", user_id, data)
    
    # 2. Invalidate cache (not update — write-through would do that)
    redis.delete(f"user:{user_id}")
    
    return updated
```

**Trade-offs of Cache-Aside:**
- ✅ Cache only populated for data that is actually requested (no wasted memory)
- ✅ Cache failure degrades gracefully (requests go to DB — slow but correct)
- ✅ Simple to implement
- ⚠️ Cache miss causes a "read-your-writes" problem — immediately after a write, the next read misses cache, reads stale DB data (if replication lag), or reads the old cache value if TTL hasn't expired
- ⚠️ Three round trips on cache miss (check cache → miss → read DB → write cache) adds latency on first access
- ⚠️ Race condition: two threads both miss cache → both read DB → both write cache (harmless but wasteful)

#### Write-Through — Always Consistent, Always Warm

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Write-Through** — Every write goes to the database and the cache together, so the cache always holds the newest data for anything written. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Warm cache / pre-warmed** — A cache already containing the data likely to be requested, so reads hit immediately. Write-through leaves each freshly written item in the cache, which is why it is "always warm".

**Critical path** — The chain of steps a request must wait for before it can answer. Putting both writes in the critical path adds their times together.

**Dual-write** — Writing the same information to two different systems (here, database and cache). There is no guarantee both succeed, because the two systems can fail independently.

**Dual-write failure** — One write works and the other fails, leaving the two systems disagreeing.
- *Mitigation* (reducing the harm): write the database first; if the cache write then fails, *delete* the key so that the next read misses and reloads correct data.

**Stale (recap)** — Out of date. *(explained fully in "Importance" above)*

**Atomic (recap)** — All-or-nothing, uninterruptible. *(explained fully in "1. Redis — The Data Structure Server" above)* The heading "Atomic dual-write with Lua" means making several Redis actions happen as one unit.

**Lua** — A small, fast scripting language. Redis can run Lua scripts *inside* itself, and a script runs from start to end without any other command sneaking in. `--` starts a Lua comment.

**Lua script walkthrough:**
- `local user_json = ARGV[1]` — create a variable (`local`) holding the first argument passed in. `ARGV` is the list of extra arguments; Lua counts from 1.
- `local ttl = ARGV[2]` — the second argument, the expiry in seconds.
- `redis.call('SET', KEYS[1], user_json, 'EX', ttl)` — run a Redis command from inside the script: store the JSON under the first key with an expiry. `KEYS` lists the key names the script uses.
- `redis.call('PUBLISH', 'cache:invalidated', KEYS[1])` — announce the key name on a channel so others can react.
- `return 1` — send "success" back to the caller.

**Publish/Subscribe (Pub/Sub) and channel** — A messaging style: programs *subscribe* to a named *channel*, and anything *published* to that channel is delivered to every subscriber, like a radio station.

**Invalidation event** — A message saying "this cache key changed, drop your copy".

**`redis.setex(...)` / `db.execute(...)`** — Store with expiry / run a database change. *(explained fully in "Cache-Aside (Lazy Loading) — The Most Common" above)*

**Trade-off markers ✅ ⚠️** — Good point / caution.

*Note:* the Lua script makes the *cache write and the published event* atomic, not the database write; the database is a different system and cannot join a Redis script. The dual-write risk with the database remains.

</details>

```python
def update_user(user_id: str, data: dict) -> User:
    # Write to cache and DB atomically (or near-atomically):
    updated = db.execute("UPDATE users SET ... WHERE id = ?", user_id, data)
    redis.setex(f"user:{user_id}", 3600, updated.to_json())
    return updated
    # Cache always has the latest value → no stale reads after writes
```

**Trade-offs of Write-Through:**
- ✅ Cache always consistent with DB for data that has been written
- ✅ No cache miss on first read after a write (cache is pre-warmed)
- ⚠️ Write latency = DB write + cache write (both in the critical path)
- ⚠️ Dual-write failure risk: DB write succeeds, cache write fails → inconsistent
  - Mitigation: write DB first, then cache. On cache failure: log and delete key
    (next read will miss and reload from DB — temporarily consistent)
- ⚠️ Caches data that may never be read (writes to cache populate it even if nobody reads it)

**Atomic dual-write with Lua (prevents partial updates):**
```lua
-- Redis Lua script: SET cache + publish invalidation event (atomic)
local user_json = ARGV[1]
local ttl = ARGV[2]
redis.call('SET', KEYS[1], user_json, 'EX', ttl)
redis.call('PUBLISH', 'cache:invalidated', KEYS[1])
return 1
```

#### Write-Behind (Write-Back) — Maximum Write Throughput

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Write-Behind (Write-Back)** — Writes are acknowledged after only the cache is updated; the database is brought up to date later, in the background. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Write throughput** — How many writes per second a system can accept. Because the cache is much faster than the database, this pattern accepts far more.

**Queue / write queue** — A line of tasks waiting to be processed in order. `write_queue.push(...)` puts a "please write this to the database" job at the back of the line.

**Background worker / separate process** — A program running independently of the one serving user requests, doing jobs from the queue. A *process* is a running program with its own memory.

**Code walkthrough:**
- `merge_user_data(get_cached_user(user_id), data)` — read the current cached user and combine it with the new fields.
- `redis.setex(cache_key, 3600, updated_user.to_json())` — store the updated user in the cache for 1 hour. `.to_json()` turns the object into JSON text.
- `write_queue.push({"table": "users", "id": user_id, "data": data, "time": now()})` — enqueue a job. The curly braces make a *dictionary* (named values), and `now()` returns the current time.
- `return updated_user` — answer the caller right away, before the database is touched.
- `while True:` — loop forever.
- `batch = write_queue.pop_batch(max_size=100)` — take up to 100 waiting jobs at once.
- `if batch:` — only act if the batch is not empty.
- `db.batch_execute(...)` — send all those updates to the database together.
- `time.sleep(0.01)` — pause for 0.01 seconds (10 ms) before checking again.

**Batching / write amplification** — *Batching* groups many writes into one trip. *Write amplification* is when one logical change causes extra, wasted physical writes; fewer, bigger batches reduce it.

**Ordering** — If the same record is updated twice, the database must receive the updates in the same order or the older value might end up last.

**Read-after-write to a different node** — You write on one cache server, then a read lands on another server that hasn't got the new data. A *node* is one server in a group.

**Data loss risk** — If Redis crashes before the queue is flushed, the not-yet-saved writes vanish.

**Acceptable-loss data** — View counts, analytics counters, and leaderboard scores can lose a few seconds. Money cannot.

**Latency numbers (0.1 ms vs 5 ms = 50×)** — Cache write ≈ 0.1 ms; database write ≈ 5 ms; `5 ÷ 0.1 = 50` times faster.

**✅ / ❌** — Advantage / serious drawback.

</details>

```python
def update_user(user_id: str, data: dict) -> User:
    cache_key = f"user:{user_id}"
    # 1. Write to cache only (fast path — returns immediately)
    updated_user = merge_user_data(get_cached_user(user_id), data)
    redis.setex(cache_key, 3600, updated_user.to_json())
    
    # 2. Enqueue async DB write
    write_queue.push({"table": "users", "id": user_id, "data": data, "time": now()})
    
    return updated_user

# Background worker (separate process):
def flush_write_queue():
    while True:
        batch = write_queue.pop_batch(max_size=100)
        if batch:
            db.batch_execute("UPDATE users SET ... WHERE id = ?", batch)
        time.sleep(0.01)  # flush every 10ms
```

**Trade-offs of Write-Behind:**
- ✅ Write latency = cache write only (~0.1ms vs 5ms for DB write) → 50× faster writes
- ✅ DB write batching → reduces DB write amplification
- ❌ Data loss risk: if Redis crashes before async flush, writes in cache-only state are lost
- ❌ Read-after-write to a different node may miss the DB-unflushed data
- ❌ Ordering complexity: if multiple writes to same key, must flush in order
- **Use only when:** high write throughput is critical AND data loss of seconds is acceptable (analytics counts, leaderboard scores, view counts — not financial transactions)

#### Read-Through — Cache as Transparent Proxy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Read-Through** — The application only asks the cache; if the cache lacks the value, the *cache layer* loads it from the database itself. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Transparent proxy** — An intermediary the caller doesn't have to think about. The application believes it is just reading data; the cache silently takes care of the database.

**Class / `self` / method** — A *class* bundles data and functions into one named blueprint (`class ReadThroughCache:`). A *method* is a function inside it (`def get(self, key)`). `self` refers to the specific object the method is working on. A method whose name begins with an underscore (`_load_from_db`) is, by convention, meant for internal use only.

**`Optional[bytes]`** — A type hint saying "returns raw bytes, or nothing (`None`)". `bytes` is raw binary data.

**`is not None`** — Tests that a value actually exists. (Different from `if value:` which would also reject empty values.)

**`key.split(":", 1)` and unpacking** — `split(":", 1)` cuts text at the first colon: `"user:789"` becomes `["user", "789"]`. `entity_type, entity_id = ...` assigns each piece to its own variable. An *entity* is a kind of thing you store (a user, a product).

**`==`** — Compares two values for equality (a single `=` stores a value).

**Application code only calls `cache.get(...)`** — The final lines show the simplicity benefit: one call, and the cache handles hits, misses, and loading.

**Coupling** — How tightly two parts depend on each other. Here the cache must know how to query every entity type's table, so changes in the database layout force changes in the cache layer.

**Instrumentation** — Adding measurements (hit rate, timings, error counts) so you can monitor a system. A single access point is easy to instrument.

**Managed cache system** — A cache run for you by a cloud provider. *Amazon ElastiCache* is Amazon Web Services' hosted Redis/Memcached. *Ehcache* is a cache library for Java programs. *DAX* is Amazon's cache for its DynamoDB database.
- *Note:* DAX is a separate product from ElastiCache. It is a read-through cache for DynamoDB only.

**Single point of failure (here: "cache failure → application failure")** — A part whose failure stops everything. With read-through, if the cache is down the application cannot read at all unless you add fallback code.

</details>

```python
# The cache itself handles misses — the application only talks to the cache:

class ReadThroughCache:
    def get(self, key: str) -> Optional[bytes]:
        value = redis.get(key)
        if value is not None:
            return value
        # Cache itself fetches from DB on miss:
        value = self._load_from_db(key)
        if value:
            redis.setex(key, 3600, value)
        return value
    
    def _load_from_db(self, key: str) -> Optional[bytes]:
        # Parse key to determine table/query:
        entity_type, entity_id = key.split(":", 1)
        if entity_type == "user":
            return db.query("SELECT ... FROM users WHERE id=?", entity_id)
        # ... other entity types

# Application code only calls cache.get(key):
user = cache.get(f"user:{user_id}")
```

**Trade-offs of Read-Through:**
- ✅ Application code is simpler — only one interface (the cache)
- ✅ Cache is the single point of access — easier to add instrumentation
- ⚠️ Cache failure → application failure (no fallback to DB without extra code)
- ⚠️ Cache must understand how to load every entity type (coupling)
- ✅ Works well with managed cache systems (Amazon ElastiCache with DAX, Ehcache)

### 4. Cache Eviction Policies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Eviction** — Removing entries from a full cache to make room for new ones. Because RAM is limited, a cache cannot keep everything forever, so it must decide what to throw out.
- *Analogy:* a small desk: to place a new paper on it, you must put another one back in the cabinet.

**`maxmemory`** — A Redis setting that caps how much RAM Redis may use for data (for example 2 GB). When the cap is reached, the eviction policy decides what happens next.

**Policy** — A rule that a program follows automatically. `maxmemory-policy` is the setting that picks Redis's eviction rule.

**Key (recap)** — The label under which a value is stored. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**TTL (recap)** — A countdown after which a key is deleted automatically. *(explained fully in "Learning Objectives" above)* Keys *with* a TTL are called "volatile" in Redis; keys without are "permanent".

**`noeviction` (default)** — Never remove anything. When memory is full, new write commands fail with an error. Safe when Redis holds data you cannot lose.

**OOM (Out Of Memory)** — A program has used all the memory it is allowed (or the machine has). The error text `"OOM command not allowed when used memory > 'maxmemory'"` means Redis refused a write because it is full.

**LRU (Least Recently Used)** — Throw out the key that was accessed longest ago. It assumes "if you haven't used it for a long time, you probably won't need it soon".
- *Analogy:* clearing the item from your desk that you haven't touched for the longest time.

**`allkeys-lru`** — Apply LRU to every key.

**`volatile-lru`** — Apply LRU only to keys that have a TTL. Keys without a TTL are never evicted, which protects permanent data (session state, configuration) but means Redis can still run out of memory if there is nothing evictable.

**LFU (Least Frequently Used)** — Throw out the key that has been used the fewest times in total. It remembers *how often* a key is used, not just *when*.

**`allkeys-lfu`** — Apply LFU to every key.

**Hot key / cold key** — A *hot* key is requested very often (the popular product); a *cold* key is rarely requested.

**Recency vs frequency** — *Recency* = how recently something was used. *Frequency* = how many times it was used. LRU follows recency; LFU follows frequency.

**`volatile-ttl`** — Among keys that have a TTL, remove the ones closest to expiring first.

**`allkeys-random`** — Remove random keys. Only sensible if all keys are equally likely to be requested (uniform access).

**Batch job** — A program that processes lots of data in one go, usually overnight, rather than answering a single user.

**Sequential scan** — Reading through all the items one after another. Scanning 5,000,000 products touches each once.

**Scan resistance** — Being able to survive a big one-off scan without being damaged. LRU is *not* scan-resistant: a scan makes millions of items "recently used", pushing out the genuinely popular ones. LFU is, because the scanned items were each used just once.

**The worked LRU vs LFU scenario** — 1,000 hot pages (1,000 visits each) are cached. A nightly batch job reads 5,000,000 products once each. With LRU, all hot pages get evicted by the newcomers; in the morning every request misses and the database is overwhelmed. With LFU, the one-visit newcomers are evicted first and the hot pages stay.

**Primary data store (recap)** — Where the only copy of important data lives. *(explained fully in "2. Redis Persistence — When Cache Becomes Database" above)*

**Production** — The live system used by real customers, as opposed to a test setup.

*Note:* Redis does not track LRU/LFU perfectly for every key (that would be expensive); it samples a few keys and evicts the best candidate among them. The behaviour described is a close approximation.

</details>

When Redis memory fills up, it must evict keys. The eviction policy determines which keys are removed.

```
Redis maxmemory-policy options:

noeviction (default):
  Write commands fail when memory full.
  Returns error: "OOM command not allowed when used memory > 'maxmemory'."
  Use when: Redis is primary data store, cannot lose data.

allkeys-lru:
  Evict the least recently used key across ALL keys.
  Best for: general cache where you want "most recently accessed" data to stay.

volatile-lru:
  Evict the least recently used key ONLY from keys with a TTL set.
  Keys without TTL (permanent) are never evicted.
  Best for: mix of cached data (with TTL) and permanent data (session state, config).

allkeys-lfu:
  Evict the least frequently used key across ALL keys.
  LFU tracks access frequency (not just recency).
  Better than LRU for: workloads with hot keys accessed very frequently (product catalog).
  Example: "iPhone 15" page cached and accessed 10,000× today — LFU keeps it;
           "obscure product" cached and accessed once — LFU evicts it.

volatile-ttl:
  Evict keys with the shortest remaining TTL first.
  Best for: deliberately managed TTLs where older data should expire first.

allkeys-random:
  Evict random keys. Rarely optimal. Use only if access is truly uniform.
```

**LRU vs LFU — the key insight:**

```
LRU problem (scan resistance):
  Workload: 1,000 hot product pages accessed 1,000× each today.
  Cache full: all 1,000 hot products cached.
  
  Nightly batch job runs: scans ALL 5,000,000 products sequentially.
  LRU: batch job evicts ALL hot products (they weren't "recently used" during scan).
  Next morning: cache is cold. 100% cache misses. Database hammered.
  
LFU solution:
  LFU tracks frequency. Hot products: accessed 1,000× → high frequency.
  Batch job items: accessed 1× → low frequency → LFU evicts them instead.
  Hot products remain cached. Morning traffic: hot products still in cache.
  Cache hit rate recovers immediately.

Use allkeys-lfu for production caches with a mix of hot and cold access patterns.
```

### 5. Cache TTL Strategy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TTL (Time-To-Live)** — The lifetime of a cache entry; when it runs out, the entry is deleted. *(explained fully in "Learning Objectives" above)* TTL is usually written in seconds: 60 = 1 minute, 300 = 5 minutes, 900 = 15 minutes, 3600 = 1 hour, 86400 = 24 hours.

**Expiry** — The moment an entry's TTL reaches zero.

**Hit rate** — The share of requests answered from the cache. *(explained fully in "Memory Hierarchy and Cache Physics" above)* Short TTLs mean entries disappear sooner, so hit rate drops; long TTLs raise it.

**Staleness / acceptable staleness** — How out of date a value may be before it harms users. Different data has different tolerance. *(Stale is explained in "Importance" above)*

**Data volatility** — How often the underlying data changes. A user's balance is very volatile; a company logo is not.

**Table reading guide** — The table pairs each kind of data with how stale it can be and what TTL fits. `<` means "less than" (`< 1 second` = must be under a second old). `—` and `─` characters are just drawing lines.

**User session / explicit invalidation** — A login session should be removed at the exact moment the user logs out, not on a timer, so no TTL is used and the application deletes it itself. *(Explicit invalidation is explained in "6. Cache Invalidation" below.)*

**Balance, inventory** — Account balance and stock levels change constantly and wrongness costs money, so they are cached for 1–5 seconds at most, or read straight from the database.

**Catalog / listing / homepage content / static config / analytics aggregates** — A *catalog* is the list of everything a shop sells; a *listing* is a page of that list; *static config* is settings that rarely change; *aggregates* are summary statistics (totals, averages) which may be computed lazily (only when first asked for).

**Jitter** — A small random amount added to a number so that many items don't all share exactly the same value.
- *Analogy:* asking everyone to arrive "between 9:00 and 9:10" instead of "at 9:00 sharp" so the door isn't jammed.

**Synchronized expiry / coordinated cache miss** — If thousands of entries are created at the same moment with the same TTL, they all expire at the same moment too, and all the requests then miss together and flood the database (a stampede).

**Smoothed-out load** — Work spread evenly over time instead of arriving in one spike.

**Python code walkthrough:**
- `for product in products:` — repeat the indented lines once for each item in the collection `products`.
- `redis.setex(f"product:{product.id}", 300, product.to_json())` — store the product under a key like `product:42` for 300 seconds, as JSON text.
- `import random` — load Python's random-number tools.
- `random.randint(-30, 30)` — pick a random whole number from −30 to 30.
- `ttl = 300 + random.randint(-30, 30)` — a TTL between 270 and 330 seconds, i.e. ±10% of 300.
- `# BAD:` / `# GOOD:` — comments marking the wrong and right way.

**±10%** — "Plus or minus ten percent": the variation allowed either side of 300.

</details>

TTL (Time-To-Live) is the expiry time of a cache entry. Choosing TTL correctly is a balance between:
- Short TTL: fresh data, more DB reads, lower cache hit rate
- Long TTL: stale data risk, fewer DB reads, higher cache hit rate

**TTL design by data volatility:**
```
Data category              Acceptable staleness  TTL choice
─────────────────────────────────────────────────────────
User session               Never stale           No TTL (invalidate explicitly on logout)
User balance, inventory    < 1 second            1-5 seconds (or no cache — read from DB)
User profile               < 1 minute            60 seconds with explicit invalidation on update
Product details            < 5 minutes           300 seconds
Product catalog (listing)  < 15 minutes          900 seconds
Homepage content           < 1 hour              3600 seconds
Static config              < 24 hours            86400 seconds
Analytics aggregates       < 1 day               86400 seconds or lazy compute
```

**TTL jitter — preventing synchronized expiry:**
```python
# BAD: all cache entries expire at the same time → coordinated cache miss → stampede
for product in products:
    redis.setex(f"product:{product.id}", 300, product.to_json())  # all expire in 300s

# GOOD: add random jitter to TTL → stagger expiry → smoothed-out load
import random
for product in products:
    ttl = 300 + random.randint(-30, 30)  # 270-330 seconds (±10% jitter)
    redis.setex(f"product:{product.id}", ttl, product.to_json())
```

### 6. Cache Invalidation — "The Hardest Problem in Computer Science"

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache invalidation** — Deciding when and how to remove or refresh cached copies after the real data changes, so nobody keeps reading old data. *(first preview in "Learning Objectives" above)*

**Phil Karlton's quote** — A famous programmer joke: "There are only two hard things in computer science: cache invalidation and naming things." It is funny because both are far harder than they seem.

**Why it is hard (the four bullet points)** — *Separate systems:* the cache and database are different programs that can't update in one instant. *Concurrent:* things happen at overlapping times. *Network failures:* a message can be lost, leaving one side updated and the other not. *Order matters:* the same two actions in a different order give different results.

**Concurrent / concurrently** — Happening during overlapping periods, so steps from different requests can interleave.

**Strategy** — A planned approach to a problem.

**TTL-based expiry** — Do nothing special on update; just let each entry time out. Pros: no extra code. Cons: the entry may be stale for up to the whole TTL.

**Explicit invalidation (on write)** — The code that changes the data also deletes the cache entry (`redis.delete(...)`). The next read misses and loads fresh data.
- *Code reading:* `def update_product(product_id, new_price):` defines a function; `db.execute("UPDATE products SET price=? WHERE id=?", new_price, product_id)` changes the price in the database (the `?` are filled by the values that follow); `redis.delete(f"product:{product_id}")` removes the cache entry (an f-string builds the key text).

**Race condition (the T1–T5 timeline)** — A bug caused by unlucky timing.
- *Step by step:* T1: reader A misses the cache and starts reading the database. T2: a writer updates the database and deletes the cache key. T3: reader A's query (which began before the update) returns the **old** price. T4: reader A stores that old price in the cache. T5: everyone now reads the stale value for the whole TTL (3600 s = 1 hour). The cache ended up *worse* than if the delete had never happened. This is the "stale set" problem referenced in the exercises.

**Version-based cache keys** — Instead of deleting entries, put a version number in the key (`product:p123:v2`). Updating the data increments the version, so readers look for a different key (`v3`) and can never see the old entry. The old key is abandoned and eventually expires.
- *Analogy:* publishing "Edition 3" of a book and making everyone ask for Edition 3; Edition 2 copies just collect dust.
- *Code reading:* `redis.get(...) or "1"` means "use the stored version, or `"1"` if there is none yet". `Product.from_json(cached)` rebuilds an object from JSON text. `redis.incr(...)` atomically adds 1 to the counter. "Orphaned" means no longer referenced.
- *Drawback:* *key sprawl*: old keys pile up until they expire.

**Event-driven invalidation** — Instead of the application remembering to delete entries, changes to the database automatically trigger deletions.

**CDC (Change Data Capture)** — Reading the database's own record of changes and turning each into an event. *(Debezium, below, is a tool for this.)*

**WAL (Write-Ahead Log)** — A log that a database writes each change into before applying it; it is how databases recover after crashes. CDC tools read this log. It is the true record of every update, so no update can be missed.

**PostgreSQL** — A popular SQL database.

**Debezium** — An open-source tool that reads a database's change log and publishes each change to Kafka.

**Kafka (topic)** — A system for moving huge streams of messages between programs. A *topic* is a named stream of messages (like a channel). "Kafka topic" = the stream where database changes are posted.

**Consumer service** — A small program that reads messages from the topic and acts on them; here it calls `redis.delete` for each updated product.

**Multi-region** — Running in several geographic locations, each with its own cache that must all be invalidated.

**Propagation delay** — The time for a change to travel through the pipeline (database log → Kafka → consumer → Redis), typically 100 ms to 1 second. During that gap the cache is stale.

**Infrastructure** — The supporting systems you must run and monitor (Debezium, Kafka, the consumer). More infrastructure means more that can break.

**Application-level invalidation** — Relying on each piece of application code to remember to invalidate. The text says "someone always forgets", which is why CDC helps when multiple services write to the same database.

</details>

Phil Karlton's quote: "There are only two hard things in computer science: cache invalidation and naming things." Cache invalidation is hard because:
- The cache and database are separate systems that must be kept in sync
- Updates happen concurrently with reads
- Network failures can leave them partially synchronized
- The order of operations matters

**Strategies:**

**TTL-based expiry (simplest, least precise):**
```
Cache entry expires after N seconds → stale for up to N seconds → reader gets DB value.
Pros: no invalidation code needed; works even if update path doesn't touch cache.
Cons: stale for up to TTL duration; no way to force freshness on update.
Use when: data freshness requirement is coarser than TTL (e.g., product prices
          update infrequently, 5-minute staleness is acceptable).
```

**Explicit invalidation (on write):**
```python
def update_product(product_id, new_price):
    db.execute("UPDATE products SET price=? WHERE id=?", new_price, product_id)
    redis.delete(f"product:{product_id}")  # invalidate cache
    # Next read will miss cache and reload fresh data from DB
```

**Problem: race between invalidation and re-population:**
```
Timeline:
T1: Reader A: cache miss → starts DB query
T2: Writer: UPDATE DB, redis.delete(product:p123)
T3: Reader A: DB query returns OLD value (query started before T2's UPDATE)
T4: Reader A: redis.setex(product:p123, 3600, OLD_VALUE)  ← stale value cached!
T5: New readers: get stale value for 3600 seconds!

Fix: use write-through (update cache AFTER DB update, not before); 
     OR version-based cache keys (product:p123:version:42) — see below.
```

**Version-based cache keys:**
```python
# Each entity has a version counter. Cache key includes version number.
def get_product(product_id):
    version = redis.get(f"product:{product_id}:version") or "1"
    cache_key = f"product:{product_id}:v{version}"
    
    cached = redis.get(cache_key)
    if cached:
        return Product.from_json(cached)
    
    product = db.query("SELECT * FROM products WHERE id=?", product_id)
    redis.setex(cache_key, 86400, product.to_json())
    return product

def update_product(product_id, new_price):
    db.execute("UPDATE products SET price=? WHERE id=?", new_price, product_id)
    # Atomically increment version:
    new_version = redis.incr(f"product:{product_id}:version")
    # Old cache key (e.g., :v1) is now orphaned — will expire naturally
    # Next read will use new key (:v2) and populate fresh data
```

**Event-driven invalidation (via CDC):**
```
Pattern: Database Change Data Capture (CDC) → publish changes → cache subscribers invalidate.

PostgreSQL → Debezium (reads WAL) → Kafka topic → Cache invalidator service
  → redis.delete(f"product:{product_id}") for every product update in Kafka

Advantages:
  - Invalidation is guaranteed even if the application forgot to call redis.delete()
  - Works across multiple cache instances (multi-region)
  - Source of truth is the DB WAL — can't miss an update

Disadvantages:
  - Additional infrastructure (Debezium, Kafka, consumer service)
  - Propagation delay (WAL → Kafka → consumer → Redis): typically 100ms-1s
  - During that window: cache has stale data

Use when: multiple services write to the DB, and all must trigger cache invalidation.
          Application-level invalidation is error-prone (someone always forgets).
```

### 7. Cache Failure Modes

#### Cache Stampede (Thundering Herd on Cache Miss)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache stampede / thundering herd** — When a popular cache entry expires, all the requests that arrive at that moment miss together and all rush to the database to rebuild the same value. "Thundering herd" is the same idea: a herd of animals all moving at once.
- *Analogy:* a shop's popular item runs out and 10,000 customers all phone the warehouse at the same second.

**Concurrent users / requests** — Many at the same time. *10,000 concurrent users* means ten thousand people being served in the same period.

**Cascading failure** — One failure causing the next, like dominoes: database overloaded → requests time out → retries → more load. A *timeout* is giving up after waiting too long.

**Mutex / lock** — A "mutual exclusion" lock lets only one worker proceed at a time. Others wait or take another route.
- *Analogy:* a single key to the stockroom; only the person holding it may go in.

**Singleflight** — A technique (and a library name in Go) where many identical requests are merged into one: one does the work, the rest share its result. Result: "100 requests, 1 database query".

**`SETNX` / `SET key value NX EX 10`** — Atomically create a key only if it doesn't exist and give it a 10-second TTL. If you succeed you "hold the lock". The TTL means the lock disappears even if the holder crashes, so nobody waits forever.

**Backoff** — Waiting a short while before trying again, so retries don't hammer the system. `time.sleep(0.05)` waits 50 milliseconds.

**Code walkthrough (lock):**
- `lock_key = "lock:product:listing:page:1"` — a key name for the lock.
- `redis.set(lock_key, "1", NX=True, EX=10)` — try to take the lock. (In the real Python `redis` library the options are lowercase, `nx=True, ex=10`, as the later Hands-On code shows.)
- `if lock_acquired:` / `else:` — either you got the lock (do the work) or someone else has it.
- `value = db.query(...)` — only the lock holder asks the database.
- `redis.setex(cache_key, 300, value)` — store the answer for 5 minutes.
- `redis.delete(lock_key)` — release the lock.
- `return get_from_cache_or_db(cache_key)` — the waiter calls the same function again (this is *recursion*, a function calling itself), and this time finds the cache filled.
- *Note:* releasing with a plain `delete` can accidentally delete a lock that now belongs to someone else (if your work took longer than the lock's TTL). Production code stores a unique token in the lock and deletes only if the token matches, using a Lua script.

**XFetch (probabilistic early expiration)** — A mathematical trick: before an entry actually expires, each request has a small random chance of refreshing it early; the chance grows as expiry approaches. So *someone* refreshes it just in time and the herd never forms. No lock is needed.
- *Terms:* `redis.pttl(key)` returns the remaining TTL in **milliseconds** (dividing by 1000 gives seconds). `delta` is how long the recompute took. `beta` is a tuning knob (1 is typical). `log(random())` is the natural logarithm of a random number between 0 and 1: always a negative number, with larger magnitudes occasionally, which is the source of the randomness.
- *Reading the formula:* "if the current time, pushed forward by a random amount scaled by how slow recomputing is, passes the expiry time, then refresh now". Slow-to-compute values get refreshed earlier.
- *Note:* the original XFetch compares against the *absolute* expiry timestamp; the snippet mixes "remaining seconds" with "current time", so treat it as pseudocode that shows the idea.
- *Trade-off:* slightly more database reads near the end of the TTL.

**Stale-while-revalidate** — Serve the old (stale) value instantly and refresh it in the background, so no user ever waits for the rebuild.
- *Terms:* *Async task* = a job that runs in the background. *Soft TTL vs hard TTL:* the soft TTL says "this is old enough to refresh"; the hard TTL says "delete it for real". Redis only has the hard one, so the application must remember the soft one itself (for example inside the cached value). `cache_entry.is_stale()` asks "is it past its soft TTL?". *Cold miss* = nothing cached at all, so someone must load it while the user waits.
- *Note:* in the snippet, `.is_stale()` is called before the `None` check; real code should test for `None` first.
- *Trade-off:* data may be stale by up to TTL plus refresh time.

**`#` and indentation** — In the Python-like snippets, `#` starts a comment and indentation shows which lines belong to an `if`/`else`.

</details>

```
Scenario: Product listing page. 10,000 concurrent users.
  Cache key: "product:listing:page:1" with 5-minute TTL.
  At T=0: TTL expires. Key is empty.
  
  All 10,000 concurrent requests:
    1. Check cache → MISS
    2. Query DB to regenerate listing
  
  Result: 10,000 simultaneous DB queries for the same data.
  DB: overwhelmed. Query time: 30 seconds (under load).
  All 10,000 requests waiting 30 seconds. 99% timeout. Cascading failure.

Prevention 1: Mutex/Singleflight lock
  First request on miss: acquires a Redis lock (SETNX lock:product:listing:page:1)
  Other requests: wait for lock to release (or return stale data if available)
  First request: generates value, caches it, releases lock
  Others: re-check cache (now populated), return value
  
  Implementation:
    lock_key = "lock:product:listing:page:1"
    lock_acquired = redis.set(lock_key, "1", NX=True, EX=10)  # 10s lock TTL
    if lock_acquired:
        value = db.query(...)  # only ONE request runs this
        redis.setex(cache_key, 300, value)
        redis.delete(lock_key)
    else:
        # Wait for lock to release, then re-check cache:
        time.sleep(0.05)  # 50ms backoff
        return get_from_cache_or_db(cache_key)

Prevention 2: Probabilistic early expiration (XFetch algorithm)
  Before TTL expires, occasionally re-compute the value:
  
  expiry_time = redis.pttl(cache_key) / 1000.0  # remaining TTL in seconds
  delta = time_to_compute_value  # measured at last recompute (e.g., 0.2 seconds)
  
  # XFetch: recompute if:
  if current_time - delta * beta * log(random()) > expiry_time:
      recompute_and_cache()  # this request races ahead to refresh before expiry
  
  Effect: at 5% of TTL remaining, ~10% of requests proactively recompute.
  Expiry never truly hits zero — cache is refreshed before expiry, not after.
  No lock needed. Trade-off: slightly more DB reads at the end of TTL window.

Prevention 3: Stale-While-Revalidate
  Serve the stale cached value while asynchronously refreshing in the background:
  
  cache_entry = redis.get(cache_key)
  if cache_entry.is_stale():  # TTL < 30 seconds remaining
      async_task(refresh_cache, cache_key)  # background refresh
      return cache_entry.value              # return stale (but fast)
  elif cache_entry is None:
      # True cold miss: must synchronously load
      value = db.query(...)
      cache(cache_key, value)
      return value
  
  Effect: Users never wait for cache refresh. Data may be up to (TTL + refresh_time) stale.
  Trade-off: must track TTL separately from Redis TTL (soft TTL vs hard TTL).
```

#### Cache Avalanche

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache avalanche** — Many different cache entries expire or vanish at the same time, so a huge number of different requests miss at once. A stampede is one key and many requesters; an avalanche is many keys and many requesters.
- *Analogy:* one avalanche of snow bringing down the whole slope, not just one rock.

**Cache stampede (recap)** — Many requests miss on one expired key and rush to the database together. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)*

**Black Friday** — The huge shopping day after US Thanksgiving, famous for traffic spikes that test every system.

**Pre-warm** — Fill the cache before the rush. *(Cache warming: explained fully in "10. Cache Warming Strategies" below.)*

**`SETEX product:* 3600 <value>`** — `SETEX key seconds value` stores a value with a TTL of 3,600 seconds (1 hour). The `*` is a wildcard meaning "every product key"; the line is a shorthand, not a literal command.

**Simultaneous expiry** — Because all 100,000 keys were written at the same moment with the same TTL, they all die at the same moment an hour later.

**Prevention 1: TTL jitter** — Add a random amount (`random.randint(0, 600)` = 0–600 extra seconds) so keys expire over a 10-minute spread instead of all at once. *(Jitter is explained fully in "5. Cache TTL Strategy" above)*

**Prevention 2: Staggered warm-up** — Load keys gradually (1,000 per second → 100 seconds for 100,000 keys) so the warming itself doesn't spike the database or Redis.

**Prevention 3: Tiered TTL** — Longer TTLs for frequently read keys and shorter ones for rarely read keys, so the most important entries rarely expire in bulk.

**Prevention 4: Persistent Redis** — With RDB snapshots (explained in "2. Redis Persistence — When Cache Becomes Database" above), Redis reloads its data after a restart, so a restart doesn't empty the cache. A restart that empties the cache is a common avalanche trigger.

**Database overwhelmed / full outage** — The database is asked for more than it can handle, slows down, and the entire site fails.

</details>

A cache stampede affects one key. A cache avalanche affects many keys simultaneously.

```
Scenario: Black Friday preparation. Team pre-warms 100,000 product pages.
  All cache entries: SETEX product:* 3600 <value>
  (All set at the same time → all expire at the same time)
  
  After 3600 seconds: ALL 100,000 keys expire simultaneously.
  Next 10 seconds: every product page request is a cache miss.
  100,000+ simultaneous DB queries. Database overwhelmed. Full outage.

Prevention:
  1. TTL jitter: expire products over a window, not all at once:
     ttl = 3600 + random.randint(0, 600)  # ±10 minutes variance
  
  2. Staggered warm-up: don't pre-warm all keys simultaneously:
     warm keys at rate: 1,000 keys/second → 100 seconds to warm 100K keys
  
  3. Tiered TTL: most-read keys: longer TTL; rarely-read keys: shorter TTL
     (hot products stay in cache longer → less frequent mass expiry events)
  
  4. Persistent Redis: with RDB snapshots, cache survives restarts
     → no cold-cache on Redis restart (a common avalanche cause)
```

#### Cache Poisoning

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache poisoning** — Bad data (wrong by accident, or planted on purpose) gets stored in the cache, and the cache then serves it to everybody who asks. Normally one bad response only harms one user; a cache multiplies the harm.
- *Analogy:* someone slips a wrong phone number into the printed company directory, and everyone who uses the directory now dials the wrong number.

**Malicious** — Intended to cause harm.

**Attacker** — A person trying to break or abuse a system.

**XSS (Cross-Site Scripting)** — An attack in which a hacker gets their own program code (a *script*) to run inside other people's web browsers by sneaking it into a web page. It can then steal data such as login cookies.

**`<script>steal_cookies()</script>`** — A tag that tells a browser "run this code". Here `steal_cookies()` is an imaginary malicious function.

**Cookie** — A small piece of data a website stores in your browser, often proving that you are logged in. Stealing it can let the attacker impersonate you.

**Payload** — The harmful content delivered by an attack.

**User-generated content / comment** — Text that ordinary users type (comments, reviews). It can never be trusted.

**Sanitize** — Clean input by removing or neutralising dangerous parts (for example, turning `<` into harmless text) before it is displayed.

**SKU (Stock Keeping Unit)** — A unique code identifying one product variant in a shop's inventory.

**Bug (the negative price)** — A mistake in a program. A calculation bug that yields a negative price, cached for an hour, lets 1,000 buyers purchase at the wrong price.

**Validate** — Check that data is sensible (price ≥ 0, id is a number) before accepting or caching it.

**Cache key injection** — If a user can control part of the cache key, they can make it collide with another entry or fill the cache with junk.
- *Code reading:* `request.args.get('id')` reads the `id` parameter from the web address the user sent (user-controlled, therefore dangerous). `int(product_id)` forces it to be a whole number, so junk is rejected (it raises an error).

**Cache versioning (as a fix)** — Increment the version number in the key so that the poisoned entry is orphaned and no longer read.

**Blast radius** — How much damage one failure can do. Caches enlarge it.

</details>

Malicious or buggy data cached, served to all users.

```
Scenario 1: XSS via cached page
  Attacker submits comment with <script>steal_cookies()</script>
  Application caches the page with the malicious comment
  1,000 users load the cached page → all receive the XSS payload

Scenario 2: Bug causes wrong data to be cached
  Product price computation bug: computes negative price for a specific SKU
  Negative price cached for 1 hour → 1,000 users see and purchase at negative price

Prevention:
  1. Validate data BEFORE caching: don't cache unless the value passes validation
  2. Sanitize user-generated content before embedding in cached pages
  3. Short TTL for data derived from user input
  4. Cache keys must be validated (no user-controlled cache key injection):
     BAD:  cache_key = f"page:{request.args.get('id')}"  # user controls key
     GOOD: cache_key = f"page:{int(product_id)}"  # validated and typed
  5. Cache versioning: if poisoned data is cached, increment version → old key orphaned
```

### 8. Redis Cluster — Horizontal Scaling

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Redis instance / node** — One running Redis server. A *node* is one member of a group of servers.

**Horizontal scaling (scale out)** — Handling more load by adding more machines. *Vertical scaling* would mean buying a bigger machine. A single machine has limits (here ~100–200 GB of RAM in practice).
- *Analogy:* adding more checkout lanes versus hiring a faster cashier.

**Shard / sharding** — Splitting a big data set into pieces (*shards*) and storing each piece on a different machine. Together the machines hold everything.
- *Analogy:* splitting an encyclopedia into volumes, each on a different shelf.

**Redis Cluster** — Redis's built-in sharding and failover system. *(first preview in "Learning Objectives" above)*

**Hash function / CRC16** — A *hash function* turns any text into a number in a fixed-looking, evenly scattered way: the same text always gives the same number, but similar texts give very different numbers. *CRC16* is one such function that produces a 16-bit number (0–65,535).

**Hash slot** — A numbered bucket. Redis Cluster has exactly 16,384 slots (that is 2¹⁴, "two to the power 14"). The slot for a key is `slot = CRC16(key) % 16384`.

**`%` (modulo)** — The remainder after dividing. `17 % 5 = 2`. So `CRC16(key) % 16384` always yields a number from 0 to 16,383.

**Primary / replica** — A *primary* node accepts writes and owns data. A *replica* keeps a live copy of its primary; if the primary dies, the replica can be promoted to take over. This is where high availability comes from.
- *Analogy:* a head chef and a sous-chef who has watched everything and can take over.

**6-node cluster (3 primaries, 3 replicas)** — Each primary owns a range of slots: A = 0–5460, B = 5461–10922, C = 10923–16383 (about a third each). Replica A′, B′, C′ mirror them.

**Example routing** — Key `user:789` → CRC16 → slot 2,156 → Primary A. Key `product:p123` → slot 8,734 → Primary B. (The numbers are illustrative.)

**Client library (redis-py-cluster, Jedis Cluster)** — A package of code your application uses to talk to Redis. "Cluster-aware" ones compute the slot for you and send the request to the right node. *Jedis* is the Java Redis library.

**Multi-key operation** — A command touching several keys at once. `MGET` reads many keys in one call; a *pipeline* batches many commands into one network trip; `MULTI/EXEC` runs a group of commands as a unit. In a cluster they all require the keys to be in the same slot.

**Hash tags (`{user:789}:profile`)** — If a key contains text in `{curly braces}`, Redis hashes **only** that part. So `{user:789}:profile` and `{user:789}:orders` land in the same slot, and can be fetched together. Without the braces they may be on different nodes.

**Resharding** — Moving slots between nodes to rebalance, for example after adding a node.

**Resharding commands (explained one by one):**
- `CLUSTER MEET D` — tells the cluster "meet the new node D", introducing it.
- `CLUSTER SETSLOT 10000 IMPORTING D` — tells node D it will receive slot 10,000.
- `CLUSTER SETSLOT 10000 MIGRATING C` — tells node C it is giving slot 10,000 away.
- `redis-cli --cluster reshard` — the command-line tool that automates moving the keys. `redis-cli` is Redis's text command tool; `--cluster reshard` is an option that starts the resharding wizard.
- *Note:* in practice `redis-cli --cluster reshard` or `rebalance` performs all of these steps for you; the manual `SETSLOT` commands are shown for understanding (and in real use the node-id, not a letter, is passed).

**MOVED / ASK redirections** — When a client asks the wrong node for a key, the node replies "that slot now lives over there": `MOVED` (permanent) or `ASK` (temporary, during migration). Cluster-aware client libraries follow these redirects automatically.

**Online / no downtime** — The cluster keeps serving requests while the move happens.

**Cluster limitations (the code block):**
- *Maximum 16,384 nodes (one per slot) — in practice 100–300* — a theoretical ceiling (one slot per node); Redis's own advice is to stay at around 1,000 nodes at most, and most clusters are far smaller.
- *CROSSSLOT error* — the error you receive when a multi-key command touches keys in different slots.
- *Pub/Sub is cluster-wide* — a message published on any node reaches subscribers on all nodes. (Pub/Sub: explained in "Write-Through — Always Consistent, Always Warm" above.)
- *Lua scripts: all keys must be on the same slot.*
- *`SCAN`* — a command that walks through keys in small steps; in a cluster it covers only one node, so you must repeat on each node.

</details>

A single Redis instance is limited by memory of one machine (~100-200 GB in practice). Redis Cluster shards data across multiple nodes.

```
Redis Cluster architecture:
  16,384 hash slots total
  Each key mapped to: slot = CRC16(key) % 16384
  
  6-node cluster (3 primaries, 3 replicas):
    Primary A (slots 0-5460):    → Replica A'
    Primary B (slots 5461-10922): → Replica B'
    Primary C (slots 10923-16383): → Replica C'

  key "user:789" → CRC16 → slot 2,156 → Primary A handles it
  key "product:p123" → CRC16 → slot 8,734 → Primary B handles it

  Client library: redis-py-cluster, Jedis Cluster → handles routing transparently

Hash tags for multi-key operations:
  Redis Cluster requirement: multi-key operations (MGET, pipeline, MULTI/EXEC)
  must touch keys on the SAME slot (same node).
  
  Force same slot with hash tags: {user:789}:profile and {user:789}:orders
  → Both use "user:789" for hash → same slot → can MGET together
  
  Without hash tag: user:789:profile and user:789:orders may be on different nodes
  → Cannot MGET in one call → must use two separate GET calls
```

**Resharding (adding nodes):**
```
Add node D (new primary for slots 10000-12000, moved from C):
  1. CLUSTER MEET D → introduce D to cluster
  2. CLUSTER SETSLOT 10000 IMPORTING D → D ready to receive slot 10000
  3. CLUSTER SETSLOT 10000 MIGRATING C → C starts migrating slot 10000
  4. redis-cli --cluster reshard → moves keys from C to D for slots 10000-12000
  5. During migration: reads/writes to migrating slots are redirected (MOVED/ASK errors)
     Client libraries handle ASK redirects transparently
  
  No downtime: resharding is online, clients continue operating during migration.
  Duration: depends on key count → 1M keys takes ~1-2 minutes per slot.
```

**Redis Cluster limitations:**
```
- Maximum 16,384 nodes (one per slot) — in practice: 100-300 nodes
- No cross-slot transactions (MULTI/EXEC with different slots → CROSSSLOT error)
- Pub/Sub is cluster-wide (publish on any node → all nodes receive)
- Lua scripts: all keys must be on same slot
- SCAN iterates one node at a time → use SCAN on each node for cluster-wide scan
```

### 9. Redis vs Memcached

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Memcached** — A simple, older, very fast, in-memory cache. It stores only plain values (text/bytes) under keys. No special data types, no saving to disk. Many large companies (Facebook, as you will see later) use it.

**Redis (recap)** — A richer in-memory data store with many data types and options. *(explained fully in "Importance" above)*

**Table row terms:**
- **Data types** — Redis supports String, Hash, List, Set, ZSet (sorted set), Stream and HLL (HyperLogLog); Memcached supports only strings (all explained in "1. Redis — The Data Structure Server" above).
- **Persistence** — saving to disk (RDB + AOF for Redis). Memcached is "pure memory": restart = empty. *(See "2. Redis Persistence — When Cache Becomes Database" above.)*
- **Replication** — Keeping a live copy of data on another server. *Primary-replica* = one main server with copies. Memcached has no built-in replication.
- **Transactions (MULTI/EXEC, optimistic)** — Grouping commands so they run together. Redis's version is *optimistic*: it assumes nobody interferes and checks afterwards. *(Details in "Redis MULTI/EXEC — Optimistic Transactions" below.)*
- **Pub/Sub** — Publish/subscribe messaging, built into Redis.
- **Lua scripting** — Running small scripts inside Redis so several steps happen atomically.
- **Memory efficiency** — How much RAM overhead each key costs; Memcached is slightly leaner per key.
- **Multithreading** — A *thread* is one stream of work inside a program; *multithreaded* means it uses several at once, using several CPU cores. Redis processes commands on one thread (and since version 6.0 uses extra threads only for reading/writing network data). Memcached uses many threads for everything, so one big machine can serve more.
- **Community** — The size and activity of the group of people maintaining and helping with the software.
- **AWS managed (ElastiCache)** — AWS (Amazon Web Services) is Amazon's cloud. *ElastiCache* is its service that runs Redis or Memcached for you, so you don't manage the servers. "Managed" = the provider does upgrades and failover.

**`6.0+`** — Version 6.0 and later.

**Failover / HA (High Availability)** — Automatically switching to a backup when the main server fails, keeping the service up. *Redis Sentinel* is a Redis helper program that watches a primary-replica pair and promotes a replica automatically.

**Expertise** — Team experience. Sticking to what your team already knows is a valid reason.

**Throughput per node** — The number of operations one server handles per second.

**Key-string cache** — A cache that only needs "look up value by key".

</details>

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data types | String, Hash, List, Set, ZSet, Stream, HLL | String only |
| Persistence | RDB + AOF | None (pure memory) |
| Replication | Primary-replica, Redis Cluster | None built-in |
| Transactions | MULTI/EXEC (optimistic) | None |
| Pub/Sub | Built-in | None |
| Lua scripting | Built-in (atomicity) | None |
| Memory efficiency | Good | Slightly better (less overhead per key) |
| Multithreading | IO multithreaded (6.0+) | Fully multithreaded |
| Community | Large, active | Older, declining |
| AWS managed | ElastiCache for Redis | ElastiCache for Memcached |

**When to choose Memcached:**
- Pure key-string cache with no advanced features needed
- Extremely high throughput per node (Memcached's multithreaded design wins)
- Large cache clusters where simplicity > features
- Teams that have existing Memcached expertise

**When to choose Redis (almost always):**
- Need data types beyond strings (leaderboards, rate limiting, queues)
- Need persistence (session store, primary data store)
- Need replication and automatic failover (Redis Sentinel or Cluster)
- Need Pub/Sub or Streams
- Need Lua scripting for atomic operations

### 10. Cache Warming Strategies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache warming** — Filling a cache with the data you expect to need before (or soon after) it starts serving traffic, so users don't suffer lots of slow misses.
- *Analogy:* a restaurant preparing ingredients before opening time.

**Cold cache** — An empty cache, e.g. after a restart, a deployment, or the first launch. Every request misses until it has been filled; this resembles an avalanche. *(explained fully in "Learning Objectives" above)*

**Deployment** — Releasing a new version of a program to the live servers.

**Strategy 1: Lazy warming** — Do nothing special; user traffic fills the cache over time. Simple, but the first users are slow and a traffic peak right after the deploy hits the cold cache and spikes the database.

**Strategy 2: Eager warming** — Run a script that loads the most important data *before* real traffic arrives.
- *Code reading:* `top_products = db.query("SELECT * FROM products ORDER BY view_count DESC LIMIT 10000")` asks the database for the 10,000 most-viewed products (`ORDER BY view_count DESC` sorts by views from highest to lowest; `LIMIT 10000` keeps only 10,000). The `for` loop then stores each product in Redis for an hour (`3600`), and `time.sleep(0.001)` pauses 1 ms between writes so it does about 1,000 writes per second without overwhelming Redis.
- *`warm_cache_script.py`* — the name of a Python script file (`.py` marks Python).

**Strategy 3: Traffic replay** — Record real requests from production and replay them against the new cache.
- *GoReplay* — an open-source tool that records and replays HTTP traffic. *HTTP* is the protocol (set of rules) web browsers and servers use to talk.
- *Shadow traffic mirroring* — Copying live requests to a test system, whose answers are ignored, to prepare it under real conditions.

**Strategy 4: Standby cache cluster** — Keep a second, always-ready cache fed with the same writes. If the main one fails you *promote* (switch over to) the standby, which is already warm.
- *Replication* — continuously copying data to another server. *(Pub/Sub is explained in "Write-Through — Always Consistent, Always Warm" above.)*
- *Failover* — switching to the backup.

**Hot data** — The small share of data that gets most of the requests; the best candidates for warming.

</details>

A cold cache (after Redis restart, new deployment, first launch) causes the same effect as a cache avalanche — all requests miss until the cache is warm.

```
Strategy 1: Lazy warming (no pre-warming)
  Let cache warm naturally via user traffic.
  First N users: slower (cache miss → DB read)
  After N minutes: cache is warm for hot data
  Problem: peak traffic after deployment hits cold cache → database spike

Strategy 2: Eager warming (pre-warm before traffic hits)
  Before deploying or restarting:
    warm_cache_script.py:
      top_products = db.query("SELECT * FROM products ORDER BY view_count DESC LIMIT 10000")
      for product in top_products:
          redis.setex(f"product:{product.id}", 3600, product.to_json())
          time.sleep(0.001)  # 1K writes/second (don't overwhelm Redis)
  
  After script: Redis is warm. Deploy → traffic hits warm cache immediately.

Strategy 3: Cache warming via traffic replay
  Before production deployment: replay recent production traffic against the new cache.
  Tools: GoReplay (replay HTTP traffic), shadow traffic mirroring.

Strategy 4: Standby cache cluster
  Keep a standby Redis cluster that receives all writes (via replication or Pub/Sub).
  During failover: promote standby → no cold cache → instant warmth.
```

---

## Step-by-Step Execution

### Designing a Cache Layer for a Product API

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**API (Application Programming Interface)** — A defined way for one program to ask another program for something. A "Product API" is the service that other programs (the website, the mobile app) call to get product information.
- *Analogy:* a restaurant menu and waiter: you pick from a set of allowed requests and get a predictable answer.

**Product detail page** — The page showing one product's name, price, description and photos.

**Catalog** — The full list of products a shop sells. "100K catalog" means 100,000 products.

**p99 latency** — The time under which 99 out of every 100 requests finish. It describes the *slow tail* of experience: if p99 is 45 ms, then 1 request in 100 takes longer than 45 ms. Engineers watch p99 rather than the average because slow requests are what users notice.
- *Example:* if 100 requests take 10 ms except one that takes 3 seconds, the average looks fine but p99 shows the pain.

**`10× load`** — Ten times as much traffic. Here, p99 would rise from 45 ms to 450 ms because the database would be ten times busier.

**Requirement** — A condition the design must satisfy ("p99 under 50 ms").

**Step 1: Identify what to cache** — Cache data that is read often and changes rarely (product details: 80% of reads). Do not cache data that changes every second and must be exactly right (inventory count) or is private to each user and changes often (a user's cart).

**Cache-Aside + explicit invalidation** — Check the cache first, fall back to the database, and delete the cache entry when a product is updated. *(Cache-Aside: explained fully in "Cache Design Patterns — Side by Side" above.)* It is chosen because products change rarely (fewer than 10 updates a day) but are read millions of times a day.

**Write-through (recap)** — Updating cache and database together on every write. It would slow the rare product updates just to speed up reads that are already fast, so it is rejected here. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Acceptable staleness** — The maximum age of data that users can tolerate (5 minutes). *(Stale: explained in "Importance" above.)*

**TTL 300 seconds + jitter (±30 s)** — Entries last 5 minutes with a random ±30 s so they don't all expire together. *(explained fully in "5. Cache TTL Strategy" above)*

**Eviction policy `allkeys-lfu`** — When memory is full, remove the least frequently used key; popular products stay. *(explained fully in "4. Cache Eviction Policies" above)*

**Memory sizing arithmetic** — A 2 GB Redis holds about 2,000,000 KB ÷ 5 KB ≈ 400,000 products, four times the 100,000-product catalog, so the entire catalog could fit.

**Stampede prevention (SETNX lock + stale-while-revalidate)** — Use a lock so only one request rebuilds an expired entry, and serve slightly old data while it does. A *lock TTL of 5 seconds* is the maximum time the lock can be held, so a crash can't block everyone forever. *(Both explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above.)*

**CDC (Change Data Capture) / Debezium / Kafka / WAL** — A pipeline that reads the database's change log and turns each change into a message that triggers a cache deletion. *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**Belt-and-suspenders** — An idiom: using two protections at once (a belt and braces to hold up trousers) so if one fails, the other still works. Here: application-level invalidation *and* CDC-driven invalidation.

**Monitoring** — Continuously measuring a running system so you notice problems early.

**Prometheus** — A widely used open-source system that regularly collects numeric measurements ("metrics") from programs and stores them so you can graph them and set alerts.

**`redis_exporter`** — A small helper program that reads statistics from Redis and presents them in the form Prometheus understands.

**Metrics named in the text:**
- `redis_keyspace_hits_total` and misses — counters of how many lookups were hits / misses. *Hit rate = hits ÷ (hits + misses)*. Target: over 95%.
- `redis_evicted_keys_total` — how many keys Redis has removed because memory ran out. Evictions on a cache that should be warm and roomy are a warning sign.
- `redis_memory_used_bytes` — how much RAM Redis is using (memory pressure).
- `redis_commands_duration_seconds` — how long Redis commands take.

**Alert** — An automatic notification (to an engineer's phone, for instance) when a metric crosses a threshold: "hit rate below 90% for more than 5 minutes".

**Counter / total** — A measurement that only ever goes up (the `_total` suffix); you compute rates from differences between readings.

</details>

```
Requirement: Product detail page. 100K product catalog. p99 latency must be < 50ms.
Current: PostgreSQL query, p99 = 45ms (at current load). At 10× load: p99 = 450ms.

Step 1: Identify what to cache.
  Cache: product detail by product_id (80% of reads are product lookups)
  Don't cache: inventory count (changes every second, strong consistency required)
              user's cart (user-specific, invalidated frequently)

Step 2: Choose cache pattern.
  Cache-Aside + explicit invalidation on product updates.
  Reason: products update rarely (< 10/day), reads are frequent (millions/day).
  Write-through adds latency to product updates (uncommon) to benefit reads (common).

Step 3: Choose TTL.
  Product data changes: max once per hour in normal operation.
  Acceptable staleness: 5 minutes (display may lag behind actual price for 5 min).
  TTL: 300 seconds + jitter(±30s)

Step 4: Choose eviction policy.
  allkeys-lfu: hot products (iPhone, etc.) stay; niche products evicted.
  Memory limit: 2 GB Redis instance → at ~5 KB per cached product: ~400K products
  (4× more than catalog size → entire catalog fits in cache if needed).

Step 5: Implement stampede prevention.
  Use Redis SETNX lock on cache miss + 50ms stale-while-revalidate.
  Lock TTL: 5 seconds (max time to query DB and populate cache).

Step 6: Implement invalidation.
  On product update: redis.delete(f"product:{product_id}")
  Add CDC (Debezium) as backup: WAL change → Kafka → invalidation consumer.
  (Belt-and-suspenders: both application-level AND CDC-driven invalidation.)

Step 7: Monitor.
  Prometheus metrics (via redis_exporter):
    redis_keyspace_hits_total / (hits + misses) → hit rate (target: > 95%)
    redis_evicted_keys_total → eviction rate (alert if > 0 on warm cache)
    redis_memory_used_bytes → memory pressure
    redis_commands_duration_seconds → command latency
  
  Alert: cache hit rate < 90% for > 5 minutes → investigate
  Alert: eviction rate > 0 → memory limit too small, or cache is full of cold keys
```

---

## Deep Dive

### Redis MULTI/EXEC — Optimistic Transactions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Transaction** — A group of operations that must succeed or fail together, as one unit. The classic example is a bank transfer: take $100 from Alice and give $100 to Bob; doing only the first half would lose money.

**SQL transaction vs Redis transaction** — A SQL database's transaction can roll back (undo) everything if something goes wrong and can include "if…then" logic. A Redis `MULTI/EXEC` transaction only guarantees that the queued commands run together without any other client's command in between. It cannot undo, and it cannot make decisions.

**`MULTI` / `EXEC`** — `MULTI` means "start queueing commands"; `EXEC` means "now run the queue". Nothing runs until `EXEC`.

**Interleaving** — Commands from different clients getting mixed in between each other's steps. `MULTI/EXEC` prevents it for the queued group.

**Pipeline (`redis.pipeline()`)** — A helper object that collects commands to send in one batch over the network. `pipe.execute()` sends them and returns a list of results.

**Code walkthrough (first example):**
- `pipe = redis.pipeline()` — make a pipeline object.
- `pipe.multi()` — start the transaction block.
- `pipe.incr("account:A")` / `pipe.decr("account:B")` — queue "add 1 to A" and "subtract 1 from B".
- `results = pipe.execute()` — run both together and collect the answers.
- *Limitation:* `INCR` on a missing key creates it at 1, and there is no way to say "only if A exists".

**Optimistic concurrency control (OCC)** — A way of handling simultaneous changes by *assuming* nobody else interferes, doing your work, and checking at the end whether anything changed; if so, you retry. The opposite (*pessimistic*) is to lock the data first so nobody else can touch it.
- *Analogy:* editing a shared document and, before saving, checking that nobody saved a newer version meanwhile.

**Concurrency** — Several things in progress during overlapping times.

**Compare-and-swap (CAS)** — "Change this value only if it still equals what I read earlier." It's the building block of optimistic control.

**`WATCH key`** — Tells Redis "tell me if this key changes before my transaction runs". If it changes, `EXEC` aborts the whole transaction without running anything.

**Code walkthrough (second example):**
- `with redis.pipeline() as pipe:` — use the pipeline and clean it up automatically afterwards.
- `while True:` — keep trying until it works (retry loop).
- `try: ... except redis.WatchError:` — attempt the steps; if the library reports that a watched key changed, jump to the `except` part.
- `pipe.watch("account:balance")` — start watching.
- `balance = int(pipe.get("account:balance"))` — read the balance and convert text to a whole number (`int`).
- `if balance < 100: raise InsufficientFunds()` — refuse if not enough money.
- `pipe.multi()` / `pipe.decrby("account:balance", 100)` / `pipe.execute()` — queue "subtract 100" and run it. If someone changed the balance after `WATCH`, this fails.
- `break` — leave the loop on success. `continue` — go round again to retry.

**Note:** the text says the transaction "returns None" when aborted. That is what the raw Redis protocol returns; the Python library turns it into a `WatchError` exception, which is exactly what the code catches.

**Abort / retry** — Cancel what you were doing / try again.

</details>

Redis transactions (MULTI/EXEC) are NOT the same as SQL transactions:

```python
# MULTI/EXEC: queue commands, execute atomically (no interleaving)
pipe = redis.pipeline()
pipe.multi()
pipe.incr("account:A")
pipe.decr("account:B")
results = pipe.execute()
# Commands execute atomically — no other command runs between INCR and DECR
# BUT: if "account:A" doesn't exist, INCR creates it at 1 — no conditional logic

# WATCH: optimistic concurrency (compare-and-swap)
with redis.pipeline() as pipe:
    while True:
        try:
            pipe.watch("account:balance")      # watch the key
            balance = int(pipe.get("account:balance"))
            
            if balance < 100:
                raise InsufficientFunds()
            
            pipe.multi()
            pipe.decrby("account:balance", 100)
            pipe.execute()                     # fails if balance was modified since WATCH
            break
        except redis.WatchError:
            continue  # retry if another client modified balance between WATCH and EXECUTE
```

**WATCH semantics:** If any WATCHed key is modified between `WATCH` and `EXECUTE`, the entire transaction is aborted (returns None). This is Optimistic Concurrency Control at the Redis level.

### Redis Lua Scripts — True Atomicity

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Atomic / atomicity** — Happening completely or not at all, with nothing able to sneak into the middle. *(explained fully in "1. Redis — The Data Structure Server" above)*

**Conditional logic** — "If this, then that, otherwise something else." `MULTI/EXEC` can't branch on results; Lua scripts can.

**Lua** — A small scripting language that Redis can run inside itself. Because Redis is busy running your script, no other client command can run in the middle, so the entire script acts as one atomic step. *(first explained in "Write-Through — Always Consistent, Always Warm" above)*

**`KEYS` and `ARGV`** — The two lists given to a script: `KEYS[1]` is the first Redis key it will touch; `ARGV[1]`, `ARGV[2]` are extra values (numbers or text). Lua counts from 1, not 0.

**Rate limiter** — A guard limiting how many actions a user may take in a period. *(explained fully in "1. Redis — The Data Structure Server" above)*

**Script walkthrough:**
- `local current = redis.call('INCR', KEYS[1])` — add 1 to the counter and remember the new value in a variable called `current`.
- `if current == 1 then redis.call('EXPIRE', KEYS[1], ARGV[2]) end` — if this is the first request in the window, start the countdown (`EXPIRE`, with the window in seconds). `==` tests equality; Lua's `if … then … end` wraps the block.
- `if current > tonumber(ARGV[1]) then return 0 end` — if the count exceeds the limit (`tonumber` turns text into a number, because arguments arrive as text), answer `0` = rate limited.
- `return 1` — otherwise `1` = allowed.
- `--` begins a comment.

**Fixed-window counter** — Counting requests in fixed periods (e.g. each minute). Here the Python code builds a key containing the current window number so each minute gets its own counter.

**Python code walkthrough:**
- `redis.register_script("""...""")` — send the script to Redis once. The triple quotes `"""` allow a text spanning many lines. Redis stores it and refers to it by a fingerprint called a **SHA** (a short code computed from the script's text), so later calls need not resend the whole script.
- `def check_rate_limit(user_id: str, limit: int = 100, window: int = 60) -> bool:` — a function with default values: limit 100 requests per 60 seconds; it returns a `bool` (True/False).
- `int(time.time() // window)` — `time.time()` is the current Unix time in seconds; `//` is *floor division* (divide and drop the remainder). This gives the number of the current window, so the key changes each minute.
- `rate_limit_script(keys=[key], args=[limit, window])` — run the script with those keys and arguments.
- `return result == 1` — True if allowed.

**"Single atomic operation from the perspective of all other clients"** — Other clients see either the state before the script or after it, never a half-finished state.

</details>

For complex atomic operations that MULTI/EXEC can't express (conditional logic):

```lua
-- Lua script: atomic check-and-set (rate limiter)
-- KEYS[1]: rate limit key (e.g., "rate:user:789:minute")
-- ARGV[1]: limit (e.g., "100")
-- ARGV[2]: window (e.g., "60")
-- Returns: 1 if allowed, 0 if rate limited

local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[2])
end
if current > tonumber(ARGV[1]) then
    return 0  -- rate limited
end
return 1  -- allowed
```

```python
# Register script for efficiency (script SHA cached server-side):
rate_limit_script = redis.register_script("""
    local current = redis.call('INCR', KEYS[1])
    if current == 1 then redis.call('EXPIRE', KEYS[1], ARGV[2]) end
    if current > tonumber(ARGV[1]) then return 0 end
    return 1
""")

def check_rate_limit(user_id: str, limit: int = 100, window: int = 60) -> bool:
    key = f"rate:{user_id}:{int(time.time() // window)}"
    result = rate_limit_script(keys=[key], args=[limit, window])
    return result == 1
```

Lua scripts execute atomically in Redis — no other command can interleave. The entire script is a single atomic operation from the perspective of all other clients.

---

## Real-World Example

### Facebook's Memcache at Scale (McRouter)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Facebook (Meta)** — The social network. It serves billions of users and is one of the largest users of caching in the world.

**Memcached ("Memcache")** — A simple in-memory cache: stores values by key, no special data types, no saving to disk. *(explained fully in "9. Redis vs Memcached" above)*

**Research paper ("Scaling Memcache at Facebook", 2013)** — A published technical article by Facebook's engineers describing their design and the lessons they learned. Engineers study it as a classic case study.

**Scale** — Size of usage; "at Facebook scale" means billions of requests per day.

**Region** — A geographic area (for example "US-East") that contains one or more data centers. A *data center* is a building full of servers.

**Hundreds of servers per region** — The cache is itself a large cluster because one machine can't hold the data.

**Proxy** — A middleman program forwarding requests. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**McRouter** — Facebook's proxy for Memcached (the name means "Memcache Router"). Applications talk to McRouter; McRouter decides which cache server holds each key, copies data between servers, and handles failures.

**Routing** — Choosing the correct destination for each request.

**Replication lag across regions** — Data copied to a faraway region arrives with a delay, so the regions briefly disagree: a source of consistency problems. *(Consistency: explained fully in "Prerequisites" above.)*

**Lease mechanism** — When a client misses a key, Memcache hands it a *lease token*: a unique ticket giving it the exclusive right to fill that key. Others who miss the same key are told to wait or are given a slightly old value. The token is cancelled if the key is deleted or updated meanwhile.
- *Analogy:* a numbered ticket: only the person holding the ticket for the "fetch it from the warehouse" job is allowed to do it.

**Thundering herd** — The same as a cache stampede. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)* The lease means only one client queries the database per miss.

**Stale set** — A client reads an old value from the database, then (much later) writes it into the cache, overwriting a newer value. The lease is invalidated when a newer update happens, so the old client's write is rejected. *(Race described in "6. Cache Invalidation" above.)*

**Gutter pool** — A small set of spare servers (about 1% of capacity). If a normal cache server fails, its keys' traffic goes to the gutter servers instead of straight to the database. They hold short-lived copies and soak up the burst.
- *Analogy:* a spare tyre for the cache cluster.

**Token** — A unique code that proves permission.

</details>

Facebook's original caching paper ("Scaling Memcache at Facebook," 2013) describes caching at a scale almost no other system reaches.

**Architecture:**
- Hundreds of Memcache servers per region
- McRouter: a proxy that routes cache requests to the right server, handles replication, and provides thundering herd protection
- Multiple regions: cache replication lag across regions = source of consistency challenges

**Key insights from the paper:**

**1. Lease mechanism (thundering herd prevention):**
```
On cache miss: Memcache issues a "lease token" to the requesting client.
Only the lease holder can SET the key.
Other clients that miss the same key: wait or get a stale value (if available).

This is Facebook's solution to both:
  - Cache stampede: only one client queries DB per miss
  - Stale sets: a client with a stale DB value can't overwrite a newer value
               (its lease is invalidated when the key is updated by another client)
```

**2. Gutter pool:**
```
When a Memcache server fails, all its traffic becomes cache misses → DB hammered.
Gutter pool: a small set of standby servers (1% of total capacity).
On miss: check gutter pool → if still miss, go to DB → cache result in gutter pool.
Gutter pool absorbs the miss burst; DB is not overwhelmed during server failure.
```

---

## Failure Scenarios

### Scenario 1: Redis OOM — Cache Evicting Critical Data

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A worked example of how a system can go wrong, so you can recognise and prevent it.

**OOM (Out Of Memory)** — A program has used up all the memory it is allowed. *(explained fully in "4. Cache Eviction Policies" above)*

**`maxmemory 8 GB`** — Redis may use up to 8 gigabytes of RAM for data. *(explained fully in "4. Cache Eviction Policies" above)*

**Eviction / `allkeys-lru`** — Automatically removing the least recently used key when full. *(explained fully in "4. Cache Eviction Policies" above)*

**The sizes** — `2M sessions × 500 bytes` = 2,000,000 × 500 B = 1,000,000,000 B ≈ 1 GB. `100K products × 5 KB` = 500 MB. `500K × 100 bytes` = 50 MB. `500K × 2 KB` = 1 GB. `10K × 200 KB` = 2 GB. They add up: 1 + 0.5 + 0.05 + 1 + 2 = 4.55 GB, under the 8 GB cap. *(KB/MB/GB: explained in "String" above.)*

**Session** — The server's record that a browser belongs to a logged-in user. *(explained fully in "String" above)*

**Rate limit counter** — A small number per user tracking recent requests. *(explained fully in "String" above)*

**Real-time analytics** — Live statistics (event counts) updated as things happen.

**Query result cache** — Saving the output of expensive database queries.

**Black Friday spike** — A sudden big increase in traffic. Analytics keys grow 10×: 5M events × 2 KB = 10 GB; total ≈ 15 GB, above the 8 GB limit.

**Why useful data was evicted** — LRU removes whatever was touched longest ago. The analytics and session keys are always being touched, so they stay; the product catalog's *cold* entries get evicted, so product page requests suddenly miss and the product database is overwhelmed, leading to slow responses and timeouts (an *incident*, i.e. a real outage that engineers must fix).

**Root cause** — The underlying reason behind a problem (rather than its symptoms).

**Separation of workloads** — Keeping different kinds of data on different Redis instances so a surge in one cannot push out another's data.

**Streams with `MAXLEN`** — A Redis Stream that deletes its oldest messages beyond a set length, so it cannot grow forever. *(Streams: explained fully in "Stream" above.)*

**Memory pressure alert** — A notification when `redis_memory_used_bytes` reaches more than 85% of `maxmemory`, giving time to react before eviction starts. *(Metrics: explained in "Designing a Cache Layer for a Product API" above.)*

**`OBJECT ENCODING` and `SCAN`** — `OBJECT ENCODING key` shows how Redis internally stores a key (compact or not). `SCAN` walks through the keys in small steps without freezing Redis. Together they let you audit what is using memory. *(Note: `MEMORY USAGE key` reports a key's exact size and is usually the most direct tool.)*

**Persistent (session store)** — A store that survives restarts because it saves to disk. *(Persistence: explained fully in "2. Redis Persistence — When Cache Becomes Database" above.)*

</details>

```
Redis maxmemory: 8 GB. allkeys-lru eviction.
Cache stores:
  - User sessions: 2M sessions × 500 bytes = 1 GB
  - Product catalog: 100K products × 5 KB = 500 MB
  - Rate limit counters: 500K users × 100 bytes = 50 MB
  - Real-time analytics: accumulating event counts, 500K keys × 2 KB = 1 GB
  - Large query result caches: 10K queries × 200 KB = 2 GB

Total: 4.55 GB — under the 8 GB limit.

Black Friday traffic spike: analytics keys grow 10×:
  Analytics: 5M events × 2 KB = 10 GB → total 15 GB → exceeds maxmemory.
  
LRU eviction begins:
  Analytics keys: accessed continuously (recent) → not evicted
  Session keys: accessed continuously (each user's session) → not evicted
  Product catalog: mostly read (hot keys stay), cold products evicted
  Rate limit counters: frequently accessed → not evicted
  
  Evicted: cold product catalog entries → cache miss on product pages → DB reads spike
  Product DB: overwhelmed → latency climbs → timeouts → incident.

Root cause:
  1. No separation between session storage and ephemeral analytics storage.
  2. Analytics should have been a separate Redis instance (or not cached in Redis at all).
  3. No memory pressure alerting.

Fix:
  1. Separate Redis clusters: session store (persistent), product cache, analytics.
  2. Analytics: use Redis Streams with MAXLEN (cap the stream size).
  3. Alert: redis_memory_used_bytes > 85% of maxmemory → investigate.
  4. Use OBJECT ENCODING and SCAN to audit memory distribution.
```

### Scenario 2: Cache Stampede Taking Down the Database

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache stampede** — Many requests miss the cache at once and flood the database. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)*

**Cold start** — A cache beginning with no data. *(explained fully in "Learning Objectives" above)*

**OS upgrade / scheduled maintenance** — The operating system (the master program managing the computer) is updated, which requires restarting the machine; planned in advance.

**RPS (Requests Per Second)** — How many requests arrive each second. 5,000 RPS = 5,000 requests every second.

**Cache miss rate** — The share of requests that miss. 100% miss rate means the cache helps with nothing.

**Concurrent database queries** — Database questions in progress at the same time.

**`max_connections: 200`** — The PostgreSQL setting capping how many clients may be connected at once. *(Connections: explained in "Why This Matters" above.)*

**Connection pool** — A fixed set of ready-made database connections that the application shares and reuses, instead of opening a new one for each request. Here: 200 connections.

**Capacity arithmetic** — Each connection handles one query at a time, each takes 25 ms = 0.025 s, so one connection does 1 ÷ 0.025 = 40 queries per second. With 200 connections: 200 × 40 = **8,000 queries per second**. The system needs 5,000 requests × 3 queries each = **15,000 per second**, almost double what the database can do, so queues form.

**Connection timeout** — A request gave up waiting for a free connection (after 3 seconds).

**HTTP 500 error** — The standard "server error" reply from a web service: something broke on our side.

**Error rate alert / on-call engineer** — An automatic alarm fires when more than 1% of requests fail, and the engineer currently responsible for emergencies ("on call") is woken up to fix it.

**Hot keys populate the cache** — The most requested data gets loaded first as traffic arrives, so the hit rate climbs (70% after 10 minutes, then 95%) and the database load falls.

**Prevention list:**
1. *RDB persistence* — Redis restarts from a snapshot so most hot keys are present immediately. *(Explained fully in "2. Redis Persistence — When Cache Becomes Database" above.)*
2. *Cache warming script* — load the most important pages before sending traffic. *(Explained in "10. Cache Warming Strategies" above.)*
3. *Circuit breaker* — A safety device in software: when a dependency is overloaded (database pool over 80% used), it "trips" and the system stops sending it more work, returning cached (possibly old) responses or an error instead. Named after the electrical switch that cuts power to prevent a fire.
4. *Maintenance window* — a planned low-traffic time (like 2 AM) for risky restarts.

**HTTP 503 / `Retry-After`** — `503 Service Unavailable` tells clients "I'm overloaded, try later"; the `Retry-After` header says how long to wait. A *header* is an extra labelled line of information sent along with an HTTP reply.

**Degraded service** — Working, but slower or with limited features.

</details>

```
Tuesday 2:00 AM: Redis restarts due to OS upgrade (scheduled maintenance).
Redis: cold start. 0 keys in cache.

2:01 AM: Normal overnight traffic (~5,000 RPS) hits the system.
  100% cache miss rate (cache is cold).
  5,000 concurrent DB queries/second.
  PostgreSQL max_connections: 200.
  Connection pool: 200 connections × 25ms average query = 8,000 queries/second capacity.
  Actual: 5,000 RPS × 3 DB queries per request = 15,000 queries/second needed.
  DB: connection pool exhausted. New requests: "connection timeout" after 3 seconds.
  
2:02 AM: Connection timeouts → service returns 500 errors.
2:03 AM: Alert fires: error rate > 1%.
2:05 AM: On-call engineer wakes up.
2:15 AM: Cache is warm enough (10 minutes of traffic has populated hot keys).
  Hit rate: 70%. DB load: manageable. Service recovers.
2:30 AM: Cache fully warm (95% hit rate). Incident resolved.

Total impact: 30 minutes of degraded service at 2 AM (low-traffic period).
At peak hours: same restart would cause 2-4 hours of total outage.

Prevention:
  1. Redis persistence (RDB): restart from snapshot → cache is not cold.
     RDB restores last snapshot (e.g., from 15 minutes before restart).
     After restart: 80% of hot keys already in cache.
  
  2. Cache warming script: before directing traffic to new Redis, warm top 10K product pages.
  
  3. Circuit breaker on DB connection pool: if pool utilization > 80%, start returning
     cached (potentially stale) responses or 503 with Retry-After.
  
  4. Maintenance window: schedule Redis restarts at lowest-traffic time with
     pre-warming in place.
```

---

## Performance Considerations

### Redis Throughput — Single Instance Limits

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Throughput (operations/second)** — How much work a system completes per second. *(explained fully in "Importance" above)* "100,000–500,000 operations/second" means that many GET/SET commands per second.

**Single-threaded command processing** — A *thread* is one stream of work. Redis executes commands one at a time, in a single thread, which makes every command naturally atomic and avoids locks. Since version 6.0 extra threads only handle reading/writing network data ("I/O multithreaded"), not running commands.

**Operations: GET/SET, ZADD, ZRANGEBYSCORE, Pub/Sub** — Simple commands are fastest; sorted-set commands cost more; Pub/Sub forwarding is cheap. *(Command meanings: explained in "String" and "Sorted Set (ZSet)" above; Pub/Sub in "Write-Through — Always Consistent, Always Warm" above.)*

**Pipelining** — Sending many commands in one network message without waiting for each reply, then reading all replies together.
- *Why it helps:* each command normally costs one *round trip* (RTT: message out and reply back). With RTT 0.5 ms, 100 commands cost 100 × 0.5 = 50 ms. In a pipeline, 100 commands share one round trip: about 0.5 ms plus tiny processing time.
- *Analogy:* handing the cashier a whole list rather than shouting one item at a time and waiting for each answer.

**Code walkthrough:**
- `pipe = redis.pipeline(transaction=False)` — create a pipeline but without `MULTI/EXEC` wrapping, which would add overhead.
- `for key in keys: pipe.get(key)` — queue one GET per key.
- `results = pipe.execute()` — send them all and receive a list of results.
- *Alternative:* 100 separate `redis.get(key)` calls make 100 round trips.

**Connection pooling** — Reusing a limited set of open connections instead of opening one per request. Opening costs time: the *TCP handshake* (the exchange of messages that sets up a network connection) plus *AUTH* (sending the password to Redis).
- *Code reading:* `redis.ConnectionPool(max_connections=50)` keeps up to 50 connections.
- "10–50 connections per app instance" — an *instance* is one running copy of your application; each uses a few connections because Redis serves each in microseconds.

**µs (microseconds)** — Millionths of a second. *(explained fully in "Importance" above)*

**Network round trips (RTT)** — The time for a message and its reply. *(explained fully in "Importance" above)*

</details>

```
Redis (single-threaded command processing, I/O-multithreaded since 6.0):
  GET/SET:          ~100,000-500,000 operations/second per instance
  Pipelined GET/SET: ~1,000,000 operations/second (reduced network round trips)
  Complex operations (ZADD, ZRANGEBYSCORE): ~50,000-200,000/second
  Pub/Sub:          ~1,000,000 messages/second (simple forwarding)

Pipelining (batching multiple commands):
  Without pipeline: each command = 1 RTT (0.5ms × 100 commands = 50ms)
  With pipeline:    100 commands = 1 RTT (0.5ms total for 100 commands)
  
  Python example:
    pipe = redis.pipeline(transaction=False)  # no MULTI/EXEC overhead
    for key in keys:
        pipe.get(key)
    results = pipe.execute()  # 1 network round trip for all GETs
    # vs: 100 separate redis.get(key) calls = 100 RTTs

Connection pooling (Redis client):
  Don't create a new connection per request (expensive: TCP handshake + Redis AUTH).
  Use connection pool: redis.ConnectionPool(max_connections=50).
  Typical: 10-50 connections to Redis per app instance (Redis handles each in microseconds).
```

### Memory Optimization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Memory optimisation** — Making a program use less RAM for the same data. RAM is expensive, so saving it directly saves money or allows more data in the cache.

**Overhead** — Extra memory used for bookkeeping rather than your actual data. Each Redis key carries roughly 50–100 bytes of overhead (the key text, metadata, an entry in Redis's internal lookup table).
- *Arithmetic:* 1,000,000 keys × 100 bytes = 100,000,000 bytes = 100 MB, before storing a single value.
- *Analogy:* the cardboard and label around each parcel.

**Metadata** — Data about data (expiry time, type, usage counters).

**Optimization 1: Hashes instead of many small keys** — Store one user's fields in one Hash rather than three separate String keys, so the per-key overhead is paid once.
- *Commands:* `SET user:789:name "Alice"` stores one value per key; `HSET user:789 name Alice email a@b.com age 30` stores all three fields in a single key. *(Hash: explained fully in "Hash" above.)*

**Encoding (ziplist / listpack / hashtable / skiplist)** — The internal way Redis lays out a structure in memory. *Listpack* (older name *ziplist*) is a compact, packed array: small and CPU-friendly for few items. *Hashtable* and *skiplist* are bigger structures with faster lookups on large collections. Redis switches automatically when a structure grows past thresholds.
- *Analogy:* keeping a few items in a drawer (compact) versus building shelving with an index (bigger, but better for many items).

**Thresholds (128 fields / 64 bytes)** — Hashes with fewer than 128 fields and values under 64 bytes use the compact encoding (about 10 bytes per field-value pair). Bigger ones convert to a more memory-hungry form.

**Optimization 2: Integer IDs** — The text suggests `789` instead of `user:789` as a key to save bytes. 
- *Note:* Redis keys are always stored as text; the compact integer storage applies to *values*. Shortening key names does save memory, but the integer trick is not accurate for keys.

**Optimization 3: `OBJECT ENCODING key`** — A command that tells you how a particular key is stored.

**`hash-max-listpack-entries 128`, `hash-max-listpack-value 64`** — Settings in `redis.conf` (Redis's configuration text file) giving the thresholds above. Raising them keeps more data compact at the cost of slower operations on larger hashes.

**`redis.conf`** — The file where Redis's settings are written, one `setting value` per line.

**CPU-efficient** — Uses little processor time.

</details>

```
Redis memory per key (overhead):
  Each key: ~50-100 bytes overhead (key string + metadata + dict entry)
  
  1 million keys × 100 bytes overhead = 100 MB just for key metadata!
  
Optimization 1: Use hashes for many small objects instead of separate keys
  BAD:  SET user:789:name "Alice"     (1 key, ~120 bytes total for 5-byte value)
        SET user:789:email "a@b.com"   (1 key, ~130 bytes)
        SET user:789:age "30"          (1 key, ~110 bytes)
  GOOD: HSET user:789 name Alice email a@b.com age 30  (1 key, ~180 bytes for all fields)
  
  For hash entries < 128 fields and values < 64 bytes:
  Redis uses ziplist encoding internally → ~10 bytes per field-value pair (very efficient)
  
Optimization 2: Use integer IDs instead of string keys where possible
  "user:789" vs 789 (pure integer) → integer stored as ~8 bytes; string "user:789" = 8 bytes + overhead

Optimization 3: OBJECT ENCODING key → check current encoding
  Redis auto-selects encoding (ziplist, listpack, hashtable, skiplist, etc.) based on size.
  listpack/ziplist: compact, CPU-efficient for small structures.
  When size exceeds thresholds, converts to more memory-intensive encoding.
  Tuning: hash-max-listpack-entries 128, hash-max-listpack-value 64 in redis.conf.
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Getting one good property by giving up another. Every cache pattern gives something up; the tables compare what.

**Pattern / Invalidation (the table headings)** — The first table compares the four *cache design patterns*; the second compares ways of *invalidating* (removing out-of-date) entries. *(Both explained fully in "Cache Design Patterns — Side by Side" and "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above.)*

**Consistency column: Eventual / Strong / Weak** — How closely the cache agrees with the database.
- *Strong* — the cache is always up to date for anything written. *(Strong vs eventual: explained fully in "Prerequisites" above.)*
- *Eventual (TTL)* — can be old, but is corrected once the timer ends.
- *Weak (async)* — the database may lag behind the cache by an unspecified time, and may even never catch up if the cache crashes, because writes are applied later (asynchronously).

**Write Latency column** — How long a write takes. *Low* for Cache-Aside because the write goes straight to the database and merely deletes a cache key; *High* for Write-Through since both stores are updated before replying; *Lowest* for Write-Behind since only the cache is waited on. *(Latency: explained fully in "Importance" above.)*

**Read Latency on Miss column** — How long a read takes when the cache lacks the value. *High (3 hops)* for Cache-Aside: check the cache, miss, go to the database, then write the cache — a "hop" is one trip between components. Write-Through and Write-Behind pre-fill the cache on writes, so a miss is rarer and cheaper. *Medium (cache populates)* for Read-Through: the cache itself does the loading.

**Failure Mode column** — What goes wrong when something breaks:
- *Graceful (falls back to DB)* — slower but still correct. *(Graceful degradation: explained fully in "Cache-Aside (Lazy Loading) — The Most Common" above.)*
- *Dual-write failure risk* — one of the two writes fails. *(Explained in "Write-Through — Always Consistent, Always Warm" above.)*
- *Data loss on cache failure* — unflushed writes vanish. *(Explained in "Write-Behind (Write-Back) — Maximum Write Throughput" above.)*
- *Cache failure = service failure* — the application depends on the cache being up. *(Explained in "Read-Through — Cache as Transparent Proxy" above.)*

**Freshness column** — How current the cached data is: *Eventually fresh* (after the TTL), *Near-instant* (within a moment of the change), *Instant* (immediately, since readers switch to a new key).

**Complexity column** — How much work and how many moving parts you must build and maintain: Lowest (TTL only) to High (CDC with Kafka and Debezium).

**Failure Risk column** — *Stale for TTL duration*; *Race condition risk* (the stale-set problem); *Infrastructure dependency* (CDC pipeline must be running); *Key sprawl* (old versioned keys pile up). *(All explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above.)*

</details>

| Pattern | Consistency | Write Latency | Read Latency on Miss | Failure Mode |
|---------|-------------|---------------|---------------------|--------------|
| Cache-Aside | Eventual (TTL) | Low (no cache write) | High (3 hops) | Graceful (falls back to DB) |
| Write-Through | Strong | High (both writes) | Low (pre-warmed) | Dual-write failure risk |
| Write-Behind | Weak (async) | Lowest | Low | Data loss on cache failure |
| Read-Through | Eventual | Low | Medium (cache populates) | Cache failure = service failure |

| Invalidation | Freshness | Complexity | Failure Risk |
|-------------|-----------|------------|--------------|
| TTL only | Eventually fresh | Lowest | Stale for TTL duration |
| Explicit delete | Near-instant | Low | Race condition risk |
| Event-driven (CDC) | Near-instant | High | Infrastructure dependency |
| Version-based keys | Instant | Medium | Key sprawl |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system serving real users, where mistakes cost money and trust. "Production considerations" are the practical rules you need when running a real system, not a tutorial.

**`maxmemory` / `maxmemory 0`** — The cap on RAM Redis may use for data; `0` means "no cap". *(explained fully in "4. Cache Eviction Policies" above)*

**OOM kill** — If a program uses more RAM than the machine has, the operating system (OS) forcibly terminates it to protect itself. For Redis that means a sudden crash that loses data and empties the cache. Setting `maxmemory` to about 80% of the machine's RAM leaves headroom for the OS and for temporary extra memory Redis needs (for example while saving snapshots).

**Eviction policy** — Which keys to drop when full. `maxmemory-policy allkeys-lfu` drops the least frequently used key. *(explained fully in "4. Cache Eviction Policies" above)*

**TTL on every key** — Every cached item should have an expiry. A key with no TTL lives forever and fills memory with stale data over months of deployments. Permanent keys should be deliberate (Redis used as a database). *(TTL: explained fully in "Learning Objectives" above.)*

**Deployment (recap)** — Releasing a new version of the program to the live servers.

**High availability (HA)** — Designing a system so it keeps working even if parts fail. A single Redis server is a *single point of failure* (SPOF): if it dies, everything depending on it breaks.

**Redis Sentinel** — A helper program that watches a primary Redis and its replicas. If the primary stops responding, Sentinel promotes a replica to become the new primary (typically in under 30 seconds) and tells applications where it is. *(Primary/replica: explained fully in "8. Redis Cluster — Horizontal Scaling" above.)*

**Redis Cluster** — Sharding *and* high availability in one. *(explained fully in "8. Redis Cluster — Horizontal Scaling" above)*

**Hit rate formula** — `redis_keyspace_hits / (hits + misses)`. Example: 950 hits and 50 misses → 950 ÷ 1000 = 95%. Target above 90% for a warm cache; below 80% means the cache is too small, TTLs are too short, or requests are systematically missing. *(Hit rate: explained fully in "Memory Hierarchy and Cache Physics" above.)*

**Separate instances by purpose (workloads)** — A *workload* is a kind of usage (sessions, product cache, rate limiting, Pub/Sub, analytics). Mixed workloads compete for the same memory, and one eviction policy can't suit all of them, e.g. LRU might evict session keys while a product catalog is being loaded, silently logging users out.

**`KEYS *` vs `SCAN`** — `KEYS *` returns every key name at once. Redis processes commands one at a time, so while `KEYS *` runs (seconds with 10 million keys) every other client waits and times out. `SCAN 0 COUNT 100` walks the keys in small chunks of about 100: you pass a *cursor* (a bookmark; start at `0`), receive a batch of keys plus the next cursor, and repeat until the cursor returns to `0`. The server stays responsive between chunks.

**Event loop** — The main loop inside Redis that picks up one request after another and runs it. Blocking it blocks everyone. *(Single-threaded processing: explained fully in "Redis Throughput — Single Instance Limits" above.)*

**Blocking vs non-blocking** — A *blocking* operation holds everything up until done; a *non-blocking* one lets other work continue in between.

**Timeout** — Giving up after waiting too long.

</details>

1. **Set `maxmemory` and an eviction policy explicitly.** Never let Redis run with `maxmemory 0` (unlimited) in production — OOM kill will crash Redis silently. Set `maxmemory` to 80% of available RAM, `maxmemory-policy allkeys-lfu` for general caches.
2. **Always use a TTL.** Every cache key must have an expiry. Keys without TTL live forever, accumulate over deployments, and fill memory with stale data. The only exception: intentional permanent data in Redis-as-database.
3. **Deploy Redis Sentinel or Redis Cluster for HA.** A single Redis instance is a single point of failure. Redis Sentinel: monitors a primary-replica setup, auto-promotes replica on primary failure (typically < 30 seconds). Redis Cluster: sharding + HA in one.
4. **Monitor hit rate continuously.** `redis_keyspace_hits / (hits + misses)`. Target: > 90% for a warmed cache. A drop below 80% means cache is undersized, TTL is too short, or there's a systematic miss pattern.
5. **Separate Redis instances by purpose.** Session store, product cache, rate limiting, Pub/Sub, and analytics should run on separate Redis instances. Mixed workloads compete for memory and eviction policy conflicts cause subtle bugs (session keys evicted by LRU during a product catalog warm-up).
6. **Use `SCAN` instead of `KEYS` in production.** `KEYS *` blocks the single-threaded Redis event loop for the entire duration — at 10M keys, this can block for 2-3 seconds, causing timeouts for all other clients. `SCAN` iterates incrementally: `SCAN 0 COUNT 100` returns 100 keys at a time and never blocks.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake 1: No TTL** — Without expiry, keys from months of releases accumulate until Redis is nearly full (95%). Then eviction starts removing live data such as login sessions at random, so users are suddenly logged out. *(TTL: explained fully in "Learning Objectives" above; sessions: in "String" above.)*

**Deployments (each caching new keys)** — Every release of the application may store differently named keys; old ones are never cleaned up if they never expire.

**Eviction (recap)** — Removing entries when memory is full. *(explained fully in "4. Cache Eviction Policies" above)*

**Mistake 2: `KEYS *`** — A command that lists every key and freezes Redis while it runs. Use `SCAN` with a cursor. *(explained fully in "Production Considerations" above)*

**Event loop (recap)** — Redis's single main loop; blocking it stalls every client. *(explained fully in "Production Considerations" above)*

**Mistake 3: No stampede handling on high-traffic endpoints** — An *endpoint* is one address of an API, e.g. `/products`. If a very popular entry's TTL expires at peak time, everything stampedes the database. Add a lock (*mutex*), *singleflight* or *stale-while-revalidate* from the beginning on busy endpoints. *(All explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above.)*

**Mistake 4: Shared key for user-specific data** — The cache key must identify exactly whose data it holds. `SET product:p123:price 99.99` is correct: the price is the same for everyone. `SET user_dashboard_data ...` with no user id in the key stores one person's dashboard where everyone gets it, a *data exposure bug* (private information shown to the wrong people).
- *Scope (key scoping)* — Putting every identifying piece (user id, language, region) into the key so that different data never shares a key.

**Angle-bracket text (`<all_users_mixed>`)** — Angle brackets mark a placeholder standing for some data, here "every user's data mixed together".

</details>

1. **Using Redis without a TTL and then wondering where the memory went.** Six months of deployments, each caching new keys, none expiring. Redis at 95% memory. Eviction begins randomly removing live session data. Users logged out. Set TTLs.
2. **`KEYS *` in production** — blocks Redis event loop. Causes all clients to timeout during the scan. Use `SCAN` with a cursor.
3. **Not handling cache stampede on high-traffic endpoints.** First deploy works fine (cache warm). Cache TTL expires at peak traffic → DB hammered → incident. Add singleflight/mutex or stale-while-revalidate from day one on high-read endpoints.
4. **Caching user-specific data with a shared key.** `SET product:p123:price 99.99` is correct. `SET user_dashboard_data <all_users_mixed>` is a data exposure bug. Cache keys must be scoped to the correct entity.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced programmer. These are subtler errors made even by experienced people.

**Mistake 1: Write-through without handling dual-write failure** — The database write works, the cache write fails, and the cache keeps the old value until its TTL ends. The correct approach: write the database first; if the cache write fails, **delete** the key (not update) so the next read reloads fresh data. "Stale for one request is safer than stale forever." *(Dual-write: explained fully in "Write-Through — Always Consistent, Always Warm" above.)*

**Mistake 2: Thinking `MULTI/EXEC` is a SQL transaction** — Redis's `MULTI/EXEC` runs queued commands together but always runs *all* of them regardless of results and cannot roll back. For "if X then Y" use a Lua script. *(Both explained fully in "Redis MULTI/EXEC — Optimistic Transactions" and "Redis Lua Scripts — True Atomicity" above.)*

**Mistake 3: Mixing warming with invalidation** — *Warming* fills the cache at a cold start; *invalidation* removes stale entries. They are different jobs with different triggers. Merging them gives a system that can fill but not clean, or cleans entries that were never stale. *(Both explained fully in "10. Cache Warming Strategies" and "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above.)*

**Mistake 4: Assuming Redis Cluster scales without limit** — Cluster spreads *different keys* over many machines, so memory grows with the node count. But a single *hot key* (one product page receiving 100,000 requests per second) still lives on exactly one primary node, which becomes the bottleneck. *(Cluster: explained fully in "8. Redis Cluster — Horizontal Scaling" above.)*

**Hot spot / hot key** — One piece of data getting a disproportionate share of traffic, so the server owning it is overloaded while the others are idle.

**Mitigations for a hot key:**
- *Replicated reads (`READONLY` from replicas)* — `READONLY` is a command telling a replica "I accept possibly slightly stale reads from you". Spreading reads across the primary's replicas multiplies read capacity.
- *Key sharding (`product:p123:shard:{0-99}`)* — Store 100 copies of the same value under 100 different keys (shard 0 to 99) and have each request read a random one, so they land on different nodes. (The `{0-99}` is notation for "a number from 0 to 99"; in a real key you would write the number without braces, because braces would act as a *hash tag*, which pins keys to the same slot — see "8. Redis Cluster — Horizontal Scaling" above.)
- *Client-side / in-process caching* — Keep a copy in the application's own memory (RAM inside the application program), avoiding even the network trip to Redis. Very fast, but each application instance has its own copy that can be stale.

**RPS (requests per second)** — How many requests arrive each second. *(explained fully in "Scenario 2: Cache Stampede Taking Down the Database" above)*

**Primary / replica** — The main server and its live copy. *(explained fully in "8. Redis Cluster — Horizontal Scaling" above)*

</details>

1. **Write-through cache without handling dual-write failure.** "DB write succeeded, cache write failed" → cache has stale data permanently (until TTL). The correct pattern: write DB → on cache write failure, DELETE the cache key (not update it) → next read will miss and reload fresh data. Stale-for-one-request is safer than stale-forever.
2. **Using Redis MULTI/EXEC (transactions) thinking it provides atomicity like SQL.** Redis MULTI/EXEC queues commands and executes them without interleaving — it does NOT provide conditional execution. `EXEC` always runs all queued commands regardless of intermediate results. For conditional logic: use Lua scripts.
3. **Not separating cache warming from cache invalidation.** Warming fills the cache on cold start. Invalidation removes stale entries. Conflating them leads to systems that can warm up but can't invalidate, or invalidate entries that were never stale.
4. **Assuming Redis Cluster provides unlimited horizontal scale.** Redis Cluster helps with memory scaling (more nodes = more RAM). But a single-key hot spot (one product page with 100K RPS) is still bottlenecked by the single primary node owning that slot. For extreme single-key throughput: replicated reads (`READONLY` from replicas), key sharding (product:p123:shard:{0-99}), or client-side in-process caching.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall design of a system: which parts exist and how they connect.

**Smell (code/architecture smell)** — A warning sign that does not prove a bug but strongly suggests a design problem, just as a bad smell in a kitchen hints at rotten food.

**No `maxmemory` → OOM → process killed → cold cache → avalanche** — Without a memory cap Redis keeps growing until the operating system kills it (*OOM*), which empties the cache (*cold cache*), so every request misses at once (*avalanche*). The arrows show one failure causing the next. *(OOM: explained fully in "4. Cache Eviction Policies" above; avalanche in "Cache Avalanche" above.)*

**`KEYS *` in production** — Freezes Redis; clients time out, which makes retries and more load: a *cascading timeout*. *(explained fully in "Production Considerations" above)*

**No TTL on any key** — Memory fills with stale data and Redis evicts live keys at random. *(explained fully in "Common Beginner Mistakes" above)*

**Single Redis instance with no replica** — One machine is a single point of failure; a restart empties the cache, which causes a stampede. *(Replica / stampede: explained in "8. Redis Cluster — Horizontal Scaling" and "Cache Stampede (Thundering Herd on Cache Miss)" above.)*

**Cache bypass on every write (never invalidating)** — Writing to the database without telling the cache. The cache then keeps old copies for as long as they live, and "grows without bound" as more stale entries accumulate.

**Caching at the wrong layer** — Caching inside a *microservice* (a small service in a system made of many small, independently running services) **and** at the *API gateway* (the front door server that receives all external requests and forwards them to the right service). The same data is cached twice (double memory), invalidated in two places that can disagree, and nobody knows which copy is the one users see (*confused freshness semantics* = unclear rules about how old the data may be).

**Layer** — A level in the system's structure (for example front door, services, database); each can have its own cache.

</details>

- **No `maxmemory` configuration** → Redis grows until OOM → process killed → cold cache → avalanche
- **`KEYS *` in production code** → Redis freeze under load → cascading timeout
- **No TTL on any cache key** → memory fills with stale data → random eviction of live data
- **Single Redis instance with no replica** → Redis restart = cold cache = stampede
- **Cache bypass on every write** (never invalidating) → stale cache grows without bound
- **Caching at the wrong layer**: caching inside a microservice AND at the API gateway → double memory cost, inconsistent invalidation, confused freshness semantics

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — A very senior engineer who is responsible for technical decisions across many teams and thinks about long-term design and risk, not only code.

**Systems design tool** — Caching is a deliberate design choice with consequences for the whole system, not a quick performance hack.

**New failure mode** — A new way for the system to break (cache unavailable, stampede, avalanche, OOM). *(Failure mode: explained fully in "Importance" above.)*

**Consistency contract** — The promise about how stale data can be (up to the TTL, or more if there are bugs). *(explained fully in "Mental Model" above)*

**New data store to operate** — Redis must be run, watched, *backed up* (copies saved in case of loss) and *sized* (given the right amount of memory).

**Security surface** — The set of ways an attacker could abuse something. A cache adds poisoning and key injection. *(Both explained fully in "Cache Poisoning" above.)*

**Deliberately, not accidentally** — Pay these costs with eyes open.

**Acceptable staleness (question 1)** — How old data may be before harm results. Inventory in a checkout: 0 s (don't cache); product description: 5 minutes; homepage hero image (the large banner image at the top): 24 hours.

**Cold cache and fallback path (question 2)** — If the database cannot handle 100% of traffic once the cache empties, the cache is *load-shedding infrastructure*, not merely a speed-up, so it needs high availability, monitoring and capacity planning like any critical system. *(Load shedding: explained fully in "Importance" above.)*

**Capacity planning** — Working out in advance how much hardware you will need for expected demand.

**Blast radius (question 3)** — How much damage wrong data does and how many people it affects. Prices wrong for 5 minutes → customer service handles returns. Account balances wrong → *financial liability* (legal and monetary responsibility).

**Who invalidates (question 4)** — In a *microservices architecture* (many small services) service A writes the user data and service B caches it. When A changes it, who clears B's cache? *Application-level invalidation* (A calls an API of B) is fragile. *CDC-driven* (database log → Kafka → B's consumer) is more reliable but needs extra infrastructure. *(CDC: explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above.)*

**Is caching hiding a database problem? (question 5)** — Sometimes the real fix is an *index*, not a cache.
- *Index* — A separate lookup structure the database maintains (like the index at the back of a book) so it can find rows without scanning the whole table. A query taking 2 s without an index may take 2 ms with one.
- *JOIN* — A SQL operation that combines rows from two tables; expensive joins can make queries slow.
- *Profile* — Measure where time is actually spent before guessing.
- *Rule of thumb* — cache for *high load*; index for *slow queries*.

</details>

Caching is a systems design tool, not an optimization trick. When you add a cache, you are introducing:
1. **A new failure mode:** cache unavailability (stampede, avalanche, OOM)
2. **A consistency contract:** data may be stale by up to TTL (or more, with bugs)
3. **A new data store:** Redis must be operated, monitored, backed up, sized
4. **A security surface:** cache poisoning, cache key injection

These costs are usually worth paying — but they must be paid deliberately, not accidentally.

**The Principal Engineer's cache design questions:**

1. **What is the acceptable staleness for this data?** For inventory counts in a checkout: 0 seconds (don't cache). For product descriptions: 5 minutes. For homepage hero image: 24 hours. The answer drives TTL, invalidation strategy, and even whether to cache at all.

2. **What happens when the cache is empty (cold)?** Design the fallback path first. If the fallback (DB load) cannot handle 100% of traffic, the cache is a required load-shedding mechanism — not an optimization. Treat it like critical infrastructure. HA, monitoring, and capacity planning accordingly.

3. **What happens when the cache has wrong data?** Define the blast radius. If product prices are wrong for 5 minutes: customer service handles returns. If account balances are wrong: financial liability. The blast radius determines how aggressively to invest in cache correctness.

4. **Who is responsible for invalidating this data?** Document it. In a microservices architecture, service A writes user data, service B caches it. When A updates, who invalidates B's cache? Application-level invalidation (A calls B's cache invalidation API) is fragile. CDC-driven invalidation (WAL → Kafka → B's cache consumer) is more reliable but requires infrastructure.

5. **Is caching hiding a database problem?** Sometimes teams add caching when what they actually need is an index. A query that takes 2 seconds without an index takes 2ms with one — no cache needed. Before caching, profile: is this slow because of missing index, expensive JOIN, or genuinely high load? Cache is the right tool for high load; indexes are the right tool for slow queries.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist where engineers examine a design for weaknesses before it is built or while it runs. These ten questions are a checklist for a caching design.

**Read path** — The route a read request follows through the system (application → cache → database).

**Cache hit rate > 90%** — More than nine of every ten reads answered by the cache. *(explained fully in "Memory Hierarchy and Cache Physics" above)*

**`maxmemory` and eviction policy (Q2)** — The memory cap and the rule for what to drop. *(explained fully in "4. Cache Eviction Policies" above)*

**Jittered TTLs / coordinated expiry (Q3)** — Random variation in TTL so entries don't all expire together. *(explained fully in "5. Cache TTL Strategy" above)*

**Degrade gracefully (Q4)** — Keep working in reduced form (fall back to the database) rather than fail completely. *(explained fully in "Cache-Aside (Lazy Loading) — The Most Common" above)*

**Stampede prevention (Q5)** — Locks/singleflight/stale-while-revalidate for hot keys. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)*

**Explicit, TTL-only or CDC-driven invalidation (Q6)** — The three ways to remove stale entries: the code deletes them, the timer does it, or database change events trigger it. *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**Sentinel / Cluster for HA (Q7)** — Two ways to keep Redis available when a server fails. *(explained fully in "Production Considerations" above)*

**Separate Redis instances per workload (Q8)** — Don't mix sessions, product cache, rate limiting on one server. *(explained fully in "Production Considerations" above)*

**`KEYS *` / blocking `SCAN` absent (Q9)** — Make sure no code freezes Redis with full key listings. (Strictly, `SCAN` itself doesn't block; the risk is `KEYS` and looping `SCAN` calls without restraint.) *(explained fully in "Production Considerations" above)*

**Warm-up strategy (Q10)** — What to do after a restart so the cache isn't empty when traffic arrives. *(explained fully in "10. Cache Warming Strategies" above)*

</details>

1. What is the cache hit rate for each major read path? Is it > 90%?
2. Is `maxmemory` set? Is the eviction policy appropriate for the workload?
3. Does every cache key have a TTL? Are TTLs jittered to prevent coordinated expiry?
4. What happens when Redis is unavailable? Does the service degrade gracefully (fallback to DB) or fail completely?
5. Is there stampede prevention on the highest-traffic cache keys?
6. How is cache invalidation handled for each write path? Is it explicit, TTL-only, or CDC-driven?
7. Is Redis deployed with replication (Sentinel) or clustering (Cluster) for HA?
8. Are different workloads (sessions, product cache, rate limiting) on separate Redis instances?
9. Are `KEYS *` and blocking `SCAN` operations absent from production code?
10. What is the warm-up strategy after a Redis restart or a new deployment?

---

## Visual / Animation Specification

### Animation 1: Cache Stampede and Singleflight Prevention

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated diagram: what appears, how it moves and what the viewer should learn. A designer or developer can build the animation from it.

**Setup** — What is shown at the start: one Redis cache with an empty key (the entry expired), one database, and 100 requests drawn as arrows.

**Cache stampede** — Many requests missing on the same key and flooding the database together. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)*

**Without prevention** — All 100 arrows hit Redis, all miss (shown red), then all 100 hit the database, which is overloaded: 97 time out (red X), 3 return late. *(Timeout = gave up waiting.)*

**With singleflight** — One arrow wins a **lock** on Redis ("LOCK acquired") and alone goes to the database; the other 99 queue up (wait) at Redis. The winner returns the value, writes it into the cache, and releases the lock; the 99 re-check the cache, find it, and return instantly. Database sees 1 request. *(Lock and singleflight: explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above.)*

**Caption: "100× DB load reduction"** — 100 database queries become 1, so 100 ÷ 1 = a 100-fold reduction.

**Colour conventions** — Red = failure (miss, overload, timeout); green = success (lock holder, value returned).

</details>

**Setup:** One Redis (empty, key expired), one Database, 100 client requests shown as arrows.

**Without prevention:**
All 100 arrows hit Redis simultaneously → all bounce back (MISS, red). All 100 arrows then hit Database → Database label turns red, "OVERLOADED." 97 arrows timeout (red X). 3 arrows return late.

**With singleflight:**
All 100 arrows hit Redis → all bounce (MISS). One arrow (highlighted green) acquires lock on Redis ("LOCK acquired"). 99 arrows wait at Redis (shown as a queue).
Lock-holder arrow hits Database → returns value (green). Writes to Redis cache (green flash). Releases lock.
99 waiting arrows re-check Redis → all HIT → all return immediately.
Database: 1 request total.

**Caption:** "100 requests, 1 DB query. Singleflight = 100× DB load reduction on cache miss."

### Animation 2: Cache Eviction Policies — LRU vs LFU

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Slot** — One space in the cache that can hold one item. A cache with 5 slots holds 5 items.

**Access pattern / timeline** — The order and frequency in which items are requested over time.

**LRU (Least Recently Used)** — Evict whichever item was used longest ago. *(explained fully in "4. Cache Eviction Policies" above)*

**LFU (Least Frequently Used)** — Evict whichever item has the lowest total use count. *(explained fully in "4. Cache Eviction Policies" above)*

**The LRU column (step by step)** — Cache holds A, B, C, D, E, each used once. Adding F evicts E (the one used least recently). Then a *batch job* (a program that processes many items in one go) requests five new items X, Y, Z, W, V. Each newcomer evicts the oldest, so A, B, C, D are all gone even though they were once popular. Later requests for A and B miss.

**The LFU column (step by step)** — Counts: A has 100 accesses, B 80, C 60, D 40, E 20. The batch job's five items have 1 access each. LFU evicts the lowest-count items first, which are the newcomers themselves, so A to E stay cached; later requests for A and B hit.

**Frequency = 1** — The item was accessed just once, making it the first candidate for eviction under LFU.

**Hot data (recap)** — Items requested very often. *(explained fully in "10. Cache Warming Strategies" above)*

**Caption** — LRU: scans destroy the hot cache. LFU: hot data survives scans. *(Scan resistance: explained fully in "4. Cache Eviction Policies" above.)*

</details>

**Cache with 5 slots. Access pattern shown as a timeline.**

**LRU column:**
Fill cache with A, B, C, D, E (all accessed once).
New item: F. LRU evicts: E (least recently used).
Then: batch job accesses X, Y, Z, W, V (5 new items, each once).
After batch: A, B, C, D all evicted (not recently accessed, despite being "hot" before the batch).
Next request for A: MISS. Request for B: MISS. Hot items gone.

**LFU column:**
Same fill: A (100 accesses), B (80), C (60), D (40), E (20).
Batch job accesses X, Y, Z, W, V (1 access each).
LFU: evicts X, Y, Z, W, V (frequency=1) before evicting E (frequency=20).
After batch: A, B, C, D, E all still cached.
Next request for A: HIT. B: HIT.

**Caption:** "LRU: batch jobs destroy the hot cache. LFU: hot data survives batch scans."

---

## Hands-On Tutorial

### Redis Data Structures Exploration

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise where you type commands yourself and watch what happens.

**Terminal / shell** — A text window where you type commands to the computer. A *shell* is the program that reads and runs them (for example bash or zsh). Lines starting with `#` are comments, not commands.

**Docker** — A tool that runs programs inside lightweight, self-contained boxes called *containers* so that they run the same on any computer without installing everything by hand. An *image* is the packaged program (here `redis:7-alpine`: Redis version 7 on "Alpine", a very small Linux).

**`docker run -d --name redis -p 6379:6379 redis:7-alpine`** — Start a new container:
- `-d` — "detached": run in the background.
- `--name redis` — call the container "redis".
- `-p 6379:6379` — "publish a port": connect port 6379 on your computer to port 6379 inside the container. A *port* is a numbered doorway on a computer through which network messages enter; 6379 is Redis's standard port.
- `redis:7-alpine` — which image to run.

**`docker exec -it redis redis-cli`** — Run a program inside the running container. `exec` = execute; `-i` keeps input open and `-t` provides a terminal (`-it` together = interactive). `redis-cli` is Redis's command-line client: a prompt where you type Redis commands.

**Command walkthrough, part 1 (Strings):**
- `SET user:789:name "Alice" EX 3600` — store Alice for 1 hour.
- `GET user:789:name` — read it back.
- `INCR page:views:home` — add 1 (creates it as 1 if new). `INCRBY page:views:home 5` — add 5.
- `TTL user:789:name` — show seconds remaining before expiry (`-1` means no expiry, `-2` means the key doesn't exist).

**Part 2 (Hash):**
- `HSET user:789 name "Alice" email "..." tier "premium" loginCount 0` — create the hash.
- `HGET user:789 name` — one field. `HGETALL user:789` — all fields and values.
- `HINCRBY user:789 loginCount 1` — add 1 to the field.
- `OBJECT ENCODING user:789` — shows `listpack`, the compact format. The comment `# → listpack` is the expected output.

**Part 3 (Sorted Set):**
- `ZADD leaderboard 9500 "user:789"` — add a member with score 9,500 (and two others).
- `ZREVRANGE leaderboard 0 9 WITHSCORES` — the top ten, highest first, along with scores.
- `ZREVRANK leaderboard "user:789"` — position from the top (0 = first place).
- `ZINCRBY leaderboard 500 "user:789"` — add 500 points.

**Part 4 (Rate limiting with Lua):**
- `EVAL "script" 1 "rate:user:789" 5 60` — run a Lua script. After the script text, the number `1` says "one key follows" (`numkeys`); then the key `rate:user:789`; then the extra arguments `5` (limit) and `60` (window in seconds). *(Script explained fully in "Redis Lua Scripts — True Atomicity" above.)*
- *Note:* with limit 5, the first five calls return `1` (allowed) and the sixth and later return `0`. The comment "Run 5 times → returns 0" is a little off by one.

**Part 5 (Monitor eviction):**
- `CONFIG SET maxmemory 1mb` — change a setting while Redis runs: only 1 megabyte allowed (tiny, so eviction happens quickly).
- `CONFIG SET maxmemory-policy allkeys-lfu` — choose the eviction rule.
- `for i in $(seq 1 10000); do redis-cli SET "key:$i" "value:$i" EX 300; done` — a *shell loop*: `seq 1 10000` prints numbers 1 to 10,000; `$(...)` substitutes that output; `for i in ...; do ...; done` repeats the command for each number with `$i` replaced; each iteration stores `key:1`, `key:2` ... with a 300-second TTL. This is a normal shell command: type it in your terminal, **not** at the `redis-cli` prompt.
- `INFO memory | grep used_memory_human` — `INFO memory` prints memory statistics; the pipe `|` passes that text into `grep`, which shows only lines containing `used_memory_human` (memory in a human-readable form).
- `INFO stats | grep evicted_keys` — shows how many keys were evicted.

</details>

```bash
# Start Redis (Docker):
docker run -d --name redis -p 6379:6379 redis:7-alpine
docker exec -it redis redis-cli

# 1. String operations:
SET user:789:name "Alice" EX 3600
GET user:789:name
INCR page:views:home
INCRBY page:views:home 5
TTL user:789:name

# 2. Hash — user profile:
HSET user:789 name "Alice" email "alice@example.com" tier "premium" loginCount 0
HGET user:789 name
HGETALL user:789
HINCRBY user:789 loginCount 1
OBJECT ENCODING user:789   # → listpack (compact, <128 fields, <64 bytes each)

# 3. Sorted Set — leaderboard:
ZADD leaderboard 9500 "user:789"
ZADD leaderboard 8200 "user:123"
ZADD leaderboard 9750 "user:456"
ZREVRANGE leaderboard 0 9 WITHSCORES  # top 10
ZREVRANK leaderboard "user:789"        # rank of user:789 (0-indexed from top)
ZINCRBY leaderboard 500 "user:789"    # add 500 points

# 4. Rate limiting with Lua:
EVAL "
  local current = redis.call('INCR', KEYS[1])
  if current == 1 then redis.call('EXPIRE', KEYS[1], ARGV[2]) end
  if current > tonumber(ARGV[1]) then return 0 end
  return 1
" 1 "rate:user:789" 5 60
# → 1 (allowed). Run 5 times → returns 0 (rate limited)

# 5. Monitor eviction:
CONFIG SET maxmemory 1mb
CONFIG SET maxmemory-policy allkeys-lfu
# Insert data until eviction kicks in:
for i in $(seq 1 10000); do redis-cli SET "key:$i" "value:$i" EX 300; done
INFO memory | grep used_memory_human
INFO stats | grep evicted_keys
```

### Cache-Aside Implementation (Python)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Implementation** — A working version of an idea written as real code.

**`import`** — Load a ready-made toolbox of code. `import redis` loads the Redis library; `json` handles JSON text; `time` handles clocks and pauses; `random` makes random numbers. `from functools import wraps` loads one tool (`wraps`, used for decorators) and is not actually used in this snippet.

**Library** — A bundle of pre-written code you can reuse.

**`r = redis.Redis(host='localhost', port=6379, decode_responses=True)`** — Make a connection object to a Redis server. `host='localhost'` means "this same computer"; `port=6379` is Redis's usual port; `decode_responses=True` makes replies come back as normal text instead of raw bytes.

**Class and `__init__`** — A *class* is a blueprint (`class CacheAside:`). `__init__` is the special method that runs when a new object is created; `self.redis = redis_client` saves the connection inside the object. `self.default_ttl = default_ttl` saves the default lifetime (300 seconds; a *default parameter* is the value used when the caller gives none).

**`get_or_load(self, key: str, loader, ttl: int = None, jitter: int = 30)`** — A method that takes a key, a `loader` (a function that fetches the data from the source) and optional TTL/jitter. `ttl = ttl or self.default_ttl` means "use the given TTL, or the default if none". The text between `"""..."""` is a *docstring*, a description of the function.

**Walkthrough:**
- `cached = self.redis.get(key)` — look in the cache.
- `if cached == "__MISS__": return None` — a special stored marker that means "we already know this doesn't exist" (*negative caching*, explained in "Cache-Aside (Lazy Loading) — The Most Common" above).
- `if cached: return json.loads(cached)` — a hit: `json.loads` converts JSON text back into Python data.
- `lock_key = f"lock:{key}"` — the lock's name.
- `self.redis.set(lock_key, "1", nx=True, ex=10)` — try to take the lock for at most 10 seconds (`nx` = only if not existing, `ex` = expiry seconds).
- `if not lock_acquired:` — someone else is loading; `time.sleep(0.05)` waits 50 ms and the function calls itself again (*recursion*) to re-check.
- `try: ... finally: self.redis.delete(lock_key)` — `finally` always runs, even if an error occurs, so the lock is always released.
- `value = loader()` — call the loader function to read from the source of truth.
- `actual_ttl = ttl + random.randint(-jitter, jitter)` — add jitter so entries don't expire together.
- `if value is None:` store the marker for 60 s; `else:` store `json.dumps(value)` (`dumps` converts data to JSON text).
- `return value`.
- `def invalidate(self, key)` — delete the cache entry.

**Usage section:**
- `cache = CacheAside(r)` — create the helper.
- `lambda: db.query("SELECT * FROM products WHERE id=?", product_id)` — a *lambda* is a tiny unnamed function; this one runs the database query only when called. Passing it as `loader` means it runs only on a miss.
- `ttl=300` — five minutes.
- `update_product` — updates the database and then calls `cache.invalidate(...)`.

**Keyword arguments (`key=...`, `loader=...`)** — Passing values by name, which makes calls readable.

**Concepts used (all explained earlier):** cache-aside, TTL jitter, negative caching, lock-based stampede prevention, invalidation. *(See "Cache Design Patterns — Side by Side", "5. Cache TTL Strategy", "Cache Stampede (Thundering Herd on Cache Miss)" above.)*

**Cached negative marker** — Here `"__MISS__"` is checked *first*, unlike the earlier snippet, so this version handles it correctly.

</details>

```python
import redis
import json
import time
import random
from functools import wraps

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

class CacheAside:
    def __init__(self, redis_client, default_ttl=300):
        self.redis = redis_client
        self.default_ttl = default_ttl
    
    def get_or_load(self, key: str, loader, ttl: int = None, jitter: int = 30):
        """Get from cache or load from source, with stampede prevention."""
        ttl = ttl or self.default_ttl
        
        # 1. Check cache
        cached = self.redis.get(key)
        if cached == "__MISS__":
            return None  # cached negative
        if cached:
            return json.loads(cached)
        
        # 2. Stampede prevention: acquire lock
        lock_key = f"lock:{key}"
        lock_acquired = self.redis.set(lock_key, "1", nx=True, ex=10)
        
        if not lock_acquired:
            # Another request is loading. Wait and retry.
            time.sleep(0.05)
            return self.get_or_load(key, loader, ttl, jitter)
        
        try:
            # 3. Load from source
            value = loader()
            
            # 4. Cache result (with jitter)
            actual_ttl = ttl + random.randint(-jitter, jitter)
            if value is None:
                self.redis.setex(key, 60, "__MISS__")  # cache negative for 60s
            else:
                self.redis.setex(key, actual_ttl, json.dumps(value))
            
            return value
        finally:
            self.redis.delete(lock_key)
    
    def invalidate(self, key: str):
        self.redis.delete(key)

# Usage:
cache = CacheAside(r)

def get_product(product_id: str):
    return cache.get_or_load(
        key=f"product:{product_id}",
        loader=lambda: db.query("SELECT * FROM products WHERE id=?", product_id),
        ttl=300
    )

def update_product(product_id: str, price: float):
    db.execute("UPDATE products SET price=? WHERE id=?", price, product_id)
    cache.invalidate(f"product:{product_id}")
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question or task to test your understanding. Answering in your own words is the best way to learn.

**Conceptual / Architecture / Quantitative** — Three kinds of exercise: explaining ideas; designing a system; doing calculations.

**Physics of a cache hit** — Why a RAM lookup beats a database read: a hit uses only RAM and a short network trip; a database query uses network, CPU parsing/planning, possibly disk reads, and connection resources. *(Explained fully in "Memory Hierarchy and Cache Physics" above.)*

**PostgreSQL / Redis / Cache-Aside / Write-Through** — Database; in-memory store; lazy-load pattern; write-both pattern. *(explained fully in "Why This Matters" and "Cache Design Patterns — Side by Side" above)*

**Read-heavy / reads vs updates** — A system with many more reads than writes (1M reads/day vs 5 updates/day). Write-Through slows the few writes to help reads that Cache-Aside already serves well.

**Stale set problem** — An old value being written to the cache after a newer value should have replaced it. *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**Version-based cache keys** — Putting a version in the key so old entries are abandoned. *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**Trending topics** — A "what's popular right now" list that changes every few minutes and is shown to a huge number of users. *Hint:* one shared cache entry for everybody, a short TTL (about the update period), and stampede protection, because 100M users all want the same key.

**User sessions with no TTL (Q7)** — Never-expiring sessions fill Redis. The corrected design gives sessions an expiry that is renewed on activity (a *sliding expiration*), and keeps sessions on a dedicated Redis instance. *(Sessions: explained fully in "String" above.)*

**Multi-level cache (Q8)** — Several caches in a chain: **L1** = *in-process* (inside the application's own memory, the *heap*: the area of RAM where a program stores objects it creates while running), **L2** = Redis (shared across servers), **L3** = the database (source of truth). Each level is bigger but slower than the one before. You choose a TTL, a population strategy (fill the faster levels on a miss) and an invalidation plan (tell every level when data changes) for each. *(The "L1/L2/L3" naming mirrors the CPU caches explained in "Memory Hierarchy and Cache Physics" above.)*

**Hit rate / average latency / RPS (Q9)** — Hit rate is the fraction of hits; *average latency* is the weighted average of hit time and miss time; *RPS* is requests per second. *(Explained fully in "Memory Hierarchy and Cache Physics" and "Scenario 2: Cache Stampede Taking Down the Database" above.)*

**`maxmemory`, entry size, eviction policy (Q10)** — 8 GB of memory divided by the size of each entry gives how many entries fit; with an uneven access pattern a frequency-based eviction (LFU) keeps the hottest items. *(explained fully in "4. Cache Eviction Policies" above)* *KB* = kilobytes; *entry* = one key-value item.

**`allkeys-lfu` / hottest 10%** — The most requested tenth of the products.

</details>

**Conceptual:**
1. Explain the physics of why a Redis cache hit is 50× faster than a PostgreSQL query. What physical resources are involved in each?
2. Compare Cache-Aside and Write-Through. For an e-commerce product pricing service (reads: 1M/day, updates: 5/day), which pattern is better? Justify your answer.
3. What is a cache stampede? Describe three techniques to prevent it.
4. What is a cache avalanche? How does it differ from a stampede? How is it prevented?
5. Explain the race condition in cache invalidation (the "stale set" problem). How does version-based cache keys prevent it?

**Architecture:**
6. Design a cache strategy for a social media "trending topics" feature. The list changes every 5 minutes. 100M users request it. Define: what to cache, TTL, invalidation strategy, stampede prevention.
7. A team is caching user sessions in Redis with no TTL. Six months later, Redis is at 95% memory and evicting live sessions randomly. Design the correct session caching strategy.
8. Design a multi-level cache: L1 = in-process (application heap), L2 = Redis, L3 = database. Define the TTL for each level, the population strategy, and the invalidation propagation.

**Quantitative:**
9. Redis cache: 95% hit rate, 1M RPS. Cache miss: DB query = 10ms. Cache hit: Redis = 0.5ms. Calculate: average latency, total DB queries per second, and how average latency changes if hit rate drops to 80%.
10. Redis instance: 8 GB maxmemory. Average cache entry: 2 KB (key + value + overhead). How many entries can it hold? If your product catalog has 500K products and average page cache is 8 KB, will the catalog fit? What eviction policy preserves the hottest 10% of products?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — A model answer. Try the exercise first, then compare.

**Hit rate (95%)** — The fraction of requests answered by the cache: 0.95. The miss rate is 1 − 0.95 = 0.05. *(explained fully in "Memory Hierarchy and Cache Physics" above)*

**RPS (requests per second)** — 1M RPS = 1,000,000 requests each second; 950K = 950,000. *(explained fully in "Scenario 2: Cache Stampede Taking Down the Database" above)*

**Weighted average latency** — Each group's time × its share of requests, added together. At 95%: `0.95 × 0.5 ms + 0.05 × 10 ms = 0.475 + 0.5 = 0.975 ms`. At 80%: `0.80 × 0.5 + 0.20 × 10 = 0.4 + 2.0 = 2.4 ms`. *(explained fully in "Memory Hierarchy and Cache Physics" above)*

**Database queries per second** — Only misses reach the database. 1,000,000 × 0.05 = 50,000 per second at 95%; 1,000,000 × 0.20 = 200,000 per second at 80%.

**"4× increase"** — 200,000 ÷ 50,000 = 4.

**"2.5× worse"** — 2.4 ÷ 0.975 ≈ 2.46, roughly 2.5 times.

**Insight** — Hit rate falling just 15 percentage points (95% → 80%) *quadruples* database load, because the miss rate went from 5% to 20%. That is why hit rate is the most important cache metric.

**Bold numbers and `ms`** — milliseconds (thousandths of a second). *(explained fully in "Importance" above)*

</details>

**At 95% hit rate:**
- Cache hits: 1M × 0.95 = 950K RPS → 0.5ms each
- Cache misses: 1M × 0.05 = 50K RPS → 10ms each
- Average latency = 0.95 × 0.5ms + 0.05 × 10ms = 0.475 + 0.5 = **0.975ms**
- DB queries per second: **50,000 RPS**

**At 80% hit rate:**
- Cache hits: 800K RPS → 0.5ms
- Cache misses: 200K RPS → 10ms
- Average latency = 0.80 × 0.5ms + 0.20 × 10ms = 0.4 + 2.0 = **2.4ms** (2.5× worse)
- DB queries per second: **200,000 RPS** (4× increase!)

Insight: a 15-point drop in hit rate (95%→80%) causes a 4× increase in DB load and 2.5× increase in average latency. Cache hit rate is the single most important metric to protect.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**KB / MB / GB (and 1,024)** — Computers count storage in steps of 1,024 (2¹⁰): 1 MB = 1,024 KB; 1 GB = 1,024 MB. So 8 GB = 8 × 1,024 = 8,192 MB = 8,192 × 1,024 = 8,388,608 KB. *(Units: explained fully in "String" above.)*

**Entries that fit** — 8,388,608 KB ÷ 2 KB per entry = 4,194,304 entries (about 4.2 million). *Entry* = one cached key plus its value and bookkeeping.

**Catalog fits?** — 500,000 products × 8 KB = 4,000,000 KB, about 3.8–4 GB, which is about half of the 8 GB, so yes. (The text rounds 500K up to 512K to get exactly 4,096 MB.)

**`allkeys-lfu`** — The eviction rule that removes the least frequently used keys first. The hottest 10% (50,000 products) are requested far more often than the rest, so LFU keeps them in cache even during large one-off scans, whereas LRU would evict them during a sequential scan. *(LFU, LRU and scan resistance: explained fully in "4. Cache Eviction Policies" above.)*

**Sequential scan / cold bulk operation** — A job that reads huge amounts of rarely-used data once. *(explained fully in "4. Cache Eviction Policies" above)*

**✅** — A tick meaning "this works".

</details>

**Entries that fit:**
8 GB = 8,192 MB = 8,388,608 KB. At 2 KB per entry: **4,194,304 entries** (~4.2M).

**Product catalog (8 KB each):**
500K × 8 KB = 4,096 MB = 4 GB. Fits in 8 GB (uses 50% of capacity). ✅

**Eviction policy:** `allkeys-lfu`. The hottest 10% (50K products) are accessed orders of magnitude more frequently than the cold 90%. LFU will retain them even during cold bulk operations. LRU would evict them during any sequential scan.

---

## Interview Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question asked when hiring an engineer, to see how well they understand and can explain a topic. Here they are grouped by seniority level and are good self-test questions.

**Level labels** — *Beginner*, *Senior* (experienced), *Staff* (leads technical direction of a team or area), *Principal* (sets technical direction across the organisation). Higher levels expect design and trade-off judgement, not definitions.

**How to use them** — Try to answer each aloud in two minutes, then check against the earlier sections of this chapter.

</details>

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache** — A small fast place keeping copies of data that is slow to fetch from the original. We use caches in distributed systems because most reads can be answered quickly, taking load off the database. *(Cache and distributed system: explained fully in "Importance" above.)*

**Cache miss in cache-aside** — The data isn't in the cache, so the application reads the database, stores the result in the cache, and returns it. *(explained fully in "Cache-Aside (Lazy Loading) — The Most Common" above)*

**TTL (Time To Live)** — A countdown after which a cache entry is deleted. It matters because it limits how stale data can get and keeps memory from filling with old entries. *(explained fully in "Learning Objectives" above)*

</details>

- What is a cache? Why do we use caches in distributed systems?
- What is a cache miss? What happens when a cache miss occurs in the cache-aside pattern?
- What does TTL mean in caching? Why is it important?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache-aside vs write-through** — Cache-aside: the application fills the cache on demand and deletes entries on writes (simple, tolerant of cache failure, but can serve stale data). Write-through: every write updates cache and database together (cache fresh, but slower writes and a dual-write failure risk). *(explained fully in "Cache Design Patterns — Side by Side" and "Write-Through — Always Consistent, Always Warm" above)*

**Cache stampede and prevention** — A flood of misses on one expired key. Prevent it with a lock/singleflight, probabilistic early refresh (XFetch) or stale-while-revalidate. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)*

**Redis vs Memcached** — Redis: rich data types, persistence, replication, scripting. Memcached: a simpler, fully multithreaded string cache. *(explained fully in "9. Redis vs Memcached" above)*

**Eviction policies / LFU over LRU** — The rules for what to drop when full. LFU suits workloads with a stable set of hot keys and occasional scans. *(explained fully in "4. Cache Eviction Policies" above)*

</details>

- Explain the cache-aside pattern. What are its trade-offs vs write-through?
- What is a cache stampede? How would you prevent it?
- Compare Redis and Memcached. When would you choose each?
- What eviction policies does Redis support? When would you use LFU over LRU?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Product recommendation API** — A service that suggests products to a user ("people like you bought…"). Results are *personalized per user*, so there is a different cached entry for every user instead of one shared entry; this multiplies memory needs and lowers the hit rate.

**5M RPS** — Five million requests per second; an enormous load that requires multiple layers of caching and sharding. *(RPS: explained fully in "Scenario 2: Cache Stampede Taking Down the Database" above.)* "Change hourly" suggests a TTL of up to an hour (with jitter) or precomputing them.

**Cache invalidation strategies / stale-set race** — The different ways to remove outdated entries and the problem where an old value overwrites a new one. *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**Rate limiter with Sorted Sets** — Each request is stored in a sorted set keyed by user, scored by its timestamp; old entries are removed and the remaining count is compared to the limit (the sliding window). *(explained fully in "Sorted Set (ZSet)" above)*

**Consistency guarantees** — What promises the design makes about correctness. A sliding-window limiter built from separate commands can be wrong if two requests interleave, so for strict guarantees run the steps atomically in a Lua script or `MULTI/EXEC`. In a multi-node Redis Cluster all keys of one user must share a slot. *(Lua and MULTI/EXEC: explained fully in "Redis MULTI/EXEC — Optimistic Transactions" and "Redis Lua Scripts — True Atomicity" above.)*

</details>

- Design the caching strategy for a product recommendation API that serves 5M RPS, where recommendations are personalized per user and change hourly.
- Explain cache invalidation strategies. What is the "stale set" race condition and how do you prevent it?
- Walk through how you would design a rate limiter using Redis Sorted Sets. What are the consistency guarantees?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**p99 latency** — The time under which 99% of requests finish; the slowest 1% are slower than this. *(explained fully in "Designing a Cache Layer for a Product API" above)*

**The p99 question, worked** — With a 95% hit rate, 5% of requests miss. Because 5% is bigger than 1%, the slowest 1% are all misses, so the p99 is still about the miss latency (800 ms). A cache improves the average and the median far more than p99. If the cache goes down, every request becomes a miss: all traffic hits the database, which may be overloaded and become even slower. Designing for unavailability means fallbacks, circuit breakers, replicas, and capacity for the database. *(Circuit breaker: explained fully in "Scenario 2: Cache Stampede Taking Down the Database" above.)*

**Median / average** — The *median* (p50) is the time the middle request takes; the *average* sums all times and divides by the number of requests.

**Global e-commerce platform** — An online store used worldwide.

**500M users, 10M products, 1B RPS** — M = million, B = billion. One billion requests per second is far beyond one cache, so you need layers (browser, content delivery network, in-process, Redis) and sharding. *(M/B: explained in "Why This Matters" above.)*

**Multi-region** — Deployed in several parts of the world, each region with its own cache; consistency across them is the hard part. *(explained fully in "Facebook's Memcache at Scale (McRouter)" above)*

**Consistency guarantees per data type / cache failures per region** — Decide, for each kind of data, how stale it may be, and what happens in each region when its cache fails.

**Database load growing despite a 95% hit rate** — The database sees *misses*, i.e. 5% of total requests. If total traffic keeps growing, 5% of a bigger number is bigger. Other plausible causes: the catalog or user base grows so the cache (fixed size) holds a smaller share of the data, so hit rate falls over time unnoticed (or averages hide poorly cached endpoints); expensive queries or writes (which a read cache doesn't help) are growing; evictions or TTL changes. To diagnose: measure hit rate *per endpoint*, track eviction counts and memory, and look at which queries consume the database. *(Hit rate and eviction: explained fully in "Memory Hierarchy and Cache Physics" and "4. Cache Eviction Policies" above.)*

**Content delivery network (CDN)** — A worldwide network of servers that cache copies of web content close to users so it loads faster.

</details>

- A service's p99 latency is 800ms. You add Redis caching. Hit rate is 95%, miss latency is 800ms. What is the new p99? Now the cache is down — what happens? How do you design for cache unavailability?
- Design the complete caching architecture for a global e-commerce platform: 500M users, 10M products, 1B RPS at peak, multi-region. Define: which data to cache, at what layer, with what consistency guarantees, and how to handle cache failures in each region.
- A team added Redis caching 6 months ago. Since then, the database has received steadily increasing load (currently at 90% capacity) despite the cache having a 95% hit rate. What are the three most likely explanations, and how would you diagnose each?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the whole chapter. Every line below repeats an idea explained earlier; the quick definitions are here so this block works on its own.

**Caching = trade between consistency and performance** — You gain speed and capacity and give up some guarantee that the data is the newest. *(Consistency: explained fully in "Prerequisites" above.)*

**Redis data structures** — *String* (a single value, key-value pairs and counters), *Hash* (an object with named fields), *List* (ordered items, usable as a queue), *Set* (unique members, membership tests), *ZSet / sorted set* (members ranked by score; leaderboards and rate limiting), *HLL* (HyperLogLog: approximate count of distinct items), *Stream* (an append-only event log). Each is an *atomic primitive*: a basic building block whose operations cannot be interrupted, useful for coordinating many servers. *(All explained fully in "1. Redis — The Data Structure Server" above.)*

**KV** — Short for key-value.

**Cache patterns** — *Cache-Aside* (lazy, degrades gracefully), *Write-Through* (consistent, dual-write risk), *Write-Behind* (fastest writes, data-loss risk), *Read-Through* (simple API, tight coupling). *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Eviction** — LRU favours *recently* used keys (recency-biased); LFU favours *frequently* used keys and is more *scan-resistant*. Always set `maxmemory` and an explicit policy. *(explained fully in "4. Cache Eviction Policies" above)*

**TTL and jitter** — Every key gets an expiry, and a random offset avoids synchronized expiry, which would trigger an avalanche. *(explained fully in "5. Cache TTL Strategy" above)*

**Invalidation options** — TTL-only (simple; eventual freshness), explicit delete (fast; race-condition risk), CDC-driven (reliable; more infrastructure), version-based keys (clean; key sprawl). *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**Failure modes** — *Stampede* (fixed by a lock/singleflight, XFetch, stale-while-revalidate), *Avalanche* (TTL jitter, staggered warm-up), *Poisoning* (validate before caching; version-based keys). *(explained fully in "7. Cache Failure Modes" sub-sections above)*

**Redis Cluster** — 16,384 hash slots with automatic resharding. Limitations: no cross-slot transactions; a hot key remains a single-node bottleneck. *(explained fully in "8. Redis Cluster — Horizontal Scaling" above)*
- *Consistent hashing* — A general technique for spreading keys over servers so that adding or removing a server moves only a few keys. *Note:* Redis Cluster doesn't use classic consistent hashing; it uses the fixed hash-slot table (CRC16 mod 16,384) described earlier. The Summary uses the term loosely.

**Cross-slot transaction** — A `MULTI/EXEC` touching keys in different slots; Redis Cluster rejects it with a `CROSSSLOT` error.

</details>

Caching is the fundamental trade between consistency and performance:

- **Redis data structures:** String (KV, counters), Hash (objects), List (queues), Set (membership), ZSet (ranked sets, rate limiting), HLL (approximate counting), Stream (event log). Each is a different atomic primitive for distributed coordination.
- **Cache patterns:** Cache-Aside (lazy, graceful degradation), Write-Through (consistent, dual-write risk), Write-Behind (fastest writes, data loss risk), Read-Through (simple API, tight coupling).
- **Eviction:** LRU for recency-biased workloads; LFU for frequency-biased workloads (more scan-resistant). Always set `maxmemory` and an explicit policy.
- **TTL:** Every key needs one. Jitter to prevent synchronized expiry (avalanche prevention).
- **Invalidation:** TTL-only (simple, eventual freshness), explicit delete (fast, race condition risk), CDC-driven (reliable, complex infrastructure), version-based keys (clean, key sprawl).
- **Failure modes:** Stampede (mutex/singleflight, XFetch, stale-while-revalidate), Avalanche (TTL jitter, staggered warm-up), Poisoning (validate before caching, version-based keys).
- **Redis Cluster:** 16,384 hash slots, consistent hashing, automatic resharding. Limitations: no cross-slot transactions, hot-key still a single-node bottleneck.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each line is something you should be able to explain in your own words. If one is fuzzy, go back to the section named.

**Physics of memory access, "50–500× improvement"** — RAM is about 100 ns; a database read across a network takes milliseconds; so a cache hit is dozens to hundreds of times faster. *(explained fully in "Memory Hierarchy and Cache Physics" above)*

**Cache-Aside vs Write-Through** — What each sacrifices: Cache-Aside can serve stale data and has slow first reads; Write-Through has slower writes and dual-write risk. *(explained fully in "Cache Design Patterns — Side by Side" above)*

**Cache stampede and three prevention techniques** — Lock/singleflight, XFetch, stale-while-revalidate. *(explained fully in "Cache Stampede (Thundering Herd on Cache Miss)" above)*

**Why LFU beats LRU for mixed hot/cold patterns** — Scans don't evict the hot keys. *(explained fully in "4. Cache Eviction Policies" above)*

**Stale-set race condition** — An old database value written to the cache after the newer one was deleted. Prevent with version-based keys or by updating the cache after the database write. *(explained fully in "6. Cache Invalidation — "The Hardest Problem in Computer Science"" above)*

**How Redis Cluster distributes data and the multi-key limitation** — Keys map to slots by `CRC16(key) mod 16384`; each node owns a slot range; multi-key commands only work if all keys share a slot, which hash tags can enforce. *(explained fully in "8. Redis Cluster — Horizontal Scaling" above)*

**✅** — A tick, "you can do this".

</details>

- ✅ Why the physics of memory access make caching a 50-500× improvement
- ✅ When to choose Cache-Aside vs Write-Through and what each sacrifices
- ✅ How cache stampede works and three concrete prevention techniques
- ✅ Why LFU is superior to LRU for production caches with mixed hot/cold patterns
- ✅ The stale-set race condition in cache invalidation and how to prevent it
- ✅ How Redis Cluster distributes data across nodes and the multi-key operation limitation

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 15 — Service Mesh and Microservice Communication** — The next chapter, about how many small services talk to each other safely and reliably.

**Microservice** — One small, independent program in a system made of many such programs, each doing one job (users, payments, search) and communicating over the network. The opposite is a *monolith*, a single large program.
- *Analogy:* a restaurant where each station (grill, salads, dessert) is a separate small team that passes plates to the others.

**Service mesh** — A dedicated layer of infrastructure that manages communication between microservices: encryption, retries, routing and monitoring, handled outside of the application code.

**Istio and Linkerd** — Two popular open-source service-mesh products.

**Sidecar proxy pattern** — A small helper program (the *proxy*) is placed next to ("beside", like a motorbike's sidecar) each service and handles all of that service's network traffic. The service just talks to its sidecar. *(Proxy: explained fully in "Cache Design Patterns — Side by Side" above.)*

**mTLS (mutual Transport Layer Security)** — Encrypted communication where *both* sides prove their identity with certificates (digital ID cards). Normal TLS only verifies the server (like when your browser shows the padlock); *mutual* TLS also verifies the client, so services can trust one another. *Service-to-service authentication* = services proving who they are to each other.

**Circuit breaking** — Stopping calls to a failing dependency for a while so it can recover and callers don't pile up. *(Circuit breaker: explained fully in "Scenario 2: Cache Stampede Taking Down the Database" above.)*

**Retry policies** — Rules for when and how often to resend a failed request (with delays, limits). Careless retries can cause *retry storms* that overload a struggling service.

**Distributed rate limiting** — Limiting requests across many servers together (not just on one machine), often using a shared store such as Redis. *(Rate limiting: explained fully in "1. Redis — The Data Structure Server" above.)*

**Kubernetes** — A system that automatically runs, scales and heals large numbers of containers (packaged programs, see Docker in "Redis Data Structures Exploration" above) across many computers. "Production Kubernetes environments" means live systems managed this way.

**Chapter 9 failure modes** — The kinds of failure discussed in an earlier chapter (timeouts, cascading failures, overload) which this next chapter shows how to prevent in practice.

</details>

**Chapter 15 — Service Mesh and Microservice Communication.** You now understand how individual services store and retrieve data efficiently. Chapter 15 covers how microservices talk to each other: the service mesh (Istio, Linkerd), sidecar proxy pattern, mutual TLS (mTLS) for service-to-service authentication, circuit breaking and retry policies at the mesh level, and distributed rate limiting. This is where the failure modes of Chapter 9 meet the practical infrastructure that prevents them in production Kubernetes environments.
