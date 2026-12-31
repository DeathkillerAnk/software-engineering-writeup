# Chapter 13 — NoSQL Databases: Cassandra, MongoDB, and DynamoDB

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 13. It builds on earlier chapters, but the boxes in each section re-explain every term so you can read it on its own.

**Database** — A program whose whole job is to store information (customers, orders, messages, sensor readings) safely on disk and let other programs ask for it quickly.
- *Analogy:* a huge, very well-organised filing cabinet with a clerk who can fetch or update any folder in milliseconds.
- *Example:* when you log in to a shopping site, the site asks its database "give me the record for this email address".

**NoSQL** — A family of databases that deliberately do *not* follow the classic table-and-JOIN style of "SQL" databases (SQL is explained just below). The name is often read as "Not Only SQL". NoSQL databases give up some conveniences in exchange for being able to spread across many computers and handle enormous amounts of data. The title of this chapter names three of them: Cassandra, MongoDB and DynamoDB.

**Advanced** — A difficulty label meaning the ideas go into fine detail that even many working programmers do not fully know. Don't be discouraged: every term is explained from scratch in these boxes, and it is normal to read tricky parts twice.

</details>

Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Must Know** — The curriculum's highest importance rating: a working engineer at this level should not skip this chapter.

**Data / record / row / column / table** — *Data* is any stored information. A *record* (or *row*) is one item described by several facts, such as one customer: name, email, age. A *column* is one kind of fact (all the emails). A *table* is a grid of rows and columns, exactly like a spreadsheet.
- *Example:* a `customers` table with columns `name`, `email`, `age` and one row per customer.

**SQL (Structured Query Language) and relational database** — A *relational database* stores data in tables whose rows can be linked to each other (an order row points to a customer row). *SQL* is the standard language you use to ask such a database questions, for example "give me all orders over $100 from customer 7". Well-known relational databases include PostgreSQL, MySQL and Oracle.
- *Analogy:* several spreadsheets where one sheet's cells can refer to rows in another sheet, and SQL is the language you use to ask questions across them.

**PostgreSQL** — A very popular free relational database ("Postgres"). The chapter uses it as the "default, safe choice" that NoSQL is compared against.

**Trade-off** — Getting something good by accepting something bad. Every engineering choice has one: faster but costlier, simpler but less flexible. The chapter's point is that NoSQL is a *set of deliberate trade-offs*, not a fashionable upgrade ("trend").
- *Analogy:* a sports car is fast but has little luggage space; a van is the opposite. Neither is "better" in general.

**Scale / at scale** — How much work a system must handle: how many users, how much data, how many requests. "At scale" means *very* large amounts, where things that work fine for 100 users break for 100 million.

**Workload** — The kind and amount of work you ask a system to do (for example "mostly saving new data" or "mostly reading small records").

**Event** — A record that "something happened" at a moment in time, such as "user 42 clicked Buy at 10:31:07".

**Write / read / write-heavy** — To *write* is to store or change data; to *read* is to fetch it. A *write-heavy* workload does far more saving than fetching, like a security camera that records all day and is rarely replayed.

**Time-series data** — Measurements or events stored in time order: a thermometer reading every second, a stock price every minute, a log line for every click.

**"Millions of events per second"** — A rate. "Per second" just means "every second". One million events per second means a million separate records must be saved *each second*, which is far more than a single ordinary database server can handle.

**Document, dynamic schema** — A *document* is a self-contained bundle of related facts, like a filled-in form (a customer plus their address and phone numbers together). A *schema* is the agreed list of fields every record must have. A *dynamic* (flexible) schema means two documents may have different fields, so you can add a new field later without rebuilding anything.

**Key-value lookup** — The simplest kind of fetch: you hand the database a *key* (a label, like `user:789`) and it hands back the *value* stored under it, like looking up a word in a dictionary.

**Latency, millisecond (ms), sub-millisecond** — *Latency* is how long one request takes from asking to answering. A *millisecond* is one thousandth of a second (0.001 s). "Sub-millisecond" means faster than 1 ms. A blink of an eye is about 100–300 ms, so 1 ms is very fast.

**Globally distributed** — Spread across data centres (large buildings full of computers) in many countries, so users everywhere get nearby, fast service.

**Consistency model** — The rules that say what you will see when you read data that was just changed, especially when several copies of the data exist on different computers. For example, "you might briefly see the old value" is a weak rule; "you always see the latest value" is a strong one. Later chapters define this precisely.

**Cassandra** — A NoSQL database designed to accept enormous numbers of writes by spreading data over many computers. It is the first of the three databases studied in this chapter. Companies such as Netflix use it.

**Correctness time bomb** — A hidden flaw that works fine in testing and only produces wrong results later, under load or after a failure. The chapter warns that using Cassandra without understanding its consistency rules builds exactly this.

**Data model** — The way a database organises information and what shapes of questions it answers efficiently (tables, documents, key-value pairs, …).

**Failure mode** — A specific way a system can go wrong (for example "reads get slower and slower because of leftover deletion markers").

**Principal Engineer** — A very senior engineer who is responsible for big technical decisions across many teams. "Principal" is a job level, not a university rank.

**"Physics" (figurative)** — When engineers say "the physics of a database" they mean its unchangeable limits: how fast disks spin, how much a network cable can carry, how many writes one machine can swallow. You cannot argue with them, only design around them.

</details>

**Must Know** — "NoSQL" is not a technology trend — it is a set of deliberate trade-offs. Every company that reaches scale eventually confronts workloads that relational databases handle poorly: write-heavy time-series at millions of events per second, document storage with dynamic schemas, key-value lookups at sub-millisecond latency, globally distributed access patterns. A Principal Engineer who defaults to PostgreSQL for every workload is leaving performance and scale on the table. One who reaches for Cassandra without understanding its consistency model is building a subtle correctness time bomb. This chapter teaches the data model, the physics, the trade-offs, and the failure modes of the three most important NoSQL families.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This section lists three earlier chapters. The boxes in this chapter re-explain the needed ideas, so you can still read on.

**Storage engine** — The part inside a database that actually decides how bytes are laid out on disk and how to find them again. Two databases can look similar from the outside but behave very differently because their storage engines differ.
- *Analogy:* the filing system inside the cabinet: alphabetical folders versus a pile you tidy up once a night.

**B-Tree** — A way of arranging data on disk like a branching directory so any record can be found in a few steps, and in sorted order. It is the classic structure behind most relational databases. Reads are fast; writes must update the structure in place.
- *Analogy:* a phone book with a tab index: flip to the right tab, then the right page, then the right line.

**LSM-Tree (Log-Structured Merge-Tree)** — A write-friendly structure. New data is first collected in memory, then written to disk in one big sorted batch (never edited in place), and background work later merges those batches together. Because writes are just fast appends, it handles huge write rates. Cassandra uses it.
- *Analogy:* a clerk drops new papers into an "in-tray" and every evening sorts the tray into a new neat stack; occasionally old stacks are combined.

**MVCC (Multi-Version Concurrency Control)** — A trick where, instead of overwriting data, the database keeps several versions of it, so readers can look at an older consistent snapshot while writers create a newer one without blocking each other.
- *Analogy:* a shared document with version history: you read yesterday's version while a colleague edits today's.

**Consistency** — Whether all users and all copies of the data agree on what the data currently is.

**Eventual consistency** — A promise that if no new changes arrive, all copies of the data will *eventually* become identical, but for a short time different copies may disagree.
- *Example:* you post a photo, and your friend on another continent doesn't see it for two seconds. Soon after, everyone sees it.

**Quorum** — The minimum number of copies that must agree or respond for an operation to count: a strict majority (more than half). With 3 copies the quorum is 2.
- *Analogy:* a vote that needs more than half of the committee present.

**Consensus** — A procedure by which several computers agree on a single answer even if some crash or messages get lost. (Named in the title of Chapter 8.)

**CAP (Consistency, Availability, Partition tolerance)** — A famous result stating that when a network failure splits a distributed system, it must choose between answering every request (availability) and always giving the latest data (consistency). Chapter 8 explains it fully.

**Scale (SQL databases at scale)** — Running a relational database for very large workloads. Chapter 12 covers how that is done and where it starts to struggle, which is the reason this chapter then "departs" to NoSQL.

</details>

Chapter 7 — Storage Engines and Database Internals (LSM-Tree, B-Tree, MVCC)
Chapter 8 — Consistency, Consensus, and CAP (eventual consistency, quorums)
Chapter 12 — SQL Databases at Scale (what we are departing from, and why)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Node / cluster** — A *node* is one computer (or one server program instance) that is part of a database. A *cluster* is the whole group of nodes working together as one database.
- *Analogy:* nodes are branches of a bank; the cluster is the whole bank.

**Replication / replica / copy** — Keeping several copies of the same data on different nodes so that losing one machine loses nothing. Each copy is a *replica*.

**Partition (of data)** — A slice of a big data set. The database splits the data into slices and places each slice on a node, so no single computer must hold everything. (The word is also used for a network split; context tells which.)
- *Analogy:* an encyclopedia split into volumes A–C, D–F … held by different librarians.

**Key-value, document, wide-column, graph families** — Four ways to shape data.
- *Key-value:* a giant dictionary (key → value).
- *Document:* a self-contained, nested bundle of fields (like a form), usually in JSON.
- *Wide-column:* rows grouped by a key, where each row may have many flexibly-named columns, designed for huge volumes.
- *Graph:* dots (people, products) joined by lines (follows, bought), designed for relationships.

**Keyspace, table** — In Cassandra a *keyspace* is the top-level container (like a folder) that also records how many copies to keep; a *table* inside it holds the rows.

**Partition key / clustering key** — In Cassandra the *partition key* decides which node stores a row (all rows with the same partition key live together). The *clustering key* decides the order of rows inside that group.
- *Analogy:* the partition key is which filing drawer; the clustering key is how folders are sorted inside the drawer.

**Physical storage** — What is really written to disk, as opposed to how the data looks to you in queries.

**Quorum, `ONE`, `LOCAL_QUORUM`** — Cassandra "consistency levels" you choose per request: `ONE` means one replica's answer is enough; `QUORUM` means a majority of all replicas; `LOCAL_QUORUM` means a majority of the replicas inside the *local* data centre only (so you do not wait for far-away ones).

**Availability / durability** — *Availability*: the system answers requests even when some machines are broken. *Durability*: data that was acknowledged as saved is not lost afterwards.

**Linearizability** — The strictest consistency: the system behaves as if there is a single copy of the data and every operation takes effect at one instant in a single global order. After a write finishes, every later read sees it. Cassandra does not give this by default.

**Compaction** — Background housekeeping that merges many small files of stored data into fewer bigger ones and throws away obsolete data. Different *strategies* decide which files to merge and when.

**MongoDB** — A popular NoSQL *document* database.

**BSON (Binary JSON)** — The compact binary format MongoDB uses to store documents. It looks like JSON (the text format of curly-brace key/value lists, e.g. `{"name": "Alice"}`) but supports extra types such as dates and exact decimals.

**Index** — A separate, sorted lookup structure that lets a database find rows without reading everything, just like the index at the back of a book.

**Aggregation pipeline** — MongoDB's way to compute summaries (totals, counts, groupings) by passing documents through a series of steps, like an assembly line.

**Change streams** — A MongoDB feature that lets your program subscribe to a live feed of changes ("this order was just updated").

**DynamoDB** — Amazon Web Services' fully managed NoSQL database; Amazon runs the machines for you.

**AWS (Amazon Web Services)** — Amazon's cloud: rented computers, storage and services you pay for by use.

