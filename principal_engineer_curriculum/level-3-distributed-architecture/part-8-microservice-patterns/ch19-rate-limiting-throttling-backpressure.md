# Chapter 19 — Rate Limiting, Throttling, and Backpressure

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 19. It builds on earlier chapters, but every term is explained again in these boxes so you can read it on its own.

**Advanced** — A difficulty label meaning the ideas go into fine detail that even many working programmers have not met yet. The topic here (what a busy computer system should do when more work arrives than it can handle) is easy to state but has many subtle traps. Do not be discouraged: every term is explained from scratch in these boxes, and it is normal to read tricky parts twice.

</details>

Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer** — A machine that stores information and follows a list of very precise instructions to transform that information. Phones, laptops and the big machines that run websites are all computers.
- *Analogy:* a tireless, extremely fast clerk who does exactly what a written instruction sheet says.

**Program** — One specific list of instructions that does a job, such as a web browser or the code behind a shopping website. When a program has been started and is working, we say it is *running*.

**Server** — A computer (or a program running on one) whose job is to wait for other computers to ask it for something and then answer. A website lives on servers.
- *Analogy:* a waiter who stands by, takes orders, and brings back food.

**Client** — Whoever asks a server for something: your web browser, a phone app, or another program. In this chapter "client" often means "the caller", a person, an app or a company's software that keeps sending work to our server.

**Request / response** — A *request* is one message from a client saying "please do this" (show me my orders, charge this card). The *response* is the server's answer to it.
- *Example:* tapping "refresh" in a shopping app sends a request for your order list; the server's response contains the list.

**Service** — A program (usually running on one or more servers) that does one well-defined job for other programs, for example a "payment service" or a "search service". Big websites are built from many small services that call each other.

**Capacity / finite capacity** — Capacity is the maximum amount of work something can handle in a given time. "Finite" means it has a limit: a computer cannot do infinite work, because it has only so much processing power, memory and network speed.
- *Analogy:* a restaurant kitchen can cook, say, 50 meals an hour, no matter how many people walk in.

**Saturate** — To fill something up to its capacity, so that it has no room left for anyone else. "A single client can saturate your service" means that one caller sends so much work that the service is fully busy with just that caller.

**Degradation** — Getting worse in a gradual way (slower answers, some errors) instead of stopping completely. "Degradation for all other clients" means that everybody else's experience gets worse too.

**Misbehaving client** — A caller that sends far more requests than expected, either because of a bug (a program stuck in a loop sending a request every millisecond) or on purpose (an attacker or a very greedy scraper).

**Rate limiting** — A rule that says "each client may make at most N requests per unit of time", and requests beyond that are refused.
- *Analogy:* a nightclub bouncer who lets people in at a fixed pace so the room never gets overcrowded.
- *Why it matters:* it is the main subject of this chapter.

**Throttling** — Slowing down or capping work that is being accepted. Later in this chapter you will see that engineers use "rate limiting" for per-client rules and "throttling" for a service protecting itself.

**Producer / consumer** — A *producer* creates pieces of work (messages, events, tasks) and a *consumer* receives and processes them.
- *Analogy:* a baker (producer) putting loaves on a conveyor belt and a packer (consumer) boxing them. If the baker is faster than the packer, loaves pile up.

**Memory (RAM) exhausted** — Memory is the computer's short-term workspace, where a running program keeps whatever it is working on. It is fast but limited in size (for example 8 or 16 gigabytes). "Memory exhausts" means the program has stored so much (for instance a giant pile of waiting work) that no space is left.

**Crash** — A program stops suddenly and unexpectedly because something went wrong (such as running out of memory). Whatever it was doing is lost until someone or something restarts it.

**Backpressure** — A way for a slow receiver to tell a fast sender "slow down, I cannot keep up", so that work never piles up without limit. The word comes from plumbing: when a pipe is blocked, the pressure pushes back toward the source.
- *Analogy:* the packer at the end of the conveyor belt hits a "pause" button that makes the baker stop adding loaves.

**Load shedding** — Deliberately refusing or dropping some work when a system is overloaded, so the rest of the work can still be done well. "Shedding" means getting rid of.
- *Analogy:* a lifeboat that takes only as many people as it can carry, so it does not sink with everyone.

**Traffic spike** — A sudden, large jump in the number of requests, for example when a ticket sale opens or a link goes viral.

**Cascading failure** — A chain reaction where one overloaded or broken part causes the parts that depend on it to fail too, and then the parts that depend on those, and so on.
- *Analogy:* a line of dominoes.

**Platform** — A large system that many other products or customers build on top of, such as a payments platform or a cloud platform.

**System** — A set of programs and machines working together to do something. "The entire platform" means everything in that set.

**Discipline** — A field of practice with its own methods and good habits. "Engineering discipline of saying no gracefully" means: a skilled technique for refusing extra work politely and safely.

**Principal Engineer** — A very senior software engineer who is responsible for the big design decisions that affect many teams.

**Must Know** — A label for topics that every serious engineer in this field is expected to understand, not an optional extra.

**Fail unpredictably under load** — "Load" is how much work a system is being asked to do. Without these protections a system may work fine on a quiet day and then collapse in surprising ways when load grows.

</details>

**Must Know** — Every service has a finite capacity. Without rate limiting, a single misbehaving client can saturate your service and cause degradation for all other clients. Without backpressure, a fast producer can overwhelm a slow consumer until memory exhausts and the system crashes. Without load shedding, a traffic spike can cause cascading failures across the entire platform. Rate limiting, throttling, and backpressure are the engineering discipline of saying "no" gracefully — accepting less work than arrives so that the work you do accept gets done correctly. A Principal Engineer who cannot design these mechanisms is building a system that will fail unpredictably under load.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisites** — Things you are expected to know before starting. This section lists four earlier chapters. This box re-explains the parts you need so you can follow this chapter even if you have not read them.

**Distributed system** — A system made of several computers connected by a network that cooperate to do one job, so that to the user it looks like a single thing. Large websites are distributed systems.
- *Analogy:* a restaurant chain whose branches share one menu and one kitchen standard.

**Failure mode** — A particular way in which something can go wrong, such as "the network is cut" or "the machine runs out of memory". Knowing a system's failure modes lets you plan for them.

**Overload** — Receiving more work than can be handled at once. An overloaded system answers slowly, then errors, and in the worst case stops.

**Cascading failure** — A chain reaction in which one failing component pushes extra work or errors onto the components that depend on it, causing them to fail too. For example: service A is slow, so service B's requests to it pile up, so B runs out of memory and also fails.

**Caching** — Keeping a copy of data in a fast place so it can be fetched again quickly without redoing slow work.
- *Analogy:* keeping your most-used spices next to the stove instead of walking to the pantry every time.

**Redis** — A very popular, very fast database that keeps its data mainly in memory. Programs use it for caches, counters and shared state. In this chapter it stores each client's "how many requests have you made recently" numbers so that many servers can share them.

**Implementation** — The actual working code that carries out an idea. "Rate limiter implementation with Redis" means actual rate-limiting code that uses Redis.

**Message queue** — A waiting line for messages between programs. Producers add messages to the line and consumers take them off. The line lets the two sides work at different speeds.
- *Analogy:* a mailbox between a letter-writer and a letter-reader.

**Kafka** — A widely used system (software) for message queues that handle huge numbers of messages per second. Messages are stored in an ordered log on Kafka's servers and consumers read from it at their own pace.

**Consumer group** — A team of identical consumer programs that share the reading of the same Kafka messages, so that each message is handled by only one member. Adding more members lets the team work through the backlog faster.

**Kubernetes** — Software that runs and manages many copies of programs across many machines: it starts them, restarts them if they die, and can add more copies when busy.

**HPA (Horizontal Pod Autoscaler)** — A Kubernetes feature that automatically adds or removes copies (*pods*) of a program depending on load. A *pod* is the smallest unit Kubernetes runs, usually one copy of one program. "Horizontal" means adding more copies rather than making one copy bigger.

**Scaling / complement** — *Scaling* is adding capacity so you can handle more work. To *complement* means to work well alongside: scaling adds capacity, while rate limiting protects the system during the minutes before the extra capacity arrives.

</details>

Chapter 9 — Distributed Systems Failure Modes (cascading failure, overload)
Chapter 14 — Caching: Redis (rate limiter implementation with Redis)
Chapter 6 — Message Queues (backpressure in Kafka consumer groups)
Chapter 16 — Kubernetes (HPA scaling — complements rate limiting)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block previews the vocabulary of the whole chapter; later blocks go deeper on each item.

**Learning objective** — A statement of what you will be able to do after finishing the chapter.

**Request / client / service** — A *request* is one message asking a server to do something, a *client* is the caller, a *service* is a program that answers requests. *(explained fully in "Importance" above)*

**Rate limiting** — A rule that each client may make at most N requests per period; extra requests are refused. *(explained fully in "Importance" above)*

**Algorithm** — A step-by-step recipe for solving a problem. A rate limiting algorithm is a recipe for deciding "allow this request or refuse it?".

**Window (time window)** — A slice of time, such as "one minute", over which requests are counted.

**Fixed Window** — Count requests in clock-aligned slices (for example 12:00:00 to 12:00:59). When the slice ends, the count resets to zero.
- *Analogy:* a gym that admits 100 people per hour on the hour; at the next hour the counter starts again.

**Sliding Window Log** — Remember the exact time of every request, and on each new request count how many happened in the last N seconds. Very accurate but needs a lot of memory.
- *Analogy:* a security guard who writes down each visitor's arrival time and checks the last hour of the notebook.

**Sliding Window Counter** — A cheaper compromise: keep just two counters (this window and the previous one) and blend them. It gives an estimate close to the sliding log using very little memory.

**Token Bucket** — Picture a bucket that holds "tokens". Tokens are added at a steady rate up to a maximum. Each request must take a token; if the bucket is empty the request is refused. A full bucket lets a burst through.
- *Analogy:* a coin jar topped up with one coin every few seconds; each purchase costs a coin.

**Leaky Bucket** — Picture a bucket with a small hole: requests pour in at the top and drip out of the hole at a fixed speed. If it overflows, the extra is refused. The output is perfectly smooth.

**Trade-off** — A situation where improving one quality (say accuracy) costs you another (say memory), so you must choose. No algorithm here is best at everything.

**Distributed rate limiter** — A rate limiter that works correctly even when many copies of a service (on many machines) share the same limit. The copies need a shared place to keep the counts. Here that place is Redis.

**Lua script** — Lua is a small, simple programming language. Redis can run short Lua programs *inside* itself, which lets several steps happen as one uninterruptible action.

**Redis / Token Bucket with Lua** — *Redis* is a fast in-memory database; combining it with a Lua script is how the chapter makes the token-bucket decision safe when many requests arrive at once. *(Redis explained fully in "Prerequisites" above)*

**Throttling vs load shedding** — The chapter separates three levels: *rate limiting* is about one client's rate, *throttling* is a service limiting how much work it accepts at once based on its own capacity, and *load shedding* is the whole system dropping the least important work when overloaded. Each is defined in detail where it is introduced below.

**Architectural layer** — A place in the chain between the user and your code where you can put a rule. The three named here are:
- *API gateway* — the single front door through which all outside requests enter. It can check each one before it touches your services.
- *Service mesh* — a helper layer that sits beside each service and controls the conversations between services.
- *Application code* — the service's own code.
  
**Backpressure / reactive streams / Kafka consumer patterns** — *Backpressure* is the slow-receiver "pause" signal (see "Importance"). *Reactive streams* is a programming style where the receiver tells the sender how many items it is ready for. *Kafka consumer patterns* are the ways a Kafka reader controls how fast it reads.

**Adaptive Concurrency Limit** — A rule for how many requests may be processed at the same moment (*concurrency*), where the limit adjusts itself automatically by watching how quickly responses come back. "Netflix/AWS" refers to two large companies that popularised this technique.

**Capacity discovery** — Automatically finding out how much work a system can really handle, by testing rather than guessing.

**Priority queue** — A waiting line where more important items are served first, regardless of arrival order.
- *Analogy:* an emergency room that treats the sickest first.

**Request hedging** — Sending a duplicate request to a second server when the first is slow, and using whichever answers first. It shortens the worst-case waits.

**Graceful degradation** — Keeping the most important features working while switching off or simplifying less important ones under stress, instead of failing completely.
- *Analogy:* a shop that closes the gift-wrap counter on a busy day but keeps the tills open.

**Diagnose** — To work out the cause of a problem from its symptoms.

**Thundering herd** — Many clients all doing the same thing at the same instant (for example retrying exactly when a limit resets), creating a giant spike. Named after a stampeding herd.

**Synchronization lag** — The delay before several copies of something share the same up-to-date information. During that gap each copy may make decisions from stale numbers.

**Priority inversion** — When an unimportant task ends up holding something an important task needs, so the important one has to wait behind it.

*Note:* The first objective says "the four rate limiting algorithms" but then names five (Fixed Window, Sliding Window Log, Sliding Window Counter, Token Bucket, Leaky Bucket). The correct count is five.

</details>

By the end of this chapter you will be able to:

1. Explain the four rate limiting algorithms — Fixed Window, Sliding Window Log, Sliding Window Counter, Token Bucket, and Leaky Bucket — and their trade-offs.
2. Implement a distributed rate limiter using Redis (Token Bucket with Lua script).
3. Distinguish between rate limiting (client-level), throttling (service-level), and load shedding (system-level).
4. Design rate limiting at the correct architectural layer: API gateway, service mesh, application code.
5. Explain backpressure and implement it in both reactive streams and Kafka consumer patterns.
6. Apply the Adaptive Concurrency Limit algorithm (used by Netflix/AWS) for automatic capacity discovery.
7. Design load shedding strategies: priority queues, request hedging, and graceful degradation.
8. Diagnose and fix the three common failure modes: thundering herd after rate limit reset, distributed rate limit synchronization lag, and priority inversion.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Outage** — A period when a service is down or so broken that users cannot use it.

**API (Application Programming Interface)** — A defined way for one program to ask another program to do something, usually by sending requests to a web address. GitHub, for instance, lets other programs list repositories or create issues through its API.
- *Example:* a script that asks "give me the list of my issues" is making an *API call*.

**API client / API call** — The program making the request is the *API client*; each individual request it sends is one *API call*. "14 million API calls in 24 hours" means 14,000,000 requests in a day, about 160 per second on average.

**GitHub** — A very large website where programmers store and share code. It is used here as a real-world story.

**Resources (server resources)** — The limited things a server uses to do work: processing power, memory, network bandwidth and open connections. If one client uses most of them, nothing is left for others.

**Disproportionate share** — A far bigger slice than fair. One caller using, say, 40 percent of capacity while thousands of other users share the rest.

**Single actor** — A single party (here one program or user) causing an effect on its own.

**Streaming platform** — A service that delivers video or music over the internet, for example Netflix or Spotify.

**Kafka consumer / lag** — A *Kafka consumer* is a program that reads messages from Kafka. *Lag* is how far behind it is: the number of messages already waiting that it has not yet processed. "Fell behind by 2 hours" means the oldest unprocessed message was 2 hours old. *(Kafka explained fully in "Prerequisites" above)*

**Processing rate vs reading rate** — *Reading* a message means fetching it; *processing* it means doing the actual work. If you fetch faster than you process, the extra messages must be stored somewhere (memory), and memory is finite.

**Memory exhausted** — The program used up all its available memory and could not store more. This usually ends in a crash. *(explained fully in "Importance" above)*

**Restart / backlog / backlogged messages** — After a crash a program is started again (*restart*). A *backlog* is the pile of work that built up while it was away. On restart the program tried to load the whole 2-hour pile at once and crashed again, a *crash loop*.

**Backpressure control** — Having the consumer decide how much it takes in, based on what it can process, rather than taking everything offered. *(Backpressure explained fully in "Importance" above)*

**Sustainable rate** — A speed you can keep up indefinitely without running out of something. Sprinting is not sustainable; jogging is.

**Edge case** — An unusual situation that happens rarely. The text says these overloads are *not* edge cases, because at large scale they happen regularly.

**Production / at scale** — *Production* is the real running system that real users use (as opposed to a practice copy). *At scale* means serving very large numbers of users or requests.

**Fail gracefully vs catastrophically** — *Gracefully* means in a controlled, limited way (some requests are refused, the rest work). *Catastrophically* means everything breaks at the same time. *Rate limiting* and *load shedding* are the tools that make failure graceful. *(both defined in "Importance" above)*

*Note:* The two incidents are told as illustrative stories; exact figures and companies may not match any public report, so treat them as teaching examples rather than verified history.

</details>

In 2020, GitHub experienced a major outage triggered by a single API client that made 14 million API calls in 24 hours, consuming a disproportionate share of API server resources. Without rate limiting per client, this single actor affected every other GitHub user.

In 2021, a streaming platform's Kafka consumer fell behind by 2 hours during a traffic spike. The consumer kept reading messages faster than it could process them. Memory exhausted. The consumer crashed. On restart, it tried to process 2 hours of backlogged messages — immediately crashed again (no backpressure control). The fix: implement backpressure so the consumer processes at its sustainable rate regardless of producer speed.

These are not edge cases. Every production system at scale will face overload. The question is whether the system fails gracefully (rate limiting + load shedding) or catastrophically (everything fails at once).

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that lets you predict how something behaves. You do not need every detail, just a picture that gives the right answers.

**Throughput** — How much work a system finishes per unit of time, for example "1,000 requests per second". It is the "how much" measure of speed.
- *Analogy:* a car factory producing 50 cars per hour.

**Request per second (req/s, RPS)** — The usual unit for throughput of a service: how many requests are handled each second.

**Service capacity** — The highest throughput a service can reach while still answering quickly enough. *(capacity defined in "Importance" above)*

**Latency** — How long one request takes from being sent until the answer arrives, usually measured in milliseconds (ms; one thousandth of a second). It is the "how fast for one" measure.
- *Analogy:* how long you personally wait for your meal, as opposed to how many meals the kitchen makes per hour.

**Acceptable latency** — The slowest answer time you are willing to tolerate. A page that takes 10 seconds to load is usually unacceptable.

**Arrival rate** — How many requests show up per second. If arrival rate is below capacity everything is fine; if it goes above capacity, trouble starts.

**Queue** — A waiting line. Work that cannot be done immediately waits in order. Requests wait in a queue inside a server just as customers wait in line.

**Queue grows / queue overflows** — If requests arrive faster than they leave, the line gets longer (grows), so each new request waits longer, which raises latency. Every real queue has a size limit (memory is finite); past it, new items are thrown away or the program crashes (overflows).

**Dropped (requests)** — Discarded without being served.

**Control** — Being able to choose which requests are refused and when. With a queue overflow, the system drops whichever happens to arrive at the wrong moment, which is random. With rate limiting you choose deliberately.

**Rate limiting / backpressure** — See "Importance". Rate limiting refuses excess at the entrance; backpressure asks the sender to slow down. *(both explained fully in "Importance" above)*

**Propagating upstream** — *Upstream* means toward the source of the work (the caller), *downstream* means toward where the work ends up. To propagate a constraint upstream means to pass the message "we are full" backward along the chain until it reaches the origin.
- *Analogy:* a traffic jam: cars at the front stop, then the cars behind them, and the slowdown spreads backward.

**Physics applied to software** — The author's way of saying that these rules are as unavoidable as natural laws: water cannot flow through a pipe faster than the pipe allows, and a service cannot process more than its capacity.

</details>

> **Rate limiting is physics applied to software. Every service has a throughput capacity — a maximum number of requests per second it can process while maintaining acceptable latency. When arrival rate exceeds service capacity, one of three things happens: (1) the queue grows (latency increases), (2) the queue overflows (requests are dropped), or (3) you limit the arrival rate (rate limiting). Option 3 is the only option that gives you control. Rate limiting is not punishing clients — it is protecting the service and all other clients from the consequences of overload. Backpressure is the complementary mechanism: instead of dropping requests, you signal the producer to slow down, propagating the capacity constraint upstream.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy** — Explaining something unfamiliar by comparing it to something familiar. This section uses a restaurant as the analogy for a service.

**Mapping the analogy to computing** — Restaurant to computer system:
- the *restaurant* is the service;
- the *customers* are requests;
- the *seats and kitchen* are capacity;
- the *waiting line outside* is the queue;
- the *host who decides who gets in* is the rate limiter.

**Walk-in / reservation system** — A *walk-in* arrives without booking; a *reservation system* controls how many people are admitted and when. Rate limiting is a reservation system for requests.

**Fixed window (in the story)** — "50 customers per hour, counter resets on the hour". It sounds fair but has a weakness: everyone who was refused comes back the instant the new hour begins, so a crowd hits at exactly 8 PM. That crowd arriving all at once is the *thundering herd* idea. *(Fixed Window explained fully in "Learning Objectives" above)*

**Thundering herd** — Many clients acting at the very same moment, creating a giant spike. *(explained fully in "Learning Objectives" above)*

**Token bucket (in the story)** — Seats are released gradually (5 per minute) instead of all at once, so people trickle in at a steady pace and the kitchen never sees a flood. A few unused seats can pile up, which allows a small burst. *(Token Bucket explained fully in "Learning Objectives" above)*

**Steady flow / controlled rate** — Work arriving at an even pace instead of in lumps. A kitchen can run at full speed on a steady flow but not on a flood.

**Front-of-house / kitchen** — In restaurants, the *front-of-house* is the dining room staff who greet and seat people; the *kitchen* is where food is made. In the analogy, front-of-house is whatever receives requests and the kitchen is whatever processes them.

**Backpressure (in the story)** — The kitchen tells the front-of-house "we are 15 minutes behind", and the front-of-house stops seating new tables. Nobody's order is thrown away; it is simply delayed *at the entrance*, the cheapest place to wait. *(Backpressure explained fully in "Importance" above)*

**Propagates upstream** — The message "we are full" moves backward from the kitchen toward the door. *(explained fully in "Mental Model" above)*

**Degrades / degradation** — Gets worse. In the story, food comes out late and cold when the kitchen is overwhelmed. *(explained fully in "Importance" above)*

</details>

Think of rate limiting like a restaurant reservation system:

**Without rate limiting:** The restaurant accepts every walk-in. On a Friday night, 200 people arrive. The restaurant seats 50. The other 150 wait in a growing queue. Service for those seated degrades (kitchen overwhelmed). People wait 3 hours. Many leave angry.

**With rate limiting (fixed window):** The restaurant accepts only 50 customers per hour. When the limit is reached: "Sorry, we're full until 8 PM." Customers at 8 PM: flood in (all 150 who were told to come back at 8 simultaneously). Still overwhelming.

