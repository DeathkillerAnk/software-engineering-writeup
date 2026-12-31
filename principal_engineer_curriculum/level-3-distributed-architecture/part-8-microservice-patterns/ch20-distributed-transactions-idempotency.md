# Chapter 20 — Distributed Transactions and Idempotency

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 20. It leans on earlier chapters, but the boxes in this file explain every term again so you can read it on its own.

**Difficulty label (Advanced → Expert)** — A rating of how hard the material is. *Advanced* means it goes into fine detail that many working programmers do not fully know; *Expert* means it touches subtle problems that even experienced engineers get wrong. The arrow `→` simply means "ranging from this to that": the chapter starts at Advanced and ends at Expert. Do not be discouraged. Every word is explained from scratch in these boxes, and it is normal to read tricky parts twice.

**Transaction** — A group of changes that must be treated as one unit: either *all* of them happen, or *none* of them do.
- *Analogy:* moving money between two bank accounts. "Take $50 from Alice" and "give $50 to Bob" must both happen. If only the first happened, $50 would vanish.

**Distributed transaction** — The same idea, but the changes live on different computers that talk to each other over a network (a *network* is a set of computers connected by cables or Wi-Fi so they can send each other messages). Making "all or nothing" work across several computers is much harder than on one, because messages can be slow or lost and any computer can crash at any moment. This is the first half of the chapter title.

**Idempotency (adjective: idempotent)** — A property of an action: doing it many times has exactly the same effect as doing it once. This is the second half of the chapter title.
- *Analogy:* pressing the "up" button of an elevator. Pressing it once or five times, the elevator still comes once.
- *Counter-example:* ringing a doorbell is *not* idempotent: three presses, three rings.
- *Why it matters:* when computers talk over unreliable networks, they often have to repeat requests. Idempotent requests are safe to repeat.
</details>

Advanced → Expert

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Software / bug** — *Software* is the set of instructions that tells a computer what to do. A *bug* is a mistake in those instructions that makes the computer do something unintended.

**Service (e.g. "payment service")** — A program that runs continuously on a computer and does one job for other programs that ask it to. A *payment service* is a service whose job is to take money from customers. Other programs send it a *request* ("charge this customer $20") and it sends back a *response* ("done" or "failed").
- *Analogy:* a restaurant kitchen. Waiters (other programs) hand in orders (requests) and receive plates (responses).

**Charge (charging a card)** — Taking money from a customer's bank card as payment for something they bought.

**Network** — Computers connected so they can send messages to each other. The Internet is a giant network. Messages over a network take time and can be delayed, duplicated or lost.
- *Analogy:* a postal system. Letters usually arrive, but sometimes slowly, twice, or never.

**Timeout** — A rule that says "if I have not received an answer within N seconds, stop waiting and treat it as a problem." The program gives up waiting, but it does *not* learn what really happened on the other side.
- *Example:* you phone a friend, it rings for 30 seconds, you hang up. You still do not know if they were home.

**Network partition** — A situation where the network breaks into pieces so that some computers cannot reach others, even though every computer is still running fine.

**Unknowable ("did this operation succeed? is genuinely unknowable")** — After a timeout, the sender truly has no way to tell whether the other side did the work. The work may have happened and only the answer got lost, or the request may never have arrived.

**Retry** — Sending the same request again after a failure or timeout, hoping it works this time. Retries are necessary for reliability, but they are dangerous if the action is not idempotent.

**Exactly once / zero times / twice** — The ideal for a payment is that the charge happens exactly one time. *Zero times* means the customer got the product for free; *twice* means the customer paid double. Both are failures.

**State** — The information a system currently remembers (for example "this order is paid", "the stock count is 49"). Actions that change that information are called *state-changing*.

**Effect / side effect** — A real change in the world caused by an action: money moved, a row saved, an email sent. Reading information has no side effect; charging a card does.

**Duplicate** — The same request or message arriving more than once.

**Idempotency** — *Doing an action many times has the same effect as doing it once.* *(explained fully in "Difficulty" above)*

**Correctness** — The system always does the right thing, even when things go wrong (slow networks, crashes). A system that is only right when nothing fails is *not* correct.

**Distributed system** — A system built from many computers cooperating over a network so that, to users, it looks like one service. Online banking, Netflix and Uber are distributed systems. This chapter is where correctness meets that world.

**Financial-grade reliability** — A very high standard, like the one used for money: no lost money, no duplicated money, and a record that can be checked afterwards.

**Inventory deduction** — Reducing the "number in stock" count when something is sold. If it runs twice for one sale, the shop believes it has fewer items than it really does.

**API (Application Programming Interface)** — A set of agreed-upon requests that one program can send to another program (for example "charge this card"). *"API calls to external systems"* means your program asking a program owned by another company (like a payment processor) to do something.

**Database / database write** — A *database* is a program that stores information in an organised, long-lasting way (like a very strict digital filing cabinet). A *write* is saving or changing information in it.

**Async confirmation (asynchronous)** — Instead of waiting for an immediate "done" reply, the sender carries on and a confirmation arrives later, separately. Because the confirmation may arrive late, twice, or not at all, it is a classic source of duplicated or lost writes.

**"Must Know"** — The curriculum's top importance rating: do not skip this chapter.
</details>

**Must Know** — Money cannot be invented or destroyed by software bugs. When a payment service charges a customer, it must happen exactly once — not zero times (customer gets the product for free), not twice (customer is double-charged and furious). The unreliability of networks means that "did this operation succeed?" is genuinely unknowable in the presence of timeouts and network partitions. Idempotency is the engineering solution: design every operation so that calling it multiple times has the same effect as calling it once. This chapter is where distributed systems correctness meets financial-grade reliability. The same principles apply anywhere state must not be duplicated or lost: inventory deductions, API calls to external systems, database writes with async confirmations.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. The lines below name earlier chapters. You do not need to have read them, because the terms are explained here.

**Database / SQL** — A *database* stores information durably. *SQL* (Structured Query Language) is the language used to talk to the most common kind of database (a *relational* database, which stores data in tables with rows and columns, like a spreadsheet). In this chapter the SQL database used is PostgreSQL.
- *Example:* `SELECT name FROM users;` means "give me the name column from the users table".

**Consistency** — The promise that everyone looking at the data sees a sensible, agreed-upon version of it, not a half-updated mix.

**Consensus** — A way for several computers to agree on one decision (such as "which update came first?") even if some crash or messages get lost.

**Linearizability** — The strongest consistency promise: the system behaves as if there were only one copy of the data and each operation happened at one instant. After a write finishes, every later read sees it.
- *Analogy:* a single shared whiteboard. Once someone writes on it, everyone who looks afterwards sees the new text.

**Exactly-once semantics** — The guarantee that each message or request has its effect one time, not zero and not two. ("Semantics" just means "what it means / what is promised".)

**ACID** — Four promises a good database gives for a transaction. *Atomicity*: all steps happen or none do. *Consistency*: rules you defined (e.g. "balance cannot be negative") are never broken. *Isolation*: transactions running at once do not see each other's half-finished work. *Durability*: once the database says "saved", it survives a crash.

**Transaction** — A group of database changes treated as one all-or-nothing unit. *(explained fully in "Difficulty" above)*

**Unique constraint** — A rule you give the database: "no two rows may have the same value in this column". If a program tries to insert a duplicate, the database refuses. Because the database itself enforces it, it works even when many programs write at the same moment.
- *Example:* a "username" column marked UNIQUE: only one account can be called `sam`.

**`SELECT ... FOR UPDATE`** — A SQL command that reads a row and also *locks* it, so other programs that want to change it must wait. It stops two programs from updating the same row based on stale information.

**Saga** — A way to do a multi-step business process across several services without one giant transaction: each step is a small local transaction, and if a later step fails, earlier steps are undone by running *compensating actions* (e.g. "refund the payment").

**CQRS (Command Query Responsibility Segregation)** — Using one design for *writing* data (commands) and a separate design for *reading* it (queries), so each can be optimised.

**Event sourcing** — Storing a history of everything that happened (events such as "item added", "payment received") instead of only the current value. The current state is computed from the history.
- *Analogy:* a bank statement listing every deposit and withdrawal, rather than just today's balance.

**Outbox pattern** — A trick for saving data *and* announcing an event reliably: write the event into an "outbox" table in the *same* database transaction as the data, and let a separate helper publish outbox rows later. (Section 4 of this chapter explains it in depth.)

**At-least-once delivery** — A promise that a message will arrive one or more times (never zero), but possibly twice or more. It is the easy-to-provide guarantee, and it is why consumers must handle duplicates.

**Message queue / Kafka** — A *message queue* holds messages from one program (the *producer*) until another program (the *consumer*) reads them. *Apache Kafka* is a very widely used system of this kind that stores messages in ordered logs and can serve huge volumes. *Kafka exactly-once semantics* are special Kafka features that avoid duplicates.
</details>

Chapter 8 — Consistency, Consensus (linearizability, exactly-once semantics)
Chapter 12 — SQL Databases (ACID transactions, unique constraints, SELECT FOR UPDATE)
Chapter 18 — Saga, CQRS, Event Sourcing (Outbox pattern, at-least-once delivery)
Chapter 6 — Message Queues (Kafka exactly-once semantics)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to do after studying. The list below is the chapter's checklist.

**Idempotency key** — A unique label (such as `ik_abc123`) that the sender attaches to a request. If the same request is sent again with the *same* label, the receiver knows "I have seen this one" and does not repeat the work. The label identifies the *intent* ("charge for order 789"), not the individual attempt.
- *Analogy:* a receipt number. Handing the cashier the same receipt twice does not refund you twice.

**Structure, storage, expiry, scope (of a key)** — The four design decisions for an idempotency key. *Structure*: what the key looks like (random or built from known data). *Storage*: where the system remembers keys it has seen. *Expiry*: how long it remembers them before forgetting. *Scope*: what the key covers (one request? one order? one user per day?).

**Unique constraint** — A database rule that refuses duplicate values in a column. *(explained fully in "Prerequisites" above)*

**`INSERT ... ON CONFLICT`** — A PostgreSQL feature on the "add a new row" command. If adding the row would break a unique rule (the key already exists), you tell the database what to do instead of failing: ignore the new row (`DO NOTHING`) or update the existing one (`DO UPDATE`). It is how "insert if not already there" is done safely in one step.

**At-most-once / at-least-once / exactly-once** — The three delivery promises. *At-most-once*: tried once, never repeated, so it may be lost (0 or 1 times). *At-least-once*: repeated until confirmed, so it may be duplicated (1 or more times). *Exactly-once*: effect happens precisely once. The chapter shows each has a cost.

**Dual-write problem** — When one action must change *two separate systems* (e.g. a database and a message system), and they cannot be changed together atomically (as one indivisible step). One write may succeed and the other fail, leaving them disagreeing.

**Outbox pattern** — Save the data and an "event to publish" in one database transaction; publish later. *(explained fully in "Prerequisites" above)*

**Crash-before-commit / crash-after-commit** — Two moments a program can die. *Commit* is the instant a transaction becomes permanent. Before the commit, everything is thrown away; after it, the data is safe but the program may not have told anyone. A correct design must work in both cases.

**Retry** — Sending a request again after a failure. *(explained fully in "Importance" above)*

**Kafka exactly-once semantics; transactional producers; idempotent consumers** — Kafka can give a *producer* (a program that sends messages) transaction-like features, so that several messages are written as one unit with no duplicates. An *idempotent consumer* (a program that reads messages) remembers which ones it handled so repeats do nothing.

**Production system** — A real system serving real users, as opposed to a test or practice setup. "Identify and fix idempotency failures in existing systems" means finding duplicate-effect bugs in live code.
</details>

By the end of this chapter you will be able to:

1. Explain why network unreliability makes "did this operation succeed?" unanswerable and why this necessitates idempotency.
2. Design idempotency keys: structure, storage, expiry, and scope.
3. Implement database-level idempotency using unique constraints and `INSERT ... ON CONFLICT`.
4. Distinguish at-most-once, at-least-once, and exactly-once semantics — and explain the implementation cost of each.
5. Explain the dual-write problem and implement the Outbox pattern as the solution.
6. Design a distributed payment operation that is correct under: network timeout, retry, crash-before-commit, and crash-after-commit.
7. Apply Kafka exactly-once semantics (transactional producers + idempotent consumers).
8. Identify and fix idempotency failures in existing systems.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Frontend / checkout form** — The *frontend* is the part of an application the user sees and clicks (a web page or phone app). A *checkout form* is the page where a shopper enters payment details and presses a button like "Pay Now".

**HTTP (HyperText Transfer Protocol) and POST** — HTTP is the standard language browsers and apps use to talk to servers over the Internet. A *POST* request is the kind of HTTP message that means "here is some data; please act on it (create something)". Charging a card is done with POST.
- *Example:* `POST /payments` ≈ "please create a payment".

**Payment service / Stripe** — A *payment service* is the company's own program that handles payments. *Stripe* is a real company whose servers charge bank cards for online shops. The shop's payment service *calls the Stripe API* (sends it requests) instead of talking to banks itself.

**Response and "200"** — Every HTTP response starts with a three-digit *status code* telling the result. **200** means "OK, success". The chapter writes "returns 200" to mean "Stripe says it worked".

**Network hiccup / timeout** — A brief network glitch that makes a message vanish. The payment service waits 5 seconds, hears nothing, and *times out* (gives up waiting). It cannot tell whether the card was charged.

**Double charge / free order** — The two disasters: charging the customer twice, or giving them goods without charging.

**Idempotency key (retrying "with the same key")** — A label attached to a request so the receiver can recognise a repeat and return the *original* answer instead of doing the work again. *(explained fully in "Learning Objectives" above)*

**Foundation of financial-grade distributed systems** — "Call with a key, retry freely, get the same result" is the base technique every money-handling system builds on.
</details>

A customer clicks "Pay Now" on a checkout form. The frontend sends an HTTP POST to the payment service. The payment service calls the Stripe API. Stripe charges the card. The Stripe API returns 200. Then: a network hiccup. The payment service never receives the 200. The service times out after 5 seconds. From the payment service's perspective: did the charge happen? Unknown.

The payment service has two options:
1. Assume failure, return error to user. User clicks "Pay Now" again. Stripe is called again. **Double charge.**
2. Assume success, mark order paid. If the charge actually failed: **free order.**

Without idempotency, both outcomes are possible. The correct answer: retry the Stripe call with the same idempotency key. Stripe will recognize it as a duplicate and return the original response — without charging a second time.

This pattern — call with an idempotency key, retry freely, get the same result — is the foundation of financial-grade distributed systems.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. The quote box below is the chapter's one-paragraph model.

**Function and `f(f(x)) = f(x)`** — In maths a *function* `f` takes an input `x` and gives an output `f(x)`. Writing `f(f(x))` means "apply f, then apply f again to the result". If that equals `f(x)`, applying it a second time changes nothing. That is the formal definition of idempotent.
- *Example:* `f(x)` = "round x to a whole number". Rounding 3.7 gives 4; rounding 4 again gives 4. Idempotent.
- *Counter-example:* `f(x) = x + 1`. Applying twice gives x + 2, so it is not idempotent.

**Operation / state-mutating operation / side effect** — An *operation* is one action a program performs. *State-mutating* means it changes stored information. A *side effect* is such a lasting change (charging money, saving a row). Pure reading has none.

**At-least-once delivery** — Messages are guaranteed to arrive, but possibly more than once. *(explained fully in the "Prerequisites" block above)*

**Retry** — Sending again after a failure. The model says retries cannot be removed (they give reliability), so the *operations* must be made safe to repeat.

**Correctness property / "opt into"** — A *feature* you can switch on (like a checkbox) versus a *property* that is true only if you carefully design every operation to have it. Idempotency is the second kind: no database setting gives it to you for free.
</details>

