# Chapter 4 — DNS, HTTP & TLS

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 4. It builds on Chapter 3, but every term is explained again here so you can read it on its own.

**Difficulty rating (Intermediate → Advanced)** — A label that tells you how hard the chapter is. *Intermediate* means it assumes you know the basics and the new ideas need real effort. *Advanced* means it goes into fine detail that even many working programmers do not fully know. "Intermediate → Advanced" says the chapter starts at the first level and climbs to the second. Don't be discouraged: every term is explained from scratch in these boxes.

**Arrow (→)** — A symbol that means "leads to", "becomes" or "goes to". You will see it constantly in this chapter: "name → address" means "turn a name into an address", and "A → B" means "A is followed by B".

</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer** — A machine that stores information and follows precise written instructions to change it. Phones, laptops and the big machines that run websites are all computers.
- *Analogy:* a very fast clerk who does exactly what an instruction sheet says.

**Program** — A set of instructions that makes a computer do a job, such as a web browser or the code behind an online shop. A program that has been started and is working is said to be *running*.

**Network** — Computers connected by cables, Wi-Fi or fibre-optic lines so they can send each other messages. The *Internet* is one gigantic network made of many smaller networks joined together.
- *Analogy:* a postal system between houses: each letter takes time to arrive and occasionally gets lost.

**Client and server** — A *client* is the side that asks for something (your web browser, a phone app, or one program calling another). A *server* is the side that answers (a computer, or program, that waits for requests and replies to them).
- *Example:* your browser (client) asks a news website's server for today's front page; the server sends it back.

**Service** — A program running on a server that offers one specific capability to other programs, for example a "user service" that knows who your customers are, or a "payment service" that charges cards. Big applications are often built from many small services that call each other over a network.

**Distributed service / distributed system** — A system whose parts run on many different computers that cooperate over a network. The chapter says "every distributed service" meaning every one of these cooperating programs.

**Byte** — A small unit of data: 8 *bits* (a bit is a single 0 or 1). One byte can store one English letter or a number from 0 to 255. Files and messages are measured in bytes, and "a single byte" just means "any data at all, however small".

**Protocol** — An agreed set of rules for how two computers talk to each other: who speaks first, what the messages look like, and how to reply. Like human etiquette on a phone call ("Hello?" … "Hi, it's Sam" … "Goodbye").
- *Why it matters:* two programs written by different people can only cooperate if they follow the same protocol.

**Layer / application layer** — Network communication is split into stacked layers, each with one job. The lowest layers move raw signals and chunks of data; the *application layer* is the top layer, where the programs themselves talk in a language meaningful to them (like "give me user 42"). DNS, HTTP and TLS are described as "application-layer protocols" for that reason.
- *Analogy:* sending a parcel: the lowest layer is the delivery trucks, the top layer is the letter inside the envelope that the recipient actually reads.

**Business logic** — The code that implements the actual rules of your product (calculate a price, decide who gets a discount), as opposed to the plumbing that moves data around. The sentence means: before your own important code even starts, these three protocols have already done their work.

**IP address** — A number that identifies one computer on a network, like a street address for houses. Example: `10.0.1.50`.

**Domain name** — A human-friendly name such as `google.com` or `user-service.internal`, used instead of memorising IP addresses.

**DNS (Domain Name System)** — The Internet's phonebook. You give it a name, it gives back an IP address. Without it, every program would have to know the numeric address of every machine it wants to talk to.
- *Example:* looking up `example.com` returns something like `93.184.216.34`.

**HTTP (HyperText Transfer Protocol)** — The protocol for asking for things and getting answers: a client sends a *request* ("give me page X") and the server sends back a *response* (the page, or an error). It is the language of websites and of most APIs (programs calling programs).

**TLS (Transport Layer Security)** — The protocol that makes a connection private and trustworthy: it scrambles the data so eavesdroppers cannot read it, and proves you are talking to the real server. It is what puts the padlock in your browser and the "s" in `https://`.

**Encryption** — Scrambling data using a secret value (a *key*) so that only someone with the right key can unscramble it. *Securely* in this chapter means "encrypted and verified".

**Production** — The live system that real users and real money depend on, as opposed to a practice copy used for testing. A *production failure* or *outage* is when the live system breaks.

**Root cause / trace** — The *root cause* is the original reason a problem happened, not just its visible symptom. To *trace* a problem means to follow the chain of events backwards until you find that reason.

**"Must Know"** — The curriculum's highest importance rating: you should not skip this chapter.

</details>

**Must Know** — DNS, HTTP, and TLS are the three application-layer protocols that every distributed service speaks before a single byte of your business logic is executed. DNS is how services find each other. HTTP is how they communicate. TLS is how they communicate securely. Misunderstanding any of these causes production failures that look mysterious until you trace them to their root.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. Here it points to Chapter 3; the boxes in this chapter re-explain what you need.

**Computer network / IP address** — A set of connected computers; each is identified by an *IP address* (a number like `10.0.1.50`). *(explained fully in "Importance" above)*

**Packet** — Data sent over a network is chopped into small chunks called *packets*, each labelled with where it came from and where it is going, and each travelling on its own. The receiver reassembles them in order.
- *Analogy:* mailing a long book as many separate postcards, each numbered.
- *Example:* a 3,000-byte message might be sent as three 1,000-byte packets.

**Network layers** — The idea that network communication is organised as a stack, each layer using the one beneath it: (1) physical links moving signals, (2) IP, which addresses and routes packets, (3) the *transport* layer (TCP or UDP) which delivers data between programs, and (4) the *application* layer where protocols like HTTP live. Each layer ignores the details of the others.

**Port** — A number (0–65535) that picks one program on a computer, because one computer may run many network programs at once. An IP address is the building; the port is the apartment number. Written after a colon: `10.0.1.50:8080`. Port 443 is the usual port for secure web traffic, 80 for plain web traffic, 53 for DNS.

**TCP (Transmission Control Protocol)** — A transport protocol that gives programs a reliable, ordered stream of bytes: lost packets are re-sent, out-of-order packets are put back in order. Reliable, but it needs a setup step before any data flows.
- *Analogy:* a phone call (you establish it, then talk; if a word is garbled you ask for it again).

**UDP (User Datagram Protocol)** — A transport protocol that just fires off packets with no setup and no guarantee they arrive or arrive in order. Faster and simpler, but the program must cope with losses.
- *Analogy:* dropping postcards in a mailbox without tracking.

**Socket** — The programming handle for one end of a network conversation: the combination of an IP address and a port that a program opens in order to send and receive data.

**Connection** — A set-up, ongoing conversation between two programs (in TCP) with agreed state on both sides. Opening, using and closing it is the *connection lifecycle*.

**TCP three-way handshake** — The three-message opening ritual of TCP: the client sends SYN ("shall we talk?"), the server answers SYN-ACK ("yes, shall we?"), the client sends ACK ("yes"). Only then can data flow. It costs one round trip of waiting.
- *Why it matters:* this chapter keeps counting the time cost of such set-up steps.

</details>

Chapter 3 — Network Layers, TCP & UDP (sockets, TCP handshake, connection lifecycle)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to do after studying. Read the list as a checklist.

**Resolution (DNS resolution)** — The step-by-step process of turning a name like `api.example.com` into an IP address. *Resolve* is the verb ("to resolve a name").

**Resolver (recursive resolver)** — A DNS server whose job is to do the whole lookup on your behalf. You ask it once; it asks other servers, in turn, until it has the final answer, then returns it. "Recursive" means "keeps asking until finished".
- *Analogy:* a research assistant who phones several offices for you and reports only the final result.

**Root, TLD and authoritative nameservers** — DNS is a three-level chain of directory servers. The *root* servers know who is in charge of each ending of a name. A *TLD* (Top-Level Domain) server is in charge of one ending such as `.com` or `.org`. The *authoritative* server for a domain is the one that holds the official, final answer for that domain.
- *Analogy:* a country directory → a city directory → the specific building's reception desk.

**Cache / caching** — A saved copy of an earlier answer, kept close by so the next request for the same thing is instant instead of being fetched again. "Caching at each layer" means several places along the path each keep their own copy.
- *Analogy:* writing a friend's phone number on a sticky note instead of looking it up each time.

**TTL (Time To Live)** — How long (in seconds) a cached answer may be kept before it must be thrown away and re-fetched. After the TTL, the copy is "expired".
- *Example:* TTL=30 means "trust this answer for 30 seconds".

**Failure mode** — A particular way something can go wrong. Naming failure modes in advance helps you prevent them.
- *Example:* a cached address that is no longer correct is one failure mode of caching.

**Negative caching** — Remembering that a lookup *failed* ("this name does not exist") so the question isn't re-asked immediately. Useful for speed, harmful if the name is created a moment later.

**Load balancing** — Spreading incoming work across several identical servers so that none is overloaded. *DNS-based* load balancing does this by handing out different addresses.

**Service discovery** — How programs find out where other services currently live (their addresses), especially when machines come and go. DNS is one way to do it.

**HTTP versions (HTTP/1.0 → 1.1 → 2 → 3)** — HTTP has been rewritten several times, each version fixing the main weakness of the one before. The numbers are just version labels.

**Multiplexing** — Sending many separate conversations at once over one single connection by interleaving their pieces, like many cars sharing one motorway instead of each having its own road.

**HTTP header / header compression** — A *header* is a line of extra information (name: value) attached to a request or response, such as which language you prefer. They repeat a lot, so *header compression* shrinks them by sending repeated ones as short references.

**Server push** — A feature where the server sends files you haven't asked for yet because it guesses you'll need them.

**Trade-off** — Every benefit costs something; engineers weigh them. "Faster but uses more memory" is a trade-off.

**TLS 1.3 / handshake** — TLS has versions; 1.3 (2018) is the newest widely used. A *handshake* is the opening exchange in which the two sides agree on how to encrypt and check each other's identity before any real data is sent. *Step by step* means we walk through each message.

**mTLS (mutual TLS) vs one-way TLS** — In normal TLS only the server proves who it is. In *mutual* TLS both sides prove who they are. "mutual" = "both ways".

**Stale DNS** — Using an out-of-date DNS answer from a cache (the machine has moved but your copy still has the old address).
- *Analogy:* sending a letter to someone's old home address.

**Connection reuse** — Keeping a connection open and sending many requests over it instead of setting up a new connection each time, to avoid repeated set-up cost.

**Certificate and certificate expiry** — A *certificate* is a digital identity document that a server shows to prove who it is; like a passport, it has an end date. *Expiry* is that end date passing; after it, clients refuse to trust the server.

**HOL blocking (Head-Of-Line blocking)** — When one slow or lost item at the front of a queue holds up everything behind it, even items that are ready.
- *Analogy:* one customer with a complicated order stalling the entire supermarket queue.
- *Why it matters:* a lot of the HTTP history in this chapter is about reducing this problem.

</details>

By the end of this chapter you will be able to:

1. Describe the DNS resolution process end-to-end: recursive resolver → root → TLD → authoritative, with caching at each layer.
2. Explain DNS TTL, caching, negative caching, and the failure modes each introduces.
3. Describe DNS-based load balancing and service discovery — and their limitations.
4. Explain the evolution HTTP/1.0 → HTTP/1.1 → HTTP/2 → HTTP/3 and the specific problem each version solved.
5. Explain HTTP/2 multiplexing, header compression, and server push — and their trade-offs.
6. Describe what happens during a TLS 1.3 handshake step by step.
7. Explain mTLS (mutual TLS) — what it provides and how it differs from one-way TLS.
8. Connect all three protocols to distributed systems failure modes: stale DNS, connection reuse under TLS, certificate expiry, HTTP/2 HOL blocking.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service A / Service B** — Placeholder names for two programs where A is the caller (client) and B is the one being called. *(service explained fully in "Importance" above)*

**Lookup** — Asking a directory for information. A *DNS lookup* is asking DNS for the IP address of a name. *(DNS explained in "Importance" above)*

**Arrows in the diagram (──▶)** — Just drawing characters meaning "then" or "goes to". The line reads: A looks up B's address → opens a TCP connection → sets up TLS → sends the HTTP request to B.

**TCP handshake / TLS handshake** — The opening exchanges that set up a TCP connection and a TLS secure channel. *(TCP in "Prerequisites" above, TLS in "Importance" above)*

**Latency** — The time something takes from start to finish, such as the delay before a reply arrives. Low latency = fast response. Measured in seconds, milliseconds (ms, thousandths of a second) or microseconds (µs, millionths).

**RTT (Round-Trip Time)** — How long a message takes to travel to the other computer and the reply to come back. If the RTT is 0.3 ms, every question-and-answer step costs at least 0.3 ms. "Extra RTTs" means extra waiting caused by extra back-and-forth steps.
- *Example:* a handshake needing 2 round trips with a 50 ms RTT costs 100 ms before any real data moves.

**Caching behaviour / failure modes** — How each protocol keeps saved copies, and the specific ways it can go wrong. *(explained fully in "Learning Objectives" above)*

**Pod / Kubernetes** — *Kubernetes* is software that starts, stops and supervises many programs across many machines. A *pod* is its smallest unit: one running copy of a program (or a small group of programs). When you deploy a new version, Kubernetes starts new pods and stops old ones, and each pod may get a new IP address.

**Deployment** — Releasing a new version of a program to production.

**Healthy** — A pod or server that passes its checks (it is up and answering correctly) and is ready to receive traffic.

**Stale traffic** — Requests that still go to the old, wrong destination because callers have cached out-of-date information. *(stale explained in "Learning Objectives" above)*

**HOL blocking on packet loss** — With HTTP/2, one lost packet can pause every conversation on the connection until it is re-sent. *(HOL explained in "Learning Objectives"; packets in "Prerequisites")*

**Zero-downtime / certificate rotation** — *Zero-downtime* means doing a change with no interruption for users. *Certificate rotation* means replacing a certificate that is about to expire with a fresh one, ideally without anyone noticing.

**mTLS / overkill** — Mutual TLS gives strong guarantees but needs extra work; "overkill" means using more machinery than needed. *(mTLS in "Learning Objectives" above)*

**Principal Engineer** — A very senior engineer, responsible for the design of large systems and for deciding trade-offs across teams.

</details>

Every time Service A calls Service B:

```
Service A ──DNS lookup──▶ IP of B ──TCP handshake──▶ ──TLS handshake──▶ ──HTTP request──▶ Service B
```

Three protocols, each with its own latency cost, failure modes, and caching behaviour. A Principal Engineer who understands all three can:

- Explain why a deployment causes 30 seconds of stale traffic even after new pods are healthy (DNS TTL)
- Explain why inter-service latency jumped after enabling TLS (extra RTTs for handshake)
- Explain why some requests are slower than others after migrating to HTTP/2 (HOL blocking on packet loss)
- Design zero-downtime certificate rotation
- Know exactly when mTLS is necessary vs overkill

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict how it behaves. This box is the one-paragraph picture for the whole chapter.

**Name → address mapping** — DNS "maps" names to addresses: it holds a table (name on the left, address on the right) and looks things up. *(DNS explained in "Importance" above)*

**Request-response conversation** — The pattern where one side asks (request) and the other answers (response), one exchange at a time. HTTP is built on this. *(HTTP in "Importance" above)*

**Cost** — Anything that consumes time or resources. The three costs named are: DNS resolution time, HTTP *overhead* (extra bytes and steps that carry no business data, like headers), and the TLS handshake's round trips.

**Caching mechanism** — The way each protocol decides how long copies may be kept: DNS uses TTL; HTTP uses *cache headers* (instructions in the response such as "keep this for an hour"); TLS uses *session resumption* (remembering a previous secure session so the full handshake can be skipped). *(cache and TTL in "Learning Objectives" above)*

**Failure modes** — Stale DNS (old address cached), *protocol version mismatch* (client and server speak different versions and cannot agree), and certificate expiry. *(failure mode and certificate in "Learning Objectives" above)*

**Layer (of the stack)** — Each of DNS, HTTP, TLS is a layer with its own costs and risks; knowing each lets you design services that are *fast* (low latency), *reliable* (keep working despite faults) and *secure* (protected from eavesdroppers and impostors).

</details>

> **DNS maps names to addresses. HTTP structures request-response conversations. TLS secures them. Each has a cost (DNS resolution time, HTTP overhead, TLS handshake RTTs), a caching mechanism (DNS TTL, HTTP cache headers, TLS session resumption), and failure modes (stale DNS, protocol version mismatch, certificate expiry). Knowing the cost and failure mode of each layer lets you design services that are fast, reliable, and secure.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Phonebook analogy** — A phonebook turns a person's name into a number you can dial. DNS turns a service name into an IP address you can connect to. *(DNS explained in "Importance" above)*

**`user-service`** — A made-up name for a service that handles user accounts. Used as the running example name in the chapter.

**Resolver cache / OS resolver** — The *OS* (operating system, e.g. Linux or Windows, the master program that manages the computer) keeps a small cache of recent DNS answers, so repeated lookups cost nothing. The part of the OS doing lookups is the *resolver*. *(cache in "Learning Objectives" above)*

**Distributed, cached at multiple levels** — The "phonebook" is not in one place; thousands of servers hold pieces of it, and many machines in between keep copies. Updates therefore spread slowly, limited by the TTL. *(TTL in "Learning Objectives" above)*

**IP (new IP)** — If the service moves to a different machine, it gets a new IP address; callers holding the old address will fail until their copy expires.

**Conversation format** — HTTP is a *format* (a fixed structure) for messages, like the standard layout of a business letter.

**`GET /users/42 HTTP/1.1`** — The first line of a request. `GET` is the *method* (the verb: "fetch"). `/users/42` is the *path* (what you want: user number 42). `HTTP/1.1` is the protocol version.

**`HTTP/1.1 200 OK`** — The first line of a reply: the version, then a numeric *status code* (200 means success) and a short label.