**With rate limiting (token bucket):** Each minute, 5 seats become available. Customers are admitted continuously at a controlled rate. No flood at reset time. Steady flow. Kitchen operates at capacity but not over capacity.

**With backpressure:** The kitchen signals the front-of-house: "We're backed up 15 minutes." The front-of-house stops seating new parties until the kitchen clears the backlog. The constraint propagates upstream — not dropped, delayed at the right point.

---

## Visual Explanation

### Rate Limiting Algorithms — Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Rate limiting algorithm** — A recipe a program follows to decide, for each incoming request, "allow" or "reject". The five recipes below differ in memory use, accuracy and how they treat bursts.

**Burst** — A short period in which many requests arrive close together, well above the average pace.
- *Example:* a mobile app that, when opened, sends 10 requests in one second and then none for a minute.

**Counter** — A stored number that goes up by one every time something happens. Counting requests is the simplest basis of rate limiting.

**Timestamp** — A number or text recording the exact moment something happened, such as "12:00:05.123".

**Window / window size / reset** — A *window* is a slice of time over which requests are counted; *window size* is its length (60 seconds here); *reset* is when the count goes back to zero because a new window begins.

**Limit** — The maximum allowed in a window (100 requests in the example).

**1. Fixed Window Counter** — One counter per window: add 1 per request; refuse once it hits the limit; reset to 0 when the next window starts. It is the simplest and cheapest.
- *Boundary burst (the weakness):* in the example 100 requests arrive at second 59 (allowed, they fit in window one) and another 100 at second 61 (allowed, window two has just started). That is 200 requests within about two seconds, double the intended rate of 100 per minute. The drawing with `████ 59 │ 60 │ 61 ████` shows exactly that.
- *Notation:* `│` marks the moment the window resets; `→` means "leads to"; `✅` is a tick meaning "good".

**2. Sliding Window Log** — Keep a list of timestamps, one per request. For each new request, throw away timestamps older than the window length and count what remains.
- *Why accurate:* it always looks at exactly the last 60 seconds, no matter when you ask, so there is no boundary burst.
- *Memory arithmetic in the text:* at 1,000 RPS, each second adds 1,000 timestamps; over 60 seconds that is 60,000 stored entries per user. The text says "At 1M users: 60 billion entries" (1,000,000 × 60,000 = 60,000,000,000). A billion is one thousand million. Storing that is not practical.
- *Entry:* one stored item in a list.
- *Per user / high-cardinality:* *cardinality* is "how many different values exist", here how many different users or keys you must track. *High-cardinality* means millions of distinct users, so any per-user cost is multiplied by millions.

**3. Sliding Window Counter (hybrid)** — Keep only two numbers per user: the count in the current window and the count in the previous window. Estimate the number of requests in the last 60 seconds by adding the full current count to a *fraction* of the previous count. The fraction is how much of the previous window still lies inside the sliding last-60-seconds.
- *Formula in the text:* `Rate = prev_count × (1 - elapsed/window_size) + curr_count`. Here `prev_count` is the previous window's count, `curr_count` is the current window's count so far, `elapsed` is how many seconds into the current window we are, `window_size` is the window length (60), `×` means multiply and `/` means divide. `_` is just part of a name.
- *Worked example:* at t=75 s we are 15 s into the window that started at 60 s. The previous window (0 to 60) had 80 requests; the current has 40. Weight = 1 - 15/60 = 0.75. Estimate = 80 × 0.75 + 40 = 60 + 40 = 100, exactly at the limit.
- *Approximation:* an estimate that is close to but not exactly right. It assumes the previous window's requests were spread evenly. "±0-8%" means the estimate may be off by up to about 8 percent either way (the figure is the chapter's; some published measurements report much smaller errors).
- *Hybrid:* a mixture of two approaches (fixed counters plus a sliding calculation).

**Memory (per user) / bytes / entries** — A *byte* is the unit of computer storage (roughly one letter of text). Fewer counters per user means fewer bytes per user, and so millions of users still fit in memory.

**4. Token Bucket** — A bucket with a maximum size (*capacity*, here 100 tokens) refilled at a constant speed (*refill rate*, here 10 tokens per second). Every request spends one token; with an empty bucket the request is rejected.
- *Why bursts are allowed:* a full bucket holds 100 tokens, so 100 requests can arrive at once and all pass.
- *Why the long-term rate is controlled:* once the bucket is empty, you can only spend tokens as fast as they are added, so over time you cannot exceed 10 requests per second.
- *Reading the ASCII chart:* each row shows the bucket level; the `█` blocks get shorter as tokens are used; `0 ← reject all requests until tokens refill` marks empty; `← 10 tokens/second refill` marks the refill speed. *ASCII art* means diagrams drawn with ordinary keyboard characters.
- *"Redis incr/expire":* *incr* is a Redis command that adds 1 to a stored number; *expire* tells Redis to delete a key after a set time. These commands are enough for the simpler counter algorithms; the full token bucket in the next section uses a small script instead. *(Redis explained fully in "Prerequisites" above)*
- *Notation:* `req/s` means requests per second, `tokens/second` means tokens per second.

**5. Leaky Bucket** — Requests pour into a bucket that has a small hole and drains at a fixed speed; if the bucket is full, new requests spill (are rejected). What comes out is always the same steady rate, with no bursts.
- *Analogy:* a funnel: no matter how fast you pour, the liquid exits at one fixed speed.
- *Use case:* *outgoing* API calls to a *payment processor* (a company such as a card network gateway that actually moves the money). If that company cannot handle bursts, a leaky bucket on your side keeps your calls smooth. *Outgoing* means your service is the caller rather than the server.
- *Difference from token bucket:* the token bucket decides "allow or reject" and lets bursts through; the leaky bucket *smooths* the output rate.

</details>

```
1. Fixed Window Counter:
   Window: 60 seconds. Limit: 100 requests.
   
   Time:   0────────────────30────────────────60│0────────────────30────
   Reqs:   [50 requests here]    [50 requests here]│[50 requests here]
                                                   │
                       Window resets at t=60 ──────┘
   
   Problem: Burst at window boundary:
   t=59: 100 requests arrive → all accepted (within first window)
   t=61: 100 requests arrive → all accepted (new window, reset)
   t=59 to t=61: 200 requests in 2 seconds → 2× the intended rate
   
   ████ 59 │ 60 │ 61 ████
        100    100    = 200 requests in 2 seconds (burst at boundary!)

2. Sliding Window Log:
   Track timestamp of each request. On new request: count requests in last 60s.
   
   Memory: stores every request timestamp
   At 1,000 RPS: 1,000 timestamps/second × 60 seconds = 60,000 entries per user
   At 1M users: 60 billion entries → not practical for high-cardinality rate limiting
   
   Accurate: no boundary burst problem
   Impractical: memory cost at scale

3. Sliding Window Counter (hybrid):
   Current window counter + previous window counter (weighted by time overlap)
   
   Rate = prev_count × (1 - elapsed/window_size) + curr_count
   
   t=75s (within 60-120 window, elapsed=15s from window start):
     prev_count (window 0-60): 80 requests
     curr_count (window 60-120): 40 requests
     Rate = 80 × (1 - 15/60) + 40 = 80 × 0.75 + 40 = 60 + 40 = 100 ✅ exactly at limit
   
   Memory: only 2 counters per user (current + previous)
   Accuracy: slight approximation (±0-8% error vs exact sliding window)
   Best for: high-cardinality rate limiting (millions of users)

4. Token Bucket:
   Bucket capacity: 100 tokens. Refill rate: 10 tokens/second.
   
   Each request: consume 1 token. If bucket empty: reject.
   
   Bucket level:
   100 ████████████████████████████████████████████████
    80 ██████████████████████████████████
    60 ████████████████████████
    40 ████████████████
    20 ████████
     0           ← reject all requests until tokens refill
                                    ← 10 tokens/second refill
   
   Allows burst: if bucket has 100 tokens, 100 requests can arrive simultaneously
   Controls sustained rate: cannot sustain more than 10 req/s long-term
   
   ✅ Allows natural bursts (to capacity)
   ✅ Smoothly controls sustained rate
   ✅ Simple to implement (Redis incr/expire)

5. Leaky Bucket:
   Requests fill a bucket. A "leak" drains the bucket at a fixed rate.
   If bucket overflows: request rejected.
   
   Effect: output is always exactly the configured rate (strictly smoothed)
   Unlike token bucket: no bursts at all — rate is fixed.
   Use case: outgoing API calls where downstream cannot handle bursts (payment processor)
```

---

## Core Concepts

### 1. Token Bucket Rate Limiter — Redis Implementation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it introduces a lot of code vocabulary (Lua, Python, HTTP, Redis) that later blocks reuse.

**Production / most common** — "Production" is the live system real users rely on. The token bucket is called the most common in production because it handles bursts naturally while still enforcing a long-term rate. *(Token Bucket explained fully in "Learning Objectives" above)*

