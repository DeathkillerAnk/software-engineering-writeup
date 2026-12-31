# Chapter 32 — Query Optimization and Database Performance Engineering

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 32. It builds on earlier chapters, but every box like this one re-explains each term, so you can read it on its own.

**Computer / program / data** — A *computer* is a machine that follows precise written instructions to process information. A *program* is one such set of instructions (a web browser, a banking app, the code behind a shopping website). *Data* is any recorded information: a name, a price, an order, a click.

**Server** — A computer whose job is to answer requests from other computers or programs, such as the machine that sends you a web page or looks up your account.

**Database** — A program whose only job is to store lots of data safely and to find it again quickly when asked. Online shops, banks and social networks all keep their information in databases.
- *Analogy:* a gigantic, perfectly organised filing room with a clerk who fetches any folder you ask for.

**Table / row / column** — Most databases keep data in *tables*, like spreadsheets. A *row* is one record (one order, one customer). A *column* is one kind of fact about every record (the order's date, its status, its total price).
- *Example:* an `orders` table might have columns `id`, `customer_id`, `status`, `total`, and one row per order placed.

**Query** — A question or instruction you send to a database, such as "give me all orders from last week". The database works out how to answer it and sends back the matching rows.

**SQL (Structured Query Language)** — The most common language for writing queries. It reads a bit like English: `SELECT * FROM orders WHERE status = 'pending'` means "get every column of every row of the orders table whose status is pending".

**PostgreSQL ("Postgres")** — A very popular free, open-source database that understands SQL. This whole chapter is about getting good speed out of PostgreSQL; most ideas also apply to other databases.

**Query optimization** — Making queries run faster, without changing the answer they give. A database can often answer the same question in many different ways (some quick, some painfully slow); optimization is about making sure it picks a quick way.

**Performance engineering** — The craft of measuring how fast and how efficiently a system runs, finding what is slowing it down, and fixing that specific thing (instead of guessing).

**Advanced** — A difficulty label meaning the ideas go into fine detail that many working programmers never need. Don't be discouraged: every term is explained from scratch in these boxes, and re-reading tricky parts is normal.

**Importance ★★★★★** — The chapter's own rating of how valuable the topic is, out of five stars. Five means "every engineer working with databases should know this".

**Estimated Reading Time: 4.5 hours** — How long the author thinks the chapter takes to read carefully, including pausing to think about the examples.

**Markdown formatting marks (the vertical bar and double asterisks)** — In the line below the title, a vertical bar simply separates three labels, and the asterisks around words are Markdown (a plain-text way of writing formatting) that make those words bold.

</details>

> **Difficulty:** Advanced | **Importance:** ★★★★★ | **Estimated Reading Time:** 4.5 hours

---

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you are expected to know before starting. This chapter lists four earlier chapters. Each term from them that you need is re-explained below.

**Disk / memory (RAM)** — A computer has two main places to keep data. *Memory* (RAM, Random Access Memory) is fast and short-term: running programs keep their working data there, and it is wiped when power goes off. A *disk* (hard drive or SSD) is slower but permanent: data stays after power-off.
- *Analogy:* memory is the desk you work on (small, instantly reachable); the disk is the filing cabinet in the next room (huge, slower to reach).

**Storage engine** *(Chapter 7)* — The part of a database that actually decides how bytes are laid out on disk and how they are read and written. It is the "warehouse management" layer under the SQL language.

**Page** — Databases do not read single values from disk; they read fixed-size chunks called *pages* (in PostgreSQL, 8 KB each; a KB, kilobyte, is about a thousand characters of text). One page holds many rows.
- *Analogy:* you cannot buy one egg, only a carton.

**Heap file** *(Chapter 7)* — The main file where a table's rows are stored, in no particular order, one page after another. "Heap" here just means "an unsorted pile".

**B-tree** *(Chapter 7)* — A way of organising sorted data as a tree of pages so any value can be found with only a few page reads, however large the table. It is the most common structure behind database indexes.
- *Analogy:* the guide words at the top of dictionary pages let you jump to the right page without reading every word.

**Index** *(Chapter 12)* — A separate, sorted lookup structure the database maintains alongside a table so it can find rows by a column's value without reading the whole table. Like a book's index at the back: look up the word, get the page numbers.

**Query plan** *(Chapter 12)* — The step-by-step recipe the database decides to follow to answer a query (which indexes to use, in which order to combine tables). The same query can have many possible plans with wildly different speeds.

**Buffer pool** *(Chapter 7)* — A region of memory where the database keeps recently used pages so it does not have to read them from disk again. Reading memory is far faster than reading disk.

**fsync** *(Chapter 7)* — A command that forces data that is still sitting in memory to actually be written onto the disk, so it survives a crash or power cut. Databases use it to make "saved" really mean saved.

**Transaction / ACID** *(Chapter 12)* — A *transaction* is a group of changes that must succeed or fail together (moving money: subtract from one account *and* add to another). *ACID* is the list of promises a good database makes about transactions: Atomicity (all-or-nothing), Consistency (rules are never broken), Isolation (simultaneous transactions don't trip over each other), Durability (once confirmed, never lost).

**Replication** *(Chapter 30)* — Keeping live copies of a database on other machines, for safety and to spread read traffic.

**MVCC (Multi-Version Concurrency Control)** *(Chapter 30)* — PostgreSQL's trick for letting many users read and write at once without blocking each other: instead of overwriting a row, an update writes a *new version* of it and leaves the old version in place for anyone still looking at the old state.

**Dead tuples** *(Chapter 30)* — A *tuple* is a row version. When a row is updated or deleted, the old version becomes "dead": nobody can need it anymore, but it still occupies space until it is cleaned up.

**Autovacuum** *(Chapter 30)* — A background job inside PostgreSQL that automatically (a) clears out dead tuples to reuse their space (this cleanup is called *vacuum*) and (b) refreshes the statistics the optimizer uses (this is called *analyze*, explained later).

**Cache / distributed caching** *(Chapter 29)* — A *cache* is a small, fast place that remembers answers you recently needed so you don't recompute them. *Distributed* means the cache lives on several machines. The chapter says queries should be cached because the fastest query is the one you never send.
- *Example:* remembering that 7 × 8 = 56 instead of recalculating it each time.

</details>

- Chapter 7 (Storage Engines — B-tree, heap files, buffer pool, fsync)
- Chapter 12 (SQL Databases at Scale — indexes, query plans, ACID)
- Chapter 30 (Database Replication — MVCC, dead tuples, autovacuum)
- Chapter 29 (Distributed Caching — why queries should be cached)

---

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to *do* after reading. Treat the list as a checklist to test yourself against at the end.

**Optimizer (query optimizer / planner)** — The part of the database that looks at your query and chooses the best plan. It does not run the query; it first *estimates* how expensive each possible plan would be, then picks the cheapest.

**`EXPLAIN ANALYZE`** — A PostgreSQL command you put in front of a query. `EXPLAIN` shows the plan the optimizer would choose; adding `ANALYZE` actually runs the query and shows what really happened, with real timings and real row counts side by side with the estimates.
- *Analogy:* `EXPLAIN` is the GPS's predicted route and arrival time; `EXPLAIN ANALYZE` is the same route plus a record of the real drive.

**Node (plan node)** — One step in a plan, such as "scan this table" or "join these two results". A plan is a tree of nodes, each feeding its result to the one above it.

**Dominant cost node** — The single node that takes most of the time or cost. Fix that one first; improving cheap steps barely helps.

**Row estimate vs actual rows** — Before running, the optimizer *guesses* how many rows each step will produce (the *estimate*). Afterward, `EXPLAIN ANALYZE` reports how many it *really* produced (*actual*). Big gaps mean the optimizer was working from wrong information.

**Plan type mismatch** — When the optimizer chose a kind of step that suits a different amount of data than there really was (e.g. a method good for 100 rows used on 10 million).

**Statistics / `pg_statistic`** — Summary facts the database keeps about the data in each column (how many distinct values, which values are most common, how they are spread out) so it can guess how many rows a query will match without reading everything. `pg_statistic` is the internal PostgreSQL table where these are stored.

**Stale statistics** — Statistics that were correct once but are now out of date because the data has changed a lot since they were collected.

**Catastrophically** — Used in the ordinary English sense: so badly wrong that the result is a disaster (a query that should take milliseconds taking minutes).

**Index types: B-tree, partial, expression, covering, composite** — Five varieties of index, each explained in detail in Section 2: a *B-tree* is the standard sorted kind; a *composite* index covers several columns at once; a *partial* index covers only some rows; an *expression* index covers the result of a calculation on a column; a *covering* index also carries extra columns so the table need not be touched.

**Workload** — The mix of queries an application actually runs against the database, and how often. Good index design starts from knowing the workload.

**N+1 query problem** — A common performance bug: the program asks for one list of N items (1 query) and then sends a separate query for each item's related data (N more queries), instead of one combined query. Explained fully in Section 4.

**JOIN / batch query** — A *JOIN* makes the database combine rows from two tables in one query (each order with its customer). A *batch query* fetches many things in one request instead of many requests of one.

**`pg_stat_statements`** — A PostgreSQL add-on (an *extension*) that records, for every distinct query, how many times it ran and how long it took in total. It is the best tool for finding which queries cost the most.

**CPU** — The Central Processing Unit, the chip that does the computing. "80% of database CPU" means eight tenths of all the thinking effort the database machine spends.

**Write amplification** — One logical write causing several physical writes. Each index must be updated whenever a row is added, so a table with 10 indexes turns one row insert into 11 writes.

**`pg_hint_plan`** — An extension that lets you override the optimizer by attaching instructions ("hints") to a query, such as "use this index".

**Query plan stabilization** — Making sure a query keeps using a good plan instead of occasionally flipping to a terrible one.

**Connection pool / pool exhaustion / load spike** — Opening a connection to a database is slow, so programs keep a ready-made set of open connections (the *pool*) and lend them out. *Exhaustion* means all are lent out and newcomers must wait. A *load spike* is a sudden surge in traffic that causes this.
- *Analogy:* a taxi rank with 10 cabs; at midnight 200 people appear.

**Numbered list `1.` `2.`** — Just Markdown's way of writing an ordered list.

</details>

By the end of this chapter, you will be able to:

1. Read a PostgreSQL `EXPLAIN ANALYZE` output and identify the dominant cost node, row estimation errors, and plan type mismatches
2. Explain how the cost-based optimizer uses `pg_statistic` data to estimate row counts, and how stale statistics cause catastrophically bad plans
3. Design the correct index type (B-tree, partial, expression, covering, composite) for a given query workload
4. Identify the N+1 query problem in application code and fix it with a single SQL JOIN or batch query
5. Use `pg_stat_statements` to find the top 10 queries consuming 80% of database CPU
6. Explain write amplification from over-indexing and calculate the maintenance overhead per index
7. Implement query plan stabilization using `pg_hint_plan` or materialized statistics for latency-critical queries
8. Design a connection pool configuration that prevents pool exhaustion under load spikes

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Bottleneck** — The one slowest part of a system, which limits how fast the whole thing can go, like the narrowest point in a funnel. Speeding up anything else won't help until you fix it.

**Millisecond (ms)** — One thousandth of a second (0.001 s). "30 milliseconds" is faster than a blink; "30 seconds" feels broken to a user.

**Regression (1000× regression)** — Something that used to work well getting worse. Here, "1000×" means a thousand times slower: 30 seconds is 1000 times 30 ms.

**Production** — The live system that real users are using right now (as opposed to a test copy on a developer's laptop).

**Sequential scan (Seq Scan)** — The database reads *every row* of the table from start to finish, checking each one against your condition. Fine for tiny tables, terrible for huge ones.
- *Analogy:* finding one name by reading an entire phone book page by page.

**500 million rows** — Half a billion records. At this size, reading all of them takes many seconds or minutes.

**Join methods: hash join / index nested-loop join** — Two ways of combining tables. A *hash join* reads one table into a quick lookup structure and then streams the other table past it; it suits big inputs. An *index nested-loop join* takes each row from one table and does a quick index lookup in the other; it suits small inputs. Choosing the wrong one for the data size can cost seconds.

**ORM (Object-Relational Mapper)** — A library that lets programmers work with database rows as if they were ordinary objects in their programming language, so they rarely write SQL by hand. Convenient, but it can quietly generate many inefficient queries.

**Round-trip** — One message going to the database and its answer coming back. Each trip costs time (often about a millisecond even on a fast network), so 101 trips cost roughly 100 times as much waiting as one.

**Concurrent requests** — Many users' requests being handled at the same time.

**Connection pool sized at 10 / queue / timeout** — With only 10 connections and 1000 requests wanting one, 990 must *queue* (stand in line). A *timeout* is the maximum time to wait before giving up, here 30 seconds.

**Edge cases / bread-and-butter** — An *edge case* is a rare, unusual situation. "Bread-and-butter" means the everyday, most common work: the problems in the list are common, not rare.

**Internals / query planner / statistics** — *Internals* are the hidden inner workings. The *query planner* is another name for the optimizer. *Statistics* are the summary facts about data it relies on.

**Instagram, Shopify, GitLab, Twitter** — Well-known companies running huge websites on very large databases: Instagram (photo sharing), Shopify (online shop software for merchants), GitLab (software-project hosting) and Twitter (social network). They are named because they have published how they solve these problems.

**Mechanistic understanding** — Knowing *how and why* something works inside, not only what to click.

</details>

The database is the most common performance bottleneck in production systems. A query that takes 30 seconds instead of 30 milliseconds is not a marginal problem — it is a 1000× regression that makes the feature unusable. Yet the root causes are almost always the same handful of mistakes, made repeatedly across companies and codebases:

- A missing index causes a sequential scan of 500 million rows for a query that should use an index and scan 1 row
- Stale table statistics cause the optimizer to choose a hash join over an index nested-loop join, adding 10 seconds to an otherwise instant query
- An ORM generates N+1 queries: 1 query to fetch 100 orders, then 100 separate queries to fetch each order's customer — 101 round-trips instead of 1
- A connection pool sized at 10 connections for a service handling 1000 concurrent requests means 990 requests queue, each waiting up to 30 seconds for a connection

These are not exotic edge cases. They are the bread-and-butter of production database performance work — and fixing them requires understanding the internals: how the query planner works, what statistics it uses, why it makes the choices it does, and how to guide it when it goes wrong.

This chapter gives you the systematic framework used by database engineers at Instagram, Shopify, GitLab, and Twitter to diagnose and fix query performance — not with guesswork, but with precise measurement and mechanistic understanding.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that lets you predict how something behaves. This section gives you one for how a database chooses how to answer a query.

**Cost-based optimizer** — An optimizer that works by *assigning a number (cost)* to each candidate plan and choosing the lowest. Cost is an estimate of the work needed (disk reads, CPU effort), measured in made-up units rather than seconds.

**Search engine / space of possible plans** — Here "search" means the optimizer explores many alternative plans (the *space* of possibilities) and chooses the best, not that it is like Google. For a join of three tables there are many orders and methods to try.

**Execution plan** — The same thing as a query plan: the exact steps the database will run.

**Cost estimates / column statistics** — The optimizer's cost numbers are only as good as its *estimates of how many rows* each step will handle, and those estimates come from *column statistics* (per-column summaries of the data).

**Hardware** — The physical machine. The section says even a more powerful machine can't rescue a plan that reads everything when it should have looked up one row.

**Discipline** — A field of practice; "query performance engineering is the discipline of..." means it is a skill area with its own methods.

**Bold-italic paragraph** — The paragraph is wrapped in three asterisks on each side, which Markdown renders as bold and italic together, signalling a key idea.

</details>

***The query optimizer is a cost-based search engine that explores a space of possible execution plans and selects the cheapest one. Its quality is entirely dependent on the accuracy of its cost estimates, which derive from column statistics. When statistics are accurate, the optimizer finds near-optimal plans automatically. When statistics are stale or absent, the optimizer makes catastrophically wrong decisions — and no amount of hardware can compensate for a full sequential scan where an index lookup was needed. Query performance engineering is the discipline of ensuring the optimizer has accurate information, and intervening precisely when it does not.***

---

## Intuition: The Navigator Analogy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy** — Explaining something unfamiliar by comparing it to something familiar. Here the unfamiliar thing is a query optimizer; the familiar thing is a GPS navigator.

**Navigator** — The GPS or the person with the map. In the analogy, the optimizer is the navigator, the plan is the chosen route, cost estimates are predicted travel times, and statistics are the live traffic data.

**Histogram** — A summary showing how values are spread out, by cutting the range into buckets and counting how many values fall in each bucket. If a column holds ages, the histogram might say "30% are under 20, 25% are between 20 and 30", and so on. The optimizer uses it to guess how many rows match a range condition.

**`pg_statistic`** — The PostgreSQL table that stores those per-column summaries (the "traffic data"). *(explained further in "Learning Objectives" above)*

**`ANALYZE`** — A PostgreSQL command that reads a sample of a table and refreshes its statistics. Running it updates the "traffic data". It is different from `EXPLAIN ANALYZE`: plain `ANALYZE` only collects statistics.

**Stale statistics** — Out-of-date statistics, as in the analogy where the traffic data says "highway empty" but the highway has since become gridlocked. *(explained fully in "Learning Objectives" above)*

**Sequential scan vs index** — Reading the entire table (the gridlocked highway) versus jumping straight to the matching rows via an index (the clear side road). *(Sequential scan explained fully in "Why This Matters" above)*

**1 million vs 100 million rows** — The example: the table was 1 million rows when statistics were gathered and 100 million later. The optimizer still believes it is small, so it picks a plan that works for small tables.

**Verify / intervene** — *Verify* means check that something is true. *Intervene* means step in and override it, which is the last step in the list.

</details>

Imagine a navigator planning a road trip. They have a map (the query plan), estimated travel times (cost estimates), and real traffic data (table statistics). If the traffic data is accurate, the navigator finds the optimal route. If the traffic data is wrong (it says the highway is empty, but it's actually gridlocked), the navigator chooses a route that takes 4 hours instead of 40 minutes.

The query optimizer is this navigator. The "traffic data" is `pg_statistic` — the histogram of value distributions for each column. When you run `ANALYZE`, you update the traffic data. When statistics are stale (the table grew from 1 million to 100 million rows but `ANALYZE` wasn't run), the navigator routes down a gridlocked highway (sequential scan on 100 million rows) when a clear side road (index on 1 million matching rows) exists.

Your job as a performance engineer is to:
1. Verify the traffic data is current (statistics are fresh)
2. Verify the map includes all the roads (indexes exist for the query)
3. Read the route the navigator chose (EXPLAIN ANALYZE)
4. Intervene when the navigator makes a provably wrong choice

---

## Visual Explanation: Query Execution Plan Tree

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Execution plan tree** — A plan drawn as an upside-down tree: the top node produces the final answer, and each node below feeds rows upward. Read it from the deepest, most-indented nodes (the first work done) up to the top.

**The code block is a *diagram*, not code to run** — The big boxed text is a pretend `EXPLAIN ANALYZE` printout with explanations added after the `←` arrows (an arrow just means "this comment explains the line"). The characters `│ ├ └` are line-drawing symbols showing which node is whose child.

**`SELECT ... FROM ... JOIN ... ON ... WHERE ... AND`** — The parts of the SQL query at the top.
- `SELECT o.id, c.name, p.title` — which columns you want back.
- `FROM orders o` — which table to start from. The `o` is a short nickname (an *alias*) so you can write `o.id` instead of `orders.id`.
- `JOIN customers c ON c.id = o.customer_id` — also bring in the customers table, matching each order to the customer whose `id` equals the order's `customer_id`. (`customer_id` in orders is a *foreign key*: a column storing another table's id.)
- `WHERE o.created_at > '2024-01-01' AND o.status = 'completed'` — keep only orders created after 1 Jan 2024 *and* with status "completed".

**Cost (`cost=1234.5..98234.1`)** — Two numbers: the *startup cost* (work before the first row can be returned) and the *total cost* (work for all rows). The units are the optimizer's made-up cost units, not seconds.

**`rows=12450`** — The *estimated* number of rows the node will output.

**`width=64`** — The estimated average size of each output row, in bytes (a *byte* is one character's worth of storage).

**`actual time=45.2..3421.8 rows=12847 loops=1`** — What really happened: the time in milliseconds to produce the first row (45.2) and all rows (3421.8), the actual row count, and how many times (*loops*) this node was run.

**Row estimate error `12847/12450 = 1.03x`** — The ratio of real to estimated rows. 1.03× means the guess was off by 3%: excellent. The `x` or `×` means "times".

**Gather** — A node that collects the results of several *parallel workers* (separate helper processes each handling part of the work at the same time) into one stream. Parallel means "several doing it at once".

**Hash Join** — Builds a *hash table* from the smaller input (a hash table is a structure that finds an item almost instantly from its key, like a coat-check where your ticket number leads straight to your coat), then *probes* it (looks up) with each row of the larger input. *Hash Cond* is the matching condition (`o.customer_id = c.id`). It is good when there is no index and both sides are large, bad when one side is tiny.

**Build side / probe side** — The *build side* is the input loaded into the hash table; the *probe side* is the input streamed past it.

**Nested loop (NL)** — Take each row from one input and, for each, look up matching rows in the other (a loop inside a loop). With an index this is excellent when the outer side has few rows.

**Seq Scan on customers** — A sequential scan (read everything) of the `customers` table.

**`work_mem`** — A PostgreSQL setting: how much memory one sorting or hashing step may use before it must spill its data onto disk (which is slow). "Fits in `work_mem`" means everything stays in fast memory.

**Index Scan using `idx_orders_created_status`** — Uses the named index to find matching rows rather than reading the whole table. `Index Cond` is the condition answered by the index itself.

**Filter / Rows Removed by Filter** — A *filter* is a condition checked on each row *after* it has been fetched. *Rows Removed by Filter: 3421* means 3,421 rows were fetched and then thrown away, which is wasted work and a hint that a better index might exist.

**Planning Time / Execution Time** — How long the optimizer spent choosing the plan (1.8 ms) versus how long running it took (3423.2 ms). *Wall-clock time* means real elapsed time as measured by a clock on the wall, not CPU time.

**Key metrics list** — The four rules at the bottom: compare estimate with actual (big gaps mean stale statistics); watch for Seq Scans on big tables (missing index); watch for large "rows removed by filter" (index not selective enough); find the node that takes most time and check whether it spilled to disk (`work_mem`).

*Note:* in this sample, the Execution Time (3423 ms) is almost equal to the Gather's own time, as it should be, because a parent's time includes its children's time.

</details>

```
Query: SELECT o.id, c.name, p.title
       FROM orders o
       JOIN customers c ON c.id = o.customer_id
       JOIN products p ON p.id = o.product_id
       WHERE o.created_at > '2024-01-01'
         AND o.status = 'completed';

EXPLAIN ANALYZE output (annotated):

Gather  (cost=1234.5..98234.1 rows=12450 width=64)
│       (actual time=45.2..3421.8 rows=12847 loops=1)
│
│  ← "Gather" = merge results from parallel workers
│  ← cost=1234.5: startup cost (before first row)
│  ← cost=..98234.1: total cost (all rows)
│  ← rows=12450: ESTIMATED rows (optimizer's guess)
│  ← actual rows=12847: ACTUAL rows returned
│  ← loops=1: this node ran 1 time
│  ← Row estimate error: 12847/12450 = 1.03x (excellent — <2x is good)
│
├── Hash Join  (cost=..75234.1 rows=12450 width=64)
│             (actual time=44.9..3185.2 rows=12847 loops=1)
│   Hash Cond: (o.customer_id = c.id)
│
│   ← Hash Join: build hash table from smaller relation,
│     probe with larger. Good when: no index on join key,
│     both sides large. Bad when: one side very small (use NL)
│
├── Seq Scan on customers  (cost=0..4521.0 rows=98234 width=20)
│                          (actual time=0.1..89.3 rows=98234 loops=1)
│   ← Full table scan: 98,234 rows scanned to build hash table
│   ← This is the BUILD SIDE of the hash join (read once)
│   ← Acceptable if customers fits in work_mem
│
└── Hash Join  (cost=..65234.1 rows=12450 width=44)
              (actual time=44.8..2876.4 rows=12847 loops=1)
    Hash Cond: (o.product_id = p.id)
    │
    ├── Seq Scan on products  (cost=0..3521.0 rows=75432 width=20)
    │                         (actual time=0.1..71.2 rows=75432 loops=1)
    │   ← Build hash table for products
    │
    └── Index Scan using idx_orders_created_status  ← GOOD: using index!
              on orders  (cost=0.43..34521.8 rows=12450 width=24)
              (actual time=0.3..1823.4 rows=12847 loops=1)
        Index Cond: (created_at > '2024-01-01')
        Filter: (status = 'completed')        ← Applied AFTER index scan
        Rows Removed by Filter: 3421         ← 3421 rows scanned, not in result

Planning Time: 1.8 ms     ← Time to generate this plan
Execution Time: 3423.2 ms ← Total wall-clock time

Key metrics to check:
  1. rows estimate vs actual: large divergence = stale statistics
  2. "Seq Scan" on large tables = missing index
  3. "Filter" rows removed = index not selective enough (need different index)
  4. Execution time dominance: which node takes the most time?
     Here: Hash Joins dominate. Worth examining work_mem for spill to disk.
```

---

## Core Concepts

### 1. The Cost-Based Optimizer: How It Makes Decisions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**PostgreSQL's planner / cost-based optimizer (CBO)** — The component that generates *candidate plans* (several different ways to answer the query), gives each a cost, and chooses the cheapest. *(explained fully in "Mental Model" above)*

**Cost model** — The formula that turns "this plan reads 1,000 pages and processes 50,000 rows" into one number. It has *parameters* (adjustable settings) for the price of each kind of work.

**Disk page read** — Fetching one 8 KB page from disk. Reading pages is usually the biggest cost in a database query.

**CPU cycles** — The tiny steps the processor performs. Processing rows costs some CPU time too.

**Network transfers** — Sending data between machines. Counted in the cost model when data moves between servers.

**Calibrated** — Adjusted so the numbers match real hardware. If the model believes a disk read is more expensive than it really is, plans will be wrong.

</details>

PostgreSQL's planner is a cost-based optimizer (CBO). It generates candidate plans and assigns each a cost using a cost model calibrated to disk page reads, CPU cycles, and network transfers. It selects the plan with the lowest estimated total cost.

#### Cost Model Parameters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`SHOW`** — A PostgreSQL command that prints the current value of a setting. `SHOW seq_page_cost;` prints the value of `seq_page_cost`. The `;` ends a SQL statement.

**SQL comment `--`** — Everything after two dashes on a line is a note for humans and is ignored by the database.

**Sequential page read vs random page read** — A *sequential* read fetches pages that sit next to each other on the disk, one after another; a *random* read jumps to scattered locations. On a spinning hard drive random reads are much slower, because the drive head must physically move. 
- *Analogy:* reading a book straight through versus flipping to a different random page every time.

**`seq_page_cost` (default 1.0)** — The optimizer's price for reading one page as part of a sequential scan. It is the baseline: 1.0 unit.

**`random_page_cost` (default 4.0)** — The price for a random page read: four times the baseline, because random access is assumed to be slower. This is what makes the optimizer reluctant to use indexes, since an index lookup jumps around.

**Tuple** — PostgreSQL's word for one row (one version of a row). **`cpu_tuple_cost` (0.01)** is the price for the CPU to handle one row; **`cpu_index_tuple_cost` (0.005)** the price for handling one entry in an index; **`cpu_operator_cost` (0.0025)** the price for evaluating one operator such as `>` or `=` on a value.

**HDD / SSD / NVMe** — Three kinds of disk. An *HDD* (hard disk drive) has spinning platters and a moving read head: random reads are slow. An *SSD* (solid-state drive) has no moving parts, so random and sequential reads cost almost the same. *NVMe* is an especially fast kind of SSD that connects directly to the computer.

**`ALTER SYSTEM SET random_page_cost = 1.1;`** — Changes a server-wide setting. `ALTER SYSTEM` saves the new value in a configuration file; it does not take effect until the next step.

**`SELECT pg_reload_conf();`** — Asks the running server to re-read its configuration files, so the new setting takes effect without a restart. (`SELECT` here just calls a function; `pg_reload_conf()` is a built-in function, a named piece of code you can invoke.)

**Optimizer "bias"** — A built-in lean in one direction. With `random_page_cost = 4.0` the optimizer leans *against* index scans, even on a fast SSD where that is wrong.

**`≈`, `x`, `×` symbols** — `≈` means "approximately equal"; `40x` and `1.05x` mean "forty times" and "1.05 times".

**10M rows / 100 rows** — 10 million versus 100. The scenario: the optimizer wrongly reads 10 million rows sequentially when an index could fetch just 100.

*Note:* the comment says a random seek on a hard drive is "40x slower" than sequential, yet the default setting is only 4.0. The default is deliberately much smaller than the raw hardware ratio, because in practice many reads are served from memory. The advice to set 1.1 on SSD is a widely used rule of thumb, but measure your own workload.

</details>

```sql
-- View current cost model settings
SHOW seq_page_cost;        -- Cost to read a sequential disk page (default: 1.0)
SHOW random_page_cost;     -- Cost to read a random disk page (default: 4.0)
SHOW cpu_tuple_cost;       -- Cost to process one tuple (default: 0.01)
SHOW cpu_index_tuple_cost; -- Cost of index tuple (default: 0.005)
SHOW cpu_operator_cost;    -- Cost of operator evaluation (default: 0.0025)

-- Tuning for SSD storage (random reads much cheaper on SSD):
ALTER SYSTEM SET random_page_cost = 1.1;  -- SSD: random ≈ sequential
ALTER SYSTEM SET seq_page_cost = 1.0;
SELECT pg_reload_conf();

-- Why this matters:
-- Default random_page_cost=4.0 biases optimizer AGAINST index scans.
-- On HDD, this is correct (random seek is 40x slower than sequential).
-- On NVMe SSD, random reads are ~1.05x sequential.
-- With random_page_cost=4.0 on NVMe, optimizer AVOIDS index scans unnecessarily.
-- Result: sequential scans of 10M rows instead of index scan of 100 rows.
-- ALWAYS SET random_page_cost=1.1 ON SSD STORAGE.
```

#### Row Count Estimation and Statistics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Row count estimation** — Guessing, before running, how many rows each step will output. Everything else (which join method, whether to use an index) depends on this guess.

**`pg_stats` (view)** — A readable window onto the raw `pg_statistic` data. A *view* is a saved query that behaves like a read-only table.

**`SELECT ... FROM ... WHERE ...`** — Choose columns, from a table, matching a condition. `WHERE tablename = 'orders'` keeps only the rows describing the `orders` table.

**`attname`** — "Attribute name": the column's name.

**`n_distinct`** — The estimated number of *distinct* (different) values in the column. A positive number is a count. A negative number is a fraction of the row count: -1 means every row has a different value (like an ID); -0.003 means distinct values are 0.3% of rows. With 10,000,000 rows, -0.003 × 10,000,000 = 30,000 distinct values, which suits a column like `status`... *(see the Note below)*

**`correlation`** — How well the order of values in the column matches the order of rows on disk: 1.0 means perfectly sorted, 0 means random. High correlation makes range scans cheap because needed rows are close together.

**`null_frac`** — The fraction of rows where the value is `NULL`. *NULL* means "no value / unknown" (an empty cell, not zero).

**`avg_width`** — Average size of the column's values in bytes.

**`histogram_bounds`** — An array (ordered list written as `{a, b, c}`) of boundary values that cut the data into buckets *holding equal numbers of rows*. If bucket edges are 1, 10, 50, 1000, then a third of rows lie between 1 and 10, a third between 10 and 50, and so on. The optimizer reads it to estimate how many rows satisfy `created_at > '2024-01-01'`.

**`most_common_vals` / `most_common_freqs`** — The most frequent values in the column and how frequent each is (as fractions of all rows). In the example, `completed` is 0.42 = 42%, `pending` 38%, `cancelled` 15%, `refunded` 5% (they sum to 100%). So for `status = 'completed'` the optimizer estimates 42% of rows. `::text` converts the array to text for display (a *cast*).

**`AS`** — Gives a column or table a nickname. **`--` comments** explain each line.

**Selectivity** — The fraction of rows a condition matches. `status = 'completed'` with 42% has low selectivity (matches a lot); one matching 0.01% has high selectivity (matches very few). Statistics exist to estimate selectivity.

*Note:* the sentence that `n_distinct = -0.003` "means" 30,000 distinct values for the `status` column is just a sample calculation. A real `status` column would have only a handful of distinct values, i.e. a small positive `n_distinct` such as 4.

</details>

The optimizer's row count estimates come from `pg_statistic`, updated by `ANALYZE`:

```sql
-- View what statistics exist for a table
SELECT attname, 
       n_distinct,        -- Estimated distinct values (-1 = all unique)
       correlation,       -- Physical order correlation (1.0 = perfect, 0 = random)
       null_frac,         -- Fraction of NULLs
       avg_width          -- Average column width in bytes
FROM pg_stats
WHERE tablename = 'orders';

-- n_distinct = -0.003 means: "fraction of rows that are distinct"
-- E.g., -0.003 × 10,000,000 rows = 30,000 distinct values (status column)

-- More detailed: histogram of value distribution
SELECT histogram_bounds  -- Array of boundary values dividing data into equal-size buckets
FROM pg_stats
WHERE tablename = 'orders' AND attname = 'created_at';

-- most_common_vals and most_common_freqs: top-N most frequent values
SELECT most_common_vals::text, most_common_freqs
FROM pg_stats  
WHERE tablename = 'orders' AND attname = 'status';
-- most_common_vals: {completed,pending,cancelled,refunded}
-- most_common_freqs: {0.42, 0.38, 0.15, 0.05}
-- status='completed': estimated 42% of rows → good estimate
```

#### Stale Statistics: The Root of Most Plan Disasters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Timeline notation `T=0:00`** — Times written as hours:minutes after the scenario starts; the story is told in order.

**Batch import** — Loading a very large amount of data in one go, such as 50 million rows at once.

**OOM (Out Of Memory)** — A program asking for more memory than the machine can give; the operating system may kill it. In practice, PostgreSQL hash joins usually *spill* excess data to disk instead (slow, but they continue), which is the "disk spill → 3 min" part of the story.

**Spill to disk** — When a step needs more memory than allowed, it writes the overflow to disk temporarily. Disk is far slower than memory.

**`ANALYZE orders;`** — Refreshes the statistics for the `orders` table (see "Intuition: The Navigator Analogy" above). It reads a random *sample* of rows, so it is fast even on huge tables, and it does not block normal reads and writes.

**Parallel sequential scan** — A sequential scan split among several parallel workers, each reading part of the table.

**Autovacuum** — The background maintenance job. It runs `ANALYZE` on a table automatically when enough rows have changed. *(explained fully in "Prerequisites" above)*

**`autovacuum_analyze_scale_factor = 0.1`** — The "enough rows changed" fraction: 0.1 = 10%. Roughly, autovacuum re-analyzes a table when more than 10% of its rows have been changed. For a 51-million-row table that means ~5.1 million changed rows must accumulate first. (PostgreSQL also adds a small fixed `autovacuum_analyze_threshold` on top.)

**`ALTER TABLE orders SET (autovacuum_analyze_scale_factor = 0.01);`** — Changes the setting for just this one table, to 1%, so statistics refresh far more often.

**Table lock** — A "do not disturb" sign that stops other users from using the table while one operation runs. `ANALYZE` takes only a very light lock that does not stop reading or writing.

**Estimate vs actual (420,000 vs 50,420,000)** — The optimizer thought 420 thousand rows matched but 50 million actually did, a 120× underestimate, so it chose the wrong join method.

*Note:* running `ANALYZE` is "instant" only relatively: on huge tables it can take seconds, since it samples rows (but it does not scale with table size).

</details>

```
Scenario:
  T=0:00  orders table has 1,000,000 rows. ANALYZE run. Statistics accurate.
           status='completed': 420,000 rows (42%)
           
  T=2:00  Batch import: 50,000,000 new orders (all 'completed') added.
           Table now: 51,000,000 rows.
           
  T=2:01  Application queries: SELECT ... WHERE status='completed' AND ...
           Optimizer checks statistics:
             status='completed': estimated 420,000 rows (from old stats!)
             Actual rows: 50,420,000
           
           Plan chosen: Hash Join (good for 420K rows on one side)
           Actual execution: Hash Join with 50M rows → OOM → disk spill → 3 min

  T=2:01  ANALYZE orders; (fixes it)
           New estimate: 50,420,000 rows for status='completed'
           Optimizer now chooses: parallel sequential scan or partition scan
           Execution: 8 seconds (still slow, but not OOM)

Statistics update triggers:
  Autovacuum: runs ANALYZE when >10% of rows change (autovacuum_analyze_scale_factor=0.1)
  For 51M-row table: threshold = 5.1M changed rows → autovacuum hasn't fired yet
  
  Manual: ANALYZE orders;  (instant for statistics; no table lock)
  Or: ALTER TABLE orders SET (autovacuum_analyze_scale_factor = 0.01);
```

#### Increasing Statistics Target

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`statistics_target`** — A per-column setting that controls how detailed the statistics are: roughly, the maximum number of histogram buckets and most-common-value entries kept. Default is 100. A higher number gives a more detailed picture of the data but makes `ANALYZE` take longer and uses a little more space.

**Skewed data** — Data where a few values are far more common than the rest. *Analogy:* in a school, most students have ordinary names, but one name might belong to 200 students.

**Power users** — A small group of users who generate a huge share of the activity, such as one user with millions of orders while typical users have five.

**`ALTER TABLE orders ALTER COLUMN user_id SET STATISTICS 500;`** — Raises the detail level for the single column `user_id` in `orders` to 500. The next `ANALYZE` uses it.

**`ALTER SYSTEM SET default_statistics_target = 200;`** — Changes the default for every column that has no explicit setting. `ANALYZE;` with no table name refreshes every table in the database.

*Note:* the comment says the global change applies to "new" columns; in fact it applies to every column without its own setting the next time it is analyzed (after the configuration reload).

</details>

The default `statistics_target = 100` collects 100 histogram buckets per column. For highly skewed columns (user_id with some power users having millions of orders), 100 buckets is insufficient:

```sql
-- Increase statistics target for skewed columns
ALTER TABLE orders ALTER COLUMN user_id SET STATISTICS 500;
-- Now collects 500 histogram buckets → better estimates for user_id range queries

-- Re-run analyze to collect new statistics
ANALYZE orders;

-- Global increase for all new columns:
ALTER SYSTEM SET default_statistics_target = 200;
SELECT pg_reload_conf();
ANALYZE;  -- Update all tables
```

---

### 2. Index Design: Right Type for the Right Query

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Index** — A separate, sorted lookup structure kept next to a table so the database can find rows by a column's value without reading the whole table. *Analogy:* the index at the back of a textbook. *(see "Prerequisites" above)*

**Lever** — Something you can push on to get a large effect. "The most impactful single lever" means indexes change performance more than any other single thing you can adjust.

**Write throughput** — How many inserts/updates/deletes the database can complete per second. Each index you add makes every write do extra work, so more indexes lower throughput.

**Full table scan** — Reading every row of the table, another name for a sequential scan. It happens when no suitable index exists.

**Misused** — Used wrongly: too many indexes, the wrong columns, or the wrong type.

</details>

Indexes are the most impactful single lever for query performance — and the most commonly misused. Creating the wrong index wastes write throughput and disk space. Missing the right index causes full table scans.

#### B-Tree Index: Default, Range Queries, Sort

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`CREATE INDEX idx_orders_created_at ON orders (created_at);`** — Builds a new index named `idx_orders_created_at` on the `created_at` column of `orders`. The name is only for humans; `idx_` is a naming habit.

**B-tree** — The default index type: values kept sorted in a tree of pages (explained fully in "Prerequisites" above). Because everything is sorted it can answer equality (`=`) and also *ranges* (`>`, `<`, `BETWEEN`) and can hand back rows already in order.

**Comparison operators `=`, `<`, `<=`, `>`, `>=`** — Equal; less than; less than or equal; greater than; greater than or equal.

**`BETWEEN a AND b`** — True when a value lies from `a` to `b`, inclusive of both ends.

**`LIKE 'prefix%'`** — A text pattern match. `%` means "any characters". `LIKE 'abc%'` means "starts with abc" (a *prefix* match); a B-tree can use that because all values starting with "abc" sit together in sorted order. `LIKE '%abc'` ("ends with" or "contains") cannot, because matches are scattered.

**Index range scan** — Using the index to jump to the start of the range and then reading entries in order until the range ends.

**`ORDER BY created_at DESC LIMIT 100`** — `ORDER BY` sorts the result; `DESC` means descending (newest first); `LIMIT 100` returns only the first 100 rows. With a B-tree on `created_at`, the database can read the index from the end backwards ("index scan backward") and stop after 100 rows, with no separate sorting step.

**✓ / ✗** — A tick and a cross marking "this query can use the index" versus "cannot".

**Root, internal nodes, leaf nodes** — The three levels of a B-tree. The *root* is the single top page. *Internal nodes* are the middle pages that only point onward ("keys under 500 go left"). *Leaf nodes* are the bottom pages that hold the actual keys and a *page pointer* (an address saying which table page holds the row).

**Doubly-linked list** — The leaf pages point to both their left and right neighbours, so you can walk through them in either direction, which is what makes range scans fast.

**Height ≈ log_b(n)** — The number of levels is the logarithm, base `b`, of the number of entries `n`. A *logarithm* answers "how many times must I multiply `b` by itself to reach `n`?" With `b` in the hundreds, even 100 million entries need only 4 to 5 levels, so a lookup reads only 4 to 5 pages. *Fill factor* is how full each page is packed, and it influences `b` (the *branching factor*: how many children each node points to).

*Note:* the comment `LIKE '2024%'` is labelled "non-prefix fails", yet `'2024%'` *is* a prefix pattern, and `created_at` is a timestamp, not text (you'd have to cast it to text, which prevents index use). Also, for text columns in many database locale settings a B-tree only supports prefix `LIKE` if it was created with a special operator class (`text_pattern_ops`). Treat that line as a loose illustration.

</details>

```sql
-- B-Tree: default, supports =, <, <=, >, >=, BETWEEN, LIKE 'prefix%'
CREATE INDEX idx_orders_created_at ON orders (created_at);

-- Query benefits:
SELECT * FROM orders WHERE created_at > '2024-01-01';          -- ✓ index range scan
SELECT * FROM orders WHERE created_at BETWEEN '2024-01' AND '2024-02'; -- ✓ range
SELECT * FROM orders ORDER BY created_at DESC LIMIT 100;       -- ✓ index scan backward
SELECT * FROM orders WHERE created_at LIKE '2024%';            -- ✗ LIKE non-prefix fails

-- B-Tree structure:
-- Root → Internal nodes (sorted keys) → Leaf nodes (key, page pointer)
-- Each leaf: doubly-linked list (supports range scans efficiently)
-- Height ≈ log_b(n) where b=fill_factor-based branching
-- For 100M rows: height ≈ 4-5 levels = 4-5 page reads per lookup
```

#### Composite Index: Column Order Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Composite (multi-column) index** — One index built on two or more columns, sorted by the first, then by the second within equal first values, and so on.
- *Analogy:* a phone book sorted by last name, then first name. Great for "Smith, John"; useless for finding everyone named John.

**Column order** — The sequence of columns in the index definition. `(status, created_at)` and `(created_at, status)` are *different* indexes with different strengths.

**Equality filter vs range filter** — An *equality* condition picks one exact value (`status = 'completed'`); a *range* condition picks values between limits (`created_at > '2024-01-01'`).

**Selective column** — One that narrows the rows a lot. See selectivity (explained fully in "Row Count Estimation and Statistics" above).

**Why equality-first** — Within an index sorted by `(status, created_at)`, all rows with `status = 'completed'` sit together and, inside that group, are sorted by date, so "completed and after January" is one tidy contiguous slice. The reverse (range column first) forces the database to scan a wide slice and test the second column entry by entry.

**`EXPLAIN ANALYZE SELECT ...`** — See "Learning Objectives" above. **`Index Cond`** lists the conditions the index itself resolved. **`Rows Removed by Filter: 0`** means no fetched row had to be thrown away.

**`%`, `~`, `M` (millions)** — `~21M rows` is "about 21 million rows"; `42%` is 42 percent.

*Note:* the comments are mixed on this point. They say index A "scans ~21M rows" and index B is "better!", yet the rule that follows (and the correct result) is that `(status, created_at)` is best for this query: with equality first and range second, the database reads only the slice that satisfies both conditions. The 21M figure describes only the status-matching rows and not what the database actually reads. Another reason to build `(status, created_at)`: it also serves queries that filter on `status` alone.

</details>

```sql
-- Query: WHERE status = 'completed' AND created_at > '2024-01-01'
-- Two possible indexes:

-- Index A: (status, created_at)
CREATE INDEX idx_orders_status_created ON orders (status, created_at);

-- Index B: (created_at, status)
CREATE INDEX idx_orders_created_status ON orders (created_at, status);

-- Difference:
-- Index A: First narrows by status (42% of rows), then scans created_at range
--          → Scans ~21M rows if 42% are 'completed' → moderate
--          Equally useful for: WHERE status = 'X' (no date filter)

-- Index B: First narrows by created_at range, then checks status
--          → If created_at > '2024-01-01' matches 5% of rows → scans 2.5M rows
--          → Then filters status='completed' in those 2.5M → better!
--          But NOT useful for: WHERE status = 'X' (must scan entire index)

-- Rule: Put the most SELECTIVE column first IF it's always in the query.
--       Put EQUALITY filters before RANGE filters.
--       created_at is range (>), status is equality (=).
--       Optimal: (status, created_at) — equality first, then range.

-- EXPLAIN ANALYZE to verify:
EXPLAIN ANALYZE SELECT id, customer_id, total
FROM orders
WHERE status = 'completed' AND created_at > '2024-01-01';

-- With (status, created_at):
-- Index Scan using idx_orders_status_created on orders
-- Index Cond: ((status = 'completed') AND (created_at > '2024-01-01'))
-- Rows Removed by Filter: 0  ← Both conditions in index, no filter needed!
```

#### Partial Index: Index Only the Rows You Query

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Partial index** — An index that includes only the rows satisfying a condition you write after `WHERE` when creating it. Smaller, cheaper to keep up to date, and faster to search.
- *Analogy:* a phone book listing only the people in your own street instead of the whole country.

**`CREATE INDEX ... ON orders (created_at) WHERE status = 'pending';`** — Indexes the `created_at` column but only for rows whose status is "pending".

**Write amplification** — Every write to a table must also update each index. Because a partial index contains only some rows, most writes need not touch it at all. *(defined in "Learning Objectives" above)*

**`NOW()`** — A function returning the current date and time. **`INTERVAL '1 day'`** — A span of time. `NOW() - INTERVAL '1 day'` is "exactly one day ago".

**Condition must match** — The planner uses the partial index only if it can prove the query's condition guarantees the index's condition. Here the query repeats `status = 'pending'`. Without it, the query might need non-pending rows, which the index simply does not contain.

**Percent arithmetic** — If pending is 5% of rows, the index holds 5% as many entries, so it is about 95% smaller.

*Note:* the chapter says the clauses must "match exactly". PostgreSQL actually needs the query's condition to *imply* the index's condition (so `status = 'pending'` matches; a looser one does not). Writing them identically is the safe habit.

</details>

```sql
-- Problem: You only ever query orders WHERE status = 'pending'.
--          'pending' = 5% of rows. Standard index includes 100% of rows.
--          Wasted space, wasted maintenance overhead.

-- Solution: Partial index includes only rows matching the WHERE clause
CREATE INDEX idx_orders_pending_created 
ON orders (created_at)
WHERE status = 'pending';

-- Size: 5% of full index = 95% smaller
-- Maintenance: only updated when status='pending' rows change
-- Write amplification: massively reduced

-- Query that uses the partial index:
SELECT * FROM orders WHERE status = 'pending' AND created_at > NOW() - INTERVAL '1 day';
-- Optimizer: sees idx_orders_pending_created.
-- Index Cond: (created_at > ...) WHERE status='pending'  ← uses partial index
-- The partial index's WHERE clause must MATCH the query's WHERE clause exactly.

-- CRITICAL: partial index is ONLY used when query includes the same filter.
-- This query WON'T use the partial index:
SELECT * FROM orders WHERE created_at > NOW() - INTERVAL '1 day';
-- (no status='pending' filter → can't use partial index — could include non-pending rows)
```

#### Expression Index: Index on a Function Result

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Expression index** — An index built on the *result of a calculation* on a column (such as lower-casing text) instead of on the raw column value.

**Function** — A named piece of built-in code that takes input and returns output: `LOWER('ABC')` returns `'abc'`.

**`LOWER(email) = LOWER($1)`** — Compare e-mail addresses ignoring capital letters. `$1` is a *parameter placeholder*: a slot the application fills in with a real value when it runs the query (the first parameter). Using placeholders is both faster and safer than gluing values into text.

**Why a normal index is useless here** — The normal index is sorted by the raw text (`Bob@x.com`), not by the lower-cased text, so the database can't use it to find `bob@x.com`; it must lower-case every row first, which means scanning the whole table.

**`CREATE INDEX idx_users_email_lower ON users (LOWER(email));`** — Stores the lower-cased e-mails in sorted order, so the query's `LOWER(email) = ...` can use it. The expression in the query must match the one in the index.

**`to_tsvector('english', name)`** — Converts text into a searchable list of normalised words (a *tsvector*) for *full-text search* (finding documents that contain given words, like a small search engine). `'english'` picks the language rules for dropping filler words and trimming word endings.

**`EXTRACT(YEAR FROM created_at)`** — Pulls just the year out of a date/time.

**`SPLIT_PART(email, '@', 2)`** — Cuts the text at each `@` and returns part number 2, i.e. the domain (`gmail.com`) from `ann@gmail.com`.

**Double parentheses `((...))`** — PostgreSQL requires an extra pair of brackets around an expression that isn't a plain function call, for readability of the grammar.

**Case-insensitive** — Treats `A` and `a` as the same.

*Note:* `EXTRACT(YEAR FROM created_at)` cannot be indexed if the column is `TIMESTAMPTZ` (time with time zone), because the result depends on the session's time zone and PostgreSQL only indexes functions whose result never changes ("immutable"). Use a plain `TIMESTAMP` column, or convert to a fixed zone first (`created_at AT TIME ZONE 'UTC'`).

</details>

```sql
-- Problem: Application stores emails as mixed case. 
--          Queries filter on LOWER(email) for case-insensitive lookup.
SELECT * FROM users WHERE LOWER(email) = LOWER($1);

-- Standard index on email is USELESS for this query.
-- Each row's email must be lowered at query time → sequential scan.

-- Solution: Expression index stores the LOWER(email) result
CREATE INDEX idx_users_email_lower ON users (LOWER(email));

-- Now the optimizer can use the index:
-- Index Cond: (lower(email) = lower($1))  ← matched!

-- Other useful expression indexes:
CREATE INDEX idx_products_name_search ON products (to_tsvector('english', name));
-- Enables fast full-text search on the product name

CREATE INDEX idx_orders_year ON orders (EXTRACT(YEAR FROM created_at));
-- Enables fast year-based grouping: WHERE EXTRACT(YEAR FROM created_at) = 2024

CREATE INDEX idx_users_email_domain ON users ((SPLIT_PART(email, '@', 2)));
-- Enables fast domain filtering: WHERE SPLIT_PART(email, '@', 2) = 'gmail.com'
```

#### Covering Index: Eliminate Heap Access

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Heap / heap access / heap fetch** — The table's main storage (see "Prerequisites" above). When an index finds a matching entry, it only holds the indexed columns, so for any *other* column the database must go to the table page, a *heap fetch*.

**Random I/O** — Reading from scattered places on disk (see "Cost Model Parameters" above). *I/O* means "input/output": reading or writing disk.

**Covering index** — An index that contains *every column the query needs*, so the answer comes straight from the index and the table is never touched.
- *Analogy:* a restaurant menu that also prints the price and calories, so you need not ask the kitchen.

**`INCLUDE (id, status, total)`** — Adds extra columns to the index's leaf pages without making them part of the sorting key. They ride along only to be read.

**Index Only Scan** — A plan node that answers from the index alone. **`Heap Fetches: 0`** says that no table visits were needed (the ideal).

**`ORDER BY created_at DESC LIMIT 50`** — Newest first, top 50 rows (see the B-tree block above). The index key `(customer_id, created_at DESC)` is already stored in that order.

**`customer_id = $1 AND created_at > NOW() - INTERVAL '30 days'`** — Rows of one customer from the last 30 days (`$1` is the placeholder; see the Expression Index block above).

**`50 rows × 8 ms ≈ 400 ms`** — The cost estimate: 50 random reads, about 8 ms each on an old spinning disk (a ms is a thousandth of a second).

**Key vs INCLUDE** — Key columns are sorted and searchable; INCLUDE columns are only payload. Putting wide columns in the key would bloat the index (make it larger than necessary).

</details>

```sql
-- Problem: Query needs columns both in WHERE and SELECT.
-- Index on WHERE column alone → Index scan + heap fetch for each row.
-- Heap fetch = random I/O → expensive for large result sets.

-- Query: frequently run, latency-critical
SELECT id, status, total
FROM orders
WHERE customer_id = $1 AND created_at > NOW() - INTERVAL '30 days'
ORDER BY created_at DESC
LIMIT 50;

-- Standard index on (customer_id, created_at):
-- Index Scan → finds matching rows → FETCHES HEAP PAGE for each row to get total
-- 50 rows × random heap fetch ≈ 50 × 8ms = 400ms (on HDD)

-- Covering index: INCLUDE extra columns that the query needs
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id, created_at DESC)
INCLUDE (id, status, total);  -- Extra columns stored in leaf nodes

-- Now: Index Only Scan → reads id, status, total from index leaf → NO heap fetch
-- Verify in EXPLAIN: "Index Only Scan" (not "Index Scan")
-- Heap Fetches: 0  ← ideal

-- INCLUDE vs adding to key: INCLUDE columns not part of sort key
-- They're stored in leaf pages but NOT used for ordering/searching
-- This avoids index bloat from including wide columns in the key
```

#### Index Bloat and Maintenance Overhead

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Index bloat** — An index (or table) taking up much more space than the live data needs, because of dead entries left behind by updates and deletes that cleanup has not yet reclaimed.

**`INSERT` / `UPDATE` / `DELETE`** — The three SQL commands that change data: add a new row, change an existing row, remove a row.

**Write amplification** — One logical change turning into many physical writes. Every index on the table must record the change. *(defined in "Learning Objectives" above)*

**Heap write** — Writing the row itself into the table's storage. With 10 indexes, an `INSERT` makes 1 heap write + 10 index writes = 11 writes.

**Why an UPDATE costs more** — Because of MVCC (see "Prerequisites" above) an update writes a *new* row version and leaves the old one, so there are 2 heap writes plus updates to indexes. The chapter's total of 22 is a simplified worst case.

**WAL (Write-Ahead Log)** — A running diary on disk of every change, written *before* the change is applied to the main files. After a crash, the database replays the diary to recover. Each index change adds to the WAL.

**Benchmark** — A measured test that compares performance under controlled conditions. **`10,000 INSERT/s`** means ten thousand inserts per second.

**p99 (99th percentile)** — "99% of requests were faster than this". If p99 is 45 ms, only 1 in 100 requests took longer. It reveals slow outliers that an average hides.

**`100K writes/s`** — a hundred thousand writes per second.

**ORM anti-pattern** — An *anti-pattern* is a common habit that looks sensible but causes trouble. ORMs (see "Why This Matters" above) often create an index per column automatically, so a table may end up with 20 indexes.

**`pg_stat_user_indexes`** — A PostgreSQL view with usage counts for each index: **`idx_scan`** (how many times the index was used), **`idx_tup_read`** (entries read from it) and **`idx_tup_fetch`** (table rows fetched thanks to it). **`indexrelname`** is the index's name; **`indexrelid`** its internal id.

**`pg_relation_size(...)` / `pg_size_pretty(...)`** — Functions returning an object's size in bytes and formatting bytes as readable text like "25 GB".

**`WHERE idx_scan = 0 ... ORDER BY ... DESC`** — Lists indexes never used since statistics were last reset, largest first, so you can see which dead weight costs the most.

**`DROP INDEX CONCURRENTLY`** — Deletes an index without blocking other queries on the table for the duration. Verify the index is unused for a week or more first, since low-traffic periods can hide uses.

*Note:* the comment "releases lock-free" is loose; `DROP INDEX CONCURRENTLY` still takes brief locks, but it avoids blocking ordinary reads and writes during the operation. Also, many UPDATEs that do not touch an indexed column skip the index updates (PostgreSQL's "HOT" updates), so real write amplification can be lower than the worst-case numbers shown.

</details>

Every index must be updated on every INSERT, UPDATE (if indexed columns change), or DELETE. The cost is **write amplification**:

```
Table with 10 indexes:
  INSERT 1 row: 1 heap write + 10 index entry inserts = 11 writes
  UPDATE 1 row (indexed columns): 2 heap writes (old/new tuple) + 10 × 2 index updates = 22 writes
  DELETE 1 row: 1 heap mark + 10 index entry deletes = 11 writes
  
  Actual WAL generated per INSERT: proportional to number of indexes
  
  Benchmark at 10,000 INSERT/s:
    0 indexes:  100K writes/s WAL, ~12ms p99
    5 indexes:  200K writes/s WAL, ~25ms p99  (2x write overhead)
    10 indexes: 350K writes/s WAL, ~45ms p99  (3.5x write overhead)
    20 indexes: 600K writes/s WAL, ~90ms p99  (7.5x write overhead) ← common ORM anti-pattern

Finding unused indexes:
SELECT indexrelname, idx_scan, idx_tup_read, idx_tup_fetch,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0  -- Zero scans since last statistics reset
ORDER BY pg_relation_size(indexrelid) DESC;

-- Drop unused indexes (verify they've been zero-scan for > 1 week of production traffic):
DROP INDEX CONCURRENTLY idx_orders_unused_column;
-- CONCURRENTLY: builds index without locking the table (for drops: releases lock-free)
```

---

### 3. Reading EXPLAIN ANALYZE: A Systematic Approach

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Systematic** — Following a fixed, repeatable procedure rather than random poking.

**`EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)`** — The command with options in brackets. `ANALYZE` actually runs the query; `BUFFERS` adds counts of memory pages hit versus read from disk; `FORMAT TEXT` prints plain readable text (other formats such as JSON exist).

**`SELECT o.id, c.name, SUM(oi.price * oi.quantity) AS total`** — Pick columns, plus a calculated one: for every item multiply price by quantity, then `SUM` adds them up. `SUM` is an *aggregate function* (it collapses many rows into one number); others are `COUNT`, `AVG`, `MAX`. `AS total` names the result.

**Join of three tables** — `orders o JOIN customers c ON ... JOIN order_items oi ON ...` links each order to its customer and to its line items using matching ids.

**`WHERE ... BETWEEN '2024-01-01' AND '2024-12-31' AND c.country = 'US'`** — Only 2024 orders and only US customers.

**`GROUP BY o.id, c.name`** — Collapse rows into one per distinct (order, customer name) combination, so `SUM` totals each order.

**`ORDER BY total DESC LIMIT 100`** — Sort by the total, biggest first, keep 100.

</details>

```sql
-- Always use EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) for full information
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT o.id, c.name, SUM(oi.price * oi.quantity) as total
FROM orders o
JOIN customers c ON c.id = o.customer_id
JOIN order_items oi ON oi.order_id = o.id
WHERE o.created_at BETWEEN '2024-01-01' AND '2024-12-31'
  AND c.country = 'US'
GROUP BY o.id, c.name
ORDER BY total DESC
LIMIT 100;
```

#### Systematic Reading Checklist

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-time vs total time** — A node's reported time includes all the nodes beneath it. Its *self-time* is what it spent itself: parent time minus the sum of child times. You need self-time to see which node is truly expensive. 
- *Example:* a parent reports 100 ms, its two children 40 and 50 ms, so its own work took 10 ms.

*Note:* in real output, `actual time` is an average *per loop*; for a node with `loops=N`, multiply by N to get its true total time.

**Estimated vs actual rows** — *(explained fully in "Learning Objectives" above)*. The rule of thumb: being off by 2 to 3 times is normal; 1000 times means stale statistics, so run `ANALYZE`.

**Nested loop catastrophe** — If the optimizer thinks 1 row will match, it picks a nested loop (good for 1 row). If 1,000,000 rows really match, the loop body runs a million times. Joins are explained in "Why This Matters" above.

**Seq Scan exception** — A sequential scan is correct if the query needs more than about 10 to 20% of the table, because reading everything in order is cheaper than jumping around for that many rows.

**`Batches: N (Memory Usage: Xkb)`** — Appears on hash and aggregate nodes. `Batches: 1` means all in memory; more than 1 means the work was split into batches and *spilled to disk* because `work_mem` was too small. `kB` is kilobytes.

**`SET work_mem = '256MB';`** — Raises the memory allowed per sort/hash step for the current connection only. "MB" is megabytes (a million characters, roughly). It can also go in `postgresql.conf`, the server's main configuration file, to apply globally.

**`loops=N`** — How many times this node was run. In a *nested loop*, the inner side runs once per outer row, so outer 100,000 rows means inner `loops=100000`; at 1 ms each that is 100 seconds. The remedy is an index on the join key (the column used to match the two tables).

**`Buffers: shared hit=X read=Y`** — `hit`: pages found in PostgreSQL's memory cache (the *buffer pool*, see "Prerequisites" above), fast. `read`: pages fetched from disk, slow. `shared` just means the cache shared by all connections.

**`shared_buffers`** — The setting for the size of that shared memory cache. If a hot table keeps causing reads, the cache may be too small.

**µs (microsecond)** — One millionth of a second. The comment claims about 0.1 µs per hit and 100 µs per read: these are order-of-magnitude figures to convey "memory is about a thousand times faster than disk".

**Planning time** — The time the optimizer spent choosing the plan. For queries with many joins, there are many alternatives and planning can be slow.

**`pg_hint_plan` / partitioning** — Two remedies explained later in this chapter (a hint tool that locks a plan; splitting big tables into pieces).

</details>

```
Step 1: Find the most expensive node
  Sort nodes by "actual time": find where the most execution time is spent.
  In a tree, the parent's time INCLUDES child time.
  To find self-time: parent_time - sum(child_times).

Step 2: Check row estimation accuracy
  Compare "rows=X" (estimated) vs "actual rows=Y".
  Acceptable: within 2-3x for small tables, within 10x for large tables.
  Problem: 1000x difference → stale statistics → run ANALYZE.
  CRITICAL: If rows estimated = 1 but actual = 1,000,000 → 
    optimizer chose nested loop (good for 1 row) → catastrophic for 1M rows.

Step 3: Look for sequential scans on large tables
  "Seq Scan on orders" + rows=100,000,000 = likely missing index.
  Exception: if the query returns >10-20% of rows, seq scan is correct.
  
Step 4: Check for disk spills
  "Batches: N (Memory Usage: Xkb)" in Hash Join/Aggregate nodes.
  Batches > 1 = spilled to disk (work_mem too small).
  Solution: SET work_mem = '256MB'; (or increase globally in postgresql.conf)
  
Step 5: Check loop counts
  "loops=N" means this node ran N times.
  Nested Loop inner: loops = outer_rows. If outer=100K, inner loops=100K.
  Each inner loop = one index lookup. 100K × 1ms = 100 seconds.
  Fix: verify inner table has an index on the join key.
  
Step 6: Look at buffers
  "Buffers: shared hit=X read=Y"
  hit = pages served from buffer pool (fast, ~0.1µs)
  read = pages fetched from disk (slow, ~100µs each)
  Many reads on a hot table = insufficient shared_buffers.
  
Step 7: Planning time vs execution time
  Planning time > 50ms = complex query with many join alternatives.
  Solution: pg_hint_plan to lock the plan, or partitioning.
```

#### Real EXPLAIN ANALYZE Diagnosis

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagnosis** — Working out the cause of a problem from its symptoms, like a doctor reading test results.

**`LEFT JOIN`** — A join that keeps *every* row from the left table even when there is no match on the right (those get empty/NULL values). Here: every user, with or without orders.

**`COUNT(o.id) AS order_count`** — Counts the matching order rows for each user.

**Hash Left Join** — A hash join performing a LEFT JOIN (see "Visual Explanation: Query Execution Plan Tree" above).

**`Buckets: 65536 Batches: 128 Memory Usage: 8192kB`** — The hash table is divided into 65,536 buckets (slots) and, because it was too large for `work_mem`, into 128 batches handled one after another via disk. "Memory Usage 8192kB" = 8 MB.

**`Buffers: shared hit=2341 read=89234`** — 2,341 pages came from memory and 89,234 from disk ("89K disk reads"), the slow part. (Page and buffer terms: see the Checklist block above.)

**`->`** — In plan output an arrow marks a child node of the line above it.

**`Seq Scan on users ... Rows Removed by Filter: 23456789`** — The database read about 24.7 million user rows and kept only 1.2 million; most were wasted. An index on `created_at` fixes this.

**`CREATE INDEX CONCURRENTLY`** — Builds an index while the table stays fully usable for reads and writes (slower to build). See "Production Considerations" for the full reasoning.

**`pg_prewarm`** — An extension that loads a table's pages into the cache in advance so the first queries don't hit a cold cache.

**`SET work_mem = '512MB';`** — Raises memory for the sort/hash steps for this session only. After the fix: `Batches: 1`, `Memory Usage: 401MB`, "no disk spill", and execution time 2341.5 ms, 45 s → 2.3 s, a 20× improvement (about 19.6).

**Index Scan** — Plan step that finds rows using an index instead of reading the whole table.

</details>

```sql
-- Problem query: 45 seconds, complaints from users
EXPLAIN (ANALYZE, BUFFERS)
SELECT u.id, u.email, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE u.created_at > '2023-01-01'
GROUP BY u.id, u.email;

-- Actual output (problem identified):
-- Hash Left Join  (cost=... rows=50000 ...)
--                 (actual time=42156.3..42156.3 rows=1234567 loops=1)
--   Buckets: 65536  Batches: 128  Memory Usage: 8192kB  ← DISK SPILL!
--   Buffers: shared hit=2341 read=89234                 ← 89K disk reads
--   ->  Seq Scan on users  (cost=... rows=1234567 ...)
--       Filter: (created_at > '2023-01-01')
--       Rows Removed by Filter: 23456789               ← Scanning 24M rows!
--       Buffers: shared hit=234 read=45678             ← reading from disk

-- Problems identified:
-- 1. Seq Scan on users with 24M rows removed by filter
--    → Need index on users.created_at
-- 2. Hash join spilling to disk (128 batches)
--    → work_mem too small, or result set genuinely huge
-- 3. 89K disk reads from shared buffers miss
--    → Consider pg_prewarm or adjust shared_buffers

-- Fix 1: Add missing index
CREATE INDEX CONCURRENTLY idx_users_created_at ON users (created_at);

-- Fix 2: Increase work_mem for this session
SET work_mem = '512MB';

-- Rerun and compare:
EXPLAIN (ANALYZE, BUFFERS)
SELECT u.id, u.email, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE u.created_at > '2023-01-01'
GROUP BY u.id, u.email;

-- New output:
-- Hash Left Join  (cost=... rows=1200000 ...)
--                 (actual time=1823.4..2341.2 rows=1234567 loops=1)
--   Buckets: 2097152  Batches: 1  Memory Usage: 401MB  ← No disk spill!
--   ->  Index Scan using idx_users_created_at on users
--       (actual time=0.3..234.5 rows=1234567 loops=1)  ← Index scan!
-- Execution Time: 2341.5 ms  ← 45s → 2.3s = 20x improvement
```

---

### 4. The N+1 Query Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**N+1 query problem** — The program runs 1 query to get a list of N parent records (for example 500 orders), then runs N more queries, one per parent, to get each one's related child record (each order's customer). Total: N + 1 queries, where one combined query would do.
- *Analogy:* going to the supermarket once to buy a list of 500 items versus making 500 separate trips for one item each.

**Parent / child records** — Related rows in two tables. An order is the "child" of its customer in the sense that it points to a customer (via `customer_id`); here the text calls the list you fetched first the parents and the related rows the children.

**Application-level** — Caused by how the application's code is written, not by the database being broken.

**Round-trip** — One request to the database and its reply, each costing time. *(explained fully in "Why This Matters" above)*

**JOIN** — Combine rows from two tables in a single query. *(see "Learning Objectives" above)*

</details>

The N+1 query problem is the single most common application-level database performance bug. It occurs when an application fetches N parent records, then issues N separate queries to fetch child records for each parent — when a single JOIN could have returned all data in one round-trip.

#### How It Happens

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Python** — A popular, readable programming language. Lines beginning with `#` are comments (notes ignored by the computer).

**SQLAlchemy** — A widely used Python library (an ORM) that lets you query a database using Python objects instead of hand-written SQL. *ORM* is explained in "Why This Matters" above.

**`orders = db.query(Order).filter(...).all()`** — Reads left to right: `db` is the database session (your open conversation with the database); `.query(Order)` says "I want Order records"; `.filter(...)` adds the condition; `.all()` runs the query and returns every match as a list stored in the variable `orders`. A *variable* is a named box holding a value. `Order` is a *class*: a blueprint describing what an order object looks like.

**`Order.created_at > datetime.now() - timedelta(days=7)`** — "Created more recently than seven days ago". `datetime.now()` is the current time; `timedelta(days=7)` is a span of seven days.

**`for order in orders:`** — A *loop*: repeat the indented lines once for each item in the list, calling the current item `order`.

**`print(f"Order {order.id} by {order.customer.name}")`** — Prints a line of text. The `f` before the quotes makes it an *f-string*: pieces inside `{...}` are replaced by real values. `order.id` reads the `id` attribute (field) of the object; `order.customer.name` follows the link to the order's customer and reads the name.

**Lazy loading** — The ORM does *not* fetch related data up front; it waits until the code touches `order.customer`, then quietly sends a query at that moment. Written once inside a loop, it runs 500 times.
- *Analogy:* a waiter who walks to the kitchen separately for each item you mention instead of taking the whole order.

**`^^^^^^^^^^^`** — Just pointer characters in the comment, underlining `.customer`.

**`SELECT * FROM customers WHERE id = ?`** — `*` means "all columns". `?` is a placeholder for the id to look up. This runs once per order.

**Arithmetic in the comments** — 1 + 500 = 501 queries. At 1 ms of network time per query, 501 × 1 ms = 501 ms of pure waiting. At 5 ms of database work per query, 501 × 5 ms = 2,505 ms (about 2.5 seconds) of server time.

</details>

```python
# Python/SQLAlchemy ORM — N+1 example
# Fetching orders with their customers

# Query 1: Fetch all recent orders
orders = db.query(Order).filter(
    Order.created_at > datetime.now() - timedelta(days=7)
).all()
# SQL: SELECT * FROM orders WHERE created_at > '...'
# Returns: 500 orders

# Displaying order details — ORM lazy-loads customer on access
for order in orders:
    print(f"Order {order.id} by {order.customer.name}")
    #                             ^^^^^^^^^^^
    # Query 2..501: SELECT * FROM customers WHERE id = ?
    # This fires for EVERY order that accesses .customer!

# Total queries: 1 (orders) + 500 (customers) = 501 queries
# Network round-trips: 501 × 1ms = 501ms minimum latency
# Database load: 501 queries × 5ms each = 2.5 seconds server time
```

#### Detection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Query logging** — Making the program print every SQL statement it sends, so you can see repeated ones.

**`import logging`** — Loads Python's built-in logging toolkit. **`logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)`** — Finds the logger belonging to SQLAlchemy's engine and tells it to report at INFO level, which includes every statement.

**Query counter middleware** — *Middleware* is code that sits between a request arriving and your main code running, so it can measure or wrap every request. A *query counter* adds 1 each time a query is sent. If the count after a request is above 10, something is probably N+1.

**`from sqlalchemy import event`** — Loads SQLAlchemy's event system, which lets you run your own function when certain things happen.

**`query_count = 0` / `global query_count` / `query_count += 1`** — A variable starts at 0; `global` says "use the variable defined outside this function"; `+= 1` adds one to it.

**`@event.listens_for(db.engine, "before_cursor_execute")`** — A *decorator* (an `@` line placed above a function that registers it): "call the function below just before every query is executed on this engine".

**`def count_queries(conn, cursor, statement, parameters, context, executemany):`** — Defines (`def`) a function named `count_queries`. The names in brackets are its *parameters*, the information SQLAlchemy hands it: the connection, the *cursor* (a handle that sends the statement), the SQL text, its parameters, and whether it is a batch (`executemany`). The function body only increments the counter.

**`pg_stat_statements`** — PostgreSQL extension that records per-query statistics. *(explained fully in "Learning Objectives" above; see Section 5 for details)*

**`SELECT query, calls, total_exec_time, mean_exec_time ...`** — `calls` is how many times the query ran, `total_exec_time` the sum of all run times in milliseconds, `mean_exec_time` the average. `rows` is the total rows returned.

**`round(total_exec_time::numeric / calls, 2) AS avg_ms`** — `::numeric` converts the number to an exact decimal type (a *cast*); dividing total time by number of calls gives the average; `round(x, 2)` keeps 2 decimal places.

**`WHERE query LIKE '%customers%'`** — Keep only statements whose text contains the word "customers". **`ORDER BY calls DESC LIMIT 10`** — Show the 10 most frequently run ones.

**Reading the result** — A tiny query `SELECT * FROM customers WHERE id = $1` run 4,523,891 times at 0.8 ms each is 4.5M × 0.8 ms ≈ 3,600 s of total time, an hour of database work in a day. The pattern "same simple query, executed millions of times with a different id" is the N+1 signature. (`$1` is a placeholder; "4.5M" means 4.5 million.)

</details>

```python
# Enable query logging to detect N+1
import logging
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)

# Or use a query counter middleware:
from sqlalchemy import event

query_count = 0

@event.listens_for(db.engine, "before_cursor_execute")
def count_queries(conn, cursor, statement, parameters, context, executemany):
    global query_count
    query_count += 1

# After endpoint execution: if query_count > 10, investigate N+1
```

**Using `pg_stat_statements` to detect N+1 patterns:**

```sql
-- Find queries executed thousands of times with simple WHERE clause
-- (suggests N+1: same query run N times with different ID)
SELECT query, calls, total_exec_time, mean_exec_time,
       round(total_exec_time::numeric / calls, 2) AS avg_ms,
       rows
FROM pg_stat_statements
WHERE query LIKE '%customers%'
ORDER BY calls DESC
LIMIT 10;

-- Result: 
-- query: SELECT * FROM customers WHERE id = $1
-- calls: 4,523,891   ← fired 4.5M times today!
-- avg_ms: 0.8ms      ← each is fast, but 4.5M × 0.8ms = 3600 seconds total!
```

#### Fixes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Eager loading** — Telling the ORM to fetch related data *up front*, in the original query, instead of lazily one at a time. (The opposite of lazy loading.)

**`joinedload(Order.customer)`** — A SQLAlchemy option: "when fetching orders, also JOIN their customers in the same query". **`.options(...)`** attaches such instructions to a query.

**The generated SQL** — `SELECT orders.*, customers.* FROM orders JOIN customers ON customers.id = orders.customer_id WHERE ...` — one query returns every order with its customer. `orders.*` means all columns of `orders`. The comment says 501 ms become 3 ms, an illustration.

**Batch loading with `IN`** — Collect all the ids you need and fetch them with *one* query using `WHERE id IN (1, 2, 3, ...)` ("id is any of these values").

**`[o.id for o in orders]`** — A *list comprehension*: builds a list by taking `o.id` from each `o` in `orders`. **`Customer.id.in_(customer_ids)`** is SQLAlchemy's way of writing `IN (...)`.

**`{c.id: c for c in customers}`** — A *dictionary comprehension*: builds a *dictionary* (a lookup table from keys to values), here from each customer's id to the customer object. **`customer_map[order.customer_id]`** looks one up almost instantly.

**O(n)** — "Big-O notation": describes how work grows as the input size `n` grows. O(n) means work grows in direct proportion: 1,000 items take about 1,000 steps. A dictionary lookup is O(1) (constant), so doing n lookups is O(n).

**Row multiplication (one-to-many)** — If one order has 5 items, a JOIN of orders to items returns that order's data 5 times (once per item). With several one-to-many relations at once this multiplies out. A separate batched query avoids repeating the parent data.

**Raw SQL with proper JOIN** — Writing the SQL yourself: `o.id, o.created_at, o.total, c.id AS customer_id, ...` picks columns from both tables; `AS` renames to avoid two columns both called `id`. `NOW() - INTERVAL '7 days'` means "seven days ago". `ORDER BY o.created_at DESC` is newest first.

**Django** — Another very popular Python framework, with its own ORM.
- **`select_related('customer')`** adds a JOIN. It suits links where each record points to *one* other (`ForeignKey`: a column pointing to a row of another table; `OneToOne`: exactly one-to-one).
- **`prefetch_related('items__product')`** does separate batched queries with `IN (...)`. It suits *many* related records (`ManyToMany`: many on both sides; *reverse FK*: all rows pointing back at this one). `'items__product'` means "each order's items, and each item's product" (double underscore means "follow this link").
- **`created_at__gt=timezone.now() - timedelta(days=7)`** — in Django, `__gt` means "greater than"; this is "created in the last 7 days".

**`1001` vs `3` queries** — Without prefetching: 1 for orders, 500 for items, 500 for products = 1,001. With it: 3.

</details>

**Fix 1: Eager loading (JOIN in ORM)**

```python
# SQLAlchemy: eager load with joinedload
orders = db.query(Order).options(
    joinedload(Order.customer)  # ← adds JOIN to the query
).filter(
    Order.created_at > datetime.now() - timedelta(days=7)
).all()

# SQL generated:
# SELECT orders.*, customers.*
# FROM orders
# JOIN customers ON customers.id = orders.customer_id
# WHERE orders.created_at > '...'
# 
# Result: 1 query instead of 501. 501ms → 3ms.
```

**Fix 2: Batch loading (IN clause)**

```python
# Fetch orders first
orders = db.query(Order).filter(...).all()
order_ids = [o.id for o in orders]

# Batch-fetch all related customers in ONE query
customer_ids = [o.customer_id for o in orders]
customers = db.query(Customer).filter(
    Customer.id.in_(customer_ids)
).all()
customer_map = {c.id: c for c in customers}

# Combine in Python (O(n) dict lookup)
for order in orders:
    customer = customer_map[order.customer_id]
    print(f"Order {order.id} by {customer.name}")

# 2 queries instead of 501. Same result.
# Useful when JOIN would cause row multiplication (one-to-many)
```

**Fix 3: Raw SQL with proper JOIN**

```sql
-- Single query returns everything needed
SELECT o.id, o.created_at, o.total,
       c.id AS customer_id, c.name AS customer_name, c.email
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.created_at > NOW() - INTERVAL '7 days'
ORDER BY o.created_at DESC;
```

**Fix 4: Django select_related / prefetch_related**

```python
# Django ORM equivalents:

# select_related: adds JOIN (for ForeignKey/OneToOne)
orders = Order.objects.select_related('customer').filter(
    created_at__gt=timezone.now() - timedelta(days=7)
)

# prefetch_related: separate query with IN (...) (for ManyToMany / reverse FK)
orders = Order.objects.prefetch_related('items__product').filter(
    created_at__gt=timezone.now() - timedelta(days=7)
)
# Generates:
# Query 1: SELECT * FROM orders WHERE created_at > '...'
# Query 2: SELECT * FROM order_items WHERE order_id IN (1,2,3,...500)
# Query 3: SELECT * FROM products WHERE id IN (101,102,...200)
# Total: 3 queries vs 1001 (orders + items + products)
```

---

### 5. `pg_stat_statements`: Finding the Worst Offenders

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Extension** — An optional add-on module for PostgreSQL that adds features, like an app on a phone.

**`pg_stat_statements`** — Records, for every distinct query shape, its call count and total, average, minimum, maximum and spread of run times, plus rows returned and memory/disk activity. It lumps together executions that differ only in the values (`WHERE id = 5` and `WHERE id = 9` count as one query).

**Aggregated** — Combined into totals over many runs.

**`CREATE EXTENSION IF NOT EXISTS pg_stat_statements;`** — Turns the extension on in the current database, doing nothing if it is already on.

**`postgresql.conf`** — PostgreSQL's main configuration file. **`shared_preload_libraries = 'pg_stat_statements'`** tells the server to load the module at startup (this requires restarting the server). **`pg_stat_statements.max = 10000`** — remember up to 10,000 distinct queries. **`pg_stat_statements.track = all`** — track both top-level statements and ones nested inside functions.

**`--` and `─────` lines** — Comments and decoration.

**Query 1 — top by total time** — `total_exec_time / 1000` converts milliseconds to seconds. `round(100 * total_exec_time / SUM(total_exec_time) OVER (), 2) AS pct_of_total` computes each query's share of all database time as a percentage. `SUM(...) OVER ()` is a *window function*: it calculates the total across all rows while still letting every row stay in the output. `LEFT(query, 100)` shows only the first 100 characters. Sorting descending and taking 20 gives the heavy hitters. Typically a few queries cause most of the load (the 80/20 idea).

**`stddev_exec_time` (standard deviation)** — A measure of how much run times vary around the average. Small = consistent; large = sometimes quick, sometimes very slow.

**Query 2 — most called** — Sort by `calls` to spot N+1 patterns (see Section 4 above).

**Query 3 — high variance** — `stddev_exec_time > mean_exec_time` picks queries whose spread is larger than their average, i.e. unpredictable. `max_exec_time` / `min_exec_time` are the slowest and fastest runs. Possible causes: *plan instability* (the optimizer sometimes choosing a different plan for the same query; see "Query Plan Stabilization" below), or *parameter-sensitive* behaviour (for some values the pages are in memory, for others not). Generic vs custom plans: see Section 8.

**Query 4 — high I/O** — `shared_blks_hit` is how many page reads were served from the memory cache; `shared_blks_read` how many came from disk. `buffer_hit_rate = 100 * hit / (hit + read)` is the percentage found in memory. `NULLIF(x, 0)` returns NULL when x is 0, which avoids dividing by zero. A rate below 95% on a frequently used table suggests the cache (`shared_buffers`) is too small or still "cold" (empty after a restart).

**`pg_stat_statements_reset()`** — Clears the recorded numbers so you can measure a fresh time window.

</details>

`pg_stat_statements` is the most valuable PostgreSQL extension for performance engineering. It records execution statistics for every unique query, aggregated across all executions.

```sql
-- Enable the extension
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- postgresql.conf:
-- shared_preload_libraries = 'pg_stat_statements'
-- pg_stat_statements.max = 10000       (track up to 10K unique queries)
-- pg_stat_statements.track = all       (track top-level + nested statements)

-- ─────────────────────────────────────────────────────────────────────────
-- Query 1: Top queries by TOTAL time (find the 80% contributors)
-- ─────────────────────────────────────────────────────────────────────────
SELECT 
    round(total_exec_time::numeric / 1000, 2) AS total_seconds,
    calls,
    round(mean_exec_time::numeric, 2) AS avg_ms,
    round(stddev_exec_time::numeric, 2) AS stddev_ms,
    rows,
    round(100 * total_exec_time / 
          SUM(total_exec_time) OVER (), 2) AS pct_of_total,
    LEFT(query, 100) AS query_preview
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;

-- ─────────────────────────────────────────────────────────────────────────
-- Query 2: Most CALLED queries (find N+1 patterns)
-- ─────────────────────────────────────────────────────────────────────────
SELECT 
    calls,
    round(mean_exec_time::numeric, 2) AS avg_ms,
    round(total_exec_time::numeric / 1000, 2) AS total_seconds,
    LEFT(query, 100) AS query_preview
FROM pg_stat_statements
ORDER BY calls DESC
LIMIT 20;

-- ─────────────────────────────────────────────────────────────────────────
-- Query 3: Queries with HIGH VARIANCE (unreliable queries — plan instability)
-- ─────────────────────────────────────────────────────────────────────────
SELECT
    calls,
    round(mean_exec_time::numeric, 2) AS avg_ms,
    round(stddev_exec_time::numeric, 2) AS stddev_ms,
    round(max_exec_time::numeric, 2) AS max_ms,
    round(min_exec_time::numeric, 2) AS min_ms,
    LEFT(query, 100) AS query_preview
FROM pg_stat_statements
WHERE calls > 100
  AND stddev_exec_time > mean_exec_time  -- stddev > mean = high variance
ORDER BY stddev_exec_time DESC
LIMIT 20;
-- High stddev with same query text = plan instability (generic plan vs custom plan)
-- Or: parameter-sensitive performance (some values hit hot pages, others cold)

-- ─────────────────────────────────────────────────────────────────────────
-- Query 4: Queries with high I/O (identify buffer misses)
-- ─────────────────────────────────────────────────────────────────────────
SELECT 
    calls,
    round(mean_exec_time::numeric, 2) AS avg_ms,
    shared_blks_hit,
    shared_blks_read,  -- Disk reads: expensive
    round(100.0 * shared_blks_hit / 
          NULLIF(shared_blks_hit + shared_blks_read, 0), 2) AS buffer_hit_rate,
    LEFT(query, 100) AS query_preview
FROM pg_stat_statements
WHERE shared_blks_read > 1000
ORDER BY shared_blks_read DESC
LIMIT 10;
-- buffer_hit_rate < 95% on a hot table = shared_buffers too small or cold cache

-- Reset statistics for a fresh measurement window:
SELECT pg_stat_statements_reset();
```

---

### 6. Connection Pool Engineering

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection** — An open communication channel between an application and the database. Before any query can be sent, a connection has to be set up.

**Backend process** — On the PostgreSQL side, each connection is served by its own operating-system *process* (a running program with its own memory). So 500 connections means 500 processes.

**Application thread** — A worker inside the application handling one request at a time. *(a "thread" is one independent line of execution inside a program)*

**Connection pool** — A set of already-open connections that the application *borrows* for each request and *returns* afterward, so it avoids paying the set-up cost each time. *(see "Learning Objectives" above)*
- *Analogy:* a library lending a fixed number of copies of a book.

**Outage** — A period when the service is down or unusable.

</details>

The database connection pool is the bridge between application threads and database backend processes. Misconfiguring it is one of the most common causes of database-related outages.

#### Why Connection Pools Exist

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HTTP request** — A message from a user's browser or app to a web server asking for something ("show me my orders"). Each user action usually causes at least one.

**TCP handshake** — Before two computers exchange data they exchange a few set-up messages to agree to talk (like "hello?" "hello!" "ok"), which takes about a round-trip of network time (1 ms here). TCP is the standard reliable data-delivery method on the Internet.

**Authentication** — Proving who you are (username and password) so the database lets you in. **Session setup / GUC initialization** — Preparing the new connection with its defaults. *GUC* ("Grand Unified Configuration") is PostgreSQL's name for its settings system.

**RPS (requests per second)** — How many requests arrive each second. 10,000 RPS is a very busy service.

**Cost arithmetic** — Each new connection costs about 1 + 5 + 2 = 8 ms. At 10,000 new connections per second that is 80,000 ms = 80 seconds of connection-building work for each real second, far more than one machine can do.

**RSS (Resident Set Size)** — The amount of physical memory a process currently occupies. At about 10 MB per connection, 10,000 connections would need 100 GB (gigabytes: a thousand megabytes each). **RAM** is the memory described in "Prerequisites" above.

**`max_connections`** — The PostgreSQL setting capping simultaneous connections, usually 100 to 1000.

**PgBouncer** — A small, lightweight program that sits between the application and PostgreSQL. Applications connect to it; it keeps a small number of real connections to PostgreSQL and lends them out.

**Multiplexing** — Sharing a few channels among many users. 10,000 application connections are *multiplexed* onto 50 real ones.
- *Analogy:* 10,000 callers sharing 50 phone lines, each line used only while someone is actually talking.

**Backend** — One PostgreSQL server process handling a connection (see above).

</details>

```
Without connection pool:
  Each HTTP request → new PostgreSQL connection
  New connection overhead:
    - TCP handshake: 1ms
    - PostgreSQL authentication: 5ms
    - Session setup (GUC initialization): 2ms
    Total: ~8ms per request just to connect
    
  At 10,000 RPS: 10,000 connections/second × 8ms = 80 seconds of connection work
  PostgreSQL process per connection: ~10MB RSS
  10,000 connections = 100GB RAM (not feasible)
  PostgreSQL max_connections: typically 100-1000

With connection pool (PgBouncer):
  Application → PgBouncer → 50 PostgreSQL backends
  PgBouncer reuses connections: application gets connection from pool in <1ms
  PostgreSQL: 50 backends × 10MB = 500MB RSS (feasible)
  10,000 application "connections" multiplexed onto 50 real connections
```

#### PgBouncer Pooling Modes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`.ini` file** — A simple configuration format: `[section]` headings and `key = value` lines. Lines beginning with `#` are comments. Here the file is `pgbouncer.ini`.

**`listen_port = 6432` / `listen_addr = *`** — Which network *port* (numbered doorway on a machine; PostgreSQL itself uses 5432) and which *address* PgBouncer accepts clients on; `*` means all of the machine's addresses.

**`auth_type = md5` / `auth_file`** — How clients prove who they are, and the file listing users and password hashes. *MD5* is an older password-hashing method.

*Note:* MD5 is now considered outdated; modern setups use `scram-sha-256`.

**`pool_mode`** — The key setting: *when* a real connection is handed back to the pool.
- **`session`**: the client holds one real connection for its entire session. No sharing, but everything works (including `SET`, `PREPARE`, advisory locks).
- **`transaction`**: the connection is returned after each *transaction* (a group of statements that succeed or fail together; see "Prerequisites" above). Very efficient: 1,000 clients can share 20 connections. Features that depend on per-connection memory break: *prepared statements* (a query parsed once and reused by name), `SET` (changing a session setting), *advisory locks* (application-defined locks), and `LISTEN/NOTIFY` (PostgreSQL's built-in notification channel).
- **`statement`**: the connection is returned after every single statement, so multi-statement transactions are impossible. *Cursors* (a way to read a result in pieces) also break.

**Stateless application servers** — Servers that keep no memory of earlier requests between calls, so any connection will do. They suit transaction mode.

**`default_pool_size = 25`** — Real PostgreSQL connections per (user, database) pair. **`max_client_conn = 10000`** — Most clients PgBouncer will accept. **`reserve_pool_size = 5`** and **`reserve_pool_timeout = 5`** — A few extra emergency connections used after clients have waited 5 seconds.

**`server_idle_timeout = 600`** — Close an unused PostgreSQL connection after 600 seconds (10 minutes). **`client_idle_timeout = 0`** — 0 disables the timeout for idle clients. **`query_timeout = 0`** — No per-query time limit. **`query_wait_timeout = 120`** — A client waits up to 120 s for a free connection before an error.

**`[databases]` entry** — `mydb = host=postgres-primary port=5432 dbname=mydb` maps the name clients use to the real server's address, port and database name. A *primary* is the main writable database server.

</details>

```ini
# pgbouncer.ini

[pgbouncer]
listen_port = 6432
listen_addr = *
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

# CRITICAL SETTING: pool_mode
# session:     Connection held for entire client session (no multiplexing)
#              Safe for all SQL including SET, PREPARE, advisory locks
#              Throughput: limited to num_connections

# transaction: Connection returned to pool after each transaction
#              Most efficient: 1000 clients use 20 connections
#              BREAKS: prepared statements, SET, advisory locks, LISTEN/NOTIFY
#              This is the recommended mode for stateless application servers

# statement:   Connection returned after each statement
#              BREAKS: transactions, cursors, anything requiring state
#              Almost never appropriate

pool_mode = transaction

# Connection limits:
default_pool_size = 25          # Connections to PostgreSQL per (user, db) pair
max_client_conn = 10000         # Max client connections PgBouncer accepts
reserve_pool_size = 5           # Extra connections for emergencies
reserve_pool_timeout = 5        # Seconds to wait before using reserve pool

# Timeouts:
server_idle_timeout = 600       # Close idle PostgreSQL connections after 10 min
client_idle_timeout = 0         # Don't close idle client connections (0=disabled)
query_timeout = 0               # No per-query timeout (set in application)
query_wait_timeout = 120        # Wait up to 120s for a free connection

[databases]
mydb = host=postgres-primary port=5432 dbname=mydb
```

#### Optimal Pool Size Formula

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Little's Law** — A simple, general rule about queues: the average number of things in a system = arrival rate × average time each spends there. For connections: connections in use = queries per second × seconds per query.

**TPS (transactions per second)** — How many transactions the database must complete each second.

**Worked example** — 1,000 TPS × 0.020 s (20 ms) = 20 connections busy on average. Add 25% headroom for latency spikes: 20 × 1.25 = 25.

**Headroom** — A safety margin above the average need.

**`num_cores × 2`** — A rule of thumb: connections ≈ twice the server's CPU cores, since more cannot work in parallel. A *core* is one independent processing unit in a CPU; a 16-core machine can truly do 16 things at once. 16 × 2 = 32.

**CPU-bound / bottleneck** — Limited by processing power, so more connections don't help.

**Context switching** — When there are more runnable processes than cores, the operating system must constantly pause one and start another, which costs time. **Cache thrashing** — Processes repeatedly evicting each other's useful data from the CPU's small fast memory, making all slower.

**Anti-pattern** — Setting `pool_size = 200` "just to be safe" makes 200 backends fight for 16 cores and performs worse than 32.

</details>

```
Little's Law for connection pools:
  Connections needed = TPS × avg_query_latency_seconds
  
  At 1,000 TPS with avg query latency 20ms:
  Connections = 1,000 × 0.020 = 20 connections
  
  Add 25% headroom for latency spikes:
  Pool size = 20 × 1.25 = 25 connections
  
  PostgreSQL rule of thumb: pool_size = num_cores × 2
  16-core PostgreSQL server: pool_size = 32
  
  Reality: the constraint is PostgreSQL backend CPU, not connection count.
  At 32 connections, 16 cores are each serving ~2 queries simultaneously.
  Adding more connections DOES NOT help if CPU is the bottleneck —
  it adds context switching overhead.
  
  Anti-pattern: Setting pool_size = 200 "just to be safe."
  Result: 200 backends all competing for 16 cores = context switch overhead,
          cache thrashing, worse throughput than 32 backends.
```

#### Application-Side Pool Configuration (Java HikariCP)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Java / JVM** — *Java* is a widely used programming language for large business systems; it runs on the *JVM* (Java Virtual Machine), a program that executes Java code. "Per JVM" means per running copy of the application.

**HikariCP** — A very fast, popular connection-pool library for Java programs.

**`HikariConfig config = new HikariConfig();`** — Creates a new settings object. `HikariConfig` is the *type* (class), `config` the variable name, `new` builds one, `;` ends the statement. `//` begins a comment.

**JDBC URL `jdbc:postgresql://pgbouncer:6432/mydb`** — The address Java uses to reach a database: driver type (`postgresql`), host (`pgbouncer`), port (`6432`), database name (`mydb`). *JDBC* is Java's standard database API (Application Programming Interface: an agreed way for programs to talk).

**`config.setUsername(...)`, `config.setPassword(...)`** — Set the login credentials. Never hard-code real passwords; load them from a secrets store.

**`setMaximumPoolSize(20)`** — At most 20 connections open. **`setMinimumIdle(5)`** — Keep at least 5 ready (*idle* means open but not currently lent out).

**`setConnectionTimeout(3000)`** — Wait up to 3000 milliseconds (3 s) for a free connection, then fail. "Fail fast" means returning an error quickly instead of making callers wait for a long time.

**`setIdleTimeout(600000)`** — Close extra idle connections after 600,000 ms = 10 min. **`setMaxLifetime(1800000)`** — Replace any connection after 1,800,000 ms = 30 min, to avoid stale ones.

**`setKeepaliveTime(60000)`** — Every 60,000 ms = 1 min, send a tiny ping so that firewalls or PgBouncer don't close quiet connections. **`setConnectionTestQuery("SELECT 1")`** — A trivial query used to check a connection is alive.

**`addDataSourceProperty(...)`** — Passes driver-specific options: **`prepareThreshold=5`** (turn a query into a server-side prepared statement after 5 uses), **`preparedStatementCacheQueries=256`** and **`preparedStatementCacheSizeMiB=5`** (how many prepared statements, and how many MiB of memory, to cache), **`defaultRowFetchSize=100`** (fetch results 100 rows at a time through a cursor).

**`HikariDataSource dataSource = new HikariDataSource(config);`** — Creates the actual pool using these settings.

*Note:* server-side prepared statements can clash with PgBouncer's `transaction` mode (see the previous block), since a prepared statement lives in one connection that the next transaction may not get. Either turn prepared statements off in the driver (`prepareThreshold=0`) or use a recent PgBouncer that supports them. Also, `setConnectionTestQuery` is generally unnecessary with modern drivers.

</details>

```java
// HikariCP: highest-performance Java connection pool
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:postgresql://pgbouncer:6432/mydb");
config.setUsername("app_user");
config.setPassword("secret");

// Pool sizing (PgBouncer already manages DB-side connections)
// Application pool: enough for concurrent in-flight DB calls
config.setMaximumPoolSize(20);         // Max connections to PgBouncer per JVM
config.setMinimumIdle(5);              // Keep at least 5 warm connections
config.setConnectionTimeout(3000);    // 3s: fail fast if pool exhausted
config.setIdleTimeout(600000);        // 10min: close idle connections
config.setMaxLifetime(1800000);       // 30min: recycle connections (avoid leaks)

// Validation
config.setKeepaliveTime(60000);       // 1min ping to keep PgBouncer connection alive
config.setConnectionTestQuery("SELECT 1");

// Performance settings for PostgreSQL
config.addDataSourceProperty("prepareThreshold", "5");     // Prepare after 5 executions
config.addDataSourceProperty("preparedStatementCacheQueries", "256");
config.addDataSourceProperty("preparedStatementCacheSizeMiB", "5");
config.addDataSourceProperty("defaultRowFetchSize", "100"); // Cursor fetch size

HikariDataSource dataSource = new HikariDataSource(config);
```

#### Diagnosing Connection Pool Exhaustion

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exhaustion** — All connections lent out; new requests wait. *(see "Learning Objectives" above)*

**`pg_stat_activity`** — A PostgreSQL view listing every current connection and what it is doing: **`state`**, **`wait_event_type` / `wait_event`** (what it is waiting for), **`client_addr`** (which machine connected), **`datname`** (database name), **`pid`** (process id: a number identifying the backend), **`usename`** (user name).

**`count(*) ... GROUP BY ...`** — Counts rows in each group of identical (state, wait_event, client) combinations; `ORDER BY total DESC` puts the biggest group first.

**State values** — **`active`**: running a query right now. **`idle`**: connected, doing nothing (many of them can mean a *pool leak*: connections taken and never returned). **`idle in transaction`**: a transaction was opened and then left hanging; it keeps its *locks* (reservations preventing others from changing the same rows) and stops autovacuum from cleaning old row versions, which is dangerous.

**`now() - state_change AS idle_duration`** — Subtracting two times gives a span: how long the connection has been in this state. **`left(query, 100)`** — the first 100 characters of its last query. **`INTERVAL '30 seconds'`** — a span of time.

**`pg_terminate_backend(pid)`** — Forcibly ends a connection. It is a last resort for stuck sessions.

**`idle_in_transaction_session_timeout = '5min'`** — PostgreSQL automatically kills connections left idle inside a transaction for 5 minutes. **`statement_timeout = '30s'`** — Cancels any statement running over 30 seconds. **`SELECT pg_reload_conf();`** applies the changes (see "Cost Model Parameters" above).

</details>

```sql
-- Check current PostgreSQL connections
SELECT count(*) AS total,
       state,
       wait_event_type,
       wait_event,
       client_addr
FROM pg_stat_activity
WHERE datname = 'mydb'
GROUP BY state, wait_event_type, wait_event, client_addr
ORDER BY total DESC;

-- Active state breakdown:
-- state='active': running a query RIGHT NOW
-- state='idle': connected but idle (potential pool leak)
-- state='idle in transaction': in an open transaction doing nothing
--   ← DANGER: idle in transaction holds locks, blocks autovacuum

-- Find idle-in-transaction connections (should be 0 or near 0)
SELECT pid, usename, client_addr, state, 
       now() - state_change AS idle_duration,
       left(query, 100) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND state_change < now() - INTERVAL '30 seconds'
ORDER BY idle_duration DESC;

-- Kill runaway idle-in-transaction connections:
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND state_change < now() - INTERVAL '5 minutes';
  
-- Set statement_timeout and idle_in_transaction_session_timeout
-- in postgresql.conf to automatically kill these:
ALTER SYSTEM SET idle_in_transaction_session_timeout = '5min';
ALTER SYSTEM SET statement_timeout = '30s';  -- Kill runaway queries
SELECT pg_reload_conf();
```

---

### 7. Partition Pruning and Table Partitioning for Performance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Partitioning** — Splitting one huge table into several smaller physical tables (*partitions*) while still letting you query it as a single table. Each partition holds a slice of the rows, such as one month of orders.
- *Analogy:* a filing cabinet with one drawer per month instead of one giant pile.

**Partition pruning** — When a query only needs January, the optimizer simply skips all the other drawers without opening them.

**Range partitioning** — Partitions defined by ranges of a column's value (dates from 1 Jan to 1 Feb, and so on). `PARTITION BY RANGE (created_at)` declares this.

**`CREATE TABLE orders ( ... )`** — Defines a new table with its columns. Column types: **`BIGSERIAL`** (a whole number that counts up automatically, 64-bit so it can be huge), **`BIGINT`** (a 64-bit whole number), **`TIMESTAMPTZ`** (a date and time with time zone), **`TEXT`** (text of any length), **`NUMERIC(12,2)`** (an exact decimal number with up to 12 digits, 2 after the decimal point, suited to money). **`NOT NULL`** forbids empty values.

**`CREATE TABLE orders_2024_01 PARTITION OF orders FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');`** — Creates January's partition. The range includes the start and *excludes* the end, so partitions tile with no gaps and no overlaps.

**`CREATE INDEX ON orders (customer_id, created_at DESC);`** — Index created on the parent; PostgreSQL builds a matching index on every partition.

**`EXPLAIN` and `Append`** — `EXPLAIN` without `ANALYZE` shows the plan without running it. **Append** is the node that stitches the outputs of several partitions together; it lists only the partitions that were not pruned. The comment "Partitions scanned: 1 out of 24" is an explanatory annotation, not literal PostgreSQL output.

**Seq Scan on `orders_2024_01`** — A sequential scan of just that one partition. Even reading it whole is cheap because it holds only a month of data.

**`VACUUM`** — Cleans out dead row versions in a table so the space can be reused (see autovacuum in "Prerequisites" above). Per-partition vacuum is quicker because each partition is small.

**`DROP TABLE orders_2023_01;`** — Deletes the whole old partition at once. Deleting the same rows with `DELETE` would create millions of dead tuples to clean up.

**Cron job** — A scheduled task on a server (named after the Unix tool `cron`), here a monthly job that creates next month's partition ahead of time.

**Why >100M rows** — At very large sizes even indexes get huge and range queries read a lot. M = million.

**Cache hit rate** — The share of page reads served from memory. Smaller per-partition indexes fit in memory more easily.

</details>

At large table sizes (>100M rows), even a well-indexed table can be slow for range queries. Partitioning divides the table into smaller physical pieces. The optimizer can skip entire partitions that cannot contain matching rows — "partition pruning."

```sql
-- Range partitioning on created_at (monthly partitions)
CREATE TABLE orders (
    id BIGSERIAL,
    customer_id BIGINT,
    created_at TIMESTAMPTZ NOT NULL,
    status TEXT,
    total NUMERIC(12,2)
) PARTITION BY RANGE (created_at);

-- Create partitions for each month
CREATE TABLE orders_2024_01 
    PARTITION OF orders 
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE orders_2024_02
    PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Add more months...

-- Indexes on each partition (or parent — PostgreSQL auto-propagates)
CREATE INDEX ON orders (customer_id, created_at DESC);
-- Creates index on each partition automatically

-- Query with partition pruning:
EXPLAIN SELECT * FROM orders 
WHERE created_at BETWEEN '2024-01-01' AND '2024-01-31';

-- Output shows:
-- Append
--   ->  Seq Scan on orders_2024_01  ← Only January partition scanned!
--       Filter: (created_at >= '2024-01-01' AND created_at <= '2024-01-31')
-- Partitions scanned: 1 out of 24  ← 23 partitions skipped!

-- Benefits:
-- 1. Partition pruning: query touches only relevant months
-- 2. VACUUM runs per-partition (much faster than full-table VACUUM)
-- 3. DROP PARTITION: instant deletion of old data (no DELETE + VACUUM)
--    DROP TABLE orders_2023_01; -- Instant, no dead tuple accumulation
-- 4. Index size per partition smaller (higher cache hit rate)

-- Maintenance: Create new partitions in advance (cron job):
-- Monthly: CREATE TABLE orders_2025_01 PARTITION OF orders 
--           FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

---

### 8. Query Plan Stabilization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Plan instability** — The optimizer picking a fast plan on one occasion and a slow plan on another for the same query (because of different parameter values, refreshed statistics, or other planning decisions).

**Latency spike** — A short period when responses take much longer than usual. *Latency* is the delay between asking and getting an answer.

**Stabilization** — Making plan choice predictable.

</details>

High-traffic queries sometimes exhibit plan instability: the optimizer switches between a fast plan and a slow plan depending on parameter values, statistics state, or planning decisions. This causes intermittent latency spikes.

#### Generic Plans vs Custom Plans

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prepared statement** — A query sent to the server in two stages: first *prepare* (the server parses it and may plan it once and remember it under a name), then *execute* it repeatedly with different values. Saves repeated work.

**`PREPARE get_user_orders (bigint) AS SELECT ... WHERE o.user_id = $1;`** — Defines a prepared statement named `get_user_orders` taking one 64-bit whole number; `$1` is where that parameter goes. **`EXECUTE get_user_orders(123);`** runs it for user 123.

**Custom plan** — Made by looking at the actual parameter value, so it can exploit knowledge of that value's frequency. Best for skewed data. **Generic plan** — Made without knowing the value (plans for an "average" value) and reused, which saves planning time but may fit some values badly.

**`plan_cache_mode`** — The setting choosing between them. Default `auto`: PostgreSQL uses custom plans for the first five executions and then switches to the generic plan if its estimated cost isn't worse than the average custom plan's. **`SET plan_cache_mode = force_custom_plan;`** forces custom plans for the session (the other values are `force_generic_plan` and `auto`).

**Power user** — Someone with vastly more data than average (50,000 orders instead of 5). For them the generic plan might choose an unsuitable join strategy.

**Join strategy** — Which join method is used (see "Visual Explanation: Query Execution Plan Tree" above for hash join and nested loop).

</details>

```sql
-- PostgreSQL prepares statements in two modes:
-- Custom plan: planned with specific parameter values (better for skewed data)
-- Generic plan: planned without values (reusable, but may be suboptimal)

-- PREPARE creates a prepared statement
PREPARE get_user_orders (bigint) AS
SELECT o.id, o.total FROM orders o WHERE o.user_id = $1;

-- PostgreSQL uses CUSTOM plan for first 5 executions (plan_cache_mode=auto)
EXECUTE get_user_orders(123);  -- Custom plan for user 123 (may have 5 orders)

-- After 5 executions: switches to GENERIC plan if cost estimate is reasonable
-- PROBLEM: user 456 is a power user with 50,000 orders
-- Generic plan (optimized for "average" user) may use a less efficient strategy
-- Custom plan for user 456 would use a different join strategy

-- Force custom plans for parameter-sensitive queries:
SET plan_cache_mode = force_custom_plan;
-- Or per-query:
-- Use EXECUTE instead of prepared statement reuse
```

#### pg_hint_plan: Overriding the Optimizer

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hint** — A tip to the optimizer, written in a comment immediately before the query, such as `/*+ IndexScan(orders idx_orders_user_status) */`. The `/* ... */` is a SQL comment; `/*+` is the special form that `pg_hint_plan` reads. Normal queries ignore it.

**`pg_hint_plan`** — The extension that reads such hints. Use it only as a *last resort*, when the optimizer keeps making a wrong choice despite good statistics.

**Seq Scan cost `8900000.00`** — The optimizer's cost estimate (not seconds) for reading the whole `orders` table. In the example it wrongly picks that over an index.

**The hints** — **`SeqScan(t)`**: force a full-table scan. **`IndexScan(t idx)`**: force the named index. **`IndexOnlyScan(t idx)`**: force an index-only scan. **`NestLoop(a b)`**, **`HashJoin(a b)`**, **`MergeJoin(a b)`**: force a join method (a *merge join* walks two already-sorted inputs side by side, like zipping two sorted lists together). **`Leading(a b c)`**: force the *order* of joins. **`Parallel(t 4)`**: use 4 parallel workers. **`NoParallel(t)`**: don't use parallelism.

**Complex example** — `Leading(o c p)` says join orders → customers → products in that order; `HashJoin(o c)` uses a hash join for the first join; the others fix a nested loop and an index. `o`, `c`, `p` are the aliases (nicknames) in the query. 

*Note:* hints bind a query to one plan for ever. If your data later changes (say, a table grows 100×), the hinted plan might become terrible while the optimizer would have switched to a better one. Use sparingly and revisit regularly.

</details>

```sql
-- pg_hint_plan: extension that allows query-level plan hints
-- Use ONLY as last resort when optimizer consistently makes wrong choices

-- Without hint (optimizer chooses sequential scan erroneously):
EXPLAIN SELECT * FROM orders WHERE user_id = $1 AND status = 'completed';
-- Seq Scan on orders (cost=0..8900000.00)  ← wrong!

-- With hint: force index scan
/*+ IndexScan(orders idx_orders_user_status) */
SELECT * FROM orders WHERE user_id = $1 AND status = 'completed';
-- Index Scan using idx_orders_user_status on orders ← forced!

-- Available hints:
/*+ SeqScan(orders) */                      -- Force sequential scan
/*+ IndexScan(orders idx_name) */           -- Force specific index
/*+ IndexOnlyScan(orders idx_name) */       -- Force index-only scan
/*+ NestLoop(orders customers) */           -- Force nested loop join
/*+ HashJoin(orders customers) */           -- Force hash join
/*+ MergeJoin(orders customers) */          -- Force merge join
/*+ Leading(customers orders) */            -- Force join order
/*+ Parallel(orders 4) */                   -- Force 4 parallel workers
/*+ NoParallel(orders) */                   -- Disable parallelism

-- Example: forcing join order for a complex query
/*+ 
  Leading(o c p)
  HashJoin(o c)
  NestLoop(o c p)
  IndexScan(p idx_products_id)
*/
SELECT o.id, c.name, p.title
FROM orders o
JOIN customers c ON c.id = o.customer_id
JOIN products p ON p.id = o.product_id
WHERE o.created_at > '2024-01-01';
```

#### Extended Statistics for Correlated Columns

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Correlated columns** — Columns whose values are linked: when one has a given value, the other very likely does too. Example: every `completed` order also has `payment_status = 'paid'`.

**Independence assumption** — By default the optimizer assumes two conditions are unrelated and multiplies their probabilities. With 5% × 5% it expects 0.25% of rows. If the columns always occur together the true figure is 5%, so the estimate is 20× too low. A too-low estimate leads to wrong plan choices.

**Extended statistics** — Extra statistics collected on a *combination* of columns, so the optimizer can see the relationship. 

**`CREATE STATISTICS orders_status_payment_corr (dependencies) ON status, payment_status FROM orders;`** — Creates a statistics object named `orders_status_payment_corr`. **`dependencies`** records that one column's value determines the other's. Run `ANALYZE orders;` afterward to fill it in.

**MCV (Most Common Values) statistics** — **`(mcv)`** stores the most frequent *combinations* of values, such as the commonest `(user_id, status)` pairs with their frequencies. Needed when queries filter on both at once.

**Use cases** — Conditions in `WHERE` on related columns, and `GROUP BY` over related columns.

</details>

```sql
-- Problem: Two columns are correlated (status='completed' always pairs with
-- payment_status='paid'), but the optimizer treats them as independent.
-- Estimated rows: 5% (status filter) × 5% (payment_status filter) = 0.25%
-- Actual rows: 5% (they're always together) = 5%
-- 20x underestimate → wrong plan chosen

-- Solution: Extended statistics capture column correlations
CREATE STATISTICS orders_status_payment_corr (dependencies)
ON status, payment_status
FROM orders;

ANALYZE orders;  -- Collect the extended statistics

-- Now optimizer knows: given status='completed', payment_status='paid' is nearly certain
-- Row estimate improves dramatically
-- Use cases: correlated columns in WHERE clause, GROUP BY with related columns

-- MCV (Most Common Values) extended statistics for multi-column combos:
CREATE STATISTICS orders_user_status_mcv (mcv)
ON user_id, status
FROM orders;
-- Tracks most common (user_id, status) value combinations
-- Crucial for queries filtering on both user_id AND status simultaneously
```

---

## Step-by-Step Execution: Diagnosing a Slow Query in Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Incident** — A problem in the live system that needs urgent attention.

**p99 = 8 seconds (normally 200 ms)** — 99% of responses were faster than 8 s, versus the usual 200 ms: a 40× slowdown for the slowest 1%. (*p99* explained fully in "Index Bloat and Maintenance Overhead" above.)

**Endpoint `GET /api/users/{id}/recommendations`** — An *endpoint* is one address a program exposes for requests. `GET` is the HTTP method for reading data; `/api/users/{id}/recommendations` is the path, where `{id}` stands for a user's number. It returns product recommendations for that user. **API** (Application Programming Interface) is the agreed way programs talk to this server.

**Step 1: find it with `pg_stat_statements`** — `WHERE mean_exec_time > 5000` means average over 5000 ms; the query joins `recommendations r` to `products p` using `p.id = r.product_id`, filters by user and `score > 0.5`, sorts by score descending and takes the top 20. 24,567 calls averaging 7.2 s, maximum 45 s.

**Step 2: `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)`** with a known slow value (`user_id = 98765`).
- **Gather Merge** — Merges the sorted outputs of parallel workers (see Gather above).
- **Sort ... Sort Method: quicksort Memory: 25kB** — The sort step used the *quicksort* algorithm (a fast, common sorting method) entirely in memory with 25 kB.
- **Hash Join ... Hash Cond** — see "Visual Explanation: Query Execution Plan Tree" above.
- **`loops=3`** — Three workers/processes each did this node; actual time shown is per loop.
- **Buffers: `shared read=234567`** — About 234,000 pages fetched from disk (each 8 KB, ~1.9 GB).
- **`Rows Removed by Filter: 14,678,234`** — The full recommendations table (~14.7 million rows) was scanned to keep 12,345.
- **Cold cache** — Memory cache is empty or doesn't hold the needed data, so everything comes from disk.

**Step 3: root causes** — (a) no index on `(user_id, score)`; (b) the huge disk reads of `products` come from reading the whole table to build the hash; (c) parallel workers can't help when the bottleneck is disk reading (*I/O-bound*).

**Step 4: the fix** — **`CREATE INDEX CONCURRENTLY idx_recommendations_user_score ON recommendations (user_id, score DESC);`** builds a composite index with the user first and scores in descending order, without blocking writes. **`\d products`** is a command of `psql` (PostgreSQL's command-line client) that describes a table; a backslash command is not SQL. **`PRIMARY KEY`** is the column that uniquely identifies each row and is automatically indexed (`products_pkey` is its index).

**Step 5: results** — **Limit** stops after 20 rows. **Nested Loop** with **Index Scan Backward** (reading the index from highest score down) fetches 20 recommendations and, for each, one quick lookup in `products` via its primary key (`loops=20`). Time falls from 34,524.5 ms to 1.4 ms, 34,524.5 / 1.4 ≈ 24,600×, which the text rounds to "24,000x".

**Step 6: monitor** — Re-check `pg_stat_statements` later to confirm the improvement lasts (`mean_exec_time` ~1.8 ms).

**`←` and `->`** — Comment arrows and plan arrows, as described earlier.

</details>

```
Incident: Application response time p99 = 8 seconds (normally 200ms).
Symptom: Endpoint GET /api/users/{id}/recommendations is slow.

Step 1: Identify the slow query via pg_stat_statements
  SELECT query, calls, mean_exec_time, max_exec_time
  FROM pg_stat_statements
  WHERE mean_exec_time > 5000  -- >5 seconds average
  ORDER BY mean_exec_time DESC;
  
  Result:
  query: SELECT r.*, p.title FROM recommendations r
         JOIN products p ON p.id = r.product_id
         WHERE r.user_id = $1 AND r.score > 0.5
         ORDER BY r.score DESC LIMIT 20
  calls: 24,567
  mean_exec_time: 7234ms (7.2 seconds)
  max_exec_time: 45000ms (45 seconds!)

Step 2: EXPLAIN ANALYZE with the actual slow parameter value
  EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
  SELECT r.*, p.title FROM recommendations r
  JOIN products p ON p.id = r.product_id
  WHERE r.user_id = 98765 AND r.score > 0.5  -- Known slow user
  ORDER BY r.score DESC LIMIT 20;
  
  Output:
  Gather Merge (actual time=34521.3..34522.1 rows=20 loops=1)
    ->  Sort (actual time=34491.2..34491.2 rows=20 loops=3)
          Sort Key: r.score DESC
          Sort Method: quicksort  Memory: 25kB
          ->  Hash Join (actual time=34471.1..34481.3 rows=20 loops=3)
                Hash Cond: p.id = r.product_id
                ->  Seq Scan on products (actual ... rows=524288 loops=3)
                    Buffers: shared read=234567    ← 234K disk reads!
                ->  Hash (actual ... rows=12345 loops=3)
                      ->  Seq Scan on recommendations
                            (actual time=0.1..892.3 rows=12345 loops=3)
                            Filter: (user_id=98765 AND score > 0.5)
                            Rows Removed by Filter: 14,678,234  ← massive scan!
                            Buffers: shared read=89234           ← 89K disk reads!
  
  Planning Time: 2.3ms
  Execution Time: 34524.5ms  (34 seconds!)

Step 3: Identify the root causes
  a. "Rows Removed by Filter: 14,678,234" on recommendations
     → Missing index on (user_id, score)! Scanning entire table.
  b. "Seq Scan on products" with 234K disk reads
     → products table not in buffer pool (cold cache), or
     → No index on products.id being used (hash join from seq scan is wrong)
  c. Parallel workers (loops=3) didn't help because bottleneck is I/O

Step 4: Fix the issues
  -- Missing index on recommendations
  CREATE INDEX CONCURRENTLY idx_recommendations_user_score 
  ON recommendations (user_id, score DESC);
  
  -- Verify products.id has a primary key index (it should)
  \d products
  -- "id" bigint PRIMARY KEY  ← index exists
  -- The hash join's seq scan on products was because it was the BUILD SIDE
  -- With the recommendations index, NestLoop will be used instead
  -- → Index scan on products by id for each of 20 recommendations
  -- → 20 index lookups vs 524K row scan

Step 5: Re-run after index creation
  EXPLAIN (ANALYZE, BUFFERS)
  SELECT r.*, p.title FROM recommendations r
  JOIN products p ON p.id = r.product_id
  WHERE r.user_id = 98765 AND r.score > 0.5
  ORDER BY r.score DESC LIMIT 20;
  
  New output:
  Limit (actual time=1.2..1.4 rows=20 loops=1)
    ->  Nested Loop (actual time=1.1..1.3 rows=20 loops=1)
          ->  Index Scan Backward using idx_recommendations_user_score
                on recommendations
                (actual time=0.3..0.5 rows=20 loops=1)
                Index Cond: (user_id=98765 AND score > 0.5)
                Rows Removed by Filter: 0   ← No waste!
          ->  Index Scan using products_pkey on products
                (actual time=0.04..0.04 rows=1 loops=20)
                Index Cond: (id = r.product_id)
  
  Execution Time: 1.4ms  ← 34 seconds → 1.4ms = 24,000x improvement!

Step 6: Monitor via pg_stat_statements after fix
  SELECT mean_exec_time FROM pg_stat_statements 
  WHERE query LIKE '%recommendations%';
  -- mean_exec_time: 1.8ms  ← sustained improvement
```

---

## Real-World Examples

### Instagram: Scaling PostgreSQL to 30 Billion Rows

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Instagram** — A photo/video sharing social network that used PostgreSQL for its main data. **30 billion** = 30,000,000,000.

**Media table / B-tree traversal / cache miss** — The `media` table stores photo records. Looking up a row through a B-tree on 30 billion rows takes 4 to 6 page reads. A *cache miss* means a needed page isn't in memory and must be fetched from disk.

**Size arithmetic** — 30 billion × 100 bytes per entry = 3 trillion bytes = 3 TB (terabytes; a terabyte is a thousand gigabytes). No ordinary server has 3 TB of RAM, so index pages are constantly read from disk.

**Sharding** — Splitting a very large database across many separate database servers (*shards*), each holding a part of the data, usually chosen by a key such as the user's id.
- *Analogy:* a library chain where books A–F are in building 1, G–M in building 2, and so on.

**Logical sharding by `user_id`** — The rule that decides which shard a user's data lives on. A *logical* shard is a numbered slice of the data that can later be moved between physical machines.

**`shared_buffers=64GB`** — A 64-gigabyte cache. GB = gigabyte. If each shard's index is ~50 GB it fits in the cache.

**Index hit rate ~95%** — About 95 of every 100 page lookups are served from memory.

**The Python code** — `def get_shard(user_id: int) -> int:` defines a function taking an integer and returning an integer (the `: int` and `-> int` are *type hints*, notes about expected types). **`user_id % NUM_SHARDS`** — the `%` is *modulo*: the remainder after division. With 8 shards, user 21 → 21 % 8 = 5, so shard 5. `get_db_connection(shard)` connects to that shard. **`SELECT * FROM media WHERE user_id = %s ORDER BY taken_at DESC LIMIT 30`** — fetch a user's latest 30 media; `%s` is the placeholder for the parameter. `return` hands the result back.

**Application-level routing** — The application code decides which database to ask.

**p99 4.2 s → 8 ms** — With the whole index in memory the slowest 1% dropped from about four seconds to eight milliseconds, about 500× faster. A *disk seek* is the physical move to find data on a disk.

*Note:* the comment describes range-based allocation (0–4999 → shard 0), but the code uses modulo, which is a different scheme. They are two alternatives. The figures are illustrative; Instagram's real sharding used many logical shards mapped onto fewer physical servers.

</details>

Instagram's media table reached 30 billion rows by 2013. Their approach to query performance at this scale illustrates several key principles.

**The sharding problem:** A single B-tree index on 30 billion rows requires 4-6 levels of B-tree traversal, each potentially a disk read. At 30 billion rows × 100 bytes/entry = 3TB just for one index. The index doesn't fit in memory; every lookup generates cache misses.

**Instagram's solution — logical sharding by user_id:**
```sql
-- Shard allocation: user_id 0-4999 → shard 0, 5000-9999 → shard 1, etc.
-- Each shard: ~500M rows (manageable in RAM with shared_buffers=64GB)

-- Each shard has an independent index that DOES fit in memory:
-- shard 0: idx_media_user_id: 500M entries × 100B = 50GB (fits in 64GB RAM)
-- Index hit rate: ~95% (hot pages stay in buffer pool)
-- Query for user's media: single-shard index scan, 0 disk reads

-- Application-level routing:
def get_shard(user_id: int) -> int:
    return user_id % NUM_SHARDS

def get_user_media(user_id: int) -> list:
    shard = get_shard(user_id)
    db = get_db_connection(shard)
    return db.query("SELECT * FROM media WHERE user_id = %s ORDER BY taken_at DESC LIMIT 30",
                    [user_id])
```

**What Instagram measured:**
- Before sharding: p99 for media query = 4.2 seconds (index too large for RAM → disk seeks)
- After sharding: p99 = 8ms (entire index in RAM → no disk seeks)
- Index size per shard: 50GB (fits in 64GB RAM), not 3TB (cannot fit in any reasonable RAM)

### Shopify: Multi-Tenant Query Isolation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shopify** — A company providing online-shop software to many merchants.

**Multi-tenant** — One system serving many customers (*tenants*) at once, keeping each one's data separate. Here all merchants share the same tables, and a column `shop_id` says whose row it is. *Analogy:* an apartment building: shared structure, separate flats.

**Tenant isolation** — Making sure tenant A never sees or slows down tenant B. `WHERE shop_id = ?` on every query is the main safeguard (`?` is a placeholder).

**Anti-pattern index** — `CREATE INDEX idx_products_title ON products (title);` lets `WHERE shop_id = 12345 AND title LIKE 'Widget%'` find every product starting with "Widget" across *all* shops, then discard other shops' rows afterward: wasted work.

**Correct index** — `(shop_id, title)`: sorted by shop first, then title, so the database jumps directly to that shop's block. Fewer rows are scanned: "1000x" is 10 million total products versus the shop's 10,000 (the text's rule of thumb). **`LIKE 'Widget%'`** is a prefix match, explained in "B-Tree Index: Default, Range Queries, Sort" above.

**Migration linter** — A tool that checks database change scripts (*migrations*) for rule violations before they are applied. **Code review** — Teammates reading a change before it's accepted.

**`pool_mode=transaction`** — PgBouncer's mode that returns connections after each transaction (see "PgBouncer Pooling Modes" above). **Black Friday** — The huge sales day after US Thanksgiving, a famous traffic peak. **Horizontal scaling** — Adding more machines (instead of making one bigger). **Load balancer** — A program or device that spreads incoming traffic across several machines. **`num_cores × 2`** — see "Optimal Pool Size Formula" above.

*Note:* publicly, Shopify's main databases are MySQL rather than PostgreSQL. Treat this as a general multi-tenant illustration, not a literal description of their stack.

</details>

Shopify's multi-tenant architecture stores all merchant data in shared tables with a `shop_id` column. Every query has `WHERE shop_id = ?` — this is the primary tenant isolation mechanism.

**Index design for multi-tenant workloads:**

```sql
-- Anti-pattern: index without shop_id
CREATE INDEX idx_products_title ON products (title);
-- Query: WHERE shop_id = 12345 AND title LIKE 'Widget%'
-- Uses idx_products_title: scans ALL shops' products matching 'Widget%'
-- Then filters by shop_id: wastes work scanning other shops' data

-- Correct: composite index with shop_id first (most selective for a single shop)
CREATE INDEX idx_products_shop_title ON products (shop_id, title);
-- Query: WHERE shop_id = 12345 AND title LIKE 'Widget%'
-- Uses idx_products_shop_title: directly to shop 12345's products
-- 1000x fewer rows scanned for a shop with 10,000 products vs 10M total

-- Shopify's rule: ALL indexes on multi-tenant tables MUST have shop_id as first column.
-- Enforced via code review and database migration linters.
```

**Connection pooling at Shopify scale:**
Shopify uses PgBouncer with `pool_mode=transaction`. During peak (Black Friday), they scale PgBouncer horizontally (multiple instances behind a load balancer) while keeping PostgreSQL backend count fixed at `num_cores × 2`.

### GitLab: 500GB Tables and Partial Index Strategy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**GitLab** — A company/platform hosting software projects, with automated build pipelines. It uses PostgreSQL.

**CI/CD (Continuous Integration / Continuous Delivery)** — Automation that builds and tests code every time it changes, and then ships it. Each run is a *pipeline* made of *builds* (jobs), so the `ci_builds` table grows constantly.

**500 GB** — 500 gigabytes. Heavy writes mean much data being inserted constantly.

**Enum / status values** — An *enum* is a column limited to a fixed list of values: pending, running, success, failed, cancelled, skipped. **Terminal states** are final states (success, failed, cancelled) that never change again; **active states** (pending, running) are still in progress.

**Partial index on active builds** — `CREATE INDEX idx_ci_builds_project_active ON ci_builds (project_id, created_at DESC) WHERE status IN ('pending', 'running');` includes only the ~5% of rows that are active. `IN (...)` means "equals any of these". The index shrinks 25 GB → 1.25 GB, so it fits in the memory cache.

**Read replica** — A copy of the database used only for reading (see "Prerequisites" above for replication). Historical analytics are sent there so they do not disturb the main server.

</details>

GitLab's `ci_builds` table exceeds 500 GB and receives heavy writes (every CI/CD pipeline run creates builds). Full-table indexes are prohibitively large.

```sql
-- ci_builds has a status column with enum values:
-- pending, running, success, failed, cancelled, skipped
-- 95% of rows have status IN ('success', 'failed', 'cancelled') -- terminal states
-- 5% of rows have status IN ('pending', 'running') -- active states

-- Monitoring queries only care about ACTIVE builds
-- A full index includes 100% of rows → 95% of index entries are never queried by monitoring

-- GitLab's solution: partial index covering only active builds
CREATE INDEX idx_ci_builds_project_active
ON ci_builds (project_id, created_at DESC)
WHERE status IN ('pending', 'running');

-- Index size: 5% of full index = 95% smaller (25GB → 1.25GB: fits in buffer pool!)
-- Query for active builds per project: instant (entire index in RAM)
-- Write amplification: only when inserting/updating active builds (5% of writes)

-- Terminal state queries (historical analytics) use a separate, slower path
-- or are routed to a read replica with a full index
```

---

## Failure Scenarios

### Scenario 1: Stale Statistics → Catastrophically Wrong Plan → Production Outage

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Outage** — A period when the service is down or unusably slow. **Composite of documented incidents** — A made-up story assembled from real, reported incidents. **E-commerce** — Online retail.

**Data migration** — Moving or loading large amounts of data, often with scripts. Here 380 million product rows were imported (400M → 780M, nearly doubling the table). *M* means million.

**Backlogged** — Waiting behind other tasks; autovacuum hadn't caught up.

**`WHERE category_id = 42 AND price < 100`** — Filter products in category 42 costing under 100. Estimated 50,000 rows, actual 4.8 million.

**Nested Loop vs Hash Join** — The optimizer chose a nested loop (good for 50K rows) over a hash join (good for 4.8M), and so it performed 4.8 million index lookups, instead of one hash build, about 1000× more work. *(see "Visual Explanation: Query Execution Plan Tree" above)*

**Root cause** — The deepest reason a failure happened, as opposed to its visible symptom. Here: the threshold `analyze_scale_factor = 0.1` was wrong for batch-loaded tables, no `ANALYZE` in the migration script, and no monitoring for row estimate divergence.

**Fix code** — **`ANALYZE products;`** refreshes statistics (400 ms). **`BEGIN; ... migration ... ANALYZE products; COMMIT;`** — a *transaction*: either everything inside is applied, or none. `BEGIN` starts it, `COMMIT` finalizes it. **`ALTER TABLE products SET (autovacuum_analyze_scale_factor = 0.01, autovacuum_analyze_threshold = 10000);`** — automatic analyze after 1% change or 10,000 rows. The `rows / calls AS avg_actual_rows` query finds queries returning many rows per call; `pg_class.reltuples` is PostgreSQL's recorded estimate of a table's row count. "Alert when actual/estimated > 5" is an *alert threshold* (a limit that triggers a warning).

</details>

**Date:** Q3 2023 (composite of documented incidents).  
**Company:** E-commerce platform, 400M product records.

**What Happened:**

The team ran a one-time data migration that imported 380 million new product records (doubling the table size from 400M to 780M rows) in 3 hours. Autovacuum/ANALYZE had not yet processed the table (threshold: 10% change = 78M rows; migration added 380M, but autovacuum was still backlogged).

The product search query that had been running in 20ms for months suddenly started taking 45 seconds. The query planner still believed the table had 400M rows. A `WHERE category_id = 42 AND price < 100` filter that previously returned 50,000 rows now returned 4.8 million rows — but the planner estimated 50,000.

The planner chose a Nested Loop join (optimal for 50K rows) over a Hash Join (optimal for 4.8M rows). The Nested Loop executed 4.8 million index lookups instead of one hash table scan — 1000× more work than necessary.

**Root Cause:**
1. Autovacuum `analyze_scale_factor = 0.1` (10%) threshold not appropriate for tables that receive large batch imports
2. No post-migration `ANALYZE` in the migration script
3. No monitoring for row estimate divergence in `pg_stat_statements`

**Fix Applied:**

```sql
-- Immediate: manually run ANALYZE
ANALYZE products;
-- 400ms for statistics collection → query immediately returns to 20ms

-- Long-term:
-- 1. Add ANALYZE to every migration script:
-- BEGIN; ... migration DDL/DML ... ANALYZE products; COMMIT;

-- 2. Tune autovacuum for large tables:
ALTER TABLE products SET (
    autovacuum_analyze_scale_factor = 0.01,  -- Trigger at 1% change
    autovacuum_analyze_threshold = 10000     -- Or 10K rows changed
);

-- 3. Monitor for estimate divergence:
-- Alert when: actual_rows / estimated_rows > 5 for frequently called queries
SELECT query, calls,
       rows / calls AS avg_actual_rows,
       -- pg_stat_statements doesn't expose estimated rows directly,
       -- but you can compare with pg_class.reltuples for table scans
       LEFT(query, 80)
FROM pg_stat_statements
WHERE calls > 100
ORDER BY rows / calls DESC;
```

---

### Scenario 2: Connection Pool Exhaustion Under Load Spike

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Black Friday / RPS / load spike** — See "Shopify: Multi-Tenant Query Isolation" and "Why Connection Pools Exist" above. Traffic jumped from 500 to 8,000 requests per second (16×).

**Arithmetic** — Connections needed = RPS × query time. 500 × 0.020 s = 10 (so a pool of 20 was fine). 8,000 × 0.020 = 160 needed, but only 20 existed. *(Little's Law; see "Optimal Pool Size Formula" above)*

**`connectionTimeout`** — How long a request waits for a free connection (30 s here), so every request took 30 s.

**Health check** — A small request that a load balancer or orchestrator sends every few seconds to see if an instance is alive. If it fails, the instance is considered unhealthy.

**Kubernetes / pod** — *Kubernetes* is software that runs and manages many copies of applications across machines. A *pod* is one running copy (instance). When a health check fails, Kubernetes *restarts* the pod, and each restart creates more connection attempts. A **load balancer** spreads traffic across pods; when health checks fail it sends all traffic to fewer pods, which makes things worse (a *cascading failure*: one failure causing more).

**Circuit breaker** — A safety device in code: after many failures it "opens" and rejects calls immediately for a while, so a sick dependency (here the database) isn't hammered further.

**HTTP 500 / 503** — Status codes: 500 = "server error"; 503 = "service unavailable, try later" (an honest quick refusal, better than a 30-second hang).

**Fix code** — The block is labelled `yaml` (a configuration format) but contains Java-style calls and `#` comments, so treat it as notes. `maximumPoolSize=50` allows 50 / 0.020 = 2,500 RPS. `connectionTimeout 3000` fails fast after 3 s. *PgBouncer*: 10 pods × 50 connections = 500 application connections, multiplexed into only 50 PostgreSQL backends. 500 clients waiting in PgBouncer's queue is acceptable.

**`/healthz` and `/readyz`** — Conventional URLs: *healthz* (liveness): "the process is alive", always 200 (the HTTP code for OK) and never touches the database. *readyz* (readiness): "ready to take traffic", which may check the database but with a short 500 ms timeout (not 30 s).

</details>

**Date:** November 2023 (Black Friday).  
**Company:** Retail platform, normally 500 RPS.

**What Happened:**

On Black Friday, traffic spiked from 500 RPS to 8,000 RPS. The application had a connection pool of 20 connections (sufficient for 500 RPS × 20ms avg query = 10 connections needed). At 8,000 RPS × 20ms = 160 connections needed — but only 20 available.

Symptoms: All API requests started taking 30 seconds (the `connectionTimeout` setting). The application's health check also called the database, couldn't get a connection in 30 seconds, and started returning 500. Kubernetes restarted pods. Each restarting pod reconnected and competed for the 20 connections. Load balancer health checks failed. Traffic was redirected to fewer pods — which had fewer connections available — making the problem worse.

**Root Cause:**
1. Pool size calibrated for average load, not peak
2. Connection pool wait (30s) longer than health check timeout (10s)
3. Health check using database connection (should be in-process only)
4. No circuit breaker between web tier and database

**Fix Applied:**

```yaml
# HikariCP: scale pool size for peak traffic
# Previous: maximumPoolSize=20
# New:      maximumPoolSize=50 (allows for 2,500 RPS sustained)

# More importantly: fail fast, don't queue
config.setConnectionTimeout(3000);  # 3s: fail fast with 503 vs 30s queue

# Use PgBouncer to absorb traffic spikes:
# App pools (50 per pod × 10 pods = 500 app connections)
# PgBouncer multiplexes → 50 PostgreSQL backends
# PgBouncer absorbs connection burst: 500 clients wait in PgBouncer queue
# PostgreSQL sees steady 50 connections

# Health check must NOT use database:
# /healthz: return 200 always (process alive)
# /readyz: check database with 500ms timeout (not 30s!)
```

---

## Performance Considerations

### Index Selectivity and Scan Type Decision

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Index scan vs sequential scan** — Which is cheaper depends on what fraction of the table matches. The rule: index scan if fewer than roughly 5 to 15% of rows match; sequential otherwise. *(Selectivity: see "Row Count Estimation and Statistics" above.)*

**Hardware prefetch** — Disks and CPUs speed up reading data stored in a row because they can load the next chunk before you ask. Random reads can't be predicted this way.

**Page arithmetic** — 10 million rows, 8 KB pages, 100 rows per page → 10,000,000 / 100 = 100,000 pages. **Sequential scan** cost = 100,000 pages × `seq_page_cost` 1.0 = 100,000. **Index scan for 1%** = 100,000 matching rows × `random_page_cost` 4.0 = 400,000 (each row treated as its own random page). So the optimizer picks the sequential scan even though only 1% matches. With SSD (1.1): 110,000, still not below 100,000. At 0.1%: 10,000 rows × 1.1 = 11,000, which wins.

**Cost units** — Imaginary units from the optimizer's formula. **`<`** means less than; the text asks "is 110,000 < 100,000?" and answers NO.

*Note:* real PostgreSQL also has a *bitmap scan*, which fetches the matching pages in order and avoids many repeat visits, so its choices are more nuanced than the two-way comparison here. The arithmetic is a simplification of that.

</details>

```
PostgreSQL rule: Use index scan if < ~5-15% of rows match.
                 Use sequential scan if > ~5-15% of rows match.
                 
Why? Sequential scan: reads pages sequentially (hardware prefetch works)
     Random index scan: each row requires a random page read

Math for index vs seq scan decision:
  Table: 10M rows, 8KB pages, 100 rows/page = 100,000 pages
  Sequential scan: 100,000 × seq_page_cost (1.0) = 100,000 cost units
  
  Index scan for 1% selectivity: 100,000 rows × random_page_cost (4.0) = 400,000
  → Optimizer chooses SEQUENTIAL SCAN even though only 1% matches!
  
  With SSD (random_page_cost=1.1):
  Index scan for 1%: 100,000 rows × 1.1 = 110,000 < 100,000? NO.
  But for 0.1% selectivity: 10,000 × 1.1 = 11,000 < 100,000 → index scan wins

Always set random_page_cost = 1.1 on SSD storage.
The planner will correctly choose index scans for much smaller selectivity thresholds.
```

### Query Latency Budget

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Latency budget** — Splitting the total time you allow for a request into portions for each step, like a spending budget.

**DC (data center) / LB** — A *data center* is a building full of servers; *same DC* means both machines are in the same building so the network is fast. *LB* is the load balancer. The round trip *client → LB → API → DB* is the path a request takes.

**Parsing, auth, logic** — The application *parses* (reads and interprets) the request, performs *authentication* (checks identity) and then business *logic* (the program's real work).

**Serialization** — Converting data in memory into a transmittable format (such as JSON text) for the response.

**Budget arithmetic** — Overheads: network 2 + application 3 + pool <1 + serialization 1 ≈ 7 ms. p99 target 200 ms, so query time can take 200 − 7 = 193 ms.

**Query planning 0.1–2 ms vs 5–50 ms** — Planning time grows with the number of joins.

**OLTP (Online Transaction Processing)** — The kind of workload with many small, fast reads and writes (web apps, shops, banking), as opposed to big analytical reports.

**Thresholds** — > 1000 ms: critical; 100–1000: high; 10–100: medium; 1–10: low; < 1 ms: optimal (index-only or fully cached).

</details>

```
Latency contributors for a typical API call:
  Network (client → LB → API → DB): 2ms round-trip (same DC)
  Application code (parsing, auth, logic): 3ms
  Connection pool acquisition: <1ms (PgBouncer transaction mode)
  Query planning: 0.1-2ms (simple queries), 5-50ms (complex queries with many joins)
  Query execution: ??? (the variable)
  Response serialization: 1ms
  
  Target: API p99 = 200ms
  Budget for query execution: 200ms - 7ms overhead = 193ms
  
  Query profiling thresholds:
  > 1000ms: CRITICAL — investigate immediately
  100-1000ms: HIGH — index or stats problem
  10-100ms: MEDIUM — examine query plan
  1-10ms: LOW — acceptable for most OLTP workloads
  <1ms: OPTIMAL — index-only scan or fully cached
```

---

## Trade-offs

### Index Strategy Decision Matrix

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Decision matrix** — A table matching situations to recommended choices.

**Cardinality** — The number of distinct values in a column. *Low-cardinality* columns (like `status` with 4 values) have few; *high-cardinality* ones (like email) have many.

**`O(log n)`** — Work grows only slowly as data grows: doubling the data adds one step. (O notation: see "Fixes" above.)

**GIN index** — "Generalized Inverted Index": an index type that maps each *element* (a word, an array item) to the rows containing it. The standard choice for full-text search (with `tsvector`; see "Expression Index" above) and JSON/array search.

**GiST index** — "Generalized Search Tree": an index type for complex data such as geometric shapes and map positions, supporting questions like "what is near here?".

**BRIN (Block Range Index)** — A tiny index that stores only the minimum and maximum value of each block of pages. Ideal for huge, append-only data (time-series logs) where values rise with row position (high `correlation`; see "Row Count Estimation and Statistics" above). Far smaller than a B-tree.

**Append-only / time-series** — *Append-only* data only ever gets new rows added at the end; *time-series* is data ordered by time such as sensor readings.

**Spatial** — Having to do with location and geometry.

**INCLUDE columns** — Extra columns in a covering index (see "Covering Index" above).

</details>

| Scenario | Recommended Index | Why |
|---|---|---|
| Equality filter on one column | B-tree (single column) | Standard, fast O(log n) lookup |
| Range query + ORDER BY + LIMIT | B-tree composite (range col last or INCLUDE) | Avoid sort step |
| Low-cardinality filter (status) | Partial index per value | 10-100x smaller than full index |
| Case-insensitive text search | Expression index on LOWER(col) | Standard B-tree can't serve LOWER() queries |
| Full-text search | GIN index on tsvector | B-tree cannot serve full-text queries |
| Geometric/spatial queries | GiST or BRIN | B-tree inapplicable to spatial data |
| Time-series (append-only) | BRIN index | Massive size reduction vs B-tree for correlated sequential data |
| Already covered by query filters | INCLUDE columns | Eliminates heap fetch = Index Only Scan |

### Connection Pooling Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Overhead** — Extra cost added by a layer. **Breaks** — Which features stop working.

**No pooler** — Every request opens its own connection (fine only for development).

**PgBouncer session / transaction / statement** — See "PgBouncer Pooling Modes" above.

**HikariCP "Session (JVM)"** — A pool inside the Java app; it keeps connection-level features working because each borrowed connection stays the same one. Combine it with PgBouncer for double pooling.

**pgpool-II** — Another PostgreSQL middleware tool that does connection pooling and also load-balancing, failover and replication management. **HA (High Availability)** — Designed so that the service keeps working even if a machine dies.

</details>

| Pooler | Mode | Overhead | Breaks | Best For |
|---|---|---|---|---|
| No pooler | — | High (new conn per req) | Nothing | Dev only |
| PgBouncer session | Session | Low | Nothing | Long-running connections, PREPARE |
| PgBouncer transaction | Transaction | Minimal | SET, PREPARE, advisory locks | Stateless web APIs |
| PgBouncer statement | Statement | Minimal | Transactions, cursors | Single-statement use (rare) |
| HikariCP | Session (JVM) | Minimal | Nothing | Java apps; combine with PgBouncer |
| pgpool-II | Session/Transaction | Medium | Some modes | HA + pooling combined |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system real users depend on, as opposed to a test copy. **Production considerations** — Practical rules for running this in a live system.

**Bulk load** — Loading many rows at once. **Migration script** — A script that changes the database structure or contents. **`ANALYZE table_name;`** — see "Stale Statistics: The Root of Most Plan Disasters" above. **>1% of any table's rows** — If a change touches more than one percent of a table.

**Rule 2: `random_page_cost = 1.1`** — see "Cost Model Parameters" above. **Calibrated for hard drives from 2005** — The default dates from the era of spinning disks. **ROI (return on investment)** — Benefit per unit of effort.

**Rule 3: power-law distribution** — A pattern where a few items account for most of the total: here, a handful of queries cause most of the database load. **Performance debt** — Small problems left to accumulate until they cost a lot.

**Rule 4: Little's Law** — (see "Optimal Pool Size Formula" above). **max_RPS** is the peak requests per second. **One connection per thread** leads to *over-pooling* (too many).

**Rule 5: `CREATE INDEX CONCURRENTLY`** — A normal `CREATE INDEX` takes a lock that blocks all writes to the table while it builds (reads are still allowed). The `CONCURRENTLY` form allows writes throughout, at the cost of about three times longer build time and the need to check for a failed build leaving an invalid index. **Lock** — a reservation that prevents conflicting changes.

**Rule 6: `statement_timeout` / `idle_in_transaction_session_timeout`** — see "Diagnosing Connection Pool Exhaustion" above. **Connection pile-up** — Many connections stuck waiting behind one slow query. **Cascade** — One failure triggering others.

**Rule 7: covering indexes** — see "Covering Index: Eliminate Heap Access" above. **Index Only Scan 5–10× faster** — Because it skips table visits.

**Rule 8: partitioning** — see Section 7 above. **1B** = one billion; **Partition boundary must match the filter column** — Pruning only works when the query filters on the partition key (e.g. `created_at`). **VACUUM on a 1B-row table** — A multi-hour cleanup that competes with real traffic.

**Rule 9: schema change** — Altering the design of a table (adding a column, changing a type). **Baseline** — The measurements taken beforehand for comparison.

**Rule 10: `SELECT *`** — "All columns". Wasteful because it blocks Index Only Scans (the index lacks the other columns) and drags in large values. **TOAST (The Oversized-Attribute Storage Technique)** — PostgreSQL's mechanism for storing big column values (large text, etc.) in a separate side table, "out of line"; reading them costs extra page reads. **TEXT, JSONB, BYTEA** — column types for long text, JSON documents (a common text data format) in binary form, and raw binary bytes.

</details>

1. **Run `ANALYZE` after every significant bulk load.** Autovacuum's threshold (10% of table changed by default) is too coarse for tables that receive large batch imports. Add explicit `ANALYZE table_name;` to the end of every migration script that touches >1% of any table's rows.

2. **Set `random_page_cost = 1.1` on all SSD storage.** The default value of 4.0 was calibrated for spinning hard drives from 2005. On NVMe storage, random reads are ~1.05× sequential. With the default, the optimizer systematically avoids index scans even when they are clearly correct. This single configuration change is the highest-ROI performance tuning action for modern hardware.

3. **Monitor `pg_stat_statements` daily, not only during incidents.** The top 10 queries by total execution time account for 80%+ of database load in almost every system (power law distribution). Reviewing these weekly prevents slow accumulation of performance debt.

4. **Size connection pools based on Little's Law, not "number of threads."** Pool size = max_RPS × avg_latency_seconds. Not "one connection per thread" — that leads to over-pooling and PostgreSQL context switch overhead. For PostgreSQL, `num_cores × 2` is a reliable upper bound.

5. **Use `CREATE INDEX CONCURRENTLY` for all production index creation.** Regular `CREATE INDEX` takes an exclusive lock that blocks all writes. `CONCURRENTLY` does the build while allowing concurrent writes (takes ~3× longer but never blocks). Every production index creation must be `CONCURRENTLY`.

6. **Implement `statement_timeout` and `idle_in_transaction_session_timeout`.** Without these, a runaway query or stuck transaction holds locks indefinitely. Set `statement_timeout = '30s'` for OLTP workloads, `idle_in_transaction_session_timeout = '5min'`. These prevent "connection pile-up" incidents where one slow query cascades.

7. **Use covering indexes (`INCLUDE`) for the top 5 most-called queries.** An Index Only Scan (no heap access) is typically 5-10× faster than an Index Scan (requires heap access) for narrow result sets. Check `pg_stat_statements` for high-call, low-latency queries that could be served by covering indexes.

8. **Partition tables that exceed 100M rows and receive range queries.** Partition pruning can reduce the rows scanned from 1B to 10M for a monthly query — 100× reduction. The partition boundary must match the query's filter column exactly. Without partitioning, VACUUM on a 1B-row table is a multi-hour operation that competes with production workloads.

9. **Review query plans after every schema change.** Adding a column, changing a type, or removing an index can change the optimizer's plan for every query touching that table. After schema migrations, run `EXPLAIN ANALYZE` on the 10 most critical queries and compare to the pre-migration baseline.

10. **Never `SELECT *` in application code.** Selecting all columns prevents the optimizer from using Index Only Scans (which only work when all needed columns are in the index). SELECT * also fetches large column values (TEXT, JSONB, BYTEA) that are stored out-of-line via TOAST — each causing an additional TOAST page read. Always select exactly the columns needed.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Anti-pattern / mistake** — A habit that looks sensible but causes trouble. *(see "Index Bloat and Maintenance Overhead" above)*

**Index on every column** — Each index adds write amplification (one logical write turning into several physical writes; see "Learning Objectives" above). 20 indexes means about 20× the index-maintenance work of 1. **`idx_scan = 0` in `pg_stat_user_indexes`** finds indexes that were never used (see "Index Bloat and Maintenance Overhead" above).

**Leading wildcard `LIKE '%keyword%'`** — A *wildcard* is the `%` that stands for "anything". A *leading* wildcard puts it at the start, so the text can start with anything and the B-tree's sorted order is useless (see "B-Tree Index: Default, Range Queries, Sort" above). The database must scan the whole table.
- **Full-text search** — Searching for words inside text, like a mini search engine (`tsvector` and the `@@` operator, which means "matches"); served by a **GIN index** (an index mapping each word to the rows that contain it).
- **`pg_trgm` / trigram** — An extension that breaks text into three-letter pieces ("trigrams", e.g. "cat" → "  c", " ca", "cat", "at ") so that even `LIKE '%word%'` can use a GIN index.

**ORM lazy loading** — The ORM fetching related data only when code touches it, one query at a time. Testing with 10 records hides the problem; 1,000 records mean 1,001 queries. *(explained fully in "The N+1 Query Problem" above)*

**`EXPLAIN` vs `EXPLAIN ANALYZE`** — `EXPLAIN` alone only *predicts*; it does not run the query, so you only see estimates. `EXPLAIN ANALYZE` actually runs it and reports real row counts and timings. The gap between estimated and actual rows is the most useful clue. Caution: because it truly runs the statement, `EXPLAIN ANALYZE` on an `INSERT`, `UPDATE` or `DELETE` really changes data (wrap it in a transaction you roll back).

</details>

1. **Adding an index on every column "just to be safe."** Each index adds write amplification to every INSERT/UPDATE/DELETE. A table with 20 indexes has 20× the write overhead of a table with 1 index. Index only columns that are actually queried. Drop unused indexes (those with `idx_scan = 0` in `pg_stat_user_indexes`).

2. **Using `LIKE '%keyword%'` (leading wildcard) and expecting an index to help.** A leading-wildcard LIKE (`%word%`) cannot use a B-tree index. PostgreSQL must sequential-scan the table. Use full-text search with a GIN index and `@@` operator for keyword search. Or `pg_trgm` (trigram GIN index) which does support `LIKE '%word%'`.

3. **Not understanding ORM lazy loading.** Most ORMs use lazy loading by default: related objects are fetched one by one when accessed. Developers testing with 10 records don't notice. In production with 1,000 records, they generate 1,001 queries. Always review ORM query logs for production-representative data volumes.

4. **Running `EXPLAIN` without `ANALYZE`.** `EXPLAIN` alone shows the plan the optimizer WOULD choose, based on statistics — it does not execute the query. `EXPLAIN ANALYZE` actually executes the query and shows real row counts and actual timing. Without `ANALYZE`, you cannot see the discrepancy between estimated and actual rows — the most important diagnostic information.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Plan pinning** — Forcing a query to keep one specific plan (with `pg_hint_plan` or similar), so it can't flip. *(see "pg_hint_plan: Overriding the Optimizer" above)*

**Plan stability** — A plan can change when statistics are refreshed, when PostgreSQL is upgraded (new versions change the optimizer), or when parameter values differ (generic vs custom plans, see "Generic Plans vs Custom Plans" above). A query that was fast for 6 months can suddenly become slow after routine autovacuum. **Parameterized stored procedures** — Saved routines stored in the database that take parameters; their plans may be cached and reused.

**`work_mem` multiplication** — *(`work_mem` defined in "Visual Explanation: Query Execution Plan Tree" above)* It is allocated *per sort or hash step, per query, per connection*. So 100 connections × 3 steps × `work_mem` of 1 GB could in theory need 300 GB, though the machine has 32 GB. Safer: keep the global value low (8 to 16 MB) and raise it just for heavy queries with **`SET LOCAL work_mem = '256MB'`**, which applies only until the end of the current transaction (`SET` without `LOCAL` lasts for the session).

**Foreign key (FK)** — A column whose value must match a row in another table (`orders.customer_id` → `customers.id`). PostgreSQL does *not* automatically index the referencing side (`orders.customer_id`), and without that index, joins starting from orders and deletes in customers need full scans of orders. The referenced primary key `customers.id` is always indexed. **LEFT JOIN with null check** — "customers with no orders": LEFT JOIN orders, then keep rows where the order side is `NULL` (an *anti-join*).

**`TRUNCATE`** — Instantly empties a whole table. It takes an **`ACCESS EXCLUSIVE` lock**, the strongest kind: while it runs no one else can read or write that table. **`DELETE` + `VACUUM`** — Row-by-row deletion leaves dead tuples that cleanup must reclaim later.

**Time-based partitioning + `DROP`** — See "Partition Pruning and Table Partitioning for Performance" above. **`DETACH PARTITION`** — Unhooks a partition from its parent table, turning it into an ordinary standalone table that you can archive or drop. *Note:* `DROP TABLE` on a partition still needs a brief strong lock, so "no locks" is an exaggeration, but the lock is very short compared with a large delete.

</details>

1. **Trusting query plan stability without plan pinning.** Optimizer plans can change when: statistics are updated, PostgreSQL is upgraded, `pg_statistics` vacuum runs, or parameter values change (generic vs custom plan). A query that was fast for 6 months can suddenly become slow after a routine autovacuum. For latency-critical queries, use `pg_hint_plan` or parameterized stored procedures to pin the plan.

2. **Setting `work_mem` globally without understanding the multiplication factor.** `work_mem` is allocated PER SORT/HASH operation PER QUERY PER CONNECTION. With 100 connections each running a 3-sort query: 100 × 3 × work_mem consumed. Setting `work_mem = 1GB` globally on a server with 32 GB RAM and 100 connections = potentially 300 GB needed. Set `work_mem` globally low (8-16MB) and override per-session for heavy analytical queries using `SET LOCAL work_mem = '256MB'`.

3. **Indexing foreign keys but forgetting join direction matters.** A foreign key from `orders.customer_id → customers.id` needs an index on `orders.customer_id` (for queries starting from orders). The primary key on `customers.id` is already indexed. But the reverse query — "find all customers who have no orders" — needs a different plan using a LEFT JOIN with null check. Missing the index on the FK side causes full table scans on the referencing table.

4. **Using `TRUNCATE` instead of `DELETE + VACUUM` for archiving old data, without understanding partition alternatives.** `TRUNCATE` requires an `ACCESS EXCLUSIVE` lock (blocks all reads and writes during the operation). `DELETE` + `VACUUM` avoids exclusive locks but creates dead tuples. The correct approach for large-scale archiving is: use time-based partitioning, then `DROP TABLE partition_name` (instant, no locks, no dead tuples) or `DETACH PARTITION` followed by `DROP`.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A sign in a design that suggests something deeper is wrong, like a smell in a kitchen suggesting spoiled food. It isn't a proven bug, but it deserves investigation.

**`SELECT *` in ORM models / BLOB** — Loads every column, including *BLOBs* (Binary Large OBjects: big chunks of raw data like images) and long TEXT. It blocks Index Only Scans (see "Covering Index: Eliminate Heap Access" above). **`defer`** is an ORM feature that postpones loading chosen columns until they are used.

**One global database for all microservices** — A *microservice* is a small, independent program that does one job; modern systems consist of many. Sharing one database means they all compete for the same connection pool, the same *locks* (reservations that stop conflicting changes) and the same autovacuum capacity, so one service's slow query hurts all. Better: separate databases or *schemas* (named folders of tables inside a database).

**Disabling autovacuum** — Autovacuum (see "Prerequisites" above) cleans dead tuples and refreshes statistics. Turning it off leads to **table bloat** (tables swelling with dead data) and **XID wraparound** — PostgreSQL numbers transactions with a 32-bit counter (about 4 billion) and must periodically "freeze" old rows; if it can't, the database eventually refuses writes to protect itself. Better: tune **cost delay** (how long autovacuum pauses between bits of work so it doesn't hog the disk) and **worker count** (how many cleanups run at once).

**OLAP on the primary** — *OLAP* (Online Analytical Processing) means big reporting queries that read lots of data, in contrast to OLTP's many small ones (see "Query Latency Budget" above). A long query holds an old *snapshot* (its frozen view of the data), preventing vacuum from removing old row versions, so tables bloat. Put such queries on a **read replica** (see "GitLab: 500GB Tables and Partial Index Strategy" above), with **`hot_standby_feedback=on`** (the replica tells the primary which old rows it still needs) and a generous **`max_standby_streaming_delay`** (how long the replica may delay applying changes from the primary so a running query is not cancelled).

*Note:* `hot_standby_feedback = on` stops replica queries being cancelled but makes the *primary* keep old row versions, which can reintroduce bloat there. It trades one problem for another; the trade-off should be mentioned.

**ORM-generated schema without DBA review** — A *DBA* (database administrator) is the specialist who looks after databases. ORMs tend to add an index for every foreign key and unique constraint (a *unique constraint* forbids duplicate values in a column), so a table can end up with 15+ indexes.

</details>

- **`SELECT *` in all ORM model definitions:** Fetches all columns including large BLOB/TEXT fields that are almost never needed. Prevents Index Only Scans. Add `defer` annotations or explicit field lists to ORM models for columns that are rarely needed.
- **One global database for all microservices:** All services compete for the same connection pool, same lock domain, same autovacuum budget. A slow query in one service impacts all others. Separate services into separate databases or schemas.
- **Disabling autovacuum on write-heavy tables:** A common "optimization" that avoids autovacuum I/O at the cost of unbounded table bloat, XID wraparound risk, and eventual complete system failure. Tune autovacuum parameters (cost delay, worker count) instead of disabling it.
- **Long-running analytics queries on the primary:** OLAP queries holding old snapshots block autovacuum on the primary and cause table bloat. Analytics queries belong on a read replica with `hot_standby_feedback=on` and generous `max_standby_streaming_delay`.
- **ORM-generated schema with no DBA review:** ORMs add an index for every foreign key and often add additional indexes for every unique constraint. For a table with 10 FKs and 5 unique constraints, the ORM may generate 15+ indexes. On a write-heavy table, this is a performance disaster. Review ORM-generated indexes before deploying schema changes.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — A very senior engineer who guides the design of many systems and teams. This section gives that viewpoint.

**Feedback loop** — A cycle of measure → adjust → measure again. Query tuning never finishes, because data and usage keep changing.

**Monitoring / alerting** — *Monitoring* is automatically collecting measurements (like `pg_stat_statements` numbers); *alerting* is notifying people when a measurement crosses a limit. **Weekly plan review** — Regularly checking the top queries' plans.

**Distribution shift** — The mix of data changes over time: users with 1 order versus 50,000 orders.

**Hints couple your query to a plan** — *(see "pg_hint_plan: Overriding the Optimizer" above)* Hinted plans are fixed, so a data change or PostgreSQL upgrade can leave you with a bad plan.

**`ANALYZE`, `statistics_target`, extended statistics, `random_page_cost`** — The "data-quality solutions" to try before hints: refresh stats, raise detail, add multi-column stats, tune the disk cost for your hardware (all explained above in "Core Concepts").

**Highest leverage** — The point where a small effort yields the biggest effect. 500M rows: 60 seconds versus 2 ms is a 30,000× difference. **Write amplification of 10–20×** — see "Learning Objectives" above.

**Index design cannot be automated by an ORM** — It needs knowledge of which queries run, how often, their selectivity (see "Row Count Estimation and Statistics" above) and result size.

**Query count assertion** — A test that fails if a page makes more than a set number of queries (e.g. 3). **Integration test** — An automated test that runs several parts of the system together. This catches N+1 before shipping.

**Eager loading** — see "Fixes" above. **SQL query logging in development** — Print every query while building the feature.

</details>

**Query optimization is a feedback loop, not a one-time task.**  
Statistics go stale, data distributions shift, usage patterns change, and the optimizer's choices drift. A query that was optimally planned 6 months ago may be suboptimally planned today because the ratio of users with 1 order vs 50,000 orders has shifted. Build automated monitoring: `pg_stat_statements` scraping, query latency alerting, and weekly plan reviews for the top 20 queries. This is ongoing work, not a project.

**The optimizer is almost always right — when given accurate information.**  
Before reaching for `pg_hint_plan`, exhaust all data-quality solutions: run ANALYZE, increase statistics_target, add extended statistics for correlated columns, tune `random_page_cost` for your hardware. Hints couple your query to a specific plan permanently — any future change in data distribution or PostgreSQL version may make the hinted plan catastrophically wrong. Hints are last-resort, with documented justification and a scheduled review date.

**Index design is the highest-leverage database decision.**  
A missing index on a 500M-row table causes a query to take 60 seconds instead of 2ms — a 30,000× difference. No amount of query rewriting, caching, or application optimization compensates. Conversely, an over-indexed table with 20 indexes has 10-20× write amplification — limiting write throughput and causing deployment problems when tables need to be rebuilt. The right answer requires understanding the query workload: which queries run how often, what selectivity, what result size. Index design cannot be automated by an ORM; it requires human judgment with production traffic data.

**N+1 queries are the most common performance problem, and the most preventable.**  
Every ORM supports eager loading. Every application framework has query logging. There is no technical excuse for shipping N+1 queries to production. The cause is always the same: developers testing with small datasets, where 101 queries run in 50ms and feel instant. The fix is always the same: SQL query logging in development, with a query count assertion in integration tests (assert that rendering an order list fires ≤ 3 queries). This one practice eliminates 80% of production N+1 incidents before they reach production.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review question** — A question a reviewer asks to test whether a design (or the designer's understanding) holds up. Treat each as a self-test.

**Q1 terms** — **200 million rows**; **0.5% selectivity** — the condition matches 1 row in 200 (see "Row Count Estimation and Statistics" above); **`random_page_cost = 4.0`** versus a sequential scan: see "Cost Model Parameters" and "Index Selectivity and Scan Type Decision" above. A *configuration change* alters a server setting, with no code change.

**Q2 terms** — **Estimate 500, actual 2 million**: stale statistics (see "Stale Statistics: The Root of Most Plan Disasters" above); **Nested Loop** (see "Visual Explanation: Query Execution Plan Tree" above); **root cause** — the underlying reason, not the symptom. **"Precise fix"** — the exact command (e.g. `ANALYZE`) rather than a vague answer.

**Q3 terms** — **Blog posts with their authors**: a classic N+1. An ORM at default settings uses lazy loading (see "How It Happens" above), so the answer is 1 + 1,000 = 1,001 queries.

**Q4 terms** — **Multi-tenant SaaS** — *SaaS* (Software as a Service) is software rented online; *multi-tenant* is explained in "Shopify: Multi-Tenant Query Isolation" above. **`events(id, tenant_id, user_id, event_type, created_at, properties JSONB)`** — a table with those columns; `JSONB` is a column type for JSON documents (a flexible text format of key/value pairs) stored in an efficient binary form. **5 million inserts per day** — about 58 per second on average. **Write amplification** — see above.

**Q5 terms** — `EXPLAIN` vs `EXPLAIN ANALYZE`; see "Common Beginner Mistakes" above.

**Q6 terms** — **`work_mem`**; **OOM kill** — when the machine runs out of memory the operating system's *OOM killer* terminates a large process, often PostgreSQL itself, so a "global" increase multiplied across many connections can crash the server. **Correct approach**: per-session `SET LOCAL` (see "Common Senior Engineer Mistakes" above). **Spilling to disk** — see "Systematic Reading Checklist" above.

**Q7 terms** — **Index Only Scan** (see "Covering Index: Eliminate Heap Access" above). **Visibility Map** — A compact per-table bitmap that records, for each page, whether *every* row on it is visible to every transaction (no recent changes). Because MVCC (see "Prerequisites" above) leaves several versions of rows, the index alone can't tell whether an entry is visible to your query. If the visibility map says the page is all-visible, PostgreSQL trusts the index; otherwise it must check the table page (a *heap fetch*). **Dead tuples** — updates and deletes create them, vacuum marks pages all-visible again, so heavy churn makes Index Only Scans degrade into ordinary Index Scans until vacuum runs.

**Q8 terms** — **10,000 INSERTs/second and 15 indexes** — each insert writes to the table plus 15 indexes. **Diagnose / immediate and long-term remediation** — find the cause; fix quickly (drop unused indexes) and later (redesign).

**Q9 terms** — **PgBouncer transaction vs session mode**, **`PREPARE`** — see "PgBouncer Pooling Modes" and "Generic Plans vs Custom Plans" above. The design question combines two pools: one in session mode for the part of the application that needs prepared statements and one in transaction mode for everything else.

**Q10 terms** — **30 billion media rows; 3 TB index; seeks; p99 = 4 s; sharding** — see "Instagram: Scaling PostgreSQL to 30 Billion Rows" above. Answer pattern: shard by `user_id` so each shard's index fits in RAM. *RAM* is explained in "Prerequisites" above.

</details>

1. A PostgreSQL table with 200 million rows has `random_page_cost = 4.0`. A query filtering on a column with 0.5% selectivity executes a sequential scan instead of an index scan. Why does this happen, and what configuration change would fix it without changing any application code?

2. The optimizer estimates 500 rows for a WHERE clause that actually returns 2 million rows. The resulting Nested Loop join takes 4 minutes instead of the expected 2 seconds. What is the root cause? How do you diagnose it? What is the precise fix?

3. An application uses an ORM with default settings and fetches 1,000 blog posts with their authors. How many database queries are fired? Write the ORM code change and the equivalent SQL that would fix this to a single query.

4. Design the index strategy for a multi-tenant SaaS table `events(id, tenant_id, user_id, event_type, created_at, properties JSONB)` that receives 5 million inserts per day and must support three query patterns: (a) all events for a tenant in a time range, (b) all events of a specific type for a tenant, (c) all events for a specific user in a tenant. What indexes do you create? What are the write amplification costs?

5. Explain the difference between `EXPLAIN` and `EXPLAIN ANALYZE`. Why does `EXPLAIN` alone give misleading results for performance diagnosis? What is the key piece of information `EXPLAIN ANALYZE` provides that `EXPLAIN` cannot?

6. A senior engineer proposes increasing `work_mem` from 16MB to 512MB globally because one analytics query is spilling to disk. Why might this cause an OOM kill under high concurrency, and what is the correct approach?

7. Describe the Index Only Scan optimization. What must be true for PostgreSQL to use it? What is the role of the Visibility Map in enabling Index Only Scans? How do dead tuples affect the frequency with which Index Only Scans degrade to regular Index Scans?

8. A table receives 10,000 INSERTs/second. It has 15 indexes. Engineers notice write throughput has been declining for 6 months. Diagnose the problem and propose both immediate and long-term remediation.

9. How does PgBouncer in transaction mode differ from session mode? What SQL features are broken in transaction mode, and why? Design the connection pooling architecture for an application that uses both PREPARE statements (broken by transaction mode) and needs multiplexing (provided by transaction mode).

10. An Instagram-scale social graph has 30 billion media rows, all indexed by `user_id`. A single index on `user_id` is 3TB and cannot fit in RAM. Index lookups require disk seeks → p99 = 4 seconds. Without changing the application's query structure, what architectural change achieves p99 < 10ms?

---

## Visual/Animation Specification

### Animation 1: Query Plan Tree Explorer

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Visual/animation specification** — A written description of an interactive visual aid a developer could build, not a feature that already exists.

**Interactive visualizer** — A small web page that lets you paste in text and see it drawn as a diagram you can click.

**Raw `EXPLAIN ANALYZE` text** — The plain-text output of the command (see "Learning Objectives" above).

**Collapsible tree** — A tree you can fold and unfold, hiding or showing the children of each node.

**Colour code** — *Red*: actual vs estimated rows differ by more than 10× (statistics problem, see "Visual Explanation: Query Execution Plan Tree" above). *Orange*: a sequential scan on a large table (maybe a missing index). *Yellow*: Hash Join with `Batches > 1`, i.e. spilled to disk (see "Systematic Reading Checklist" above). *Blue*: Index Scan (good). *Green*: Index Only Scan (best).

**Tooltip** — A small pop-up that appears when you click or hover. **Pie chart** — A circle divided into slices, each showing a share of the total (here, time per node). **Self-time** — see "Systematic Reading Checklist" above. **Suggestions panel** — Auto-generated advice from the detected anti-patterns (see above).

</details>

Interactive EXPLAIN ANALYZE visualizer:
- Input box: paste raw EXPLAIN ANALYZE text output
- Output: rendered as a collapsible tree with color-coded nodes
  - Red: nodes with actual/estimated row ratio > 10× (statistics problem)
  - Orange: Seq Scans on large tables (potential missing index)
  - Yellow: Hash Join with Batches > 1 (disk spill — work_mem too small)
  - Blue: Index Scans (good)
  - Green: Index Only Scans (optimal)
- Click any node: shows tooltip with explanation of what this node does and when it's a problem
- "Time breakdown" panel: pie chart of time spent in each node (self-time calculated automatically)
- "Suggestions" panel: auto-generated fixes based on the identified anti-patterns

### Animation 2: N+1 Query Visualization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Side-by-side animated comparison** — Two views shown next to each other.

**Timeline** — A horizontal axis for time, with each query drawn as a bar whose width is its duration. **N+1 pattern**: 1 wide bar (`SELECT orders`) followed by 100 narrow bars (`SELECT customers WHERE id=?`), totalling 101 queries and about 505 ms. **Fixed with JOIN**: one wide bar, 1 query, about 5 ms.

**Slider for N** — A control to vary N from 1 to 10,000. The N+1 timeline grows *linearly* (in direct proportion) while the JOIN stays almost flat.

**Toggle eager/lazy loading** — Switch the ORM between eager and lazy loading and watch the **SQL log** (the list of statements sent) update live. *Eager loading* and *lazy loading* are explained in "The N+1 Query Problem" above.

</details>

Side-by-side animated comparison:
- Left: N+1 pattern — show query timeline
  - 1 wide bar: "SELECT orders" (1 query)
  - 100 narrow bars: "SELECT customers WHERE id=?" (100 queries)
  - Timeline grows long; each small bar adds visible latency
  - Counter: "Total queries: 101, Total time: 505ms"
- Right: Fixed with JOIN — single wide bar
  - "SELECT orders JOIN customers" (1 query)
  - Counter: "Total queries: 1, Total time: 5ms"
- Control: slider for N (1 to 10,000) — watch the N+1 side's timeline grow linearly
  while the JOIN side stays flat
- Toggle ORM code between eager/lazy loading — SQL log updates in real-time

---

## Hands-On Tutorial: Query Performance Investigation

### Setup: Create a Test Database

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tutorial** — A guided, hands-on exercise to run yourself. **Test database** — A throwaway database for experiments, so mistakes can't hurt real data.

**Terminal / shell commands** — A *terminal* is a text window where you type commands. The first block (marked bash) holds commands for the *shell* (the program that reads them; "bash" is a common one). Lines starting with `#` are comments.

**Docker** — A tool that runs programs in isolated, ready-made packages called *containers*, so you can start PostgreSQL with one command without installing it. An *image* is the template (here `postgres:16`, PostgreSQL version 16); a *container* is a running instance of it.

**`docker run -d --name pg-perf -e POSTGRES_PASSWORD=secret -p 5432:5432 postgres:16`** — `run`: start a new container. `-d`: *detached*, i.e. in the background. `--name pg-perf`: call it `pg-perf`. `-e POSTGRES_PASSWORD=secret`: set an *environment variable* (a named setting passed to the program) giving the database user's password (a throwaway one for local testing only). `-p 5432:5432`: map port 5432 on your computer to port 5432 inside the container. The trailing `\` just continues the command on the next line.

**`docker exec -it pg-perf psql -U postgres -c "CREATE DATABASE perf_demo;"`** — `exec`: run a command inside the running container. `-it`: make it interactive (so you can type). `psql` is PostgreSQL's command-line client; `-U postgres` logs in as the user `postgres` (the default superuser); `-c "..."` runs one command and exits; `CREATE DATABASE perf_demo;` makes a new database. The second command adds `-d perf_demo` to open that database for interactive use.

**SQL code in this block** —
- **`CREATE EXTENSION IF NOT EXISTS pg_stat_statements;`** — see "`pg_stat_statements`: Finding the Worst Offenders" above.
- **`CREATE TABLE users ( ... )`** — make a table. **`id BIGSERIAL PRIMARY KEY`**: an auto-counting whole number that uniquely identifies each row (the *primary key*). **`email TEXT UNIQUE NOT NULL`**: text that must be filled in and no two rows may repeat it. **`country VARCHAR(2) DEFAULT 'US'`**: text of at most 2 characters, `'US'` if not provided. **`created_at TIMESTAMPTZ DEFAULT NOW()`**: date/time filled in with the current time automatically. Column types are explained in "Partition Pruning and Table Partitioning for Performance" above.
- **`user_id BIGINT NOT NULL REFERENCES users(id)`** — a *foreign key*: this column must contain an id that exists in `users`. **`NUMERIC(12,2)`**, **`INT`** (a normal whole number), **`quantity INT`**, **`price NUMERIC(10,2)`** are other column types.
- **`INSERT INTO users (email, country, name) SELECT ... FROM generate_series(1, 1000000) i;`** — add rows computed by a `SELECT`. **`generate_series(1, 1000000)`** produces the numbers 1 to 1,000,000, one per row (named `i`). **`'user' || i || '@example.com'`** — `||` glues text together: `user1@example.com`, `user2@...` and so on.
- **`CASE WHEN random() < 0.6 THEN 'US' WHEN ... ELSE 'APAC' END`** — an if/else-if chain. **`random()`** gives a random number between 0 and 1, so it picks 'US' about 60% of the time. **`(random() * 999999 + 1)::bigint`** — scale to a number from 1 to 1,000,000, then *cast* (`::bigint`) to a whole number. **`NOW() - (random() * 365)::int * INTERVAL '1 day'`** — a random date within the last year.
- **`ANALYZE;`** — refresh statistics for all tables (see "Stale Statistics: The Root of Most Plan Disasters" above).
- **Sizes** — 1M users, 5M orders, 15M items (M = million) — enough data that bad queries are visibly slow.

</details>

```bash
# Start PostgreSQL
docker run -d --name pg-perf \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 \
  postgres:16

docker exec -it pg-perf psql -U postgres -c "CREATE DATABASE perf_demo;"
docker exec -it pg-perf psql -U postgres -d perf_demo
```

```sql
-- Create test schema with performance problems built in
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Users table
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    country VARCHAR(2) DEFAULT 'US',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    name TEXT
);

-- Orders table (no indexes yet — we'll add them strategically)
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    status TEXT DEFAULT 'pending',
    total NUMERIC(12,2),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Order items
CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(id),
    product_name TEXT,
    quantity INT,
    price NUMERIC(10,2)
);

-- Generate realistic test data (1M users, 5M orders, 15M items)
INSERT INTO users (email, country, name)
SELECT 
    'user' || i || '@example.com',
    CASE WHEN random() < 0.6 THEN 'US'
         WHEN random() < 0.8 THEN 'EU'
         ELSE 'APAC' END,
    'User ' || i
FROM generate_series(1, 1000000) i;

INSERT INTO orders (user_id, status, total, created_at)
SELECT 
    (random() * 999999 + 1)::bigint,
    CASE WHEN random() < 0.4 THEN 'completed'
         WHEN random() < 0.7 THEN 'pending'
         WHEN random() < 0.9 THEN 'shipped'
         ELSE 'cancelled' END,
    (random() * 500 + 10)::numeric(12,2),
    NOW() - (random() * 365)::int * INTERVAL '1 day'
FROM generate_series(1, 5000000);

INSERT INTO order_items (order_id, product_name, quantity, price)
SELECT 
    (random() * 4999999 + 1)::bigint,
    'Product ' || (random() * 1000)::int,
    (random() * 5 + 1)::int,
    (random() * 200 + 5)::numeric(10,2)
FROM generate_series(1, 15000000);

-- Update statistics
ANALYZE;
```

### Exercise 1: Find and Fix the Slow Query

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice task. **Dashboard** — A page summarising a user's data. **`\timing on`** — A `psql` command (backslash commands aren't SQL) that prints how long each statement took.

**The query** — `SELECT o.id, ..., COUNT(oi.id) AS item_count FROM orders o LEFT JOIN order_items oi ON oi.order_id = o.id WHERE o.user_id = 42 GROUP BY ... ORDER BY o.created_at DESC;` — for one user (42), list each order with how many items it has, newest first. `LEFT JOIN` keeps orders with no items; `COUNT` counts items; `GROUP BY` makes one row per order. (See "Reading EXPLAIN ANALYZE" and "Real EXPLAIN ANALYZE Diagnosis" above.)

**What to look for** — A Seq Scan and a large `Rows Removed by Filter` (see "Visual Explanation: Query Execution Plan Tree" above).

**The fix** — **`CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders (user_id, created_at DESC);`** — index by user then newest-first date. **`CREATE INDEX CONCURRENTLY idx_order_items_order_id ON order_items (order_id);`** — index the join column so each order's items are found quickly. `CONCURRENTLY`: see "Production Considerations" above. Then re-run `EXPLAIN (ANALYZE, BUFFERS)` and compare.

</details>

```sql
-- Slow query: user dashboard (find all orders for a user with their items)
\timing on

-- Run this query and measure time:
SELECT o.id, o.status, o.total, o.created_at,
       COUNT(oi.id) as item_count
FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = 42
GROUP BY o.id, o.status, o.total, o.created_at
ORDER BY o.created_at DESC;

-- Record the time. Then examine the plan:
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.id, o.status, o.total, o.created_at,
       COUNT(oi.id) as item_count
FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = 42
GROUP BY o.id, o.status, o.total, o.created_at
ORDER BY o.created_at DESC;

-- Identify: Is there a Seq Scan? How many rows removed by filter?

-- Fix: Add appropriate index
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders (user_id, created_at DESC);
CREATE INDEX CONCURRENTLY idx_order_items_order_id ON order_items (order_id);

-- Rerun and compare
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.id, o.status, o.total, o.created_at,
       COUNT(oi.id) as item_count
FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = 42
GROUP BY o.id, o.status, o.total, o.created_at
ORDER BY o.created_at DESC;
```

### Exercise 2: Find Top Queries with pg_stat_statements

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Reset then workload** — `pg_stat_statements_reset()` clears the records (see "`pg_stat_statements`: Finding the Worst Offenders" above). The next block *simulates* application traffic.

**`DO $$ ... $$;`** — An *anonymous code block* in PostgreSQL's procedural language (PL/pgSQL): lets you run a small program inside the database without saving it. The `$$` marks the start and end of the block's text. **`DECLARE i int;`** — create a variable `i`. **`BEGIN ... END`** — the program body. **`FOR i IN 1..100 LOOP ... END LOOP;`** — repeat 100 times. **`PERFORM ...`** — run a query and throw away its result (`SELECT` is not allowed inside such a block unless the result is used). Inside the loop it looks up orders for a random user, finds a random user by e-mail, and counts pending orders from the last 30 days (`COUNT(*)` counts rows).

**Reading results** — `WHERE query NOT LIKE '%pg_stat%'` hides the tool's own queries. `round(total_exec_time::numeric, 0)` rounds to whole milliseconds (`::numeric` is a cast; see "Detection" above). Top 10 by total time.

</details>

```sql
-- Enable tracking (requires pg_stat_statements in postgresql.conf)
-- For this demo, reset and then run several queries:
SELECT pg_stat_statements_reset();

-- Simulate application workload:
DO $$
DECLARE i int;
BEGIN
  FOR i IN 1..100 LOOP
    PERFORM * FROM orders WHERE user_id = (random() * 999999)::int LIMIT 10;
    PERFORM * FROM users WHERE email = 'user' || (random() * 999999)::int || '@example.com';
    PERFORM COUNT(*) FROM orders WHERE status = 'pending' AND created_at > NOW() - INTERVAL '30 days';
  END LOOP;
END $$;

-- Find top queries by total time:
SELECT 
    calls,
    round(total_exec_time::numeric, 0) AS total_ms,
    round(mean_exec_time::numeric, 2) AS avg_ms,
    rows,
    LEFT(query, 100) AS query_preview
FROM pg_stat_statements
WHERE query NOT LIKE '%pg_stat%'
ORDER BY total_exec_time DESC
LIMIT 10;
```

### Exercise 3: Covering Index for Index-Only Scan

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Dashboard summary (called 10K times/day)** — `SELECT user_id, status, COUNT(*), SUM(total) FROM orders WHERE created_at > NOW() - INTERVAL '30 days' GROUP BY user_id, status;` — for the last 30 days, count and total orders per (user, status). **10K** = ten thousand.

**What to check** — Whether the plan says Index Scan or Index Only Scan and the **`Heap Fetches: N`** line (how many times it had to go to the table). See "Covering Index: Eliminate Heap Access" above.

**The covering index** — **`CREATE INDEX CONCURRENTLY idx_orders_covering_summary ON orders (created_at) INCLUDE (user_id, status, total);`** — key is `created_at` (to find the recent range) and `user_id, status, total` ride along, so the query never touches the table. Expect `Index Only Scan` and `Heap Fetches: 0` (provided the table has been vacuumed recently, because Index Only Scans rely on the *visibility map* described in "Architecture Review Questions" above).

</details>

```sql
-- Query: Dashboard summary (called 10K times/day)
EXPLAIN (ANALYZE, BUFFERS)
SELECT user_id, status, COUNT(*), SUM(total)
FROM orders
WHERE created_at > NOW() - INTERVAL '30 days'
GROUP BY user_id, status;

-- Note: Index Scan vs Index Only Scan
-- "Heap Fetches: N" — how many times it had to go to the heap

-- Create covering index:
CREATE INDEX CONCURRENTLY idx_orders_covering_summary
ON orders (created_at)
INCLUDE (user_id, status, total);

-- Rerun: should show "Index Only Scan" and "Heap Fetches: 0"
EXPLAIN (ANALYZE, BUFFERS)
SELECT user_id, status, COUNT(*), SUM(total)
FROM orders
WHERE created_at > NOW() - INTERVAL '30 days'
GROUP BY user_id, status;
```

### Exercise 4: Partial Index Efficiency

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Index sizes** — **`pg_size_pretty(pg_relation_size(indexrelid))`** shows an index's size in readable form (see "Index Bloat and Maintenance Overhead" above). **`ORDER BY ... DESC`** — largest first.

**The partial index** — **`CREATE INDEX CONCURRENTLY idx_orders_pending_created ON orders (created_at DESC) WHERE status = 'pending';`** — indexes only pending orders (see "Partial Index: Index Only the Rows You Query" above). Then compare sizes; the partial one should be a fraction of the full ones. Finally `EXPLAIN (ANALYZE)` on `... WHERE status = 'pending' AND created_at > NOW() - INTERVAL '7 days' ORDER BY created_at DESC LIMIT 50` should show `Index Scan using idx_orders_pending_created`.

*Note:* in PostgreSQL's real `pg_stat_user_indexes` view the columns are named `relname` (table) and `indexrelname` (index), not `tablename` and `indexname` as the chapter's queries write, so those two queries would fail as written; `pg_indexes` does use `tablename` and `indexname`. Also, with the setup's generator, 'pending' ends up being about 18% of orders (60% × 30%), not the "~30%" in the comment.

</details>

```sql
-- Count index sizes
SELECT indexname, 
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE tablename = 'orders'
ORDER BY pg_relation_size(indexrelid) DESC;

-- Most queries only care about 'pending' orders:
-- Create partial index (much smaller!)
CREATE INDEX CONCURRENTLY idx_orders_pending_created
ON orders (created_at DESC)
WHERE status = 'pending';

-- Compare sizes:
SELECT indexname,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE tablename = 'orders'
ORDER BY pg_relation_size(indexrelid) DESC;
-- idx_orders_pending_created should be ~30-40% of full index size
-- (pending is ~30% of rows)

-- Verify it's used:
EXPLAIN (ANALYZE)
SELECT * FROM orders 
WHERE status = 'pending' AND created_at > NOW() - INTERVAL '7 days'
ORDER BY created_at DESC LIMIT 50;
-- Should show: Index Scan using idx_orders_pending_created
```

---

## Exercises

### Conceptual Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual** — About understanding ideas rather than building something.

**Cost model (Ex. 1)** — Sequential scan 100,000 units with `seq_page_cost=1.0`. Index scan for 2% selectivity: 200,000 rows × `random_page_cost`. (a) 4.0 → 800,000 (loses to the 100,000 sequential scan). (b) 1.1 → 220,000 (still loses). See "Index Selectivity and Scan Type Decision" above. *Selectivity* — fraction of rows matched; *HDD default / SSD correct setting* — see "Cost Model Parameters" above.

**N+1 identification (Ex. 2)** — **Django view** — a function that builds a web page. **ForeignKey** — a model field pointing to another model's row. **Number of queries** — 1 (posts) + 50 (each author) + 50 (each comment count) = 101. **Optimized call** — `Post.objects.select_related('author').annotate(num_comments=Count('comment'))` (`select_related` JOINs authors; `annotate(Count(...))` counts comments in SQL). See "Fixes" above.

**Index column order (Ex. 3)** — **`tenant_id = 42 AND event_type = 'purchase' AND created_at > '2024-01-01'`** — two equality conditions and one range condition. *Optimal order* — equality columns first, range last: `(tenant_id, event_type, created_at)`. **Index entries scanned** — the number of index entries the database must read; with equalities first the matching entries form a contiguous slice (see "Composite Index: Column Order Matters" above). **Tenant** — see "Shopify: Multi-Tenant Query Isolation" above.

**Stale statistics impact (Ex. 4)** — **Distinct user_id values** — 10,000 different values over 1,000,000 rows means the optimizer assumes about 100 rows per user (1,000,000 / 10,000). The user with 9,000,000 rows is *not* in the statistics, so the estimate is ~100 (or fewer), whereas the real count is 9,000,000. It chooses an index scan / nested-loop style plan good for 100 rows, whereas a sequential scan (reading most of the table) is optimal. **Batch import** — see "Stale Statistics" above.

**`work_mem` calculation (Ex. 5)** — 128 GB RAM, `max_connections = 200`, 3 steps per query, `work_mem = 64MB`. Maximum = 200 × 3 × 64 MB = 38,400 MB ≈ 37.5 GB, which is below 128 GB but a big share of it, and it ignores `shared_buffers` and the operating system's needs. See "Common Senior Engineer Mistakes" above. **GB / MB** — gigabytes / megabytes (1 GB = 1,024 MB).

</details>

1. **Cost model:** A table has 10 million rows. Sequential scan cost = 100,000 units (seq_page_cost=1.0). An index scan for a 2% selectivity query uses random I/O: 200,000 rows × random_page_cost. What is the index scan cost with (a) random_page_cost=4.0 (HDD default)? (b) random_page_cost=1.1 (SSD correct setting)? Which plan does the optimizer choose in each case?

2. **N+1 identification:** A Django view renders a table of 50 blog posts, each showing the post title, author name, and number of comments. The ORM models are: Post (ForeignKey to User as author), Comment (ForeignKey to Post). Without any select_related/prefetch_related, how many database queries does this view generate? Write the optimized Django ORM call.

3. **Index column order:** A query is: `WHERE tenant_id = 42 AND event_type = 'purchase' AND created_at > '2024-01-01'`. You can create ONE composite index. What is the optimal column order and why? How does column order affect the number of index entries scanned?

4. **Stale statistics impact:** A table has 1 million rows. Statistics show 10,000 distinct `user_id` values. A batch import adds 9 million rows all from ONE new user_id (user 999999 has 9M rows). Statistics are not updated. A query `WHERE user_id = 999999` is planned. What row count does the optimizer estimate? What is the actual row count? What plan does the optimizer choose vs what plan is optimal?

5. **work_mem calculation:** A server has 128 GB RAM. PostgreSQL has `max_connections = 200`. A complex query uses 3 sort/hash operations. If `work_mem = 64MB`, what is the maximum memory PostgreSQL might use for sort/hash operations alone? Is this safe?

### Architecture Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture exercise** — A design problem with no single right answer; you justify choices.

**Time-series index strategy (Ex. 1)** — **`metrics (sensor_id, timestamp, value)`**: sensor readings. **1 million inserts per minute** ≈ 16,700 per second. **Three query patterns** — (a) last 24 h for one sensor → composite index `(sensor_id, timestamp DESC)`; (b) *latest reading per sensor* → needs an index that supports "latest per group" (such as that same index with `DISTINCT ON`, or a small separate "latest values" table); (c) aggregate over all sensors in a time range → a BRIN index on `timestamp` (see "Index Strategy Decision Matrix" above), or partitioning by time. **Write amplification cost** — each added index multiplies the work of every insert.

**Sharding decision (Ex. 2)** — **`product_reviews`**, 10 billion rows, 50 million new per day, queries `WHERE product_id = ?`. **800 GB** B-tree won't fit in RAM. Solution ideas: shard or partition by `product_id` (hash), so that each part's index fits in memory (see "Instagram: Scaling PostgreSQL to 30 Billion Rows" above; *hash partitioning* spreads rows by a hash of the key). **p99 < 50 ms** — the target latency for the slowest 1%. **Without hardware upgrades** — a design change only.

**Connection pool design (Ex. 3)** — 5,000 RPS × 0.015 s = 75 busy connections on average (Little's Law). **10 pods** (copies of the service; see "Scenario 2: Connection Pool Exhaustion Under Load Spike" above), a 32-core PostgreSQL with `max_connections = 500`. Decide the number of PgBouncer instances, pool sizes (`default_pool_size`), HikariCP settings per pod, and the **failover strategy** (what happens when the primary or a PgBouncer dies: a standby takes over; clients reconnect and retry).

</details>

1. **Index strategy for time-series:** A `metrics` table stores sensor readings: `(sensor_id, timestamp, value)`. It receives 1 million inserts per minute and is queried with: (a) last 24h readings for a specific sensor, (b) all sensors' last reading (1 reading per sensor), (c) aggregate over all sensors in a time range. Design indexes for all three patterns. What is the write amplification cost?

2. **Sharding decision:** An e-commerce platform has a `product_reviews` table with 10 billion rows, growing at 50 million/day. Queries are always `WHERE product_id = ?` (with various sort/filter combinations). A full B-tree index on product_id is 800GB and doesn't fit in RAM. Design a solution that achieves p99 < 50ms for these queries without hardware upgrades.

3. **Connection pool design:** A microservice handles 5,000 RPS with average query latency of 15ms. It runs 10 pods (Kubernetes). PostgreSQL is a single 32-core server with `max_connections = 500`. Design the complete connection pooling architecture: number of PgBouncer instances, pool sizes per service, HikariCP settings per pod, and the failover strategy.

### Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative** — Involving calculations.

**Index write amplification (Ex. 1)** — **50,000 INSERTs/second, 8 indexes, 0.02 ms per index per row, 95% reads / 5% writes**. (a) total write work per second; (b) after removing 5 indexes; (c) the point at which index maintenance becomes the write-throughput bottleneck. **ms** = millisecond (see "Why This Matters" above).

**Query time budget (Ex. 2)** — **p99 SLA of 500 ms** — an *SLA* (Service Level Agreement) is a promised performance level; here, 99% of calls must finish within 500 ms. **p50** = the median (half of requests are faster). Network 5 ms + logic 20 ms + serialization 5 ms + the database time. "Latency budget": see "Query Latency Budget" above.

</details>

1. **Index write amplification:** A table receives 50,000 INSERTs/second. It currently has 8 indexes. Each index add takes 0.02ms per row. Queries are currently 95% reads, 5% writes. (a) How much total write work is done per second? (b) If the team removes 5 unused indexes, what is the new write work? (c) At what point does index maintenance become the write throughput bottleneck?

2. **Query time budget:** An API endpoint has a p99 SLA of 500ms. The breakdown: network 5ms, application logic 20ms, serialization 5ms. Currently the DB query takes p99=600ms (causing SLA breach). After adding a covering index, the query takes p50=2ms and p99=25ms. Now what is the API endpoint p99?

### Solutions to Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solutions** — The worked answers.

**Exercise 1 — write operations** — (a) 1 heap write + 8 index writes = 9 per insert; 50,000 × 9 = 450,000 write operations per second. Index maintenance time per insert is 0.02 ms × 8 = 0.16 ms. (b) With 3 indexes left, 50,000 × (1 + 3) = 200,000 per second, a 55% reduction ((450,000 − 200,000) / 450,000 ≈ 55.6%). (c) Each insert must finish in 1/50,000 s = 20 µs (a microsecond is a millionth of a second) = 0.020 ms to sustain the target rate, but 0.16 ms of index work per insert means at most 1 / 0.00016 s = 6,250 inserts/second, about 8× below target. **Bottleneck** — the part that limits overall speed (see "Why This Matters" above).

*Note:* the 6,250 figure treats the index work as running one insert at a time on a single worker. Real databases run many inserts concurrently across cores, so actual limits are higher; the calculation is a simple model.

**Exercise 2 — SLA** — Before: 5 + 20 + 600 + 5 = 630 ms > 500 ms, the SLA is violated (✗ is a cross). After: 5 + 20 + 25 + 5 = 55 ms, well within SLA (✓ is a tick). The covering index cut database time 600 → 25 ms = 24×. (*Covering index*: see "Covering Index: Eliminate Heap Access" above.) *Note:* adding component p99s is a conservative estimate; a real end-to-end p99 is usually somewhat lower than the sum, because the slowest cases rarely coincide in all steps.

</details>

**Exercise 1 — Index write amplification:**
- (a) Total write work: 50,000 INS/s × (1 heap write + 8 index inserts) = 50,000 × 9 = 450,000 write operations/second. Time per insert: 0.02ms × 8 = 0.16ms in index maintenance + heap write time.
- (b) After removing 5 indexes (3 remain): 50,000 × (1 + 3) = 200,000 write operations/second. **55% reduction in write work.**
- (c) Bottleneck occurs when index maintenance time equals available write time: at 50,000 INSERT/s, each insert must complete in 1/50,000 = 20µs = 0.020ms. With 8 indexes at 0.02ms each = 0.16ms per insert total. The inserts cannot sustain 50,000/s with 8 indexes; effective throughput = 1/(0.160ms) = **6,250 inserts/second maximum** — 8× slower than without indexes.

**Exercise 2 — Query time budget:**
- Before fix: API p99 = 5ms (network) + 20ms (logic) + 600ms (DB) + 5ms (serial) = 630ms > 500ms SLA ✗
- After fix: API p99 = 5ms + 20ms + 25ms (DB p99) + 5ms = **55ms** — well within 500ms SLA ✓
- The covering index reduced DB contribution from 600ms to 25ms = **24× improvement, SLA now met**

---

## Interview Questions

### Beginner Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Typical questions an employer might ask to test understanding. Treat them as self-tests.

**Index** — A sorted lookup structure that lets the database find rows without reading the whole table (see "Prerequisites" above); it speeds up queries because it replaces a full read with a few page reads.

**Sequential scan vs index scan** — Reading every row versus jumping through an index. PostgreSQL prefers the index when few rows match (roughly < 5–15%) and the sequential scan when many do (see "Index Selectivity and Scan Type Decision" above).

**N+1 query problem** — One query for a list plus N queries for each item's details; the fix is a JOIN, batch `IN` query or eager loading (see "The N+1 Query Problem" above).

**`EXPLAIN ANALYZE` vs `EXPLAIN`** — The first runs the query and shows real timings and row counts (see "Common Beginner Mistakes" above).

**Connection pool** — A set of reusable open database connections lent to requests, because opening one is slow (see "Connection Pool Engineering" above).

</details>

1. What is an index and why does it speed up queries?
2. What is the difference between a sequential scan and an index scan? When does PostgreSQL prefer each?
3. What is the N+1 query problem and how do you fix it?
4. What does `EXPLAIN ANALYZE` tell you that `EXPLAIN` alone does not?
5. What is a connection pool and why is it necessary?

### Senior Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior** — Experienced engineer level.

**Cost-based optimizer and `pg_statistic`** — see "The Cost-Based Optimizer: How It Makes Decisions" and "Row Count Estimation and Statistics" above. **Stale statistics** — leads to wrong row estimates and wrong plans.

**`WHERE user_id = ? AND status IN ('active', 'pending') AND created_at > ?`** — An *equality* on `user_id`, a *set membership* (`IN`) on `status` and a *range* on `created_at`. Think about column order (equality first, range last; see "Composite Index: Column Order Matters" above), selectivity and write amplification. `?` marks a parameter.

**Identify resource-hungry queries** — Walk through the four `pg_stat_statements` queries (total time, most called, variance, I/O; see "`pg_stat_statements`: Finding the Worst Offenders" above).

**Sequential scan despite an index** — Possible reasons: the query matches a large fraction of rows; stale statistics; `random_page_cost` too high; the condition wraps the column in a function (an expression index is needed); a data-type mismatch; a very small table. See Sections 1–3 above.

**Covering index vs Index Only Scan** — A covering index contains all columns the query needs; an Index Only Scan can be used when all needed columns are in the index and the table's pages are marked all-visible (the *visibility map*; see "Architecture Review Questions" above).

</details>

1. Explain how PostgreSQL's cost-based optimizer uses `pg_statistic` data. What happens when statistics are stale?
2. Design indexes for a query: `WHERE user_id = ? AND status IN ('active', 'pending') AND created_at > ?`. Consider selectivity and write amplification trade-offs.
3. How do you identify which queries are consuming the most database resources in production? Walk through the `pg_stat_statements` queries you would run.
4. A query uses a sequential scan despite an index existing on the filtered column. Name three possible reasons and how you would diagnose each.
5. What is a covering index? Under what conditions does PostgreSQL use an Index Only Scan vs a regular Index Scan?

### Staff Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A senior-plus engineer who leads technical work across several teams.

**100× slower after a batch import** — The classic stale-statistics story (see "Scenario 1: Stale Statistics → Catastrophically Wrong Plan → Production Outage" above). Confirm with `EXPLAIN ANALYZE` (compare estimated and actual rows), fix with `ANALYZE`.

**Which indexes to drop** — Use `pg_stat_user_indexes.idx_scan` to find unused ones, wait a representative period, then `DROP INDEX CONCURRENTLY` (see "Index Bloat and Maintenance Overhead" above).

**PgBouncer + HikariCP design** — 3,000 RPS × 0.015 s ≈ 45 connections busy; 20 pods; 16-core PostgreSQL (so about 32 backends at most by the `cores × 2` rule). Justify each number with Little's Law and the PostgreSQL limits (see "Optimal Pool Size Formula" above).

**Partial vs covering index** — A *partial* index filters rows (smaller; only useful for queries repeating the filter). A *covering* index adds columns (enables Index Only Scan). Examples: partial for "only active builds"; covering for a hot query reading three columns (see their sections above).

</details>

1. Walk through diagnosing a query that suddenly became 100× slower after a large batch data import. What is the root cause, what tool do you use to confirm it, and what is the fix?
2. Explain write amplification from over-indexing. A table has 15 indexes and receives 10K writes/second. How do you determine which indexes to drop? What is the process?
3. Design the connection pooling architecture (PgBouncer + HikariCP) for a Java service at 3,000 RPS with 15ms avg query latency, running 20 pods, with a 16-core PostgreSQL server. Justify every size.
4. Explain the difference between a partial index and a covering index. Give a concrete use case for each where the other type would be insufficient.

### Principal Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal** — The most senior individual-contributor level, expected to set direction.

**Instagram-scale design** — Shard by `user_id` (see "Instagram: Scaling PostgreSQL to 30 Billion Rows" above). **p99 < 10 ms** — see "Index Bloat and Maintenance Overhead" above for p99.

**Power tenant / statistics skew** — One tenant with 500M rows against 10K for typical ones distorts the optimizer's average-based estimates, because statistics describe the whole table. Index with `tenant_id` first (see "Shopify: Multi-Tenant Query Isolation" above), possibly use extended statistics (see "Extended Statistics for Correlated Columns" above), and isolate the big tenant. **Resource governance** — *Noisy neighbour* means one tenant consuming shared capacity at others' expense; controls include per-tenant `statement_timeout`, connection limits and rate limits (caps on how many requests are allowed per time).

**`pg_hint_plan` vs root-cause fixes** — Hints are quick but brittle; root-cause fixes (statistics, indexes) are durable. **5-year horizon** — think about maintenance as data and software versions change (see "pg_hint_plan: Overriding the Optimizer" above).

**Monitoring system design** — Which views to read: **`pg_stat_statements`**, **`pg_stat_user_indexes`** (see above), **`pg_stat_bgwriter`** (counters from the *background writer*, a process that writes modified cached pages to disk ahead of time, so you can see disk-write pressure), **`pg_locks`** (a view of all locks currently held or awaited, to spot blocking). *Alert thresholds* — values that trigger notifications. *Automated remediation* — scripts that fix problems automatically (e.g. kill long idle-in-transaction sessions); deciding where automation is safe is part of the exercise.

</details>

1. Instagram has a 30-billion-row media table. A B-tree index on `user_id` is 3TB and doesn't fit in RAM. The p99 for user media lookups is 4 seconds. Without changing the application's query structure, design an architecture that achieves p99 < 10ms. Justify each component.
2. A multi-tenant SaaS has 10,000 tenants in shared tables. One power tenant has 500M rows (vs 10K for typical tenants). How does this affect query planning (statistics skew)? What index strategy prevents other tenants' queries from being impacted? How do you prevent one tenant's queries from consuming all database resources?
3. Explain the trade-off between using `pg_hint_plan` to stabilize a query plan vs fixing the root cause (statistics, index design). Under what circumstances is each appropriate? What are the maintenance risks of each approach at a 5-year time horizon?
4. Design a comprehensive database performance monitoring system: what metrics to collect (from `pg_stat_statements`, `pg_stat_user_indexes`, `pg_stat_bgwriter`, `pg_locks`), what alert thresholds, and what automated remediation actions (if any) you would implement.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter. Every term below was explained in earlier sections; this block recaps them.

**Optimizer needs accurate information** — The cost-based optimizer chooses plans from estimated costs; it needs fresh statistics and a correct cost model for your hardware (see "The Cost-Based Optimizer: How It Makes Decisions" above). **`ANALYZE`** refreshes statistics. **`random_page_cost = 1.1`** on SSD (see "Cost Model Parameters" above).

**Index design highest leverage** — A missing index can mean 2 ms versus 60 s (30,000×) on 500M rows; over-indexing causes 10–20× write amplification. **Partial indexes** for low-cardinality filters, **expression indexes** for function-wrapped columns, **covering indexes** for Index Only Scans, **composite indexes** with equality columns before range columns (see "Index Design: Right Type for the Right Query" above). **Cardinality** — number of distinct values (see "Index Strategy Decision Matrix" above).

**N+1** — An ORM fetching N parents then N children; fix with eager loading, batch `IN` loading, or explicit SQL; detect with query logging and `pg_stat_statements` call counts.

**Connection pools** — **`pool_size = max_RPS × avg_latency_seconds`** (Little's Law). *Over-pooling* → context switching and cache thrashing; *under-pooling* → exhaustion and queuing. **PgBouncer transaction mode** multiplexes thousands of app connections onto tens of backends, correct for stateless web APIs (see "Connection Pool Engineering" above).

</details>

Query optimization is the discipline of ensuring the PostgreSQL cost-based optimizer has accurate information (fresh statistics, correct cost model for your hardware) and the right physical structures (appropriate indexes) to generate optimal execution plans.

The optimizer is a cost-based search engine: it estimates rows using `pg_statistic` histograms, assigns costs using a hardware-calibrated model, and selects the cheapest plan. When statistics are stale, estimates diverge from reality by orders of magnitude, causing catastrophically wrong plan choices. `ANALYZE` is the fix. `random_page_cost = 1.1` is mandatory on SSD storage — the default value systematically avoids index scans that would be correct on modern hardware.

Index design is the highest-leverage database optimization. A missing index causes a 30,000× performance difference (2ms vs 60s on a 500M-row table). Over-indexing causes 10-20× write amplification, limiting write throughput. The correct index strategy requires knowing the query workload: partial indexes for low-cardinality filters, expression indexes for function-wrapped columns, covering indexes for Index-Only Scan eligibility, and composite indexes with equality columns before range columns.

The N+1 query problem — an ORM fetching N parent records then N individual child queries — is the most common application-level performance bug. It is entirely preventable with eager loading (JOIN), batch loading (IN clause), or explicit SQL. Detection requires SQL query logging with production-representative data volumes and `pg_stat_statements` monitoring for queries with very high call counts.

Connection pool sizing follows Little's Law: `pool_size = max_RPS × avg_latency_seconds`. Over-pooling (too many connections) causes PostgreSQL context switch overhead and cache thrashing. Under-pooling causes connection exhaustion and queuing. PgBouncer in transaction mode is the correct architecture for stateless web APIs, multiplexing thousands of application connections onto tens of PostgreSQL backends.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — A checklist of what you should be able to explain in your own words. If any item is unclear, revisit its section.

**EXPLAIN ANALYZE interpretation** — Find the dominant cost node; read estimated versus actual rows; spot sequential scans that need indexes; detect disk spills from `Batches > 1`; compute self-time per node as parent time minus child times (see "Systematic Reading Checklist" above).

**Statistics and plan stability** — The optimizer's quality depends on accurate `pg_statistic`; detect stale statistics by estimate/actual divergence; `random_page_cost = 1.1` for SSD.

**Index type selection** — B-tree vs partial vs expression vs covering; equality-before-range in composite indexes; the write-amplification cost of each index.

**N+1 detection and fix** — via `pg_stat_statements` (high call count, simple `WHERE`), ORM lazy loading as the cause, and three fix patterns (JOIN, batch `IN`, explicit SQL).

**Connection pool mathematics** — Little's Law for sizing; why over-pooling hurts; PgBouncer transaction-mode multiplexing; the difference between *pool exhaustion* (requests waiting for a connection and hitting a connection timeout) and *database saturation* (the database itself is busy, so queries are slow).

**`pg_stat_statements` analysis** — Four views: top by total time, top by calls, high variance, high I/O; each reveals a different class of problem.

</details>

- **EXPLAIN ANALYZE interpretation:** How to identify the dominant cost node, read row estimate vs actual divergence, recognize sequential scans that need indexes, detect disk spills from Batches > 1, and calculate self-time per node from parent vs child times
- **Statistics and plan stability:** Why the optimizer's quality is entirely dependent on `pg_statistic` accuracy, how to detect stale statistics via row estimate divergence, and why `random_page_cost = 1.1` is the most impactful single tuning change on SSD storage
- **Index type selection:** When to use B-tree vs partial vs expression vs covering indexes, the mandatory column ordering rule (equality before range in composite indexes), and the write amplification cost of each additional index
- **N+1 query detection and fix:** How to identify N+1 via `pg_stat_statements` (high call count, simple WHERE clause), how ORM lazy loading causes it, and the three fix patterns (JOIN, batch IN, explicit SQL)
- **Connection pool mathematics:** Little's Law application to pool sizing, why over-pooling degrades PostgreSQL performance, PgBouncer transaction mode multiplexing, and the difference between pool exhaustion (connection timeout) and database saturation (slow query)
- **pg_stat_statements analysis:** The four key query views (top by total time, top by calls, high variance, high I/O) and how each identifies a different class of performance problem

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 33 — Security Engineering** — The next chapter in the curriculum. **Security engineering** — Designing systems so that attackers cannot misuse them and so only the right people can do the right things. Every term below is new, so each gets a plain definition.

**Performance engineering tier** — The group of chapters about speed: edge architecture (serving users from locations near them), query optimization (this chapter), caching and replication (earlier chapters).

**Authentication vs authorization** — *Authentication* proves *who you are* (logging in). *Authorization* decides *what you may do* once you are known (can you read this file?).

**Identity / access** — Identity is "who a user or service is"; access decisions allow or deny actions.

**Zero-trust** — A security approach that trusts nothing automatically, not even machines inside the company network: every request is checked each time. **BeyondCorp** — Google's well-known implementation of this idea.
- *Analogy:* instead of one guard at the front gate, every door inside the building checks your badge.

**Microservices architecture** — A system made of many small independent services (see "Architecture Smells" above); security must cover traffic between them.

**OAuth2** — A standard that lets one app act on your behalf with another service *without* receiving your password (the "Sign in with Google" style of delegation). It issues *tokens*: short-lived digital passes. Its **flows** (step-by-step procedures) include:
- **Authorization Code + PKCE** — the safe flow for apps run by users, such as mobile apps; *PKCE* (Proof Key for Code Exchange, pronounced "pixie") stops attackers from stealing the temporary code in transit.
- **Client Credentials** — for servers talking to servers, where no human is present.
- **Device Flow** — for devices with no keyboard, such as a TV, where you approve on your phone.

**OIDC (OpenID Connect)** — A layer on top of OAuth2 that adds *login*: it tells the app who the user is.

**JWT (JSON Web Token)** — A compact, signed token containing claims (facts such as the user's id and expiry time). The receiver checks the signature to trust it. **Validation vulnerabilities** — **algorithm confusion** (tricking the checker into using the wrong signing algorithm), **key confusion** (using the wrong key to verify), and **`aud` / `iss` bypass** (`aud` = audience, who the token is for; `iss` = issuer, who created it; skipping those checks lets tokens meant for one service work on another).

**Session management at scale** — Keeping track of who is logged in (the *session*) across many servers.

**RBAC / ABAC** — **Role-Based Access Control**: permissions come from roles ("admin", "viewer"). **Attribute-Based Access Control**: decisions use many attributes (department, time of day, device, data sensitivity) and are more flexible.

**OPA (Open Policy Agent)** — A tool where access rules ("policies") are written as code and enforced consistently across many services (*distributed policy enforcement*).

**Secrets management** — Safely storing and delivering sensitive values like passwords and API keys (*API*: an interface for programs, see "Step-by-Step Execution: Diagnosing a Slow Query in Production" above). **HashiCorp Vault** and **AWS Secrets Manager** — products that store secrets securely; **rotation** — automatically replacing secrets on a schedule so a leaked one stops working.

**Supply chain security** — Protecting everything your software depends on and everything involved in building it (other people's libraries, build tools) from tampering. **SLSA** ("salsa", Supply-chain Levels for Software Artifacts) — a framework of levels for how trustworthy a build process is. **SBOM** (Software Bill of Materials) — a list of every component inside a piece of software, like an ingredients label. **Container image signing with Sigstore** — a *container image* is a packaged application (see "Setup: Create a Test Database" above); *signing* attaches a digital signature proving who built it; Sigstore is an open-source service to do that easily.

**Security incident response lifecycle** — The stages for handling an attack: prepare, detect, contain, remove the cause, recover, and learn from it afterwards.

**Okta's 2023 breach / Log4Shell** — Real incidents used as case studies. *Okta* is an identity-login company that suffered a breach in 2023. *Log4Shell* (2021) was a severe flaw in *Log4j*, a very widely used Java logging library, which let attackers run their own code on servers; it showed how a hidden dependency can affect millions of systems.

**Resilience** — The ability to keep working or recover quickly when something goes wrong or is attacked.

</details>

**Chapter 33 — Security Engineering: Authentication, Authorization, and Zero-Trust at Scale**

Having completed the performance engineering tier (edge architecture, query optimization, caching, replication), Chapter 33 addresses the security foundation that every system requires: how identity is established, how access decisions are made, and how trust is distributed across a microservices architecture. We will examine authentication mechanisms — OAuth2 and OIDC flows (Authorization Code + PKCE, Client Credentials, Device Flow), JWT structure and validation vulnerabilities (algorithm confusion, key confusion, aud/iss bypass), and session management at scale. We will design role-based access control (RBAC) and attribute-based access control (ABAC) systems, implement Open Policy Agent (OPA) for distributed policy enforcement, and analyze the zero-trust network model (BeyondCorp). We will cover secrets management (HashiCorp Vault, AWS Secrets Manager, rotation strategies), supply chain security (SLSA, SBOM, container image signing with Sigstore), and the security incident response lifecycle. Real-world examples from Okta's 2023 breach and the Log4Shell vulnerability illustrate how security architecture decisions translate to resilience against real-world attacks.
