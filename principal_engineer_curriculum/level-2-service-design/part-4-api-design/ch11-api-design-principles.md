# Chapter 11 — API Design Principles

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 11. Every term is explained again in these boxes, so you can read it on its own.

**Program / software** — A list of precise instructions that a computer follows to do a job (a web browser, a banking app, the code behind a shopping website). Software is the instructions; hardware is the physical machine.
- *Analogy:* a recipe is software; the kitchen and stove are hardware.

**Client and server** — A *server* is a program (running on a computer somewhere) that waits for requests and answers them. A *client* is the program that asks. Your phone's shopping app is a client; the shop's computers that hold the product list are the server.
- *Analogy:* a customer (client) at a restaurant counter, and the kitchen (server) that prepares what was asked for.
- *Example:* your weather app asks a weather server, "What is the temperature in Paris?", and the server answers "18 degrees."

**Request and response** — A *request* is the message a client sends ("give me this" or "do this"). A *response* is the message the server sends back (the result, or an error). Almost all of the internet works as request, then response.

**API (Application Programming Interface)** — The agreed list of requests a program is willing to answer, and exactly what each answer looks like. It is how one program talks to another program, the way a menu is how a customer talks to a kitchen. The customer does not need to know how the kitchen works inside, only what can be ordered.
- *Example:* a payments company offers an API where another company's website can say, "charge this card 20 dollars," and get back "done" or "declined."
- *Why it matters:* this entire chapter is about how to design these "menus" well.

**Design** — Deciding in advance how something should be shaped (what it is called, how it behaves, what it promises) before building it, so it is easy to use and hard to misuse.

**Principles** — Time-tested rules of thumb that guide design decisions. They are not laws, but ignoring them usually causes pain later.

</details>

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Difficulty label** — A rating of how hard the chapter is, so you know what to expect. It says nothing about how smart you are; it describes how many ideas must be held in your head at once.

**Intermediate** — The ideas build on basic knowledge (such as what a server and a request are) and combine several concepts. Everything needed is explained in these boxes.

**Advanced** — The ideas go into fine detail that even many working programmers do not fully know. It is normal to read tricky parts twice.

**Intermediate → Advanced** — The arrow `→` here means "moving on to". The chapter starts at an intermediate level and ends at an advanced one.

</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Must Know** — A label meaning this topic is required knowledge for the job being described, not a nice extra.

**API (Application Programming Interface)** — The agreed list of requests a program answers and the exact shape of each answer; how one program talks to another. *(explained fully in "# Chapter 11 — API Design Principles" above)*

**Contract** — In everyday life, a written promise between two parties. In software, an API is a contract: "if you send me this, I promise to reply with that." Both sides rely on it, so changing it carelessly breaks the other side.
- *Analogy:* a phone-company plan: you can expect the same terms next month as this month.

**System** — A set of programs and machines that work together to do one overall job (for example, everything that makes an online shop work).

**Microservice** — A small program that does one narrow job (for example, "handle payments" or "store user profiles"). A big product is built from dozens or hundreds of these small programs talking to each other, usually through their APIs.
- *Analogy:* a restaurant where one person only chops, one only grills, and one only plates, and they pass things along through agreed hand-off points.

**Boundary** — The line between what one team owns and what other teams depend on. An API sits exactly on that line: everything behind it is private, and everything exposed through it is promised to others.

**Consumer / client** — Whoever uses an API: another program, a mobile app, a website, or another team's service. If you publish an API, they are your consumers.

**Integration** — One program being connected to another so they can exchange information. "200 integrations" means 200 other programs rely on yours.

**Stable** — Not changing unexpectedly. A stable API behaves the same way next year as it does today.

**Breaking change** — A change to an API that makes existing consumers stop working (for example, renaming something they were reading). The opposite is a *backward-compatible* change, which leaves existing consumers working.
- *Example:* a shop renames the "price" label in its data to "cost"; every app looking for "price" now shows blank prices.

**Architecture lock-in** — When early design choices become so deeply depended upon that changing them is too expensive. A poorly designed API can lock a whole company into an awkward internal design.

**Bug** — A mistake in a program that makes it do the wrong thing.

**Ship** — To release software to real users. "Before they ship" means before the real world starts depending on it.

**Principal Engineer** — A very senior software engineer who sets technical direction across many teams, rather than only building one feature. This curriculum is written to train for that role.

**Standards** — Written, organisation-wide rules (naming conventions, formats) so that all teams' APIs feel consistent.

</details>

**Must Know** — APIs are the contracts between systems. Every microservice is defined by its API: it is the boundary between what you own and what others depend on. A well-designed API is stable for years and enables rapid integration. A poorly designed API becomes a source of breaking changes, consumer bugs, and internal architecture lock-in. Principal Engineers set API standards for their organizations, review APIs before they ship, and catch design errors that are expensive to fix once clients depend on them.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This section points to earlier chapters; the boxes in this chapter re-explain what you need so you can read this one on its own.

**Network** — Two or more computers connected so they can send each other messages (over cables, Wi-Fi, or the internet).

**Network layers** — The network job is split into stacked levels, each doing one task and relying on the level beneath (like a postal system: writing the letter, addressing the envelope, trucking the mail). The chapter named here describes those levels.

**TCP (Transmission Control Protocol)** — A set of rules (a *protocol*) for sending data reliably: it numbers the pieces, checks they all arrived, and re-sends any that got lost. Slower to set up, but safe.
- *Analogy:* registered mail with delivery confirmation.

**UDP (User Datagram Protocol)** — A lighter protocol that just sends the pieces and does not check they arrived. Fast, but things may get lost. Used where speed matters more than perfection (live video, games).
- *Analogy:* tossing postcards in a mailbox with no tracking.

**Protocol** — An agreed set of rules for how two computers talk, including the format of messages and the order of steps, like the etiquette of a phone call ("hello", "who is this?", "goodbye").

**HTTP (HyperText Transfer Protocol)** — The protocol the web is built on. A client sends a request such as "GET me this page", and the server sends a response. APIs in this chapter mostly use HTTP.
- *Example:* typing a web address into your browser sends an HTTP request for that page.

**HTTP fundamentals** — The basic building blocks of HTTP: the *method* (verb) saying what you want, the *URL* saying where, *headers* carrying extra information, a *status code* summarising the result, and an optional *body* carrying the data.

**DNS (Domain Name System)** — The internet's phone book. It turns a human-friendly name like `example.com` into the numeric address of the computer (an IP address) that actually hosts it.

**TLS (Transport Layer Security)** — The technology that encrypts (scrambles) traffic between client and server so eavesdroppers cannot read it. It is the "S" in `https://`, and the padlock in your browser.

**HTTP/2** — A newer version of HTTP that is faster because it can send many requests at once over one connection and uses a compact binary format instead of plain text.

**Status code** — A three-digit number at the start of an HTTP response telling you how things went. `200` means success, `404` means "not found", `500` means "the server broke." They are grouped by first digit: 2xx success, 4xx client mistake, 5xx server problem.

**Header** — A labelled line of extra information attached to a request or response (for example, which data format is being used). Think of it as the writing on the outside of an envelope.

**Consistency** — Whether different copies of the same data agree with each other (everyone sees the same bank balance).

**Consensus** — A way for several computers to agree on one answer even when some of them fail or messages get lost.

**Idempotency** — A property of an operation: doing it once, or doing it many times in a row, leaves the system in the same state. "Set the light switch to ON" is idempotent (pressing it again changes nothing). "Add one egg to the bowl" is not.
- *Why it matters:* it is what makes retries safe, and is a major theme of this chapter.

**Exactly-once** — The guarantee that an action happens one time, not zero and not twice. It is very hard to achieve over unreliable networks, so systems usually combine retries with idempotency to get the same effect.

**Failure modes** — The different ways something can break (a server crashes, a message is lost, a response is slow).

**Timeout** — A limit on how long a program will wait for a response before giving up and treating the request as failed.

**Retry** — Sending the same request again after a failure or timeout, hoping it works this time.

**Circuit breaker** — A safety device in software. If a service keeps failing, the breaker "trips" and stops sending it requests for a while, so the failing service is not buried and callers fail fast.
- *Analogy:* the electrical breaker in your house that cuts power to prevent a fire.

</details>

Chapter 3 — Network Layers, TCP & UDP (HTTP fundamentals)
Chapter 4 — DNS, HTTP & TLS (HTTP/2, status codes, headers)
Chapter 8 — Consistency, Consensus (idempotency, exactly-once)
Chapter 9 — Failure Modes (timeouts, retries, circuit breakers)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A list of what you should be able to do after finishing the chapter.

**Resource** — In API design, "a thing" the API is about: an order, a user, a payment. Each resource gets its own address.
- *Example:* "order number 123" is a resource.

**URL / URI (Uniform Resource Locator / Identifier)** — The address of something on the internet, like `https://api.example.com/orders/123`. It says which server to ask (`api.example.com`) and which resource (`/orders/123`).

**REST (Representational State Transfer)** — A set of design rules for HTTP-based APIs, described by Roy Fielding (a computer scientist) in his doctoral dissertation (a long research paper written for a PhD) in the year 2000. Its core idea: expose things as resources with addresses, and use the standard HTTP actions on them.
- *Example:* `GET /orders/123` means "show me order 123."

**Constraint** — A rule you must follow for the design to count as a particular style. REST has several constraints; this chapter lists them.

**Resource-oriented** — Designed around resources (nouns such as "orders") rather than around actions (verbs such as "doTheOrderThing").

**HTTP verb (method)** — The word at the start of an HTTP request saying what to do: `GET` (read), `POST` (create or trigger), `PUT` (replace), `PATCH` (partly change), `DELETE` (remove).

**Hierarchy** — Things arranged in levels, parent to child. In a URL: `/users/5/orders` means "the orders that belong to user 5."

**Idempotency / idempotency key** — Idempotency means repeating an action has no extra effect. An *idempotency key* is a unique label (like a ticket number) the client attaches so the server can recognise "this is a repeat of the same request" and not do it twice. *(idempotency explained fully in "## Prerequisites" above)*

**Backward compatibility** — Newer versions of an API still work with programs written for older versions. Old clients are not broken.

**Versioning** — Labelling releases of an API (v1, v2, ...) so that a big change can be offered as a new version while the old one keeps working.

**GraphQL** — A different style of API where the client sends a query describing exactly which fields it wants and the server returns exactly that. (Created at Facebook.)

**gRPC** — An API technology (from Google) made for fast communication between programs, using a compact binary format instead of readable text.

**Pagination** — Splitting a very long list into pages (the first 25 results, then the next 25...) instead of sending everything at once.
- *Analogy:* a book has pages; you do not receive all the pages glued into a single scroll.

**Filtering and sorting** — *Filtering* returns only items that match a condition ("only pending orders"). *Sorting* orders them ("newest first").

**Collection endpoint** — An address that returns a list of resources, such as `/orders`. An *endpoint* is one specific address on an API that accepts requests.

**Error response schema** — The agreed shape of an error message. A *schema* is a written description of the structure of data (which fields exist and what type each is).

**Error code vs human-readable message** — A code like `OUT_OF_STOCK` is for programs to react to; a sentence like "That item is sold out" is for people.

**Schema validation** — Automatically checking that data matches its schema (rejecting a "quantity" that is text instead of a number).

**Consumer-driven contract testing** — Automated tests where the *consumers* write down what they need from the API, and the API's builders run those tests to be sure they never break them.
- *Analogy:* customers write down the exact dishes they depend on, and the kitchen checks its menu against that list before any change.

</details>

By the end of this chapter you will be able to:

1. Explain the principles of REST and apply them correctly — including the specific constraints that make an API truly RESTful vs merely HTTP.
2. Design resource-oriented APIs with correct HTTP verbs, status codes, and URL hierarchies.
3. Implement idempotency — why it is necessary, how idempotency keys work, and how to build an idempotent endpoint.
4. Design for backward compatibility and versioning — never break existing clients.
5. Compare REST, GraphQL, and gRPC: the problem each solves, its trade-offs, and when to use each.
6. Design pagination, filtering, and sorting for collection endpoints.
7. Handle errors correctly — error response schema, error codes, human-readable messages.
8. Explain what makes an API contract — and how to enforce it with schema validation and consumer-driven contract testing.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Endpoint** — One specific address on an API that accepts requests, for example `/orders`. Each endpoint is like one item on a menu. *(also touched on in "## Learning Objectives" above)*

**JSON (JavaScript Object Notation)** — A plain-text way to write structured data that both people and programs can read. Data is a set of `"name": value` pairs inside curly braces.
- *Example:* `{"totalCost": 99.5}` means "a field called totalCost has the value 99.5."

**Field** — One named piece of data inside a record, like one box on a form (name, email, totalCost).

**Naming decision** — Choosing what to call a field. It sounds trivial, but once other programs read that field name, the name is part of the contract.

**External integration** — A program written by an outside company or customer that uses your API. You cannot see their code and cannot force them to change it.

**Path parameter `{id}`** — A placeholder in a URL. In `/users/{id}`, the curly braces mean "put the real user number here," e.g. `/users/42`.

**DELETE** — The HTTP verb meaning "remove this resource." *(explained fully in "## Learning Objectives" above)*

**404 Not Found** — The status code meaning "there is nothing at this address." If you delete a user and ask for them again, you get 404. *(status codes explained in "## Prerequisites" above)*

**Network flicker / lost response** — The network briefly fails, so a reply never reaches the client even though the server already did the work. The client cannot tell whether the request worked.

**Retry** — Sending the same request again after a failure. *(explained fully in "## Prerequisites" above)* In this story the retried delete answers 404 the second time, leaving the app unsure whether it worked.

**Support ticket** — A customer's report of a problem, handled by a support team.

**Half-life** — Borrowed from physics (the time for half of something to decay). Here it means "how long a decision stays in force." API decisions have a very long half-life.

**Database schema** — The planned structure of a database: its tables and columns. A *database* is organised, long-term storage of data. *Migrating* means changing it to a new structure and moving data into it.

**Refactor / data structure** — *Refactoring* is rearranging a program's internals without changing what it does. A *data structure* is the way data is organised inside a program (a list, a table).

**Immutable** — Unable to be changed. "Nearly immutable" means practically unchangeable because so many others rely on it.

**Mobile app** — A program installed on a phone. Old versions of it may stay on users' phones for years, still calling your API.

</details>

Imagine shipping an API endpoint that returns a JSON field named `totalCost`. Six months later, you discover you need to rename it to `totalAmount` to match your data model. You cannot — 200 external integrations depend on `totalCost`. The field is now permanent. You are paying the cost of that single naming decision for years.

Or: a mobile app calls `DELETE /users/{id}` and the server processes the delete, but the response is lost in a network flicker. The mobile app retries. If `DELETE /users/{id}` is not idempotent, the user is deleted twice — which may throw a 404 on the retry, leaving the client uncertain whether the delete succeeded. This causes a support ticket and a bug investigation.

API design decisions have a uniquely long half-life. A database schema can be migrated. An internal data structure can be refactored. An API that external clients depend on is nearly immutable. Getting it right requires deliberate design.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that helps you reason about something complicated.

**Contract vs implementation** — The *contract* is what the API promises (the visible behaviour). The *implementation* is the hidden code that makes it work. You may rewrite the implementation freely as long as the promise still holds.
- *Analogy:* a vending machine promises "press B4, get chips." What mechanism is inside does not matter to you.

**Inputs, outputs, guarantees** — What you may send in, what you get back, and what is promised about behaviour (for example "retrying is safe"). *(contract explained fully in "## Importance" above)*

**Expressive** — Rich enough to let clients express everything they genuinely need.

**Constrained** — Limited on purpose: the fewer things you promise, the more freedom you keep to change things later.

**Evolve** — To change gradually over time without breaking what exists.

**"Forever"** — A reminder that published API decisions are very hard to undo.

</details>

> **An API is a contract, not an implementation. The contract specifies what inputs are accepted, what outputs are produced, and what guarantees are made about behavior. The implementation can change freely as long as the contract is honored. Good API design means making a contract that is expressive enough for clients to do what they need, stable enough to avoid breaking changes, and constrained enough that you can evolve the implementation. Every API decision is a decision about what you are committing to forever.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Intuition** — A gut-level, everyday-life picture of an idea before the technical details.

**Analogy (menu)** — Here, an API is compared to a restaurant menu. The *menu* is the contract. The *kitchen* is the implementation. A *diner* is a client. *Ordering* is sending a request.

**Request parameters** — Extra details sent with a request, like "no onions" on an order. *(request explained fully in "# Chapter 11 — API Design Principles" above)*

**Response schema** — The agreed shape of what you get back, like the menu photo promising a burger with fries. *(schema explained fully in "## Learning Objectives" above)*

**Error codes** — Short fixed labels for what went wrong, like the allergy warnings on a menu: a program (or person) can react to them reliably.

**Backward compatible vs breaking** — Adding new dishes does not bother existing diners (backward compatible); removing a dish does (breaking). *(explained in "## Importance" and "## Learning Objectives" above)*

**Idempotency** — The same order submitted twice by accident (double-click, network glitch) is recognised and served once. *(explained fully in "## Prerequisites" above)*
- *Example of a glitch:* you tap "Pay" twice because the screen froze; a good system charges once.

**Versioning** — When a menu changes completely, open a new menu (v2) and keep the old one for those still expecting it. *(explained in "## Learning Objectives" above)*

</details>

Think of an API like a restaurant menu.