> **An idempotent operation is one where f(f(x)) = f(x). Applying it multiple times produces the same result as applying it once. In distributed systems, this property is essential because at-least-once delivery is the only practical guarantee: messages will be delivered, but may be delivered more than once. The engineering challenge is not to eliminate retries (they're necessary for reliability) but to make the operations being retried idempotent. Idempotency is not a database feature you opt into — it is a correctness property you must design explicitly for every operation that has side effects.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — A gut-level understanding gained through a simple comparison, before the formal details.

**Doorbell vs light switch** — Two everyday devices. A *doorbell* is *not idempotent*: each press adds an effect (another ring). A *light switch set to "on"* is idempotent: after the first flip, more flips to "on" change nothing.

**State-mutating operation** — An action that changes stored information (flip a switch, save a payment). *(explained fully in "Mental Model" above)*

**Accumulate / converge** — To *accumulate* is to pile up (each doorbell press adds one more ring). To *converge* is to end up at the same result no matter how many times you repeat (the light ends "on").

**Retry / duplicate** — A *retry* is sending a request again; the repeated request is a *duplicate* of the first. The goal is that only the first one has any effect; later identical ones are recognised and just return the same answer.
</details>

Think of idempotency like a light switch vs a doorbell.

**Doorbell (not idempotent):** Pressing it once → one ring. Pressing it three times → three rings. Each press has an additional effect. The effect accumulates.

**Light switch (idempotent):** Flipping it to "on" once → light is on. Flipping it to "on" three more times → light is still on. No additional effect. The state converges to the same result regardless of how many times you apply the same operation.

In distributed systems, you want all state-mutating operations to behave like a light switch: calling them multiple times (due to retries) does not produce multiple effects. Only the first call has an effect; subsequent identical calls are recognized as duplicates and return the same result.

---

## Visual Explanation

### The Network Timeout Problem — Why Idempotency Is Required

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Client / server** — A *client* is the program that asks for something; a *server* is the program that answers. Here the client is the payment service and the server is Stripe. (The word "client" is relative: your payment service is a server to the website, but a client of Stripe.)

**Stripe and `POST /charges`** — *Stripe* is a company whose servers charge bank cards for online shops. `POST /charges {amount: 99.99}` is a request: the word `POST` is the HTTP method ("create something"), `/charges` is the path (what to create) and the part in curly braces is the data sent along.

**Request body / JSON** — The data attached to a request is its *body*. `{amount: 99.99}` is written in a style called *JSON* (JavaScript Object Notation): curly braces hold *key: value* pairs, like fields on a form (`amount` is the key, `99.99` is the value).

**Card charged / charge exists** — The money was really taken from the customer. `ch_123` is Stripe's ID for that charge, like a receipt number.

**Response and `200 OK`** — What the server sends back. `200 OK` is the status code for "success". The `▶` arrows in the diagram show messages travelling between the computers.

**Network failure / timeout** — The reply was lost on the way. The client waits 5 seconds, hears nothing, and gives up. This is a *timeout*. It does not know whether the charge happened, so the diagram marks the state as `UNKNOWN`.

**Dilemma** — A choice where every option has a downside. The diagram lists three:
- *Option A:* retry with no key. Stripe cannot tell it is a repeat, so it creates a *new* charge: $99.99 + $99.99 = $199.98. A **double charge**.
- *Option B:* give up and show "failed". The customer, reasonably, presses "Pay" again, which is a new request. Same double charge.
- *Option C:* retry with the *same idempotency key*. Stripe recognises it and returns the original result. Safe.

**Idempotency key / `Idempotency-Key` header** — A unique label that identifies one *intended* action. It is sent in a *header*, which is extra information attached to a request alongside the body (like the address and stamps on an envelope, separate from the letter). Example: `Idempotency-Key: ik_abc123`.

**UUID (Universally Unique Identifier)** — A long random-looking ID (such as `3f2b8c1e-...`) that is so unlikely to repeat that two computers can generate IDs independently and never clash. The client creates one *before* sending the request.

**Processed / stored response** — Stripe keeps a table: key → the answer it gave. On a repeat it looks up the key and returns the saved answer instead of running the charge again. This is called *replaying* the response.

**Idempotency window (24 hours)** — Stripe remembers each key for only 24 hours, then deletes it (*expires*). Remembering forever would cost too much storage, and a repeat after a day is almost certainly a brand-new purchase, not a network repeat.

**Business intent vs network retry** — A *network retry* is the same action re-sent because of a technical failure. A *business intent* is a genuinely new decision by the user ("buy another one"). The key should tell these apart.

**✅ / ❌** — Emoji used in the diagram for "good outcome" and "bad outcome".
</details>

```
Scenario: Payment Service calls Stripe to charge $99.99

Attempt 1:
  Client ──POST /charges {amount: 99.99}──▶ Stripe
  Stripe: processes charge, card charged ✅
  Stripe ──200 OK {charge_id: "ch_123"}──▶ [NETWORK FAILURE]
  Client: receives no response. Waits 5 seconds. TIMEOUT.
  
  State:
    Stripe: charge EXISTS (card charged $99.99)
    Client: UNKNOWN (did the charge happen?)

Client's dilemma:
  Option A: Retry the POST without idempotency key
    Stripe receives new POST → creates NEW charge → card charged AGAIN → $199.98 total
    Double charge ❌
    
  Option B: Do not retry, report failure
    Customer: sees "Payment failed"
    Customer: clicks "Pay Now" again → new charge → $199.98 total
    Double charge ❌ (customer-initiated retry)
    
  Option C: Retry with idempotency key
    Original: POST /charges {amount: 99.99} + Idempotency-Key: ik_abc123
    Retry:    POST /charges {amount: 99.99} + Idempotency-Key: ik_abc123 (SAME KEY)
    Stripe: recognizes same key → returns SAME response {charge_id: "ch_123"}
    No second charge. ✅

Idempotency Key flow:
  
  Client generates key: ik_abc123 (UUID, before the call)
         │
         ▼
  POST /charges + Idempotency-Key: ik_abc123
         │
         ▼
  Stripe checks: has ik_abc123 been processed?
    NO  → Process request → Store {ik_abc123 → response} → Return response
    YES → Return stored response (no re-processing)
         │
         ▼
  Response: {charge_id: "ch_123", status: "succeeded"}
  
  Second call with SAME key → same response, no new charge.
  
  Idempotency window: Stripe stores keys for 24 hours.
  After 24 hours: key expires → same key would be treated as new request.
  (But a retry after 24 hours is likely a new business intent, not a network retry)
```

---

## Core Concepts

### 1. The Three Delivery Semantics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Delivery semantics** — The rules that say how many times a sent message or request is *handled*. Three flavours exist.

**Message / request / acknowledgment (ack)** — A *message* or *request* is a unit of information sent from one program to another. An *acknowledgment* (ack) is a small reply saying "I got it".
- *Analogy:* registered post: the signature on return is the ack.

**At-most-once ("fire and forget")** — Send once and never retry. If something goes wrong, the message is simply lost. The effect happens 0 or 1 times.
- *Example:* a **UDP** packet. UDP (User Datagram Protocol) is an Internet message format that sends data without checking it arrived; it is fast and used for things like live video, where a lost frame is fine.
- *Another example:* *analytics events* (counting clicks on a website) where losing a few does not matter.
- *Problem:* any temporary glitch (a *transient failure*) means the work is never done.

**At-least-once (retry until acknowledged)** — Send, wait for the ack, and resend on timeout until it arrives. The effect happens 1 or more times; the receiver may process the same message twice.
- *Example:* a **Kafka** consumer (Kafka is a system that stores streams of messages for other programs to read). With *manual commit* the consumer tells Kafka "I have finished up to here" only after it has processed the messages. A crash before that report means the messages are delivered again.
- *Problem:* without idempotency, duplicates are processed twice.

**Exactly-once** — The effect happens precisely once, however many retries occurred. The chapter calls it the "gold standard" (the best, hardest target).

**Receiver / handler / "coordination state"** — The *receiver* is the program that gets the message; its *handler* is the piece of code that processes it. *Coordination state* means extra information the receiver must keep (such as a list of idempotency keys already seen) to spot duplicates. That bookkeeping is the cost of exactly-once.

**Transactional APIs (Kafka level)** — Kafka offers commands that group several writes into one transaction. They give a true exactly-once inside Kafka. *Practical* exactly-once means at-least-once delivery plus a handler that ignores duplicates, which is simpler and more common.

**"The impossible promise" / Byzantine / partitions** — Over a network that can lose messages, a sender can never be certain whether its last message arrived, so true "exactly-once *delivery*" is impossible. What we build instead is exactly-once *processing*: duplicates are delivered but ignored. *Network partitions* (see above) are one reason for the uncertainty.
- *Note:* the classic name for this impossibility is the **Two Generals Problem**. *Byzantine fault tolerance* (handling computers that lie or behave arbitrarily) is a related but different topic; the chapter's wording mixes them a little.
</details>

```
At-Most-Once (fire and forget):
  Message/request is sent at most one time.
  If it fails: it is NOT retried.
  Effect: 0 or 1 times.
  
  Implementation: send, don't retry, don't acknowledge.
  Use case: UDP packets, analytics events where loss is acceptable.
  Problem: any transient failure → operation not performed.
  
At-Least-Once (retry until acknowledged):
  Message/request is sent and retried until acknowledgment is received.
  Effect: 1 or more times (may be processed multiple times).
  
  Implementation: send + wait for ack + retry on timeout.
  Use case: Kafka default consumer (at-least-once with manual commit).
  Problem: without idempotency → duplicate processing.
  
Exactly-Once (the gold standard):
  Each message/request is processed exactly one time, regardless of retries.
  Effect: always 1 time.
  
  Implementation: at-least-once delivery + idempotent processing.
  Use case: payment processing, inventory deduction, financial ledger.
  Cost: requires coordination state (idempotency key storage) at the receiver.
  
  TRUE exactly-once: implemented at Kafka level using transactional APIs.
  PRACTICAL exactly-once: at-least-once + idempotent handlers (more common, simpler).

The impossible promise:
  "Exactly-once delivery" at the network layer is theoretically impossible
  (Byzantine fault tolerance, network partitions).
  What we actually mean: "exactly-once processing" = at-least-once delivery
  + idempotent receivers that detect and ignore duplicates.
```

### 2. Idempotency Key Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Idempotency key / deduplicate** — A caller-supplied label for one business intent; the server uses it to *deduplicate* (detect and discard repeats). *(explained fully in "The Network Timeout Problem" above)*

**Bit / entropy / "122 bits of entropy"** — A *bit* is the smallest piece of computer data: a 0 or a 1. *Entropy* measures randomness. 122 random bits means 2¹²² (about 5 × 10³⁶) possible values, so a clash between two random keys is astronomically unlikely.

**UUID v4** — A UUID (long unique ID) built from random numbers. Version 4 is the random flavour. It is *globally unique* in practice: no coordination between computers is needed.

**Deterministic composite key** — A key made by joining known facts instead of using random numbers: `{user_id}:{order_id}:{operation}:{timestamp_day}` gives `u789:ord123:charge:2024-01-20`. *Deterministic* means the same inputs always produce the same key, so a client can rebuild it if it lost the original. The curly braces are placeholders; the colons are just separators.
- *Risk:* a *collision* (two different intents getting the same key). A charge and a second charge of the same order on the same day would look identical.

**Client-side vs server-side generation** — *Client-side* means the key is made by the caller before the request. *Server-side* means the server invents it and returns it. The text explains why server-side fails: if the response is lost in a timeout, the client never learns the key and has nothing to retry with.

**Header / `uuid4()`** — A header is extra information attached to a request (see above). `uuid4()` is a Python function that makes a random UUID v4.

**Client-side database / status PENDING / COMPLETE** — A small store on the user's device (like a phone's local storage) where the client writes its progress: `PENDING` (sent, awaiting result) and `COMPLETE` (finished). If the app restarts, it can find the pending key and retry safely.

**Retry with the same key** — Always reuse the saved key for the same purchase attempt, so the server treats the repeat as a duplicate.

**Scope** — What a single key covers. *Per-operation*: one key per "charge order X". *Per-request*: one key per HTTP request (most common). *Per-user-per-day*: one key per user per calendar day, used for *rate limiting* (capping how many times someone may do something).

**Expiry / TTL** — How long the server remembers a key. *TTL* means "time to live": the lifetime before automatic deletion. Stripe: 24 hours. The chapter's other bullets describe storage that keeps keys until something deletes them.
- *Note:* Kafka does not really expire "idempotency keys" by consumer-group commit; that line is a loose description of how long duplicates can occur.

**Cleanup / scheduled job** — A *scheduled job* is a program that runs automatically at set times. Here it deletes keys older than the expiry so storage does not grow forever.

**Window of risk** — Before cleanup, a retry is recognised; after cleanup, the same key is treated as new. That is acceptable because payment clients should not retry after 24 hours.
</details>

An idempotency key is a unique identifier provided by the caller that represents a specific business intent. The server uses it to deduplicate duplicate requests.

```
Structure of a good idempotency key:
  - UUID v4 (random, 122 bits of entropy, globally unique)
  - Or: deterministic composite key (for client reconstruction):
    {user_id}:{order_id}:{operation}:{timestamp_day}
    e.g., "u789:ord123:charge:2024-01-20"
    Deterministic: client can reconstruct the key if the original is lost
    But: risk of collision if same key represents different business intents
    → UUID is safer for general use

Generation: client-side (before the request)
  Key MUST be generated before the request is sent.
  If generated server-side: the key is only known AFTER the request arrives.
  But: the timeout happens before the response arrives → key is lost → retry has no key.
  
  Client flow:
    1. Generate UUID: idempotency_key = uuid4()
    2. Store in client-side database: {order_id: "ord123", key: "ik_abc123", status: PENDING}
    3. Send request with key in header: Idempotency-Key: ik_abc123
    4. On success: update client-side record: {status: COMPLETE, charge_id: "ch_123"}
    5. On timeout/failure: retry with SAME key (loaded from client-side DB)
    6. On success of retry: same as step 4

Scope:
  Per-operation: one key per "charge for order X"
  Per-user per-day: one key per user per calendar day (rate limiting use case)
  Per-request: one key per HTTP request (most common)

Expiry:
  Stripe: 24 hours (standard for payment idempotency windows)
  Kafka transactional: indefinite (until consumer group commits)
  Database unique constraint: indefinite (until deleted)
  
  Cleanup: scheduled job deletes processed idempotency keys older than expiry.
  Before cleanup: client retries within the window → recognized as duplicate.
  After cleanup: same key treated as new request (design intent: should not happen
                 for payment operations; clients should not retry after 24 hours).
```

### 3. Database-Level Idempotency

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Database-level idempotency** — Letting the database itself refuse duplicates. This is the most dependable method because the database handles many simultaneous requests safely.

**Table, row, column** — A relational database stores data in *tables*. A table is like a spreadsheet: each *column* is a named field (like `amount_cents`) and each *row* is one record (one payment).

**SQL / statement / comment `--`** — *SQL* is the language used to command the database. Each instruction ends with `;`. A line starting with `--` is a *comment*: notes for humans, ignored by the database.

**`CREATE TABLE`** — Makes a new table and lists its columns with their types and rules.

**Data types** — `UUID` (a unique ID), `TEXT` (any text), `BIGINT` (a very large whole number, up to roughly 9 quintillion), `INT` (a smaller whole number), `CHAR(3)` (exactly three characters, e.g. the currency code `USD`), `TIMESTAMPTZ` (a date and time that includes the time zone), `JSONB` (JSON data stored in a compact searchable form).

**`PRIMARY KEY`** — A column (or set of columns) whose value uniquely identifies every row and can never be empty. Think of it as a passport number.

**`NOT NULL` / `NULL`** — `NULL` means "no value". `NOT NULL` forces the column to always contain something.

**`UNIQUE`** — The unique constraint: no two rows can share the same value in that column. Here it is put on `idempotency_key`, so a second payment with the same key is rejected by the database.

**`DEFAULT` / `gen_random_uuid()` / `NOW()`** — `DEFAULT x` fills in a value automatically when none is given. `gen_random_uuid()` produces a random UUID; `NOW()` produces the current date-time.

**Money as `amount_cents`** — Prices are stored as whole numbers of cents (`9999` = $99.99). Decimal fractions can cause tiny rounding errors, so money is kept as integers.

**`CREATE INDEX ON payments (order_id)`** — An *index* is a sorted lookup structure, like the index at the back of a book, that lets the database find rows by that column quickly. `DESC` means sorted newest-first.

**`INSERT INTO ... VALUES (...)`** — Adds a new row. The first list names the columns; `VALUES` gives the data in the same order. Text is wrapped in single quotes.

**`ON CONFLICT (idempotency_key) DO NOTHING`** — "If a row with this key already exists, quietly skip the insert instead of failing." So the second identical request creates nothing.

**`RETURNING`** — Asks the database to send back columns of the affected row right away. With `DO NOTHING` the duplicate returns *nothing* (no new row), so the caller must run a separate `SELECT` (a read) to get the existing row.

**`ON CONFLICT ... DO UPDATE SET updated_at = payments.updated_at`** — On a duplicate, perform a harmless "update" that changes nothing, purely so that `RETURNING` hands back the existing row. `payments.updated_at` means that column's current value.

**Pattern 2: idempotency table** — A separate table (`idempotency_records`) that only tracks keys. It stores a **request hash**, the saved `response`, and `expires_at`. A *hash* is a fixed-length fingerprint of data (here SHA-256): identical requests give identical fingerprints, so a different request using an old key is detected.