**Burst / sustained rate** — A *burst* is a short rush of requests; the *sustained rate* is the average speed over a long period. *(Burst explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Code / script / source code** — *Source code* is the text of a program written by a human. A *script* is a short program, often run inside another program.

**Programming language** — A strict, precise language used to write instructions for a computer. Different languages suit different jobs. Two appear here: *Lua* (small, embedded in Redis) and *Python* (popular general-purpose language).

**Comment** — A note for human readers that the computer ignores. In Lua a comment starts with `--`; in Python it starts with `#`.

**Variable and `local`** — A *variable* is a named box that holds a value (`local tokens = 5` puts 5 in a box called `tokens`). In Lua, the word `local` means "this box exists only inside this script".

**Number conversion (`tonumber`)** — Values passed to Redis scripts arrive as text. `tonumber("100")` converts the text "100" into the number 100 so arithmetic works.

**`KEYS` and `ARGV`** — The two lists a Redis Lua script receives. `KEYS[1]` is the first *key name* (which stored item to use). `ARGV[1]`, `ARGV[2]`... are the extra *arguments* (settings or values). The number in brackets is the position in the list; Lua counts from 1.

**Key / value / hash** — Redis is like a giant dictionary: a *key* is the name of an entry (`"ratelimit:user:789"`) and the *value* is what is stored. A *hash* is a value that has its own named fields, like a small form with the fields `tokens` and `last_refill`.

**`redis.call(...)`** — The way a Lua script asks Redis to run one of its commands.

**`HMGET` / `HMSET`** — Redis commands to read (*get*) or write (*set*) several fields of a hash at once. `HMGET key 'tokens' 'last_refill'` returns both fields. (`HMSET` is old; newer Redis prefers `HSET` with several fields, though `HMSET` still works.)

**`or` for defaults** — In Lua, `tonumber(state[1]) or capacity` means "use the stored number; if nothing is stored, use `capacity` instead". First-time visitors therefore start with a full bucket.

**Capacity / refill rate / requested** — *Capacity* is the biggest number of tokens the bucket can hold; *refill rate* is how many tokens are added per second; *requested* is how many tokens this one request costs (usually 1).

**Milliseconds (ms)** — One thousandth of a second. Time is passed in milliseconds as a whole number, such as 1705329600123.

**Elapsed time / `elapsed_ms / 1000`** — How much time has passed since the last update. Dividing by 1000 turns milliseconds into seconds so it can be multiplied by tokens per second.
- *Example:* 2,500 ms elapsed at 10 tokens/s gives (2500/1000) × 10 = 25 tokens to add.

**`math.min`, `math.ceil`, `math.floor`** — Standard math helpers. `min(a, b)` picks the smaller; here it stops the bucket from exceeding capacity. `ceil` rounds up (3.2 → 4); `floor` rounds down (3.9 → 3).

**`if ... then ... else ... end`** — A decision: run one set of steps if a condition is true, otherwise another. Lua closes it with `end`. `>=` means "greater than or equal to".

**Deficit and `retry_after`** — The *deficit* is how many tokens are missing (`requested - tokens`). Dividing it by the refill rate gives the seconds until enough arrive; multiplied by 1000 it becomes milliseconds. That is how long a refused client should wait.

**TTL (Time To Live) and `PEXPIRE`** — A TTL tells Redis to delete an entry automatically after a set time. `PEXPIRE key ms` sets that time in milliseconds. Here it is the time to fully refill plus a 1-second buffer; after that a bucket would be full anyway, so deleting it saves memory.

**`return {allowed, math.floor(tokens), retry_after}`** — Sends a three-item list back to the caller: 1 or 0 for allowed, the remaining tokens (whole number) and the wait time.

**Atomic / atomically** — Done as one indivisible step that nothing else can interrupt. Redis runs a whole Lua script in this way.
- *Analogy:* an ATM transaction: checking your balance and withdrawing happen together with nobody else able to sneak in between.

**Race condition / concurrent / interleaving** — *Concurrent* means happening at overlapping times. When two requests are concurrent and their steps *interleave* (alternate), they can both read the same old value before either writes the new one. That bug is a *race condition* (the outcome depends on who "wins the race").

**Double-spend** — The result of that bug here: two requests both see "1 token left", both succeed, and the one token is spent twice. The Lua script prevents it by making read-decide-write atomic.

**Python** — A popular, readable programming language. Python keywords used here:
- `import time` / `import redis` — load ready-made libraries (collections of code written by others) so we can use them.
- `class Name:` — define a blueprint for objects that bundle data and actions. `TokenBucketRateLimiter` is the blueprint.
- `def __init__(self, ...)` — the *constructor*: the function that runs when a new object is made; `self` means "this object". `self.capacity = capacity` stores a setting on the object.
- `def check(self, key: str, requested: int = 1)` — a *method* (a function belonging to the class). `key: str` is a *type hint* (documentation saying key should be text); `= 1` gives a *default value*.
- `-> tuple[bool, int, int]` — a type hint for what is returned: a group of three values (true/false, whole number, whole number).
- `"""..."""` — a *docstring*, a text note describing the function.
- `f"ratelimit:{key}"` — an *f-string*: text with values inserted at `{...}`. If key is `user:789` you get `ratelimit:user:789`.
- `int(time.time() * 1000)` — `time.time()` is the current time in seconds since 1 January 1970 (a *Unix timestamp*); times 1000 gives milliseconds; `int` drops decimals.
- `register_script(...)` — tells Redis client to load the Lua script once so it can be called by name afterward.
- `self._script(keys=[...], args=[...])` — runs the script; `keys=` and `args=` are *keyword arguments*, passed by name.
- `bool(result[0])` — converts 1/0 to True/False; `result[0]` is the first item.
- `return` — hand a value back to whoever called the function.
- `if not allowed:` — run the following lines when `allowed` is false.
- `//` — whole-number division (`2500 // 1000` is 2); `str(...)` turns a number into text.
- `redis.Redis()` — create a connection object to a Redis server running on the same machine by default.
- `limiter = TokenBucketRateLimiter(redis_client=..., capacity=100, refill_rate=10.0)` — make one limiter object: bucket size 100 (burst) and 10 tokens/second (sustained).

**HTTP (HyperText Transfer Protocol)** — The set of rules web browsers and servers use to talk. A request names an action and an address; the response carries a *status code* (a 3-digit number saying what happened), *headers* (labelled extra information) and a *body* (the actual content, often JSON).

**Status code 429** — "Too Many Requests": the standard HTTP answer meaning "you are being rate limited".

**HTTP headers used here** — Headers are `Name: value` lines sent with a response.
- `Retry-After` — how many seconds to wait before trying again.
- `X-RateLimit-Limit` — the maximum allowed.
- `X-RateLimit-Remaining` — how many are still allowed now.
- `X-RateLimit-Reset` — when the allowance renews, as a Unix timestamp. (The `X-` prefix marks a custom, non-official header name.)

**JSON** — A plain-text format for structured data: `{"error": "rate_limit_exceeded"}` means a record with a field `error` whose value is the text after the colon.

**Middleware** — A piece of code that sits in the path of every request and can inspect or stop it before the main handler runs. Here it checks the rate limit first.
- *Analogy:* a security desk in a building lobby.

**`get_user_id(request)` / `handle_request(request)`** — Names of helper functions used but not shown: one finds out who is calling, the other does the real work. *`Response(...)`* builds the HTTP reply.

**API gateway** — The single front door through which outside requests enter a company's systems. Rate limit code often runs here. *(explained fully in "Learning Objectives" above)*

*Note:* In the Python client, `retry_after_ms // 1000` gives 0 when the wait is under one second, so `Retry-After: 0` could be sent; the Hands-On section later adds `+ 1` to avoid this.

</details>

The token bucket is the most common production rate limiting algorithm because it allows natural bursts up to the bucket capacity while enforcing a sustained rate limit.

```lua
-- Redis Lua script: Token Bucket Rate Limiter
-- KEYS[1]: rate limit key (e.g., "ratelimit:user:789")
-- ARGV[1]: bucket capacity (max tokens)
-- ARGV[2]: refill rate (tokens per second)
-- ARGV[3]: requested tokens (usually 1)
-- ARGV[4]: current timestamp (milliseconds)
-- Returns: {allowed (1/0), remaining_tokens, retry_after_ms}

local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])   -- tokens per second
local requested = tonumber(ARGV[3])
local now = tonumber(ARGV[4])           -- milliseconds

-- Load current state: {tokens, last_refill_time_ms}
local state = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(state[1]) or capacity  -- start full
local last_refill = tonumber(state[2]) or now

-- Calculate tokens to add since last refill:
local elapsed_ms = now - last_refill
local tokens_to_add = (elapsed_ms / 1000) * refill_rate
tokens = math.min(capacity, tokens + tokens_to_add)

local allowed = 0
local retry_after = 0

if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
else
    -- Calculate when enough tokens will be available:
    local deficit = requested - tokens
    retry_after = math.ceil((deficit / refill_rate) * 1000)  -- milliseconds
end

-- Save updated state with TTL = time to fully refill + buffer
local ttl = math.ceil((capacity / refill_rate) * 1000) + 1000
redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
redis.call('PEXPIRE', key, ttl)

return {allowed, math.floor(tokens), retry_after}
```

```python
# Python client using the Lua script:
import time
import redis

class TokenBucketRateLimiter:
    def __init__(self, redis_client: redis.Redis, 
                 capacity: int, refill_rate: float):
        self.redis = redis_client
        self.capacity = capacity
        self.refill_rate = refill_rate
        self._script = redis_client.register_script(TOKEN_BUCKET_SCRIPT)
    
    def check(self, key: str, requested: int = 1) -> tuple[bool, int, int]:
        """
        Returns: (allowed, remaining_tokens, retry_after_ms)
        """
        now_ms = int(time.time() * 1000)
        result = self._script(
            keys=[f"ratelimit:{key}"],
            args=[self.capacity, self.refill_rate, requested, now_ms]
        )
        return bool(result[0]), int(result[1]), int(result[2])

# Usage in API gateway / middleware:
limiter = TokenBucketRateLimiter(
    redis_client=redis.Redis(),
    capacity=100,          # burst: up to 100 requests at once
    refill_rate=10.0       # sustained: 10 requests/second
)

def rate_limit_middleware(request):
    user_id = get_user_id(request)
    allowed, remaining, retry_after_ms = limiter.check(f"user:{user_id}")
    
    if not allowed:
        return Response(
            status=429,
            headers={
                "X-RateLimit-Limit": "100",
                "X-RateLimit-Remaining": "0",
                "X-RateLimit-Reset": str(int(time.time() + retry_after_ms / 1000)),
                "Retry-After": str(retry_after_ms // 1000),
            },
            body='{"error": "rate_limit_exceeded", "message": "Too many requests"}'
        )
    
    response = handle_request(request)
    response.headers.update({
        "X-RateLimit-Limit": "100",
        "X-RateLimit-Remaining": str(remaining),
    })
    return response
```

**Why Lua script?** Redis executes Lua scripts atomically — no interleaving of other commands. This prevents the race condition where two concurrent requests both see the same token count and both "succeed" before either deducts tokens (double-spend).

### 2. Sliding Window Counter — High-Cardinality Rate Limiting

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sliding Window Counter** — Keeping two counters (current window, previous window) and blending them to estimate the last full window. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**High-cardinality** — Having a huge number of distinct values to track, here millions of users. Per-user cost gets multiplied by millions. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Memory-efficient** — Using little memory for the job.

**Function and `def`** — A named, reusable block of steps. `def sliding_window_check(redis_client, user_id, limit, window_seconds):` defines a function with four *parameters* (inputs).

**Type hints (`user_id: str`, `-> bool`)** — Optional labels saying what kind of value goes in (`str` is text, `int` is a whole number) and what comes out (`bool` is true/false).

**`O(1)` ("order one")** — A way to say the cost does not grow with the amount of data. "O(1) memory per user" means each user uses the same small amount of memory however many requests they make.
- *Contrast:* `O(n)` would grow in step with n (for instance the Sliding Window Log, which grows with the number of requests).

**Approximate** — Close to correct but not exact; used on purpose to save memory.

**`time.time()` / `now`** — The current time in seconds (a decimal number).

**`//` and `%`** — `//` is whole-number division: `75 // 60 = 1` tells which 60-second window we are in (window number 1 covers 60 to 120). `%` is *modulo*, the remainder: `75 % 60 = 15`, which is how many seconds into the window we are.

**Window number as part of the key** — Each window has its own Redis key like `ratelimit:alice:1`, so when the window number changes, the counter starts fresh automatically. The previous window's key is `...:0`.

**f-string** — Text with values inserted using `{ }`, such as `f"ratelimit:{user_id}:{current_window}"`. *(explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

**Pipeline** — A way to send several Redis commands in one trip across the network and get all answers back together. That saves time because the network trip is the slow part.
- *Analogy:* handing the waiter your whole order at once rather than one dish at a time.
- `pipe.execute()` actually sends the batch; `results[0]` is the answer to the first command, `results[2]` to the third.

**Redis commands used** — `incr key` adds 1 to a number and returns the new value (starting from 0 if it did not exist); `expire key seconds` deletes the key after that many seconds (here two windows, so the previous window's key survives long enough to be read); `get key` reads a value; `decr key` subtracts 1.

**`int(results[2] or 0)`** — If the previous window's key does not exist, `get` returns nothing (`None`); `or 0` then substitutes 0, and `int(...)` converts the stored text to a number.

**`prev_weight` and `estimated_count`** — The share of the previous window still inside the sliding window (`1 - elapsed / window_seconds`), and the final estimate `prev_count * prev_weight + current_count`. The `*` sign means multiply.

**Undo the increment (`decr`)** — The code adds 1 *first* and then checks; if the request is refused, it subtracts 1 again so refused requests do not use up allowance. (In very busy systems the add-then-check-then-undo sequence is not atomic, so two simultaneous requests may briefly overshoot; acceptable for an approximate limiter. *Atomic* is explained in "1. Token Bucket Rate Limiter — Redis Implementation" above.)

**Return values (`True` / `False`)** — The function returns `False` when the caller is rate limited and `True` when allowed.

**Memory arithmetic in the comments** — Per user: 2 keys × about 50 bytes = 100 bytes. For 10 million users: 10,000,000 × 100 bytes = 1,000,000,000 bytes = 1 GB (gigabyte, about a billion bytes), which fits in an ordinary server's memory. The log approach would store 1,000 timestamps × 8 bytes each = 8,000 bytes per user; times 10 million is 80 billion bytes = 80 GB, too much.
- *Notation:* `×` is multiply, `vs` is "versus" (compared with), `~` is "about".

</details>

For rate limiting millions of users, the sliding window counter is more memory-efficient:

```python
def sliding_window_check(redis_client, user_id: str, 
                          limit: int, window_seconds: int) -> bool:
    """
    Sliding window counter: approximate rate limiting with O(1) memory per user.
    """
    now = time.time()
    current_window = int(now // window_seconds)  # e.g., 75s → window 1 (60-120s range)
    prev_window = current_window - 1
    
    current_key = f"ratelimit:{user_id}:{current_window}"
    prev_key = f"ratelimit:{user_id}:{prev_window}"
    
    # Use pipeline for atomicity and performance:
    pipe = redis_client.pipeline()
    pipe.incr(current_key)
    pipe.expire(current_key, window_seconds * 2)  # keep 2 windows
    pipe.get(prev_key)
    results = pipe.execute()
    
    current_count = results[0]
    prev_count = int(results[2] or 0)
    
    # Weight previous window by time overlap:
    elapsed = now % window_seconds  # seconds into current window
    prev_weight = 1 - (elapsed / window_seconds)
    
    estimated_count = prev_count * prev_weight + current_count
    
    if estimated_count > limit:
        # Undo the increment (we already incremented before checking):
        redis_client.decr(current_key)
        return False  # rate limited
    
    return True

# Memory per user: 2 Redis keys × ~50 bytes = 100 bytes
# At 10M users: 10M × 100 bytes = 1 GB (manageable)
# vs Sliding Window Log: 10M × 1000 timestamps × 8 bytes = 80 GB (not manageable)
```

### 3. Rate Limiting Taxonomy — Where to Apply

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it covers many named tools and configuration keys.

**Taxonomy** — A classification: sorting things into labelled groups. Here, rate limits are sorted by where in the system they live.

**Layer** — One level in a stack of defences. A request passes through several layers on its way to your code, and each can apply limits.

**Semantics** — The meaning of a rule: what exactly it counts and who it counts. Different layers have different semantics (per-IP, per-user, per-service).

**IP address** — A number like `203.0.113.7` that identifies a device on the internet. Limiting by IP means "no more than N requests from this address".

**API key** — A secret text code a customer includes with each request so the server knows which customer is calling. Limiting by API key means per-customer limits.

**CDN (Content Delivery Network)** — A worldwide network of servers that sit between users and your servers, answering requests from a nearby location and absorbing abuse. Cloudflare is a well-known CDN. "Edge" means these outermost servers closest to the user.

**API gateway** — The single front door for outside requests. Nginx, Kong and AWS API Gateway are products that can act as one. *(API gateway explained fully in "Learning Objectives" above)*

**Nginx** — Very popular web server software that is also often used as a gateway or *reverse proxy* (a middleman that receives requests and forwards them to the real servers).

**Kong** — An API gateway product (built on Nginx) with plugins such as rate limiting.

**AWS API Gateway** — Amazon's managed gateway service, in Amazon Web Services (AWS, Amazon's cloud-computing platform where companies rent computers).

**Cloudflare** — A company whose CDN and security network sits in front of websites.

**Nginx config lines** — These are *directives* (instructions) in Nginx's configuration file:
- `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;` — define a limit named `api_limit`. `$binary_remote_addr` is the client's IP address (a *variable* Nginx fills in). `zone=api_limit:10m` reserves 10 megabytes of memory to remember each client. `rate=10r/s` means 10 requests per second.
- `$http_x_api_key` — the value of the `X-API-Key` header, so the limit is per API key.
- `server { ... }` / `location /api/ { ... }` — define a site and the rules for web addresses that start with `/api/`.
- `limit_req zone=api_limit burst=20 nodelay;` — apply the named limit; `burst=20` lets up to 20 extra requests above the rate be accepted; `nodelay` means serve them immediately rather than slowing them down.
- `limit_req_status 429;` — return status 429 when rejecting.

**Service mesh** — A layer that manages the conversations between services inside a system. Each service gets a helper program beside it (a *sidecar*) that handles the traffic, so rules like rate limits can be applied without changing the service's code.
- **Istio** — a popular service mesh product. **Envoy** — the high-performance proxy program Istio uses as its sidecar.

**Sidecar** — A helper program that runs next to the main program (as a motorbike sidecar rides beside the bike) and handles networking chores for it.

**Pod** — The smallest unit Kubernetes runs, usually one copy of a service (plus any sidecars). *(Kubernetes explained fully in "Prerequisites" above)*

**YAML configuration** — A text format using indentation to describe settings: `name: value` pairs and `-` for list items. The Envoy snippet is YAML.

**Envoy local rate limit keys** — 
- `name: envoy.filters.http.local_ratelimit` — selects the *filter* (plug-in step) that limits requests; *local* means each Envoy keeps its own token bucket without calling out.
- `token_bucket: max_tokens: 1000, tokens_per_fill: 100, fill_interval: 1s` — a token bucket holding up to 1000, adding 100 every second (so 100 per second sustained, burst of 1000).
- `filter_enabled` / `filter_enforced` — whether the filter is evaluated and whether its rejections are actually applied. `numerator: 100` over `denominator: HUNDRED` means 100/100 = 100 percent of requests. (You can set less than 100 percent to try a rule on a sample.)
- `default_value` — the value used when no override exists.

**Envoy global rate limit** — A mode where Envoy asks a separate *rate limit service* over *gRPC* (a fast way for programs to call each other over the network) how many requests are allowed across *all* pods, usually keeping the counts in Redis.
- `route_config`, `virtual_hosts`, `rate_limits`, `actions` — nested sections describing which requests are subject to which limit.
- `header_value_match` with `descriptor_value: api_request` — match requests by a header and label them `api_request` so the limit service can count that label.
- `name: :path` and `string_match: prefix: /api/` — match when the request's *path* (the part of the web address after the site name) starts with `/api/`.

**Application layer / business logic** — *Business logic* is the code that implements what the company actually does (orders, payments). Rate limiting at this layer can use that knowledge, for example "bulk export counts more than a single read".

**Tenant** — One customer organisation using a shared system. "Per-tenant" means limits for each customer organisation separately.

**Tiered rate limiting / tiers** — Different limits for different subscription levels. The example has *Free* (100 requests per minute, burst 10), *Pro* (1,000/min, burst 100) and *Enterprise* (10,000/min, burst 1,000). `req/min` means requests per minute.

**JWT (JSON Web Token) and claim** — A signed text token given to a user after login that says who they are. A *claim* is one fact stored inside it, such as `tier: pro`. The rate limiter can read it and choose the right limit, with no database lookup.

**Outbound calls / external API / payment processor / email provider** — *Outbound* means calls your service makes to someone else's service (rather than receives). Payment processors move money; email providers send email. They have their own limits.

**Stripe** — A company whose service lets businesses accept card payments over the internet.

**Leaky bucket (outbound)** — A smoothing rate limiter used to keep your outgoing calls at a steady 80 per second so you never hit the other side's 100 per second limit; the 20 percent unused is *headroom* (safety margin). *(Leaky Bucket explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Granularity** — How fine-grained a rule is. IP-level is coarse (many users may share an IP); per-user per-operation is fine.

**Layer 4 label** — The text calls this layer "Database / External API", but its example is about limiting *your own outbound calls* to outside services.

</details>

Rate limiting operates at multiple layers, each with different semantics:

```
Layer 1: External (API Gateway / CDN)
  What: limit requests per client IP, API key, or user
  Where: Nginx, Kong, AWS API Gateway, Cloudflare
  Why: protect services from external overload and abuse
  
  Example (Nginx rate limiting):
  limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
  limit_req_zone $http_x_api_key zone=key_limit:10m rate=100r/s;
  
  server {
    location /api/ {
      limit_req zone=api_limit burst=20 nodelay;
      # 10 req/s steady, burst up to 20 without delay, then reject
      limit_req_status 429;
      
      limit_req zone=key_limit burst=200 nodelay;
      # API key clients: 100 req/s steady, burst 200
    }
  }

Layer 2: Service Mesh (Istio / Envoy)
  What: limit service-to-service request rates
  Where: Envoy sidecar configuration
  Why: prevent one internal service from overwhelming another
  
  Envoy local rate limit filter:
    name: envoy.filters.http.local_ratelimit
    typed_config:
      token_bucket:
        max_tokens: 1000
        tokens_per_fill: 100
        fill_interval: 1s  # 100 req/s sustained, burst 1000
      filter_enabled:
        default_value:
          numerator: 100    # 100% of requests subject to rate limit
          denominator: HUNDRED
      filter_enforced:
        default_value:
          numerator: 100
          denominator: HUNDRED
  
  Envoy global rate limit (via gRPC rate limit service):
    route_config:
      virtual_hosts:
        rate_limits:
          - actions:
              - header_value_match:
                  descriptor_value: api_request
                  headers:
                    - name: :path
                      string_match:
                        prefix: /api/
    # Rate limit service: checks global rate (across all pods) via Redis

Layer 3: Application (service code)
  What: limit at business logic level (per-user, per-tenant, per-operation-type)
  Where: middleware in the service itself
  Why: differentiated rate limits by user tier, operation cost
  
  Example (tiered rate limiting):
    Free tier:    100 req/min, burst 10
    Pro tier:     1000 req/min, burst 100
    Enterprise:   10000 req/min, burst 1000
    
    Each tier: different token bucket configuration
    User tier stored in JWT claim → rate limiter reads tier → applies policy

Layer 4: Database / External API
  What: limit outbound calls to external APIs (payment processors, email providers)
  Where: service code, before calling external APIs
  Why: external APIs have their own rate limits; exceeding them causes 429 errors
  
  Example: Stripe API rate limit (100 write ops/second):
    Outbound rate limiter: leaky bucket at 80 ops/second (leave 20% headroom)
    If queue backs up: reject new requests or queue them (don't block callers)
```

### 4. Distributed Rate Limiting — The Synchronization Challenge

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Synchronization** — Keeping several separate copies or participants in agreement about shared information. Here: all pods must agree how much of the global limit has been used.

**Pod / `payment-service`** — A *pod* is one running copy of a program in Kubernetes. `payment-service` is the (made-up) name of a service that handles payments; "10 pods" means ten copies of it behind one address. *(Pod explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Local vs global limit** — A *local* limit is enforced by each pod on its own; a *global* limit is one total across all pods together.
- *Example:* a global limit of 1,000 req/second spread over 10 pods.

**Option A (limit = global ÷ pods)** — Give each pod an equal slice (1000 / 10 = 100 req/s). Problems named in the text:
- *Underutilization* — using less than what is allowed: if traffic is uneven, a busy pod rejects while quiet pods leave their slice unused, so the total is under 1,000.
- *Scaling changes the total* — with 12 pods, 12 × 100 = 1,200, so the global limit is silently violated.
- *Restart burst* — a freshly started pod begins with a full bucket, allowing a burst.

**Option B: central Redis** — Every pod asks one shared Redis for each request, so counts are exact. *(Redis explained fully in "Prerequisites" above)*
- *Latency of 0.3-1 ms* — a *millisecond* is a thousandth of a second; each check costs that much waiting time because it crosses the network.
- *Round trip* — sending a message and getting the reply.
- *RPS (requests per second)* — 10,000 RPS per pod × 10 pods = 100,000 Redis calls per second, which Redis can handle.
- *Critical path* — the chain of steps every request must pass through; if Redis is in it, a Redis problem hurts every request.
- *Outage* — the system is down.
- *Fail open vs fail closed* — what to do when the limiter cannot be consulted. *Fail open* means let all traffic through (safe for availability, risky for overload). *Fail closed* means reject everything (safe from overload, but now the rate limiter's failure has taken down the service).
- *Rationale* — the reasoning behind a choice.
- *Tradeoff* — gaining one benefit by giving up another.

**Option C: gossip** — *Gossip* is a technique where nodes periodically tell each other what they know, like office rumours spreading. Each pod keeps a local token bucket and shares its token count with the others every 100 ms. The cost is a short window in which pods have stale information, so the limit can be briefly exceeded. *Use when* Redis's latency is too high; *SLO (Service Level Objective)* is a measurable target for performance, such as "under 1 ms".

**Option D: gateway** — Do all limiting at the one front door, so pods do not need their own limit. Best for limits on external callers; unsuitable when the rule needs per-user information that only the pod has.

**Approximate rate limiter (code)** — To avoid asking Redis for every request when traffic is enormous, each process keeps a small local counter and talks to Redis only every N requests.
- *The comment arithmetic* — "At 1M RPS even 1 ms Redis round-trip = 1000 Redis calls/second overhead" is not quite right: one million requests each needing a call would be one million calls per second. What the code achieves is cutting calls by the sync interval (one call per 100 requests).
- `class ApproximateRateLimiter:` — a blueprint for limiter objects; the triple-quoted text is its description (*docstring*).
- `SYNC_EVERY = 100` — a *constant* (a value that does not change) in capital letters by convention.
- `def __init__(self, redis_client, key, limit_per_second)` — the constructor; `self.local_tokens = limit_per_second` starts the local allowance full.
- `self.request_count += 1` — add one to the counter (`+=` means "increase by").
- `% self.SYNC_EVERY == 0` — the remainder when dividing by 100 is 0 only every 100th request; `==` means "is equal to".
- `-> bool` and `return True/False` — says the method gives back true or false.
- `_sync_with_redis` — the leading underscore is a convention for "internal helper, not for outside use".
- `decrby(key, n)` / `incrby(key, n)` — Redis commands to subtract/add n to a stored number; `decrby` returns the new value.
- *Overdraft* — taking out more than the balance; when Redis says the shared total went negative, this pod stops allowing requests.
- `min(remaining, self.limit)` — picks the smaller of the two numbers, so the local allowance never exceeds the limit.
- `time.time()` — the current time in seconds, used to work out how many tokens to refill since the last sync.
- *Overshoot* — going beyond the limit by a small percentage between syncs, which this design accepts.

</details>

In a distributed service (10 pods of payment-service), each pod has a local rate limiter. The question: how do you enforce a global limit across all pods?

```
Problem: Global rate limit = 1000 req/second. 10 pods.
  
  Option A: Local per-pod limit = 100 req/second (1000 / 10 pods)
    Problem 1: if some pods are busier than others, total < 1000 (underutilization)
    Problem 2: if pods scale (12 pods now), global limit becomes 1200 (limit violated)
    Problem 3: on pod restart, the new pod has full capacity → burst

  Option B: Central Redis rate limiter (global)
    All pods check Redis for each request
    Accurate: globally enforced
    Risk: Redis becomes critical path. Redis latency: 0.3-1ms per request.
           At 10,000 RPS per pod × 10 pods: 100,000 Redis calls/second → feasible
    Risk: Redis outage → rate limiter unavailable → fail open (allow all) or fail closed (reject all)?
    
    Design decision: fail open (allow all traffic through if Redis is down)
    Rationale: brief Redis outage → brief unthrottled traffic is acceptable risk
               vs: brief Redis outage → all traffic rejected (service unavailable)
    
  Option C: Gossiped rate limit state (token bucket synchronized across pods)
    Each pod maintains local token bucket
    Pods gossip current token count to each other periodically (every 100ms)
    Tradeoff: 100ms lag → brief over-limit during gossip interval
    Use when: Redis latency is unacceptable (< 1ms SLO)

  Option D: Rate limit at gateway (before reaching pods)
    Single gateway enforces global rate limit
    Pods don't need to rate limit independently
    Best for: external API rate limiting
    Not suitable for: per-user limits at pod level (gateway must have user context)
```

**Approximate rate limiting for very high throughput:**
```python
# At 1M RPS, even 1ms Redis round-trip = 1000 Redis calls/second overhead
# Solution: local approximate rate limiter with Redis sync every N requests

class ApproximateRateLimiter:
    """
    Local rate limiter that syncs with Redis periodically.
    Allows N% overshoot but avoids per-request Redis calls.
    """
    SYNC_EVERY = 100  # sync every 100 requests
    
    def __init__(self, redis_client, key, limit_per_second):
        self.redis = redis_client
        self.key = key
        self.limit = limit_per_second
        self.local_tokens = limit_per_second  # start full
        self.request_count = 0
        self.last_sync = time.time()
    
    def check(self) -> bool:
        self.request_count += 1
        
        # Sync with Redis every SYNC_EVERY requests:
        if self.request_count % self.SYNC_EVERY == 0:
            self._sync_with_redis()
        
        if self.local_tokens > 0:
            self.local_tokens -= 1
            return True
        return False
    
    def _sync_with_redis(self):
        # Subtract consumed tokens from Redis:
        consumed = self.SYNC_EVERY
        remaining = self.redis.decrby(self.key, consumed)
        if remaining < 0:
            # Overdraft: we consumed more than allowed
            self.local_tokens = 0
        else:
            self.local_tokens = min(remaining, self.limit)
        
        # Refill Redis tokens based on elapsed time:
        elapsed = time.time() - self.last_sync
        refill = int(elapsed * self.limit)
        if refill > 0:
            self.redis.incrby(self.key, min(refill, self.limit))
            self.last_sync = time.time()
```

### 5. Throttling — Service-Level Admission Control

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Admission control** — The decision, made when a request arrives, about whether to let it into the system at all or turn it away. Think of a doorman at a club.

**Client-centric vs service-centric** — Rate limiting looks at *who* is calling ("this user sent too many"). Throttling looks at *the service itself* ("I am too busy right now, no matter who you are").

**Concurrency** — How many things are being worked on at the same moment. Here it is the number of requests a service is processing simultaneously.
- *Analogy:* how many tables a waiter is serving at once.

**In flight** — A request that has been accepted but not yet answered. "In-flight count" is the number of such open requests.

**Max concurrency** — The highest number of in-flight requests you allow. Above it you refuse new ones.

**503 Service Unavailable** — The HTTP status code meaning "the server cannot handle this right now, try later". Unlike 429 it is not about the caller's behaviour but the server's state. *(HTTP status codes explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

**Throughput** — Work finished per second, here "requests per second" (RPS). *(explained fully in "Mental Model" above)*

**Latency** — Time one request takes; here 100 ms (milliseconds, thousandths of a second). *(explained fully in "Mental Model" above)*

**Little's Law** — A simple relationship from queueing theory: the average number of items inside a system equals the arrival rate multiplied by the average time each spends there. Rearranged: `Throughput = concurrency / latency`.
- *Worked example:* to serve 1,000 requests per second with each taking 0.1 second (100 ms), you need 1,000 × 0.1 = 100 requests in flight at a time. That is the "optimal" max concurrency.
- *Analogy:* a cafe where each customer stays 10 minutes and 6 arrive per minute needs about 60 seats.

**Queue buildup** — If you accept more than the system can process, extra requests wait in a queue, each making the wait for later ones longer. So accepting more can *increase* latency rather than throughput.

**Retry** — The caller sends the same request again after a failure. *Retries later* is healthy; *immediate retries* add load.

**Java** — A widely used programming language for large business systems. *Spring Boot* is a popular Java toolkit for building web services quickly.

**Java code, line by line**
- `private final Semaphore concurrencyLimiter = new Semaphore(100);` — `private` means only this class may use it; `final` means it never gets reassigned; `new Semaphore(100)` creates a *semaphore* with 100 *permits*.
- **Semaphore** — a counter of permits. A task must take a permit before working and give it back after. When the permits run out, others cannot proceed.
  - *Analogy:* a parking lot with 100 spaces: each car takes one and frees it when leaving.
- `public ResponseEntity<?> handleRequest(Request request) { ... }` — a method (named block of code) that accepts a request and returns a web response; `ResponseEntity<?>` is Spring's object representing a full HTTP reply, with `<?>` meaning "any type of body".
- `if (!concurrencyLimiter.tryAcquire(0, TimeUnit.MILLISECONDS))` — try to take a permit, waiting at most 0 milliseconds (i.e. do not wait); `!` means "not", so the branch runs when no permit was available.
- `return ResponseEntity.status(503).header("Retry-After", "1").body(Map.of("error", "..."))` — build a 503 reply with a `Retry-After: 1` header and a small key-value body (`Map.of` makes a lookup table).
- `try { return processRequest(request); } finally { concurrencyLimiter.release(); }` — do the work, and *always* give the permit back afterward, even if an error occurs (`finally` runs in every case).

**Retry-After header** — A header telling the client how many seconds to wait before retrying.

*Note:* In real Java, `tryAcquire` with a timeout can throw an `InterruptedException`, so the method must handle or declare it; the snippet is simplified. A zero-timeout call can also be written `tryAcquire()`.

</details>

While rate limiting is client-centric (limit per user/API key), throttling is service-centric: the service limits its own concurrency based on its current capacity.

```
Concurrency-based throttling:
  Service measures: how many requests are currently in flight?
  If in-flight > max_concurrency: reject new requests (503 Service Unavailable)
  
  Max concurrency = optimal throughput point (Little's Law):
  Throughput = concurrency / latency
  
  At target latency 100ms, target throughput 1000 RPS:
  Max concurrency = 1000 × 0.1 = 100 concurrent requests
  
  If concurrency > 100: service is likely under heavy load
                        Accepting more requests will INCREASE latency (queue buildup)
                        Better to reject → caller retries later → load naturally reduces

Java (Spring Boot / Semaphore-based):
  private final Semaphore concurrencyLimiter = new Semaphore(100);
  
  public ResponseEntity<?> handleRequest(Request request) {
    if (!concurrencyLimiter.tryAcquire(0, TimeUnit.MILLISECONDS)) {
      return ResponseEntity.status(503)
        .header("Retry-After", "1")
        .body(Map.of("error", "Service at capacity. Please retry."));
    }
    try {
      return processRequest(request);
    } finally {
      concurrencyLimiter.release();
    }
  }
```

### 6. Adaptive Concurrency Limit (Netflix/AWS Pattern)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Static vs adaptive** — A *static* limit is a fixed number chosen in advance (for example "100 at once"). An *adaptive* limit changes itself while the system runs, based on measurements.
- *Analogy:* a fixed speed limit sign vs a car that slows down when it senses rain.

**Concurrency limit** — The maximum requests handled at once. *(Concurrency explained fully in "5. Throttling — Service-Level Admission Control" above)*

**Deployment** — Putting a new version of a program into the live system. "Before deployment" means before the limit is ever tested against real traffic.

**Dependency / downstream dependency** — Another service or database your service needs to do its job. If the database is slow, your service is slow too.

**Optimization** — Making code faster. A faster service can safely take more concurrent work, which a fixed number would not notice.

**Gradient** — The slope: how much one thing changes when another changes. Here: how much latency rises when concurrency rises. If latency stays flat as you add load, there is spare capacity; if it shoots up, you are at the limit.

**RTT (Round-Trip Time)** — The time from sending a request to getting its response. *(Round trip explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*
- **`rtt_noload`** — the lowest RTT seen recently, which approximates how fast the service is when not busy (the "capacity baseline").
- **`rtt_actual`** — the current measured RTT, smoothed with an *exponential moving average* (a running average that weights recent values more and old values less).

**Error rate / goodput** — *Error rate* is the fraction of requests that fail. *Goodput* is the throughput of requests that actually *succeeded*: `throughput × (1 - error_rate)`. If you handle 1,000 per second and 10 percent fail, goodput is 900.

**Gradient formula** — `gradient = rtt_noload / rtt_actual`. If responses are as fast as the best case, the ratio is about 1; if they are twice as slow, it is 0.5.

**New limit formula** — `new_limit = current_limit × gradient + sqrt(current_limit)`.
- `×` multiplies the limit by the gradient (shrinks it when things slow down).
- `sqrt` is the *square root* (sqrt(100) = 10, because 10 × 10 = 100). Adding it gives a small steady push upward so the algorithm keeps *exploring* whether more capacity is available. That is the *additive increase* part.
- `≈` means "approximately equal"; `>>` means "much greater than"; `<` means "less than".

**Min/max limit** — Safety bounds: never go under 4 concurrent requests and never over 1,000.

**Self-calibrating** — Adjusts itself to reality without a human choosing numbers.

**Netflix** — A video-streaming company that published and open-sourced a library called *concurrency-limits* for this technique. **Gradient2** is the name of one algorithm in it. *(Note: the real Gradient2 algorithm also adds a queue-size allowance and smoothing; the chapter's formula is a simplified form.)*

**AWS (Amazon Web Services)** — Amazon's cloud platform, where companies rent computers.

**resilience4j** — A Java library of reliability tools (circuit breakers, rate limiters and others). 
- `RateLimiterConfig.custom().limitForPeriod(100).limitRefreshPeriod(Duration.ofSeconds(1)).timeoutDuration(Duration.ofMillis(25)).build()` — a *builder*: a chain of calls, each setting one option, ending with `.build()`. This says: allow 100 calls per 1-second period, and let a caller wait up to 25 ms for permission. *(Note: this is a plain fixed-period rate limiter, not an adaptive one; resilience4j's adaptive-style tools are different, so the heading "AdaptiveConcurrencyLimiter" is only loosely accurate.)*
- `Duration.ofSeconds(1)` / `Duration.ofMillis(25)` — Java's way to write a length of time.

**Netflix Gradient2 builder** — `Limiter<Void> limiter = Gradient2Limit.newBuilder().minWindowTime(1000).sampleWindow(10).build();` creates the adaptive limiter. `Limiter<Void>` is a generic type (`Void` meaning "no extra context"); `minWindowTime(1000)` means measure over at least 1,000 ms; `sampleWindow(10)` means look at 10 samples for stability.

**AWS ALB (Application Load Balancer)** — A service that spreads incoming requests across many copies of a program (*targets*, grouped as a *target group*). A *load balancer* is like a receptionist sending each visitor to a free clerk.

**CPU utilization / 70 percent target** — *CPU* is the processor; *utilization* is the percentage of its capacity in use. Keeping about 70 percent leaves room for sudden bumps.

**HPA / autoscaling / stabilization window** — *Autoscaling* adds or removes copies automatically as load changes. The *HPA* (Horizontal Pod Autoscaler) is Kubernetes' tool for it. A *stabilization window* is a waiting period before scaling down, so a brief dip does not remove capacity just before the next spike. *(Kubernetes and HPA explained fully in "Prerequisites" above)* *(Note: in practice the scaling is done by the autoscaler, not by the load balancer itself; the load balancer only provides the request-rate and metrics.)*

**Macro-level adaptive capacity** — Adapting *the system's size* to the load (adding servers), versus the micro-level technique above of adapting *how much each server accepts*.

**Why both** — Autoscaling takes about 2 to 5 minutes to add servers; rate limiting protects you in that gap. Autoscaling then handles sustained growth.

</details>

The challenge with static concurrency limits: you must set them correctly before deployment. If the service gets faster (optimization) or slower (dependency degradation), the static limit is wrong.

**Adaptive concurrency limit:** The service measures its own gradient (how latency changes as concurrency increases) and adjusts the limit dynamically.

```
Netflix Concurrency Limiter algorithm (Gradient2):

  goodput = throughput × (1 - error_rate)  # effective throughput
  gradient = rtt_noload / rtt_actual        # how close to congestion
  
  new_limit = current_limit × gradient + sqrt(current_limit)
  # sqrt(current_limit): additive increase component (explore capacity)
  
  If rtt_actual ≈ rtt_noload (no congestion): gradient ≈ 1 → limit increases slowly
  If rtt_actual >> rtt_noload (congested):    gradient < 1 → limit decreases
  
  rtt_noload: measured minimum RTT observed recently (serves as "capacity baseline")
  rtt_actual: current measured RTT (exponential moving average)
  
  Range: min_limit=4 (never go below 4 concurrent) to max_limit=1000

Advantages:
  - Self-calibrating: no configuration needed per deployment
  - Adapts to slow dependencies: if downstream DB gets slow, limit reduces automatically
  - Adapts to service optimization: if new code is faster, limit increases
  
Implementation (resilience4j AdaptiveConcurrencyLimiter):
  RateLimiterConfig config = RateLimiterConfig.custom()
    .limitForPeriod(100)
    .limitRefreshPeriod(Duration.ofSeconds(1))
    .timeoutDuration(Duration.ofMillis(25))
    .build();
  
  // Or with Netflix Concurrency Limiter library:
  Limiter<Void> limiter = Gradient2Limit.newBuilder()
    .minWindowTime(1000)    // min 1 second window
    .sampleWindow(10)       // sample 10 windows for stability
    .build();
```

**AWS Auto-Scaling integrates this principle:**
```
ALB (Application Load Balancer) target group:
  Target: 70% CPU utilization per pod
  
  If request rate increases: CPU goes above 70% → HPA adds pods → CPU drops to 70%
  If request rate decreases: CPU drops below 70% → HPA removes pods (after stabilization window)
  
  This is macro-level adaptive capacity:
  The service capacity adapts to load, not the load adapts to capacity.
  Rate limiting + autoscaling together:
  Rate limiting protects against sudden spikes (before autoscaling kicks in, ~2-5 minutes)
  Autoscaling handles sustained load increases
```

### 7. Backpressure — Propagating Capacity Constraints Upstream

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block is long because it covers Kafka, reactive programming and TCP.

**Backpressure** — A slow receiver telling a fast sender to slow down so work does not pile up without limit. *(explained fully in "Importance" above)*

**Event** — A record that "something happened" (a purchase, a click, a sensor reading). Systems pass events around as small messages.

**Buffer** — A temporary holding area for items that arrived before they can be processed. Buffers are finite.

**OOM (Out Of Memory)** — A crash caused by running out of memory. *(memory exhaustion explained fully in "Importance" above)*

**Crash loop** — The program restarts, hits the same problem, crashes again, and repeats.

**Arithmetic in the first diagram** — Producer 10,000 events/s minus consumer 1,000 events/s = 9,000 events/s accumulating. After 60 seconds: 9,000 × 60 = 540,000 events waiting in memory. With backpressure the producer slows to 1,000/s so the queue stays flat.

**Kafka** — A system for passing huge streams of messages between programs, storing them in order on servers called *brokers*. Programs that write are *producers*; programs that read are *consumers*. A *topic* is a named stream (like "orders"). *(Kafka explained fully in "Prerequisites" above)*

**Pull vs push** — In a *push* system the sender forces data on the receiver. In a *pull* system the receiver asks when it is ready. Kafka consumers *pull*, so they cannot be flooded; if they are slow, messages just wait on the broker.

**Poll** — One request from a consumer: "give me the next messages". `max.poll.records=500` caps how many records one poll returns. `max.poll.interval.ms=300000` is the longest the consumer may go without polling (300,000 ms = 5 minutes) before Kafka decides it has died. The `#` after the value starts a comment.

**Offset, committed offset, consumer lag** — An *offset* is the position number of a message in a Kafka log. *Committing* an offset tells Kafka "I have finished everything up to here" (so after a restart you resume from there). *Lag* is how far behind you are: the latest offset minus your committed offset. *(Note: the chapter writes it the other way round; lag is the latest minus the committed offset.)* Lag is a natural backpressure signal: it rises when the consumer is slow.

**Java code, line by line (Kafka loop)**
- `while (running) { ... }` — repeat while the variable `running` is true.
- `ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));` — ask Kafka for messages, waiting up to 100 ms. `<String, String>` says both the message key and the value are text.
- `for (ConsumerRecord<String, String> record : records) { processRecord(record); }` — a *for-each loop*: do the work once per message. While `processRecord` runs, no new poll happens, which is the natural backpressure.
- `consumer.commitSync();` — commit offsets *synchronously* (wait for confirmation). "Only commit after processing" means a crash cannot lose unprocessed messages.

**Reactive Streams** — A programming style (and a standard) for handling streams of data where the *receiver* controls the flow by saying how many items it wants (*demand*). A *Publisher* produces items; a *Subscriber* consumes them; a *Subscription* is the link between them through which the subscriber calls `request(n)`.

**Project Reactor / RxJava** — Two Java libraries implementing reactive streams. In Reactor, a **Flux** is a stream of 0 to many items.

**Reactor code, line by line**
- `Flux.range(1, 1_000_000)` — a stream of the numbers 1 to 1,000,000 (the underscores are just digit separators for readability).
- `.onBackpressureBuffer(1000, item -> log.warn(...), BufferOverflowStrategy.DROP_LATEST)` — if the subscriber is slow, hold up to 1,000 items; on overflow call the given function (log a warning) and discard the *newest* item (`DROP_LATEST`). `item -> ...` is a *lambda*, a tiny unnamed function; `{}` in the log text is a placeholder for the value.
- `.publishOn(Schedulers.boundedElastic())` — run the later steps on a separate pool of worker threads. A *thread* is one sequence of work running inside a program, and a *thread pool* is a reusable team of them.
- `.subscribe(item -> { processItem(item); })` — start the stream and give the function to run on each item.
- `new BaseSubscriber<Integer>() { ... }` — a custom subscriber (of integers). `@Override` marks a method that replaces one from a parent class; `protected void` means visible to subclasses and returns nothing.
- `hookOnSubscribe(Subscription subscription) { request(10); }` — on connecting, ask for only 10 items.
- `hookOnNext(Integer value) { processItem(value); request(10); }` — after each item, process it and ask for 10 more. This is **demand-driven** flow: the publisher cannot send more than requested.

**TCP (Transmission Control Protocol)** — The set of rules that makes data sent across a network arrive complete and in order. Most internet traffic, including web and database traffic, uses it.

**Flow control / receive window (rwnd)** — TCP lets the receiver tell the sender how much buffer space it has left (the *receive window*, `rwnd`). When the receiver's buffer is full it announces `rwnd=0` and the sender must stop sending until space frees up.

**Socket** — A program's connection endpoint for network communication. If an application reads from its socket slowly, the socket's buffer fills and TCP automatically pushes back on the sender. The sender's `write` call then *blocks* (waits).

**Network layers in the text** — "application → TCP → network → sender application" is the path the "slow down" message takes backward.

**~4MB default** — MB is megabytes (millions of bytes); typical default TCP buffer sizes are on that order. When they fill, the sender stalls, which can itself cause trouble (for example hold-ups in other work), so earlier, explicit application-level signals are gentler.

</details>

Backpressure is the mechanism by which a downstream slow consumer signals its upstream fast producer to slow down, preventing buffer overflow.

```
Without backpressure:
  Producer: emits 10,000 events/second
  Consumer: processes 1,000 events/second
  Queue fills at: 9,000 events/second
  After 60 seconds: 540,000 events queued in memory → OOM → crash
  On restart: same problem → crash loop

With backpressure:
  Consumer: signals "I can handle 1,000 events/second"
  Producer: reduces emission to 1,000 events/second
  Queue: remains stable (0 growth)
  System operates sustainably

Kafka backpressure (consumer-controlled):
  Kafka: consumer pulls messages (not pushed by broker)
  Consumer controls its own rate:
    max.poll.records=500    # max records per poll call
    max.poll.interval.ms=300000  # max 5 minutes between polls
  
  If consumer is slow: just poll less frequently → broker accumulates lag
  Consumer lag (uncommitted offset - latest offset): the natural backpressure signal
  
  KafkaConsumer (Java):
  while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
    
    for (ConsumerRecord<String, String> record : records) {
      processRecord(record);  // if slow: next poll waits → natural backpressure
    }
    
    consumer.commitSync();  // only commit after processing
  }
  
  Consumer is naturally backpressure-aware: it never reads faster than it processes.

Reactive Streams backpressure (Project Reactor / RxJava):
  
  // Publisher produces items only when Subscriber requests them (demand-driven)
  Flux.range(1, 1_000_000)
    .onBackpressureBuffer(1000,   // buffer up to 1000 items
      item -> log.warn("Dropped item: {}", item),  // on overflow: log and drop
      BufferOverflowStrategy.DROP_LATEST)
    .publishOn(Schedulers.boundedElastic())  // process on separate thread pool
    .subscribe(
      item -> {
        processItem(item);  // subscriber controls rate via request(n)
      }
    );
  
  // Manual demand control:
  Flux.range(1, 1_000_000).subscribe(new BaseSubscriber<Integer>() {
    @Override
    protected void hookOnSubscribe(Subscription subscription) {
      request(10);  // request only 10 items initially
    }
    
    @Override
    protected void hookOnNext(Integer value) {
      processItem(value);
      request(10);  // request 10 more after processing
    }
  });
  
  // This is the reactive streams protocol: Subscriber requests N items from Publisher
  // Publisher can only emit N items until next request
  // → Natural backpressure: Producer waits for Subscriber to be ready
```

**TCP backpressure (built-in):**
```
TCP flow control: the foundation of network backpressure

Receive window (rwnd): receiver advertises how much buffer space it has
  → If consumer buffer full: rwnd=0 → sender stops transmitting
  → When buffer drains: rwnd increases → sender resumes

Application-level: if your service reads from a TCP socket slowly:
  TCP buffer fills → receiver sends rwnd=0 → sender blocks on write
  → The backpressure propagates from application → TCP → network → sender application
  
This is why slow consumers naturally slow down producers in TCP-based systems:
  Without explicit backpressure code, TCP itself provides a form of backpressure
  via buffer pressure and flow control.
  
But: TCP buffers are finite (~4MB default). If application doesn't consume fast enough,
     TCP buffer fills, connection blocks, sender blocks — which can cause its own problems.
     Application-level backpressure signals this earlier, more gracefully.
```

### 8. Load Shedding — Accepting Less to Serve More

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Load shedding** — Deliberately rejecting some requests when the system is overloaded so the accepted ones still get good service. *(explained fully in "Importance" above)*

**Overload collapse** — A state where too much work makes the system do *less* useful work than before, even though it is busier.

**Capacity / RPS / p99** — *Capacity* is the maximum useful work rate (here 1,000 requests per second). *RPS* is requests per second. *p99* ("99th percentile") is the response time that 99 out of every 100 requests beat; "100 ms p99" means only 1 in 100 requests is slower than 100 ms. It describes the slow tail rather than the average. *(RPS and latency explained fully in "Mental Model" above)*

**Queue depth** — How many requests are currently waiting in line.

**GC (Garbage Collection)** — Automatic clean-up in languages like Java where the runtime periodically finds memory that is no longer needed and frees it. With a lot of memory in use, GC runs often and can pause the program, slowing it further.

**Positive feedback loop** — A vicious cycle: A makes B worse, and B makes A worse. Here: slower processing means longer queue, which means more memory pressure and GC, which means slower processing.

**OOM / crash** — Running out of memory and stopping. *(explained fully in "Importance" above)*

**Timeout** — A rule that gives up on a request after a set time. If requests wait so long in the queue that clients time out, the server's work is wasted: 0 percent served.

**The two outcomes in the example** — Without shedding: 2,000 requests/s arrive at a 1,000/s service; everything slows and finally nothing works (0 percent). With shedding: serve 1,000 at normal speed, instantly reject 1,000 (503); 50 percent succeed.

**Retry later** — Rejected callers try again after a delay.

**Strategy 1: queue-depth shedding** — `if len(request_queue) > QUEUE_LIMIT: return 503(...) else: enqueue(request)`. `len(...)` is the number of items; `>` means "greater than"; `enqueue` adds to the waiting line. Simple, but the queue fills fast in a spike and early items can still wait too long.

**Strategy 2: latency-based shedding** — Stamp each request with its arrival time and refuse when `now - arrival` exceeds a threshold, or when estimated waiting time is too high. It considers how *old* a request is, not just how many are waiting.

**Strategy 3: priority-based shedding** — Not all requests matter equally, so refuse the least important first.
- **P0 to P3** — priority levels (P0 highest). Example: P0 health checks and authentication, P1 payment and checkout, P2 search and recommendations, P3 analytics and non-critical logging.
- **Health check** — a tiny periodic request asking a service "are you alive?". Load balancers use them.
- **Authentication** — proving who you are (logging in).
- **Analytics events** — small messages recording what users do, for reports.
- **Priority queue** — a waiting line where higher priority is served first. *(explained fully in "Learning Objectives" above)*

**Java code (PriorityLoadShedder), line by line**
- `@Component public class PriorityLoadShedder { ... }` — `@Component` is a Spring annotation (a label) meaning "create and manage one instance of this class automatically".
- `new Semaphore(80)` and `tryAcquire()` — counters of permits (like parking spaces); `tryAcquire()` takes a permit if free and returns true, otherwise false immediately. *(Semaphore explained fully in "5. Throttling — Service-Level Admission Control" above)*
- `public boolean tryAcquire(RequestPriority priority) { return switch (priority) { case P1 -> ...; case P2 -> ...; case P3 -> ...; }; }` — a method returning true/false. `switch` picks one branch depending on the value; `RequestPriority` is an *enum* (a fixed list of named choices P1, P2, P3). `->` separates the case from its result.
- `&&` — logical AND: all parts must be true, evaluated left to right and stopping at the first false.
- The idea: a P3 request needs a permit from all three pools, so P3 runs out first. *(Note: if a later `tryAcquire` fails after an earlier one succeeded, the earlier permit is never returned; real code must release it.)*

**Strategy 4: "probabilistic" shedding / LIFO** — *LIFO (Last In, First Out)* is like a stack of plates: the newest item is handled first. Under overload, serve the newest requests (their clients are probably still waiting) and let the oldest expire (their clients likely already gave up). *FIFO* is the opposite: first in, first out, like a normal queue. *(Note: the title says "probabilistic", but the technique described is deterministic.)*

**HTTP 429 vs 503** — Two status codes (3-digit result numbers in HTTP).
- *429 Too Many Requests* — the client is sending too much. The client should slow down, wait for `Retry-After`, and use *exponential backoff* (waiting longer after each failed attempt).
- *503 Service Unavailable* — the server is temporarily overloaded. The client should retry after a delay.
- **Headers** — `Retry-After: 60` means wait 60 seconds; `X-RateLimit-Limit/Remaining/Reset` give the limit, what is left, and the reset time as a *Unix timestamp* (seconds since 1 January 1970, such as 1705329600).
- *Difference in client behaviour* — 429: reduce your rate. 503: wait and try again.

</details>

Load shedding is the decision to deliberately drop or reject some requests when the system is overloaded, rather than allowing all requests to degrade together.

```
The overload collapse problem:
  Service capacity: 1,000 RPS at 100ms p99
  Incoming load: 2,000 RPS
  
  Without load shedding:
    All 2,000 requests enter the service
    Service is 2× overloaded → queue builds
    Queue depth at 1 second: 1,000 requests waiting
    Latency: requests wait 1+ second in queue
    At 5 seconds: 5,000 requests queued → memory pressure → GC → slower processing
    Positive feedback: slower processing → more queue growth → more GC → faster degradation
    Eventual: service crashes (OOM) or all requests timeout (0% served)
  
  With load shedding (accept 1,000, reject 1,000):
    1,000 requests: served at 100ms p99 (nominal performance)
    1,000 requests: immediately rejected (503) → clients retry later or see error
    Service: operates at capacity, stable
    Result: 50% of requests succeed vs 0% in the collapse scenario

Load shedding strategies:

1. Queue depth shedding:
   if len(request_queue) > QUEUE_LIMIT:
     return 503("Service temporarily at capacity")
   else:
     enqueue(request)
   
   Simple. But: queue fills faster than you think during a spike.
   Requests at the front of queue may still wait too long.

2. Latency-based shedding (timeout before processing):
   if estimated_wait_time > MAX_ACCEPTABLE_WAIT:
     return 503("Estimated wait time exceeds threshold")
   
   Better: considers request age, not just queue size
   Implementation: timestamp each request on arrival; shed if (now - arrival) > threshold

3. Priority-based shedding:
   Not all requests are equal. Shed low-priority requests first.
   
   Priority tiers:
     P0 (never shed): health checks, authentication
     P1 (shed last): payment processing, checkout
     P2 (shed under moderate load): search, recommendations
     P3 (shed first): analytics events, non-critical logging
   
   Implementation:
     Priority extracted from request header or endpoint path
     Priority queue: serve P0 first, P1 next, etc.
     Under overload: stop accepting P3 first, then P2 if still overloaded
   
   Spring Boot example:
   @Component
   public class PriorityLoadShedder {
     private final Semaphore p1Semaphore = new Semaphore(80);  // 80 concurrent P1
     private final Semaphore p2Semaphore = new Semaphore(15);  // 15 concurrent P2
     private final Semaphore p3Semaphore = new Semaphore(5);   // 5 concurrent P3
     
     public boolean tryAcquire(RequestPriority priority) {
       return switch (priority) {
         case P1 -> p1Semaphore.tryAcquire();
         case P2 -> p1Semaphore.tryAcquire() && p2Semaphore.tryAcquire();
         case P3 -> p1Semaphore.tryAcquire() && p2Semaphore.tryAcquire()
                    && p3Semaphore.tryAcquire();
       };
     }
   }
   // P3 requests use capacity from all three semaphores → exhausted first under load

4. Probabilistic shedding (LIFO queue trick):
   Under overload: process last-in requests, reject old requests
   Rationale: old requests may already be timed out by the client
   Processing them wastes capacity (result never received by impatient client)
   
   Implementation: bounded LIFO queue (stack) under overload
   Last-in, first-out → newest requests processed → older ones shed after timeout
```

**HTTP 429 vs 503 — which to return?**
```
429 Too Many Requests:
  Use when: client is rate limited (their rate is too high)
  Client action: slow down, wait Retry-After, exponential backoff
  Headers:
    Retry-After: 60           # retry in 60 seconds
    X-RateLimit-Limit: 100
    X-RateLimit-Remaining: 0
    X-RateLimit-Reset: 1705329600

503 Service Unavailable:
  Use when: service is temporarily overloaded (not client's fault)
  Client action: retry with backoff (service will recover)
  Headers:
    Retry-After: 5            # retry in 5 seconds
  
Distinction matters for client behavior:
  429: client reduces its request rate
  503: client retries after delay (at same rate — service will handle it when recovered)
```

### 9. Request Hedging — Latency vs Load Trade-off

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Request hedging** — Sending a second copy of a request to another server if the first has not answered within a set time, then using whichever answer arrives first. To *hedge* is to protect yourself with a backup. *(explained fully in "Learning Objectives" above)*

**Latency vs load trade-off** — Hedging buys faster worst-case waits (latency) at the price of extra work for the servers (load). *(Trade-off explained fully in "Learning Objectives" above)*

**Tail latency** — The slowest requests, for example the slowest 1 in 100 or 1 in 1,000. Averages hide them, yet users notice them.

**Percentiles: p99 and p999** — *p99* = the time that 99 percent of requests beat; *p999* (99.9th percentile) = the time that 99.9 percent beat. "p99 = 200 ms but p999 = 2 s" means that 1 in 1,000 requests takes 2 seconds. *(p99 explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**GC pause** — A short freeze while a program cleans up unused memory. *(GC explained fully in "8. Load Shedding — Accepting Less to Serve More" above)* **Slow node** — one server that is temporarily slow for any reason.

**Server A / Server B / hedge** — Two copies of the same service. After 50 ms of silence from A, send the request to B too; take the first reply and cancel the other.

**Probability argument** — If a request has a 0.001 (1 in 1,000) chance of being slow on one server, the chance that two *independent* servers are both slow is 0.001 × 0.001 = 0.000001 (1 in a million). So the worst-case wait nearly vanishes. (*Independent* means one slow server does not make the other slow; if both depend on the same overloaded database, the benefit shrinks.)

**Cost of hedging** — Only requests that exceed the threshold get duplicated. The chapter's rule-of-thumb formula `(threshold / avg_latency) × 100%` should be read loosely: the real extra load equals the *fraction of requests slower than the threshold*, which is small when the threshold is well above the typical latency, and large when it is close to it. The text's point stands: a 50 ms threshold with 20 ms typical latency duplicates very little; with 200 ms typical latency nearly everything would be duplicated.

**Idempotent** — An operation that gives the same result no matter how many times you run it. Reading data (GET) is idempotent. Setting a value to 5 is idempotent; adding 5 is not.
- *Analogy:* pressing an elevator's call button ten times has the same effect as pressing once.

**GET / POST** — Two HTTP actions. `GET` fetches data and does not change anything. `POST` usually creates something or triggers an action, so repeating it can create duplicates.

**Side effect** — A change in the world caused by an operation (money charged, email sent, record created). Hedging a request with side effects could do it twice ("two charges!").

**Envoy retry policy** — A configuration for Envoy (the proxy program; see "3. Rate Limiting Taxonomy — Where to Apply" above).
- `retry_policy` — rules for resending a failed request.
- `retry_on: "5xx,deadline-exceeded"` — retry on any 5xx status (server errors such as 500 or 503) or on a gRPC "deadline exceeded" (timeout) result.
- `num_retries: 1` — at most one extra attempt.
- `per_try_timeout: 50ms` — how long each attempt may take before being considered slow.
- `hedge_on_per_try_timeout: true` — when an attempt exceeds that time, *start another attempt in parallel* and keep the first one running (a hedge) instead of cancelling and retrying one after another (serial retry).

</details>

Request hedging sends a duplicate request to a second instance if the first doesn't respond within a threshold. This reduces tail latency at the cost of extra load.

```
Problem: p99 latency = 200ms. But p999 = 2 seconds (GC pauses, slow nodes, etc.)
         1 in 1000 requests waits 2 seconds → bad user experience

Hedged requests:
  T=0: Send request to Server A
  T=50ms: Server A hasn't responded (threshold: 50ms)
           Send same request to Server B (hedge)
  T=100ms: Server A responds → use response, cancel request to Server B
           (or Server B responds first)
  
  P999 latency with hedging:
    Probability both A and B are slow (> 50ms): P(A slow) × P(B slow)
    If P(A slow) = 0.001 (p999): P(both slow) = 0.000001 (1 in 1M)
    → p999 drops dramatically

Cost: extra load ~(threshold/avg_latency) × 100%
  With 50ms threshold and 20ms avg latency: ~2.5% extra load (acceptable)
  With 50ms threshold and 200ms avg latency: ~25% extra load (potentially too much)

When NOT to use hedging:
  Non-idempotent operations (POST creating a resource → two creates!)
  Side-effecting operations (charging a payment → two charges!)
  Only hedge: GET requests and idempotent operations

Envoy automatic retry (similar to hedging):
  route_config:
    retry_policy:
      retry_on: "5xx,deadline-exceeded"
      num_retries: 1
      per_try_timeout: 50ms   # hedge after 50ms
      hedge_on_per_try_timeout: true  # concurrent hedge, not serial retry
```

---

## Step-by-Step Execution

### Designing a Rate Limiting Architecture for an API Platform

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall plan for how the parts of a system fit together. "Designing an architecture" means deciding the parts and how they connect.

**Requirements** — The list of things the design must achieve. Here: 1M (one million) API clients, per-client limits by subscription tier, a global limit of 100K (one hundred thousand) RPS, and a rate limit check that adds under 2 ms to p99.

**API platform / subscription tier** — A product that lets many customers call a company's API. Customers pay for different *tiers* (Free, Pro, Enterprise) with different allowances. *(API and tiers explained fully in "Why This Matters" and "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Global vs per-client limit** — A *per-client* limit protects against one customer hogging the system; a *global* limit protects the system's total capacity no matter who is calling.

**RPS / p99 / "add < 2ms"** — Requests per second and the 99th-percentile response time. The requirement says that checking the limit may add at most 2 milliseconds for all but the slowest 1 percent of requests. *(p99 explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**Graceful degradation / fail open** — If the limiter itself breaks, keep serving traffic (allow everything) rather than rejecting everything. *(Both explained fully in "Learning Objectives" and "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**Step 1: algorithm choice** — *Token Bucket* per client (natural bursts, easy to explain) and *Sliding Window Counter* for the global total (cheap, good accuracy). *(both explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Step 2: implementation tier** — Where the checks run.
- *API Gateway* with *Kong* or *AWS API Gateway*: the front door product. Kong's plugins are written in *Lua*, a small programming language. *(explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*
- *Redis backend* — the shared store so every gateway instance sees the same counts.
- *Local approximate limiter* — avoids asking Redis on every request.

**Step 3: tier arithmetic** — Convert "per minute" to "per second" for the token bucket: 100 requests/min ÷ 60 = about 1.67 tokens/s; 1000/60 = 16.7; 10000/60 = 167. `capacity` is the burst size and `refill` is the sustained speed. Example: Free = capacity 10, refill 1.67 per second.
- *Notation:* `→` means "so", `/` means divided by, `req/min` is requests per minute, `burst=10` means up to 10 at once.

**Step 4: headers** — Standard HTTP labels sent with responses. *RFC 6585* is an official internet standard document that defines status code 429. *draft-ietf-httpapi-ratelimit-headers* is a proposed (unfinished) standard for rate limit header names. *(Headers explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)* A **Unix timestamp** is the time as seconds since 1 January 1970; `1705329660` is an example.

**Step 5: failure mode design** — What to do when the limiter fails.
- *try/catch around Redis calls* — a code pattern: *try* running this; if it raises an error, *catch* it and do something else. Here the "something else" is return `allowed = true`.
- **PagerDuty** — a service that phones or messages the on-call engineer when an alert fires.
- **Alert** — an automatic notification triggered when a measurement crosses a threshold.
- *Risk accepted* — a short stretch of unlimited traffic during the Redis outage.

**Step 6: monitoring** — Watching the system's health with numbers.
- **Metric** — a measured value over time.
- **Counter** — a metric that only increases (such as total rejected requests); the name ends with `_total` by convention.
- **Histogram** — a metric that records how many measurements fell into each range (for example how many Redis calls took under 1 ms, under 5 ms ...). It lets you compute percentiles such as p99.
- **Labels (`{tier="free", endpoint="/api/orders"}`)** — tags on a metric so you can slice it by tier or by web address.
- **Alert rules** — e.g. "if the rejection rate for the enterprise tier exceeds 100 per second, alert, because paying customers are being refused"; "if Redis p99 latency exceeds 10 ms, alert"; "if Redis errors occur at all, alert". *Rate* here means "per second".

**Step 7: client guidance** — Tell callers how to behave when refused.
- **Exponential backoff** — wait longer after each failure: 1 s, 2 s, 4 s, 8 s ... until a maximum.
- **Jitter** — a small random extra delay so that many clients do not all retry at the same moment.
- **Formula** — `delay = min(base_delay × 2^retry_count + jitter(0-1s), max_delay)`: `2^retry_count` means 2 multiplied by itself retry_count times (2, 4, 8 ...); `min(a, b)` keeps the delay from exceeding `max_delay` (60 seconds). With base 1 s: retry 0 waits about 1 s, retry 3 about 8 s, retry 6 would be 64 s but is capped at 60 s.

</details>

```
Requirements:
  - 1M API clients
  - Per-client rate limits based on subscription tier
  - Global rate limit: 100K RPS total API capacity
  - Response time: rate limit check must add < 2ms to p99 latency
  - Graceful degradation: if rate limiter fails, allow traffic (fail open)

Step 1: Choose algorithm
  - Per-client: Token Bucket (allows natural bursts, easy to understand)
  - Global: Sliding Window Counter (efficient for overall capacity check)

Step 2: Choose implementation tier
  - API Gateway (Kong/AWS Gateway): handles per-key rate limits in Lua plugins
  - Redis backend: shared state across gateway instances
  - Local approximate rate limiter: avoid Redis for very high frequency checks

Step 3: Tier configuration
  Free:       100 req/min, burst=10  → token bucket: capacity=10, refill=100/60=1.67/s
  Pro:        1000 req/min, burst=50 → capacity=50, refill=16.7/s
  Enterprise: 10000 req/min          → capacity=500, refill=167/s

Step 4: Headers (RFC 6585 + draft-ietf-httpapi-ratelimit-headers)
  X-RateLimit-Limit: 100
  X-RateLimit-Remaining: 47
  X-RateLimit-Reset: 1705329660  (Unix timestamp when bucket fully refills)
  Retry-After: 30               (only on 429 response)

Step 5: Failure mode design
  Redis unavailable: allow traffic through (fail open)
    Implementation: try/catch around Redis calls → on exception: return allowed=true
    Alert: PagerDuty if rate limiter Redis is down > 30 seconds
    Risk: brief period of unthrottled traffic during Redis outage

Step 6: Monitoring
  Metrics:
    rate_limit_allowed_total{tier="free", endpoint="/api/orders"}: counter
    rate_limit_rejected_total{tier="free", endpoint="/api/orders"}: counter
    rate_limit_redis_latency_seconds: histogram
  
  Alerts:
    rate_limit_rejected_total rate > 100/second for tier=enterprise: alert (legitimate traffic being shed)
    rate_limit_redis_latency_seconds p99 > 10ms: alert (Redis slow)
    rate_limit_redis_errors_total rate > 0: alert (Redis unreachable)

Step 7: Client guidance (documentation)
  Clients should implement exponential backoff on 429:
  base_delay = 1 second
  max_delay = 60 seconds
  delay = min(base_delay × 2^retry_count + jitter(0-1s), max_delay)
```

---

## Deep Dive

### The Thundering Herd Problem at Rate Limit Reset

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deep dive** — A section that goes into extra detail on a tricky topic.

**Thundering herd** — Many clients acting at the same instant, creating a spike. Here it happens at the moment a rate limit window resets, because everybody has a fresh allowance. *(explained fully in "Learning Objectives" above)*

**Fixed window rate limit (example numbers)** — 1,000 requests per minute shared among 100 clients (10 each). At t=0 everyone has a full allowance and sends all 10 at once: 1,000 requests in one second. The service is overwhelmed for that second, and the same spike repeats at t=60, t=120 and so on.
- *Notation:* `t=0` means "time zero seconds"; `→` means "so"; `10 req/min` is 10 requests per minute.

**Spike / synchronized** — *Spike* is a sudden jump in load. *Synchronized* means lined up in time.

**Solution 1: token bucket smoothing** — Tokens come back gradually (10 per minute = one every 6 seconds), so there is no single reset moment and clients can burst only up to the bucket size. *(Token Bucket explained fully in "Learning Objectives" above)*

**Solution 2: jittered retry** — When a rate-limited client is told `Retry-After: 60`, all of them come back at exactly 60 s, a *retry storm* (a wave of retries). Adding randomness, `60 + random(0, 30)`, spreads them over 30 seconds. `random(0, 30)` picks a random number between 0 and 30. *(Retry-After and jitter explained fully in "Designing a Rate Limiting Architecture for an API Platform" above)*

**Solution 3: window offset per client (hashing)** — A *hash function* turns any text (like a client ID) into a number in a repeatable but scrambled way. `hash(client_id) % 60` (the remainder after dividing by 60) gives each client a number from 0 to 59, used to shift when its window starts. `floor(x)` rounds down. The result: clients reset at different seconds rather than together.

**Solution 4: leaky bucket** — The output rate is constant whatever the input, so the downstream service sees a steady stream with no bursts. *(Leaky Bucket explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Downstream service** — The service that receives the output. *(upstream/downstream explained fully in "Mental Model" above)*

</details>

```
Fixed window rate limit: 1000 requests per minute.
  100 clients each limited to 10 req/min.
  
  At t=0 (window start): all 100 clients have full quota
  → All send 10 requests simultaneously
  → 1000 requests in the first second
  → Service overwhelmed for 1 second before recovering

  At t=60 (window reset): same thing repeats.
  Pattern: massive spike every 60 seconds.

The Thundering Herd Solutions:

1. Token Bucket (natural smoothing):
   Tokens refill continuously (e.g., 10 tokens/minute = 1 token every 6 seconds)
   Clients can only burst to bucket capacity (not unlimited at reset)
   → Natural smoothing: no synchronized reset spike

2. Jittered retry for rate-limited clients:
   All 100 clients receive 429 simultaneously.
   All retry after exactly Retry-After=60 seconds.
   → Same thundering herd at t=60 (retry storm).
   
   Fix: add random jitter to Retry-After:
   Retry-After: 60 + random(0, 30)  # retry between 60 and 90 seconds
   → Clients spread their retries across a 30-second window
   → Load smoothed

3. Window offset per client:
   Hash the client ID to offset their window start:
   window_start = floor((now + hash(client_id) % 60) / 60) × 60
   Each client's window starts at a different second within the minute
   → Resets distributed across 60 seconds (no synchronized burst)

4. Leaky bucket (strictly smooth output):
   Output rate: constant, regardless of input
   → Downstream service sees steady, smooth request rate
   → No bursts at any point
```

### The 503 Retry Storm — When Load Shedding Creates More Load

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**503 Service Unavailable** — The HTTP status code a server returns when it cannot take a request right now. *(explained fully in "5. Throttling — Service-Level Admission Control" above)*

**Load shedder** — The part of the system that rejects extra requests under overload. *(Load shedding explained fully in "Importance" above)*

**Retry storm** — A feedback loop: clients that are refused retry immediately, the retries add to the load, more get refused, and those retry too, so load keeps growing.
- *Numbers in the text:* capacity 1,000 RPS; arrival 1,200 RPS; 200 rejected and each retried: 1,400; now 400 rejected and retried: 1,600 ... The growth snowballs. (The figures are a simplified illustration.)
- *Analogy:* a crowd that, when turned away from a door, runs round and pushes at the door again at once.

**Exponential growth** — Growth where each step adds an amount proportional to the current size, so it accelerates.

**Backoff, exponential backoff, jitter** — Waiting before retrying (*backoff*), waiting longer each time (*exponential*), and adding randomness (*jitter*). *(explained fully in "Designing a Rate Limiting Architecture for an API Platform" above)*

**Retry-After header** — Tells clients the minimum wait: `Retry-After: 5` means 5 seconds. *(explained fully in "5. Throttling — Service-Level Admission Control" above)*

**Pseudo-code in the text** — Code-like notes that are not in a real language. `if response.status == 503:` means "if the status code equals 503" (`==` compares). `delay = min(base_delay × 2^attempt + jitter, max_delay)` computes the wait; `sleep(delay)` pauses; `retry()` tries again.

**Circuit breaker** — A safety switch in a caller. It counts failures; after too many (here 5 in a row) it "opens" and stops calling the broken service for a period (30 seconds). It then lets one test request through (*half-open* state); if that succeeds it closes again.
- *Analogy:* an electrical circuit breaker that cuts power when something is wrong, protecting the house, and is reset once the fault is fixed.
- *Consecutive* — one right after another with no success between.
- *(Note: the text lists this under "service-side", but a circuit breaker normally lives in the client or caller that is making the calls.)*

**Rate limit on retries (at the gateway)** — Count the 503s each client receives per minute; when it is above a threshold, force longer waits on that client. The quote in the text ("if you're getting 503s, you're sending too fast even for load conditions") is the justification: a client that keeps getting refused is probably retrying too aggressively. *(API gateway explained fully in "Learning Objectives" above)*

</details>

```
Service at 90% capacity (900 RPS, limit 1000 RPS).
Traffic spike: arrives at 1200 RPS.
Load shedder: rejects 200 RPS with 503.

Clients receive 503 responses:
  Each client: "503 received. Retry." → immediately retries.
  200 clients × 1 retry each = 200 extra requests immediately.
  
  Now: 1200 (original) + 200 (retries) = 1400 RPS.
  Load shedder: rejects 400 RPS.
  400 clients retry: 400 extra requests.
  
  1200 + 400 = 1600 RPS.
  Exponential growth of retries → service overwhelmed by retry storm.

Fix: Rate limit retries + exponential backoff.
  On 503: clients MUST back off before retrying.
  Retry-After header: Retry-After: 5  (retry after 5 seconds minimum)
  Client retry logic:
    if response.status == 503:
      delay = min(base_delay × 2^attempt + jitter, max_delay)
      sleep(delay)
      retry()  # NOT immediately

Service-side: circuit breaker for 503 responses.
  If client receives 5 consecutive 503: open circuit breaker.
  Wait 30 seconds before trying again (half-open state).
  → Client does not retry constantly → retry storm prevented.

Rate limit on 503 retries (at the gateway):
  Track: how many 503 responses per client in last minute.
  If > threshold: apply exponential backoff to subsequent requests from this client.
  "If you're getting 503s, you're sending too fast even for load conditions."
```

---

## Real-World Example

### Stripe's Rate Limiting Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Real-world example** — A description of how an actual company deals with the topic. *Note:* the details below are a teaching summary; Stripe's real system differs in places, so check Stripe's own documentation before relying on specifics.

**Stripe** — A company that lets online businesses accept card payments through an API. *(explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Payments / merchant / account** — *Processing payments* means moving money from a buyer to a seller. Each business using Stripe has an *account*; limits are applied per account.

**Multi-layer rate limiting** — Using several limits stacked on top of each other (per account, per endpoint, global) rather than just one.

**Layer 1: per-account limits by tier, with sliding window counter in Redis** — Each account's allowance depends on its plan, enforced at the API gateway. *(Sliding Window Counter explained fully in "2. Sliding Window Counter — High-Cardinality Rate Limiting" above)*

**Layer 2: endpoint-specific limits and the "cost" model** — An *endpoint* is one specific action you can call (a web address such as `charges.create`, to create a payment, versus `charges.retrieve`, to look one up). Creating costs more server work than reading, so each endpoint has a *cost* in units: 10 units to create a charge, 1 unit to retrieve. The limit is in *cost units per second*, not requests per second.
- *Analogy:* a theme park where roller coasters cost 5 tickets and the carousel costs 1.

**Layer 3: global circuit breaker** — A system-wide emergency switch: if some internal service shows many errors, lower every account's limit automatically to protect the platform. *(Circuit breaker explained fully in "The 503 Retry Storm — When Load Shedding Creates More Load" above)*

**Rate limit headers** — `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After` as already described. The `#` on each line starts a comment. *(explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)* *(Note: Stripe's public documentation describes 429 responses and recommends backoff, but may not send exactly these X-RateLimit headers; treat this listing as illustrative.)*

**SDK (Software Development Kit)** — A ready-made package of code that makes using an API easier. Stripe's official SDKs exist for languages such as Python, Java and JavaScript.

**Automatic retry with exponential backoff** — The SDK itself re-sends requests refused with 429 or 503, waiting longer each time. *(Exponential backoff explained fully in "Designing a Rate Limiting Architecture for an API Platform" above)* The "limiter and SDK work together" idea: the server signals how to behave and the client library obeys.

</details>

Stripe processes payments for millions of businesses. They implement multi-layer rate limiting:

**Layer 1: Per-account rate limits**
Every Stripe account has a rate limit based on their account tier. The limits are enforced at the API gateway level using a sliding window counter with Redis.

**Layer 2: Endpoint-specific limits**
Some endpoints (e.g., `charges.create`) are more expensive than others (`charges.retrieve`). Stripe uses a "cost" model: each endpoint has a cost unit, and the rate limit is in cost units per second rather than requests per second. Creating a charge costs 10 units; retrieving costs 1 unit.

**Layer 3: Global circuit breaker**
If any service in Stripe's stack shows elevated error rates, a global circuit breaker reduces the rate limit for all accounts automatically (sacrificing some capacity to protect the system).

**Stripe's public rate limit headers:**
```
X-RateLimit-Limit: 100         # requests per second (your limit)
X-RateLimit-Remaining: 47      # remaining in current window
X-RateLimit-Reset: 1705329660  # Unix timestamp of window reset
Retry-After: 30                # only on 429
```

**Stripe SDK backoff behavior:**
The official Stripe SDKs implement automatic retry with exponential backoff for 429 and 503 responses. This is intentional API design: the rate limiter and the client SDK work together.

---

## Failure Scenarios

### Scenario 1: Redis Rate Limiter Failure Causing Service Overload

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A "what if it goes wrong" story used to learn how a system breaks and how to prevent it.

**Primary / replica / failover** — Databases are often run as a *primary* (accepts all changes) plus one or more *replicas* (live copies that follow it). If the primary dies, a replica is promoted to primary; that switch is called *failover*.
- *Analogy:* a spare pilot ready to take over if the captain collapses.

**Redis Sentinel** — A Redis companion program that watches the primary, and when it fails, *elects* (votes for) a replica to become the new primary. The chapter says this takes about 15 seconds. **Redis Cluster** — a different Redis setup that splits data across several machines and can fail over faster.

**Connection timeout (500 ms)** — The longest a program waits to connect before giving up (500 milliseconds = half a second). When Redis is down, every request spends 500 ms waiting, then gives up.

**Fail open (in this story)** — The gateway lets all traffic through when Redis is unreachable. Lifting the limiter suddenly exposes the backend to everything. *(Fail open explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**API gateway / backend services / 100K clients** — The gateway is the front door; backend services do the real work; 100K means 100,000. *(API gateway explained fully in "Learning Objectives" above)*

**10x normal traffic** — Ten times the usual load: the rate limiter had been holding traffic to about 10 percent of what clients would send if unlimited.

**Database / connection pool / exhausted** — A *database* stores data permanently. A *connection pool* is a fixed set of reusable connections a service keeps open to the database, because opening a new one each time is slow. When all are in use, further requests must wait: the pool is *exhausted*. Latency rising from 10 ms to 5 seconds shows the effect.

**DB timeout → 503 → retry** — Slow database calls time out, services return 503, clients retry, and the load rises further: a retry storm (see "The 503 Retry Storm" above).

**Recovery timeline** — Redis back at 15 s, but the database needs 30 to 60 s more to recover; total about 75 seconds of degraded service.

**Prevention list**
- *Local fallback rate limiter* — a simple in-process limiter used only when Redis is down; less accurate, far better than none.
- *Faster failover* — configure Redis to elect a new primary in under 5 seconds.
- *Pre-emptive traffic shaping at the edge CDN* — limit at the outermost layer, for example Cloudflare or Fastly (two CDN companies), before requests reach your own Redis. *(CDN and edge explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*
- *Retry limit + fast-fail on the DB pool* — cap how many times a service retries, and give up quickly instead of holding a connection while waiting.

</details>

```
API gateway: uses Redis for per-user rate limiting.
Redis: primary fails. Failover to replica (Sentinel).
Sentinel failover: 15 seconds to elect new primary.

During 15-second failover:
  API gateway: Redis connection timeout (500ms) on every request.
  Gateway behavior (fail-open): "Redis unavailable → allow all traffic."
  
  Traffic: suddenly unlimited. All 100K clients send at their maximum rate.
  Backend services: receive 10× normal traffic (normally rate-limited to 10% of max).
  Database: connection pool exhausted. Latency: 10ms → 5 seconds.
  Services: return 503 (from DB timeout).
  Clients: retry → more load → more 503s.

Recovery:
  Redis restored at T=15s.
  Rate limiting re-engaged. Traffic returns to normal.
  But: database connection pool still recovering.
  Database recovery: 30-60 more seconds.
  
  Total impact: 75 seconds of degraded service (15s Redis down + 60s DB recovery).

Prevention:
  1. Local fallback rate limiter: if Redis is unavailable, use local token bucket
     (less accurate but better than unlimited)
  2. Redis Cluster or Redis Sentinel with faster failover (< 5 seconds target)
  3. Pre-emptive traffic shaping at edge CDN (Cloudflare, Fastly) → limits before reaching Redis
  4. Database connection pool: retry limit + fast-fail (don't hold connection waiting)
```

### Scenario 2: Backpressure Failure — Kafka Consumer Lag Spiral

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Kafka / consumer / lag / offset / poll** — Kafka is a message system; a consumer reads its messages by *polling*; *lag* is the number of unread messages; an *offset* is a message's position. *(all explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Lag spiral** — A runaway cycle: consumer falls behind, lag grows, the consumer is overloaded and falls further behind.

**Flash sale / order processing** — A *flash sale* is a short, heavily promoted discount that causes a sudden surge of buyers. The *order processing consumer* reads each new order from Kafka and handles it (charging, stock update). Normal: 10,000 orders/hour; during the sale: 100,000 orders/hour.

**Arithmetic in the story** — Arrival minus processing = 100,000 − 10,000 = 90,000 orders/hour of growth, so after one hour 90,000 are waiting. At 10 records/second = 36,000/hour, draining 90,000 orders would take 9,000 seconds = 2.5 hours. *(Note: the story mixes 100 ms per call and 10 s per record; read the two as separate illustrations of how a slow batch can exceed the poll deadline.)*

**Batch** — A group of items processed together. 500 records in one poll form a batch; if each record needs a slow external API call (100 ms), a batch takes 500 × 100 ms = 50 seconds.

**`max.poll.interval.ms=300000`** — The maximum gap between polls (here 5 minutes) before Kafka declares the consumer dead. *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Consumer group / rebalance** — A *consumer group* is a team of consumers sharing a topic's messages. A *rebalance* is the reshuffling of who reads what, triggered when a member joins, leaves or is deemed dead. During it, reading pauses. A consumer that is "kicked out" rejoins, receives the same uncommitted batch, is too slow again and is kicked out again: an *infinite rebalance loop*. *(consumer group explained fully in "Prerequisites" above)*

**Commit offsets after processing** — Mark progress only when the work is done, so nothing is lost on a crash. *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**The fixes**
1. *Reduce `max.poll.records` to match capacity* — If you process 10 records per second and want to poll every 10 seconds, take `10 × 10 = 100` records per poll so each batch finishes well inside the deadline. (`max.poll.interval.ms=10000` means 10,000 ms = 10 seconds.)
2. *Separate I/O from processing* — *I/O (input/output)* means reading or writing data from outside the program (network, disk). Poll quickly, put records on a local queue, and let a worker process them asynchronously (*async*: not blocking the polling loop), committing only afterwards.
3. *Scale consumers horizontally* — Add more consumer copies (10 copies give about 10 times the throughput). A **partition** is one slice of a Kafka topic; each partition is read by at most one consumer in a group, so the topic must have at least 10 partitions to use 10 consumers ("≥ 10" means "at least 10"; "pre-provisioned" means set up in advance).
4. *Alert on consumer lag* — Notify engineers when lag is above 10,000 messages and trigger automatic scale-out with **KEDA** (Kubernetes Event-Driven Autoscaling, a tool that adds pods based on measures such as Kafka lag). *(Kubernetes and autoscaling explained fully in "Prerequisites" above)*

</details>

```
Order processing consumer: processes 10,000 orders/hour.
Flash sale event: order rate spikes to 100,000 orders/hour.

Without backpressure control:
  Kafka lag begins growing: 90,000 orders/hour lag rate.
  After 1 hour: 90,000 orders backlogged in Kafka.
  
  Consumer: max.poll.records=500, processing 10 records/second.
  To process 90,000 backlogged orders: 9,000 seconds = 2.5 hours.
  
  Consumer behavior: polls Kafka, gets 500 records, processes all 500 before next poll.
  Each batch: 500 records × external API call × 100ms = 50 seconds per batch.
  But: max.poll.interval.ms=300000 (5 minutes default).
  
  If processing a batch takes > 5 minutes (500 × 10s): Kafka considers consumer dead.
  Kafka: triggers rebalance → consumer kicked out of group.
  Consumer rejoins → reprocesses the same batch → same problem.
  Infinite rebalance loop.

Fix:
  1. Reduce max.poll.records to match processing capacity:
     Processing: 10 records/second.
     Poll interval: 10 seconds (max.poll.interval.ms=10000).
     max.poll.records = 10 × 10 = 100 (process 100 records, takes ~10 seconds).
     Consumer stays within max.poll.interval.ms → no rebalance.
  
  2. Separate I/O from processing (async processing):
     Poll records (fast) → add to local queue → async worker processes.
     Commit offsets only after processing completes (not after poll).
     
  3. Scale consumers horizontally:
     Flash sale: add 9 more consumer instances (10× throughput).
     Each consumer handles 1 of 10 Kafka partitions.
     Requires: order topic has ≥ 10 partitions (pre-provisioned).
  
  4. Alert on consumer lag:
     consumer_group_lag > 10000 → alert → spin up additional consumers (KEDA)
```

---

## Performance Considerations

### Rate Limiter Overhead Budget

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Overhead** — Extra cost added by a feature that is not the main work. The time spent checking the limit is overhead on every request.

**Budget** — A maximum you allow yourself to spend. Here: the limiter may use only about 1 percent of the request time.

**RPS per pod, avg request time** — 10,000 requests per second per pod; average request time 10 ms. A budget of 1 percent of 10 ms is 0.1 ms. *(RPS and pod explained fully in "Mental Model" and "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Time units** — *Millisecond (ms)* = 1/1,000 second. *Nanosecond* = 1/1,000,000,000 second (a billionth). The in-process check takes under 0.01 ms, i.e. only microseconds or nanoseconds, because it is just a *mutex plus a counter*.
- **In-process / local** — runs inside the same program, with no network trip.
- **Mutex** — a lock ("mutual exclusion") that lets only one part of the program change a shared value at a time, preventing two threads from corrupting it.
- **Counter** — a number that is incremented.

**LAN vs cross-AZ** — *LAN (Local Area Network)* is the fast network inside one building or data centre; Redis there takes 0.3 to 1 ms. An *AZ (Availability Zone)* is one separate data centre location within a cloud region; going across AZs is slower (1 to 5 ms) because of distance. *(Round trip explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**The overhead arithmetic** — At 10,000 RPS, each Redis check costing 0.3 to 1 ms sums to 3,000 to 10,000 ms of waiting every second, i.e. 3 to 10 seconds of waiting per second. The text equates this to 3 to 10 CPU cores. *(Note: this is mainly time spent waiting on the network, which holds up threads, rather than necessarily CPU computation; it still requires many concurrent workers to hide.)*
- **CPU core** — one independent processing unit inside the processor chip; one core can do one thing at a time.

**Batching the calls** — Instead of 10,000 Redis calls per second, a local approximate limiter syncs every 100 requests: 10,000 ÷ 100 = 100 calls per second, a 100-fold (100×) reduction. The price is accuracy: the count can overshoot by up to about 10 percent between syncs. For most uses acceptable, "rate limits are approximate by nature".

**Lua script performance** — Redis runs a Lua script as one atomic command, about 0.1 ms for a simple one. Doing the same with `MULTI/EXEC` (Redis's way to group several commands into one transaction, a bundle executed together) takes about 0.5 ms because of extra round trips and locking. Hence "always use Lua for atomic rate limiting operations". *(Atomic and Lua explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

</details>

```
At 10,000 RPS per pod:
  Rate limiter check: must complete in < 0.1ms (1% of 10ms avg request time)
  
  Local (in-process) rate limiter: < 0.01ms (nanoseconds — just a mutex + counter)
  Redis rate limiter (LAN): 0.3-1ms (network round trip)
  Redis rate limiter (cross-AZ): 1-5ms (cross-datacenter network)
  
  At 10,000 RPS: Redis adds 3,000-10,000ms of overhead per second of processing
  = 3-10 CPU cores consumed just for rate limiting Redis calls.
  
  Optimization: batch Redis calls
  Instead of: check rate limit for every request (10,000 Redis calls/second)
  Use: approximate local limiter that syncs every 100 requests
       → 100 Redis calls/second (100× reduction in overhead)
  
  Accuracy tradeoff: ±10% overshoot between sync intervals
  For most use cases: acceptable (rate limits are approximate by nature)

Lua script performance:
  Redis processes Lua scripts as a single atomic command.
  Lua script execution: ~0.1ms for simple scripts
  vs: multiple MULTI/EXEC commands: ~0.5ms (more round trips, locking)
  → Always use Lua for atomic rate limiting operations
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit costs you another, so nothing is best at everything. The two tables compare the options along several qualities.

**Table columns**
- **Memory** — how much storage the algorithm needs per client.
- **Accuracy** — how close the decision is to the true count of recent requests.
- **Burst handling** — how well it deals with sudden short rushes (see "Rate Limiting Algorithms — Comparison" above for *burst*).
- **Implementation** — how hard it is to build.

**Big-O notation: O(1), O(requests), O(queue)** — A shorthand for how cost grows with the amount of data. `O(1)` = constant (the same tiny amount however many requests). `O(requests)` = grows in step with the number of requests remembered (the Sliding Window Log stores every timestamp). `O(queue)` = grows with the size of the waiting line (the Leaky Bucket's queue of requests).

**Poor / Exact / Good / Excellent / None** — Plain ratings. "Poor accuracy" for Fixed Window refers to the *boundary burst*; "Exact" means it counts precisely; "None" burst handling for Leaky Bucket means it deliberately allows no bursts, a strictly smooth output. "Trivial / Simple / Medium / Complex" rate how hard the code is.

**±8%** — "Plus or minus eight percent": the Sliding Window Counter's estimate may be off by that much either way. *(approximation explained fully in "Rate Limiting Algorithms — Comparison" above)*

**The five algorithms** — Fixed Window, Sliding Window Log, Sliding Window Counter, Token Bucket and Leaky Bucket, each explained in "Rate Limiting Algorithms — Comparison" above.

**Second table (layers)** — Where to apply limits.
- **CDN / Edge** — worldwide outer servers; coarse (per IP) but cheapest because rejected traffic never reaches your own systems.
- **API Gateway** — the front door; per API key or user.
- **Service Mesh** — controls between internal services.
- **Application** — your own code; knows the full business context, so can limit per operation and per tier, but costs more latency because the request has already travelled deep into the system.
- **Coverage** — what traffic the layer sees. **Granularity** — how fine the rule is. **Latency cost** — how much waiting the check adds. *(all explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*

</details>

| Algorithm | Memory | Accuracy | Burst Handling | Implementation |
|-----------|--------|----------|----------------|----------------|
| Fixed Window | O(1) | Poor (boundary burst) | Poor | Trivial |
| Sliding Window Log | O(requests) | Exact | Good | Complex |
| Sliding Window Counter | O(1) | Good (~±8%) | Good | Simple |
| Token Bucket | O(1) | Good | Excellent (allows burst to capacity) | Medium |
| Leaky Bucket | O(queue) | Exact (smoothed) | None (strictly smooth) | Medium |

| Layer | Coverage | Granularity | Latency Cost |
|-------|----------|-------------|--------------|
| CDN / Edge | Global (all traffic) | IP-level | Lowest (before reaching infra) |
| API Gateway | All API traffic | API key / user | Low |
| Service Mesh | Service-to-service | Per service | Low |
| Application | Full business context | Per operation, per tier | Medium |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system serving real users. "Production considerations" are the things to keep in mind when running it for real.

**Fail open vs fail closed** — What to do if the rate limiter itself is down: *open* = allow all traffic (an outage of the limiter becomes brief unthrottled traffic), *closed* = reject all (the limiter's outage becomes a full service outage). The chapter's advice: default to fail open, with an alert. *(explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**Jitter on `Retry-After`** — Adding a random amount to the suggested wait, so rate-limited clients do not all return at the same second. `60 + random(0, 30)` means between 60 and 90 seconds. *(Jitter and Retry-After explained fully in "Designing a Rate Limiting Architecture for an API Platform" and "5. Throttling — Service-Level Admission Control" above)*

**Rate limiting the error responses** — The 429 and 503 answers themselves can trigger floods of immediate retries. A secondary rule says: a client that has received 10 consecutive 429s in 1 minute is forced into a longer backoff window. *(Backoff explained fully in "Designing a Rate Limiting Architecture for an API Platform" above)*

**Monitor rejected request rates by endpoint and tier** — Keep a measurement of how many requests are refused, broken down by web address and subscription level, to see if the limits are set too low. *(Metrics explained fully in "Designing a Rate Limiting Architecture for an API Platform" above)* **Enterprise tier** — the highest-paying plan.

**Tuning from observed behaviour** — Set the limits using real measurements rather than guesses.

**Separate Redis for rate limiting** — Use a dedicated Redis instance (not the one that also caches data).
- **Eviction** — when a cache is full, Redis deletes some keys to make room; if the limiter's keys are on the same Redis, they could be deleted so that limits silently stop working.
- **Memory pressure** — memory nearly full, causing slowdowns and evictions.
- **Latency spikes** — sudden short periods of slowness; big cached values can cause them.
- **Latency target (< 1 ms)** — a limiter should answer in under a millisecond.

**Priority-based load shedding** — Under overload drop unimportant work (analytics, non-critical reads) before important work (checkout, payments); define the priority levels for each endpoint explicitly, and test that they work. *(Load shedding and priorities explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**Endpoint** — A specific address of an API that does one thing (for example the "create order" address). *(explained fully in "Stripe's Rate Limiting Architecture" above)*

</details>

1. **Always implement fail-open for rate limiters.** If Redis is unavailable and you fail-closed (reject all requests), your rate limiter has become a service outage. Fail-open (allow traffic) with an alert is the correct default. The brief period of unthrottled traffic during a Redis outage is a controlled risk; total service unavailability is not.
2. **Add jitter to `Retry-After` headers.** A fixed `Retry-After: 60` causes all rate-limited clients to retry simultaneously at T+60, recreating the overload. Add random jitter: `Retry-After: 60 + random(0, 30)`.
3. **Rate limit error responses (429/503) themselves.** Clients that receive 429 and immediately retry (without backoff) generate more load. Apply a secondary rate limit: if a client has received 10 consecutive 429s in 1 minute, apply a longer backoff window.
4. **Monitor rejected request rates by endpoint and tier.** If enterprise tier clients are being rate limited frequently, your limits may be too low for their legitimate usage. Rate limits should be tuned based on observed behavior, not guesswork.
5. **Separate rate limit Redis from other Redis instances.** Rate limiting requires low latency (< 1ms). Sharing Redis with caching (which may have large values and memory pressure) risks eviction of rate limit keys or latency spikes from memory operations.
6. **Implement priority-based load shedding.** Under overload, shed analytics events and non-critical reads before checkout and payment operations. Explicitly define your priority tiers per endpoint and test that the shedding logic is correct.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Boundary burst with fixed windows** — A fixed-window limit of 100 per minute lets 100 requests through at second 59 and 100 more at second 61: 200 in two seconds. Prefer token bucket or sliding window counter. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Service level vs gateway** — Limiting inside the service means each rejected request has already used resources: a *connection* (an open communication channel), a *thread* (a worker running part of the program) and *parsing* (reading and understanding the request's text). The *API gateway* rejects earlier, before any service spends resources. *(API gateway explained fully in "Learning Objectives" above)*

**`Retry-After` and RFC 6585** — Without the header the client does not know when to retry: it may hammer immediately or give up. An *RFC (Request for Comments)* is a numbered document that defines an internet standard; RFC 6585 defines status 429. *(Retry-After explained fully in "5. Throttling — Service-Level Admission Control"; RFC in "Designing a Rate Limiting Architecture for an API Platform" above)* *(Note: RFC 6585 says 429 responses "MAY" include Retry-After; it is strongly recommended rather than strictly required.)*

**Concurrency limits and service startup** — A newly started *pod* has an empty *connection pool* (a set of reusable connections to a database not yet opened) and a *cold JVM*. The *JVM (Java Virtual Machine)* is the runtime that runs Java programs; *cold* means it has not yet optimised the frequently used code, so the first requests are slower. A limit tuned for steady state may reject too aggressively during this *warm-up*. *(Concurrency limit explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*
- *`initialDelaySeconds`* — this is really a Kubernetes *probe* setting (how long to wait after the program starts before checking that it is healthy), not a rate-limiter option; the intended idea is to delay or ramp up the limiter's strictness over about 60 seconds. *(Kubernetes explained fully in "Prerequisites" above)*
- *Ramp up the limit* — start low and raise it gradually.

</details>

1. **Fixed window rate limiting without accounting for boundary bursts.** A limit of 100 requests per minute implemented as a fixed window allows 200 requests in 2 seconds at the window boundary. Use token bucket or sliding window counter for production rate limiting.
2. **Rate limiting only at the service level (not at the gateway).** Rate limiting at the service means the request has already consumed server resources (connection, thread, parsing) before being rejected. Rate limit at the API gateway to shed load before it reaches services.
3. **Not returning `Retry-After` headers on 429 responses.** Without `Retry-After`, clients don't know when to retry — they may retry immediately (amplifying load) or give up entirely. `Retry-After` is required by RFC 6585 for 429 responses.
4. **Setting concurrency limits without accounting for service startup.** A new pod has an empty connection pool and cold JVM. Its first N requests are slower than steady state. If the concurrency limiter is set for steady-state performance, it may reject too aggressively during warmup. Use `initialDelaySeconds` on the limiter, or ramp up the limit over 60 seconds.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Global limit divided equally across pods** — "10,000 RPS ÷ 10 pods = 1,000 RPS per pod" looks sensible, but when *autoscaling* adds 5 pods the effective limit becomes 15 × 1,000 = 15,000. The correct design is a central shared counter (Redis). *(Pod, autoscaling and Redis explained fully in "3. Rate Limiting Taxonomy — Where to Apply", "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" and "Prerequisites" above)*

**Load shedding at the wrong layer (too deep)** — Rejecting a request only after it has been *decoded* (turned from raw bytes into a structure the program understands), *authenticated* (checked who the caller is), and *routed to a handler* (sent to the code that processes it) wastes the work already done. *Socket accept level* means refusing at the moment the network connection is accepted. Shed at the earliest possible point. *(Load shedding explained fully in "Importance" above)*

**Backpressure that propagates too aggressively** — If service A refuses all new work whenever B has one slow response, a brief hiccup in B becomes an outage in A. A *buffer/lag window* (a waiting period or tolerance before reacting) smooths it: only propagate if B has been slow for over 30 seconds *and* A's queue is growing. *(Backpressure and propagating upstream explained fully in "Importance" and "Mental Model" above)*

**Not testing backpressure under realistic load** — Backpressure is *emergent* (behaviour that arises from many parts interacting and is hard to predict by reasoning alone). *Load patterns* are the shapes of traffic (steady, spiky). Test questions like "what if my dependency runs at 10 percent of its normal speed?" before production, or you will learn the answer in an incident. *(Dependency explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

**Senior vs beginner mistakes** — "Senior" mistakes are subtler design errors that experienced engineers still make because the system is dynamic.

</details>

1. **Global rate limit divided equally across pods (not accounting for pod scaling).** "Global limit 10,000 RPS / 10 pods = 1,000 RPS per pod." When autoscaling adds 5 more pods, the global limit is now effectively 15,000 RPS (15 × 1,000). The rate limit moves with the pod count — not what was intended. Solution: use a central Redis-based global rate limiter, not per-pod limits.
2. **Load shedding at the wrong layer (too deep).** If you shed requests after they've been decoded, authenticated, and routed to a handler — you've already done most of the work. Shed as early as possible (at the socket accept level or in the first middleware layer) to minimize wasted work.
3. **Backpressure that propagates too aggressively.** If every slow response from Service B causes Service A to immediately reject new requests (backpressure), a brief B slowdown causes an A outage. Backpressure should have a buffer/lag window: "if B has been slow for > 30 seconds AND my queue is growing" before propagating.
4. **Not testing backpressure under realistic load patterns.** Backpressure behavior is emergent — it's hard to reason about in isolation. Always test: "what happens to my service when the downstream dependency runs at 10% speed?" without this test, backpressure failure modes are discovered in production.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A sign in a design that hints at deeper trouble, like a bad smell in a kitchen that suggests food gone off. It is not proof of a bug, but a prompt to investigate. The `→` arrows separate the smell from its likely consequence.

**Public endpoint** — A service address reachable by anyone on the internet. Without limits, one misbehaving caller can exhaust the service for everyone. *(misbehaving client explained fully in "Importance" above)*

**Fixed window limiting** — causes the boundary burst, allowing twice the intended rate. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Limiter that fails closed** — If the limiter is down, everything is rejected: the limiter's outage becomes the service's outage. *(explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**No `Retry-After` on 429** — Clients retry immediately, causing a retry storm. *(explained fully in "The 503 Retry Storm — When Load Shedding Creates More Load" above)*

**Unbounded queue / OOM** — A waiting line with no maximum size grows until memory runs out and the program crashes (OOM = out of memory). Always bound it and apply backpressure. *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Load shedding after processing** — Rejecting only after doing the work wastes resources.

**Rate-limit Redis shared with application cache** — A cache is allowed to delete old entries when full (*eviction*), which can remove limiter keys; the limits then silently stop working. *(explained fully in "Production Considerations" above)*

</details>

- **No rate limiting on public endpoints** → one misbehaving client can exhaust the service for everyone
- **Fixed window rate limiting** → boundary burst allows 2× the intended rate
- **Rate limiter that fails closed** → rate limiter outage = service outage
- **No `Retry-After` on 429** → clients retry immediately → retry storm
- **Queue that grows without bound** → OOM under sustained overload (no backpressure)
- **Load shedding after request processing** → wasted resources; shed at the earliest possible point
- **Rate limit Redis shared with application cache** → cache pressure evicts rate limit keys → rate limiting silently disabled

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer** — A very senior engineer responsible for system-wide decisions. *(explained fully in "Importance" above)* **Perspective** — a point of view; here, how such a person thinks about the topic.

**API contract** — The promise an API makes about how it behaves. A rate limit is part of it: "stay within this limit and we serve you; exceed it and we clearly tell you so you can adjust". It is a *product decision* (affects what customers experience and pay for) as much as a technical one. **Capacity management** — planning and protecting how much work a system can take.

**Natural burst pattern** — The usual shape of a client's traffic.
- *Mobile apps* — burst on startup, when the app loads the feed, profile and notifications at once.
- *Payment processors* — a steady trickle.
- *Analytics events* — high volume and bursty.
- Choose the algorithm to match: token bucket for bursty clients, leaky bucket for smooth outbound calls. *(both explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Cost model / cost-based rate limiting** — Counting the *expense* of requests instead of just their number, because "search all orders" might be 100 times heavier than "get one order by ID". Limits are expressed in *points* (units of cost). *(Cost units explained fully in "Stripe's Rate Limiting Architecture" above)* **GitHub** and **Shopify** (an online-store platform) are named as companies using this approach.

**Where is the bottleneck** — A *bottleneck* is the narrowest part of a system, which limits the speed of the whole thing, like the neck of a bottle. The answer given: limit at the gateway for external traffic (cheap but coarse), at the service for service-to-service traffic (more expensive but precise), and use adaptive concurrency limits for changing capacity. *(Adaptive concurrency explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

**Enterprise clients during a Redis outage** — With fail open, a customer near their limit suddenly gets unlimited capacity; with fail closed they get 429s although the service has capacity. *SLA (Service Level Agreement)* is the formal promise to a customer about service quality; the *trust model* is how much you trust clients to behave without strict enforcement. *(fail open/closed explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**Proactive communication** — Telling clients their status *before* they hit the limit by including `X-RateLimit-Remaining` in every response; clients can slow themselves at about 80 percent usage. *(header explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

</details>

Rate limiting is an API contract and a capacity management tool simultaneously. When you set a rate limit, you are making a promise to clients: "If you stay within this limit, we will serve you. If you exceed it, we will signal this clearly so you can adapt." The design of rate limiting is therefore a product decision as much as a technical one.

**The Principal Engineer's rate limiting questions:**

1. **What is the natural burst pattern of your clients?** Mobile apps: burst on startup (load feed, profile, notifications simultaneously). Payment processors: steady trickle. Analytics events: high volume, bursty. The rate limit algorithm must match the client's natural behavior — a token bucket for bursty clients, leaky bucket for smooth outbound calls.

2. **What is the cost model?** Not all requests are equal. A "search all orders" request is 100× more expensive than "get order by ID." Rate limit by cost (points), not just by count. Stripe, GitHub, and Shopify all use cost-based rate limiting.

3. **Where is the bottleneck?** Rate limiting at the API gateway is cheap but coarse. Rate limiting in the service is expensive but precise. The correct answer: rate limit at the gateway for external traffic, rate limit at the service for cross-service traffic, and use adaptive concurrency limits to handle dynamic capacity.

4. **What happens to legitimate enterprise clients during a Redis outage?** If you fail-open during Redis unavailability, enterprise clients who are near their limit may suddenly see unlimited capacity. If you fail-closed, they see 429s even though your service has capacity. Neither is ideal — the right answer depends on your SLA and trust model.

5. **How do clients know they're rate limited before it happens?** Proactive communication: if a client is approaching 80% of their rate limit, include `X-RateLimit-Remaining` in every response. Well-designed clients can back off before hitting the limit — reducing rejected requests and improving their experience.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist in which engineers examine a design to find weaknesses before it goes live. These questions are the checklist.

**Public endpoints and API gateway** — Addresses reachable by anyone; the gateway is the front door where limits should be applied. *(explained fully in "Architecture Smells" and "Learning Objectives" above)*

**Algorithm and burst traffic** — Does the chosen algorithm (token bucket good, fixed window risky because of the boundary burst) handle sudden rushes? *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Fail-open or fail-closed on Redis unavailability** — *(explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)* The review asks: do we know what happens, and is it intended?

**429 headers** — `Retry-After` and the `X-RateLimit-*` family. *(explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

**Per-tier limits** — Different limits for each subscription level. *(explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Kafka consumers, `max.poll.records`** — Is each Kafka reader controlling its pace? `max.poll.records` caps how many messages come per poll; it should be tuned to what the consumer can really process. *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Priority-based load shedding** — Critical operations shed last. *(explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**Monitoring items** — *Rejection rate* (how many requests are refused), *consumer lag* (how far behind Kafka readers are), *queue depth* (how many items wait) and *concurrency utilization* (what fraction of the permitted simultaneous requests is in use; high means close to refusing). *(explained fully in "7. Backpressure" and "5. Throttling" sections above)*

**Retry storm testing** — Test whether a 503 during overload makes clients retry in a way that worsens the overload. *(explained fully in "The 503 Retry Storm — When Load Shedding Creates More Load" above)*

**Adaptive vs manually configured concurrency limits** — Hand-set numbers can become *stale* (out of date) after changes; adaptive limits adjust automatically. *(explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

</details>

1. Is rate limiting applied at the API gateway level for all public endpoints?
2. What algorithm is used? Does it correctly handle burst traffic (token bucket) or is it fixed window (boundary burst risk)?
3. What happens when the rate limiting backend (Redis) is unavailable — fail-open or fail-closed? Is this the intended behavior?
4. Do 429 responses include `Retry-After` and `X-RateLimit-*` headers?
5. Is there a per-tier rate limit for different subscription levels?
6. Is backpressure implemented in all Kafka consumers? Is `max.poll.records` tuned to sustainable processing capacity?
7. Is there load shedding for overload scenarios? Is it priority-based (critical operations shed last)?
8. Is there monitoring for: rate limit rejection rate, consumer lag, queue depth, concurrency utilization?
9. Are retry behaviors tested — specifically, does a 503 during overload trigger a retry storm?
10. Is adaptive concurrency limiting used, or are concurrency limits manually configured (and therefore potentially stale)?

---

## Visual / Animation Specification

### Animation 1: Token Bucket — Burst and Drain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated picture (a "storyboard") that a designer would later build, to teach a concept visually. Nothing here is code; it describes what should be drawn.

**Visual elements** — A *bucket* with a water-level indicator = the number of tokens left. A *faucet* at the top = the refill (tokens arriving at 10 per second). A *drain* at the bottom = requests using tokens.

**Token Bucket** — Tokens are added at a steady speed up to a capacity; each request spends one; when empty, requests are refused. *(explained fully in "Learning Objectives" and "Rate Limiting Algorithms — Comparison" above)*

**The timeline** — T=0: a full bucket of 100 tokens, faucet dripping at 10/second. *Burst event*: 80 requests arrive together and use 80 tokens, leaving 20; the green arrows are served requests. *High traffic*: requests come faster than the refill, the bucket hits 0 and an "EMPTY" indicator flashes red; the next 5 requests bounce off (rejected) and a "429 Too Many Requests" label appears. *Recovery*: with no requests for 10 seconds the faucet refills 10 × 10 = 100 tokens; traffic is served again. *(burst and 429 explained fully in "Rate Limiting Algorithms — Comparison" and "1. Token Bucket Rate Limiter — Redis Implementation" above)*

**Caption** — The short explanatory text under the picture: bursts up to capacity are allowed, the refill speed controls the sustained rate, and the excess is rejected with 429.

</details>

**Visual: a bucket with a water level indicator, a faucet (refill) at the top, and a drain (requests) at the bottom.**

**T=0:** Bucket is full (100 tokens). No traffic. Faucet drips slowly (10 tokens/second).

**Burst event:** 80 tokens drain rapidly (80 requests arrive). Bucket: 20 tokens. Requests served: green arrows fly out.

**High traffic:** Requests arrive faster than refill. Bucket drains to 0. "EMPTY" indicator flashes red. Next 5 requests: bounce off bucket (rejected). "429 Too Many Requests" label appears.

**Recovery:** No new requests for 10 seconds. Faucet fills bucket: 0 → 100 tokens. Traffic resumes: all served.

**Caption:** "Allows burst up to capacity. Controls sustained rate via refill speed. Excess rejected with 429."

### Animation 2: Backpressure Propagation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written storyboard of a picture that would be animated; it is not code. *(explained fully in "Animation 1: Token Bucket — Burst and Drain" above)*

**Producer, Queue, Consumer** — The three boxes: the *producer* makes items, the *queue* holds waiting items, the *consumer* processes them. *(Producer/consumer explained fully in "Importance" above; queue in "Mental Model" above)*

**Items per second** — The speed unit. Phase 1: producer 10/s, consumer 10/s, queue stays at 0 (balanced). Phase 2: the consumer slows to 5/s (its dependency is slow), so the queue grows by 5/s: 5 items, then 50, then 500. The queue's colour goes yellow (warning) then red (overflow). *(Dependency explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

**Without backpressure** — The queue overflows, items are dropped (shown as X marks) and the consumer crashes (the OOM indicator: out of memory). *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**With backpressure** — When the queue reaches a threshold (50), a signal flows backward Consumer → Queue → Producer meaning "at capacity, slow down". The producer drops from 10 to 5 items/s and the queue stabilises at 50 (steady, no overflow, no crash).
- **Threshold** — a trigger level.
- **Stabilise** — stop growing or shrinking.
- **Sustainable** — can continue indefinitely.

**Caption** — The capacity constraint travels upstream, so there is no overflow and no crash. *(upstream explained fully in "Mental Model" above)*

</details>

**Three boxes: Producer → Queue → Consumer.**

**Phase 1 (balanced):** Producer emits 10 items/second. Consumer processes 10 items/second. Queue: stable at 0 items.

**Phase 2 (consumer slows):** Consumer slows to 5 items/second (dependency slow). Queue fills: 5 items → 50 items → 500 items. Queue turns yellow (warning), then red (overflow).

**Without backpressure:** Queue overflows. Items drop (X marks). Consumer crashes (OOM indicator).

**With backpressure:** Queue fills to threshold (50). Signal sent upstream: "Consumer at capacity, slow down." Arrow flows backwards: Consumer → Queue → Producer. Producer reduces: 10 → 5 items/second. Queue: stabilizes at 50. System sustainable.

**Caption:** "Backpressure: capacity constraint propagates upstream. Queue stabilizes. No overflow. No crash."

---

## Hands-On Tutorial

### Token Bucket Rate Limiter with Redis

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block covers a full working program (Python, Lua, shell commands).

**Hands-on tutorial** — A step-by-step exercise where you build and run something yourself. Here: a small web service protected by a token bucket limiter.

**Token bucket, Redis, Lua script, atomic** — As already explained: a bucket refilled at a steady rate; a fast in-memory database; a small Redis-embedded program; one uninterruptible step. The Lua script in the Python string is the same one as in "1. Token Bucket Rate Limiter — Redis Implementation", just without comments. *(all explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

**Flask** — A small, popular Python toolkit for building web services. 
- `app = Flask(__name__)` — create the web application; `__name__` is a built-in naming value Flask needs.
- `from flask import Flask, request, jsonify, g` — load pieces: `request` (the incoming request), `jsonify` (turn data into a JSON reply), `g` (a scratch area that lasts for one request).
- `@app.route('/api/orders', methods=['GET'])` — a *decorator* that says "run the function below when someone sends a GET to the address `/api/orders`". `methods=['GET']` limits it to GET requests (a read).
- `app.run()` — start the web server (default port 5000).
- `if __name__ == '__main__':` — "only run this when the file is started directly, not when imported by another file".

**Redis connection** — `r = redis.Redis(host='localhost', port=6379, decode_responses=True)` connects to Redis on the same machine (`localhost`), on port `6379` (the default Redis door number), and `decode_responses=True` returns text instead of raw bytes.

**Triple-quoted string** — `""" ... """` holds a long multi-line piece of text, here the Lua script, so Python can send it to Redis. `r.register_script(...)` loads it.

**Dictionary** — `TIER_CONFIG = {"free": {"capacity": 10, "refill_rate": 1.67}, ...}` is a *dictionary* (a lookup table of name → value). Free: bucket of 10, refill 1.67/s (about 100 per minute); pro: 50 and 16.7 (1,000/min); enterprise: 500 and 167 (10,000/min). `TIER_CONFIG.get(tier, TIER_CONFIG["free"])` looks up the tier or falls back to free if unknown.

**Decorator and `functools.wraps`** — A *decorator* wraps an existing function with extra behaviour; `rate_limit(f)` takes a function `f` and returns a version that first checks the limit. `def decorated(*args, **kwargs)` accepts any arguments and passes them on (`*args` = positional, `**kwargs` = named). `@functools.wraps(f)` copies the original function's name and details to the wrapper. The decorator is applied with `@rate_limit` above `get_orders`.

**Request details** — `request.headers.get('X-API-Key', 'anonymous')` reads the caller's API key from the headers, or uses "anonymous" if missing. `get_tier_for_key(api_key)` looks up the plan; it is not defined in the snippet (the comment says "from DB/cache").

**`try ... except redis.RedisError`** — Try the Redis call; if Redis raises an error (down, timeout), the `except` branch sets `allowed, remaining = 1, -1`: allow the request (*fail open*) and use `-1` to mean "remaining count unknown". `allowed, remaining, retry_after_ms = result` is *unpacking*: assigning the three list items to three names.

**Responses** — `jsonify({...})` builds a JSON body; `response.status_code = 429` sets the status; `response.headers['Retry-After'] = str(retry_after_ms // 1000 + 1)` sets the wait in whole seconds (rounded up by adding 1). `g.rate_limit_remaining = remaining` stores a value for later in the same request. `return jsonify({"orders": []})` answers with an empty list of orders.

**Shell commands** — Lines typed into a terminal (the text window for giving commands). `#` starts a comment.
- `pip install flask redis` — `pip` is Python's package installer; this downloads the two libraries.
- `docker run -d --name redis -p 6379:6379 redis:7-alpine` — **Docker** runs programs in lightweight sealed boxes called *containers*. `run` starts one; `-d` runs it in the background (detached); `--name redis` names it; `-p 6379:6379` connects port 6379 of your computer to port 6379 inside the container; `redis:7-alpine` is the *image* (the packaged program: Redis version 7 on the small Alpine Linux base).
- `python app.py &` — run the Python program in a file called `app.py`; the `&` puts it in the background so you can keep typing.
- `for i in $(seq 1 5); do ... done` — a *loop* repeating the lines 5 times; `seq 1 5` produces 1,2,3,4,5 and `$(...)` inserts a command's output. The second loop does it 20 times. The trailing `\` continues the command on the next line.
- `curl -s -o /dev/null -w "Status: %{http_code}, Remaining: %{header.x-ratelimit-remaining}\n" -H "X-API-Key: user123" http://localhost:5000/api/orders` — `curl` sends a web request from the terminal. `-s` is silent (no progress bar); `-o /dev/null` throws the body away; `-w "..."` prints a custom message after (`%{http_code}` is the status and `%{header.x-ratelimit-remaining}` a header value; `\n` is a new line); `-H "X-API-Key: user123"` adds a header; the last item is the address (`localhost:5000` = this computer, port 5000). *(Note: `%{header.NAME}` needs a recent curl, version 7.84 or later.)*
- `redis-cli monitor | grep ratelimit` — `redis-cli` is Redis's command-line tool; `monitor` streams every command Redis receives; `|` (a *pipe*) feeds that stream into `grep ratelimit`, which prints only lines containing "ratelimit". *(Note: `monitor` slows Redis, so use it only for debugging, never in production.)*
- `→ Should see 429 after the bucket is exhausted` — `→` is a note meaning "expected result"; the first 10 requests (capacity 10 for the free tier) should return 200, then 429.

</details>

```python
# Complete implementation: token bucket rate limiter + middleware

import redis
import time
import functools
from flask import Flask, request, jsonify, g

app = Flask(__name__)
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

TOKEN_BUCKET_SCRIPT = """
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local requested = tonumber(ARGV[3])
local now = tonumber(ARGV[4])

local state = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(state[1]) or capacity
local last_refill = tonumber(state[2]) or now

local elapsed_ms = now - last_refill
local tokens_to_add = (elapsed_ms / 1000) * refill_rate
tokens = math.min(capacity, tokens + tokens_to_add)

local allowed = 0
local retry_after = 0

if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
else
    local deficit = requested - tokens
    retry_after = math.ceil((deficit / refill_rate) * 1000)
end

local ttl = math.ceil((capacity / refill_rate) * 1000) + 1000
redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
redis.call('PEXPIRE', key, ttl)
return {allowed, math.floor(tokens), retry_after}
"""

rate_limiter_script = r.register_script(TOKEN_BUCKET_SCRIPT)

TIER_CONFIG = {
    "free": {"capacity": 10, "refill_rate": 1.67},      # 100/min
    "pro": {"capacity": 50, "refill_rate": 16.7},         # 1000/min
    "enterprise": {"capacity": 500, "refill_rate": 167},  # 10000/min
}

def rate_limit(f):
    @functools.wraps(f)
    def decorated(*args, **kwargs):
        api_key = request.headers.get('X-API-Key', 'anonymous')
        tier = get_tier_for_key(api_key)  # lookup tier from DB/cache
        config = TIER_CONFIG.get(tier, TIER_CONFIG["free"])
        
        try:
            now_ms = int(time.time() * 1000)
            result = rate_limiter_script(
                keys=[f"ratelimit:{api_key}"],
                args=[config["capacity"], config["refill_rate"], 1, now_ms]
            )
            allowed, remaining, retry_after_ms = result
        except redis.RedisError:
            # Fail open: Redis unavailable → allow traffic
            allowed, remaining = 1, -1  # -1 signals "unknown" to client
        
        if not allowed:
            response = jsonify({
                "error": "rate_limit_exceeded",
                "message": "Too many requests. See Retry-After header."
            })
            response.status_code = 429
            response.headers['Retry-After'] = str(retry_after_ms // 1000 + 1)
            response.headers['X-RateLimit-Limit'] = str(config["capacity"])
            response.headers['X-RateLimit-Remaining'] = "0"
            return response
        
        g.rate_limit_remaining = remaining
        g.rate_limit_limit = config["capacity"]
        response = f(*args, **kwargs)
        response.headers['X-RateLimit-Limit'] = str(config["capacity"])
        response.headers['X-RateLimit-Remaining'] = str(remaining)
        return response
    return decorated

@app.route('/api/orders', methods=['GET'])
@rate_limit
def get_orders():
    return jsonify({"orders": []})

if __name__ == '__main__':
    app.run()
```

```bash
# Test rate limiting:
# Install dependencies:
pip install flask redis

# Start Redis:
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Run the service:
python app.py &

# Test normal requests:
for i in $(seq 1 5); do
  curl -s -o /dev/null -w "Status: %{http_code}, Remaining: %{header.x-ratelimit-remaining}\n" \
    -H "X-API-Key: user123" \
    http://localhost:5000/api/orders
done

# Exhaust the rate limit:
for i in $(seq 1 20); do
  curl -s -o /dev/null -w "Status: %{http_code}\n" \
    -H "X-API-Key: user123" \
    http://localhost:5000/api/orders
done
# → Should see 429 after the bucket is exhausted

# Monitor Redis:
redis-cli monitor | grep ratelimit  # watch rate limit key updates
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise categories** — *Conceptual* questions check that you understand ideas in words. *Architecture* questions ask you to design a system. *Quantitative* questions need arithmetic.

**Boundary burst** — With a fixed window of 100 requests per minute, 100 requests at second 59 plus 100 at second 61 make 200 in 2 seconds. Exercise 1 asks you to show this with numbers. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Rate limiting vs throttling** — Rate limiting is per client ("you sent too many"); throttling is the service limiting its own concurrent work based on its capacity ("I am too busy"). Exercise 2 asks for one use case each. *(both explained fully in "Importance" and "5. Throttling — Service-Level Admission Control" above)*

**Token bucket: capacity and refill rate** — *Capacity* is the maximum number of tokens (the largest burst); *refill rate* is how fast tokens return (the long-term average speed). They interact: capacity decides how much you can do at once; the refill rate decides how fast the bucket recovers afterwards. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Backpressure, and TCP backpressure** — A slow receiver tells a fast sender to slow down. TCP does this natively with its *receive window* (the receiver advertises its free buffer space; zero means stop). Application-level backpressure is still needed because TCP only reacts when buffers are full, at which point the sender simply blocks and other trouble can follow, whereas the application can signal earlier and with more detail. *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Load shedding** — Refusing some requests so the rest are served well, instead of letting all of them become slow. *(explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**Design (public API, 3 tiers, 1M users)** — Free: 100 per minute, Pro: 1,000 per minute, Enterprise: 10,000 per minute. You must address the *algorithm* choice, the *storage* choice (where counters live, e.g. Redis), the *failure mode* (open or closed) and the *headers*. *(Tiers explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Kafka consumer (Exercise 7)** — A reader processes 1,000 orders per second, but the producer sends 10,000 per second during *Black Friday* (a huge shopping day in the US). The backlog accumulates in memory, causing an OOM crash after an hour. The fix uses backpressure: pull only what you can process, bound the buffer, scale out consumers. *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Cascading failure (Exercise 8)** — Under overload the service gets slower, clients time out and retry, adding more load, and so on. A load shedding strategy (priority, early rejection, retry limits with backoff) prevents the collapse. *(explained fully in "Importance" and "The 503 Retry Storm — When Load Shedding Creates More Load" above)*

**Exercise 9 numbers** — Capacity 100, refill 10 per second, a client sending 30 requests per second for 5 seconds (150 requests). You count the allowed and refused requests and the time until the next request is possible.

**Exercise 10 numbers** — Window 60 s, limit 100. At T=75 s: previous window 80 requests, current window 40. Use `prev × (1 - elapsed/window) + current` to decide how many more requests are allowed. *(formula explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Notation** — `req/minute` = requests per minute, `10/second` = 10 per second, `T=75s` = at 75 seconds, `→` = leads to, `×` = multiplied by.

</details>

**Conceptual:**
1. Explain the boundary burst problem with fixed window rate limiting. Give a specific example with numbers showing how a 100 req/minute limit can allow 200 requests in 2 seconds.
2. What is the difference between rate limiting and throttling? Give one use case where you would apply each.
3. Explain the token bucket algorithm. What does the bucket capacity control? What does the refill rate control? How do they interact?
4. What is backpressure? How does TCP implement backpressure natively? Why is application-level backpressure needed in addition to TCP backpressure?
5. What is load shedding? Why is it preferable to letting all requests degrade simultaneously under overload?

**Architecture:**
6. Design a rate limiting system for a public API with 3 tiers (free: 100/min, pro: 1000/min, enterprise: 10000/min) and 1M total users. Address: algorithm choice, storage choice, failure mode, and headers.
7. A Kafka consumer is processing orders at 1,000/second. During Black Friday, the producer sends 10,000 orders/second. After 1 hour, the consumer crashes (OOM). Design the fix using backpressure principles.
8. A service is experiencing cascading failure: under overload, it becomes so slow that clients retry, which adds more load. Design a load shedding strategy that prevents this collapse.

**Quantitative:**
9. Token bucket: capacity=100, refill_rate=10/second. A client sends 150 requests in the first 5 seconds at a rate of 30/second. How many requests are allowed? How many are rejected? After the 150 requests, how long until the client can make another request?
10. Sliding window counter: window=60s, limit=100. At T=75s, the previous window (0-60s) had 80 requests, and the current window (60-120s) has 40 requests so far. How many additional requests can the client make? Show the calculation.

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Token bucket** — A bucket holding up to *capacity* tokens, refilled steadily; each request spends a token, and it is refused when the bucket is empty. Here: capacity 100, refill 10 tokens per second. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Initial state: full** — At the start the bucket holds all 100 tokens, so a burst can be served.

**Reading the walk-through** — Each second, 30 requests arrive (30 per second × 5 seconds = 150). The solution tracks the bucket level:
- Start 100. T=0: use 30, leaving 70.
- T=1: add 10 (80), use 30, leaving 50.
- T=2: add 10 (60), use 30, leaving 30.
- T=3: add 10 (40), use 30, leaving 10.
- T=4: add 10 (20); 30 requests arrive but only 20 tokens exist: **20 allowed, 10 rejected**.
- *(Note: the lines in the original that say things like "Net: 70 tokens available" and "40 + 10 refill = 50" are a little loose in their bookkeeping; the final totals above are the right ones.)*

**Totals** — Allowed = 30 + 30 + 30 + 30 + 20 = 140; rejected = 10. Check: the bucket supplied 100 starting tokens plus 4 refills of 10 (at T=1, 2, 3 and 4) = 140 tokens in total, and all 140 were spent.

**Wait time** — At T=4 the bucket is at 0 and needs 1 token; at 10 tokens per second one token arrives in 1 ÷ 10 = 0.1 second = 100 ms (*milliseconds*, thousandths of a second).

**Notation** — `**` marks bold text in the source; `→` and `=` as usual; `s` means seconds; `/s` means per second.

</details>

**Token bucket: capacity=100, refill_rate=10/s**

**Initial state:** bucket = 100 tokens (full).

**Requests at 30/s for 5 seconds = 150 requests:**
- T=0: 100 tokens available. 30 requests arrive. 30 consumed. Bucket: 70 tokens.
- Refill during first second: 10 tokens. Net: 70 tokens available.
- T=1: 30 requests. 30 consumed. Bucket: 40 + 10 refill = 50 tokens.
- T=2: 30 requests. 30 consumed. Bucket: 50 + 10 - 30 = 30 tokens.
- T=3: 30 requests. 30 consumed. Bucket: 30 + 10 - 30 = 10 tokens.
- T=4: 30 requests. Only 10 + 10 = 20 tokens available. **20 accepted, 10 rejected**.

**Total over 5 seconds:**
- Allowed: 30 + 30 + 30 + 30 + 20 = **140 requests**
- Rejected: **10 requests** (at T=4)

**Wait time after T=4:** bucket is at 0. Need 1 token to proceed. Refill rate = 10/s. Wait = **0.1 seconds (100ms)**.

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sliding window counter** — Estimates the number of requests in the last 60 seconds by weighting the previous window's count by how much of it still overlaps. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Elapsed time in current window** — T=75 s lies in the window running from 60 s to 120 s, so we are 75 − 60 = 15 seconds into it.

**Overlap weight** — The fraction of the previous window that still falls within the last 60 seconds: 1 − 15/60 = 1 − 0.25 = 0.75.

**Estimated count** — 80 × 0.75 + 40 = 60 + 40 = 100.

**Limit reached** — The estimate equals the limit (100), so no more requests are allowed right now.

**One second later** — At T=76, elapsed = 16, weight = 1 − 16/60 = 0.7333 (about 0.733), estimate = 80 × 0.733 + 40 = 58.67 + 40 = 98.67. The limit is 100, so there is 100 − 98.67 = 1.33 of headroom, and 1 request fits. *(Note: "→ 1 request allowed" means "so" one request is allowed.)*

**Notation** — `80 × 0.75` is 80 multiplied by 0.75 (equivalent to taking 75 percent of 80); `→` means "so" or "which leads to"; `**...**` in the source is just bold text.

</details>

**Sliding window counter:**
- Elapsed in current window: T=75s in window 60-120 → elapsed = 75-60 = 15s
- Time overlap weight of previous window: `(1 - 15/60) = 0.75`
- Estimated count: `80 × 0.75 + 40 = 60 + 40 = 100`
- Limit: 100. Estimated = 100. **No additional requests allowed** (at exact limit).
- After 1 more second (T=76): `80 × (1 - 16/60) + 40 = 80 × 0.733 + 40 = 58.67 + 40 = 98.67 → 1 request allowed`.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Questions an employer asks to judge how well you understand a topic. They are grouped here by seniority level (Beginner, Senior, Staff, Principal), each level expecting deeper understanding.

**Rate limiting and why it is needed** — Refusing requests above an allowed pace per client, so no single caller can overwhelm a shared service. *(explained fully in "Importance" above)*

**429 vs 503** — *429 Too Many Requests*: "you are sending too many; slow down". *503 Service Unavailable*: "the server is overloaded right now; try again later". *(explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**Backpressure and a real-world analogy** — A slow receiver telling a fast sender to slow down. Analogy: a conveyor belt where the packer presses "pause" so the baker stops adding loaves; or a traffic jam where the queue grows backward. *(explained fully in "Importance" and "Mental Model" above)*

</details>

- What is rate limiting? Why is it needed?
- What is the difference between a 429 and a 503 response?
- What is backpressure? Give a real-world analogy.

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior level** — Questions for engineers with several years of experience, who should know how the algorithms work and where they fail.

**Token bucket vs fixed window counter** — The token bucket refills gradually and allows bursts up to its capacity; the fixed window counter resets all at once at a boundary and so allows a double-rate burst across that boundary. *(both explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Boundary burst problem and its solution** — 100 requests at the very end of one window plus 100 at the start of the next make 200 in two seconds. Solve with token bucket or sliding window counter. *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Distributed rate limiter across 10 pods** — Many copies of a service share one limit, which needs shared state: a central Redis with an atomic Lua script (accurate), a local approximate limiter that syncs periodically (fast but fuzzy), or the gateway (simple but coarse). Dividing by the number of pods breaks when pods scale. *(Pods, Redis and options explained fully in "3. Rate Limiting Taxonomy — Where to Apply" and "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**Load shedding vs queueing** — When overloaded, queueing makes everyone wait longer and may eventually fail everything; shedding rejects some quickly so the rest succeed. Shed when the wait would exceed what clients tolerate. *(explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

</details>

- Explain the token bucket algorithm. How does it differ from a fixed window counter?
- What is the boundary burst problem? How do you solve it?
- How would you implement a distributed rate limiter across 10 pods of a service?
- What is load shedding? When should you shed load instead of queueing it?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff level** — A level above Senior: engineers who design systems spanning several teams.

**Payment API, 1M clients, 3 tiers, 99.99% availability** — *API* is a way for programs to call a service; *payment* means it moves money; *1M* is one million. **Availability** is the share of time a service works. *"99.99 percent"* ("four nines") allows only about 52 minutes of downtime per year (0.01 percent of 525,600 minutes ≈ 53). The requirement is for the rate limiter *itself*, so it must not become a single point of failure: fail open, local fallback, replicated Redis. *(tiers and fail open explained fully in "3. Rate Limiting Taxonomy — Where to Apply" and "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**503 retry storm diagnosis** — Clients that get 503 retry immediately, increasing load and causing more 503s. *Diagnosis* means working out the cause from symptoms (for example a request rate climbing well above the real user rate while the error rate climbs). The fix: `Retry-After`, exponential backoff with jitter, retry limits, circuit breakers. *(explained fully in "The 503 Retry Storm — When Load Shedding Creates More Load" above)*

**Adaptive concurrency limiting vs static limits** — Static: a hand-picked fixed number. Adaptive: the limit moves automatically. The metric it tracks is latency (RTT) relative to the best-case latency, the gradient. *(explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

</details>

- Design a rate limiting system for a payment API with 1M clients, 3 tiers, and a 99.99% availability requirement for the rate limiter itself.
- A service is experiencing a 503 retry storm: clients receive 503 and immediately retry, causing more 503s. Walk through the diagnosis and the fix.
- Explain adaptive concurrency limiting. How does it differ from static concurrency limits? What metric does it track?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal level** — The most senior level: responsible for whole-company technical direction and the trade-offs between competing goals.

**Overload management strategy** — The combined plan for surviving too much work: rate limiting (per client), throttling (per service), load shedding (drop the least important) and backpressure (slow the sender). Each layer has its own *failure modes* (ways it can break), is watched by *monitoring* (measuring and alerting), and comes with *client-side guidance* (instructions to callers about retrying politely). *(all explained fully in "Importance", "5. Throttling — Service-Level Admission Control", "8. Load Shedding — Accepting Less to Serve More" and "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Global API platform** — An API used by customers around the world, served from data centres in several regions. *(API explained fully in "Why This Matters" above)*

**10M clients and a Redis outage** — When the limiter's backing store fails the options are: *fail open* (serve everything, risking overload), *fail closed* (reject everything, causing an outage), or a *local fallback limiter* (approximate limits inside each pod). Each sacrifices something (protection, availability or accuracy) and the answer depends on how much overload the backend can safely absorb. *(explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" and "Scenario 1: Redis Rate Limiter Failure Causing Service Overload" above)*

**"Scaling alone is enough" counter-argument** — *Scaling* means adding capacity. Adding servers is not instant (autoscaling takes minutes), costs money, and does not fix problems such as a single abusive client, the dependency (database) that cannot scale, retry storms, or finite connection pools. So limits are still needed. *(autoscaling explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

</details>

- Design the complete overload management strategy for a global API platform: rate limiting, throttling, load shedding, and backpressure. Include: failure modes for each layer, monitoring strategy, and client-side guidance.
- Your API platform serves 10M clients. During a Redis outage (rate limiter backend), what happens? What are your options, and what does each option sacrifice? Which would you implement and why?
- A Principal Engineer argues that rate limiting is unnecessary because the system should scale to handle any load. Write the counter-argument, including specific failure modes that scaling alone cannot prevent.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it. This block gathers the chapter's vocabulary one last time.

**Controlled degradation** — Getting a little worse on purpose, in a planned way, to avoid getting much worse unplanned. *(Degradation explained fully in "Importance" above)*

**Algorithms recap** — *Fixed Window* (simple counter that resets; has the boundary burst problem), *Sliding Window Counter* (two blended counters; accurate, O(1) memory), *Token Bucket* (refilled bucket; burst-friendly, smooth long-term rate), *Leaky Bucket* (strictly smooth output). *Token Bucket is the default for API limiting; Leaky Bucket for outgoing calls to external APIs.* *(explained fully in "Rate Limiting Algorithms — Comparison" above)*

**O(1) memory** — The same small memory per client whatever the traffic. *(explained fully in "2. Sliding Window Counter — High-Cardinality Rate Limiting" above)*

**Layers recap** — CDN/Edge (per IP, cheapest) → API Gateway (per key or user) → Service Mesh (service-to-service) → Application (business context, tiers). Choosing a layer is a trade-off between latency cost and granularity. *(explained fully in "3. Rate Limiting Taxonomy — Where to Apply" above)*

**Distributed rate limiting recap** — *Central Redis* (accurate, but depends on Redis), *local approximate* (efficient, about ±10 percent), *gateway-only* (simple, coarse); fail open if Redis is unavailable. *(explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**Backpressure recap** — The consumer controls its own pace. *TCP* gives primitive backpressure through the receive window (`rwnd`). Application-level tools: reactive streams demand (`request(n)`), Kafka's pull model, and *bounded queues* (waiting lines with a maximum size, so they cannot grow forever). *(explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Load shedding recap** — Drop P3 (analytics) before P1 (payments); a *LIFO queue* (newest first) under overload because the newest requests most likely have a live client waiting; always return `Retry-After`. *(explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**Thundering herd recap** — Avoid synchronized spikes with jitter on `Retry-After`, a token bucket instead of a fixed window, and distributed window start times. *(explained fully in "The Thundering Herd Problem at Rate Limit Reset" above)*

**Adaptive concurrency (Gradient2) recap** — A self-tuning limit based on the *RTT gradient*, the ratio of best-case to current response time; no static setting, adapts to the health of dependencies. *(explained fully in "6. Adaptive Concurrency Limit (Netflix/AWS Pattern)" above)*

**Notation** — `→` means "leads to / then"; `vs` means "versus (compared with)"; `±10%` means plus or minus ten percent; `P1`/`P3` are priority levels.

</details>

Rate limiting, throttling, and backpressure are the engineering discipline of controlled degradation:

- **Algorithms:** Fixed Window (simple, boundary burst problem) → Sliding Window Counter (accurate, O(1) memory) → Token Bucket (burst-friendly, smoothed rate) → Leaky Bucket (strictly smooth output). Token Bucket is the default for API rate limiting; Leaky Bucket for outbound calls to external APIs.
- **Layers:** CDN/Edge (IP-level, cheapest) → API Gateway (API key/user-level) → Service Mesh (service-to-service) → Application (business context, tiered). Layer choice = tradeoff between latency cost and granularity.
- **Distributed rate limiting:** Central Redis (accurate, Redis dependency) vs Local approximate (efficient, ±10% accuracy) vs Gateway-only (simple, coarse). Fail-open on Redis unavailability.
- **Backpressure:** Consumer controls its own rate. TCP provides primitive backpressure (rwnd). Application-level: reactive streams demand, Kafka pull model, bounded queues.
- **Load shedding:** Drop P3 (analytics) before P1 (payments). LIFO queue under overload (newest requests most likely to have live clients). Always return `Retry-After`.
- **Thundering herd:** Jitter on `Retry-After`, token bucket instead of fixed window, distributed window start times.
- **Adaptive concurrency (Gradient2):** Self-tuning limit based on RTT gradient — no static configuration, adapts to dependency health.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — A list of things you should now be able to explain in your own words. The ✅ marks are ticks. If any item is unclear, re-read the matching section.

**Why token bucket beats fixed window** — The token bucket has no boundary burst and handles legitimate bursts, because tokens come back gradually instead of all at a reset moment. *(Token Bucket, Fixed Window and boundary burst explained fully in "Rate Limiting Algorithms — Comparison" above)*

**Lua script approach for atomic Redis limiting** — A Lua script runs inside Redis as one uninterruptible step, so reading the token count, deciding and updating happen together; no *race condition* (two requests both reading the same old value). *(Lua, Redis, atomic and race condition explained fully in "1. Token Bucket Rate Limiter — Redis Implementation" above)*

**Why dividing by pod count is wrong** — The number of pods changes with autoscaling and restarts, so "global ÷ pods" silently changes the real global limit. *(explained fully in "4. Distributed Rate Limiting — The Synchronization Challenge" above)*

**How Kafka consumers get natural backpressure** — They *pull* messages at their own pace, and `max.poll.records` caps each pull, so a slow consumer simply leaves messages waiting rather than being flooded. *(Kafka, pull model and `max.poll.records` explained fully in "7. Backpressure — Propagating Capacity Constraints Upstream" above)*

**Load shedding vs queueing (collapse avoidance)** — Refusing some work keeps the rest fast; queueing everything can make *all* requests fail (overload collapse). *(explained fully in "8. Load Shedding — Accepting Less to Serve More" above)*

**503 retry storm and its prevention** — Immediate retries after 503 multiply the load; `Retry-After` plus exponential backoff (with jitter) prevents it. *(explained fully in "The 503 Retry Storm — When Load Shedding Creates More Load" above)*

</details>

- ✅ Why token bucket is superior to fixed window for API rate limiting (no boundary burst, burst-friendly)
- ✅ The Lua script approach for atomic Redis rate limiting (no race condition)
- ✅ Why distributed rate limiting divides by pod count is wrong (pod count is dynamic)
- ✅ How Kafka consumers implement natural backpressure (pull-based, max.poll.records)
- ✅ Why load shedding produces better outcomes than queueing under overload (collapse avoidance)
- ✅ The 503 retry storm mechanism and its prevention (Retry-After + exponential backoff)

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 20 — Distributed Transactions and Idempotency** — The next lesson. A *distributed transaction* is a single logical job (like "pay and ship an order") that spans several services or databases and must succeed or fail as a whole. **Idempotency** means an operation can be repeated safely with the same final result as doing it once. *(Idempotent explained fully in "9. Request Hedging — Latency vs Load Trade-off" above)*

**Building blocks** — Small reusable techniques you combine to build bigger designs. Here: Sagas (Chapter 18) and rate limiting (Chapter 19).

**Saga** — A way to do a multi-step job across several services without one big all-or-nothing transaction: each step has an undo step (a *compensation*) that runs if a later step fails. It provides *cross-service consistency* (the services' data ends up agreeing with each other). *(Service explained fully in "Importance" above)*

**Correctness guarantees** — Promises about what the system will and will not do wrongly. **Financial-grade** means strict enough for handling money, where a mistake such as charging twice is unacceptable.

**Exactly-once vs at-least-once** — Delivery promises for messages or operations. *At-least-once*: it will be done one or more times (never lost, but duplicates possible, so you must handle them). *Exactly-once*: done precisely once, which is hard to achieve in reality and usually built from at-least-once delivery plus idempotency.

**Idempotency keys** — A unique label (often a random ID) the caller attaches to a request. The server remembers keys it has seen, so a duplicate attempt with the same key is recognised and not executed again. "At the database level" means the check is enforced by the database itself (for instance through a unique constraint), which is safe even when several servers race.

**Dual-write problem** — Writing the same fact to two places (for example a database and a message queue) cannot be done atomically; one may succeed and the other fail, leaving them inconsistent. Chapter 20 covers solutions. *(Message queue explained fully in "Prerequisites" above)*

**Payment systems and an unreliable network** — A network can lose or delay messages, so a caller may not know whether a charge went through and will retry. The techniques above ensure the charge still happens exactly once.

</details>

**Chapter 20 — Distributed Transactions and Idempotency.** You have learned the individual building blocks — Sagas for cross-service consistency (Chapter 18) and rate limiting to protect services (Chapter 19). Chapter 20 goes deeper into the correctness guarantees required for financial-grade distributed operations: exactly-once semantics vs at-least-once, idempotency keys at the database level, the dual-write problem and its solutions, and how payment systems guarantee that a charge happens exactly once even when the network is unreliable.