**The menu (API contract):** Specifies what you can order (endpoints), what you need to provide (request parameters), what you'll receive (response schema), and what can go wrong ("nut allergy warnings" = error codes). The kitchen (implementation) can change its recipes, suppliers, and cooking methods freely as long as the food you receive matches the menu description.

**Backward compatibility:** If the restaurant removes a dish from the menu, diners who expected it are disappointed — a breaking change. But if they add new dishes, no existing diners are affected — backward compatible.

**Idempotency:** If you accidentally submit the same order twice (network glitch, double-click), a good restaurant recognizes it's the same order and serves you once. A bad restaurant serves you twice and charges you twice.

**Versioning:** If the menu fundamentally changes (restaurant switches from Italian to Japanese), they don't change the current menu — they open a new menu (v2) and keep the old one for loyal customers still expecting Italian food.

---

## Visual Explanation

### REST Resource Hierarchy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Resource hierarchy** — Resources arranged parent-to-child in the address. `/orders/5/items` means "the items belonging to order 5". The address reads like a filing-cabinet path: cabinet, drawer, folder.

**Base URL** — The shared beginning of every address of an API, such as `https://api.example.com/v1`. Every endpoint is written after it. `https` means the traffic is encrypted; `api.example.com` is the server's name; `v1` is the version.

**Collection** — A resource that stands for a whole list: `/orders` is "all orders." Names are *nouns* (things) and *plural* (more than one), because the address names the list, not an action.

**Member of a collection** — One item in the list, addressed by adding its ID: `/orders/{orderId}`. The curly braces mean "replace with the real value", e.g. `/orders/123`.

**ID (identifier)** — A unique label for one record (order number, user number).

**Sub-resource** — A resource that lives inside another: `/orders/{orderId}/items` are the items of one order.

**Server-assigned ID** — The server (not the client) invents the ID when the item is created. That is why you cannot `POST` to a specific order address: the ID does not exist yet.

**HTTP verb → action matrix** — A table showing what each HTTP verb means on each kind of address:
- `GET` reads (list, or one item).
- `POST` creates a new item in a collection.
- `PUT` *replaces* the whole item with the version you send.
- `PATCH` changes only the parts you send.
- `DELETE` removes the item.
The `✗` mark means "not normally used here." The box-drawing characters (`┌ ─ │`) just draw the table in plain text.

**State transition** — Moving something from one state to another: an order goes from "placed" to "cancelled". *State* means the current condition of a thing.

**CRUD (Create, Read, Update, Delete)** — The four basic things you do with stored data. Many API actions fit CRUD; some (cancel, refund) are *state transitions* that are more than a simple update.

**Action as a sub-resource noun** — `POST /orders/{id}/cancel` looks like a verb ("cancel") but is modelled as creating a "cancel" event under the order. It is a pragmatic compromise for actions that are not simple CRUD.

**Order management system / payments** — The example system: it stores customers' purchase orders and the payments for them. A *refund* means giving money back.

</details>

```
Resource Hierarchy: Order Management System

Base URL: https://api.example.com/v1

Collections (nouns, plural):
  /orders                              ← all orders
  /orders/{orderId}                    ← specific order
  /orders/{orderId}/items              ← items in a specific order
  /orders/{orderId}/items/{itemId}     ← specific item in a specific order
  /users                               ← all users
  /users/{userId}/orders               ← orders belonging to a specific user

HTTP verb → action matrix:
┌─────────────┬─────────────────────┬──────────────────────────────────────┐
│ HTTP Verb   │ Collection /orders  │ Resource /orders/{id}                │
├─────────────┼─────────────────────┼──────────────────────────────────────┤
│ GET         │ List orders         │ Get a specific order                 │
│ POST        │ Create a new order  │ ✗ (id is server-assigned)           │
│ PUT         │ ✗ (replace all?)   │ Replace the full order resource      │
│ PATCH       │ ✗                  │ Partially update the order           │
│ DELETE      │ ✗ (delete all?)    │ Delete the order                     │
└─────────────┴─────────────────────┴──────────────────────────────────────┘

State transitions (not CRUD):
  POST /orders/{id}/cancel             ← state transition action
  POST /orders/{id}/fulfill            ← state transition action
  POST /payments/{id}/refund           ← state transition action
  (These are verbs, but modeled as POSTs to a sub-resource noun)
```

### HTTP Status Code Decision Tree

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Decision tree** — A flowchart of yes/no questions that leads you to one answer. Here: which status code should I return?

**Status code** — A three-digit number in an HTTP response saying how the request went. 2xx = success, 4xx = the client made a mistake, 5xx = the server has a problem. *(first digit meaning explained in "## Prerequisites" above)*

**Syntactically valid** — Well-formed according to the format rules, regardless of meaning. A **malformed** request breaks those rules, e.g. JSON with a missing bracket, or with a required field missing. The server answers **400 Bad Request**.

**Authentication** — Proving who you are (logging in, presenting a token). A *token* is a long secret string a client attaches to requests as proof of identity, like a wristband at a festival.

**Authorization** — Deciding what an identified person is allowed to do. You may have a valid wristband (authenticated) but not be allowed backstage (not authorized).

**401 Unauthorized** — Despite its name, it means "I don't know who you are": missing or bad credentials. *Note:* the name is a long-standing historical misnomer; it is really about authentication.

**403 Forbidden** — "I know who you are, but you are not allowed to do this."

**404 Not Found** — "Nothing exists at this address."

**409 Conflict** — "Your request clashes with the current state of the thing." Example: trying to cancel an order that has already shipped.

**201 Created** — Success, and a new resource was made. The `Location` *header* (a labelled line of extra information) tells you the new item's address.

**202 Accepted** — "I have received your request and will process it in the background." The work is *asynchronous* (async): not finished yet when the reply is sent.

**204 No Content** — Success, but there is nothing to send back (typical for a delete).

**200 OK** — Plain success with a response body.

**500 Internal Server Error** — "The server itself failed." It is the server's fault, not the client's.

**503 Service Unavailable** — "I am overloaded or down for now; try later." Often paired with a `Retry-After` header telling the client how many seconds to wait.

**429 Too Many Requests** — "You are sending too many requests too fast" (rate limiting; explained in "### Rate Limiting Design" below).

**Update conflict (PUT/PATCH)** — Two people edit the same thing at once and their changes clash; the server returns 409.

**Notation `→`, indentation** — Arrows mean "then / leads to". Indented lines are the next question under a given answer.

</details>

```
Request received → Is the request syntactically valid?
  No → 400 Bad Request (malformed JSON, missing required field)
  Yes → Is the client authenticated?
    No → 401 Unauthorized (missing/invalid auth token)
    Yes → Is the client authorized for this resource?
      No → 403 Forbidden (authenticated but lacks permission)
      Yes → Does the resource exist?
        No (GET/PUT/PATCH/DELETE) → 404 Not Found
        Yes (for PUT/PATCH: does the update conflict?) → 409 Conflict
        Yes → Process the request → Did it succeed?
          Yes (created) → 201 Created (with Location header)
          Yes (async)   → 202 Accepted (processing in background)
          Yes (no body) → 204 No Content (DELETE, some PUTs)
          Yes (body)    → 200 OK
          Server error  → 500 Internal Server Error
          Overloaded    → 503 Service Unavailable (with Retry-After)
          Rate limited  → 429 Too Many Requests (with Retry-After)
```

---

## Core Concepts

### 1. REST — The Real Constraints

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**REST (Representational State Transfer)** — A set of design rules for HTTP APIs, defined by Roy Fielding in 2000. It is often misunderstood to mean just "use HTTP and JSON". It is really an *architectural style*: a named collection of constraints that, together, make a system easy to scale and change. *(introduced in "## Learning Objectives" above)*

**Architectural style** — A recurring way of structuring a whole system, like "Gothic" or "modern" are styles for buildings.

**Constraint** — A rule you must follow to qualify as that style. REST has six.

**Separation of concerns** — Keeping different jobs in different parts so each can change without disturbing the others. The screen (UI, user interface) and the data storage are separate.

**Client-server** — Constraint 1: the client (UI) and server (data) are separate programs that evolve independently.

**Stateless** — Constraint 2: the server remembers nothing about you between requests; every request carries everything needed. *State* is remembered information about a conversation.
- *Analogy:* a fast-food counter where you re-state your whole order every time, instead of a waiter who remembers.

**Session / session cookie** — A *session* is the server remembering "this visitor is logged in". A *cookie* is a small piece of data the browser stores and sends with every request, often used to point to that session. A *token* in each request (such as a signed login proof) avoids server-side memory.

**Cacheable** — Constraint 3: responses say whether they may be saved and reused. A *cache* is a saved copy kept close by so a repeat question can be answered without asking the original source again.

**CDN (Content Delivery Network)** — A worldwide network of servers that hold copies of content near users for speed.

**Browser cache / gateway cache** — Copies kept inside your browser, or in a middle server (a *gateway*, the front door in front of services).

**Uniform interface** — Constraint 4, the defining one: every resource is handled in the same standard way. It has four sub-rules:
- *Resource identification:* each resource has an address (a *URI*, a kind of URL), e.g. `/orders/123`.
- *Manipulation through representations:* you never touch the thing itself; you exchange a *representation* of it (a JSON or XML text copy) and ask the server to change it. *XML* is an older tag-based data format, like `<order>...</order>`.
- *Self-descriptive messages:* the message says how to read it, using headers such as **Content-Type** (the format being sent) and **Accept** (the formats the client can understand).
- *HATEOAS (Hypermedia As The Engine Of Application State):* responses include links to what you can do next, like a website where you navigate by clicking links rather than memorising addresses. *Hypermedia* means content containing links.

**Layered system** — Constraint 5: there may be intermediate machines (a *proxy* that forwards requests on behalf of others, or a *load balancer* that spreads traffic across many servers) and the client cannot tell and need not care.

**Code-on-demand** — Constraint 6 (optional): the server may send runnable code (e.g. *JavaScript*, the programming language browsers run) to the client.

**Cache-Control** — A response header that states how long and by whom the response may be cached.

**Out-of-band documentation** — Instructions found outside the API's own responses (a separate manual). HATEOAS tries to put them inside the responses.

**Pagination cursor** — A marker for "where you stopped in a long list". Storing it on the server per session violates *stateless*. *(pagination explained in "## Learning Objectives" above; cursors in "### 7. Pagination — Offset vs Cursor" below)*

**"RESTful" in practice** — Usually just: HTTP + JSON + noun-based URLs + correct verbs and status codes. Full REST, including HATEOAS, is rare.

</details>

REST (Representational State Transfer, Fielding, 2000) is often misunderstood as "use HTTP with JSON." It is an architectural style with six specific constraints:

1. **Client-Server:** Separation of concerns — the UI and data storage evolve independently.
2. **Stateless:** Each request contains all information needed to process it. The server stores no session state between requests. (Authentication via token, not session cookie.)
3. **Cacheable:** Responses must declare whether they are cacheable. This enables CDN caching, browser caching, and gateway caching.
4. **Uniform Interface:** The defining constraint. Four sub-constraints:
   - **Resource identification:** Resources identified by URIs (`/orders/123`)
   - **Resource manipulation through representations:** Clients manipulate resources through their representations (JSON/XML), not direct resource access
   - **Self-descriptive messages:** Each message includes enough information to describe how to process it (Content-Type, Accept headers)
   - **HATEOAS:** Hypermedia As The Engine Of Application State — responses include links to related actions/resources
5. **Layered System:** Client can't tell if it's talking to the server or a proxy/load balancer. Enables CDNs, gateways, and caches transparently.
6. **Code-on-Demand (optional):** Servers can send executable code (JavaScript) to clients.

**What most "REST" APIs violate:**
- **Stateless:** Storing pagination cursor server-side per session → NOT REST
- **HATEOAS:** Not including `links` in responses to enable navigation without out-of-band documentation
- **Cacheable:** Not setting `Cache-Control` headers → caching behavior undefined

A "RESTful API" in practice usually means: HTTP + JSON + resource-oriented URLs + correct use of verbs and status codes. Full REST (including HATEOAS) is rare in microservices — the pragmatic subset is valuable, the HATEOAS part is optional for most systems.

### 2. Resource Design — The Foundation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Resource design** — Choosing what the "things" in your API are and how their addresses are arranged. Good design here makes everything else easier.

**RPC-style (Remote Procedure Call)** — An API style where each address is an *action*, as if calling a function on a remote machine: `POST /createOrder`. The chapter calls this "BAD" for ordinary CRUD, because HTTP already supplies the verbs.

**Query parameter / query string** — Extra values added after a `?` in a URL, as `name=value` pairs joined by `&`: `/orders?status=pending`. They commonly filter or sort a list.

**Noun vs verb** — *Nouns* name things (`orders`), *verbs* name actions (`create`). The rule: addresses are nouns, the HTTP verb is the action.
- *Example:* `GET /users/123` (read user 123) beats `POST /getUser?userId=123`.

**Plural collections** — Use `/users`, not `/user`, so the list and its members read consistently (`/users/123` is one member of `/users`).

**Sub-resource for relationships** — Use the path to show "belongs to": `GET /users/123/orders` is user 123's orders. *Exception:* *filtering* a collection by one of its own attributes (`/orders?status=pending`) properly uses a query parameter.

**`PATCH` with a body `{status: "cancelled"}`** — `PATCH` means "change only these fields". The curly-brace text is the *body* (the data sent with the request).

**State machine** — A model of the allowed states of something and the allowed moves between them (placed → shipped → delivered; you cannot go from "delivered" to "placed").

**Leaking knowledge** — If the client simply sets `status: cancelled`, the client must know which transitions are legal. Using `POST /orders/{id}/cancel` keeps that rule on the server.

**409 Conflict** — The server's answer when the action is not allowed in the current state (e.g. cancelling a shipped order). *(explained fully in "### HTTP Status Code Decision Tree" above)*

**Opaque identifier** — An ID with no readable meaning; clients treat it as a random label. If it hides no information, you can change how it is generated without breaking addresses.

**Semantic ID** — An ID that encodes meaning (a date, a user number, a sequence). Clients start depending on that meaning, and you cannot change it.

**ULID (Universally Unique Lexicographically Sortable Identifier)** — A 26-character unique ID (like `01HQBV...`) that is random yet starts with the creation time, so IDs sort roughly in time order.

**Sequence** — A counter that increases (1, 2, 3...), as in "seq-42".

</details>

**Rule 1: Nouns, not verbs (for standard CRUD).**
```
BAD (RPC-style):
  POST /getUser?userId=123
  POST /createOrder
  POST /deleteOrder?orderId=456
  POST /updateOrderStatus

GOOD (Resource-oriented):
  GET    /users/123
  POST   /orders
  DELETE /orders/456
  PATCH  /orders/456  {status: "cancelled"}
```

**Rule 2: Plural nouns for collections.**
```
BAD:  /user/123
GOOD: /users/123
```
Collections are plural because `/users` represents the collection and `/users/123` a member of it. Consistent pluralization makes the hierarchy immediately readable.

**Rule 3: Use sub-resources for relationships, not query parameters.**
```
BAD:  GET /orders?userId=123
GOOD: GET /users/123/orders

(Exception: filtering a collection: GET /orders?status=pending is correct — 
 filtering the /orders collection by status attribute)
```

**Rule 4: Modeling state transitions.**

Not everything is CRUD. "Cancel an order" is not a PUT on the order with `status: cancelled` — that leaks state machine knowledge to the client (they must know valid transitions). Instead:
```
POST /orders/{id}/cancel      ← explicit state transition
POST /orders/{id}/fulfill     ← explicit state transition
POST /payments/{id}/refund    ← explicit state transition
```

The server enforces valid transitions; the client calls an action. If the cancellation is invalid (order already shipped), the server returns 409 Conflict with a clear error body.

**Rule 5: Resource IDs — use opaque identifiers.**
```
BAD:  /orders/2024-01-15-user-789-seq-42  ← encodes business logic in ID
GOOD: /orders/01HQBVZ3KX9Y8FMNP7CGQRST4E  ← ULID (opaque, sortable)

Opaque IDs let you change the underlying storage/sequence without breaking URLs.
Semantic IDs create a contract around internal structure.
```

### 3. HTTP Verbs — The Full Semantics

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Semantics** — The meaning and promises attached to something, beyond its mere shape. A verb's semantics say what you may assume about it.

**HTTP verb (method)** — The word saying what to do with a resource: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS. *(basic meanings explained in "## Learning Objectives" above)*

**Side effect** — A change a request causes on the server (creating, editing or deleting something). "No side effects" means it only looks.

**Safe** — A method that does not change anything on the server. Because of that, browsers can call it freely (for example, *prefetching* links, i.e. loading likely-next pages early).
- *Analogy:* reading a menu changes nothing in the kitchen; ordering does.

**Idempotent** — Doing the same operation N times gives the same result as doing it once. Vital for safe retries. *(explained fully in "## Prerequisites" above)*
- *Example:* "set the thermostat to 21" is idempotent; "raise the thermostat by 1" is not.

**GET** — Retrieve a resource. Safe and idempotent.

**HEAD** — Like GET but returns only the headers, not the body (handy for checking if something exists or changed).

**OPTIONS** — Asks what is allowed on an address. Browsers use it for **CORS preflight**. *CORS (Cross-Origin Resource Sharing)* is the browser's security rule limiting which websites may call which APIs; a *preflight* is a harmless question the browser asks first ("may I?") before the real request.

**POST** — Create something or trigger an action. Neither safe nor idempotent: sending the same form twice usually makes two records.

