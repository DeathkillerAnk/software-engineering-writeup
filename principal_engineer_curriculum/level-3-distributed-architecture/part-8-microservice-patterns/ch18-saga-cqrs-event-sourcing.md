# Chapter 18 — Microservice Patterns: Saga, CQRS, and Event Sourcing

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 18. It builds on earlier chapters, but every term is explained again in these boxes so you can read it on its own.

**Advanced → Expert** — A difficulty label. "Advanced" means the ideas go into fine detail that many working programmers have not met. "Expert" means some parts are hard even for experienced engineers. The arrow `→` just means "ranging from this level to that level". Don't be discouraged: it is normal to read tricky parts twice.

**Software service** — A program that runs all the time on a computer, waiting for requests from other programs and answering them. Example: a "payment service" receives "charge this card $20" and replies "done" or "declined".
- *Analogy:* a shop counter that is always staffed, where each counter handles one kind of request.

**Microservice / microservices architecture** — A way of building a big application as many small services, each doing one job (orders, payments, shipping...), instead of one giant program. Each small service usually has its own private storage for data.
- *Analogy:* a restaurant split into stations (grill, salad, dessert), each with its own staff and fridge, instead of one person doing everything.
- *Why it matters:* this whole chapter is about the problems that appear when one business task has to cross several of these separate stations.

**Pattern (design pattern)** — A named, reusable recipe for solving a problem that engineers meet again and again. A pattern is not a piece of code you download; it is an idea about how to arrange code and data.
- *Analogy:* a knitting pattern: the same instructions can make many different sweaters.

**Saga, CQRS, Event Sourcing (the three patterns in the title)** — Three recipes this chapter teaches. *Saga* is a way to complete a multi-step business task across several services and undo it safely if a step fails. *CQRS* (Command Query Responsibility Segregation) is a way to keep the data you change separate from the data you read. *Event Sourcing* is a way to store every change that ever happened instead of only the latest result. Each one is explained step by step in the sections that follow.

</details>

Advanced → Expert

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Software service / microservice** — A *service* is a program that runs all the time and answers requests from other programs. A *microservice* is one small service responsible for one job (orders, payments, shipping). A *microservices architecture* is an application built from many of these. *(explained fully in "Difficulty" above)*

**Monolith** — The opposite style: the whole application is one single program that does everything and uses one shared database.
- *Analogy:* one person running the entire restaurant alone: simple to coordinate, but hard to scale up.

**Data / entity** — *Data* is stored information (names, prices, quantities). An *entity* is one "thing" in your business that you keep data about, such as one customer, one order, or one product.
- *Example:* the entity "Order #123" has data: customer = Ana, total = $99.99, status = shipped.

**Database** — Software whose job is to store data safely on disk and let programs find, add, change, and delete it quickly. Think of a very organised, very fast digital filing cabinet.

**Business operation** — One meaningful task from the real-world business, such as "place an order". It usually requires several smaller changes to data (reduce stock, record payment, create a shipment).

**Transaction** — A group of changes to a database treated as one unit: either all of them happen, or none of them do. A *local transaction* is a transaction inside one database.
- *Example:* transferring $50 from Alice to Bob = subtract $50 from Alice AND add $50 to Bob. It must never happen half-way.
- *Why it matters:* the entire chapter is about getting "all or nothing" behaviour when the data is spread across many databases.

**Commit / rollback** — To *commit* a transaction means to make its changes permanent. To *roll back* means to cancel it so the database looks as if it had never started.
- *Analogy:* committing is pressing "Send" on an email; rolling back is closing the draft without sending.

**ACID** — Four promises a good database gives for transactions. *Atomicity*: all-or-nothing. *Consistency*: rules you set (like "balance may not go below zero") are never broken. *Isolation*: transactions running at the same time don't see each other's half-finished work. *Durability*: once committed, data survives even a crash or power loss. The chapter's text says "ACID atomicity", meaning the "all-or-nothing" promise.

**Service boundary** — The imaginary line around one service and its private data. "Across service boundaries" means an action that needs several services to cooperate.

**Two-phase commit (2PC)** — An old protocol (an agreed set of steps computers follow) for making a transaction span several databases. In phase 1 a manager asks everyone "can you do this?"; in phase 2, if everyone said yes, it tells everyone "do it". It gives all-or-nothing behaviour, but at a heavy price (see below).
- *Analogy:* a wedding officiant asking "Do you take...?" to both people and only declaring them married if both say yes.

**Coordinator** — The one participant that runs the show: it asks the others to prepare and then tells them to commit or cancel.

**Single point of failure (SPOF)** — One component that, if it breaks, stops the whole system.
- *Analogy:* the only bridge to an island.

**Locking** — While a transaction is working on some data, the database "locks" that data so nobody else can change it at the same moment (like a "Occupied" sign on a toilet door). Others must wait until the lock is released.

**Deadlock** — A standoff where A is waiting for something B holds, and B is waiting for something A holds, so neither can ever continue.
- *Analogy:* two cars meeting on a one-lane bridge, each refusing to reverse.

**At scale** — When there are very many users or requests (thousands or millions), so that small inefficiencies turn into big problems.

**Domain event** — A record of something meaningful that happened in the business, named in the past tense: "OrderPlaced", "PaymentFailed". It is a fact; it cannot be changed because it already happened.

**Compensating transaction (compensation)** — A new action that *undoes the business effect* of an earlier step that already committed, e.g. "refund the money" or "release the reserved item". It is a new forward step, not a database rollback.
- *Analogy:* you can't un-send an email, but you can send a second email saying "please ignore my last one".

**Saga pattern** — Instead of one big all-or-nothing transaction across services, do a *sequence of local transactions*, one per service, linked by domain events. If a later step fails, run compensating transactions for the earlier steps.
- *Analogy:* booking a holiday: flight first, then hotel, then car; if the car fails, you cancel the hotel and flight one by one.

**Write model / read model** — The *write model* is the data structure used when you change things; the *read model* is a separate structure used when you only look at things. Having both is the idea behind CQRS (explained fully later).