**One-at-a-time → pipelining → multiplexing** — The history of how HTTP sends requests. *One-at-a-time*: wait for each reply before asking the next question. *Pipelining* (HTTP/1.1): send several questions without waiting, but replies must return in order. *Multiplexing* (HTTP/2): questions and answers interleave freely over one connection. *(multiplexing in "Learning Objectives" above)*

**Transport-layer blocking** — Delay caused by the layer below HTTP (TCP) which forces everything to wait when one packet is lost. HTTP/3 avoids this. *(HOL blocking in "Learning Objectives" above)*

**Sealed envelope analogy** — TLS is like putting a letter in a sealed envelope: outsiders can see that you are sending something but not what is inside, and a seal proves it wasn't opened.

**Secret key** — A secret value shared by only the two parties, used to scramble and unscramble messages. *(encryption in "Importance" above)*

**Round trips / session resumption** — Setting up the seal takes one or two round trips (see *RTT* in "Why This Matters"). *Session resumption* means remembering the agreement from a previous visit so the next connection can skip most of the setup.

</details>

**DNS** is a phonebook. When you call `user-service`, you look up its address. The phonebook has a local cache (your system's resolver cache). The phonebook itself is distributed across many servers, cached at multiple levels, and updated with delays (TTL). If `user-service` moves to a new IP, it takes up to TTL seconds for all callers to learn the new address.

**HTTP** is a conversation format. It defines how you ask ("GET /users/42 HTTP/1.1") and how the other party responds ("HTTP/1.1 200 OK"). Over the years, the conversation format was optimised: from one-at-a-time (HTTP/1.0) to pipelining (HTTP/1.1) to multiplexing (HTTP/2) to multiplexing without transport-layer blocking (HTTP/3).

**TLS** is the sealed envelope. Before the conversation begins, you and the remote party agree on a secret key so no one else can read your messages. Establishing the seal (handshake) takes one or two round trips. Once established, it is reused (session resumption) to avoid paying that cost on every connection.

---

## Visual Explanation

### DNS Resolution Path

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Application** — The program making the request, e.g. your service or browser.

**Stub resolver** — A tiny DNS helper built into the OS. It doesn't do the full search itself; it simply forwards the question to a proper *recursive resolver* and returns the answer. ("Stub" = a minimal version.)

**`/etc/hosts`** — A plain text file on Linux and macOS (the path means: folder `etc`, file `hosts`) containing hand-written name-to-address pairs. It is checked first, so entries here override DNS.
- *Example:* a line `127.0.0.1 myapp.local` makes `myapp.local` mean "this very computer".

**Local resolver cache** — The OS's saved answers from recent lookups. *(cache explained in "Learning Objectives" above)*

**Recursive resolver (`10.0.0.1`)** — The DNS server that does the real searching. `10.0.0.1` is just its IP address in this example. Such addresses starting with `10.` are *private*: they work only inside a company or cloud network, not on the public Internet. *(resolver explained in "Learning Objectives" above)*

**Root nameserver / TLD nameserver / authoritative NS** — The three directory levels. *Nameserver* means DNS server; *NS* is its abbreviation. `.internal` is a made-up TLD used for private company names. *(explained in "Learning Objectives" above)*

**`TTL=30s`** — The answer may be cached for 30 seconds ("s" = seconds). *(TTL in "Learning Objectives" above)*

**The indented arrows (↓, →)** — Reading guide: ↓ means "next step"; `→  not found` means "the result was: not found" so the search continues.

**`10.0.1.50:8080`** — IP address `10.0.1.50`, port `8080`. *(port in "Prerequisites" above)*

**Opens TCP connection** — After the address is known, the application builds the TCP connection described in "Prerequisites".

</details>

```
Application asks: "What is the IP of user-service.internal?"
    ↓
OS stub resolver checks /etc/hosts  →  not found
    ↓
OS stub resolver checks local resolver cache  →  not found (first time)
    ↓
Recursive resolver (10.0.0.1, your DNS server):
    ↓
  → Checks its own cache  →  not found
  → Queries root nameserver: "Who handles .internal?"
  → Root: "Ask the .internal TLD nameserver at 192.168.0.1"
  → Queries .internal TLD: "Who handles user-service.internal?"
  → TLD: "Ask the authoritative NS at 192.168.0.10"
  → Queries authoritative NS: "What is user-service.internal?"
  → Authoritative NS: "10.0.1.50, TTL=30s"
    ↓
Recursive resolver caches result (30s)
    ↓
Returns 10.0.1.50 to stub resolver
    ↓
OS caches result (up to TTL)
    ↓
Application receives 10.0.1.50
    ↓
Opens TCP connection to 10.0.1.50:8080
```

### HTTP Version Timeline

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Version timeline** — A list of HTTP versions with the year each appeared, the problem it solved (**Solved**) and the problem left over (**Problem**). Each version fixes the previous one's main weakness.

**Persistent connection** — A connection kept open after a response so more requests can use it, rather than closing it after each answer. *(connection reuse in "Learning Objectives" above)*

**Pipelining / head-of-line blocking (responses must be ordered)** — Sending several requests at once but receiving replies strictly in order; if the first reply is slow, the later ones wait. *(HOL blocking in "Learning Objectives" above)*

**Headers not compressed** — HTTP/1.1 sends the same text headers over and over in full. *(header compression in "Learning Objectives" above)*

**Multiplexing / streams** — HTTP/2 splits a connection into numbered *streams*, each one request-response pair, sharing one connection. *(multiplexing in "Learning Objectives" above)*

**HPACK** — The specific header-compression scheme used by HTTP/2 (explained in the "HTTP/2" part of the Core Concepts).

**TCP head-of-line blocking (one lost packet stalls all streams)** — TCP delivers data in strict order. If a packet goes missing, TCP holds back everything after it until the missing one is re-sent — including data belonging to *other* streams. *(packet in "Prerequisites" above)*

**QUIC** — A newer transport protocol, built on UDP, which handles each stream independently and has encryption built in. HTTP/3 runs on it. *(UDP in "Prerequisites" above)*

**0-RTT resumption** — Re-connecting to a server you have talked to before and sending data in the very first message, with no round-trip wait. *(RTT in "Why This Matters" above)*

**Years (1996, 1997, 2015, 2022)** — When each version was published as a standard.

</details>

```
HTTP/1.0  (1996)
  ↓  Problem: one request per connection (connection closed after each response)
  ↓
HTTP/1.1  (1997)
  ↓  Solved: persistent connections, pipelining
  ↓  Problem: head-of-line blocking (responses must be ordered), headers not compressed
  ↓
HTTP/2    (2015)
  ↓  Solved: multiplexing (multiple requests over one connection), HPACK header compression
  ↓  Problem: TCP head-of-line blocking (one lost packet stalls all streams)
  ↓
HTTP/3    (2022)
     Solved: runs over QUIC (UDP) — no TCP HOL blocking, 0-RTT resumption
```

---

## Core Concepts

### 1. DNS — The Domain Name System

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**DNS (Domain Name System)** — The Internet's phonebook: turns a name like `user-service.internal` into an IP address such as `10.0.1.50`. *(explained fully in "Importance" above)*

**Database** — An organised collection of stored information that can be searched quickly. DNS is described as a database because it stores entries (name → data) and answers questions about them.

**Globally distributed** — Not stored in one place: copies and pieces are spread over servers all around the world. No single machine holds all of DNS, so none can bring it all down.

**Hierarchical** — Organised as a tree with levels, like folders inside folders, or country → city → street → house. Each level is responsible only for the level just below it.

**Eventually consistent** — When something changes, not every copy updates at the same moment; they all *eventually* agree, after some delay (here, bounded by the TTL). In the meantime, different users may see different answers.
- *Analogy:* a new phone number printed in a new phonebook edition: for a while, old editions are still in circulation.

**Resource record** — One entry in DNS: it says "for this name, here is a piece of information of this type". The "type" tells you what the data is (an IP address, a mail server, etc.).

**IPv4 / IPv6** — Two generations of IP addresses. *IPv4* addresses are four numbers 0–255 separated by dots (`10.0.1.50`), and the world is running out of them. *IPv6* addresses are much longer, written in hexadecimal (digits 0–9 and letters a–f) with colons, like `2001:db8::1` (the `::` is shorthand for a run of zeros).

**▸ The hierarchy (the tree diagram)**

**Root (`.`)** — The very top of the DNS tree, written as a single dot. It doesn't have a visible name; it just knows which servers handle each ending (`com`, `io`, …).

**"13 root server clusters, operated by ICANN/various"** — There are 13 named root server addresses (A to M), each run as a *cluster* (a group of machines acting as one, with many physical copies around the world). *ICANN* is the non-profit organisation that coordinates Internet names and numbers; other organisations operate individual root servers.

**TLD (Top-Level Domain)** — The last part of a name: `com`, `org`, `io`. `google.com.` and `github.com.` sit under `com.`.

**Domain / subdomain / label** — Each dot-separated piece of a name is a *label*. In `api.user-service.prod.internal.`, the labels are `api`, `user-service`, `prod`, `internal`. Names are *subdivisions* of the part to their right: `api` belongs to `user-service`, which belongs to `prod`, which belongs to `internal`.

**Trailing dot / FQDN (Fully Qualified Domain Name)** — A name written all the way to the root, ending with a dot, e.g. `google.com.`. It is complete and unambiguous (nothing will be added to the end of it).

**Private TLD (`internal`, `cluster.local`)** — Endings that work only inside a company or Kubernetes cluster and are not on the public Internet. The tree symbols `├──` and `└──` are just drawing characters showing "this is a child of that".

**Read right-to-left** — To look a name up, DNS starts from the rightmost label (the root, then `internal`, then `prod`…) and works leftwards, narrowing down at each step.

**▸ Resource record types**

**Record format: `user-service.internal. 30 IN A 10.0.1.50`** — Read as: name, TTL in seconds (30), class `IN` (*Internet*, the only class used in practice), type (`A`), and the data (the IP address).

**A record** — Maps a name to an IPv4 address. **AAAA record** ("quad-A") — same, but for an IPv6 address.

**CNAME (Canonical NAME)** — An alias: "this name is just another name for that one". `api.internal` → CNAME → `user-service.internal` means "ask for `user-service.internal` instead".

**MX (Mail eXchanger)** — Says which server receives email for a domain. The number (10) is a *priority*: lower numbers are tried first.

**SRV (Service)** — Says *where* a service lives: the machine **and** the port. The fields `0 0 8080 host.internal.` are priority, weight (how to share between several targets), port, and host.

**TXT** — Free-form text attached to a name. Used to prove you own a domain, and for email security systems *SPF* (a list of servers allowed to send mail for a domain) and *DKIM* (a digital signature on emails).

**NS (NameServer)** — Says which servers are in charge of a zone; this passing of responsibility is called *delegation*. A *zone* is the part of the DNS tree managed by one organisation.

**SOA (Start Of Authority)** — Administrative information about a zone: a *serial* number (version of the zone data), how often secondary servers should *refresh* their copy, how long to *retry* after a failure, when the data *expires*, and the *minimum TTL* (used for negative caching).

**PTR (PoinTeR) / reverse DNS** — The opposite direction: IP address → name. The special name `50.1.0.10.in-addr.arpa.` is the IP `10.0.1.50` written backwards plus a fixed ending.

**▸ TTL**

**TTL trade-offs table** — *Low TTL* (5–30 s): changes spread quickly (*fast failover* = switching to a backup rapidly when something breaks) but every client re-asks often, so *query volume* (number of DNS questions per second) and server load rise. *High TTL* (300–3600 s): few queries, but changes spread slowly. *Dynamic environments* (Kubernetes, *auto-scaling* = automatically adding or removing servers as demand changes) need short TTLs because addresses keep changing.

**CoreDNS** — The DNS server software that Kubernetes runs inside the cluster so that services can find each other by name.

**Service (Kubernetes)** — A stable name and address in front of a changing group of pods. *(Kubernetes and pod in "Why This Matters" above)*

**Service discovery** — Finding where services currently live. *(explained in "Learning Objectives" above)*

**▸ DNS caching layers**

**Caching layers** — Several independent places each keep a copy of the answer, so a change must wait for the slowest one: (1) the application's own runtime, (2) the OS, (3) CoreDNS in the cluster, (4) the upstream resolver.

**JVM / Java** — *Java* is a very widely used programming language; the *JVM* (Java Virtual Machine) is the program that runs Java programs. Many company back-end services are written in Java.

**Go** — Another programming language, popular for network services.

**Runtime** — The support machinery bundled with a language that runs your program; here it keeps its own DNS cache.

**`InetAddress.getByName()`** — The Java function that turns a host name into an IP address (`InetAddress` is the Java type for an address; `getByName` = "get by name"). It caches successful answers.

**`net.DefaultResolver`** — The standard DNS lookup component in Go's `net` library.

**nscd / systemd-resolved** — Background programs on Linux that act as the OS-level DNS cache. *systemd* is the standard Linux service manager; `systemd-resolved` is its DNS component.

**Positive vs negative cache** — A *positive* cache remembers successful answers; a *negative* one remembers "does not exist". CoreDNS defaults: 30 s and 5 s.

**Upstream recursive resolver (your cloud DNS)** — The next DNS server further "up" the chain, usually run by your cloud provider (AWS, Google Cloud…).

**`networkaddress.cache.ttl = -1`** — A Java security property (a configuration setting, written as `name = value`). `-1` means "cache forever". In `java.security` (a config file), setting it to `30` means 30 seconds. Also `-Dsun.net.inetaddr.ttl=30` is the same thing passed on the command line. *Note:* newer Java versions default to a finite cache (about 30 s) unless a security manager is installed; the "forever" behaviour applies to certain older versions/configurations, so check your version.

**DNS-aware HTTP client** — A library for making web requests that re-checks DNS periodically instead of trusting a cached address forever.

**▸ Negative caching**

**NXDOMAIN** — The DNS answer "Non-eXistent DOMAIN": this name does not exist. Caching this answer is *negative caching*. *(explained in "Learning Objectives" above)*

**Negative TTL** — How long that "does not exist" is remembered, taken from the SOA record's *minimum* field.

**Production implication** — If a service starts before the DNS record is created, it learns "doesn't exist" and keeps believing it for up to 30–60 s, even after the record appears.

**▸ DNS-based load balancing**

**Multiple A records** — Several IP addresses listed under one name; the resolver returns all of them.

**Round-robin DNS** — Rotating the order of the list each time so different clients tend to pick different first addresses, spreading load.

**Health checking** — Automatically testing whether a server is working, and not sending traffic to broken ones. DNS doesn't do this.

**Sticky sessions** — Sending the same user to the same server every time (useful when the server remembers things about that user). DNS cannot guarantee that.

**Weighted routing** — Sending more traffic to bigger servers and less to smaller ones.

**L4 / L7 load balancers** — Dedicated devices or programs that spread traffic. *L4* works at the transport layer (looks at IP and port only); *L7* works at the application layer (can read HTTP details such as the URL). *(layers in "Prerequisites" above)*

**GeoDNS** — Giving different answers to different locations so people connect to a nearby data centre.

**Coarse-grained** — Crude, not precise: DNS can steer traffic only roughly. The opposite is *fine-grained*.

**▸ DNS in Kubernetes**

**Service object / ClusterIP** — A Kubernetes *Service* gives a stable address (the *ClusterIP*, an IP that only exists inside the cluster) to a set of pods. Its DNS name looks like `my-service.my-namespace.svc.cluster.local`: service name, *namespace* (a named group/folder used to separate projects), `svc`, then the cluster's domain.

**Hard-coded IPs** — Typing addresses directly into code or config; breaks when addresses change.

**`resolv.conf` / `kube-dns`** — `resolv.conf` is the Linux file that tells a machine which DNS server to ask and which search domains to use. Pods are configured to point it at `kube-dns` (the name of the DNS service; CoreDNS actually serves it).

**Search domains** — A list of suffixes appended to short names. Typing `my-service` makes the resolver try `my-service.my-namespace.svc.cluster.local`, then other suffixes, each as a separate DNS query. *Query amplification* means one lookup turning into several queries; at high load this can overwhelm CoreDNS.

**`ndots:5`** — A resolver setting: if a name has fewer than 5 dots, treat it as "probably short" and try the search suffixes first. `ndots:2` lowers the threshold so fewer extra queries happen. A name with a trailing dot (a FQDN) skips the suffixes entirely.

**"External" lookup** — The last attempt, with no suffix added, goes out to the real Internet DNS.

</details>

The DNS is a globally distributed, hierarchical, eventually consistent database that maps domain names to resource records (most commonly: names to IP addresses).

#### The Hierarchy

```
.                     (root — 13 root server clusters, operated by ICANN/various)
├── com.
│   ├── google.com.
│   └── github.com.
├── io.
│   └── kubernetes.io.
├── internal.         (private TLD, used in Kubernetes: .cluster.local)
└── ...
```

Every DNS name is read right-to-left up the hierarchy. `api.user-service.prod.internal.` → root → `.internal` → `.prod` → `.user-service` → `api`.

#### Resource Record Types

| Type | Purpose | Example |
|------|---------|---------|
| A | IPv4 address | `user-service.internal. 30 IN A 10.0.1.50` |
| AAAA | IPv6 address | `user-service.internal. 30 IN AAAA 2001:db8::1` |
| CNAME | Alias (canonical name) | `api.internal. 60 IN CNAME user-service.internal.` |
| MX | Mail exchanger | `example.com. 3600 IN MX 10 mail.example.com.` |
| SRV | Service location (host + port) | `_http._tcp.user-service. 30 IN SRV 0 0 8080 host.internal.` |
| TXT | Arbitrary text | Used for domain verification, SPF, DKIM |
| NS | Nameserver delegation | `internal. IN NS ns1.internal.` |
| SOA | Start of authority | Zone metadata: serial, refresh, retry, expire, minimum TTL |
| PTR | Reverse DNS (IP → name) | `50.1.0.10.in-addr.arpa. IN PTR user-service.internal.` |

#### TTL — Time To Live

Every DNS record has a **TTL** (in seconds). Caches at every level (OS resolver, recursive resolver, load balancer) must discard the record after TTL seconds and re-query.

**TTL trade-offs:**

| Low TTL (5–30s) | High TTL (300–3600s) |
|----------------|---------------------|
| Fast failover (new IP takes effect in seconds) | Slow failover |
| High DNS query volume (every 5–30s per client) | Low DNS query volume |
| Higher DNS infrastructure load | Lower DNS load |
| Better for dynamic environments (Kubernetes, auto-scaling) | Better for stable, long-lived infrastructure |

**Kubernetes DNS TTL:** CoreDNS (Kubernetes' default DNS) returns very short TTLs (5–30 seconds) for service A records. This allows rapid service discovery updates when pods are added or removed.

#### DNS Caching Layers

```
Request for "user-service.internal":

1. Application JVM / Go runtime DNS cache:
   Java: InetAddress.getByName() caches forever by default!
   Go:   caches for 30s by default (net.DefaultResolver)
   
2. OS resolver cache (nscd, systemd-resolved):
   Respects TTL (usually)
   
3. Kubernetes CoreDNS cache:
   Default: 30s positive, 5s negative
   
4. Upstream recursive resolver (your cloud DNS):
   Respects TTL from authoritative NS
```

**Java's DNS caching is a classic trap:** By default in many JVM versions, a successful DNS lookup is cached forever (`networkaddress.cache.ttl = -1`). A pod restart changing the IP of a service never propagates to a running JVM. Fix: set `networkaddress.cache.ttl=30` in `java.security` or use a DNS-aware HTTP client that re-resolves periodically.

#### Negative Caching (NXDOMAIN)

When a DNS name doesn't exist, the resolver returns `NXDOMAIN` — and **caches that negative result** for the negative TTL (from the SOA record's minimum field, often 30–60 seconds).

**Production implication:** If Service A starts before its DNS record is created, it caches NXDOMAIN. Even after the DNS record is added, Service A won't see it for up to the negative TTL. Symptom: service appears broken for 30–60 seconds after deployment even though DNS is correct.

#### DNS-Based Load Balancing

Multiple A records for the same name:
```
user-service.internal.  30  IN  A  10.0.1.50
user-service.internal.  30  IN  A  10.0.1.51
user-service.internal.  30  IN  A  10.0.1.52
```

The resolver returns all three IPs (possibly in different order each time — round-robin DNS). The client picks one (usually the first).

**Limitations of DNS load balancing:**
- No health checking — DNS returns all IPs regardless of whether instances are healthy
- Poor distribution — clients that cache the first IP will always use it until TTL expires
- No sticky sessions — a client may get a different IP on each new connection
- No weighted routing based on real-time load

This is why real load balancers (L4/L7) exist. DNS LB is only used as a coarse-grained geographic routing mechanism (GeoDNS) or as a first-hop redirect to regional load balancers.

#### DNS in Kubernetes

Kubernetes uses DNS for service discovery. Every Service object gets a DNS entry:

```
my-service.my-namespace.svc.cluster.local → ClusterIP of the Service
```

Pods are configured with `resolv.conf` pointing to `kube-dns` (CoreDNS). DNS resolution allows services to find each other by name without hard-coded IPs.

**Search domains:** Kubernetes configures search domains so `my-service` resolves to `my-service.my-namespace.svc.cluster.local` without the full name. Each suffix is tried in order — generating multiple DNS queries per lookup. Under high load, this DNS query amplification can overwhelm CoreDNS.

**ndots setting:** By default, Kubernetes sets `ndots:5` — names with fewer than 5 dots trigger search domain expansion. `api.user-service` has 1 dot → tries `api.user-service.my-namespace.svc.cluster.local` → `api.user-service.svc.cluster.local` → `api.user-service.cluster.local` → `api.user-service` (external). Generates 4 DNS queries for one lookup. Fix: use FQDN (`my-service.my-namespace.svc.cluster.local.` with trailing dot) or set `ndots:2`.

---

### 2. HTTP — HyperText Transfer Protocol

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HTTP** — The request-response protocol of the web. *(explained in "Importance" above)*

**Client / server / request / response** — The client sends a request, the server sends back a response. *(client and server in "Importance" above)*

**Hypertext** — Text containing links to other documents; this is the "HT" that gave HTTP its name.

**Round trip (RTT)** — One trip to the server and back. *(explained in "Why This Matters" above)*

**Connection (TCP) / handshake** — HTTP normally rides on a TCP connection; opening one costs 1 RTT of handshake. *(explained in "Prerequisites" above)*

**Catastrophic at scale** — Harmless for a few requests but ruinous at millions: paying a round trip for every single request wastes enormous time.

**Host header / virtual hosting** — A line in the request saying which website name you want (`Host: example.com`). It lets one server (one IP address) host many different websites (*virtual hosts*). It is essential for *shared hosting* (many sites on one machine), *CDNs* (Content Delivery Networks: worldwide networks of servers that serve copies of websites from nearby), and *ingress controllers* (the Kubernetes component that receives outside web traffic and sends it to the right service).

**HTTP request in the sample** — `GET /index.html HTTP/1.0` asks for a page; `Connection: close` says "close the connection after answering"; the reply `HTTP/1.0 200 OK` includes `Content-Length: 1234` (the size of the body in bytes) and `[body]` (the actual content). *Header* = one `Name: value` line.

**Cost per request: 1 RTT + 1 RTT = 2 RTTs minimum** — One round trip to set up TCP plus one to send the request and receive the answer.

**Keep-alive / persistent connection** — Leaving the connection open after a response so the next request can reuse it ("no new handshake"). `Connection: keep-alive` asks for this; `Keep-Alive: timeout=5, max=100` means "keep it open for 5 s of idleness or 100 requests, whichever comes first".

**Pipelining** — Sending several requests without waiting for each reply. Replies must come back in order. Rarely used in practice.

**Head-of-line blocking** — A slow first response holds up the others behind it. *(explained in "Learning Objectives" above)* Browsers worked around this by opening 6 parallel connections per website, each costing its own set-up.

**ASCII text headers** — *ASCII* is the old standard that gives each English letter, digit and symbol a number. "Uncompressed ASCII" means headers are plain readable text sent in full each time. Typical headers: *User-Agent* (which browser/program you are), *Cookie* (small data the site asked the browser to store, e.g. a login), *Accept* (what formats you can read), *Authorization* (your login credential).

**HTTP/2** — A rewrite of HTTP that is binary rather than text and carries many conversations over one connection.

**Binary protocol / binary framing / frame** — *Binary* means the messages are raw bytes designed for computers, not readable text. HTTP/2 chops everything into **frames**: small labelled pieces. Each frame has a *length*, a *type* (HEADERS carries headers, DATA carries body bytes, SETTINGS agrees on configuration, PING checks the connection is alive, GOAWAY announces shutdown), *flags* (small on/off switches), a *stream identifier* and the *payload* (the actual content). "(24 bits)", "(8b)", "(31 bits)" say how many bits each field occupies; a bit is a 0 or 1, so 24 bits can count up to about 16 million.

**Stream / multiplexing** — A *stream* is one request-response exchange inside the connection, numbered by its stream ID. Client-started streams use odd numbers (1, 3, 5…), server-started use even. All the streams' frames are interleaved ("in flight simultaneously, on the wire" — *the wire* meaning the network). *(multiplexing in "Learning Objectives" above)*

**`GET /api/users`, `POST /api/events`** — Example requests. `POST` sends data to the server (to create something); `/api/...` is a conventional path prefix for an *API* (Application Programming Interface: a way for programs to ask other programs for things).

**HPACK** — HTTP/2's header compression. It has: a *static table* (a built-in list of 61 very common headers, each replaced by a tiny index number; headers starting with `:` such as `:method` and `:status` are *pseudo-headers* carrying the verb and result); a *dynamic table* (headers seen earlier on this connection, added to a list and then referred to by number); and *Huffman encoding* (a way of writing common letters with fewer bits). Result: 500+ bytes shrink to roughly 10–50. `content-type: application/json` says the body is *JSON*, a common text format for structured data.

**Server push** — The server sending files before they are asked for. *Cache digests* would have let the browser tell the server what it already has; they were never *standardised* (made an official agreed specification), so push wastes bandwidth and is mostly deprecated (officially discouraged; may be removed). HTTP/3 dropped it. *Note:* strictly, the HTTP/3 specification still defines a push mechanism; it is the browsers (Chrome, then others) that removed support, so in practice push is gone either way.

**Stream prioritization** — Clients may mark some streams as more important (weights) or dependent on others (e.g. CSS, the file that styles a page, before images). Mostly used by browsers.

**TCP-level HOL blocking** — If one TCP segment (a unit of TCP data) is lost, every HTTP/2 stream on the connection waits until it is re-sent (*retransmitted*). At *1% packet loss* (about one packet in a hundred dropped) this can erase HTTP/2's benefit.

**Single point of failure** — One thing whose breakage breaks everything. With one connection carrying all streams, losing it kills every in-flight request.

**RST / timeout** — *RST* (reset) is a TCP message that abruptly kills a connection. A *timeout* is giving up after waiting too long. Either one drops all streams at once.

**▸ HTTP request structure**

**`METHOD /path?query HTTP/version\r\n`** — The layout of the first line. The *path* names the thing wanted; the *query* (after `?`) holds extra parameters such as `?page=2`. `\r\n` is "carriage return + line feed", two invisible characters that mark the end of a line; a blank line (just `\r\n`) separates the headers from the optional *body*.

**HTTP methods** — The verb of a request. GET: retrieve; HEAD: retrieve only headers; OPTIONS: ask what is allowed; PUT: replace the thing entirely; DELETE: remove it; POST: create or trigger an action; PATCH: change part of it. A *resource* is the thing being addressed (a user, an order).

**Safe** — A method that does not change anything on the server.

**Idempotent** — Doing it once or many times has the same effect.
- *Example:* "set my profile name to Ana" is idempotent. "Add $10 to my account" is not: doing it twice adds $20.

**Has Body** — Whether the request carries a data payload (a body).

**Retry / idempotency key** — A *retry* is sending the request again after a failure. Retrying a non-idempotent request (like POST) may do the action twice (a double payment). An *idempotency key* is a unique ID sent with the request so the server can recognise a repeat and ignore it (Chapter 28 covers this).

**▸ HTTP status codes**

**Status code** — A 3-digit number in the response summarising the outcome; the first digit gives the family: 1xx informational, 2xx success (200 OK, 201 Created, 202 Accepted, 204 No Content), 3xx redirect (301 permanent move, 302 temporary, 304 not modified), 4xx *client error* (the caller's fault: 400 bad request, 401 not logged in, 403 not allowed, 404 not found, 409 conflict, 429 too many requests), 5xx *server error* (the server's fault: 500 internal error, 502 bad gateway, 503 service unavailable, 504 gateway timeout).

**Gateway / upstream** — A *gateway* (or load balancer, proxy) is a middleman that forwards requests. *Upstream* is the real server behind it.

**`Retry-After` header** — The server telling the client how many seconds to wait before trying again.

**504: the request may have been processed** — The gateway gave up waiting; the upstream may still have done the work, so blindly retrying risks doing it twice.

**▸ HTTP caching**

**Cache-Control** — A response header telling caches what to do: `max-age=3600` (keep for 3600 s = 1 hour), `public` (any cache, including *shared caches* such as a CDN, may store it), `private` (only the user's own browser), `no-store` (never save it), `no-cache` (may store, but must *revalidate* — check with the server — before each reuse).

**ETag / Last-Modified** — Version labels for a resource: an *ETag* is an *opaque* (meaningless to you) identifier that changes when the content changes; *Last-Modified* is a timestamp (in *GMT*, Greenwich Mean Time, a standard time zone).

**Conditional request (If-None-Match, If-Modified-Since)** — The client asks "send it only if it changed". If it didn't, the server answers **304 Not Modified** with an empty body and the client uses its saved copy, saving bandwidth.

**▸ HTTP rate limiting headers**

**Rate limiting** — A server capping how many requests a client may make in a time window to protect itself.

**429 Too Many Requests / `X-RateLimit-*`** — The reply when you exceed the limit. `X-RateLimit-Limit: 100` is your allowance, `...-Remaining: 0` what's left, `...-Reset` the *epoch time* (seconds since 1 January 1970, a universal way to write a moment as one number) when it renews. *RFC 6585* is the official document that defines 429; an *RFC* (Request For Comments) is the numbered specification for an Internet standard; a *draft* is a proposal not yet final.

**Denial-of-service (DoS)** — Overloading a service so legitimate users cannot use it. "A DoS on yourself" means your own retry loop hurts you.

</details>

HTTP is an application-layer protocol that defines the structure of requests and responses between clients and servers.

#### HTTP/1.0 (1996)

- One TCP connection per request-response pair
- Connection closed after each response (no reuse)
- No persistent connections → 1 RTT handshake cost per request (catastrophic at scale)
- No host header (can't serve multiple domains from one IP)

```
Client:
  TCP connect → 3-way handshake (1 RTT)
  GET /index.html HTTP/1.0
  Connection: close

Server:
  HTTP/1.0 200 OK
  Content-Length: 1234
  [body]
  → closes connection

Cost per request: 1 RTT (handshake) + 1 RTT (request-response) = 2 RTTs minimum
```

#### HTTP/1.1 (1997) — The Workhorse

HTTP/1.1 made three critical improvements:

**1. Persistent connections (keep-alive):**
```
GET /index.html HTTP/1.1
Host: example.com
Connection: keep-alive   ← default in HTTP/1.1

HTTP/1.1 200 OK
...
← connection stays open

GET /style.css HTTP/1.1
Host: example.com
← reuses same TCP connection — no new handshake!
```

**2. Pipelining:** Send multiple requests without waiting for each response. Responses must be received in the same order as requests (head-of-line blocking — see below). Pipelining was specified but rarely implemented correctly; most clients don't enable it.

**3. Host header:** Allows one IP to serve multiple virtual hosts (HTTP virtual hosting). Essential for shared hosting, CDNs, and Kubernetes ingress controllers.

**HTTP/1.1 connection management:**

```
Connection: keep-alive          → server keeps connection open (default)
Connection: close               → server closes after this response
Keep-Alive: timeout=5, max=100  → keep alive for 5s or 100 requests
```

**Head-of-line blocking in HTTP/1.1:** If a client sends 3 pipelined requests (A, B, C), the server must respond A then B then C, in order. If A is slow, B and C wait — even if B and C are ready. In practice: browsers open 6 parallel TCP connections per domain to work around this, wasting 6× the connection overhead.

**HTTP/1.1 header overhead:** Headers are sent as uncompressed ASCII text on every request. A typical request has 500–1,000 bytes of headers (User-Agent, Cookie, Accept, Authorization...). On a mobile connection, this matters.

#### HTTP/2 (2015)

HTTP/2 is a binary protocol that runs over a single TCP connection and multiplexes many logical request-response streams.

**Key improvements:**

**1. Binary framing:** HTTP/2 breaks communication into binary **frames** — the smallest unit. Every frame has a type (HEADERS, DATA, SETTINGS, PING, GOAWAY...) and is part of a stream.

```
HTTP/2 Frame:
┌────────────────────────────────────────┐
│          Length (24 bits)              │
├────────────┬───────────────────────────┤
│ Type (8b)  │     Flags (8 bits)        │
├────────────┴───────────────────────────┤
│    Stream Identifier (31 bits)         │
├────────────────────────────────────────┤
│         Frame Payload                  │
└────────────────────────────────────────┘
```

**2. Multiplexing:** Multiple request-response pairs (streams) share one TCP connection simultaneously. Stream IDs are odd for client-initiated (1, 3, 5...) and even for server-initiated (2, 4...).

```
TCP Connection (one connection handles all):
  Stream 1: GET /api/users
  Stream 3: GET /api/orders
  Stream 5: GET /api/products
  Stream 7: POST /api/events
  (all in flight simultaneously, interleaved on the wire)
```

No waiting for A before sending B. A slow response on Stream 1 does not delay Stream 3.

**3. HPACK Header Compression:** Headers are compressed using:
- **Static table:** 61 commonly used headers pre-defined (e.g., `:method: GET`, `:status: 200`, `content-type: application/json`)
- **Dynamic table:** headers seen in this connection added to a shared table, referenced by index
- **Huffman encoding:** remaining literal values compressed

Result: repeated headers (Authorization, Cookie) are sent once and referenced by index on subsequent requests — reducing header overhead from 500+ bytes to ~10–50 bytes.

**4. Server Push:** Server can proactively send resources the client hasn't requested yet. Example: `GET /index.html` → server pushes `/style.css` and `/app.js` in the same response before the browser asks for them.

In practice, Server Push has been mostly deprecated — cache digests for knowing what the client already has were never standardised. HTTP/3 dropped it from the spec.

**5. Stream prioritization:** Clients can set weights and dependencies between streams (e.g., load CSS before images). In practice, browsers implement this; generic API clients typically don't.

**HTTP/2 head-of-line blocking (TCP-level):** HTTP/2 eliminates HTTP-level HOL blocking (one slow request doesn't delay others at the application layer). But TCP HOL blocking remains: if a TCP segment is lost, all HTTP/2 streams on that connection are stalled until the segment is retransmitted. On a 1% packet loss link, this can negate HTTP/2's advantages vs multiple HTTP/1.1 connections.

**Connection reuse in HTTP/2:** One long-lived connection replaces many. This concentrates TLS handshake cost (paid once) but creates a single point of failure. A connection error (RST, timeout) drops all in-flight streams simultaneously. Applications must handle this — most HTTP/2 clients retry streams transparently.

#### HTTP Request Structure

```
METHOD /path?query HTTP/version\r\n
Header-Name: Header-Value\r\n
...
\r\n
[body]
```

**Methods and their semantics:**

| Method | Safe | Idempotent | Has Body | Use |
|--------|------|-----------|---------|-----|
| GET | Yes | Yes | No | Retrieve resource |
| HEAD | Yes | Yes | No | Retrieve headers only |
| OPTIONS | Yes | Yes | No | Describe communication options |
| PUT | No | Yes | Yes | Replace resource entirely |
| DELETE | No | Yes | No | Delete resource |
| POST | No | No | Yes | Create or trigger action |
| PATCH | No | No | Yes | Partial update |

**Safe:** does not modify state (idempotent reads). **Idempotent:** calling N times has the same effect as calling once. GET, PUT, DELETE are idempotent. POST is neither safe nor idempotent — a retry creates a duplicate.

**Idempotency matters for retries.** Retrying a GET or PUT on failure is safe. Retrying a POST risks double-processing (double payment, duplicate order). Solutions: idempotency keys (Chapter 28).

#### HTTP Status Codes

| Range | Meaning | Examples |
|-------|---------|---------|
| 1xx | Informational | 100 Continue, 101 Switching Protocols |
| 2xx | Success | 200 OK, 201 Created, 202 Accepted, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

**Critical distinctions for retry logic:**
- `500 Internal Server Error` — server bug, retry may or may not help
- `502 Bad Gateway` — load balancer can't reach upstream, retry on a different instance
- `503 Service Unavailable` — deliberate rejection (overload, maintenance), respect `Retry-After` header
- `504 Gateway Timeout` — upstream didn't respond in time; **the request may have been processed** — dangerous to retry blindly

#### HTTP Caching

HTTP defines caching through headers:

```
Response headers:
  Cache-Control: max-age=3600, public     → cache for 1 hour, shared caches ok
  Cache-Control: private, no-store        → browser only, never cache
  Cache-Control: no-cache                 → must revalidate before using cached copy
  ETag: "33a64df5"                        → opaque version identifier
  Last-Modified: Wed, 21 Oct 2020 07:28:00 GMT

Conditional request headers (validation):
  If-None-Match: "33a64df5"              → return 304 if ETag hasn't changed
  If-Modified-Since: Wed, 21 Oct 2020... → return 304 if not modified since
```

**`304 Not Modified`:** Server confirms cached copy is still valid. Body is empty — saves bandwidth. The cached copy is used.

#### HTTP Rate Limiting Headers (RFC 6585 / draft-ietf-httpapi-ratelimit-headers)

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30                          → wait 30 seconds before retrying
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1628097600            → epoch time when limit resets
```

Well-behaved clients must respect `Retry-After` — hammering a 429-returning server is a denial-of-service attack on yourself.

---

### 3. TLS — Transport Layer Security

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TLS (Transport Layer Security) / SSL** — The protocol that secures a connection. *SSL* (Secure Sockets Layer) is its older, now-retired ancestor; people still say "SSL" out of habit. *(TLS explained in "Importance" above)*

**Confidentiality** — Only the intended parties can read the data. Done by *encryption*, scrambling data with a key. An *eavesdropper* is someone secretly listening on the network.

**Integrity** — The data cannot be changed on the way without the change being noticed. Done with a *MAC* (Message Authentication Code: a short checksum computed with a secret key, which changes if even one bit of the message changes) or *AEAD* (Authenticated Encryption with Associated Data: a modern method that encrypts and adds that integrity check in one step; the check value is called a *tag*).

**Authentication** — Proving identity: the server shows it really is who it claims to be (and, with mTLS, the client does too).

**TLS runs on top of TCP** — First TCP connects; then TLS handshakes; after that, every HTTP byte is encrypted before TCP carries it.

**▸ Symmetric vs asymmetric encryption**

**Key / cryptography** — *Cryptography* is the science of secret codes. A *key* is the secret number that locks and unlocks the data.

**Asymmetric (public-key) cryptography** — Uses a pair of keys. The *public key* can be given to anyone; the *private key* is never shared. Whatever is locked with the public key can be unlocked only with the private key. Reversed, it creates a **signature**: something only the private-key owner could produce, which anyone can check with the public key.
- *Analogy:* a padlock you hand out freely (public key); only you hold the key that opens it (private key).
- *Algorithms:* **RSA** (an older, widely used scheme; keys of 2048–4096 *bits*, i.e. long numbers), **ECDSA** (a signature scheme based on *elliptic curves*, a kind of mathematics that gives equal security with much smaller keys, e.g. 256 bits), **Ed25519** (a modern fast elliptic-curve signature scheme).
- *Cost:* slow, "thousands of CPU cycles per operation". A *CPU cycle* is one tick of the processor's clock; a modern CPU does a few billion per second.

**Symmetric cryptography** — One shared secret key both locks and unlocks. Much faster, but both sides must somehow already share the key.
- *Algorithms:* **AES** (Advanced Encryption Standard) with 128- or 256-bit keys, used in *GCM* mode (a mode that also provides the integrity tag); **ChaCha20-Poly1305** (an alternative that is fast even without special hardware). **AES-NI** is a special instruction built into modern CPUs that makes AES extremely fast, about 1 ns (nanosecond, one billionth of a second) per *block* (16 bytes).

**Hybrid cryptosystem** — Combining both: use slow asymmetric cryptography briefly in the handshake to prove identity and agree a shared secret, then use fast symmetric cryptography for all the actual data.

**▸ Certificates and Certificate Authorities**

**Certificate** — A digital document that says "this public key belongs to this name", signed by someone trusted. Like a passport: it names you, has your details, an issuing authority and an expiry date.

**Certificate Authority (CA)** — An organisation trusted to verify identities and sign certificates (examples: Let's Encrypt, DigiCert, or your company's internal CA).

**X.509** — The standard format of certificates. Fields: *Subject* (who it is for; `CN=` is *Common Name*), *Subject Alternative Names (SAN)* (the list of names the certificate is valid for), *Public Key* (here an ECDSA key on the *P-256* curve), *Valid From / Valid Until* (the date range), *Signature* (the CA's signature over all that), *Issuer* (who signed; `O=` is *Organisation*).

**Chain of trust** — The server's certificate is signed by an *intermediate CA*, which is signed by a *root CA*. A *root CA* certificate is *self-signed* (signs itself) and is pre-installed on your computer. The *leaf* is the server's own certificate at the bottom. You trust the leaf because you trust the root and each link is signed.

**Trust store** — The list of root CA certificates your operating system or browser trusts.

**Revocation (CRL / OCSP)** — Cancelling a certificate before its end date (e.g. after the key is stolen). *CRL* (Certificate Revocation List) is a published list of cancelled certificates; *OCSP* (Online Certificate Status Protocol) is a live "is this one still good?" query.

**Certificate pinning** — An app hard-codes exactly which certificate or key it trusts, ignoring the trust store. Protects against a *MITM* (man-in-the-middle: an attacker secretly sitting between two parties) using a certificate wrongly issued by a compromised CA. Downside: when the certificate is renewed, pinned apps break.

**▸ TLS 1.3 handshake**

**RFC 8446** — The official specification of TLS 1.3. **RTT** — round trip. *(RTT explained in "Why This Matters" above)* TLS 1.2 needed 2 round trips; TLS 1.3 needs 1.

**Handshake messages** — *ClientHello*: the client's opening message (the TLS versions and *cipher suites* — combinations of algorithms — it supports, plus its key share). *ServerHello*: the server's choice of cipher suite and its key share. *EncryptedExtensions*: extra settings, already encrypted. *Certificate*: the server's certificate chain. *CertificateVerify*: a signature proving the server owns the certificate's private key. *Finished*: a final check value (an *HMAC*, a keyed hash, i.e. a fingerprint of the whole handshake so far that proves nobody tampered with it).

**Key exchange / ECDH (Elliptic Curve Diffie-Hellman)** — A clever mathematical trick that lets two parties each combine their own *private* number with the other's *public* number and arrive at the *same* shared secret, while an observer who sees only the public numbers cannot compute it. `key_share` is the field carrying the public number; `supported_groups` lists which curves the client can use.
- *Analogy:* two people each mix a secret paint colour into a shared public colour and swap the mixtures; each then adds their own secret again and both end with the same final colour, which a spy cannot reproduce.

**Ephemeral** — Short-lived: a fresh key pair is generated for each connection and thrown away afterwards.

**Session ticket** — A token the server gives the client after a successful connection so that a later reconnect can be quicker.

**Forward secrecy** — Even if an attacker records your encrypted traffic today and steals the server's long-term private key next year, they still cannot decrypt the recorded traffic, because the per-connection keys no longer exist. *Passive* eavesdropper = one who only listens and doesn't interfere.

**RSA key exchange (TLS 1.2)** — An older way to agree the secret: the client encrypts it with the server's long-term public key. If that private key leaks later, all recorded traffic can be decrypted — no forward secrecy.

**Diagram notation** — `│` and `──▶` show messages flowing between Client and Server; `═══` marks encrypted traffic.

**▸ TLS 1.3 0-RTT**

**Session resumption / 0-RTT** — Reconnecting to a known server and sending the first HTTP request inside the very first message, using a *pre-shared key* (a secret remembered from the previous session). Zero extra round trips.

**Replay attack** — An attacker copies a recorded message and sends it again. If that message was "transfer $100", it could happen twice. 0-RTT data can't be protected against this at the TLS level, so only use it for idempotent requests (GET, HEAD). *(idempotent explained in "2. HTTP — HyperText Transfer Protocol" above)*

**No forward secrecy for 0-RTT data** — Early data is encrypted with a key derived from the session ticket's key, which could later leak.

**▸ mTLS**

**One-way vs mutual TLS** — Standard TLS: only the server presents a certificate. mTLS: both do. The client's extra messages are *CertificateRequest* (server: "show me your certificate"), then the client's *Certificate*, *CertificateVerify* and *Finished*.

**Microservices** — Designing an application as many small independent services, each doing one job, that call each other. *(service in "Importance" above)*

**Spoofed caller** — A request pretending to come from a service it isn't. mTLS stops this because the caller must prove identity.

**API key / JWT** — Ways to identify callers inside the HTTP message instead of the connection: an *API key* is a secret string; a *JWT* (JSON Web Token) is a signed digital pass carrying claims such as "I am order-service".

**Service mesh (Istio, Linkerd)** — Infrastructure software that places a small helper next to each service to handle things like mTLS automatically, so application code doesn't have to. *Istio* and *Linkerd* are two popular ones.

**Rotation / short-lived certificates** — Replacing certificates often (e.g. every 24 hours). If one is stolen, it is useless soon anyway, which is why revocation lists are less needed. *Zero-downtime rotation* means no interruption while swapping.

**▸ TLS in production**

**`certificate verify failed`** — The error a client prints when it cannot trust the server's certificate (expired, unknown issuer, wrong name).

**Let's Encrypt / ACME** — A free CA that issues certificates automatically via a protocol called ACME. **cert-manager** — a Kubernetes add-on that requests and renews certificates automatically. **AWS ACM** (AWS Certificate Manager) — Amazon Web Services' managed certificate service; AWS is Amazon's cloud (rented computing).

**TLS termination** — The point where encryption is removed. At the *edge* (the entry point, e.g. a *load balancer* or *ingress*), traffic is decrypted and then sent in *plaintext* (unencrypted) to the services behind. *End-to-end* keeps it encrypted all the way, either by *passing through* the TLS untouched or by *re-encrypting* it. *Zero-trust* = assuming no part of the network is safe and verifying everything.

**TLS handshake cost lines** — Datacenter RTT of 0.3 ms (a *datacenter* is a building full of servers): 1.3 costs 0.3 ms, 0-RTT 0 ms, 1.2 costs 0.6 ms. `ms` = millisecond.

**Session tickets + keep-alive** — Combine resumption with connection reuse so the handshake is paid rarely.

**Secrets / key storage** — *Version control* (e.g. Git) is where code history is stored; keys must never go there. *Kubernetes Secrets* store sensitive values but are only *base64*-encoded (a reversible text encoding, not encryption). *KMS* (Key Management Service) *envelope encryption* locks the data with a key that is itself locked by a master key. *HashiCorp Vault* is a tool that stores secrets and, via its *PKI* (Public Key Infrastructure — the machinery of certificates and CAs) engine, issues certificates automatically.

</details>

TLS (formerly SSL) provides three security properties for a connection:
1. **Confidentiality:** data is encrypted — eavesdroppers cannot read it
2. **Integrity:** data cannot be modified in transit without detection (MAC / AEAD tags)
3. **Authentication:** the server (and optionally the client) is verified to be who it claims to be

TLS runs on top of TCP (before HTTP). The TLS handshake establishes shared cryptographic keys. Once established, all HTTP bytes are encrypted before being passed to TCP.

#### Symmetric vs Asymmetric Encryption

**Asymmetric (public-key) cryptography:**
- Two keys: public key (share freely) and private key (never share)
- Anything encrypted with the public key can only be decrypted with the private key
- Anything signed with the private key can be verified with the public key
- Algorithms: RSA (2048–4096 bit), ECDSA (256-bit elliptic curve), Ed25519
- Cost: slow (thousands of CPU cycles per operation)

**Symmetric cryptography:**
- One shared secret key, used for both encryption and decryption
- Algorithms: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305
- Cost: fast (hardware AES-NI instruction, ~1 ns per block)

**TLS uses both:** Asymmetric crypto during the handshake to authenticate and exchange a shared secret. Symmetric crypto for the data stream (much faster). This is called a **hybrid cryptosystem**.

#### Certificates and Certificate Authorities

A **certificate** is a document that binds a public key to an identity (domain name), signed by a trusted third party called a **Certificate Authority (CA)**.

```
Certificate (X.509):
  Subject: CN=user-service.internal
  Subject Alternative Names: user-service.internal, user-service
  Public Key: ECDSA P-256 key
  Valid From: 2024-01-01
  Valid Until: 2024-12-31
  Signature: <signed by CA's private key>
  Issuer: CN=Internal CA, O=My Company
```

**Chain of trust:**
```
Root CA (self-signed, in OS trust store)
  → Intermediate CA (signed by Root CA)
    → Server Certificate (signed by Intermediate CA)
```

The OS and browsers maintain a **trust store** — a list of trusted root CAs. When you visit a site, your browser verifies:
1. The certificate's Subject Alternative Name matches the hostname you're connecting to
2. The certificate is currently valid (not before, not after)
3. The certificate chain leads to a trusted root CA
4. The certificate has not been revoked (CRL / OCSP)

**Certificate pinning:** An application explicitly lists which certificates or public keys it trusts, ignoring the OS trust store. Prevents MITM attacks via compromised CAs. Used by mobile apps for APIs they control. Operational risk: if the certificate changes (rotation), pinned clients break.

#### TLS 1.3 Handshake (Modern)

TLS 1.3 (RFC 8446, 2018) reduced the handshake from 2 RTTs (TLS 1.2) to **1 RTT**:

```
Client                                         Server
  │                                               │
  │─── ClientHello ──────────────────────────────▶│
  │    (TLS version, cipher suites,               │
  │     key_share: ephemeral ECDH public key,     │
  │     supported_groups, session_ticket)         │
  │                                               │
  │◀── ServerHello ───────────────────────────────│
  │    (chosen cipher suite,                      │
  │     key_share: server's ECDH public key)      │
  │                                               │
  │    [Both sides derive shared secret via ECDH] │
  │    [All further messages are ENCRYPTED]       │
  │                                               │
  │◀── EncryptedExtensions ───────────────────────│
  │◀── Certificate (server cert chain) ───────────│
  │◀── CertificateVerify (signature) ─────────────│
  │◀── Finished (HMAC of handshake) ──────────────│
  │                                               │
  │─── Finished (HMAC of handshake) ─────────────▶│
  │                                               │
  │═══ Encrypted application data (HTTP) ═════════│

Total cost: 1 RTT (before data can flow)
(vs TLS 1.2: 2 RTTs)
```

**Key exchange — ECDH (Elliptic Curve Diffie-Hellman):**
- Client generates ephemeral ECDH key pair, sends public key in ClientHello
- Server generates ephemeral ECDH key pair, sends public key in ServerHello
- Both sides compute the same shared secret from their private key + the other's public key
- A passive eavesdropper who recorded the handshake cannot compute the shared secret (even if they later steal the server's long-term private key — **forward secrecy**)

**Forward secrecy:** Because TLS 1.3 always uses ephemeral keys (generated per-connection, discarded afterward), compromising the server's certificate private key after the fact does not allow decryption of past traffic. TLS 1.2 with RSA key exchange did not have this property.

#### TLS 1.3 0-RTT (Session Resumption)

For a client reconnecting to a server it has previously connected to:

```
Client                                         Server
  │─── ClientHello + 0-RTT data (HTTP request) ──▶│
  │    (session_ticket from previous connection)   │
  │                                               │
  │◀── ServerHello + EncryptedExtensions ─────────│
  │◀── Certificate + Finished ────────────────────│
  │                                               │
  │═══ Encrypted data ════════════════════════════│
```

The client sends the first HTTP request **before the handshake completes**, using a pre-shared key from the previous session. Reduces latency from 1 RTT to **0 RTT** (data is in the first packet).

**0-RTT caveats:**
- **Replay attacks:** 0-RTT data can be replayed by an attacker (the server has no way to detect it at the TLS layer). Only use 0-RTT for idempotent requests (GET, HEAD). Never for POST/PUT with side effects.
- **No forward secrecy** for 0-RTT data (it's encrypted with a session ticket key, which could be compromised)

#### mTLS — Mutual TLS

In standard TLS, only the **server** presents a certificate (client verifies server identity). In **mTLS (mutual TLS)**, both parties present certificates.

```
Standard TLS:
  Client verifies: "Is this really user-service?"  ✓
  Server doesn't verify client identity

mTLS:
  Client verifies: "Is this really user-service?"  ✓
  Server verifies: "Is this really order-service?" ✓
```

**mTLS handshake addition:**
```
... (after CertificateVerify from server) ...
Server: CertificateRequest  ← "send me your certificate"
Client: Certificate (client cert chain)
Client: CertificateVerify (signature proving possession of private key)
Client: Finished
Server: Finished
```

**Why mTLS matters for microservices:**
- Service-to-service calls are authenticated at the transport layer — no spoofed callers
- Replaces or supplements API keys, JWTs for internal service identity
- Implemented by service meshes (Istio, Linkerd) automatically — applications don't manage it

**mTLS operational complexity:**
- Every service needs a certificate issued by a shared CA
- Certificates expire and must be rotated (typically every 24 hours in service meshes — short-lived prevents long-window of compromise)
- Certificate rotation must be zero-downtime
- CRL/OCSP for revocation is hard at high rotation rates — short TTL is the practical solution

#### TLS in Production

**Certificate expiry is a top-10 production failure cause.** A service with an expired certificate causes all its callers to fail with `certificate verify failed`. Unless automated rotation is in place (Let's Encrypt + cert-manager in Kubernetes, AWS ACM, etc.), this happens at the worst possible time — when the certificate expires.

**TLS termination points:**
- **Edge (load balancer / ingress):** TLS from client → LB is terminated; LB → services is plaintext. Simpler certificate management. Services don't see client certificates.
- **End-to-end (mTLS to services):** LB passes through TLS or re-encrypts. Each service manages its own certificate. Full zero-trust.

**TLS handshake cost:**
```
TLS 1.3: 1 RTT (at datacenter RTT of 0.3ms: 0.3ms per new connection)
TLS 1.3 0-RTT: 0 RTT additional (0 ms)
TLS 1.2: 2 RTTs (0.6ms at datacenter RTT)
```

This is why TLS session resumption (0-RTT or session tickets) combined with persistent connections (HTTP keep-alive, HTTP/2 over one connection) is essential. Pay the handshake cost once per connection, not per request.

**Certificate and key storage:**
- Never store private keys in application code or version control
- Use Kubernetes Secrets (base64, not encrypted at rest by default — use KMS envelope encryption)
- Use HashiCorp Vault PKI Secrets Engine for automated cert issuance
- Use `cert-manager` in Kubernetes for automated Let's Encrypt or internal CA issuance/rotation

---

### 4. Putting It Together: One Service Calling Another with DNS + TCP + TLS + HTTP

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Putting it together** — Seeing the four steps in order and adding up their delays.

**Step 1: DNS (`getaddrinfo`)** — `getaddrinfo` is the standard C-library function programs call to resolve a name (the OS then checks its cache). *Cached* means a saved answer is used; *µs* = microsecond, a millionth of a second; *ms* = millisecond. *(DNS in "Importance"; TTL in "Learning Objectives")*

**Step 2: TCP (`connect`)** — `connect(10.0.1.50:443)` opens the connection to IP `10.0.1.50` on port 443 (the standard port for HTTPS). **SYN, SYN-ACK, ACK** is the three-way handshake, costing 1 RTT. *(explained in "Prerequisites" above)*

**Step 3: TLS 1.3 handshake** — ClientHello with key share, then ServerHello + Certificate + Finished, then the client's Finished: 1 RTT. With 0-RTT resumption, nothing extra. *(explained in "3. TLS — Transport Layer Security" above)*

**Step 4: HTTP/2 request** — A *HEADERS frame* carries the request line (`GET /users/42`) and headers; the reply comes as a HEADERS frame (`200 OK`) then a *DATA frame* with the body. 1 RTT.

**Arithmetic: 0.3 + 0.3 + 0.3 = 0.9 ms** — Three round trips at 0.3 ms each for a new connection; only 0.3 ms once the connection exists.

**Connection pool** — A set of already-open connections kept ready so each request borrows one instead of paying set-up cost. *RPS (Requests Per Second)* measures traffic: at 10,000 RPS over 10 pooled connections, set-up happens just 10 times in total, which is negligible.

**×** — "times" (multiplication): "3× the overhead" means three times as much.

</details>

```
service-a calls service-b:

Step 1: DNS resolution (30–200 µs if cached, 1–50ms if not cached)
  getaddrinfo("service-b.internal")
  → OS checks resolver cache: TTL=28s remaining → returns 10.0.1.50

Step 2: TCP connection (0.3ms RTT → 0.3ms for handshake)
  connect(10.0.1.50:443)
  → SYN, SYN-ACK, ACK (1 RTT)

Step 3: TLS 1.3 handshake (1 RTT = 0.3ms if connection is new)
  ClientHello + key_share
  ← ServerHello + Certificate + Finished
  → Finished
  (if 0-RTT session resumption: 0 additional RTT)

Step 4: HTTP/2 request (1 RTT = 0.3ms)
  → HEADERS frame (GET /users/42)
  ← HEADERS frame (200 OK)
  ← DATA frame (response body)

Total time for new connection: 0.3 + 0.3 + 0.3 = 0.9ms overhead (3 RTTs)
Total time for existing connection (HTTP/2 keep-alive): 0.3ms (1 RTT, query only)

Without connection reuse: 3× the overhead
With connection pool (10 connections): overhead paid once for 10 connections
At 10,000 RPS reusing 10 connections: overhead paid 10 times total (negligible)
```

---

## Deep Dive

### HTTP/2 Frame-Level Multiplexing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Frame / stream / multiplexing** — Frames are the small labelled pieces HTTP/2 sends; a stream is one request-response; multiplexing interleaves many streams on one connection. *(explained fully in "2. HTTP — HyperText Transfer Protocol" above)*

**Reading the frame list** — `[HEADERS stream=1: GET /users/42]` means "a HEADERS frame belonging to stream 1 that carries the request GET /users/42". Lines starting with `←` are responses coming back. Responses can complete in any order (stream 1, then 5, then 3), and a slow one (stream 3) delays nobody.

**On the wire** — What actually travels through the network cable.

**Sequentially vs in parallel** — HTTP/1.1 on a single connection handles requests one after another, so total time is the **sum** of all response times. HTTP/2 overlaps them, so total time is the **max** (the longest single one).
- *Example:* three requests taking 2 s, 1 s and 1.5 s: sequential total 4.5 s; parallel total 2 s.

</details>

When Service A sends 3 simultaneous HTTP/2 requests to Service B:

```
Frames on the wire (interleaved):
  [HEADERS stream=1: GET /users/42]
  [HEADERS stream=3: GET /orders/99]
  [HEADERS stream=5: GET /products/7]
  ← [HEADERS stream=1: 200 OK]
  ← [DATA   stream=1: {user data}]       ← stream 1 completes first
  ← [HEADERS stream=5: 200 OK]
  ← [DATA   stream=5: {product data}]    ← stream 5 completes second
  ← [HEADERS stream=3: 200 OK]
  ← [DATA   stream=3: {order data}]      ← stream 3 took longest, no delay for 1, 5
```

Compare to HTTP/1.1 with one connection: would have to send requests sequentially, total time = sum of all response times. HTTP/2 parallel: total time = max of all response times.

### HPACK Compression — Incremental Savings

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HPACK** — HTTP/2's header compression, using a static table, a dynamic table and Huffman coding. *(explained fully in "2. HTTP — HyperText Transfer Protocol" above)*

**Uncompressed vs compressed bytes** — "800 bytes uncompressed" is the original size; "150 bytes" is after compression. *(byte in "Importance" above)*

**Header lines in the example** — `:method: GET`, `:scheme: https` (which protocol the URL uses), `:path:` (the requested path), `:authority:` (the target host name, the HTTP/2 form of the Host header), `authorization: Bearer eyJ...` (a login token; `Bearer` means "whoever holds this token is allowed in"; `eyJ...` is the beginning of a typical JWT), `content-type: application/json`.

**Static table index 2, 7, 31** — Each commonly used header has a fixed number in the built-in table, so it is sent as that one number (1 byte).

**Literal, Huffman-encoded** — A *literal* is the value spelled out because it is new, but squeezed with Huffman coding. **Added to the dynamic table** — remembered so the next request can refer to it by number.

**Dynamic table reference** — A 1-byte pointer to a header already sent, which is why the same long login token costs almost nothing the second time.

**97% reduction** — From 800 bytes to ~25 bytes is a saving of (800 − 25) ÷ 800 ≈ 97%. **%** means "out of every 100".

**Bandwidth numbers: 5 Mbps, KB/s** — *Mbps* = megabits per second (a measure of link speed; 5 Mbps is about 0.6 megabytes per second). *KB/s* = kilobytes (thousands of bytes) per second. 800 bytes × 1,000 requests per second = 800 KB/s; with compression ≈ 25 KB/s. *RPS* = requests per second.

</details>

```
First request headers (~800 bytes uncompressed):
  :method: GET                → static table index 2 (1 byte)
  :scheme: https              → static table index 7 (1 byte)
  :path: /api/users/42        → literal, Huffman-encoded (~20 bytes)
  :authority: service-b.internal → literal, added to dynamic table
  authorization: Bearer eyJ... → literal (but added to dynamic table)
  content-type: application/json → static table index 31 (1 byte)
  Total compressed: ~150 bytes (vs 800 bytes)

Second request (same headers, different path):
  :method: GET                → 1 byte (static table)
  :scheme: https              → 1 byte
  :path: /api/orders/99       → ~18 bytes
  :authority: ...             → 1 byte (dynamic table reference)
  authorization: Bearer eyJ... → 1 byte (dynamic table reference — same token!)
  content-type: ...           → 1 byte
  Total compressed: ~25 bytes (vs 800 bytes — 97% reduction for repeated headers)
```

**Why this matters:** On a mobile connection (5 Mbps), 800 bytes of headers per request at 1,000 RPS = 800 KB/s of header overhead alone. With HPACK: ~25 bytes × 1,000 = 25 KB/s.

### TLS Certificate Verification in Detail

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Certificate chain / trust store / SAN / revocation** — *(each explained fully in "3. TLS — Transport Layer Security" above)*

**`notBefore ≤ now ≤ notAfter`** — The certificate is valid only between two timestamps. `≤` means "less than or equal to". The check reads: start date is not later than the current time, and the current time is not later than the end date.

**Signature check against the issuer's public key** — The verifier uses the issuer's public key to confirm the issuer really signed this certificate and nothing was altered.

**Key usage extensions** — Fields inside the certificate that restrict what its key may be used for (e.g. server identity, not signing code).

**Walk up** — Following the chain: leaf → intermediate → root, checking each signature; the root must already be in the trust store.

**SAN / hostname match; wildcards** — The name you are connecting to must appear in the certificate's SAN list. A *wildcard* `*.internal` stands for exactly one label, so it matches `service-b.internal` but not `a.b.internal`.

**Revocation check** — (optional, often skipped for speed). *CRL* = download a list. *OCSP* = ask the CA live. *OCSP stapling* = the server fetches a fresh signed OCSP answer itself and *staples* it to the handshake, so the client needn't contact the CA.

**Common errors** — `certificate verify failed` (can't reach a trusted root), `certificate has expired` (`notAfter` < now; `<` means "less than"), `hostname mismatch` (SAN doesn't match), `self-signed certificate in chain` (a certificate signed by itself that isn't in the trust store).

</details>

When your service receives a certificate chain, the TLS library verifies:

```
1. Each certificate in the chain is valid:
   - notBefore ≤ now ≤ notAfter (expiry check)
   - Signature is valid (cryptographic verification against issuer's public key)
   - Key usage extensions match how it's being used

2. The chain terminates at a trusted root CA:
   - Walk up: leaf cert → intermediate CA → root CA
   - Root CA must be in the trust store

3. The Subject Alternative Name (SAN) matches the hostname:
   - DNS: service-b.internal must match SAN "service-b.internal"
   - Wildcards: *.internal matches service-b.internal but not a.b.internal

4. Revocation check (optional, often skipped for performance):
   - CRL (Certificate Revocation List): download a list and check
   - OCSP (Online Certificate Status Protocol): real-time query to CA
   - OCSP Stapling: server includes fresh OCSP response in handshake

Failure at any step: TLS handshake fails with an error
Common errors:
  - certificate verify failed: chain doesn't lead to trusted root
  - certificate has expired: notAfter < now
  - hostname mismatch: SAN doesn't match server hostname
  - self-signed certificate in chain: intermediate CA not in trust store
```

---

## Real-World Example

### The Deployment Caused 30 Seconds of Errors (DNS TTL Issue)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Setup recap** — *ClusterIP*: the stable internal address of a Kubernetes Service, so pods can be replaced without it changing. *(explained in "1. DNS — The Domain Name System" above)* **Pod, deploy** — see "Why This Matters" above.

**External DNS / load balancer (LB)** — A public DNS name (`user-service.prod.company.com`) pointing at a *load balancer* that spreads traffic over servers. `prod` = production; `company.com` is a placeholder domain.

**Migration** — Moving a service from one setup (here one LB IP) to another.

**Timeline `T=0`, `T=300s`** — `T` is time since the change; the TTL of 300 s means caches may keep the old answer for up to five minutes. Why wait: during that window, some clients still reach the old LB, so it must stay running until every cache has expired.

**Old LB can be shut down at T=300..600s** — A safety margin after all cached copies have expired.

**`ECONNREFUSED`** — "Connection refused": an error meaning nothing is listening at that address and port any more.

**`networkaddress.cache.ttl=-1`** — Java setting: cache forever. *(explained in "1. DNS — The Domain Name System" above)*

**Correctness mechanism** — TTL is not only about speed; it decides how quickly clients learn about infrastructure changes, so getting it wrong makes the system behave incorrectly.

</details>

**Setup:**
- `user-service` ClusterIP = `10.0.0.50` (old pod)
- Deploy new version → old pod terminated → new pod has ClusterIP still `10.0.0.50` (Kubernetes Service IP is stable)

This specific example is fine. But consider:

- `user-service` is accessed via external DNS (`user-service.prod.company.com`) pointing to an old load balancer IP
- Migration to new LB IP: TTL=300 seconds

```
During migration:
  T=0: Update DNS record to new IP. TTL=300s.
  T=0..300s:
    Clients with cached old IP: still send to old LB → 200 OK (old LB still running)
    Clients with new IP: send to new LB → 200 OK (new LB running)
  T=300s: All clients' DNS caches expire, re-resolve → new IP
  T=300..600s: Old LB can be shut down safely (all caches now point to new LB)

But Java clients with networkaddress.cache.ttl=-1:
  → Never expire → continue using old LB IP forever!
  → Old LB is shut down → Java clients get ECONNREFUSED
  → Fix: restart Java services (or set ttl=30)
```

**This is why:** DNS TTL is not just a performance optimisation. It is a correctness mechanism that controls how quickly clients discover infrastructure changes. Always set appropriate TTLs and verify your client resolvers respect them.

---

## Failure Scenarios

### Scenario 1: Certificate Expiry at 3 AM

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Certificate expiry** — Certificates have an end date; after it clients refuse them. *(explained in "Learning Objectives" and "3. TLS — Transport Layer Security" above)*

**Timestamps (2024-12-31 23:59)** — Year-month-day hour:minute in the 24-hour clock. Expiry at midnight means a sudden outage for every client.

**`x509: certificate has expired`** — The Go-language error text; *x509* refers to the certificate standard.

**Error rate / detection / mitigation / impact** — *Impact*: how much is broken (100% of requests). *Detection*: how you find out (monitoring shows a 100% *error rate*, the share of requests failing). *Mitigation*: the quick fix to stop the pain (renewing the certificate). *Prevention*: steps taken in advance. *Monitoring* means automatic measurement and alerts.

**cert-manager / AWS ACM / alerts** — Automated renewal tools. *(explained in "3. TLS — Transport Layer Security" above)* An *alert* is an automatic warning sent to engineers, here 30 and 7 days before expiry.

**"Tens of thousands of dollars per minute"** — An estimate of lost revenue for a large business; the figure varies enormously by company.

**Connection error, not a status code** — The failure happens before HTTP begins (in the TLS handshake), so there is no HTTP response and no number like 500.

</details>

```
2024-12-31 23:59: TLS certificate for api.company.com expires
2025-01-01 00:00:
  - All HTTPS clients connecting to api.company.com: certificate verify failed
  - TLS handshake fails
  - HTTP client gets connection error (not even a status code)
  - From the application: "Error making request: x509: certificate has expired"

Impact: 100% of requests to this endpoint fail
Detection: Monitoring shows 100% error rate on HTTP requests to api.company.com
Mitigation: Renew certificate (15–60 minutes depending on process)
Cost: Typically tens of thousands of dollars per minute of downtime

Prevention:
  - cert-manager (Kubernetes) renews 30 days before expiry automatically
  - AWS ACM manages certificates automatically
  - Alert when certificate expires in < 30 days
  - Alert when certificate expires in < 7 days
  - Never manually manage certificates in production
```

### Scenario 2: HTTP/2 Connection Exhaustion Under Multiplexing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection exhaustion** — Using up all the connections you are allowed. Here the external API allows only 10 HTTP/2 connections per client.

**Concurrent streams / `max_concurrent_streams`** — The number of simultaneous requests allowed on one HTTP/2 connection (100 here; common range 100–1000). *(streams explained in "2. HTTP — HyperText Transfer Protocol" above)*

**In-flight request** — A request that has been sent but whose response hasn't arrived yet.

**Requests/second vs concurrency** — 1,000 requests/second all travel over the same 10 connections, each handling 100 at once.

**RST, keep-alive timeout** — Ways a connection gets cut. *(RST and keep-alive explained in "2. HTTP — HyperText Transfer Protocol" above)*

**Reconnect cost: 1 RTT TCP + 1 RTT TLS = 0.6 ms** — Setting up a fresh connection with two round trips at 0.3 ms.

**Idempotent-safe retries / duplicate operations** — Re-sending 100 requests that may already have been processed can create 100 duplicates if they are not idempotent. *(idempotent in "2. HTTP — HyperText Transfer Protocol" above)*

**N simultaneous errors** — One connection failure produces N related errors at once, where N = max concurrent streams.

**GOAWAY** — An HTTP/2 frame sent by a server to say "I'm shutting this connection down; don't start new streams". Handling it *gracefully* (finishing what's running, then moving to a new connection) avoids errors.

</details>

**Setup:** A service makes calls to an external API that limits HTTP/2 connections per client to 10.

```
Under load:
  1,000 requests/second → all use the same 10 HTTP/2 connections
  Each connection handles 100 streams concurrently
  
One connection fails (RST from server, keep-alive timeout):
  → 100 in-flight streams on that connection get errors simultaneously
  → Client reconnects (1 RTT handshake + 1 RTT TLS = 0.6ms)
  → Those 100 requests must be retried
  → If retries are not idempotent-safe: 100 duplicate operations

At scale: connection failure is not one error, it is N simultaneous errors
  where N = max_concurrent_streams (typically 100–1000)
```

**Fix:** Limit `max_concurrent_streams` per connection, implement graceful GOAWAY handling (HTTP/2 GOAWAY frame announces connection shutdown before closing), handle stream-level errors separately from connection-level errors.

---

## Performance Considerations

### DNS Query Latency Budget

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Latency budget** — The total time you can afford to spend on a step, and how it is divided among causes. Here: how long does a DNS lookup take, and how much of a request's time can it eat? *(latency in "Why This Matters" above)*

**Latency distribution** — Not every lookup takes the same time; the list shows typical times for each situation. **From the application's perspective** = the time the program itself waits.

**Cached (OS/JVM): ~0 µs** — The answer is already in the program's or OS's memory, so lookup is almost free. *µs* = microsecond (a millionth of a second); *ms* = millisecond (a thousandth). *(cache, TTL in "Learning Objectives"; JVM, systemd-resolved in "1. DNS — The Domain Name System" above)*

**Local resolver / same datacenter / cross-datacenter** — The farther the DNS server is, the longer each uncached lookup takes: a *datacenter* is a building full of servers. Same building: 0.5–5 ms; a different building or region: 5–50 ms.

**RPS (Requests Per Second)** — How many requests arrive each second; the measure of load.

**"5 seconds of DNS work per second"** — 1,000 requests × 5 ms each = 5,000 ms = 5 seconds of waiting every second, spread across all requests. This is possible only because requests overlap. It also adds 5 ms to *every* request's latency. *Parallelize* means do several things at once; the lookup can't easily overlap with the request that needs the answer.

**Unique names / queries per second** — With caching (TTL 30 s) and 1,000 different names, each name is fetched once per 30 s: 1,000 ÷ 30 ≈ 33 queries per second. *Negligible* = too small to matter.

**Throughput** — How much work a system completes per unit of time (e.g. requests per second). Caching raises it because less time is wasted waiting.

**Stale-record window** — The period during which a cached copy may be out of date; as long as the TTL.

</details>

```
DNS query latency distribution (from application's perspective):

Cached (OS/JVM): ~0 µs (memory lookup)
Cached (local resolver, e.g., systemd-resolved): ~0.1–1 ms
Uncached (same datacenter DNS): ~0.5–5 ms
Uncached (cross-datacenter): ~5–50 ms

At 1,000 RPS with DNS on every request (no caching):
  Best case (same datacenter): 5ms × 1,000 = 5 seconds of DNS work/second
  → adds 5ms to every request's latency (can't parallelize easily)

With caching (TTL=30s, 1,000 unique names):
  DNS queries: 1,000/30 = 33 queries/second (negligible)
  → cached lookups: ~0 µs
```

**Lesson:** DNS caching is critical for throughput. But DNS caching creates stale-record windows proportional to TTL. Balance accordingly.

### TLS Handshake Overhead at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**At scale** — With very large traffic, where tiny costs multiply into big ones.

**Connection churn / pooling** — *Churn* means constantly opening and closing connections (every request makes a new one). *Pooling* means keeping connections open and reusing them. *(connection pool in "4. Putting It Together…" above)*

**Handshake: 1 RTT = 0.3 ms** — The waiting time of a new TLS 1.3 connection in a datacenter. *(RTT, TLS handshake explained in "Why This Matters" and "3. TLS — Transport Layer Security" above)*

**CPU cost / CPU time** — Separate from waiting, the processor has to do real calculations during a handshake: *ECDH key generation* (making the temporary key pair), *signature verification* (checking the certificate's signature) and the *AES key schedule* (preparing the encryption keys from the shared secret). Roughly 0.5–2 ms of one core's time per handshake. A **core** is one independent processor inside a CPU chip; a CPU can run one stream of instructions per core.

**CPU-seconds per second** — A way of measuring how much processor capacity you need: 10,000 handshakes/second × 1 ms = 10 seconds of processor work every second, so you need at least 10 cores working full time, just for handshakes.

**HTTP/2 persistent connections** — Each client keeps one long-lived connection carrying 100 streams at once, so handshakes happen only once per connection. *Note:* the chapter's arithmetic here is slightly inconsistent: 10,000 RPS ÷ 100 streams gives about 100 connections (not 1,000), and 1,000 handshakes × 1 ms = 1,000 ms = 1 CPU-second per second (not "1 ms"). The conclusion still holds, since either figure is small compared to 10 CPU-seconds.

</details>

```
Scenario: 10,000 new connections/second (connection churn, no pooling)
TLS 1.3 handshake: 1 RTT = 0.3ms
CPU cost of TLS handshake per connection: ~0.5–2ms CPU time
  (ECDH key generation, signature verification, AES key schedule)

CPU cost: 10,000 × 1ms = 10 CPU-seconds per second
→ requires 10 CPU cores just for TLS handshakes!

With HTTP/2 persistent connections (1 connection per client, 100 streams each):
  100,000 requests via 1,000 connections (10,000 RPS / 100 streams)
  TLS handshakes: 1,000 (paid once per connection)
  CPU cost: 1,000 × 1ms = 1ms/second total (negligible)
```

**Lesson:** TLS is fast when connections are reused. TLS with connection churn can consume multiple CPU cores at scale.

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off table** — Each row lists a feature, what you gain, and what you pay.

**Failover** — Switching to a backup when something fails. **Service discovery** — how services find each other. *(explained in "Learning Objectives" above)*

**Query rate / DNS server load** — How many DNS questions per second arrive; more questions means more work for the DNS servers. **Cache hit ratio** — The percentage of lookups answered from a cache; higher is better. A *hit* = found in cache; a *miss* = not found.

**Stale entries** — Cache copies that no longer match reality. *(stale explained in "Learning Objectives" above)*

**Amortize** — Spread a one-time cost over many uses. Keep-alive amortizes TCP+TLS set-up over many requests. **Connection state** — information a server must remember for every open connection, which costs memory.

**HTTP/3 (QUIC)** — HTTP over QUIC (a UDP-based transport). Benefits: no TCP HOL blocking, and 0-RTT. Costs: **UDP traversal complexity** (some corporate firewalls and network devices block or mishandle UDP) and **higher CPU** because QUIC runs in **user space** (ordinary application code) rather than inside the OS kernel (the core of the operating system), which has been highly optimised for TCP for decades. *(QUIC in "HTTP Version Timeline" above)*

**TLS 1.3 benefits** — 1-RTT handshake, forward secrecy, and **mandatory AEAD** (only modern encryption-with-integrity methods are allowed; the older weak ones are removed). The cost: **incompatible with TLS 1.2 clients** — old software that only speaks 1.2 can't connect. *(AEAD, forward secrecy in "3. TLS — Transport Layer Security" above)*

**mTLS / 0-RTT / HPACK dynamic table** — mTLS authenticates both services but needs certificates everywhere; 0-RTT removes latency but allows replay attacks; the HPACK dynamic table compresses repeated headers but keeps *shared state* (memory both sides must keep in sync across streams). *(each explained in "3. TLS" and "2. HTTP" sections above)*

</details>

| Feature | Benefit | Cost |
|---------|---------|------|
| Low DNS TTL | Fast failover, rapid service discovery | High DNS query rate, DNS server load |
| High DNS TTL | Low query rate, good cache hit ratio | Slow failover, stale entries on changes |
| HTTP/1.1 keep-alive | Amortizes TCP+TLS cost | Connection state management, server resources |
| HTTP/2 multiplexing | One connection per peer, header compression | TCP HOL blocking on packet loss, complex error handling |
| HTTP/3 (QUIC) | No HOL blocking, 0-RTT | UDP traversal complexity, higher CPU (user-space stack) |
| TLS 1.3 | 1-RTT handshake, forward secrecy, mandatory AEAD | Incompatible with TLS 1.2 clients |
| mTLS | Service-to-service authentication | Certificate management complexity for every service |
| 0-RTT TLS | Zero additional latency for resumption | Replay attack risk; only safe for idempotent operations |
| HPACK dynamic table | 97%+ header compression on repeated headers | Shared state between streams — must be handled carefully |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alternative** — Another way to meet the same need, with its own advantages and drawbacks.

**Consul / etcd / service registry** — *Service registry*: a database of "service name → current addresses" that services register themselves in. *Consul* (by HashiCorp) and *etcd* (a small reliable key-value store used by Kubernetes) can serve as registries. More flexible than DNS, and support *health checks* (automatically testing whether a server is working), but are more infrastructure to run. *(service discovery in "Learning Objectives" above)*

**gRPC / Protobuf** — *gRPC* is a framework for programs to call each other over HTTP/2, using *Protobuf* (Protocol Buffers: a compact binary format for structured data) instead of text JSON. It is faster and smaller; it is less human-readable. *Polyglot* = a system whose services are written in many different programming languages; gRPC generates matching code for each.

**HTTP/JSON APIs** — The common approach: HTTP with data written as JSON text. Easy to read and debug.

**Self-signed certificates** — Certificates a service signs itself. Easy to create, but clients won't trust them unless you distribute your own *custom trust store* (your own list of trusted certificates) to every client. *(trust store explained in "3. TLS — Transport Layer Security" above)*

**Let's Encrypt, cert-manager, AWS ACM** — Automated certificate tools. *(explained in "3. TLS — Transport Layer Security" above)*

**API keys / JWT instead of mTLS** — Simpler identification inside the request, but not verified at the connection level. *(explained in "3. TLS — Transport Layer Security" above)*

</details>

| Need | Alternative | Trade-off |
|------|-------------|-----------|
| DNS-based service discovery | Consul, etcd service registry | More flexible, supports health checks; more infrastructure |
| HTTP/JSON APIs | gRPC (HTTP/2 + Protobuf) | Binary protocol, lower overhead, better for polyglot; less human-readable |
| TLS certificates from CA | Self-signed certificates | Easy to generate; requires distributing custom trust store to all clients |
| Manual certificate management | cert-manager, AWS ACM, Let's Encrypt | Automates issuance/renewal; requires integration |
| mTLS for service auth | API keys in headers, JWT tokens | Simpler to implement; doesn't authenticate at transport layer |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production consideration** — A practical piece of advice for running real, live systems. *(production in "Importance" above)*

**Certificate rotation / expiry alerts** — Automate renewal; alert 30 and 7 days ahead. *(explained in "3. TLS — Transport Layer Security" above)* **Incident** — a serious production problem that needs urgent attention.

**`$JAVA_HOME/jre/lib/security/java.security`** — A configuration file inside the Java installation; `$JAVA_HOME` is an *environment variable* (a named setting available to programs) giving the Java install folder. *Note:* on Java 9 and later the file lives at `$JAVA_HOME/conf/security/java.security`; the `jre/lib` path is for Java 8.

**`-Dsun.net.inetaddr.ttl=30`** — A *JVM argument*: a flag given when starting Java. `-D` sets a system property (a named setting); `30` is the DNS cache time in seconds. **Spring Boot** — a very popular Java framework for building web services. "Behind load balancers" means the service is reached through one. *(explained in "1. DNS" above)*

**`Connection: close`** — The HTTP header requesting that the connection be closed after the reply; it destroys reuse, costing 1 RTT for TCP and 1 RTT for TLS on every request. *(keep-alive in "2. HTTP — HyperText Transfer Protocol" above)*

**TLS verification in tests / `InsecureSkipVerify: true`** — Many test setups turn off certificate checking to make tests simpler. *Integration tests* are tests that run several parts of the system together. If verification is off in tests, an expiry or name problem will only appear in production. *Staging* is a full-scale practice environment close to production.

**DNS lookup metrics (`dns.lookup.duration`)** — A *metric* is a number the system records over time (like a speedometer reading). `dns.lookup.duration` would record the time each lookup took. A sudden rise suggests DNS server problems, *cache miss rate spikes* (more lookups than usual going to the network), or misconfigured search domains.

**`ndots: 2` / FQDN with trailing dot** — Settings that reduce extra DNS queries. *(explained in "1. DNS — The Domain Name System" above)*

**`max_concurrent_streams` / GOAWAY** — The limit on simultaneous requests per HTTP/2 connection, and the server's "I'm shutting down" frame; ignoring it causes *RST* (reset) errors. *(explained in "Scenario 2: HTTP/2 Connection Exhaustion Under Multiplexing" above)*

</details>

1. **Automate certificate rotation before expiry.** Use `cert-manager` (Kubernetes), AWS ACM, or Let's Encrypt. Alert at 30 days and 7 days before expiry. Certificate expiry at midnight causing a major incident is a solved problem — just don't manage certs manually.

2. **Fix Java's infinite DNS caching.** Set `networkaddress.cache.ttl=30` in `$JAVA_HOME/jre/lib/security/java.security` or via `-Dsun.net.inetaddr.ttl=30` JVM argument. Spring Boot services behind load balancers can go stale for hours without this.

3. **Never use `Connection: close` in inter-service calls.** It destroys connection reuse, adding 1 RTT TCP + 1 RTT TLS per request. Use HTTP/2 or HTTP/1.1 with keep-alive.

4. **Validate TLS in integration tests.** Many test environments disable TLS verification (`InsecureSkipVerify: true`). This means certificate expiry bugs are only discovered in production. Use real certificates in staging.

5. **Monitor DNS resolution latency.** Add `dns.lookup.duration` to your service metrics. Sudden increases indicate DNS server issues, cache miss rate spikes, or misconfigured search domains.

6. **Set `ndots: 2` in Kubernetes pods** (or use FQDNs with trailing dot) to reduce DNS query amplification from search domain expansion.

7. **For HTTP/2 to external services:** configure `max_concurrent_streams` conservatively and handle `GOAWAY` frames — the server's way of saying "stop sending, I'm shutting down." Ignoring GOAWAY causes RST errors.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Disabling certificate verification** — Telling the client to accept any certificate. Written as `InsecureSkipVerify: true` (Go language), `verify=False` (Python's *requests* library) or `-k` (the `curl` command-line tool's "insecure" flag). Anybody can then impersonate the server, so an attacker can read or alter data (a *man-in-the-middle* attack).

**`curl`** — A command-line program for making web requests. *(see "Testing HTTP/2" below for its flags)* **Breach** — a security incident where data is stolen or exposed.

**Retry-After / 429 / backing off** — A rate-limited server tells you to wait; *backing off* means waiting longer between attempts. Ignoring it can lead to being permanently throttled or having your *IP banned* (blocked by the server). *(429, Retry-After in "2. HTTP — HyperText Transfer Protocol" above)*

**HTTP/1.0 for inter-service calls** — No persistent connections, so each request pays the full set-up cost. *(explained in "2. HTTP" above)*

**HTTP client / connection pool** — A *client library* is the code that sends HTTP requests; it keeps a pool of open connections. Creating a new client for each request throws the pool away. *(connection pool in "4. Putting It Together…" above)*

**CNAME chain** — An alias pointing to an alias pointing to another alias; each hop needs its own DNS query, so three hops can triple resolution time. *(CNAME in "1. DNS — The Domain Name System" above)*

</details>

1. **Disabling TLS certificate verification in production.** `InsecureSkipVerify: true`, `verify=False`, `-k` in curl. Disables all server authentication — any server can impersonate any other. This has caused real breaches.
2. **Not following `Retry-After` on 429 responses.** Hammering a rate-limited API without backing off causes permanent rate limiting and IP bans.
3. **Using HTTP/1.0 for inter-service calls.** No persistent connections — every request pays TCP + TLS cost. Use HTTP/1.1+ with keep-alive or HTTP/2.
4. **Creating a new HTTP client per request.** HTTP clients maintain connection pools. Creating a new client per request means no connection reuse — same as HTTP/1.0. Always reuse the client.
5. **Ignoring CNAME chains.** Multiple CNAMEs in sequence each require a separate DNS query. A chain of 3 CNAMEs can triple DNS resolution time.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TTL=0 or very low everywhere** — Disables caching, so every request triggers a DNS query. At 100,000 RPS that is a *DDoS* (Distributed Denial of Service: overwhelming a server with traffic from many sources) — except it is self-inflicted. *(TTL, RPS, denial-of-service explained earlier in this chapter)*

**0-RTT on POST endpoints** — Allowing early data for state-changing requests makes them replayable by an attacker. *(replay attack explained in "3. TLS — Transport Layer Security" above; POST in "2. HTTP" above)* An *endpoint* is one URL path a service answers.

**TLS 1.2 with RSA key exchange / ECDHE suites** — Without forward secrecy. *ECDHE* = Elliptic Curve Diffie-Hellman *Ephemeral*, the key-exchange version that provides forward secrecy; a *cipher suite* is a named combination of algorithms. *(explained in "3. TLS — Transport Layer Security" above)*

**Overloading one HTTP/2 connection** — Setting `max_concurrent_streams` to a huge number (e.g. 10,000) puts thousands of in-flight requests on a single connection; if it fails, they all fail together. In HTTP/1.1 a connection failure drops only one request.

**Certificate hostname mismatch after renaming** — The certificate lists the old name in its SAN, so callers using the new name (or vice versa) get `hostname mismatch`. *(SAN explained in "3. TLS" above)*

</details>

1. **Setting TTL=0 (or very low) on all DNS records.** Eliminates caching — every request causes a DNS query. At 1,000 RPS this is manageable. At 100,000 RPS you are DDOSing your DNS server.
2. **Not accounting for 0-RTT replay attacks.** Enabling 0-RTT on POST endpoints. State-changing operations replayed by an attacker can cause duplicate processing.
3. **Using TLS 1.2 with RSA key exchange (no forward secrecy).** If the server's private key is ever compromised, all past traffic can be decrypted. Use TLS 1.3 (always forward-secret) or enforce ECDHE suites in TLS 1.2.
4. **Overloading one HTTP/2 connection.** Setting max_concurrent_streams too high (e.g., 10,000) means one connection failure drops thousands of in-flight requests simultaneously. A connection failure at HTTP/1.1 drops only one request.
5. **Certificate hostname mismatch after renaming services.** New certificate issued for `new-service-name.internal` but old cert had `old-name.internal`. Callers that haven't updated the hostname get `hostname mismatch` errors.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design, like a bad smell in a kitchen: not proof of failure, but a hint that something is wrong.

**Lookup on every request (TTL=0)** — DNS becomes a *bottleneck* (the narrowest point that limits overall speed, like a bottle neck). *(explained in "DNS Query Latency Budget" above)*

**HTTP/1.0 / `Connection: close`** — Connection churn and high TLS overhead. *(explained in "TLS Handshake Overhead at Scale" above)*

**Manual certificate monitoring** — Relying on a person to remember; it will eventually be forgotten.

**mTLS by hand in application code / service mesh** — Each team re-implementing certificate handling is brittle (breaks easily) and hard to rotate; a service mesh centralises it. *(service mesh in "3. TLS — Transport Layer Security" above)*

**`new RestTemplate()` in a handler** — *Spring* is a Java framework; `RestTemplate` is its class for making HTTP calls; `new` creates a fresh object; a *handler* is the code that processes one incoming request. Creating one per request means no connection pooling and poor speed under load.

</details>

- Service makes DNS lookup on every request (no caching, TTL=0) → DNS becomes a bottleneck at scale
- Inter-service calls use HTTP/1.0 or `Connection: close` → connection churn, high TLS overhead
- Certificate expiry monitored manually → will eventually expire in production
- mTLS implemented by hand in application code → brittle, hard to rotate; use a service mesh
- HTTP clients created per-request (Spring `new RestTemplate()` in handler) → no connection pooling, poor performance under load

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Junior / Senior / Principal engineer** — Increasing levels of experience and responsibility. Juniors treat these protocols as background, seniors tune timeouts and pools, principals treat them as design constraints.

**Timeouts / connection pools** — A *timeout* is the maximum time you wait for a reply before giving up; a *pool* is a set of reusable connections. *(pool in "4. Putting It Together…" above)*

**Eventually consistent / propagation delay / negative caching** — DNS changes spread gradually. *(explained in "1. DNS — The Domain Name System" above)* *Different resolvers at different points in propagation* means some see the new answer while others still hold the old one.

**Blue/green deployment** — Running the old version (blue) and the new version (green) side by side and switching traffic from one to the other. If the switch uses DNS, the TTL window is a hard limit on how fast it can complete.

**Failure model** — The list of ways a system can break and what each break affects. In HTTP/2, one connection failure affects N concurrent streams, so your client must treat "N causally related errors" (errors with the same cause) together and retry them on a new connection.

**Reliability dependency / failure domain** — A *failure domain* is a group of things that can fail together. TLS depends on the CA, the *OCSP responder* (the CA's live status server), and DNS records used for *ACME challenges* (the automatic tests Let's Encrypt runs to confirm you control a domain). Mitigate with *OCSP stapling*, short-lived certificates and not relying on OCSP at high rates. *(OCSP in "3. TLS — Transport Layer Security" above)*

**Zero-trust / infrastructure layer vs application layer** — *Zero-trust* = verify everything, trust nothing by default. Implementing mTLS in the *infrastructure layer* (a service mesh) rather than in each application avoids *partial adoption* (only some teams doing it) and security gaps. *(zero-trust in "3. TLS" above)*

</details>

Junior engineers think of DNS, HTTP, and TLS as "the stuff before my code runs." Senior engineers know the costs and configure timeouts and connection pools. Principal Engineers design systems with these protocols as explicit constraints.

**What Principal Engineers think about:**

1. **DNS is a distributed, eventually consistent system.** It has propagation delays (TTL), caching inconsistency (different resolvers at different points in propagation), and negative caching (NXDOMAIN persistence). When you design a zero-downtime migration or a blue/green deployment, the DNS propagation window is a hard constraint. You cannot make it zero without sacrificing caching.

2. **HTTP/2 changes the failure model.** One connection failure in HTTP/1.1 affects one request. One connection failure in HTTP/2 affects N concurrent streams. Your client must handle this differently — not as "one error" but as "N errors that are causally related and should be retried together on a new connection."

3. **TLS is a reliability dependency.** The CA that issued your certificate, the OCSP responder for revocation checks, the DNS records for ACME challenges — all are failure domains that can cause your service to fail to establish TLS connections. Plan for these failures: cache OCSP responses (stapling), use short-lived certificates with high rotation frequency, don't rely on OCSP at high connection rates.

4. **mTLS is the correct solution for zero-trust service authentication.** But its operational complexity (certificate issuance, rotation, revocation) means it should be implemented at the infrastructure layer (service mesh), not the application layer. Asking every application team to implement mTLS correctly is a recipe for partial adoption and security gaps.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where engineers check a design against a list of questions before building or shipping it.

**DNS TTL / failover time** — How long cached answers live, which sets how quickly callers notice a change. *(explained in "Learning Objectives" above)*

**HTTP client reuse / concurrent connections** — Whether connections are pooled, and how many the pool holds. *(pool in "4. Putting It Together…" above)*

**TLS version / forward secrecy enforced** — Whether old versions are forbidden and key exchange is ephemeral. *(explained in "3. TLS — Transport Layer Security" above)*

**Rotation period / alert lead time** — How often certificates are replaced and how many days before expiry the alarm fires.

**`max_concurrent_streams`, GOAWAY** — HTTP/2 limits and shutdown frames. *(explained in "Scenario 2…" above)*

**DNS cache at the JVM/application layer** — The in-program cache (not just the OS's). *(explained in "1. DNS" above)*

**HTTP version used by clients / ALPN / fall back gracefully** — *ALPN* (Application-Layer Protocol Negotiation) is a small extension to the TLS handshake in which client and server agree on which protocol to speak next (e.g. `h2` for HTTP/2, `http/1.1`). *Fall back gracefully* means that if the client can't do HTTP/2, the server happily talks HTTP/1.1.

**TLS verification bypass** — Any setting that skips certificate checks (`InsecureSkipVerify`), even in staging. *(explained in "Common Beginner Mistakes" above)*

**RTO (Recovery Time Objective)** — The maximum time you can accept to restore service after a failure. If the target RTO is 30 minutes and a certificate renewal takes 60, the plan fails.

</details>

1. What DNS TTL is configured for each external service endpoint? How does this affect failover time during a deployment?
2. Are HTTP clients reused (connection pool) or created per-request? How many concurrent connections does the pool maintain?
3. What TLS version is required for inter-service calls? Is forward secrecy enforced?
4. How are certificates issued and rotated? What is the rotation period? What happens if rotation fails?
5. Is there a monitoring alert for certificate expiry? At what lead time?
6. For services using HTTP/2: what is `max_concurrent_streams` configured to? How does the service handle `GOAWAY` frames?
7. What is the DNS cache TTL at the JVM/application layer (not just the OS resolver)? Is it configured correctly?
8. For external-facing services: what HTTP version do clients use? Is HTTP/2 ALPN negotiated? Does the server fall back to HTTP/1.1 gracefully?
9. Does any service use `InsecureSkipVerify` or equivalent TLS verification bypass — even in staging?
10. What is the recovery procedure if a certificate expires unexpectedly? What is the RTO (Recovery Time Objective)?

---

## Visual / Animation Specification

### Animation 1: DNS Resolution Walk

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written storyboard describing, frame by frame, an animated diagram to be drawn later. A *frame* here is one still step of the animation (not an HTTP/2 frame).

**Cache MISS / HIT** — A *miss* means the answer isn't in the cache, so the search continues; a *hit* means it is, and it's returned instantly. *(cache in "Learning Objectives" above)*

**Browser/application → OS resolver → recursive resolver → root → TLD → authoritative** — The same chain of lookups as in "DNS Resolution Path" above. *(explained there)*

**Globe icon** — A drawing cue: the root servers are shown as a globe, since they serve the whole world.

**Countdown / "15s remaining"** — The TTL ticking down; the second lookup within 30 s is served from cache instantly; when it reaches 0 the entry expires and the walk restarts.

</details>

**Frame 1:** Browser/application asks: "Where is `user-service.internal`?" Arrow to OS resolver.

**Frame 2:** OS resolver checks local cache → MISS. Arrow to recursive resolver (10.0.0.1).

**Frame 3:** Recursive resolver checks cache → MISS. Queries Root NS. Arrow to Root server (globe icon). Root: "Try `.internal` TLD nameserver at 192.168.0.1."

**Frame 4:** Recursive resolver queries .internal TLD NS. TLD: "Try authoritative NS at 192.168.0.10."

**Frame 5:** Recursive resolver queries authoritative NS. Returns: "10.0.1.50, TTL=30s." Animated "TTL=30s" countdown starts.

**Frame 6:** Recursive resolver caches result. Returns IP to OS resolver. OS resolver caches. Application receives IP.

**Frame 7:** Second lookup within 30s → OS cache HIT (instant). Clock shows "15s remaining."

**Frame 8:** 30s later → cache MISS → walk restarts.

### Animation 2: HTTP/2 Multiplexing vs HTTP/1.1

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Split screen** — Two panels side by side so you can compare the two protocols on the same workload.

**Spinner** — The small rotating "loading" icon.

**Sequential vs simultaneous** — On HTTP/1.1 (one connection), request B waits for A, so times add: 2 s + 1 s + 1.5 s = 4.5 s. On HTTP/2, streams 1, 3 and 5 all go out at once, finish in their own time (C in 1 s, B in 1.5 s, A in 2 s), and the total is just the longest, 2 s. *(streams, multiplexing in "2. HTTP — HyperText Transfer Protocol" above)*

**Interleaved frames** — Frames from different streams mixed together on the wire. *(frames in "2. HTTP" above)*

</details>

**Split screen.** Left: HTTP/1.1 (one connection). Right: HTTP/2 (one connection, multiple streams).

**HTTP/1.1 left panel:**
- Request A sent. Loading spinner.
- Response A received (2s).
- Request B sent. Loading spinner. (Sequential)
- Total time: 2 + 1 + 1.5 = 4.5s

**HTTP/2 right panel:**
- Stream 1 (A), Stream 3 (B), Stream 5 (C) all sent simultaneously.
- Frames interleaved on wire (animated).
- Stream 5 (C, 1s) completes first — shown immediately.
- Stream 3 (B, 1.5s) completes.
- Stream 1 (A, 2s) completes.
- Total time: 2s (max of all)

---

## Hands-On Tutorial

### Observing DNS Resolution

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shell / terminal / command line** — A text window where you type commands and the computer prints answers. Everything in these snippets is typed there. A line beginning with `#` is a *comment*: a note for humans that the computer ignores.

**`dig`** — A command-line tool for asking DNS questions and showing the full answer (name, TTL, record type, data).
- `dig +trace user-service.internal` — `+trace` makes dig do the whole walk itself: ask a root server, then the TLD server, then the authoritative one, printing each step, like the "DNS Resolution Path". *Note:* `.internal` is a private name, so this only works inside a network that has that zone; for public names try `dig +trace example.com`.

**`|` (pipe)** — Sends the output of one command into the next. **`grep`** — Filters text, printing only lines that match a pattern. **`-A2`** — "also show the 2 lines After each match". So `dig user-service.internal | grep -A2 "ANSWER SECTION"` shows the part of the reply holding the answer, including its TTL (the number in the second column). *"ANSWER SECTION"* is the heading in dig's output where the actual records appear.

**`systemd-resolve --status`** — Shows the state of the OS's DNS resolver (which DNS servers it uses and what it caches). **`--flush-caches`** — Erases its cache. *Note:* on modern Linux this tool is named `resolvectl` (`resolvectl status`, `resolvectl flush-caches`); `systemd-resolve` still works on older systems. *(systemd-resolved in "1. DNS — The Domain Name System" above)*

**`sudo`** — Runs a command with administrator ("superuser") powers; needed for actions that change the system or inspect all network traffic.

**`tcpdump`** — A tool that *captures* (records) network packets as they pass. **`-i any`** — listen on all network interfaces (an *interface* is a network connection point, like Wi-Fi or Ethernet). **`port 53`** — only show DNS traffic (DNS uses port 53). **`-n`** — don't try to turn IP addresses back into names (faster and less confusing). *(port in "Prerequisites" above)*

</details>

```bash
# Trace full DNS resolution path
dig +trace user-service.internal

# Check TTL of a record
dig user-service.internal | grep -A2 "ANSWER SECTION"

# Check what the resolver caches
systemd-resolve --status

# Flush resolver cache
sudo systemd-resolve --flush-caches

# Observe DNS queries in real-time
sudo tcpdump -i any port 53 -n
```

### Inspecting TLS Handshake

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`openssl`** — A widely used toolkit and command-line program for cryptography and TLS. **`s_client`** — its "pretend to be a TLS client" mode: connects to a server and prints everything about the handshake.

**`-connect service-b.internal:443`** — The server name and port to connect to (443 = standard HTTPS port). **`-tls1_3`** — force TLS version 1.3. **`-status`** — ask the server for its *OCSP staple* (a fresh certificate-status answer). **`-debug`** — print the raw bytes. *(OCSP stapling in "TLS Certificate Verification in Detail" above)*

**`\` at the end of a line** — A *line continuation*: it tells the shell "the command continues on the next line", just for readability. *Note:* in the chapter's first command, the comment `# request OCSP staple` comes after the backslash on the `-status` line. A comment after `\` breaks the continuation (the backslash then escapes the space instead of the newline), so if you copy it literally, remove that comment first.

**`2>&1`** — Every program has two output streams: normal output (1) and error messages (2). `2>&1` merges errors into normal output so both go through the pipe. **`| head -100`** — show only the first 100 lines. **`2>/dev/null`** — throw away error messages (`/dev/null` is the system's "black hole").

**`echo |`** — Sends an empty line into `openssl s_client` so it closes immediately instead of waiting for typed input. **`openssl x509 -noout -dates`** — reads a certificate (the X.509 format) and prints only its start and end dates (`-noout` = don't print the certificate itself). Together the second command prints a server's certificate expiry.

**`openssl verify`** — Checks a certificate chain. **`-CAfile /etc/ssl/certs/ca-bundle.crt`** — the file of trusted root CAs (the trust store). **`-untrusted intermediate.pem`** — extra intermediate certificates, supplied but not trusted by themselves. **`leaf.pem`** — the server's certificate to check. *`.pem`* is a common text file format for certificates and keys. *(trust store, chain in "3. TLS — Transport Layer Security" above)*

</details>

```bash
# Full TLS handshake details
openssl s_client -connect service-b.internal:443 \
  -tls1_3 \
  -status \       # request OCSP staple
  -debug 2>&1 | head -100

# Check certificate expiry
echo | openssl s_client -connect service-b.internal:443 2>/dev/null \
  | openssl x509 -noout -dates

# Verify certificate chain
openssl verify -CAfile /etc/ssl/certs/ca-bundle.crt \
  -untrusted intermediate.pem leaf.pem
```

### Testing HTTP/2

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`curl`** — A command-line program for making web requests and showing the replies. **`-I`** — send a HEAD request and show only the response headers. **`--http2`** — ask to use HTTP/2 (if the server supports it, the first reply line will say `HTTP/2 200`). **`--http1.1`** — force HTTP/1.1 for comparison. *(HEAD, HTTP versions in "2. HTTP" above)*

**`https://service-b.internal/health`** — A URL: the scheme (`https` = HTTP over TLS), the host, and the path `/health`. A **health endpoint** is a page that services expose to report whether they're working (used by load balancers and Kubernetes). *(healthy in "Why This Matters" above)*

**`nghttp -v`** — A command-line HTTP/2 client from the *nghttp2* library (a C implementation of HTTP/2) that prints the individual frames; `-v` = *verbose* (show detail). It must be installed separately.

</details>

```bash
# Check if server supports HTTP/2
curl -I --http2 https://service-b.internal/health

# Force HTTP/1.1 comparison
curl -I --http1.1 https://service-b.internal/health

# See HTTP/2 frames (requires nghttp2)
nghttp -v https://service-b.internal/api/users/1
```

---

## Failure Injection Lab

### Lab: Simulate DNS Propagation Delay

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lab / failure injection** — A hands-on experiment in which you deliberately cause a failure to watch how the system reacts. Learning by breaking things safely.

**Propagation delay** — The time it takes for a change to reach all caches. *(explained in "Principal Engineer Perspective" above)*

**A calls B / `service-b.internal` / `10.0.1.50`** — Service A is the caller; B is registered under a private DNS name pointing to IP `10.0.1.50`. *(explained in "1. DNS — The Domain Name System" and "Importance" above)*

**Resolves and caches (TTL=30s)** — A looks up the name and remembers the answer for 30 seconds. *(explained in "Learning Objectives" above)*

**New pod IP** — When a replacement pod starts, it gets a new address (`10.0.1.51`). *(pod in "Why This Matters" above)*

**Expected timeline** — Immediately after the change A still uses the old address (cached), so the new pod gets no traffic; after 30 s A re-resolves and switches. For Java with infinite caching, A never switches until restarted; the fix is `networkaddress.cache.ttl=30`. *(explained in "1. DNS" above)*

</details>

1. Two services (A calls B). B is registered as `service-b.internal` pointing to `10.0.1.50`.
2. Service A resolves `service-b.internal` and caches it (TTL=30s).
3. Change DNS record to `10.0.1.51` (new pod IP).
4. **Immediately:** Service A still sends to `10.0.1.50` (old pod). New pod on `10.0.1.51` receives no traffic.
5. **After 30s:** Service A's cache expires. Re-resolves. Now sends to `10.0.1.51`.
6. **For Java services with infinite DNS caching:** Service A never re-resolves. Old pod must stay running until A is restarted.
7. **Fix:** Set `networkaddress.cache.ttl=30`. Re-run experiment. Verify A discovers new IP within 30s.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question to test understanding. Try before reading the solutions.

**Conceptual / Architecture / Quantitative** — Three kinds of exercise: explaining ideas, designing a solution, and calculating numbers.

**Hierarchical, distributed architecture vs one central database** — Why does DNS spread responsibility across many servers in a tree instead of keeping one giant list? (Think of scale, reliability and who is allowed to edit what.) *(explained in "1. DNS — The Domain Name System" above)*

**Positive vs negative caching / NXDOMAIN** — Remembering a successful answer vs remembering "does not exist". *(explained in "Learning Objectives" and "1. DNS" above)*

**HTTP-level vs TCP-level HOL blocking** — HTTP/2 fixes the queue at the HTTP layer; TCP below it still delivers in strict order. *(explained in "2. HTTP" above)*

**Forward secrecy; RSA key exchange** — *(explained in "3. TLS — Transport Layer Security" above)*

**0-RTT replay risk; which methods are safe** — *(explained in "3. TLS" and "2. HTTP" above; idempotent methods GET/HEAD)*

**RPS / connection overhead per second / RTT** — Requests per second; the number of round trips wasted setting up connections each second. *(RTT in "Why This Matters" above)* **Connection pool size** — how many open connections you must keep to carry the load. In exercise 6, "50 ms away (RTT)" means each round trip takes 50 ms.

**Certificate pinning** — Clients hard-code which certificate they trust, so rotation must be coordinated. *(explained in "3. TLS" above)* **Zero-downtime rotation** — swapping certificates with no interruption.

**IP migration and TTL=3600** — To move `api.company.com` from `1.2.3.4` to `5.6.7.8`, remember that caches may hold the old IP for up to an hour (3600 s = 60 minutes). A common approach is to lower the TTL well in advance. *(TTL explained in "Learning Objectives" above)*

**Unique service names × instances** — In exercise 9, 500 instances (copies of the program) each look up 1,000 names independently. *Independently* = no shared cache between them.

**`max_concurrent_streams=100`, in-flight** — The per-connection limit on simultaneous requests, and requests currently awaiting a response. *(explained in "Scenario 2…" above)*

</details>

**Conceptual:**
1. Why does DNS use a hierarchical, distributed architecture rather than one central database?
2. What is the difference between negative caching (NXDOMAIN) and positive caching? What failure does each cause in production?
3. HTTP/2 eliminates HTTP-level head-of-line blocking but not TCP-level HOL blocking. Explain the difference.
4. Why does TLS 1.3 provide forward secrecy but RSA key exchange in TLS 1.2 does not?
5. What is the replay attack risk of TLS 0-RTT? For which HTTP methods is 0-RTT safe?

**Architecture:**
6. Your service handles 100,000 RPS. It calls an external API using HTTP/1.1 with a new connection per request. The external API is 50ms away (RTT). Calculate the connection overhead per second in RTTs. What is the minimum connection pool size needed to sustain this throughput?
7. Design a zero-downtime certificate rotation process for a service with 100 clients that have certificate pinning enabled.
8. You need to migrate `api.company.com` from IP `1.2.3.4` to `5.6.7.8` with zero downtime. The current DNS TTL is 3600 seconds. What steps do you take and why?

**Quantitative:**
9. A DNS TTL of 60 seconds, 1,000 unique service names, and 500 application instances each performing DNS lookups independently. How many DNS queries per second does this generate?
10. An HTTP/2 service has `max_concurrent_streams=100` per connection and maintains 10 connections to its downstream. What is the maximum in-flight request count? If one connection is closed, how many in-flight requests are simultaneously affected?

---

## Solutions

### Exercise 6

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Little's Law** — A rule from queueing theory: the average number of items in a system (L) equals the arrival rate (λ, the Greek letter lambda: items per second) multiplied by the average time each item spends in the system (W). In symbols: L = λ × W.
- *Example:* a shop gets 2 customers per second and each stays 30 seconds, so there are on average 2 × 30 = 60 customers inside.

**Concurrent connections** — Connections open at the same instant. At 100,000 connection attempts per second, each lasting 0.1 s: L = 100,000 × 0.1 = 10,000. With 50 ms requests: 100,000 × 0.05 = 5,000 in-flight requests. *(RPS in "DNS Query Latency Budget" above)*

**Threads** — Independent workers inside a program; here, each waiting request ties up one. **Throughput** — requests completed per second. *(throughput in "DNS Query Latency Budget" above)*

**Bold numbers** — Just emphasis on the answers. **"Overhead is unachievable"** — creating 100,000 connections per second, each costing 2 RTTs, would require far more resources than is practical. *Note:* the logic of this solution is a little loose (the "threads = connections" assumption), but the order of magnitude, thousands of concurrent connections, is the point.

</details>

At 100,000 RPS, need 100,000 connections/second (one per request). TCP + TLS = 2 RTTs = 100ms per connection. Thread time per connection: 100ms. To handle 100,000 connections/second each taking 100ms: Little's Law: L = λW = 100,000 × 0.1 = **10,000 concurrent connections** (threads). With pooling: need enough connections that each handles multiple requests. At 50ms round trip per request and 100,000 RPS: L = 100,000 × 0.05 = **5,000 concurrent in-flight requests** minimum. Pool of **5,000+ connections** needed (without pooling the overhead is unachievable).

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**DNS queries per second formula** — queries/s = (instances × unique names) ÷ TTL. Each of the 500 instances refreshes each of 1,000 names every 60 s: 500 × 1,000 = 500,000 lookups per 60 s ≈ 8,333 per second. *(TTL in "Learning Objectives" above)*

**×, ÷, ≈** — Times, divided by, approximately equal.

**"Meaningful load"** — Enough to require sizing the DNS servers for. **Application-level caching** — a shared cache inside the program that reduces lookups by 10–100 times.

</details>

DNS queries per second = (instances × unique_names) / TTL = (500 × 1,000) / 60 = **8,333 queries/second**. This is a meaningful load on a DNS server. Use DNS caching at the application level (reduce effective lookup rate by 10–100×) and ensure DNS infrastructure is sized appropriately.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Maximum in-flight** — 10 connections × 100 streams each = 1,000 simultaneous requests. *(streams explained in "2. HTTP — HyperText Transfer Protocol" above)*

**RST / GOAWAY** — Messages that kill or announce the shutdown of a connection. *(explained in "2. HTTP" and "Scenario 2…" above)*

**Thundering herd** — Many clients all retrying at the same moment and overloading what is left. Here 100 failed requests suddenly hitting the other 9 connections. *Example:* when a shop opens its doors and a huge crowd rushes in simultaneously.

</details>

Maximum in-flight = 10 connections × 100 streams = **1,000 concurrent requests**. If one connection is closed with an RST or GOAWAY: **100 in-flight requests** are simultaneously affected. All 100 receive an error at the same moment — they must all retry, potentially causing a thundering herd on the remaining 9 connections.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question levels** — Questions are graded from Beginner to Principal. Try answering aloud.

**DNS and TTL** — See "Importance" and "Learning Objectives" above. **HTTP/1.1 vs HTTP/2** — see "HTTP Version Timeline" above. **What TLS protects against** — eavesdropping (confidentiality), tampering (integrity) and impersonation (authentication). *(explained in "3. TLS — Transport Layer Security" above)*

</details>

- What does DNS do? What is a DNS TTL?
- What is the difference between HTTP/1.1 and HTTP/2?
- What does TLS protect against?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Resolution from browser to IP** — Walk through the chain in "DNS Resolution Path" above.

**HTTP/2 HOL blocking vs HTTP/1.1 HOL blocking** — Different layers and causes. *(explained in "2. HTTP" above)*

**TLS 1.3 handshake / forward secrecy** — *(explained in "3. TLS" above)*

**mTLS vs standard TLS** — *(explained in "3. TLS" above)*

</details>

- Explain the DNS resolution process from a browser typing a URL to an IP address being returned.
- What is HTTP/2 head-of-line blocking? Is it the same as HTTP/1.1 head-of-line blocking?
- Explain the TLS 1.3 handshake. What is forward secrecy and why does it matter?
- What is mTLS? When would you use it over standard TLS?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Propagation delay under 5 seconds** — A requirement; it implies using a very low TTL (or a service registry rather than DNS). *(explained in "Alternatives" above)*

**Three DNS caching failure modes** — E.g., stale positive answers, stale negative (NXDOMAIN) answers, and language-runtime caches ignoring TTL. *(explained in "1. DNS" above)*

**p999 latency** — The 99.9th percentile: the response time that 99.9% of requests beat, so only 1 request in 1,000 is slower. It describes the slow tail rather than the average. *Percentile example:* if p999 = 800 ms, then 999 of every 1,000 requests finish in 800 ms or less. *Packet loss* of 1% makes HTTP/2's TCP-level HOL blocking show up in these tail numbers. *(explained in "2. HTTP" above)*

</details>

- Design the DNS strategy for a microservices deployment where services need to discover each other with < 5 second propagation delay for IP changes.
- Explain three distinct failure modes that DNS caching can cause in a distributed system.
- A service migrated from HTTP/1.1 to HTTP/2 and p999 latency got worse under 1% packet loss. Explain why and what you would do.

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**500 microservices / 24-hour rotation / automatic revocation** — A design problem at large scale: how to issue and renew certificates for hundreds of services every day, automatically cancelling compromised ones. *(explained in "3. TLS" above)*

**DNS-based blue/green switching** — Using DNS to move traffic between two environments. *(blue/green in "Principal Engineer Perspective" above)* It needs a low TTL, which increases DNS load.

**Every protocol interaction, including kernel** — The *kernel* is the OS core that actually implements TCP and talks to the network card. The question asks you to follow a first call through DNS, TCP, TLS and HTTP and say how each step can fail (e.g. NXDOMAIN, connection timeout, `certificate verify failed`, a 503). *(failure modes in "Learning Objectives" above)*

</details>

- Design a certificate management system for 500 microservices with 24-hour certificate rotation, zero-downtime, and automatic revocation. What are the operational failure modes?
- Your DNS TTL is currently 300s. A new deployment strategy requires DNS-based blue/green switching. What TTL changes are needed, what are the implications for DNS infrastructure load, and what is the minimum switching time?
- Walk through every protocol interaction (DNS, TCP, TLS, HTTP) when one microservice calls another for the first time in a new Kubernetes pod — including what happens in the kernel at each step. At which points can the call fail, and what does each failure look like from the application's perspective?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Application-layer foundation** — The top-layer protocols that services use to find (DNS), talk to (HTTP) and secure (TLS) their conversations. *(explained in "Importance" above)*

**DNS** — Maps names to IPs through a hierarchical, eventually consistent, cached system. TTL controls freshness and failover speed; NXDOMAIN caching can cause startup failures; DNS load balancing is crude and unaware of server health. *(explained in "1. DNS — The Domain Name System" above)*

**HTTP** — Evolved to lower connection costs: 1.1 added keep-alive; 2 added multiplexing and header compression; 3 removed TCP HOL blocking via QUIC. Method semantics (idempotent or not) decide whether retries are safe. *(explained in "2. HTTP — HyperText Transfer Protocol" above)*

**TLS** — Confidentiality, integrity and authentication through a hybrid cryptosystem (asymmetric for handshake, symmetric for data). 1.3 = 1 RTT and mandatory forward secrecy; mTLS adds mutual identity; expired certificates are the most common cause of TLS outages. *(explained in "3. TLS — Transport Layer Security" above)*

**Cold call vs warm call** — A *cold* call is the first one: new DNS lookup + new TCP + new TLS + HTTP, about 3–4 round trips. A *warm* call reuses a cached DNS answer, an open connection and an existing TLS session, about 1 round trip. Pooling and resumption make the difference between ≈0.3 ms and ≈1 ms per call; at 100,000 RPS that is 30 versus 100 CPU-seconds per second. *(RTT, CPU-seconds in "Why This Matters" and "TLS Handshake Overhead at Scale" above)*

</details>

DNS, HTTP, and TLS form the application-layer foundation of inter-service communication:

- **DNS** maps names to IPs via a hierarchical, eventually consistent, cached system. TTL controls cache freshness and failover speed. Negative caching (NXDOMAIN) can cause startup failures. DNS-based load balancing is coarse-grained and health-unaware.

- **HTTP** evolved to solve the cost of new connections: HTTP/1.1 added keep-alive; HTTP/2 added multiplexing and header compression; HTTP/3 eliminated TCP HOL blocking via QUIC. Methods carry semantic meaning (idempotency) critical for retry safety.

- **TLS** provides confidentiality, integrity, and authentication via a hybrid cryptosystem — asymmetric for handshake, symmetric for data. TLS 1.3 reduced handshake to 1 RTT and mandates forward secrecy. mTLS extends this to mutual authentication. Certificate expiry is the leading cause of TLS-related production failures.

- **Together:** A cold call (new DNS + new TCP + new TLS + HTTP) costs ~3–4 RTTs. A warm call (cached DNS + existing connection + existing TLS session) costs ~1 RTT. Connection pooling and session resumption make the difference between 0.3ms and 1ms per inter-service call — at 100,000 RPS this is the difference between 30 CPU-seconds/second and 100 CPU-seconds/second.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅ checklist** — The tick marks are a self-test: if you can explain each line in your own words, you have absorbed the chapter.

**Full DNS resolution path; caching at every layer** — *(see "DNS Resolution Path" above)*

**Java's stale DNS entries** — The JVM can cache lookups indefinitely unless configured. *(see "1. DNS" above)*

**HTTP/2 multiplexing and its remaining limitation** — Many streams on one connection, but TCP HOL blocking remains. *(see "2. HTTP" above)*

**TLS 1.3 handshake and forward secrecy** — *(see "3. TLS" above)*

**Certificate expiry; mTLS and service mesh** — Why it causes outages and how automation prevents it; what mutual authentication adds. *(see "3. TLS" above)*

**Cold vs warm call latency** — *(see "Summary" above)*

</details>

- ✅ The full DNS resolution path and why caching at every layer matters
- ✅ Why Java applications can use stale DNS entries forever (and how to fix it)
- ✅ What HTTP/2 multiplexing gives you vs HTTP/1.1, and what the remaining limitation is
- ✅ What happens during a TLS 1.3 handshake and why forward secrecy matters
- ✅ Why certificate expiry is a top production failure cause and how to prevent it
- ✅ What mTLS adds over TLS and when a service mesh is the right implementation
- ✅ The total latency cost of a cold vs warm inter-service call

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 5 — Infrastructure Networking** — The next lesson, about the equipment and software that route traffic at scale. *(chapter in "Difficulty" above)*

**Load balancers (L4 vs L7)** — Programs/devices that spread incoming requests across servers; L4 looks only at addresses and ports, L7 understands HTTP. *(explained in "1. DNS — The Domain Name System" above)*

**Reverse proxy** — A server that sits in front of other servers, receives client requests on their behalf and forwards them (often also handling TLS and caching). The opposite of a *forward proxy*, which sits in front of clients.

**NAT gateway (Network Address Translation)** — A device that lets many machines with private addresses share a single public address when going out to the Internet, rewriting addresses on the way.

**Service discovery mechanisms** — *(explained in "Learning Objectives" above)*

**Cloud edge / hop** — The *edge* is where outside traffic enters a cloud provider's network. A *hop* is one stop along the path of a request (client → edge → load balancer → service).

**Kubernetes service networking (Chapter 17) / service mesh internals (Chapter 42)** — Later chapters on how Kubernetes routes traffic and how the mesh helpers work. *(Kubernetes, service mesh explained in "Why This Matters" and "3. TLS" above)*

**Direct prerequisite** — A lesson you must understand before another can make sense.

</details>

**Chapter 5 — Infrastructure Networking.** You now understand the protocols. The next step is the infrastructure that routes those protocols at scale: load balancers (L4 vs L7), reverse proxies, NAT gateways, and service discovery mechanisms. You will trace the complete path of a request from a client through the cloud edge, through load balancers, into a service — and understand the trade-offs at each hop. This is the direct prerequisite for understanding Kubernetes service networking (Chapter 17) and service mesh internals (Chapter 42).