**PUT** — Replace the entire resource with what you send. Idempotent: the same replacement twice gives the same final state.

**PATCH** — Apply a partial update. Whether it is idempotent depends on what the change means.

**DELETE** — Remove the resource. Idempotent: after the first delete it is gone, and a second call still leaves it gone (even though the *reply* differs: 200 then 404).

**Set semantics vs increment/append semantics** — "Set quantity to 2" gives the same state if repeated. "Add one more item" or "increment by 1" grows each time, so it is **not** idempotent.

**✅ / ❌ / "Depends"** — Marks in the table meaning yes / no / it depends.

**Cancelled / fulfilled** — Order states: *cancelled* = stopped before completion; *fulfilled* = completed and delivered.

**`productId`, `quantity`, `items`** — Names of fields in the example data: which product, how many, and the list of order lines.

</details>

Each HTTP verb carries specific semantic guarantees beyond just "what operation it does":

| Verb | Safe? | Idempotent? | Meaning |
|------|-------|-------------|---------|
| GET | ✅ Yes | ✅ Yes | Retrieve — no side effects |
| HEAD | ✅ Yes | ✅ Yes | Retrieve headers only |
| OPTIONS | ✅ Yes | ✅ Yes | Discover allowed methods (CORS preflight) |
| POST | ❌ No | ❌ No | Create / trigger action (submitting same form twice = two records) |
| PUT | ❌ No | ✅ Yes | Replace entire resource (submitting same PUT twice = same result) |
| PATCH | ❌ No | ❌ Depends | Partial update (may or may not be idempotent depending on semantics) |
| DELETE | ❌ No | ✅ Yes | Remove resource (DELETE /orders/123 twice = resource gone after first, 404 after second but same final state) |

**Safe:** A safe method does not modify server state. Browsers can call safe methods freely (e.g., prefetch links). Non-safe methods require user intent.

**Idempotent:** Applying the same operation N times produces the same result as applying it once. Critical for retry safety.

```
PUT /orders/123 {status: "cancelled"}
  First call: order cancelled → 200
  Second call (retry): order still cancelled → 200 (same state, idempotent)

PATCH /orders/123 {items: [{action: "append", productId: "p456"}]}
  First call: item added → 200
  Second call (retry): item added AGAIN → 200 (two items, NOT idempotent!)

PATCH /orders/123 {items: [{productId: "p456", quantity: 2}]}
  First call: item set to quantity 2 → 200
  Second call (retry): item still quantity 2 → 200 (idempotent, set semantics)
```

The semantics of PATCH depend entirely on what the patch operation means — "increment by 1" is not idempotent; "set to 5" is.

### 4. Idempotency — The Most Critical API Property

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Unreliable network** — Messages can be delayed, duplicated or lost. A client that sent a request and heard nothing cannot know whether the server did the work. *(see "## Why This Matters" above)*

**The retry dilemma** — Without idempotency you must choose between *not retrying* (risk: the action never happened) and *retrying* (risk: it happens twice). With idempotency, retry is always safe.

**Idempotency key** — A unique label the client invents for one logical action and sends with every attempt. The server uses it to spot repeats.
- *Analogy:* a ticket number on a laundry slip; if you hand it over twice, you still only get your laundry once.

**Stripe** — A well-known online-payments company whose API is a famous model of good design (see "### Stripe's API Design Principles" below).

**UUID (Universally Unique Identifier)** — A 36-character random-looking ID like `550e8400-e29b-...` generated so that two machines will, for all practical purposes, never produce the same one. Perfect as an idempotency key.

**Header (`Idempotency-Key:`)** — A labelled extra line on the request that carries the key. *(headers explained in "## Prerequisites" above)*

**Idempotency store** — Somewhere the server records keys it has already handled, together with the results.

