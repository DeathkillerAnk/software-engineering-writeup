# Chapter 21 — Search Systems: Elasticsearch and Full-Text Search at Scale

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 21. Its topic is *search systems*: software whose whole job is to help people find things quickly in a huge pile of text.

**Advanced** — A difficulty label. It means the chapter goes deep into inner workings that many working programmers have never looked at. Don't worry: the boxes in this chapter explain every term from scratch.

</details>

Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Data** — Information stored in a form a computer can keep and process: names, prices, sentences, dates, numbers.

**Program / software** — A list of instructions that tells a computer what to do. Websites, phone apps and the tools discussed in this chapter are all software.
- *Analogy:* a recipe that a very fast, very literal cook follows.

**User** — A person using a piece of software, such as a shopper on a website.

**Database** — Software that stores data in an organised way and lets other programs ask it questions and change the data safely.
- *Analogy:* a giant, well-organised filing cabinet with a clerk who fetches whatever you ask for.

**Relational database** — The most common kind of database. It keeps data in **tables** (like spreadsheets). Each **row** is one item (one product, one customer) and each **column** is one fact about it (name, price). Tables can be linked to each other. Examples: PostgreSQL, MySQL.
- *Example:* a `products` table with columns `id`, `name`, `price`, and one row per product.

**SQL (Structured Query Language)** — The standard language used to talk to relational databases, for example "give me all products cheaper than $50".

**Query** — A question you send to a database or search engine ("find all red shoes"). Answering a query is called *running* or *executing* it.

**Search (as a product feature)** — The box on a website where users type words and expect relevant results to appear. Search is not just a convenience: if users can't find a product, they can't buy it.

**Conversion / convert** — A business word: a visitor "converts" when they do the thing the site wants, usually buying something or signing up. Better search means more visitors convert.

**Full-text search** — Searching *inside the words* of long pieces of text (descriptions, articles), not just looking up an exact value such as an ID. It must understand that "run", "running" and "ran" are related, and ignore filler words like "the".
- *Analogy:* a librarian who finds every book that *mentions* a topic, not just books whose title is exactly that topic.

**Fuzzy matching** — Finding results even when the user makes a typo or spells something slightly differently ("runing shoes" still finds "running shoes").

**Relevance ranking** — Sorting results so the *best match* is first, not just any match. The engine gives each result a number (a *score*) and sorts by it.

**Faceted filtering** — The filter panel on shopping sites: "Brand: Nike (120) / Adidas (95)", "Price: $50–$100", "Size: 10". Each option narrows the results and shows how many items it would leave.

**Millisecond (ms) and "sub-100ms"** — A millisecond is one thousandth of a second. "Sub-100ms" means "under 100 milliseconds" (under a tenth of a second), which feels instant to a human.

**Document** — In search software, one searchable item: one product, one web page, one article. It is usually stored as a bundle of named fields (title, description, price).

**Billions of documents** — The scale this chapter talks about: a billion is 1,000 million. Searching that many items in a blink requires clever data structures, not brute force.

**Elasticsearch** — A very popular free search engine program. You give it documents; it stores them in a way that makes searching extremely fast, ranks results, counts facets, and can spread itself over many computers. Companies like Wikipedia and many online shops use it.

**Apache Lucene** — A library (a ready-made block of code that other programs reuse) that does the hard core work of search. "Apache" is the non-profit software foundation that publishes it. Elasticsearch is built on top of Lucene and adds networking, spreading across many machines, and a friendly interface.
- *Analogy:* Lucene is the engine; Elasticsearch is the whole car.

**Inverted index** — The key trick of search: instead of storing "document → its words", store "word → list of documents containing it". Looking up a word then instantly gives all matching documents. (Fully explained in the Mental Model section.)

**Segment** — A small, sealed, read-only chunk of an index (Lucene writes its data as a series of segments). (Fully explained in "Visual Explanation".)

**BM25 (Best Match 25)** — The formula (a fixed calculation) Elasticsearch uses to give each document a relevance score for a query. (Explained in Core Concepts.)

**Split-brain** — A disaster where a group of cooperating computers breaks into two groups, and each wrongly believes it is "in charge". Both accept changes, and the data ends up contradictory.

**Mapping explosion** — When a search index accidentally ends up tracking a huge number of different field names, using so much memory that the cluster crashes.

**Hot shard** — A shard is one slice of an index stored on one computer. A *hot* shard gets far more traffic than the others, so its computer is overloaded while the others sit idle.

**PostgreSQL full-text search (FTS)** — Search features built into the PostgreSQL database. Good for modest needs, so you don't need a separate search system.

**pgvector** — An add-on for PostgreSQL that stores *vectors* (long lists of numbers describing meaning) so you can search by similarity of meaning instead of exact words.

**Meilisearch / Typesense** — Two lighter-weight, easier-to-run search engines that compete with Elasticsearch for small and medium sites.

**Principal Engineer** — A very senior engineer who is responsible for big technical decisions across many teams, not just writing code.

**"Must Know"** — This curriculum's label meaning: every engineer at this level is expected to know this topic.

</details>

**Must Know** — Search is often the highest-value feature in a product: the bar a user types into determines whether they find what they need and convert. Full-text search has unique characteristics that make traditional relational databases inadequate: fuzzy matching, relevance ranking, faceted filtering, and sub-100ms queries across billions of documents. Elasticsearch (built on Apache Lucene) is the dominant solution. A Principal Engineer must understand not just how to query Elasticsearch, but how it stores data (inverted indexes, segments), how queries are scored (BM25), where it breaks (split-brain, mapping explosion, hot shards), and when to use it versus alternative approaches (PostgreSQL full-text search, pgvector, Meilisearch, Typesense). Getting search wrong means your users can't find products, articles, or people — and they leave.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. The list below points to earlier chapters. This box gives you a short version of each so you aren't stuck.

**Storage engine** — The part of a database that decides how data is physically written to and read from disk. *(Chapter 7)*

**B-Tree** — A storage structure shaped like an upside-down tree, with sorted keys, that lets a database find a row in just a few steps. Most traditional databases use it.
- *Analogy:* a dictionary with thumb tabs: tab for "M" -> sub-tab for "Mo" -> the page.

**LSM (Log-Structured Merge) tree** — A different storage approach: new data is first collected in memory, then written out as sealed (never edited again) files, and background work periodically merges small files into bigger ones. It makes writing very fast.
- *Note:* The chapter says Lucene "uses a variant of LSM". More precisely, Lucene's write-once segment files plus background merging are *similar in spirit* to an LSM tree, but Lucene isn't literally one. Treat it as a helpful comparison.

**NoSQL database** — A database that does not use the classic table-and-SQL model. Examples store flexible "documents" or simple key-value pairs. *(Chapter 13)*

**Document model** — Storing each item as a self-contained bundle of fields (like a JSON object) instead of splitting it across many linked tables.

**Horizontal scaling** — Handling more load by adding *more computers* instead of buying one bigger computer.
- *Analogy:* opening more checkout lanes instead of hiring one faster cashier.

**CQRS (Command Query Responsibility Segregation)** — A design where *writes* (changing data) and *reads* (looking data up) go to two different systems, each tuned for its job. *(Chapter 18)*

**Read model** — The copy of data used only for reading/searching in a CQRS design. Elasticsearch plays this role: the "real" data lives elsewhere, and Elasticsearch holds a searchable copy.

**Event sourcing** — Saving every change as an event ("price changed to $20") rather than only the latest state.

**Kubernetes (K8s)** — A system that runs and supervises programs packaged in containers across many computers, restarting them if they crash. *(Chapter 16)*

**StatefulSet** — A Kubernetes feature for programs that must keep their data and identity across restarts (like databases or Elasticsearch nodes), unlike disposable stateless programs. "The StatefulSet story" means the special care needed to run a data store on Kubernetes.

</details>

Chapter 7 — Storage Engines (B-Tree vs LSM — Lucene uses a variant of LSM)
Chapter 13 — NoSQL Databases (document model, horizontal scaling)
Chapter 18 — CQRS and Event Sourcing (Elasticsearch as a CQRS read model)
Chapter 16 — Kubernetes (running Elasticsearch on K8s — the StatefulSet story)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you should be able to do after reading. Treat it as a checklist.

**Index (noun and verb)** — As a noun: the special data structure a search engine builds so lookups are fast (and, in Elasticsearch, also the name of a named collection of documents, like a "table"). As a verb: "to index a document" means to add it to the search engine and build the lookup structures for it.
- *Analogy:* the index at the back of a textbook.

**Sub-millisecond** — Faster than one thousandth of a second.

**Inverted index** — A lookup table from *word → documents that contain it*. *(explained fully in "Mental Model" below)*

**Buffer** — A small waiting area in memory where data is collected briefly before being processed in a batch.
- *Analogy:* a mail tray: letters pile up and get taken to the post office together.

**Lucene segment, merge** — A *segment* is a sealed, read-only file group holding a batch of documents. A *merge* combines several small segments into one bigger one in the background. *(explained fully in "Visual Explanation" below)*

**Near-real-time (NRT)** — "Almost instant, but not quite." New documents become searchable about a second after being added, not at the very same moment.

**TF (term frequency)** — How many times a word appears in one document.

**IDF (inverse document frequency)** — A measure of how *rare* a word is across all documents. Rare words are more informative ("Kubernetes") than common ones ("the").

**Field length normalization** — Adjusting scores so a long document isn't unfairly favoured just because it has more words. (All three of TF, IDF, normalization are explained in "BM25" in Core Concepts.)

**Mapping** — The description of what fields an index has and what type each field is (text, number, date). Like a schema in a database.

**Analyzer** — The pipeline that turns raw text into searchable words (it splits the text, lowercases it, trims word endings, etc.).

**Sharding** — Splitting one big index into smaller pieces (*shards*) that can live on different computers.

**Alias** — A nickname for an index. Programs use the nickname, so you can quietly switch which real index it points to.

**Query types named here** — `match` (search for words in text), `bool` (combine several conditions with AND / OR / NOT logic), `filter` (a condition that just includes or excludes documents without affecting ranking), `nested` (a query inside an object that sits inside a document), **aggregations** (calculations over results, like "count by brand").

**Quorum** — A majority vote. With 3 voters, 2 is a quorum. Used so a cluster can decide things safely.

**Master election** — Choosing which computer in a cluster acts as the coordinator ("master") that keeps the cluster's records.

**Split-brain** — Two parts of a cluster both thinking they are in charge. *(introduced in "Importance" above)*

**Heap pressure** — The program is running short of the memory area (the *heap*) it uses for its working data, so it slows down or crashes.

**Unassigned shard** — A slice of data that the cluster has not been able to place on any computer, so it is unavailable.

**Mapping explosion, hot shard** — See "Importance" above: too many fields tracked, and one overloaded slice.

**PostgreSQL FTS / pgvector / specialized search engines** — Alternatives to Elasticsearch, compared in Trade-offs. See "Importance" above.

</details>

By the end of this chapter you will be able to:

1. Explain the inverted index: how Elasticsearch stores and queries text in sub-millisecond time across billions of documents.
2. Describe the Lucene segment model: how documents are written (buffer → segment), merged, and made searchable (near-real-time).
3. Explain BM25 relevance scoring: how TF, IDF, and field length normalization combine to rank documents.
4. Design an Elasticsearch index: mappings, analyzers, sharding strategy, and alias management.
5. Write production-quality Elasticsearch queries: match, bool, filter, nested, aggregations.
6. Explain the split-brain problem in Elasticsearch and how it is prevented (quorum, master election).
7. Diagnose common Elasticsearch failure modes: mapping explosion, hot shards, heap pressure, and unassigned shards.
8. Choose between Elasticsearch, PostgreSQL FTS, pgvector, and specialized search engines for a given use case.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**E-commerce platform** — A website or app for buying and selling goods online (Amazon is the famous example).

**Join (SQL join)** — Combining rows from two or more database tables into one result, for example matching products with their sizes and colours. Joins are powerful but get slow on huge tables.

**`LIKE` clause** — An SQL condition for pattern matching, e.g. `name LIKE '%running%'` ("name contains the letters running"). To answer it the database usually must look at *every row*, which is slow for 50 million products.

**Token / tokenize** — A *token* is one word (or word-piece) cut out of a sentence. *Tokenizing* is cutting the sentence into tokens.
- *Example:* "red running shoes" -> `["red", "running", "shoes"]`. The square brackets and quotes are a way of writing a list of words.

**Inverted index lookup** — Finding the list of documents for a word by jumping straight to that word's entry, instead of reading documents.

**Score and rank** — Give each matching document a number for how good a match it is (score), then sort by that number (rank). BM25 is the scoring formula.

**Filter / "bit filter"** — A condition that simply says "keep" or "drop" for each document (only in-stock items, only size 10). It is stored as a string of bits (0 = excluded, 1 = included), one bit per document, which is very compact and fast to combine. *A bit is a single 0/1 value.* The text says it is applied "not as a scan": the engine combines these bit strings instead of reading each document.

**Scan** — Reading through everything, item by item, to find matches. Slow for big data.

**ms notation and "<"** — `0.5ms` is half a millisecond; `< 20ms` means "less than 20 milliseconds".

**API (Application Programming Interface)** — The set of commands a program offers so other programs can use it. "Knowing how to call the API" is the shallow skill; understanding the internals is the deep one.

**From first principles** — Learning something by understanding the basic building blocks, not by memorising recipes.

**3 AM** — Engineers who run software are "on call" and get woken up at night when it breaks. The sentence means: deep understanding lets you fix problems under pressure.

**Configure vs design** — Configuring means choosing settings of an existing tool; designing means deciding how the whole system should be built.

</details>

An e-commerce platform has 50 million products. A user types "red running shoes size 10." Without search, this is a multi-join SQL query with LIKE clauses — seconds of execution time. With Elasticsearch:
- Tokenize: ["red", "running", "shoes", "size", "10"]
- Inverted index lookup: 0.5ms to find all documents containing each token
- Score and rank: BM25 produces a relevance-ordered list in < 20ms
- Filter: only products in stock, only size 10 — applied as a bit filter (not a scan)
- Result: top 20 products in 25ms total

The inverted index is what makes this possible. Understanding it from first principles — not just how to call the API — is what separates an engineer who configures search from one who can design it, tune it, and fix it when it breaks at 3 AM.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that lets you predict how something behaves, even if it is simplified.

**Table, row, column** — A database table is a grid. Each row is one item; each column is one fact. *(explained fully in "Importance" above)*

**Row ID** — A unique number or name identifying a row, e.g. product #4812.

**Row → columns lookup** — A normal database is built so that if you know the ID, it can give you the values. That is good for "show me product #4812" but terrible for "which products mention the word running?".

**Term** — A single word as stored in a search index (after cleaning it up).

**Term -> document list** — The inverted index. For every word it stores the list of documents containing it. "Inverted" simply means flipped around compared with the natural "document -> words".
- *Analogy:* the index at the back of a book. You look up "photosynthesis" and it says "pages 12, 87, 143". You don't read all pages.
- *Example:* documents: 1 = "red shoes", 2 = "blue shoes". Inverted index: red -> [1], blue -> [2], shoes -> [1, 2].

**Scanning every document** — The slow approach: opening each document to look for the word. If you have 50 million documents, that's 50 million openings per search.

**Distributed** — Spread over several computers that work together.

**Replicated** — Keeping extra copies of data on other computers so that if one computer dies the data survives.

**Schema-flexible** — You don't have to declare all fields up front; the system can accept documents with different fields. (This flexibility has a danger described later: mapping explosion.)

**Document store** — A system that stores whole documents (bundles of fields) rather than rows in tables.

**Relevance ranking** — Ordering results by how well they match. *(explained in "Importance" above)*

</details>

> **An inverted index is the opposite of a database table. A database stores: row → columns (given a row ID, find the values). An inverted index stores: term → document list (given a word, find all documents containing it). This inversion is what makes text search fast: instead of scanning every document for the word "running," you look up "running" in the index and instantly get the list of matching documents — just like looking up a word in a book's index instead of reading every page. Elasticsearch wraps this inverted index in a distributed, replicated, schema-flexible document store with relevance ranking.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — A gut-level, picture-based understanding before the formal details.

**Linear scan** — Checking items one after another from the start to the end. If you double the number of items, the time doubles. "Linear" means "grows in a straight line with the amount of data".

**`O(N × pageCount)` (Big-O notation)** — A shorthand for how the work grows with the input size. `N` here is the number of books and `pageCount` the pages per book. `O(N × pageCount)` means "the work is proportional to N times the pages in each book". Ten times more books means ten times more work. Big-O ignores exact seconds and only describes growth.
- *Example:* 10 million books × 300 pages = 3 billion page-reads for a single search.

**`LIKE` query** — The slow database approach described earlier. *(explained in "Why This Matters" above)*

**Index time vs query time** — *Index time* is when documents are added and the lookup structure is built (done once, ahead of time). *Query time* is when a user searches (must be instant). Search engines do the heavy work at index time so that query time is cheap.
- *Analogy:* a librarian spends months building the card catalog so each visitor's question takes seconds.

**Card catalog** — The old cabinet of index cards in libraries listing every book by subject or author. It stands in for the inverted index.

**Intersection** — The documents that appear in *both* lists. For "distributed systems" AND "consensus", you take the overlap of the two lists.
- *Example:* [123, 456, 789] and [456, 901, 234] have the intersection [456].

**`book_123`** — Just a made-up ID for a book.

**Offline** — Done ahead of time, not while a user is waiting. (It does not mean "no internet" here.)

**"Regardless of how many books exist"** — Looking up an entry in the catalog takes about the same time whether there are 10 thousand or 10 million books, because you jump directly to the entry.

</details>

Think of a library with 10 million books. You want every book that mentions "distributed systems" AND "consensus."

**Without a search engine (LIKE query):** Open every book, scan every page, find the word. Linear scan: O(N × pageCount). At 10M books: impossibly slow.

**With a search engine (inverted index):** 
- The card catalog (inverted index) has an entry for every word that appears in any book.
- "distributed systems" → [book_123, book_456, book_789, ...]
- "consensus" → [book_456, book_901, book_234, ...]
- Intersection: [book_456] (books containing both)
- Done in milliseconds — regardless of how many books exist.

The card catalog is built offline (at index time). Queries are instant because all the hard work was done upfront.

---

## Visual Explanation

### The Inverted Index — How It's Built

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Document** — One searchable item (here, a short product description such as "red running shoes for trail running"). *(explained in "Importance" above)*

**Index time / query time** — Index time = when documents are added and the lookup structure is built. Query time = when someone searches. *(explained fully in "Intuition" above)*

**Tokenization** — Cutting a piece of text into separate words (tokens). The simplest tokenizer splits on spaces and punctuation.
- *Example:* "red running shoes" -> `"red"`, `"running"`, `"shoes"`.

**Term** — A token *after* it has been cleaned up; it is the unit that gets stored in the index.

**Normalization** — Cleaning tokens so that different spellings of the "same" word match: making everything lowercase, dropping filler words, and trimming word endings. Without it, "Shoes" and "shoe" would be treated as unrelated words.

**Lowercasing** — Turning "Red" into "red" so capital letters don't matter.

**Stop word** — A very common filler word ("for", "the", "and") that carries almost no meaning for search, so it is often dropped. This also keeps the index smaller.

**Stemming** — Chopping words down to a common root so that related forms match. "running" -> "run", "shoes" -> "shoe". A stem is not always a real word. Stemming is done by simple rules, so it is fast and sometimes slightly wrong.
- *Example:* a search for "runs" finds a document that says "running", because both become "run".

**`→` arrow** — In the diagram it means "becomes" (`"running" → "run"`) or "maps to".

**`(×2)`** — Means "appears 2 times" (`"run"(×2)`).

**Term frequency (tf)** — How many times a term occurs in one specific document. In Doc 1, `run` appears twice, so `tf=2`.

**Position (pos)** — Where in the document a term sits, counted from 0 (the first word is position 0). Storing positions lets the engine check that words appear next to each other, for exact phrase searches. `pos=[1,4]` means "second word and fifth word".

**Postings list** — For one term, the list of documents that contain it, plus extra details about each (tf and positions). "Posting" is just the old librarian word for "an entry".
- *Example:* `"run" → [(doc1, tf=2, pos=[1,4]), (doc2, tf=1, pos=[1])]` reads: "run is in document 1 (twice, at positions 1 and 4) and document 2 (once, at position 1)".

**Tuple notation `(doc1, tf=1, pos=[0])`** — Parentheses group several values that belong together into one record: here (which document, how many times, where).

**Inverted index** — The whole table of terms, each with its postings list. The box-drawing lines (`┌ ─ │ ┤`) in the diagram just draw this table. *(explained fully in "Mental Model" above)*

**Doc ID** — A unique identifier for a document ("doc1").

**Query: tokenize + normalize + lookup** — The user's query goes through the *same* cleaning steps, so "red running shoes" becomes `red, run, shoe`; each one is then looked up directly in the table.

**Merge for "should" / OR** — Combining the lists of documents with *OR* logic: a document qualifies if it has at least one of the words. Counting how many query words each document has gives a first idea of relevance (doc1 has all 3).
- *Note:* "should" is Elasticsearch's name for an optional condition; with OR logic you get every document matching at least one term.

**BM25 score** — A number saying how good a match a document is. Doc 1 wins because it matches all three terms and "run" appears twice. *(formula explained in Core Concepts, "BM25")* *Note:* the scores 3.4 / 1.8 / 1.6 are illustrative numbers, not an exact calculation.

</details>