**Sort key** — In DynamoDB, the second part of a key; it orders the items that share one partition key (the counterpart of Cassandra's clustering key).

**Single-table design** — A DynamoDB habit of storing *all* kinds of records (customers, orders, products) in one table, using carefully shaped keys, so one request can fetch related records together.

**GSI (Global Secondary Index)** — An automatically maintained second copy of a table's data organised under a *different* key, so you can query by something other than the main key.

**DynamoDB Streams + Lambda** — *Streams* is an ordered feed of every change made to a DynamoDB table. *Lambda* is an AWS service that runs a small piece of your code automatically whenever an event happens, without you managing a server. Together: "whenever a record changes, run this code."

**Access pattern** — A specific question your application asks the database repeatedly, such as "all orders for customer X, newest first". *Access-pattern-first* design means you list these questions *before* designing storage.

**Schema design** — Deciding how data is arranged (tables, fields, keys).

**Anti-pattern** — A common design habit that looks reasonable but reliably causes trouble.

**Hot partition** — One slice of data receiving far more traffic than the others, so one node is overloaded while the rest sit idle.
- *Analogy:* a supermarket where everybody queues at checkout 1 and checkouts 2-8 are empty.

**Tombstone accumulation** — In stores like Cassandra, deleting data does not remove it immediately; it writes a small "deleted" marker called a *tombstone*. If you delete a lot, markers pile up and reads become slow because they must wade through them.

**Unbounded query** — A query with no natural limit on how much it returns or scans (for example "give me everything"), whose cost grows as data grows.

**Document bloat** — A single document that keeps growing (for example by adding endless items to a list inside it) until it becomes huge and slow, or hits a size cap.

</details>

By the end of this chapter you will be able to:

1. Explain the four NoSQL data model families (key-value, document, wide-column, graph) and which problem each is designed for.
2. Describe Cassandra's data model: keyspace, table, partition key, clustering key, and how they map to physical storage.
3. Explain Cassandra's consistency model: how quorums work, what `LOCAL_QUORUM` vs `ONE` means for availability and durability, and why Cassandra does NOT provide linearizability even at `QUORUM`.
4. Describe Cassandra's compaction strategies and when to use each.
5. Explain MongoDB's document model, BSON, indexes, aggregation pipeline, and change streams.
6. Explain DynamoDB's single-table design, partition key / sort key mechanics, GSIs (Global Secondary Indexes), and the DynamoDB Streams + Lambda pattern.
7. Apply the access-pattern-first design methodology for NoSQL schema design.
8. Diagnose and fix the four most common NoSQL anti-patterns: hot partitions, tombstone accumulation, unbounded queries, and document bloat.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Social media company / user activity events** — Records of everything users do in an app (open a page, like a post, scroll). Even one user produces dozens a day.

**DAU (Daily Active Users)** — The number of different people who use a product on a given day. "1 billion DAU" means a billion people per day.

**Billion, million, K** — 1 million = 1,000,000; 1 billion = 1,000,000,000; **K** = thousand, so 10-30K means 10,000-30,000.

**`×` , `~`, `/`** — `×` means multiply, `/` divides, and `~` means "approximately". So "1 billion × 50 = 50 billion events/day" and "~10-30K inserts/second" is a rough range.

**Insert** — Adding a new record to a database.

**Instance** — One running copy of a database program (on one server). "A single PostgreSQL instance" is one server running PostgreSQL.

**86,400** — The number of seconds in a day (24 × 60 × 60). Dividing a daily total by 86,400 gives an average per-second rate: 50 billion ÷ 86,400 ≈ 578,000 per second.

**Horizontal scaling (vs vertical)** — *Vertical* scaling means buying one bigger, stronger machine. *Horizontal* scaling means adding more ordinary machines and sharing the work among them.
- *Analogy:* vertical is hiring one superhuman cashier; horizontal is opening more checkout lanes.
- *Why it matters:* the chapter shows 7 Cassandra nodes × 100K writes/second = 700K writes/second, enough for the load. This near-straight-line gain is called **linear scaling**.

**Writes/second, "20-50× beyond"** — `×` here means "times as much": the need is 20 to 50 times larger than one PostgreSQL machine's ability.

**Migrate** — Move a system's data and code from one technology to another.

**Delete, tombstone, scan** — Deleting a row in Cassandra writes a *tombstone* (a "this is deleted" marker) instead of erasing at once. To *scan* is to read through many records one after another looking for matches. The failure story: millions of tombstones sit among the data, and each read has to scan past them.

**Live data** — Data that has not been deleted, the records you actually want.

**"10× slower"** — Ten times slower than before.

**Operational failure modes** — The ways a database misbehaves while running in production (as opposed to bugs in your own code).

</details>

A team at a social media company stores user activity events in PostgreSQL. At 1 billion daily active users × 50 events per day = 50 billion events/day. A single PostgreSQL instance tops out at ~10-30K inserts/second. At 50 billion/86,400 seconds = 578,000 inserts/second — 20-50× beyond what PostgreSQL can handle. The team migrates to Cassandra: 7 nodes × 100K writes/second = 700K writes/second. Linear horizontal scaling. The problem is solved at the physics level.

But the same team six months later: Cassandra reads are suddenly 10× slower. Diagnosis: a model that deletes old events by row creates millions of tombstones. Cassandra must scan through all tombstones on every read to find live data. Without understanding Cassandra's tombstone mechanics, this failure is impossible to anticipate.

Understanding NoSQL means understanding both when to use it AND the operational failure modes you are accepting when you do.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. This block of text is the chapter's one-sentence mental model.

**Data structure** — A particular way of arranging data in a computer so some operations are fast (a sorted list for quick lookup, a queue for first-come-first-served). The chapter says NoSQL databases are really data structures tuned for certain questions.

**Horizontally scalable** — Able to handle more load by adding more machines (see *Horizontal scaling* in the previous section).

**Transaction / ACID** — A *transaction* is a group of changes that must all happen or none happen (e.g. take $100 from account A **and** add $100 to account B). *ACID* is the four-part promise of a classic database: **A**tomicity (all or nothing), **C**onsistency (rules such as "balance never negative" always hold), **I**solation (simultaneous transactions don't see each other's half-finished work), **D**urability (once committed, it survives a crash).
- *Cross-row ACID transaction:* such a promise across several different rows (or documents) at once, which is hard when those rows live on different machines.

**Ad-hoc query** — A question invented on the spot that nobody planned for ("show me all customers in Berlin who bought twice in March"). Relational databases are good at these; many NoSQL ones are not.

**Strong consistency** — Every read sees the most recent write. Cheap on one machine, expensive across many.

**Normalized model / normalize** — Organising data so each fact is stored exactly once (a customer's address in one place, and orders merely refer to the customer). It avoids duplicates and contradictions. The opposite, *denormalizing*, deliberately copies data so a query needs fewer lookups.
- *Example:* normalized: an order stores `customer_id=7`. Denormalized: the order also stores the customer's name and address.

**Access pattern** — A specific question your application asks again and again. The mental model says: design storage around these, not around how the data is "naturally" related.

**Anti-pattern** — A habit that looks sensible but regularly causes trouble. Here: using a NoSQL database as if it were a relational one.

</details>

> **NoSQL databases are not "SQL without the constraints." They are data structures optimized for specific access patterns, made horizontally scalable by trading away the features that make horizontal scaling hard — primarily: cross-row ACID transactions, flexible ad-hoc queries, and strong consistency. The correct mental model is: design your NoSQL schema around your access patterns (the queries you will run), not around your data relationships (the normalized model). Every NoSQL anti-pattern comes from trying to use a NoSQL database like a relational one.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Relational databases (SQL)** — Databases storing data in linked tables and queried with SQL. *(explained fully in "Importance" above)*

**Normalize / truth / integrity** — To *normalize* is to store each fact once (see "Mental Model" above). *Data integrity* means the stored data is correct and consistent with itself; storing each fact once means it cannot contradict itself.

**Query** — A question or request sent to a database ("find all orders for Alice"). Writing one is "running a query".

**Join** — Combining rows from two tables by matching a shared value, e.g. matching each order's `customer_id` to the customer with that id, to produce "order + customer name".
- *Analogy:* looking up each order's customer in the customer list and stapling the pages together.

**Filter** — Keeping only the rows that meet a condition (`age > 30`).

**Schema** — The agreed structure of the data (which columns/fields exist and their types).

**Partition / document / row** — The unit a database returns for a lookup: a slice of data (Cassandra), a bundle of fields (MongoDB) or a table line (SQL).

**Scan** — Reading many (or all) records one by one to find matches. Cheap for ten rows, painful for ten billion.

**Cassandra / DynamoDB** — Two NoSQL databases (explained in later sections), used here as examples of "organise around the question".

**Library / personal bookshelf analogy** — The chapter compares SQL to a library with a central catalog (flexible but several steps) and NoSQL to a bookshelf arranged for how *you* read (instant for expected uses, painful for unexpected questions like "all books from 2020", which would mean searching every shelf).

</details>

**Relational databases (SQL):** Organize data around the truth — normalize it so every fact is stored once. When you need it, query flexibly: join any tables, filter any columns. The schema is designed around data integrity; the queries are flexible.

**NoSQL databases:** Organize data around the question. Design the schema so the most frequent query returns its answer from a single partition/document/row — no joins, no scans. The queries are predetermined; the schema serves the query.

Think of it as the difference between:
- **SQL:** A library with a central catalog. Any book can be found via any classification — author, title, subject. But you must walk to the catalog, find the reference, then find the shelf. Flexible, but steps involved.
- **NoSQL (Cassandra/DynamoDB):** A personal bookshelf organized exactly for how you read — cookbooks on the kitchen counter, work books at the desk. Zero steps to find the book you always use in that context. But if you need "all books published in 2020," you're searching every shelf.

---

## Visual Explanation

### The NoSQL Data Model Families

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagram (ASCII art)** — The picture below is drawn with plain text characters (`┌ ─ │ └`) so it can live inside a text file. The boxes are tables; the arrows `→` mean "maps to" or "gives".

**Key-value store** — A database that is basically a giant dictionary: each *key* (a unique name) points to a *value* (whatever you stored).
- *Example:* key `user:789` → value `"Alice Smith"`.

**`get("user:789")`** — Pseudo-code for a lookup. `get` is the action "fetch", `"user:789"` (in quotes = a piece of text) is the key. The `→` shows what comes back. The key naming style `user:789` (type, colon, id) is just a convention to keep keys tidy.

**Opaque blob** — *Blob* = a chunk of data. *Opaque* = the database does not look inside it; it just stores and returns it. Only your program knows what the bytes mean.

**Redis** — A very fast key-value store that keeps data in memory (RAM); often used as a cache or for sessions.

**Session** — A record of a logged-in visit, remembered between page clicks (here `session:abc123` stores which user it is and when it expires).

**DynamoDB (simple use)** — Amazon's managed NoSQL database; used in the simplest case it acts like a key-value store.

**JSON / `{name:"Alice", age:30}`** — JSON is a text format for structured data: curly braces hold *fields* written `name: value`, square brackets `[ ]` hold lists. `{name:"Alice", age:30}` is a record with two fields.

**Document store** — A database whose unit is a *document*: a nested bundle of fields. Examples: MongoDB, CouchDB, Firestore (Google's).

**Hierarchical** — Nested like folders in folders: here an order list lives *inside* the customer document.

**BSON / ObjectId** — BSON is MongoDB's binary version of JSON. `ObjectId("507f1f...")` is a unique id value MongoDB makes for each document (the `_id` field).

**`[ ... ]` and `...`** — Square brackets contain a list (`orders: [ ... ]` is a list of orders). Three dots `...` mean "more stuff, omitted".

**Wide-column store** — A database where rows are grouped under a *partition key*, and within a group each row is identified and ordered by a *clustering key*, with flexible columns. Examples: Cassandra, HBase, Bigtable (Google's). In the picture, user 789 has three events stored together in time order.

**Partition key / clustering key** — The partition key picks the group (which machine); the clustering key sorts within the group (see "Learning Objectives" above).

**Timestamp `2024-01-15T10:30:00`** — A date and time written in the standard (ISO 8601) form: year-month-day, the letter `T`, then hour:minute:second.

**Graph store / node / edge / property** — A database for relationships. *Nodes* are things (people, products), *edges* are the links between them (follows, purchased), and *properties* are extra facts attached to either. Examples: Neo4j, Amazon Neptune.
- *Notation:* `(Alice)-[:FOLLOWS]->(Bob)` reads "Alice follows Bob"; parentheses are nodes, the part in square brackets with a colon is the relationship type, the arrow shows direction. `(Product:MacBook)` is a node labelled as a Product named MacBook.

</details>

```
Key-Value Store (Redis, DynamoDB simple use):
  get("user:789") → "Alice Smith"
  get("session:abc123") → {userId:789, expires:...}
  ┌─────────────────┬──────────────────────────────┐
  │ KEY             │ VALUE (opaque blob)          │
  ├─────────────────┼──────────────────────────────┤
  │ user:789        │ {name:"Alice", age:30}       │
  │ session:abc123  │ {userId:789, expires:...}    │
  └─────────────────┴──────────────────────────────┘
  
Document Store (MongoDB, CouchDB, Firestore):
  Hierarchical JSON/BSON documents
  ┌──────────────────────────────────────────────────┐
  │ _id: ObjectId("507f1f77bcf86cd799439011")        │
  │ name: "Alice Smith"                              │
  │ orders: [                                        │
  │   {orderId: "o1", items: [...], total: 99.99}   │
  │   {orderId: "o2", items: [...], total: 45.00}   │
  │ ]                                                │
  │ address: {city: "SF", zip: "94105"}              │
  └──────────────────────────────────────────────────┘
  
Wide-Column Store (Cassandra, HBase, Bigtable):
  Rows keyed by partition key, columns by clustering key
  ┌──────────────┬─────────────────────────────────────────────┐
  │ partition_key│ clustering_key → value                      │
  ├──────────────┼─────────────────────────────────────────────┤
  │ user:789     │ 2024-01-15T10:30:00 → {event: "page_view"} │
  │              │ 2024-01-15T10:31:00 → {event: "click"}     │
  │              │ 2024-01-15T10:32:00 → {event: "purchase"}  │
  ├──────────────┼─────────────────────────────────────────────┤
  │ user:123     │ 2024-01-15T09:00:00 → {event: "login"}    │
  └──────────────┴─────────────────────────────────────────────┘
  
Graph Store (Neo4j, Amazon Neptune):
  Nodes and edges with properties
  (Alice)-[:FOLLOWS]->(Bob)
  (Alice)-[:PURCHASED]->(Product:MacBook)
  (Bob)-[:REVIEWED]->(Product:MacBook)
```

### Cassandra Ring Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall design of a system: its parts and how they connect.

**Node / cluster** — One server in the database, and the whole group of them. "6-node cluster" means six servers. *(explained fully in "Learning Objectives" above)*

**RF (Replication Factor)** — How many copies of each piece of data the cluster keeps. `RF=3` means three nodes hold each row. This way, one node dying loses nothing.

**Hash function** — A formula that turns any input (like `"user:789"`) into a seemingly random number, always the same number for the same input.
- *Analogy:* a meat grinder with a fixed recipe: same ingredients, same result, but you cannot rebuild the ingredients from the result.
- *Murmur3 (`murmur3`)* is the name of the fast hash function Cassandra uses.

**Token** — The number produced by hashing a row's partition key. Each node is responsible for a range of token values.

**Ring / token ring** — Picture all possible token values written around a circle (the end wraps back to the start). Each node owns an arc of the circle. Finding which node stores a row = hash the key, find where that number lands on the circle.
- *Analogy:* a clock face split into six sectors, each belonging to one waiter. Whichever sector a customer's number lands in, that waiter serves them.

**`2^64-1`, `16K`** — `2^64` means 2 multiplied by itself 64 times, about 18 quintillion; `2^64-1` is the largest 64-bit number. `K` means thousand, so "tokens 0-16K" means roughly 0 to 16,000.
- *Note:* the numbers in the picture are simplified for teaching. Real Cassandra tokens (Murmur3 partitioner) range from about −2^63 to 2^63−1, and each node typically owns many small token ranges ("virtual nodes"), not one big block.

**Primary / replica / clockwise** — The *primary* is the node that owns the token; *replicas* are the next nodes around the ring that also store a copy. "Clockwise" just means "next one going around the circle".

**Coordinator** — Whichever node receives the client's request and contacts the right replicas on its behalf.

**ACK (acknowledgement)** — A reply that says "got it, saved".

**Consistency level: `QUORUM`, `ONE`, `ALL`** — How many replicas must reply before a request counts as done.
- `ONE`: any single replica (fast, may be stale).
- `QUORUM`: a majority (≥ 2 of 3).
- `ALL`: every replica (strongest, but fails if any one is down).

**`≥`, `{B, C, D}`** — `≥` means "greater than or equal to". Curly braces list a *set* of items: the three replicas B, C and D.

**Read / write succeeds or fails** — A request "succeeds" when enough replicas answered. In the example, with node B down, `QUORUM` still works (C and D answer, 2 of 3), `ONE` works, but `ALL` cannot (it needs B too).

</details>

```
6-node Cassandra cluster (RF=3):
  Token ring: 0 ──────────── 2^64-1 (wrapped)
  
  Node A: tokens 0 - 16K
  Node B: tokens 16K - 32K
  Node C: tokens 32K - 48K
  Node D: tokens 48K - 64K
  Node E: tokens 64K - 80K
  Node F: tokens 80K - 96K

  Write: partition_key "user:789" → murmur3 hash → token 27,456
  → Primary: Node B (owns 16K-32K)
  → Replica 1: Node C (next node clockwise)
  → Replica 2: Node D (next after C)
  (RF=3: 3 replicas in clockwise order)

  Read with QUORUM: must hear from ≥ 2 of {B, C, D}
  Read with ONE: hear from any 1 of {B, C, D}

  Node B fails:
    QUORUM write: write to C and D → 2 of 3 = QUORUM → succeeds
    ONE read: read from C or D → succeeds
    ALL read: fails (B is down, can't get all 3 replicas)
```

---

## Core Concepts

### 1. Cassandra — The Write-Optimized Wide-Column Store

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This section is long (it covers Cassandra's data model, partition design, consistency, compaction and tombstones), so the glossary is long too. Skim it, then come back when a term appears.

**Wide-column store / write-optimized** — A database that groups rows under a key and lets each row hold many flexible columns; "write-optimized" means it is built so that saving new data is extremely fast. *(explained fully in "The NoSQL Data Model Families" above)*

**CQL (Cassandra Query Language)** — The language used to talk to Cassandra. It deliberately looks like SQL (`CREATE TABLE`, `SELECT`, `INSERT`), but it is much more limited, because Cassandra can only answer questions that match how the data was laid out.

**Keyspace** — The top-level container in Cassandra, like a *database* in SQL. It holds tables and states how many copies of the data to keep and where.

**`CREATE KEYSPACE ecommerce WITH replication = {...}`** — A CQL command. `CREATE KEYSPACE` makes a new keyspace; `ecommerce` is its name (chosen by you); `WITH replication = { ... }` gives the settings in curly braces, written as `'name': value` pairs.
- `'class': 'NetworkTopologyStrategy'` — the *replication strategy*: a rule for placing copies. This one places copies knowing which data centres exist.
- `'us-east': 3` and `'eu-west': 3` — "keep 3 copies in the data centre called us-east and 3 in eu-west."
- **Data centre (datacenter, DC)** — a facility full of servers in one geographic place.
- `AND durable_writes = true` — before acknowledging a write, also record it in a commit log on disk (a crash-safe diary) so power loss cannot lose it. `true` means "yes, do this". (The `←` arrows and text in the sample are explanatory comments added by the author, not real CQL.)

**`--` comment** — In CQL, anything after two dashes on a line is a human note the computer ignores.

**Table / row / column / primary key** — A *table* stores rows. The *primary key* is the set of columns that uniquely identify a row and, in Cassandra, also decide where it is stored and how it is sorted. In `PRIMARY KEY (user_id, occurred_at)`, the first part (`user_id`) is the partition key and the rest (`occurred_at`) are clustering columns.

**Partition key** — The part of the primary key that Cassandra hashes to choose the node(s) that store the row. All rows sharing a partition key live together on disk, and a query by partition key goes straight to the right node(s).
- *Composite partition key* — a key made of several columns written in a double bracket, like `((user_id, date), occurred_at)`: the *pair* is hashed together.

**Clustering key** — The columns after the partition key that decide the sorted order of rows *inside* a partition. This is what makes "give me events between 9:00 and 10:00" a fast range read.

**Data types** — `UUID` (a Universally Unique IDentifier: a 128-bit random-looking id such as `a0eebc99-9c0b-…`, safe to generate anywhere without clashes), `TIMESTAMP` (a date and time), `TEXT` (a string of characters), `MAP<TEXT, TEXT>` (a dictionary of text keys to text values, like `{"color": "red"}`), `INT` (a whole number).

**`WITH CLUSTERING ORDER BY (occurred_at DESC)`** — Store rows inside each partition sorted by `occurred_at` from newest to oldest (`DESC` = descending; `ASC` = ascending). It makes "latest events first" a cheap read.

**`SELECT * FROM table WHERE ...`** — Fetch rows. `*` means "all columns", `FROM` names the table, `WHERE` gives conditions. The `?` in the sample is a *placeholder* meaning "a value your program supplies later".

**Range scan / scatter** — A *range scan* reads a stretch of neighbouring rows in sorted order (`occurred_at > ?`). A *scatter* (scatter-gather) query has to ask *every* node and combine the answers, which is slow.

**`ALLOW FILTERING` / secondary index / full cluster scan** — If you filter on a column that is not the partition key, Cassandra normally refuses. `ALLOW FILTERING` is a flag that forces it to try anyway by reading all data on all nodes and discarding non-matches (a *full cluster scan*). A *secondary index* is an extra lookup structure on a non-key column; in Cassandra it is stored per node so a query still has to ask every node.
- *Analogy:* finding all purchases in a library whose books are shelved by author: you must walk every aisle.

**Denormalize** — Deliberately keep the same data in more than one table, each arranged for a different question. In Cassandra you create `events_by_type` as a second copy of events just so "find by event type" is a single-partition lookup.

**Cardinality** — How many distinct values a column can take. `user_id` has high cardinality (millions); `event_type` with 5 values has low cardinality. Partition keys need high cardinality to spread data evenly.

**Hot partition** — A partition that receives a disproportionate share of traffic or data, overloading its node while others idle. See the "bad partition key" example: 5 event types means only 5 partitions, so at most 5 nodes do all the work.

**Bytes, KB, MB, GB, "~3 MB", "100 MB"** — Units of data size. A *byte* holds one letter. 1 KB ≈ a thousand bytes, 1 MB ≈ a thousand KB, 1 GB ≈ a thousand MB. A row of "~500 bytes" × 6,000 rows ≈ 3,000,000 bytes ≈ 3 MB. `~` means "approximately".

**Time-bucketed partition key** — Adding a time slice (like a date) to the partition key so a partition cannot grow forever: `(user_id, date)` gives each user a *new* partition every day.

**Unbounded growth / read amplification** — *Unbounded* = no upper limit. *Read amplification* = needing to read more data from disk than the answer contains, so reads slow down as partitions grow.

**Soft limit / hard limit** — A *soft* limit is a recommended maximum (performance degrades beyond it); a *hard* limit is an absolute wall. The chapter says ~100 MB is where trouble starts and recommends staying under 10 MB. (Real Cassandra's hard cap is about 2 billion cells per partition, but practical limits are far lower.)

**GC (Garbage Collection)** — Cassandra is written in Java. Java periodically pauses to clean up memory no longer in use; large partitions create lots of memory objects, so *GC overhead* (and long pauses) grows.

**Compaction** — Housekeeping that runs in the background: Cassandra periodically merges many small stored files into fewer, bigger ones, combining the newest versions of each row and discarding overwritten or expired data. Without it, reads would have to check more and more files.
- *Analogy:* tidying a desk by merging several half-full piles of paper into one sorted pile and shredding what is outdated.

**Quorum-based replication / Raft / Paxos / consensus** — Cassandra writes each row to several replicas and counts replies; it does not run a voting protocol to order operations. *Consensus protocols* such as **Raft** and **Paxos** make computers agree on one order of events. The chapter stresses that Cassandra does not use them for normal reads and writes.

**Coordinator / ACK** — The node that receives your request and talks to the replicas; an *ACK* is a "saved" acknowledgement. `W=2` means writes wait for 2 ACKs; `R=2` means reads wait for 2 replies.

**RF, `W + R > RF`** — With `RF` replicas, if the number of replicas written (`W`) plus the number read (`R`) is greater than `RF`, then every read set overlaps every write set by at least one node, so a read always meets at least one replica that has the latest write. Here 2 + 2 > 3. That is why `QUORUM` reads see `QUORUM` writes.

**Hinted handoff** — If a replica is down when a write arrives, the coordinator keeps a "hint" (a note) and delivers it when the replica returns.

**Read repair** — When a read notices two replicas disagree, Cassandra picks the newest version and fixes the stale replica in the background.

**Stale** — Out of date.

**Linearizability** — The strongest consistency: behaves as if there is one copy and all operations occur in one global order, so a completed write is seen by every later read. *(see "Learning Objectives" above)*

**Clock skew / wall-clock timestamp** — Different computers' clocks never agree exactly; the difference is *skew*. A *wall-clock* timestamp is the ordinary time of day. Cassandra stamps each write with a timestamp and uses **Last-Writer-Wins (LWW)**: when copies disagree, the version with the latest timestamp wins. If two writes share a timestamp or clocks are off, the "winner" can be wrong. *Note:* real Cassandra breaks exact timestamp ties deterministically (it compares the values), rather than randomly, but the point stands: this is not a true global order.

**Tiebreak / total order / indeterminate** — A *tiebreak* is a rule to choose between equals; a *total order* is one agreed sequence of all events; *indeterminate* means you cannot predict the result.

**`USING TIMESTAMP`** — A CQL option that lets the *client* set the write timestamp by hand. Dangerous because a client with a wrong clock can overwrite newer data (or be ignored).

**LWT (Lightweight Transaction) / `IF NOT EXISTS` / `IF name = 'Alice'`** — A conditional write: "only do this if the condition is true". Cassandra runs the **Paxos** protocol under the hood so that, for that one partition, the check and the write are atomic and linearizable. `INSERT ... IF NOT EXISTS` prevents duplicates (like two people registering the same user id). `UPDATE ... IF name = 'Alice'` is a **compare-and-swap**: change the value only if it is still what you expect.
- The result row has `[applied]` = true or false telling you whether the condition held.
- *Cost:* several network *round trips* (a request out and a reply back is one round trip), so about 10× slower than a normal write. Works only within one partition.

**`UPDATE ... SET ... WHERE ...`** — CQL to change an existing row: `SET` gives the new value, `WHERE` picks the row.

**SSTable / MemTable / LSM-Tree** — Cassandra first puts a write in an in-memory table (the *MemTable*), later flushes it to disk as an immutable sorted file (an *SSTable*, "sorted string table"). Because files are never edited, a row may be spread across many SSTables. *Compaction* merges them.

**Compaction strategies** — Rules for which SSTables to merge.
- **STCS (Size-Tiered Compaction Strategy):** merge files of similar size. Cheap on writes; reads may touch many files.
- **LCS (Leveled Compaction Strategy):** organise files in levels (L0, L1, …) with no overlap inside a level. Good for reads and for wasting less disk space (*space amplification* = disk used beyond the real data size).
- **TWCS (Time-Window Compaction Strategy):** group data by the time it was written (e.g. hourly windows) and never mix windows. Ideal for time-series with expiry.
- **FIFO (First In, First Out):** drop the oldest file when a size limit is hit. *Note:* FIFO is not part of standard Apache Cassandra (it exists in related systems such as RocksDB/ScyllaDB); the table's other rows are the ones to rely on.

**TTL (Time To Live)** — A countdown stored with data: after N seconds the data automatically expires. `default_time_to_live = 2592000` means 2,592,000 seconds = 30 days (30 × 24 × 3600). `USING TTL 2592000` sets it for a single write.

**Compaction settings** — `'compaction_window_unit': 'HOURS'` and `'compaction_window_size': 1` mean "one-hour windows". `'class': 'TimeWindowCompactionStrategy'` selects TWCS.

**Tombstone** — The "this is deleted" marker Cassandra writes instead of erasing, because files are immutable. A tombstone hides older data and is only physically removed later by compaction (after a safety delay, `gc_grace_seconds`, default 10 days, which exists so replicas that were down still learn about the delete).
- *Analogy:* crossing a name out with a red line rather than tearing the page out; the crossed-out lines still take space and must still be read.
- *Why it matters:* a read must merge the MemTable and every SSTable (and apply tombstones). Deleting 1 million rows then reading a partition forces scanning 1 million markers to find 5 live rows.

**`DELETE ... WHERE`** — Remove rows; in Cassandra it just writes tombstones.

**L0, L1 SSTables** — The first two levels in the leveled layout.

**Timeout / GC pressure** — If a read takes too long the coordinator gives up (*timeout*). *GC pressure* is memory-cleanup stress caused by loading so many throw-away tombstone objects.

**`nodetool tpstats` / `system.log`** — *nodetool* is Cassandra's command-line admin tool; `tpstats` shows thread-pool statistics (how busy and backed up its internal workers are). `system.log` is Cassandra's log file where tombstone warnings appear.

**`DROP TABLE` / TTL vs DELETE** — Dropping a whole table discards its files without creating any tombstones, which is why "one table per time bucket" is an option the chapter mentions. (Cassandra has no "drop one partition" command.)

</details>

#### Data Model

**Keyspace:** The top-level namespace (analogous to a database in SQL). Defines replication strategy:
```cql
CREATE KEYSPACE ecommerce
  WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'us-east': 3,   ← 3 replicas in us-east datacenter
    'eu-west': 3    ← 3 replicas in eu-west datacenter
  }
  AND durable_writes = true;  ← always true for production
```

**Table:** Defined by a PRIMARY KEY consisting of:
- **Partition Key:** Determines which node(s) hold the data. All rows with the same partition key are stored together on disk. Can be composite: `(user_id, date)`.
- **Clustering Key:** Determines the sort order of rows within a partition. Enables range queries within a partition.

```cql
-- User activity events: query pattern = "all events for user X, in time order"
CREATE TABLE user_events (
    user_id     UUID,
    occurred_at TIMESTAMP,
    event_type  TEXT,
    properties  MAP<TEXT, TEXT>,
    PRIMARY KEY (user_id, occurred_at)
) WITH CLUSTERING ORDER BY (occurred_at DESC);
-- Partition key: user_id → all events for one user on one node
-- Clustering key: occurred_at → events sorted newest-first within the partition
-- Query: SELECT * FROM user_events WHERE user_id=? → full partition (no scatter)
-- Query: SELECT * FROM user_events WHERE user_id=? AND occurred_at > ? → range scan in partition
```

**What you CANNOT do easily in Cassandra:**
```cql
-- This requires a full cluster scan (ALLOW FILTERING or a secondary index):
SELECT * FROM user_events WHERE event_type = 'purchase';
-- Reason: event_type is not the partition key → query must hit every node
-- Fix: create a separate table keyed by event_type:
CREATE TABLE events_by_type (
    event_type  TEXT,
    occurred_at TIMESTAMP,
    user_id     UUID,
    properties  MAP<TEXT, TEXT>,
    PRIMARY KEY (event_type, occurred_at, user_id)
) WITH CLUSTERING ORDER BY (occurred_at DESC);
-- Denormalize: same data, different access pattern table
```

#### Partition Design — The Most Critical Decision

The partition key determines:
1. Which node(s) hold the data (hash of partition key → token → node)
2. The maximum size of one logical read (all rows with the same partition key)
3. Write distribution across nodes (hot vs cold partitions)

```
Good partition key:
  user_id → 10M users → 10M partitions → evenly distributed across nodes
  Each partition: ~17 events/user/day × 365 days = ~6,000 rows
  Partition size: 6,000 rows × ~500 bytes = ~3 MB (well within limits)

Bad partition key:
  event_type → 5 types (purchase, view, click, login, logout)
  → 5 partitions → 5 nodes carry ALL the load
  → Each partition: 10M users × 17 events/day = 170M rows on ONE node
  → Hot partition: catastrophic imbalance

Time-bucketed partition key (for high-volume event streams):
  PRIMARY KEY ((user_id, date), occurred_at)
  → user_id:date as partition → max ~17 rows per partition per day per user
  → Never grows unboundedly
  → Range query across days: multi-partition but bounded and predictable
```

**Partition size limits:**
- Soft limit: 100 MB per partition (performance degrades noticeably)
- Hard limit: Cassandra can handle larger, but compaction, read, and GC overhead grow
- Rule: keep partitions under 10 MB for predictable performance
- Rule: never allow a partition to grow unboundedly (unbounded partition = growing read amplification over time)

#### Cassandra Consistency Model — Precisely

Cassandra uses **quorum-based replication**, NOT consensus (no Raft/Paxos for data operations). This is a critical distinction.

```
Write at QUORUM (RF=3, W=2):
  1. Coordinator receives write
  2. Sends write to all 3 replicas simultaneously
  3. Waits for ACK from 2 of 3
  4. Returns success to client
  → Node 3 may not have the write yet (it will receive it via hinted handoff or read repair)

Read at QUORUM (R=2):
  1. Coordinator contacts 2 replicas
  2. If versions agree: return the value
  3. If versions disagree: return the newer version (by timestamp), repair the older replica
  → Read repair: asynchronous background fix of the replica with stale data

W + R > RF:  2 + 2 > 3 → QUORUM reads see QUORUM writes → "consistent"
```

**Why QUORUM is NOT linearizable:**

```
Scenario: Two concurrent writes to the same row with the same timestamp (clock skew):
  T1: write user:789 {name: "Alice"} at timestamp T=1000
  T2: write user:789 {name: "Alicia"} at timestamp T=1000 (same timestamp, different nodes)

Both writes arrive at different replicas.
  Node A: Alice (T=1000)
  Node B: Alicia (T=1000)
  Node C: Alice (T=1000)

QUORUM read contacts A and B: sees Alice and Alicia at same timestamp.
Last-Writer-Wins (LWW): Cassandra uses wall-clock timestamp. Same timestamp → arbitrary tiebreak.
Result: either "Alice" or "Alicia" returned — indeterminate.

This is NOT linearizable. Cassandra does not guarantee a total order of writes.
It guarantees: the last write (by timestamp) wins. Clock skew → wrong winner.

Mitigation: Use server-side timestamps (USING TIMESTAMP is client-set — dangerous).
            Use Cassandra lightweight transactions (LWT) for linearizable operations:
              INSERT INTO users (user_id, name) VALUES (789, 'Alice')
              IF NOT EXISTS;
              (Paxos-based, ~10× slower, use sparingly)
```

**Cassandra Lightweight Transactions (LWT):**
```cql
-- Compare-and-swap operation (Paxos internally):
UPDATE users
  SET name = 'Alicia'
  WHERE user_id = 789
  IF name = 'Alice';
-- Returns: [applied] = true (if condition was met) or false (condition not met)

-- Use cases: preventing duplicate user registration, idempotent write-once operations
-- Cost: 4 Paxos round trips → ~10× latency vs regular writes
-- Limitation: per-partition only (can't do LWT across partitions)
```

#### Compaction Strategies

From Chapter 7: Cassandra uses LSM-Tree → periodic compaction merges SSTables.

| Strategy | When | How | Best For |
|----------|------|-----|---------|
| **STCS (Size-Tiered)** | Default | Merge SSTables of similar size | Write-heavy, rarely read |
| **LCS (Leveled)** | After insert | Maintain non-overlapping levels | Read-heavy, low space amplification |
| **TWCS (Time-Window)** | Time-series | Compact within time windows, never across windows | Time-series with TTL |
| **FIFO** | Time-series | Drop oldest SSTable when size limit hit | Short-retention hot data |

```cql
-- Time-series events: use TWCS
CREATE TABLE user_events (...)
  WITH compaction = {
    'class': 'TimeWindowCompactionStrategy',
    'compaction_window_unit': 'HOURS',
    'compaction_window_size': 1
  }
  AND default_time_to_live = 2592000;  -- 30-day TTL
-- TWCS: groups writes into hourly windows
-- Once a window's SSTable is complete, never merges it with other windows
-- This is optimal for time-series: old windows are read-only, no rewrites
-- TTL: expired rows become tombstones → compacted away at window boundary
```

#### Tombstones — The Silent Performance Killer

In LSM-Tree storage (Chapter 7), deletes write a **tombstone** — a special marker that hides the old value. The actual data is discarded during compaction.

```
DELETE user_events WHERE user_id=789 AND occurred_at='2024-01-01';
→ Writes a tombstone marker (not an immediate delete)

Cassandra read for user:789:
  1. Check MemTable: any data or tombstones?
  2. Check L0 SSTables: any data or tombstones?
  3. Check L1 SSTables: ...
  4. Merge all results, applying tombstones to hide deleted rows

If 1 million rows were deleted (but compaction hasn't run yet):
  Read for user:789 must scan through 1 million tombstones to find 5 live rows
  → Read performance degrades dramatically
  → Warning in Cassandra logs: "Read X tombstones in query Y — threshold exceeded"

Tombstone accumulation causes:
  - Massive read latency (scanning dead data)
  - GC pressure (loading and discarding tombstone objects)
  - Potential coordinator timeout (reading too slowly → coordinator gives up)

Prevention:
  1. Use TTL (time-to-live) instead of explicit DELETE:
     INSERT INTO user_events (...) VALUES (...) USING TTL 2592000;  -- 30 days
     Cassandra marks row for auto-expiry → tombstones generated at TTL boundary
     TWCS compaction cleans them efficiently at window boundary

  2. Design partitions so old data falls off naturally (time-bucketed partitions)
     Drop the entire old partition table instead of deleting rows

  3. Monitor: nodetool tpstats, Cassandra tombstone warnings in system.log
```

### 2. MongoDB — The Document Store

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This section is long (data model, embed vs reference, indexes, aggregation, transactions, change streams), so the glossary is long too.

**MongoDB / document / collection** — MongoDB is a NoSQL database that stores *documents*: self-contained, nested bundles of fields (like a filled-in order form). A *collection* is a group of documents, like a table, except the documents need not all look the same.
- *Example:* an `orders` collection where each document is one order.

**JSON / BSON** — JSON is a text format for nested data: `{ }` hold named fields, `[ ]` hold lists, `"text"` is a string, numbers are plain. BSON is MongoDB's compact binary version with extra types.

**JavaScript syntax in the samples** — The code samples are JavaScript (a programming language that also runs MongoDB's shell). Things you will see: `//` starts a comment (a note for humans); `{ key: value }` is an *object* (a bundle of named fields); `[ ... ]` is an *array* (a list); `"text"` is a string; `db.orders` means "the orders collection of the current database `db`"; `db.orders.find(...)` calls the function (a named action) `find` on it.

**Schema / schema-less** — A schema is the fixed list of fields. MongoDB does not enforce one by default, so two orders may have different fields.

**`_id` and `ObjectId`** — Every document has an `_id`, its unique identifier. `ObjectId("507f…")` is MongoDB's automatically generated id: 12 bytes made of a 4-byte timestamp + random bytes + a counter, so ids are unique and roughly sortable by creation time.

**Other BSON types** — `NumberDecimal("2499.99")` (also called `Decimal128`) stores *exact* decimal numbers, vital for money (ordinary floating-point numbers store 0.1 slightly wrong). `ISODate("2024-01-15T14:30:00.000Z")` is a date-time (the `Z` means UTC, the world-standard time zone). `Binary` holds raw bytes (images, files). `Array` is a list. Fields like `"MacBook Pro 14\""` use `\"` to include a literal quote character inside text.

**Join / `ALTER TABLE`** — A *join* combines rows from two tables (see "Intuition" earlier). `ALTER TABLE` is the SQL command to change a table's columns; MongoDB needs no such step to add a field to one document.

**Nested / hierarchical data** — Data with things inside things (an order contains items; an item contains a product). Documents store this naturally.

**16 MB limit** — A single MongoDB document cannot exceed 16 megabytes.

**Embed vs reference** — The central design choice.
- *Embed (denormalize):* put related data inside the parent document (items inside the order). One read gets everything, but the document grows and any edit rewrites the whole thing.
- *Reference (normalize):* keep related data in a separate collection and store ids pointing to it (like a footnote). Items can grow without limit and be queried alone, but you need two reads (or a `$lookup`, MongoDB's join) to assemble the order.
- **Normalize / denormalize** — store each fact once vs copy facts where they are needed.

**Relationship types** — *1-to-1* (a person has one passport), *1-to-few* (an order has a few items), *1-to-many (large N)* (a user has thousands of posts), *many-to-many* (students and courses). The embed-vs-reference table says: few and bounded → embed; huge or shared → reference. *Bounded* means it has a known maximum; *unbounded* can grow forever. *Owned* means the child belongs only to that parent; *shared* means many parents use it.

**Index / `createIndex`** — An index is a sorted side-structure that makes finding documents fast without scanning all of them. `db.orders.createIndex({customerId: 1})` builds one on the `customerId` field; `1` means sorted ascending (A→Z, small→large), `-1` descending.
- **Compound index** — an index on several fields at once, in a set order. The *left-prefix rule*: it helps queries that use the first field, or the first two, etc., but not later fields alone. An index on `{customerId, status, createdAt}` supports `customerId`, `customerId+status`, and all three, but not `status` alone.
- **Partial index** — indexes only documents matching a filter (`partialFilterExpression: {status: "pending"}`), so it is smaller and quicker.
- **Text index / `$text` / `$search`** — supports simple word search inside text fields. Names beginning with `$` are MongoDB *operators* (built-in commands).
- **TTL index / `expireAfterSeconds`** — MongoDB deletes documents automatically once their date field is older than the given seconds (3600 s = 1 hour). Useful for sessions.
- **`explain("executionStats")`** — asks MongoDB how it ran a query and how much work it did. **`IXSCAN`** (index scan) = used an index, good. **`COLLSCAN`** (collection scan) = read every document, bad on big collections.
- **Covered query / projection** — a query answered *only* from the index. A *projection* (`{_id: 0, status: 1, total: 1}`) lists which fields to return (`1` = include, `0` = exclude). If every field asked for lives in the index, no document needs to be fetched.

**Aggregation pipeline** — A sequence of *stages*; each stage takes the documents from the previous stage and transforms them, like an assembly line. `db.orders.aggregate([ ... ])` runs it.
- `$match` — keep documents matching conditions (like SQL `WHERE`); `$gte` = greater than or equal, `$lt` = less than.
- `$group` — group documents and compute totals; `_id: "$customerId"` means "group by the value of the customerId field" (a `$` before a name means "the value of that field"); `$sum: "$total"` adds up the totals; `$sum: 1` counts documents.
- `$sort` — order results (`-1` = largest first).
- `$limit` — keep only the first N.
- `$lookup` — a left join: for each document, pull in matching documents from another collection (`from`, `localField`, `foreignField`, `as` name the pieces).
- `$project` — choose or reshape the output fields; `$arrayElemAt` picks one element out of a list.
- *Left join* — keep every row on the left even if there is no match on the right.

**Atlas / Atlas Search / Lucene / fuzzy** — *Atlas* is MongoDB's own hosted cloud service. *Atlas Search* adds real full-text search powered by **Lucene** (a well-known open-source search library). *Fuzzy* matching tolerates typos; `maxEdits: 1` allows one wrong character.

**Transaction / ACID** — A group of changes that all succeed or all fail together (the "all or nothing" promise). MongoDB supports multi-document ones from version 4.0.

**Transaction code, line by line** — `const session = client.startSession();` creates a session (a context that groups operations); `const` declares a value that is not reassigned. `session.startTransaction({...})` begins the transaction with settings: `readConcern: {level: "snapshot"}` means reads see one consistent snapshot; `writeConcern: {w: "majority"}` means a write only counts when a majority of replicas have it. `try { ... } catch (error) { ... }` runs the steps and, if one throws an error, jumps to the `catch`. `await` pauses until an asynchronous (not-instant) action finishes. `accounts.updateOne(filter, update, {session})` changes one document; `{$inc: {balance: -100}}` *increments* the balance by −100 (subtracts 100). `session.commitTransaction()` makes everything permanent; `session.abortTransaction()` undoes it; `throw error;` re-raises the error to the caller.

**Shard / sharded cluster / 2PC** — *Sharding* splits a big collection across several groups of machines (*shards*), each holding a slice. A transaction touching several shards needs **two-phase commit (2PC)**: first everyone votes "I can do it", then all commit, which is why it is slower. *Replica set* = a group of copies of the same data.

**Change streams / oplog / WAL** — A *change stream* lets code subscribe to changes. `db.orders.watch([...])` opens one, here filtered with `$match` to fulfilled orders; `changeStream.on("change", async (change) => {...})` says "when a change arrives, run this function". `(change) => {...}` is an *arrow function* (a small unnamed function); `console.log` prints text; `change.fullDocument` is the changed document. It is built on the **oplog** (operation log), MongoDB's internal journal of every change, comparable to PostgreSQL's **WAL (Write-Ahead Log)**, a diary written before data changes. A **resume token** is a bookmark so you can continue from where you stopped after a restart (a *checkpoint*).

**`notificationService.send(...)`** — A made-up service in the sample that sends a notice to the customer.

</details>

#### Data Model

MongoDB stores **documents** (JSON/BSON) in **collections**. Documents in a collection can have different fields — no enforced schema by default.

```javascript
// BSON document in the "orders" collection:
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "orderId": "o123",
  "customerId": "c789",
  "status": "pending",
  "items": [
    {
      "productId": "p456",
      "name": "MacBook Pro 14\"",
      "quantity": 1,
      "unitPrice": NumberDecimal("2499.99")
    }
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94105"
  },
  "total": NumberDecimal("2499.99"),
  "createdAt": ISODate("2024-01-15T14:30:00.000Z"),
  "metadata": {
    "source": "web",
    "promoCode": "SAVE10",
    "tags": ["high-value", "new-customer"]
  }
}
```

**Why documents (vs rows):**
- Related data stored together (order + items in one document = one read, no JOIN)
- Schema flexibility: add a field to some documents without ALTER TABLE
- Natural fit for hierarchical/nested data
- Variable-length arrays embedded in the document

**BSON types that SQL lacks:**
- `Array`: embedded list of values (order items)
- `ObjectId`: 12-byte timestamp + random + counter (sortable, globally unique)
- `Decimal128`: precise decimal arithmetic for financial data
- `Binary`: raw binary data (files, images)

#### Schema Design: Embed vs Reference

The core MongoDB design decision:

**Embed (denormalize):** Store related data in the same document.
```javascript
// Embed order items in the order document:
{
  _id: "o123",
  items: [{productId: "p1", qty: 2}, {productId: "p2", qty: 1}]  // embedded
}
// Pro: one read for order + items
// Con: if items list grows unboundedly, document grows without bound (16MB limit)
//      updating one item = rewrite the entire document
```

**Reference (normalize):** Store related data in a separate collection with a reference ID.
```javascript
// Separate items collection:
// order: {_id: "o123", itemIds: ["i1", "i2", "i3"]}
// items: [{_id: "i1", orderId: "o123", productId: "p1", qty: 2}]
// Pro: items can be queried independently, no document size limit per item
// Con: two reads (or a $lookup / application-level join) to get order + items
```

**Rules for embed vs reference:**
| Embed when | Reference when |
|-----------|---------------|
| Data is accessed together always | Data is accessed independently |
| Array is bounded (< 100 elements) | Array can grow without bound |
| Data is "owned" by the parent | Data is "shared" by multiple parents |
| 1-to-1 or 1-to-few relationship | 1-to-many (large N) or many-to-many |

#### Indexes in MongoDB

```javascript
// Single field index:
db.orders.createIndex({customerId: 1})  // ascending
db.orders.createIndex({createdAt: -1}) // descending

// Compound index (field order matters — same left-prefix rule as SQL):
db.orders.createIndex({customerId: 1, status: 1, createdAt: -1})
// Supports queries on: customerId, customerId+status, customerId+status+createdAt
// Does NOT support: status alone, createdAt alone

// Partial index (index only a subset of documents — saves space):
db.orders.createIndex(
  {customerId: 1, createdAt: -1},
  {partialFilterExpression: {status: "pending"}}
)
// Only indexes "pending" orders → much smaller, faster for the common query

// Text index (full-text search):
db.products.createIndex({name: "text", description: "text"})
db.products.find({$text: {$search: "macbook pro"}})

// TTL index (auto-expire documents):
db.sessions.createIndex({createdAt: 1}, {expireAfterSeconds: 3600})
// MongoDB automatically deletes documents older than 1 hour
// Equivalent to Cassandra's TTL but at the document level

// Explain a query:
db.orders.find({customerId: "c789"}).explain("executionStats")
// Look for: IXSCAN (good) vs COLLSCAN (bad — collection scan)
```

**Covered query (index-only scan):**
```javascript
// Index: {customerId: 1, status: 1, total: 1}
// Query:
db.orders.find(
  {customerId: "c789"},          // uses index
  {_id: 0, status: 1, total: 1} // projects only indexed fields
)
// → Covered query: no document fetch needed, answers from index alone
```

#### Aggregation Pipeline

MongoDB's aggregation pipeline is a sequence of stages that transform documents:

```javascript
// "Total revenue per customer for orders in January 2024"
db.orders.aggregate([
  // Stage 1: Filter
  {$match: {
    status: "fulfilled",
    createdAt: {$gte: ISODate("2024-01-01"), $lt: ISODate("2024-02-01")}
  }},
  // Stage 2: Group and sum
  {$group: {
    _id: "$customerId",
    totalRevenue: {$sum: "$total"},
    orderCount: {$sum: 1}
  }},
  // Stage 3: Sort by revenue
  {$sort: {totalRevenue: -1}},
  // Stage 4: Limit top 10
  {$limit: 10},
  // Stage 5: Lookup customer details (left join)
  {$lookup: {
    from: "customers",
    localField: "_id",
    foreignField: "_id",
    as: "customerDetails"
  }},
  // Stage 6: Project output shape
  {$project: {
    customerId: "$_id",
    customerName: {$arrayElemAt: ["$customerDetails.name", 0]},
    totalRevenue: 1,
    orderCount: 1,
    _id: 0
  }}
])
```

**Atlas Search / $search:** Full-text search via Lucene integration (separate from text indexes):
```javascript
db.products.aggregate([
  {$search: {
    index: "product_search",
    text: {query: "wireless headphones", path: ["name", "description"]},
    fuzzy: {maxEdits: 1}  // fuzzy match
  }},
  {$limit: 20}
])
```

#### MongoDB Transactions

MongoDB 4.0+ supports multi-document ACID transactions:
```javascript
const session = client.startSession();
session.startTransaction({
  readConcern: {level: "snapshot"},
  writeConcern: {w: "majority"}
});

try {
  // Debit account A
  await accounts.updateOne(
    {_id: "accountA"},
    {$inc: {balance: -100}},
    {session}
  );
  // Credit account B
  await accounts.updateOne(
    {_id: "accountB"},
    {$inc: {balance: 100}},
    {session}
  );
  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
}
```

**Multi-document transaction caveats:**
- Transactions that span shards (in a sharded cluster) are supported but expensive (2PC internally)
- Maximum transaction size: 16 MB (total documents touched)
- Transaction lifetime limit: 60 seconds by default
- Performance: ~10-20% overhead vs non-transactional writes
- Best practice: embed related data to avoid needing transactions; use transactions for unavoidable cross-document atomicity

#### Change Streams

MongoDB Change Streams allow applications to subscribe to real-time data changes:
```javascript
// Watch for all changes to the orders collection:
const changeStream = db.orders.watch([
  {$match: {"fullDocument.status": "fulfilled"}}
]);

changeStream.on("change", async (change) => {
  console.log("Order fulfilled:", change.fullDocument.orderId);
  await notificationService.send(change.fullDocument.customerId);
});
// Built on MongoDB's oplog (operation log — like PostgreSQL WAL)
// Resumable: stores resume token to restart from a checkpoint
// Horizontal scale: one change stream per shard (in sharded clusters)
```

### 3. DynamoDB — The Fully Managed Key-Value and Document Store

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This section is long (data model, single-table design, GSIs, transactions, streams, capacity pricing), so the glossary is long too.

**DynamoDB / AWS / fully managed** — DynamoDB is Amazon Web Services' NoSQL database. *Fully managed* means Amazon runs, patches, scales and backs up the machines; you just use it. AWS decides how data is split into partitions automatically.

**Single-digit millisecond latency** — Typical requests finish in 1-9 thousandths of a second, regardless of table size.

**Pay-per-request vs provisioned capacity** — Two billing models. *Pay-per-request* (on-demand): you pay for each read/write you make. *Provisioned*: you reserve a fixed amount of throughput in advance and pay hourly for it.

**Table / item / attribute** — A *table* holds *items* (like rows or documents); each item is a set of *attributes* (named values). A DynamoDB item is limited to 400 KB.

**Primary key: partition key (PK) and sort key (SK)** — The primary key uniquely identifies an item. A *simple* key is a partition key only. A *composite* key is partition key + sort key, and the pair must be unique. DynamoDB hashes the partition key to choose where the item lives; the sort key orders items that share a partition key.
- *Analogy:* partition key = which filing cabinet; sort key = position within the cabinet.

**Schema-less beyond the primary key** — Apart from the key attributes, items can hold any attributes they like.

**Key naming style `customer#c789`, `ORDER#o123#2024-01-15`** — A convention, not syntax: a type prefix, a `#` separator and an id (or id + date). It keeps different record kinds apart and sortable inside one table.

**Access pattern** — A specific query your application needs (e.g. "get all orders for a customer"). Design starts by listing them.

**Single-table design** — Storing different entity types (customers, orders, items, products) in **one** table using prefixed keys, so related records share a partition key and can be fetched with one request.
- *Query vs lookup:* `PK=CUSTOMER#c789, SK=PROFILE → 1 read` is a direct lookup. `SK begins_with ORDER#` is a *range* read over all items whose sort key starts with that text.
- *Table scan:* reading every item in the table; the design aims to never need one.
- *Entity:* a "thing" the application tracks (customer, order, product).

**Round trip / N+1** — One *round trip* = one request and its reply. Using three tables forces several requests plus code to stitch results; this "N+1" shape is covered later.

**GSI (Global Secondary Index)** — A second, automatically maintained copy of selected attributes, organised by a *different* partition key/sort key than the main table. It lets you query by e.g. `status` instead of customer.
- *Projected attributes:* the attributes copied into the index.
- `O(log N) + result set size` — "Big-O" notation describing cost: cost grows only with the *logarithm* of the number of items N (very slowly) plus the number of results returned.
- *Eventually consistent GSI:* updates reach the index slightly after the base-table write, so a query right after a write may miss it.
- *Write capacity:* every base-table write also writes to each GSI, so you pay for both.
- *Hot GSI key:* if 90% of orders have `status="pending"`, one GSI partition gets nearly all traffic (same hot-partition problem as Cassandra).
- *Sparse GSI:* items lacking the index's key attribute are simply left out, so the index can be small and hold only items of interest.
- *Note:* the chapter's pseudo-call `GetItems(IndexName=...)` is illustrative; the real API operation is called `Query` with an `IndexName`.

**Transaction / `TransactWriteItems`** — A group of writes that succeed or fail as one unit. DynamoDB's version accepts up to 100 items (the chapter says "across up to 25 tables"; AWS limits have changed over time, so check current docs).

**Python code, line by line** — `import boto3` loads **boto3**, AWS's official Python library. `dynamodb = boto3.client('dynamodb')` creates a connection object and names it `dynamodb`. `dynamodb.transact_write_items(TransactItems=[ ... ])` calls a function with a named argument whose value is a *list* `[ ]` of *dictionaries* `{ 'key': value }` (a dictionary maps names to values). `#` begins a comment. `response =` stores the result.
- `'Update'` / `'Put'` — the two operations: modify an existing item, or create/replace an item.
- `'S'` — DynamoDB's type tag meaning "String"; `{'S': 'CUSTOMER#c789'}` is a text value.
- `UpdateExpression: 'SET #status = :new_status'` — an instruction to set an attribute; `:new_status` is a *value placeholder* (names starting with `:`) and `#status` is a *name placeholder* (starting with `#`), needed because `status` is a reserved word; both are filled in by `ExpressionAttributeNames` and `ExpressionAttributeValues`.
- `ConditionExpression: '#status = :old_status'` — only proceed if the current status is still `pending`. This is an **optimistic lock**: assume nobody else changed it, and fail if somebody did.
- `attribute_not_exists(PK)` — condition that is true only if no item with that key exists yet, preventing duplicates.
- *Rollback:* if any step fails, all are undone.

**DynamoDB Streams** — An ordered log of every change to the table, kept for 24 hours.

**Lambda / Elasticsearch / asynchronously / write path** — **Lambda** runs small functions of your code automatically in response to events, with no server to manage. **Elasticsearch** is a search-engine database. *Asynchronous* means "done later, in the background, not making the caller wait". The *write path* is the steps the original write goes through; here the extra work (emails, inventory, analytics) happens off to the side and does not slow it.

**Capacity modes** — *On-demand:* AWS scales automatically and charges per request, good for unpredictable traffic. *Provisioned:* you reserve units: **RCU (Read Capacity Unit)** = one *strongly consistent* read per second of up to 4 KB (or two *eventually consistent* reads); **WCU (Write Capacity Unit)** = one write per second of up to 1 KB. A *strongly consistent read* sees the latest write; an *eventually consistent read* might be slightly stale but costs half.
- *Prices (`$1.25/million`, `$0.00013/RCU/hour`):* cost per million requests and per unit-hour. *Note:* AWS prices change (on-demand prices were cut in late 2024), and the chapter itself later uses $0.25 per million reads, so treat all prices as illustrative and check current pricing.
- **Auto-scaling** — automatically raises or lowers provisioned capacity, with a delay.
- **Throttle** — DynamoDB rejects requests that exceed capacity; a sudden *spike* (jump) in traffic can be throttled before scaling reacts.
- *`KB/s`* — kilobytes per second.

</details>

#### DynamoDB Core Concepts

DynamoDB is AWS's managed NoSQL database, designed for:
- Unlimited scale (AWS manages partitioning automatically)
- Single-digit millisecond latency at any scale
- Fully managed (no cluster to operate)
- Pay-per-request pricing (or provisioned capacity)

**Data model:**
- **Table:** Top-level container (like a Cassandra keyspace + table)
- **Item:** A collection of attributes (like a document or row) — max 400 KB
- **Primary Key:** Either:
  - Simple: `Partition Key (PK)` only (single attribute that must be unique)
  - Composite: `Partition Key (PK) + Sort Key (SK)` (PK + SK must be unique together)
- **Attributes:** Schema-less beyond the primary key

```
Table: Orders
PK: customerId     SK: orderId#createdAt (composite sort key)
┌─────────────────┬──────────────────────────┬────────────────────────────────┐
│ PK              │ SK                       │ attributes                     │
├─────────────────┼──────────────────────────┼────────────────────────────────┤
│ customer#c789   │ ORDER#o123#2024-01-15    │ {status:"pending",total:99.99} │
│ customer#c789   │ ORDER#o456#2024-01-20    │ {status:"fulfilled",total:45}  │
│ customer#c789   │ PROFILE#2024-01-01       │ {name:"Alice",email:"..."}     │
│ customer#c123   │ ORDER#o789#2024-01-10    │ {status:"cancelled",total:200} │
└─────────────────┴──────────────────────────┴────────────────────────────────┘
```

**DynamoDB access patterns — the access-pattern-first design:**

Before designing a DynamoDB schema, list all access patterns first:
```
1. Get customer profile by customerId
2. Get all orders for a customer, sorted by date
3. Get a specific order by orderId
4. Get all pending orders (for fulfillment team)
5. Get orders in a date range for a customer
```

Then design one table to serve all of them — the **single-table design** pattern.

#### Single-Table Design

In DynamoDB, you almost always want ONE table (not one per entity type). This is the opposite of relational design.

```
Single table: "Orders" (stores customers, orders, items, all in one table)

Item type   PK                  SK                          Attributes
──────────  ──────────────────  ──────────────────────────  ────────────────────
Customer    CUSTOMER#c789       PROFILE                     name, email, tier
Order       CUSTOMER#c789       ORDER#2024-01-15#o123       status, total, ...
Order item  CUSTOMER#c789       ORDER#o123#ITEM#i001        productId, qty, price
Product     PRODUCT#p456        DETAILS                     name, price, stock
Review      PRODUCT#p456        REVIEW#2024-01-10#r001      rating, text, userId

Access patterns:
  Get customer profile: PK=CUSTOMER#c789, SK=PROFILE → 1 read
  Get all orders for customer: PK=CUSTOMER#c789, SK begins_with ORDER# → range scan
  Get order items: PK=CUSTOMER#c789, SK begins_with ORDER#o123#ITEM → range scan
  Get product: PK=PRODUCT#p456, SK=DETAILS → 1 read

All served with NO table scans — every access is PK lookup or PK+SK range.
```

#### Global Secondary Indexes (GSI)

GSIs allow querying by attributes other than the primary key:

```
Problem: "Get all pending orders" (access pattern 4)
  Cannot do: Scan entire table for status="pending" → expensive, slow

Solution: GSI on status + createdAt:
  GSI Partition Key: status
  GSI Sort Key: createdAt

  GSI storage (maintained automatically by DynamoDB):
  ┌────────────┬──────────────────────────┬──────────────────────────────┐
  │ GSI-PK     │ GSI-SK                   │ projected attributes         │
  ├────────────┼──────────────────────────┼──────────────────────────────┤
  │ pending    │ 2024-01-15T14:30:00Z     │ customerId, orderId, total   │
  │ pending    │ 2024-01-20T09:15:00Z     │ customerId, orderId, total   │
  │ fulfilled  │ 2024-01-10T11:00:00Z     │ customerId, orderId, total   │
  └────────────┴──────────────────────────┴──────────────────────────────┘

Query: GetItems(IndexName="status-createdAt-index", KeyCondition="status=pending AND createdAt > X")
→ Returns pending orders in time order, no scan, O(log N) + result set size
```

**GSI gotchas:**
- GSIs are eventually consistent by default (writes to the base table propagate to GSI asynchronously)
- GSI must be provisioned with write capacity (each base table write = one GSI write)
- "Hot" GSI partition keys (e.g., `status="pending"` if 90% of orders are pending) → same hot partition problem as Cassandra
- Sparse GSI: if an item doesn't have the GSI key attribute, it's not included in the GSI → use for "status" that only exists for specific item types

#### DynamoDB Transactions

```python
import boto3

dynamodb = boto3.client('dynamodb')

# TransactWriteItems: up to 100 items, across up to 25 tables, all-or-nothing
response = dynamodb.transact_write_items(
    TransactItems=[
        {
            'Update': {
                'TableName': 'Orders',
                'Key': {'PK': {'S': 'CUSTOMER#c789'}, 'SK': {'S': 'ORDER#o123'}},
                'UpdateExpression': 'SET #status = :new_status',
                'ConditionExpression': '#status = :old_status',  # optimistic lock
                'ExpressionAttributeNames': {'#status': 'status'},
                'ExpressionAttributeValues': {
                    ':new_status': {'S': 'fulfilled'},
                    ':old_status': {'S': 'pending'}
                }
            }
        },
        {
            'Put': {
                'TableName': 'Orders',
                'Item': {
                    'PK': {'S': 'FULFILLMENT#f001'},
                    'SK': {'S': 'ORDER#o123'},
                    'orderId': {'S': 'o123'},
                    'fulfilledAt': {'S': '2024-01-15T15:00:00Z'}
                },
                'ConditionExpression': 'attribute_not_exists(PK)'  # prevent duplicate
            }
        }
    ]
)
# If either operation fails: both are rolled back
```

**DynamoDB Streams + Lambda (event-driven pattern):**
```
Write to DynamoDB → DynamoDB Stream (ordered log of changes) →
→ Lambda function triggered for each change →
→ Update Elasticsearch index / send notification / update analytics

Example: Order status changes:
  Order updated to "fulfilled" → DynamoDB Stream event →
  Lambda: send "Your order is shipped" email
  Lambda: update inventory count
  Lambda: update analytics table
  All asynchronously, no change to the write path
```

**Capacity modes:**
```
On-demand: pay per request, AWS auto-scales
  Cost: ~$1.25/million reads, $1.25/million writes
  Best for: unpredictable traffic, new applications

Provisioned: reserve Read Capacity Units (RCU) and Write Capacity Units (WCU)
  1 RCU = 1 strongly consistent read of up to 4KB/s (2 eventually consistent reads)
  1 WCU = 1 write of up to 1KB/s
  Cost: ~$0.00013/RCU/hour, ~$0.00065/WCU/hour
  Best for: predictable, high-volume traffic (5-10× cheaper than on-demand)
  
Auto-scaling: adjusts provisioned capacity based on utilization (with lag)
  → Can throttle during sudden spikes before scaling kicks in
  → Use on-demand for spike-prone workloads
```

### 4. Access-Pattern-First Design — The Universal NoSQL Methodology

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Methodology** — A step-by-step way of working that you follow every time.

**Relational design workflow** — *Entity* = a thing the application tracks (user, post). *Relationship* = how entities connect (a user writes posts). An **ER diagram (Entity-Relationship diagram)** is a drawing of entities as boxes and relationships as lines. **3NF (Third Normal Form)** is a set of rules for normalizing: no repeated facts and no column that depends on something other than the key. *Add indexes as queries are discovered* means you tune performance afterwards.

**Access pattern** — One specific query the application will run. In NoSQL you list them *first*.

**Denormalize deliberately** — Knowingly store the same data in several places so each query needs only one lookup. The price is extra storage and having to update every copy.

**Scatter query** — A query that must contact many partitions/nodes.

**PK lookup / bounded range scan** — Fetching by exact partition key, or reading a limited slice of sorted rows inside one partition. These are the fast operations every access pattern should reduce to.

**Social media feed example** — *Feed* = the stream of posts you see. *Followers / following* = who follows you / whom you follow.

**Schema shorthand** — `users: PK=user_id` means table `users` with partition key `user_id`; `CK=posted_at DESC` means clustering key `posted_at`, newest first; `→ serves (2)` means "this table answers access pattern #2".

**Fan-out on write vs fan-out on read** — *Fan-out* means one event spreading to many places. *On write*: when someone posts, copy the post into every follower's feed table immediately (reads are then instant, writes are many). *On read*: build the feed only when asked by gathering followed users' posts (writes are cheap, reads are expensive).
- *Example:* a celebrity (`@celebrity`) with 10 million followers posts once → 10 million writes under fan-out on write.

</details>

**Relational design workflow:**
```
1. Identify entities and relationships (ER diagram)
2. Normalize to 3NF
3. Add indexes as queries are discovered
```

**NoSQL design workflow:**
```
1. Identify all access patterns (list every query the application will make)
2. Design the schema to serve those access patterns efficiently
3. Denormalize deliberately (duplicate data if needed to avoid scatter queries)
4. Verify every access pattern is served by a PK lookup or bounded range scan
```

**Example — Social media feed:**
```
Access patterns:
  1. Get user profile
  2. Get user's posts (newest first)
  3. Get a specific post + comments
  4. Get user's followers
  5. Get user's following list
  6. Get feed (posts from followed users, newest first)

Cassandra schema:
  users: PK=user_id
  posts_by_user: PK=user_id, CK=posted_at DESC → serves (2)
  comments_by_post: PK=post_id, CK=commented_at → serves (3)
  followers: PK=user_id, CK=follower_id → serves (4)
  following: PK=user_id, CK=followed_id → serves (5)
  feed: PK=user_id, CK=post_time DESC → serves (6)
    (feed is DENORMALIZED: each post written to each follower's feed table)
    (fan-out on write: when @celebrity with 10M followers posts → 10M writes)
    (fan-out on read alternative: assemble feed at read time → expensive reads)
```

---

## Deep Dive

### Cassandra Anti-Patterns: The Four Horsemen

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Anti-pattern** — A common design habit that looks sensible but reliably causes pain later. "The Four Horsemen" is a dramatic nickname (from the Biblical Four Horsemen of the Apocalypse) for the four worst ones.

**Partition key / clustering key / partition** — The partition key is hashed to choose which node stores a row; all rows with the same partition key form one *partition*; the clustering key sorts rows inside it. *(explained fully in "1. Cassandra" above)*

**Hot partition** — One partition that gets most of the traffic, so one node is overloaded and the others idle. Example: partition key = `country_code`; 70% of users are in the US, so 70% of traffic lands on one node.
- *Analogy:* one checkout lane with a huge queue while seven others are closed.

**Randomness / bucket / salting (the fix)** — To spread the load you add a small extra value to the key so one logical group becomes many partitions. `user_id % 16` uses `%`, the **modulo** (remainder) operator: the remainder after dividing by 16 is a number from 0 to 15, giving 16 "buckets". A **bucket** is one such slice. The price: reading the whole group means querying all buckets and combining the results (*aggregate at read time*).
- *Example:* `(country_code, bucket)` with bucket random 0-99 turns one US partition into 100.
- *Note:* the sample's first fix, "partition key = `user_id % 16`", would group *all* users into just 16 partitions; read it as the general idea "add a bucket number", not literally.

**Unbounded partition growth / read amplification** — A partition that never stops growing. Every new event for a user is added forever (5 years × 365 days × 50 events/day = 91,250 rows, and growing). Reading it keeps getting slower because more data must be examined. The fix is a **time-bucketed** key such as `(user_id, date)`, so each partition holds at most one day (50 rows) and a multi-day query reads a few bounded partitions (*pageable* = can be fetched in pages of limited size).

**Tombstone accumulation** — Deleting in Cassandra writes a small "deleted" marker (a *tombstone*) instead of removing data immediately. A statement like `DELETE FROM user_events WHERE user_id=789 AND occurred_at < '2023-01-01'` deleting millions of rows creates millions of tombstones; later reads must scan through them all, slowing dramatically.

**`DELETE FROM ... WHERE ... < '2023-01-01'`** — CQL for removing rows that match: `<` means "earlier than/less than". Here, everything before 2023.

**TTL / `USING TTL 31536000`** — *Time To Live*: the data expires by itself after that many seconds. 31,536,000 s = 365 days = 1 year (365 × 86,400). Cassandra only makes tombstones when data expires, and **TWCS** (Time-Window Compaction Strategy, which keeps each time window's files separate) can discard whole old files efficiently.

**`DROP TABLE` / table per time bucket** — Dropping a whole table removes its files with no tombstones. The sample first shows `ALTER TABLE ... DROP PARTITION`, which the chapter itself says does not exist, and then suggests *separate tables per time period* (`user_events_2023`) that you drop when the data is no longer needed. `ALTER TABLE` changes a table's structure.

**`ALLOW FILTERING`** — A CQL flag that tells Cassandra "run this query even though it does not use the partition key", making it read the entire data set and discard non-matches (a *full cluster scan*). `O(total data)` is "Big-O" notation: the cost grows in proportion to the total amount of data, so it gets slower as data grows.

**`SELECT * FROM events_by_type WHERE event_type='purchase' AND occurred_at > ?`** — After redesigning the table so `event_type` is the partition key, the query reads one partition: `SELECT` fetches, `*` means all columns, `?` is a placeholder for a value supplied later, `>` means "later than". *Note:* a partition key of just `event_type` (few values) is itself a hot-partition risk; real designs add a time bucket.

</details>

**1. Hot Partition:**
```
Bad: Partition key = country_code
  All US users (70% of traffic) → same partition on one node
  Node overloaded; others idle.

Fix: Add randomness to partition key
  Partition key = (user_id % 16) → 16 partitions per user
  (Then aggregate at read time across 16 partitions)
  
OR: Composite partition key: (country_code, bucket) where bucket = random 0-99
  → 100 partitions per country → distributed load
```

**2. Unbounded Partition Growth:**
```
Bad: Partition key = user_id for an events table with no TTL
  User signs up in 2019. In 2024: 5 years × 365 days × 50 events = 91,250 rows
  In 2030: 11 years × 50 events/day = 200,750 rows and growing
  Partition: growing without bound → growing read amplification

Fix: Time-bucketed partition key: (user_id, date)
  Max rows per partition: 50 events per day (bounded)
  Query across days: multi-partition but bounded and pageable
```

**3. Tombstone Accumulation:**
```
Pattern: Application deletes old events:
  DELETE FROM user_events WHERE user_id=789 AND occurred_at < '2023-01-01';
  This deletes millions of rows → millions of tombstones
  Subsequent reads must scan through all tombstones → dramatic slowdown

Fix: Use TTL on writes instead of explicit DELETE:
  INSERT INTO user_events (...) USING TTL 31536000;  -- 1 year TTL
  Cassandra generates tombstones only at expiry → TWCS cleans efficiently
  
OR: Time-bucket partitions → DROP the old partition table
  ALTER TABLE user_events DROP PARTITION ...  -- Cassandra doesn't support this directly
  → Model with separate tables per time bucket:
    user_events_2023 → DROP TABLE user_events_2023 after data no longer needed
    (No tombstones at all — just drop the table)
```

**4. Allowing ALLOW FILTERING:**
```cql
-- This is almost always wrong in production:
SELECT * FROM user_events WHERE event_type='purchase' ALLOW FILTERING;
-- ALLOW FILTERING = full cluster scan → O(total data), slow, expensive

-- Every query must be served by the partition key → redesign the table
CREATE TABLE events_by_type (
    event_type  TEXT,
    occurred_at TIMESTAMP,
    user_id     UUID,
    PRIMARY KEY (event_type, occurred_at)
);
-- Now: SELECT * FROM events_by_type WHERE event_type='purchase' AND occurred_at > ?
-- → Single partition scan → fast
```

### DynamoDB Anti-Patterns

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**DynamoDB / table / item** — Amazon's managed NoSQL database, whose *tables* hold *items*. *(explained fully in "3. DynamoDB" above)*

**One table per entity type / relational mindset** — Creating a separate table for each kind of thing (users, orders, items), as you would in SQL. An *entity* is a kind of thing the app tracks. A *mindset* is a habitual way of thinking, here "SQL thinking" applied to the wrong tool.

**N+1 problem** — Making 1 request to get a list, then N more requests (one per list entry) to get the details. With three tables you run one query for the customer, another for their orders, then more for items, plus code to glue results together (an *application-level join*), costing many *round trips* (a request and its reply). The single-table approach fetches all related items with one query: `PK = CUSTOMER#id` with `SK begins_with ORDER#` (the sort key starts with that text).

**Scan** — A DynamoDB operation that reads *every item* in the table. It is slow and expensive on big tables because you pay for everything read.
- *Note:* in the sample, `FilterExpression` is applied by DynamoDB *after* reading the data (not literally "client-side"), and you are still charged for reading everything; the filter only trims what is returned.

**Python code, line by line** — `# BAD ...` is a comment. `dynamodb.scan(TableName='Orders', FilterExpression=Attr('status').eq('pending'))` calls the `scan` function with named arguments: the table to read and a filter that keeps only items where the attribute `status` *eq* (equals) `'pending'`. `dynamodb.query(...)` instead asks only for items in a chosen index: `IndexName` picks the **GSI** (Global Secondary Index — an automatically maintained copy of the data organised by another key), `KeyConditionExpression='#status = :s'` is the condition, and `ExpressionAttributeNames={'#status': 'status'}` plus `ExpressionAttributeValues={':s': {'S': 'pending'}}` fill in the placeholders (`#name` placeholders stand for attribute names, `:value` placeholders for values, `'S'` means "string"). `response = ...` stores the result.
- *Note:* the sample mixes two Python APIs (`Attr` belongs to boto3's higher-level "resource" interface, `{'S': ...}` to the low-level "client" interface); it illustrates the idea rather than being copy-paste ready.

**Throttled** — DynamoDB rejects or delays requests that exceed the table's capacity; scans consume a lot of capacity.

**Auto-increment / sequential integer IDs** — A numbering scheme where each new record gets the next number (1, 2, 3, …). **ULID** (Universally Unique Lexicographically Sortable Identifier) and **UUID** (Universally Unique IDentifier) are long, practically unique identifiers; a UUID is random-looking, a ULID starts with a timestamp so it also sorts by time.

**Hash / hot partition** — DynamoDB hashes the partition key (turns it into a seemingly random number) to choose where an item lives; a *hot partition* receives disproportionate traffic.
- *Note:* the chapter claims sequential integers "may cluster together" after hashing. In practice a good hash spreads sequential keys evenly, so sequence IDs alone are not what causes hot partitions in DynamoDB. The real culprits are low-cardinality keys (like `status`) or keys where all current traffic hits one value (like today's date). Random IDs are still a fine habit, and they are useful when ids must not be guessable.

</details>

**1. One Table per Entity Type (relational mindset):**
```
BAD: users table, orders table, items table (three DynamoDB tables)
  → "Get customer + all orders + all items for today's fulfillment run"
  → Three separate queries + application-level join
  → N+1 problem at the DynamoDB layer
  
GOOD: Single table with entity prefixes (PK=CUSTOMER#id, SK=ORDER#id, etc.)
  → Query with PK=CUSTOMER#id, SK begins_with ORDER# → all orders in one request
```

**2. Scans:**
```python
# BAD: full table scan
response = dynamodb.scan(TableName='Orders', FilterExpression=Attr('status').eq('pending'))
# DynamoDB reads every item in the table, filters client-side
# At 100M items: reads all 100M, returns N matching → expensive, slow, throttled

# GOOD: GSI query
response = dynamodb.query(
    TableName='Orders',
    IndexName='status-createdAt-index',
    KeyConditionExpression='#status = :s',
    ExpressionAttributeNames={'#status': 'status'},
    ExpressionAttributeValues={':s': {'S': 'pending'}}
)
# Only reads items in the GSI with status=pending → fast, cheap
```

**3. Using numeric sequence IDs instead of composite keys:**
```
BAD: orderId = auto-increment integer
  DynamoDB partitions by hash(PK). Sequential integers → all writes to same partition
  (hash(1), hash(2), hash(3)... may cluster together)
  → Hot partition until enough IDs distributed

GOOD: orderId = ULID or UUID (random-ish)
  → Evenly distributed across partitions
  → No hot partition risk
```

### MongoDB Anti-Patterns

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**MongoDB / document / collection** — A NoSQL database storing *documents* (nested bundles of fields, like a filled-in form) in *collections* (groups of documents). *(explained fully in "2. MongoDB" above)*

**Document bloat** — A document that keeps growing, usually because you keep appending to an array inside it. MongoDB limits one document to **16 MB**, and updating a huge document is slow because large amounts of data are moved around. In the sample, a user document contains `posts: [ /* 100,000 posts over 10 years */ ]`; `/* ... */` is a multi-line comment, ignored by the computer.

**Embed vs reference** — *Embed* = nest the related data inside the parent; *reference* = keep it in another collection and link by id.
- *Good version:* the user document stores just `name` and `postCount: 15423` (a *denormalized count*: a copy of a number kept for convenience so you do not need to count the posts each time). Posts live in a separate `posts` collection, each one pointing to its author with `authorId`.

**`db.posts.find({authorId: "user:789"}).sort({createdAt: -1}).limit(25)`** — Read it left to right: `db.posts` the posts collection; `.find({...})` select documents whose `authorId` matches; `.sort({createdAt: -1})` newest first (`-1` = descending); `.limit(25)` return just 25.

**`_id`** — A document's unique identifier field.

**COLLSCAN / collection scan** — MongoDB reading every document in the collection to answer a query because no index helps. With 10 million orders, finding 1 million pending ones means examining all 10 million.

**Index / `createIndex({status: 1, createdAt: -1})`** — A sorted side-structure that lets MongoDB jump to matching documents. This one indexes `status` ascending and then `createdAt` descending (a *compound* index, whose field order matters). Afterwards the plan changes from `COLLSCAN` to `IXSCAN` (index scan) and examines only the pending documents.

**`explain("executionStats")`** — Asks MongoDB to report how it executed the query: which `stage` it used (`COLLSCAN` or `IXSCAN`) and `totalDocsExamined` (how many documents it looked at). A big gap between documents examined and documents returned means wasted work.

**`//` comment** — In the code samples, text after `//` is a note for humans.

</details>

**1. Document Bloat:**
```javascript
// BAD: embed unbounded array
{
  _id: "user:789",
  posts: [/* 100,000 posts over 10 years */]
  // Document size approaches 16MB limit → writes fail
}

// GOOD: reference with separate collection
{
  _id: "user:789",
  name: "Alice",
  postCount: 15423  // denormalized count
}
// posts collection: {authorId: "user:789", createdAt: ..., content: ...}
// Query: db.posts.find({authorId: "user:789"}).sort({createdAt: -1}).limit(25)
```

**2. Collection Scan Without Index:**
```javascript
// BAD: query without index on large collection
db.orders.find({status: "pending"})
// → COLLSCAN: reads every document in the collection
// → At 10M orders: reads 10M documents to return 1M pending

// Detect in explain:
db.orders.find({status: "pending"}).explain("executionStats")
// → stage: "COLLSCAN", totalDocsExamined: 10000000

// Fix:
db.orders.createIndex({status: 1, createdAt: -1})
// → stage: "IXSCAN", totalDocsExamined: 1000000 (only pending docs)
```

---

## Real-World Example

### Apache Cassandra at Netflix

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Apache Cassandra** — The full name of the Cassandra database: an open-source project (free to use and modify) managed by the Apache Software Foundation, a non-profit that maintains many open-source programs.

**Netflix** — A streaming video service with hundreds of millions of subscribers, a well-known pioneer of running large systems in the cloud. It is cited here as a real example of Cassandra at scale. *Note:* the chapter's "140M subscribers" figure is older; the real number is now higher. Treat the details as an illustrative sketch, not an exact description of Netflix's internals.

**Subscriber / viewing history / watch events** — A *subscriber* is a paying customer. *Viewing history* is the list of titles each person watched; each viewing is a *watch event*, a record saved in the database. *Write-heavy* = far more saving than reading.

**Eventually consistent is OK** — Fine if different copies of data briefly disagree, because a slightly out-of-date "recently watched" list harms nobody.

**User preferences / key-value lookup** — Per-user settings, fetched by user id alone: the simplest query shape.

**Service discovery / microservice** — A *microservice* is one small program that does one job as part of a bigger application. *Service discovery* is a phonebook so each program can find the network address of the others, and here Cassandra stores that registry.

**Configuration (CQL) line by line** — `CREATE TABLE viewing_history (...)` makes a table; `user_id UUID` (a 128-bit unique id), `viewed_at TIMESTAMP` (date and time), `content_id UUID`, `progress INT` (a whole number: seconds watched). `PRIMARY KEY (user_id, viewed_at)` makes `user_id` the **partition key** (picks the node; all of one user's history together) and `viewed_at` the **clustering key** (sorts inside it). `WITH CLUSTERING ORDER BY (viewed_at DESC)` stores newest first. `compaction = {... 'TimeWindowCompactionStrategy', 'DAYS', '7'}` selects **TWCS**: group data written in the same 7-day window into the same files and never mix windows, so old files can be dropped whole. `default_time_to_live = 7776000` makes rows **expire automatically** after 7,776,000 s = 90 days (90 × 86,400). `--` starts a comment.

**Query line by line** — `SELECT content_id, viewed_at, progress FROM viewing_history WHERE user_id = alice_uuid LIMIT 20;` means: fetch those three columns from Alice's partition and stop after 20 rows. Because the rows are already newest-first, the first 20 *are* the latest 20, read from one partition in milliseconds.

**Consistency levels `LOCAL_ONE`, `LOCAL_QUORUM`** — Per-request settings for how many replicas must answer. `LOCAL_ONE` = one replica in the nearby data centre (fast, maybe stale). `LOCAL_QUORUM` = a majority of replicas in the nearby data centre (stronger). A *data centre* is a building of servers; *local* means the one nearest the request. *Billing/subscription writes* need the stronger setting because money must be right.

**Separate clusters per region / cross-region replication lag / hot path** — A *region* is a geographic area (e.g. US East). Keeping a separate Cassandra cluster in each region avoids waiting for copying between continents (*replication lag*: delay before a change reaches the other copy). The *hot path* is the code that runs on every user request and must stay fast.

**`ALLOW FILTERING`** — A CQL flag that forces a slow full scan. Netflix avoids it by designing every query around the partition key.

</details>

Netflix uses Cassandra at massive scale for:
- **Viewing history:** 140M subscribers × watch events → write-heavy, eventually consistent is OK
- **User preferences:** per-user settings, key-value lookup by userId
- **Service discovery:** each microservice registers in Cassandra, others discover via lookup

**Netflix's Cassandra configuration for viewing history:**
```cql
CREATE TABLE viewing_history (
    user_id   UUID,
    viewed_at TIMESTAMP,
    content_id UUID,
    progress  INT,   -- seconds watched
    PRIMARY KEY (user_id, viewed_at)
) WITH CLUSTERING ORDER BY (viewed_at DESC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy',
                    'compaction_window_unit': 'DAYS',
                    'compaction_window_size': '7'}
  AND default_time_to_live = 7776000;  -- 90 days

-- Query: "Show Alice her last 20 watched titles"
SELECT content_id, viewed_at, progress
FROM viewing_history
WHERE user_id = alice_uuid
LIMIT 20;
-- Returns in milliseconds from a single partition
```

**Netflix lessons:**
- Consistency level `LOCAL_ONE` for viewing history reads — slightly stale history is acceptable
- `LOCAL_QUORUM` for billing/subscription writes — must be consistent
- Separate clusters per region — no cross-region replication lag in hot path
- Never use `ALLOW FILTERING` — all queries designed around partition key

---

## Failure Scenarios

### Scenario 1: Cassandra Hot Partition Causing Cluster Imbalance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scenario / incident / root cause / postmortem fix** — A *scenario* is a made-up (or real) story used to teach. An *incident* is a real outage or problem in production (the live system customers use). The *root cause* is the underlying reason, not the symptom. The "fix applied after incident" is what the team changed.

**E-commerce / Black Friday** — *E-commerce* is online shopping. *Black Friday* is the big annual sale day in the United States, known for traffic spikes (sudden surges).

**Partition key = `product_category`** — The column Cassandra hashes to choose a node. With only 5 categories there are only 5 partitions. *Cardinality* = number of distinct values; this key has *low cardinality*. A *hot partition* results when 70% of writes use the same value ("electronics").

**Writes/second** — How many save operations per second: here 200,000 to one node versus 10,000 per node elsewhere.

**CPU 100% / disk I/O saturated** — The *CPU* (the processor that runs instructions) is fully busy; *I/O* (input/output) to the *disk* (permanent storage) is at its maximum, so extra work has to wait.

**GC pauses** — Cassandra is written in Java, which periodically stops the program to clean up unused memory (*garbage collection*). Under heavy load these pauses get long and frequent (every 5 seconds here), so the node stops answering for a moment.

**Timeouts: read timeout / write timeout** — A request gives up because no reply arrived in time ("Write timeout: timed out waiting for response").

**Coordinator / hinted handoff / backlog / memory pressure** — The *coordinator* is the node that received the request. When a replica does not answer, the coordinator stores a *hint* (a to-do note to deliver later) in a process called **hinted handoff**; a *backlog* is a growing pile of undelivered hints, and storing them uses memory (*memory pressure* — the server running short of RAM). The node then **drops writes** (refuses or loses them).

**Idle** — Doing nothing: the other nodes had spare capacity that couldn't be used because the traffic wasn't spread.

**Fix: composite partition key `(product_category, shard_id)` with `shard_id = hash(product_id) % 100`** — Add a second key part. A *hash* turns `product_id` into a seemingly random number; `% 100` (modulo: the remainder after dividing by 100) leaves a number 0-99, the *shard id*. So 5 × 100 = 500 partitions, spread across the nodes.

**`nodetool cfstats` / alert at 10× average** — *nodetool* is Cassandra's admin command-line tool and `cfstats` shows per-table statistics (it is named `tablestats` in newer versions; the old name still works as an alias). *Alert* means send a warning to the on-call engineer when a measure crosses a threshold (here a partition receiving 10 times the average).

**Capacity** — How much work a system can handle. The system *had* capacity overall but could not use it because of the skewed partition.

</details>

```
E-commerce platform. Partition key = product_category.
Categories: electronics, clothing, books, home, sports.

Black Friday:
  70% of all writes: category = "electronics" (everyone buying phones/laptops)
  
Cassandra node for "electronics" partition:
  Write rate: 200,000 writes/second → one node
  Other nodes: 10,000 writes/second → four nodes
  
Electronics node: CPU 100%, disk I/O saturated, GC pauses every 5 seconds
During GC pauses: read timeouts, write timeouts
Coordinator: timeouts → hinted handoff backlog grows → memory pressure
Node begins dropping writes: "Write timeout: timed out waiting for response"

Other nodes: completely idle. System has capacity but can't use it.

Root cause: Low-cardinality partition key (5 categories for 5M products/day)

Fix applied after incident:
  Partition key: (product_category, shard_id) where shard_id = hash(product_id) % 100
  → 5 × 100 = 500 partitions → evenly distributed
  → Each node handles a proportional share of "electronics" traffic
  
Prevention: Cassandra nodetool cfstats — monitor per-partition read/write rates.
  Alert if any partition gets 10× average per-node throughput.
```

### Scenario 2: MongoDB Unbounded Array Document Bloat

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Unbounded array** — An *array* is a list stored inside a document (here a list of comments). *Unbounded* means it has no maximum size: a post can keep collecting comments forever.

**MongoDB 16 MB limit / document** — MongoDB will refuse to store a single *document* (a self-contained bundle of fields) larger than 16 megabytes. 100,000 comments × 500 bytes = 50,000,000 bytes ≈ 50 MB, over the limit, so adding another comment fails. (A *byte* holds one letter; 1 MB is about a million bytes.)

**`{postId: "p123", comments: [{...}, {...}, ...]}`** — A document with an id and a list of comment objects; `{...}` and `...` mean "contents omitted".

**Viral post** — A post that spreads very fast and gets huge amounts of interaction.

**Read-only (effectively)** — The data can be read but not added to, because every update fails.

**Investigation / monitoring / alert** — *Monitoring* = automatically measuring the health of a system. *Alert* = an automatic warning when a measure crosses a limit. This team had no document-size monitor, so users had to report the problem.

**Emergency fix: migrate comments to a separate collection** — A *migration* moves data to a new structure. Here you copy comments into their own *collection* (a group of documents, like a table), change the application to query comments separately, then remove the old array. This took 3 days *under live traffic* — while real users were still using the system, which makes migrations risky.

**Prevention: reference + separate collection** — Instead of embedding the list, store each comment as its own document that *references* the post by id.

**`db.collection.stats()` / `avgObjSize` / `maxSize`** — A MongoDB command reporting statistics about a collection, including the average document size. *Note:* in modern MongoDB `stats()` is deprecated in favour of the `$collStats` aggregation stage, and there is no built-in `maxSize` field there; the idea is "measure document sizes and alert before the limit". *Alert if approaching 12 MB* means warn at 75% of the 16 MB cap.

**Operational check** — A routine, deliberate inspection, here a regular query for unusually large documents.

</details>

```
Social platform stores all comments in the post document:
  {postId: "p123", comments: [{...}, {...}, ...]}

A viral post accumulates 100,000 comments over 2 years.
Document size: 100,000 × 500 bytes = 50MB → EXCEEDS MongoDB 16MB limit.
  → writes to the post fail: "Document size exceeds 16MB limit"
  → post becomes read-only effectively (can't add comments)

Investigation: no document size monitoring, no alert until user reports "can't comment"

Emergency fix: migrate comments to a separate collection.
  1. Extract comments from the document into a new "comments" collection.
  2. Update application to query comments separately.
  3. Remove comments array from posts documents.
  
This migration was unplanned and took 3 days under live traffic.

Prevention:
  1. Design: never embed unbounded arrays. Use reference + separate collection.
  2. Monitor: db.collection.stats() → avgObjSize, maxSize. Alert if approaching 12MB.
  3. Operational check: query for large documents regularly.
```

---

## Performance Considerations

### Cassandra Read Performance — The Consistency Level vs Latency Trade-off

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance** — How fast and how much work a system can do. Usually measured by latency and throughput.

**Latency, ms** — The time one request takes, from asking to getting the answer. 1 ms (millisecond) = one thousandth of a second.

**p50 and p99 (percentiles)** — If you sort all request times from fastest to slowest, **p50** (the median) is the time that half of requests beat; **p99** is the time that 99 out of 100 requests beat, so it describes the slowest 1%. Engineers watch p99 because users feel the slow ones.
- *Example:* `p50=0.5ms, p99=2ms` means half the reads finish within 0.5 ms and 99% within 2 ms.

**AZ (Availability Zone)** — A separate data-centre building (or group of buildings) inside one cloud region, with independent power and networking. Putting 2 nodes in each of 3 AZs means one building's failure takes out only a third of the cluster.

**DC (data centre)** — A facility of servers. *Cross-DC* means across different facilities (slower, since they are farther apart).

**RF=3 / replicas** — Three copies of every row, stored on three different nodes.

**Consistency levels** — How many replicas must answer a request.
- **`ONE`** — one replica is enough: lowest latency (0.5 ms p50), survives 2 replica failures, but may return *stale* (out-of-date) data, up to seconds old.
- **`LOCAL_QUORUM`** — a majority (2 of 3) of the replicas in the local DC: a bit slower, survives 1 failure per DC, and near-consistent.
- **`ALL`** — every replica must answer, so latency equals the *slowest* replica (p99 = 15 ms), and any one failure breaks the read; but data is fully consistent within the DC.
- *`LOCAL_ONE`* — like `ONE` but restricted to the local DC.
- *`QUORUM` (cross-DC)* — a majority of all replicas across all DCs, so you wait for far-away ones.

**Availability** — Still being able to answer requests despite failures.

**Durability / DR (disaster recovery)** — *Durability*: acknowledged data is not lost. *DR* = being able to recover after a whole data centre is lost, e.g. by keeping a copy in another region; "cross-DC consistency (DR guarantees)" means the second site also has the data.

**User-facing reads / financial writes** — Requests that a customer waits on (profile, feed) tolerate slightly stale data and need speed; payments must be correct, so they need at least `LOCAL_QUORUM`.

**"Trade-off"** — Gaining one benefit (speed) by giving up another (consistency). The chapter's lesson: stronger consistency costs latency and availability.

*Note:* the specific numbers are illustrative; real latencies depend on hardware, data size and load.

</details>

```
6-node cluster, RF=3, cross-AZ (2 nodes per AZ):

Consistency Level ONE (any 1 of 3 replicas):
  Latency: p50=0.5ms, p99=2ms
  Availability: survives 2 replica failures
  Consistency: stale reads possible (up to seconds of lag)

Consistency Level LOCAL_QUORUM (2 of 3 in same DC):
  Latency: p50=1ms, p99=4ms
  Availability: survives 1 replica failure per DC
  Consistency: near-consistent within DC

Consistency Level ALL (3 of 3 replicas):
  Latency: p50=2ms, p99=15ms (must wait for slowest replica)
  Availability: ANY replica failure → read fails
  Consistency: fully consistent within DC

Practical guide:
  User-facing reads (profile, feed): LOCAL_ONE or LOCAL_QUORUM
  Financial writes (billing, payments): LOCAL_QUORUM minimum
  Cross-DC consistency needed (DR guarantees): QUORUM (cross-DC)
```

### DynamoDB Cost Optimization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cost optimization** — Redesigning how you use a service so the monthly bill goes down while performance stays acceptable.

**On-demand vs provisioned capacity** — Two ways to pay for DynamoDB. *On-demand* charges per request. *Provisioned* means reserving throughput units in advance and paying per hour whether you use them or not.
- **RCU (Read Capacity Unit)** — one strongly consistent read per second of up to 4 KB (two eventually consistent reads). **RCU-hour** is one RCU held for one hour.
- **WCU (Write Capacity Unit)** — one write per second of up to 1 KB.

**The arithmetic, step by step** — `100M reads/day` = 100 million reads a day. On-demand at `$0.25 per million` = 100 × 0.25 = $25/day. Provisioned: spread over the day, 100,000,000 ÷ 86,400 seconds ≈ 1,157 reads per second, so you reserve about 1,157 RCU; × 24 hours = 27,778 RCU-hours; × $0.00013 per RCU-hour ≈ $3.61/day, about 7× cheaper. (`×` means multiply, `÷`/`/` divide, `≈` approximately equal.) *Note:* this assumes perfectly even traffic; real traffic has peaks, so you must reserve for the peak, which narrows the gap.

**DAX (DynamoDB Accelerator)** — A cache (a fast copy of recently used data kept in memory) placed in front of DynamoDB. A *cache hit* (the answer was already there) takes microseconds (millionths of a second, 1 µs = 0.001 ms) versus 1-10 ms from DynamoDB itself. Best for *read-heavy* workloads where the same *hot keys* (frequently requested keys) are read repeatedly, like a product catalog. `~$0.20/hour` is the starting price of a DAX cluster.

**GSI (Global Secondary Index) and projection** — A GSI is an automatically maintained second copy of your data under a different key. *Projection* chooses which attributes (fields) are copied into it:
- *Full (`ALL`)* — the entire item (expensive for big items).
- *Keys-only* — just the key attributes (cheapest).
- *Include* — a specific list of extra attributes.
Every write to the base table also writes to each GSI, costing 1 WCU per 1 KB of projected data. So a 5 KB item with a full-projection GSI costs 5 WCU per write against 1 WCU for keys-only: 5× cheaper.

**Over-projection** — Copying more attributes into an index than your queries actually need, which wastes money on every write.

**Throughput / workload** — *Throughput* = how much work per second; a *workload* = the pattern of requests.

</details>

```
On-demand vs Provisioned capacity:
  100M reads/day: 100M × $0.25 per million = $25/day on-demand
  vs: 100M/86,400 = 1,157 RCU × 24h = 27,778 RCU-hours
      27,778 × $0.00013/RCU-hour = $3.61/day provisioned (7× cheaper!)

DynamoDB Accelerator (DAX): in-memory caching layer
  Cache hit: microsecond reads (vs 1-10ms DynamoDB)
  Cost: DAX cluster from ~$0.20/hour
  Use when: read-heavy workload with repeated hot key reads (e.g., product catalog)

Attribute projection in GSI: only project needed attributes
  Full projection: copies entire item to GSI (expensive if large items)
  Keys-only projection: only PK + SK + GSI keys (minimal cost)
  Include projection: specify only needed attributes
  
  Cost of over-projection: each GSI write costs 1 WCU per 1KB of projected data
  Item size: 5KB → full projection GSI = 5 WCU per write
  Keys-only GSI = 1 WCU per write → 5× cheaper
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — Getting one good thing by accepting a bad one. The table compares three databases across the same criteria. Stars (★) are the author's rough scores out of five: more stars = better.

**Data model** — How the database organises information. *Wide-column* (Cassandra): rows grouped under a partition key with flexible columns. *Document* (MongoDB): nested bundles of fields. *Key-value + document* (DynamoDB): look things up by key; values can be structured.

**Write / read throughput** — How many saves or fetches per second the database sustains. **LSM-Tree** (Cassandra): writes collect in memory and are flushed to disk as sorted files, giving very fast writes, but a read may have to check several files (*multi-SSTable*; an **SSTable** is one such sorted, never-edited file). **B-Tree** (MongoDB): a branching, always-sorted on-disk structure that is fast to read and good for indexes, with slower writes. *Managed* = the vendor (Amazon) operates it; **DAX** is DynamoDB's in-memory cache.

**Consistency: tunable / eventual / strong** — *Tunable* (Cassandra): you pick per request how many replicas must answer (`ONE` to `ALL`). `readConcern` is MongoDB's equivalent setting for how up-to-date data a read must see. *Eventual*: copies catch up after a short delay. *Strong*: reads see the latest write. DynamoDB lets you choose per read.

**Transactions** — Groups of changes that succeed or fail together. *LWT* (Lightweight Transactions, Cassandra): compare-and-set within one partition only. *Multi-document* (MongoDB): across several documents, supported with a replica set. `TransactWriteItems` is DynamoDB's operation for all-or-nothing writes.

**Replica set** — A group of MongoDB servers holding copies of the same data, with one primary accepting writes.

**Query flexibility** — How freely you can ask new questions. Cassandra: low, queries must match the partition key. MongoDB: high, thanks to indexes, the *aggregation pipeline* (a chain of processing stages) and `$lookup` (MongoDB's join). DynamoDB: low, only primary key plus GSIs.

**Operational complexity** — How much work it takes to run it in production. *Cluster tuning* means adjusting many settings. **Atlas** is MongoDB's hosted cloud service.

**Schema flexibility** — Whether you can change the fields freely. *Schemaless* = no required shape.

**Max item size** — The biggest single record: Cassandra's is bounded by the partition, MongoDB's is 16 MB per document, DynamoDB's is 400 KB per item. (*MB* = megabyte, *KB* = kilobyte.)

**Cost model** — How you are billed. *Fixed (EC2 nodes)*: you rent servers (**EC2** = Amazon's rentable virtual computers) and pay for them whether busy or not. *Pay-per-request / provisioned*: DynamoDB's billing styles.

**Workload fit ("best workload")** — The use case a database suits best: write-heavy time series, document-centric apps needing flexible queries, or AWS-native apps with unpredictable traffic.

</details>

| Characteristic | Cassandra | MongoDB | DynamoDB |
|---------------|-----------|---------|----------|
| Data model | Wide-column | Document | Key-value + Document |
| Write throughput | ★★★★★ (LSM-Tree) | ★★★★ (B-Tree) | ★★★★★ (managed) |
| Read throughput | ★★★ (multi-SSTable) | ★★★★ (B-Tree, indexes) | ★★★★★ (managed, DAX) |
| Consistency | Tunable (ONE-ALL) | Tunable (readConcern) | Eventual / Strong |
| Transactions | LWT (limited) | Multi-doc (replica set) | TransactWriteItems |
| Query flexibility | Low (must match PK) | High (aggregation, $lookup) | Low (PK + GSI) |
| Operational complexity | High (cluster tuning) | Medium (Atlas managed) | Low (fully managed) |
| Schema flexibility | Low (schema required) | High (schemaless) | High (schemaless beyond PK) |
| Max item size | Partition-bounded | 16 MB document | 400 KB item |
| Cost model | Fixed (EC2 nodes) | Fixed or Atlas | Pay-per-request / provisioned |
| Best workload | Write-heavy time-series | Document-centric, flexible queries | AWS-native, unpredictable traffic |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system that real customers use (as opposed to a developer's laptop or a test setup). "Production considerations" are the lessons for running a database for real.

**Access pattern** — One specific query your application makes. Write them all down before designing a schema.

**Partition key lookup / bounded sort-key range** — Fetching by exact partition key, or reading a limited stretch of items inside one partition ordered by the sort key (clustering key in Cassandra). These are the only fast operations in Cassandra and DynamoDB.

**Schema** — The definition of tables and keys.

**TTL (Time To Live) / DELETE / tombstone / TWCS** — *TTL*: data expires automatically after a set time. In Cassandra, an explicit `DELETE` writes a *tombstone* (a "deleted" marker) that lingers until compaction. Using TTL together with **TWCS** (Time-Window Compaction Strategy: files are grouped by time period so whole old files are dropped) avoids accumulating them.

**Compaction** — Background merging of Cassandra's stored files into fewer, bigger ones, discarding old and deleted data. Under heavy writes it can fall behind, leaving many files to check per read (**read amplification**: reading far more than the answer needs).

**`nodetool cfstats` and metrics** — *nodetool* is Cassandra's admin command-line tool (`cfstats`, now called `tablestats`, prints per-table figures such as partition sizes). *Metrics* are numbers a system publishes about itself (sizes, rates, latencies) that you graph and alert on. Alert when any partition exceeds 10 MB.

**Unbounded partition** — A partition that can grow forever; a "time bomb" that is harmless now but eventually breaks.

**Scan / Query / GSI Query (DynamoDB)** — A **Scan** reads the entire table. A **Query** reads only items under one partition key (optionally narrowed by a sort-key condition). A **GSI** (Global Secondary Index) is an automatically maintained copy organised under another key, so you can query by other attributes. Never Scan in production.

**MongoDB `COLLSCAN` / `explain("executionStats")`** — A *collection scan* means reading every document in a collection because no index helps. `explain("executionStats")` reports how a query was executed so you can catch scans in code review.

**Index** — A sorted lookup structure that avoids scanning everything; index every field you filter on.

**`compaction_throughput_mb_per_sec`** — A Cassandra setting capping how many megabytes per second compaction may use, so it does not starve normal traffic but still keeps up with writes. *Note:* in Cassandra 4.1 and later the setting is named `compaction_throughput`.

**Multi-million document collection / production incident** — An *incident* is an outage or serious problem; a COLLSCAN on millions of documents on every query can cause one.

</details>

1. **Design for your access patterns, not your data model.** Before writing a single Cassandra table or DynamoDB schema, write down every query the application will make. Every query must be served by a partition key lookup or bounded sort key range. No exceptions in production.
2. **Set TTLs instead of issuing deletes in Cassandra.** Every explicit DELETE creates a tombstone. Tombstones accumulate until compaction cleans them. For time-series data, use TTL on writes and TWCS compaction — zero tombstone accumulation.
3. **Monitor partition sizes in Cassandra.** Use `nodetool cfstats` and Cassandra metrics to alert when any partition exceeds 10 MB. An unbounded growing partition is a time bomb.
4. **Never run a DynamoDB Scan in production.** A Scan reads the entire table. At scale, it is expensive and slow. Every access pattern must be served by a Query (PK + optional SK condition) or a GSI Query. If you find yourself using Scan, redesign the schema.
5. **Index every field you filter on in MongoDB.** MongoDB will happily run a COLLSCAN (collection scan) on an unindexed field. Use `explain("executionStats")` in code review for every new MongoDB query. COLLSCAN on a multi-million document collection = production incident.
6. **Test compaction behavior under write load.** Cassandra compaction is a background process. Under heavy write load, compaction may fall behind, causing read amplification (more SSTables to check). Tune compaction throughput (`compaction_throughput_mb_per_sec`) to keep up with write rate.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cardinality (high vs low)** — The number of distinct values a field can take. `status` with 3 values has *low* cardinality; `user_id` with millions has *high* cardinality. A partition key needs high cardinality so data spreads evenly across the nodes; with few values you get a *hot partition* (one overloaded node).
- *Analogy:* dealing cards into 3 piles versus 3 million piles.

**Partition key** — The field Cassandra hashes to decide which node stores a row. *Region* (e.g. US-East) and *product_type* are examples of poor choices.

**Embedding unbounded arrays (MongoDB)** — *Embedding* means nesting related items inside a document; an *array* is a list; *unbounded* means it may grow forever ("user has posts", "post has comments"). Documents have a 16 MB size limit, so use a separate collection and reference by id.
- *1-to-many* — one parent, many children, where "many" can be huge.

**`db.users.findOne({email: "alice@example.com"})`** — MongoDB code: in the `users` collection, find one document whose `email` is that value. Without an *index* (sorted lookup structure) on `email`, MongoDB must read every document (a *full collection scan*), getting slower as data grows.

**TTL for time-series data** — *Time-series* data is events stored in time order. *TTL* (Time To Live) makes rows expire automatically. Without it old rows pile up forever. The only other ways to remove rows are explicit deletes, which create **tombstones** (markers that hide deleted data until compaction cleans it).

**Beginner mistake vs senior mistake** — The chapter separates errors made from not knowing the basics from errors made by experienced people applying old habits.

</details>

1. **Choosing partition key with low cardinality.** `status` (3 values), `region` (5 values), `product_type` (10 values) — all make terrible Cassandra partition keys. The partition key must have high cardinality (millions of distinct values) to distribute data evenly.
2. **Embedding unbounded arrays in MongoDB documents.** "User has posts," "Post has comments," "Group has members" — all have the potential to grow without bound. Reference with a separate collection for any 1-to-many relationship where N can grow large.
3. **Using MongoDB as a key-value store with no indexes.** Calling `db.users.findOne({email: "alice@example.com"})` with no index on `email` does a full collection scan every time. Every field used in a filter must be indexed.
4. **Not setting TTL in Cassandra for time-series data.** Without TTL, old data accumulates forever. Cassandra does not have a built-in "drop rows older than 30 days" mechanism beyond TTL or explicit deletes (which create tombstones).

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`ALLOW FILTERING`** — A Cassandra flag that makes a query run even when it does not use the partition key, by reading the entire table and discarding non-matches. In the example, at 10,000 rows (*staging*, a rehearsal environment that copies production but is much smaller) it takes 5 ms; at 10 million rows in *production* (the live system) it takes 30 s.
- `O(table size)` vs `O(result size)` — "Big-O" notation describing how cost grows. `O(table size)`: cost grows in proportion to the whole table, however few rows match. `O(result size)`: cost grows only with how many rows you actually return.

**Eventually consistent GSI** — A **GSI** (Global Secondary Index) is a second, automatically maintained copy of data under a different key. In DynamoDB, a write to the base table reaches the GSI a moment later (*asynchronously* = in the background). So reading from the GSI right after writing may not show the new item.
- *Read your own writes* — being able to read back what you just wrote. Fix: read by primary key from the base table, or accept a short delay (the *eventual consistency window*).

**MongoDB multi-document transactions** — A *transaction* groups changes so they all happen or none do (see ACID). In MongoDB they work but add latency and reduce throughput (requests handled per second). **Embed** related data (nest it in one document) so most operations touch just one document, which is atomic anyway.

**Cassandra secondary index** — An extra lookup structure on a non-key column. In Cassandra it is *local to each node*: each node indexes only its own data, so a query must be broadcast to *all* nodes and results collected. `O(nodes × local_result)` means cost grows with the number of nodes multiplied by the results each node finds; it degrades as the cluster grows. The preferred approach: a separate *query table* (denormalized copy) keyed for that query.

**Mistake vs modelling** — *Data modelling* means designing the structure of data; the chapter says model explicit tables per query rather than leaning on indexes.

</details>

1. **Using Cassandra ALLOW FILTERING because "it works in testing."** At 10,000 rows in staging, ALLOW FILTERING returns in 5ms. At 10 million rows in production, it takes 30 seconds. The performance is O(table size), not O(result size). It will always fail in production eventually.
2. **Not accounting for DynamoDB's eventually consistent GSI.** A write to the base table propagates to the GSI asynchronously. A read from the GSI immediately after a write may not see the new item. If your access pattern requires reading your own writes via a GSI, you either need to read from the base table (by PK) or accept the eventual consistency window.
3. **Multi-document MongoDB transactions as the default.** Transactions in MongoDB work but add latency and reduce throughput. The correct approach is to design your schema so most operations only touch one document (embed related data). Use transactions only when cross-document atomicity is truly unavoidable.
4. **Cassandra secondary indexes as a substitute for proper modeling.** Cassandra's secondary indexes are local to each node. A query on a secondary index broadcasts to all nodes and collects results — O(nodes × local_result). This works at small scale but degrades with data size and cluster size. Always model with explicit query tables instead.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design, like a bad smell in a kitchen: not proof of a problem, but a strong hint something is wrong. (Borrowed from "code smell".)

**`ALLOW FILTERING` in production** — A Cassandra flag forcing a *full cluster scan* (reading every node's data). It "works" on small data and fails as data grows, hence "time bomb". *Production* = the live system.

**COLLSCAN / collection with no indexes** — MongoDB reading every document in a *collection* (a group of documents, like a table) because there is no *index* (sorted lookup structure) to help.

**One DynamoDB table per entity type** — Copying the relational habit of one table per kind of record. It causes the **N+1** pattern: one query for the list, then one more per element. **Scatter-gather reads** = sending requests to many places and combining the answers. It makes it impossible to serve access patterns efficiently.

**TTL / explicit DELETE / tombstone** — *TTL* (Time To Live) makes data expire automatically. An explicit `DELETE` in Cassandra writes a **tombstone**, a marker that hides the data until compaction removes it. Many tombstones slow reads: *read degradation*.

**Time-series data** — Records stored in order of time (logs, measurements).

**"NoSQL chosen because SQL is slow"** — Picking a new technology without finding the real bottleneck (the slowest part). Often the real problem was a *missing index*, so the fix would have been one line.

**100M-user table / 100 TB / gigabytes per partition** — *M* = million; *TB* (terabyte) = about a thousand gigabytes. If the partition key is `user_id` and each user has years of events, a single partition can reach gigabytes. This is **unbounded growth**: a partition that never stops growing, causing huge **GC** (garbage collection: the pauses when Java cleans unused memory) and compaction trouble.

</details>

- **Cassandra cluster with `ALLOW FILTERING` in production queries** → full cluster scan → time bomb
- **MongoDB collection with no indexes** → COLLSCAN on every query → will fail at scale
- **DynamoDB with one table per entity type** → N+1 queries, scatter-gather reads, impossible to serve access patterns efficiently
- **Cassandra with no TTL on time-series data + explicit DELETE rows** → tombstone accumulation → read degradation
- **NoSQL database chosen "because SQL is slow"** without identifying the actual bottleneck → the problem was missing indexes, not the wrong database
- **Cassandra partition key = user_id on a 100M user table with 100TB of data** — every user partition potentially gigabytes → unbounded growth, massive GC, compaction issues

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — One of the most senior engineering roles: someone who makes technology decisions that affect many teams.

**Perspective / decision framework** — A way of thinking and a checklist for making a choice consistently.

**Access pattern** — A specific query the application repeatedly runs. The central question is which data model and storage engine make those queries fast at the scale needed.

**Write rate / sustained / writes per second** — How many saves per second, held *sustained* (continuously, not just in a brief burst). `> 10,000` means "more than ten thousand".

**Sharded / connection-pooled / write-optimized (SQL)** — Ways to make a relational database handle more. *Sharding* splits data across several database servers. *Connection pooling* reuses a fixed set of open connections instead of opening a new one per request (opening is slow). *Write-optimised* means tuned for fast saving.

**PostgreSQL** — A popular relational database that can handle < 10,000 writes/second on its own easily.

**Query patterns: arbitrary filtering, aggregations, JOINs** — *Arbitrary filtering* = filtering by any field you like. *Aggregation* = computing totals, averages, counts across many records. *JOIN* = combining rows from different tables. SQL excels at these; NoSQL is better at "fetch entity by ID" or "time-series for user X".

**Consistency requirements** — How up-to-date reads must be. **ACID** = Atomicity, Consistency, Isolation, Durability (the classic database guarantees). **Linearizability** = behaves as if there were one copy and all operations happen in one global order. **LWT** (Lightweight Transactions) = Cassandra's conditional writes that give linearizability within one partition, at a cost. **Eventual consistency** = copies converge after a delay; fine for feeds and view counts, dangerous for balances and inventory (*anomalies*: surprising incorrect results such as two buyers getting the last item).

**Operational capability** — The team's ability to *run* the system: *tuning compaction* (adjusting background merging), *managing node replacements*, *capacity planning* (forecasting how much hardware is needed), *tombstone monitoring*. **Fully managed** means the vendor does this. **Vendor lock-in** = becoming dependent on one company's service so moving away is hard.

**MongoDB Atlas** — MongoDB's hosted, managed service.

**Partition key / clustering key** — In Cassandra, the key that picks the node, and the key that sorts rows inside it. Choosing Cassandra commits you to always query by the partition key (`user_id` here).

**Tombstones and compaction** — A *tombstone* is a deletion marker; *compaction* is the background merging that eventually removes it. Both are ongoing operational chores.

**Trade-offs "not afterthoughts"** — The costs of a choice are part of the decision, not details to discover later.

</details>

The question is never "SQL or NoSQL?" The question is: **"What access patterns does this workload require, and which data model and storage engine makes those access patterns efficient at the required scale?"**

**A Principal Engineer's NoSQL decision framework:**

1. **Identify the write rate.** If it's > 10,000 writes/second sustained, you need either a highly tuned SQL setup (sharded, connection-pooled, write-optimized) or a purpose-built write-optimized NoSQL (Cassandra, DynamoDB). Below 10,000 writes/second, PostgreSQL handles it easily.

2. **Identify the query patterns.** If queries require arbitrary filtering, complex aggregations, JOINs across many relationships — SQL is superior. If every query is "fetch entity by ID" or "fetch time-series for user X" — NoSQL models it more efficiently.

3. **Identify consistency requirements.** Financial data, inventory counts, user balances — need ACID or at least linearizability for write operations. Cassandra (without LWT) and DynamoDB's eventual consistency require careful application-level design to avoid anomalies. Activity feeds, view counts, analytics — eventual consistency is fine.

4. **Identify the team's operational capability.** A self-managed Cassandra cluster requires significant operational expertise: tuning compaction, managing node replacements, capacity planning, tombstone monitoring. DynamoDB is fully managed but has vendor lock-in and query model constraints. MongoDB Atlas is managed with more query flexibility. If the team lacks NoSQL operational experience, managed services reduce risk.

**The most important insight:** NoSQL is not a database that replaces SQL — it is a different shape of data structure that makes some access patterns fast and others impossible. When you choose Cassandra for user events, you are committing to: always querying by user_id (partition key), accepting eventual consistency, and managing tombstones and compaction. These are not afterthoughts — they are the core trade-offs. Make them deliberately.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist where engineers examine a proposed design before it is built, asking hard questions to find weaknesses early. These ten questions are such a checklist.

**NoSQL schema / access pattern** — The structure of the tables plus the list of queries it must serve. Each query should be a **PK lookup** (fetch by exact partition key) or a **bounded sort-key range** (read a limited, sorted slice of one partition).

**Partition key / high cardinality** — The key deciding where data lives; *high cardinality* means millions of distinct values, which spreads data evenly and avoids **hot partitions** (one overloaded node).

**Unbounded partition growth** — A partition that keeps growing forever; "maximum partition size in 5 years" asks you to project it.

**TTL (Time To Live) / explicit DELETE (Cassandra)** — TTL makes data expire automatically; a `DELETE` writes a tombstone (a deletion marker that slows reads until compaction removes it).

**Index / `EXPLAIN` (MongoDB)** — An *index* is a sorted lookup structure. `EXPLAIN` (in MongoDB, the `explain()` method) shows how a query is executed, revealing whether it scans every document.

**Scan / GSI (DynamoDB)** — A *Scan* reads the whole table; a **GSI** is an automatically maintained copy of data under a different key for other access patterns. Questions ask whether any Scan is used and whether GSIs match real needs.

**Consistency level (read and write)** — Per-request setting of how many replicas must answer (`ONE`, `QUORUM`, `ALL`, …). Is it strong enough for the data's correctness requirements?

**Node failure / degrade gracefully** — What happens when a server dies: at the configured level the system should keep working at reduced capacity rather than failing completely. E.g. with 3 copies and `QUORUM` (2 of 3), one node can fail.

**`ALLOW FILTERING`** — The flag forcing full scans; the *remediation plan* is the plan for removing it (typically a new table designed for that query).

**Monitoring strategy** — What numbers you will watch and alert on: partition size, **tombstone count**, **document size** (MongoDB), and **hot key detection** (finding a single key getting too much traffic in DynamoDB).

</details>

1. What are the specific access patterns this NoSQL schema serves? Is every access pattern served by a PK lookup or bounded sort key range?
2. What is the partition key? Does it have high cardinality (millions of distinct values) to avoid hot partitions?
3. Is there any risk of unbounded partition growth? What is the maximum partition size in 5 years?
4. For Cassandra: is TTL set on time-series data? Are explicit DELETEs avoided?
5. For MongoDB: does every query field have an index? Has EXPLAIN been run on every query in the codebase?
6. For DynamoDB: are there any Scan operations? Are GSIs designed around actual access patterns?
7. What is the consistency level for read and write operations? Is it sufficient for the data's correctness requirements?
8. What happens when a Cassandra node fails? Does the system degrade gracefully at the configured consistency level?
9. Is ALLOW FILTERING used anywhere in Cassandra queries? If so, what is the remediation plan?
10. Is there a monitoring strategy for partition size, tombstone count (Cassandra), document size (MongoDB), and hot key detection (DynamoDB)?

---

## Visual / Animation Specification

### Animation 1: Cassandra Consistent Hashing and RF=3

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written storyboard describing an animated diagram, step by step, that a designer would later build.

**Consistent hashing / ring** — A way to decide which node stores which data. A **hash function** turns a key (like `user:789`) into a number (a *token*); picture all numbers around a circle (the *ring*) with each node owning an arc. The data goes to the node whose arc contains the number. When a node joins or leaves, only its neighbours' data moves.
- *Analogy:* a roundabout with six exits; your ticket number decides which exit you take.

**Node / A-F** — One server of the database, labelled A to F in the picture.

**RF=3 (Replication Factor)** — Each row is stored on 3 nodes: the **primary** (owner of the token) and **replicas 1 and 2** (the next nodes clockwise). *Clockwise* = next going around the circle.

**Write in flight / ACK** — While a write is travelling to the nodes it is "in flight" (orange); when a node confirms it saved the data it sends an **ACK** (acknowledgement) and turns green.

**QUORUM (2 of 3)** — A majority of the replicas. Once two ACKs arrive, the **coordinator** (the node handling the client's request) tells the client "success", even though the third replica D is still writing. D catches up soon.

**Node failure / read at QUORUM** — When node B goes down, a read at QUORUM asks C and D, which both hold the data, so it succeeds: "RF=3 gives 3 copies; QUORUM needs 2; one failure is tolerated".

**Token `27,456`** — An illustrative hash value placing `user:789` between B and C in the diagram.

</details>

**Circle (ring) with 6 labeled nodes equally spaced: A, B, C, D, E, F.**

**Step 1:** Arrow "Write: user:789" → hash function → pointer lands between B and C on the ring.
"Token: 27,456 → Primary: Node B"

**Step 2:** Three arrows fan out from Node B clockwise: B (primary), C (replica 1), D (replica 2). All three colored orange (write in flight).

**Step 3:** B and C turn green (ACK received). D stays orange (still writing). "QUORUM met (2 of 3)." Client receives success.

**Step 4:** Node B fails (greyed out, X icon). "Node B is down."

**Step 5:** "Read: user:789 at QUORUM." Coordinator contacts C and D (both have the data). Green check. "Read succeeds — 2 of 3 replicas available."

**Caption:** "RF=3: data on 3 nodes. QUORUM: 2 of 3. One failure: system continues."

### Animation 2: Single-Table DynamoDB Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Panel** — One section of the animation's screen; here two panels are shown side by side to compare approaches.

**SQL mindset (3 tables)** — The relational habit of one table per kind of thing (customers, orders, items). To show a customer with orders and items you make three database calls (**round trips**: each is a request and its reply), then combine the results in code.

**DynamoDB single-table design** — Putting all kinds of records into one DynamoDB table, with keys shaped so related records share a **partition key (PK)**. Items such as `CUSTOMER#c789 / PROFILE` and `CUSTOMER#c789 / ORDER#o123` and `.../ORDER#o123/ITEM#i001` share the PK `CUSTOMER#c789` and differ in **sort key (SK)**. `Query: PK=CUSTOMER#c789` returns all of them with one request: 1 round trip.

**Access pattern 4 / GSI** — "All pending orders" cannot be answered by customer key. A **GSI (Global Secondary Index)** is a separate, automatically maintained copy of data organised by another key (here status). Querying it returns pending orders quickly without scanning the base table (reading everything).

**Caption** — The short explanatory line displayed with the animation.

</details>

**Two panels: "SQL mindset (3 tables)" vs "DynamoDB single-table"**

**Left panel — SQL mindset:**
Three separate boxes: Customers table, Orders table, Items table.
"Get customer + orders + items" → 3 arrows → 3 database calls → "3 round trips."

**Right panel — Single table:**
One DynamoDB table shown. Items visible: CUSTOMER#c789/PROFILE, CUSTOMER#c789/ORDER#o123, CUSTOMER#c789/ORDER#o123/ITEM#i001.
"Query: PK=CUSTOMER#c789" → single arrow → all related items returned.
"1 round trip."

**Then:** Access pattern 4 ("all pending orders") demonstrated: GSI query animation — GSI table highlighted, filtered by status=pending → fast result without scanning base table.

**Caption:** "One table, all entity types, all access patterns. The DynamoDB single-table pattern."

---

## Hands-On Tutorial

### Cassandra Schema Design Exercise

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial / exercise** — A step-by-step practice session where you type commands yourself and watch the results, so the ideas become concrete.

**Terminal / shell / command** — A *terminal* is a window where you type text instructions (*commands*) to the computer instead of clicking. The *shell* is the program that reads them (bash is a common one). `# ...` at the start of a line in a bash sample is a *comment*: a note for humans that the computer ignores.

**Docker / container / image** — **Docker** is a tool that runs programs in *containers*: lightweight, sealed boxes holding a program plus everything it needs, so it behaves the same on any computer. An *image* is the pre-packaged blueprint you start a container from (here `cassandra:4.1` = the Cassandra program, version 4.1; the part after `:` is the *tag*, i.e. version).
- *Analogy:* a container is a ready-meal in a sealed tray: no cooking skills (installation) needed, just heat and serve.

**`docker run -d --name cassandra -p 9042:9042 cassandra:4.1`** — Start a new container. `docker run` creates and starts it; `-d` (detached) runs it in the background; `--name cassandra` gives it the name "cassandra" so later commands can refer to it; `-p 9042:9042` *publishes a port*, connecting port 9042 on your computer to port 9042 in the container (a **port** is a numbered doorway on a computer through which a program receives network connections; 9042 is Cassandra's standard one); `cassandra:4.1` is the image.

**`docker exec -it cassandra cqlsh`** — Run a command inside the already-running container. `exec` = execute; `-i` keeps input open and `-t` provides a text terminal (together `-it` = interactive); `cassandra` is the container's name; `cqlsh` is the command: Cassandra's interactive **CQL shell**, where you type CQL statements.

**CQL / keyspace / replication** — Cassandra's SQL-like language. `CREATE KEYSPACE ecommerce WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};` makes a top-level container named `ecommerce`. `SimpleStrategy` places copies without regard to data centres (fine for one test machine); `'replication_factor': 1` keeps just one copy (production uses 3). `USE ecommerce;` selects it as the current keyspace.

**`CREATE TABLE order_events_by_user (...)`** — Makes a table. Columns: `user_id UUID` (a unique 128-bit identifier), `event_time TIMESTAMP`, `order_id UUID`, `event_type TEXT` (a string), `metadata MAP<TEXT, TEXT>` (a dictionary of text keys to text values). `PRIMARY KEY (user_id, event_time)` makes `user_id` the **partition key** (chooses the node; all of a user's rows together) and `event_time` the **clustering key** (sorts rows inside it). `WITH CLUSTERING ORDER BY (event_time DESC)` sorts newest first. `default_time_to_live = 7776000` makes rows expire after 7,776,000 s = 90 days (**TTL**, Time To Live). `-- 90 days` is a CQL comment.

**`INSERT INTO ... (columns) VALUES (...) USING TTL 86400;`** — Adds a row. `uuid()` generates a fresh random UUID; `toTimestamp(now())` turns the current moment into a timestamp; `'ORDER_PLACED'` is a text value. `USING TTL 86400` makes this one row expire after 86,400 s = 1 day (overriding the table default).

**`SELECT * FROM ... WHERE user_id = <user_id> LIMIT 20;`** — Fetch up to 20 rows for one user. `*` = all columns; `<user_id>` is a placeholder you replace with a real id; `LIMIT 20` stops after 20 rows. Because `user_id` is the partition key, this goes straight to one partition: fast.

**`... WHERE event_type = 'ORDER_PLACED' ALLOW FILTERING;`** — Filters on a non-key column. `ALLOW FILTERING` forces Cassandra to read everything and discard non-matches (a **full scan**), so it "works" but is unacceptable in production. The chapter's note `-- This works but ...` is a CQL comment.

**Query table for another access pattern (`order_events_by_type`)** — The right fix is a second table whose partition key is `event_type`, with `event_time` as the clustering key: the same data (*denormalized*: deliberately duplicated) arranged for the other question. *Note:* with only a handful of event types, one partition per type can become a hot partition; real designs add a time bucket to the key.

**`system.compaction_history` / `nodetool cfstats ecommerce.order_events_by_user`** — `system.compaction_history` is a built-in table recording past compactions (the background merging of stored files). **`nodetool`** is Cassandra's admin command-line tool and `cfstats` (now called `tablestats`) prints table statistics: `memtable_switch_count` (how often the in-memory write buffer was flushed), `sstable_count` (number of on-disk files; high = slower reads), and tombstone information (**tombstones** are deletion markers). *Note:* run `nodetool` from the operating-system shell (e.g. `docker exec cassandra nodetool ...`), not inside `cqlsh`, and the exact field names vary by version (e.g. "Average tombstones per slice" in `tablestats`). Also, `#` comments are not valid inside `cqlsh`; use `--`.

</details>

```bash
# Start Cassandra (Docker):
docker run -d --name cassandra -p 9042:9042 cassandra:4.1

# Connect:
docker exec -it cassandra cqlsh

# Create keyspace:
CREATE KEYSPACE ecommerce
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
USE ecommerce;

# Design 1: Order events (access: all events for user, in time order)
CREATE TABLE order_events_by_user (
    user_id    UUID,
    event_time TIMESTAMP,
    order_id   UUID,
    event_type TEXT,
    metadata   MAP<TEXT, TEXT>,
    PRIMARY KEY (user_id, event_time)
) WITH CLUSTERING ORDER BY (event_time DESC)
  AND default_time_to_live = 7776000;  -- 90 days

# Insert sample data:
INSERT INTO order_events_by_user (user_id, event_time, order_id, event_type)
VALUES (uuid(), toTimestamp(now()), uuid(), 'ORDER_PLACED')
USING TTL 86400;

# Test access pattern: all events for user (fast)
SELECT * FROM order_events_by_user
WHERE user_id = <user_id>
LIMIT 20;

# Test what DOESN'T work:
SELECT * FROM order_events_by_user
WHERE event_type = 'ORDER_PLACED'
ALLOW FILTERING;
-- This works but is a full scan — never in production

# Correct: create a separate table for this access pattern
CREATE TABLE order_events_by_type (
    event_type TEXT,
    event_time TIMESTAMP,
    user_id    UUID,
    order_id   UUID,
    PRIMARY KEY (event_type, event_time)
) WITH CLUSTERING ORDER BY (event_time DESC)
  AND default_time_to_live = 7776000;

# Monitor tombstones:
SELECT * FROM system.compaction_history;
nodetool cfstats ecommerce.order_events_by_user
# Look for: memtable_switch_count, sstable_count, tombstone_scanned
```

### DynamoDB Single-Table Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Python / `import` / library** — *Python* is a popular programming language. A *library* is code written by others that you reuse; `import boto3` loads **boto3** (AWS's official Python library for talking to Amazon services). `from datetime import datetime` loads one item, `datetime`, from the standard date-and-time library (unused in this sample).

**Variable / `=`** — A name that holds a value: `dynamodb = ...` stores the result under the name `dynamodb`.

**`boto3.resource('dynamodb', region_name='us-east-1')`** — Creates a high-level connection to DynamoDB. `'us-east-1'` is an AWS *region* (a geographic cluster of data centres; this one is Northern Virginia, USA). `region_name=...` is a *named argument* to the function.

**`dynamodb.create_table(...)`** — Creates a table. Arguments are written `Name=value`, and values use `[ ]` for lists and `{ 'key': value }` for *dictionaries* (lookup tables mapping names to values).
- `KeySchema` — which attributes form the primary key: `{'AttributeName': 'PK', 'KeyType': 'HASH'}` = the **partition key** (hashed to choose the storage location); `'KeyType': 'RANGE'` = the **sort key**.
- `AttributeDefinitions` — declares the data type of each attribute used in a key: `'S'` = String (text).
- `GlobalSecondaryIndexes` — defines a **GSI**, an automatically maintained copy organised under another key (`GSI1PK` / `GSI1SK`, generic names used so different item types can reuse one index); `'Projection': {'ProjectionType': 'ALL'}` copies *all* attributes into it.
- `BillingMode='PAY_PER_REQUEST'` — on-demand billing: pay per read/write rather than reserving capacity.

**`table.put_item(Item={...})`** — Writes (creates or replaces) one item. The item is a dictionary of attributes. Key values follow a naming convention: `'CUSTOMER#c789'` and `'PROFILE'` (type prefix, `#`, id). `f'ORDER#2024-01-15#o123'` is an *f-string*: a text literal prefixed with `f` that can insert variables inside `{ }` (this one has none). `'total': '99.99'` stores the total as text; note the DynamoDB resource API rejects plain Python floats, so real code uses `Decimal` or strings. `GSI1PK: 'STATUS#pending'` and `GSI1SK: <timestamp>#o123` let the order appear in the GSI under "pending", sorted by time.

**`table.get_item(Key={...})`** — Fetches exactly one item by its full primary key (PK + SK): a direct lookup (*access pattern 1*).

**`table.query(KeyConditionExpression=Key('PK').eq('CUSTOMER#c789') & Key('SK').begins_with('ORDER#'))`** — Reads all items in one partition whose sort key starts with `ORDER#`. `Key('PK').eq(...)` means "PK equals ..."; `&` combines two conditions with *and*; `begins_with` matches a prefix. `from boto3.dynamodb.conditions import Key` imports the helper. This is a *range read* inside one partition: fast (*access pattern 2*).

**`table.query(IndexName='GSI1', KeyConditionExpression=Key('GSI1PK').eq('STATUS#pending'))`** — Queries the **GSI** instead of the base table, returning all pending orders without scanning everything (*access pattern 3*). *Note:* GSIs are eventually consistent, so a just-written order may take a moment to appear.

**`response`** — The variable that holds what DynamoDB returned (the items are under `response['Items']`).

</details>

```python
import boto3
from datetime import datetime

dynamodb = boto3.resource('dynamodb', region_name='us-east-1')

# Create table:
table = dynamodb.create_table(
    TableName='EcommerceTable',
    KeySchema=[
        {'AttributeName': 'PK', 'KeyType': 'HASH'},
        {'AttributeName': 'SK', 'KeyType': 'RANGE'}
    ],
    AttributeDefinitions=[
        {'AttributeName': 'PK', 'AttributeType': 'S'},
        {'AttributeName': 'SK', 'AttributeType': 'S'},
        {'AttributeName': 'GSI1PK', 'AttributeType': 'S'},  # for GSI
        {'AttributeName': 'GSI1SK', 'AttributeType': 'S'}
    ],
    GlobalSecondaryIndexes=[{
        'IndexName': 'GSI1',
        'KeySchema': [
            {'AttributeName': 'GSI1PK', 'KeyType': 'HASH'},
            {'AttributeName': 'GSI1SK', 'KeyType': 'RANGE'}
        ],
        'Projection': {'ProjectionType': 'ALL'}
    }],
    BillingMode='PAY_PER_REQUEST'
)

# Write a customer:
table.put_item(Item={
    'PK': 'CUSTOMER#c789',
    'SK': 'PROFILE',
    'name': 'Alice Smith',
    'email': 'alice@example.com',
    'tier': 'premium'
})

# Write an order (with GSI attributes for "get orders by status"):
table.put_item(Item={
    'PK': 'CUSTOMER#c789',
    'SK': f'ORDER#2024-01-15#o123',
    'orderId': 'o123',
    'status': 'pending',
    'total': '99.99',
    # GSI: allow querying all pending orders
    'GSI1PK': 'STATUS#pending',
    'GSI1SK': '2024-01-15T14:30:00Z#o123'
})

# Access pattern 1: Get customer profile
response = table.get_item(Key={'PK': 'CUSTOMER#c789', 'SK': 'PROFILE'})

# Access pattern 2: Get all orders for customer
from boto3.dynamodb.conditions import Key
response = table.query(
    KeyConditionExpression=Key('PK').eq('CUSTOMER#c789') & Key('SK').begins_with('ORDER#')
)

# Access pattern 3: Get all pending orders (via GSI)
response = table.query(
    IndexName='GSI1',
    KeyConditionExpression=Key('GSI1PK').eq('STATUS#pending')
)
```

---

## Failure Injection Lab

### Lab: Tombstone Accumulation and Recovery

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection / lab** — Deliberately causing a problem in a safe test setup to watch what happens and learn how to fix it. *Injection* = intentionally introducing the failure.

**Tombstone** — The "this is deleted" marker Cassandra writes instead of erasing data immediately (because its files are never edited in place). Reads must scan past the markers until compaction purges them.

**Compaction** — Background merging of Cassandra's stored files, discarding obsolete data.

**Bash `for` loop** — `for i in {1..10000}; do ... done` repeats the commands between `do` and `done` 10,000 times, with `i` counting 1, 2, 3 … `{1..10000}` is a *range* of numbers; `;` separates commands on one line.

**`cqlsh -e "..."`** — Runs one CQL statement non-interactively. `cqlsh` is Cassandra's command-line shell; `-e` means "execute this text and exit". Each run starts a new connection, so the loop is slow (roughly a second per iteration).

**The CQL statements** — `INSERT INTO ecommerce.order_events_by_user (user_id, event_time, event_type) VALUES (a0eebc99-..., toTimestamp(now()), 'view');` adds a row: `ecommerce.order_events_by_user` is *keyspace.table*; the long dashed value is a literal **UUID** (unique identifier); `toTimestamp(now())` is the current time; `'view'` is text. `DELETE FROM ... WHERE user_id = ...;` removes rows for that user. `SELECT * FROM ... WHERE user_id = ...;` reads them.

**`time cqlsh -e ...`** — `time` is a shell command that runs another command and prints how long it took (so you can compare slow and fast).

**`docker logs cassandra | grep "tombstone"`** — **Docker** runs programs in sealed *containers*. `docker logs cassandra` prints the log text of the container named `cassandra`. The `|` (*pipe*) feeds that output into `grep "tombstone"`, which shows only lines containing the word "tombstone" (Cassandra logs a warning when a read scans too many).

**`docker exec -it cassandra nodetool compact ecommerce order_events_by_user`** — Runs a command inside the container: `exec` = execute, `-it` = interactive terminal, `nodetool` = Cassandra's admin tool, `compact <keyspace> <table>` = force a *major compaction* of that table now.

**Accuracy notes** — (1) Cassandra only purges tombstones after `gc_grace_seconds` (default 10 days, a safety window so replicas that were down still learn of the delete), so forced compaction right away may *not* remove them unless you lower that setting for the lab. (2) `DELETE ... WHERE user_id = ...` on a whole partition writes a single *partition tombstone*, not 10,000 row tombstones, so the slowdown shown is far smaller than described; to see the real effect, delete rows individually. (3) Rows inserted in the same millisecond share a timestamp key and overwrite each other, so fewer than 10,000 distinct rows may exist. The lab teaches the idea; treat the exact numbers as approximate.

**Lesson: design to avoid deletes (use TTL)** — *TTL* (Time To Live) makes data expire automatically, and with the right compaction strategy it avoids pile-ups of tombstones.

</details>

```bash
# Cassandra: simulate tombstone accumulation
# Step 1: Create a table and insert 10,000 rows
for i in {1..10000}; do
  cqlsh -e "INSERT INTO ecommerce.order_events_by_user (user_id, event_time, event_type)
            VALUES (a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11, toTimestamp(now()), 'view');"
done

# Step 2: Delete all rows (creates tombstones):
cqlsh -e "DELETE FROM ecommerce.order_events_by_user
          WHERE user_id = a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11;"

# Step 3: Read and observe tombstone scanning (slow):
time cqlsh -e "SELECT * FROM ecommerce.order_events_by_user
               WHERE user_id = a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11;"
# Should be slow — reading through 10K tombstones

# Check tombstone count in logs:
docker logs cassandra | grep "tombstone"

# Step 4: Force compaction to clean tombstones:
docker exec -it cassandra nodetool compact ecommerce order_events_by_user

# Step 5: Re-read (now fast — tombstones compacted away):
time cqlsh -e "SELECT * FROM ecommerce.order_events_by_user
               WHERE user_id = a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11;"

# Lesson: design to avoid deletes in the first place (use TTL).
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Linearizability / `QUORUM`** — *Linearizability* is the strictest consistency: the system acts like a single copy where every operation happens at one instant in one global order. `QUORUM` is the Cassandra setting where a majority of replicas (2 of 3) must answer. Exercise 1 asks why majority answers still do not give a single global order: replicas order competing writes by *timestamps* from loosely synchronised clocks.

**Hot partition / bad partition keys** — A *partition* is one slice of data on one node. A *hot* one gets too much traffic. Bad keys have *low cardinality* (few distinct values), such as `country` or `event_type`, funnelling most traffic into a few partitions.

**Tombstone** — Cassandra's "this is deleted" marker; it slows reads until compaction removes it.

**MongoDB secondary index / foreign key** — A *foreign key* is a field in one table that refers to the primary key of another (an order's `customer_id`). Relational databases can create indexes and enforce such links automatically; MongoDB does not, so you must create an *index* (sorted lookup structure) yourself on any field you use to find related documents.

**Single-table design** — DynamoDB habit of keeping all entity types in one table with shaped keys (see "3. DynamoDB" above).

**IoT (Internet of Things) / sensor / temperature reading** — *IoT* = everyday devices connected to the internet. A *sensor* measures something (here temperature) and sends *readings*, each a number plus a time. "1 million readings per minute from 10,000 sensors" ≈ 16,700 writes per second (1,000,000 ÷ 60) and 100 readings per sensor per minute.

**TTL choice** — How long to keep data before it auto-expires; choose it from how long you actually need old readings.

**Task management system / assignments** — An app like Trello or Jira: *projects* contain *tasks*, *users* are assigned to tasks (an *assignment*).

**Compound index and `sort`** — The query `db.posts.find({authorId: x, status: "published"}).sort({createdAt: -1})` filters on two fields and sorts on a third. A **compound index** (one index over several fields, in a set order) such as `{authorId: 1, status: 1, createdAt: -1}` lets MongoDB find and sort in one pass instead of scanning 50 million documents and sorting them in memory. *Diagnose* = find the cause (use `explain()` and look for `COLLSCAN`).

**AZ (Availability Zone) / DC** — An AZ is a separate data-centre building within one cloud region with independent power and networking; `3 nodes per AZ` × 3 AZs = 9 nodes. *Offline* = unreachable.

**RF=3 / consistency levels** — *RF* (replication factor) 3 = three copies. Levels: `ONE` (1 replica must answer), `LOCAL_QUORUM` (majority in the local DC), `QUORUM` (majority overall), `ALL` (every replica).

**DynamoDB on-demand mode / provisioned / RCU** — *On-demand*: pay per request. *Provisioned*: reserve throughput. **RCU** (Read Capacity Unit) = one strongly consistent read per second up to 4 KB; **WCU** (Write Capacity Unit) = one write per second up to 1 KB. `$0.00013` is the price per RCU-hour.
- *Break-even* — the point where two options cost the same; beyond it the other is cheaper.
- *Estimate monthly cost* — multiply daily usage by 30 days and by the price per unit.

**Conceptual / Architecture / Quantitative** — The three question types: explain an idea, design something, calculate numbers.

</details>

**Conceptual:**
1. Explain why Cassandra does NOT provide linearizability even at `QUORUM` consistency level. What property is missing?
2. What is a hot partition in Cassandra? Give two examples of bad partition key choices that cause hot partitions.
3. Why are MongoDB secondary indexes not automatically created for foreign-like relationships? What must you do manually?
4. Explain DynamoDB's single-table design pattern. Why is it recommended over having one table per entity type?
5. What is a Cassandra tombstone? How does tombstone accumulation cause read performance degradation?

**Architecture:**
6. Design a Cassandra schema for an IoT sensor platform that receives 1 million temperature readings per minute from 10,000 sensors. Access patterns: (a) get last 100 readings for a specific sensor, (b) get all readings from sensor X in the last hour. Show partition key, clustering key, and TTL choice.
7. Design a DynamoDB single-table schema for a task management system (projects, tasks, users, assignments). List 5 access patterns and show how each is served.
8. A MongoDB application has a `posts` collection with 50 million documents. The query `db.posts.find({authorId: x, status: "published"}).sort({createdAt: -1})` is taking 30 seconds. Diagnose and fix.

**Quantitative:**
9. Cassandra cluster: RF=3, 9 nodes, 3 AZs (3 nodes per AZ). An item's replicas are in AZ1, AZ2, and AZ3. AZ2 goes completely offline. Which consistency levels can still serve writes? Which can serve reads? Show your work.
10. DynamoDB table in on-demand mode. Your application makes 500K reads/day (average 2KB each) and 100K writes/day (average 1KB each). Estimate the monthly cost. At what daily read volume does switching to provisioned capacity (at $0.00013/RCU-hour) become cheaper?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RF=3, replica, AZ** — *RF* (replication factor) = 3 copies of each row; each copy is a *replica*. An **AZ (Availability Zone)** is a separate data-centre building within a cloud region. Here one replica sits in each AZ, so losing a whole AZ loses exactly one replica.

**Offline** — Not reachable (powered off or disconnected).

**Consistency levels** — How many replicas must answer a request.
- **`ONE`** — any 1 replica.
- **`QUORUM`** — a majority of all replicas: `floor(RF/2) + 1`; for RF=3 that is 2.
- **`LOCAL_QUORUM`** — a majority of the replicas in the *local* data centre. Here the whole cluster is treated as one data centre, so it is 2 of 3 as well.
- **`ALL`** — every replica (3 of 3).

**`⌈3/2⌉`** — The *ceiling* brackets: round **up** to the next whole number. 3 ÷ 2 = 1.5, rounded up = 2. *Note:* the exact quorum formula is `floor(RF/2) + 1`; it equals the ceiling formula for RF=3 but they disagree for even numbers (RF=4 needs 3, not 2).

**`≥`, ✅, ❌** — `≥` means "greater than or equal to" (2 ≥ 2 is true). ✅ means succeeds, ❌ means fails.

**Reads and writes use the same math** — A request succeeds when enough replicas respond. With 2 of 3 replicas alive: `ONE`, `LOCAL_QUORUM`, `QUORUM` succeed; `ALL` fails.

**Design intent** — RF=3 spread across three AZs means the system tolerates losing any single AZ at QUORUM or below.

</details>

RF=3, replicas in AZ1, AZ2, AZ3. AZ2 offline → 2 of 3 replicas available (AZ1 and AZ3).

**Writes:**
- `ONE`: needs 1 replica → AZ1 or AZ3 available → ✅ succeeds
- `LOCAL_QUORUM` (for AZ1 or AZ3): local quorum = ⌈3/2⌉ = 2 replicas in DC. But with cross-AZ RF=3 (one per AZ), LOCAL_QUORUM within a DC-wide cluster = 2 of 3. AZ2 down = 2 available → ✅ succeeds (2 ≥ 2)
- `QUORUM`: needs ⌈3/2⌉ = 2 of 3 globally. AZ1 + AZ3 = 2 → ✅ succeeds
- `ALL`: needs all 3 replicas. AZ2 down → ❌ fails

**Reads** (same logic — quorum math is identical):
- `ONE`: ✅ succeeds (read from AZ1 or AZ3)
- `LOCAL_QUORUM`: ✅ succeeds
- `QUORUM`: ✅ succeeds (2 of 3 available)
- `ALL`: ❌ fails

**Summary:** At QUORUM and below, system survives one full AZ failure. This is the design intent of RF=3 with nodes spread across 3 AZs.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**On-demand vs provisioned capacity (DynamoDB)** — Two billing modes. *On-demand*: pay for each request. *Provisioned*: reserve throughput per second and pay per hour whether used or not.

**RCU / WCU** — **RCU** (Read Capacity Unit) = one strongly consistent read per second of up to 4 KB. **WCU** (Write Capacity Unit) = one write per second of up to 1 KB. In on-demand mode, the same sizes are used to count how many "units" each request consumes.

**KB / RCU arithmetic** — 500K reads × 2 KB = 1,000,000 KB; ÷ 4 KB per RCU = 250,000 RCUs/day (`K` = thousand, `M` = million). *Note:* real DynamoDB rounds *each request* up to the next 4 KB, so a 2 KB read still costs one full unit (500,000 per day, or half if eventually consistent); the chapter's aggregate calculation is a simplification, which does not change the conclusion that costs here are tiny.

**Monthly cost** — Daily units × 30 days, divided by a million, × the price per million: `7.5M RCUs × $0.25/million = $1.875`; writes `3M WCUs × $1.25/million = $3.75`; total ≈ $5.63/month. *Note:* DynamoDB prices change over time, so treat these as illustrative.

**Provisioned maths** — Per-second need: 250,000 ÷ 86,400 seconds/day ≈ 3 RCU; add headroom (provision 5). `5 RCU × 24 h × 30 days = 3,600 RCU-hours × $0.00013 ≈ $0.47`. Writes: 100,000 ÷ 86,400 ≈ 1.2 WCU, provision 2: `2 × 720 h × $0.00065 ≈ $0.94`. Total ≈ $1.41/month. `×` = multiply, `≈` = approximately equal, `h` = hours (a 30-day month has 720 of them).

**Headroom** — Spare capacity above the expected average, so normal fluctuations do not cause *throttling* (DynamoDB rejecting requests that exceed capacity).

**Break-even / auto-scaling** — The *break-even* point is where two options cost the same. *Auto-scaling* automatically raises and lowers provisioned capacity with traffic (with some delay). The text concludes provisioned (with auto-scaling) usually wins for steady traffic, whereas on-demand pays off when traffic is so spiky you would otherwise over-reserve.

</details>

Reads: 500K × average 2KB = 1M KB → 1M / 4KB per RCU = **250K RCUs/day**
Writes: 100K × average 1KB → 100K WCUs/day

On-demand monthly cost:
  Reads: 250K × 30 = 7.5M RCUs → 7.5 × $0.25 = **$1.875/month**
  Writes: 100K × 30 = 3M WCUs → 3 × $1.25 = **$3.75/month**
  Total on-demand: **~$5.63/month**

Provisioned capacity:
  Peak reads: 250K/86,400 = ~3 RCU/s → provision 5 RCU (with headroom)
  5 RCU × 24h × 30 days = 3,600 RCU-hours × $0.00013 = **$0.47/month**
  Writes: 100K/86,400 = ~1.2 WCU/s → provision 2 WCU
  2 WCU × 720h × $0.00065 = **$0.94/month**
  Total provisioned: **~$1.41/month** — already 4× cheaper even at this low volume!
  
Provisioned is almost always cheaper for predictable workloads. The break-even for on-demand vs provisioned is when traffic is so unpredictable that you'd over-provision significantly. For steady workloads, provisioned with auto-scaling wins.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Questions an employer might ask a candidate, used here as a self-test. "Beginner" is the easiest tier.

**SQL vs NoSQL database** — A *SQL (relational)* database stores data in tables of rows and columns linked together and queried with the SQL language, with strong guarantees (ACID transactions) and flexible queries across tables (JOINs). A *NoSQL* database uses other shapes (key-value, document, wide-column, graph), usually spreads over many machines more easily, and offers fewer built-in guarantees and less flexible queries.
- *Analogy:* a well-indexed central library (SQL) versus a personal shelf organised for exactly how you read (NoSQL).

**Partition key in Cassandra/DynamoDB** — The value the database hashes to decide which machine stores a record. It matters because a good key spreads traffic evenly and every fast query must include it.

**MongoDB document / SQL row** — A *row* is one line of a table with the same columns as every other row. A MongoDB *document* is a nested bundle of fields (it can contain lists and sub-objects) and two documents in a collection may have different fields. So an order and its items can be a single document instead of rows in two tables.

</details>

- What is the difference between a SQL database and a NoSQL database?
- What is a partition key in Cassandra/DynamoDB? Why does it matter?
- What is a MongoDB document? How is it different from a SQL row?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cassandra table for a user activity feed** — A *feed* is the list of recent things to show a user. A good design: partition key `user_id` (high cardinality, all of a user's items together on one node), clustering key a time column sorted newest-first (`DESC`), so "latest 20" is one partition read. **Partition key** = the column(s) hashed to pick the node; **clustering key** = the column(s) sorting rows inside it. *High cardinality* = very many distinct values.

**Tombstone** — The marker Cassandra writes when you delete data. Files are never edited in place, so a delete is recorded as a new "deleted" note, which hides the old data until **compaction** (background merging of files) removes it. Reads must scan through the markers, so many tombstones make reads slow.

**DynamoDB single-table design** — Storing all entity types in one table with prefixed keys (`CUSTOMER#c789`, `ORDER#o123`), so one query returns related items. It solves the **N+1** problem (many separate requests for related data) and avoids application-side joins.

**GSI vs Cassandra secondary index** — A DynamoDB **GSI (Global Secondary Index)** is a separate, automatically maintained table-like copy organised by its own partition key, so querying it hits one partition (but it is eventually consistent and costs extra write capacity). A Cassandra **secondary index** is stored locally on each node, so a query must be sent to *all* nodes, which works for small clusters but scales poorly.

</details>

- Design a Cassandra table for a user activity feed. What partition key and clustering key would you choose? Why?
- What is a tombstone in Cassandra? How does it affect read performance?
- Explain DynamoDB's single-table design. What problem does it solve?
- What is the DynamoDB GSI? How does it differ from a Cassandra secondary index?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff (level)** — A senior job level above "senior engineer": someone who leads technical work across teams.

**One overloaded node, five idle nodes** — In a six-node Cassandra cluster, almost all traffic hits one machine. The most likely cause is a *hot partition* from a *low-cardinality partition key* (few distinct values, so most data lands on a few nodes). Fix: add a bucket or hash component to the partition key so traffic spreads (e.g. `(category, shard_id)`).

**Real-time analytics platform / 100M users / 90-day retention** — *Analytics* = studying user behaviour from event data. `100M` = 100 million. *Retention* = how long data is kept; **TTL** (Time To Live) of 90 days makes rows expire automatically, ideally with **TWCS** (Time-Window Compaction Strategy: groups files by write time so whole old files can be dropped without leaving tombstones).

**"Complete schema (all tables)"** — In Cassandra you create one table per query shape, each partitioned for its access pattern (denormalized), so the answer lists several tables.

**LWT vs DynamoDB conditional writes / optimistic concurrency** — *Optimistic concurrency* means "assume nobody else changes this, and fail if they did": you write only if the data is still what you read (compare-and-set). **Cassandra LWT** (Lightweight Transactions: `IF` conditions) uses the **Paxos** agreement protocol, which takes several network round trips (about 10× slower than a normal write) and works within one partition. A **DynamoDB conditional write** (`ConditionExpression`) is built into normal writes (a single-item check, cheap and fast, with a consumed-capacity premium) and also works with transactions. Trade-off: DynamoDB's is simpler and cheaper but locked to AWS; LWT is portable but slow and contention-sensitive.

</details>

- A Cassandra cluster has one overloaded node and five idle nodes. What is the most likely root cause and how do you fix it?
- Design the complete schema (all tables) for a real-time analytics platform tracking user events for 100M users, with TTL-based retention of 90 days, using Cassandra.
- Compare Cassandra LWT and DynamoDB conditional writes for implementing optimistic concurrency. What are the trade-offs?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Migration / evaluation** — Moving a system from one database to another (here from PostgreSQL to Cassandra). *Evaluation* = deciding whether it is justified. `1B rows` = one billion rows; `10TB` = ten terabytes (about 10,000 gigabytes). Questions to ask: what are the access patterns, write rate, consistency needs, can the team operate it, was the real bottleneck just a missing index?

**Polyglot persistence** — Using different databases for different jobs within one system: here Cassandra, DynamoDB, MongoDB and Redis together. **Redis** is a very fast in-memory key-value store, often used for caches and live data like current locations.

**Ride-sharing app data layer** — *Driver location* = frequently changing and queried by place (needs a very fast store, e.g. Redis); *ride matching* = pairing riders and drivers; *pricing*; *receipts* = permanent records. *Global* = serving many regions. "Justify each choice" = explain why each database suits its part.

**p99 latency / 450 ms vs 8 ms** — *Latency* is how long a request takes; *p99* is the time that 99% of requests beat, so it describes the slow tail. A rise from 8 ms to 450 ms with unchanged traffic points to a *degradation inside the database*.

**Diagnosis order** — Check from broadest and cheapest to narrowest: recent changes, node health (CPU, disk, GC pauses), *compaction backlog* (too many SSTables to check per read), *tombstone counts*, *partition sizes* growing without bound, *consistency level* changes, hot spots, hardware or network issues. Most likely root causes: tombstone accumulation, unbounded partition growth, or compaction falling behind.

**SSTable / compaction / tombstone / partition** — An **SSTable** is one immutable sorted file on disk; **compaction** merges them; a **tombstone** is a deletion marker; a **partition** is the group of rows sharing a partition key.

</details>

- A team wants to migrate their PostgreSQL orders database (1B rows, 10TB) to Cassandra. Walk through the evaluation — what questions must you answer before deciding if the migration is justified?
- Design the data layer for a global ride-sharing app (driver location, ride matching, pricing, receipts) across Cassandra, DynamoDB, MongoDB, and Redis. Justify each choice.
- Your Cassandra cluster's read latency has p99 = 450ms (up from 8ms six months ago). Traffic is the same. Walk through your diagnosis: what do you check, in what order, and what is the most likely root cause at each step?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the whole chapter. Each term below is defined from scratch for readers meeting it here.

**Purpose-built data structure** — A data structure designed for a particular task. *Data structure* = a way of arranging information so certain operations are fast.

**Horizontal scale** — Handling more load by adding more machines rather than a bigger machine.

**Reduced query flexibility / weaker consistency / no cross-entity ACID** — The three things NoSQL gives up: fewer kinds of questions you can ask; copies may briefly disagree; no all-or-nothing guarantee across different records (**ACID** = Atomicity, Consistency, Isolation, Durability, the classic database guarantees).

**Wide-column (Cassandra)** — Rows grouped under a *partition key*, sorted by a *clustering key*. **LSM-Tree** = write-friendly storage: writes are buffered in memory and flushed as sorted, never-edited files that are merged later. **Eventual consistency** = copies converge after a short delay. **High-cardinality partition key** = a key with many distinct values, spreading data evenly. **TTL** = automatic expiry (instead of `DELETE`, which leaves **tombstones**). **TWCS** = a compaction strategy that groups files by time window, ideal for time-series. *Time-series* = events in time order.

**Document (MongoDB)** — Self-contained nested documents with a rich **aggregation pipeline** (a chain of processing stages: filter, group, sort), **B-Tree indexes** (branching sorted structures for fast lookup) and ACID transactions (with overhead). *Embed bounded relations* = nest small, limited lists inside the document; *reference unbounded ones* = keep big lists in another collection and link by id; *index every filter field* = so queries don't scan everything.

**Key-value/Document (DynamoDB)** — Amazon's fully managed NoSQL; *single-digit millisecond latency* = 1-9 thousandths of a second per request. *Single-table* design, *composite PK+SK* (partition key plus sort key), **GSI** (Global Secondary Index, a copy of data under a different key) for other queries, and **never Scan** (a Scan reads every item).

**Access-pattern-first methodology** — List every query first, design tables to serve them, deliberately duplicate (*denormalize*) data, verify each query is a *PK lookup* (fetch by exact key) or a *bounded range* (limited sorted slice inside one partition). Monitor partition sizes, tombstones and document sizes.

</details>

NoSQL databases are purpose-built data structures optimized for specific access patterns at horizontal scale, in exchange for reduced query flexibility, weaker consistency, and no cross-entity ACID:

- **Wide-column (Cassandra):** Write-optimized LSM-Tree, eventual consistency by default, query by partition key only, unlimited horizontal scale. Best for time-series, activity feeds, write-heavy workloads. Design: access-pattern-first, high-cardinality partition key, TTL instead of DELETE, TWCS for time-series compaction.

- **Document (MongoDB):** Flexible document model, rich aggregation pipeline, B-Tree indexes, ACID transactions (with overhead). Best for document-centric data, flexible schemas, moderate write rates. Design: embed bounded relations, reference unbounded ones, index every filter field.

- **Key-value/Document (DynamoDB):** Fully managed, unlimited scale, single-digit millisecond latency. Best for AWS-native systems, unpredictable scale. Design: single-table, composite PK+SK, GSIs for alternate access patterns, never Scan.

- **The universal NoSQL methodology:** List all access patterns first. Design the schema to serve them. Denormalize deliberately. Verify every access is a PK lookup or bounded range. Monitor partition sizes, tombstones, document sizes.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅ checklist** — A list of skills you should now have; ✅ is a tick mark. Each item is explained here for readers meeting its terms for the first time.

**QUORUM is not linearizable; LWT is** — **Quorum** = a majority of replicas (2 of 3). **Linearizability** = behaving like a single copy where all operations occur in one global order. Cassandra's normal quorum reads/writes order competing writes by timestamps from imperfectly synchronised clocks, so they do not guarantee this. **LWT** (Lightweight Transactions, `IF` conditions) uses the Paxos agreement protocol to give it for one partition, but needs several network round trips (about 10× the cost).

**Partition key, clustering key, TTL for a time-series schema** — The partition key picks the node, the clustering key sorts rows inside the partition, and the TTL (Time To Live) makes rows expire automatically. *Time-series* data = events in time order.

**Tombstone accumulation and TTL + TWCS** — A **tombstone** is a "deleted" marker; many of them slow reads. Using TTL (expiry) with **TWCS** (Time-Window Compaction Strategy: files grouped by time window and dropped whole) prevents the pile-up.

**MongoDB embed vs reference** — *Embed* = nest related data inside a document (good when small and bounded); *reference* = store it separately and link by id (good when large, shared or unbounded).

**DynamoDB single-table design** — All entity types in one table, with keys shaped so related items share a partition key.

**Evaluate NoSQL vs SQL by access patterns and scale** — Decide by looking at your *access patterns* (the queries you must run) and your *scale* (volume of data and traffic), not by fashion.

</details>

- ✅ Why Cassandra's QUORUM is not linearizable — LWT is, but at 10× the cost
- ✅ How to choose partition key, clustering key, and TTL for a Cassandra time-series schema
- ✅ The tombstone accumulation failure mode and how TTL + TWCS prevents it
- ✅ MongoDB's embed vs reference decision with the specific rules for each case
- ✅ DynamoDB single-table design — why all entity types share one table
- ✅ How to evaluate whether to use NoSQL vs SQL based on access patterns and scale

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Caching** — Keeping a copy of frequently needed data in a faster place so you do not have to fetch it from the slow original every time.
- *Analogy:* keeping your most-used spices on the counter instead of fetching them from the cellar.

**Persistent storage / relational and NoSQL databases** — *Persistent* means data survives a restart (kept on disk). A *relational* database uses linked tables and SQL; *NoSQL* databases use other shapes (documents, wide-columns, key-value).

**Redis** — A very fast database that keeps data in memory (RAM), often used as a cache.

**Memcached** — A simple, older in-memory cache that stores key-value pairs; fewer features than Redis.

**Latency vs throughput amplification** — *Latency* = how long one request takes. *Throughput* = how many requests per second the system handles. A cache serves most reads instantly from memory, so the database behind it sees only a fraction of the traffic: this multiplication of what the system can handle is *throughput amplification*.

**In-memory data structure store / persistence options** — *In-memory* = the data lives in RAM (very fast, lost on power loss unless saved). Redis offers *data structures* (lists, sets, sorted sets) not just plain values, and optional *persistence* (periodic snapshots or a change log written to disk) so the cache can survive restarts.

**Cache design patterns** — **Cache-aside**: the application checks the cache first, and on a miss reads the database and fills the cache. **Write-through**: every write goes to the cache and the database together. **Write-behind**: writes go to the cache first and are saved to the database later, in the background (fast but risks data loss).

**Failure modes** — **Cache stampede** (thundering herd): a popular entry expires and thousands of requests hit the database at once. **Cache poisoning**: wrong or malicious data gets stored in the cache and is served to everyone. **Cache inconsistency**: the cache and database disagree about the current value.

**"Just add Redis"** — An engineering joke: the reflex to put a cache in front of everything without analysing whether it is needed. The next chapter turns that reflex into a reasoned decision.

</details>

**Chapter 14 — Caching: Redis, Memcached, and Cache Design Patterns.** You now know how to store data persistently in relational and NoSQL databases. Chapter 14 covers the layer in front of them: caching. Why caches exist (latency, throughput amplification), how Redis works (in-memory data structure store with persistence options), the cache design patterns (cache-aside, write-through, write-behind), and the failure modes: cache stampede, cache poisoning, cache inconsistency. The chapter where "just add Redis" becomes a principled engineering decision.