**Stored function (`CREATE OR REPLACE FUNCTION`)** — A reusable piece of code that lives inside the database, written in the language **PL/pgSQL** (PostgreSQL's procedural language). Pieces inside it: `p_key` and `p_request` are inputs; `RETURNS JSONB` is the output type; `$$ ... $$` quotes the body; `DECLARE` lists local variables; `:=` assigns a value; `BEGIN ... END` marks the code; `IF ... THEN ... END IF` makes a decision; `!=` means "not equal"; `RAISE EXCEPTION` stops with an error; `SELECT * INTO v_record` loads a row into a variable; `%ROWTYPE` means "a variable shaped like a row of that table"; `::TEXT` converts a value to text; `INTERVAL '24 hours'` is a length of time; `encode(digest(..., 'sha256'), 'hex')` computes the SHA-256 fingerprint and writes it as hexadecimal text; `RETURN` hands back a value; `NULL` here signals "first call, go ahead and process".
- *Note:* `digest()` requires the `pgcrypto` extension in PostgreSQL, and the "stored procedure" is technically a function.

**Pattern 3: natural keys / composite key** — Sometimes the business data already identifies the action. One reservation per `(order_id, product_id)` is a *composite* primary key (two columns together). Inserting it again with `DO NOTHING` is automatically safe. A wallet transaction table can use `transaction_id` as the key, so a repeat refund is rejected.

**Inventory / reservation / wallet / credit** — *Inventory* is stock on hand; a *reservation* sets items aside for an order; a *wallet* is a stored balance; a *credit* adds money to it (positive amount); a *debit* removes it (negative).
</details>

The most robust approach: use the database's uniqueness guarantees to enforce idempotency.

**Pattern 1: Unique constraint on idempotency key**
```sql
-- Payments table: idempotency_key is unique → database prevents duplicate inserts
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key UUID NOT NULL UNIQUE,  -- enforce uniqueness at DB level
    order_id        TEXT NOT NULL,
    customer_id     TEXT NOT NULL,
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    status          TEXT NOT NULL,         -- PENDING, SUCCEEDED, FAILED
    stripe_charge_id TEXT,                 -- populated on success
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ON payments (order_id);
CREATE INDEX ON payments (customer_id, created_at DESC);
```

```sql
-- Idempotent payment insert:
-- First call (key does not exist):
INSERT INTO payments (idempotency_key, order_id, customer_id, amount_cents, currency, status)
VALUES ('ik_abc123', 'ord-789', 'cust-456', 9999, 'USD', 'PENDING')
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING id, status, stripe_charge_id;
-- Returns: new row with status=PENDING (first call)

-- Duplicate call (same key):
INSERT INTO payments (idempotency_key, order_id, customer_id, amount_cents, currency, status)
VALUES ('ik_abc123', 'ord-789', 'cust-456', 9999, 'USD', 'PENDING')
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING id, status, stripe_charge_id;
-- Returns: empty (no new row, DO NOTHING) → caller must also SELECT to get existing

-- Better: ON CONFLICT DO UPDATE to return the existing row:
INSERT INTO payments (idempotency_key, order_id, customer_id, amount_cents, currency, status)
VALUES ('ik_abc123', 'ord-789', 'cust-456', 9999, 'USD', 'PENDING')
ON CONFLICT (idempotency_key) DO UPDATE
    SET updated_at = payments.updated_at  -- no-op update, just to get RETURNING
RETURNING id, status, stripe_charge_id;
-- Returns: existing row regardless (first call or retry)
```

**Pattern 2: Idempotency table (separate from domain table)**
```sql
-- Separate idempotency tracking table (decoupled from domain logic):
CREATE TABLE idempotency_records (
    key         TEXT PRIMARY KEY,
    request_hash TEXT NOT NULL,      -- hash of request body (detect parameter mismatch)
    response    JSONB,               -- stored response to return on retry
    expires_at  TIMESTAMPTZ NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Stored procedure for idempotent operation:
CREATE OR REPLACE FUNCTION idempotent_charge(
    p_key TEXT,
    p_request JSONB
) RETURNS JSONB AS $$
DECLARE
    v_record idempotency_records%ROWTYPE;
    v_request_hash TEXT;
    v_response JSONB;
BEGIN
    v_request_hash := encode(digest(p_request::TEXT, 'sha256'), 'hex');
    
    -- Try to acquire the idempotency slot:
    INSERT INTO idempotency_records (key, request_hash, expires_at)
    VALUES (p_key, v_request_hash, NOW() + INTERVAL '24 hours')
    ON CONFLICT (key) DO NOTHING;
    
    -- Load existing record:
    SELECT * INTO v_record FROM idempotency_records WHERE key = p_key;
    
    -- Detect parameter mismatch (different request with same key):
    IF v_record.request_hash != v_request_hash THEN
        RAISE EXCEPTION 'Idempotency key reuse with different parameters'
            USING ERRCODE = 'unique_violation';
    END IF;
    
    -- Return cached response if already processed:
    IF v_record.response IS NOT NULL THEN
        RETURN v_record.response;  -- return stored response immediately
    END IF;
    
    -- First call: process the operation (done outside this function)
    -- Caller processes the operation, then calls:
    -- UPDATE idempotency_records SET response = '{...}' WHERE key = p_key;
    
    RETURN NULL;  -- signals "first call, process the operation"
END;
$$ LANGUAGE plpgsql;
```

**Pattern 3: Natural idempotency keys (domain-level)**
```sql
-- Some operations have natural uniqueness built into the domain:

-- Inventory reservation: one reservation per (order_id, product_id)
CREATE TABLE inventory_reservations (
    order_id    TEXT NOT NULL,
    product_id  TEXT NOT NULL,
    quantity    INT NOT NULL,
    status      TEXT NOT NULL DEFAULT 'RESERVED',
    reserved_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (order_id, product_id)  -- natural composite key
);

-- Reserve inventory (idempotent via natural key):
INSERT INTO inventory_reservations (order_id, product_id, quantity)
VALUES ('ord-789', 'prod-123', 1)
ON CONFLICT (order_id, product_id) DO NOTHING;
-- Duplicate: does nothing. Inventory not double-reserved.

-- Wallet credit (idempotent via transaction_id):
CREATE TABLE wallet_transactions (
    transaction_id TEXT PRIMARY KEY,   -- external idempotency key
    wallet_id      TEXT NOT NULL,
    amount_cents   BIGINT NOT NULL,    -- positive = credit, negative = debit
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO wallet_transactions (transaction_id, wallet_id, amount_cents)
VALUES ('refund_ord789', 'wallet_456', 9999)  -- $99.99 credit
ON CONFLICT (transaction_id) DO NOTHING;
-- Duplicate refund request: rejected by unique constraint. Wallet credited once only.
```

### 4. The Dual-Write Problem — Database and Message Bus

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Message bus / event / publish** — A *message bus* (such as Kafka) carries messages between programs. An *event* is a message saying "something happened" (`PaymentCompleted`). To *publish* is to put it on the bus for others to read.

**Atomic** — Indivisible: either completely done or not at all, with no halfway state.

**Dual write** — Changing two separate systems (the database and the message bus) in one action. They cannot be committed together, so one can succeed while the other fails.

**Java code basics** — Java is a widely used programming language. `public void processPayment(Payment payment)` defines a *method* (a named routine): `public` means callable from anywhere, `void` means it returns nothing, and `Payment payment` is an input called `payment`. Lines starting `//` are comments. `paymentRepository.save(...)` calls the `save` action on a helper object that stores data; the dot means "the action belonging to this object". `new` creates a fresh object. `{ ... }` encloses a block of code.

**`@Transactional`** — An *annotation* (a label starting with `@`) from the Spring framework that tells it "run this whole method inside one database transaction: commit if it ends normally, roll back if it throws an error". **Commit** makes changes permanent; **rollback** discards them.

**`kafkaTemplate.send("payments.completed", event)`** — Spring's tool for putting a message on a Kafka *topic* (a named channel, like a mailbox label) called `payments.completed`.

**JVM (Java Virtual Machine)** — The program that runs Java code. "JVM crash" means the whole Java process dies suddenly.

**The three failure modes** — (1) DB saved but Kafka publish failed: the payment is recorded but nobody is told, so the order is never fulfilled. (2) Kafka publish succeeded but the DB commit failed: others act on a payment that does not exist. (3) A crash before the commit: same as 2, because Kafka is not part of the database transaction. **Reconciliation** (comparing two records and fixing differences) becomes a "nightmare".

**Outbox pattern in code** — Save the payment *and* an outbox row inside one transaction, so both are saved or neither. `OutboxEvent.builder().aggregateId(...).eventType(...).payload(...).build()` uses the *builder pattern*: set fields one by one, then `.build()` makes the object. `aggregateId` is the ID of the thing the event is about; `payload` is the event's data converted to text by `serialize(...)`.

**Relay (`@Scheduled(fixedDelay = 100)`)** — A background helper that runs repeatedly (here 100 ms after the previous run finishes). It reads `findUnpublished()` rows, sends each to Kafka, then `markPublished`. `.forEach(event -> {...})` runs the code for every item, where `event ->` is a *lambda* (a small inline function that takes `event`).
- *At-least-once:* if the relay dies between sending and marking, it sends again after restart, so a duplicate may reach consumers. They must be idempotent.
- *Note:* `send()` returns before Kafka confirms. Marking published straight after, as written, can lose events (see "Common Senior Engineer Mistakes").

**Invariant** — A statement that is always true. Here: a payment marked SUCCEEDED always has an outbox event, because they were written in one transaction.

**2PC (two-phase commit)** — A heavy protocol that coordinates a commit across several systems (all say "ready", then all commit). It is slow and fragile, so the outbox avoids it.

**Eventually** — Not immediately, but guaranteed to happen if the system keeps running and retrying.
</details>

The dual-write problem: how do you atomically update a database AND publish a message/event? (You already saw the Outbox Pattern solution in Chapter 18. Here we go deeper into why it's not optional.)

```
The Problem (concretely):

// Payment service: processes a payment and emits an event
@Transactional
public void processPayment(Payment payment) {
    // Write 1: update database
    paymentRepository.save(payment.withStatus(SUCCEEDED));
    
    // Write 2: publish event
    kafkaTemplate.send("payments.completed", new PaymentCompletedEvent(payment));
    
    // Transaction commits here
}

Failure mode 1: DB write succeeds, Kafka publish fails
    payment.status = SUCCEEDED in DB ✅
    PaymentCompletedEvent: NEVER published ❌
    → Order service never fulfills the order
    → Payment taken but product not delivered
    
Failure mode 2: Kafka publish succeeds, DB commit fails (JVM crash between write 2 and commit)
    PaymentCompletedEvent: published to Kafka ✅
    payment.status: PENDING (rolled back) ❌
    → Order service fulfills order (receives event)
    → Payment record shows PENDING
    → Accounting: payment "missing"
    → Reconciliation nightmare

Failure mode 3: Both succeed, but crash before @Transactional commits
    Result: same as Failure mode 2 (Kafka is not part of the DB transaction)

The Outbox Pattern (correct solution — from Chapter 18, now with full correctness proof):

@Transactional  // ONE transaction
public void processPayment(Payment payment) {
    // Write 1: domain state
    paymentRepository.save(payment.withStatus(SUCCEEDED));
    
    // Write 2: outbox event (SAME TRANSACTION as Write 1)
    outboxRepository.save(OutboxEvent.builder()
        .aggregateId(payment.getId())
        .eventType("PaymentCompleted")
        .payload(serialize(new PaymentCompletedEvent(payment)))
        .build());
    
    // If transaction commits: BOTH payment record AND outbox event are durable.
    // If transaction rolls back: NEITHER is stored. Atomically consistent.
}

// Separate relay publishes from outbox to Kafka (after transaction commits):
@Scheduled(fixedDelay = 100)
public void relay() {
    outboxRepository.findUnpublished()
        .forEach(event -> {
            kafkaTemplate.send(topic(event), event.getPayload());
            outboxRepository.markPublished(event.getId());
        });
}
// If relay crashes between send and markPublished: event re-sent on restart (at-least-once)
// Consumer: must be idempotent (handles duplicate events)
```

**The atomic transaction + event guarantee:**
```
Invariant: the domain state and the outbox event are always consistent.

If payment.status = SUCCEEDED exists in DB:
    → OutboxEvent for PaymentCompleted also exists in outbox table (same transaction)
    → Relay WILL eventually publish it (retry loop)
    → Order service WILL eventually receive it

If payment.status = SUCCEEDED does NOT exist in DB:
    → No OutboxEvent exists (transaction rolled back atomically)
    → No spurious event published

This is the strongest correctness guarantee achievable without distributed 2PC.
The gap: outbox event published → order service processes it.
         Order service is idempotent (handles duplicate PaymentCompleted events).
```

### 5. The Payment Operation — End-to-End Idempotency

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**End-to-end** — Covering the whole path from beginning to end (client, service, external API, database, messages), not just one part.

**Java keywords in this code** — `@Service` labels a class as business logic. `class` defines a blueprint for objects. `String` is text. `Optional<Payment>` is a box that may or may not contain a payment (`isPresent()` checks, `get()` opens it). `if (...) { ... }` runs code only when the test is true. `==` compares values. `return` sends back a result. `try { ... } catch (X e) { ... }` runs code and handles a named error if it occurs. `throw new ...` raises an error. `enum` values like `PaymentStatus.PENDING` are fixed named choices. `log.info("... key={}", key)` writes a message to the log; `{}` is replaced by the value. `UUID.randomUUID()` makes a random ID.

**State machine / PENDING, SUCCEEDED, FAILED** — A thing that is always in exactly one *state* and moves between states by rules. A payment starts `PENDING` (in progress, outcome unknown), then moves to `SUCCEEDED` or `FAILED`.

**In-flight** — Currently being processed and not yet finished.

**Thread** — One independent line of work running inside a program. Several threads can handle several requests at the same time.

**Timeout vs decline** — A *timeout* is uncertain (leave PENDING and retry with the same key). A *decline* (`StripeDeclinedException`) is a definite "no", so mark FAILED.

**Polling** — Repeatedly asking "is it done yet?" instead of being told.

**Background job / reconciliation loop** — A program that periodically finds old PENDING payments and asks Stripe what happened. It guarantees nothing stays PENDING forever.
- *Note:* the code throws an exception for a timeout inside an `@Transactional` method. By default Spring *rolls back* on such errors, which would erase the PENDING row. In real code you usually commit the PENDING row first (in a separate transaction) before calling Stripe.
- *Note:* the "check, then insert" in Step 1 can race when two requests run together. The unique constraint from Section 3 is what makes it truly safe.
</details>

A complete payment operation that is correct under every failure mode:

```java
@Service
public class PaymentService {
    
    @Transactional
    public PaymentResult chargeCustomer(ChargeRequest request) {
        String idempotencyKey = request.getIdempotencyKey();
        
        // Step 1: Check for existing record (idempotency check)
        Optional<Payment> existing = paymentRepository.findByIdempotencyKey(idempotencyKey);
        if (existing.isPresent()) {
            Payment payment = existing.get();
            
            // Return cached result for completed operations:
            if (payment.getStatus() == PaymentStatus.SUCCEEDED) {
                log.info("Duplicate payment request, returning existing result. key={}", idempotencyKey);
                return PaymentResult.success(payment);
            }
            if (payment.getStatus() == PaymentStatus.FAILED) {
                log.info("Duplicate payment request for previously failed payment. key={}", idempotencyKey);
                return PaymentResult.failure(payment.getFailureReason());
            }
            // Status = PENDING: payment is in-flight (may be processing on another thread)
            // Return: "payment is processing" — caller should poll
            return PaymentResult.pending(payment.getId());
        }
        
        // Step 2: Create payment record in PENDING state (within transaction)
        Payment payment = paymentRepository.save(Payment.builder()
            .id(UUID.randomUUID())
            .idempotencyKey(idempotencyKey)
            .orderId(request.getOrderId())
            .customerId(request.getCustomerId())
            .amountCents(request.getAmountCents())
            .currency(request.getCurrency())
            .status(PaymentStatus.PENDING)
            .build());
        
        // Step 3: Call Stripe with the SAME idempotency key
        // (Stripe also deduplicates on its side using this key)
        StripeChargeResult stripeResult;
        try {
            stripeResult = stripeClient.charge(StripeChargeRequest.builder()
                .amount(request.getAmountCents())
                .currency(request.getCurrency())
                .customerId(request.getStripeCustomerId())
                .idempotencyKey(idempotencyKey)  // pass-through to Stripe
                .build());
        } catch (StripeTimeoutException e) {
            // Timeout: unknown if charge happened.
            // Leave payment in PENDING state.
            // Caller should retry with same idempotency key.
            // On retry: Stripe will recognize key → return same result.
            log.warn("Stripe timeout for idempotency_key={}. Leaving in PENDING.", idempotencyKey);
            throw new PaymentTimeoutException("Stripe timeout. Retry with same idempotency key.", e);
        } catch (StripeDeclinedException e) {
            // Definitive failure: card declined.
            payment.setStatus(PaymentStatus.FAILED);
            payment.setFailureReason(e.getDeclineCode());
            paymentRepository.save(payment);
            outboxRepository.save(OutboxEvent.of("PaymentFailed", payment));
            return PaymentResult.failure(e.getDeclineCode());
        }
        
        // Step 4: Mark payment as SUCCEEDED and publish event (atomic via transaction)
        payment.setStatus(PaymentStatus.SUCCEEDED);
        payment.setStripeChargeId(stripeResult.getChargeId());
        paymentRepository.save(payment);
        outboxRepository.save(OutboxEvent.of("PaymentCompleted", payment));
        
        return PaymentResult.success(payment);
        
        // Transaction commits: both payment record (SUCCEEDED) and outbox event are durable.
    }
}
```

**State machine for the PENDING payment:**
```
PENDING: payment record exists in DB. Stripe call in-flight or timed out.

Client retry with same key:
  → Service: finds existing PENDING record
  → Retries Stripe call with same idempotency key
  → Stripe: was the original call processed?
    YES → Stripe returns same response → service updates to SUCCEEDED
    NO  → Stripe processes new call → same flow as first attempt

What if payment stays PENDING forever? (Stripe unreachable for hours)
  Background job: checks PENDING payments older than 15 minutes
  → Queries Stripe: "what is the status of charge with idempotency key X?"
  → If Stripe says SUCCEEDED: update DB, publish PaymentCompleted
  → If Stripe says NOT FOUND: charge never processed → retry or fail

This is the reconciliation loop: ensures no payment stays in PENDING indefinitely.
```

### 6. Kafka Exactly-Once Semantics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Apache Kafka** — Software that stores streams of messages in order so other programs can read them. A **broker** is one Kafka server; a **topic** is a named stream (like a folder of messages); each topic is split into **partitions** (separate ordered lines of messages, so work can be shared); each partition is a **log** (a list you only add to at the end). A **producer** writes messages; a **consumer** reads them; each message's position in a partition is its **offset**. A **consumer group** is a team of consumers sharing the work, and it records ("commits") how far it has read.

**Semantics (exactly-once)** — The promise made. Kafka gives two tools, described below.

**Java setup code** — `Properties props = new Properties();` creates a settings box; `props.put(KEY, value)` adds one setting. `ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG` is the name of the setting "enable.idempotence"; `true` switches it on. `//` starts a comment.

**Idempotent producer** — Kafka's built-in duplicate filter on the sending side. The producer gets an ID (*producer ID*) and numbers each message per partition (*sequence number*). The broker remembers the highest number seen: a repeat (`≤` the max, meaning "less than or equal to") is ignored; the next number (`max + 1`) is accepted; a jump means something is missing.
- It sets safe defaults: `acks=all` (a message counts as sent only after *all in-sync replicas* — the up-to-date backup copies, the **ISR** — have it); `max.in.flight.requests.per.connection=5` (at most 5 unconfirmed requests at a time, so ordering can be checked); `retries=MAX_INT` (retry for as long as it takes; `MAX_INT` is the biggest whole number a 32-bit integer can hold, about 2.1 billion).
- *Scope:* only producer to broker. It does *not* make consumer-side work idempotent.
- *Note:* when the broker sees a sequence gap it rejects the message with an error (the producer then fails or retries); it does not request retransmission.

**Transactional producer** — A producer that can write to several topics and partitions *atomically* (all become visible together or none do). Pieces: `TRANSACTIONAL_ID_CONFIG` names this producer so Kafka can tell restarts of the same producer apart; `KafkaProducer<String, String>` is a producer whose message keys and values are both text (the `<...>` are *generics*, which declare the data types); `initTransactions()` registers it; `beginTransaction()` starts; `send(new ProducerRecord<>(topic, key, value))` queues a message; `commitTransaction()` publishes everything at once; `abortTransaction()` cancels it. `try { ... } catch (Exception e) { ... }` runs the steps and cancels the transaction if any error occurs. `throw e;` re-raises the error.

**Read-process-write with `sendOffsetsToTransaction`** — Moving the consumer's offset ("I have processed up to message N") *inside* the same transaction as the output. `Map.of(new TopicPartition("orders.incoming", 0), new OffsetAndMetadata(currentOffset + 1))` builds a small lookup: partition 0 of topic `orders.incoming` maps to the next offset to read. Result: either both the output and the progress are saved or neither, so a restart neither loses nor repeats work.

**Kafka Streams** — A Java library for processing Kafka messages as a pipeline. `StreamsConfig.PROCESSING_GUARANTEE_CONFIG` set to `EXACTLY_ONCE_V2` turns on exactly-once (**EOS**, Exactly Once Semantics, version 2 is the faster implementation). `builder.stream("orders.incoming")` reads a topic; `.mapValues(order -> ...)` changes each message (`->` begins a lambda, a tiny inline function); `.filter((key, order) -> ...)` keeps only matching messages; `.to("orders.ready")` writes the result. **Rebalance** means Kafka redistributing partitions among consumers (for example when one dies).

**Application-level idempotent consumer** — The most common practical pattern. `@KafkaListener(topics = ...)` marks a method that Spring calls for each message; `@Transactional` wraps the handler in one database transaction; `ConsumerRecord<String, String>` is the received message; `deserialize(...)` turns text back into an object; `record.headers().lastHeader("event_id")` reads a header (extra labelled info) holding the unique event ID; `existsById(eventId)` asks "have I already processed this?"; if so, `return` ends early (skip). Otherwise it does the real work and saves a `ProcessedEvent` (event ID + time `Instant.now()`) **in the same transaction**, so "done" and "recorded as done" succeed or fail together.
- *Note:* `.value().toString()` on raw bytes does not give readable text in Java; real code should construct a `String` from the bytes.

**`processed_events` table / retention** — A table remembering handled event IDs. **Retention** is how long Kafka keeps messages (7 days here). Since nothing older than retention can be redelivered, the cleanup `DELETE FROM processed_events WHERE processed_at < NOW() - INTERVAL '7 days'` is safe. (`DELETE` removes rows; `WHERE` filters which; `<` means "earlier than".)
</details>

Kafka provides two mechanisms for exactly-once behavior:

**Idempotent Producer (deduplication on produce side):**
```java
// Enable idempotent producer:
Properties props = new Properties();
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
// This sets automatically:
//   acks=all (wait for all ISR replicas)
//   max.in.flight.requests.per.connection=5 (limit in-flight to detect ordering issues)
//   retries=MAX_INT (retry indefinitely)

// Producer ID + sequence number per partition:
// Kafka broker: tracks {producer_id, partition} → {max_sequence_number}
// If message arrives with sequence ≤ max: duplicate → ignore
// If message arrives with sequence = max+1: new message → accept
// If message arrives with sequence > max+2: gap → request retransmission

// Guarantee: each message appears exactly once in each partition's log.
// Scope: producer → broker (NOT consumer → processing idempotency)
```

**Transactional Producer (atomic multi-partition writes):**
```java
// Transactional producer: atomically write to multiple partitions
Properties props = new Properties();
props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "payment-service-txn-1");
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);  // required

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
producer.initTransactions();

try {
    producer.beginTransaction();
    
    // Atomically send to multiple topics:
    producer.send(new ProducerRecord<>("payments.completed", orderId, paymentJson));
    producer.send(new ProducerRecord<>("order.events", orderId, orderUpdateJson));
    producer.send(new ProducerRecord<>("notifications.queue", userId, notificationJson));
    
    // Commit offsets + publish atomically (for read-process-write patterns):
    // This moves the consumer offset AND publishes the result atomically:
    producer.sendOffsetsToTransaction(
        Map.of(new TopicPartition("orders.incoming", 0),
               new OffsetAndMetadata(currentOffset + 1)),
        consumerGroupId
    );
    
    producer.commitTransaction();
    // All messages visible to consumers simultaneously — or none (on abort)
    
} catch (Exception e) {
    producer.abortTransaction();
    // All messages in this transaction are rolled back
    // Consumer: won't see any of the messages
    throw e;
}
```

**Exactly-once read-process-write pattern (Kafka Streams):**
```java
// Kafka Streams: read → process → write, exactly-once
Properties props = new Properties();
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
// EXACTLY_ONCE_V2: uses EOS (Exactly Once Semantics) with improved performance
// Internally: uses transactional producer + idempotent consumer groups

// Processing pipeline:
StreamsBuilder builder = new StreamsBuilder();
builder.stream("orders.incoming")
    .mapValues(order -> enrichWithPaymentInfo(order))  // stateful enrichment
    .filter((key, order) -> order.isReadyToFulfill())
    .to("orders.ready");

// Guarantee: each input message from "orders.incoming" produces exactly one output
// in "orders.ready" — regardless of crashes, restarts, or rebalances.
// If the process crashes mid-commit: on restart, the offset is rolled back
// → message reprocessed → output transaction re-committed → same output appears once.
```

**Exactly-once at the consumer (application-level idempotency):**
```java
// Most common pattern: at-least-once Kafka + idempotent consumer
@KafkaListener(topics = "payments.completed")
@Transactional  // DB transaction wraps the entire handler
public void handlePaymentCompleted(ConsumerRecord<String, String> record) {
    PaymentCompletedEvent event = deserialize(record.value());
    
    // Idempotency check FIRST:
    String eventId = record.headers().lastHeader("event_id").value().toString();
    
    if (processedEventRepository.existsById(eventId)) {
        log.info("Duplicate event {}, skipping", eventId);
        return;  // idempotent: already processed
    }
    
    // Process (in the same DB transaction):
    orderService.markPaid(event.getOrderId());
    inventoryService.deductStock(event.getOrderId());
    
    // Record as processed (in the same DB transaction):
    processedEventRepository.save(new ProcessedEvent(eventId, Instant.now()));
    
    // Kafka offset committed AFTER DB transaction commits (Spring Kafka):
    // If DB commit fails: offset not committed → Kafka redelivers → idempotency check catches it
    // If DB commit succeeds: offset committed → no redelivery needed
}

// processed_events table:
// CREATE TABLE processed_events (
//     event_id TEXT PRIMARY KEY,
//     processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
// );
// TTL cleanup: DELETE FROM processed_events WHERE processed_at < NOW() - INTERVAL '7 days';
// (Safe: Kafka retention is 7 days → no events older than 7 days will be redelivered)
```

### 7. Idempotency Across Service Boundaries — HTTP API Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service boundary** — The line between two separate programs (services) that talk over a network. Idempotency must hold across that line.

**REST API / HTTP method** — A *REST API* is a common style of API on top of HTTP. Each request has a *method* (verb) saying what kind of action it is. Idempotent by definition: `GET` (read), `HEAD` (read only the headers), `PUT` (replace a resource with this exact version — doing it twice leaves the same final state), `DELETE` (remove; a second delete finds it already gone and returns 404 "not found", which is not harmful). **Not** idempotent by default: `POST` (create something — twice creates two) and `PATCH` (partial change; depends, e.g. "add 1" is not idempotent while "set to 5" is).

**`Idempotency-Key` header / IETF draft** — A request header carrying the key. The *IETF* (Internet Engineering Task Force) writes Internet standards; a *draft* is a proposal not yet final.

**Request example** — `POST /payments HTTP/1.1` is the request line (method, path, protocol version); `Content-Type: application/json` says the body is JSON; the braces hold the data.

**HTTP status codes** — `201 Created` (new thing made), `422 Unprocessable Entity` (request understood but unacceptable — used here when a key is reused with *different* data), and `409 Conflict` (clash with current state, e.g. key in use). The **`Idempotent-Replayed: true`** response header tells the client "this is a saved answer, not a fresh run".

**Why refuse different parameters?** If the same key arrives with a different amount, honouring the old result would be wrong and reprocessing would be dangerous. It could be a client bug or an attack.

**Filter / Spring Boot** — *Spring Boot* is a popular Java framework for building servers. A *filter* is code that sees every request before the main logic. Annotations: `@Component` registers it; `@Order(1)` runs it first; `@Autowired` asks Spring to supply a needed helper (`IdempotencyStore`, here backed by **Redis**, a very fast in-memory data store). `implements Filter` means the class follows the Filter contract; `@Override` marks a method replacing the contract's version; `doFilter(...)` is run for each request; `throws IOException, ServletException` lists errors it may raise.

**Code constructs** — `(HttpServletRequest) req` *casts* (treats a general object as a more specific type). `key == null` means "no such header". `||` means "or". `chain.doFilter(...)` passes the request on to the next stage. `byte[]` is an array of bytes; `readAllBytes()` reads the whole body. `sha256(body)` makes a hash fingerprint. `!record.getRequestHash().equals(requestHash)` means "the stored fingerprint is different". `setStatus`/`setHeader`/`getWriter().write(...)` build the response. `"""..."""` is a multi-line text block. `markInFlight(key, ...)` claims the key so a concurrent duplicate cannot also run. `try/catch` clears the claim on error so the client may retry. `Instant.now().plus(Duration.ofHours(24))` means "24 hours from now". `return;` ends the method.
- *Note:* the sketch does not show how `markInFlight` refuses when another request already holds the key; a real implementation must (for instance with an atomic Redis `SET NX`).
</details>

For REST APIs, idempotency is expressed through HTTP method semantics and the `Idempotency-Key` header:

```
HTTP method idempotency:
  GET:    idempotent (no side effects)
  HEAD:   idempotent
  PUT:    idempotent (replace resource — same PUT = same state)
  DELETE: idempotent (delete already-deleted resource → 404, not error)
  POST:   NOT idempotent by default → requires Idempotency-Key header
  PATCH:  NOT idempotent by default (partial update — depends on operation)

Idempotency-Key header (IETF draft-ietf-httpapi-idempotency-key-header):
  POST /payments HTTP/1.1
  Idempotency-Key: ik_abc123def456
  Content-Type: application/json
  
  {"amount": 9999, "currency": "USD", "orderId": "ord-789"}

Server behavior:
  First request (key not seen):
    Process request → store result under key → return 201 Created
  
  Subsequent requests (same key, same parameters):
    Return stored response → 201 Created (same response body)
    Do NOT reprocess
  
  Subsequent requests (same key, DIFFERENT parameters):
    Return 422 Unprocessable Entity:
    {"error": "idempotency_key_reuse",
     "message": "Idempotency key already used with different parameters"}
    NEVER reprocess with new parameters — this could be a client bug or attack

Response headers:
  Idempotent-Replayed: true   (signals to client: this is a replayed response)
```

**Implementation — Spring Boot idempotency filter:**
```java
@Component
@Order(1)  // apply before other filters
public class IdempotencyFilter implements Filter {
    
    @Autowired private IdempotencyStore store;  // Redis-backed
    
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        
        HttpServletRequest httpReq = (HttpServletRequest) req;
        HttpServletResponse httpRes = (HttpServletResponse) res;
        
        String key = httpReq.getHeader("Idempotency-Key");
        
        // Only for non-idempotent methods:
        if (key == null || isIdempotentMethod(httpReq.getMethod())) {
            chain.doFilter(req, res);
            return;
        }
        
        // Hash request body to detect parameter changes:
        byte[] body = httpReq.getInputStream().readAllBytes();
        String requestHash = sha256(body);
        
        // Check for existing response:
        IdempotencyRecord record = store.get(key);
        if (record != null) {
            if (!record.getRequestHash().equals(requestHash)) {
                httpRes.setStatus(422);
                httpRes.getWriter().write("""
                    {"error": "idempotency_key_reuse",
                     "message": "Same key used with different parameters"}
                    """);
                return;
            }
            
            // Replay stored response:
            httpRes.setStatus(record.getStatus());
            httpRes.setHeader("Idempotent-Replayed", "true");
            httpRes.setHeader("Content-Type", "application/json");
            httpRes.getWriter().write(record.getResponseBody());
            return;
        }
        
        // First request: capture response:
        CachingResponseWrapper wrappedRes = new CachingResponseWrapper(httpRes);
        store.markInFlight(key, requestHash);  // claim the key (prevent concurrent duplicates)
        
        try {
            chain.doFilter(new ReusableInputStream(body, httpReq), wrappedRes);
            
            // Store response:
            store.save(key, IdempotencyRecord.builder()
                .requestHash(requestHash)
                .status(wrappedRes.getStatus())
                .responseBody(wrappedRes.getCapturedBody())
                .expiresAt(Instant.now().plus(Duration.ofHours(24)))
                .build());
        } catch (Exception e) {
            store.clearInFlight(key);  // allow retry on processing error
            throw e;
        }
    }
}
```

### 8. SELECT FOR UPDATE — Preventing Lost Updates

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrent / thread** — *Concurrent* means overlapping in time. A *thread* is one independent line of work inside a program; two threads can serve two customers at once.

**Lost update** — Two programs read the same value, each computes a change from the stale value, and the second write overwrites the first.
- *Example:* balance $100. Thread A reads 100 and writes 40 (debit 60). Thread B also read 100 and writes 30 (debit 70). Final 30, but $130 was taken from $100 — the true answer should reject B.

**Lock** — A "do not disturb" sign on data: others who want it must wait until the lock is released.

**`SELECT ... FOR UPDATE`** — Reads a row and locks it. Pieces: `BEGIN;` starts a transaction; `COMMIT;` makes it permanent and releases the lock; `ROLLBACK;` cancels it. Thread B *blocks* (waits) at its own `SELECT ... FOR UPDATE` until A finishes, then reads the fresh value 40 and correctly sees insufficient funds.
- `UPDATE wallets SET balance = 40, version = version + 1 WHERE id = 'w123';` changes a row: `SET` gives new values, `WHERE` picks which row, `version + 1` increments a counter.

**Pessimistic vs optimistic locking** — *Pessimistic* (`FOR UPDATE`): assume conflicts will happen, lock first. *Optimistic*: assume conflicts are rare, do not lock, but check at write time.

**Optimistic locking with a version number** — Each row carries a `version`. The update says "change it only if version is still the one I read" (`WHERE id = ? AND version = ?`). If someone else changed it, zero rows match and the program gets an `OptimisticLockException` and retries with fresh data.

**JPA (Java Persistence API) code** — `@Entity` marks a class as a database table; `@Id` its unique ID; `@Version` the automatically managed version counter. `Long` is a large whole number. `findById(id).orElseThrow(() -> new ...)` fetches the wallet or raises an error if absent. `if (a < b) { throw ... }` rejects the debit if funds are short. `setBalanceCents(...)`/`getBalanceCents()` write/read the field.

**Contention** — Many requests fighting for the same resource. *Low contention* suits optimistic locking (few retries). *High contention* ("hot" rows like a popular wallet) suits `FOR UPDATE` since optimistic retries would pile up.
</details>

In concurrent systems, two requests reading the same row and both updating it can cause lost updates. `SELECT FOR UPDATE` is the database mechanism to prevent this.

```sql
-- Scenario: two concurrent wallet debit operations
-- Wallet balance: $100
-- Thread A: debit $60
-- Thread B: debit $70
-- Without SELECT FOR UPDATE:
--   Thread A: SELECT balance FROM wallets WHERE id = 'w123'  → 100
--   Thread B: SELECT balance FROM wallets WHERE id = 'w123'  → 100
--   Thread A: UPDATE wallets SET balance = 100 - 60 WHERE id = 'w123'  → 40 ✅
--   Thread B: UPDATE wallets SET balance = 100 - 70 WHERE id = 'w123'  → 30 ❌
--   Result: balance = 30 (should be -30, which should be rejected as insufficient funds!)
--   Both debits succeeded on a $100 balance = $130 debited from $100. FRAUD.

-- With SELECT FOR UPDATE (correct):
BEGIN;
SELECT balance, version FROM wallets WHERE id = 'w123' FOR UPDATE;
-- Thread A gets lock. Thread B BLOCKS here until Thread A commits or rolls back.

-- Thread A continues:
-- balance = 100. Debit $60. New balance = 40.
UPDATE wallets SET balance = 40, version = version + 1 WHERE id = 'w123';
COMMIT;
-- Lock released. Thread B unblocks.

-- Thread B reads fresh value:
-- balance = 40. Debit $70. New balance = -30.
-- Application: balance < 0 → INSUFFICIENT FUNDS → ROLLBACK.
ROLLBACK;
```

**Optimistic locking (version-based, no database locks):**
```java
// JPA optimistic locking:
@Entity
public class Wallet {
    @Id Long id;
    Long balanceCents;
    
    @Version Long version;  // JPA manages this field
}

@Transactional
public void debit(Long walletId, Long amountCents) {
    Wallet wallet = walletRepository.findById(walletId)
        .orElseThrow(() -> new WalletNotFoundException(walletId));
    
    if (wallet.getBalanceCents() < amountCents) {
        throw new InsufficientFundsException();
    }
    
    wallet.setBalanceCents(wallet.getBalanceCents() - amountCents);
    walletRepository.save(wallet);
    // JPA generates: UPDATE wallets SET balance = ?, version = version+1
    //                WHERE id = ? AND version = ?  ← optimistic lock check
    // If another transaction modified this row first: version mismatch → OptimisticLockException
}

// On OptimisticLockException: retry the operation (reload fresh state, re-apply)
// Suitable for: low contention (most reads succeed without conflict)
// Not suitable for: high contention (many retries → performance degradation)
// SELECT FOR UPDATE: better for high-contention rows (e.g., hot wallet balances)
```

### 9. The Reconciliation Pattern — Detecting and Fixing Inconsistencies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Reconciliation** — Periodically comparing two records of the same facts (your database vs the payment processor) and fixing differences. Like checking your bank statement against your own receipts.

**Inconsistency** — Two places disagree (we think PENDING; Stripe says charged).

**Cron expression / `@Scheduled(cron = "0 */5 * * * *")`** — *Cron* is a time-pattern syntax for scheduling jobs. The six fields are second, minute, hour, day-of-month, month, day-of-week; `*/5` in the minute slot means "every 5 minutes".

**Java constructs** — `List<Payment>` is a list of payments. `findByStatusAndCreatedAtBefore(PENDING, time)` is a query meaning "payments with that status created before that time". `Instant.now().minus(Duration.ofMinutes(15))` means "15 minutes ago". `for (Payment payment : stuckPayments) { ... }` repeats for each item. `!= null` means "exists"; `&&` is "and"; `.equals("succeeded")` compares text; `else if` is a further test. `try/catch` with `log.error(...)` records a failure and continues with the next payment so one bad record doesn't stop the batch.

**Source of truth** — The system whose version is final. For charges, that is Stripe, so the job asks Stripe what really happened.
- *Note:* Stripe does not offer a call named `retrieveByIdempotencyKey`. Real systems store the charge or payment-intent ID, or look up through metadata or a list/search call.

**Outcomes** — succeeded at Stripe: mark SUCCEEDED, publish `PaymentCompleted`. failed: mark FAILED, publish `PaymentFailed`. Not found: the request never arrived, so it is safe to retry.

**Eventually consistent** — Data may disagree briefly but is guaranteed to match after a short time. The **invariant** here: no payment stays PENDING beyond roughly 20 minutes.
</details>

Even with idempotency, distributed systems can develop inconsistencies. Reconciliation is the background process that detects and corrects them.

```java
@Scheduled(cron = "0 */5 * * * *")  // every 5 minutes
public void reconcilePayments() {
    // Find payments stuck in PENDING state > 15 minutes:
    List<Payment> stuckPayments = paymentRepository
        .findByStatusAndCreatedAtBefore(
            PaymentStatus.PENDING,
            Instant.now().minus(Duration.ofMinutes(15))
        );
    
    for (Payment payment : stuckPayments) {
        try {
            // Query Stripe using the idempotency key:
            StripeCharge stripeCharge = stripeClient.retrieveByIdempotencyKey(
                payment.getIdempotencyKey()
            );
            
            if (stripeCharge != null && stripeCharge.getStatus().equals("succeeded")) {
                // Charge succeeded but we never recorded it:
                payment.setStatus(PaymentStatus.SUCCEEDED);
                payment.setStripeChargeId(stripeCharge.getId());
                paymentRepository.save(payment);
                outboxRepository.save(OutboxEvent.of("PaymentCompleted", payment));
                
                log.info("Reconciled payment {} → SUCCEEDED", payment.getId());
                
            } else if (stripeCharge != null && stripeCharge.getStatus().equals("failed")) {
                payment.setStatus(PaymentStatus.FAILED);
                payment.setFailureReason(stripeCharge.getFailureCode());
                paymentRepository.save(payment);
                outboxRepository.save(OutboxEvent.of("PaymentFailed", payment));
                
            } else if (stripeCharge == null) {
                // Charge was never created by Stripe (request never reached Stripe):
                // Safe to retry:
                retryPaymentCharge(payment);
            }
            
        } catch (Exception e) {
            log.error("Failed to reconcile payment {}", payment.getId(), e);
            // Continue with other payments — don't let one failure stop reconciliation
        }
    }
}

// Invariant maintained by reconciliation:
// No payment stays in PENDING state indefinitely.
// PENDING payments are resolved (SUCCEEDED or FAILED) within 20 minutes.
// This is the "eventually consistent" guarantee for payment operations.
```

---

## Step-by-Step Execution

### Diagnosing an Idempotency Failure in Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system used by real customers. "Diagnosing" means finding the cause of a fault there. A *post-mortem* is a written review afterwards (what happened, why, how to prevent it).

**SQL for investigation** — `SELECT idempotency_key, COUNT(*), MIN(created_at), MAX(created_at)` asks for the key, how many rows have it, and the earliest and latest times. `FROM payments` names the table. `GROUP BY idempotency_key` puts rows with the same key together. `HAVING COUNT(*) > 1` keeps only groups with more than one row (duplicates).

**`information_schema.table_constraints`** — A built-in set of tables describing the database's own structure. Querying it for `constraint_type = 'UNIQUE'` checks if the unique rule exists. Missing means no protection.

**Race condition** — A bug whose outcome depends on exact timing. Two threads both run `findByIdempotencyKey` and both see "not found" before either saves, so both proceed to charge.

**`grep -r "stripeClient.charge" src/`** — `grep` searches text; `-r` means "recursively through all files in the folder"; `src/` is the source-code folder. It finds every place the code charges Stripe, to check the key is passed.

**`ALTER TABLE ... ADD CONSTRAINT uk_idempotency_key UNIQUE (idempotency_key);`** — Changes an existing table by adding the unique rule (`uk_idempotency_key` is the rule's name).

**`DataIntegrityViolationException`** — The Java/Spring error raised when the database rejects an insert that breaks a rule (such as a duplicate key). The fix catches it and returns the existing record.

**Refund / compensate / canonical** — A *refund* returns money. To *compensate* is to make up for a mistake (credit plus an apology). The *canonical* charge is the single one deemed the real one; the other is refunded.
</details>

```
Symptom: customers report double charges. Finance team sees duplicate entries in Stripe.

Step 1: Query for duplicate charge patterns:
  SELECT idempotency_key, COUNT(*), MIN(created_at), MAX(created_at)
  FROM payments
  GROUP BY idempotency_key
  HAVING COUNT(*) > 1;
  -- If results exist: idempotency key uniqueness constraint is missing or bypassed

Step 2: Check if idempotency key is enforced at DB level:
  SELECT constraint_name, constraint_type
  FROM information_schema.table_constraints
  WHERE table_name = 'payments' AND constraint_type = 'UNIQUE';
  -- Missing UNIQUE constraint on idempotency_key → root cause

Step 3: Check if idempotency check happens BEFORE DB write:
  Review code: is there a findByIdempotencyKey() call before save()?
  If not: two concurrent requests can both pass the check, both proceed to Stripe, both charge.
  
  Race condition:
    Thread A: findByIdempotencyKey("ik_abc") → null (not found)
    Thread B: findByIdempotencyKey("ik_abc") → null (not found)
    Thread A: calls Stripe, charges card, saves payment
    Thread B: calls Stripe, charges card (DIFFERENT call, no key!), saves payment
    → UNIQUE violation if constraint exists → one thread fails
    → No constraint: both charges succeed → double charge

Step 4: Check if idempotency key is passed to Stripe:
  grep -r "stripeClient.charge" src/
  Look for: idempotencyKey parameter passed to Stripe
  If missing: Stripe sees two different requests (no key) → two charges
  
Step 5: Fix:
  1. Add UNIQUE constraint (immediate):
     ALTER TABLE payments ADD CONSTRAINT uk_idempotency_key UNIQUE (idempotency_key);
  
  2. Add DB-level check before Stripe call:
     Payment existing = paymentRepository.findByIdempotencyKey(key);
     if (existing != null) return PaymentResult.from(existing);
  
  3. Pass idempotency key to Stripe:
     StripeChargeRequest.builder().idempotencyKey(key)...
  
  4. Handle duplicate constraint violation (concurrent requests):
     try { paymentRepository.save(payment); }
     catch (DataIntegrityViolationException e) {
         // Another thread beat us to it:
         return PaymentResult.from(paymentRepository.findByIdempotencyKey(key));
     }
  
Step 6: Reconcile existing duplicates:
  For each duplicate pair: determine which charge is canonical.
  Issue Stripe refund for the duplicate charge.
  Compensate affected customers (proactive communication + credit).
  Post-mortem: document the gap and the fix.
```

---

## Deep Dive

### Stripe's Idempotency Implementation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deep dive** — A detailed look at how a real system works.

**Stripe** — A company whose servers process online card payments for many shops. Its idempotency design is widely copied.

**Distributed database / Vitess / MySQL** — A *distributed database* spreads data over many computers. *MySQL* is a popular database; *Vitess* is software that spreads MySQL across many servers. The chapter says Stripe "likely" uses it; that is a guess, not a confirmed fact.

**Partitioned by key / hot-spot** — *Partitioned* (sharded) means data is split into groups placed on different machines according to the key. A *hot spot* is one machine overloaded because too much traffic lands on it; splitting by key value spreads load evenly.

**24-hour window / expire** — Keys are forgotten after a day (explained above).

**Request body fingerprint** — Stripe stores a hash of the request's data. Same key with different data (say, a different `amount`) returns a `400` error (400 means "bad request") with the code `idempotency_key_reuse_with_different_params`.

**In-flight locking / `409 Conflict`** — While one request with a key is running, a second with that key is refused with `409` ("key is in use"), preventing two simultaneous runs.

**Distributed lock** — A lock that works across several computers, used so only one takes the key at a time.

**Atomic storing** — The charge and the "key to response" record are stored in the same internal transaction, so a crash cannot leave one without the other.
- In the flow: crash before storing means a retry processes fresh (safe, nothing happened); the atomic transaction removes the risky in-between case.
</details>

Stripe's idempotency implementation is one of the most well-documented in the industry. Key design decisions:

**Storage:** Idempotency keys stored in a distributed database (likely Vitess/MySQL at their scale). Keys are partitioned by the key value itself for hot-spot prevention.

**24-hour window:** Keys expire after 24 hours. The rationale: a client retry happening 24 hours after the original is almost certainly a new business intent, not a network retry. Additionally, keeping keys indefinitely is prohibitively expensive.

**Request body fingerprint:** Stripe hashes the request body along with the key. If you send the same key with different parameters (e.g., different `amount`), Stripe returns 400 with error code `idempotency_key_reuse_with_different_params`. This protects against accidental key reuse.

**In-flight locking:** While a request is being processed for a given idempotency key, subsequent requests with the same key return 409 Conflict ("key is in use"). This prevents concurrent processing of the same key.

**Exactly-once charge guarantee:** Even if Stripe's backend processes a charge and then crashes before writing the response, the idempotency key is checked before processing. The charge state is stored in a transaction-safe way before the external response is generated.

```
Stripe server-side idempotency flow:
  1. Receive request with Idempotency-Key: ik_abc
  2. Acquire distributed lock on ik_abc
  3. Check: does ik_abc exist in idempotency store?
     YES: return stored response (unlock)
     NO:  proceed to step 4
  4. Process request (create charge in Stripe's DB)
  5. Store result in idempotency store atomically with processing
  6. Release lock
  7. Return response
  
  If crash at step 4: idempotency key not stored → retry processes fresh
  If crash at step 5: depends on whether step 4 and 5 are atomic
  → Stripe uses internal transactions to make steps 4+5 atomic
```

### Exactly-Once in Financial Ledgers

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Ledger** — A permanent, add-only list of every money movement. Balances are *derived* by adding up the entries.

**Double-entry bookkeeping** — An accounting method (in use since the 1400s; the chapter cites 1494) where every transaction is recorded twice: a **debit** in one account and a matching **credit** in another, so the books always balance.
- *Example:* a customer pays $99.99: debit the customer wallet 9999 cents, credit the revenue account 9999 cents.

**Natural idempotency** — The structure itself blocks duplicates: both entries share a `transaction_id`, and a unique rule on `(transaction_id, account_id, entry_type)` stops the same entry from being recorded twice.

**SQL features** — `CHECK (entry_type IN ('DEBIT', 'CREDIT'))` accepts only those two words; `CHECK (amount_cents > 0)` forbids zero or negative amounts. `UNIQUE (a, b, c)` makes the *combination* unique. `ON CONFLICT (...) DO NOTHING` ignores a duplicate. `BEGIN; ... COMMIT;` wraps both inserts in one transaction.

**Balance query** — `SUM(CASE WHEN entry_type = 'CREDIT' THEN amount_cents ELSE -amount_cents END) AS balance_cents` adds credits and subtracts debits: `CASE WHEN ... THEN ... ELSE ... END` is "if / otherwise", `SUM` adds all, `AS` gives a nickname to the result column, `WHERE account_id IN (...)` limits to listed accounts, `GROUP BY account_id` totals each account separately. A read-only query has no side effects, so it is itself idempotent.
</details>

Double-entry bookkeeping (the foundation of accounting since 1494) is inherently idempotent:

```sql
-- Double-entry ledger: every transaction has two entries (debit + credit)
-- The pair shares a transaction_id → natural idempotency

CREATE TABLE ledger_entries (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id UUID NOT NULL,        -- shared by debit and credit entry
    account_id     TEXT NOT NULL,
    entry_type     TEXT NOT NULL CHECK (entry_type IN ('DEBIT', 'CREDIT')),
    amount_cents   BIGINT NOT NULL CHECK (amount_cents > 0),
    currency       CHAR(3) NOT NULL,
    description    TEXT,
    recorded_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (transaction_id, account_id, entry_type)  -- prevents duplicate entries
);

-- Record a payment charge ($99.99 from customer wallet to revenue account):
BEGIN;
-- Debit: reduce customer wallet balance
INSERT INTO ledger_entries (transaction_id, account_id, entry_type, amount_cents, currency)
VALUES ('txn_abc123', 'wallet_customer_456', 'DEBIT', 9999, 'USD')
ON CONFLICT (transaction_id, account_id, entry_type) DO NOTHING;

-- Credit: increase revenue account
INSERT INTO ledger_entries (transaction_id, account_id, entry_type, amount_cents, currency)
VALUES ('txn_abc123', 'account_revenue', 'CREDIT', 9999, 'USD')
ON CONFLICT (transaction_id, account_id, entry_type) DO NOTHING;
COMMIT;

-- Duplicate attempt with same transaction_id:
-- Both INSERTs hit ON CONFLICT → DO NOTHING
-- Ledger unchanged → exactly-once semantics via natural idempotency

-- Verify balance (sum of credits - sum of debits per account):
SELECT account_id,
       SUM(CASE WHEN entry_type = 'CREDIT' THEN amount_cents ELSE -amount_cents END) AS balance_cents
FROM ledger_entries
WHERE account_id IN ('wallet_customer_456', 'account_revenue')
GROUP BY account_id;
-- This query is itself idempotent (no state mutation)
```

---

## Real-World Example

### Uber's Payment System — Idempotency at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Uber / trip** — Uber is a ride-hailing company; a *trip* is one ride. It handles millions of payments daily, hence "at scale" (very large volume).

**Payment method / deterministic key** — A *payment method* is the card or wallet used. Uber's key `{trip_id}:{payment_method_id}:{amount}` is *deterministic*: built from known facts rather than random. If the phone loses signal mid-charge, it can rebuild the same key and retry, so no stored key is needed.
- *Trade-off:* two genuinely separate charges with the same trip, method and amount would collide.

**Mobile app / connectivity** — The rider's phone app; *connectivity* is whether it has a working network connection.

**Split payments / Uber for Business** — One trip paid partly by a personal card and partly by a company account. Each part gets its own key (`{trip_id}:personal`, `{trip_id}:business`).

**Saga with compensation** — Both parts must succeed or both are undone. If one fails, the other is reversed by a compensating action (a refund). *(Saga explained in "Prerequisites" above)*

**Reconciliation job** — Runs every 5 minutes; finds payments PENDING over 10 minutes; asks processors (**Stripe**, **Braintree** — a similar payment company) what happened; resolves or *escalates* (hands to humans, the payments operations team).

**SLA (Service Level Agreement)** — A promise about service quality; here, 99.99% of payments resolved automatically within 30 minutes. 99.99% means at most 1 in 10,000 is missed.
</details>

Uber processes millions of payments per day. Their payment system is designed around explicit idempotency at every layer.

**Trip payment idempotency:**
- Idempotency key: `{trip_id}:{payment_method_id}:{amount}` (deterministic, not UUID)
- Rationale: if the mobile app loses connectivity mid-charge, it can reconstruct the exact same key from trip context and retry safely
- The deterministic key means: no client-side state needed to store the key (it can be derived from known fields)

**Multi-party split payments (Uber for Business):**
- One trip charge may split across: rider's personal card + company credit
- Each split has its own idempotency key: `{trip_id}:personal` and `{trip_id}:business`
- Both must succeed or both must be rolled back → implemented as a Saga with compensation

**Reconciliation at Uber's scale:**
- "No payment should stay unresolved for > 30 minutes"
- Automated reconciliation job runs every 5 minutes
- Queries Stripe/Braintree for all payments in PENDING state > 10 minutes
- Resolves or escalates to the payments operations team
- SLA: 99.99% of payments resolved within 30 minutes automatically

---

## Failure Scenarios

### Scenario 1: Idempotency Key Not Passed to External API

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A story showing how a real bug appears and how to fix it.

**Braintree** — A payment processor (owned by PayPal) used like Stripe to charge cards through an API. `/transactions` is the endpoint for charging.

**Internal DB / 500 error** — The payment service's own database. A *500* status code means "the server had an internal error". The charge succeeded at Braintree but the service failed to save it and answered 500.

**User retry without a key** — The user sees the error and presses Pay again. Neither request carries a key, so Braintree treats them as two purchases: $150 + $150 = $300.

**Root causes** — (1) no key to Braintree; (2) no key stored on the client; (3) no unique constraint in the database.

**Fix** — Generate the key client-side first and save it in **localStorage** (a small storage area inside the user's web browser that survives refresh); send the same key on every attempt; forward it to Braintree; use `ON CONFLICT (idempotency_key)` to return the existing record.

**Reconciliation fallback / webhook** — Check daily that every Braintree charge has a matching payment row. A *webhook* is a message the processor sends to your server when something happens (a charge was made); comparing webhook events against the table finds orphans.
</details>

```
Payment service: calls Braintree (payment processor) without idempotency key.
User clicks "Pay" on checkout page.
POST /payments → payment service → POST to Braintree /transactions {amount: 150.00}
Braintree: charges card. Returns 200. {transaction_id: "bt_xyz789"}

Network issue: payment service connection to internal DB times out.
Payment service: cannot save payment record. Returns 500 to user.

User: sees error. Clicks "Pay" again.
Frontend: sends new POST /payments (new request, no idempotency key on the second request either).
Payment service: calls Braintree again → NEW transaction → card charged AGAIN.

Result: $300 charged for a $150 order. Double charge. Customer calls support.

Root cause:
  1. No idempotency key sent to Braintree
     → Braintree sees two different requests → two charges
  2. No client-side idempotency key stored
     → Frontend retried with no key
  3. No unique constraint on payment record
     → No DB-level protection

Fix:
  1. Generate idempotency key CLIENT-SIDE before clicking Pay
     Store in localStorage: {orderId: "ord-789", idemKey: "ik_abc123", status: "pending"}
  2. Pass key to backend on every attempt (same key on retry)
  3. Backend passes key to Braintree:
     POST /transactions {amount: 150.00, idempotency_key: "ik_abc123"}
  4. On retry: Braintree sees same key → returns original response → one charge
  5. Backend: ON CONFLICT (idempotency_key) → return existing record → no double save

Reconciliation fallback:
  Even with the fix: reconcile Braintree transactions daily against payments DB.
  Any Braintree charge without a matching payment record → investigate.
  Automated: compare Braintree webhook events to payments table.
```

### Scenario 2: Inventory Double-Deduction from Duplicate Saga Events

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Saga / command / event** — A *saga* is a multi-step process spread over services. A *command* is a message telling a service to do something (`ReserveInventory`); an *event* is a message announcing something happened (`InventoryReserved`).

**Consumer offset commit** — A Kafka consumer records how far it has read (its offset). If it crashes after processing but before recording, on restart it reads that message again. This is at-least-once in action.

**Double deduction** — Stock 50, one sale processed twice leaves 48 instead of 49. The shop shows "0" too early and loses a real sale.

**Non-idempotent handler** — `inventory.quantity -= reservation.quantity;` means "subtract". Repeating it subtracts again. `-=` is "decrease by".

**Fix with a natural key** — `existsByOrderId(...)` asks if a reservation for this order exists; if so, log and `return` (skip). Otherwise deduct and save the reservation *in one transaction*. Even better: `INSERT ... ON CONFLICT DO NOTHING` plus a unique rule on `(order_id, product_id)` lets the database do the check.
</details>

```
Order Saga: step 2 sends ReserveInventory command to InventoryService.
Kafka: delivers the message.
InventoryService: processes it, deducts stock, publishes InventoryReserved.
InventoryService: crashes before committing the Kafka consumer offset.

On restart: InventoryService consumer resumes from last committed offset.
  → Re-reads the same ReserveInventory message.
  → Processes it again → deducts stock AGAIN.
  
  Stock: MacBook Pro, initial=50. After first deduction: 49. After second: 48.
  But only one order was placed. Inventory count is wrong.
  Under-counted by 1 unit → one lost sale when inventory reaches "0" prematurely.

Root cause:
  Kafka consumer: at-least-once delivery.
  InventoryService handler: NOT idempotent.
  
  Handler code:
    // NOT idempotent:
    inventory.quantity -= reservation.quantity;
    inventoryRepository.save(inventory);
    // Duplicate call: deducts again. No check for prior processing.

Fix:
  Make handler idempotent with natural key check:
    // Check if reservation already exists for this orderId:
    if (reservationRepository.existsByOrderId(event.getOrderId())) {
        log.info("Duplicate ReserveInventory for orderId={}, skipping", event.getOrderId());
        return;
    }
    
    // Atomic: deduct and create reservation in one transaction:
    inventoryRepository.decrementQuantity(productId, quantity);
    reservationRepository.save(new Reservation(event.getOrderId(), productId, quantity));
    
  The reservationRepository.existsByOrderId() check prevents double-deduction.
  
  Or: use INSERT ON CONFLICT DO NOTHING + unique constraint on (order_id, product_id)
  → DB-enforced idempotency, no application-level check needed.
```

---

## Performance Considerations

### Idempotency Key Lookup Performance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance** — How fast and how much a system can do.

**Lookup / overhead** — A *lookup* is fetching a record by its key. *Overhead* is the extra cost added to each request; the rule says it should be under 10% of total request time.

**Milliseconds (ms)** — Thousandths of a second. 0.3–1 ms is very fast.

**Redis** — A very fast in-memory data store (data kept in RAM, the computer's quick working memory). `GET key` reads; `SET key value EX 86400` saves with an expiry of 86,400 seconds (24 hours). *LAN* means a local network inside one data centre. A single Redis server can do 100K+ *ops/s* (operations per second).

**RPS (requests per second)** — How many requests arrive each second. 10,000 RPS means 10,000 requests per second.

**PostgreSQL store** — A durable database. Indexed lookups take 1–5 ms, writes 2–10 ms. At 10,000 RPS the database may become the *bottleneck* (the part that limits the whole system).

**Write-through cache / durable fallback** — Check fast Redis first, keep the durable record in PostgreSQL. *(Strictly this is a "cache-aside" style read; write-through means writing to both at once.)*

**Record size / bytes / KB / GB** — A *byte* stores one character; **KB** ≈ 1,000 bytes; **MB** ≈ 1,000 KB; **GB** ≈ 1,000 MB. A UUID as text takes 36 bytes. Total about 1–6 KB per key. `1M × 6 KB = 6 GB` (M = million; × = multiply).

**Redis Cluster / shard** — Spreading data over several Redis servers; to *shard* is to split data by key. Alternatively store only a hash and the status code to stay under 1 KB per key.

**Bloom filter** — A compact structure that answers "have I definitely not seen this key?" It never says "no" wrongly (*no false negatives*) but sometimes says "maybe" for a key it hasn't seen (*false positive*, here 1%). It is *probabilistic* (works on chance). **O(1)** means lookup time does not grow with the number of keys. If the filter says "no", skip the database. Memory: 10M keys × 10 bits = 100M bits = 12.5 MB (a *bit* is a single 0-or-1 value; 8 bits make a byte).
</details>

```
Every non-idempotent request requires a lookup before processing.
Lookup cost must be < 10% of total request processing time.

Redis-based idempotency store (recommended for high-throughput):
  Lookup: GET ik_abc123 → 0.3-1ms (Redis LAN)
  Write: SET ik_abc123 {response} EX 86400 → 0.3-1ms
  Total overhead: 0.6-2ms
  
  At 10,000 RPS: 10,000 Redis ops/second → well within Redis single-node capacity (100K+ ops/s)

PostgreSQL-based idempotency store:
  Lookup: SELECT by idempotency_key (indexed) → 1-5ms
  Write: INSERT with UNIQUE constraint → 2-10ms
  Total overhead: 3-15ms
  
  At 1,000 RPS: manageable. At 10,000 RPS: may be PostgreSQL bottleneck.
  Use: write-through cache (Redis check first, PostgreSQL as durable fallback)

Idempotency record size:
  Key: 36 bytes (UUID string) or ~50 bytes (composite key)
  Response body: 500 bytes - 5 KB (typical API response)
  Metadata: ~100 bytes
  Total per key: ~1-6 KB
  
  At 1M unique operations/day with 24h retention:
    1M × 6 KB = 6 GB Redis memory for idempotency store
    (reasonable for dedicated Redis instance)
  
  At 100M operations/day:
    100M × 6 KB = 600 GB → too large for single Redis
    → Redis Cluster: shard by key prefix
    → Or: store only key hash + response code (not full response body): < 1 KB/key

Bloom filter pre-check (for very high-cardinality idempotency):
  Bloom filter: probabilistic data structure, O(1) lookup, no false negatives.
  Check Bloom filter first: if key NOT in filter → definitely new request (no DB lookup needed).
  If key MIGHT be in filter → do DB lookup to confirm.
  
  Saves DB lookups for new requests (the common case).
  Bloom filter false positive rate: 1% (configurable).
  Memory: 10M keys × 10 bits/key = 12.5 MB (highly efficient).
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one good property costs you another. There is rarely a perfect option, only the best fit for your situation. The two tables below compare approaches along several axes.

**Atomicity** — "All or nothing" (the A of ACID). *Strong* atomicity means the system guarantees it; *weak* means a crash or race can leave half-done work.

**ACID** — Four database promises: Atomicity, Consistency, Isolation, Durability. Redis is "not ACID": it is built for speed and does not give the same guarantees by default (for example a crash can lose the latest writes).

**Complexity / performance / failure handling** — *Complexity*: how hard to build and maintain. *Performance*: speed and capacity. *Failure handling*: what you must do when things break.

**DB UNIQUE constraint** — A database rule against duplicates. Strong, simple, fast. Your code must handle the `ON CONFLICT` outcome (see the earlier "Database-Level Idempotency" section).

**Separate idempotency table** — A dedicated table of keys and saved responses in the same database, so it is covered by the same transactions. It needs a cleanup job to delete old rows.

**Redis key (TTL-based)** — Keys stored in Redis that disappear automatically after a *TTL* (time to live). Fast but weaker durability.

**Application-level check** — A SELECT followed by an INSERT written in your own code. Fast and simple but vulnerable to a **race condition**: two requests both see "not found" and both insert.

**Outbox + relay** — Write data and an event row in one transaction; a separate relay publishes it. The relay may re-send, so it must be idempotent.

**Kafka EOS (Exactly-Once Semantics)** — Kafka's transaction features. Strong but demands careful configuration and has a throughput cost.

**Locking strategies** — *Throughput* is the amount of work done per second. *Contention handling* is how a method behaves when requests compete.
- **SELECT FOR UPDATE**: locks the row and makes others wait; good for high-value rows like wallets.
- **Optimistic locking (`@Version`)**: no lock, check a version counter at write time, retry on conflict; good when conflicts are rare.
- **Distributed lock (Redis `SETNX`)**: a lock shared across services. `SETNX` means "SET if Not eXists" — only the first caller succeeds. Risk: the lock times out while still needed.
- **No locking (append-only)**: only ever add new rows and never change old ones, so nothing competes. It is the model of **event sourcing** (store the history of events) and **ledgers** (lists of money movements).
</details>

| Approach | Atomicity | Complexity | Performance | Failure Handling |
|---------|-----------|------------|-------------|------------------|
| DB UNIQUE constraint | Strong (DB guarantees) | Low | Excellent | ON CONFLICT handling |
| Separate idempotency table | Strong (same DB) | Medium | Good | Table cleanup needed |
| Redis key (TTL-based) | Weak (Redis not ACID) | Low | Excellent | TTL-based expiry |
| Application-level check | Weak (race conditions) | Low | Excellent | Requires SELECT + INSERT |
| Outbox + Relay | Strong (DB transaction) | Medium | Good | Relay must be idempotent |
| Kafka EOS | Strong (Kafka guarantees) | High | Medium | Complex config |

| Locking Strategy | Throughput | Contention Handling | Use Case |
|-----------------|------------|---------------------|----------|
| SELECT FOR UPDATE | Medium | Blocks concurrent | High-value resources (wallets) |
| Optimistic Locking (@Version) | High | Retries on conflict | Low-contention state |
| Distributed Lock (Redis SETNX) | Medium | Lock timeout risk | Cross-service coordination |
| No locking (append-only) | Highest | No contention (by design) | Event sourcing, ledgers |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production considerations** — Lessons for running a system for real users, as opposed to a demo.

**Generate the key before the request** — The key must exist on the client *before* sending (see earlier explanation) and be saved durably (written somewhere that survives a restart) so that a retry after an app crash can reuse it. A UUID v4 is a random 128-bit ID.

**Pass-through to external APIs** — Forward the same key to Stripe so Stripe's own duplicate protection works. If you forward nothing, your retry creates a new charge.

**PENDING monitoring** — *Monitoring* means watching metrics and raising an *alert* (a notification to the engineers) when something looks wrong. The chapter's alert rule `COUNT(*) WHERE status='PENDING' AND created_at < NOW() - INTERVAL '15 minutes' > 0` reads as "count payments still PENDING after more than 15 minutes; alert if any." (It is written as shorthand; a real SQL query also needs `SELECT ... FROM payments`.)

**Test idempotency explicitly** — A *unit test* is a small automatic check of one piece of code. Normal tests call something once, so you must write a test that sends the same request twice with the same key and checks that only one payment is created. **CI (Continuous Integration)** is a robot that runs all tests automatically whenever code changes; this test should run there.

**`processed_events` TTL cleanup** — The table of already-handled Kafka events must be trimmed. Kafka *retention* (how long Kafka keeps messages) is 7 days, so deleting older records is safe.

**Expiry longer than retry window / SLA** — The key must be remembered longer than any client might retry (e.g. 1 hour of retries needs more than 1 hour of memory). An **SLA** (Service Level Agreement) is a promise about service, such as how fast incidents are resolved; keys must outlive it. An **incident** is a production problem.
</details>

1. **Idempotency keys must be generated before the request is sent, not after.** If the key is generated server-side and returned in the response, and the response is lost in a network timeout — the client has no key to retry with. The key must be generated client-side (UUID v4) and stored durably before the request is made.
2. **Pass idempotency keys through to external APIs.** If your payment service receives an idempotency key from your client and calls Stripe, pass the same key to Stripe (or a deterministic derivative). If you don't, you lose Stripe's idempotency guarantee: your service retries → Stripe creates a new charge.
3. **Treat PENDING payment states as a critical monitoring metric.** PENDING payments that don't resolve within 15 minutes indicate either: a bug in the reconciliation loop, an external API outage, or a stuck saga. Alert on: `COUNT(*) WHERE status='PENDING' AND created_at < NOW() - INTERVAL '15 minutes' > 0`.
4. **Test idempotency explicitly — it won't be naturally tested.** Standard unit tests call each operation once. Write explicit tests: call the same operation twice with the same idempotency key → verify that the second call returns the same result and does NOT create a second payment/reservation/entry. This test should be part of your CI pipeline.
5. **The `processed_events` table for Kafka consumers needs TTL cleanup.** Without cleanup, the table grows forever. Schedule: `DELETE FROM processed_events WHERE processed_at < NOW() - INTERVAL '7 days'`. Safe because Kafka's retention period is 7 days — no event older than 7 days will be redelivered, so the deduplication record is no longer needed.
6. **Idempotency key expiry must be longer than the maximum realistic retry window.** If clients retry for up to 1 hour: key expiry must be > 1 hour. Stripe uses 24 hours. Never set key expiry shorter than your SLA for resolving incidents (you may need to retry operations hours later during incident recovery).

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Key reuse across operations** — Using one idempotency key for different actions (a charge and then a refund). The second action is mistaken for a duplicate and gets the first one's saved answer. One key identifies *one* operation instance.

**Application check without DB constraint** — Code that looks ("SELECT") then writes ("INSERT"). Two **concurrent** requests (overlapping in time) can both see "not found" and both write. Only a database `UNIQUE` rule is atomic.

**Not handling `ON CONFLICT` / `DataIntegrityViolationException`** — With a unique constraint, a concurrent duplicate insert makes the database raise an error. The Java/Spring name for it is `DataIntegrityViolationException`. If uncaught it becomes a *500 Internal Server Error* (an HTTP code for "the server failed"); the code should catch it and return the existing record.

**Message idempotency vs operation idempotency** — The Kafka *idempotent producer* ensures a message appears once in the log. But a *consumer* can still be handed a message again after a crash, so the consumer's action (charge, deduct) needs its own protection (a `processed_events` table or `ON CONFLICT`).
</details>

1. **Using the same idempotency key for different operations.** Key reuse across different operations (e.g., key for charge also used for refund) corrupts the idempotency store — the second operation gets the first operation's cached response. Keys must be unique per operation instance.
2. **Checking idempotency in application code without a DB constraint.** Application-level check without DB constraint: two concurrent threads both check simultaneously (read), both see "not exists," both proceed to write. DB unique constraint is the only reliable safeguard against this race.
3. **Not handling `ON CONFLICT` in client code.** If you add a UNIQUE constraint on `idempotency_key`, concurrent duplicate inserts will throw a `DataIntegrityViolationException`. Client code must catch this and return the existing record — not propagate the exception as a 500 error.
4. **Conflating message delivery idempotency with operation idempotency.** Kafka idempotent producer prevents duplicate messages in the log. But Kafka consumers still process each message at least once. Consumer-side operation idempotency (processed_events table, ON CONFLICT) is separate and required even with idempotent producers.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scoped to a request, not a business operation** — If the client creates a fresh key on every attempt, a retry of the *same* purchase looks brand new. The client must save the original key (in a database or **localStorage**, small storage inside a web browser).

**Reconciliation that only checks the local database** — Comparing your tables against each other cannot detect that Stripe charged the card while your record was lost. Use the external API as the **source of truth** (the final authority).

**`SELECT FOR UPDATE` on hot rows** — A *hot row* is one that many requests want. Locking it makes them queue (*serialize*: run one at a time), so throughput collapses to however fast one transaction finishes. Alternative: an **append-only ledger** — insert new entry rows (no waiting), and compute the balance by adding them up (*aggregation*).

**Marking published too early** — The outbox *relay* must mark an event as published only after Kafka confirms. `published_at = NOW()` is a column that records the time. `acks=all` is the Kafka setting that makes the broker confirm only after all in-sync replicas (backup copies) have stored the message. Marking early means that if Kafka is down the event is "published" in the table but never delivered.
</details>

1. **Idempotency key scoped to a request, not a business operation.** A client that makes a fresh request (new UUID) for the same business intent (retrying a failed checkout) has no idempotency protection — they generate a new key because they don't persist the original key. The client must store the key durably (database or localStorage) before making the request.
2. **Reconciliation job that only checks the local database.** A reconciliation job that compares local `PENDING` records against local `SUCCEEDED` records catches inconsistencies between tables in the same DB. It does NOT catch the case where Stripe charged the card but the DB record is lost entirely (crash before commit). Reconciliation must query the external API (Stripe) as the source of truth.
3. **`SELECT FOR UPDATE` on hot rows at high concurrency.** A wallet that processes 10,000 transactions per second: `SELECT FOR UPDATE` on the wallet row means all 10,000 transactions serialize (one at a time). Effective throughput: 1 transaction at a time (limited by lock hold time). Solution: account for high-write throughput by using append-only ledger entries (no locking, just INSERT) and deriving balance from aggregation.
4. **Outbox relay that marks events as published before Kafka acknowledges.** If the relay marks `published_at = NOW()` before confirming Kafka receipt, and Kafka is temporarily unavailable, the event is marked published but never delivered. Use `acks=all` on the Kafka producer and only mark the event as published after receiving acknowledgment.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design, like a bad odour: not proof of a bug, but a hint that trouble is likely.

**POST endpoints without key support** — An *endpoint* is a URL an API answers at. `POST` is not idempotent by default, so mobile networks that automatically re-send requests cause double processing.

**Calling an external API without a key** — Timeouts then cause double charges.

**Unmonitored PENDING states** — Stuck payments silently pile up with nobody alerted.

**Processed-events table without TTL** — *TTL* (time to live) auto-deletes old rows. Without it the table grows without bound (*unbounded*), queries slow down (*degrade*), and the duplicate check itself becomes slow.

**Application-only idempotency** — With no database constraint, *concurrent* duplicates (arriving together) slip past the check.

**Server-generated key returned in response** — Lost on timeout, so the client cannot retry safely.

**Mutable balance column** — A *mutable* value is one you overwrite in place. If the balance is stored as a number you update separately from the entries, a crash between the two updates makes them *desync* (disagree). Deriving the balance from the entries avoids this.
</details>

- **POST endpoints without idempotency key support** → duplicate requests from mobile network retries cause double processing
- **Payment service that calls external payment API without passing idempotency key** → timeouts cause double charges
- **PENDING payment states not monitored or alerted on** → stuck payments silently accumulate
- **Processed events table with no TTL cleanup** → table grows unbounded → query performance degrades → idempotency check itself becomes slow
- **Idempotency implemented only at application layer (no DB constraint)** → concurrent duplicate requests bypass the application check
- **Idempotency key generated server-side and returned in response** → lost on network timeout → client cannot retry safely
- **Ledger balance stored as a mutable column (not derived from entries)** → balance can desync from entries on crash-between-updates

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — A very senior engineer who guides technical decisions across many teams. This section is how such a person thinks about the topic.

**Correctness vs performance optimisation** — A *correctness* guarantee means the answer is right under failure; an *optimisation* just makes things faster. Idempotency is the first kind.

**"Correct only in the lab"** — Software tested only when nothing fails looks fine, but real networks fail constantly.

**Side effect / same intent** — A *side effect* is a lasting change (charge, deduction). *Same intent* is the same business decision, even if it was sent twice.

**Three questions** — (1) What if this is called twice? (2) What if the reply is lost after success? (3) How do we repair the leftovers? The third needs a **reconciliation loop**, a recurring job that compares systems and fixes mismatches (the "last line of defense").

**Axiom** — A rule accepted as a starting truth. Here: any operation with a side effect must be idempotent.

**"Normal network conditions"** — Things that happen routinely: **TCP retransmissions** (TCP is the Internet's reliable-delivery protocol; it silently re-sends lost data), **load balancer retries** (a *load balancer* spreads requests over servers and may re-send to another), mobile app retries on reconnect, **exponential backoff** (a client waits 1 s, then 2 s, 4 s, 8 s... between retries), and **Kubernetes pod restarts** (Kubernetes is software that runs programs in containers; a *pod* is one running unit, and restarting it cuts in-flight connections — requests currently mid-way).
</details>

Idempotency is a correctness guarantee, not a performance optimization. It is the difference between a system that is correct under failure and one that only works when nothing goes wrong. In production, things always go wrong: network timeouts happen, clients retry, services restart mid-operation. A system without idempotency is a system that is correct only in the lab.

**The three questions to ask about any operation with side effects:**

1. **What happens if this operation is called twice with the same intent?** Can the second call distinguish itself from the first? Does it produce a second effect (double charge, double deduction) or return the result of the first (idempotent)?

2. **What happens if the response is lost after the operation succeeds?** Can the caller safely retry? Is there a way for the retry to get the same result without re-executing the operation? If not — you have a correctness gap.

3. **What is the reconciliation strategy if inconsistency occurs despite idempotency?** Idempotency reduces inconsistencies to near-zero but not zero. The reconciliation loop is the last line of defense: it detects any remaining inconsistencies and corrects them automatically. Every distributed payment operation needs a reconciliation loop.

**The Principal Engineer's idempotency axiom:**
*Any operation that has a side effect must be idempotent, or the system will produce incorrect results under normal network conditions.*

"Normal network conditions" includes: TCP retransmissions, load balancer retries, mobile app retries on reconnect, client-side exponential backoff, Kubernetes pod restarts that cut in-flight connections. These are not edge cases — they happen multiple times per hour in production.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist where engineers examine a design for problems before it ships. The ten questions are a checklist.

**POST/PUT/PATCH endpoints** — HTTP methods that change data. `PUT` replaces a resource (naturally idempotent); `POST` creates (not idempotent); `PATCH` changes part (depends). The `Idempotency-Key` *header* is extra information on the request carrying the key.

**Generated client-side and stored durably** — Created by the caller before sending, and saved where it survives a restart.

**Passed through to external APIs** — Forwarded to **Stripe** and **Braintree** (payment processors) and **Twilio** (a service that sends SMS texts and phone calls).

**DB UNIQUE constraint on `idempotency_key`** — A database rule stopping duplicate keys, versus an application-only check.

**Kafka consumers / `processed_events` / matching Kafka retention** — Consumers can receive repeats; this table records handled event IDs; it should be trimmed on a schedule that matches how long Kafka keeps messages.

**PENDING monitoring and reconciliation** — Payments awaiting an outcome are watched and alerts raised; a job asks the external system to resolve them.

**Append-only ledger vs `SELECT FOR UPDATE`** — For busy balances, insert entry rows instead of locking one row.

**Tested explicitly** — A test calls the same operation twice and checks the second call does not create a second effect.
</details>

1. For every POST/PUT/PATCH endpoint: is an `Idempotency-Key` header supported? Are duplicate requests with the same key detected and handled correctly?
2. Are idempotency keys generated client-side and stored durably before the request is sent?
3. Is the idempotency key passed through to external APIs (Stripe, Braintree, Twilio)?
4. Is there a DB UNIQUE constraint on the idempotency_key column (not just an application-level check)?
5. For Kafka consumers: is there a `processed_events` table or equivalent deduplication mechanism?
6. Are payment records in PENDING state monitored and alerted on?
7. Is there a reconciliation job that queries external APIs to resolve stuck PENDING records?
8. Is the `processed_events` table cleaned up on a schedule (matching Kafka retention period)?
9. For high-throughput account balances: is `SELECT FOR UPDATE` avoided in favor of append-only ledger entries?
10. Is idempotency tested explicitly — calling the same operation twice and verifying the second call does not produce a second effect?

---

## Visual / Animation Specification

### Animation 1: Network Timeout — The Three Possible Worlds

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated diagram that a designer or developer could build. It is a storyboard in words.

**Panel** — One box in a side-by-side layout. Here three panels show three possible realities.

**Spinner** — A small rotating icon meaning "working".

**Status codes 200 and 402** — `200` means success. `402` is the HTTP code "Payment Required"; Stripe uses it (and similar errors) when a card payment is refused.

**Lightning bolt / network failure** — A visual symbol for a lost message.

**TIMEOUT / "State: ???"** — The sender waited without an answer and cannot know the real state.

**Retry without a key vs with the same key** — Without a key, Stripe makes a second charge (two records: **double charge**). With the same **idempotency key**, Stripe recognises the repeat and returns the original response: one charge. **Idempotent** means repeating has no extra effect. The three panels show why "unknown" is the dangerous one.
</details>

**Three side-by-side panels: "Charge Happened," "Charge Did Not Happen," "Unknown (Timeout)."**

**Step 1:** Client sends request. Arrow flies from Client to Stripe. Stripe processes (spinner).

**Step 2:** Three outcomes shown side by side:
- Panel 1: Stripe responds 200. Arrow returns to client. Client: ✅ charge confirmed.
- Panel 2: Stripe error 402. Arrow returns to client. Client: ❌ charge failed.
- Panel 3: Stripe charges card. Response arrow starts flying → hits lightning bolt (network failure) → disappears. Client: waits → TIMEOUT. "State: ???"

**Step 3 (without idempotency key):** Client retries Panel 3. New request arrow. Stripe: NEW charge. TWO charge records in Stripe. Red alert: "DOUBLE CHARGE."

**Step 4 (with idempotency key):** Client retries Panel 3 with same key. Stripe: recognizes key → returns same response → ONE charge. Green: "IDEMPOTENT: one charge."

**Caption:** "The only safe retry strategy: same idempotency key. Stripe deduplicates. One charge guaranteed."

### Animation 2: Database UNIQUE Constraint Race Condition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Thread** — One independent line of work inside a program. Thread A and Thread B stand for two requests being handled at once.

**Shared table** — Both threads use the same database table; the column `idempotency_key` identifies the business intent.

**Race condition** — The result depends on the exact timing of two threads. Without a constraint, both run `SELECT` (look), both see "not found", and both `INSERT` (add), creating two rows.

**UNIQUE constraint** — The database rule that allows only one row per key. The database processes the two inserts one at a time: the first succeeds; the second fails with a *unique violation* error.

**Catching the exception** — *Exception* means an error raised by code. Thread B *catches* it (handles it on purpose) and reads the row that Thread A made, returning that result. One row exists: "DB-enforced idempotency".

**Atomic** — The database check-and-insert is one indivisible step, which is why it cannot be fooled by timing.
</details>

**Two threads: Thread A and Thread B. Shared database table with idempotency_key column.**

**Without constraint:**
- Thread A: SELECT → "not found" → proceeds to INSERT.
- Thread B: SELECT → "not found" (simultaneously) → proceeds to INSERT.
- Both INSERT → both succeed → two rows with same business intent.
- Red alert: "Duplicate record created."

**With UNIQUE constraint:**
- Thread A: INSERT → succeeds → row created.
- Thread B: INSERT → UNIQUE violation → catches exception → reads existing row → returns existing result.
- One row. Green: "DB-enforced idempotency."

**Caption:** "Application-level check has a race condition. DB UNIQUE constraint is atomic. Always use the constraint."

---

## Hands-On Tutorial

### Implementing End-to-End Idempotent Payment

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise with working code. It has three parts: a database schema (SQL), a small web server (Python), and test commands (shell).

**Schema / SQL keywords** — A *schema* is the table design. `CREATE TABLE`, `UUID`, `PRIMARY KEY`, `DEFAULT`, `NOT NULL`, `BIGINT`, `CHAR(3)`, `TIMESTAMPTZ` and `NOW()` define columns as in the earlier "Database-Level Idempotency" section. `idempotency_key TEXT NOT NULL UNIQUE` is the column that blocks duplicates. `CREATE INDEX ON payments (order_id);` makes lookups by order quick. `CREATE INDEX ON payments (status, created_at) WHERE status = 'PENDING';` is a **partial index**: it indexes only the PENDING rows, making the reconciliation query cheap and the index small.

**Python and Flask** — *Python* is a popular, readable programming language. *Flask* is a small Python library for building web servers. Lines starting with `#` are comments.

**Python constructs** — `import x` brings in a library (all of these are libraries that ship with Python; in this sample `uuid`, `hashlib` and the date helpers are imported but never actually used). `from a import b` imports one item. `app = Flask(__name__)` creates the web app. `create_engine("postgresql://user:pass@localhost/payments_db")` opens a connection setup to the database using a *connection URL* (user, password, host, database name; `localhost` means this same computer). `@app.route('/payments', methods=['POST'])` is a *decorator* saying "run the next function when a POST arrives at /payments". `def create_payment():` defines a function. `request.headers.get('Idempotency-Key')` reads a header. `if not x:` tests for missing. `return jsonify({...}), 400` sends a JSON reply with status 400 (*bad request*). `request.get_json()` reads the JSON body into a *dictionary* (key-to-value pairs written `{"a": 1}`; `data["order_id"]` fetches one). `with engine.begin() as conn:` opens a database transaction that commits at the end of the block (or rolls back on error). `conn.execute(text("""..."""), {...})` runs SQL; the triple-quoted text may span lines, and `:key`, `:amount` are *bind parameters* filled safely from the dictionary (preventing **SQL injection**, where an attacker sneaks commands into input). `fetchone()` gets one result row; `row.status` reads a column. `str(row.id)` converts to text. `return jsonify(...), 200, {"Idempotent-Replayed": "true"}` returns body, status and extra headers. `try: ... except X as e:` handles named errors. `__name__ == '__main__'` means "if this file is run directly"; `app.run()` starts the server.

**Flow** — Step 1: insert with `ON CONFLICT DO UPDATE` so the existing row is returned on a retry. Step 2: if the row is already SUCCEEDED or FAILED, replay it (`200`/`422` with the replay header). Step 3: otherwise call Stripe passing the same key, then update the row. Status codes: `201 Created` (first success), `422` (declined), `202 Accepted` (timeout; still working, retry with same key).
- *Note:* `stripe_charge`, `StripeCardDeclinedException` and `StripeTimeoutException` are placeholders the tutorial does not define. Also, when a retry finds a row still PENDING, the code falls through and calls Stripe again with the same key, which is safe only because Stripe deduplicates on that key.

**Shell test commands** — `curl` sends web requests from the terminal. `-X POST` picks the method; `-H "Name: value"` adds a header; `-d '...'` supplies the body; `\` at line end continues the command. `$(uuidgen)` runs a tool that prints a random UUID and pastes the result; `IK="ik_abc123"` stores text in a variable and `$IK` reads it. `psql payments_db -c "..."` runs one SQL command against the database using PostgreSQL's command-line client. `localhost:5000` is this computer, port 5000 (Flask's default).
- *Note:* the second `curl` omits `Content-Type: application/json`, so Flask would typically reject the body with `415 Unsupported Media Type`; add that header when running it.
</details>

```sql
-- Schema setup
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key TEXT NOT NULL UNIQUE,
    order_id        TEXT NOT NULL,
    customer_id     TEXT NOT NULL,
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    status          TEXT NOT NULL DEFAULT 'PENDING',
    stripe_charge_id TEXT,
    failure_reason  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ON payments (order_id);
CREATE INDEX ON payments (status, created_at) WHERE status = 'PENDING';
```

```python
# Flask payment API with full idempotency
import uuid
import hashlib
from datetime import datetime, timedelta
from flask import Flask, request, jsonify
from sqlalchemy import create_engine, text

app = Flask(__name__)
engine = create_engine("postgresql://user:pass@localhost/payments_db")

@app.route('/payments', methods=['POST'])
def create_payment():
    idempotency_key = request.headers.get('Idempotency-Key')
    if not idempotency_key:
        return jsonify({"error": "Idempotency-Key header is required"}), 400
    
    data = request.get_json()
    
    with engine.begin() as conn:
        # Idempotent insert:
        result = conn.execute(text("""
            INSERT INTO payments (idempotency_key, order_id, customer_id, amount_cents, currency)
            VALUES (:key, :order_id, :customer_id, :amount, :currency)
            ON CONFLICT (idempotency_key) DO UPDATE
                SET updated_at = payments.updated_at
            RETURNING id, status, stripe_charge_id, failure_reason, created_at
        """), {
            "key": idempotency_key,
            "order_id": data["order_id"],
            "customer_id": data["customer_id"],
            "amount": data["amount_cents"],
            "currency": data["currency"]
        })
        row = result.fetchone()
        
        # Existing completed payment (idempotent replay):
        if row.status == 'SUCCEEDED':
            return jsonify({
                "payment_id": str(row.id),
                "status": "succeeded",
                "stripe_charge_id": row.stripe_charge_id
            }), 200, {"Idempotent-Replayed": "true"}
        
        if row.status == 'FAILED':
            return jsonify({
                "payment_id": str(row.id),
                "status": "failed",
                "reason": row.failure_reason
            }), 422, {"Idempotent-Replayed": "true"}
    
    # Process payment (outside the insert transaction to avoid long-held locks):
    try:
        stripe_result = stripe_charge(
            amount=data["amount_cents"],
            currency=data["currency"],
            customer_id=data["stripe_customer_id"],
            idempotency_key=idempotency_key  # pass-through to Stripe
        )
        
        with engine.begin() as conn:
            conn.execute(text("""
                UPDATE payments
                SET status = 'SUCCEEDED', stripe_charge_id = :charge_id, updated_at = NOW()
                WHERE idempotency_key = :key
            """), {"charge_id": stripe_result["id"], "key": idempotency_key})
        
        return jsonify({
            "payment_id": str(row.id),
            "status": "succeeded",
            "stripe_charge_id": stripe_result["id"]
        }), 201
    
    except StripeCardDeclinedException as e:
        with engine.begin() as conn:
            conn.execute(text("""
                UPDATE payments
                SET status = 'FAILED', failure_reason = :reason, updated_at = NOW()
                WHERE idempotency_key = :key
            """), {"reason": e.decline_code, "key": idempotency_key})
        
        return jsonify({"status": "failed", "reason": e.decline_code}), 422
    
    except StripeTimeoutException:
        # Leave PENDING — client should retry with same key
        return jsonify({
            "status": "pending",
            "message": "Payment processing. Retry with same Idempotency-Key."
        }), 202

if __name__ == '__main__':
    app.run()
```

```bash
# Test idempotency:

# First call:
curl -X POST http://localhost:5000/payments \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: ik_$(uuidgen)" \
  -d '{"order_id":"ord-789","customer_id":"cust-456","amount_cents":9999,"currency":"USD","stripe_customer_id":"cus_abc"}'
# Returns: 201 Created, payment_id, stripe_charge_id

# Second call with SAME key:
IK="ik_abc123"
curl -X POST http://localhost:5000/payments \
  -H "Idempotency-Key: $IK" \
  -d '{"order_id":"ord-789","customer_id":"cust-456","amount_cents":9999,"currency":"USD","stripe_customer_id":"cus_abc"}'
# Returns: 200, Idempotent-Replayed: true, same payment_id
# No second Stripe charge.

# Verify only one record in DB:
psql payments_db -c "SELECT id, status, stripe_charge_id FROM payments WHERE idempotency_key = '$IK';"
# Exactly one row.
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question to test your understanding. These are grouped into *Conceptual* (explain ideas), *Architecture* (design a system) and *Quantitative* (calculate with numbers).

**At-most-once / at-least-once / exactly-once** — The three delivery promises. *At-most-once*: send once, never retry, so 0 or 1 effects. *At-least-once*: retry until acknowledged, so 1 or more effects. *Exactly-once*: exactly 1 effect; in practice at-least-once delivery plus a receiver that ignores duplicates. It is hardest because a sender can never be sure whether its last message arrived.

**Idempotency key (client-side, before the request)** — A label identifying one business intent, created by the caller and saved before sending, so that a retry after a lost response can reuse it.

**Dual-write problem / Outbox / `@Transactional`** — Changing a database *and* a message system cannot be done as one atomic step. `@Transactional` is a Spring (Java) label that wraps a method in a *database* transaction only; a Kafka publish inside it is outside that transaction, so one can succeed while the other fails. The *Outbox pattern* saves the event as a row in the same transaction.

**`ON CONFLICT DO NOTHING` vs `DO UPDATE`** — PostgreSQL clauses used with `INSERT` when a unique rule is hit. `DO NOTHING` skips the insert silently (and returns no row). `DO UPDATE` changes the existing row (even a no-op change), which lets `RETURNING` hand back the existing row in a single statement.

**`SELECT FOR UPDATE` on a shared balance** — Locks the row so other requests must wait one by one (*serialize*). At high *concurrency* (many simultaneous requests) this is a bottleneck. The alternative is an **append-only ledger**: insert new rows and add them up to get the balance.

**Funds transfer** — Moving money from Account A to Account B. You must think about the idempotency key, **atomicity** (both the debit and the credit happen together, using one transaction), **rollback** (undo everything if a step fails) and **crash mid-transfer** (the transaction ensures partial work is discarded, and the retry reuses the same key).

**Mobile app retry** — A phone app may automatically re-send after a connection drop. The client stores the key; the server uses a unique constraint and replays saved results.

**Kafka consumer reprocessing 10,000 events** — After a restart the consumer re-reads old messages. Without protection that would create 10,000 duplicate shipments. A deduplication table (`processed_events`) or a unique constraint on the order's shipment prevents it.

**Redis, TTL, steady state, KB/MB** — *Redis* is a fast in-memory store; *TTL* (time to live) deletes entries after a set time. *Steady state* is the level reached when old entries expire as fast as new ones arrive. **KB** (kilobyte) is about a thousand bytes and **MB** (megabyte) is about a thousand KB.

**p99 latency** — The delay that 99% of requests beat; only the slowest 1% take longer. If p99 is 800 ms, 99 of 100 requests finish within 800 milliseconds (**ms**, thousandths of a second).

**Threshold / throughput** — A *threshold* is a cut-off (here 1 second: slower than that counts as a timeout). *Throughput* is how many requests succeed per unit of work (here per 1,000 requests).
</details>

**Conceptual:**
1. Explain the three delivery semantics: at-most-once, at-least-once, and exactly-once. Why is exactly-once the hardest to achieve? What is the practical implementation of exactly-once?
2. What is an idempotency key? Why must it be generated client-side before the request is sent (not server-side in the response)?
3. Explain the dual-write problem. Why does the Outbox pattern solve it but publishing Kafka events inside a `@Transactional` method does not?
4. What is the difference between `ON CONFLICT DO NOTHING` and `ON CONFLICT DO UPDATE` in PostgreSQL? When would you use each for idempotency?
5. Why is a `SELECT FOR UPDATE` on a shared account balance a performance problem at high concurrency? What is the alternative pattern?

**Architecture:**
6. Design the complete idempotency strategy for a funds transfer system: transfer money from Account A to Account B. Both accounts are in the same database. Address: idempotency key, atomicity, rollback, and what happens if the server crashes mid-transfer.
7. A mobile app sends payment requests. The app may retry on network failure. Design the client-side and server-side components to guarantee exactly-once payment processing.
8. Your Kafka consumer processes "OrderPaid" events and creates shipment records. The consumer is restarted and re-processes 10,000 events. How do you prevent 10,000 duplicate shipments?

**Quantitative:**
9. An idempotency store uses Redis with a 24-hour TTL. Your service processes 5,000 unique payments per hour. Average response size stored: 2 KB per payment. How much Redis memory is consumed at steady state (after 24 hours of operation)?
10. A payment service calls Stripe. Stripe's API p99 latency is 800ms. On timeout (threshold: 1 second), 2% of requests time out. Each timed-out request is retried once with the same idempotency key. What is the effective throughput increase per 1,000 requests from supporting retry (vs failing immediately on timeout)?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Steady-state memory** — The amount of memory used once the system has been running long enough that expiring keys balance new ones. With a 24-hour TTL: the number of live keys is the hourly rate times 24.

**The arithmetic** — 5,000 keys per hour × 24 hours = 120,000 keys alive. Each key stores a 2 KB response plus about 100 bytes of metadata (extra bookkeeping data), so about 2.1 KB. `×` means multiply and `≈` means "approximately equal". 120,000 × 2.1 KB = 252,000 KB, which is about **252 MB** (megabytes).

**Is that a lot?** — A normal Redis server has 8–64 **GB** (gigabytes, a thousand MB), so 252 MB is tiny.

**Scaling up** — At 10× the load (50,000 payments an hour) it is 2.52 GB, still fine on one machine. At 100× it is 25 GB, which needs **Redis Cluster** (several Redis servers each holding part of the data, i.e. *sharding*) or storing only a hash of the response instead of the whole body. A *hash* is a short fixed-size fingerprint of data.
</details>

**Steady-state memory at 24-hour TTL:**
- Keys created per hour: 5,000
- Keys alive at any time: 5,000/hour × 24 hours = 120,000 keys
- Memory per key: 2 KB (response) + ~100 bytes (metadata) ≈ 2.1 KB
- Total: 120,000 × 2.1 KB = **252 MB Redis memory**

This is well within a standard Redis instance (typically 8-64 GB). No concern.

At 10× scale (50,000 payments/hour): 2.52 GB — still manageable on a single Redis node. At 100× scale: 25 GB — would require Redis Cluster or storing only response hash instead of full body.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Throughput analysis** — Counting how many successful operations you get per fixed amount of traffic.

**Percentages** — 2% of 1,000 is 20. So 20 requests time out. Without retry they are lost: 980 successes. With retry (same key) they succeed: 1,000. The increase is 20 per 1,000, i.e. 2%.

**Retry with the same idempotency key** — Stripe either returns the stored result (if the first try did charge) or processes it fresh (if not). Either way exactly one charge exists.

**Latency numbers** — **p99** is the time that 99% of requests beat. The solution compares about 800 ms for a full charge with about 100 ms for a key lookup. **ms** means milliseconds.

**"Recovered successes" vs double charges** — The point is not just the extra 2%. Without a key, a naive retry could make a *second* charge. With the key, you get the success and zero double charges.
- *Note:* the premise is slightly inconsistent. If p99 is 800 ms, fewer than 1% of calls exceed 800 ms, so a 1-second timeout would be hit by well under 2%. Treat the 2% as a given number for the exercise.
</details>

**Throughput analysis:**
- 1,000 requests. 2% timeout = 20 requests timeout.
- Without retry: 20 requests fail → 980 successful payments.
- With retry (same idempotency key): 20 requests retried → Stripe recognizes key → returns stored result.
  - Additional 20 Stripe calls at p99 800ms = ~800ms extra latency for those 20 requests.
  - But: result already exists at Stripe → Stripe can return cached result faster (Stripe idempotency lookup: ~100ms vs full charge processing: ~800ms).
  - Effective: 20 requests succeed on retry → **1,000 successful payments** (vs 980 without retry).
  
**Throughput increase: 20 additional successful payments per 1,000 = 2% improvement.**

More importantly: these are not "recovered" successes — they are payments that WOULD have been double-charged without idempotency key support. The comparison is: 980 successful (without retry) vs 1,000 successful + 0 double charges (with retry + idempotency key).

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question hiring engineers ask to see how you think. The three below are the "beginner" tier.

**Idempotency** — An action that has the same effect whether performed once or many times. *Real-world examples:* setting a thermostat to 20 degrees; pressing an elevator button; saving a file to the same name.

**Payment API timeout** — Your program sent a charge request but never got a reply, so it does not know whether the card was charged. The safe way: retry with the same idempotency key so the processor returns the original outcome.

**HTTP status codes 429 and 503** — Three-digit numbers in every web response. **429 Too Many Requests**: *you* are sending too fast (rate limited); slow down and retry later. **503 Service Unavailable**: the *server* is overloaded or down temporarily; retrying later may work. Both often include a `Retry-After` header saying how long to wait. Each is a case where retry is appropriate, which is why the retried action must be idempotent.
</details>

- What is idempotency? Give a real-world example of an idempotent operation.
- What happens when a payment API call times out? How do you handle it safely?
- What is the difference between a 429 and a 503 HTTP status code?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior level** — Questions for experienced engineers who are expected to explain the mechanisms.

**UNIQUE constraint vs application-level check** — A *unique constraint* is a database rule enforced atomically, even for requests at the same instant. An application check (SELECT then INSERT) has a **race condition**: two requests both see "not found" before either inserts.

**Dual-write problem and Outbox** — You cannot update a database and publish to a message system in one atomic step. The *Outbox pattern* saves the event as a row in the same database transaction as the data; a relay publishes it afterwards (at least once), and consumers deduplicate.

**Mobile payment key design** — If the user closes the app mid-payment, the key must be saved on the device (durable storage) *before* the request so a restart can reuse it, or it must be derived from stable facts (like order ID).

**`SELECT FOR UPDATE`** — A command that reads a row and locks it so others wait. Right for high-value rows with moderate traffic (a wallet). Wrong for *hot rows* (very busy), where everyone queues and throughput collapses; also risk of **deadlock** (two transactions each holding a lock the other needs, so both wait forever).
</details>

- Explain how a DB UNIQUE constraint provides idempotency guarantees. Why is an application-level check insufficient?
- Walk through the dual-write problem. Why does the Outbox pattern solve it?
- Design an idempotency key scheme for a mobile payment app where the user might close the app mid-transaction.
- What is `SELECT FOR UPDATE`? When is it appropriate, and when does it cause problems?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff level** — A seniority above senior: engineers who design systems spanning teams.

**Idempotency at every layer** — A request passes through several stages and each must handle duplicates. The **client** (the app) generates and stores the key. The **API gateway** (a single front door that receives all requests and forwards them to the right service) can pass the key through and reject missing ones. The **payment service** records the key with a unique constraint. The **external payment processor** (such as Stripe) gets the same key. The **Kafka consumer** (a program that reads messages) deduplicates events with a processed-events table.

**Reconciliation investigation** — With 50 payments stuck in PENDING: look at ages, ask the processor for the true status of each, update records, publish missing events, and find the root cause (outage? bug? lost response?).

**Idempotent producer vs transactional producer** — *Idempotent producer* (Kafka): stops duplicate messages in one partition caused by retries (broker tracks producer ID and sequence numbers). *Transactional producer*: also writes to several topics/partitions atomically, so all appear or none do, and can commit the consumer's progress in the same transaction. The transactional one builds on the idempotent one.
</details>

- Design the complete payment processing flow for a checkout system with idempotency at every layer: client, API gateway, payment service, external payment processor, and Kafka consumer.
- A reconciliation job finds 50 payments stuck in PENDING state. Walk through your investigation and resolution steps.
- Explain Kafka exactly-once semantics. What is the difference between idempotent producer and transactional producer?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal level** — The highest tier here: open-ended, large-scale design questions with trade-offs.

**Global payment platform scale numbers** — *10M transactions/day* is about 115 per second on average (10,000,000 ÷ 86,400 seconds), with higher peaks. *5 regions* are five geographic data-centre locations. *24-hour idempotency window* means keys are remembered for a day.

**Storage, expiry, cross-region synchronization** — *Storage*: where keys live. *Expiry*: when they are forgotten. *Cross-region synchronization*: making sure the same key sent to two regions is not processed twice. This is hard because regions are far apart and the link between them can fail. A common answer is to route each key to one "home" region, or use a globally consistent database.

**Failure modes** — The ways the design can break (a region going down, a store losing data, a split network).

**Redis-only idempotency store** — Redis is fast and keeps data in memory. What it offers: quick lookups and expiry. What can go wrong: data in memory may be lost on a crash or *failover* (switching to a backup server that has not received the latest writes), so a duplicate can slip through after the loss. Accept it only when a duplicate is cheap or a durable second check (a database constraint) exists behind it.

**0.001% to 0.0001%** — A *percentage* is a part out of 100, so 0.001% means 1 in 100,000 payments. The question asks you to name the engineering steps that make double charges rarer (database constraints, durable client keys, reconciliation, better monitoring) and what each costs (latency, complexity, money).
- *Note:* 1 in 10,000,000 is 0.00001%, not 0.0001% (which is 1 in 1,000,000); the question's percentage and fraction differ by a factor of ten.
</details>

- Design the idempotency architecture for a global payment platform: 10M transactions/day, 5 regions, 24-hour idempotency window. Address: storage, expiry, cross-region synchronization, and failure modes.
- A team proposes using Redis for idempotency key storage (no database). Evaluate: what correctness properties does this provide? What can go wrong? Under what conditions would you accept this design?
- The double-charge rate for your payment platform is 0.001% (1 in 100,000 payments). Your CEO says this is unacceptable. Walk through the engineering changes required to get this to 0.0001% (1 in 10M), and the trade-offs each change introduces.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's key points. Each bullet restates an idea you have met.

**The core problem** — After a network timeout you cannot know whether the action succeeded. Retrying a non-idempotent action risks doing it twice.

**Delivery semantics** — At-most-once → at-least-once → exactly-once. Exactly-once is *built* (at-least-once plus idempotent handlers); the network does not give it.

**Idempotency key** — Generated by the client, saved before the request, sent in the `Idempotency-Key` header and forwarded to external APIs. It scopes deduplication to one business operation.

**DB-level enforcement / TOCTOU** — A `UNIQUE` constraint on the key is the only reliable guard against simultaneous duplicates. **TOCTOU** (Time Of Check To Time Of Use) is the race where you check a condition ("not there yet") and the world changes before you act on it ("insert"). An application-level check has exactly this flaw.

**Dual-write solution** — The outbox: write the data and an outbox event in one transaction; a relay publishes after commit; consumers must be idempotent via `ON CONFLICT` or a `processed_events` table.

**PENDING state and reconciliation** — A timeout leaves the payment PENDING. A background job queries the external API and settles it as SUCCEEDED or FAILED, publishing the matching event.

**Ledger design** — *Double-entry bookkeeping* records each transaction as a debit and a credit linked by a transaction ID, with a unique rule on `(transaction_id, account_id, entry_type)`, so repeats are ignored. The balance is *derived* (credits minus debits) rather than stored, so it cannot drift from the entries.
</details>

Idempotency is the engineering property that makes distributed systems correct under the inevitable failures of production:

- **The core problem:** Network timeouts make "did this operation succeed?" unknowable. Without idempotency, retries cause double effects (double charges, duplicate inventory deductions). Idempotency makes retries safe by ensuring multiple calls with the same intent produce the same result.
- **Delivery semantics:** At-most-once (fire and forget) → At-least-once (retry until ack) → Exactly-once (at-least-once + idempotent handlers). Exactly-once is implemented, not guaranteed by the network.
- **Idempotency key:** Client-side generated UUID, stored before the request, passed in `Idempotency-Key` header, passed through to external APIs. The key scopes the deduplication to a specific business operation instance.
- **DB-level enforcement:** UNIQUE constraint on `idempotency_key` is the only reliable safeguard against concurrent duplicate requests. Application-level checks have a TOCTOU race condition.
- **Dual-write solution:** Outbox pattern — write domain state AND outbox event in one DB transaction. The relay publishes atomically after commit. Consumer must be idempotent (ON CONFLICT or processed_events table).
- **PENDING state:** Payments left PENDING by timeout are resolved by reconciliation: query the external API, update to SUCCEEDED or FAILED, publish the appropriate event. No payment should stay PENDING indefinitely.
- **Ledger design:** Double-entry bookkeeping with UNIQUE constraint on (transaction_id, account_id, entry_type) → naturally idempotent. Balance derived from entries (sum of credits - sum of debits) → never inconsistent.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Checklist of explanations** — Each ✅ line is something you should be able to say aloud in your own words. A ✅ is simply a checkmark emoji.

**Client-side key generation** — The key is created before the request, not returned in the response, because a lost response would leave the client without a key to retry with.

**UNIQUE constraint vs concurrent requests** — The database checks and inserts atomically, so of two simultaneous identical requests exactly one wins.

**Dual-write atomicity gap / Outbox** — Two separate systems cannot commit together; the outbox closes the gap by putting the event inside the database transaction.

**PENDING state machine and reconciliation loop** — A payment moves PENDING to SUCCEEDED or FAILED; a periodic job resolves any left in PENDING.

**`SELECT FOR UPDATE` serializing hot rows / append-only ledger** — Locking a busy row forces transactions into a queue; adding new ledger rows instead avoids the wait.

**Kafka idempotent producer vs consumer idempotency** — The producer-side feature prevents duplicate *messages in the log*; consumer-side deduplication (the `processed_events` table) prevents duplicate *effects* when a message is delivered twice.
</details>

- ✅ Why idempotency keys must be generated client-side before the request (not returned in the response)
- ✅ How a DB UNIQUE constraint prevents the concurrent duplicate request race condition that application-level checks cannot
- ✅ The dual-write atomicity gap and why the Outbox pattern closes it
- ✅ The PENDING payment state machine and why a reconciliation loop is required
- ✅ Why SELECT FOR UPDATE on hot rows serializes transactions (and the append-only ledger alternative)
- ✅ How Kafka idempotent producer (broker-level dedup) differs from consumer-side idempotency (processed_events table)

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 21 / Search Systems** — The next chapter. A *search system* helps users find documents by words quickly (like a website's search box).

**Elasticsearch** — Popular open-source software that stores documents and searches them in milliseconds, even across billions of records. It is usually run on a cluster (a group of cooperating computers).

**Full-text search** — Matching on the words *inside* documents (not just exact IDs), including handling word variations.

**Read model** — A copy of data organised purely for fast reading (compare CQRS: separate designs for reads and writes). Search indexes are read models built from your main database.

**Inverted index** — A lookup table from *word to the list of documents containing it*, like the index at the back of a book. It makes word search fast.

**Relevance scoring (TF-IDF and BM25)** — Ranking search results by how well they match. *TF-IDF* (Term Frequency × Inverse Document Frequency) scores a word higher if it appears often in a document but rarely across all documents. *BM25* is a refined, widely used scoring formula in the same family.

**Sharding and replication** — *Sharding* splits data into pieces spread across machines; *replication* keeps extra copies of each piece for safety and read capacity.

**Near-real-time indexing / segment merge / freshness** — New documents become searchable within about a second, not instantly. Elasticsearch writes small files called *segments* and periodically *merges* them into bigger ones; *freshness* is how up to date search results are.

**Index lifecycle management** — Automatic rules to move old data to cheaper storage or delete it.

**Mapping explosion** — Too many different field names creating a huge, slow description of the data layout (the *mapping*).

**Split-brain problem** — A cluster breaks into two groups that each think they are in charge, so they accept conflicting changes. It is a form of *network partition* (the network breaks so some computers cannot reach others even though all are running).
</details>

**Chapter 21 — Search Systems: Elasticsearch and Full-Text Search at Scale.** You have mastered data correctness across distributed operations. Chapter 21 covers specialized read models built for text search: inverted indexes (how Elasticsearch stores and retrieves documents in milliseconds across billions of records), relevance scoring (TF-IDF and BM25), sharding and replication in Elasticsearch, near-real-time indexing (the segment merge process and why it matters for freshness), and the operational challenges of running Elasticsearch at scale — index lifecycle management, mapping explosion, and the split-brain problem in ES clusters.