**Redis** — A very fast in-memory database (memory is a computer's quick short-term storage) commonly used as a key-value store: you save a value under a name and look it up by the name. Chosen here for speed.

**TTL (Time To Live)** — How long a stored item lives before it is automatically deleted. A 24-hour TTL means keys expire a day later; after that the same key counts as new.

**Atomic** — Happening completely or not at all, with nobody able to see a half-finished step. An atomic "check and set" avoids two simultaneous requests both seeing "not processed" and both proceeding.

**SETNX / `SET ... NX EX`** — Redis instructions. `SET key value` stores a value; `NX` means "only if it does not yet exist"; `EX 86400` means "expire after 86,400 seconds" (=24 hours). Together: atomic "claim this key", with a timer. *Note:* the older standalone `SETNX` command is mostly replaced by `SET ... NX`; the chapter's `SET ... NX EX` form is the modern one.

**In-flight** — Currently being processed. A second request with the same key arriving now may get **409 Conflict** or be told to wait and retry.

**Serialized response** — The response converted into text/bytes so it can be stored and later replayed byte-for-byte.

**Request hash / SHA-256** — A *hash* is a fixed-length fingerprint computed from data; any change to the data gives a different fingerprint. *SHA-256* is a standard hash function. Storing the hash of the request lets the server detect that the same key arrived with a *different* body.

**422 Unprocessable Entity** — "I understood your request format, but the content is not acceptable." Used when a key is reused with a different body (a client bug).

**Timestamps (`createdAt`, `expiresAt`) and `Z`** — Dates and times as text. `2024-01-15T14:32:00Z` is year-month-day, `T`, hour:minute:second, and `Z` means UTC (the universal time zone with no daylight saving).

**Namespacing / isolation** — Prefixing a key with who it belongs to (`payment:{apiKey}:{key}`) so two different clients who happen to pick the same key do not collide. An *API key* is a secret string identifying which customer is calling.

**Collision** — Two different things accidentally sharing the same label.

**JSON, `{}` placeholders** — In `{idempotency_key}`, the braces mean "substitute the real value".

</details>

**Why idempotency is required:** Networks are unreliable (Chapter 3). A client cannot know if a request was received and processed when the response is lost. Without idempotency, the client must choose between: not retrying (risk of lost operation) or retrying (risk of duplicate operation). With idempotency, retrying is always safe.

**Idempotency keys (Stripe's model):**
```
Client generates a unique key for each logical operation:
  POST /payments
  Headers: Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
  Body: {amount: 99.99, currency: "USD", customerId: "c789"}

Server behavior:
  1. Receive request with Idempotency-Key
  2. Check idempotency store (Redis, DB): has this key been processed?
     NO: Process payment, store {key: result, timestamp} in idempotency store
         Return: 201 Created, {paymentId: "p123", status: "succeeded"}
     YES (already processed): Return the SAME response from the store
         Return: 201 Created, {paymentId: "p123", status: "succeeded"}
         (Exactly the same response, no second charge)
     IN-FLIGHT (being processed now): Return 409 Conflict or wait/retry

Implementation:
  key TTL: 24 hours (after which a new payment with same key is valid)
  Storage: Redis SETNX (set-if-not-exists, atomic)
  
Redis implementation:
  SET payment:{idempotency_key} {serialized_response} NX EX 86400
  NX: only set if not exists (atomic check-and-set)
  EX: 24-hour TTL
```

**What to store in the idempotency record:**
```json
{
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000",
  "requestHash": "sha256-of-request-body",
  "responseStatus": 201,
  "responseBody": {"paymentId": "p123", "status": "succeeded"},
  "createdAt": "2024-01-15T14:32:00Z",
  "expiresAt": "2024-01-16T14:32:00Z"
}
```

**Validating request consistency:** If the client sends the same idempotency key with a *different* request body (different amount), it's a client bug. Return 422 Unprocessable Entity with a clear error.

**CRITICAL: Idempotency key isolation by client.** Different clients must not share idempotency keys — key must be namespaced by `clientId` or `apiKey`:
```
Redis key: payment:{apiKey}:{idempotency_key}
Not:       payment:{idempotency_key}  (collision between different clients)
```

### 5. Request and Response Design

#### Request Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Request body** — The data carried inside a request (as opposed to in the address). Used with POST/PUT/PATCH when the input is complex, like a whole order.

**Content-Type: application/json** — A header declaring "the body I am sending is JSON".

**JSON structure** — `{}` holds named fields; `[]` holds a list; `"text"` is a string; numbers are plain. Nested means one inside another (an order contains a list of items, each with fields; `shippingAddress` is an object inside the order).

**Fields used** — `customerId` (who), `items` (order lines with `productId`, `quantity`, `unitPrice` = price per unit), `shippingAddress` (street, city, state, zip code, country), `paymentMethodId` (which saved card).

**Query parameters for filter/sort/paginate** — `?status=pending&sortBy=createdAt&order=desc&page=2&limit=25` means: only pending, newest first (`desc` = descending), page 2, 25 per page. *(query strings explained in "### 2. Resource Design — The Foundation" above)*

**Boolean vs enum** — A *boolean* is true/false (`includeItems=true`). An *enum* (enumeration) is a fixed list of allowed values. The chapter prefers `expand=items` because booleans multiply (includeItems, includePayments...) while one `expand` list can name many things.

**Expand** — A request to include the details of a related object instead of just its ID.

**Required vs optional fields** — Required must be present or the request is rejected; optional may be left out. Documenting this precisely is key.

**OpenAPI specification** — A standard, machine-readable file describing an API (its addresses, inputs, outputs). *(more in "### OpenAPI Specification — The Industry Standard" below)*

**JSON Schema** — A standard way to describe the allowed shape of a JSON document.

**YAML** — A human-friendly data format using indentation instead of braces. Lines starting with `#` are comments, ignored by programs.

**The code keywords** — `components`/`schemas` = reusable definitions; `type: object` = a record of fields; `type: string` / `array` = text / a list; `required:` = list of must-have fields; `properties:` = the fields and their descriptions; `minItems: 1` = at least one item; `example:` = a sample value; `$ref: '#/components/schemas/OrderItem'` = "reuse the definition named OrderItem found elsewhere in this file".

**Promotional coupon code** — A discount code the customer may type in; optional.

</details>

**Use the request body for complex input (POST/PUT/PATCH):**
```json
POST /orders
Content-Type: application/json

{
  "customerId": "c789",
  "items": [
    {"productId": "p123", "quantity": 2, "unitPrice": 29.99},
    {"productId": "p456", "quantity": 1, "unitPrice": 49.99}
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94105",
    "country": "US"
  },
  "paymentMethodId": "pm789"
}
```

**Use query parameters for filtering, sorting, pagination:**
```
GET /orders?status=pending&customerId=c789&sortBy=createdAt&order=desc&page=2&limit=25
```

**Avoid boolean query parameters — use enums:**
```
BAD:  GET /orders?includeItems=true
GOOD: GET /orders?expand=items
      (expandable: GET /orders?expand=items,payments,customer)
```

**Required vs Optional fields:** Document clearly. Use JSON Schema or OpenAPI specification:
```yaml
# OpenAPI 3.0
components:
  schemas:
    CreateOrderRequest:
      type: object
      required:
        - customerId
        - items
        - paymentMethodId
      properties:
        customerId:
          type: string
          description: "ID of the customer placing the order"
          example: "c789"
        items:
          type: array
          minItems: 1
          items:
            $ref: '#/components/schemas/OrderItem'
        couponCode:
          type: string
          description: "Optional promotional coupon code"
```

#### Response Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Response design** — Deciding what shape the server's answer takes, so all answers feel consistent.

**Envelope** — A wrapper around the real data that adds extra information. For a list, `data` holds the items and `pagination` and `links` hold information about the list.
- *Analogy:* a letter inside an envelope with a postmark and return address.

**Pagination block** — Metadata about the page: `page` (current page), `limit` (items per page), `total` (all items), `totalPages`, `hasNext` / `hasPrev` (true/false: does a next/previous page exist), `nextCursor` (marker for where to continue). *(pagination first explained in "## Learning Objectives" above)*

**Cursor / base64** — A *cursor* is an opaque bookmark. *Base64* is a way to turn any data into a safe string of letters and digits (`eyJpZCI6...`) so it can sit inside a URL. It is encoding, not encryption: anyone can decode it, so clients should treat it as a black box.

**Links (`self`, `next`, `prev`, `first`, `last`)** — Ready-made addresses to navigate the list, so clients need not build URLs themselves (a small slice of HATEOAS).

**Single resource response** — Returning one item needs no envelope; just the item's fields.

**`[...]`, `...`, `←`** — In the example, `...` means "more content omitted" and `←` points to an explanatory comment, not part of the data.

**Timestamp, ISO 8601, UTC** — *ISO 8601* is the international standard format for dates and times (`2024-01-15T14:30:00.000Z`). Using UTC with milliseconds (thousandths of a second) avoids time-zone confusion.

**`createdAt` / `updatedAt`** — When the record was made and last changed.

**Version field / optimistic locking** — A number that increases with every change. When updating, the client says "I am changing version 3"; if the server's copy is already version 4, someone else changed it first and the update is refused. This prevents two people silently overwriting each other, without locking the record while a person thinks. "Optimistic" because it assumes conflicts are rare and only checks at the end.

</details>

**Consistent envelope (for collections):**
```json
GET /orders?status=pending&page=2&limit=25

{
  "data": [
    {"orderId": "o123", "status": "pending", "total": 79.98, "createdAt": "2024-01-15T14:30:00Z"},
    {"orderId": "o124", "status": "pending", "total": 149.99, "createdAt": "2024-01-15T14:31:00Z"}
  ],
  "pagination": {
    "page": 2,
    "limit": 25,
    "total": 147,
    "totalPages": 6,
    "hasNext": true,
    "hasPrev": true,
    "nextCursor": "eyJpZCI6Im8xMjQiLCJjcmVhdGVkQXQiOiIyMDI0LTAxLTE1VDE0OjMxOjAwWiJ9"
  },
  "links": {
    "self": "/orders?status=pending&page=2&limit=25",
    "next": "/orders?status=pending&cursor=eyJpZCI6Im8xMjQi...&limit=25",
    "prev": "/orders?status=pending&page=1&limit=25",
    "first": "/orders?status=pending&page=1&limit=25",
    "last": "/orders?status=pending&page=6&limit=25"
  }
}
```

**Single resource response (no envelope needed):**
```json
GET /orders/o123

{
  "orderId": "o123",
  "status": "pending",
  "customerId": "c789",
  "items": [...],
  "total": 79.98,
  "createdAt": "2024-01-15T14:30:00Z",
  "updatedAt": "2024-01-15T14:30:00Z"
}
```

**Include timestamps and version:**
```json
{
  "orderId": "o123",
  "createdAt": "2024-01-15T14:30:00.000Z",  ← ISO 8601 UTC with milliseconds
  "updatedAt": "2024-01-15T14:32:01.234Z",
  "version": 3                               ← optimistic locking version
}
```

### 6. Error Responses — The Contract for Failure

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Error response** — What the server sends back when something goes wrong. It is part of the contract just as much as a success response, because programs (not only people) need to react to failures.

**Programmatically** — By a program, automatically, without a human reading the message.

**RFC (Request for Comments)** — A numbered public document that defines an internet standard. *RFC 7807* ("Problem Details for HTTP APIs") defines a standard shape for error replies, so every API need not invent its own. *Note:* RFC 7807 has since been replaced by **RFC 9457**, which keeps the same fields; the chapter's advice still holds.

**Content-Type: application/problem+json** — A header saying "this body is JSON in the Problem Details format".

**The Problem Details fields** — `type` (a web address naming the kind of error, a stable label), `title` (short summary), `status` (the HTTP status code repeated), `detail` (an explanation for this occurrence), `instance` (which request/address it concerned). The extra `traceId` and `errors` are additions.

**422 Unprocessable Entity** — "The request is well-formed but its content breaks the rules (for example a quantity of 0)."

**Trace ID** — A unique label attached to one request as it passes through many services; with it an engineer can find every log line for that exact request. A *log* is a written record of what a program did.

**`errors` array and field notation** — A list of individual problems. `items[0].quantity` means "in the `items` list, the first element (counting starts at 0), its `quantity` field". `shippingAddress.zip` means "the `zip` field inside `shippingAddress`".

**Rejected value** — The bad value the client sent, echoed back so they can see the mistake.

**Machine-readable error code** — A fixed, uppercase label like `QUANTITY_OUT_OF_RANGE`, so code can branch on it. It must stay stable once published, since clients rely on it.

**Human-readable message** — A sentence for people (support staff, developers).

**Field-level error** — Pointing to exactly which field is wrong, not only "validation failed". *Validation* is checking input against the rules.

**Stack trace** — A technical printout of the chain of function calls inside a program at the moment it crashed. It reveals internal code details, so exposing it is a *security risk*: attackers learn how your system is built.

**Abusing 200 for errors** — Returning `200 OK` with `{success: false}` fools tools and clients that trust the status code. Use the correct 4xx/5xx. *(status codes in "### HTTP Status Code Decision Tree" above)*

**Masking client errors** — Using 500 for everything hides whether the client or the server was at fault, which breaks monitoring and retry logic. *Client errors* are 4xx; *server errors* are 5xx.

</details>

Error responses are as important as success responses. Clients must be able to handle errors programmatically.

**Error response schema (RFC 7807 — Problem Details for HTTP APIs):**
```json
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "The request body contains invalid fields.",
  "instance": "/orders",
  "traceId": "abc123def456",
  "errors": [
    {
      "field": "items[0].quantity",
      "code": "QUANTITY_OUT_OF_RANGE",
      "message": "Quantity must be between 1 and 999",
      "rejectedValue": 0
    },
    {
      "field": "shippingAddress.zip",
      "code": "INVALID_ZIP_FORMAT",
      "message": "ZIP code must be 5 digits",
      "rejectedValue": "9410"
    }
  ]
}
```

**Error design principles:**
1. **Machine-readable error codes** (`QUANTITY_OUT_OF_RANGE`) — clients can handle specific errors programmatically
2. **Human-readable messages** — support engineers can understand without code
3. **Field-level errors** — indicate exactly which field is invalid (not just "validation failed")
4. **traceId** — every error response includes the trace ID so engineers can find the log context
5. **Stable error codes** — once published, `QUANTITY_OUT_OF_RANGE` is a permanent contract
6. **No stack traces in responses** — security risk (reveals implementation details)

**Common status code mistakes:**
```
BAD:
  200 OK {success: false, error: "Not found"}  ← abusing 200 for errors
  200 OK {error: "Unauthorized"}               ← should be 401
  500 Internal Server Error (for all errors)   ← masks client errors (4xx)

GOOD:
  404 Not Found {type: ".../resource-not-found", ...}
  401 Unauthorized {type: ".../authentication-required", ...}
  400 Bad Request {type: ".../invalid-request", ...}
```

### 7. Pagination — Offset vs Cursor

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Pagination** — Splitting a long list into pages so you never fetch everything at once. *(first explained in "## Learning Objectives" above)* Two main techniques follow.

**Database / table / row** — A *database* stores data durably. A *table* is like a spreadsheet; each *row* is one record (one order), each *column* a field.

**SQL (Structured Query Language)** — The language used to ask relational databases questions. The words in the example:
- `SELECT * FROM orders` — "get all columns (`*`) from the `orders` table".
- `ORDER BY created_at DESC` — sort by creation time, `DESC` = descending (newest first).
- `LIMIT 25` — return at most 25 rows.
- `OFFSET 100` — skip the first 100 rows before returning.
- `WHERE ...` — keep only rows that match a condition.
- `COUNT(*)` — count rows.

**Offset pagination** — "Skip N rows, give me the next 25". Page 5 with 25 per page = skip 100. It is simple and allows jumping to any page.

**Scan and discard** — To skip 1,000,000 rows the database must still walk past them. The deeper the page, the slower the query.

**Skipped or duplicated items** — If new rows are inserted while someone is paging, everything shifts, so a row can appear twice or be missed, since "page 3" is defined by position, not by content.

**Count query** — Calculating `total` requires counting all matching rows, which is expensive on huge tables.

**Cursor (keyset) pagination** — Instead of "skip N", say "give me the 25 rows after *this* one". The cursor encodes the last row's sort values (`createdAt`, `id`). The tuple comparison `(created_at, id) < (...)` means "rows that sort before this pair". Including `id` breaks ties between rows created at the same instant.

**Index** — A sorted lookup structure the database keeps (like a book's index) so it can jump straight to a place instead of scanning. Cursor pagination uses an index to start exactly after the cursor.

**O(log N)** — "Big-O" notation describing how work grows with the number of items N. *Logarithmic* growth is very slow: with 1,000,000 rows, finding a spot takes only about 20 steps, versus 1,000,000 for a full scan.

**Stable** — Results do not shuffle when data is added or removed.

**Infinite scroll** — A UI where more items load as you scroll (social feeds); it never needs "jump to page 5", so cursors fit perfectly.

**Opaque cursor** — The client treats it as meaningless text; only the server knows the format, so it is free to change it. `base64(JSON({createdAt, id}))` means "write the data as JSON, then encode with base64".

**Filtering and sorting syntax** — *Multi-value:* `status=pending,fulfilled` (comma-separated) or `status[]=pending&status[]=fulfilled` (array notation). *Range:* `createdAfter=...&createdBefore=...`, or operators such as `total[gte]=100&total[lte]=500` (`gte` = greater than or equal; `lte` = less than or equal). *Sorting:* `sortBy=createdAt:desc,total:asc` sorts by newest first, then by lowest total (`asc` = ascending). *Full-text search:* matching words inside text, with `q` for the query.

</details>

**Offset pagination:**
```
GET /orders?page=5&limit=25

SQL: SELECT * FROM orders ORDER BY created_at DESC LIMIT 25 OFFSET 100

Problems:
  - OFFSET 1000000 scans and discards 1,000,000 rows → slow at scale
  - If items are inserted/deleted between pages, items are skipped or duplicated
    (Page 3 may have different items by the time you request it vs when page 2 was fetched)
  - "Total count" query (COUNT(*)) is expensive on large tables

Use when: Small datasets, user-facing UIs that need "jump to page N" functionality.
```

**Cursor pagination (keyset pagination):**
```
GET /orders?limit=25&cursor=eyJpZCI6Im8xMjQiLCJjcmVhdGVkQXQiOiIyMDI0LTAxLTE1VDE0OjMxOjAwWiJ9

Cursor is base64-encoded position marker: {id: "o124", createdAt: "2024-01-15T14:31:00Z"}

SQL: SELECT * FROM orders 
     WHERE (created_at, id) < ('2024-01-15T14:31:00Z', 'o124')
     ORDER BY created_at DESC, id DESC
     LIMIT 25

Benefits:
  - O(log N) via index — no offset scan
  - Stable: insertions/deletions don't affect pagination
  - Consistent: cursor encodes position, not page number

Problems:
  - Cannot jump to arbitrary page ("show me page 5")
  - Cursor becomes invalid if sort order changes
  - Slightly more complex client implementation

Use when: Large datasets, infinite scroll, APIs, feed-style pagination.

Cursor encoding: base64(JSON({createdAt, id})) → opaque to clients, server controls format
```

**Filtering and Sorting:**
```
Simple filters:
  GET /orders?status=pending&customerId=c789

Multi-value filters:
  GET /orders?status=pending,fulfilled  (comma-separated)
  GET /orders?status[]=pending&status[]=fulfilled  (array notation)

Range filters:
  GET /orders?createdAfter=2024-01-01T00:00:00Z&createdBefore=2024-01-31T23:59:59Z
  GET /orders?total[gte]=100&total[lte]=500  (comparison operators)

Sorting:
  GET /orders?sortBy=createdAt:desc,total:asc
  (multi-field sort with direction per field)

Full-text search (separate endpoint or parameter):
  GET /orders/search?q=laptop&status=pending
```

### 8. Versioning — Never Break Clients

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Versioning** — Publishing a labelled edition (v1, v2) of your API so large changes arrive without breaking those on the old one. *(introduced in "## Learning Objectives" above)*

**Breaking change** — A change that makes existing clients fail. Examples from the list: removing or renaming a field (`totalCost` to `totalAmount`), changing a field's type (text `"5"` to number `5`), changing a field's meaning, removing an endpoint, adding a *required* request field, changing URL structure, changing status codes. *(first explained in "## Importance" above)*

**Non-breaking (backward-compatible) change** — Adding a new optional response field (clients ignore what they do not know), a new endpoint, a new optional parameter, or making a required field optional.

**Enum (enumeration)** — A field that may only take values from a fixed list (`pending`, `fulfilled`, `cancelled`). Adding a new value can break clients that handle each value with an explicit `switch`/if-chain and have no fallback, which is why the chapter says "careful".

**URL versioning** — Put the version in the address: `/v1/orders`, `/v2/orders`. Simple and visible. Easy to *route* (direct traffic to the right code) at a *gateway* (the front door through which all API traffic passes). Downside: the address of a resource is supposed to stay the same, and you must maintain several code versions.

**Header versioning** — Keep the address, send the version in a header: `Accept: application/vnd.example.v2+json` (a custom media type; `vnd` = vendor-specific) or `API-Version: 2`. Cleaner URLs but harder to test and see.

**Query-parameter versioning** — `?version=2`. Easy in a browser, but mixes versioning with filtering.

**Sunset / deprecation** — To *deprecate* is to announce that something will be removed eventually. The *sunset* date is when it is switched off. Typically support the old version 12-18 months, give a **migration guide** (step-by-step instructions for moving to the new version), and measure who still uses it.

**Deprecation / Sunset / Link headers** — Headers added to old-version responses: `Deprecation` and `Sunset` give dates; `Link: <...>; rel="successor-version"` points to the replacement. (`Sunset` is standardised in RFC 8594.) *Note:* the dates in the chapter are written in the older HTTP-date format; the newer standard for `Deprecation` uses a different form, but the idea is identical.

**Metrics / usage counters** — Numbers a system records over time (for example, requests per version) so you know when it is safe to retire v1.

**Feature flag** — A switch in the code that turns a new behaviour on for some users, letting you try changes before making them part of the public contract.

**GMT** — Greenwich Mean Time, effectively UTC (the world's reference time zone).

</details>

**When a breaking change is inevitable:**
```
Breaking changes (require new version):
  - Removing a field from the response
  - Renaming a field (totalCost → totalAmount)
  - Changing a field's type (string → integer)
  - Changing the meaning of a field
  - Removing an endpoint
  - Adding a required field to a request
  - Changing URL structure
  - Changing status codes for existing situations

Non-breaking changes (no new version needed):
  - Adding a new optional field to the response (clients ignore unknown fields)
  - Adding a new endpoint
  - Adding optional query parameters
  - Adding new enum values (careful — clients that switch on enum may break)
  - Making a required field optional
```

**Versioning strategies:**

**URL versioning (most common, most visible):**
```
https://api.example.com/v1/orders
https://api.example.com/v2/orders

Pros:  Simple, explicit, easy to route at gateway
Cons:  URL is not supposed to change (REST violation)
       Requires maintaining multiple code versions
```

**Header versioning:**
```
GET /orders
Accept: application/vnd.example.v2+json
(or: API-Version: 2)

Pros:  Cleaner URLs, more REST-compliant
Cons:  Harder to test (need to set headers everywhere), less visible in browsers/logs
```

**Query parameter versioning:**
```
GET /orders?version=2

Pros:  Easy to test in browser
Cons:  Query parameter is for filtering, not versioning semantics — mixed concerns
```

**When to version:**
```
V1: Original API (ship)
    → Add non-breaking features freely (no new version needed)
    → Accumulate breaking change backlog
    
V2: Ship when breaking changes are required
    → Support V1 for 12-18 months (sunset notice)
    → Provide migration guide V1 → V2
    → Track V1 usage via metrics (deprecation-header, usage counters)
    → Deprecation header in V1 responses:
       Deprecation: Sat, 31 Dec 2024 23:59:59 GMT
       Sunset: Sat, 31 Dec 2024 23:59:59 GMT
       Link: <https://api.example.com/v2/orders>; rel="successor-version"
```

**Practical versioning advice:** Version as late as possible and as rarely as possible. Add version only when a breaking change is truly unavoidable. Use internal feature flags to test new behavior before committing it to the API contract.

### 9. REST vs GraphQL vs gRPC

These are not competing technologies — they solve different problems.

#### REST

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**REST** — A design style for HTTP APIs built around resources and standard verbs. *(explained fully in "### 1. REST — The Real Constraints" above)*

**Public API / unknown clients** — An API offered to the outside world, where you cannot know or control who uses it. REST's familiarity makes it the safest choice.

**CRUD with standard access patterns** — Straightforward create/read/update/delete on well-defined resources, which REST models naturally.

**HTTP caching** — Browsers, CDNs and proxies can store REST `GET` responses and reuse them, saving time and server load. *(cache explained in "### 1. REST — The Real Constraints" above)*

**Over-fetching** — Receiving more than you need. `GET /users/123` might return 50 fields when you want 3, wasting bandwidth (the amount of data moved). *Analogy:* ordering a coffee and receiving a full breakfast buffet.

**Under-fetching** — One request is not enough, so you need several. Needing a user, their orders and payments takes 3 *round trips* (a request plus its reply, each costing network delay).

**Real-time support** — Getting updates pushed to you the moment they happen. Plain request/response APIs only answer when asked, so REST has no built-in push.

</details>

**Best for:**
- Public APIs consumed by unknown clients
- Simple CRUD resources with standard access patterns
- Clients that need HTTP caching (REST responses are cacheable; GraphQL is not)
- Widely understood by all HTTP clients

**Limitations:**
- Over-fetching: GET /users/123 returns 50 fields, client needs 3
- Under-fetching: Need user + orders + payments → 3 separate requests
- No native real-time support

#### GraphQL

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**GraphQL** — An API style where the client sends a *query* describing exactly which fields it wants, and the response mirrors that shape. It was created at Facebook for apps with varied screens. A GraphQL service typically exposes one address (e.g. `/graphql`) and all queries go to it by `POST`.

**Query** — A request to read data. In the example: `query GetOrderSummary($userId: ID!) {...}` names the query and declares a *variable* `$userId` of type `ID`; the `!` means "required, cannot be empty". Inside braces you list the fields wanted: `user(id: $userId) { name email orders(last: 5, status: PENDING) {...} }` means "the user's name, email and their last 5 pending orders, each with these fields, and their items".

**Variable / argument** — Values passed in (`id: $userId`, `last: 5`). The `#` lines are comments.

**Frontend / backend** — The *frontend* is the part users see (screens); the *backend* is the server side. GraphQL lets the frontend team ask for new shapes without waiting for backend changes.

**Round trips** — Each request/response across the network. One GraphQL query can replace several REST calls.

**GraphQL schema** — A GraphQL server publishes a typed description of every kind of data and field it offers; clients can only ask for what the schema contains.

**Introspection** — Asking a GraphQL server to describe its own schema, so tools can auto-document it. That makes the API *self-documenting*.

**Why caching is hard** — Since every query is a `POST` to one address, normal HTTP caches (which key on the address and mostly cache GET) cannot easily help. *Note:* some systems use `GET` and *persisted queries* (pre-registered queries sent by ID) to restore caching, so "hard" is not "impossible".

**Query cost analysis** — A single query can ask for a huge nested amount of data, so servers estimate each query's cost and reject the expensive ones. This is how rate limiting is done fairly with GraphQL.

**Partial success** — GraphQL can return `200 OK` yet include an `errors` array listing parts that failed, alongside the parts that worked. This differs from the REST habit of one status per request.

**N+1 problem** — Running 1 query to get a list, then N more (one per item) to fetch a related thing for each. For 25 orders, that is 1 + 25 = 26 database queries. *Analogy:* going to the shop once per ingredient instead of making one shopping list.

**DataLoader** — A helper library that collects all the individual lookups in one request and runs them as one batched query, `SELECT * FROM users WHERE id IN (u1, ..., u25)`. (`IN (...)` means "ID is any of these".) It also caches duplicates within the request. 26 queries become 2.

**DB (database) queries** — Questions sent to a database. Each takes time, so fewer is better.

**Table notation** — `✅` = a strength, `❌` = a weakness, `⚠️` = a caveat.

</details>

**Best for:**
- Complex frontends with varied data needs (different pages need different subsets of data)
- Reducing round trips (fetch user + orders + payments in one query)
- Teams where the frontend moves faster than the backend schema

**How it works:**
```graphql
# Client specifies exactly what it needs:
query GetOrderSummary($userId: ID!) {
  user(id: $userId) {
    name
    email
    orders(last: 5, status: PENDING) {
      orderId
      total
      createdAt
      items {
        productName
        quantity
      }
    }
  }
}

# Response contains exactly what was requested — no extra fields, no missing fields
# One HTTP request, structured exactly for this UI component
```

**GraphQL trade-offs:**

| Aspect | GraphQL |
|--------|---------|
| Over-fetching | ✅ Eliminated (client specifies fields) |
| Under-fetching | ✅ Eliminated (join across types in one query) |
| Caching | ❌ Hard (HTTP caching breaks — all queries are POST /graphql) |
| Rate limiting | ❌ Hard (a single query can be arbitrarily complex — query cost analysis needed) |
| API discovery | ✅ Schema is self-documenting (introspection) |
| Error handling | ⚠️ Complex (partial success: 200 OK with `errors` array) |
| N+1 problem | ⚠️ Requires DataLoader (batch + cache DB calls per request) |

**GraphQL N+1 problem:**
```graphql
query {
  orders {        # 1 query: SELECT * FROM orders LIMIT 25
    customer {    # 25 queries: SELECT * FROM users WHERE id=? (one per order!)
      name
    }
  }
}
# Total: 26 DB queries for 25 orders → N+1
# Fix: DataLoader batches: SELECT * FROM users WHERE id IN (u1, u2, ..., u25) → 1 query
```

#### gRPC

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**gRPC** — A high-performance way for programs to call each other, created by Google. The client calls a function that actually runs on another machine, as if it were a local function. (This idea is called an RPC, *Remote Procedure Call*.) The "g" is commonly read as standing for Google, or just "gRPC Remote Procedure Call".

**Service-to-service / internal communication** — Programs inside a company's backend talking to each other, with no web browsers involved. Speed and strictness matter more than readability.

**Throughput and latency** — *Throughput* is how much work is done per second. *Latency* is how long one request takes. gRPC improves both.

**Streaming** — Sending a flow of many messages over one connection instead of one-request-one-reply. *Server streaming* means the server sends many replies for one request; *bidirectional* streaming means both sides send continuously.

**Strongly typed / compile time** — *Typed* means each piece of data has a declared kind (text, number). *Compile time* is when code is converted into a runnable program, before it ever runs. A mismatch is caught then ("break builds, not runtime") rather than crashing live.

**Protocol Buffers (protobuf) and `.proto` files** — A format to describe data and services in a file (here `orders.proto`), and a compact *binary* encoding (raw bytes, not readable text) for sending that data. Binary is roughly 5x smaller than the equivalent JSON.

**The `.proto` keywords**
- `syntax = "proto3"` — which edition of the language is used.
- `service OrderService { ... }` — a group of callable operations.
- `rpc GetOrder (GetOrderRequest) returns (Order);` — an operation named GetOrder that takes a request message and returns an Order message.
- `returns (stream Order)` — the server sends a *stream* of Orders.
- `message Order { ... }` — a record type.
- `string order_id = 1;` — a text field named `order_id`; the number `1` is its permanent *field number* used in the binary encoding (never reuse or change it).
- `repeated OrderItem items = 3;` — a list of items.
- `double total = 4;` — a decimal number. (`double` is a number with fractional digits; for money, many teams prefer integer cents, to avoid rounding errors.)
- `google.protobuf.Timestamp` — a built-in date/time type.
- `enum OrderStatus { ... = 0; ... }` — a fixed list of names, each with a number; `..._UNSPECIFIED = 0` is the safe default meaning "not set".
- `//` — a comment.

**HTTP/2** — The newer HTTP version gRPC runs on. *(explained fully in "## Prerequisites" above)*

**Browser support / gRPC-Web proxy** — Browsers cannot use all the low-level HTTP/2 features gRPC needs, so a translator (a *proxy*) converts gRPC-Web calls from the browser into real gRPC for the servers.

**grpcurl / reflection** — Because the data is binary, you cannot read it with a plain tool. `grpcurl` is a command-line tool like `curl` for gRPC; *reflection* lets a server describe its own services so such tools work.

**Code generation** — A tool reads the `.proto` file and automatically writes client and server code in many programming languages, so everybody uses the same typed contract.

**WebSocket / SSE (Server-Sent Events)** — Technologies for pushing live data to a browser. *WebSocket* keeps a two-way connection open; *SSE* keeps a one-way stream from server to browser open.

**API gateway translation** — A gateway at the edge accepts REST or GraphQL from the outside and converts it to gRPC for the services inside, so each audience gets the best fit.

**"~10× faster"** — A rough figure that varies by workload; treat it as "often noticeably faster", not a guarantee.

</details>

**Best for:**
- Internal service-to-service communication (microservices backend)
- High-throughput, low-latency communication
- Streaming (bidirectional real-time data)
- Strongly typed contracts enforced at compile time

**How it works:**
```protobuf
// orders.proto
syntax = "proto3";

service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
  rpc ListOrders (ListOrdersRequest) returns (stream Order);  // server streaming
  rpc CreateOrder (CreateOrderRequest) returns (CreateOrderResponse);
}

message Order {
  string order_id = 1;
  string customer_id = 2;
  repeated OrderItem items = 3;
  double total = 4;
  google.protobuf.Timestamp created_at = 5;
  OrderStatus status = 6;
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_FULFILLED = 2;
  ORDER_STATUS_CANCELLED = 3;
}
```

**gRPC trade-offs:**

| Aspect | gRPC |
|--------|------|
| Protocol | HTTP/2 + Protocol Buffers (binary, ~5× smaller than JSON) |
| Performance | ✅ ~10× faster than REST/JSON for same operation |
| Type safety | ✅ Schema enforced at compile time (break builds, not runtime) |
| Browser support | ❌ Requires gRPC-Web proxy (browsers can't speak raw HTTP/2) |
| Human-readability | ❌ Binary protocol (need grpcurl or reflection for debugging) |
| Streaming | ✅ Native bidirectional streaming |
| Code generation | ✅ Generated clients in 12+ languages from .proto |

**When to use each:**
```
External API (web/mobile clients):  REST or GraphQL
  - REST: simple resources, standard CRUD
  - GraphQL: complex frontend data needs, mobile app with varied screens

Internal service-to-service:  gRPC
  - High throughput
  - Strongly typed internal contracts
  - Streaming use cases

Real-time push to browser:  WebSocket or SSE (Server-Sent Events)
  - gRPC-Web for browser → gRPC gateway

Mixed architecture:
  Edge: API Gateway translates REST/GraphQL → gRPC internally
  (Client speaks REST; services speak gRPC; gateway translates)
```

### 10. API Contract Testing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Test (automated test)** — A small program that checks that another program behaves as promised, and reports pass or fail. Teams run thousands automatically.

**Provider and consumer** — The *provider* is the service that offers the API; the *consumer* is the one that calls it.

**Contract testing** — Checking that provider and consumer agree about the shape of requests and responses.

**Consumer-driven contract (CDC) testing** — The consumer writes down exactly what it relies on (the "contract"), and the provider's tests replay it. If a provider change would break any consumer, the provider's build fails before release.

**Pact** — A popular open-source framework for CDC testing. A *pact* is the recorded agreement file.

**The consumer test snippet (JavaScript)** — `const interaction = {...}` creates a named value holding a description of one request and the expected response. `request: { method: 'GET', path: '/orders/o123' }` = "I will ask GET /orders/o123". `status: 200` = "I expect success". `like('o123')` = "any text is fine, just the same kind (string)". `term({ matcher: 'pending|fulfilled|cancelled', ...})` = "must match this pattern (one of those three words)"; `generate` gives the sample value. `//` starts a comment.

**The provider test snippet (Java)** — `@PactVerification(...)` and `@Test` are *annotations* (labels that tell the test framework what a method is for). `public void verifyOrderGetPact()` is a method (a named block of code) that returns nothing (`void`). The Pact runner sends the recorded requests to the real API and checks the answers.

**Integration test** — Runs both services together, end to end ("does A talking to B work?"). Slow and needs both running.

**Contract test vs integration test** — A contract test runs each side separately against the recorded expectations, so it is fast and can run any time.

**CI (Continuous Integration)** — A server that automatically builds and tests every code change. *(used throughout the rest of the chapter)*

**Deployment** — Releasing a new version to run on real servers. Contract tests catch breakage *before* deployment.

</details>

The API contract is only as good as the tests that enforce it. **Consumer-driven contract testing (CDC)** verifies that:
1. The provider (the API) honors the contracts that its consumers expect.
2. The consumer (the client) uses the API as documented.

**Pact (the CDC testing framework):**
```
Consumer (frontend):
  Defines a "pact" — the API calls it makes and what responses it expects:
  
  // Consumer test (JavaScript):
  const interaction = {
    request: { method: 'GET', path: '/orders/o123' },
    response: {
      status: 200,
      body: {
        orderId: like('o123'),       // matches any string
        status: term({ matcher: 'pending|fulfilled|cancelled', generate: 'pending' }),
        total: like(79.98)           // matches any number
      }
    }
  };
  
Provider (backend):
  Runs the pact against the real API:
  // Provider test (Java):
  @PactVerification(value = "order-consumer", pactLocation = "pacts/")
  @Test
  public void verifyOrderGetPact() {
    // Pact runner sends the consumer's request to the real API
    // and verifies the response matches the pact
  }
```

**Contract testing vs Integration testing:**
- Integration testing: "Does A talking to B work end-to-end?" (both must be running)
- Contract testing: "Does A's expectation match what B provides?" (can run independently)
- Contract testing catches breaking changes before deployment — the provider build fails if it would break a consumer.

---

## Step-by-Step Execution

### Designing a New API Endpoint — The Checklist

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Checklist** — A step-by-step list ensuring nothing is forgotten when designing an endpoint.

**Requirement** — A plain statement of what users need: "see past orders with filtering and pagination".

**Resource and ownership** — Decide which noun is involved (orders) and whose they are. `/users/{userId}/orders` makes ownership explicit; the alternative `/orders?userId=...` treats it as a filter. *(sub-resources explained in "### 2. Resource Design — The Foundation" above)*

**Verb and status codes** — Choose the verb (here `GET`) and the replies: 200 OK on success, 404 if the user does not exist, **403 Forbidden** if the caller is neither that user nor an *admin* (a privileged user with extra permissions). *(status codes explained in "### HTTP Status Code Decision Tree" above)*

**Query parameters design** — `status`, a date range (`createdAfter`/`createdBefore`), sorting (`sortBy=createdAt:desc` as default), and pagination (`limit` and a cursor). `<opaque-cursor>` is a placeholder for the meaningless bookmark. *(explained in "### 7. Pagination — Offset vs Cursor" above)*

**Response design** — `data` holds summary fields only (`orderId`, `status`, `total`, `itemCount`, `createdAt`). Sending every item of every order makes a *large payload* (the data being transferred). `?expand=items` lets clients ask for more.

**Error design** — 400 for an invalid status value or date format; 404 for unknown user; 403 for no permission. *(400 explained in "### HTTP Status Code Decision Tree" above)*

**Idempotency for GET** — `GET` never changes anything, so repeating it is naturally harmless; no key is needed. *(idempotency explained in "## Prerequisites" above)*

**Document with OpenAPI** — Write the endpoint in the machine-readable contract file (e.g. `orders.yaml`: its paths, schemas, parameters, responses and examples). *(explained in "### OpenAPI Specification — The Industry Standard" below)*

**Contract tests / CI pipeline** — Add the consumer's expectations (Pact) and the provider verification to the automated build and test sequence (*pipeline*), so a breaking change cannot merge. *(explained in "### 10. API Contract Testing" above)*

</details>

```
Requirement: "Users should be able to see their past orders with filtering and pagination."

Step 1: Identify the resource:
  Resource: orders (collection)
  Ownership: /users/{userId}/orders or /orders?userId={userId}
  Decision: /users/{userId}/orders (user is the primary context; ownership is explicit)

Step 2: Choose verb and status codes:
  GET /users/{userId}/orders → 200 OK
  If user doesn't exist: 404 Not Found
  If requester isn't the user (or admin): 403 Forbidden

Step 3: Design query parameters:
  status:       ?status=pending,fulfilled
  date range:   ?createdAfter=2024-01-01T00:00:00Z&createdBefore=2024-01-31T23:59:59Z
  sort:         ?sortBy=createdAt:desc (default)
  pagination:   ?limit=25&cursor=<opaque-cursor>

Step 4: Design response:
  {
    "data": [{orderId, status, total, itemCount, createdAt}],  ← summary fields only
    "pagination": {limit, hasNext, nextCursor},
    "links": {self, next}
  }
  Note: don't include full order items (N items × M orders = large payload)
  Use ?expand=items if needed.

Step 5: Design errors:
  400: invalid status value (not in enum)
  400: invalid date format
  404: user not found
  403: not authorized to view this user's orders

Step 6: Define idempotency:
  GET: naturally idempotent. No idempotency key needed.

Step 7: Document with OpenAPI:
  Add to orders.yaml: paths, schemas, parameters, responses, examples

Step 8: Add to contract tests:
  Consumer pact: test the fields the frontend uses
  Provider pact verification: add to CI pipeline
```

---

## Deep Dive

### OpenAPI Specification — The Industry Standard

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**OpenAPI (formerly Swagger)** — A widely used standard format for writing down an API as a file that both people and machines can read: every address, input, output and error. It is the "official menu" of the API. *(touched on in "#### Request Design" above)*

**Machine-readable** — Structured so a program can process it, not only a person.

**Auto-generated documentation** — Tools read the OpenAPI file and produce a clickable website of docs. *Swagger UI* and *Redoc* are two such tools.

**SDK (Software Development Kit) / client SDK** — Ready-made code in a given programming language that makes calling an API easy (`api.listOrders()` instead of building HTTP requests by hand). *OpenAPI Generator* writes SDKs automatically from the spec.

**API gateway** — A front-door server that receives all API traffic, applies rules (login checks, rate limits, routing) and forwards requests. *AWS API Gateway* (from Amazon Web Services, a big cloud provider that rents computers by the hour) and *Kong* (an open-source gateway) can configure themselves from the OpenAPI file.

**Contract testing tools** — *Dredd* and *Schemathesis* send requests to a real API and check the replies against the spec.

**Mock server (Prism)** — A fake API that answers according to the spec before the real one exists. *Prism* is a tool that does this.

**The YAML keys in the example** (YAML is an indentation-based data format)
- `openapi: 3.0.3` — which version of the OpenAPI standard is used.
- `info:` — title, version and description of the API itself.
- `paths:` — all the addresses. `/users/{userId}/orders:` is one address; `get:` is the verb on it.
- `operationId` — a unique name for the operation (used by generated code). `summary` — one-line explanation.
- `parameters:` — inputs. Each has a `name`, `in:` (where it goes: `path` = in the address, `query` = after the `?`, `header`), `required: true/false` and a `schema`.
- `schema: {type: string}` — the data must be text. `type: integer` = whole number; `minimum`/`maximum`/`default` = the allowed range and the value used if the client omits it; `type: array` with `items:` = a list; `enum: [pending, fulfilled, cancelled]` = only these values.
- `style: form` and `explode: false` — how a list is written in the query string: `status=pending,fulfilled` (comma-separated) instead of repeating `status=` for each value.
- `responses:` — what comes back for each status code (`'200'`, `'403'`, `'404'`), with a `description` and `content:`; `application/json:` names the format.
- `$ref: '#/components/...'` — "reuse the definition stored in the components section" so common things (like the "Forbidden" error) are written once.

**API-first development** — Writing the OpenAPI spec before any code. It forces design thinking early; the frontend and backend teams can then work in parallel against the same agreed contract.

</details>

OpenAPI (formerly Swagger) is the machine-readable API contract standard. It enables:
- Auto-generated documentation (Swagger UI, Redoc)
- Auto-generated client SDKs (OpenAPI Generator)
- API gateway configuration (AWS API Gateway, Kong)
- Contract testing (Dredd, Schemathesis)
- Mock server generation (Prism)

```yaml
openapi: 3.0.3
info:
  title: Order Management API
  version: 1.0.0
  description: API for managing customer orders

paths:
  /users/{userId}/orders:
    get:
      operationId: listUserOrders
      summary: List orders for a user
      parameters:
        - name: userId
          in: path
          required: true
          schema: {type: string}
        - name: status
          in: query
          schema:
            type: array
            items:
              type: string
              enum: [pending, fulfilled, cancelled]
          style: form
          explode: false
        - name: limit
          in: query
          schema: {type: integer, minimum: 1, maximum: 100, default: 25}
        - name: cursor
          in: query
          schema: {type: string, description: "Opaque pagination cursor"}
      responses:
        '200':
          description: List of orders
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderListResponse'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
```

**API-first development:** Write the OpenAPI spec BEFORE writing the implementation. This forces design thinking early, enables parallel frontend/backend development, and creates a living contract that both sides can validate against.

### Rate Limiting Design

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Rate limiting** — Capping how many requests one client may make in a given period (say 100 per minute), so no single client, by accident or on purpose, can overwhelm the service for everybody. Like a restaurant limiting each table to one order every few minutes so the kitchen is not buried.

**Public API** — An API that outsiders can call; since you cannot trust them to behave, it needs limits. *(explained in "#### REST" above)*

**Window** — A span of time over which requests are counted (e.g. one minute).

**Fixed window algorithm** — Count requests per clock-minute and reset at each minute. Simple, but allows a **burst** (a sudden pile of requests) at the boundary: 100 requests at 12:00:59 and 100 more at 12:01:00 = 200 requests in about two seconds.

**Sliding window log** — Record the timestamp of every request and count those in the last 60 seconds, a rolling window. More accurate, but uses more memory because you store every timestamp.

**Token bucket** — Picture a bucket that holds up to 100 tokens and is refilled steadily (100 per minute, about 1.67 per second). Each request takes a token; if the bucket is empty, the request is rejected. It allows short bursts (up to the bucket size) while keeping the long-run average at the refill rate. The chapter recommends it.

**429 Too Many Requests** — The status code for "slow down". *(explained fully in "### HTTP Status Code Decision Tree" above)*

**Rate-limit headers** — `Retry-After: 37` = wait 37 seconds before trying again. `X-RateLimit-Limit: 100` = your cap. `X-RateLimit-Remaining: 0` = how many you have left. `X-RateLimit-Reset: 1705329421` = when the window resets. The `X-` prefix marks a non-standard (custom) header name that many APIs adopt by convention.

**Unix timestamp** — A time written as the number of seconds since 1 January 1970 UTC. `1705329421` is a specific moment in January 2024. It is easy for programs to compare.

**`application/problem+json` body** — The standard error format from "### 6. Error Responses — The Contract for Failure" above, here carrying the rate-limit message.

</details>

Every public API must have rate limiting — clients must not be able to overwhelm the service.

**Rate limiting algorithms:**

**Fixed window:**
```
Window: 1 minute
Limit: 100 requests per window
Client at :00 → :59: 100 requests consumed
Client at :01: window resets → 100 more requests

Problem: burst at window boundary
  Client sends 100 requests at :59
  Window resets at :00
  Client sends 100 more requests at :01
  = 200 requests in 2 seconds (burst at boundary)
```

**Sliding window log:**
```
Track timestamp of every request in a log.
Count requests in the last 60 seconds (rolling).
More accurate, but higher memory (stores each request timestamp).
```

**Token bucket (recommended):**
```
Bucket capacity: 100 tokens
Refill rate: 100 tokens/minute (1.67 tokens/second)
Each request consumes 1 token.
If bucket empty: request rejected with 429.
Allows bursts up to bucket capacity (100), then smoothed to refill rate.
```

**Rate limit response:**
```
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
Retry-After: 37           ← seconds until next request allowed
X-RateLimit-Limit: 100    ← requests per window
X-RateLimit-Remaining: 0  ← remaining in current window
X-RateLimit-Reset: 1705329421  ← Unix timestamp when window resets

{
  "type": "https://api.example.com/errors/rate-limit-exceeded",
  "title": "Rate Limit Exceeded",
  "status": 429,
  "detail": "You have exceeded 100 requests per minute. Retry after 37 seconds."
}
```

---

## Real-World Example

### Stripe's API Design Principles

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stripe** — A company whose software lets websites accept online card payments. Developers admire its API, which is why it is used here as an example. *"Gold standard"* means the benchmark others are measured against.

**Mutating operation** — A request that changes data (create, update, delete), unlike a read.

**Idempotency key on mutating operations** — Stripe asks clients to send a unique `Idempotency-Key` header with each charge, so a retried charge is never made twice. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Charge** — A request to take money from a customer's card. `POST /v1/charges` creates one.

**Prefixed IDs** — `ch_...` marks a charge and `cus_...` a customer, so an ID shows what kind of object it is.

**`object` field** — Each response says what kind of thing it is (`"object": "charge"`), so generic code can recognise it.

**`amount: 2000`, `currency: "usd"`** — Money as a whole number of the smallest unit: 2000 cents = $20.00. Integers avoid decimal rounding errors (computers store 0.1 inexactly).

**Unix timestamp (`created`)** — The time as a count of seconds since 1 January 1970 UTC. Stripe chose this over the text-based ISO 8601 format. *(both formats explained in "### Rate Limiting Design" and "#### Response Design" above)*

**`livemode`** — `true` for real money, `false` for the practice (test) mode.

**`metadata`** — A free-form bag of key-value pairs the customer attaches (like their own order number). Stripe never interprets it.

**Expandable objects** — By default a response includes only a related object's ID (`customer: "cus_123"`). Adding `?expand[]=customer` makes the server embed the whole customer object. This avoids over-fetching by default but allows detail on request. *(over-fetching explained in "#### REST" above)*

**`Stripe-Version` header** — The client names the API version it was built against (`2023-10-16`). Stripe remembers each account's version and pins you to it, so later breaking changes never affect existing integrations. *(versioning in "### 8. Versioning — Never Break Clients" above)*

</details>

Stripe's API is widely considered the gold standard for API design. Key principles they follow:

**1. Idempotency keys on all mutating operations:**
```
POST /v1/charges
Idempotency-Key: {UUID generated by client per logical operation}
```

**2. Consistent resource structure:**
```json
{
  "id": "ch_1NqPUF2eZvKYlo2CIPhLnF3k",
  "object": "charge",                ← object type in every response
  "amount": 2000,
  "currency": "usd",
  "created": 1695196800,             ← Unix timestamp (Stripe chose int over ISO 8601)
  "livemode": false,
  "metadata": {}                     ← extensible, client-controlled key-value pairs
}
```

**3. Expandable nested objects:**
```
GET /v1/charges/ch_123
→ {customer: "cus_123"}  (just the ID by default)

GET /v1/charges/ch_123?expand[]=customer
→ {customer: {id: "cus_123", name: "Alice", email: "alice@example.com"}}
(expand pattern: request the detail you need, avoid over-fetching by default)
```

**4. Explicit API versioning via header, not URL:**
```
Stripe-Version: 2023-10-16
```
Stripe stores the API version you used at account creation and pins your integration to that version. Breaking changes only affect newly opted-in versions. Your 2018 integration keeps working with the 2018 API semantics forever.

---

## Failure Scenarios

### Scenario 1: Missing Idempotency Key Causes Double Charge

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A written walk-through of how something goes wrong, so you can learn to prevent it.

**Payment flow** — The path of a payment request through several programs: mobile app, then the company's API, then its *payment service*, then Stripe (the payment processor that talks to the card networks).

**Charge / charge the card** — Taking money from a customer's card.

**Timeout** — The app waited too long and gave up, although the server had actually succeeded. *(explained fully in "## Prerequisites" above)*

**Lost response** — The server did the work but its reply was dropped by the network. *(explained in "## Why This Matters" above)*

**Chargeback** — When a customer disputes a payment with their bank and the money is forcibly returned. Costly and bad for a merchant's reputation.

**Idempotency key** — A unique label for one intended action so repeats are recognised. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)* Here it is generated by the app with `UUID()` when checkout begins, saved in the *local session* (the app's short-term memory for this purchase), and reused on every retry.

**Cached success response** — The saved reply from the first, successful attempt, returned again without charging again. *(cache explained in "### 1. REST — The Real Constraints" above)*

**`$99.99` vs `$199.98`** — One purchase charged twice: 99.99 × 2 = 199.98.

</details>

```
Payment flow: Mobile app → API → Payment Service → Stripe

User taps "Pay $99.99" button.
Mobile app: POST /payments {amount: 99.99, methodId: "pm789"}
Network: request arrives at server, processes payment, charges card.
Network: response (201 Created, paymentId: "p123") lost in transit.
Mobile app: timeout → user sees "Payment failed. Try again?"
User: taps "Try again."
Mobile app: retries POST /payments {amount: 99.99, methodId: "pm789"}
Server: no idempotency key → creates new payment → charges card again.

Result: User charged $199.98 for one purchase.
Support tickets, chargebacks, lost customer trust.

Fix:
  Mobile app generates idempotency key at the start of the checkout flow:
    key = UUID() stored in local session for this order
  All retries use the SAME key:
    POST /payments
    Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
  Server: second request with same key → returns cached success response.
  User: payment shows succeeded. One charge. Correct.
```

### Scenario 2: Breaking Change Without Versioning

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Breaking change** — A change that causes existing clients to fail. *(explained fully in "## Importance" above)*

**Backend refactor** — Reorganising the server's internal code. Here the developers renamed output fields (`userId` to `id`, `fullName` to `name`) to match their internal model, forgetting that field names are public. *(refactor explained in "## Why This Matters" above)*

**Silently break** — Clients fail without any error from the server; a field they expect is simply missing, and they behave wrongly.

**NullPointerException** — A common crash in Java (a programming language). A *null* is "nothing here"; calling `userId.length()` (get the length of the text) on nothing crashes the program. Here it happens because the `userId` field vanished.

**Webhook** — A message that a service automatically sends to another company's web address when something happens ("user created"). If its shape changes, the receiver's code fails.

**Internal dashboard** — A company screen showing data to staff; blank names here show it read the old field names.

**Root cause** — The deepest reason a problem happened; here, treating the API as an internal detail rather than a contract.

**Roll back** — Undo the latest release and go back to the previous version.

**Transition period** — Temporarily returning both old and new field names so clients can migrate.

**"Famous last words"** — A joke: "we control all the clients" is the belief that usually precedes a nasty surprise.

</details>

```
API v1: GET /users/{id} returns:
  {"userId": "u123", "fullName": "Alice Smith", "emailAddress": "alice@example.com"}

Backend refactor: rename fields to match internal model:
  {"id": "u123", "name": "Alice Smith", "email": "alice@example.com"}

Deploy: same endpoint, same version.
Result: all clients that read "userId", "fullName", "emailAddress" silently break.
  - Mobile app crashes (NullPointerException on userId.length())
  - Third-party integration fails (webhook payload schema changed)
  - Internal dashboard shows blank user names

Root cause: treated the API as an internal implementation detail, not a contract.
Fix: cannot fix quickly — must roll back the rename, keep both field names in
     transition, or version the API and migrate clients over weeks/months.

Lesson: Never deploy a breaking change to a published API without a version bump.
        "But we control all the clients" — famous last words. Teams forget integrations.
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where you gain something and give something up, so no option is simply best. Each row of the table is one such choice: *benefit* versus *cost*.

**URL versioning vs header versioning** — Version in the address (simple, visible, cluttered URLs) versus in a header (clean URLs, harder to test and observe). *(explained fully in "### 8. Versioning — Never Break Clients" above)*

**Cursor vs offset pagination** — A cursor is a bookmark: stable and fast at scale, but you cannot jump to "page N". Offset skips N rows: allows any page, but is slow with large offsets and shaky when data changes. *(explained fully in "### 7. Pagination — Offset vs Cursor" above)*

**Idempotency keys** — Make retries safe and give "exactly-once" *behaviour* (the effect happens once, even though the message may be delivered several times). The cost: you must store the keys and manage their expiry (TTL). *(explained in "### 4. Idempotency — The Most Critical API Property" above)*

**REST / GraphQL / gRPC** — REST: universally supported with HTTP caching, but over/under-fetching. GraphQL: fetch precisely in one trip, but no easy HTTP caching and complex rate limiting. gRPC: high performance and type safety, but no native browser support and a binary format. *(explained in "#### REST", "#### GraphQL" and "#### gRPC" above)*

**Strict vs loose validation** — *Strict validation* rejects anything not exactly in the schema: it catches mistakes early, but may reject legitimate future inputs. *Loose validation* tolerates unknown fields: flexible and forward compatible, but may accept bad data without anyone noticing. *Forward compatible* means older software keeps working with data from newer versions.

</details>

| Decision | Benefit | Cost |
|----------|---------|------|
| URL versioning | Simple, explicit, easy to route | Cluttered URLs, REST purists object |
| Header versioning | Cleaner URLs | Harder to test and observe |
| Cursor pagination | Stable, fast at scale | Cannot jump to page N |
| Offset pagination | Jump to any page | Slow at high offset, unstable |
| Idempotency keys | Safe retry, exactly-once semantics | Storage cost, TTL management |
| REST | Universal support, HTTP caching | Over/under-fetching |
| GraphQL | Precise fetching, one trip | No HTTP caching, complex rate limiting |
| gRPC | High performance, type safety | No browser native support, binary |
| Strict validation | Catch errors early | May reject valid future inputs |
| Loose validation | Forward compatible | May accept bad data silently |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system that real users depend on, as opposed to a test or practice copy. "Production considerations" are the practical points to remember when running for real.

**OpenAPI spec** — The machine-readable description of the API. Without one, the API is defined only by the code, and an accidental code change silently changes the contract. *(explained fully in "### OpenAPI Specification — The Industry Standard" above)*

**Mutating endpoint** — An address that changes data. *(explained in "### Stripe's API Design Principles" above)* Make these idempotent with keys for payments, order creation, inventory updates and anything harmful if done twice. *Inventory* is the count of stock.

**Rate limiting** — Capping requests per client. *(explained fully in "### Rate Limiting Design" above)* Without it, one misbehaving client or attacker can take the service down for everyone.

**Version from day one** — Start at `/v1` immediately; it costs nothing. Adding versioning later is a disruptive migration. *(versioning in "### 8. Versioning — Never Break Clients" above)*

**Deprecation metrics / Prometheus** — *Prometheus* is a popular open-source tool that collects numbers (*metrics*) from running programs. `api_calls_by_version{version="v1"}` is a metric name with a *label* in braces: the count of API calls, split by which version was called. Retire v1 only when that count is near zero.

**`Retry-After` on 429 and 503** — Tells clients how long to wait. Without it, clients retry immediately, worsening an overload (a *retry storm*); with it they *back off* (wait longer before trying again). *(Retry-After explained in "### HTTP Status Code Decision Tree" above)*

</details>

1. **Publish an OpenAPI spec for every API.** Machine-readable contracts enable auto-generated docs, client SDKs, and contract tests. Without a spec, the API is defined by its implementation — subject to accidental change.
2. **Make all mutating endpoints idempotent with explicit idempotency keys.** This applies to payments, order creation, inventory updates — any operation where duplicate execution causes harm.
3. **Implement rate limiting on every public endpoint.** Without it, a misbehaving client (or attacker) can take down your service for all other clients.
4. **Version your API before you need to.** Starting at `/v1` from day one costs nothing. Not having a version and needing to add one is a disruptive migration.
5. **Track API deprecation metrics.** When you deprecate an endpoint/version, measure who is still calling it. `api_calls_by_version{version="v1"}` in Prometheus. Sunset only when usage reaches near-zero.
6. **Return `Retry-After` on all 429 and 503 responses.** Clients without `Retry-After` will retry immediately (worsening the overload). With it, they back off correctly.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**State-changing GET** — Using the read verb for an action such as `GET /deleteOrder?id=123`. Browsers, proxies and search crawlers treat GET as safe: they may *cache* it (save a copy), *log* it (record it), *bookmark* it, or prefetch it, so a harmless-looking visit could delete data. *(safe explained in "### 3. HTTP Verbs — The Full Semantics" above)*

**Returning 200 OK for errors** — Clients check the status code first; a 200 with an error message inside fools them. *(explained in "### 6. Error Responses — The Contract for Failure" above)*

**Verbs in URLs** — `POST /createOrder` repeats the action the HTTP verb already carries; `POST /orders` is cleaner and more consistent. *(explained in "### 2. Resource Design — The Foundation" above)*

**traceId missing from errors** — Without the trace ID a support engineer must *grep* (search log files for text) by approximate time and hope. *(trace ID explained in "### 6. Error Responses — The Contract for Failure" above)*

</details>

1. **Using GET for state-changing operations** (`GET /deleteOrder?id=123`). GET requests are cached, logged, and bookmarked. A state-changing GET causes unintended mutations.
2. **Returning 200 OK for errors** with an error message in the body. HTTP status codes are machine-readable. Clients check status before parsing body. 200 with an error body means clients don't know it failed.
3. **Using verbs in URLs** (`POST /createOrder`, `GET /getUser`). The HTTP verb carries the action; the URL names the resource. `POST /orders` is more consistent, cacheable, and expressive.
4. **Not including the traceId in error responses.** When a user reports "I got an error," you need to find the corresponding log. Without traceId in the error body, you're grepping by approximate timestamp and hoping.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Idempotency story** — The plan for what happens when each mutating endpoint is called twice. "Our clients don't retry" is false: networks fail, so clients and gateways do retry. *(idempotency explained fully in "## Prerequisites" above)*

**Internal data model** — How your system stores and organises its data internally (database tables and columns). Exposing it directly ties your public contract to your private storage. The better habit: design the API's resource model separately; the API is a stable abstraction, the database an implementation detail.

**Abstraction** — A simplified outer view that hides complex inner workings.

**Query cost analysis, depth limits** — Controls that reject GraphQL queries that nest too deeply or ask for too much. *(explained in "#### GraphQL" above)* A deeply nested query like `orders { items { product { reviews { author { orders {...}}}}}}` can multiply into enormous work.

**OOM (Out Of Memory)** — A program uses more memory than it has and crashes. A single malicious or careless query can cause it.

**`OFFSET` pagination on large datasets** — To return rows 1,000,001 to 1,000,025 the database must walk past the first million rows (a *full sequential scan*: reading row after row without an index). That can take minutes and tie up database resources, perhaps holding *locks* (a lock stops others from changing the data being read). Cursor pagination avoids it. *(explained in "### 7. Pagination — Offset vs Cursor" above)*

</details>

1. **Not considering the idempotency story for every mutating endpoint.** "Our clients don't retry" — they do, under network failures. Design for retry from the start.
2. **Exposing internal data model structure in the API.** When the database table is renamed or restructured, the API must change too. Design the API resource model independently of the database schema. The API is a stable abstraction; the DB is an implementation detail.
3. **GraphQL without query cost analysis.** A single GraphQL query can fetch arbitrary amounts of data (`orders { items { product { reviews { author { orders {...} } } } } }`). Without query depth limits and cost analysis, a single malformed query can OOM the server.
4. **Implementing pagination with `OFFSET` for large datasets.** Offset scanning 1 million rows to return rows 1,000,001-1,000,025 is a full sequential scan. At scale, this takes minutes and locks database resources. Cursor pagination avoids this entirely.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design, like a bad smell in a kitchen: not proof of a problem, but a strong hint to investigate.

**All internal services on REST/JSON** — Text-based JSON over REST is human-friendly but heavier than gRPC's binary messages. For internal traffic gRPC is often more efficient; REST is for external clients. *(explained in "#### gRPC" above)*

**No OpenAPI spec** — The contract exists only in the code, so accidental breaking changes are likely. *(explained in "### OpenAPI Specification — The Industry Standard" above)*

**Database primary keys leaked as IDs** — A *primary key* is the column that uniquely identifies each database row. Returning values like `"42"` or `"user_42"` reveals your storage details and makes later changes painful. Prefer opaque IDs. *(explained in "### 2. Resource Design — The Foundation" above)*

**No idempotency on mutations** — Guarantees double execution when the network misbehaves. *(explained in "### 4. Idempotency — The Most Critical API Property" above)*

**GraphQL without DataLoader** — Nested lists cause the N+1 query problem. *(explained in "#### GraphQL" above)*

**No rate limiting on public endpoints** — One misbehaving client can take down all clients. *(explained in "### Rate Limiting Design" above)*

</details>

- **All internal services using REST/JSON** — gRPC is 10× more efficient for internal communication; REST is for external clients
- **No OpenAPI spec** — the contract exists only in the implementation; accidental breaking changes are inevitable
- **API returning database primary keys as strings like "42" or "user_42"** — leaks storage details, fragile if DB changes
- **Mutation endpoints with no idempotency** — guarantee of double-execution under network failure
- **GraphQL without DataLoader** — N+1 queries guaranteed for any nested collection query
- **No rate limiting on public endpoints** — one misbehaving client takes down all clients

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Perspective** — How a person in a given role thinks. A Principal Engineer thinks about organisation-wide effects, not one feature. *(role explained in "## Importance" above)*

**Manifestation of architecture** — An API is the outermost visible surface of a system's internal design.

**Access pattern** — How clients actually read and write the data (what they ask for, how often). Understanding it first avoids exposing the wrong shape.

**API style guide** — A written rulebook for naming, structure and error formats used by every team. *(standards explained in "## Importance" above)*

**OpenAPI template with required headers** — A starter spec every team copies. It includes security headers, a version header and a *correlation ID* (a label attached to a request so you can follow it across services; much like a trace ID).

**Linting / Spectral** — *Linting* is automatically checking files against style and correctness rules. *Spectral* is a linter for OpenAPI files, run in CI so a non-compliant spec fails the build. *(CI explained in "### 10. API Contract Testing" above)*

**Contract testing requirement (Pact must pass before merge)** — *Merge* means combining a code change into the main code; the team forbids it until consumer contract tests pass.

**Deprecation policy** — A fixed rule for retiring things: for example at least 12 months' notice and a required `Sunset` header. *(explained in "### 8. Versioning — Never Break Clients" above)*

**"Should we expose this?"** — Adding a field is easy, but removing one is a breaking change, so start small (fewer fields, opaque IDs) and expand based on real needs.

</details>

APIs are the most visible manifestation of your system's architecture. Good API design is the result of thinking deeply about:

1. **Who are the clients, and what do they actually need?** (Not what you want to expose — what they need to accomplish their goals.)
2. **What can change, and what must stay stable?** (The resource model should be stable for years; the implementation can change daily.)
3. **What failure modes exist, and how does the API communicate them?** (Errors are a contract too.)

**Setting API standards across an organization:**

At the Principal Engineer level, you don't design individual APIs — you design the standards that govern how all APIs in the organization are designed. This includes:
- API style guide (REST conventions, naming standards, error schema)
- OpenAPI template with required headers (security, versioning, correlation IDs)
- Linting rules (spectral rules that validate API specs in CI)
- Contract testing requirements (Pact must pass before merge)
- Deprecation policy (minimum 12 months notice, Sunset header required)

**The hardest API design question:** "Should we expose this?" Often the right answer to a client request for a new API field or endpoint is "not yet" — until you understand the access pattern well enough to design it correctly. Adding a field is easy. Removing one is a breaking change. When in doubt, start conservative (fewer fields, more opaque IDs) and expand based on real client needs.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or document where senior engineers examine a design for risks before it is built. These questions are its checklist.

**Validated in CI** — The OpenAPI file is automatically checked (linted and tested) on every change by a *CI (Continuous Integration)* server. *(CI explained in "### 10. API Contract Testing" above)*

**Mutating endpoints idempotent / accept idempotency keys** — Changing requests can be safely repeated. *(explained in "### 4. Idempotency — The Most Critical API Property" above)*

**Pagination strategy, cursor for large collections** — How long lists are split into pages; cursors suit big lists. *(explained in "### 7. Pagination — Offset vs Cursor" above)*

**Versioned from day one** — Every endpoint carries a version label from the start. *(explained in "### 8. Versioning — Never Break Clients" above)*

**Error responses with codes, field detail and traceId** — The standard error format. *(explained in "### 6. Error Responses — The Contract for Failure" above)*

**Rate limiting with `Retry-After`** — Caps plus a tell-the-client-when-to-return header. *(explained in "### Rate Limiting Design" above)*

**gRPC or REST between internal services (and "why not gRPC?")** — Expect a justified reason before choosing text-based REST for internal calls. *(explained in "#### gRPC" above)*

**GraphQL depth limiting, cost analysis, DataLoader** — The three protections against runaway queries and N+1. *(explained in "#### GraphQL" above)*

**Deprecation process with Sunset headers and usage metrics** — A planned way to retire old versions. *(explained in "### 8. Versioning — Never Break Clients" above)*

**Pact in CI for all API integrations** — Consumer-driven contract tests run automatically for every consumer. *(explained in "### 10. API Contract Testing" above)*

</details>

1. Does every endpoint have an OpenAPI spec? Is it validated in CI?
2. Are all mutating endpoints idempotent? Do they accept idempotency keys?
3. What is the pagination strategy for collection endpoints? Is cursor pagination used for large collections?
4. Is there a versioning strategy? Are all endpoints versioned from day one?
5. Do error responses include machine-readable error codes, field-level detail, and traceId?
6. Is there rate limiting on public endpoints? Does it return `Retry-After`?
7. Are internal service-to-service APIs using gRPC or REST? (If REST: why not gRPC?)
8. For GraphQL APIs: is there query depth limiting and cost analysis? Is DataLoader used?
9. Are breaking changes tracked? Is there a deprecation process with Sunset headers and usage metrics?
10. Are consumer-driven contract tests (Pact) enforced in CI for all API integrations?

---

## Visual / Animation Specification

### Animation 1: Idempotency Key Flow

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated explainer that a designer would build: what appears, moves and is labelled, frame by frame. Nothing here is code; it is a storyboard.

**Participants** — The actors in the diagram: the *Client* (the app), the *Network* (unreliable in the middle), the *API Server*, and the *Idempotency Store*, the place where used keys are recorded (Redis here). *(Redis and idempotency store explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Attempt 1 (normal)** — The client makes key `abc` and sends `POST /payments` with it in a header. The server looks in Redis: key not found, so it is new. It charges the card, and stores `abc → {status: 201, paymentId: p123}` for later.

**Packet / dropped in transit** — A *packet* is one small chunk of data travelling over a network. The animation draws the response as a lightning bolt that is lost on the way (the X). The client times out and shows a "Payment failed?" dialog. *(timeouts explained in "## Prerequisites" above; TCP re-sends lost packets, UDP does not)*

**Attempt 2 (retry)** — The client sends the same request with the same `key=abc`. Redis finds the key (a *cache hit*, i.e. the answer is already stored, shown as a green glow) and the server returns the saved response without charging again.

**"One charge. Two requests."** — The goal: sending a request twice produces the effect once.

</details>

**Four participants: Client, Network (unreliable), API Server, Idempotency Store (Redis)**

**Attempt 1 (normal):**
Client generates key `key=abc`. Sends POST /payments with key header.
Server: checks Redis → key not found → processes payment → charges card.
Server: stores result in Redis (`key=abc → {status: 201, paymentId: p123}`).
Network: response packet shown as lightning bolt — drops in transit (X animation).
Client: timeout. Shows "Payment failed?" dialog.

**Attempt 2 (retry):**
Client sends same POST /payments with same `key=abc`.
Server: checks Redis → key FOUND → shows cache hit animation (green glow).
Server: returns cached response ({paymentId: p123, status: succeeded}) without processing payment again.
Client: shows "Payment succeeded!" with paymentId.

**Overlay:** "One charge. Two requests. Correct behavior."

### Animation 2: REST vs gRPC Performance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Side-by-side comparison** — Two versions of the same operation (`GetUser(id=123)`, fetch user number 123) shown next to each other so you can compare cost.

**Wire size** — The number of bytes actually sent over the network. A *byte* is a small unit of data (about one letter of text). The REST message is about 850 bytes because it carries text headers plus a JSON body; the gRPC one is about 120 bytes of binary. 850 / 120 is about 7 times larger.

**Headers shown in the REST animation** — `Content-Type: application/json` (format sent), `Accept: application/json` (format wanted) and `Authorization: Bearer ...` (a login token: "bearer" means whoever holds this token is treated as the logged-in user). *(headers explained in "## Prerequisites" above)*

**Latency in ms** — How long the request takes. `ms` (millisecond) is one thousandth of a second: 12 ms versus 1.8 ms, about 6.7 times faster. *(latency explained in "#### gRPC" above)* These are illustrative figures; real numbers depend on the system.

**HTTP/2 + Protocol Buffers** — gRPC's carrying protocol and its compact binary data format. *(explained in "#### gRPC" above)*

**Internal vs external** — The footer's advice: use gRPC between your own services and REST for outside clients.

</details>

**Side-by-side comparison, same operation: GetUser(id=123)**

**REST (left side):**
Request animation: JSON text bytes scrolling past — "userId": "123", Content-Type: application/json, Accept: application/json, Authorization: Bearer... (many bytes shown)
Wire size label: "~850 bytes (headers + JSON body)"
Latency arrow: 12ms shown

**gRPC (right side):**
Request animation: compact binary bytes (compact block, no text).
Wire size label: "~120 bytes (HTTP/2 + Protocol Buffers binary)"
Latency arrow: 1.8ms shown

**Footer:** "gRPC: 7× smaller payload, ~6× lower latency. Use internally. Use REST for external clients."

---

## Hands-On Tutorial

### Designing and Documenting an API with OpenAPI

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tutorial** — A guided exercise where you do the steps yourself.

**Terminal / shell / command line** — A text window where you type instructions for the computer instead of clicking. The *shell* is the program that reads what you type. Lines starting with `#` are comments (notes ignored by the computer).

**Command** — One instruction typed in the shell: a program's name followed by *arguments* and *flags* (options starting with `-` or `--`).

**npm / `npm install -g`** — *npm* is the package manager for Node.js (a way to run JavaScript outside a browser). A *package manager* downloads and installs other people's tools. `install` adds a package; `-g` means "globally" (usable from anywhere on this computer).

**`@stoplight/spectral-cli` and `@stoplight/prism-cli`** — Package names: *Spectral* checks OpenAPI files for mistakes (a linter) and *Prism* creates a fake test server from the file (a mock server). `@stoplight/` is the publisher's namespace.

**`cat > openapi.yaml << 'EOF' ... EOF`** — A trick for creating a file from the terminal. `cat` prints text; `>` redirects the output into the file `openapi.yaml` (creating or overwriting it); `<< 'EOF'` (a *heredoc*) says "everything until a line saying EOF is the text to write". The quotes around `EOF` stop the shell altering the text.

**The OpenAPI file's new keys** (see "### OpenAPI Specification — The Industry Standard" above for the rest)
- `post:` — the verb on `/v1/orders`: creating an order.
- `in: header` with `name: Idempotency-Key` — a required header.
- `format: uuid` — the text must look like a UUID; `format: date-time` — a timestamp; `type: number` — any number.
- `requestBody:` — the data in the request; `required: true` means it must be sent.
- `'201'` response with a `Location` header — the address of the new order.
- `required: [customerId, items]` — those two fields must be present.
- `components: responses:` — reusable error responses (`BadRequest`, `Conflict`, and `ProblemDetail` schema), declared once and referenced.

**`spectral lint openapi.yaml`** — Runs Spectral on the file and prints any problems.

**`prism mock openapi.yaml`** — Starts a fake server on your own computer. **localhost** means "this very computer", and `:4010` is the *port* (a numbered door on a computer where a program listens). So `http://localhost:4010` is the fake API.

**`curl` and its flags** — `curl` is a command-line tool to send HTTP requests. `-X POST` chooses the verb; `-H '...'` adds a header; `-d '...'` supplies the request body. The trailing `\` at the end of a line means "the command continues on the next line".

**Schemathesis / `pip install schemathesis`** — *pip* is Python's package manager (Python is a programming language). `schemathesis run openapi.yaml --url http://localhost:8080` reads the spec, generates many test requests (including odd ones) and sends them to the real server at `--url`, then checks that the answers match the spec. It catches missing required fields, wrong types and undocumented status codes. *(contract testing explained in "### 10. API Contract Testing" above)*

**CI (Continuous Integration)** — Automatic builds and tests on every change. *(explained in "### 10. API Contract Testing" above)*

</details>

```bash
# Install Spectral (OpenAPI linter) and Prism (mock server)
npm install -g @stoplight/spectral-cli @stoplight/prism-cli

# openapi.yaml (start here before writing any code)
cat > openapi.yaml << 'EOF'
openapi: 3.0.3
info:
  title: Orders API
  version: 1.0.0

paths:
  /v1/orders:
    post:
      operationId: createOrder
      summary: Create a new order
      parameters:
        - name: Idempotency-Key
          in: header
          required: true
          schema: {type: string, format: uuid}
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
      responses:
        '201':
          description: Order created
          headers:
            Location:
              schema: {type: string}
              description: URL of the created order
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '400':
          $ref: '#/components/responses/BadRequest'
        '409':
          $ref: '#/components/responses/Conflict'

components:
  schemas:
    CreateOrderRequest:
      type: object
      required: [customerId, items]
      properties:
        customerId: {type: string}
        items:
          type: array
          minItems: 1
          items:
            $ref: '#/components/schemas/OrderItem'
    Order:
      type: object
      properties:
        orderId: {type: string}
        status: {type: string, enum: [pending, fulfilled, cancelled]}
        total: {type: number}
        createdAt: {type: string, format: date-time}
  responses:
    BadRequest:
      description: Invalid request
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/ProblemDetail'
EOF

# Lint the spec
spectral lint openapi.yaml

# Start a mock server from the spec (before backend is built)
prism mock openapi.yaml
# → Mock server at http://localhost:4010
# → curl http://localhost:4010/v1/orders -X POST -H 'Content-Type: application/json' \
#          -H 'Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000' \
#          -d '{"customerId":"c123","items":[{"productId":"p1","quantity":1}]}'
```

```bash
# Validate response contract in CI (schemathesis)
pip install schemathesis
schemathesis run openapi.yaml --url http://localhost:8080
# Generates and sends test requests, validates responses against schema
# Catches: missing required fields, wrong types, undocumented status codes
```

---

## Failure Injection Lab

### Lab: Break and Fix a REST API Contract

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure injection / lab** — Deliberately causing a problem in a safe setting to practise spotting and fixing it. *Inject* means to introduce on purpose.

**Setup** — Start an order API that has an OpenAPI spec. *(explained in "### OpenAPI Specification — The Industry Standard" above)*

**Break** — Rename a response field in the code (`totalAmount` to `total`) without updating the spec, so code and contract disagree.

**Detect** — `schemathesis run openapi.yaml` compares real responses with the spec and fails with "expected `totalAmount`, received `total`". *(explained in "### Designing and Documenting an API with OpenAPI" above)*

**Wrong fix** — Update the spec to match the new name. Now the spec is "right" but every consumer expecting `totalAmount` fails the Pact consumer tests. The lesson: the contract belongs to its consumers, not just to you.

**Right fix** — Stay backward compatible: keep `totalAmount`, add `total` as an *alias* (a second name for the same value; return both during the transition), mark the old one `deprecated: true` in the spec (the OpenAPI flag saying "avoid this; it will be removed"), and remove it after consumers move, e.g. 90 days later. *(deprecation explained in "### 8. Versioning — Never Break Clients" above)*

**Lesson** — Renaming an API field is a long process (90+ days), so choose names carefully the first time.

</details>

1. **Setup:** Start an order API with a documented OpenAPI spec.
2. **Break:** Rename a response field: change `totalAmount` to `total` in the implementation but NOT in the OpenAPI spec.
3. **Detect:** Run `schemathesis run openapi.yaml` → observe it fails: "Response field 'totalAmount' expected, received 'total'."
4. **Fix (wrong way):** Update the OpenAPI spec to match the new field name. Now the spec says `total`. Run Pact consumer tests → all consumers that expected `totalAmount` fail.
5. **Fix (right way):**
   - Keep `totalAmount` in the response (backward compatible)
   - Add `total` as an alias (return both for transition)
   - Deprecate `totalAmount` in the spec with `deprecated: true`
   - After 90 days, once consumers migrate, remove `totalAmount`
6. **Lesson:** Changing an API field name is a 90+ day process. Design the name right the first time.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question for you to work through yourself. Try each one before reading the solutions. The three groups test different skills: *Conceptual* (explain ideas), *Architecture* (design something), *Quantitative* (do the arithmetic).

**Uniform interface vs "using HTTP"** — Using HTTP only means sending requests over it. REST's *uniform interface* is a stricter promise: every resource has an address, is handled through representations, uses self-describing messages, and links to next steps. *(explained fully in "### 1. REST — The Real Constraints" above)*

**Constraints most "REST" APIs violate** — Commonly *stateless* (storing user progress on the server), *HATEOAS* (no links in responses) and *cacheable* (no cache headers). *(explained in "### 1. REST — The Real Constraints" above)*

**PATCH with `quantity_increment: 1` vs `quantity: 5`** — An *increment* adds to the current value, so repeating it keeps changing the result. A *set* writes an absolute value, so repeating it changes nothing. That is the difference between non-idempotent and idempotent. *(explained in "### 3. HTTP Verbs — The Full Semantics" above)*

**What cursor pagination solves** — Slow, unstable paging in large or changing lists. *(explained fully in "### 7. Pagination — Offset vs Cursor" above)*

**Idempotency key pattern; same key received twice** — Client sends a unique key; the server stores the key and the result of the first run, and on a repeat returns the stored result without doing the work again. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Switching internal services from REST/JSON to gRPC** — Reasons for: speed, strict typed contracts, streaming. Reason against for browser-facing APIs: browsers cannot natively speak gRPC. *(explained in "#### gRPC" above)* A *consultant* is an outside expert hired for advice.

**Food delivery service API** — Design resource types (restaurants, menus, orders, couriers, payments...), their endpoints, and the *order state machine*: placed → confirmed → preparing → out_for_delivery → delivered (an arrow shows the allowed next state). *(state machines explained in "### 2. Resource Design — The Foundation" above)*

**GraphQL query cost analysis policy** — Rules limiting how deep or expensive a query may be (for instance a maximum nesting depth, a maximum total cost score, a maximum number of items per list, and a timeout). *(explained in "#### GraphQL" above)*

**Adding a "reason" field without a breaking change** — Add it as an *optional* request field; old clients that omit it still work. *(non-breaking changes explained in "### 8. Versioning — Never Break Clients" above)*

**RPS (requests per second)** — How many requests arrive each second. 50 workers (separate processes or threads, each doing the same job in parallel) at 30 requests per second each make 50 × 30 = 1,500 RPS. *(× means multiplication)*

**Rate limit of 1,000 requests/minute** — The cap per client. *(explained in "### Rate Limiting Design" above)* The client should read `X-RateLimit-Remaining` and `Retry-After` to back off.

**Idempotency key store sizing** — A Redis store keeps each key for a 24-hour TTL. If 10,000 unique payments arrive per hour, keys alive at once = 10,000 × 24. At **1 KB** (kilobyte, about a thousand bytes) per key, memory = key count × 1 KB. *(Redis, TTL and idempotency keys explained in "### 4. Idempotency — The Most Critical API Property" above)*

**Peak** — The busiest moment. In this exercise the number of stored keys is steady once 24 hours have passed.

</details>

**Conceptual:**
1. What is the difference between REST's "uniform interface" constraint and simply "using HTTP"? Name two REST constraints that most so-called REST APIs violate.
2. A `PATCH /orders/{id}` endpoint applies an increment: `{quantity_increment: 1}`. Is this operation idempotent? What about `{quantity: 5}` (set operation)? Explain the difference.
3. What problem does cursor pagination solve that offset pagination cannot?
4. Explain the idempotency key pattern. What must happen on the server when the same key is received twice for a payment endpoint?
5. A company's internal services communicate via REST/JSON. A consultant recommends switching to gRPC. What are the three primary reasons to switch, and what is the primary reason NOT to switch for browser-facing APIs?

**Architecture:**
6. Design the REST API for a food delivery service. Define at least 5 resource types and their endpoints. Include a state machine for an order (placed → confirmed → preparing → out_for_delivery → delivered).
7. You have a GraphQL API that exposes `users { orders { items { product { category { ... } } } } }`. Users run arbitrarily deep queries. Write a query cost analysis policy: what limits would you impose?
8. The mobile app team wants to add a "reason" field to the `POST /orders/{id}/cancel` endpoint. How do you add this without a breaking change?

**Quantitative:**
9. Your API has a rate limit of 1,000 requests/minute. A client has 50 workers, each making 30 requests/second = 1,500 RPS. How many requests per minute will be rate-limited? What headers should the client use to back off correctly?
10. An idempotency key store uses Redis with 24-hour TTL. Your API processes 10,000 unique payments per hour. How many idempotency keys are stored in Redis at peak? At 1KB per key, what is the memory cost?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RPS (requests per second)** — Requests arriving each second. *(explained in "## Exercises" above)*

**Unit conversion** — To compare per-second with per-minute, multiply by 60 seconds: 1,500 RPS × 60 s = 90,000 requests per minute.

**Rate-limited** — Rejected because the client exceeded its cap (answered with 429). With a cap of 1,000 per minute, 90,000 − 1,000 = 89,000 are rejected. As a percentage, 89,000 / 90,000 = 0.989, i.e. 98.9% rejected. *(429 and rate limiting explained in "### HTTP Status Code Decision Tree" and "### Rate Limiting Design" above)*

**`X-RateLimit-Remaining` and `Retry-After` headers** — The first says how many calls remain; the second how many seconds to wait. A well-behaved client reads them and *backs off* (slows down). *(explained in "### Rate Limiting Design" above)*

**Even distribution (pacing)** — Spread the allowed 1,000 requests across 60 seconds: 1,000 / 60 = 16.7 requests per second (the `/` means division), instead of 1,500 RPS in a burst. *(burst explained in "### Rate Limiting Design" above)*

**Bold results and `-`** — The bold numbers are the final answers; `−` is subtraction.

</details>

Client rate: 1,500 RPS × 60s = 90,000 requests/minute.
Limit: 1,000 requests/minute.
Rate-limited: 90,000 - 1,000 = **89,000 requests/minute** (98.9% rejected!).
Client must read `X-RateLimit-Remaining` and `Retry-After` headers.
Correct behavior: distribute 1,000 allowed requests evenly across 60 seconds = 16.7 RPS, not 1,500 RPS.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Idempotency key store** — The Redis database where keys and saved responses are kept. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Keys stored at any time** — Keys expire after 24 hours (TTL), so the store holds the last 24 hours' worth: 10,000 per hour × 24 hours = 240,000 keys.

**KB / MB / GB** — Units of data size. 1 KB (kilobyte) ≈ 1,000 bytes; 1 MB (megabyte) ≈ 1,000 KB; 1 GB (gigabyte) ≈ 1,000 MB. A *byte* is about one letter. So 240,000 keys × 1 KB = 240,000 KB = 240 MB.

**Memory (RAM)** — A computer's fast working storage; Redis keeps its data there for speed. 240 MB is small: a typical Redis server has 4 to 32 GB, so it could hold millions of such keys within a few GB.

**Negligible** — Too small to matter.

</details>

Keys stored = keys created in last 24 hours = 10,000/hour × 24 hours = **240,000 keys**.
Memory = 240,000 × 1 KB = **240 MB** (easily fits in Redis; typical Redis instance has 4-32 GB).
At peak load, this is negligible. Redis can hold millions of such keys in a few GB.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question hiring engineers ask to test understanding. The sections *Beginner / Senior / Staff / Principal* are job levels, from earliest to most senior; the questions get broader at each level.

**What REST stands for** — Representational State Transfer, a style of HTTP API design with constraints such as stateless, cacheable, uniform interface. *(explained fully in "### 1. REST — The Real Constraints" above)*

**PUT vs PATCH** — PUT *replaces* the whole resource with what you send (idempotent). PATCH changes *only* the parts you send (idempotency depends on what the change means). *(explained fully in "### 3. HTTP Verbs — The Full Semantics" above)*

**Status codes: not found, unauthorized, created** — 404 Not Found; 401 Unauthorized (really "not authenticated"; or 403 if known but forbidden); 201 Created. *(explained in "### HTTP Status Code Decision Tree" above)*

</details>

- What does REST stand for and what are its key principles?
- What is the difference between PUT and PATCH?
- What HTTP status codes would you return for: a resource not found, an unauthorized request, a successful creation?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior** — An experienced engineer, usually several years in, who designs features independently. *(levels listed in "### Beginner" above)*

**Idempotency, and why POST needs it** — POST is neither safe nor idempotent, so a retried POST can create duplicates. The usual cure is an idempotency key plus a stored result. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Offset vs cursor pagination** — Offset: "skip N rows"; supports jumping to a page, slow and unstable on big or changing data. Cursor: "after this bookmark"; fast and stable, but no jumping. Use offset for small datasets or jump-to-page UIs; cursor for large datasets and feeds. *(explained fully in "### 7. Pagination — Offset vs Cursor" above)*

**Compare REST, GraphQL and gRPC** — REST for public, cacheable resources; GraphQL for varied frontend data needs; gRPC for fast internal calls. *(explained in "### 9. REST vs GraphQL vs gRPC" subsections above)*

**Breaking change** — Any change that makes existing clients fail: removed or renamed fields, changed types, new required inputs. *(explained fully in "### 8. Versioning — Never Break Clients" above)*

</details>

- Explain idempotency. Why does it matter for POST endpoints? How would you implement it?
- What is the difference between offset pagination and cursor pagination? When do you use each?
- Compare REST, GraphQL, and gRPC. When would you choose each?
- What makes a change to an API a "breaking change"?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff** — A level above Senior: an engineer who leads designs that span several teams. *(levels listed in "### Beginner" above)*

**Ride-sharing service (Uber-like)** — An app that matches passengers with drivers. Design core resources (riders, drivers, rides, payments), endpoints for each, and a ride's state machine (requested → driver assigned → in progress → completed or cancelled). *(state machine explained in "### 2. Resource Design — The Foundation" above)*

**Rate limiting in an API gateway** — A front-door server counts each client's requests and rejects extra ones. The usual choice is the *token bucket* (allows bursts, then a steady rate). *(gateway explained in "### OpenAPI Specification — The Industry Standard"; algorithms in "### Rate Limiting Design" above)*

**Consumer-driven contract testing workflow** — Consumers record their expectations as pacts; the provider runs them in CI; a breaking change fails the provider's build before release. *(explained fully in "### 10. API Contract Testing" above)*

**N+1 problem and DataLoader** — N+1: one query for a list plus one per item. DataLoader batches the per-item lookups into one query. *(explained fully in "#### GraphQL" above)*

</details>

- Design the API for a ride-sharing service (Uber-like). Define the core resources, their endpoints, and state transitions for a ride.
- How would you implement rate limiting in an API gateway? What algorithm would you use and why?
- Walk through the consumer-driven contract testing workflow. How does it prevent breaking changes?
- What is the N+1 problem in GraphQL? How does DataLoader solve it?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal** — The most senior engineering level in this curriculum: sets technical direction across an entire organisation. *(role explained in "## Importance" above)*

**Standards for 50 microservices** — Decide conventions (naming, error format, versioning, pagination), tooling (OpenAPI templates, linters in CI, contract tests) and processes (design reviews, deprecation policy), and enforce them automatically rather than by memory. *(microservice explained in "## Importance"; standards in "## Principal Engineer Perspective" above)*

**"Returning different data than documented"** — The code drifted away from the spec, for example, a field renamed in code but not in the OpenAPI file. Prevent it by generating or validating responses against the spec in CI (schema validation) and with contract tests. *(explained in "### Lab: Break and Fix a REST API Contract" above)*

**Platform for external clients 5+ years / mobile app that cannot be forced to update** — Old app versions keep calling old APIs for years, so you need long-lived versions (such as pinned versions like Stripe's), clear deprecation windows and usage metrics. *(explained in "### 8. Versioning — Never Break Clients" and "### Stripe's API Design Principles" above)*

**Internal microservices that change frequently** — These can use faster-moving contracts (such as gRPC with generated types) because all callers can be updated together. *(explained in "#### gRPC" above)*

</details>

- Set API standards for an organization with 50 microservices. What conventions, tooling, and processes would you mandate? How would you enforce them?
- A client integration team reports that your API v1 is returning different data than documented in three fields. Diagnose how this could happen, and design a process to prevent it going forward.
- Design the API versioning strategy for a platform that must support external clients for 5+ years, internal microservices that change frequently, and a mobile app that cannot be forced to update.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's main points. Each bullet restates a lesson.

**Contract (expressive, stable, evolvable)** — The API's promise: rich enough to use, unchanging enough to trust, flexible enough to grow. *(explained fully in "## Importance" above)*

**REST** — Architectural constraints (stateless, cacheable, uniform interface), not simply HTTP and JSON. The practical subset is resource-oriented URLs, correct verbs, correct status codes and one consistent error format. *(explained fully in "### 1. REST — The Real Constraints" above)*

**HTTP verb semantics** — GET is safe and idempotent; PUT and DELETE are idempotent; POST is neither. Misuse breaks caching, retry safety and expectations. *(explained fully in "### 3. HTTP Verbs — The Full Semantics" above)*

**Idempotency keys with Redis SETNX + TTL, keyed by `clientId:idempotencyKey`** — Store the key atomically (only if absent) with an expiry, and prefix it by client so keys do not collide. *Note:* modern Redis does this with `SET key value NX EX seconds`; the old separate `SETNX` command is equivalent for the "only if absent" part. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Pagination: cursor-based, O(log N)** — Cursors stay fast on large data because an index lets the database jump straight to the spot; work grows only logarithmically (very slowly) with size. Offset suits small datasets or "jump to page". *(explained fully in "### 7. Pagination — Offset vs Cursor" above)*

**Versioning: v1 immediately, sunset with 12+ months' notice** — Start versioned, break only when unavoidable, retire old versions gradually while tracking usage. *(explained fully in "### 8. Versioning — Never Break Clients" above)*

**Error responses: RFC 7807, codes, field detail, traceId; never 200 for errors** — One standard error format with stable machine codes and a trace ID. *(explained fully in "### 6. Error Responses — The Contract for Failure" above)*

**REST vs GraphQL vs gRPC, "edge" and "internal"** — REST for public APIs; gRPC for internal service-to-service calls; GraphQL for complex frontend needs. The *edge* is the outer boundary where clients connect; the *internal* side is the services behind it. A gateway at the edge can translate REST/GraphQL into gRPC. *(explained in "### 9. REST vs GraphQL vs gRPC" subsections above)*

**OpenAPI + contract testing** — The machine-readable spec plus Pact tests enforce the contract: lint (automatic style checking) in CI and run Pact against every provider before merging. *(explained in "### OpenAPI Specification — The Industry Standard" and "### 10. API Contract Testing" above)*

</details>

API design is the discipline of making contracts that are expressive, stable, and evolvable:

- **REST** is a set of architectural constraints (stateless, cacheable, uniform interface), not just HTTP + JSON. The practical subset: resource-oriented URLs, correct HTTP verbs, correct status codes, consistent error schema.
- **HTTP verbs carry semantics:** GET (safe + idempotent), PUT/DELETE (idempotent), POST (neither). Misuse breaks caching, retry safety, and client expectations.
- **Idempotency keys** are required for all mutating operations that must not execute twice. Implement with Redis SETNX + TTL, keyed by `clientId:idempotencyKey`.
- **Pagination:** Cursor-based for large datasets (stable, O(log N)); offset for small datasets or "jump to page" UX.
- **Versioning:** Start at v1 immediately. Break only when unavoidable. Sunset with 12+ months notice. Track usage with metrics.
- **Error responses:** RFC 7807 format, machine-readable codes, field-level detail, traceId. Never return 200 for errors.
- **REST vs GraphQL vs gRPC:** REST for public APIs, gRPC for internal service-to-service, GraphQL for complex frontend data needs. Often combined: REST/GraphQL edge + gRPC internal.
- **OpenAPI + contract testing** = the enforcement mechanism for API contracts. Lint in CI, run Pact against every provider before merge.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each ✅ is something you should now be able to explain in your own words. If one feels shaky, re-read the section noted.

**The six REST constraints and the commonly violated ones** — Client-server, stateless, cacheable, uniform interface, layered system, optional code-on-demand; the ones most often broken are stateless, cacheable and HATEOAS. *(explained fully in "### 1. REST — The Real Constraints" above)*

**Safe, idempotent, and implications for retries** — Safe = no change; idempotent = repeat changes nothing more; idempotent operations can be retried without fear. *(explained fully in "### 3. HTTP Verbs — The Full Semantics" above)*

**End-to-end idempotency keys** — The client creates a key, the server stores it with the result, and a repeat gets the stored result. *(explained fully in "### 4. Idempotency — The Most Critical API Property" above)*

**Why cursor pagination is "mandatory" for large datasets** — Offset must scan and discard rows, so it slows down and shifts as data changes. *(explained fully in "### 7. Pagination — Offset vs Cursor" above)*

**"Physics-based reasoning"** — Choosing technology from real limits (size of messages, number of network trips, speed of parsing text vs binary) rather than fashion. For example gRPC's smaller binary messages and REST's cacheability follow from how data actually travels. *(compared in "### 9. REST vs GraphQL vs gRPC" subsections above)*

**Breaking change and how to version around it** — Anything that breaks existing clients; version the API and give migration time. *(explained fully in "### 8. Versioning — Never Break Clients" above)*

**Consumer-driven contract tests catch breakage before deployment** — The provider's build fails if a consumer's pact would break. *(explained fully in "### 10. API Contract Testing" above)*

</details>

- ✅ The six REST constraints and which ones are commonly violated
- ✅ HTTP verb semantics — safe, idempotent, and their implications for retries
- ✅ How idempotency keys work end-to-end (client generates, server stores, returns cached result)
- ✅ Why cursor pagination is mandatory for large dataset APIs
- ✅ When to use REST vs GraphQL vs gRPC — with physics-based reasoning
- ✅ What constitutes a breaking change and how to version around it
- ✅ How consumer-driven contract tests catch breaking changes before deployment

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 12 — SQL Databases at Scale** — The next chapter, about the most common place programs store data: relational databases. *(see below for each word)*

**Interface of a service** — The part other programs use: its API. This chapter taught how to design it.

**Data persistence layer** — The part of a system that saves data permanently (so it survives restarts). *Persistence* means data that lasts.

**Relational database** — A database that stores data in tables of rows and columns, with relationships between tables (orders linked to customers). It is queried with SQL. *(SQL and tables explained in "### 7. Pagination — Offset vs Cursor" above)*

**Transaction** — A group of database steps that succeed or fail together as one unit. *Analogy:* a bank transfer must both subtract from one account and add to another, or do neither.

**Isolation levels and anomalies** — When many transactions run at once, they may interfere (one reads half-finished data from another). *Isolation levels* are settings controlling how much they are kept apart, and *anomalies* are the specific strange results that can happen at weaker settings.

**PostgreSQL** — A popular open-source relational database. "Scaling from one instance to millions of users" means handling much more traffic than a single running copy can.

**Zero-downtime schema changes** — Changing the database's structure (adding a column, say) while the application keeps running, with no outage. *(schema and migrating explained in "## Why This Matters" above)*

**Storage engine theory (Chapter 7)** — The inner machinery of how databases lay data out on disk; Chapter 12 connects it to the realities of running SQL in production.

</details>

**Chapter 12 — SQL Databases at Scale.** You now know how to design the interfaces of services. Chapter 12 goes deep into the most common data persistence layer: relational databases. How do they handle transactions? What isolation levels exist and what anomalies do they prevent? How do you scale PostgreSQL from one instance to millions of users? What are the migration strategies for zero-downtime schema changes? This is where the storage engine theory from Chapter 7 meets the production realities of running SQL databases at scale.