```
Documents (at index time):
  Doc 1: "red running shoes for trail running"
  Doc 2: "blue running shoes waterproof"
  Doc 3: "red basketball shoes"

Step 1: Tokenization (break into terms):
  Doc 1: ["red", "running", "shoes", "for", "trail", "running"]
  Doc 2: ["blue", "running", "shoes", "waterproof"]
  Doc 3: ["red", "basketball", "shoes"]

Step 2: Normalization (lowercase, remove stop words, stemming):
  "for" → removed (stop word)
  "running" → "run" (stemmed)
  "shoes" → "shoe" (stemmed)
  
  Doc 1: ["red", "run", "shoe", "trail", "run"]   → ["red", "run"(×2), "shoe", "trail"]
  Doc 2: ["blue", "run", "shoe", "waterproof"]
  Doc 3: ["red", "basketball", "shoe"]

Step 3: Inverted Index construction:
  ┌──────────────┬─────────────────────────────────────────────┐
  │ Term         │ Postings List (doc_id, term_frequency, pos) │
  ├──────────────┼─────────────────────────────────────────────┤
  │ "red"        │ [(doc1, tf=1, pos=[0]), (doc3, tf=1, pos=[0])]│
  │ "run"        │ [(doc1, tf=2, pos=[1,4]), (doc2, tf=1, pos=[1])]│
  │ "shoe"       │ [(doc1, tf=1, pos=[2]), (doc2, tf=1, pos=[2]), (doc3, tf=1, pos=[2])]│
  │ "trail"      │ [(doc1, tf=1, pos=[3])]                    │
  │ "blue"       │ [(doc2, tf=1, pos=[0])]                    │
  │ "waterproof" │ [(doc2, tf=1, pos=[3])]                    │
  │ "basketball" │ [(doc3, tf=1, pos=[1])]                    │
  └──────────────┴─────────────────────────────────────────────┘

Query: "red running shoes"
  Tokenize + normalize: ["red", "run", "shoe"]
  Lookup each term:
    "red"  → [doc1, doc3]
    "run"  → [doc1, doc2]
    "shoe" → [doc1, doc2, doc3]
  
  Merge (for "should" / OR): [doc1(3 matches), doc2(2 matches), doc3(2 matches)]
  BM25 score: doc1 ranks highest (all 3 terms match, "run" appears twice)
  
  Result: [doc1 (score: 3.4), doc2 (score: 1.8), doc3 (score: 1.6)]
```

### Lucene Segment Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Memory (RAM) vs disk** — *RAM* is the computer's fast, short-term workspace; it is wiped when power is lost. *Disk* (hard drive or SSD) is slower but keeps data permanently. Search engines juggle between both.

**Write path** — The journey a new piece of data takes from the moment it is sent in until it is safely stored. "Buffered" means it first waits in memory.

**Write buffer (IndexWriter)** — A temporary holding area in memory where new documents pile up. `IndexWriter` is the name of the Lucene component that manages it.
- *Analogy:* a chef collects orders on a pad and cooks them in a batch.

**Refresh** — Elasticsearch periodically (default every second) takes whatever is in the write buffer and turns it into a new segment that can be searched. Until a refresh happens, new documents are not yet searchable.

**Segment** — A self-contained mini-index holding a batch of documents. Searches look through all segments and combine the results.

**Immutable** — "Cannot be changed once created." Segments are write-once. The advantage: many readers can search them at the same time without any locking, and the operating system can cache them easily.
- *Analogy:* a printed page: to correct it you print a new page, you don't erase the old one.

**Soft delete / "mark as deleted"** — Because segments can't be edited, deleting a document just sets a flag ("ignore this one"). The data is still physically there until a merge cleans it up. An **update** is done as: flag the old version as deleted, then write the new version into a new segment.

**Merge** — A background job that takes several small segments and rewrites them as one larger segment, skipping documents flagged as deleted. This reclaims disk space and means fewer segments to search.

**Expunge** — Physically removing deleted documents. *(it happens during merges)*

**Storage reclaimed** — Disk space given back.

**Near-real-time (NRT) search** — New documents appear in search results about one second after being added; the delay is the refresh interval. *(introduced in "Learning Objectives" above)*

**`index.refresh_interval: 1s`** — A setting. The dotted name `index.refresh_interval` is a settings key (a named switch); `1s` is its value (1 second). Settings like these are written in configuration.

**`-1` (disable)** — A value that turns automatic refreshing off. Useful while loading lots of data, because every refresh creates a new segment.

**`POST /my-index/_refresh`** — A command sent over HTTP (the protocol web browsers use). `POST` is an HTTP *verb* meaning "do something / send data". `/my-index/_refresh` is the address of the action: "refresh the index called my-index now". The underscore prefix `_` marks built-in Elasticsearch actions.

**`"100ms"`** — 100 milliseconds. A shorter interval makes new documents searchable sooner but costs more **I/O** (Input/Output: reading and writing to disk) and CPU.

**CPU** — The chip that carries out instructions. Merging is *CPU- and I/O-intensive*: it uses a lot of the processor's time and of the disk's bandwidth. That's why you monitor it under load.

**Merge policy / scheduler settings** — `index.merge.policy.max_merged_segment: 5gb` means "don't merge into segments bigger than 5 gigabytes" (a gigabyte, GB, is about a billion bytes; a byte holds one letter). `index.merge.scheduler.max_thread_count: 1` limits merging to one **thread** (one independent line of work inside a program), so merges don't hog the machine.

**Trigger / threshold** — A rule that sets off an action: "when the number of small segments exceeds a limit, start a merge".

</details>

```
Write path (buffered):
  
  New documents ──▶ In-memory write buffer (IndexWriter)
                         │ (every ~1 second: "refresh")
                         ▼
                   New Lucene Segment (immutable, searchable)
                   Segment 1: [doc1, doc2, doc3]
                   Segment 2: [doc4, doc5]        ← newer segment
                   Segment 3: [doc6]               ← newest segment
                         │
                         │ (periodic "merge" in background)
                         ▼
                   Merged Segment: [doc1, doc2, doc3, doc4, doc5, doc6]
  
  Key properties:
    Segments are IMMUTABLE: no in-place updates or deletes.
    Update: mark doc as deleted in old segment + write new version in new segment.
    Delete: mark doc as deleted (not physically removed until segment merge/expunge).
    
    On merge: deleted documents are physically removed → storage reclaimed.
    
  Near-Real-Time (NRT) search:
    Default refresh interval: 1 second (index.refresh_interval: 1s)
    New documents: searchable within 1 second of indexing.
    NOT immediately searchable (0ms) — there is a refresh lag.
    
    For truly immediate search:
      index.refresh_interval: -1 (disable auto refresh)
      POST /my-index/_refresh  (manual refresh after each batch)
      Or: index.refresh_interval: "100ms" (more frequent, more I/O cost)
  
  Segment merge (background):
    Purpose: fewer segments = faster queries (search all segments, merge results)
    Trigger: when number of small segments exceeds threshold
    Cost: CPU and I/O intensive → monitor merge activity under load
    index.merge.policy.max_merged_segment: 5gb (don't merge segments > 5GB)
    index.merge.scheduler.max_thread_count: 1 (limit merge thread count)
```

---

## Core Concepts

### 1. BM25 Relevance Scoring — The Math Behind Rankings

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Algorithm** — A step-by-step method for solving a problem. BM25 is an algorithm (a formula) that turns "query + document" into a number.

**Relevance score** — The number saying how well a document matches a query. Higher is better. Results are sorted by it. *(explained in "Importance" above)*

**TF-IDF** — An older scoring method: multiply how often a word appears in a document (TF) by how rare the word is overall (IDF). BM25 is an improved cousin of it. The text says Elasticsearch switched from TF-IDF to BM25 in version 5.0.

**Term frequency (tf)** — How many times a word occurs in one document. *(explained in "The Inverted Index" above)*

**Inverse document frequency (IDF)** — A "rarity" number. If a word is in almost every document ("the"), it can't help tell documents apart, so its IDF is near zero. If it is in only a few ("Kubernetes"), its IDF is high.
- *Analogy:* shouting "pizza!" in a pizzeria tells you nothing; shouting "gluten-free!" narrows things down.

**Σ (sigma)** — Maths for "add up". `Σ over qi` means "do this calculation for each query word and add the results together".

**`qi`** — "the i-th query term": each word in the user's query takes its turn.

**`|D|` and `avgdl`** — `|D|` is the length of a document in words. `avgdl` means "average document length" across the whole index.

**`ln` (natural logarithm)** — A maths function that grows slowly: big inputs give modest outputs. It is used so extra rarity gives diminishing extra reward. You don't need to compute it by hand.

**`N` and `n(qi)`** — `N` is the total number of documents. `n(qi)` is how many of them contain the word `qi`. The IDF formula uses both to measure rarity.

**Saturation** — Diminishing returns. The 1st mention of a word is a strong signal, the 5th adds little, the 50th adds almost nothing. BM25 builds this in so that stuffing a word many times doesn't win.
- *Analogy:* the first slice of pizza is great; the tenth adds little.

**k1 (term-frequency saturation parameter, default 1.2)** — A dial for how fast saturation kicks in. `k1=0`: only presence matters; large k1: more repeats keep counting (towards a straight line, shown as `∞`, the infinity symbol); `1.2` is a balanced default with returns fading after about 3 mentions.

**b (length normalization, default 0.75)** — A dial from 0 to 1 for how strongly long documents are penalised. A 2,000-word blog post that mentions "shoes" once is less about shoes than a 10-word title containing it. `b=0` ignores length; `b=1` applies the full penalty.

**Parameter / default** — A *parameter* is an adjustable setting. A *default* is the value used when you don't choose one.

**Tuning** — Adjusting parameters, testing the effect, and repeating until results feel right.
- *Note:* the text's heading says "k1 tuning example" but the example actually tunes **b** (length penalty): short product descriptions get less penalty with `b=0.5`.

**JSON (JavaScript Object Notation)** — A text format for structured data. Curly braces `{ }` hold named values (`"title": "running shoes"`), square brackets `[ ]` hold lists, and strings are in double quotes. Elasticsearch requests and responses are written in JSON.

**`function_score`** — A query wrapper that lets you adjust the BM25 score with your own business rules (popularity, price, sponsorship).
- `"query": { "match": { "title": "running shoes" } }` — the base search: documents whose `title` field contains these words. `match` is the basic full-text query.
- `"functions": [...]` — a list of adjustments.
- `field_value_factor` — use a number stored in the document as a boost. `"field": "sales_count"` names that number; `"factor": 0.1` multiplies it first; `"modifier": "log1p"` applies "log(1 + x)" so that huge counts don't dominate (diminishing returns again); `"missing": 0` is the value to use when the document has no such field.
- `gauss` — a *Gaussian decay* ("bell curve") function. Scores are highest at `origin` ($50) and fall off smoothly as the price gets further away. `scale: 20` is the distance at which the score has dropped to `decay: 0.5` (half).
- `"filter": { "term": { "is_sponsored": true } }, "weight": 2.0` — only for documents where `is_sponsored` is exactly `true` (`term` means exact match), multiply their boost by 2.
- `score_mode: "sum"` — how to combine the several functions: add them. `boost_mode: "multiply"` — how to combine the combined function result with the original BM25 score: multiply.
- *Note:* "log of sales_count" in the closing sentence is really `log(1 + sales_count × 0.1)`; the description is simplified.

</details>

BM25 (Best Match 25) is the scoring algorithm used by Elasticsearch (since ES 5.0, replacing TF-IDF).

```
BM25 score for a document D given query Q:
  
  Score(D, Q) = Σ IDF(qi) × (tf(qi, D) × (k1 + 1)) / (tf(qi, D) + k1 × (1 - b + b × |D|/avgdl))
  
  Where:
    qi:     each query term
    tf:     term frequency in document D (how many times the term appears)
    IDF:    inverse document frequency (how rare is this term across all documents)
    k1:     term frequency saturation parameter (default: 1.2)
            Controls: how much additional occurrences of a term increase the score
            k1=0: term frequency irrelevant (binary: present or not)
            k1=∞: linear increase with term frequency (no saturation)
            k1=1.2: moderate saturation (diminishing returns after ~3 occurrences)
    b:      length normalization parameter (default: 0.75)
            Controls: how much document length penalizes the score
            b=0: no length normalization (long docs not penalized)
            b=1: full length normalization (scores normalized by document length)
    |D|:    number of terms in document D (document length)
    avgdl:  average document length in the index

IDF formula:
  IDF(qi) = ln(1 + (N - n(qi) + 0.5) / (n(qi) + 0.5))
  
  Where:
    N:     total number of documents in the index
    n(qi): number of documents containing term qi
  
  Rare terms: high IDF (discriminative, informative)
  Common terms: low IDF (e.g., "the", "and" → near-zero IDF)

Intuition:
  A document scores highly when:
  1. It contains rare query terms (high IDF) — e.g., "Kubernetes" is more specific than "the"
  2. Query terms appear frequently in it (high TF, up to saturation point)
  3. It's short relative to average (length normalization) — a short doc with the term is more relevant than a long doc that mentions it once in passing

k1 tuning example:
  Product descriptions average 100 words.
  Blog posts average 2,000 words.
  For product search: set b=0.5 (less length penalty — short descriptions shouldn't be penalized)
  For content search: keep b=0.75 (standard length normalization)
```

**Custom scoring with function_score:**
```json
{
  "query": {
    "function_score": {
      "query": {
        "match": { "title": "running shoes" }
      },
      "functions": [
        {
          "field_value_factor": {
            "field": "sales_count",
            "factor": 0.1,
            "modifier": "log1p",
            "missing": 0
          }
        },
        {
          "gauss": {
            "price": {
              "origin": "50",
              "scale": "20",
              "decay": 0.5
            }
          }
        },
        {
          "filter": { "term": { "is_sponsored": true } },
          "weight": 2.0
        }
      ],
      "score_mode": "sum",
      "boost_mode": "multiply"
    }
  }
}
```
*Combines: text relevance (BM25) × popularity boost (log of sales_count) × price proximity (Gaussian decay around $50) × sponsored boost (2× multiplier).*