**Normalized / denormalized** — A *normalized* layout stores every fact exactly once, in separate tables (a customer's address lives only in the customers table). It avoids contradictions but needs many lookups to show a full picture. A *denormalized* layout copies facts into one convenient table so a screen can be shown from a single lookup, at the cost of duplicated data.
- *Analogy:* normalized is a contacts app where each person has one card; denormalized is a printed phone list where names and numbers are repeated on several pages for convenience.

**Read/write scaling asymmetry** — "Asymmetry" means unequal. Most applications read data far more often than they write it (browsing 100 products for every purchase), so the two sides need different amounts of computing power.

**CQRS** — Command Query Responsibility Segregation: use one model for changes (commands) and another for questions (queries). *(explained fully in Learning Objectives below)*

**Event Sourcing** — Store the full list of events that happened as the main record, and compute the current state from them, instead of storing only the latest state.

**Event log / source of truth** — An *event log* is an ordered, add-only list of events. A *source of truth* is the one place whose data is considered correct when copies disagree.

**Temporal query** — A question about the past: "what was this account's balance last March 3rd?"

**Audit trail** — A complete, trustworthy history of who did what and when, used to investigate problems or satisfy auditors and regulators.

**Event-driven / downstream consumer** — *Event-driven* means parts of the system react to events as they happen. A *consumer* is a program that reads events; *downstream* means "further along the flow", i.e. it receives the events after they were produced.

**Distributed system** — Many computers connected by a network cooperating to behave like one service.

**Must Know** — The curriculum's top importance rating: don't skip this chapter.

</details>

**Must Know** — In a monolith, a business operation that touches multiple entities is wrapped in a single database transaction: ACID atomicity handles everything. In a microservices architecture, the same operation touches multiple services, each with its own database. You cannot run a two-phase commit (2PC) across service boundaries — the coordinator becomes a single point of failure and the locking causes deadlocks at scale. The Saga pattern solves this with a sequence of local transactions connected by domain events, with compensating transactions for rollback. CQRS solves the read/write scaling asymmetry by separating the write model (normalized, consistent) from the read model (denormalized, optimized). Event Sourcing makes the event log the source of truth — enabling temporal queries, full audit trails, and event-driven downstream consumers. Together, these three patterns define how data flows reliably in distributed systems.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before reading this chapter. The list below names earlier chapters.

**Message queue / event stream** — A *message queue* is a waiting line where one program drops messages and another picks them up later, so they don't have to be online at the same moment. An *event stream* is similar, but the messages (events) are kept in an ordered log that many readers can replay.
- *Analogy:* a queue is a post-office box; a stream is a diary that anyone can read from any page.

**Kafka** — A very popular open-source system (made at LinkedIn, now Apache Kafka) that stores event streams and delivers them to many programs reliably and at high speed. Banks, retailers, and streaming companies use it as the "message highway" between services. The chapter calls it "the backbone" because Sagas, the Outbox, and projections all travel over it.

**Consistency** — Whether everyone who reads the data sees the same, correct answer.

**Consensus** — A method for several computers to agree on one decision (for example "who is the leader?") even if some computers crash or messages get lost.

**Eventual consistency** — A promise that if no new changes are made, all copies of the data will *eventually* match, but for a short while different readers may see different values.
- *Analogy:* news spreading through a town: for an hour some people still believe the old news.
- *Why it matters:* these patterns knowingly accept it.

**SQL database / ACID** — *SQL* (Structured Query Language) is the standard language for asking relational databases questions; a *SQL database* stores data in tables of rows and columns (PostgreSQL, MySQL). Such databases usually offer ACID transactions. *(ACID is explained fully in "Importance" above)*

**NoSQL database** — A database that does not use classic tables and SQL; examples are Cassandra, MongoDB, and Redis. They often give up some strictness (like strong consistency) in exchange for speed and easy growth across many machines.

**Scale (scaling)** — Making a system able to handle more load, usually by adding more machines.

**Chapter 6, 8, 12, 13** — Numbers refer to earlier chapters in this curriculum; the text in brackets tells you which idea to bring with you.

</details>

Chapter 6 — Message Queues and Event Streams (Kafka — the backbone of these patterns)
Chapter 8 — Consistency, Consensus (eventual consistency — what these patterns accept)
Chapter 12 — SQL Databases at Scale (ACID — what we are departing from)
Chapter 13 — NoSQL Databases (eventual consistency in practice)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A sentence stating what you will be able to do after studying. Below, each numbered item is one such skill.

**Distributed transaction / 2PC** — A *distributed transaction* is an all-or-nothing change spread over several separate databases or services. *2PC* is the classic (and problematic) method for it. *(explained fully in "Importance" above)*

**Properties they sacrifice** — In engineering, getting one good quality usually costs another. Here: 2PC buys all-or-nothing consistency but sacrifices *availability* (the system staying usable) and *speed* because everyone waits and holds locks.

**Saga** — A multi-step business task done as a chain of local transactions with undo-steps ready. *(explained fully in "Importance" above)*

**Choreography** — A style of Saga with *no boss*: each service listens for events and decides by itself what to do next, like dancers who each know their moves and react to the music.

**Orchestration** — A style of Saga with a *conductor*: one central component tells each service what to do and when, like an orchestra conductor.

**Local transaction** — A normal all-or-nothing transaction inside one service's own database.

**Compensating transaction vs rollback** — A *rollback* is the database itself erasing uncommitted work. A *compensating transaction* is a fresh business action performed after the earlier step has already committed. Because the first step really happened (an email was sent, money moved), you cannot pretend it didn't; you perform a *new* action ("refund") that cancels its effect.

**Command** — A message that says "please do this": ReserveInventory, ChargePayment. It is a request that can be refused.

**Query** — A request that only *reads* data and changes nothing: "show me my orders".

**Event** — A message that says "this already happened": OrderCreated. It cannot be refused.
- *Command vs event:* "Please charge the card" (command, future) versus "The card was charged" (event, past).

**Write model / read model (CQRS)** — Commands change data held in the *write model*; queries read from the *read model*; and the two are kept in sync (usually by events). This is "Command Query Responsibility Segregation".

**Event store** — A database designed to hold events in order, only ever adding new ones, never editing or deleting old ones.

**Event replay** — Reading the stored events from the beginning and applying them one by one to rebuild what the data looked like.
- *Analogy:* replaying a chess game move by move to get the current board.

**Projection** — A read-friendly table or view that is built by processing events. Think of it as a summary sheet that is kept up to date by reading the diary of events.

**Snapshot** — A saved copy of the current state at some point, so you don't have to replay every event from the very beginning next time.
- *Analogy:* a save point in a video game.

**Outbox pattern** — A way to make sure that "update my database" and "publish a message" either both happen or neither does: write the message into a special table in the *same transaction* as the data change, and let another process send it afterwards.

**Exactly-once** — A hoped-for guarantee that a message is handled one time only: not lost, not duplicated. It is very hard across a network, so engineers usually settle for "at least once + safe to repeat". The chapter's phrase "exactly-once event publication" is therefore best read as "no lost events, with duplicates made harmless".

**Idempotency / idempotent** — An operation is idempotent if doing it twice has the same result as doing it once.
- *Example:* "set the light to ON" is idempotent; "flip the light switch" is not.
- *Why it matters:* messages can be delivered twice, so every Saga step must tolerate repeats.

**Event schema evolution** — A *schema* is the agreed shape of the data (which fields exist and what type each is). *Evolution* means that shape changes over time; since old events are kept forever, new code must still understand old shapes.

**Eventual consistency window** — The short stretch of time after a change during which readers may still see old data.

**Operational challenges / diagnose** — *Operational* means "keeping the system running in real life" (monitoring, fixing, debugging). To *diagnose* is to find the cause of a problem from its symptoms.

</details>

By the end of this chapter you will be able to:

1. Explain why distributed transactions (2PC) fail at scale and what properties they sacrifice.
2. Design a Saga using both the Choreography and Orchestration approaches — and choose between them based on the use case.
3. Implement compensating transactions correctly — and explain why compensation is not the same as rollback.
4. Explain CQRS: how commands update the write model, how queries read from the read model, and how the two are kept in sync.
5. Explain Event Sourcing: the event store, event replay, projections, and snapshots.
6. Apply the Outbox pattern to guarantee exactly-once event publication without 2PC.
7. Diagnose idempotency failures in Saga compensations.
8. Understand the operational challenges: event schema evolution, eventual consistency windows, and debugging event-sourced systems.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**E-commerce platform** — An online shop's software: it shows products, takes orders, charges cards, and ships goods.

**Inventory / reserve** — *Inventory* is the stock of items you have. To *reserve* an item is to set it aside for a particular buyer so nobody else can buy it while the order is being processed.

**Charge (a customer)** — Take money from the customer's card or account for the purchase.

**Shipment** — The record and process of sending the goods to the buyer.

**Notification service** — A service that sends messages to people (email, SMS, phone alerts). It is often the least critical step.

**Monolith vs microservices** — One program with one database versus many small services each with its own database. *(explained fully in "Importance" above)*

**Commit** — Make a transaction's changes permanent. Once inventory's local transaction has committed, it is saved, and the other services cannot undo it by themselves. *(see "Importance" above)*

**Orphaned reservation** — A reservation left behind with no order that will ever use it. Like a restaurant table held for a party that never arrives: it blocks real customers.

**Inventory count becomes wrong / "in stock"** — If orphaned reservations pile up, the system thinks fewer items are available (or the opposite), so customers are shown wrong stock levels.

**Compensation message** — A message sent to a service asking it to undo the business effect of an earlier step: "release the reservation for order-123". *(compensation explained fully in "Importance" above)*

**Forward action** — Any new step that moves the history forward (adds something new) rather than erasing the past. Releasing a reservation is a new record "reservation released", not the deletion of the old record.

**order-123** — An example identifier. Systems give every order a unique ID so every service can talk about the same order.

**Business operations** — Real-world tasks like "place an order" (see "Importance" above).

</details>

An e-commerce platform receives an order. The operation requires:
1. Reserve inventory (inventory service)
2. Charge the customer (payment service)
3. Create a shipment (shipping service)
4. Send a confirmation email (notification service)

In a monolith: one transaction, one commit. If payment fails after inventory is reserved: rollback undoes the reservation.

In microservices: four separate databases. If payment fails after inventory is reserved, inventory's local transaction has already committed. You cannot rollback across service boundaries.

Without Sagas: the system has orphaned inventory reservations and no way to clean them up. Over time, inventory counts become wrong. Customers see "in stock" for items that are actually unavailable.

With Sagas: a payment failure triggers a compensation message to inventory service: "release the reservation for order-123." The compensation is a new forward action (not a database rollback) that the inventory service processes in its own local transaction.

This chapter is where "microservices" meets "reliable business operations."

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict what it will do. The box of text below is the one picture to keep in mind for the whole chapter.

**ACID across service boundaries** — The all-or-nothing, isolated, durable guarantee of one database cannot easily stretch over several services' databases. *(ACID and service boundary explained fully in "Importance" above)*

**Eventual consistency with compensation** — Accept that for a short time the pieces of a business operation may disagree, and rely on follow-up undo-steps to put things right if something fails. *(eventual consistency explained fully in "Prerequisites" above)*

**Saga / local transaction / compensating action** — A Saga is a sequence of per-service transactions. Each can succeed or fail on its own. If a later one fails, earlier completed ones are cancelled by compensating actions. *(explained in "Importance" and "Learning Objectives" above)*

**Semantically equivalent outcome** — "Semantics" means meaning. The result does not have to be *byte-for-byte identical* to before; it only has to *mean* the same in business terms. A refund doesn't erase the charge from history, but the customer ends up with their money back.

**INSERT** — A database command (SQL) that adds a new row of data to a table. The text says cancelling a reservation is not "the database undoing the INSERT": that is, the original added row stays, and a *new* record or event says it has been cancelled.
- *Example:* `INSERT INTO reservations VALUES (123, 'RESERVED')` adds one row.

**Compensation is not rollback** — The key insight, repeated because it is so important: rollback pretends the past never happened; compensation accepts that it happened and adds a corrective step.

</details>

> **In a distributed system, you cannot have ACID across service boundaries — you can only have eventual consistency with compensation. A Saga replaces a distributed transaction with a sequence of local transactions, each of which can succeed or fail independently, with explicit compensating actions to undo the effects of completed steps if a later step fails. The key insight: compensation is not rollback — it is a new forward action that produces a semantically equivalent outcome. "Cancel the reservation" is not the same as the database undoing the INSERT; it is a new event that the inventory service processes in its own transaction.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Vendor** — A business that provides a service to you (a hotel, an airline, a car-rental company). In the analogy each vendor stands for one microservice with its own booking records.

**Two-phase commit (2PC) / distributed transaction** — The "ask everyone to hold, then confirm all together" method. *(explained fully in "Importance" above)*

**Hold / limbo** — "Hold" means reserved but not final. "In limbo" means stuck in an uncertain in-between state with no final answer yet.

**Coordinator / bottleneck** — The *coordinator* is the one who runs the process (you, in the analogy). A *bottleneck* is a narrow point that everything must pass through, limiting overall speed, like the neck of a bottle.

**Choreography (Saga)** — Each participant reacts to what the previous one did, no central boss. In the analogy, a confirmed flight triggers the hotel booking, which triggers the car booking. *(also explained in "Learning Objectives" above)*

**Orchestration (Saga) / orchestrator** — One central manager (the "orchestrator") calls each participant in turn and decides what to do when something fails. In the analogy: a travel agency. *(also explained in "Learning Objectives" above)*

**State machine** — A way to describe something as a set of named *states* (e.g. "waiting", "paid", "cancelled") with clear rules for moving from one state to another when events happen.
- *Analogy:* a traffic light: it is always in exactly one state (red, green, amber), and a timer event moves it to the next.
- *Why it matters:* the orchestrator "owns the state machine", meaning it always knows exactly which step the booking is on.

**Rollback vs compensation** — A *rollback* is the database undoing uncommitted work. A *compensation* is a new business action such as a cancellation email or a refund. *(explained fully in "Learning Objectives" above)*

</details>

Think of booking an international trip with multiple vendors:

**Old way (2PC / distributed transaction):** Call every vendor (hotel, airline, car rental) and say: "Hold my booking but don't confirm it yet. I'll call you back in 5 minutes to confirm everything at once." If any vendor doesn't respond in time, everyone holds their booking in limbo. The coordinator (you) becomes the bottleneck.

**Saga (Choreography):** Book the flight. Flight confirmation triggers your travel agent to book the hotel. Hotel confirmation triggers car rental. If the car rental fails: the travel agent automatically cancels the hotel. The hotel cancellation triggers automatic refund from the airline. No central coordinator — each vendor knows what to do next.

**Saga (Orchestration):** A travel agency (the orchestrator) manages the entire booking. It calls flight, then hotel, then car rental in sequence. If car rental fails: the agency calls hotel to cancel, then calls airline to cancel. One coordinator owns the state machine.

Neither is a database rollback. Each cancellation is a new business action (email confirmation of cancellation, refund processed, etc.) — the saga's "compensation."

---

## Visual Explanation

### The 2PC Problem at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Phase 1 (Prepare) and Phase 2 (Commit or Rollback)** — The two steps of 2PC. In *Prepare*, the coordinator asks each participant "can you do your part? If yes, get ready and promise me you can finish". In *Commit*, if everyone said yes it says "go"; if anyone said no it says "cancel".

**Coordinator** — The manager that sends these messages and decides the outcome. In the diagram it is just called "Coordinator". *(see "Importance" above)*

**Participant** — Any service or database taking part (here: Order, Payment, Inventory).

**Lock / hold locks** — A "do not touch" mark placed on data while a transaction is unfinished. *(explained fully in "Importance" above)* In 2PC, the locks are kept during the whole wait between the two phases, which is the root of the problems below.

**Record / row** — One stored item in a database table (one order, one account).

**Timeout** — A maximum waiting time, after which a program gives up waiting. If no timeout is set, the coordinator may wait forever (hence "deadlock" in the diagram). If a timeout is set, then when it fires nobody knows whether the participant did or did not prepare — "uncertain state".

**Uncertain (in-doubt) state** — A participant has promised to commit but has not heard the final decision, so it can neither commit nor roll back safely. It must wait.

**Blocked transactions** — Other work that needs the same locked rows cannot run until the locks are released, so it queues up.

**Throughput** — How much work a system completes per unit of time (orders per second). Holding locks lowers it.

**Network partition** — A failure where the network splits so that some computers can no longer reach others even though all are still running.
- *Analogy:* a storm cuts the phone lines between two towns.

**Crash** — A program or machine suddenly stops working.

**Indefinitely / human intervention** — "Indefinitely" means with no end in sight. "Human intervention" means a person must step in manually to fix it.

**SPOF** — Single point of failure (see "Importance" above). *Real-world adoption* means how widely something is used in practice.

**Oracle RAC / PostgreSQL FDW** — *Oracle RAC* (Real Application Clusters) is a commercial setup where several servers share one Oracle database. *PostgreSQL FDW* (Foreign Data Wrapper) lets one PostgreSQL database query data in another system. They are mentioned as examples of "tightly coupled" databases, i.e. closely bound together and controlled by one vendor/team. *Note:* the chapter loosely groups these as "2PC users"; in fact Oracle RAC is a shared-storage cluster rather than classic cross-service 2PC, and the `postgres_fdw` extension does not do full two-phase commit by default. The chapter's main point — that cross-service 2PC is avoided in modern microservices — is still correct.

**Box-drawing characters (├── └── │ →)** — Symbols used to draw trees and arrows in plain text. `→` means "sends to" or "leads to"; `├──` and `└──` list the items under a heading.

</details>

```
Two-Phase Commit (2PC) — why it fails:

Phase 1 (Prepare):
  Coordinator → Order Service: "Prepare to commit"
  Coordinator → Payment Service: "Prepare to commit"
  Coordinator → Inventory Service: "Prepare to commit"

All three lock their records. Hold locks.
  
  If Inventory Service is slow or unreachable:
    Coordinator waits (no timeout = deadlock, timeout = uncertain state)
    Order and Payment hold locks the entire time
    → Other transactions blocked on those rows

Phase 2 (Commit or Rollback):
  Coordinator → all: "Commit" (or "Rollback")
  
  What if coordinator crashes after Phase 1, before Phase 2?
    All three services hold locks, waiting indefinitely.
    Only recovery: human intervention or coordinator restart.

2PC problems:
  ├── Single coordinator = SPOF
  ├── All participants lock during Phase 1 = reduced throughput
  ├── Coordinator crash = indefinite blocking
  └── Network partition during Phase 2 = inconsistent state

Real-world adoption: 2PC is NOT used in modern microservices architectures.
Used only in: tightly coupled distributed databases (Oracle RAC, PostgreSQL FDW).
```

### Saga Execution — Choreography vs Orchestration

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service names (OrderService, InventoryService, PaymentService)** — Each is one microservice (see "Difficulty" above). By convention a name like `OrderService` is written without spaces so it can double as a name in code.

**Local TX** — "TX" is shorthand for transaction. "Local TX" is a normal database transaction inside one service. *(see "Importance" above)*

**Publish** — Send an event out to a shared message channel so any interested service can receive it. The sender does not know or care who listens.
- *Analogy:* posting on a notice board.

**Listen / subscribe** — A service tells the message channel "send me every event of type X". When one arrives, its code runs.

**Event names (OrderCreated, InventoryReserved, PaymentCompleted, PaymentFailed)** — Past-tense facts. Each marks one step finishing, and each triggers the next service.

**Happy path vs failure** — The *happy path* is the case where everything succeeds. A failure case shows what changes when something goes wrong, such as `PaymentFailed` (the card was declined, i.e. the bank refused the charge).

**Compensation** — The undo-step run after a failure: here, releasing the reserved stock and cancelling the order. *(see "Importance" above)* The diagram tags them [COMPENSATION].

**Finalize** — Mark something complete (set the order's status to done).

**Arrows (──▶, ◀──, ─┼─)** — Text drawing of messages going from one box to another; the vertical lines `│` are each service's timeline running downwards.

**Orchestrator and commands** — In the second diagram, a central `OrderSagaOrchestrator` sends *commands* (ReserveInventory, ChargePayment, ReleaseInventory, CancelOrder) and waits for the answer event. `InventoryReserved / InsufficientStock` means the reply is one of two possibilities ("insufficient stock" = not enough items available).

**orderId** — The unique ID of the order, passed in every message so each service knows which order it concerns. Text like `ReserveInventory(orderId)` means "the command ReserveInventory, carrying this order ID".

**State machine diagram** — `PENDING → INVENTORY_RESERVED → PAYMENT_COMPLETE → ORDER_COMPLETE` shows the normal sequence of states. From a state, an arrow down shows where you go on failure: `CANCELLED` (ended unsuccessfully) or `COMPENSATING` (currently undoing earlier steps), which then ends at `CANCELLED`. *(state machine explained fully in "Intuition" above)*

</details>

```
Order Saga (Choreography — event-driven, no central coordinator):

  OrderService                InventoryService          PaymentService
      │                             │                         │
      │──create order (local TX)──▶│                         │
      │──publish OrderCreated ────▶─┼─────────────────────────│
      │                             │                         │
      │                    reserve inventory (local TX)       │
      │                    publish InventoryReserved ────────▶│
      │                             │                         │
      │                             │             charge card (local TX)
      │                             │             publish PaymentCompleted
      │◀────────────────────────────┼─────────────────────────│
  finalize order (local TX)        │                         │
  publish OrderCompleted            │                         │
      │                             │                         │

Failure: PaymentFailed (card declined):
  PaymentService: publish PaymentFailed event
  InventoryService: listens → release reservation (local TX) [COMPENSATION]
  OrderService: listens → cancel order (local TX) [COMPENSATION]

Order Saga (Orchestration — central coordinator):

  OrderSagaOrchestrator
      │
      │──1. ReserveInventory(orderId) ──▶ InventoryService
      │◀── InventoryReserved / InsufficientStock ──────────
      │
      │──2. ChargePayment(orderId) ──────▶ PaymentService
      │◀── PaymentCompleted / PaymentFailed ──────────────
      │
      │ If PaymentFailed:
      │──3. ReleaseInventory(orderId) ───▶ InventoryService [COMPENSATION]
      │◀── InventoryReleased ─────────────────────────────
      │
      │──4. CancelOrder(orderId) ────────▶ OrderService [COMPENSATION]
      │◀── OrderCancelled ────────────────────────────────

Orchestrator state machine:
  PENDING → INVENTORY_RESERVED → PAYMENT_COMPLETE → ORDER_COMPLETE
                    │                    │
                    ▼                    ▼
              CANCELLED (failed)    COMPENSATING (rolling back)
                                         │
                                         ▼
                                    CANCELLED
```

---

## Core Concepts

### 1. The Saga Pattern

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Saga** — A long business task broken into small steps, each step being one local transaction in one service. After each step, an event is published (or a command is sent) that triggers the next step. If a step fails, the Saga runs "undo" steps for the steps that already finished.
- *Analogy:* a relay race where each runner passes the baton; if someone drops it, the earlier runners walk back to the start in reverse order.

**Local transaction / ACID within one database** — A transaction that touches only one service's own database, where the database itself guarantees all-or-nothing. *(explained fully in "Importance" above)*

**Command vs event** — A *command* tells a service to do something ("ReserveInventory"). An *event* announces something that already happened ("InventoryReserved"). Sagas are driven by one or the other.

**Compensating transaction** — The undo-step for a step that has already committed, performed as a new action (like a refund). *(explained fully in "Importance" above)*

**Eventual consistency / partially complete** — Between steps, the total business operation is half-done and different services disagree for a while: inventory says "reserved" but payment has not happened yet. This is accepted and temporary. *(explained fully in "Prerequisites" above)*

**Distributed locking** — Making several services hold locks together at once so no one can change the data. Sagas deliberately avoid this because it is slow and fragile; each service locks only its own data for a short time.

**Compensation ≠ rollback** — The symbol `≠` means "is not equal to". A compensation is a new forward action; a rollback erases uncommitted work.

**Durable** — Saved on disk so it survives crashes. "Sagas are durable" means that the Saga's progress is stored; a service that crashes mid-way can restart and carry on from where it stopped instead of forgetting.

**Participant / recovery** — A *participant* is any service taking part in the Saga. *Recovery* is what happens when a crashed service starts up again and repairs its state.

</details>

A Saga is a sequence of local transactions where each step publishes events or sends commands that trigger the next step. If any step fails, the saga executes compensating transactions for all previously completed steps.

**Key properties:**
- Each step is a local transaction — ACID within one service's database
- Between steps: eventual consistency (the saga may be partially complete)
- No distributed locking
- Compensation ≠ rollback (compensation is a new forward action)
- Sagas are durable: if a participant crashes mid-saga, it resumes after recovery

#### Choreography-Based Saga

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Choreography** — Services cooperate by reacting to each other's events, with no central controller. *(explained fully in "Learning Objectives" above)* Each service knows only: "when I see event X, I do Y and publish event Z".

**Java** — A very widely used programming language, especially for large business systems at banks, retailers, and tech companies. All code in this chapter's examples is Java (with some SQL and shell commands). You don't have to write it; you only have to read it, and the entries below explain each construct.

**Code comment (`//`)** — Anything after `//` on a line is a note for humans; the computer ignores it.

**Class (`public class OrderService`)** — A blueprint that bundles data and the actions (methods) that work on it. `public` means other code may use it. `OrderService` is the class that handles order operations.

**Method (`public Order createOrder(CreateOrderCommand cmd)`)** — A named block of instructions, like a recipe. Reading it left to right: `public` = anyone may call it; `Order` = it hands back an Order when done; `createOrder` = its name; `(CreateOrderCommand cmd)` = the input it needs, called `cmd` (short for command). `void` (used in other methods) means "returns nothing".

**Annotation (`@Service`, `@Transactional`, `@KafkaListener`)** — A label starting with `@` attached to code, which tells a framework how to treat it. A *framework* is a ready-made toolkit that runs your code for you; here it is Spring, a popular Java framework.
- `@Service`: "this class holds business logic; manage it for me".
- `@Transactional`: "run this method inside one database transaction: commit if it finishes, roll back if it throws an error".
- `@KafkaListener(topics = "order.events")`: "call this method for every message that arrives on the Kafka topic named order.events". A *topic* is a named channel in Kafka that messages are published to.

**Repository (`orderRepository.save(...)`)** — An object that stores and fetches records for you so you don't write database commands by hand. `save` writes a record to the database; `findById` looks one up.

**Builder (`Order.builder().customerId(...).items(...).build()`)** — A tidy way to create an object step by step: chain fields one after another, then call `build()` to produce the finished object. The dots chain calls; each returns the builder so you can continue.

**Enum (`OrderStatus.PENDING`, `CANCELLED`)** — A fixed list of allowed values. A status can only be one of the named options, which prevents typos like "pending " vs "Pending".

**Outbox (`outboxRepository.save(OutboxEvent...)`)** — Instead of sending the event to Kafka right away, the code saves the event into a database table in the same transaction as the order. A separate process publishes it later. This guarantees the order and its event are saved together or not at all. *(explained fully in the "Outbox Pattern" section below)*

**JSON / `objectMapper.writeValueAsString(...)`** — *JSON* is a plain-text format for structured data, like `{"orderId": "123", "total": 9.99}`. `ObjectMapper` is a library tool, and `writeValueAsString` turns a Java object into a JSON text string (this is called *serialization*); `readValue` does the reverse (*deserialization*).

**Payload** — The actual content carried by a message (as opposed to labels such as type or ID).

**Aggregate ID** — The identifier of the entity the event is about (here, the order). An *aggregate* is a cluster of related data treated as one unit, like an order together with its items.

**`new`, `return`, `if`** — `new X(...)` creates a fresh object. `return` hands a result back and ends the method. `if (condition) ...` runs code only when the condition is true. `==` tests "is equal to".

**`Optional`, `orElseThrow`, `() ->`** — `findById` may find nothing, so it returns an `Optional` (a box that may be empty). `.orElseThrow(() -> new OrderNotFoundException(orderId))` means "if empty, raise this error". `() -> ...` is a *lambda*: a tiny anonymous function with no inputs.

**Idempotency check (`if (status == CANCELLED) return;`)** — The method first checks whether the cancel was already done and does nothing if so, so repeated delivery is harmless. *(idempotency explained fully in "Learning Objectives" above)*

**`switch / case / break`** — A multi-way choice: look at the event's type and jump to the matching `case`; `break` leaves the switch. **Cast `(OrderCreatedEvent) event`** converts a general event object into the specific kind so its details can be read.

**`ConsumerRecord<String, String>`** — Kafka's wrapper for one received message; the two `String`s are the types of its key and value. `record.value()` is the message body. `<...>` is a *generic*: it says which types a container holds.

**`private`** — Only code in the same class may use this method.

**`...` inside `OutboxEvent.of(..., ...)`** — The author's placeholder for omitted arguments; not real code.

**Compensation trigger** — The event (`PaymentFailed`) that makes a service run its undo step.

**Trade-offs list symbols (✅ ❌)** — ✅ marks an advantage; ❌ marks a disadvantage.
- *Loose coupling:* parts depend on each other as little as possible, so you can change one without breaking the others.
- *Single point of failure:* see "Importance" above.
- *Implicit flow:* the overall sequence is never written down in one place; you must read every service to reconstruct it.
- *Cyclic dependency / infinite loop:* A reacts to B and B reacts to A, so events could bounce back and forth forever.
- *Monitor:* watch a running system's health and progress.

*Note:* the chapter puts `@Transactional` on `private` methods called from inside the same class. In Spring this normally has no effect, because the transaction is only applied when the method is called from outside the class through a Spring-managed proxy. In real code such methods would be public methods on a separate bean.

</details>

Services communicate via events. Each service reacts to events and publishes new events. No central coordinator.

```java
// OrderService: publishes event after creating order
@Service
public class OrderService {
    @Transactional
    public Order createOrder(CreateOrderCommand cmd) {
        // Step 1: Local transaction (create order in PENDING state)
        Order order = orderRepository.save(Order.builder()
            .customerId(cmd.getCustomerId())
            .items(cmd.getItems())
            .total(cmd.getTotal())
            .status(OrderStatus.PENDING)
            .build());
        
        // Publish event to Kafka (in same transaction via Outbox pattern)
        outboxRepository.save(OutboxEvent.builder()
            .aggregateId(order.getId())
            .type("OrderCreated")
            .payload(objectMapper.writeValueAsString(new OrderCreatedEvent(order)))
            .build());
        
        return order;
    }
    
    // Compensating transaction: cancel the order
    @Transactional
    public void cancelOrder(String orderId, String reason) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
        
        // Idempotency: if already cancelled, do nothing
        if (order.getStatus() == OrderStatus.CANCELLED) return;
        
        order.setStatus(OrderStatus.CANCELLED);
        order.setCancellationReason(reason);
        orderRepository.save(order);
        
        outboxRepository.save(OutboxEvent.builder()
            .aggregateId(orderId)
            .type("OrderCancelled")
            .payload(objectMapper.writeValueAsString(new OrderCancelledEvent(orderId, reason)))
            .build());
    }
}

// InventoryService: listens to OrderCreated, reacts
@KafkaListener(topics = "order.events")
public void handleOrderEvent(ConsumerRecord<String, String> record) {
    DomainEvent event = objectMapper.readValue(record.value(), DomainEvent.class);
    
    switch (event.getType()) {
        case "OrderCreated":
            handleOrderCreated((OrderCreatedEvent) event);
            break;
        case "PaymentFailed":
            handlePaymentFailed((PaymentFailedEvent) event);  // compensation trigger
            break;
    }
}

@Transactional
private void handleOrderCreated(OrderCreatedEvent event) {
    // Try to reserve inventory
    boolean reserved = inventoryService.reserve(event.getOrderId(), event.getItems());
    
    if (reserved) {
        outboxRepository.save(OutboxEvent.of("InventoryReserved", event.getOrderId(), ...));
    } else {
        // Publish failure event → triggers compensation in OrderService
        outboxRepository.save(OutboxEvent.of("InventoryInsufficient", event.getOrderId(), ...));
    }
}

@Transactional
private void handlePaymentFailed(PaymentFailedEvent event) {
    // COMPENSATION: release the reservation
    inventoryService.releaseReservation(event.getOrderId());
    outboxRepository.save(OutboxEvent.of("InventoryReleased", event.getOrderId(), ...));
}
```

**Choreography trade-offs:**
```
✅ Loose coupling: services don't know about each other (only about events)
✅ Simple to add new participants: subscribe to existing events
✅ No single point of failure (no coordinator)
❌ Hard to reason about: saga flow is implicit (spread across services)
❌ Hard to monitor: "what's the current state of order saga for order-123?" requires querying all services
❌ Cyclic dependencies possible: Service A reacts to B, B reacts to A → infinite loop risk
❌ Testing is hard: must simulate all event interactions
```

#### Orchestration-Based Saga

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Orchestration / orchestrator** — One central component that drives the whole Saga: it tells each service what to do, waits for the answer, records progress, and decides the next step or the compensations. *(explained fully in "Learning Objectives" above)*

**State machine** — A model with named states and rules for moving between them. The orchestrator moves a Saga from `STARTED` to `INVENTORY_RESERVED` to `PAYMENT_COMPLETE` to `COMPLETE`, or into compensation. *(explained fully in "Intuition" above)*

**Saga state (`SagaState`)** — A database row that remembers where one Saga currently is: which order, which status, which step. Because it is stored in a database it survives restarts.

**`@Component`** — A Spring annotation meaning "this class is a managed building block". *(annotations explained in "Choreography-Based Saga" above)*

**Command bus (`commandBus.send(...)`)** — A mechanism that delivers a command message to the right service without the caller knowing how. You can picture it as a mail room.

**Command objects (`ReserveInventoryCommand`, `ChargePaymentCommand`, ...)** — Small data holders that describe an instruction and carry the data needed (order ID, total).

**Handler methods (`handleInventoryReserved`, `handlePaymentFailed`...)** — Methods that react to an incoming event: look up the Saga's state, update it, and send the next command. `state.setStatus(...)` changes a field; `sagaRepository.save(state)` writes it back; `findByOrderId` loads it.

**Compensating step (`RELEASE_INVENTORY`, `CANCEL_ORDER`)** — The undo actions sent in reverse order after a failure: first give back the stock, then cancel the order.

**Anti-pattern** — A habit that looks reasonable but usually causes trouble. "Smart orchestrator / dumb services" means putting all the business rules into the central controller, so the services become empty shells that just obey; the orchestrator turns into a mini-monolith.

**Coupling** — How strongly one part depends on another. Here services depend on the orchestrator's command format.

**Test in isolation** — Check one piece alone, without the rest of the system running.

**Dashboard** — A screen of charts and numbers showing the system's health.

**In-flight** — Started but not yet finished.

**Conditional branches / parallel steps** — *Branches* are "if this, do that, otherwise do something else" decisions. *Parallel steps* are steps that run at the same time instead of one after another.

**Long-running Sagas / resumable state** — Sagas that take hours, days, or weeks (for example waiting for a human approval). Because their state is stored, they can resume after pauses or restarts.

**Regulatory requirement / full audit trail** — A law or rule (for example in banking) that obliges you to keep a complete record of what happened and when. *(audit trail explained in "Importance" above)*

**When to use each** — The two fence lists give rules of thumb: choreography for short, simple, linear flows and independent teams; orchestration for complicated, long, or heavily audited flows.

</details>

A central orchestrator (a state machine) drives the saga. It calls each participant service directly (via command or API) and handles responses.

```java
// OrderSagaOrchestrator: state machine driving the saga
@Component
public class OrderSagaOrchestrator {
    
    // State machine definition:
    // STARTED → reserve inventory → INVENTORY_RESERVED
    //        → charge payment   → PAYMENT_COMPLETE
    //        → send notification → COMPLETE
    //
    // Compensations:
    // PAYMENT_FAILED → release inventory → INVENTORY_RELEASED → cancel order → CANCELLED
    // INVENTORY_INSUFFICIENT → cancel order → CANCELLED
    
    @Transactional
    public void startSaga(String orderId) {
        SagaState state = sagaRepository.save(SagaState.builder()
            .orderId(orderId)
            .status(SagaStatus.STARTED)
            .currentStep("RESERVE_INVENTORY")
            .build());
        
        // Send command to inventory service
        commandBus.send(new ReserveInventoryCommand(orderId, getOrderItems(orderId)));
    }
    
    @Transactional
    public void handleInventoryReserved(InventoryReservedEvent event) {
        SagaState state = sagaRepository.findByOrderId(event.getOrderId());
        state.setStatus(SagaStatus.INVENTORY_RESERVED);
        state.setCurrentStep("CHARGE_PAYMENT");
        sagaRepository.save(state);
        
        commandBus.send(new ChargePaymentCommand(event.getOrderId(), getOrderTotal(event.getOrderId())));
    }
    
    @Transactional
    public void handlePaymentFailed(PaymentFailedEvent event) {
        SagaState state = sagaRepository.findByOrderId(event.getOrderId());
        state.setStatus(SagaStatus.COMPENSATING);
        state.setCurrentStep("RELEASE_INVENTORY");
        sagaRepository.save(state);
        
        // Trigger compensation
        commandBus.send(new ReleaseInventoryCommand(event.getOrderId()));
    }
    
    @Transactional
    public void handleInventoryReleased(InventoryReleasedEvent event) {
        SagaState state = sagaRepository.findByOrderId(event.getOrderId());
        state.setCurrentStep("CANCEL_ORDER");
        sagaRepository.save(state);
        
        commandBus.send(new CancelOrderCommand(event.getOrderId(), "PaymentFailed"));
    }
}
```

**Orchestration trade-offs:**
```
✅ Explicit saga state: query the orchestrator to know where any saga is
✅ Easier to reason about: all logic in one place
✅ Easier to test: test the state machine in isolation
✅ Easier to monitor: one dashboard shows all in-flight sagas
❌ Orchestrator is a single point of coupling (not failure — it can be replicated)
❌ Services now depend on the orchestrator's command model (not just events)
❌ Can become a "smart orchestrator / dumb services" anti-pattern (logic leaks into orchestrator)
```

**When to use each:**
```
Use Choreography when:
  Simple linear flows (A → B → C, no complex branching)
  Team autonomy is critical (teams shouldn't share an orchestrator service)
  Adding new participants frequently (subscribe to existing events)

Use Orchestration when:
  Complex flows with conditional branches and parallel steps
  Need to track saga state centrally for monitoring and debugging
  Long-running sagas (days/weeks) that need resumable state
  Regulatory requirement: full audit trail of saga progression
```

### 2. The Outbox Pattern — Guaranteed Event Publication

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Atomically / atomic** — Happening as one indivisible step: all or nothing, never half-done. *(atomicity explained in "Importance" above)*

**The dual-write problem** — You need to write to *two* places (your database and Kafka) as if they were one. Because they are separate systems there is no single transaction across both, so one write can succeed while the other fails.
- *Analogy:* paying at a shop and updating your budget spreadsheet: you might remember one and forget the other.

**`db.save(order)` / `kafka.publish(event)`** — Pseudocode (plain, language-neutral instructions) for "store the order in the database" and "send the event to Kafka". The ✅ and ❌ show success or failure.

**Atomicity gap** — The window of time between two writes where one has happened and the other has not. If the system crashes or fails in this gap the two places disagree permanently.

**Stuck in PENDING** — The order's status never moves on because the event that should trigger the next step was never sent.

**Outbox pattern** — Save the order and a record of the event ("outbox row") in the *same* database transaction. A separate helper then reads the outbox rows and sends them to Kafka. Since the first step is one local transaction, either both rows exist or neither does.
- *Analogy:* writing a letter and putting it in your outgoing tray while doing the paperwork; the mailman collects trays later, so a letter is never lost even if the post office is closed for the afternoon.

**Outbox relay / message relay / polling** — The helper program that moves events from the outbox table to Kafka. *Polling* means asking repeatedly "anything new yet?" at a regular interval, like checking your mailbox every few minutes.

**Kafka** — The system that stores and delivers event streams. *(explained fully in "Prerequisites" above)*

**At-least-once** — A delivery promise: each message arrives one or more times, never zero times. Duplicates are possible; for example, the relay can crash after publishing but before marking the row done, and so publish again after restarting.

**Idempotent consumer** — A reader of messages that gives the same result whether a message arrives once or several times. The text says consumers "MUST be idempotent". *(idempotency explained fully in "Learning Objectives" above)*

**Debezium / CDC** — *CDC* (Change Data Capture) means watching a database for changes and turning each change into an event. *Debezium* is an open-source tool that does CDC for databases such as PostgreSQL and sends the events to Kafka, so you need no hand-written polling.

**WAL (Write-Ahead Log)** — A file in which a database first records every change before applying it, so it can recover after a crash. Debezium reads this log, which is why it sees every committed insert immediately and without querying the tables.
- *Analogy:* a shop's till roll: every sale is printed there first.

**Latency / sub-second** — *Latency* is the delay before something happens. "Sub-second" means less than one second.

**Schema** — The definition of a table: its columns and their types. The text shows it as a `CREATE TABLE` statement. *(schema explained in "Learning Objectives" above)*

**SQL keywords in the table definition:**
- `CREATE TABLE name (...)`: make a new table with the listed columns.
- `UUID`: a long random unique identifier like `3f2b8c1e-...`; `gen_random_uuid()` generates one automatically, and `DEFAULT` means "use this if no value is given".
- `PRIMARY KEY`: the column whose value uniquely identifies each row; no two rows can share it.
- `TEXT`: a column of text of any length. `NOT NULL`: the column must always have a value (`NULL` means "no value").
- `JSONB`: PostgreSQL's efficient format for storing JSON documents.
- `TIMESTAMP WITH TIME ZONE` (and `TIMESTAMPTZ`): a date-and-time that remembers its time zone; `NOW()` returns the current time.
- `-- text`: an SQL comment.
- `CREATE INDEX ... (published_at NULLS FIRST)`: an *index* is a sorted lookup structure, like a book's index, that makes searches fast; `NULLS FIRST` puts rows with no value first, so the relay can instantly find unpublished rows (those whose `published_at` is empty).

**Relay query** — `SELECT * FROM outbox_events WHERE published_at IS NULL ORDER BY created_at LIMIT 100;` means: take all columns (`*`) from the table, only rows not yet marked published (`IS NULL`), oldest first (`ORDER BY created_at`), at most 100 (`LIMIT 100`). `UPDATE ... SET published_at = NOW() WHERE id = ...` stamps the row as done. `FOR EACH event` is pseudocode for "repeat for every row".

**`kafka.produce(topic, payload)`** — Pseudocode for publishing a message to a topic.

**Aggregate ID/type, event type, payload** — Columns naming what the event is about, what kind of event it is, and its content.

**`order:123`, `OrderCreated`** — Examples of values: an identifier and an event name.

</details>

The fundamental problem: how do you update your database AND publish an event atomically?

```
The naive approach:
  1. db.save(order)       → commits locally ✅
  2. kafka.publish(event) → fails (Kafka unavailable) ❌
  
  Result: order created, event never published.
  Inventory service never gets "OrderCreated" → never reserves inventory.
  Order stuck in PENDING state forever.

The other naive approach:
  1. kafka.publish(event) → succeeds ✅
  2. db.save(order)       → fails ❌
  
  Result: event published, order not created.
  Inventory service receives "OrderCreated" → tries to reserve → order doesn't exist.
  
Both orderings have atomicity gaps.

The Outbox Pattern (dual-write with one transaction):
  1. In a SINGLE database transaction:
     a. db.save(order)            → order table
     b. db.save(outbox_event)     → outbox table (same DB, same TX)
  2. Transaction commits atomically (both or neither)
  3. A separate process (Outbox Relay) reads the outbox table and publishes to Kafka
     Message relay: polls outbox table, publishes each undelivered event, marks as delivered
     OR: Debezium CDC reads outbox table from WAL → publishes to Kafka (no polling needed)

Outbox table schema:
  CREATE TABLE outbox_events (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_id  TEXT NOT NULL,           -- e.g., order:123
    aggregate_type TEXT NOT NULL,          -- e.g., Order
    event_type    TEXT NOT NULL,           -- e.g., OrderCreated
    payload       JSONB NOT NULL,
    published_at  TIMESTAMP WITH TIME ZONE,
    created_at    TIMESTAMP WITH TIME ZONE DEFAULT NOW()
  );
  CREATE INDEX ON outbox_events (published_at NULLS FIRST);  -- query unpublished events

Outbox Relay (polling):
  SELECT * FROM outbox_events WHERE published_at IS NULL ORDER BY created_at LIMIT 100;
  FOR EACH event:
    kafka.produce(topic, event.payload)  -- at-least-once publish
    UPDATE outbox_events SET published_at = NOW() WHERE id = event.id;
  
  Guarantee: if relay crashes between produce and UPDATE → event is re-published (duplicate).
  Consumers MUST be idempotent (handle duplicate events).

Debezium CDC approach (preferred — no polling):
  Debezium reads PostgreSQL WAL → transforms INSERT on outbox_events → publishes to Kafka.
  Guarantee: event appears in Kafka exactly when it appears in the WAL.
  Advantage: sub-second latency (no polling delay), no relay service to maintain.
```

### 3. Idempotency in Sagas — The Critical Requirement

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Idempotency / idempotent** — An operation is idempotent if doing it several times gives the same end result as doing it once. Setting a value is idempotent; adding 1 to a counter is not. *(explained fully in "Learning Objectives" above)*

**At-least-once delivery** — The message system promises a message arrives one or more times, never lost, but it might repeat. Repeats happen on retries, restarts, and rebalances (when Kafka re-assigns which consumer reads which part of a topic). *(explained fully in "The Outbox Pattern" above)*

**Idempotency key** — A unique value (like the order ID or a message ID) that lets a service recognise "I have already handled this one".
- *Analogy:* a coat-check ticket: showing the same ticket twice doesn't give you a second coat.

**Duplicate / retry** — A *retry* is trying an action again after a failure or no reply. A *duplicate* is the same message arriving twice.

**Java constructs in the examples:**
- `String orderId = event.getOrderId();`: create a variable named `orderId` holding the order ID from the event.
- `existsByOrderId(orderId)`: asks the repository "is there already a record for this order?" (true/false).
- `log.info("... orderId={}", orderId)`: write a line to the application log; `{}` is replaced by the value. A *log* is a text diary of what the program did.
- `return;`: stop here, doing nothing more. This is how duplicates are ignored.
- `boolean success`: a variable that is either true or false.
- `success ? A : B`: shorthand "if success then A, otherwise B".
- `.orElse(null)`: if nothing is found use `null` (meaning "no value").
- `reservation == null || ... == RELEASED`: `||` means "or".
- `@Transactional`: run in one database transaction *(explained fully in "Choreography-Based Saga" above)*.

**Reservation record / status** — A row remembering that a reservation for this order exists and whether it is `RESERVED`, `FAILED` or `RELEASED`. Its existence is what makes repeating safe.

**Idempotent compensation** — The undo step also first checks "was it already undone?" so that, for example, a refund cannot be paid twice.

**Natural idempotency key** — A business ID that is already unique, such as `orderId` (one reservation per order).

**Event ID deduplication** — Every message has a unique `event_id`; the service stores IDs it has handled in a `processed_events` table and skips any message whose ID is already there. *Deduplication* means removing duplicates.

**Kafka retention** — How long Kafka keeps messages before deleting them. You only need to remember IDs for about that long (plus a safety margin), which is why old rows can be cleaned up.

**Unique constraint (`UNIQUE(order_id)`)** — A database rule that refuses a second row with the same value. A duplicate insert causes a "violation" error that the code catches and treats as "already done". `DEFAULT NOW()` fills in the time automatically.

</details>

Because events may be delivered more than once (Kafka at-least-once), every saga step and compensation must be idempotent.

```java
// Idempotent inventory reservation:
@Transactional
public void handleOrderCreated(OrderCreatedEvent event) {
    String orderId = event.getOrderId();
    
    // Check if already processed (idempotency key):
    if (inventoryReservationRepository.existsByOrderId(orderId)) {
        log.info("InventoryReservation already exists for orderId={}, skipping", orderId);
        return;  // idempotent: do nothing on duplicate
    }
    
    // Reserve inventory:
    boolean success = inventoryService.reserve(orderId, event.getItems());
    
    // Save reservation record (prevents duplicate processing):
    inventoryReservationRepository.save(InventoryReservation.builder()
        .orderId(orderId)
        .status(success ? ReservationStatus.RESERVED : ReservationStatus.FAILED)
        .build());
    
    // Publish result:
    String eventType = success ? "InventoryReserved" : "InventoryInsufficient";
    outboxRepository.save(OutboxEvent.of(eventType, orderId, ...));
}

// Idempotent compensation:
@Transactional
public void handlePaymentFailed(PaymentFailedEvent event) {
    InventoryReservation reservation = inventoryReservationRepository
        .findByOrderId(event.getOrderId())
        .orElse(null);
    
    if (reservation == null || reservation.getStatus() == ReservationStatus.RELEASED) {
        log.info("Reservation already released or not found for orderId={}", event.getOrderId());
        return;  // compensation idempotent: already done
    }
    
    inventoryService.release(event.getOrderId());
    reservation.setStatus(ReservationStatus.RELEASED);
    inventoryReservationRepository.save(reservation);
    
    outboxRepository.save(OutboxEvent.of("InventoryReleased", event.getOrderId(), ...));
}
```

**Idempotency key patterns:**
```
Pattern 1: Natural idempotency key (domain-level)
  orderId → only one reservation per order → re-processing is a no-op

Pattern 2: Event ID deduplication
  Each Kafka message has a unique event_id in its header.
  Service stores event_ids it has processed.
  On receive: check if event_id in processed_events table → skip if exists.
  
  CREATE TABLE processed_events (
    event_id   UUID PRIMARY KEY,
    processed_at TIMESTAMP DEFAULT NOW()
  );
  
  Risk: processed_events table grows forever → periodic cleanup needed
        (safe to delete records older than max Kafka retention + safety margin)

Pattern 3: Database unique constraint
  UNIQUE(order_id) on inventory_reservations table
  Duplicate insert → UNIQUE violation → caught and treated as "already done"
  Simplest approach for create operations
```

### 4. CQRS — Command Query Responsibility Segregation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CQRS (Command Query Responsibility Segregation)** — "Segregation" means separation. Use one model for *commands* (things that change data) and a different model for *queries* (things that only read). The two may have different table layouts, even different database products.
- *Analogy:* a restaurant has an order window (writes) and a menu board (reads); they are different things built for different jobs.

**Command / query** — A *command* asks to change something; a *query* only reads. *(explained fully in "Learning Objectives" above)*

**Write model / command side** — The data layout optimised for making correct changes. **Read model / query side** — The data layout optimised for showing information fast. *(introduced in "Importance" above)*

**Normalized schema (3NF)** — Third Normal Form: a standard set of rules for splitting data into tables so each fact is stored once (a customer's name is in one table, referenced by ID elsewhere). It keeps writes clean and safe. *(normalized/denormalized explained in "Importance" above)*

**Denormalized / `order_summary`** — A flat table with one row per order containing everything a screen needs, such as customer name and item count, so no joins are needed. A *join* is a database operation that combines rows from several tables; it costs time. "Join tax" is that cost.

**Index** — A sorted lookup structure that makes searching a table fast. *(explained fully in "The Outbox Pattern" above)* Adding many indexes speeds up reads but slows down writes, since each index must be updated on every write: that is one of the conflicts CQRS solves.

**Lock / blocking** — Long read queries that lock tables can make writers wait. *(see "Importance" above)*

**Read replica / scaling writes** — A *replica* is a copy of a database kept up to date for extra read capacity. Scaling reads by copying the write database is expensive, as the text notes.

**ACID / transactional** — The write side keeps strict guarantees. *(see "Importance" above)*

**Read your own writes** — After you change something you expect to see your change straight away. With a lagging read model you may not, which is the problem the text discusses later.

**Elasticsearch / MongoDB / Redis / BigQuery / Redshift** — Different database products suited to different jobs.
- *Elasticsearch:* a search engine that does fast full-text search and filtering by categories ("faceted filtering").
- *MongoDB:* a NoSQL database storing flexible JSON-like documents.
- *Redis:* an extremely fast in-memory data store, used for counters and caches. "Sub-millisecond" = less than one thousandth of a second.
- *BigQuery / Redshift:* cloud data warehouses (Google's and Amazon's) built to analyse huge amounts of data. A *nightly batch projection* means a read model rebuilt once a night rather than continuously.

**Eventual consistency / lag** — The read model is updated a moment after the write, so it "lags" behind. *(explained fully in "Prerequisites" above)* The text quotes about 100 ms to 1 s normally (ms = millisecond, one thousandth of a second).

**Java / JPA constructs:**
- *JPA / Hibernate:* tools that map Java objects to database tables (ORM, Object-Relational Mapping).
- `@Entity`, `@Table(name = "orders")`: "this class is stored in the table named orders".
- `@Id`: marks the primary key field. `@EmbeddedId`: a primary key made from several fields (here category + date).
- `@OneToMany(mappedBy = "order", cascade = ALL)`: one order has many items; `cascade = ALL` means saving/deleting the order also saves/deletes its items.
- Types: `UUID`, `String`, `int` (whole number), `BigDecimal` (exact decimal arithmetic, correct for money), `LocalDateTime` (date and time), `List<OrderItem>` (an ordered collection).
- `@Transactional`, `@KafkaListener`, `.orElseThrow`, builder, `save`: *(explained fully in "Choreography-Based Saga" above)*.
- `customerClient.getCustomer(...)`: calls the customer service to fetch its data once, so it can be copied (denormalized).
- `event.getItems().stream().map(i -> i.getProductName()).toList()`: take the items, and for each (`i`) pick its product name, collecting the names into a list.
- `Pageable`: asks for results one page at a time (e.g. 20 per page).
- `findByCustomerIdOrderByCreatedAtDesc`: a repository method whose name spells out the query: filter by customer, newest first (`Desc` = descending).
- `GROUP BY aggregation`: an SQL way to total data per group, e.g. revenue per category. Updating a precomputed `revenue_by_category_daily` table as events arrive replaces that heavy calculation at query time.

**Blast radius** — How much of a system is affected when one part fails.

**Multiple read models** — Several differently shaped copies of the same data, each built for one purpose. "Adding a new one needs only a new consumer" because the writer just publishes events.

**Schema evolution** — Changing the shape of events or tables over time. *(explained fully in "Learning Objectives" above)*

*Note:* the text mentions a "read-your-own-writes token (chapter in Section 12)"; that cross-reference may not match this chapter numbering. The idea of the token is explained in "Eventual Consistency Windows" below.

</details>

CQRS separates the write model (commands that change state) from the read model (queries that return data). The two models can have different schemas, different storage systems, and different scaling characteristics.

```
Traditional (no CQRS):
  One database → same tables for reads and writes
  
  Problem: reads and writes have conflicting requirements:
    Writes: normalized schema (3NF), transactional, ACID
    Reads: denormalized for fast queries, potentially stale OK
    
  Symptoms of the conflict:
    - Adding read-optimized indexes slows down writes
    - Denormalizing for a dashboard query breaks normalization
    - Read queries lock tables → blocking write transactions
    - Read scaling requires scaling write replicas (expensive)

CQRS solution:
  Write side (Command side):
    Normalized schema (orders, order_items, products — separate tables)
    Optimized for transactional writes
    Read your own writes: query write DB immediately after write
    
  Read side (Query side):
    Denormalized schema (order_summary: one row per order with all needed data)
    Optimized for specific read patterns (each dashboard gets its own read model)
    Can use different technology: PostgreSQL write DB → Elasticsearch read model
                                  or: MongoDB for flexible document queries
                                  or: Redis for sub-millisecond reads
    Eventual consistency: read model lags behind write model by seconds
```

```java
// Command side: normalized write model
// OrderRepository: standard JPA/Hibernate with normalized tables
@Entity
@Table(name = "orders")
public class Order {
    @Id UUID id;
    String customerId;
    OrderStatus status;
    BigDecimal total;
    LocalDateTime createdAt;
    
    @OneToMany(mappedBy = "order", cascade = ALL)
    List<OrderItem> items;
}

// Command handler: validates, executes, publishes event
@Transactional
public OrderId createOrder(CreateOrderCommand cmd) {
    // Validate
    customer = customerRepository.findById(cmd.getCustomerId())
        .orElseThrow(() -> new CustomerNotFoundException(cmd.getCustomerId()));
    
    // Execute
    Order order = orderRepository.save(new Order(cmd));
    
    // Publish event (Outbox pattern)
    outboxRepository.save(OrderCreatedEvent.from(order));
    
    return order.getId();
}

// Read side: denormalized read model (updated by event consumer)
// Separate table optimized for the "order list" dashboard:
@Entity
@Table(name = "order_summaries")
public class OrderSummary {
    @Id UUID orderId;
    String customerId;
    String customerName;   // denormalized from customer
    String customerEmail;  // denormalized from customer
    OrderStatus status;
    BigDecimal total;
    int itemCount;         // pre-computed
    LocalDateTime createdAt;
    LocalDateTime lastUpdatedAt;
    List<String> productNames;  // denormalized array
}

// Event consumer: updates read model when write model changes
@KafkaListener(topics = "order.events")
@Transactional
public void handleOrderCreated(OrderCreatedEvent event) {
    Customer customer = customerClient.getCustomer(event.getCustomerId());  // fetch once
    
    OrderSummary summary = OrderSummary.builder()
        .orderId(event.getOrderId())
        .customerId(event.getCustomerId())
        .customerName(customer.getName())        // denormalize
        .customerEmail(customer.getEmail())      // denormalize
        .status(OrderStatus.PENDING)
        .total(event.getTotal())
        .itemCount(event.getItems().size())
        .productNames(event.getItems().stream().map(i -> i.getProductName()).toList())
        .createdAt(event.getCreatedAt())
        .lastUpdatedAt(LocalDateTime.now())
        .build();
    
    orderSummaryRepository.save(summary);
}

// Query handler: reads from denormalized read model (fast, no joins)
public List<OrderSummary> getOrdersForCustomer(String customerId, Pageable pageable) {
    // Single table query, no joins, index on customerId
    return orderSummaryRepository.findByCustomerIdOrderByCreatedAtDesc(customerId, pageable);
}

// Different read model for analytics dashboard:
// Revenue by product category per day
@Entity
@Table(name = "revenue_by_category_daily")
public class RevenueByCategoryDaily {
    @Id @EmbeddedId CategoryDateKey key;  // (category, date)
    BigDecimal revenue;
    int orderCount;
    // Updated by event consumer → replaces complex GROUP BY aggregation at query time
}
```

**CQRS with multiple read models:**
```
Write DB: PostgreSQL (normalized, ACID)
          ↓ events (via Outbox + Kafka)
Read model 1: PostgreSQL order_summaries (for the orders list API)
Read model 2: Elasticsearch (for full-text search + faceted filtering)
Read model 3: Redis (for real-time dashboard counts)
Read model 4: BigQuery/Redshift (for analytics — nightly batch projection)

Each read model is optimized for its specific query pattern.
The write model never knows about the read models — it only publishes events.
Adding a new read model: just add a new event consumer. No write model changes.
```

**CQRS trade-offs:**
```
✅ Read and write sides scale independently
✅ Read model optimized for each specific query (no join tax)
✅ Write model stays normalized and clean
✅ Multiple read models from the same event stream
❌ Eventual consistency: a write may not be immediately visible in read model
   (typically 100ms-1s lag with Kafka; can be seconds under load)
❌ Complexity: two models to maintain, event consumers to operate
❌ "Read your own writes": if you write and immediately read, you may get stale data
   Mitigation: read from write DB for the immediate response after mutation,
               or use a read-your-own-writes token (chapter in Section 12)
❌ Schema evolution: changing events requires migrating read model projections
```

### 5. Event Sourcing — The Event Log as Source of Truth

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**State-based storage** — The usual way: the database keeps only the *current state* (order status = shipped). Old values are overwritten, so the history is gone.

**Event Sourcing** — Store each change as an *event* and never overwrite. The current state is *derived* by replaying them in order. The log of events is the source of truth. *(see "Importance" above)*
- *Analogy:* a bank statement lists every deposit and withdrawal; your balance is just the total of those lines. Traditional storage keeps only the balance.

**Event / immutable** — A record of a fact, written once and never modified. *Immutable* means unchangeable.

**Append-only** — You can only add to the end, never edit or delete earlier entries.

**Event Store** — The database holding these events in order. Each event has a sequence (or version) number, a type (OrderCreated...), and a payload (the details).

**Replay / reconstitute / apply** — To *replay* is to process events from first to last. To *reconstitute* an object is to rebuild it from its events. To *apply* an event is to update the in-memory state according to that event, e.g. applying `PaymentCompleted` sets the status to PAID.

**Aggregate** — A cluster of related data treated as one unit with its own rules, like an Order with its items. It is the thing whose events form one stream. **Stream** — all events for one aggregate (all of order 123's events).

**Projection** — A derived, read-friendly view built from events, such as the `order_summaries` table. *(see "Learning Objectives" above and "Projections" below)*

**Command (in the code `ship(...)`)** — A request to change something. The aggregate first checks the business rules (can't ship before payment) and, if allowed, *appends an event* instead of updating a field.

**Java constructs in the examples:**
- `public static Order reconstitute(List<DomainEvent> events)`: `static` means the method belongs to the class, not a single object; it takes a list of events and returns an Order.
- `for (DomainEvent event : events) { ... }`: a loop that repeats the block for each event in the list.
- `switch (event) { case OrderCreated e -> {...} ... default -> throw ... }`: modern Java syntax: pick the branch matching the event's type, name it `e`, and run the code after `->`. `default` handles anything unrecognised by raising an error. `this` refers to the current object. `throw new X(...)` raises an error. `IllegalStateException` is a standard error meaning "not allowed in the current state".
- `new ArrayList<>()`: create an empty, growable list. `pendingEvents`: events created but not yet saved.
- `Instant.now()`: the current moment in time.
- `forEach(event -> ...)`: do something for every item.

**Optimistic concurrency / version** — A way to handle two writers without locking: each writer remembers the version number it loaded, and when it saves, the store checks "is it still that version?". If someone else added events in between, the save fails (an `OptimisticLockException`) and the caller reloads and retries.
- *Analogy:* two people editing a shared document; the second save is refused if the page changed since they opened it.

**Event store schema (SQL):**
- `stream_id`: which aggregate; `stream_version BIGINT`: its position (a large whole number, "monotonically increasing" = only ever goes up); `event_type`, `event_data JSONB` (the payload), `event_metadata` (extra info such as `correlation_id` — an ID that ties together everything caused by one user action — `causation_id` — the ID of the event that triggered this one — and `user_id`); `recorded_at TIMESTAMPTZ`: when it was stored.
- `PRIMARY KEY (stream_id, stream_version)`: the *pair* must be unique, so inserting version 5 twice fails; this is the optimistic-lock trick. A "UNIQUE violation" is that failure; it is a *retryable conflict*.
- The three `CREATE INDEX` lines make lookups fast by stream, by time (for consumers catching up), and by event type. *(index explained in "The Outbox Pattern" above)*

**Snapshot** — A stored copy of an aggregate's state at version N so that loading means "snapshot plus the few later events". *(see "Learning Objectives" above)* The text's example: 200 events become 1 snapshot load plus 50 events.
- *O(1)* means the time does not grow with the amount of data ("constant time"). "Every N events (e.g. every 50)" is a policy you choose.

**Trade-off terms:**
- *Audit trail, temporal query, replay:* see "Importance" above.
- *Event compaction / archival:* shrinking or moving old events to cheaper storage.
- *Upcaster pattern:* code that converts old-format events to the new format when read. *(see "Event Schema Evolution" below)*
- *Ad-hoc SQL query:* a one-off question typed directly against the database ("all PAID orders in CA", where CA is California). It is hard on a raw event log because you would have to replay events to know the current status; you query a projection instead.
- *Learning curve / mindset shift:* the new way of thinking takes time to learn: no direct updates, only events.

*Note:* the numbers in the snapshot example (10,000 loads/s × 200 events) are illustrative, not measurements.

</details>

In traditional systems, the database stores the current state of an entity (the latest snapshot). In Event Sourcing, the database stores every event that has ever happened to the entity. Current state is derived by replaying events.

```
Traditional (state-based):
  orders table: { id: "o123", status: "shipped", total: 99.99, ... }
  The row shows the current state. The history is gone.
  
Event Sourced:
  order_events table:
  ┌─────────────────┬──────────────────────┬─────────────────────────────────────────┐
  │ sequence_number │ event_type           │ payload                                 │
  ├─────────────────┼──────────────────────┼─────────────────────────────────────────┤
  │ 1               │ OrderCreated         │ {customerId: "c789", items: [...]}      │
  │ 2               │ PaymentCompleted     │ {paymentId: "p456", amount: 99.99}     │
  │ 3               │ ItemShipped          │ {trackingNumber: "1Z999AA10123456784"} │
  │ 4               │ OrderDelivered       │ {deliveredAt: "2024-01-20T14:30:00Z"}  │
  └─────────────────┴──────────────────────┴─────────────────────────────────────────┘
  
  Current state (reconstructed by replaying events):
    start with empty order
    apply OrderCreated → order created, status=PENDING
    apply PaymentCompleted → payment recorded, status=PAID
    apply ItemShipped → tracking set, status=SHIPPED
    apply OrderDelivered → delivered time set, status=DELIVERED
  
  The event log IS the database. Projections (like order_summaries) are derived views.
```

```java
// Aggregate: derives state from events
public class Order {
    private String id;
    private String customerId;
    private OrderStatus status;
    private BigDecimal total;
    private String trackingNumber;
    private List<OrderItem> items = new ArrayList<>();
    
    // Reconstruct from event history:
    public static Order reconstitute(List<DomainEvent> events) {
        Order order = new Order();
        for (DomainEvent event : events) {
            order.apply(event);  // apply each event to build current state
        }
        return order;
    }
    
    // Apply each event type to update state:
    private void apply(DomainEvent event) {
        switch (event) {
            case OrderCreated e -> {
                this.id = e.getOrderId();
                this.customerId = e.getCustomerId();
                this.items = e.getItems();
                this.total = e.getTotal();
                this.status = OrderStatus.PENDING;
            }
            case PaymentCompleted e -> this.status = OrderStatus.PAID;
            case ItemShipped e -> {
                this.trackingNumber = e.getTrackingNumber();
                this.status = OrderStatus.SHIPPED;
            }
            case OrderDelivered e -> this.status = OrderStatus.DELIVERED;
            default -> throw new UnknownEventException(event.getClass());
        }
    }
    
    // Command: validate business rules, then append event
    public void ship(String trackingNumber) {
        if (this.status != OrderStatus.PAID) {
            throw new IllegalStateException("Cannot ship order in status: " + status);
        }
        // Don't update state directly — append event:
        appendEvent(new ItemShipped(this.id, trackingNumber, Instant.now()));
    }
    
    private List<DomainEvent> pendingEvents = new ArrayList<>();
    
    private void appendEvent(DomainEvent event) {
        this.pendingEvents.add(event);
        this.apply(event);  // update in-memory state immediately
    }
}

// Event Store repository:
public class EventStoreOrderRepository {
    
    public Order findById(String orderId) {
        // Load all events for this aggregate:
        List<DomainEvent> events = eventStore.loadEvents(orderId);
        if (events.isEmpty()) throw new OrderNotFoundException(orderId);
        return Order.reconstitute(events);
    }
    
    @Transactional
    public void save(Order order) {
        List<DomainEvent> newEvents = order.getPendingEvents();
        if (newEvents.isEmpty()) return;
        
        // Optimistic concurrency: expected version = events seen when loaded
        eventStore.appendEvents(order.getId(), newEvents, order.getVersion());
        // If another process appended events since we loaded → OptimisticLockException
        
        // Publish new events to Kafka (Outbox pattern):
        newEvents.forEach(event -> outboxRepository.save(OutboxEvent.from(event)));
        
        order.clearPendingEvents();
    }
}
```

**Event Store schema:**
```sql
CREATE TABLE event_store (
    stream_id        TEXT NOT NULL,       -- aggregate ID (e.g., "order:123")
    stream_version   BIGINT NOT NULL,     -- monotonically increasing per stream
    event_type       TEXT NOT NULL,
    event_data       JSONB NOT NULL,
    event_metadata   JSONB,               -- correlation_id, causation_id, user_id, ...
    recorded_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (stream_id, stream_version)
);

-- Optimistic concurrency: INSERT fails on duplicate (stream_id, stream_version)
-- If expected_version = 5 and another process already wrote version 5: UNIQUE violation
-- → retryable conflict (reload, re-apply command, re-save)

CREATE INDEX ON event_store (stream_id, stream_version);  -- fast load by stream
CREATE INDEX ON event_store (recorded_at);                 -- for catching up consumers
CREATE INDEX ON event_store (event_type, recorded_at);    -- for projections by event type
```

**Snapshots — performance optimization for large streams:**
```
Problem: an order with 200 events requires replaying 200 events on every load.
At 10,000 orders loaded per second: 2,000,000 event rows scanned/second. Expensive.

Snapshot: periodic serialization of the current aggregate state.
  Every N events (e.g., every 50 events): save a snapshot
  snapshot_store: { stream_id, version, snapshot_data, recorded_at }

Loading with snapshot:
  1. Load latest snapshot (O(1))
  2. Load only events AFTER the snapshot version (few events)
  3. Apply events since snapshot to snapshot state → current state

Without snapshot: 200 events loaded and replayed
With snapshot (every 50): load snapshot (v150) + replay events 151-200 = 50 events
```

**Event Sourcing trade-offs:**
```
✅ Complete audit trail: every state change is recorded and queryable
✅ Temporal queries: "what was the state of order-123 at 2024-01-15 14:00:00?"
   (replay events up to that timestamp)
✅ Event replay: rebuild any projection from scratch by replaying all events
✅ Debugging: production bug? replay events in a test environment to reproduce exactly
✅ Natural fit for CQRS: events are the stream that populates read models
❌ Storage grows forever (append-only) → event compaction / archival needed
❌ Schema evolution: old event formats must remain deserializable forever
   (or: upcaster pattern — transform old events to new schema at read time)
❌ Eventual consistency: projections lag behind the event store
❌ Complex queries on current state: must go through a projection
   (cannot do ad-hoc SQL SELECT on the event store for "all PAID orders in CA")
❌ Learning curve: team must internalize "no direct state update — only events"
```

### 6. Projections — Materializing Read Models from Events

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Projection** — A program (an event consumer) that reads events and keeps a ready-to-query table or view up to date. The table it maintains is the *read model*. *(see "Learning Objectives" above)*
- *Analogy:* an accountant reading the day's receipts and keeping a tidy summary sheet.

**Materialize** — Turn something computed into stored, ready-to-read data. A "materialized" view is saved as a real table, so reading it is instant instead of recalculated every time.

**Event handler (`@EventHandler`, `on(OrderCreated event)`)** — A method called whenever one particular kind of event arrives. The projection has one `on(...)` method per event type. Same method name, different input type: Java picks the right one by the type of event given.

**Axon Framework** — A Java toolkit specialised for CQRS and Event Sourcing. The comment says "or equivalent Kafka consumer", i.e. you could do the same with plain Kafka code.

**Java constructs in the example:**
- `@Component`, `@Transactional`, builder, `save`: *(explained fully in "Choreography-Based Saga" above)*.
- `findById(id).ifPresent(summary -> { ... })`: look up the record; only if it exists, run the code inside the braces (`summary` names the found record). This avoids errors if an event arrives for an unknown order.
- `summary.setStatus("PAID")`: change one field of the record. `setLastUpdatedAt`, `setTrackingNumber` are similar.

**Rebuild a projection** — Because the events are never lost, you can delete (*truncate* = empty) the read-model table, replay all events from the very beginning, and end up with the correct table again. This is useful when the projection's logic changes or a bug corrupted it.

**Catch-up mode** — The projection reads old events one after another from the start (or from where it last stopped) until it reaches the present.

**Live mode** — After catching up, it just processes new events as they arrive, typically as a Kafka consumer.

**Checkpoint** — A bookmark saying "I have processed everything up to event number N". It is stored in a table (`projection_checkpoints`) with the projection's name and `last_event_id`, so after a restart the projection resumes from the bookmark instead of from zero.
- *Analogy:* a bookmark in a book.

**At-least-once projection guarantee** — If the projection crashes after processing an event but before saving its checkpoint, that event is processed again on restart. Hence every handler must be idempotent (safe to repeat). *(idempotency explained fully in "Learning Objectives" above)*

**SQL snippets** — `projection_name TEXT PRIMARY KEY` (a text column that uniquely identifies each row), `last_event_id BIGINT` (a large whole number), `UPDATE ... SET ...` (change a stored value).

</details>

A projection is a consumer that reads events and builds a queryable view (read model).

```java
// Projection: builds the order_summaries read model from events
@Component
public class OrderSummaryProjection {
    
    @EventHandler  // Axon Framework handler, or equivalent Kafka consumer
    @Transactional
    public void on(OrderCreated event) {
        orderSummaryRepository.save(OrderSummary.builder()
            .orderId(event.getOrderId())
            .customerId(event.getCustomerId())
            .status("PENDING")
            .total(event.getTotal())
            .createdAt(event.getOccurredAt())
            .build());
    }
    
    @EventHandler
    @Transactional
    public void on(PaymentCompleted event) {
        orderSummaryRepository.findById(event.getOrderId()).ifPresent(summary -> {
            summary.setStatus("PAID");
            summary.setLastUpdatedAt(event.getOccurredAt());
            orderSummaryRepository.save(summary);
        });
    }
    
    @EventHandler
    @Transactional
    public void on(ItemShipped event) {
        orderSummaryRepository.findById(event.getOrderId()).ifPresent(summary -> {
            summary.setStatus("SHIPPED");
            summary.setTrackingNumber(event.getTrackingNumber());
            orderSummaryRepository.save(summary);
        });
    }
}

// Rebuild projection from scratch (when projection logic changes):
// 1. Truncate order_summaries table
// 2. Replay all events from event_store from beginning
// 3. Projection catches up to current state
// This is a powerful property: any read model can be rebuilt at any time
```

**Projection catchup and live streaming:**
```
Two modes:
  1. Catchup mode: read events from event_store sequentially from position 0
     (or from last checkpoint if partially caught up)
  2. Live mode: switch to consuming new events as they arrive (Kafka consumer)

Checkpoint tracking:
  projection_checkpoints table:
    projection_name TEXT PRIMARY KEY,
    last_event_id   BIGINT  -- last processed event sequence number
  
  On each processed event: UPDATE projection_checkpoints SET last_event_id = ?
  On restart: resume from last_event_id (no full replay needed)
  
  This is the "at-least-once" projection guarantee: events may be replayed on crash.
  Each event handler MUST be idempotent.
```

### 7. Event Schema Evolution

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Schema** — The agreed shape of a piece of data: its field names and types. *(explained fully in "Learning Objectives" above)*

**Schema evolution** — Changing that shape over time. With Event Sourcing it is hard because events are stored forever, so the system must read both the old and new shapes.
- *Analogy:* a form that gets a new box added; thousands of old filled-in forms still lack that box.

**Version (v1, v2)** — A number telling which shape an event has.

**JSON event example** — `{ "type": "OrderCreated", "amount": 99.99 }`: curly braces hold named fields. In v2 the single `amount` is split into `subtotal` and `tax`. The `//` text after fields is the chapter's comment (real JSON does not allow comments).

**Upcaster** — A small piece of code that sits between the event store and your handlers and upgrades each old event to the newest shape *when it is read*. The stored data is untouched; handlers only ever see the latest version.
- *Analogy:* a translator who converts an old-fashioned letter into modern language each time someone reads it.

**Java constructs in the upcaster:**
- `@Upcaster(type=..., fromVersion=1, toVersion=2)`: an annotation giving which event and versions this converter handles. *(annotations explained in "Choreography-Based Saga" above)*
- `JsonNode`: a Java object representing a JSON document. `.get("amount").asDouble()` reads the field as a `double`, a decimal number.
- `double tax = amount * 0.1;`: computes a 10% tax (`*` multiplies) and stores it; `subtotal = amount - tax`.
- `objectNode().put("customerId", ...)`: builds a new JSON document by adding fields one by one.

*Note:* the chapter uses `double` and an assumed flat 10% tax as a simplified example. Real systems should store money in exact types (like `BigDecimal` or whole cents) because `double` can produce tiny rounding errors, and a real upcaster would need the actual tax value, not a guess.

**Backward-compatible change** — A change where new code can still handle old data. Adding an *optional field* (one that may be missing) with a *default* (a fallback value used when it is missing) is backward-compatible: the handler checks "is subtotal null (missing)? then use amount with 0 tax". *Breaking change* means removing or renaming fields so older data no longer fits.

**Event versioning in type name** — Make `OrderCreatedV1` and `OrderCreatedV2` two distinct event types with a separate handler each. Simple but wordy.

**Schema Registry (Confluent)** — A central service that stores every version of every event schema and checks that new versions are compatible. *Confluent* is the company behind a popular distribution of Kafka.

**Avro** — A compact binary data format (not human-readable text like JSON) where each message is stored along with a reference to its schema. The chapter says Avro stores a "schema ID in the Kafka header": a *header* is extra labelling data attached to a message. When a reader opens a message it looks up the schema by that ID. Avro supports default values for new fields.

**Serialize / deserialize** — Converting an object to bytes or text for storage and sending (serialize), and back (deserialize).

</details>

Events are stored forever. Code changes. The challenge: old events with old schemas must still deserialize correctly years later.

```
Problem: Event v1:
  { "type": "OrderCreated", "customerId": "c789", "amount": 99.99 }

Business change: split "amount" into "subtotal" and "tax":
  Event v2:
  { "type": "OrderCreated", "customerId": "c789", "subtotal": 90.90, "tax": 9.09 }

The event store has millions of v1 events and new v2 events.
A projection must handle both.

Solutions:

1. Upcaster pattern (transform old events to new schema at read time):
   @Upcaster(type="OrderCreated", fromVersion=1, toVersion=2)
   public JsonNode upcast(JsonNode v1Event) {
     double amount = v1Event.get("amount").asDouble();
     double tax = amount * 0.1;
     double subtotal = amount - tax;
     return objectNode()
       .put("customerId", v1Event.get("customerId").asText())
       .put("subtotal", subtotal)
       .put("tax", tax);
   }
   // V1 events are automatically transformed to V2 before passing to handlers
   // Handlers only see V2 events

2. Optional fields with defaults (backward-compatible evolution):
   Event v2: add subtotal and tax as optional fields with defaults
   { "type": "OrderCreated", "customerId": "c789", 
     "amount": 99.99,        // kept for backward compat
     "subtotal": 90.90,      // new, optional
     "tax": 9.09 }           // new, optional
   
   V1 events: subtotal and tax are null → handler uses amount as subtotal with 0 tax
   V2 events: handler uses subtotal and tax directly

3. Event versioning in type name:
   "OrderCreatedV1", "OrderCreatedV2"
   Handlers: register separate handlers for each version
   Simple but verbose — separate handler code for each version

4. Schema Registry (Confluent Schema Registry for Avro):
   Events stored as Avro bytes with schema ID in Kafka header
   Schema Registry: stores all schema versions
   Avro evolution rules: adding optional fields is backward-compatible
   Consumer: reads schema version → uses registered schema for deserialization
   Avro automatically handles default values for new fields
```

---

## Step-by-Step Execution

### Designing the Order Saga from Requirements

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Requirement** — A statement of what the business needs the software to do.

**Failure scenario** — A planned-for way the process can go wrong (no stock, card declined, no shipper available). Good design lists each one and decides how to react.

**Participants (OrderService, InventoryService, PaymentService, ShippingService, NotificationService)** — The five microservices cooperating: orders, stock, money, delivery, and messages to the customer. *(microservice explained in "Difficulty" above)*

**Choreography vs Orchestration** — Decentralised event reactions versus a central controller. The design picks *orchestration* because five participants and several failure paths are too hard to follow when scattered. *(both explained fully in "Learning Objectives" above)*

**Command and event per step** — Each step has a command sent to a service and one or two possible result events, written `A OR B`: e.g. `ReserveInventory` command → `InventoryReserved` or `InventoryInsufficient`. `OrderSaga.createOrder → OrderService (CreateOrder command)` means "the Saga sends this command to that service".

**Fire-and-forget** — Send a message and do not wait for any reply. A confirmation email is a good candidate: if it fails, the order itself should not be undone.

**Refund** — Return money to the customer (`RefundPayment`); the compensation for a successful charge. **Release** — give reserved items back to available stock; the compensation for a reservation.

**Compensation chain** — On failure, undo completed steps in reverse order: shipping failure → refund payment → release inventory → cancel order.

**Saga state table (`order_saga_states`)** — A database table remembering each Saga's progress.
- `order_id TEXT PRIMARY KEY`: one row per order, unique ID. `status TEXT (...)`: the current state from the list shown. `current_step`, `failure_reason`: which step it is on and why it failed. `created_at`, `updated_at TIMESTAMPTZ`: date-and-time stamps.

**Idempotency key** — The value that identifies a repeated request; here the order ID. *(explained fully in "Idempotency in Sagas" above)*

**Timeout handling** — If no reply arrives within a set time (30 seconds), the Saga assumes failure and compensates so it never hangs forever. A *scheduled job* (a program that runs automatically at regular intervals) scans for Sagas stuck in `PENDING` too long and triggers compensation.

</details>

```
Business requirement:
  Placing an order involves:
  1. Create the order (OrderService)
  2. Reserve inventory (InventoryService)
  3. Charge the customer (PaymentService)
  4. Create a shipment record (ShippingService)
  5. Send confirmation email (NotificationService)
  
  Failure scenarios:
  - Inventory insufficient: cancel order, no charge
  - Payment declined: release inventory reservation, cancel order
  - Shipping unavailable: refund payment, release inventory, cancel order

Design decisions:
  
  Q: Choreography or Orchestration?
  A: Orchestration — because:
     - 5 participants with conditional failure paths (complex)
     - Need to track saga state for operations/debugging
     - Multiple compensating paths → hard to follow in choreography
  
  Q: What events/commands does each step use?
  A:
    Step 1: OrderSaga.createOrder → OrderService (CreateOrder command)
            → OrderCreated event
    Step 2: OrderSaga → InventoryService (ReserveInventory command)
            → InventoryReserved OR InventoryInsufficient event
    Step 3: OrderSaga → PaymentService (ChargePayment command)
            → PaymentCompleted OR PaymentFailed event
    Step 4: OrderSaga → ShippingService (CreateShipment command)
            → ShipmentCreated OR ShippingUnavailable event
    Step 5: OrderSaga → NotificationService (SendConfirmation command) [fire-and-forget]
  
  Q: What are the compensations?
  A:
    If InventoryInsufficient:     CancelOrder(orderId)
    If PaymentFailed:             ReleaseInventory(orderId) → CancelOrder(orderId)
    If ShippingUnavailable:       RefundPayment(orderId) → ReleaseInventory(orderId) → CancelOrder(orderId)
  
  Q: How do we handle saga state?
  A: Database table:
    order_saga_states:
      order_id TEXT PRIMARY KEY
      status TEXT (PENDING, INVENTORY_RESERVED, PAYMENT_COMPLETE, COMPLETE, COMPENSATING, CANCELLED)
      current_step TEXT
      failure_reason TEXT
      created_at TIMESTAMPTZ
      updated_at TIMESTAMPTZ
  
  Q: What is the idempotency key for each step?
  A: orderId is the natural idempotency key for all steps.
     Each service checks: "have I already processed orderId X?" → skip if yes.
  
  Q: What timeout handling is needed?
  A: If InventoryService doesn't respond in 30 seconds:
     OrderSaga: assume failure → compensate (as if InventoryInsufficient)
     This prevents sagas from hanging indefinitely.
     Implementation: scheduled job that checks for sagas in PENDING state > 30s → trigger compensation.
```

---

## Deep Dive

### Distributed Saga Failures — The "Lost Message" Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lost message** — A message that was sent but never arrived, for example because the messaging system (the *broker*, i.e. the Kafka server that stores and forwards messages) was briefly down before the event was *flushed*, meaning physically written out to storage.

**Timeout** — The maximum time the Saga waits for a reply before assuming something is wrong. *(explained fully in "The 2PC Problem at Scale" above)*

**Refund-after-success bug** — The sequence: the card was charged, the confirmation was lost, the Saga timed out and refunded, so the customer gets product and money back. The timeout interpreted "no news" as "failure", but no news can also mean "success whose report got lost". This is a general distributed-systems fact: you cannot tell a failed request from a lost reply.

**Outbox pattern** — Save the event in the same database transaction as the charge so it cannot be lost; send it when Kafka is back. *(explained fully in "The Outbox Pattern" above)*

**Generous timeout** — A deliberately long wait (5 minutes) so a short outage doesn't trigger wrong compensation; combined with *alerting* (automatically notifying the engineers) so that long waits are noticed.

**Idempotency of refunds** — The payment service must remember "I already refunded order X" to avoid refunding twice. *(see "Idempotency in Sagas" above)*

**Exactly-once** — The ideal that each message takes effect once. In practice engineers combine outbox + at-least-once delivery + idempotent handlers to get *effectively* exactly-once behaviour. *(explained fully in "Learning Objectives" above)*

</details>

```
Scenario: Saga step 3 (ChargePayment) sends a command to PaymentService.
  PaymentService processes the command (charges the card successfully).
  PaymentService publishes PaymentCompleted event.
  Event is LOST (Kafka broker temporarily unavailable before the event is flushed).
  
  OrderSaga: waiting for PaymentCompleted... (timeout 30 seconds)
  Timeout: saga assumes payment failed → triggers compensation.
  
  OrderSaga compensation:
    Sends RefundPayment command to PaymentService.
    PaymentService: "there is a charge for this order" → issues refund.
  
  But: the original charge succeeded! The customer is now refunded for an order
  that WAS successfully charged. The customer gets the product AND a refund.
  
This is why:
  1. PaymentCompleted event publication must use the Outbox pattern (durably stored)
  2. Saga timeout must be generous enough for transient Kafka unavailability
  3. PaymentService must track: "have I already issued a refund for orderId X?" (idempotency)
  
Better design:
  PaymentService uses the Outbox pattern → event stored in DB (same TX as charge)
  Even if Kafka is down: event relay will publish the event when Kafka recovers
  OrderSaga receives PaymentCompleted → proceeds
  Timeout: set to 5 minutes (long enough for Kafka recovery) with alerting

The "lost message" scenario is why outbox + at-least-once + idempotency is the
correct architecture. There is no "exactly-once" without this combination.
```

### Eventual Consistency Windows — The UX Challenge

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**UX (user experience)** — How the system feels to the person using it. Here the issue is what the user sees during the short moment when data is not yet consistent.

**Command side / read side** — Writing goes to the write model, reading comes from the read model. *(explained fully in "CQRS" above)*

**Read model lag** — The delay between a write and its appearance in the read model, because the event still has to travel through Kafka and be processed by the projection.

**Duplicate order** — The user, not seeing their order, clicks again, creating a second order. It is a good reason to make the create operation idempotent too.

**Read-after-write (read-your-own-writes)** — Right after a user changes something they must be able to see it. Option 1: show the details by reading directly from the write database, and use the read model only for lists.

**Client-side optimistic update** — The *client* (the app on the user's phone or browser, also called the *frontend*) immediately displays the expected result locally, assuming the server will agree. If the server later reports failure, it undoes the change and shows an error.
- *Analogy:* writing your name on a sign-up sheet in pencil, then inking it once confirmed.

**Consistency (causality) token** — After a write, the server returns a marker (such as a Kafka *offset*, the position number of a message in a topic). When reading, the client sends it, meaning "show me data at least as new as this". The read service waits briefly (up to 2 seconds) until its projection has processed that position.

**Offset** — A message's sequential position within a Kafka partition (like a page number).

**Uber Cadence / LinkedIn Espresso** — *Cadence* is Uber's open-source workflow engine (software that runs long multi-step processes reliably). *Espresso* is LinkedIn's internal distributed document database. They are mentioned as systems that use consistency-token ideas.

**UX messaging** — Simply tell the user honestly: "Your order has been submitted and will appear shortly".

</details>

```
CQRS read model lag scenario:
  User creates an order (hits the command side).
  Command returns: "Order created. ID: order-123."
  User immediately hits "My Orders" page (hits the read side / order_summaries).
  
  Order_summaries has not been updated yet (event is in Kafka, not yet consumed).
  User sees: old list, no order-123.
  User thinks: "Did my order go through?"
  User clicks "Create Order" again → duplicate order!
  
Solutions:
  
  Option 1: Read-after-write from the command side
    After creating the order: display order details from the write DB (not the read model).
    Only use the read model for list queries (where slight staleness is acceptable).
    
  Option 2: Client-side optimistic update
    Frontend: immediately add the new order to the list (locally).
    If the read model catches up: the local item is replaced with the real one.
    If creation failed: undo the local update (show error).
    
  Option 3: Consistency token / "causality token"
    After write: return a token representing the event position (e.g., Kafka offset 12345)
    Read request includes token: "I need data reflecting at least offset 12345"
    Read model service: if it has processed offset 12345, serve the request.
    If not: wait up to 2 seconds for the projection to catch up, then serve.
    (Used by Uber's Cadence, LinkedIn's Espresso)
    
  Option 4: Accept the inconsistency with UX messaging
    "Your order has been submitted and will appear in your history shortly."
    Many systems do this. Honest and simple. Often underrated.
```

---

## Real-World Example

### Netflix's Event-Sourced Billing System

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Netflix** — A company that streams films and series to hundreds of millions of paying subscribers. Charging that many people correctly every month is a large engineering problem.

**Subscription** — A customer's ongoing paid plan.

**Immutable event / replay** — Each billing action is stored as an unchangeable fact; replaying a customer's events shows exactly what happened. *(explained fully in "Event Sourcing" above)*

**Temporal query** — "What was user X's subscription status on date Y?" answered by replaying events up to date Y. *(see "Importance" above)*

**Regulatory compliance** — Following the laws that apply to your business, such as financial record-keeping rules.

**Backfilling analytics** — When you invent a new metric later, you can compute it for the whole past by replaying all stored events, as if you had measured from day one.

**Cassandra** — A NoSQL database built to store enormous amounts of data across many machines, with very fast appends. *Append-only writes* suit it well. *Partitioned by userId* means data is split into chunks (partitions) according to the user ID so one user's data sits together and different users spread over many machines.

**Consumer groups (Kafka)** — A set of consumer programs that share the work of reading a topic: each message goes to one member of the group. This is how projections are kept fast and updated in near real time. "Lag < 1 second" means the read models are less than a second behind.

**Avro / schema registry** — See "Event Schema Evolution" above for explanation.

**Snapshotting** — Periodically saving the current state so that rebuilding doesn't require replaying seven years of history. *(explained fully in "Event Sourcing" above)*

**Independently rebuildable projections** — Each read model can be deleted and recreated from the events without affecting others; Netflix tests this regularly, as you should test backups.

*Note:* the specific figures and technology details are presented in the chapter as an illustrative example and may not match Netflix's current internal systems exactly; treat them as a teaching case.

</details>

Netflix's billing system processes 200M+ subscriptions. They use a combination of Event Sourcing and CQRS:

**Event Sourcing for billing events:**
- Every billing action (subscription created, payment attempted, payment succeeded, payment failed, refund issued, subscription cancelled) is stored as an immutable event.
- Current subscriber state: derived from replaying events.
- Temporal queries: "what was the subscription status of user X on date Y?" — replay events up to that date.

**Practical benefits at Netflix scale:**
1. **Debugging billing issues:** when a customer calls about a wrong charge, replay their exact event sequence to see exactly what happened.
2. **Regulatory compliance:** immutable audit trail for billing — required by financial regulations.
3. **Backfilling analytics:** when a new analytics metric is needed, replay all historical events to compute it from day one.

**The projection architecture:**
- Primary event store: Cassandra (append-only writes, partitioned by userId)
- Projections: separate Cassandra tables per read model
- Near-real-time projection lag: < 1 second (Kafka consumer groups)

**Lessons from Netflix:**
- Event schema versioning is the hardest long-term problem. They use Avro with a schema registry.
- Snapshotting is critical: at 7 years of billing history, replaying from scratch takes minutes without snapshots.
- Projections must be independently rebuildable — and they test this regularly.

---

## Failure Scenarios

### Scenario 1: Compensation Out of Order (Phantom Compensation)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Phantom compensation** — An undo step that acts at the wrong moment, for instance releasing something that has not been reserved yet, or failing to release because it ran too early.

**Failure scenario** — A concrete story of how something can go wrong, used to design defences.

**Orchestration mode** — The Saga is driven by a central orchestrator. *(explained fully in "Learning Objectives" above)*

**GC pause (garbage-collection pause)** — Java and some other languages automatically clean up unused memory. Occasionally the program freezes briefly while this happens. During that time it cannot answer messages, making a healthy service look dead.

**Timeout** — The Saga's cutoff for waiting. *(explained fully in "The 2PC Problem at Scale" above)*

**Race / message reordering** — Messages sent in one order may arrive in another, and handlers may run in unexpected orders. Safe design must give the right result for *every* possible arrival order. The text walks through three orders.

**Leaked reservation** — Stock reserved but never released, so the count is permanently wrong. *(see "Why This Matters" above)*

**No-op** — "No operation": do nothing.

**Reservation status machine (NONE → RESERVED → RELEASED)** — A small *state machine* for the reservation: reserve is only allowed from NONE; release only from RESERVED. *(state machine explained fully in "Intuition" above)* The extra check "has cancellation been requested for this orderId?" makes a late reserve command get rejected.

**Semantic lock** — A flag recording that an operation is in progress or cancelled so later steps respect it. Here, a "cancelled" marker stops late forward steps. *Note:* in the wider literature "semantic lock" usually means an application-level flag marking a record as "being changed by a saga" (e.g. status `PENDING`); the marker described here works similarly but is sometimes called a tombstone or cancellation marker. Also note the example's GC pause is 5 seconds while its timeout is 30 seconds, so a 5 s pause alone would not trigger the timeout; read the pause as "long enough to exceed the timeout".

</details>

```
Order Saga in Orchestration mode.
Step 2 (InventoryService): saga sends ReserveInventory command.
InventoryService: slow response (GC pause, 5 seconds).

Saga timeout (30 seconds): No response → saga assumes InventoryInsufficient.
Saga: sends compensation ReleaseInventory command to InventoryService.

InventoryService: GC pause ends. Processes the original ReserveInventory command.
  Inventory RESERVED. Publishes InventoryReserved event.

InventoryService: then receives ReleaseInventory compensation command.
  Releases the reservation that was just made.

OrderSaga: receives InventoryReserved (delayed).
  BUT saga is already in CANCELLED state.
  Saga ignores InventoryReserved (idempotency: saga state = CANCELLED, cannot proceed).

Result: inventory was reserved and then immediately released. 
  Net effect: correct (no leaked reservation).
  
BUT: what if InventoryReserved arrived BEFORE the ReleaseInventory compensation?
  Saga (now CANCELLED) receives InventoryReserved → ignores (correct).
  Saga sends ReleaseInventory → InventoryService releases.
  
What if ReleaseInventory arrived BEFORE the InventoryReserved?
  InventoryService: "there is no reservation for orderId X" → no-op (idempotent).
  Then InventoryReserved processed: reservation created.
  ReleaseInventory already processed: reservation not released!
  
  LEAKED RESERVATION. Inventory count is wrong.

Fix: InventoryService tracks reservation status machine:
  States: NONE → RESERVED → RELEASED
  ReserveInventory: only succeeds if status = NONE
  ReleaseInventory: only succeeds if status = RESERVED
  
  If ReleaseInventory arrives before ReserveInventory:
    Status = NONE. Release is a no-op (nothing to release).
    ReserveInventory arrives later:
      Status = NONE → would create reservation.
      But check: has a cancellation been requested for this orderId?
      YES → reject the reservation (the saga is cancelled).
      
  This is the "semantic lock" pattern: saga sets a flag before compensating
  that prevents forward steps from proceeding after a compensation is initiated.
```

### Scenario 2: Read Model Stale During High Event Volume

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Black Friday** — The day after US Thanksgiving, famous for huge online shopping traffic; used here as an example of a sudden load spike.

**RPS (requests per second)** — How many requests arrive each second. 50,000 RPS means fifty thousand per second.

**Events/second, throughput** — How many events can be processed per second (40,000 here). When arrival rate exceeds processing rate, a backlog builds up.

**Lag** — How far behind the processor is: events waiting to be processed. Here: arriving 50,000/s minus processing 40,000/s = 10,000 extra per second; over an hour = 36,000,000 behind; 36,000,000 ÷ 40,000 per second = 900 s = 15 minutes. `×` means multiply, `÷` divide, `s` means seconds.

**Bottleneck** — The slowest part, which limits the whole system: here the projection consumer. *(explained fully in "Intuition" above)*

**Customer service** — The support team who answer customer complaints; a business symptom of stale data.

**Scale horizontally** — Handle more load by adding more machines or instances, rather than making one machine bigger.
- *Analogy:* opening more checkout lanes versus hiring one faster cashier.

**Kafka partitions** — A topic is split into partitions, each an ordered log; each can be read by one consumer in a group at a time, so 50 partitions allow 50 consumers in parallel (≈50× throughput). **Partition key** — The value (here the `orderId`) whose hash decides the partition, so all events of the same order land in the same partition, keeping their order.

**Batch / batch upsert** — Do many items in one operation instead of one by one. An *upsert* is "update the row if it exists, else insert it". PostgreSQL's `COPY` command bulk-loads data. "100× more efficient" is the chapter's estimate: fewer round trips to the database.

**Separate lightweight projection** — Keep a tiny table (`order_status_only`: just ID and status) for frequently-needed fields, which is fast to update, and a heavy full table for list screens.

</details>

```
Black Friday. Orders arriving at 50,000 RPS.
Event consumer (projection updater): can process 40,000 events/second.

Within 1 hour:
  Orders created: 50,000/s × 3600s = 180,000,000 new events
  Events processed by projection: 40,000/s × 3600s = 144,000,000
  
  LAG: 36,000,000 events behind (= 900 seconds = 15 minutes behind)
  
  order_summaries table: 15 minutes stale.
  Customers: see outdated order status. "Order placed 15 min ago, still showing Pending."
  Customer service: flooded with "where is my order" calls.
  
Root cause: projection consumer is the bottleneck.
  
Fix options:
  1. Scale projection consumers horizontally:
     Kafka topic: 50 partitions → 50 consumer instances → 50× throughput
     Each consumer handles its partition independently
     Requirement: order events for the same orderId must go to the same partition
     (use orderId as Kafka partition key → same orderId always on same partition)
  
  2. Batch projection updates:
     Consumer: collect 1000 events → batch INSERT/UPDATE into order_summaries
     Postgres: COPY or batch upsert → 100× more efficient than individual UPDATEs
  
  3. Separate projection for high-frequency fields:
     order_status_only table: only status, orderId (tiny row, fast update)
     order_summaries: full denormalized view (less frequent updates)
     "Order status" queries: use order_status_only (always fresh)
     "Order list": use order_summaries (acceptable lag)
```

---

## Performance Considerations

### Event Store Read Performance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance** — How fast and efficient a system is.

**Append-only / never updated** — Events are only added. This is friendly to disk speed because writing sequentially is fast.

**Index / index scan** — An *index* is a sorted lookup structure. An *index scan* uses it to jump straight to the wanted rows, like using a book's index instead of reading every page.

**O(log N + 50 rows)** — Big-O notation describes how work grows with data size. `N` is the total number of rows; `log N` grows very slowly (a million rows needs about 20 steps to find the right spot), and then you read the 50 rows you want. So the cost barely grows as the table gets bigger: "fast".

**SQL `SELECT ... WHERE ... ORDER BY`** — Fetch rows (`SELECT *` = all columns) that match a condition (`WHERE`), sorted (`ORDER BY`).

**Sequential scan / random I/O** — A *sequential scan* reads the whole table from start to end. *I/O* (input/output) is reading or writing the disk; *random I/O* means jumping around the disk, which is slow, while sequential reading is fast.

**KB / TB** — Kilobyte (about a thousand bytes) and terabyte (about a trillion bytes). 1 billion events × 1 KB = 1,000,000,000 KB = 1 TB.

**Full projection rebuild** — Replaying every event; at 1 TB it can take hours. Snapshots and parallel readers reduce that.

**Log-compacted topic** — Kafka can be set to keep only the most recent message per key. *Note:* compaction deletes older events for the same key, so it fits "latest state" data but not a complete event history; for a full event store use a time-/size-retention topic or a database.

**Consumer groups in parallel** — Several consumers reading different partitions at once to rebuild faster. *(explained fully in "Netflix's Event-Sourced Billing System" above)*

**Cassandra partition key / clustering key** — In Cassandra the *partition key* decides which machine/partition stores a row; the *clustering key* decides the sorted order of rows inside one partition. Using `(stream_id, partition_bucket)` as the partition key splits a huge stream into chunks of 1000 events (`stream_version ÷ 1000` = bucket number, rounded down). Each chunk is about 1000 × 1 KB ≈ 1 MB (megabyte, a million bytes), small enough for Cassandra, which prefers partitions of modest size.

</details>

```
Event store: append-only, never updated.
Read performance: determined by index design.

Loading an aggregate (order-123, 50 events):
  SELECT * FROM event_store WHERE stream_id = 'order:123' ORDER BY stream_version;
  Index: (stream_id, stream_version) → index scan, O(log N + 50 rows) → fast

Loading all events of a type (for projection rebuild):
  SELECT * FROM event_store WHERE event_type = 'OrderCreated' ORDER BY recorded_at;
  Index: (event_type, recorded_at) → good for per-type projection rebuild

Full projection rebuild (all events):
  SELECT * FROM event_store ORDER BY recorded_at;
  → Sequential scan: fast (no random I/O) but takes time for large stores
  → At 1 billion events × 1 KB each = 1 TB → full rebuild takes hours
  → Mitigation: snapshots reduce rebuild to "events since last snapshot" (much smaller)
  → Mitigation: store event_store in Kafka (log-compacted topics) → consumer groups can rebuild in parallel

Cassandra as event store (Netflix approach):
  Partition key: (stream_id, partition_bucket) → spreads large streams across partitions
  Clustering key: (stream_version) → ordered within partition
  
  stream_version ÷ 1000 = partition_bucket (bucket every 1000 events)
  → Each partition: max 1000 events × ~1 KB = ~1 MB (well within Cassandra partition limits)
  → Supports billions of events across millions of aggregates with consistent performance
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit costs you another. Engineering is full of them; nothing is free.

**Consistency (Strong vs Eventual)** — *Strong* consistency (ACID): everyone sees the latest data immediately. *Eventual*: brief disagreement, then convergence. *(both explained in "Importance" and "Prerequisites" above)*

**Complexity** — How hard the system is to build, understand, and operate. "Mindset shift" means that people must think differently, which raises the cost.

**Scalability** — How well it handles growth in load. "Poor (locking, SPOF)" for 2PC; "Excellent" for the others, because services don't wait for each other.

**Auditability** — How easily you can reconstruct what happened. Event Sourcing is "Excellent" because every change is stored.

**Table columns** — *2PC* (two-phase commit), *Saga (Choreography)*, *Saga (Orchestration)*, *CQRS*, *Event Sourcing* are the five options compared. *(each explained in earlier sections)* "Implicit flow" means that the sequence is hidden in many services; "explicit state machine" means it is written down in one place.

</details>

| Pattern | Consistency | Complexity | Scalability | Auditability |
|---------|------------|------------|-------------|--------------|
| 2PC | Strong (ACID) | Medium (framework handles it) | Poor (locking, SPOF) | Medium |
| Saga (Choreography) | Eventual | High (implicit flow) | Excellent | Low (flow is distributed) |
| Saga (Orchestration) | Eventual | Medium (explicit state machine) | Excellent | High (orchestrator owns state) |
| CQRS | Eventual (read model) | High (two models) | Excellent (scales independently) | Medium |
| Event Sourcing | Eventual | Very High (mindset shift) | Good (append-only) | Excellent (complete history) |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system that real customers use (as opposed to development or test environments). "Production considerations" are the things that matter once real users depend on it.

**Idempotent steps** — Every Saga step and compensation must safely tolerate repeats. *(explained fully in "Learning Objectives" above)* Duplicates occur during retries, consumer restarts and *rebalances* (when Kafka reassigns partitions among consumers, so a message may be redelivered).

**Duplicate charges / reservations / emails** — The concrete harm when a non-idempotent step runs twice.

**Outbox / atomicity gap** — Publish events only through the outbox, never directly. *(explained fully in "The Outbox Pattern" above)*

**Saga timeout** — Each step needs a limit after which the Saga assumes failure and compensates, otherwise it waits forever for a lost message.

**Semantic correctness** — A compensation must make business sense, not just reverse a row. "Refund payment" involves contacting the *payment processor* (the company that moves card money), recording the refund, and notifying other services.

**Projection lag** — How far behind the read model is; monitor it and alert (automatic warning) beyond about 5 seconds, before users notice at about 30 seconds. *(explained fully in "Scenario 2" above)*

**Schema versioning / `schemaVersion: 1`** — Put a version number field in every event from day one so you can tell old from new later. **Upcasters** convert old versions. **Breaking change** — removing or renaming required fields. *(explained fully in "Event Schema Evolution" above)*

</details>

1. **All Saga steps must be idempotent.** At-least-once delivery from Kafka means every handler will receive duplicate messages during retries, consumer restarts, and rebalances. If a step is not idempotent, it will produce duplicate charges, duplicate reservations, or duplicate emails.
2. **Use the Outbox pattern for event publication.** Never publish Kafka events outside of the same database transaction that updates your state. Without the Outbox, you have an atomicity gap that causes permanently lost events and stuck sagas.
3. **Implement saga timeouts.** A saga that is waiting for a message that was lost will wait forever without a timeout. Every saga step must have a timeout after which the saga assumes failure and triggers compensation.
4. **Design compensations for semantic correctness, not just reversal.** A compensation must produce a semantically correct state, not just undo the database change. "Refund payment" is not just deleting the payment record — it involves contacting the payment processor, recording the refund, and triggering downstream notifications.
5. **Monitor projection lag continuously.** A growing projection lag (> 5 seconds) indicates the consumer cannot keep up with the event rate. Alert and scale before the lag becomes user-visible (> 30 seconds).
6. **Plan for event schema evolution from day one.** Add schema versioning to every event from the start (`schemaVersion: 1` field). Implement upcasters for any event schema change. Never make breaking changes (remove or rename required fields) to existing events.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Direct HTTP calls vs message queues** — *HTTP* is the request/response protocol of the web: one program calls another and waits for the answer (*synchronous*). Messaging (*asynchronous*) means the sender drops a message and moves on. If a Saga uses direct HTTP and Inventory is down, the Saga is blocked; with a queue the message waits and is retried.

**Tight coupling / synchronous dependency** — Services that must both be up at the same moment, and know each other's details. *(coupling explained in "Orchestration-Based Saga" above)*

**Retry** — Trying again automatically after a failure.

**At-least-once / idempotent compensation** — Duplicates of compensation messages happen; a compensation that pays a refund twice on the second delivery is a "financial liability" (money lost). *(explained fully in earlier sections)*

**Domain clarity / domain model** — The *domain* is the business area you are modelling (shop orders, banking). A *domain model* is your code's representation of its concepts. Event Sourcing requires you to know the right events up front; renaming or splitting event types later means migrating stored history.

**State storage** — Ordinary storage of the current state. Start there and move to Event Sourcing only once the domain has settled.

**Strongly consistent read model / synchronous event handling in the same transaction** — Forcing the read model to update inside the same transaction as the write removes the delay, but also removes CQRS's benefit while keeping its complexity. *(CQRS explained fully in "CQRS" above)*

</details>

1. **Not making compensations idempotent.** "We only call compensation once, so it doesn't need to be idempotent." Wrong — the compensation message may be delivered multiple times (Kafka at-least-once). A compensation that issues a double refund on the second delivery is a financial liability.
2. **Using direct HTTP calls between saga participants instead of message queues.** Direct HTTP calls in a saga create tight coupling and synchronous dependencies. If InventoryService is down, the saga blocks. Use async messaging (Kafka) so each step can proceed independently, with retry built in.
3. **Building Event Sourcing before you have domain clarity.** Event Sourcing requires knowing the right events for your domain upfront. If your domain model changes (event types are renamed, split, or merged), the event store must be migrated. Start with traditional state storage and migrate to Event Sourcing when the domain is stable.
4. **CQRS without accepting eventual consistency.** The whole point of a separate read model is that it can be slightly stale. If you find yourself trying to make the read model strongly consistent with the write model (synchronous event handling in the same transaction), you've removed the benefit of CQRS while keeping all the complexity.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shared library vs standalone service** — A *library* is code copied into each program that uses it; a *service* is a separate running program. If orchestration logic is a shared library, each caller holds saga state in its own memory: it is lost on restart (*not durable*), cannot be inspected (*not observable*), and cannot be scaled on its own (*not independently scalable*). *(orchestrator explained in "Learning Objectives" above)*

**Aggregate** — A cluster of related data treated as one unit (Order, Account, Subscription). Event Sourcing suits these business aggregates. *(explained fully in "Event Sourcing" above)*

**Technical / infrastructure events** — Things like `LogEntry`, `MetricDataPoint`, `AuditLog`: log lines, measurements, and audit records. These are already append-only lists and don't need state rebuilt from them, so Event Sourcing adds needless work.

**Synchronous read-model update** — Updating the read model in the command handler's own transaction. The text says this "recreates the N+1 table problem"; *note:* this phrase is loose, since the classic N+1 problem is about many extra queries. The real issue is that a failure on either side now hurts the other (large *blast radius*: the area affected by a failure), and read models lose their flexibility. *(CQRS explained fully in "CQRS" above)*

**Projection checkpoint / Kafka offset** — The bookmark of how far events have been processed. If only in memory it is lost on restart. *Committing* the offset means telling Kafka "I'm done up to here". Store it durably (PostgreSQL, Redis) after each *batch* (group) of events. *(checkpoint explained fully in "Projections" above)*

**Durable store** — Storage that keeps data even after a restart or crash (a database; Redis if configured to persist).

</details>

1. **Saga orchestration logic in a shared library used by multiple services.** The orchestrator should be a standalone service with its own database for saga state. A shared library means saga state is in the caller's process — not durable across restarts, not observable, not independently scalable.
2. **Event Sourcing entire systems including technical/infrastructure events.** Event Sourcing is valuable for business domain aggregates (Order, Account, Subscription). Applying it to infrastructure concepts (LogEntry, MetricDataPoint, AuditLog) creates unnecessary complexity. These are naturally append-only and don't need aggregate reconstruction.
3. **CQRS read models updated synchronously in the command handler.** Some teams "optimize" by updating both the write DB and the read model in the same transaction. This recreates the N+1 table problem, negates read model flexibility, and creates blast radius between read and write failures.
4. **Not tracking projection checkpoint durably.** Tracking the Kafka offset only in memory → on consumer restart, projection replays from the beginning (or worse, from the committed offset which may be behind). Store the checkpoint in a durable store (PostgreSQL, Redis) and commit it after each batch of events is processed.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design that hints at a deeper problem, like a bad smell in a kitchen. It is not a proven bug.

**Data-layer vs API-layer coupling** — *API* (Application Programming Interface) is the official way one program asks another to do something. If a service reads another service's database tables directly, a table change breaks it, bypassing the API contract.

**Mutable state vs facts** — "CurrentOrderStatus: PAID" describes a changing present; "PaymentCompleted" is a permanent fact. Events should be the latter. *Mutable* = changeable.

**Read queries hitting the write database** — Defeats the point of separating reads and writes. *(explained fully in "CQRS" above)*

**Saga without timeout** — Waiting forever for a lost message. *(see "Production Considerations" above)*

**`UPDATE` / `DELETE` on an event store** — Changing or removing stored events destroys the audit trail; events are immutable.

**Phantom refund / negative balance exploit** — Issuing a refund without verifying the original charge exists could give money for nothing; attackers can exploit it to drive an account balance negative (to the company's loss).

**Read model too close to write model** — If the read model is a copy of the same tables, you get all of CQRS's cost with none of its benefit.

</details>

- **Saga steps that make direct DB calls across service boundaries** → services are coupled at the data layer, not just the API layer
- **Events that contain mutable state, not facts** → "CurrentOrderStatus: PAID" is not an event; "PaymentCompleted" is an event
- **Read model queries hitting the write database** → negates CQRS separation; read load affects write performance
- **Saga without timeout handling** → sagas waiting forever for lost messages
- **Event store with UPDATE or DELETE operations** → events are immutable; any mutation destroys the audit trail
- **Saga compensation that issues refunds before confirming the original charge exists** → phantom refunds (negative balance exploits)
- **CQRS read model that is too close to the write model** → if the read model is just a copy of the write tables, CQRS adds complexity with no benefit

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — One of the most senior roles in software engineering: someone who makes big design decisions for many teams and is expected to weigh costs as well as clever ideas. "Perspective" means how such a person thinks.

**Default vs solution to a specific problem** — A *default* is what you choose without thinking when nothing special applies. These three patterns are *not* defaults; use them only when you have the specific problem each one solves.

**Premature (applying them prematurely)** — Doing something too early, before the need is real. Premature complexity costs time and money without giving benefit.

**Saga / CQRS / Event Sourcing** — Saga: chain of local transactions with compensations. CQRS: separate write and read models. Event Sourcing: store events, derive state. *(each explained fully in earlier sections)*

**ACID transaction** — If all the data lives in one service and one database, use its ordinary all-or-nothing transaction; no Saga needed. *(explained fully in "Importance" above)*

**2PC "correctly rejected"** — Two-phase commit is the alternative you've already decided not to use because of locking and single-point-of-failure risks. *(explained fully in "The 2PC Problem at Scale" above)*

**Shared schema / read-optimized indexes** — One table layout serving both reads and writes. Adding indexes that make reads fast makes writes slower, causing conflict. *(index explained in "The Outbox Pattern" above)*

**Specialized read models** — Different views made for different purposes: a list view, an analytics dashboard, a full-text search index.

**Full-text search** — Searching for words anywhere inside text, like a web search, rather than exact matches on a field.

**Immutable audit trail (financial, regulatory, medical)** — A history that cannot be altered, needed in banking, laws and healthcare. *(see "Importance" above)*

**Domain evolves / replay with new projection logic** — If the business changes its mind about what to show, you can rebuild views from stored events using the new rules.

**Maturity path (Stage 1 – Stage 6)** — The sensible order in which teams add complexity as their needs grow: monolith with ACID; separate services with synchronous APIs (one program calls another and waits for the reply); asynchronous messaging with eventual consistency; Sagas; CQRS; Event Sourcing. Most teams should stop at Stage 4.

**Operational burden / marginal benefit** — *Operational burden* is the extra work of running and fixing a complex system every day; *marginal benefit* is a small gain. Paying a big burden for a small benefit is a bad deal.

</details>

The Saga pattern, CQRS, and Event Sourcing are not defaults — they are solutions to specific problems. Applying them prematurely adds significant complexity. The Principal Engineer's first question is always: do I actually have the problem these patterns solve?

**When you need Sagas:**
- Business operations span multiple services with their own databases.
- You need consistency (compensation) across those service boundaries.
- The alternative (distributed 2PC) is correctly rejected.
- If all the data is in one service/database: use ACID transactions. No Saga needed.

**When you need CQRS:**
- Read and write patterns are genuinely different in scale or shape.
- A single shared schema creates conflicts (read-optimized indexes hurt writes, or vice versa).
- You need multiple specialized read models (list view, dashboard, analytics, full-text search).
- If reads and writes have similar patterns and scale: a single model with good indexes is simpler.

**When you need Event Sourcing:**
- You need a complete, immutable audit trail (financial, regulatory, medical).
- You need temporal queries ("what was the state at time T?").
- Your domain evolves frequently and you need to replay events with new projection logic.
- If you don't need any of these: traditional state storage is simpler and well-understood.

**The maturity path:**
```
Stage 1: Monolith with ACID transactions (correct starting point)
Stage 2: Services with separate databases, synchronous APIs (simple, synchronous coupling)
Stage 3: Services with async messaging (Kafka), eventual consistency accepted
Stage 4: Saga pattern for cross-service business operations
Stage 5: CQRS for read/write separation and specialized read models
Stage 6: Event Sourcing for audit trail and temporal queries
```

Most teams should stop at Stage 4. Stage 5 and 6 add significant complexity that is only justified by specific requirements. Many companies have moved to Stage 5/6 prematurely, creating enormous operational burden for marginal benefit.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist where engineers examine a design for weaknesses before or after building it. The questions below are what a reviewer would ask.

**Documented Saga with explicit compensation steps** — A written description of each step and what undoes it for every way the step can fail. *(Saga and compensation explained fully in "Importance" above)*

**Outbox pattern / publishing outside a database transaction** — Check that all events go through the outbox; any place that sends to Kafka directly has the atomicity gap. *(explained fully in "The Outbox Pattern" above)*

**Idempotent and tested** — Safe to repeat, and proven by tests that deliver the same message twice. *(idempotency explained fully in "Learning Objectives" above)*

**Durable Saga state vs process memory** — State stored in a database survives restarts; state in *process memory* (the RAM of the running program) is lost when the program stops.

**Maximum Saga timeout** — The longest a Saga may wait; the question is what is done with ones that exceed it (compensate, alert a human?). *(timeout explained fully in "The 2PC Problem at Scale" above)*

**Projection lag / alert threshold** — How far the read model is behind, and the level (30 seconds here) at which an automatic warning fires. *(explained fully in "Scenario 2" above)*

**Rebuild all projections from scratch** — Replay every event to recreate every read model; ask how long that takes (hours at large scale) and whether there's a plan. *(see "Event Store Read Performance" above)*

**Schema registry / upcasters / breaking change** — Tools and techniques for changing event shapes safely. *(explained fully in "Event Schema Evolution" above)*

**Read-your-own-writes** — The user who wrote data should be able to read it back immediately. *(explained fully in "Eventual Consistency Windows" above)*

**Limiting Event Sourcing to where it adds value** — Use it for domains needing audit or temporal queries, not for everything.

</details>

1. For every business operation that spans multiple services: is there a documented Saga with explicit compensation steps for each failure mode?
2. Is the Outbox pattern used for all event publication? Are there any places where events are published outside of a database transaction?
3. Are all Saga steps and compensations idempotent? Is this tested?
4. Is Saga state stored durably (database), or in process memory?
5. What is the maximum saga timeout? What happens to sagas that exceed it?
6. For CQRS systems: what is the current projection lag? Is there an alert when it exceeds 30 seconds?
7. For Event Sourced systems: how long does it take to rebuild all projections from scratch? Is there a plan for when this must be done?
8. How are event schema changes managed? Is there a schema registry? Are upcasters in place for all breaking changes?
9. Are read-your-own-writes cases handled? (User writes data, immediately reads it, expects to see the write.)
10. Is Event Sourcing limited to domains where it provides specific value (audit, temporal queries), or applied broadly?

---

## Visual / Animation Specification

### Animation 1: Saga — Choreography Failure Path

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of how an animated explanatory diagram should look and move; it is instructions for a designer, not code.

**Service boxes** — Five labelled rectangles for the services (Order, Inventory, Payment, Shipping, Notification). *(microservice explained in "Difficulty" above)*

**Happy path** — The case where every step succeeds. Events flow left to right: OrderCreated → InventoryReserved → PaymentCompleted → ShipmentCreated → EmailSent. "Lights up green" = success.

**Failure path** — Payment fails: the box turns red and a `PaymentFailed` event is published.

**Compensation wave** — The undo steps rippling backwards: Inventory releases the reservation (a local transaction), publishes `InventoryReleased`; Order then cancels the order and publishes `OrderCancelled`. Yellow = "currently compensating", grey = "compensation done". *(compensation and choreography explained fully in "Importance" and "Learning Objectives" above)*

**Local transaction** — A normal all-or-nothing database transaction inside one service. **Distributed lock** — A lock held across services (none are used). **Coordinator** — A central controller (none exists in choreography). *(see "Importance" above)*

**Caption** — Short text under a picture explaining it.

</details>

**Five service boxes: OrderService, InventoryService, PaymentService, ShippingService, NotificationService.**

**Happy path (first 5 seconds):**
Arrows flowing left to right: OrderCreated → InventoryReserved → PaymentCompleted → ShipmentCreated → EmailSent. Each service box lights up green as its event is received.

**Failure path (second 5 seconds):**
Reset to start. OrderCreated flows. InventoryReserved flows. Then: PaymentService lights up RED. "PaymentFailed event published."

**Compensation wave (reverse direction):**
PaymentFailed → InventoryService receives it → ReleaseReservation local transaction → InventoryReleased event → OrderService receives it → CancelOrder local transaction → OrderCancelled.

Arrows now flow RIGHT TO LEFT (compensation direction). Each box lights yellow (compensating), then grey (compensated).

**Caption:** "Failure at step 3: compensation wave rolls back steps 2 and 1. No distributed lock. No coordinator."

### Animation 2: Event Sourcing — State Reconstruction

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Event log (append-only table)** — The ordered list of events, only ever added to. *(explained fully in "Event Sourcing" above)*

**Current state panel** — The picture of what the order looks like now, derived from the events. It starts empty.

**Applying events** — Events "play" one by one (every 500 ms = half a second); after each, the right panel changes: OrderCreated gives status PENDING, total $99.99, items [MacBook] (a laptop); PaymentCompleted gives PAID; ItemShipped sets the tracking number; OrderDelivered sets DELIVERED. *(apply and replay explained fully in "Event Sourcing" above)*

**Tracking number** — The code a carrier gives so you can follow a parcel. `1Z999...` resembles a UPS code.

**Timestamp format (`2024-01-20`)** — Year-month-day.

**UPDATE statement** — An SQL command that overwrites existing data. Event Sourcing uses none; it only adds events, so the full history is preserved.

</details>

**Left side: Event Log (append-only table). Right side: "Current State" panel.**

**Empty state:** Right side shows empty Order object.

Events play one by one (500ms intervals), each lighting up and being "applied" to the right panel:
1. OrderCreated → right side: {status: PENDING, total: $99.99, items: [MacBook]}
2. PaymentCompleted → right side: {status: PAID, paymentId: p456}
3. ItemShipped → right side: {status: SHIPPED, trackingNumber: 1Z999...}
4. OrderDelivered → right side: {status: DELIVERED, deliveredAt: 2024-01-20}

**Caption at the end:** "4 events → complete state. Add a new event → new state. No UPDATE statements. Full history preserved."

---

## Hands-On Tutorial

### Implementing the Outbox Pattern

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Outbox pattern** — Save the data change and the event in one transaction; send the event to Kafka afterwards from a separate process. *(explained fully in "The Outbox Pattern" above)*

**Tutorial / hands-on** — Following concrete steps with real code and commands to see the idea working.

**PostgreSQL** — A popular, free, open-source relational (table-based) database. The SQL block creates the `outbox_events` table: columns for a unique `id`, which entity the event is about, its type, the `payload` (JSON content), when it was published (`published_at`, empty until sent), and when it was created. The index lets the relay quickly find unsent rows. *(SQL keywords explained fully in "The Outbox Pattern" above)*

**Java relay code:**
- `@Transactional` on `createOrder`: the order and the outbox row are saved in one transaction.
- `Order.from(cmd)`: a helper that builds an order from the command. `order.getId().toString()` turns the ID into text.
- `OrderCreatedEvent.from(order)`: builds the event object from the order.
- `@Scheduled(fixedDelay = 500)`: a Spring annotation: "run this method repeatedly, waiting 500 ms after each run finishes". That is the polling loop. *(polling explained in "The Outbox Pattern" above)*
- `findByPublishedAtIsNullOrderByCreatedAtAsc(PageRequest.of(0, 100))`: repository method whose name says: rows where `publishedAt` is empty, oldest first; `PageRequest.of(0, 100)` = first page, 100 rows at most.
- `pending.forEach(event -> {...})`: run the block for each pending event.
- `kafkaTemplate.send(topic, key, value)`: Spring's tool for publishing to Kafka; the `key` (here the aggregate ID) decides the partition, keeping one entity's events in order. `topicFor(eventType)` picks the topic name.
- `event.setPublishedAt(Instant.now())` then `save`: mark as sent. If the program crashes between `send` and `save`, the event is sent again, which is why consumers must be idempotent. *(explained fully in "Learning Objectives" above)*

**Debezium shell commands (Bash)** — *(Debezium, CDC and WAL explained fully in "The Outbox Pattern" above)*
- `#` starts a comment in shell scripts.
- `docker run -d --name debezium ...`: Docker runs software in an isolated package called a *container*; `run` starts one; `-d` runs it in the background (*detached*); `--name debezium` names it.
- `\` at line end: the command continues on the next line.
- `-e NAME=value`: sets an *environment variable* (a named setting) inside the container: `GROUP_ID`, `BOOTSTRAP_SERVERS=kafka:9092` (where to find Kafka: host `kafka`, port 9092; a *port* is a numbered door on a machine), `CONFIG_STORAGE_TOPIC` and `OFFSET_STORAGE_TOPIC` (Kafka topics where Kafka Connect, the framework Debezium runs in, stores its settings and progress).
- `debezium/connect:2.5`: the container image (a ready-made software package) and its version 2.5.
- `curl -X POST URL -H "Header" -d '{...}'`: `curl` sends a web request from the command line; `-X POST` chooses the POST method ("create something"); `-H` adds a header (extra info; here, "the body is JSON"); `-d` provides the body. Port 8083 is Kafka Connect's REST API (a web interface for control).
- The JSON settings: `connector.class` (which connector type: PostgreSQL), `database.hostname` and `database.dbname` (where the database is and its name), `table.include.list` (watch only `public.outbox_events`), `transforms` and `EventRouter` (a built-in step that converts outbox rows into Kafka messages), `table.field.event.key` / `event.type` (which columns hold the message key and type), `route.topic.replacement` (how to name the target topic; `${routedByValue}` is filled in from the row).

*Note:* the connector JSON is abbreviated. A real setup also needs the database port, user, password, a replication plug-in (like `pgoutput`), and a topic prefix (`topic.prefix`) among other settings, and the host name `debezium` in the `curl` URL must match your environment.

</details>

```sql
-- PostgreSQL: Outbox table
CREATE TABLE outbox_events (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  aggregate_id  TEXT NOT NULL,
  event_type    TEXT NOT NULL,
  payload       JSONB NOT NULL,
  published_at  TIMESTAMPTZ,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX ON outbox_events (published_at NULLS FIRST, created_at);
```

```java
// Service: atomically saves order + outbox event
@Transactional
public Order createOrder(CreateOrderCommand cmd) {
    Order order = orderRepository.save(Order.from(cmd));
    
    outboxRepository.save(OutboxEvent.builder()
        .aggregateId(order.getId().toString())
        .eventType("OrderCreated")
        .payload(objectMapper.writeValueAsString(OrderCreatedEvent.from(order)))
        .build());
    
    return order;
}

// Outbox relay: polls and publishes (runs every 500ms)
@Scheduled(fixedDelay = 500)
@Transactional
public void publishPendingEvents() {
    List<OutboxEvent> pending = outboxRepository
        .findByPublishedAtIsNullOrderByCreatedAtAsc(PageRequest.of(0, 100));
    
    pending.forEach(event -> {
        kafkaTemplate.send(topicFor(event.getEventType()), 
            event.getAggregateId(), event.getPayload());
        event.setPublishedAt(Instant.now());
        outboxRepository.save(event);
    });
}
```

```bash
# Debezium CDC alternative (no polling — reads PostgreSQL WAL):
docker run -d --name debezium \
  -e GROUP_ID=1 \
  -e BOOTSTRAP_SERVERS=kafka:9092 \
  -e CONFIG_STORAGE_TOPIC=connect-configs \
  -e OFFSET_STORAGE_TOPIC=connect-offsets \
  debezium/connect:2.5

# Configure PostgreSQL connector:
curl -X POST http://debezium:8083/connectors -H "Content-Type: application/json" -d '{
  "name": "outbox-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.dbname": "orders",
    "table.include.list": "public.outbox_events",
    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.route.topic.replacement": "order.${routedByValue}",
    "transforms.outbox.table.field.event.type": "event_type"
  }
}'
# Debezium reads outbox_events inserts from WAL → publishes to Kafka automatically
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question for you to try before looking at the solution. They are grouped as *Conceptual* (explain ideas), *Architecture* (design something), *Quantitative* (calculate).

**2PC properties sacrificed** — What is given up for all-or-nothing: availability, speed, independence of services. *(2PC explained fully in "Importance" above)*

**Compensation vs rollback, Outbox, CQRS, Event Sourcing, projection, snapshot** — The five Conceptual questions ask for your own explanation of these. *(each explained fully in earlier sections)*

**Hotel booking system** — Exercise 6's scenario: reserve a room, charge a card, send an email; you define the state machine, commands, events, and compensations.

**Read/write contention** — Readers and writers competing for the same data, slowing each other; here analytics queries lock tables during checkout. *(contention and locking explained in "Importance" above)*

**Fintech startup / regulatory compliance / retention** — A *fintech* is a company that builds financial technology. *Retention* means how long records must be kept (7 years). *Regulatory compliance* is obeying the relevant laws.

**Balance on date Y / rebuild dashboards** — A temporal query and a projection rebuild from stored history.

**Events/second, KB, per day/per year** — A *rate* (10,000 per second) times an *average size* (1 KB, about a thousand bytes) gives data volume. `×` means multiply.

**Archival** — Moving old data to cheaper, slower storage so the active store stays small and fast.

**Probability** — A number from 0 to 1 (or 0%–100%) saying how likely an event is. *Independent* events don't influence each other; for those, probabilities multiply. The Saga question uses 5 steps each with a 1% chance of failure, and asks for the chance that none fail and the chance that at least one does.

</details>

**Conceptual:**
1. Explain why 2PC (Two-Phase Commit) fails at scale. What specific properties does it sacrifice?
2. What is the difference between a compensation and a rollback? Why does the distinction matter in practice?
3. What is the Outbox pattern? What problem does it solve? Why not just publish Kafka events directly after saving to the database?
4. Explain CQRS. What specific query/write conflict does it resolve? What consistency property must you accept?
5. What is Event Sourcing? What is a projection? What is a snapshot and why is it needed?

**Architecture:**
6. Design the complete Saga (with compensation) for a hotel booking system: reserve room, charge credit card, send confirmation email. Use orchestration. Define: state machine, commands, events, and compensations for each failure.
7. A team is experiencing read/write contention on their orders database: analytics queries lock tables during checkout. Propose a CQRS architecture. Define what the write model contains, what read models are needed, and how they are kept in sync.
8. A fintech startup needs to store complete transaction history for regulatory compliance (7-year retention), support temporal queries ("what was account X's balance on date Y?"), and rebuild dashboards from historical data. Which pattern(s) should they use and why?

**Quantitative:**
9. An event store receives 10,000 events/second. Events average 1 KB. How much storage does the event store consume per day? Per year? At what point would you need to implement event archival?
10. A Saga has 5 steps. Each step has a 1% probability of failure (independent). What is the probability that a saga completes without any compensation? What is the probability that at least one compensation is triggered?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Storage per day** — Data volume = events per second × bytes per event × seconds in a day. 10,000 × 1 KB gives 10,000 KB per second (10 MB, where MB = megabyte = a million bytes); a day has 24 × 60 × 60 = 86,400 seconds. Result 864,000 MB = 864 GB (GB = gigabyte, a billion bytes). Per year: × 365 = about 315 TB (terabytes, a trillion bytes each).

**Bold figures** — The result is shown in bold in the solution. `/s` means "per second", `/day` "per day".

**Archival threshold** — The point at which old events should be moved off the main store. Two triggers: *performance* (a full replay would take over 10 hours without snapshots) and *cost*.

**NVMe SSD** — SSD (Solid State Drive) is storage with no moving parts, much faster than old spinning disks; NVMe is a particularly fast type that connects directly to the computer's main data bus. It costs more per GB.

**$/GB-month** — The pricing unit: dollars per gigabyte stored for one month. At about $0.10, 315 TB (315,000 GB) costs 315,000 × 0.10 = $31,500 per month.

**Cold storage / hot store / S3 Glacier** — *Hot* storage holds data you read often (fast, expensive). *Cold* storage is for rarely-read data (cheap, slow to fetch). *S3* is Amazon's cloud file storage, and *Glacier* is its very cheap archive tier (about $0.004/GB-month = $1,260 per month for 315 TB). Old events move there after a year.

**Hot store < 1 year / snapshots** — Keep only the latest year on fast storage and use snapshots to avoid replaying the past. *(snapshot explained fully in "Event Sourcing" above)*

*Note:* the numbers are rough illustrations; cloud prices change over time and the "10 TB" threshold is a rule of thumb, not a fixed limit.

</details>

**Storage per day:**
10,000 events/s × 1 KB × 86,400 s/day = **864 GB/day**

**Storage per year:**
864 GB × 365 = **315 TB/year**

**Archival threshold:**
Most teams consider archival when active event store exceeds:
- Performance threshold: ~10 TB (full replay time > 10 hours without snapshots)
- Cost threshold: NVMe SSD at ~$0.10/GB-month → 315 TB/year × $0.10 = $31,500/month storage alone

Practical archival strategy: move events older than 1 year to cold storage (S3 Glacier: ~$0.004/GB-month = $1,260/month for 315 TB). Keep hot event store at < 1 year (315 TB × $0.10 = $31,500/month hot). Implement snapshots to reduce hot store reads.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Probability of independent events** — If each of 5 steps works with probability 0.99 (99%) and they don't affect each other, the chance that *all* work is 0.99 × 0.99 × 0.99 × 0.99 × 0.99.

**Exponent (0.99⁵)** — The small raised 5 means "multiply by itself 5 times". 0.99⁵ ≈ 0.951, so 95.1% of Sagas finish with no compensation.

**Complement (`1 - P`)** — The chance something happens at least once equals 1 minus the chance it never happens: 1 − 0.951 = 0.049 (4.9%).

**Orders per hour / "sagas/hour"** — 10,000 orders per hour × 4.9% = 490 Sagas an hour use compensation. Even a small per-step failure rate becomes a steady stream of compensations at scale.

**Compensation paths well-tested, monitored, alert on elevated rates** — Since compensation runs often, it must be as reliable as the success path; engineers watch the *rate* of compensations and get an automatic warning if it rises unusually. *(compensation explained fully in "Importance" above)*

</details>

**P(saga completes without compensation):**
Each step succeeds with P = 0.99.
5 independent steps: P(all succeed) = 0.99⁵ = **0.951** (95.1%)

**P(at least one compensation triggered):**
P(at least one failure) = 1 - P(all succeed) = 1 - 0.951 = **0.049** (4.9%)

At 10,000 orders/hour: 10,000 × 4.9% = **490 sagas/hour trigger at least one compensation.**
This is significant operational volume — compensation paths must be well-tested, monitored, and alert on elevated rates.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Typical questions that employers ask candidates, grouped by seniority. These first ones test basic understanding.

**Distributed transaction / microservices** — An all-or-nothing change across several databases or services; the problem is that locks and coordinators make it slow and fragile. *(explained fully in "Importance" above)*

**Saga and how it handles failures** — Sequence of local transactions with compensations. *(explained fully in "Importance" above)*

**Command vs event in CQRS** — A *command* is a request to change something that may be rejected ("ChargeCard"). An *event* is a fact that already happened ("CardCharged"). *(explained fully in "Learning Objectives" above)*

</details>

- What is a distributed transaction? Why is it a problem in microservices?
- What is a Saga pattern? How does it handle failures?
- What is the difference between a command and an event in CQRS?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Seniority levels (Beginner, Senior, Staff, Principal)** — Job levels, from early career up to the most senior. Higher levels get design and judgment questions rather than definitions.

**Choreography vs orchestration** — Event reactions without a boss versus a central conductor. *(explained fully in "Learning Objectives" above)*

**Outbox pattern and Kafka being temporarily unavailable** — The event is stored in the same database transaction as the data, so nothing is lost; a relay sends it when Kafka returns. *(explained fully in "The Outbox Pattern" above)*

**Event Sourcing, projection, schema changes** — Store events, derive state, and change old events' shapes via upcasters or a schema registry. *(explained fully in "Event Sourcing" and "Event Schema Evolution" above)*

**Read-your-own-writes problem** — After writing, the user may not yet see the change in the lagging read model. Solutions: read from the write side, optimistic update, consistency token, or honest messaging. *(explained fully in "Eventual Consistency Windows" above)*

</details>

- Explain the difference between Choreography and Orchestration Sagas. When would you use each?
- What is the Outbox pattern? How does it guarantee that events are published if Kafka is temporarily unavailable?
- What is Event Sourcing? What is a projection? How do you handle schema changes for events?
- Explain the read-your-own-writes problem in CQRS. How would you solve it?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A senior level above "Senior", responsible for designs spanning several teams.

**Ride-sharing platform** — An app like Uber or Lyft. The Saga: match a driver, charge the rider, pay the driver, send a receipt. You'd define the state machine, the commands and events, and the compensations (e.g. refund the rider if the driver can't be paid). *(state machine explained in "Intuition" above)*

**Projection lagging 10 minutes behind** — The read model is far behind. Diagnosis starts by finding the bottleneck: slow consumer, database writes, or too few partitions; fixes include parallel consumers, batching, and splitting hot fields. *(explained fully in "Scenario 2" above)*

**Three years of historical events / schema evolution** — Old shapes must still be readable; use versioning, upcasters, and a registry. *(explained fully in "Event Schema Evolution" above)*

</details>

- Design the Saga for a ride-sharing platform: match driver, charge rider, pay driver, send receipt. Include state machine, commands, events, and compensations.
- A CQRS system's projection is lagging 10 minutes behind the event stream. Walk through your diagnosis and the options to resolve it.
- How do you handle event schema evolution in an Event Sourced system with 3 years of historical events?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Evaluate a proposal** — Weigh a suggestion's benefits and costs, with criteria, rather than simply accepting it. *(Principal perspective explained in "Principal Engineer Perspective" above)*

**Event Sourcing for all 20 microservices** — Appropriate where history and temporal queries matter (financial accounts); inappropriate where simple current state is enough. *(explained fully in "Event Sourcing" above)*

**Double refund diagnosis** — A bug where a customer is refunded twice, usually because the compensation isn't idempotent and the message is delivered twice. To *reproduce* it means making the bug happen on demand (for example by delivering the same message twice in a test); *fix without losing data consistency* means correcting the code and repairing already-affected records. *(idempotency explained fully in "Learning Objectives" above)*

**Global banking platform data architecture** — The numbers in the question set the scale: 100M (100 million) accounts, 50B (50 billion) transactions over 10 years, 10-year history, *real-time fraud detection* (automatically spotting suspicious activity as it happens), and *end-of-day balance reporting* (a batch summary at the close of each day). A typical answer: Event Sourcing for the immutable ledger, CQRS for different views (fraud, balances), and Sagas for multi-step transfers.

</details>

- A team proposes using Event Sourcing for all 20 microservices in their platform. Evaluate the proposal: where is it appropriate, where is it not, and what criteria determine the distinction?
- Your order processing Saga has a bug in the payment compensation: it's sometimes issuing double refunds. Walk through how you would diagnose this, reproduce it, and fix it without losing data consistency.
- Design the data architecture for a global banking platform: 100M accounts, 50B transactions over 10 years, regulatory requirement for 10-year transaction history with temporal queries, real-time fraud detection, and end-of-day balance reporting. Which patterns would you use and why?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's main points.

**Business consistency** — The business data stays correct and in agreement (money isn't created or lost) even without a single all-or-nothing database transaction. *(ACID explained fully in "Importance" above)*

**Saga** — Chain of local transactions plus compensations; *Choreography* (event-driven, implicit flow) versus *Orchestration* (central state machine, explicit flow). *(explained fully in "Learning Objectives" above)*

**Outbox pattern** — Writes events to an outbox table in the same transaction as the state change; a relay (polling) or Debezium CDC publishes them to Kafka. *(explained fully in "The Outbox Pattern" above)*

**CQRS** — Normalized write model (commands) and denormalized read models (queries), updated by event consumers, giving an eventual-consistency window. *(explained fully in "CQRS" above)*

**Event Sourcing** — Events are the source of truth; state comes from replay; gives audit trail, temporal queries, rebuildable projections. Costs: ever-growing storage, schema evolution, and a mindset shift. *(explained fully in "Event Sourcing" above)*

**Idempotency is non-negotiable** — *Non-negotiable* means it cannot be skipped. With at-least-once delivery, duplicates are certain, so without idempotency you get duplicate charges, reservations and emails, and phantom refunds (refunds for charges that never happened). *(explained fully in "Learning Objectives" and "Scenario 1" above)*

</details>

These three patterns solve the fundamental problem of data management in distributed systems: how to maintain business consistency when ACID transactions cannot span service boundaries.

- **Saga:** Replaces distributed transactions with a sequence of local transactions connected by domain events, with explicit compensating transactions for rollback. Choreography (event-driven, implicit flow) vs Orchestration (centralized state machine, explicit flow). Key requirement: all steps must be idempotent; compensations must be semantically correct forward actions.
- **Outbox Pattern:** Guarantees atomic event publication by writing events to an outbox table in the same database transaction as state changes. A relay (polling or Debezium CDC) publishes from outbox to Kafka. Foundation for Saga reliability.
- **CQRS:** Separates write model (normalized, ACID, command-side) from read model (denormalized, optimized per query, query-side). Read model updated via event consumers. Consequence: eventual consistency window between write and read.
- **Event Sourcing:** Events are the source of truth; state is derived by replaying events. Provides complete audit trail, temporal queries, and rebuildable projections. Cost: append-only storage growth, schema evolution complexity, mindset shift from "update state" to "append events."
- **Idempotency is non-negotiable.** At-least-once event delivery means every handler will process duplicates. Without idempotency: duplicate charges, duplicate reservations, duplicate emails, phantom refunds.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each ✅ line is something you should be able to explain in your own words. If one is unclear, reread the matching section.

**Why 2PC fails, why Sagas are right** — 2PC locks data and relies on one coordinator; Sagas avoid both. "Not a compromise" means Sagas are the correct design for this setting, not a worse substitute. *(explained fully in "The 2PC Problem at Scale" above)*

**Orchestration Saga flow and compensation state machine** — The central controller steps through states and, on failure, moves into compensating states. *(explained fully in "Orchestration-Based Saga" above)*

**Outbox closes the atomicity gap** — Saving data and the event in one transaction removes the window where one is lost. *(explained fully in "The Outbox Pattern" above)*

**Compensation is a forward action, idempotency** — New action, not erasure; must be safe to repeat. *(explained fully in "Importance" and "Idempotency in Sagas" above)*

**CQRS consistency contract** — The write side is strongly consistent; the read side is eventually consistent. A *contract* is the promise each side makes. *(explained fully in "CQRS" above)*

**Temporal queries via replay up to T** — Replay only the events up to time T to see the past state. *(explained fully in "Event Sourcing" above)*

**Consumer parallelization + Kafka partitioning** — Reduce projection lag by running many consumers, each on its own partition, using the order ID as the partition key so each order's events stay in order. *(explained fully in "Scenario 2" above)*

</details>

- ✅ Why 2PC fails and why Sagas are the correct alternative (not a compromise)
- ✅ The exact flow of an Orchestration Saga including compensation state machine
- ✅ How the Outbox pattern closes the atomicity gap between DB write and Kafka publish
- ✅ Why compensation is a forward action (not a rollback) and what that means for idempotency
- ✅ The CQRS consistency contract: write model is consistent; read model is eventually consistent
- ✅ How Event Sourcing enables temporal queries (replay events up to timestamp T)
- ✅ Why projection lag under high event volume requires consumer parallelization + Kafka partitioning

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 19** — The next chapter, about keeping services healthy when they receive too much traffic.

**Rate limiting** — Capping how many requests a client (or service) may make in a period, e.g. 100 per minute, so no one can overwhelm the system.
- *Analogy:* a nightclub that lets people in at a fixed pace.

**Throttling** — Deliberately slowing down or delaying requests when load is high, rather than refusing them outright.

**Token bucket** — A rate-limiting method: a bucket fills with tokens at a steady rate; each request takes a token; no token means wait or reject. A full bucket allows a short burst.

**Leaky bucket** — A method where requests enter a bucket that drains at a constant rate, like water dripping through a hole; overflow is dropped. It smooths bursts into a steady flow.

**Sliding window** — A method that counts requests in the most recent period (e.g. the last 60 seconds) as that period moves forward continuously.

**Backpressure propagation** — A slow consumer signals upstream producers to send less. "Downstream" is the part that receives, "upstream" the part that sends.
- *Analogy:* a full conveyor belt station telling the previous station to pause.

**Load shedding** — Deliberately dropping some requests when overloaded, so the important ones still succeed instead of everything failing together.

**Fell over / degrades predictably / recovers automatically** — "Fell over" means crashed under load. *Degrade gracefully* means getting slower or offering fewer features instead of failing completely.

**Client-level vs service-level** — Limits applied per user or caller versus limits protecting the whole service.

</details>

**Chapter 19 — Rate Limiting, Throttling, and Backpressure.** You now understand how services reliably process business operations across boundaries. Chapter 19 covers what happens when services are overwhelmed: rate limiting (client-level and service-level), throttling policies (token bucket, leaky bucket, sliding window), backpressure propagation (how downstream slowness signals upstream producers to slow down), and load shedding (the decision to drop requests gracefully rather than fail catastrophically). The chapter where "my service fell over under load" becomes "my service degrades predictably and recovers automatically."