### 2. Index Design — Mappings and Analyzers

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Schema** — The blueprint of what fields data has and what type each one is. *(Mapping = Elasticsearch's schema.)*

**Mapping** — For each field in an index: its name and type (`text`, `keyword`, `integer`...). The text warns that being flexible is "more dangerous if misdesigned".

**Analyzer** — The pipeline that processes text before storing it (and the search words before looking them up): `tokenizer` first, then a chain of `filter`s. In this section "filter" means a *token filter* (a small cleaning step), **not** the query filter from Core Concepts #4.

**HTTP request `PUT /products-v2`** — `PUT` is an HTTP verb meaning "create or replace this thing". `/products-v2` is the name of the new index (the `-v2` means "version 2"). The JSON underneath is the body of the request.

**Settings** — Options for the index as a whole: `number_of_shards` (how many pieces to split it into — 5), `number_of_replicas` (how many extra copies of each piece to keep — 1), `refresh_interval` (how often new documents become searchable — 1 second).

**Shard / replica** — A *shard* is one slice of the index; a *replica* is a backup copy of a slice that lives on a different computer. *(explained fully in "3. Sharding Strategy" below)*

**`custom` analyzer / `tokenizer: standard`** — `custom` means "assembled by me from parts". The `standard` tokenizer splits text at spaces and punctuation, following Unicode word-boundary rules.

**Token filters used:**
- `lowercase` — turn everything to lowercase.
- `asciifolding` — convert accented letters to plain ones ("café" -> "cafe") so people without accents on their keyboard still match.
- `synonym` — treat different words as equal: `"shoes, sneakers, trainers"` means searching any finds all.
- `stemmer` with `language: "english"` — cut English words to their roots ("running" -> "run"). `possessive_english` removes `'s` ("Nike's" -> "Nike").
- `edge_ngram` — see below.

**Edge n-gram** — Breaking a word into its beginnings: "running" -> "ru", "run", "runn"... `min_gram: 2` and `max_gram: 20` set the shortest (2 letters) and longest (20 letters) beginnings to produce. This makes "type-ahead" autocomplete possible.

**`search_analyzer`** — A different analyzer used on the *user's typed query*. For autocomplete, the stored words are chopped into beginnings, but the query typed ("runn") should not be chopped again, so the search side uses the simpler analyzer.

**`mappings` / `properties`** — The section listing each field and its type.

**`"dynamic": "strict"`** — Reject any document with a field not declared in the mapping, instead of silently creating a new field (a protection against mapping explosion — see below).

**Field types:**
- `keyword` — stored as one exact value, not cut into words. For IDs, categories, brands, anything you filter, sort or count by.
- `text` — cut into words and analyzed. For free text (titles, descriptions) searched with `match`.
- `integer` / `float` — whole number / decimal number. `boolean` — true or false. `date` — a date/time.
- `scaled_float` with `scaling_factor: 100` — a decimal stored as a whole number multiplied by 100 (so price 19.99 is stored as 1999), saving space and avoiding tiny rounding errors.
- `nested` — an array of little objects whose fields stay *paired* (see below).
- `completion` — a special fast type for autocomplete suggestions (see section 5).

**Multi-fields (`fields`)** — Indexing the same value in more than one way. `title` is searched as text, but `title.keyword` keeps the exact whole string for sorting, and `title.autocomplete` has edge n-grams. You refer to them with a dot.

**`index_options: "offsets"`** — Store the exact character positions of each word so highlighting (marking the match in results) is fast.

**`analyzer: "simple"`, `contexts` with `category`** — `simple` splits at anything that isn't a letter and lowercases. `contexts` let suggestions be filtered by a category (only suggest footwear while browsing footwear).

**Critical mapping decisions: `text` vs `keyword`** — Use `text` to search *inside* the words (`match` query); use `keyword` to match the *whole value exactly* (`term` query), to sort, and to count. A `text` field is awkward for sorting/counting, because it stores individual words, not the full original value.
- *Example:* `brand.keyword = "Nike"` filters exactly; `brand.text` matches "nike running" as words.

**`term` query / `match` query** — `term`: look for exactly this value, no processing. `match`: process my words with the analyzer, then search.

**Aggregation** — A calculation over many documents ("how many per brand?", "average price"). *(see Core Concept 4)*

**Dynamic mapping** — Elasticsearch's default of automatically creating a new field in the mapping when it sees an unknown one. Convenient, but dangerous, as below.

**Mapping explosion** — A buggy or hostile source sends documents with thousands of different field names, each adds an entry to the **cluster state** (the shared record of all indices, fields and shard locations kept in memory on every node). The state balloons, **OOM** (Out Of Memory: the program runs out of memory and crashes) hits the **master node** (the coordinating computer), and the whole cluster goes down.

**`400 Bad Request`** — The standard web error code for "your request is invalid". `"dynamic": false` is the middle option: unknown fields are kept in the stored document but not indexed.

**Object vs `nested`** — By default (object), lists of small objects get flattened, so the pairing between `name` and `value` is lost. With flattened `{name: ["color","size"], value: ["red","10"]}`, a query "color=red AND size=10" can wrongly match a product that has color=blue and size=10, because "color" and "10" both exist somewhere. `nested` keeps each object as its own hidden mini-document, so pairs stay together, at extra cost.
- *Analogy:* two columns torn out of a table and shuffled, versus the table with rows intact.

**Lucene document** — Lucene's internal unit. A `nested` object becomes its own hidden Lucene document, which is why nested queries cost more.

</details>

**Mappings** define the schema for an Elasticsearch index. Like a database schema, but more flexible — and more dangerous if misdesigned.

```json
PUT /products-v2
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 1,
    "index.refresh_interval": "1s",
    "analysis": {
      "analyzer": {
        "product_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "asciifolding",         
            "synonym_filter",       
            "english_possessive_stemmer",
            "english_stemmer"
          ]
        },
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "edge_ngram_filter"]
        },
        "autocomplete_search_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase"]
        }
      },
      "filter": {
        "synonym_filter": {
          "type": "synonym",
          "synonyms": [
            "shoes, sneakers, trainers",
            "tv, television",
            "laptop, notebook"
          ]
        },
        "edge_ngram_filter": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 20
        },
        "english_stemmer": {
          "type": "stemmer",
          "language": "english"
        },
        "english_possessive_stemmer": {
          "type": "stemmer",
          "language": "possessive_english"
        }
      }
    }
  },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "id": { "type": "keyword" },
      "title": {
        "type": "text",
        "analyzer": "product_analyzer",
        "fields": {
          "keyword": { "type": "keyword" },
          "autocomplete": {
            "type": "text",
            "analyzer": "autocomplete_analyzer",
            "search_analyzer": "autocomplete_search_analyzer"
          }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "product_analyzer",
        "index_options": "offsets"
      },
      "brand": {
        "type": "keyword",
        "fields": {
          "text": { "type": "text", "analyzer": "product_analyzer" }
        }
      },
      "category": { "type": "keyword" },
      "price": { "type": "scaled_float", "scaling_factor": 100 },
      "sales_count": { "type": "integer" },
      "rating": { "type": "float" },
      "is_in_stock": { "type": "boolean" },
      "tags": { "type": "keyword" },
      "attributes": {
        "type": "nested",
        "properties": {
          "name": { "type": "keyword" },
          "value": { "type": "keyword" }
        }
      },
      "created_at": { "type": "date" },
      "suggest": {
        "type": "completion",
        "analyzer": "simple",
        "contexts": [
          {
            "name": "category",
            "type": "category"
          }
        ]
      }
    }
  }
}
```

**Critical mapping decisions:**
```
text vs keyword:
  text:    analyzed (tokenized, normalized) — for full-text search ("match" query)
           Cannot be used for: sorting, aggregations, exact match (use .keyword subfield)
  keyword: not analyzed — for exact match, aggregations, sorting
           Example: brand, category, status, ID
  
  Multi-field pattern: index as both:
    "brand": {
      "type": "keyword",               ← exact match, aggregations
      "fields": {
        "text": { "type": "text" }     ← full-text search
      }
    }
  
  Query brand.keyword for filtering (exact): term { "brand.keyword": "Nike" }
  Query brand.text for search: match { "brand.text": "nike running" }

dynamic: "strict" (REQUIRED for production):
  Dynamic mapping (default): Elasticsearch auto-creates fields for unknown properties.
  Problem: a bug sends a new field "user_data: {nested: {...very large...}}"
           → Elasticsearch creates hundreds of dynamic mappings
           → mapping explosion: cluster state grows → OOM on master node → cluster down
  
  Fix: "dynamic": "strict"
       Unknown fields → rejected (400 Bad Request) rather than auto-mapped.
  
  Or: "dynamic": false (unknown fields stored but not indexed — not searchable)

nested vs object:
  object (default): nested objects are flattened in the index.
    {"attributes": [{"name": "color", "value": "red"}, {"name": "size", "value": "10"}]}
    Stored as: attributes.name: ["color", "size"], attributes.value: ["red", "10"]
    Problem: a query for color=red AND size=10 would ALSO match:
             a product with color=blue AND size=10 (because name contains "size" and value contains "10")
             even if those attributes are not paired correctly.
  
  nested: stored as separate hidden Lucene documents, maintaining the pair relationship.
    Query for color=red AND size=10 → correctly returns ONLY products where
    the "color" attribute has value "red" AND the "size" attribute has value "10" in the SAME attribute.
    Cost: nested queries are more expensive (separate document lookup per nested object).
    Use nested when: you need to query across properties of the same nested object.
```

### 3. Sharding Strategy — Getting It Right Before Launch

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Node** — One computer (or virtual computer) running Elasticsearch. **Cluster** — a group of nodes working as one system.

**Shard** — One slice of an index. The index is split into shards, each stored on a node, so data too big for one computer is spread over many and searched in parallel.
- *Analogy:* a big encyclopedia divided into volumes kept in different rooms.

**Primary shard and replica shard** — A *primary* is the original slice that accepts writes. A *replica* is an exact copy kept on a *different* node: it protects against a node dying and can also answer searches. "1 replica = 2 copies" means one primary + one replica.

**Immutable (here)** — The number of primary shards is fixed when the index is created. It cannot be edited later. The replica count can.

**Reindex** — Creating a new index and copying every document into it. Required to change the shard count or mapping. Expensive for large indexes.

**GB / TB** — Gigabyte (about a billion bytes) and terabyte (a thousand GB). Sizing: 500 GB ÷ 50 GB per shard = 10 shards; stored twice (primary + replica) = 10 × 2 × 50 GB = 1,000 GB = 1 TB.

**Over-sharding** — Making far too many shards "to be safe". Every shard has overhead, and every search must visit all shards.

**Coordinating node** — The node that receives a search, *fans out* (sends it to) every relevant shard, then merges the partial answers.

**Fan out / network round trip** — Sending a request to many places at once; a *round trip* is one message out and one reply back across the network. Each costs a little time (and 50 shards means 50 trips).

**Top-10 merge** — Each shard sends back its 10 best results; the coordinator merges 50 × 10 = 500 candidates to pick the global best 10.

**Heap** — The chunk of memory that the **JVM** (Java Virtual Machine, the engine that runs Java programs such as Elasticsearch) gives the program for its working data. Each shard keeps bookkeeping in the heap, so too many shards waste it. *(more in "The Heap Size Problem" below)*

**Hot shard** — A shard that receives much more traffic than others. It overloads its node (**CPU**, the processor, and **I/O**, disk reading/writing, become the **bottleneck**: the single slowest part that limits the whole system).

**Routing: `hash(_id) % num_shards`** — How Elasticsearch picks the shard for a document. A *hash* is a function that scrambles an input (the document's `_id`) into a number; `%` ("modulo") gives the remainder after dividing by the shard count, so the result is a shard number from 0 to N-1. Same ID always lands on the same shard.
- *Example:* hash = 17, 5 shards -> 17 % 5 = 2 -> shard 2.

**Custom routing** — Choosing yourself which shard (by a value you supply) a document goes to.

**Split / shrink** — Built-in operations to change shard count without a full reindex: *split* multiplies (5 -> 10 -> 20, always a multiple), *shrink* divides (10 -> 5 -> 1, always a divisor).

**Alias pattern** — An alias is a nickname for an index; clients always use `products`, which points to `products-v1`.
- Steps: build `products-v2`; copy documents with `POST /_reindex` (a request with `source` and `dest` indexes); check; flip the alias in one **atomic** action (all-or-nothing, nobody sees a half-done state); delete the old index after a safe wait.
- *Zero downtime* means users never notice.

**Dual-write** — Writing the same data to two places at the same time, so both old and new indexes stay current during the switch.

**Index size 500 GB, `number_of_shards: 10`** — an example of choosing shard count: expected size ÷ target shard size.

</details>

Shard count is set at index creation and cannot be changed without reindexing. Getting it wrong costs you a full reindex (expensive for large indices).

```
Shard sizing guidelines:
  Target: 20-50 GB per shard (Elastic's recommendation for search workloads)
  Max: 50 GB per shard (larger shards: slower queries, harder to rebalance)
  Min: 10 GB per shard (too many small shards: overhead dominates)
  
  Calculation:
    Expected index size: 500 GB
    Target shard size: 50 GB
    Number of shards: 500 / 50 = 10 shards
    
  With replicas (1 replica = 2 copies):
    Total storage: 10 shards × 2 copies × 50 GB = 1 TB
    Each node holds: (primary + replica) = full copy
    
  Shard count = primary shards (replica count set separately):
    "number_of_shards": 10      (primary shards — set at creation, immutable)
    "number_of_replicas": 1     (replica count — can change at any time)
  
Over-sharding (common mistake):
  "I'll set 50 shards to be safe." 
  
  At 10 GB of data: 50 shards × 200 MB/shard.
  Problem:
    Each query: coordinating node fans out to ALL 50 shards.
    Each shard returns top-10 results → coordinating node: merge 50 × 10 = 500 results → global top-10.
    Overhead: 50 network round trips vs 5 → query time: 5-10× slower for small data.
    Heap: each shard metadata in memory → excessive heap usage for tiny data.
    
  Hot shard problem:
    Documents routed by: hash(_id) % num_shards
    If one shard receives disproportionate query/write traffic:
      → CPU/I/O bottleneck on that node
      Solution: custom routing, or spread the index across more nodes.

Split and shrink (workaround for immutable shard count):
  Split: increase shard count (existing shards → new shards, multiplicative)
    "number_of_shards" must be a multiple of original (e.g., 5 → 10 → 20)
  Shrink: decrease shard count (must be a divisor of original: 10 → 5 → 1)
  Reindex: copy all documents to a new index with different shard count (most flexible, most expensive)

Index Alias pattern (for zero-downtime reindexing):
  Production alias "products" → points to "products-v1" index
  
  Reindex needed (mapping change, shard count change):
    1. Create "products-v2" with new mapping/shard count
    2. Reindex: POST /_reindex { "source": {"index": "products-v1"}, "dest": {"index": "products-v2"} }
    3. Verify v2 has all documents, passes quality check
    4. Atomic alias swap: DELETE alias products → products-v1; ADD alias products → products-v2
    5. Clients using "products" alias: automatically query v2
    6. Delete products-v1 after 24-hour observation period
  
  Zero downtime: step 4 is atomic in Elasticsearch (single API call).
  During reindex: new writes go to v1. After alias swap: new writes go to v2.
  (For live indices: write to both during reindex using dual-write alias)
```

### 4. Query DSL — Production Patterns

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Query DSL (Domain-Specific Language)** — Elasticsearch's own "language" for asking questions, written in JSON. "Domain-specific" means it is made for one job (searching) rather than general programming.
- *Note:* The sample begins with `// ...` comments and `POST /products/_search` lines. Real JSON does not allow comments, and the `POST ...` line is the notation used by Kibana's Dev Console (an Elasticsearch web tool) to show the HTTP request. They are for teaching, not copy-paste.

**`POST /products/_search`** — Send a search request to the index called `products` using the HTTP verb POST.

**Pagination: `from` and `size`** — `size: 20` = 20 results per page. `from: 0` = start at result number 0 (the first). Page 3 would be `from: 40`.

**`track_total_hits: true`** — Count the *exact* total number of matches (slow on huge data). Setting a number like 10000 stops counting at that number.

**`bool` query** — Combines conditions: `must` (has to match and counts for score), `filter` (has to match but doesn't affect score), `should` (nice to match; gives a bonus), `must_not` (must not match).

**Score vs filter context** — In *query* context Elasticsearch computes a relevance score; in *filter* context it only says yes/no. Yes/no is faster, and the answers can be **cached** (remembered so the work isn't redone).

**`multi_match`** — Search the same words across several fields.
- `"fields": ["title^3", "description^1", "brand.text^2"]` — the `^3` is a **boost** (a multiplier): matches in title count 3×, in brand 2×, in description 1×.
- `type: "best_fields"` — score from the single best-matching field. Other types: `cross_fields` (treat fields as one big field, for a name split into first/last), `most_fields` (add up scores across fields), `phrase` (words must be next to each other in order).
- `operator: "or"` — any word may match. `minimum_should_match: "75%"` — at least 75% of the words must match.
- `fuzziness: "AUTO"` — allow typos, scaled by word length. Fuzziness counts **edit distance**: the number of single-letter changes (insert, delete, change) needed to turn one word into another. "nke" -> "nike" is 1 edit.
- `prefix_length: 2` — the first 2 letters must be correct (faster, since most typos aren't at the start).
- `tie_breaker: 0.3` — let the other, lower-scoring fields add 30% of their score.
- *Note:* AUTO allows 0 edits for 1–2 letter words, 1 edit for 3–5, and 2 edits for longer than 5. The "5+" line in the text overlaps at 5; and "runing" -> "running" is actually just 1 edit.

**Filters used** — `term` (exact match, e.g. `is_in_stock: true`), `range` with `gte` (greater than or equal) and `lte` (less than or equal) for prices 50 to 200, and a `nested` query with a `path` naming the nested field, so size=10 is matched *as one pair*.

**`should` with `boost`** — Optional conditions that raise the score: sponsored items ×2, rating ≥ 4.0 ×1.5.

**`aggs` (aggregations)** — Calculations beside the results, used to build the filter side-panel (facets):
- `terms` — count documents for each distinct value (top 20 brands).
- `range` — count documents in each price band (`to: 50`, `from: 50, to: 100`...).
- `avg` — average rating.
- `nested` > `filter` > `terms` — a three-step chain to count sizes inside nested attribute objects.

**`highlight`** — Return text snippets with the matching words wrapped in tags, so the page can show them in bold. `number_of_fragments` is the number of snippets (0 = whole field), `fragment_size` their length in characters, `pre_tags`/`post_tags` the markers placed before and after (`<mark>` is the HTML highlighter tag).

**`sort`** — Order results: first by `_score` descending (`desc` = highest first), ties broken by `sales_count`.

**`_score`** — The built-in relevance score field.

**Cacheable bit filter** — A filter's result stored as a compact string of bits per document and reused for later identical filters.

</details>

```json
// Comprehensive product search query:
POST /products/_search
{
  "from": 0,
  "size": 20,
  "track_total_hits": true,
  
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "red running shoes",
            "fields": ["title^3", "description^1", "brand.text^2"],
            "type": "best_fields",
            "operator": "or",
            "minimum_should_match": "75%",
            "fuzziness": "AUTO",
            "prefix_length": 2,
            "tie_breaker": 0.3
          }
        }
      ],
      "filter": [
        { "term": { "is_in_stock": true } },
        { "term": { "category": "footwear" } },
        {
          "range": {
            "price": { "gte": 50, "lte": 200 }
          }
        },
        {
          "nested": {
            "path": "attributes",
            "query": {
              "bool": {
                "must": [
                  { "term": { "attributes.name": "size" } },
                  { "term": { "attributes.value": "10" } }
                ]
              }
            }
          }
        }
      ],
      "should": [
        { "term": { "is_sponsored": { "value": true, "boost": 2.0 } } },
        { "range": { "rating": { "gte": 4.0, "boost": 1.5 } } }
      ]
    }
  },
  
  "aggs": {
    "brand_filter": {
      "terms": {
        "field": "brand",
        "size": 20
      }
    },
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 50 },
          { "from": 50, "to": 100 },
          { "from": 100, "to": 200 },
          { "from": 200 }
        ]
      }
    },
    "avg_rating": {
      "avg": { "field": "rating" }
    },
    "size_options": {
      "nested": { "path": "attributes" },
      "aggs": {
        "size_filter": {
          "filter": { "term": { "attributes.name": "size" } },
          "aggs": {
            "sizes": {
              "terms": { "field": "attributes.value", "size": 20 }
            }
          }
        }
      }
    }
  },
  
  "highlight": {
    "fields": {
      "title": { "number_of_fragments": 0 },
      "description": { "number_of_fragments": 2, "fragment_size": 150 }
    },
    "pre_tags": ["<mark>"],
    "post_tags": ["</mark>"]
  },
  
  "sort": [
    { "_score": { "order": "desc" } },
    { "sales_count": { "order": "desc" } }
  ]
}
```

**Key query clauses explained:**
```
must:     Documents MUST match. Contributes to relevance score.
          Use for: full-text search terms that affect ranking.

filter:   Documents MUST match. Does NOT contribute to score (cached bit filter).
          Use for: facets, ranges, exact matches (is_in_stock, category, price range).
          Filter context is FASTER than must (no scoring computation, cacheable).

should:   Documents SHOULD match. Contributes bonus score if matched.
          Use for: boosting (sponsored products, high-rated products).

must_not: Documents MUST NOT match. Does not score.
          Use for: exclusions (out of stock, blocked content, user's blocked brands).

multi_match types:
  best_fields (default): score = best matching field (good for "one field has all terms")
  cross_fields: treat multiple fields as one (good for person's full name across first_name + last_name)
  most_fields: combine scores across all matching fields (good for exact + stemmed versions)
  phrase: terms must appear in order (good for exact phrase search)

fuzziness: "AUTO"
  0-2 char terms: exact match only
  3-5 char terms: 1 edit distance allowed (e.g., "nke" → "nike")
  5+ char terms: 2 edit distances (e.g., "runing" → "running")
  prefix_length: 2 (first 2 characters must match exactly — performance optimization)
```

### 5. Autocomplete — Edge N-gram vs Completion Suggester

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Autocomplete (suggest-as-you-type)** — The search box guessing the rest of your word or phrase while you are still typing ("runn" -> "running shoes"). It must answer in a few milliseconds, since it fires on nearly every keystroke.

**Prefix** — The beginning of a word or phrase. "runn" is a prefix of "running".

**N-gram** — A short chunk of letters cut out of a word. An **edge n-gram** only keeps chunks that start at the beginning of the word ("ru", "run", "runn"...). *(explained in "2. Index Design" above)*
- *Example:* index time: "running" is stored as `ru, run, runn, runni, runnin, running`. Query time: the user types "runn", which exactly equals a stored chunk, so the document is found with an ordinary lookup.

**Index-time vs query-time** — The chopping happens when documents are added (index time), not when the user types. That makes lookups cheap but the index bigger (every word becomes several entries).

**Typo handling with fuzzy** — Because these are normal indexed terms, you can combine them with fuzziness (tolerating misspellings) and with `bool` filters (restrict to in-stock items). *(both explained in "4. Query DSL" above)*

**Completion suggester** — A separate, dedicated autocomplete feature. You supply a list of suggestion phrases, and it answers prefix questions extremely quickly from a structure held in memory. It returns suggestions (phrases), not full search results.
- `"type": "completion"` — marks the field as one for suggestions.
- `contexts` with `"type": "category"` — lets you filter suggestions by category (only footwear).
- `"input": [...]` — all the phrases which should trigger this suggestion.
- `"weight": 100` — priority: higher-weight suggestions are shown first.
- `"suggest": { "product-suggest": { "prefix": "nike air", "completion": { ... } } }` — the request: "for the typed prefix `nike air`, give suggestions from field `suggest`, up to `size: 10`, only in the footwear context, tolerating 1 typo (`"fuzziness": 1`)".
- *Note:* the lines starting with `//` are comments; real JSON doesn't allow them (it is teaching notation).

**FST (Finite State Transducer)** — A compact tree-like structure that stores many words by sharing their common beginnings and endings, and can be walked letter by letter. Looking up a prefix means following a short path, so it is extremely fast and uses little memory.
- *Analogy:* a road map where many place names share the same first stretch of road.

**`< 5ms`** — Under five thousandths of a second.

**Trade-off** — A choice where gaining one thing costs another: edge n-gram is flexible but makes a bigger index; the completion suggester is faster but only handles suggestions.

</details>

**Edge N-gram (flexible, handles typos with fuzzy):**
```
Index-time: "running" → ["ru", "run", "runn", "runni", "runnin", "running"]
Query: "runn" → matches edge n-gram "runn" → returns documents with "running"

Advantage: works with fuzziness, bool filters
Disadvantage: index size grows (n-gram expansion for every term)

When to use: search box where documents should match (not just suggestions)
```

**Completion Suggester (fast, for suggest-as-you-type):**
```json
PUT /products
{
  "mappings": {
    "properties": {
      "suggest": {
        "type": "completion",
        "contexts": [
          { "name": "category", "type": "category" }
        ]
      }
    }
  }
}

// Index a product with completion suggest data:
{
  "title": "Nike Air Max Running Shoes",
  "suggest": {
    "input": ["Nike Air Max", "Air Max", "Running Shoes", "Nike"],
    "weight": 100,
    "contexts": { "category": ["footwear"] }
  }
}

// Query (prefix: "nike air"):
POST /products/_search
{
  "suggest": {
    "product-suggest": {
      "prefix": "nike air",
      "completion": {
        "field": "suggest",
        "size": 10,
        "contexts": { "category": ["footwear"] },
        "fuzzy": { "fuzziness": 1 }
      }
    }
  }
}
// Returns: ["Nike Air Max Running Shoes", "Nike Air Force 1", ...] in < 5ms
// Uses FST (Finite State Transducer) data structure — extremely fast prefix lookup
```

### 6. Cluster Architecture — Roles and Quorum

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cluster / node** — A *node* is one computer running Elasticsearch; a *cluster* is a group of nodes behaving like one system. *(explained in "3. Sharding Strategy" above)*

**Node role** — The job a node performs. In a big cluster, different nodes specialise.
- *Note:* the text says multi-role nodes were "deprecated" from ES 7.9. In reality 7.9 introduced the `node.roles` setting for assigning roles; combined-role nodes are still allowed and common in small clusters, though dedicated roles are recommended for larger ones.

**Cluster state** — The shared "master record" of the whole cluster: every index's mappings, where each shard lives, and which nodes are members. Every node keeps a copy.

**Master-eligible node / master** — A node *allowed* to be elected as the **master**, the node that manages the cluster state and decides where shards go. A *dedicated* master does only that job.

**Data node** — A node that stores shards and does the heavy work: answering searches and calculating aggregations.

**Coordinating-only node** — A node with no data of its own. It receives client requests, fans them out to data nodes and merges the replies, like a "smart load balancer". (A *load balancer* spreads incoming requests across servers.)

**Ingest node / ingest pipeline** — A node that runs *pipelines* (small processing steps) on documents before they are stored, e.g. converting fields, or **GeoIP** (turning an IP address, a computer's internet address, into a location). **Logstash** is a separate tool for similar log-processing jobs.

**Heap and `GB` figures** — *Heap* is the JVM's working memory. "4–16 GB heap" is how much memory is given for that job (a GB is about a billion bytes). **Page cache** is spare memory the operating system uses to keep recently read files, so Lucene's files are read from fast memory instead of disk. Hence the rule "leave about half the RAM for the page cache".

**JVM and CompressedOops** — The JVM (Java Virtual Machine) runs Elasticsearch. Normally a reference (pointer) to an object in memory takes 8 bytes; for heaps under about 32 GB the JVM can "compress" them to 4 bytes (*compressed ordinary object pointers*, "CompressedOops"). Crossing the limit loses this saving. *(see Deep Dive "The Heap Size Problem")*

**Quorum** — The minimum number of votes that counts as a majority: more than half. With 3 master-eligible nodes the quorum is 2, so the cluster survives losing 1. *(introduced in "Learning Objectives" above)*

**Odd number** — Use 3, 5, 7 voters, not 2 or 4. With 2 voters, losing one leaves no majority (1 of 2 isn't more than half); 4 voters tolerate no more failures than 3.

**Master election** — The vote by which master-eligible nodes choose the master.

**Network partition** — A failure of the network that cuts the cluster into groups that cannot talk to each other, even though every computer is still running.

**Split-brain** — During a partition, both sides think the other is dead. Each side elects its own master and accepts writes independently. When the network heals, the two histories conflict and some data is lost. *(introduced in "Importance" above)*
- *Example from the text:* 3 masters, node-1 cut off from node-2 and node-3, `minimum_master_nodes = 1` (wrong). node-1 says "I'm the only master I can see, so I'm master"; node-2 + node-3 elect node-2. Two masters = two clusters.

**`discovery.zen.minimum_master_nodes`** — A setting (in ES before 7.0) that told nodes how many master-eligible nodes must agree. Correct value: `(number_of_master_eligible_nodes / 2) + 1` (rounded down), i.e. a majority. `zen` was the name of the old discovery code. The setting name uses dots to group related options.

**ES 7.0+, `cluster.initial_master_nodes`** — From version 7 Elasticsearch decides the quorum automatically. You only name the first master-eligible nodes once, when a brand new cluster starts (**bootstrapping**: giving a system its very first set of facts).

**Step down / rejoin** — A node without quorum gives up the master role and later joins again as a normal node.

**Shard allocation and rebalancing** — *Allocation* = deciding which node holds each shard (a replica must be on a different node from its primary). *Rebalancing* = moving shards around when nodes join or leave, to even out the load. **Topology** just means the layout of the cluster's nodes.

**Disk watermarks** — Safety thresholds on disk fullness: `threshold_enabled: true` turns the checks on. `watermark.low: "85%"` — stop putting *new* shards on a node that is 85% full. `high: "90%"` — start moving shards *away*. `flood_stage: "95%"` — the node's indices are set to read-only (**readonly mode**: reads work, writes are refused) to avoid filling the disk completely. `#` begins a comment in that listing.

</details>

```
Node roles (since ES 7.9 — multi-role nodes deprecated in favor of dedicated roles):

Master-eligible node:
  Participates in master election.
  Stores cluster state (all index mappings, shard allocation, node membership).
  Does NOT serve search queries (dedicated masters).
  Recommendation: 3 dedicated master-eligible nodes (odd number for quorum).
  Memory: 4-16 GB heap (cluster state size depends on index/shard count).
  
Data nodes:
  Store shards, serve search queries, execute aggregations.
  CPU/memory intensive.
  Memory: 16-64 GB heap + OS page cache (double the heap for page cache).
  ES heap: set to ≤ 50% of available RAM, ≤ 32 GB (JVM compressed OOPs limit).
  
Coordinating-only nodes (optional):
  Receive client requests, fan out to shards, merge results.
  No local data. Acts as "smart load balancers."
  Use for: very large clusters (> 50 data nodes) where data nodes spend too much
  time coordinating large aggregations.

Ingest nodes:
  Run ingest pipelines before indexing (field transformation, GeoIP lookup, etc.)
  Alternative to Logstash for simple preprocessing.

Master election and split-brain prevention:
  Cluster state quorum: requires majority of master-eligible nodes.
  3 master-eligible nodes: quorum = 2. Can lose 1 node.
  
  discovery.zen.minimum_master_nodes (ES < 7.0):
    Must be set to: (number_of_master_eligible_nodes / 2) + 1
    3 masters: minimum_master_nodes = 2
    If not set (default 1): SPLIT BRAIN RISK.
  
  ES 7.0+: automatic quorum (no manual setting needed).
    cluster.initial_master_nodes: ["node-1", "node-2", "node-3"]
    (Only needed for cluster bootstrap, not ongoing operation)
  
  Split-brain scenario (ES < 7.0 with wrong minimum_master_nodes):
    Cluster: 3 master-eligible nodes. minimum_master_nodes = 1 (wrong!).
    Network partition: node-1 is isolated from node-2 and node-3.
    node-1: "I'm the only master I can see. I am the master."
    node-2 + node-3: "node-1 is gone. We elect node-2 as master."
    Result: TWO master nodes. Two independent clusters.
    Each writes data independently.
    When partition heals: conflict → data loss.
    
  Prevention:
    minimum_master_nodes = 2 (for 3-node cluster).
    node-1 (isolated): cannot form quorum of 2 → steps down.
    node-2 + node-3: form quorum → elect master.
    node-1 rejoins as non-master data node.

Shard allocation and rebalancing:
  Elasticsearch automatically:
    Assigns primary shards to data nodes on index creation.
    Creates replicas on different nodes from the primary.
    Rebalances shards if cluster topology changes (node added/removed).
  
  cluster.routing.allocation.disk.threshold_enabled: true
  cluster.routing.allocation.disk.watermark.low: "85%"   # stop routing to node at 85% full
  cluster.routing.allocation.disk.watermark.high: "90%"  # start relocating shards at 90%
  cluster.routing.allocation.disk.watermark.flood_stage: "95%"  # readonly mode at 95%
```

### 7. Index Lifecycle Management (ILM) — Time-Series Data

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Time-series data** — Data where each item is stamped with a time and new items keep arriving forever: logs (a program's diary of events), metrics (numbers measured over time such as CPU use), event streams. Old data is rarely searched, and recent data is searched constantly.

**Index Lifecycle Management (ILM)** — Elasticsearch's built-in automatic "life plan" for indexes: new indexes are fast and expensive to keep, and as they age they are moved to cheaper storage and finally deleted.

**Policy and phases** — A *policy* is a named set of rules (`PUT _ilm/policy/logs-policy` creates one). It has *phases*:
- **hot** — newest data, being written and searched a lot; lives on fast machines with **SSDs** (solid-state drives: fast flash storage).
- **warm** — older, only searched occasionally; cheaper machines.
- **cold** — old, rarely searched; cheapest storage (the text mentions spinning disks: traditional hard drives, cheap but slower).
- **delete** — removed after a time (`90d` = 90 days).

**`min_age`** — How old an index must be before moving into the phase. `"0ms"` = immediately; `"2d"` = 2 days; `"30d"` = 30 days.

**Rollover** — When the current index becomes too big or too old, stop writing to it and start a fresh one. The conditions: `max_size: "50gb"`, `max_age: "1d"` (1 day), `max_docs: 10000000` (ten million documents); the first one reached triggers it. This keeps each index (and its shards) a sensible size.

**`set_priority`** — A number telling Elasticsearch which indexes to restore first after a restart; higher is more important (100 hot, 50 warm, 10 cold).

**`forcemerge` with `max_num_segments: 1`** — Merge all segments of the index down into 1, making searches slightly faster and saving space. Only done once the index no longer changes. *(segments explained in "Lucene Segment Architecture")*

**`shrink` with `number_of_shards: 1`** — Reduce the shards to 1, because old, small data doesn't need many.

**`allocate` with `require: { "data": "warm" }`** — Move the shards onto nodes tagged `warm`.

**`delete: {}`** — The delete action; `{}` is an empty set of options.

**`→` arrow in "Hot → Warm → Cold → Delete"** — "Then moves on to".

</details>

For log data, metrics, and other time-series data, ILM automatically manages the index lifecycle:

```json
PUT _ilm/policy/logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_age": "1d",
            "max_docs": 10000000
          },
          "set_priority": { "priority": 100 }
        }
      },
      "warm": {
        "min_age": "2d",
        "actions": {
          "forcemerge": { "max_num_segments": 1 },
          "shrink": { "number_of_shards": 1 },
          "allocate": {
            "require": { "data": "warm" }
          },
          "set_priority": { "priority": 50 }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "allocate": {
            "require": { "data": "cold" }
          },
          "set_priority": { "priority": 10 }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

*Hot → Warm → Cold → Delete pipeline: new data on fast SSD (hot), older data on spinning disk (warm/cold), deleted after 90 days.*

### 8. Keeping Elasticsearch in Sync — Change Data Capture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Change Data Capture (CDC)** — A technique that notices every change (add, edit, delete) made in a database and publishes it as a message, so other systems can copy those changes.

**Source of truth / primary database** — The one place considered "the real data" (here PostgreSQL or MongoDB). Anything else, like the search index, is a copy that must be kept in line with it. **PostgreSQL** is a popular relational database; **MongoDB** a popular document database.

**Read model (CQRS)** — A copy of data organised for reading/searching, kept separately from the "real" data. *(explained in "Prerequisites" above)*

**Synchronisation ("in sync")** — Keeping two copies equal. When they differ, they're "out of sync" (and users might search stale data).

**Dual-write** — The application writes to the database *and* directly to Elasticsearch. Simple but fragile: if the second write fails, or the program crashes in between, nobody notices, and the two silently drift apart (**silent failure**: an error with no alarm and no retry).

**Event** — A small message describing something that happened ("ProductUpdated").

**Outbox pattern** — Save the event in a special table in the *same database transaction* as the data change. A **transaction** is an all-or-nothing group of database changes, so either both the change and its event are saved or neither is. A separate process then publishes the saved events, so none are lost.

**Kafka** — A very widely used system for passing streams of messages between programs. Messages are written to named channels called **topics** and kept for some time; programs called **consumers** read them at their own pace.
- *Analogy:* a durable conveyor belt with a numbered position for every item.

**Offset / committing an offset** — A consumer's bookmark: the number of the last message it has handled. "Commit the offset after ES confirms" means it only moves the bookmark once the write succeeded, so after a crash it re-reads rather than skipping messages.

**Idempotency / upsert** — An operation is *idempotent* if doing it twice has the same result as doing it once. An *upsert* means "update if it exists, otherwise insert". Writing a document with a fixed ID is idempotent, so replaying messages is harmless.

**Lag** — The delay between the change in the database and it appearing in search ("< 1 second" = Kafka delivery time + refresh interval).

**Debezium** — An open-source tool that does CDC. It reads the database's **WAL** (Write-Ahead Log: the file in which PostgreSQL records every change before applying it, used for crash recovery) and turns every `INSERT`, `UPDATE` and `DELETE` (SQL commands to add, change and remove rows) into Kafka messages without any change to the application.

**Connector / Kafka Connect** — Kafka Connect is a framework of ready-made plug-ins ("connectors") to move data in and out of Kafka. A *source connector* reads from a database; a *sink connector* writes to a target such as Elasticsearch.
- `connector.class` — which plug-in to use (a Java class name; `io.debezium.connector.postgresql.PostgresConnector` for Debezium on PostgreSQL).
- `database.server.name`, `table.include.list: public.products` — a label for the source and which tables to watch (`public` is PostgreSQL's default schema, a folder inside the database).
- `topics`, "Kafka topic: `products_db.public.products`" — the channel carrying the changes.
- `connection.url: http://elasticsearch:9200` — where Elasticsearch is (`elasticsearch` is the machine name, `9200` is the **port**, a numbered door on a computer, here Elasticsearch's default).
- `type.name: _doc` — an old setting from when Elasticsearch had document "types". *Note:* mapping types were removed in ES 8, so this setting is only for old versions.

**Logstash / Beats / Filebeat / Kibana / ELK stack** — *Filebeat* (a "Beat") is a small program that ships log files; *Logstash* processes them; Elasticsearch stores them; *Kibana* is the web dashboard for searching and charting. **ELK** = Elasticsearch + Logstash + Kibana. It is the usual solution for collecting logs, but not recommended to copy transactional data like orders (use Debezium).

**Pattern** — A reusable, named solution to a common problem.

</details>

Elasticsearch is a read model (CQRS Chapter 18). Data lives in the primary database (PostgreSQL, MongoDB). Elasticsearch is kept in sync.

```
Pattern 1: Dual-write (simple, fragile)
  On every DB write: also write to Elasticsearch.
  Problem: Elasticsearch write fails → data out of sync. No retry. Silent failure.
  Problem: crash between DB write and ES write → same.
  Only acceptable for: low-value data, acceptable staleness.

Pattern 2: Event-driven sync (recommended)
  DB write → Outbox event → Kafka → Elasticsearch consumer
  
  Kafka consumer (Elasticsearch indexer):
    Reads ProductUpdatedEvent from Kafka.
    Calls Elasticsearch index/update API.
    Commits Kafka offset AFTER Elasticsearch confirms write.
    
    Idempotency: ES upsert by document ID (index or update is idempotent by ID).
    
  Lag: typically < 1 second (Kafka delivery + ES refresh interval).

Pattern 3: Debezium CDC (production-grade)
  Debezium reads PostgreSQL WAL → publishes change events to Kafka.
  ES consumer: reads from Kafka → indexes to Elasticsearch.
  
  Advantage: no application code changes required. Works with any data change.
  Handles: INSERT, UPDATE, DELETE automatically.
  
  Debezium connector config for ES sync:
    connector.class: io.debezium.connector.postgresql.PostgresConnector
    database.server.name: products_db
    table.include.list: public.products
    → Kafka topic: products_db.public.products
  
  Elasticsearch sink connector (Kafka Connect):
    connector.class: io.confluent.connect.elasticsearch.ElasticsearchSinkConnector
    topics: products_db.public.products
    connection.url: http://elasticsearch:9200
    type.name: _doc
    → Automatically indexes each change event as an ES document

Pattern 4: Logstash / Beats (for log aggregation)
  Filebeat → Logstash → Elasticsearch → Kibana (ELK stack)
  Standard for log aggregation use case.
  Not recommended for transactional data sync (use Debezium).
```

---

## Step-by-Step Execution

### Diagnosing a Slow Elasticsearch Query

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagnosing / profiling** — *Diagnosing* is finding out why something is slow or broken. *Profiling* means measuring where the time goes. Adding `"profile": true` to a search makes Elasticsearch report how long each part took on each shard.

**Shell / `bash` code and `#` comments** — The block uses a mix of HTTP requests (`GET`, `POST`, `PUT`: verbs for read, send/do, create/replace) and JSON. Lines starting with `#` are comments: notes to the human reader, ignored by the computer.

**Steps explained**
- **Step 1** — `POST /products/_search` with `profile: true`. In the output, `build_scorer` is the time spent preparing to score (high = expensive scoring) and `next_doc` is the time stepping through matching documents (high = many documents visited).
- **Step 2** — `GET /products/_explain/doc123` — "explain" prints the exact BM25 arithmetic for the document with ID `doc123`. Use it to answer "why is this product ranked 5th, not 1st?".
- **Step 3** — `GET /products/_stats?human=true`. `_stats` returns statistics; the part after the `?` is a **query string** (extra options in a URL): `human=true` means show readable sizes (like "5gb") instead of raw numbers. Look for `store.size` (disk used), `docs.count` (number of documents) and `segments.count` (number of segments). Many segments = merging is behind = slower searches.
- **Step 4** — `GET /_cat/shards/products?v`. `_cat` APIs print readable tables for humans; `v` means "verbose" (include column headings). Shard states: `STARTED` (working), `INITIALIZING` (starting up), `UNASSIGNED` (no node holds it).
- **Step 5** — *Filter vs must context*: put yes/no conditions in `filter` so no scoring happens and results are cached. *(explained in "4. Query DSL")*
- **Step 6** — Aggregations on a `text` field would need **fielddata**: Elasticsearch has to load every word of the field into the heap (the working memory), which is slow and risks running out of memory. Use a `keyword` version of the field. `{ "aggs": { "brands": { "terms": { "field": "brand.keyword" } } } }` counts documents per brand.
  - *Note:* in this chapter's own mapping `brand` is already a `keyword`, so you would aggregate on `brand` directly; the example assumes a field that was mapped as `text`. Also, fielddata is **off by default** on text fields, so Elasticsearch normally gives an error instead of silently being slow.
- **Step 7** — **Slow log**: a log file where Elasticsearch writes every search slower than a limit. `PUT /products/_settings` changes settings of an index; thresholds like `...query.warn: "1s"` write a warning for queries over 1 second, `info: "500ms"` an info line over 500 ms. `fetch` is the second phase of a search, retrieving the documents. Then you can `grep` (a command that filters text lines for a pattern) the slow log.

**Log level (warn / info)** — A label for how serious a log message is.

**Fragmented index** — One with very many small segments.

**Context (must vs filter)** — Whether a condition influences the score (query context) or is only yes/no (filter context).

</details>

```bash
# Step 1: Profile the query (understand where time is spent)
POST /products/_search
{
  "profile": true,
  "query": { "match": { "title": "running shoes" } }
}
# Response includes: time spent in each shard, breakdown by query type
# Look for: high "build_scorer" time (expensive scoring)
#            high "next_doc" time (many documents scanned)

# Step 2: Explain a specific document's score:
GET /products/_explain/doc123
{
  "query": { "match": { "title": "running shoes" } }
}
# Shows: exact BM25 calculation for this document
# Useful for: why is this product ranked 5th instead of 1st?

# Step 3: Check index stats (is the index large/fragmented?):
GET /products/_stats?human=true
# Look for: store.size, docs.count, segments.count
# High segment count → merge is behind → slower queries

# Step 4: Check shard allocation:
GET /_cat/shards/products?v
# Shows: shard ID, state (STARTED/INITIALIZING/UNASSIGNED), node
# UNASSIGNED shards: cluster is degraded (no replica available)

# Step 5: Move computation to filter context (no scoring):
# SLOW (must context — scores every document):
{ "query": { "bool": { "must": [{ "term": { "is_in_stock": true } }] } } }

# FAST (filter context — no scoring, cacheable):
{ "query": { "bool": { "filter": [{ "term": { "is_in_stock": true } }] } } }

# Step 6: Check if aggregations are the bottleneck:
# Aggregations on text fields: SLOW (requires fielddata — loads entire field into heap)
# Solution: use keyword subfield for aggregations:
{ "aggs": { "brands": { "terms": { "field": "brand.keyword" } } } }
# NOT: { "aggs": { "brands": { "terms": { "field": "brand" } } } }  ← brand is text, requires fielddata

# Step 7: Enable slow log for production diagnosis:
PUT /products/_settings
{
  "index.search.slowlog.threshold.query.warn": "1s",
  "index.search.slowlog.threshold.query.info": "500ms",
  "index.search.slowlog.threshold.fetch.warn": "500ms"
}
# Queries > 1s: logged to slow_log → grep for slow queries in production
```

### Diagnosing Unassigned Shards

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Unassigned shard** — A shard (slice of an index) that no node currently holds, so its data can't be read or written. The text calls it the most critical Elasticsearch alert.

**Primary vs replica** — The *primary* is the main copy of a shard; the *replica* a backup copy. *(explained in "3. Sharding Strategy" above)*

**Cluster health: green / yellow / red** — A traffic-light summary from `GET /_cluster/health`. **Green**: every shard has a home. **Yellow**: all primaries are fine but some replicas are unassigned (data is available, but without full backup). **Red**: at least one primary shard is unassigned, so some data is unavailable. The response is JSON, e.g. `{ "status": "red", "unassigned_shards": 5 }`.

**`GET /_cluster/allocation/explain`** — Asks Elasticsearch to explain *why* a shard couldn't be placed.

**Reasons listed**
- `no_valid_shard_copy` — every copy of the shard is gone. Real **data loss**.
- `max_retries_exceeded` — a node tried to start the shard several times and failed; check disk and memory.
- `node_left` — the node that held it left the cluster, and the shard is waiting to be reassigned.
- `allocation_decider` — an allocation rule blocked it; for example the disk was too full (the disk threshold).

**`POST /_cluster/reroute` with `allocate_stale_primary`** — A manual command to force a particular node to adopt a shard copy as primary. A **stale** copy may be missing the newest writes. `"accept_data_loss": true` is you confirming that you accept losing those newest writes. Use only if you're sure it's the best copy you have.

**`PUT /_cluster/settings` with `transient`** — Changes a cluster-wide setting; *transient* settings are forgotten after a full cluster restart (the opposite is `persistent`). *Note:* transient settings are deprecated in newer versions; `persistent` is now recommended.

**Flood stage watermark `99%`** — Raising the "read-only" disk limit (normally 95%) so the shard can be assigned even though the disk is nearly full. It is only a short-term trick; free disk space and **restore the original value** afterwards.

**Disk threshold** — The disk-fullness limits (low / high / flood-stage watermarks) that stop Elasticsearch from filling a disk completely. *(explained in "6. Cluster Architecture" above)*

**Node repeatedly failing to start a shard** — often caused by too little disk space or memory (a program that runs out of memory crashes: "OOM", Out Of Memory).

</details>

```bash
# Most critical Elasticsearch alert: UNASSIGNED shards (data at risk)

# Check cluster health:
GET /_cluster/health
# Response: { "status": "red", "unassigned_shards": 5 }
# Red: one or more primary shards unassigned → SOME DATA UNAVAILABLE
# Yellow: replica shards unassigned → data available but not replicated

# Find which shards are unassigned and WHY:
GET /_cluster/allocation/explain
# Response explains: why can't this shard be assigned?
# Common reasons:
#   "no_valid_shard_copy": all copies of this shard are gone → DATA LOSS
#   "max_retries_exceeded": node repeatedly failed to start shard → check disk/memory
#   "node_left": the node holding the shard left the cluster → shards being reassigned
#   "allocation_decider": disk threshold exceeded → free disk space

# Force allocation (when you're sure the shard data is intact):
POST /_cluster/reroute
{
  "commands": [{
    "allocate_stale_primary": {
      "index": "products", "shard": 0, "node": "node-1",
      "accept_data_loss": true
    }
  }]
}
# WARNING: accept_data_loss: true → recent writes to this shard may be lost

# If disk is the problem: clear space, then:
PUT /_cluster/settings
{
  "transient": {
    "cluster.routing.allocation.disk.watermark.flood_stage": "99%"
  }
}
# Temporarily raise flood stage threshold to allow shard reassignment
# RESTORE the original value after fixing disk space!
```

---

## Deep Dive

### How Lucene Stores the Inverted Index on Disk

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**File and file extension** — Data on a disk is stored in files. The few letters after the dot (`.tim`, `.doc`) are the *extension*, which hints at the kind of content. Lucene uses a family of files per segment, each with a special job.

**Segment** — A sealed mini-index holding a batch of documents. *(explained in "Lucene Segment Architecture" above)*

**Stored fields (`.fdx` / `.fdt`) and `_source`** — The original document exactly as you sent it. `_source` is Elasticsearch's name for that saved copy, which is what is returned when you fetch a hit.

**Term dictionary (`.tim` / `.tip`)** — The sorted list of all terms in the segment, each pointing to its postings. It is the core of the inverted index.

**Postings list (`.doc`)** — For a term, the document IDs and how often (term frequency) it occurs. **Positions (`.pos`)** — where in each document. **Payloads (`.pay`)** — optional extra bytes stored with a position. *(postings, tf and positions explained in "The Inverted Index" above)*

**Doc values (`.dvd` / `.dvm`)** — A *column-oriented* store: for one field, the values of every document laid out together (`price` of doc1, doc2, doc3...). It is the right shape for sorting and aggregating, which need one field from many documents.

**Row-oriented vs column-oriented** — *Row*-oriented stores all fields of one record together (good for "fetch this one document"). *Column*-oriented stores all values of one field together (good for "average price across all documents").
- *Analogy:* a stack of filled-in forms (rows) versus a single sheet listing every person's age (a column).
- *Note:* the text labels the inverted index "row-oriented"; more accurately, it is a *term-to-documents* structure, a third shape built for text lookup.

**Field metadata (`.fnm`), segment info (`.si`)** — Small bookkeeping files describing the fields and the segment itself.

**Why two structures** — The inverted index answers "which documents contain this word?"; doc values answer "what is this document's price?". Each is fast at its own question.

**Fielddata** — The memory-hungry alternative for `text` fields, built in the **heap** (the JVM's working memory) at query time by un-inverting the index. That is why the chapter says "never aggregate on text fields". *(see Step-by-Step: "Diagnosing a Slow Query")*

**Compression** — Storing data in fewer bytes.
- **Delta encoding** — Store the *differences* between neighbouring numbers instead of the numbers. Document IDs [1000, 1003, 1010] become [1000, +3, +7]; small numbers need fewer bits.
- **Bit-packing** — Use only as many bits per number as needed (a number up to 7 needs 3 bits instead of 32).
- **FOR (Frame of Reference) / PFOR-DELTA** — Specific schemes combining those two ideas in blocks.
- "10-50×" — the data may shrink by a factor of 10 to 50 (an illustrative range). A **bit** is a single 0/1. Compressed postings are small enough to stay cached in memory, so searches are fast.

</details>

Lucene stores each segment as a collection of files:

```
Segment files for segment_N:
  .fdx / .fdt:  Stored fields (the original document source, for _source retrieval)
  .tim / .tip:  Term dictionary (the inverted index — terms → postings)
  .doc:         Postings list (doc IDs, term frequencies)
  .pos:         Position information (where terms appear in documents)
  .pay:         Payloads (additional per-position data)
  .dvd / .dvm:  Doc values (columnar storage for sorting/aggregations — separate from inverted index)
  .fnm:         Field metadata
  .si:          Segment info

Two data structures co-exist:
  Inverted index (row-oriented for text search):
    term → [doc_id, doc_id, doc_id, ...] (postings list)
    Optimized for: "find all documents containing 'running'"
    
  Doc values (column-oriented for aggregations):
    field → [value_for_doc1, value_for_doc2, value_for_doc3, ...]
    Optimized for: "sort results by price" or "aggregate by brand"
    NOT used for text fields (too large) → fielddata (heap-loaded) for text aggregations
    → Never aggregate on text fields (use keyword subfields with doc_values)

Compression:
  Postings lists: encoded with FOR (Frame of Reference) or PFOR-DELTA compression
  At 1M doc IDs, delta-encoded + bit-packed: compressed 10-50× vs raw
  This is why inverted indexes fit in memory: the data is highly compressed
```

### The Heap Size Problem — Why ES Needs Memory Tuning

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**JVM (Java Virtual Machine)** — The runtime that executes programs written in Java. Elasticsearch is a Java program, so it runs inside a JVM, which brings its own memory rules.

**Heap** — The memory area the JVM gives a program for its objects (the program's working data). When it fills up, the JVM runs **garbage collection**: it pauses to throw away unused objects; large heaps can cause long pauses.
- *Analogy:* a workbench: too small and you can't work; too huge and cleaning it takes ages.

**GB (gigabyte)** — About a billion bytes. **RAM** — the computer's fast working memory. The advice "heap = 50% of RAM" leaves the rest for the operating system.

**OS page cache** — The operating system keeps recently read file contents in spare RAM. Lucene reads segment files and the OS caches them, which is why leaving RAM for it is vital. *(see also "6. Cluster Architecture")*

**Pointer / reference** — A number that says where an object lives in memory (like a street address). A 64-bit system normally uses 8 bytes for each pointer.

**Compressed ordinary object pointers (CompressedOops)** — A JVM trick: since objects are aligned in memory, a 4-byte (32-bit) number can address up to about 32 GB. Below that, every reference costs 4 bytes instead of 8, saving a lot of memory. Above it, the trick is switched off and every pointer doubles in size.
- *Example:* 100 million references: 400 MB compressed vs 800 MB uncompressed.
- *Note:* the sentences "object overhead doubles" and "32 GB heap vs 31 GB" are loosely worded. The correct idea: just above the limit you lose the compression, so a 33 GB heap can hold *fewer* objects than a 31 GB one. The exact threshold is slightly under 32 GB, so 31 GB is the commonly recommended safe maximum.

**`min(31 GB, 50% of RAM)`** — Use the smaller of two numbers. With 64 GB RAM: min(31, 32) = 31.

**Heap consumers**
1. **Segment metadata** — each open segment keeps some data in the heap, so many small segments waste memory. `GET /_cat/segments?v` lists them. If a shard has more than 50 segments, `POST /index/_forcemerge?max_num_segments=1` merges them into one (a **force merge**: expensive, best on indexes that no longer change).
2. **Field data** — loading a whole text field into memory for aggregation; 1 million distinct values can need 100 MB+. *(explained in the previous section)* `indices.fielddata.memory_size_in_bytes` is a statistic: the memory it uses; alert at over 20% of heap. **Evict** means to throw it out of memory.
3. **Query cache** — remembered yes/no filter results stored as **bit vectors** (a string of 0/1, one per document). Limited by `indices.queries.cache.size: "10%"` (ten percent of heap).
4. **Shard request cache** — remembers full aggregation answers on shards that are no longer written to. The first run is slow, repeats are fast.

**Alert / monitor** — Software watches a number and notifies a human if it passes a limit.

</details>

```
Elasticsearch JVM heap:
  Minimum: 2 GB (small dev clusters)
  Maximum: 32 GB (critical threshold — see below)
  Recommended: heap = 50% of RAM (leaves rest for OS page cache)
  
  CRITICAL: Never set heap > 32 GB:
    JVM uses "compressed ordinary object pointers" (CompressedOops) for heap < 32 GB.
    CompressedOops: references use 4 bytes instead of 8 bytes.
    Heap > 32 GB: CompressedOops disabled → object overhead doubles.
    Effective usable heap: 32 GB heap at 64-bit vs 31 GB heap at 32-bit CompressedOops
    → Setting heap to 33 GB LOSES effective capacity vs 31 GB.
    
  Rule: set heap to min(31 GB, 50% of RAM).
  
Heap consumers in ES:
  1. Segment metadata: each open segment consumes heap
     Many small segments (pre-merge): excessive heap usage
     Monitor: GET /_cat/segments?v → look at count
     Alert: segments per shard > 50 → force merge: POST /index/_forcemerge?max_num_segments=1
  
  2. Field data (text aggregations): loads entire field into heap
     One "terms" aggregation on a text field with 1M unique values: 100MB+ heap
     Prevention: always use keyword fields for aggregations
     Alert: indices.fielddata.memory_size_in_bytes > 20% of heap → evict or rebuild queries
  
  3. Query cache: cached filter results (bit vectors)
     Automatic, bounded by: indices.queries.cache.size: "10%" of heap
  
  4. Shard request cache: aggregation results for read-only shards
     Automatic: first time query runs on each shard → cached → fast on repeat
```

### Vector Search — Elasticsearch as a Vector Database

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Keyword search vs semantic search** — Keyword search matches *words*. **Semantic** search matches *meaning*: "comfy jogging sneakers" can find "cushioned running shoes" although few words are shared.

**Embedding** — A list of numbers (a **vector**) produced by an AI model that captures the *meaning* of a piece of text or image. Similar meanings give vectors that are close together.
- *Analogy:* GPS coordinates for meaning: nearby coordinates = similar things.
- *Example:* "cat" and "kitten" get nearby vectors; "cat" and "tax return" do not.

**Dimensions (`dims: 1536`)** — The length of the vector: 1,536 numbers per item (a typical size for some AI models).

**Vector database / `dense_vector`** — A database field type that stores vectors and can find the *nearest* ones quickly. `dense_vector` is Elasticsearch's field type for it.

**Similarity: `cosine`** — A way to measure how close two vectors are by the angle between them: small angle = similar meaning. Other options exist (dot product, Euclidean distance).

**HNSW (Hierarchical Navigable Small World)** — A graph-based structure for **approximate** nearest neighbour search: like a multi-level road network where you take highways first and then local streets to get close to your target fast. It trades a tiny bit of accuracy for huge speed. `m: 16` = how many links each point has; `ef_construction: 100` = how thorough the search is while building the graph (more = better quality, slower build).

**`"index": true`** — Build the HNSW structure (otherwise only slow exact comparison is possible).

**kNN (k-Nearest Neighbors) search** — Find the *k* items whose vectors are closest to the query's. `"k": 10` = return 10. `num_candidates: 100` = how many promising candidates to examine per shard before choosing the best 10 (more = more accurate, slower). `query_vector` is the vector for the user's query (made by the same AI model; `[0.1, 0.2, ..., 0.9]` is shortened with `...`). The extra `filter` makes it apply only to in-stock footwear.

**Hybrid search** — Combine keyword (BM25) scores and vector scores for the best of both. `boost: 0.5` weights each half equally.

**Reciprocal Rank Fusion (RRF)** — A way to merge two ranked lists by *rank position* only, not raw scores. `score(d) = 1/(k + rank_bm25(d)) + 1/(k + rank_knn(d))`: a document near the top of either list scores well; `k` is a small constant (e.g. 60) that softens the effect of the top ranks. Because ranks are comparable even when scores are not, no weight-tuning is needed.
- *Note:* the sample query shown actually mixes the two with `boost` values (weighted score addition). RRF itself is requested in newer versions with the `rank`/`retriever` options, so the formula is a description of the idea.

**"Lexical" vs "semantic"** — Lexical = about the exact words; semantic = about meaning.

**ES 8.0** — Elasticsearch version 8, the version that introduced native kNN search.

</details>

Since ES 8.0, Elasticsearch supports dense vector fields for semantic search:

```json
PUT /products-semantic
{
  "mappings": {
    "properties": {
      "title": { "type": "text" },
      "embedding": {
        "type": "dense_vector",
        "dims": 1536,                          
        "index": true,
        "similarity": "cosine",
        "index_options": {
          "type": "hnsw",
          "m": 16,
          "ef_construction": 100
        }
      }
    }
  }
}
```

```json
// kNN (k-Nearest Neighbor) search: find documents semantically similar to query
POST /products-semantic/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.1, 0.2, ..., 0.9],  // 1536-dim embedding of "comfortable running shoes"
    "k": 10,
    "num_candidates": 100
  },
  "query": {
    "bool": {
      "filter": [
        { "term": { "category": "footwear" } },
        { "term": { "is_in_stock": true } }
      ]
    }
  }
}
```

**Hybrid search (BM25 + vector):**
```json
POST /products/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "title": {
              "query": "running shoes",
              "boost": 0.5
            }
          }
        }
      ]
    }
  },
  "knn": {
    "field": "embedding",
    "query_vector": [...],
    "k": 20,
    "num_candidates": 100,
    "boost": 0.5
  }
}
// Reciprocal Rank Fusion (RRF) for hybrid: combines BM25 rank + kNN rank:
// score(d) = 1/(k + rank_bm25(d)) + 1/(k + rank_knn(d))
// Blends lexical and semantic relevance without needing to tune weights
```

---

## Real-World Example

### Wikipedia Search — Elasticsearch at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Wikipedia / CirrusSearch** — Wikipedia is the free online encyclopedia. *CirrusSearch* is the name of the search system it runs on Elasticsearch.
- *Note:* the traffic and configuration numbers here (500M visitors, "6 primary shards, 2 replicas") are approximate/illustrative, so treat them as examples of scale.

**Monthly visitors / peak** — "500M+" = more than 500 million. *Peak* = the busiest moment (for example during breaking news).

**Fuzzy search, transliteration, synonyms, misspellings** — Fuzzy search tolerates typos. *Transliteration* writes words from one alphabet in another (Arabic "محمد" -> "Muhammad"). *Synonyms* are different words with the same meaning. A *language-specific configuration* (an analyzer tuned per language) is needed because stemming and word-splitting rules differ per language.

**Template and structured markup** — Wikipedia pages contain *templates*: boxes with labelled fields (such as a city infobox with population). Storing these fields separately allows structured searches ("population > 1M") in addition to text search.

**Namespace** — A section of the site for a type of page: Main (articles), Talk (discussions), User, Template. **Deduplication** here means preferring the Main article when similar hits appear in several namespaces.

**Searches per second / RPS (Requests Per Second)** — "10,000+ searches/second" is the load.

**Primary shards, replicas, coordinating nodes, query fan-out** — Shards = slices, replicas = backup copies (here "3 total copies"), coordinating nodes receive searches and fan them out to shards. *(all explained in "3. Sharding Strategy" and "6. Cluster Architecture" above)*

**`track_total_hits: false` (or a number)** — Don't count every match; stop counting at 10,000 and show "10,000+". Exact counts across billions of documents are expensive. *(explained in "4. Query DSL" above)*

**Pagination, deep pagination, cursor** — *Pagination* shows results in pages. *Deep* pagination jumps to a very late page (page 5,000), which is expensive because the system must still compute everything before it. A *cursor* is a bookmark ("continue after this item"), so no recomputation is needed.

**Scroll API vs `search_after`** — *Scroll* keeps a snapshot of a search open on the server so you can read all results in batches. `search_after` passes the sort values of the last item seen and asks for items after it.
- *Note:* the text says scroll was deprecated in 7.x. More accurately, since 7.10 it is no longer *recommended* for deep pagination (use `search_after` with a **point-in-time**, a consistent snapshot), but it is still available for bulk exports.

**p99 (99th percentile latency)** — Sort all response times from fastest to slowest: p99 is the time that 99% of requests beat. It shows the "slow tail" that unlucky users feel, which an average hides.
- *Example:* if p99 is 300 ms, 1 in 100 requests takes longer than 300 ms.

**Warming queries / shard rollover** — Running a few typical searches on a new copy of a shard *before* real users hit it, so its caches are filled (it is "warm", not "cold"). Otherwise the first real users see slow responses and p99 spikes. (*Rollover* here means moving traffic onto new replicas.)

</details>

Wikipedia serves 500M+ monthly visitors. Their search infrastructure (CirrusSearch) uses Elasticsearch with some unique design decisions:

**Fuzzy search for typos (critical for global user base):**
Wikipedia uses a custom fuzzy matching approach that handles: transliterations (Arabic → Latin), multi-language synonyms, and common misspellings. The search index contains 300+ language-specific configurations.

**Template parameter:** Wikipedia articles contain templates (structured markup). The search index stores both the rendered text (for full-text search) and the template data (for structured querying). A search for "city population > 1M" can filter by structured template data.

**Deduplication across namespaces:** Wikipedia has multiple namespaces (Main, Talk, User, Template). Search results are deduplicated to prefer Main namespace articles, with other namespaces available via advanced search.

**Performance:** Wikipedia's ES cluster processes 10,000+ searches/second at peak (during breaking news events). They use: 6 primary shards per language index, 2 replicas (3 total copies), coordinating nodes to handle query fanout.

**Lessons from Wikipedia:**
1. Use `track_total_hits: false` (or a number like 10000) in production — counting exact hits across billions of documents is expensive. Return "10,000+" instead of the exact count.
2. Scroll API was deprecated in ES 7.x for deep pagination. Use `search_after` with a sort key for cursor-based pagination.
3. Warming queries on new replica shards before traffic is sent reduces p99 spikes on shard rollover.

---

## Failure Scenarios

### Scenario 1: Mapping Explosion Kills the Cluster

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A story of how a system breaks, used to learn what to avoid.

**Multi-tenant SaaS** — *SaaS* (Software as a Service) is software rented over the internet. *Multi-tenant* means many customers (*tenants*) share one installation, each seeing only their own data.
- *Analogy:* an apartment building: shared structure, separate flats.

**Dynamic field / dynamic mapping** — Fields created automatically when a new field name is seen. *(explained in "2. Index Design" above)*

**Cluster state and its synchronisation** — Every field's definition is kept in the cluster state, which the master sends to every node on every change. Bigger state = more data to send and keep in memory. *(explained in "6. Cluster Architecture" above)*

**Master node / OOM / master election** — The master manages the cluster state. If it runs out of memory (**OOM**) it crashes; another node is elected, inherits the same huge state, and crashes too: a **cascading failure** (one failure causing the next).

**`50,000 mappings = 200 MB`, `60% of time`** — Illustrative numbers: 4 KB (thousand bytes) of metadata per field; "60% of its time" means the master spends most of its effort copying state instead of doing other work, so other requests **queue** (wait in line).
- *Note:* Elasticsearch has a safety limit, `index.mapping.total_fields.limit` (default 1,000 fields per index), that would block this long before 100,000. The story assumes that limit was raised or removed.

**Root cause** — The original reason behind a problem (not just the visible symptom). **Governance** = rules about who may add what.

**`"dynamic": "strict"`** — Reject unknown fields. *(explained in "2. Index Design" above)*

**Flat attributes / `nested`** — Use one fixed field `attributes` containing a list of `{key, value}` pairs rather than a new field per attribute name, so the mapping never grows. `nested` keeps each pair together. *(explained in "2. Index Design" above)*

**JSON string stored but not indexed** — Save the free-form data as text only (it is returned in `_source` but can't be searched).

**Recovery steps** — Stop writes (so nothing new is added); create a new index with a strict mapping; `POST /_reindex` to copy documents (documents move, but the old field definitions do not); swap the alias (point the nickname at the new index); delete the old index to shrink the cluster state. **Maintenance window** = a planned time slot when downtime is acceptable.

</details>

```
Scenario: Multi-tenant SaaS platform. Each tenant can add custom attributes to records.
Developer decision: store custom attributes as dynamic fields in Elasticsearch.
  
  Tenant A: { "attribute_color": "red", "attribute_size": "L" }
  Tenant B: { "attribute_material": "cotton", "attribute_fit": "slim" }
  Tenant C: { "attribute_wash": "cold", "attribute_ironing": "low" }
  ...
  
  After 1000 tenants with 10 attributes each: 10,000 dynamic field mappings.
  Each mapping: metadata in cluster state (stored on master nodes, synchronized to all nodes).
  
  At 50,000 mappings: cluster state = 200 MB.
  Each state update (new document with new field): synchronize 200 MB to all nodes.
  Master node: spends 60% of time synchronizing cluster state → other operations queue.
  
  At 100,000 mappings: master node OOM → master election → new master OOM → cluster down.

Root cause:
  "dynamic": true (default) → auto-creates mappings for every new field.
  No governance over tenant-created attributes.

Fix:
  1. Set "dynamic": "strict" on the index → reject documents with unknown fields.
  2. Use a flat "attributes" field:
     { "attributes": [{"key": "color", "value": "red"}, {"key": "size", "value": "L"}] }
     Nested type: fixed schema, unlimited values.
  3. Or: store custom attributes as a JSON string (not indexed, not searchable,
         but returned in _source) + index only the common attributes.
  
Recovery (after mapping explosion):
  1. Stop all writes to the index.
  2. Create a new index with "dynamic": "strict" and correct mapping.
  3. Reindex: POST /_reindex (copies documents, not mappings).
  4. Swap alias.
  5. Reduce cluster state by deleting the old index.
  
  At 100,000 mappings, reindex may take hours → plan for maintenance window.
```

### Scenario 2: Hot Shard — One Shard Handles All Traffic

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RPS (Requests Per Second)** — How many requests arrive each second. "10,000 RPS" = ten thousand searches per second.

**Shard and routing** — A shard is a slice of an index; *routing* is the rule that decides which shard receives a document: `hash(document_id) % 5`, i.e. scramble the ID into a number and take the remainder after dividing by 5. *(explained in "3. Sharding Strategy" above)*

**Balanced load / hot shard** — Ideal: each shard handles an equal share (10,000 / 5 = 2,000 RPS). A hot shard handles far more (4,000), so its node's **CPU** (processor) hits 90% while others idle at 20%.
- *Analogy:* one checkout lane with a huge queue while the others are empty.

**CPU %** — The percentage of the processor's capacity in use. Near 100% means no spare capacity: requests slow down.

**`category="Electronics"` filter** — A condition restricting to one product category.
- *Note:* with default routing, documents are spread by their ID, not by category, so Electronics products would normally be spread over all shards and every search visits every shard. The scenario's story (all Electronics on shard 0) is only realistic if routing was customised by category, so read it as an illustration.

**Diagnosis commands** — `GET /_cat/nodes?v&s=cpu:desc` lists nodes in a table (`v` = with headings) sorted (`s=`) by CPU, highest first; `&` separates several options in one URL. `GET /_cat/shards/products?v` shows which node holds each shard.

**Custom routing: `POST /products/_doc/prod123?routing=electronics`** — Adds a document with ID `prod123` and tells Elasticsearch to hash `electronics` instead of the ID to choose the shard. All documents with the same routing value go to one shard (good for fast single-shard queries, bad for evenness). The text itself notes that this does not solve a *query* hotspot.

**Fix options**
- *Dedicated index* (`products-electronics`, 10 shards) for the hot category. Queries for it are split across more shards.
- *Add nodes + rebalance* — `cluster.routing.rebalance.enable: "all"` lets Elasticsearch move shards of all kinds to even things out. *Split* creates more shards from existing ones. *(see "3. Sharding Strategy")*
- *Cache popular queries* in **Redis** (a very fast in-memory data store used as a cache) for 30 seconds: repeated identical searches are answered from memory, reducing load. A *cache* is a quick-access copy of results. **Query pattern analysis** means examining which queries are the most frequent.

</details>

```
Product search index: 5 shards. Search traffic: 10,000 RPS.
Routing: default (hash(document_id) % 5).
Expected: 2,000 RPS per shard (balanced).

Actual: 
  Shard 0: 4,000 RPS → node-1 CPU: 90%
  Shard 1: 1,000 RPS → node-2 CPU: 20%
  Shard 2: 2,000 RPS → node-3 CPU: 40%
  Shard 3: 2,000 RPS → node-4 CPU: 40%
  Shard 4: 1,000 RPS → node-5 CPU: 20%

Query analysis: 40% of all queries filter on category="Electronics".
All Electronics products: share the same shard (bad luck with hash distribution).
Queries filtered to "Electronics" must search shard 0 (where all Electronics docs live).

Diagnosis:
  GET /_cat/nodes?v&s=cpu:desc  → node-1 at 90% CPU, others < 40%
  GET /_cat/shards/products?v   → shard 0 on node-1
  Query pattern analysis: 40% queries filter category=Electronics → shard 0

Fix options:
  1. Custom routing by category (spread Electronics across all shards):
     POST /products/_doc/prod123?routing=electronics
     → All Electronics documents deliberately spread across routing hash("electronics")
     → But: routing="electronics" → all Electronics queries still go to one shard
     → Doesn't fix the query hot shard, only the data distribution hot shard.
  
  2. Replicate hot shard more:
     For the hot category: create a separate index "products-electronics" with 10 shards.
     Route Electronics category queries to this index.
     Other categories: main products index (5 shards).
  
  3. Add more nodes + force rebalance:
     If data hot shard: adding more shards (split operation) distributes documents.
     cluster.routing.rebalance.enable: "all"  → Elasticsearch rebalances automatically.
  
  4. Cache popular queries:
     "category=Electronics, price < $1000, sort by rating" → very popular query.
     Cache result in Redis for 30 seconds.
     Serves 90% of repetitive queries from cache → reduces ES load for that shard.
```

---

## Performance Considerations

### Query Optimization — Specific Numbers

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RPS / load** — Requests per second. "At 10,000 RPS" describes how busy the system is. **Average query time** is a mean; not as informative as percentiles like p99, but easy to compare.

**Query context vs filter context** — In *query* context each match is scored (relevance). In *filter* context it's only yes/no, which is cheaper. *(explained in "4. Query DSL" above)* In the example: ~15 ms with scoring vs ~3 ms without (5× faster, "5×" meaning five times).
- *Note:* numbers here are typical, illustrative figures, not guarantees.

**Roaring bitmap** — A smart compressed format for a set of document IDs, storing them as bits and switching strategy by density, so it is small and combining sets (AND / OR) is very fast. Filter results are cached in this format per shard. *Cache hit* = the answer was found in the cache (0.5 ms), *miss* = it had to be computed (10 ms).
- *Note:* only filters used often enough are cached; the speed-up is not automatic for every filter.

**`term` / `range` / `bool` filters** — Exact-match, range, and combined conditions (`is_in_stock`, `category`, `price_range`). *(explained in "4. Query DSL")*

**Aggregation on keyword vs text** — Counting per value is fast on `keyword` (**doc values**: disk-based column data, no heap load, ~2 ms) and slow on `text` (**fielddata**: loaded into heap, ~200 ms, can run out of memory). *(explained in Deep Dive)* "100× slower" = 200 ms vs 2 ms.

**Pagination: `from/size`, `search_after`, `scroll`** — *from/size* pages by position; `from=50000` makes each of 5 shards produce its first 50,000 hits, the coordinator then merges 5 × 50,000 = 250,000 candidates to throw away all but 20: wasteful. *search_after* passes the sort values of the last row seen: `{ "search_after": [last_score, last_id], "sort": [...] }` ("start after this position") so cost doesn't grow with depth. *scroll* keeps a **context** (an open snapshot) per shard which uses heap: 1,000 sessions × 5 shards = 5,000 contexts.
- *Example (infinite scroll):* each time the user reaches the bottom, send the sort values of the last item and get the next 20.

**Shard count vs query time (fan-out)** — Every search goes to every shard and the coordinator merges. More shards = more network round trips and more partial results to merge (5 × 10 = 50 vs 50 × 10 = 500). At high **concurrency** (many requests at once), 100 queries × 50 shards = 5,000 shard-level queries at once vs 500: ten times more internal work. *(shards and fan-out explained in "3. Sharding Strategy")*

**`~3ms extra`** — about three milliseconds added.

**`×` and `=`** — multiplication and equals, as in school arithmetic.

</details>

```
At 10,000 RPS search load:

Filter vs query context:
  Query context (scoring):    ~15ms average query time
  Filter context (no scoring): ~3ms average query time (5× faster)
  Reason: filter results are cached as bit vectors (roaring bitmap) per shard.
          First query: ~10ms. Subsequent identical filter: ~0.5ms (cache hit).
  
  Rule: use filter context for everything that doesn't affect ranking.
        move all term/range/bool filters for is_in_stock, category, price_range to filter context.

Aggregations on keyword vs text:
  "terms" agg on keyword field: ~2ms (doc values, columnar, no heap load)
  "terms" agg on text field (fielddata): ~200ms + loads field into heap
  → 100× slower + OOM risk for text field aggregations

Search after vs scroll vs from/size:
  from/size: default. Works for small offsets (from < 10000).
  from=50000: ES must retrieve 50000 docs × all shards → sort globally → return page 50000.
  At from=50000 with 5 shards: 250,000 docs sorted → take 20 → 250K wasted effort.
  
  search_after: cursor-based. Always fast regardless of depth.
    GET /products/_search { "search_after": [last_score, last_id], "sort": [...] }
    ES: starts from the cursor position → no deep page overhead.
    Use for: infinite scroll, API pagination with cursor tokens.
  
  scroll: deprecated. Created a "scroll context" that consumes heap on every shard.
    At 1000 concurrent scroll sessions × 5 shards: 5000 open scroll contexts → OOM.

Shard count vs query time:
  Query fanout: query goes to ALL shards → results merged.
  5 shards: 5 network round trips → merge 5×10 results = 50 intermediate results.
  50 shards: 50 network round trips → merge 50×10 results = 500 intermediate results.
  50 shard overhead: ~3ms extra vs 5 shards for identical data.
  
  Over-sharding compounds with high concurrency:
    100 concurrent queries × 50 shards = 5000 shard-level queries simultaneously.
    100 concurrent queries × 5 shards = 500 shard-level queries simultaneously.
    10× more internal load from over-sharding.
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice in which getting one benefit costs you another. There is rarely a "best" tool: only the best one for your situation.

**Table columns** — *Strengths* (what it's good at), *Weaknesses*, *Best For* (the situation it suits).

**Elasticsearch row** — Full-text search, **aggregations** (counting and grouping), **fuzzy** matching (typo tolerance) and **vector** search. Costs: **operational complexity** (it takes real effort to run), money, and **eventual sync** (the search copy lags a moment behind the real database; "eventual" means it becomes correct after a short delay).

**PostgreSQL FTS** — **ACID** = a guarantee package for database transactions (Atomic: all or nothing; Consistent: rules always hold; Isolated: concurrent users don't interfere; Durable: saved changes survive crashes). Because search lives in the *same* database, there's no **sync lag** (no delay between data and search copy). Weakness: slower at big scale, fewer features (no typo tolerance by default).

**pgvector** — Vector similarity search inside PostgreSQL. Good for semantic search without a new system; limited scale and no full-text features compared with Elasticsearch.

**Meilisearch** — Easy to set up, typo-tolerant, fast; fewer aggregations and smaller scale; good for **SaaS product search** under about 100 million documents.

**Typesense** — Fast, simple API, supports **multi-tenant** use (many customers on one installation); a younger ecosystem (fewer add-ons and community help).

**Solr** — An older, mature search server also built on Lucene. Good if a team already has Solr expertise (**legacy** = older systems still in use); less active than Elasticsearch.

**ES Deployment table**
- **Self-managed (Kubernetes)** — you run it yourself on a Kubernetes cluster. Cheapest infrastructure, but most work. *(Kubernetes: explained in "Prerequisites" above)*
- **Elastic Cloud (ESS)** — the company behind Elasticsearch runs it for you; costs more, little operational work. (ESS = Elasticsearch Service.)
- **Amazon OpenSearch** — Amazon Web Services' managed service based on a fork (a separate copy that went its own way) of Elasticsearch; good if you're already using AWS (**AWS**: Amazon's cloud computing platform).
- **Elastic APM + SIEM** — *APM* (Application Performance Monitoring) watches how fast your software runs; *SIEM* (Security Information and Event Management) collects security logs to detect attacks. Together they make a **full observability stack** (tools to see inside running systems).

**Ops complexity / cost** — *Ops* = operations: the effort to keep a system running. "Low/Medium/High" are relative ratings.

**JVM tuning** — Elasticsearch runs on Java, so adjusting Java memory settings is part of operating it. *(explained in Deep Dive)*

</details>

| Approach | Strengths | Weaknesses | Best For |
|----------|-----------|------------|----------|
| Elasticsearch | Full-text, aggregations, fuzzy, vector | Operational complexity, cost, eventual sync | Complex search, analytics, logs |
| PostgreSQL FTS | ACID, same DB as data, no sync lag | Slower at scale, limited features (no fuzzy by default) | Simple search on small datasets |
| pgvector | Semantic/vector search, in PostgreSQL | No full-text features, limited scale vs ES | Semantic search in Postgres-centric stack |
| Meilisearch | Easy setup, typo-tolerant, fast | Limited aggregations, smaller scale | SaaS product search, < 100M docs |
| Typesense | Fast, multi-tenant, simple API | Younger ecosystem | Small-medium product catalogs |
| Solr | Mature, Lucene-based | Complex, less active than ES | Legacy systems, large Solr expertise |

| ES Deployment | Cost | Ops Complexity | Best For |
|---------------|------|----------------|----------|
| Self-managed (Kubernetes) | Low infra cost | High | Full control, cost-sensitive |
| Elastic Cloud (ESS) | High | Low | Teams without ES ops expertise |
| Amazon OpenSearch | Medium | Medium | AWS-centric, managed |
| Elastic APM + SIEM | Bundled | Low | Full observability stack |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system real users depend on (as opposed to your own test setup). "Production considerations" = things that matter when real traffic and money are involved.

**`"dynamic": "strict"`** — Reject unknown fields so the mapping can never grow by accident. Reason: **mapping explosion** (too many fields in the cluster state) can crash the master with OOM (out of memory). Good side effect: bugs in **producers** (programs that send data in) show up immediately as errors. *(explained in "2. Index Design" and "Scenario 1")*

**Heap, page cache, `mmap`** — Give the JVM at most about 31 GB and leave half the RAM for the OS page cache. **`mmap`** (memory mapping) is an operating-system feature that makes a file appear as if it were part of memory; Lucene uses it to read segment files, and the OS keeps hot parts in RAM. Take RAM away from the OS and reads fall back to the much slower disk. *(explained in Deep Dive: "The Heap Size Problem")*

**Alias** — A nickname for an index. Always point clients to the alias so you can reindex with no downtime. *(explained in "3. Sharding Strategy")*

**Shards per node and "20-25 shards per GB of heap"** — A rule of thumb for how many shards a node can handle without bookkeeping crowding out the heap: 30 GB heap × 20–25 = 600–750 shards. *(Elastic's own guidance is "no more than 20 shards per GB of heap".)* Slow **recovery** means slow rebuilding of shards after a node restarts.

**Filter context cached as roaring bitmap** — Filter results are cached in a compact bit format; the text says identical filters become **`O(1)`** lookups (constant time: the same time however big the data is, a simplification). In `must` (query) context they are scored and not cached. "50–80% lower latency" (**latency** = how long a request takes) is a typical gain for **faceted search** (filter-panel) workloads. *(see "Query Optimization")*

**Never aggregate on `text` fields / fielddata** — Counting by a text field loads it into the heap; one big aggregation can crash a **data node** (a node that stores shards). Use `keyword` fields. *(explained in Deep Dive)*

</details>

1. **Set `"dynamic": "strict"` on all production indices.** Dynamic mapping is a mapping explosion waiting to happen. Reject unexpected fields at indexing time — this surfaces bugs in producers immediately rather than silently growing cluster state until the master OOM crashes the cluster.
2. **Set heap to ≤ 31 GB (never exceed 32 GB) and leave 50% of RAM for OS page cache.** The OS page cache is what makes Elasticsearch fast — Lucene reads segments via `mmap` and the OS keeps frequently accessed files in memory. Reducing page cache by giving too much RAM to the JVM heap makes segment reads go to disk.
3. **Alias every index.** Never point client applications directly at `products-v1`. Use the alias `products`. This is the only way to do zero-downtime reindexing when you need to change mappings or shard count.
4. **Monitor shard count per node, not just total shards.** The practical rule: 20-25 shards per GB of heap. A node with 30 GB heap should not host more than ~600-750 shards. Exceeding this causes excessive shard metadata overhead and slower recovery times.
5. **Use `filter` context for all non-scoring conditions.** Every condition in `filter` context is cached as a roaring bitmap after the first execution — identical filter conditions become O(1) lookups. The same condition in `must` (query) context is never cached. This single change can reduce query latency by 50-80% for faceted search workloads.
6. **Never run aggregations on `text` fields.** Use keyword subfields or dedicated `keyword` mappings for any field you aggregate on. Text field aggregations require loading fielddata into heap — one large aggregation can OOM the data node.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Indexing everything as `text`** — Fields such as `status`, `category`, `user_id`, `product_id` are exact labels, not prose, so they should be `keyword` (no word-splitting). As `text` they waste space, need fielddata for counting, and aren't ideal for exact `term` lookups. *(text vs keyword explained in "2. Index Design")*
- *Note:* the sentence "for each character n-gram" is a slight inaccuracy: `text` fields are split into *words* by default; n-grams only appear if you configure an n-gram analyzer.

**Bulk indexing / bulk load** — Adding a huge number of documents in one go using batches (the `_bulk` API) instead of one at a time.

**Replicas and `number_of_replicas: 0`** — With 1 replica every write is performed twice (primary + replica). Setting replicas to 0 during the big load doubles speed; afterwards `PUT /products/_settings {"number_of_replicas": 1}` re-creates the copies in the background. **Risk:** with 0 replicas, a node failure during the load loses data, so be sure you can reload.

**`scroll` and `search_after`** — Scroll holds a server-side snapshot per shard (memory heavy); `search_after` is cursor-based. *(explained in "Wikipedia Search" and "Query Optimization")* *Note:* scroll is "not recommended for deep pagination" since 7.10, not removed.

**Production-size test data** — A small test index (10,000 documents) hides problems that show up with 100 million: slow queries, memory use in aggregations, shard placement, merge speed. **Scale** changes behaviour. 

</details>

1. **Indexing everything as `text` fields.** Fields like `status`, `category`, `user_id`, `product_id` should be `keyword` (no analysis). Indexing them as `text` wastes space (inverted index entries for each character n-gram), slows aggregations (requires fielddata), and prevents exact-match queries from using the more efficient `term` filter.
2. **Not setting `number_of_replicas: 0` during initial bulk indexing.** During bulk load of 100M documents: with 1 replica, every write happens twice (primary + replica). Setting replicas to 0 during load → 2× faster indexing. Restore replicas after: `PUT /products/_settings {"number_of_replicas": 1}`. ES then creates replicas in the background.
3. **Using `scroll` API for deep pagination in new systems.** Scroll was deprecated in ES 7.10. `search_after` with a stable sort is the correct approach. Scroll holds open contexts on every shard — at scale, this causes OOM.
4. **Not testing with production-size datasets.** A 10,000-document test index behaves nothing like a 100M-document production index. Query times, aggregation memory, shard allocation behavior, and merge performance all change dramatically with scale.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**One index per tenant** — *Tenant* = a customer in a multi-tenant system. Creating `tenant_a_products`, `tenant_b_products`... for 10,000 tenants × 5 shards = 50,000 shards, each carrying bookkeeping in the heap and in cluster state, so management overhead overwhelms the cluster. Better: a single shared index with a `tenant_id` field, and **filter on `tenant_id` in every query** (never forget it: otherwise one customer sees another's data). *(multi-tenant explained in "Scenario 1")*

**`refresh_interval` and bulk indexing** — Every refresh turns the write buffer into a new segment. At 50,000 documents per second with 1 refresh per second you create lots of small segments; merges can't keep up, segment count rises, heap fills, OOM. For bulk jobs set `refresh_interval: -1` (off) or `30s` and refresh manually afterwards. *(explained in "Lucene Segment Architecture")*

**`_source` and its filtering** — `_source` is the stored original JSON returned with every hit. Large fields make every response heavy. `_source_includes` / `_source_excludes` choose which fields to return. Better: keep big files in **S3** (Amazon's cloud file storage) and index only searchable fields plus a reference (a *pointer* such as a URL or ID) to the file. **Binary fields** hold raw non-text data like images.

**Index rollover and ILM** — A product catalogue grows from 1 GB to 500 GB; with 5 shards that's 100 GB per shard, so queries, merges and recovery are slow. Plan ahead with ILM rollover (new index automatically at a size limit) or an annual reindex into an index with more shards. *(explained in "7. ILM")* **Recovery** = rebuilding a shard on a node.

**Docs/second** — Documents per second: the speed of writes.

</details>

1. **One shard per service / one index per tenant.** Multi-tenant systems sometimes create per-tenant indices (tenant_a_products, tenant_b_products, ...). With 10,000 tenants: 10,000 indices × 5 shards = 50,000 shards → cluster management overhead kills performance. Use a single index with a `tenant_id` field + filter on tenant_id in every query.
2. **Setting `refresh_interval: 1s` (or leaving default) for bulk indexing jobs.** Each refresh creates a new segment. Bulk indexing at 50,000 docs/second × 1 refresh/second = many small segments per second → merge struggles to keep up → segment count grows → heap pressure → OOM. During bulk indexing: set `refresh_interval: -1` (disable) or `30s`. Refresh manually after the load.
3. **Over-relying on `_source` for large fields.** `_source` stores the original JSON. If it contains large binary fields or lengthy content, every hit returns the full source. Use `_source_includes` / `_source_excludes` to return only needed fields. Better: store large content in S3, index only searchable metadata in ES, return a reference.
4. **Not planning for index rollover before launch.** A product catalog index at launch: 5 shards, 1 GB. At 3 years of growth: 500 GB, 5 shards → 100 GB per shard → queries slow (large shard = slow merge, slow recovery). Planned rollover: use ILM with rollover, or annual reindex to a new index with updated shard count.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a system's design, like a bad smell in a kitchen: not proof of failure but a hint that trouble is likely.

**No alias on production indices** — Without the nickname, you can't swap to a new index without clients being updated, so reindexing needs downtime or tricky coordination. *(explained in "3. Sharding Strategy")*

**`"dynamic": true`** — The default: new fields are auto-created, risking mapping explosion. *(explained in "2. Index Design")*

**"Safe large number" of shards** — e.g. 50 shards for 1 GB of data: each shard carries fixed overhead and every search visits all of them, so it's slower and wastes heap. *(over-sharding explained in "3. Sharding Strategy")*

**Aggregations on `text` fields** — Needs fielddata in the heap, risking OOM. *(explained in Deep Dive)*

**`from`/`size` deep pagination (from > 10,000)** — The cost of each page grows with depth: "quadratic" growth means that doubling the depth roughly quadruples the total work when you read page after page (each page costs more than the last). Elasticsearch also refuses `from + size` above 10,000 by default.

**Elasticsearch as the primary data store** — Using it as the only place data lives. It has no **ACID** guarantees (reliable all-or-nothing transactions), can lose data in a failure like split-brain, and has no **2PC (two-phase commit)**: a protocol that makes changes in two separate systems either both happen or both don't. So business transactions spanning your database and Elasticsearch can't be done atomically. Keep a real database as the source of truth.

**2 master-eligible nodes** — With 2 voters a majority is 2, so losing either node leaves no majority and no new master can be elected. With 3 you can lose 1. *(quorum explained in "6. Cluster Architecture")*

</details>

- **No alias on production indices** → reindexing requires downtime or complex coordination
- **`"dynamic": true` (default) in production** → mapping explosion risk
- **Shard count set to a "safe large number" (50 shards for 1 GB of data)** → over-sharding, slower queries, excessive heap
- **Aggregations on `text` fields** → fielddata OOM risk
- **`from`/`size` deep pagination (from > 10,000)** → quadratic CPU cost at depth
- **Elasticsearch as the primary data store (not a read model)** → data loss on cluster failure (no ACID), no 2PC with business transactions
- **2 master-eligible nodes (not 3)** → no quorum majority possible during one-node failure → cluster cannot elect master

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Operationally expensive** — Costs a lot of human effort to keep running (monitoring, upgrades, tuning), not just money for computers. A Principal Engineer weighs this "cost of ownership" against the benefit.

**Faceted search with aggregations** — Filter panels with live counts (brand: Nike (120)...). Elasticsearch calculates them with aggregations at query time, so counts always match the current search. *(explained in "4. Query DSL" above)*

**Log aggregation and analytics (Kibana / ELK stack)** — Collecting log messages from many programs into one searchable place and charting them. Elasticsearch stores them; **Kibana** is the web dashboard; **ELK** = Elasticsearch + Logstash + Kibana. *(explained in "8. Keeping Elasticsearch in Sync")*

**Near-real-time semantic/vector search with hybrid ranking** — Searching by meaning (vectors) mixed with keyword scoring, with new documents searchable within about a second. *(explained in "Vector Search")*

**`LIKE`-based search** — Slow pattern matching in SQL. For small data, a database's built-in search is enough. *(explained in "Why This Matters")*

**PostgreSQL FTS: `tsvector`, GIN index** — `tsvector` is PostgreSQL's data type that stores a document as a list of normalised words with positions. A **GIN (Generalized Inverted Index)** is PostgreSQL's built-in *inverted index*, the same idea as in Lucene. So PostgreSQL can answer millions of documents in under 100 ms without a separate system.

**Exact-match lookups** — Finding a row by an exact value (like user ID 42). A normal database index (B-tree) does this faster than a search engine. *(B-Tree explained in "Prerequisites" above)*

**Meilisearch / Typesense and "no JVM tuning"** — Simpler search engines not written in Java, so you needn't tune JVM memory. *(explained in "Importance" and "Trade-offs")*

**Is Elasticsearch the source of truth?** — The *source of truth* is the one authoritative copy of data. Elasticsearch should **not** be it: it can lose data in split-brain, has no **distributed transactions** (a change spanning several systems that is guaranteed to happen everywhere or nowhere) and no **ACID** guarantees (reliable database transactions: all-or-nothing, consistent, isolated, durable). It is a **read model** that can be **rebuilt** from the primary database. *(read model: see "Prerequisites")*

**Sync lag SLA** — *Lag* = the delay before a change appears in search. An **SLA** (Service Level Agreement) is a promise about service quality, such as "searchable within 2 seconds". It's about 1 s refresh + ~100 ms Kafka **consumer lag** (the delay before the consumer program picks up a message). **Inventory/stock availability** needs exact, current data, so query the real database for it.

**Who manages the cluster?** — Running Elasticsearch needs: **JVM heap monitoring**, **shard rebalancing** (moving shards to even out load), **ILM policy management** (lifecycle rules), **security patching** (installing fixes for vulnerabilities), **snapshot scheduling** (regular backups) and **capacity planning** (predicting how much hardware you'll need). Without expertise, use a **managed service** (the vendor runs it): **Elastic Cloud** or **OpenSearch Service**.

**Disaster recovery (DR)** — The plan for restoring service after a catastrophic failure.

**Snapshot** — A backup of an index or cluster, stored cheaply in **S3 / GCS** (Amazon's and Google's cloud file storage). "Scheduled every hour" means at worst you lose an hour... but if Kafka kept the messages, you can **replay** them (re-read old messages and apply them again) to catch up.

**Kafka retention** — How long Kafka keeps messages (e.g. 7 days). Worst case (no recent snapshot): replay 7 days of events, which is slow. Best strategy: **snapshot + replay only the events since the snapshot**. *(Kafka explained in "8. Keeping Elasticsearch in Sync")*

</details>

Elasticsearch is powerful and operationally expensive. The Principal Engineer's job is to use it where it provides unique value and avoid it where simpler tools suffice.

**When Elasticsearch is worth the complexity:**
- Full-text search with relevance ranking across millions to billions of documents
- Faceted search with aggregations (facet counts update in real time)
- Log aggregation and analytics (Kibana/ELK stack)
- Near-real-time semantic/vector search with hybrid ranking

**When it is NOT worth the complexity:**
- Simple LIKE-based search on a small dataset: PostgreSQL FTS (`tsvector`, GIN index) handles millions of documents with sub-100ms queries
- Exact-match lookups: a database index is always faster
- < 1M documents, single-field search: Meilisearch or Typesense are simpler, cheaper, and require no JVM tuning

**The Principal Engineer's Elasticsearch questions:**

1. **Is Elasticsearch the source of truth?** It must not be. Elasticsearch can lose data in split-brain scenarios, doesn't support distributed transactions, and has no ACID guarantees. The source of truth is the primary database. ES is a read model — it can always be rebuilt from the primary store.

2. **What is the sync lag SLA?** At 1-second `refresh_interval` + Kafka consumer lag (~100ms): new documents are searchable within 1-2 seconds. Is this acceptable for the use case? For a product catalog: yes. For stock availability: probably not (use the database directly for inventory checks).

3. **Who manages the Elasticsearch cluster?** A 3-node Elasticsearch cluster is not "set it and forget it." It requires: JVM heap monitoring, shard rebalancing, ILM policy management, security patching, snapshot scheduling, and capacity planning. A team without dedicated Elasticsearch expertise should use a managed service (Elastic Cloud, OpenSearch Service).

4. **What is the disaster recovery plan?** Elasticsearch snapshots: scheduled to S3/GCS every hour. On cluster failure: restore from snapshot + replay 1 hour of Kafka events to rebuild. If Kafka retention is 7 days: worst case restore = 7-day replay (expensive). Snapshot + incremental Kafka replay is the correct DR strategy.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist where engineers examine a design for risks before (or after) building it. Each question below is a quick test of one risk.

**`"dynamic": "strict"` (Q1)** — Reject undeclared fields. If not set, what stops a **mapping explosion** (too many auto-created fields crashing the master)? *(explained in "2. Index Design")*

**Alias (Q2)** — A nickname for an index so clients never use the real index name. *(explained in "3. Sharding Strategy")*

**Read model vs primary store (Q3)** — Elasticsearch should be a *read model* (a searchable copy) while the same data also lives in a primary database; otherwise a cluster failure can lose data. *(explained in "Principal Engineer Perspective")*

**Heap ≤ 31 GB, 50% RAM for OS page cache (Q4)** — The JVM's working memory limit and the leftover memory the operating system uses to cache files. *(explained in "The Heap Size Problem")*

**Aggregations only on `keyword` fields (Q5)** — Counting/grouping on `text` fields needs memory-hungry **fielddata**. *(explained in "Diagnosing a Slow Elasticsearch Query")*

**`filter` vs `must` context (Q6)** — `filter` = yes/no conditions, cached, no scoring; `must` = must match *and* affects score. Facets like `is_in_stock`, `category`, price range belong in `filter`. *(explained in "4. Query DSL")*

**ILM for time-series (Q7)** — Index Lifecycle Management automatically moves old log/event data to cheaper storage and deletes it. *(explained in "7. ILM")*

**3 dedicated master-eligible nodes (Q8)** — Three nodes allowed to be master, used only for that role; an odd number so a majority (quorum) always exists. *(explained in "6. Cluster Architecture")*

**Shards per GB of data (Q9)** — A sizing check: target about 1 shard per 30 GB, i.e. shard size around 30 GB (the earlier guideline was 20–50 GB per shard). *(explained in "3. Sharding Strategy")*

**Snapshot schedule and tested restore (Q10)** — A **snapshot** is a backup; **restore** brings it back. A backup you have never *tested* restoring may not work when needed. *(explained in "Principal Engineer Perspective")*

</details>

1. Is `"dynamic": "strict"` set on all production indices? If not, what prevents mapping explosion?
2. Are all production indices accessed via an alias (not directly)?
3. Is Elasticsearch used as a read model (data also in primary database), or as a primary data store?
4. Is the heap set to ≤ 31 GB with 50% of RAM reserved for OS page cache?
5. Are aggregations only on `keyword` fields (not `text` fields with fielddata)?
6. Are filter conditions (is_in_stock, category, price range) in `filter` context (not `must` context)?
7. Is ILM configured for time-series indices (logs, events)?
8. Are there 3 (odd number) dedicated master-eligible nodes?
9. What is the current shard count per GB of data? (Target: 1 shard per 30 GB)
10. Is there a snapshot schedule with tested restore procedures?

---

## Visual / Animation Specification

### Animation 1: Inverted Index — How a Query Works

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description for a designer of an animated teaching picture to be built. It describes *what the viewer should see*, step by step; it isn't code.

**Inverted index** — The table that maps each word to the documents that contain it. *(explained fully in "Mental Model")*

**Documents, doc1/doc2/doc3** — The three short example product descriptions from "The Inverted Index — How It's Built".

**Query tokenized and stemmed** — The query "red running shoes" is cut into words, then reduced to roots: `["red", "run", "shoe"]`. **Stemming** = chopping word endings so "running" and "run" match. *(explained in "The Inverted Index — How It's Built")*

**Search beams** — A visual metaphor: one glowing line per query word shooting at the index.

**Highlight / lookup** — Each word jumps to its entry: "red" -> [doc1, doc3], "run" -> [doc1, doc2], "shoe" -> [doc1, doc2, doc3].

**Intersection/merge** — Combining the lists. doc1 appears in all three lists (brightest), doc2 and doc3 in two each. Counting matches is a rough relevance signal. *(Intersection explained in "Intuition")*

**Scores computed** — BM25 gives each document a number and results are sorted by it. *(explained in "1. BM25")*

**Full scan / "~2ms"** — A scan reads everything; here only 3 lookups are needed. `~2ms` = about two thousandths of a second.

</details>

**Left side: Inverted Index (term → document list). Right side: Documents. Bottom: Query.**

**Query typed:** "red running shoes"

**Step 1:** Query tokenized: ["red", "run", "shoe"] (stemmed). Three glowing search beams.

**Step 2:** Each beam hits the inverted index:
- "red" → [doc1, doc3] highlighted in gold
- "run" → [doc1, doc2] highlighted in blue  
- "shoe" → [doc1, doc2, doc3] highlighted in green

**Step 3:** Intersection/merge animation: doc1 appears in all three → brightest highlight (all terms matched). doc2 in two (run, shoe). doc3 in two (red, shoe).

**Step 4:** Scores computed. doc1 rises to top. doc2 and doc3 below.

**Caption:** "Three lookups. Zero full scans. Results ranked by relevance. Total time: ~2ms."

### Animation 2: Segment Lifecycle — Write → Refresh → Merge

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lifecycle** — The stages something goes through from creation to disappearance.

**Timeline `T=0`, `T=1s`, `T=30s`** — A time axis: T is "time since start". `T=1s` is one second in; `1s-30s` covers the period between.

**Write buffer** — The in-memory waiting area where new documents land first (the animation shows it blinking orange). They are not yet searchable. *(explained in "Lucene Segment Architecture")*

**Refresh** — The once-per-second step that turns the buffer into a new **segment** (a sealed, searchable mini-index) so the documents become searchable. *(explained in "Lucene Segment Architecture")*

**Segments accumulating** — Every refresh adds another small segment (the "five small green squares").

**Background merge** — A job running behind the scenes that combines the 5 small segments into 1 medium one, removing documents marked as deleted and freeing disk space. *(explained in "Lucene Segment Architecture")*

**Immutable** — Cannot be changed after creation; segments are only ever replaced by merges, never edited.

**Caption** — The short text shown in the animation to summarise the lesson: new documents wait for the refresh; segments never change; merges tidy up later.

</details>

**Timeline with three states: Write Buffer, Segments, Merged Segment.**

**T=0:** Document written → enters Write Buffer (orange, blinking).

**T=1s:** Refresh fires. Write buffer → Segment 1 (small green square). "Searchable."

**T=1s-30s:** More documents. Buffer fills, refreshes. Segments 2, 3, 4, 5 accumulate (5 small green squares).

**T=30s:** Background merge: 5 small segments → 1 medium segment. "Deleted documents physically removed."

**Caption at top:** "New documents: not immediately searchable (refresh interval). Segments: immutable, merged in background."

---

## Hands-On Tutorial

### Build a Product Search API with Elasticsearch

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise where you build a small working version yourself. Here: a search service for products.

**Python** — A popular, readable programming language. The first code block is Python; the second is a set of terminal commands.

**API (Application Programming Interface)** — The set of commands a program offers to others. "Search API" = a service other programs can ask to search products.

**Client library** — A ready-made package that lets your code talk to a service. `elasticsearch` is Elasticsearch's official Python client; it hides raw web requests behind Python functions.

**Python code, line by line**
- `from elasticsearch import Elasticsearch, helpers` / `import json` — load tools written by others: the client class, a `helpers` module (shortcuts such as bulk loading) and the `json` module (to print data nicely).
- `es = Elasticsearch("http://localhost:9200")` — create a connection object named `es`. `localhost` means "this very computer"; `9200` is the **port** (a numbered door) where Elasticsearch listens; `http://` is the web protocol.
- `def create_products_index():` — `def` defines a **function**: a named, reusable block of steps. The indented lines belong to it. `()` holds inputs (none here).
- `es.indices.create(index=..., body={...})` — call a function (a **method**) of the client. `index="products-v1"` and `body={...}` are **keyword arguments** (name = value inputs). `body` holds the JSON-like settings and mappings written as Python **dictionaries**: `{ "key": value }` pairs; lists use `[ ]`.
- Settings: 3 shards, 1 replica; a **custom analyzer** `product_analyzer` with the `standard` tokenizer and `lowercase`, `asciifolding`, `english_stemmer` filters. *(explained in "2. Index Design")*
- `"dynamic": "strict"` and the field list — the strict **mapping**. Note `title` is both `text` and has a `keyword` sub-field; `price` is `float`; `is_in_stock` is `boolean`; `created_at` is `date`. *(types explained in "2. Index Design")*
- `es.indices.put_alias(index="products-v1", name="products")` — give the index the nickname `products`.
- `def bulk_index_products(products):` — takes a list of products as input. `actions = [ { ... } for p in products ]` is a **list comprehension**: build a list by running an expression for each item `p`. Each action has `_index` (target index), `_id` (document ID) and `_source` (the document). `p["id"]` reads the value stored under the key `"id"`.
- `success, errors = helpers.bulk(es, actions, refresh=True)` — send all actions in one **bulk** request (much faster than one by one). The function returns two values at once, which are **unpacked** into two variables. `refresh=True` makes the new documents searchable immediately. `return success, errors` hands both back to the caller.
- `def search_products(query_text, category=None, min_price=None, ..., in_stock_only=True, page=0, size=20):` — the parameters with `=` have **default values**; `None` means "no value given". Callers may omit them.
- `must_clauses = []`, `filter_clauses = []` — empty lists to be filled. `.append(...)` adds an item to a list.
- `if query_text:` — only run the indented code when `query_text` has a value (**truthy**). `if min_price or max_price:` — when either is provided. `price_range["gte"] = min_price` sets a key in a dictionary. `{"term": {"is_in_stock": True}}` — Python writes true as `True`.
- `"title^3"`, `fuzziness: "AUTO"`, `prefix_length: 2` — boosts and typo tolerance. *(explained in "4. Query DSL")*
- `"from": page * size` — pagination: page 2 with size 20 starts at result 40.
- `"track_total_hits": 10000` — count exact totals only up to 10,000.
- `must_clauses or [{"match_all": {}}]` — use the list if it isn't empty; otherwise `match_all` (match every document). `or` returns the first "truthy" value.
- Aggregations: `terms` on `category` and `brand` (top 20 each), and `stats` on `price` (gives count, min, max, average, sum in one go).
- `"sort"`: score first, then `rating`. `highlight`: marks matches in `title` and `description`. *(explained in "4. Query DSL")*
- `response = es.search(...)` — run the search and store the reply. `response["hits"]["total"]["value"]` digs into nested dictionaries to get the total count.
- The final `return {...}` builds the output: `"products": [ {...} for hit in response["hits"]["hits"] ]` — another list comprehension, one entry per hit. `hit["_id"]`, `hit["_score"]`, `hit.get("highlight", {})` (`.get` returns a default `{}` when the key is missing instead of failing), and `**hit["_source"]` which **unpacks** a dictionary, copying all its fields into the new one.
- `create_products_index()` runs the function. `results = search_products("red running shoes", category="footwear", max_price=200)` calls it with a text, one filter and a price cap. `print(json.dumps(results, indent=2))` prints the result as nicely indented JSON (`indent=2` = two spaces per level). `#` lines are comments.
- *Note:* the sample `brand` is a `keyword` field, yet the query searches it with `multi_match` using `"brand^2"`. Keyword fields only match the *exact whole value*. Also note `params` like `max_price` would ignore a value of `0` (since `0` is falsy).

**Shell commands (terminal)**
- `docker run -d --name elasticsearch -e ... -p 9200:9200 elasticsearch:8.12.0` — **Docker** runs programs in lightweight isolated boxes called **containers**. `run` starts one; `-d` = *detached* (in the background); `--name elasticsearch` gives the container a name; `-e "KEY=value"` sets an **environment variable** (a named setting passed to the program); `-p 9200:9200` maps *port 9200 on your computer* to *port 9200 in the container*; `elasticsearch:8.12.0` is the **image** (the packaged program) and its **version tag**. The trailing `\` continues the command on the next line.
- `discovery.type=single-node` — tells Elasticsearch it is alone; skip cluster elections (fine for learning).
- `ES_JAVA_OPTS=-Xms1g -Xmx1g` — Java options: `-Xms1g` sets the *initial* heap to 1 GB and `-Xmx1g` the *maximum* to 1 GB. Setting both equal avoids resizing.
- `pip install elasticsearch` — **pip** is Python's package installer; this downloads the client library.
- `python search_api.py` — run the file `search_api.py` with Python.
- `curl http://localhost:9200/_cluster/health?pretty` — **curl** sends a web request from the terminal. `?pretty` asks for indented, readable JSON. Likewise `/products/_mapping` shows the mappings and `/_cat/shards/products?v` the shards. The URL with `?` is wrapped in quotes `'...'` so the shell does not misread special characters.

</details>

```python
from elasticsearch import Elasticsearch, helpers
import json

es = Elasticsearch("http://localhost:9200")

# 1. Create index with production-grade mapping:
def create_products_index():
    es.indices.create(
        index="products-v1",
        body={
            "settings": {
                "number_of_shards": 3,
                "number_of_replicas": 1,
                "analysis": {
                    "analyzer": {
                        "product_analyzer": {
                            "type": "custom",
                            "tokenizer": "standard",
                            "filter": ["lowercase", "asciifolding", "english_stemmer"]
                        }
                    },
                    "filter": {
                        "english_stemmer": {"type": "stemmer", "language": "english"}
                    }
                }
            },
            "mappings": {
                "dynamic": "strict",
                "properties": {
                    "id": {"type": "keyword"},
                    "title": {
                        "type": "text",
                        "analyzer": "product_analyzer",
                        "fields": {"keyword": {"type": "keyword"}}
                    },
                    "description": {"type": "text", "analyzer": "product_analyzer"},
                    "brand": {"type": "keyword"},
                    "category": {"type": "keyword"},
                    "price": {"type": "float"},
                    "is_in_stock": {"type": "boolean"},
                    "rating": {"type": "float"},
                    "tags": {"type": "keyword"},
                    "created_at": {"type": "date"}
                }
            }
        }
    )
    
    # Create alias:
    es.indices.put_alias(index="products-v1", name="products")

# 2. Bulk index documents:
def bulk_index_products(products):
    actions = [
        {
            "_index": "products",
            "_id": p["id"],
            "_source": p
        }
        for p in products
    ]
    success, errors = helpers.bulk(es, actions, refresh=True)
    return success, errors

# 3. Search:
def search_products(query_text, category=None, min_price=None, max_price=None,
                    in_stock_only=True, page=0, size=20):
    
    must_clauses = []
    filter_clauses = []
    
    if query_text:
        must_clauses.append({
            "multi_match": {
                "query": query_text,
                "fields": ["title^3", "description^1", "brand^2"],
                "fuzziness": "AUTO",
                "prefix_length": 2
            }
        })
    
    if in_stock_only:
        filter_clauses.append({"term": {"is_in_stock": True}})
    
    if category:
        filter_clauses.append({"term": {"category": category}})
    
    if min_price or max_price:
        price_range = {}
        if min_price: price_range["gte"] = min_price
        if max_price: price_range["lte"] = max_price
        filter_clauses.append({"range": {"price": price_range}})
    
    response = es.search(
        index="products",
        body={
            "from": page * size,
            "size": size,
            "track_total_hits": 10000,
            "query": {
                "bool": {
                    "must": must_clauses or [{"match_all": {}}],
                    "filter": filter_clauses
                }
            },
            "aggs": {
                "categories": {"terms": {"field": "category", "size": 20}},
                "price_stats": {"stats": {"field": "price"}},
                "brands": {"terms": {"field": "brand", "size": 20}}
            },
            "sort": [
                {"_score": {"order": "desc"}},
                {"rating": {"order": "desc"}}
            ],
            "highlight": {
                "fields": {
                    "title": {"number_of_fragments": 0},
                    "description": {"number_of_fragments": 2, "fragment_size": 100}
                }
            }
        }
    )
    
    return {
        "total": response["hits"]["total"]["value"],
        "products": [
            {
                "id": hit["_id"],
                "score": hit["_score"],
                "highlight": hit.get("highlight", {}),
                **hit["_source"]
            }
            for hit in response["hits"]["hits"]
        ],
        "aggregations": response["aggregations"]
    }

# Test:
create_products_index()
results = search_products("red running shoes", category="footwear", max_price=200)
print(json.dumps(results, indent=2))
```

```bash
# Start Elasticsearch locally:
docker run -d --name elasticsearch \
  -e "discovery.type=single-node" \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  -p 9200:9200 \
  elasticsearch:8.12.0

# Install Python client:
pip install elasticsearch

# Run the search API:
python search_api.py

# Check cluster health:
curl http://localhost:9200/_cluster/health?pretty

# View index mappings:
curl http://localhost:9200/products/_mapping?pretty

# Check shard allocation:
curl 'http://localhost:9200/_cat/shards/products?v'
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise types** — *Conceptual* (explain ideas), *Architecture* (design a system), *Quantitative* (calculate with numbers).

**Inverted index, indexing and querying** — A word -> documents table, built when documents are added and read when searching; faster than a **full table scan** (reading every row) because it jumps straight to matching entries. *(explained in "Mental Model" and "Intuition")*

**BM25, TF, IDF, k1, b (Q2)** — The relevance formula: rare words score higher (IDF); more occurrences score higher with diminishing returns (TF, k1 controls how fast); shorter documents get a boost (b controls the length penalty). *(explained in "1. BM25")*

**`text` vs `keyword` (Q3)** — Analyzed words for full-text search vs one exact value for filtering, sorting and counting. *(explained in "2. Index Design")*

**Segment model, immutability, merging (Q4)** — Documents are written into sealed, never-edited segments; merging combines small ones and drops deleted documents. *(explained in "Lucene Segment Architecture")*

**Split-brain, `minimum_master_nodes` (Q5)** — Two sides of a partitioned cluster both elect a master. Before ES 7 you had to set `minimum_master_nodes` yourself to the majority; wrong value = risk. ES 7+ decides quorum automatically. *(explained in "6. Cluster Architecture")*

**Job listings platform (Q6)** — A website for job ads. The design asks for: 10M postings; search by title/description/skills (`text` fields); filter by location, company, salary range (`range` filter on numbers) and job type (`keyword`); **autocomplete** on job title and company name (edge n-gram or completion suggester). *(explained in "5. Autocomplete")*

**Sync from PostgreSQL (Q7)** — Keep Elasticsearch current with a **sync mechanism** (CDC, outbox + Kafka), handle **updates and deletes** (delete messages must remove documents, updates must be idempotent), and plan for **sync failures** (retries, a dead-letter queue: a holding area for messages that keep failing, periodic full reindex to repair). *(explained in "8. Keeping Elasticsearch in Sync")*

**Multi-tenancy strategy (Q8)** — Many merchants (**tenants**) sharing one platform. *Per-tenant index*: isolation but 10,000 indexes means a huge number of shards. *Shared index with `merchant_id`*: fewer shards, but you must always filter by merchant. *(explained in "Common Senior Engineer Mistakes")*

**RAM, heap, OS page cache (Q9)** — RAM is memory; heap is the JVM's working memory; the OS page cache is spare RAM the operating system uses to cache files. Question: 64 GB − 32 GB = ? and is 32 GB heap right? *(explained in "The Heap Size Problem")*

**Query time, shards, split operation (Q10)** — Going from 10 to 20 shards with the **split** operation made queries slower (50 ms -> 80 ms). *Split* multiplies the shards of an existing index. *(explained in "3. Sharding Strategy")*

</details>

**Conceptual:**
1. Explain the inverted index. How is it built at index time? How is it queried? Why is it faster than a full table scan?
2. What is BM25? Explain the role of TF, IDF, k1, and b parameters in the scoring formula.
3. What is the difference between `text` and `keyword` field types? When should you use each?
4. What is the Lucene segment model? Why are segments immutable? What is the role of segment merging?
5. Explain the split-brain problem in Elasticsearch. How is it prevented in ES 7+? What was the problem with `minimum_master_nodes` in earlier versions?

**Architecture:**
6. Design the Elasticsearch index for a job listings platform: 10M job postings, searchable by title/description/skills, filterable by location/company/salary range/job type, with auto-complete on job title and company name.
7. A product catalog is stored in PostgreSQL. Design the architecture to keep Elasticsearch in sync, including: the sync mechanism, handling for updates and deletes, and the approach for handling sync failures.
8. Your e-commerce platform has 10,000 merchants (tenants). Each merchant has product listings. Design the multi-tenancy strategy: per-tenant index vs shared index with `merchant_id` field. Compare the trade-offs.

**Quantitative:**
9. An Elasticsearch cluster has 3 data nodes, each with 64 GB RAM. You set heap to 32 GB on each. How much RAM is left for OS page cache? Is this configuration correct? What should the heap actually be set to?
10. An index has 500 GB of data and uses 10 shards. Queries take 50ms on average. You scale to 20 shards (via split operation). Query time is now 80ms. Explain why query time increased despite having more shards, and what went wrong.

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RAM per node / heap / OS page cache** — *RAM* is the machine's working memory (64 GB here). *Heap* is the part given to the JVM (32 GB in the exercise). The remainder (64 − 32 = 32 GB) is left to the operating system, which uses it as the **page cache** to keep recently read Lucene files in memory. *(explained in "The Heap Size Problem")*

**CompressedOops** — A JVM trick: below about 32 GB heap, references take 4 bytes instead of 8, saving a lot of memory. Above it the saving is lost. *(explained in "The Heap Size Problem")*
- *Note:* the solution says a 32 GB heap "may or may not" enable CompressedOops. In practice, the limit is slightly under 32 GB (often 30–31 GB), so a heap of exactly 32 GB almost certainly *loses* it. That is why 31 GB (or 30) is advised.

**`min(31 GB, 50% of RAM)`** — Pick the smaller of the two numbers. With 64 GB RAM, 50% = 32 GB, so min(31, 32) = 31 GB heap. Left for page cache: 64 − 31 = 33 GB.

**"1 GB extra page cache is more valuable"** — More page cache means more of the index is read from fast memory instead of disk. Heap above the compressed-pointer limit gives no extra benefit, since it holds fewer objects per GB.

</details>

**Configuration analysis:**
- RAM per node: 64 GB
- Heap set to: 32 GB
- OS page cache remaining: 64 - 32 = 32 GB

**Is 32 GB heap correct?** No — the JVM CompressedOops boundary is at 32 GB. Setting heap exactly to 32 GB may or may not enable CompressedOops (depends on JVM implementation). The safe maximum is **31 GB** (or more conservatively, 30 GB).

**Correct configuration:** heap = min(31 GB, 50% of RAM) = min(31, 32) = **31 GB heap, 33 GB OS page cache**.

The extra 1 GB of page cache (33 GB vs 32 GB) is more valuable than the 1 GB of JVM heap at these memory sizes. JVM heap beyond 32 GB provides no benefit (CompressedOops disabled) and may actually reduce effective memory usage.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shard fan-out** — A search is sent to every shard and the **coordinating node** merges the partial results. More shards means more messages and more merging. *(explained in "3. Sharding Strategy")*

**Merge candidates (`10 × 10 = 100`, `20 × 10 = 200`)** — Each shard returns its best 10 results; the coordinator must sort all of them to pick the final 10. Double the shards = double the candidates.

**Network round trips** — One message out and one reply back across the network. 20 shards = 20 trips (10 more than before).

**GB per shard (`500 GB / 20 = 25 GB`)** — Smaller shards are faster to scan individually, but it didn't help because **scan time was not the bottleneck** (the single slowest step limiting overall speed); the fan-out overhead was.

**Over-sharding** — Too many shards for the amount of data, adding overhead that outweighs any gain. *(explained in "3. Sharding Strategy")*

**Within recommended sizing** — Shard size 20–50 GB is the guideline: both 50 GB and 25 GB are fine; the point is that going beyond what you need costs more.

**Diagnostic suggestions** — Check whether aggregations/filters are in the right context (cached `filter` instead of scored `must`; note aggregations themselves aren't "moved to filter" but filters limiting what they compute are), whether **fielddata** is used (memory-hungry aggregations on text), and **profile** the query (`"profile": true`) to find the real bottleneck before changing shard counts. *(explained in "Diagnosing a Slow Elasticsearch Query")*

</details>

**Why 20 shards is slower than 10 shards for this data:**
- With 10 shards: each query fans out to 10 shards → merges 10 × 10 = 100 candidate documents → returns top 10.
- With 20 shards: each query fans out to 20 shards → merges 20 × 10 = 200 candidate documents → returns top 10.
- 20 more network round trips, 2× merge overhead.
- Data size per shard: 500 GB / 20 = 25 GB/shard vs 50 GB/shard previously.
- The data-per-shard reduction doesn't help if the bottleneck was NOT shard scan time (it was fanout overhead).

**What went wrong:** over-sharding. At 500 GB with 10 shards (50 GB/shard), the shards were within recommended sizing. Splitting to 20 shards at 25 GB/shard is within limits but doubles fanout overhead without proportional benefit.

**Fix:** Stay at 10 shards. If queries are slow at 50ms, investigate: are aggregations in query context (move to filter)? Is there fielddata usage? Profile the query to find the actual bottleneck before adding shards.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question tiers** — Beginner, Senior, Staff and Principal are job levels, each question asking for deeper reasoning.

**Inverted index vs database index (B-tree)** — An inverted index maps *word -> documents containing it* (good for text search). A **B-tree** index (the usual database index) keeps sorted values in a tree so you can quickly find a value or a range (good for exact lookups, `price BETWEEN ...`), but can't efficiently find "documents containing the word running". *(inverted index explained in "Mental Model"; B-Tree explained in "Prerequisites")*

**Elasticsearch vs relational database** — A relational database stores rows in tables with strict structure, supports joins and ACID transactions (reliable all-or-nothing changes). Elasticsearch stores flexible JSON documents optimised for search, relevance ranking and aggregations, and is not a replacement for a transactional database. *(explained in "Importance" and "Principal Engineer Perspective")*

**Near-real-time search and its delay** — New documents become searchable only after the next **refresh** (default 1 second), when the write buffer becomes a new segment. *(explained in "Lucene Segment Architecture")*

</details>

- What is an inverted index? How is it different from a database index (B-tree)?
- What is the difference between Elasticsearch and a regular relational database?
- What does "near-real-time search" mean in Elasticsearch? Why is there a delay?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**BM25, k1 and b** — BM25 is the relevance formula; **k1** (default 1.2) controls how quickly extra occurrences of a word stop adding score; **b** (default 0.75) controls how strongly long documents are penalised. You'd tune them when your documents have unusual lengths (e.g. `b` lower for short product descriptions). *(explained in "1. BM25")*

**`must` vs `filter` context** — `must` conditions are scored and not cached; `filter` conditions are yes/no, skipped for scoring and cached, so they're faster. Use `filter` for anything that doesn't affect ranking. *(explained in "4. Query DSL")*

**`bool` query** — The query that combines `must`, `filter`, `should`, `must_not`. *(explained in "4. Query DSL")*

**Mapping explosion and prevention** — Too many fields auto-created in the mapping inflate the cluster state until the master runs out of memory. Prevent it with `"dynamic": "strict"`, flat `nested` attributes, and limits. *(explained in "2. Index Design" and "Scenario 1")*

**Split-brain and how ES 7+ prevents it** — A network partition lets two groups each elect a master. Since ES 7.0 the cluster automatically requires a quorum (majority) of master-eligible nodes, so only one side can proceed; `minimum_master_nodes` is no longer needed. *(explained in "6. Cluster Architecture")*

</details>

- Explain BM25. What are k1 and b parameters? When would you tune them?
- What is the difference between `must` and `filter` context in an Elasticsearch `bool` query? Why does it matter for performance?
- What is mapping explosion? How do you prevent it?
- Explain the split-brain problem. How does ES 7+ prevent it?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Multi-language product catalog** — Products described in several languages across **50 countries**. Design decisions: **per-country indices** (separate index per country: isolation but many shards) vs a **single index** (fewer shards; filter by country); **language-specific analyzers** (each language needs its own stemming/stop-word rules, e.g. an English stemmer won't suit Japanese; *multi-fields* let one field be analysed in several ways); **cross-country search** (querying several indexes at once, e.g. with an alias spanning them). *(analyzers and multi-fields explained in "2. Index Design"; alias in "3. Sharding Strategy")*

**Red status with 10 unassigned shards** — "Red" = at least one primary shard has no home, so data is unavailable. Diagnose with `GET /_cluster/health`, `GET /_cluster/allocation/explain`, then fix the cause (disk full? node down? no valid copy?) before forcing allocation. *(explained in "Diagnosing Unassigned Shards")*

**Faceted search (e.g. Amazon's left navigation)** — The filter panel with counts. Implemented with **aggregations** (`terms`, `range`, `nested`) next to the search results; each selected facet becomes a `filter`. Performance considerations: use `keyword` fields and doc values, filter context so it's cached, limit `size` of `terms`, and use post-filters so that facet counts for other facets stay correct. A **post_filter** applies a filter *after* aggregations are computed, so selecting "Nike" doesn't make the other brand counts vanish. *(aggregations explained in "4. Query DSL")*

</details>

- Design the indexing strategy for a multi-language product catalog with 100M products in 50 countries. Address: per-country indices vs single index, language-specific analyzers, and cross-country search.
- Your Elasticsearch cluster has red status and 10 unassigned shards. Walk through your diagnosis and remediation steps.
- Explain how you would implement faceted search (e.g., Amazon's left navigation panel) using Elasticsearch aggregations. What performance considerations apply?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Elasticsearch as a primary data store** — Using it as the one and only home of the data (no SQL database). The evaluation should weigh: what it **guarantees** (durable replicas, near-real-time search, horizontal scaling) vs what it **lacks** (full ACID transactions, joins, strong consistency, protection from split-brain-era data loss). It could be acceptable for data that is easily regenerated, like logs. *(source of truth and ACID explained in "Principal Engineer Perspective")*

**Global social network design** — A system for users all over the world; "5B user profiles" = 5 billion. The exercise combines: **full-text search** on bio/interests (BM25), **semantic search** (vectors: "find people interested in distributed systems"), **real-time indexing** of profile updates (event pipeline to Elasticsearch), **index design** (shards, routing, ILM), **sync strategy** (CDC + Kafka), **relevance tuning** (adjust scoring with `function_score`, boosts, BM25 parameters, and test with real queries) and **DR** (disaster recovery: snapshots, replicas in several regions). *(explained in "Vector Search", "8. Keeping Elasticsearch in Sync", "Principal Engineer Perspective")*

**SLA and p99 < 100 ms** — The promise: 99% of searches finish under 100 ms. If under peak load of **10,000 RPS** (requests per second) p99 reaches 2 seconds, 1 request in 100 takes 2 s or longer. Diagnosis plan: check **hot shards** and CPU per node, slow log and profile, **heap and garbage collection** pauses, **fielddata**, filter vs must context, shard count (fan-out), **cache hit rates**, merging load. *(p99 explained in "Wikipedia Search")*

</details>

- A team wants to use Elasticsearch as the primary data store (no SQL database). Evaluate this proposal: what guarantees does ES provide, what does it lack, and under what circumstances (if any) is this acceptable?
- Design the search infrastructure for a global social network: 5B user profiles, full-text search on bio/interests, semantic search ("find people interested in distributed systems"), and real-time indexing of profile updates. Address: index design, sync strategy, relevance tuning, and DR.
- Your search SLA is p99 < 100ms. During peak load (10,000 RPS), p99 climbs to 2 seconds. Walk through your complete diagnosis and optimization strategy.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the whole chapter. Each bullet below restates one big idea.

**Inverted index: `term → [doc_id, tf, position]`** — A table from each word to the documents that contain it, with how many times (tf) and where (position). "Built at index time", queried by direct lookup. *(explained in "Mental Model" and "The Inverted Index")* *Note:* "O(1) per term" is a simplification. Looking up a term in the sorted term dictionary takes a very small, nearly constant number of steps, but not literally one.

**Lucene segments** — Sealed, never-edited files. Writes go to a buffer, a **refresh** creates a searchable segment (~1 s), **merges** (compaction: combining and cleaning) tidy up, and deletes/updates are **soft** (flagged) until a merge. *(explained in "Lucene Segment Architecture")*

**BM25 scoring** — IDF (rare words score higher) + TF (more occurrences, with **saturation** controlled by k1) + length normalization (controlled by b). *(explained in "1. BM25")*

**Mappings, `text` vs `keyword`, `dynamic: strict`, multi-fields** — Field definitions; text for searching words, keyword for exact values; reject unknown fields; index one value in several ways. *(explained in "2. Index Design")*

**Shard strategy** — 20-50 GB per shard; primary shard count is fixed at creation; over-sharding adds fan-out cost; aliases give zero-downtime reindexing. *(explained in "3. Sharding Strategy")*

**Cluster** — 3 master-eligible nodes (odd, for quorum); data nodes with heap ≤ 31 GB and half of RAM for the page cache; use cached `filter` context for non-scoring conditions. *(explained in "6. Cluster Architecture")*

**Common failures** — Mapping explosion (`dynamic: true`), hot shards (uneven routing), OOM from fielddata (aggregating on text), unassigned shards (disk full, node failure). *(explained in "Failure Scenarios" and "Diagnosing Unassigned Shards")*

**ES is a read model; CDC, Kafka, Outbox** — A searchable copy of the real database, kept in sync by Change Data Capture (Debezium), Kafka messages, or the outbox pattern; it can be rebuilt at any time. *(explained in "8. Keeping Elasticsearch in Sync")*

</details>

Elasticsearch is a distributed search engine built on Apache Lucene, optimized for full-text search with relevance ranking:

- **Inverted index:** term → [doc_id, tf, position]. Built at index time. Queried in O(1) per term. The fundamental data structure that makes text search fast.
- **Lucene segments:** immutable files. Writes go to a buffer → refresh creates a segment (searchable after ~1s). Segments are periodically merged (compaction). Deletes/updates are soft-deleted until merge.
- **BM25 scoring:** combines IDF (rare terms score higher) + TF (more occurrences score higher, with saturation via k1) + length normalization (shorter documents score higher, controlled by b). Tunable per use case.
- **Mappings:** `text` (analyzed, for full-text) vs `keyword` (exact match, aggregations). Always set `"dynamic": "strict"`. Multi-fields for both search and aggregation on the same data.
- **Shard strategy:** 20-50 GB per shard. Shards set at creation (immutable). Over-sharding increases fanout overhead. Use aliases for zero-downtime reindexing.
- **Cluster:** 3 master-eligible nodes (odd, for quorum). Data nodes: heap ≤ 31 GB, 50% RAM for page cache. Filter context is cached; use it for all non-scoring conditions.
- **Common failures:** mapping explosion (`dynamic: true`), hot shards (imbalanced routing), OOM from fielddata (text aggregations), unassigned shards (disk full, node failure).
- **ES is a read model:** not a primary data store. Kept in sync via CDC (Debezium), Kafka, or Outbox pattern. Can be rebuilt from the primary store at any time.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each ✅ line is something you should be able to explain in your own words. If you can't, re-read the section named in brackets.

**Sub-millisecond term lookup regardless of collection size** — Finding a word's documents takes less than a thousandth of a second even for billions of documents, because the index jumps straight to the word. *(explained in "Intuition")*

**Immutable segments enabling concurrent writes and reads without locking** — Since segments are never edited, many searches can read them while new data is written elsewhere. A **lock** is a mechanism making others wait while someone changes data; avoiding locks removes waiting. *(explained in "Lucene Segment Architecture")*

**k1 (term-frequency saturation) and b (length normalization)** — The two BM25 dials; tune them differently for short product descriptions vs long articles. *(explained in "1. BM25")*

**`"dynamic": "strict"` and the mapping-explosion timeline** — Rejecting unknown fields; without it the number of fields grows, the cluster state swells, and the master eventually runs out of memory. *(explained in "Scenario 1")*

**3 master-eligible nodes prevent split-brain via quorum majority** — With 3 voters a majority is 2, so only one side of a partition can elect a master; with 2 voters, losing one node leaves no majority. *(explained in "6. Cluster Architecture")*

**Heap > 32 GB and CompressedOops** — Above ~32 GB the JVM can no longer use 4-byte compressed references, so each reference takes 8 bytes and the heap holds fewer objects. *(explained in "The Heap Size Problem")*

</details>

- ✅ How an inverted index is built from documents and why it enables sub-millisecond term lookup regardless of collection size
- ✅ Why Lucene segments are immutable and how this enables concurrent writes and reads without locking
- ✅ The BM25 parameters k1 (TF saturation) and b (length normalization) and how to tune them for product vs content search
- ✅ Why `"dynamic": "strict"` is required in production and what happens without it (mapping explosion timeline)
- ✅ Why 3 master-eligible nodes (not 2) prevents split-brain via quorum majority
- ✅ Why heap > 32 GB reduces effective memory via CompressedOops deactivation

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Reliability engineering** — The discipline of making software keep working and measuring how well it does. Chapter 22 treats reliability as something you can measure and manage like any other engineering goal.

**Deployed and scaled** — *Deployed*: released to run for real users. *Scaled*: able to handle more users by adding capacity. The earlier chapters taught these; this one added search.

**SLI (Service Level Indicator)** — A number measuring one aspect of service health, e.g. "the percent of requests that succeed" or "the 99th-percentile response time". It answers "what do we measure?".

**SLO (Service Level Objective)** — A target for an SLI, e.g. "99.9% of requests succeed this month". It answers "what do we promise ourselves?". (An **SLA** is a SLO written into a contract with customers.)

**Error budget** — The amount of unreliability you're allowed: if the SLO is 99.9%, you may fail 0.1% of the time. While budget remains you can ship new features quickly; when it's used up, you focus on stability. It turns "how reliable?" into a spending decision.
- *Example:* 99.9% over 30 days = about 43 minutes of allowed downtime.

**Incidents** — Events when the service is broken or degraded.

**Chaos engineering** — Deliberately breaking parts of a running system (in a controlled way) to find weaknesses before real failures do.
- *Analogy:* a fire drill.

**Netflix Chaos Monkey** — A famous Netflix tool that randomly shuts down servers in production so engineers must build services that survive such failures.

**Fault injection** — Intentionally causing a failure (slow network, crashed server, full disk) to see how the system reacts.

**Game days** — Planned practice sessions where a team simulates a failure and practises its response.

**Reliability gaps** — Weak points where the system would fail users.

</details>

**Chapter 22 — Reliability Engineering: SLOs, Error Budgets, and Chaos Engineering.** You've built services that can be deployed, scaled, and searched. Chapter 22 covers how you measure and manage reliability as an engineering discipline: Service Level Indicators (what to measure), Service Level Objectives (what to commit to), Error Budgets (how much unreliability you can spend on features vs incidents), and Chaos Engineering (how to discover reliability gaps before users do — the Netflix Chaos Monkey model, fault injection, game days).
