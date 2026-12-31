# Chapter 10 — Observability: Metrics, Logs, and Tracing

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a *curriculum* is a planned sequence of lessons). This is Chapter 10, the last chapter of Level 1. It leans on earlier chapters, but the boxes like this one explain every term again so you can read it on its own.

**Difficulty label** — A rating at the top of each chapter telling you how demanding the material is.

**Intermediate** — Needs some basic background; the ideas are not trivial but a patient beginner can follow them.

**Advanced** — The ideas go into fine detail that even many working programmers do not know well. It is normal to read the tricky parts twice.

**→ (arrow)** — Here it means "moving from… to…". "Intermediate → Advanced" means the chapter starts at an intermediate level and ends at an advanced one.
</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer** — A machine that stores information and follows very precise instructions to change it. Phones, laptops and the big machines that run websites are all computers.
- *Analogy:* a tireless clerk who does exactly what a written instruction sheet says, extremely fast.

**Program / software** — A set of instructions that tells a computer how to do a job (a web browser, a banking app). When a program is started and working, we say it is *running*. *Hardware* is the physical parts; *software* is the instructions.

**Network** — Computers connected by cables or Wi-Fi so they can send each other messages. The Internet is a giant network of networks.
- *Analogy:* a postal system between houses: letters take time to arrive and sometimes get lost.

**Server** — A computer (or a program on it) whose job is to wait for requests from others and answer them. A website lives on servers.

**Request / response** — A *request* is a message asking for something ("show me my orders"). The *response* is the reply that comes back ("here they are").

**Service** — A running program that other programs (or people's apps) ask to do one specific job, e.g. a "payment service" that charges credit cards. Engineers build big products out of many such services.
- *Example:* when you buy something online, one service checks your login, another charges your card, another sends the confirmation email.

**System** — A group of programs and computers working together toward one goal. "The system" usually means the whole product including all its parts.

**Distributed system** — A system made of many computers that cooperate over a network and appear to the user as one service. Netflix, Google Search and your bank's app are distributed systems.
- *Why it matters:* when a request passes through ten computers, any of them might be the one that is slow or broken — and that is hard to see.

**Production** — The "live" version of a system that real users are using right now, as opposed to a practice copy used for testing. Mistakes in production affect real people and real money.

**Failure / incident** — A *failure* is when something does not work as intended. An *incident* is a failure serious enough that people must drop everything and fix it (for example "the website is down").

**Root cause** — The original, underlying reason something broke, as opposed to the visible symptoms.
- *Example:* symptom: "the page is slow". Root cause: "one lookup in the database (the program that stores the data) reads two million records one by one because no shortcut (an index) was set up."

**Monitoring** — Watching a system with pre-chosen checks to be told *whether* it is working (e.g. "alert me if more than 1% of requests fail"). It answers "is it OK?".

**Observability** — The ability to understand *why* a system behaves the way it does, just by looking at the data it produces (measurements, event records, request journeys) without having to open it up. It answers "why is it broken?". This chapter is about it.
- *Analogy:* monitoring is a car's "check engine" light. Observability is the full diagnostic printout that tells you which part failed and when.

**Data vs guesswork** — *Data* means recorded facts and numbers. Guesswork means deciding by hunch. The point is: have facts ready when something breaks.

**Resolution** — Fixing an incident so that normal service returns. "A 5-minute resolution" = fixed within 5 minutes.

**War room** — Slang for the stressful meeting (physical or video call) where many engineers gather to fix a serious incident together.

**Discipline** — A skilled practice with rules and habits, not a one-time task.

**"Must Know"** — This curriculum's highest importance rating: do not skip the chapter.

**Reducing to "how quickly can you understand…"** — The chapter claims that all incident fixing boils down to three questions: what changed (e.g. a new version was released), what is failing, and why. Observability data answers them quickly.
</details>

**Must Know** — You cannot fix what you cannot see. Observability is the discipline of making distributed systems understandable from the outside. Monitoring asks "is the system working?" Observability asks "why is the system broken?" — and answers it with data, not guesswork. Every production incident resolution reduces to: how quickly can you understand what changed, what is failing, and why. The difference between a 5-minute resolution and a 2-hour war room is observability quality.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already know before starting. Here it lists earlier chapters this one builds on.

**Failure mode** — A particular way in which a system can go wrong (for example "the network drops messages" or "a disk fills up").

**Cascading failure** — One component breaks, which overloads the next, which breaks the one after it, like dominoes falling.
- *Example:* a slow database makes every service waiting on it pile up requests, which exhausts their memory, so they crash too.

**Partial failure** — Only some parts of a distributed system are broken while others keep working. It is hard to detect because some things still look fine.

**Load balancer** — A traffic director that spreads incoming requests across several identical servers so none gets overwhelmed.
- *Analogy:* a supermarket host sending each shopper to the shortest checkout line.

**Proxy** — A middleman program that sits between a client and a server and passes messages along (while possibly checking, caching or recording them).

**Infrastructure networking** — The plumbing that moves messages between computers: addresses, load balancers, proxies, firewalls. These pieces see every request, so they "generate the most signal" — i.e. they are rich sources of data about what is happening.

**Signal** — In this chapter, any piece of data a system emits that tells you about its health or behaviour (a number, a log line, a trace).

**Message queue** — A waiting line for messages between programs. A sender drops a message in; a receiver picks it up later. It lets programs work at different speeds.
- *Analogy:* a mailbox: you post a letter any time; the recipient collects it when ready.

**Consumer / consumer lag** — A *consumer* is a program that reads messages from a queue. *Lag* is how many messages are waiting that it has not yet processed. A rising lag means the consumer is falling behind.

**Metric** — A number that measures something about a system over time (requests per second, memory used). Explained in more depth in "1. Metrics — The Aggregate View" below.
</details>

Chapter 9 — Distributed Systems Failure Modes (cascading failures, partial failures)
Chapter 5 — Infrastructure Networking (load balancers, proxies — generate the most signal)
Chapter 6 — Message Queues (consumer lag is an observability metric)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A specific skill or piece of understanding you should have by the end of the chapter.

**Three pillars of observability** — The three kinds of data that together make a system understandable: *metrics* (numbers over time), *logs* (a written diary of events) and *traces* (the path of one request through many services).

**Metric** — A number measured repeatedly, e.g. "42 errors this minute". Cheap to store, good for spotting that something is wrong.

**Log** — A time-stamped written record of something that happened ("14:32:01 payment failed for order 456"). Like a diary kept by a program.

**Trace** — The recorded journey of a single request through all the services it touched, with how long each step took.

**Service** — A running program that does one job for other programs. *(explained fully in "Importance" above)*

**Instrument / instrumentation** — Adding code (or a tool) to a program so it reports measurements, logs and traces about itself.
- *Analogy:* installing a speedometer and fuel gauge in a car.

**RED method** — A checklist for watching any service: **R**ate (how many requests per second), **E**rrors (how many fail), **D**uration (how long they take).

**USE method** — A checklist for watching any *resource* (CPU, memory, disk, connection pool): **U**tilization (how busy), **S**aturation (how much work is waiting), **E**rrors (how many faults).

**Prometheus** — A very popular free tool that collects and stores metrics from many services and lets you query them. Named after the Greek Titan.

**Counter / gauge / histogram / summary** — The four kinds of metric Prometheus knows. A counter only goes up (total requests). A gauge goes up and down (current memory). A histogram counts how many measurements fell in each size range. A summary is a similar tool that computes percentiles inside the program itself.

**Histogram bucketing** — A histogram groups measurements into ranges called *buckets* (0–5 ms, 5–10 ms …). How you choose those ranges decides how accurate your answers are.

**Structured logging** — Writing logs as neat labelled fields (`"level": "ERROR"`) instead of free-form sentences, so computers can search them.

**Schema** — The agreed list of fields and their meaning for some data, like the column headings of a spreadsheet.

**Span** — One step inside a trace, such as "call the database", with a start time and an end time.

**Context propagation** — Passing a small package of identifiers (the trace's ID) from one service to the next along with each request so the steps can be linked into one trace.

**Service boundary** — The line where one service ends and another begins, i.e. where a request leaves one program and goes over the network to another.

**Trace sampling** — Keeping only a fraction of all traces (say 1%) because storing everything would be too expensive.

**Four Golden Signals** — Google's four most important health measurements: latency (how long), traffic (how much demand), errors (how many fail) and saturation (how full).

**Alert** — An automatic notification (page, text message, chat post) sent to people when a measurement crosses a danger line.

**SLI / SLO / SLA** — *Service Level Indicator* (a measured number such as success rate), *Objective* (the target you aim for, like 99.9%), *Agreement* (a formal contract with customers that has penalties). Explained fully in "6. SLIs, SLOs, and SLAs" below.

**Burn rate** — How fast you are using up the amount of failure you are allowed per month. Explained in "6. SLIs, SLOs, and SLAs".

**Threshold alert** — An alert that fires whenever a number crosses a fixed line (for example "error rate above 1%").

**Superior to** — Better than.

**Microservice** — A small service responsible for one narrow piece of a product (just payments, or just notifications). A large product might have hundreds.

**First principles** — Reasoning from the basic facts rather than copying what others do: "what do I actually need to know, and why?"
</details>

By the end of this chapter you will be able to:

1. Explain the "three pillars of observability" — metrics, logs, and traces — and what each uniquely provides.
2. Describe the RED method (Rate, Errors, Duration) and USE method (Utilization, Saturation, Errors) and apply them to service instrumentation.
3. Explain how Prometheus collects metrics, the difference between counters, gauges, histograms, and summaries, and why histogram bucketing matters.
4. Design a structured logging schema and explain why structured logs are essential for distributed system debugging.
5. Explain distributed tracing: how spans and traces work, how context propagation happens across service boundaries, and what trace sampling strategies exist.
6. Define the Four Golden Signals (latency, traffic, errors, saturation) and explain how to set SLO-based alerts.
7. Explain the difference between SLI, SLO, and SLA — and why alerting on SLO burn rate is superior to alerting on a threshold.
8. Design an observability strategy for a new microservice from first principles.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production incident** — A serious failure in the live system. *(explained fully in "Importance" above)*

**Error / error rate** — An *error* is a request that did not succeed. The *error rate* is the share of requests that fail, e.g. 3 failures out of 100 requests = 3%.

**Alert fired** — The automatic warning system noticed a problem and sent a notification.

**Dashboard** — A screen of charts and numbers that shows a system's health at a glance, like a car's instrument panel. "All green" means every indicator looks healthy.

**Millisecond (ms)** — One thousandth of a second. 12 ms is very fast; 4,200 ms (4.2 s) feels like a hang to a user.

**Span** — One step of a request's journey with start and end times. *(explained fully in "Learning Objectives" above)*

**Payment service** — A service that handles taking money, mentioned here as a typical example. Names like `payment-service` are just labels chosen by the engineers.

**Database (DB)** — A program that stores information in an organised way so it can be saved and searched quickly (customers, orders, payments).
- *Example:* an online shop's list of every order is kept in a database.

**Connection pool** — A small set of ready-made connections to the database that programs borrow and return, because opening a new connection each time is slow. If all connections are in use, new requests must wait.
- *Analogy:* a taxi rank with 10 cabs: if all 10 are out, the next customer waits.

**Timeout** — Giving up when something takes too long. "Connection pool timeout" means a request waited too long for a free database connection and gave up.

**`db.pool.pending = 45`, `db.pool.active = 10/10`** — Two measurements written as `name = value`: 45 requests are waiting for a database connection, and 10 of 10 connections are busy. The backtick marks (`like this`) just show that text is code or a name.

**Slow queries / `slow_queries_total`** — A *query* is a question asked of the database. A *slow query* takes unusually long. The name ending in `_total` suggests it is a running total counted since start.

**Spike** — A sudden sharp rise on a chart.

**Normal (baseline)** — The usual value when everything is healthy, used for comparison ("normal: 12 ms").

**Timestamp like 14:32** — A time of day on a 24-hour clock: 14:32 is 2:32 pm.

**Discipline / engineering discipline** — A habit practised deliberately; here it means you have to plan observability while building the system, not bolt it on later. *(discipline explained in "Importance" above)*
</details>

Without observability, a production incident looks like this: "Users are reporting errors. Nobody knows why. Everyone looks at their own service — all green. The incident takes 3 hours to resolve because nobody can see across service boundaries."

With observability, the same incident looks like: "Error rate alert fired at 14:32. Trace shows: 98% of failing requests have a span to `payment-service` taking 4,200ms (normal: 12ms). Payment service logs show: `connection pool timeout`. Payment service metrics show: `db.pool.pending = 45, db.pool.active = 10/10`. DB metrics show: `slow_queries_total` spiked at 14:31. Root cause identified: 14:33. Fixed: 14:35."

Observability is an engineering discipline, not a product. You must design it into your systems deliberately.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head of how something works, good enough to predict how it behaves. This section gives you a one-paragraph picture of how the three kinds of data fit together.

**Metrics / logs / traces** — Numbers over time, detailed event diaries, and the journey of a request. *(explained fully in "Learning Objectives" above)*

**Aggregate view** — A summary that combines many individual items into totals or averages. "42 errors out of 10,000 requests" is aggregate; the details of each request are lost.

**Alerting** — Automatically notifying people when a number looks dangerous. *(alert explained in "Learning Objectives" above)*

**Debugging** — Finding and fixing the cause of a problem (a "bug") in a program.

**Request** — One message asking a service to do something. *(explained fully in "Importance" above)*

**Causality** — Which event caused which. A trace shows that step A happened, which led to step B, which was slow.

**Weakness vs strength** — Each of the three data types is poor at something (metrics lack detail, logs lack the big picture, traces cost more to keep) that another covers well, which is why you need all three.
</details>

> **Metrics tell you something is wrong. Logs tell you what happened. Traces tell you where. You need all three, because each answers a different question. Metrics give you the aggregate view across thousands of requests — ideal for alerting. Logs give you the detail of specific requests — ideal for debugging. Traces connect the dots across services — ideal for understanding causality. The weakness of each is the strength of another.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy (comparison)** — A familiar situation used to explain an unfamiliar idea. Here the unfamiliar idea is a computer system and the familiar one is a hospital with many operating rooms.

**Dashboard** — A screen showing key numbers at a glance. *(explained fully in "Why This Matters" above)* In the hospital it is the central board; in a system it is a web page of live charts.

**Success rate / average duration / utilization** — *Success rate* = what share of tries worked. *Average duration* = the typical time something takes (add all times, divide by how many). *Utilization* = the share of time or capacity in use (staff busy 80% of the time = 80% utilization).

**Log (medical record analogy)** — A step-by-step diary for one patient (or one request) with exact times. *(explained fully in "Learning Objectives" above)*

**Trace (patient journey analogy)** — The patient visits triage, X-ray, pre-op, surgery, recovery and pharmacy. A trace is the same for a request: each stop is a step and the trace records how long each took.

**Handoff** — The moment work passes from one team (or service) to the next. In systems, each handoff crosses the network and can add delay or errors.

**Department / team** — Here stands for one service or component in a system.

**Complication** — A problem that arises mid-way; in the log example it is like an "ERROR" entry.
</details>

Imagine you manage a hospital with 50 operating rooms, each with its own team.

**Metrics (the dashboard):** A central board shows: surgical success rate, average operation duration, rooms in use, staff utilization. When something is wrong, the board changes — a number goes red. You know something is wrong, and roughly what kind of thing (too many long surgeries), but not which patient or why.

**Logs (the medical record):** Each room keeps a detailed record of every event: "14:30 — Patient entered. 14:31 — Anesthesia administered. 14:45 — Complication: bleeding." When a specific patient has a bad outcome, you read their record to understand the exact sequence of events.

**Traces (the patient journey):** The patient passed through triage, X-ray, pre-op, surgery, recovery, pharmacy. Each handoff is documented. The trace shows which steps took how long, who was responsible, and where the delay happened — even though the patient touched 7 different departments.

Without any one of these, your ability to understand and improve the system is severely limited.

---

## Visual Explanation

### The Three Pillars and Their Relationships

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagram (ASCII art)** — The picture is drawn with ordinary keyboard characters (`│ ├ └ ─ ▶`). The three columns show example data for each pillar.

**Aggregated vs individual events vs request paths** — Metrics are *aggregated* (summed up). Logs record *individual events* (one line per happening). Traces record *request paths* (the route one request took).

**`http_requests_total{status="500"} 42`** — A metric reading. *HTTP* (HyperText Transfer Protocol) is the set of rules web programs use to talk. A *status code* is a three-digit number in the response: 200 means OK, 500 means "the server broke". `http_requests_total` is the metric's name (a running total of requests). Inside the curly braces `{}` are *labels*, tags that narrow it down: only requests with status 500. The 42 is the value: 42 such failures so far.

**p99 (99th percentile) latency / `http_duration_p99`** — *Latency* is how long a request takes. The *99th percentile* is the value that 99 out of 100 requests are faster than; it shows how bad the slow tail is.
- *Example:* if 100 requests were timed and the slowest one took 4.2 s, p99 is roughly just under that. "4200ms" = 4,200 milliseconds = 4.2 seconds.

**`← ALERT!`** — An annotation pointing out that this value would trigger an alert.

**`db_pool_active = 10`, `db_pool_max = 10`, `db_pool_pending = 45`** — Metrics describing the database connection pool: 10 connections in use of a maximum 10, and 45 requests waiting. *(connection pool explained fully in "Why This Matters" above)*

**Log line fields** — `2024-01-15T14:32:01` is a timestamp in a standard format (year-month-day, `T`, then hours:minutes:seconds). `INFO` / `ERROR` are *log levels* (importance labels: INFO = normal event, ERROR = something failed). `traceID=abc123` is the identifier of the trace, a key to link this log line to a trace. `userID`, `orderID`, `amount`, `status` are details of the event written as `key=value`.

**Trace tree** — `TraceID: abc123` is a unique ID for one request's journey. The lines with `├─` and `└─` show steps in order, nested like a family tree. `[API GW]` = API Gateway, the front door that receives requests. `[auth-svc]` = authentication service (checks who you are). `[payment-svc]` = payment service. `[db-query]` = a call to the database inside it. `[notify-svc]` = service that sends notifications. The numbers ("4190ms") are how long each step took. The `← !` marks the slow one.

**WHAT / WHAT HAPPENED / WHERE** — The three questions answered: metrics say *what* is wrong, logs say *what happened*, traces say *where*.

**Relationship (drill-down workflow)** — The note at the bottom describes the usual debugging path: alert on a metric, find slow traces in that time window, look at logs of the guilty service for that trace.
</details>

```
     METRICS                    LOGS                      TRACES
  (Aggregated)             (Individual Events)         (Request Paths)
  ────────────             ────────────────────        ───────────────
  
  http_requests_total      2024-01-15T14:32:01         TraceID: abc123
  {status="500"} 42        INFO payment processed       │
                           traceID=abc123               ├─ [API GW] 2ms
  http_duration_p99        userID=u789                  │
  {service="payment"}      amount=99.99                 ├─ [auth-svc] 5ms
  = 4200ms   ← ALERT!      status=success               │
                                                        ├─ [payment-svc] 4190ms ← !
  db_pool_active = 10      2024-01-15T14:32:01          │   └─ [db-query] 4180ms
  db_pool_max = 10         ERROR db timeout              │
  db_pool_pending = 45     traceID=abc123               └─ [notify-svc] 3ms
  ← tells you WHAT         orderID=o456
                           ← tells you WHAT HAPPENED    ← tells you WHERE

  RELATIONSHIP:
  Metric alert fires → look at traces for that time window → find slow span
  → look at logs for that service during that trace → find the specific error
```

### The Signal Flow in a Production System

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Signal flow** — The route that measurements, logs and traces travel from the programs that create them to the places where humans read them.

**`▼ / ▶` arrows and `│ ├─ └─`** — Drawing characters showing direction of flow.

**Emit** — To send out or produce. A service "emits" metrics when it makes them available.

**Scrape** — When a monitoring tool *fetches* (pulls) the current metric values from a service by asking for them at regular intervals. *Push* is the opposite: the service sends its numbers out on its own.

**Prometheus** — A free, widely used tool that collects and stores metrics. *(explained fully in "Learning Objectives" above)*

**StatsD** — An older, simple way for programs to push counters and timings to a collector, using tiny network messages.

**stdout (standard output)** — The default place a program prints text to. In containers, programs print logs to stdout and the platform picks them up.

**Fluentd** — A free program that *collects* log lines, tidies them up and forwards them elsewhere.

**Elasticsearch** — A database specialised in searching huge amounts of text quickly. Often used to store logs.

**OpenTelemetry (OTel) SDK** — OpenTelemetry is an industry-standard toolkit for producing traces, metrics and logs. An *SDK* (Software Development Kit) is a ready-made code library you add to your program. Here it creates spans and ships them out.

**Jaeger / Zipkin / Tempo** — Three tools that receive, store and display traces.

**Loki** — A free log-storage tool by Grafana Labs that is cheaper than Elasticsearch because it indexes only labels.

**Kibana** — A web page for searching and charting data stored in Elasticsearch.

**Grafana** — A very popular web tool for drawing charts and dashboards from many data sources.

**Database slow-query log** — A log some databases keep listing queries that took longer than a chosen time.

**Platform** — A set of tools working together (here: the observability platform = storage + display for metrics, logs, traces).

**`error_rate = rate(errors[5m]) / rate(requests[5m])`** — The error rate: errors per second over the last 5 minutes divided by requests per second over the same 5 minutes. *Rate* means "how many per second"; `[5m]` means "look back over 5 minutes".

**SLO / error rate < 0.1% (99.9% success)** — *Service Level Objective*: the goal. Fewer than 0.1% of requests may fail, i.e. 99.9% must succeed. *(explained fully in "6. SLIs, SLOs, and SLAs" below)*

**Error budget** — The small amount of failure the objective allows. With a 30-day month and 99.9% target you may "spend" 0.1% of requests on failures. *(explained fully in "6. SLIs, SLOs, and SLAs" below)*

**Burn rate > 14.4** — How many times faster than "normal" you are using up the error budget. *Note:* the line says that 14.4× would exhaust a 30-day budget "in 2 hours". Strictly, at 14.4× burn a 30-day (720-hour) budget lasts about 50 hours; the well-known Google guideline is that 14.4× over one hour consumes 2% of the monthly budget. The alert level 14.4 is right; the "2 hours" figure is a loose paraphrase.
</details>

```
User Request
    │
    ▼
Service A ─── emits ──▶ Metrics (Prometheus scrape / StatsD push)
    │         └──────▶ Logs (stdout → Fluentd → Elasticsearch)
    │         └──────▶ Spans (OpenTelemetry SDK → Jaeger/Zipkin/Tempo)
    │
    ▼
Service B ─── same ──▶ Metrics / Logs / Spans
    │
    ▼
Database ──── same ──▶ Query metrics / Slow query logs / DB spans

Observability Platform:
  Metrics: Prometheus + Grafana
  Logs: Elasticsearch / Loki + Kibana / Grafana
  Traces: Jaeger / Zipkin / Tempo + Grafana

SLO Dashboard:
  SLI: error_rate = rate(errors[5m]) / rate(requests[5m])
  SLO: error_rate < 0.1% (99.9% success)
  Alert: burn_rate > 14.4 (exhausting 30-day error budget in 2 hours)
```

---

## Core Concepts

### 1. Metrics — The Aggregate View

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Metric** — A number that measures one property of a system, recorded again and again as time passes (requests handled, memory used, queue length). *(also introduced in "Learning Objectives" above)*
- *Analogy:* a thermometer reading taken every minute.

**Time series** — A list of (time, value) pairs for one metric, like a chart's line. Metrics are stored as time series.
- *Example:* "12:00 → 40 requests, 12:01 → 55, 12:02 → 61".

**Sampled over time** — Measured at regular moments (for example every 15 seconds) rather than continuously.

**Statistical summary** — A short description of many events using totals, averages or percentiles instead of keeping each event. That is why metrics are cheap: one number stands in for thousands of requests.

**Aggregate** — To combine many items into one result (sum, average, count). *(also in "Mental Model" above)*

**Prometheus** — A free tool that collects and stores metrics and can answer questions about them. *(explained fully in "Learning Objectives" above)*

**Counter** — A metric that only ever goes up (it can only be reset to 0 when the program restarts). It counts things that happen: total requests, total errors, total bytes sent, total retries.
- *Why:* one number plus a clock tells you speed. If the counter went from 1,000 to 1,600 in 60 s, you handled 10 per second.
- *Monotonically increasing* means "never goes down". (The text says integer; Prometheus actually stores counters as decimal numbers, but whole counts are the common case.)

**Restart** — Stopping and starting a program again. A program loses its in-memory numbers when it restarts, so a counter begins again at 0. Prometheus's `rate()` knows how to handle that.

**Retry** — Trying a failed operation again.

**`rate()` and `increase()`** — Functions in Prometheus's query language. `rate(x[5m])` = the average per-second growth of counter `x` over the last 5 minutes. `increase(x[5m])` = the total growth over those 5 minutes.

**Time window / `[5m]`** — A stretch of recent time to look at. `[5m]` means "the last 5 minutes" (`s` = seconds, `m` = minutes, `h` = hours, `d` = days).

**PromQL** — Prometheus's query language: a small formula language for asking questions such as "what is the request rate?". The code blocks labelled `promql` are written in it.

**`#` in code** — Starts a *comment*: a note for humans that the computer ignores.

**Labels / `{service="payment"}`** — Name-and-value tags attached to a metric so you can slice it. `http_requests_total{service="payment"}` means "the request counter only for the payment service". `=` means "equals".

**`status=~"5.."`** — `=~` means "matches this pattern". A *regular expression* (regex) is a mini pattern language; in it `.` means "any one character". So `5..` matches 500, 502, 503 and any other code starting with 5. HTTP status codes in the 500s mean the *server* failed; 400s (4xx) mean the *request* was bad (not found, not allowed).

**`/` and `* 100`** — Ordinary division and multiplication. Dividing errors by total requests gives a fraction (0.02); times 100 turns it into a percentage (2%).

**Gauge** — A metric that can go up and down: current number of connections, memory used, queue length, temperature, CPU usage.
- *Analogy:* a car's fuel gauge versus its odometer (the odometer is a counter, it only goes up).

**Memory (RAM)** — The computer's short-term working space where running programs keep their data. Fast but limited.

**CPU (Central Processing Unit)** — The computer's "brain" chip that carries out instructions. "CPU usage" is how busy it is, as a percentage.

**Connection pool utilization** — Connections in use divided by connections available. `db_pool_active / db_pool_max` = 10/10 = 1.0 (100% busy). *(connection pool explained fully in "Why This Matters" above)*

**Queue depth** — How many items are waiting in a queue. *(message queue explained in "Prerequisites" above)*

**Consumer lag / Kafka** — *Kafka* is a popular system that works as a very large, durable message queue. A *topic* is a named channel in it (`order.created`); a *consumer group* is a team of programs sharing the reading of that topic. `kafka_consumer_lag{group=..., topic=...}` = how many messages that group has not yet read. Growing lag = falling behind. *(consumer lag explained in "Prerequisites" above)*

**Histogram** — A metric that records *how a set of measurements is spread out*, by counting them into ranges called **buckets**. It remembers three things: the count in each bucket, the sum of all values, and the total count.
- *Use for:* durations and sizes, whenever you want percentiles.

**Observation** — One recorded measurement (one request took 83 ms).

**Percentile / quantile / p50, p95, p99** — The "pth percentile" is the value below which p% of measurements fall. p50 (median) = typical; p95 = 95 out of 100 are faster; p99 = 99 out of 100 are faster. A *quantile* is the same idea written as a fraction: 0.99 quantile = 99th percentile. Percentiles reveal the slow tail that averages hide.
- *Example:* out of 1,000 requests, 990 take 10 ms and 10 take 5,000 ms. The average is ~60 ms (looks fine) but p99 is 5,000 ms and exposes the pain.

**`histogram_quantile(0.99, ...)`** — A PromQL function that estimates the 99th percentile from the bucket counts.

**Bucket lines (`le="0.005"`) and cumulative counts** — `le` stands for "less than or equal". Each line says how many observations were *at most* that value (in seconds). They are *cumulative*: 2,423 were ≤ 5 ms; 2,845 were ≤ 10 ms (this includes the first 2,423), and so on. `+Inf` means "infinity" — everything, so it equals the grand total (3,025). Text after `#` is just a human comment; `≤` means "less than or equal to".

**Linear interpolation / uniform distribution** — Prometheus does not know where inside a bucket the values lie, so it assumes they are spread evenly and draws a straight line across the bucket to estimate. If a bucket is wide, the guess can be far off.

**Bucket design / `[0.1, 1.0, 10.0, +Inf]`** — Choosing the boundaries. Too-wide buckets make estimates wild; boundaries close to the number you care about (your target, like 200 ms) give accurate answers. *Note:* the rule "buckets at 2× your SLO" is a rough rule of thumb; the more important guideline is to have several buckets just below and above your target.

**SLO (here: p99 < 200ms)** — A target you promise: 99% of requests complete in under 200 ms. *(explained fully in "6. SLIs, SLOs, and SLAs" below)*

**Summary (metric type)** — A metric that computes percentiles *inside the program* before reporting. `φ` ("phi", a Greek letter) is the symbol for the chosen fraction (0.99 → 99th percentile).

**Instance** — One running copy of a service. A busy service often runs several instances behind a load balancer.

**Aggregating across instances** — Combining numbers from many copies into one fleet-wide figure. Percentiles from different copies cannot be merged correctly (you would be averaging the 99th percentiles, which is *not* the 99th percentile of everything). Histogram bucket counts *can* simply be added together, so histograms aggregate correctly.

**RED method** — **R**ate, **E**rrors, **D**uration: the three numbers to track for every service. *(introduced in "Learning Objectives" above)*

**Rate / RPS** — How many requests arrive per second. *RPS* = requests per second. This is *throughput*: how much work gets done in a given time.

**4xx and 5xx** — See `status=~"5.."` above: 4xx = client-side problems, 5xx = server-side problems.

**Duration / latency distribution** — How long requests take, shown as percentiles (p50, p95, p99).

**`payment_requests_total{method, path, status}`** — The counter with labels: `method` (HTTP verb such as GET/POST), `path` (the web address part like `/pay`), `status` (the result code). Both rate and errors can be derived from it.

**Derived alerts** — Alert rules calculated from base metrics. `< 10` means "less than 10"; `> 0.01` means "greater than 1%". `...` means "details omitted". A *traffic drop alert* fires when requests suddenly fall — often a sign that something upstream is broken.

**USE method** — **U**tilization, **S**aturation, **E**rrors, applied to *resources*. *(introduced in "Learning Objectives" above)*

**Resource** — A limited thing the service consumes: CPU, memory, disk space, network, connection pools, thread pools.

**Disk** — Long-term storage inside the computer; keeps data even when powered off.

**Utilization / saturation** — *Utilization* = how busy the resource is (percentage of time in use). *Saturation* = how much extra work is queued because the resource is full. A resource at 100% utilization with a long waiting line is saturated.
- *Analogy:* a checkout till: utilization = how often it's serving someone; saturation = the length of the queue.

**Run queue** — The list of tasks ready to run but waiting for a free CPU. Longer = busier computer.

**Thread / thread pool** — A *thread* is one sequence of work inside a program; a program can run many at once. A *thread pool* is a fixed group of threads that take jobs from a queue.

**I/O error** — Input/Output error: a failure when reading or writing to disk or network.

**OOM kill (Out Of Memory)** — When a program asks for more memory than exists, the operating system may forcibly end it. `OutOfMemoryError` is the equivalent error in Java.

**Dropped packets** — Network messages are chopped into small *packets*. A dropped packet was lost on the way (often because a buffer was full).

**JVM (Java Virtual Machine)** — The runtime environment that runs programs written in Java. Metrics named `jvm_...` describe it (memory used, threads, garbage collection).

**Garbage collection (GC)** — Automatic clean-up of memory no longer needed. If the JVM spends too much time doing it, programs slow down. `jvm_gc_collection_seconds_count{cause="OutOfMemoryError"}` counts collection events with that cause.

**Metric names like `process_cpu_seconds_total`, `jvm_memory_used_bytes/jvm_memory_max_bytes`** — Names are chosen so they read as "what, unit, kind": CPU seconds consumed (counter), bytes of memory used divided by the maximum (utilization).

**Bottleneck** — The one part that limits the speed of the whole system, like a narrow section of a pipe.

**RED vs USE** — RED looks at the service as its *customers* experience it; USE looks *inside* at the resources to find why.

**Four Golden Signals (Google SRE Book)** — *SRE* (Site Reliability Engineering) is Google's approach to running large systems reliably; its published book defines four key signals. **Latency** = time taken (measure successful and failed requests separately, because a fast error and a slow success mean different things). **Traffic** = demand (RPS, events per second, *QPS* = queries per second). **Errors** = failed requests, whether explicit (5xx) or hidden (timeouts, wrong answers). **Saturation** = how full the service is (CPU %, queue depth, pool usage).
</details>

A metric is a numeric measurement of a system property, sampled over time. Metrics are cheap to store and fast to query because they discard individual request details in favor of statistical summaries.

#### Metric Types (Prometheus model)

**Counter:**
- Monotonically increasing integer (only goes up, resets to 0 on restart)
- Use for: total requests, total errors, total bytes sent, total retries
- Query pattern: use `rate()` or `increase()` over a time window

```promql
# HTTP request rate per second over last 5 minutes
rate(http_requests_total{service="payment"}[5m])

# Error rate as percentage
rate(http_requests_total{status=~"5.."}[5m]) 
  / rate(http_requests_total[5m]) * 100
```

**Gauge:**
- A value that can go up and down
- Use for: current connection count, memory usage, queue depth, temperature, CPU usage

```promql
# DB connection pool utilization
db_pool_active{service="payment"} / db_pool_max{service="payment"}

# Queue depth over time (for consumer lag alerting)
kafka_consumer_lag{group="inventory-service", topic="order.created"}
```

**Histogram:**
- Samples observations and places them into configurable buckets
- Records: count of observations per bucket, sum of all observed values, total count
- Use for: request durations, response sizes — anything where you want percentiles

```promql
# p99 latency of payment service (from histogram)
histogram_quantile(0.99,
  rate(http_request_duration_seconds_bucket{service="payment"}[5m]))

# This requires buckets to be defined in the instrumentation:
http_request_duration_seconds_bucket{le="0.005"} 2423  # ≤5ms
http_request_duration_seconds_bucket{le="0.01"}  2845  # ≤10ms
http_request_duration_seconds_bucket{le="0.025"} 2953  # ≤25ms
http_request_duration_seconds_bucket{le="0.05"}  2998  # ≤50ms
http_request_duration_seconds_bucket{le="0.1"}   3021  # ≤100ms
http_request_duration_seconds_bucket{le="0.5"}   3024  # ≤500ms
http_request_duration_seconds_bucket{le="1.0"}   3025  # ≤1000ms
http_request_duration_seconds_bucket{le="+Inf"}  3025  # all observations
```

**Why bucket design matters:**
```
Bad buckets: [0.1, 1.0, 10.0, +Inf]
  Your SLO is p99 < 200ms.
  All requests between 100ms and 1000ms fall in the same bucket.
  histogram_quantile cannot estimate p99 accurately — it assumes
  uniform distribution within a bucket. Result: wildly inaccurate percentiles.

Good buckets: [.005, .01, .025, .05, .1, .2, .5, 1.0, 2.0, 5.0, +Inf]
  Your 200ms SLO lives between two buckets (0.1 and 0.2).
  Prometheus can linearly interpolate → accurate p99 estimate.

Rule: Put buckets at 2× your SLO thresholds, and at your p50 and p95 baseline.
```

**Summary (vs Histogram):**
- Pre-computes quantiles client-side (φ-quantile with φ-approximation)
- Use when: you need accurate quantiles but cannot aggregate across instances
- Do NOT use for percentiles when you have multiple service instances — summaries from different instances cannot be aggregated (you get the average of quantiles, not the quantile of the aggregate). Use histograms for multi-instance services.

#### The RED Method (for Services)

For every service, instrument:
- **R — Rate:** Requests per second (total throughput)
- **E — Errors:** Error count/rate (4xx and 5xx)
- **D — Duration:** Latency distribution (p50, p95, p99)

```
RED metrics for the payment-service:
  payment_requests_total{method, path, status}           ← R + E (counter)
  payment_request_duration_seconds_bucket{method, path}  ← D (histogram)

Derived alerts:
  Rate:    rate(payment_requests_total[5m]) < 10        → traffic drop alert
  Errors:  rate(payment_requests_total{status=~"5.."}[5m]) 
             / rate(payment_requests_total[5m]) > 0.01  → error rate > 1%
  Duration: histogram_quantile(0.99, ...) > 0.5         → p99 > 500ms
```

#### The USE Method (for Resources)

For every resource (CPU, memory, disk, connection pools, thread pools):
- **U — Utilization:** % of time the resource is busy (CPU busy %, pool active/max)
- **S — Saturation:** How much work is waiting (run queue depth, pool pending count)
- **E — Errors:** Resource-level errors (disk I/O errors, OOM kills, dropped packets)

```
USE metrics for the payment-service:
  Utilization: process_cpu_seconds_total, jvm_memory_used_bytes/jvm_memory_max_bytes
               db_pool_active / db_pool_max
  Saturation:  db_pool_pending, jvm_threads_runnable_total
               http_server_requests_queued (if applicable)
  Errors:      jvm_gc_collection_seconds_count{cause="OutOfMemoryError"}
               db_pool_connection_timeout_total
```

**USE and RED together:** RED tells you the service's output from the client's perspective. USE tells you why a service is slow or failing (which internal resource is the bottleneck).

#### The Four Golden Signals (Google SRE Book)

1. **Latency:** How long requests take (distinguish successful vs failed latency separately — a 500ms error is different from a 500ms success)
2. **Traffic:** How much demand is coming in (RPS, events/sec, QPS)
3. **Errors:** Rate of failed requests (explicit 5xx, implicit timeouts, wrong answers)
4. **Saturation:** How "full" is the service (CPU %, queue depth, connection pool usage)

These four signals, for every service in your system, give you the complete picture of system health.

### 2. Prometheus Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture** — The overall plan of how the parts of a system are arranged and talk to each other. The diagram is the architecture of Prometheus.

**Pull model vs push model** — *Pull*: the collector goes and fetches data from each service on a schedule. *Push*: each service sends its data to the collector whenever it likes.
- *Analogy:* pull = a teacher collecting homework from each desk; push = students dropping homework on the desk themselves.

**Scrape** — One act of pulling the current metric values. *(explained fully in "The Signal Flow in a Production System" above)*

**HTTP / HTTP GET / endpoint** — *HTTP* is the set of rules web programs use to talk. `GET` is the kind of request that means "give me this". An *endpoint* is a specific address a program answers at; `/metrics` is the address where a service lists its current metrics.

**Target** — A service that Prometheus is told to scrape.

**Prometheus text format** — A plain-text list of `name{labels} value` lines that Prometheus knows how to read.

**Prometheus server, Scrape Manager** — The main program; the Scrape Manager is the part that visits every target every 15 seconds (`15s`).

**TSDB (Time Series Database)** — A database built specially for time series (see "1. Metrics" above). It stores data in *chunks* (blocks of recent samples) and *compresses* them (shrinks them) so each *sample* (one value at one moment) takes about 2 *bytes*. A *byte* is the unit of computer storage — roughly one letter of text.

**PromQL Engine / query language** — The part that answers questions written in PromQL.

**Grafana** — Draws charts from the stored data. *(explained fully in "The Signal Flow in a Production System" above)*

**Alertmanager** — A companion program that receives alerts from Prometheus, groups them, silences duplicates and sends them to the right people.

**PagerDuty / Slack** — *PagerDuty* is a commercial service that phones or pages the on-call engineer. *Slack* is a team chat app that alerts can post into. *On-call* = the engineer currently responsible for responding to emergencies.

**Trade-off (the table)** — A choice where gaining one benefit costs something else. Rows compare the two models:
- *Service discovery* — how the collector learns which services exist (Prometheus finds them itself).
- *Firewall* — a security wall that blocks unwanted network connections. Pull needs the collector to be allowed *into* the services; push needs services to be allowed *out*.
- *Failure detection* — with pull, a missing response proves the service is down; with push, silence is ambiguous.
- *Bottleneck / high cardinality* — see below.
- *Short-lived jobs* — tiny programs that run for seconds. They may start and finish between two scrapes, so push suits them.
- *StatsD, InfluxDB line protocol* — two push formats (InfluxDB is a time-series database).

**Label / key-value pair** — A tag made of a name (key) and its value, e.g. `method="GET"`. Each label is another *dimension* (a way to slice the data).

**Region / `us-east-1`** — A geographic data-centre location of a cloud provider. `us-east-1` is Amazon's northern-Virginia region.

**Time series per label combination** — Each distinct set of label values is its own time series, stored separately.

**Cardinality** — The number of distinct time series. High cardinality means a huge number.
- *Example (from the text):* user_id as a label: 1,000,000 users × 4 methods × 200 paths = 800,000,000 series.

**Anti-pattern** — A habit that looks reasonable but causes trouble.

**OOM (out of memory)** — The program ran out of memory and crashed. *(explained fully in "1. Metrics — The Aggregate View" above)*

**Query timeout / storage exhaustion** — A question that takes too long and is cancelled; the disk becoming full.

**YAML** — A human-friendly text format for configuration files, using indentation and `key: value` lines. A line starting with `-` begins an item in a list.

**Alert rule fields** — `alert:` the rule's name. `expr:` the formula that decides when it is true. `|` after it lets the formula span several lines. `for: 2m` — it must stay true for 2 minutes before the alert fires (to avoid reacting to blips). `labels:` tags such as `severity: critical` and `team: payments` used for routing. `annotations:` human-readable text: `summary`, `description`, `runbook`.

**`{{ $value | humanizePercentage }}`** — A *template*: a placeholder filled in when the alert is sent. `$value` is the measured value; `| humanizePercentage` formats it as a readable percent.

**Runbook** — A written step-by-step guide for what to do when a particular alert fires. A *wiki* is an internal website of documents.

**Alertmanager routing (`alertmanager.yml`)** — `route:` the decision tree. `group_by: [team]` bundles alerts of the same team into one message. `routes:` the rules in order: `match: team: payments` sends it to `receiver: payments-pagerduty`; `match: severity: critical` sends to the site-reliability team (`sre-pagerduty`). A *receiver* is where alerts finally go.
</details>

Prometheus uses a **pull model** — it scrapes metrics from services via HTTP rather than services pushing to a central server.

```
Architecture:

Service A                  Service B
  /metrics endpoint          /metrics endpoint
  (Prometheus text format)   (same)
       ▲                          ▲
       │ HTTP GET /metrics         │ HTTP GET /metrics
       │ every 15s                 │
  ┌────┴──────────────────────┐
  │     Prometheus Server     │
  │  ┌─────────────────────┐  │
  │  │   Scrape Manager    │  │   ← pulls from all targets
  │  │   (every 15s)       │  │
  │  └────────┬────────────┘  │
  │           ▼               │
  │  ┌─────────────────────┐  │
  │  │   TSDB              │  │   ← Time Series Database
  │  │   (local storage)   │  │   ← chunked, compressed, ~2 bytes/sample
  │  └────────┬────────────┘  │
  │           ▼               │
  │  ┌─────────────────────┐  │
  │  │   PromQL Engine     │  │   ← query language
  │  └─────────────────────┘  │
  └───────────────────────────┘
            │
            ▼
        Grafana (visualization)
        Alertmanager (alerts → PagerDuty/Slack)
```

**Pull vs Push trade-offs:**

| Aspect | Pull (Prometheus) | Push (StatsD, InfluxDB line protocol) |
|--------|------------------|--------------------------------------|
| Service discovery | Prometheus discovers targets | Services must know endpoint |
| Network security | Prometheus needs access to services | Services push outward (firewall-friendly) |
| Failure detection | Missing scrape = service down | Silent failures (service may be down but not pushing) |
| Scaling | Prometheus bottleneck at high cardinality | Push can distribute across multiple collectors |
| Short-lived jobs | Miss the metrics window | Push immediately before dying |

**Prometheus labels and cardinality:**
Labels are key-value pairs that add dimensions to metrics:
```
http_requests_total{method="GET", path="/users", status="200", region="us-east-1"}

Each unique combination of label values = a separate time series.
Cardinality = number of unique time series.

HIGH CARDINALITY ANTI-PATTERN:
  http_requests_total{user_id="u12345"}  ← USER IDs as labels
  1 million users × 4 methods × 200 paths = 800 million time series
  → Prometheus OOM, query timeout, storage exhaustion
  
CORRECT: Aggregate in the service, not in labels:
  http_requests_total{method, path, status}  ← No user_id
  Per-user analysis: use logs or traces (they handle high cardinality)
```

**Alertmanager routing:**
```yaml
# alert.rules.yml
- alert: PaymentServiceHighErrorRate
  expr: |
    rate(http_requests_total{service="payment",status=~"5.."}[5m])
    / rate(http_requests_total{service="payment"}[5m]) > 0.01
  for: 2m          # Alert must be true for 2 minutes before firing
  labels:
    severity: critical
    team: payments
  annotations:
    summary: "Payment service error rate > 1%"
    description: "Current rate: {{ $value | humanizePercentage }}"
    runbook: "https://wiki/runbooks/payment-errors"

# alertmanager.yml
route:
  group_by: [team]
  routes:
    - match:
        team: payments
      receiver: payments-pagerduty
    - match:
        severity: critical
      receiver: sre-pagerduty
```

### 3. Structured Logging

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Log** — A time-stamped, ordered record of events that happened in a program. *(explained fully in "Learning Objectives" above)*

**Timestamp** — The exact date and time recorded with an event. `2024-01-15T14:32:01.234Z` = 15 January 2024, 14:32:01.234 (a thousandth-of-a-second precision), `Z` meaning UTC (the world-standard time zone).

**Structured logging** — Writing each log entry as a set of named fields so a computer can read them, instead of one free-form sentence. *Machine-parseable* means a program can break it into its parts. *Unstructured* is the free-text sentence.

**Key-value pairs** — Each field is a name and its value: `"level": "ERROR"`.

**JSON (JavaScript Object Notation)** — A very common text format for data. Curly braces `{ }` hold a set of `"key": value` pairs separated by commas. Text is in quotes; numbers are not (`99.99`).

**logfmt** — Another simple format: `level=error service=payment` on one line.

**Fields in the example** — `level` (importance: ERROR). `service` (which program wrote it). `version` ("2.1.4": which release of the code, numbered major.minor.patch). `traceId` and `spanId` (IDs to link to the trace and step). `userId`, `orderId` (who and what). `amount` and `currency` ("USD" = US dollars). `error` / `errorType` (message and the technical name of the failure; an *exception* is how Java programs signal an error). `dbPoolPending`, `dbPoolActive` (connection-pool numbers). `durationMs` (how many milliseconds it took). `host` (the machine) and `region` (the data-centre).

**Container / Kubernetes / pod** — A *container* is a packaged program plus everything it needs, running in isolation. *Kubernetes* is software that starts, stops and manages thousands of containers across many machines. A *pod* is the smallest unit it manages: one or more containers running together. `payment-pod-abc-xyz` is one pod's name.

**grep and regex** — `grep` is a command-line tool that searches text for a pattern. A *regex* (regular expression) is a pattern language. Searching free text this way is *brittle*: it breaks as soon as someone changes the wording of the message.

**SQL-like query (`SELECT COUNT(*) WHERE ...`)** — SQL is the standard language for asking a database questions. `SELECT COUNT(*)` counts matching rows; `WHERE` sets conditions; `AND` combines them; `AVG(durationMs)` averages; `now() - interval '1 hour'` means "one hour ago". The text writes queries in this style to show how simple they become with structured logs.

**Elasticsearch / Loki** — Tools that store logs and make them searchable. *(explained fully in "The Signal Flow in a Production System" above)*

**Log levels** — Labels showing how important or noisy a message is:
- **TRACE** — extremely detailed (every method entry/exit, every pass through a *loop*, a repeated block of code).
- **DEBUG** — details useful when hunting a bug (*staging* is a realistic test copy of the live system).
- **INFO** — normal key events (payment processed).
- **WARN** — something unusual that was handled (a *retry* worked, a *cache miss* — the fast store did not have the data — or *degraded mode*, running with reduced features).
- **ERROR** — an operation failed and someone should look.
- **FATAL/CRITICAL** — the program cannot continue and is about to stop; *paging* means phoning/alerting the engineer immediately.

**Exception / business logic** — An *exception* is a program signal that something went wrong. *Business logic* means the rules of the product ("user not found", "invalid coupon"). A normal rule outcome is not a system error.

**404** — The HTTP status code for "not found". The text argues a 404 for a user who does not exist is normal (INFO), not an ERROR, otherwise real errors get buried.

**Correlation fields** — Fields that let you connect a log line to the trace, the service, the release version and the machine. *Correlation* = linking related pieces of data.

**Deployment** — Releasing a new version of the code to production. Including `version` in each log line lets you see whether a problem started with a deployment.

**Log aggregation pipeline** — The chain that collects logs from many machines into one searchable store: service → collector → storage → search screen.

**stdout** — The default place a program prints to. *(explained fully in "The Signal Flow in a Production System" above)*

**Log collector (Fluentd / Fluent Bit / Vector)** — A small helper program that reads logs from each machine and forwards them. Fluent Bit is a lighter version of Fluentd; Vector is another such tool.

**DaemonSet** — A Kubernetes rule that runs exactly one copy of a helper program on every machine (*node*) in the cluster. A *node* is one machine in a Kubernetes cluster; a *namespace* is a named grouping inside it (like a folder).

**`/var/log/containers/*.log`** — A file path where Kubernetes stores each container's logs. `*` is a wildcard meaning "anything", so it matches every file ending in `.log`.

**Parse / enrich / forward** — *Parse*: split a line into fields. *Enrich*: add extra information (pod, namespace, node). *Forward*: send on to storage.

**ELK / EFK stack** — A bundle of three tools: Elasticsearch (storage and search), Logstash or Fluentd (collector) and Kibana (screens). **Full-text search** looks inside every word of the log; **aggregations** compute totals and groupings.

**Grafana Loki and LogQL** — Loki stores logs but indexes *only labels*. LogQL is its query language.

**Index** — A look-up table that makes searching fast (like the index at the back of a book) but costs space and time to build.

**Splunk** — A powerful commercial log-analysis product.

**Developer query examples** — In Kibana you filter by `traceId=abc123`. In LogQL, `{service="payment"} |= "ERROR" | json | durationMs > 1000` reads: take the payment service's logs, keep lines containing "ERROR" (`|=` means "contains"), parse each as JSON (`| json`), then keep those where `durationMs` is over 1000.

**Log labels / index explosion** — Loki's labels should have few distinct values (service, environment). A value that is different for every request, like `traceId`, would create millions of separate streams, bloating the index — the *high-cardinality problem* again. *(cardinality explained fully in "2. Prometheus Architecture" above)*

**Stream** — All log lines sharing the same set of labels.

**Grep within streams** — Narrow by label first, then scan the text (`|= "abc123"`) of that smaller set.
</details>

A log is a timestamped, ordered record of events. **Structured logging** means emitting logs as machine-parseable key-value pairs (JSON, logfmt) rather than unstructured strings.

**Unstructured (bad for production):**
```
2024-01-15 14:32:01 ERROR Payment failed for user u789 order o456 amount $99.99 error: connection timeout
```

**Structured (parseable, filterable, aggregatable):**
```json
{
  "timestamp": "2024-01-15T14:32:01.234Z",
  "level": "ERROR",
  "service": "payment-service",
  "version": "2.1.4",
  "traceId": "abc123def456",
  "spanId": "789xyz",
  "userId": "u789",
  "orderId": "o456",
  "amount": 99.99,
  "currency": "USD",
  "error": "connection timeout",
  "errorType": "DatabaseConnectionTimeoutException",
  "dbPoolPending": 45,
  "dbPoolActive": 10,
  "durationMs": 5003,
  "host": "payment-pod-abc-xyz",
  "region": "us-east-1"
}
```

**Why structured logs matter:**
```
Query: "How many payment failures in the last hour caused by DB timeouts?"

Unstructured: grep + regex → brittle, slow, breaks on format changes
Structured:   SELECT COUNT(*) WHERE level='ERROR' AND errorType='DatabaseConnectionTimeoutException'
              AND timestamp > now() - interval '1 hour'
              → instant answer in Elasticsearch/Loki

Query: "What was the average duration of failed payments?"
Unstructured: parse 'amount $99.99' from string → error-prone
Structured:   AVG(durationMs) WHERE level='ERROR' → trivial
```

#### Log Levels — Used Correctly

| Level | When to use | Who reads it |
|-------|-------------|--------------|
| **TRACE** | Every method entry/exit, every loop iteration | Developers debugging locally |
| **DEBUG** | Request details, intermediate state | Developers debugging in staging |
| **INFO** | Key business events (request received, payment processed, user logged in) | Ops during normal operation |
| **WARN** | Recoverable problems (retry succeeded after 2 attempts, cache miss, degraded mode) | Ops monitoring |
| **ERROR** | Failed operations that need attention (payment failed, DB query failed) | Alerts, on-call |
| **FATAL/CRITICAL** | Unrecoverable failure (app about to crash) | Immediate paging |

**Common mistake:** Using ERROR for every exception, including ones that are expected business logic (user not found, validation failed). This floods the error log and makes real errors invisible. A 404 for `/users/nonexistent` is INFO, not ERROR.

**Log correlation fields (required for distributed debugging):**
Every log line must include:
- `traceId`: the distributed trace ID (links to trace)
- `spanId`: the current span (links to exact span in trace)
- `service`: which service emitted this
- `version`: which deployment version (critical for correlating log change with deployment)
- `host` or `pod`: which instance (critical for isolating pod-specific issues)

#### Log Aggregation Pipeline

```
Service (stdout JSON logs)
    │
    ▼
Log Collector (Fluentd / Fluent Bit / Vector)
  - Runs as DaemonSet on each Kubernetes node
  - Reads container logs from /var/log/containers/*.log
  - Parses, enriches (adds Kubernetes metadata: pod, namespace, node)
  - Forwards to storage
    │
    ▼
Log Storage
  - Elasticsearch + Kibana (ELK/EFK stack): full-text search, aggregations
  - Grafana Loki + LogQL: label-based index (cheaper, Prometheus-like model)
  - Splunk (enterprise): expensive, powerful, full-text + analytics
    │
    ▼
Developer query:
  Kibana: filter by traceId=abc123 → see all log lines for that request
  Loki/LogQL: {service="payment"} |= "ERROR" | json | durationMs > 1000
```

**Loki's approach — log labels (high-cardinality problem again):**
```
Loki indexes only labels (not log content):
  Labels: {service, environment, namespace, pod}
  Log content: NOT indexed, searched via grep at query time

Good labels: {service="payment", env="prod"}
Bad labels: {traceId="abc123"} ← high cardinality → index explosion

Query: Find logs by traceId?
  Correct: {service="payment", env="prod"} |= "abc123"
  (Filter label by service, then grep within the matching streams for traceId)
```

### 4. Distributed Tracing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed tracing** — Recording the path of one request as it hops through many services, with timing for each hop. *(trace and distributed system explained in "Learning Objectives" and "Importance" above)*
- *Analogy:* a parcel-tracking page: warehouse (2 h), truck (6 h), local depot (1 h), your door.

**Causality and latency at each step** — Which step triggered which, and how long each step took.

**Trace / `traceId`** — A trace is all the steps (spans) of one end-to-end request. Its `traceId` is a *globally unique* label (no two traces anywhere share it). It is a *128-bit random number*: a *bit* is a single 0-or-1 digit, so 128 bits gives about 3.4 × 10³⁸ possibilities, which makes accidental duplicates practically impossible. It is usually shown in *hexadecimal* (hex), a way of writing numbers with the digits 0–9 and letters a–f, e.g. `4bf92f35...`.

**Span** — One unit of work inside a trace, with its own `spanId`. The listed fields:
- `traceId` — the trace it belongs to.
- `spanId` — this span's own unique ID.
- `parentSpanId` — the span that started this one (like a parent in a family tree). `null` (meaning "nothing") for the *root span* — the first one.
- `operationName` — what the span does, e.g. `db.query` or `http.get /users/{id}` (`{id}` is a placeholder for any user ID).
- `startTime`, `endTime` — when it began and ended, read from the ordinary clock on the wall (*wall clock*).
- `tags` — extra labelled facts (`db.type`, `http.status_code`, `error=true`). Newer OpenTelemetry vocabulary calls these *attributes*.
- `logs` — time-stamped notes inside the span (newer name: *events*).

**Span tree and Gantt chart** — The first diagram shows the spans indented under their parents. The second draws each span as a bar on a time axis (a *Gantt chart*), so you can see overlap. API Gateway (the front door) lasts 0–15 ms; Auth Service, Order Service run inside it; the database query and the Redis call run inside the order service. *Redis* is a very fast in-memory data store often used as a *cache* (a quick-access store of recently used data). "Cancelled – not needed" means that call was started and then dropped.

**Waterfall view** — The standard trace picture: bars cascading down like a waterfall. It shows the widest bar (the bottleneck), whether calls ran one after another (*sequential*, staircase) or at once (*parallel*, side by side), and *fan-out* (one request triggering many calls).

**Context propagation** — Carrying the `traceId` and current `spanId` from service to service. Without it each service would start a separate unconnected trace. *(also introduced in "Learning Objectives" above)*

**HTTP headers / Kafka message headers / gRPC metadata** — Extra labelled information that travels alongside the main content of a message. *HTTP headers* ride on web requests; Kafka has the same for messages in a queue; *gRPC* is a fast protocol programs use to call each other, and its *metadata* is the equivalent.

**W3C Trace Context** — An industry standard (from the W3C, the web standards body) fixing the exact header format so tools from different vendors understand each other.

**`traceparent` header** — Four parts separated by `-`: `00` is the *version* of the format, then the 16-byte (32 hex-character) `traceId`, then the ID of the calling span (the diagram calls it `parentSpanId`), then *flags*; `01` means "this trace is sampled, keep it". `tracestate` is an optional extra field for vendor-specific data.

**Java and Spring Boot** — *Java* is a widely used programming language. *Spring Boot* is a popular toolkit for building Java services quickly.

**OpenTelemetry SDK / auto-instrumentation / manual instrumentation** — OpenTelemetry (OTel) is the standard toolkit for tracing, metrics and logs; the *SDK* is the code library you include. *Auto-instrumentation* adds tracing without changing your code. *Manual instrumentation* means you write the code to create spans yourself, as in the Java example.

**Java code walk-through**
- `//` — a comment (note to humans).
- `@Service` — an *annotation*, a tag telling the Spring framework "this class is a service component".
- `public class PaymentService { ... }` — defines a *class*: a blueprint grouping data and actions. `public` = visible to all code.
- `private final Tracer tracer = ...` — a *field* (stored value) named `tracer`. `private` = only this class can touch it; `final` = it never changes. `Tracer` is the OTel object that creates spans; `GlobalOpenTelemetry.getTracer("payment-service")` fetches it, naming it after this service.
- `public PaymentResult processPayment(Order order)` — a *method* (a named action). It takes an `Order` as input and returns a `PaymentResult`.
- `Span span = tracer.spanBuilder("payment.process").setAttribute(...).startSpan();` — builds a span called `payment.process`, attaches facts (order ID, amount) and starts its clock. The dots chain steps one after another.
- `try (Scope scope = span.makeCurrent()) { ... }` — `try` runs a block that might fail. The brackets open a *scope* that marks this span as "the current one" and closes automatically afterwards. Anything inside (HTTP calls, database queries, Kafka messages) automatically carries this trace.
- `PaymentResult result = chargeCard(order);` — calls another method that actually charges the card; `result` stores the answer.
- `span.setAttribute("payment.status", ...)` — records the outcome on the span.
- `return result;` — hands the answer back to the caller.
- `catch (Exception e) { ... }` — runs if something goes wrong. `span.recordException(e)` stores the error on the span; `span.setStatus(StatusCode.ERROR, e.getMessage())` marks the span as failed; `throw e;` passes the error on to the caller.
- `finally { span.end(); }` — always runs, success or failure; it stops the span's clock so it is always recorded.
- *HTTP client, JDBC, Kafka producer* — *JDBC* (Java Database Connectivity) is Java's standard way to talk to databases. A *Kafka producer* is the program part that sends messages into Kafka. OTel has ready-made wrappers for these.

**Java Agent / JAR / `-javaagent:`** — A *JAR* is a packaged Java program file. A *Java agent* is a JAR that attaches to another Java program as it starts and modifies it on the fly. Running with `-javaagent:opentelemetry-javaagent.jar` (a *command-line flag*, an option typed after the command) makes spans appear without changing code.

**Trace sampling** — Keeping only some traces. *(introduced in "Learning Objectives" above)* The text's maths: 10,000 RPS × 10 spans = 100,000 spans/s; at 1 KB each (KB = kilobyte, about one thousand characters) that is 100 MB/s (MB = megabyte, a million bytes).

**Head-based sampling** — The keep-or-drop decision is made when the request *starts* (at the "head"). *Probabilistic* = keep a fixed percentage (1%). *Rate-limiting* = keep at most N per second. *Random per-trace* = `rand() < 0.01`: `rand()` returns a random number between 0 and 1, so there is a 1% chance it is below 0.01. *Flag propagation* = the decision travels in the `traceparent` flags (`01`), and every *downstream* service (those called later) follows it, so a trace is kept whole or dropped whole.
- *Pro/Con* = advantages/disadvantages. A rare error (0.01% of requests) sampled at 1% is captured only 0.0001% of the time.

**Tail-based sampling** — The decision is made after the request *finishes* (the "tail"), so you can always keep traces that had errors or were slow and drop most boring ones. It needs a collector to *buffer* (temporarily hold) all spans, here for about 30 s.
- *Result:* ~99% less storage yet 100% of interesting traces. The cost is delay and complexity.

**OTel Collector** — A standalone program that receives telemetry from services and processes and forwards it. *(see "5. OpenTelemetry — The Standard" below)*

**Exemplar** — A real sample attached to an aggregate metric. A histogram bucket tells you "some requests were slow"; an exemplar adds "for example, trace abc123 took 0.487 s".

**Exposition format / the exemplar line** — `http_request_duration_seconds_bucket{le="0.5"} 1234 # {traceID="abc123"} 0.487 1609459200.000` reads: 1,234 requests were ≤ 0.5 s; after `#` comes the example: trace `abc123`, value 0.487 s, at Unix time 1609459200 (a *Unix timestamp* counts seconds since 1 January 1970; this one is 1 Jan 2021).

**Bridge between metrics and traces** — In Grafana you click a point on a latency chart and jump straight to that example trace.
</details>

A distributed trace represents the complete journey of a single request through all the services it touched. It shows causality and latency at each step.

#### Spans and Traces

**Trace:** A collection of spans representing one user request end-to-end. Identified by a globally unique `traceId` (128-bit random number).

**Span:** One unit of work within a trace. Identified by `spanId`. Has:
- `traceId`: the parent trace
- `spanId`: unique ID for this span
- `parentSpanId`: the span that created this span (null for root span)
- `operationName`: what this span does ("db.query", "http.get /users/{id}")
- `startTime`, `endTime`: wall clock times
- `tags`: key-value metadata (db.type, http.status_code, error=true)
- `logs`: timestamped events within the span (for important events)

```
Trace: abc123 (user request to GET /order/456)

Span: root-1 (API Gateway)              ├── 0ms to 15ms
  Span: auth-1 (Auth Service)           │   ├── 1ms to 6ms
  Span: order-1 (Order Service)         │   └── 7ms to 14ms
    Span: db-1 (DB query: SELECT order) │       ├── 8ms to 12ms
    Span: cache-1 (Redis: GET session)  │       └── 12ms to 13ms
    Span: notif-1 (Notification check)  │           (cancelled - not needed)

Visualization (Gantt chart):
0    2    4    6    8   10   12   14   16ms
├─────── API Gateway ─────────────────┤
     ├─auth-svc──┤
              ├──────── order-svc ────┤
                  ├─── db query ──┤
                              ├─cache┤
```

**The Waterfall View:** The canonical trace visualization. Shows each span as a horizontal bar on a timeline. Immediately reveals: which service is the bottleneck (widest bar), sequential vs parallel calls (stacked vs side-by-side bars), and unexpected fan-out.

#### Context Propagation

For distributed tracing to work, the `traceId` and `spanId` must be propagated across service boundaries — embedded in HTTP headers, Kafka message headers, or gRPC metadata.

**W3C Trace Context (industry standard):**
```
HTTP headers:
  traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
               │  │                                │                 │
               │  └─ traceId (16 bytes, hex)       └─ parentSpanId  └─ flags (sampled=01)
               └─ version

  tracestate: vendor=value  (optional, vendor-specific)
```

**Implementation in a Java/Spring Boot service:**
```java
// Using OpenTelemetry SDK (auto-instrumentation handles context propagation)
// Manual instrumentation for custom spans:

@Service
public class PaymentService {
    private final Tracer tracer = GlobalOpenTelemetry.getTracer("payment-service");
    
    public PaymentResult processPayment(Order order) {
        Span span = tracer.spanBuilder("payment.process")
            .setAttribute("order.id", order.getId())
            .setAttribute("amount", order.getAmount())
            .startSpan();
        
        try (Scope scope = span.makeCurrent()) {
            // traceId is now in context, automatically propagated to:
            // - outgoing HTTP calls (via OTel instrumented HTTP client)
            // - DB queries (via OTel instrumented JDBC)
            // - Kafka messages (via OTel instrumented Kafka producer)
            
            PaymentResult result = chargeCard(order);
            span.setAttribute("payment.status", result.getStatus());
            return result;
        } catch (Exception e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            span.end();
        }
    }
}
```

**Auto-instrumentation:** OpenTelemetry Java Agent (a Java agent JAR) instruments HTTP clients, JDBC, gRPC, Kafka, and other libraries automatically without code changes. Run your service with `-javaagent:opentelemetry-javaagent.jar` and all spans are created and propagated transparently.

#### Trace Sampling

Storing every span for every request is expensive. At 10,000 RPS with 10 spans per request = 100,000 spans/second. At 1KB/span: 100 MB/s of trace data.

**Sampling strategies:**

**Head-based sampling (decision at request start):**
```
Probabilistic: sample 1% of all requests
  Pro: simple, predictable storage
  Con: you miss rare errors (a 0.01% error rate is sampled at 0.0001%)
  
Rate-limiting: sample N traces per second per service
  Pro: prevents trace backend overload
  Con: during a spike, you under-sample normal traffic, over-sample spikes
  
Random (per-trace): sample if rand() < 0.01
  Standard approach. Combined with:
  Flag propagation: if trace is sampled (traceparent flags bit=1),
  ALL downstream spans are kept. Consistent: the full trace is kept or dropped.
```

**Tail-based sampling (decision after request completes):**
```
Advantages: can make sampling decision based on outcome
  - Always sample traces with errors (status=ERROR)
  - Always sample traces with latency > p99 threshold
  - Sample only 1% of fast, successful traces

Implementation: all spans collected at an OTel Collector, buffered for ~30s
  After 30s, the collector decides: keep or drop based on the trace's outcome
  If error or slow: keep all spans
  If fast and successful: drop 99%

Real-world result: 99% storage reduction while keeping 100% of interesting traces
```

**Exemplars (metrics ↔ traces bridge):**
Prometheus histograms support **exemplars** — a specific sample observation attached to a histogram bucket, including its traceId:
```
# Prometheus exposition format with exemplar:
http_request_duration_seconds_bucket{le="0.5"} 1234 # {traceID="abc123"} 0.487 1609459200.000

This means: one of the requests in the ≤0.5s bucket had traceID=abc123.
In Grafana: click on a histogram data point → jump directly to the trace.
```
This is the connection between metrics (aggregate signal: p99 is high) and traces (specific example: here is one request that contributed to that p99).

### 5. OpenTelemetry — The Standard

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**OpenTelemetry (OTel)** — A free, vendor-neutral standard and toolkit for creating traces, metrics and logs, so you are not locked into one company's tool. *(introduced in "The Signal Flow in a Production System" above)*

**CNCF (Cloud Native Computing Foundation)** — The non-profit organisation that hosts many open-source cloud projects, including Kubernetes, Prometheus and OpenTelemetry.

**API vs SDK** — The *API* (Application Programming Interface) is the set of function names your code calls ("create a span"). The *SDK* is the working implementation behind them (sampling, exporting). Splitting them lets libraries use the API without forcing a choice of implementation.

**Telemetry** — Data sent from a running system about itself: traces, metrics, logs.

**Collector** — A standalone program that receives telemetry, processes it and exports it to storage tools.

**Sidecar** — A helper container that runs next to the main application container in the same pod, sharing its fate. **DaemonSet** — one helper per machine. *(Kubernetes, pod, DaemonSet explained in "3. Structured Logging" above)*

**OTLP (OpenTelemetry Protocol)** — The standard message format OTel uses on the network.

**Processing: sampling, batching, enrichment, filtering** — *Batching*: bundle many items into one network call for efficiency. *Enrichment*: add information. *Filtering*: remove unwanted items.

**Exporter / backend** — An *exporter* sends data to a *backend*, the place that stores and displays it: Jaeger (traces), Prometheus (metrics), Loki (logs), or commercial products *Datadog*, *New Relic*, *Honeycomb*.

**Pipeline** — A chain: receive → process → export.

**Collector YAML configuration** (YAML explained in "2. Prometheus Architecture" above)
- `receivers: otlp: protocols:` — how data comes in: `grpc` and `http` are two transports. `endpoint: "0.0.0.0:4317"` is the *network address and port* to listen on. `0.0.0.0` means "all addresses on this machine"; a *port* is a numbered door on a computer (4317 for gRPC, 4318 for HTTP).
- `processors: batch:` — `timeout: 5s` send after 5 seconds at most; `send_batch_size: 1024` or after 1,024 items.
- `tail_sampling:` — `decision_wait: 30s` wait 30 s for all spans of a trace before deciding. Three *policies*: `errors-policy` keeps traces with status ERROR; `slow-policy` keeps traces over `threshold_ms: 500` (500 ms); `probabilistic-policy` keeps `sampling_percentage: 1` (1%) of the rest. The policies are alternatives: a trace is kept if any one matches.
- `exporters:` — Jaeger at `jaeger:14250`, Prometheus metrics exposed on port 8889 for scraping, Loki at an `http://loki:3100/...` address (`/push` is the URL path to which logs are sent).

*Note:* in current OpenTelemetry Collector versions the dedicated `jaeger` exporter has been removed; Jaeger now accepts OTLP directly, so you export with the `otlp` exporter to Jaeger. The `tail_sampling` processor ships in the "contrib" Collector build. The idea is unchanged.
</details>

OpenTelemetry (OTel) is the CNCF standard for observability instrumentation. It provides:
- **API:** Language-specific interfaces for creating spans, recording metrics
- **SDK:** Implementation of the API, with sampling, export logic
- **Collector:** A standalone process for receiving, processing, and exporting telemetry

```
Application
  │ OTel SDK
  ▼
OTel Collector (agent sidecar or daemonset)
  │ receives: OTLP (OTel Protocol) traces, metrics, logs
  │ processes: sampling, batching, enrichment, filtering
  │ exports to multiple backends:
  ├──▶ Jaeger (traces)
  ├──▶ Prometheus (metrics, via scrape endpoint)
  ├──▶ Loki (logs)
  └──▶ Datadog / New Relic / Honeycomb (commercial)
```

**OTel Collector pipeline:**
```yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: "0.0.0.0:4317"}
      http: {endpoint: "0.0.0.0:4318"}

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  tail_sampling:
    decision_wait: 30s
    policies:
      - name: errors-policy
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: slow-policy
        type: latency
        latency: {threshold_ms: 500}
      - name: probabilistic-policy
        type: probabilistic
        probabilistic: {sampling_percentage: 1}

exporters:
  jaeger:
    endpoint: "jaeger:14250"
  prometheus:
    endpoint: "0.0.0.0:8889"
  loki:
    endpoint: "http://loki:3100/loki/api/v1/push"
```

### 6. SLIs, SLOs, and SLAs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Service Level Indicator (SLI)** — A measured number describing how well a service is doing. It is "the metric".
- *Examples:* availability = successful requests ÷ total requests × 100%; latency = p99 under 200 ms; throughput = events handled per second; error rate = errors ÷ total × 100%; freshness = how old the newest processed record is.

**Availability / uptime** — The share of time (or requests) the service works. 99.9% uptime ("three nines") allows about 43.8 minutes of downtime per month.

**Throughput** — The amount of work finished per unit of time.

**Freshness** — How out-of-date the data is. Relevant to pipelines that process records from a queue.

**Service Level Objective (SLO)** — The target value for an SLI: "99.9% of requests succeed", "99% complete in under 200 ms", "consumer lag under 10,000 events 99.9% of the time". It is the internal promise.

**Service Level Agreement (SLA)** — A legal or business contract with customers that states the promised level and the penalty (e.g. *service credits*: money back) if you miss it. The SLA is looser than the SLO so there is a safety buffer.
- *Example from the text:* SLA 99.5% (promise), SLO 99.9% (target), SLI 99.97% (measured). *Note:* the text calls the SLO "4× stricter"; in terms of allowed failure, 0.5% vs 0.1% is 5× stricter. The idea of a buffer is what matters.

**Error budget** — The amount of failure your SLO allows: 100% − 99.9% = 0.1% of requests may fail. It is a "spending allowance": use it for risky releases and experiments, stop when it runs out.

**The arithmetic** — 1,000 RPS × 86,400 seconds per day × 30 days = 2,592,000,000 requests. 0.1% of that = 2,592,000 allowed failures per month. *Note:* that is about 86,400 per day and 3,600 per hour (2,592,000 ÷ 30 ÷ 24). The text's figures of "~864,000 per day" and "60,000 per hour" are slips by a factor of ten and about seventeen; the monthly figure and the exercise solutions are correct.

**Burn rate** — How fast you use the budget compared with the "exactly on target" pace. 1× = you will use exactly your whole budget by month's end; 2× = budget gone in 15 days; 14.4× = a *30-day* budget gone in about 50 hours (the text says "2 hours", which is not accurate; what the 14.4× figure actually means in the Google guideline is that one hour at that rate consumes 2% of the monthly budget).

**Threshold alerting and its problems** — A *threshold* is a fixed line (error rate > 1% for 5 minutes). Scenario A: 2% for 5 min fires, correct. Scenario B: a quiet 0.5% error rate for 24 hours never fires yet drains the budget. Scenario C: a 99% error rate for 30 s is real but waits 5 minutes to fire. This is called *brittle*: it works only for some shapes of failure.

**Time window** — The span of recent time over which a number is computed (`5m`, `1h`, `6h`). A long window is stable but slow to notice; a short window is quick but jumpy.

**Burn-rate alerting (multi-window, multi-burn-rate)** — Alert based on how fast you are spending the budget, using several windows.
- **Fast alert (page now):** burn rate above 14.4× over 1 hour.
- **Slow alert (ticket):** a lower burn rate over a longer window. A *ticket* is a task logged in a tracking tool to handle in working hours. *Note:* the slow alert is written as "> 1× over 6 hours" in one place and "> 6.0 (6 h and 30 m)" later; Google's published workbook recipe uses 14.4× over 1 h and 6× over 6 h (each paired with a short window) for urgent alerts, and 1× over 3 days for tickets. So the chapter's two slow-alert numbers are simplified variants of that recipe.
- **Formula:** `error_rate = errors ÷ requests` (the lines with `rate(...)` are PromQL, see "1. Metrics" above); `burn_rate = error_rate / (1 − SLO) = error_rate / 0.001` for a 99.9% SLO. The names `burn_rate_1h`, `burn_rate_5m` are shorthand for that value over each window. `AND` / `OR` are logical connectors: "both must be true" / "either is true".

**Multi-window rule and false positives** — A *false positive* is an alert that fires although nothing serious is happening. Requiring both a long window (is the burn really sustained?) and a short window (is it still happening right now?) filters blips. The text words it as "a spike trips the 1-hour window early", but the key benefit is the pair: the long window confirms significance and the short window makes the alert clear quickly once things recover.

**SLO / SLA / SLI vocabulary quick recap** — SLI = what you measure, SLO = the goal, SLA = the contract.
</details>

**SLI (Service Level Indicator):** A quantitative measurement of service behavior. The metric.
```
SLI examples:
  - Availability: (successful_requests / total_requests) × 100%
  - Latency: p99 request duration < 200ms
  - Throughput: events processed per second
  - Error rate: errors / total × 100%
  - Freshness: age of the most recently processed record
```

**SLO (Service Level Objective):** The target value for an SLI. The commitment to your users.
```
SLO examples:
  - 99.9% of requests succeed (availability SLO)
  - 99% of requests complete in < 200ms (latency SLO)
  - Consumer lag < 10,000 events 99.9% of the time
```

**SLA (Service Level Agreement):** A legal/business contract specifying SLOs and consequences for violation (e.g., service credits). SLAs are the external commitment; SLOs are the internal target (usually stricter to leave buffer).

```
Typical relationship:
  SLA: 99.5% uptime (legal commitment to customers)
  SLO: 99.9% uptime (internal target — 4× stricter, buffer for unexpected issues)
  SLI: measured uptime = 99.97% (what you actually achieved)
```

**Error budget:**
```
SLO: 99.9% availability (99.9% = 43.8 minutes downtime allowed per month)
Error budget = 100% - 99.9% = 0.1% of requests can fail per month

At 1,000 RPS × 30 days × 86,400 s/day = 2,592,000,000 total requests
Error budget = 0.1% × 2,592,000,000 = 2,592,000 allowed failures per month
             = ~864,000 failures per day
             = 60,000 failures per hour (at normal load)

Burn rate: how fast you're consuming the error budget
  Normal: 1× (consuming budget at SLO pace — exactly on target)
  2× burn: consuming in 15 days (will exhaust budget before month ends)
  14.4× burn: consuming in 2 hours (critical — page immediately)
```

#### SLO-Based Alerting (Multi-Window, Multi-Burn-Rate)

Traditional threshold alerting is brittle:
```
PROBLEM with threshold alerting:
  Alert: error_rate > 1% for 5 minutes
  
  Scenario A: 2% error rate for 5 minutes → alert fires → correct (budget burning)
  Scenario B: 0.5% error rate for 24 hours → no alert → WRONG (budget exhausted overnight)
  Scenario C: 99% error rate for 30 seconds → no alert for 5 minutes → too slow
```

**Burn rate alerting (Google SRE approach):**
```
Alert when burn rate is high enough that the SLO will be violated:

Fast alert (page now — critical):
  Burn rate > 14.4× over 1 hour window
  (At 14.4× burn, you exhaust the monthly budget in 2 hours)
  
Slow alert (ticket — investigate):
  Burn rate > 1× over 6-hour window (exhausting budget faster than planned)

PromQL for payment service availability SLO (99.9%):
  
  # Error rate (1 - availability SLI)
  error_rate = rate(http_requests_total{service="payment",status=~"5.."}[5m])
              / rate(http_requests_total{service="payment"}[5m])
  
  # Burn rate = error_rate / (1 - SLO) = error_rate / 0.001
  burn_rate = error_rate / 0.001
  
  # Fast burn alert (page):
  burn_rate_1h > 14.4
  
  # Slow burn alert (ticket):
  burn_rate_6h > 1.0
  
Multi-window (both windows must fire to reduce false positives):
  Alert if:
    (burn_rate_1h > 14.4 AND burn_rate_5m > 14.4)  → page
    OR (burn_rate_6h > 6.0 AND burn_rate_30m > 6.0) → ticket
```

**Why multi-window?** A single-minute spike in errors might trip a 1-hour burn rate window early (false alarm). Requiring both a short window AND a long window to simultaneously exceed thresholds filters out transient spikes while still catching sustained burns.

### 7. The Observability Stack in Practice

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stack** — The set of tools used together for a job (like a "kit"). Here: the tools for metrics, logs and traces on Kubernetes.

**Kubernetes (native stack)** — Kubernetes runs your containers across many machines. *Native* means built to fit it. *(Kubernetes explained fully in "3. Structured Logging" above)*

**kube-state-metrics** — A small program that exposes the state of Kubernetes objects as metrics (how many pods restarted, whether a rollout finished). A *rollout* is the gradual replacement of old versions with a new one.

**node-exporter** — Exposes machine-level metrics (CPU, memory, disk, network) for each node. An *exporter* is a program that translates a system's internal numbers into Prometheus's format.

**cAdvisor / kubelet** — *kubelet* is the agent on each Kubernetes machine that runs the containers. *cAdvisor* is built into it and reports per-container resource use.

**Application metrics on `:8080/metrics`** — The service's own numbers, offered at port 8080, path `/metrics`.

**Thanos** — An add-on that gives Prometheus long-term storage and a combined view across several clusters (a *cluster* is a group of machines managed together).

**Stdout/stderr → kubelet → /var/log/containers/** — Programs print normal output (*stdout*) and errors (*stderr*); Kubernetes saves them to files, and Fluent Bit (the log collector) ships them to Loki or Elasticsearch.

**Deployment vs Sidecar** — Two ways to run the OTel Collector in Kubernetes: as a normal shared service, or beside every application.

**Grafana Tempo** — Grafana's trace storage tool, designed to work inside Grafana. **Jaeger UI** is Jaeger's own screen.

**Dashboards** — *USE dashboard per node*, *RED dashboard per service*, *business metrics* (orders/sec, payments/sec, signups = business-level numbers), *SLO dashboard* (budget left, burn rate).

**Correlation walk-through (alert → root cause)** — A worked example: an alert fires at 14:32, the metrics show latency and pool saturation, traces point to a slow database span, the trace's tags reveal the SQL statement, logs confirm, and the fix is made.
- **`db.statement`** — a span attribute holding the SQL text.
- **`SELECT * FROM orders WHERE user_id=? AND status='pending' ORDER BY created_at`** — SQL: fetch all columns (`*`) of the `orders` table for one user (`?` is a placeholder filled in at run time) with status "pending", sorted by creation time.
- **Index (on user_id, status, created_at)** — A look-up structure that lets the database jump straight to matching rows. Without one, the database does a *Seq Scan* (sequential scan): reading the whole table row by row.
- **`EXPLAIN ANALYZE`** — A database command that runs a query and reports how it was executed and how long each step took. "2M rows scanned" = two million rows read.
- **`CREATE INDEX CONCURRENTLY idx_orders_user_status ON orders(user_id, status, created_at DESC);`** — A PostgreSQL command to build that index without locking the table against writes. `idx_orders_user_status` is the index name; `DESC` = newest first.
- **Remediation** — The act of fixing a problem.
- **Normalizes / resolves** — Metrics return to usual levels and the alert clears.
</details>

#### Kubernetes Native Stack

```
Metrics:
  kube-state-metrics: Kubernetes object states (pod restarts, deployment rollouts)
  node-exporter: Node-level metrics (CPU, memory, disk, network)
  cAdvisor: Container-level metrics (built into kubelet)
  Service metrics: Application-level (exposed on :8080/metrics)
  
  Collected by: Prometheus (or Thanos for long-term, multi-cluster)
  Visualized by: Grafana

Logs:
  Container logs: stdout/stderr → kubelet → /var/log/containers/
  Collected by: Fluent Bit (DaemonSet) → Loki or Elasticsearch
  Visualized by: Grafana / Kibana

Traces:
  OTel SDK in each service → OTel Collector (Deployment or Sidecar)
  → Jaeger (or Tempo for Grafana integration)
  Visualized by: Jaeger UI / Grafana Tempo

Dashboards:
  USE dashboard per node (CPU, memory, disk saturation)
  RED dashboard per service (requests, errors, duration)
  Business metrics dashboard (orders/sec, payments/sec, user signups)
  SLO dashboard (error budget remaining, burn rate)
```

#### Correlation in Practice: From Alert to Root Cause

```
T=14:32: Alert fires: "PaymentService burn rate > 14.4×"

Step 1: Check metrics dashboard
  → p99 latency: 4,200ms (normal: 12ms)
  → Error rate: 8% (normal: 0.01%)
  → DB pool pending: 45 (normal: 0)
  → DB pool active: 10/10 (saturated)
  Hypothesis: DB is the bottleneck.

Step 2: Check traces for 14:30-14:32
  Filter: service=payment, duration > 1000ms, status=ERROR
  → Find trace ID: abc123 (typical slow failing trace)
  → Waterfall: payment span 4,190ms, DB query span 4,180ms
  Hypothesis confirmed: DB query is the slow step.

Step 3: Check DB query in trace
  → Span tags: db.statement = "SELECT * FROM orders WHERE user_id=? AND status='pending' ORDER BY created_at"
  → No index on (user_id, status, created_at)
  → EXPLAIN ANALYZE: Seq Scan, 2M rows scanned

Step 4: Check logs correlated with the trace
  → {traceId: "abc123"} in Loki
  → Log: "WARN: Slow query detected: 4183ms, query=SELECT * FROM orders..."
  Root cause confirmed: missing index causing full table scan.

Step 5: Remediation
  CREATE INDEX CONCURRENTLY idx_orders_user_status ON orders(user_id, status, created_at DESC);
  Monitor: DB query duration drops from 4,200ms to 8ms. Latency normalizes. Alert resolves.

Total diagnosis time: 3 minutes. (Would have been 3 hours without observability.)
```

---

## Deep Dive

### Histograms and Percentile Accuracy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Histogram / bucket / `histogram_quantile()`** — A histogram counts measurements into ranges (buckets); the function `histogram_quantile` estimates a percentile from those counts. *(explained fully in "1. Metrics — The Aggregate View" above)*

**Linear interpolation within a bucket** — Prometheus knows only *how many* values fell in a bucket, not where inside it. It assumes they are evenly spread and takes a proportional position between the bucket's two edges.
- *Analogy:* you know a train left between 10:00 and 11:00 and 80% of the way through the passengers had boarded; you guess ~10:48.

**Distribution** — The pattern of how values are spread. "95% of requests take 50–100 ms" describes a distribution.

**Bucket boundaries `[0.01, 0.05, 0.1, 0.5, 1.0]`** — Edges in seconds (0.05 s = 50 ms). `le="0.075"` adds a new edge at 75 ms for finer detail.

**The formula** — `p99 ≈ lower_edge + (target − fraction_below_lower) / (fraction_at_upper − fraction_below_lower) × bucket_width`. In the text: 0.1 + (0.99 − 0.95) / (1.0 − 0.95) × (0.5 − 0.1). The symbols `×` multiply, `/` divides, `≈` means "approximately equal".
- *Note:* the text prints `0.004/0.05 × 0.4 = 0.032`, but 0.99 − 0.95 is 0.04, not 0.004. The correct arithmetic is 0.04 / 0.05 = 0.8; 0.8 × 0.4 = 0.32; so the estimate is 0.1 + 0.32 = 0.42 s (420 ms). It is a rough guess for a wide bucket — which is exactly the lesson of this section.

**Granularity** — How fine-grained the measurement is. More buckets near your target = finer granularity = more accurate percentile.

**Practical rule** — Place bucket edges around your SLO (target). For "p99 < 200 ms" add edges at 0.1, 0.15, 0.2, 0.3, 0.5 seconds. *(SLO explained fully in "6. SLIs, SLOs, and SLAs" above)*
</details>

The `histogram_quantile()` function in Prometheus uses **linear interpolation within a bucket**. The accuracy of the interpolation depends on bucket placement relative to the actual distribution.

```
Example: 95% of requests take 50-100ms. Buckets: [0.01, 0.05, 0.1, 0.5, 1.0]

histogram_quantile(0.99, ...) with bucket [0.1, 0.5]:
  All requests 50-100ms fall in the 0.05-0.1 bucket.
  The 0.1-0.5 bucket: only requests 100-500ms.
  p99 estimated at: 0.1 + (0.99 - 0.95) / (1.0 - 0.95) × (0.5 - 0.1)
                  = 0.1 + 0.004/0.05 × 0.4
                  = 0.1 + 0.032 = 0.132 ← reasonable estimate
  
  But if p99 is actually 95ms, and the bucket boundary is at 100ms,
  Prometheus cannot express "95ms" — it only knows "in the 50-100ms bucket."
  
  Add bucket le="0.075" and le="0.09" to get finer granularity around your SLO.

Practical rule: Add bucket boundaries at multiples of your SLO thresholds.
  SLO: p99 < 200ms → add buckets at [0.1, 0.15, 0.2, 0.3, 0.5]
```

### The Observability vs. Monitoring Distinction

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Monitoring** — Watching known indicators with pre-set thresholds. It handles *known unknowns*: things you already know could go wrong (error rate too high). *(explained fully in "Importance" above)*

**Observability** — Having enough rich data to investigate *unknown unknowns*: problems you did not predict and so could not write a rule for. *(explained fully in "Importance" above)*
- *Analogy:* monitoring is a smoke alarm; observability is a detective with all the building's camera footage.

**Threshold** — A fixed limit that triggers an alert.

**Slice the data** — Break the numbers down by some attribute (by region, by machine, by user type) to compare groups.

**Pod / availability zone (AZ)** — A *pod* is a running unit in Kubernetes (see "3. Structured Logging" above). An *availability zone* is one separate data-centre building within a region (e.g. `us-east-1b`); zones fail independently, which is why you compare them.

**Tag / label (host, availability-zone)** — A name-and-value attached to data so it can be grouped.

**Isolate** — Narrow down to the specific piece that is behaving differently.

**`user_id` filter** — Looking only at the requests of one user to see whether a data problem affects them alone.

**User-agent** — A header telling the server which software made the request (a mobile app, a desktop browser). Splitting by it reveals problems peculiar to one kind of client.

**Code path** — The particular route the program's instructions follow for a given kind of request.

**Ad hoc exploration** — Asking a new question on the spot, not one planned in advance.

**`×` (3×)** — "Three times as many/as slow".
</details>

**Monitoring:** You know what questions you want to ask (known unknowns). You set thresholds. You get alerted when they breach.

**Observability:** You can answer questions you didn't know to ask before the system was built (unknown unknowns). You can slice data arbitrarily to discover why an unexpected behavior is happening.

```
Monitoring catches: "Error rate is > 1%" (known failure mode)

Observability enables: "Why are errors 3× higher on pods in us-east-1b?"
  → slice by host/availability-zone tag → isolate the pod
  "Why does user u789 experience errors but u123 doesn't?"
  → filter traces by user_id → find user-specific data issue
  "Why is p99 for mobile clients 3× worse than desktop?"
  → filter by user-agent → find mobile-specific code path

None of these questions could be pre-defined as monitoring thresholds.
They require the ability to explore data ad-hoc — that is observability.
```

### Distributed Tracing Performance Impact

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Overhead** — The extra cost (time, memory, network) paid for doing something additional. Tracing is useful but not free.

**Instrumentation** — Adding tracing code so a program reports spans. *(explained fully in "Learning Objectives" above)*

**CPU overhead (~1–3%)** — A small share of the processor's capacity is used to create spans, pass context and send data. "Per service" means for each service. *Note:* such numbers vary by language, library and workload; treat them as a rough order of magnitude, not a guarantee.

**Memory overhead** — Space used to hold spans before they are sent. `MB` = megabyte (a million bytes); `KB` = kilobyte (a thousand bytes). *In-flight* spans are those still running or waiting to be sent. A *buffer* is a temporary holding area.

**Network overhead** — Data sent over the network. The example: 100 requests/s × 1% sampled × 10 spans = 10 spans/s × 1 KB = 10 KB/s — negligible. At 100% sampling and 10,000 RPS: 100,000 spans/s × 1 KB ≈ 100 MB/s — heavy. *(sampling explained fully in "4. Distributed Tracing" above)*

**Export / batch export (async)** — *Export* = send out. *Batch* = in groups. *Asynchronous (async)* = done in the background without making the request wait.

**Background thread** — A separate worker inside the program doing jobs without holding up the main work. *(thread explained in "1. Metrics" above)*

**µs (microsecond)** — One millionth of a second (0.000001 s). Span creation costing ~0.5 µs is thousands of times smaller than a typical 12 ms request, hence "negligible".

**Negligible** — Too small to matter.
</details>

OpenTelemetry instrumentation adds overhead:
```
CPU overhead (auto-instrumentation):
  ~1-3% additional CPU per service (measured in Google's benchmarks)
  Span creation + context propagation + batch export

Memory overhead:
  In-memory span buffer: typically 2-10MB
  Span objects: ~1-5KB per span (in-flight)

Network overhead:
  At 1% sampling, 100 RPS, 10 spans/request:
  Export rate: 100 × 0.01 × 10 = 10 spans/second
  At 1KB/span: 10KB/s (negligible)
  
  At 100% sampling, 10,000 RPS:
  Export rate: 100,000 spans/second → 100MB/s (significant, use 1% sampling)

Latency overhead:
  Span creation: ~0.5µs
  Context propagation: ~0.1µs
  Batch export (async): 0µs (happens in background thread)
  Total: < 1µs per span (negligible for most services)
```

---

## Real-World Example

### How Honeycomb Changed Observability

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Honeycomb, Datadog, Lightstep, Grafana Cloud** — Companies that sell observability platforms (tools hosted for you). Honeycomb was an early champion of exploring data by any attribute.

**High-cardinality observability** — The ability to filter and group by attributes with a huge number of distinct values (user IDs, request IDs), which classic metrics systems cannot afford. *(cardinality explained fully in "2. Prometheus Architecture" above)*

**Structured event** — A single rich record per request containing every relevant fact. Honeycomb stores these "wide events" and answers questions by querying them.

**JSON event fields** — `planType` (the customer's subscription level, e.g. `enterprise`), `region`, `podName`, `dbQueryDuration` (milliseconds), `cacheHit` (whether the fast cache had the answer; `false` = no), `featureFlag.newCheckout` (see below). *(JSON explained fully in "3. Structured Logging" above)*

**Feature flag** — A switch in the code that turns a new feature on for some users and off for others without redeploying.
- *Example:* the new checkout page is shown only to 10% of users; the flag `newCheckout` records who got it.

**`GROUP BY ... HEATMAP`** — *GROUP BY* splits results into groups by the listed attributes (plan, region, flag). A *heatmap* is a coloured grid showing how many events fall at each combination, used here to see the spread of `dbQueryDuration`.

**Traditional monitoring vs this approach** — Classic metrics labels can't include `userId` (too many values), so you cannot drill down this way. Event-based observability lets you find that exactly one combination (enterprise × one availability zone × new checkout) causes the slowdown.

**Narrow fix** — A small, targeted correction instead of a broad change.
</details>

Honeycomb (and later DataDog, Lightstep, Grafana Cloud) popularized **high-cardinality observability** — the ability to filter, group, and query trace data by any attribute, not just pre-defined labels.

```
Traditional monitoring: "p99 latency is high"
  → Can't say which users, which pods, which DB queries

Honeycomb with structured events:
  Every request emits one event with all context:
  {
    "traceId": "abc123",
    "userId": "u789",
    "planType": "enterprise",
    "region": "us-east-1b",
    "podName": "payment-pod-xyz",
    "dbQueryDuration": 4200,
    "cacheHit": false,
    "featureFlag.newCheckout": true
  }

Query: "GROUP BY planType, region, featureFlag.newCheckout → HEATMAP of dbQueryDuration"
Result: "Enterprise users in us-east-1b with new checkout feature = 4,200ms. Others = 12ms."
  → New checkout feature has a slow DB query for enterprise users in one AZ.
  → Narrow fix: one feature flag, one region, one query to optimize.

This is impossible with traditional metrics (labels can't include userId or featureFlag).
This is observability: arbitrary exploration of any dimension.
```

---

## Failure Scenarios

### Scenario 1: Observability Blind Spot Causes 4-Hour Incident

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scenario** — A made-up (or typical) story used to illustrate a point.

**Blind spot** — A part of the system you cannot see into, so problems there go unnoticed.

**Service A calls Service B (via HTTP)** — One program sends a web request to another. *(HTTP explained fully in "2. Prometheus Architecture" above)*

**Error rate 0% / all green** — Dashboards show no failures.

**`success=false` in the JSON body** — The reply's *body* (its main content) says the operation failed, but the *HTTP status* (the code number) is `200 OK`, which normally means "worked". Programs and monitors that check only the status think everything is fine.

**Silent / dark failure** — A failure that produces no error message or alarm. The system looks healthy but gives wrong results.

**Business logic error vs technical error** — A business error is a failure of the product's rules (an order can't be placed); a technical error is a failure of the machinery (a crashed server).

**`business_operations_total{result="success|failure"}`** — A counter of *business* operations labelled by outcome. The `|` means "either of these values". *(counters and labels explained fully in "1. Metrics" above)*

**Assert** — To check that something is true and complain loudly if not: `if response.success == false → log ERROR, increment metric`. `==` compares two values for equality.

**Instrument the business outcome** — Measure whether the real goal happened (order placed), not just whether the technical call returned.
</details>

```
Service A calls Service B (via HTTP).
Service A's error rate: 0% (monitoring: all green)
Service B's error rate: 0% (monitoring: all green)
Users: reporting "orders not processing"

What's happening:
  Service A sends requests to B. B processes them but returns success=false in the JSON body.
  Service A logs the response, doesn't check success field, continues.
  HTTP status: 200 OK.
  No ERROR logged anywhere.
  No metric increment anywhere.

Invisible failure: Business logic error masked by HTTP success.

How to catch with proper observability:
  1. Instrument B to track: business_operations_total{result="success|failure"}
  2. Emit a structured log when success=false (WARN level with context)
  3. Assert in A: if response.success == false → log ERROR, increment metric

This is a "silent" or "dark" failure. The system appears healthy but
delivers wrong behavior. Only observable if you instrument the BUSINESS OUTCOME,
not just the HTTP layer.
```

### Scenario 2: Alert Fatigue Causing Missed P1

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alert fatigue** — When people receive so many alerts that they start ignoring them, including the important ones.
- *Analogy:* the boy who cried wolf.

**Oncall** — The engineer currently responsible for responding to emergencies out of hours. *(on-call explained in "2. Prometheus Architecture" above)*

**Response rate** — The share of alerts actually looked at (40% here).

**P1 / P3** — Priority levels. *P1* is the most urgent (core product down, wake someone now). *P3* is low urgency (look at it next working day).

**Severity classification** — Labelling every alert with how serious it is, so people can react proportionately.

**Implementation details vs user impact** — A *pod restart* is an internal event that users may never notice. *User impact* is what customers actually experience (errors, slowness). Alert on the second.

**Rate vs budget burn** — Alerting on a raw error percentage versus alerting on how fast the error budget is being used. *(error budget and burn rate explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Runbook** — A written guide of what to do when an alert fires. *(explained fully in "2. Prometheus Architecture" above)*

**PagerDuty / Slack routing** — Critical alerts phone the engineer; low-severity ones post to chat for later.

**Lost transactions ($500,000)** — Money that would have been earned from purchases that failed during the outage.

**Delete alerts that need no action** — The cure: keep only alerts a human must act on.
</details>

```
Company: 2,000 alerts configured across 50 services.
Alert triggers per day: ~200 alerts.
Oncall response rate: 40% (alert fatigue → many ignored).
One Tuesday: a real P1 (payment system down) fires.
Alert: buried in 200 other alerts. Seen 45 minutes later.
Cost: $500,000 in lost transactions.

Root causes:
  1. Alerts on implementation details (e.g., pod restarts) instead of user impact
  2. No severity classification → all 200 alerts look equally important
  3. No error budget awareness → alerting on rate, not budget burn
  4. No runbooks → oncall doesn't know what to do → ignores alerts

Fix:
  1. Delete alerts that don't require human action
  2. Route severity-critical (P1: SLO burn > 14.4×) to PagerDuty (wakes oncall)
  3. Route severity-warning (P3: slow burn) to Slack (review next business day)
  4. Add runbook links to every alert
  5. Review fired alerts weekly: if an alert hasn't led to action in 3 months → delete
```

---

## Performance Considerations

### Prometheus Storage

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Storage** — Space on disk for keeping data permanently.

**Sample** — One recorded value of a time series at one moment. *(see "2. Prometheus Architecture" above)*

**Bytes, MB, GB, TB** — Units of data size. 1 byte ≈ one character. 1 KB ≈ 1,000 bytes, 1 MB ≈ 1,000 KB, 1 GB ≈ 1,000 MB, 1 TB ≈ 1,000 GB.

**The calculation** — 1,000 time series × one sample every 15 s means 86,400 s ÷ 15 s = 5,760 samples per series per day. 1,000 × 5,760 = 5,760,000 samples/day. At 2 bytes each ≈ 11.5 MB/day. The text then scales by 100× (100,000 series → ~1.1 GB/day, ~33 GB/month) and by 10,000× (10 million series → ~110 GB/day — more precisely about 115 GB — and ~3.3 TB/month).

**Compressed with TSDB chunks** — The time-series database shrinks stored values by storing only small differences between neighbouring samples, achieving about 2 bytes each. *(TSDB explained fully in "2. Prometheus Architecture" above)*

**Single node** — One computer. Beyond that scale you need to spread storage over several.

**Retention** — How long data is kept before being deleted. Prometheus defaults to 15 days.

**Thanos** — A project that stores older Prometheus data in cheap *object storage* such as **S3** (Amazon's file-storage service) — "cold storage" means cheap, rarely read storage.

**Cortex** — A Prometheus-compatible system that supports many separate customers (*multi-tenant*) and long-term storage.

**VictoriaMetrics** — A more storage-efficient Prometheus-compatible database; the text says it handles up to about 100 million time series on a single machine.

**Cardinality (10 million series)** — Why the numbers explode: more distinct label combinations means more series. *(explained fully in "2. Prometheus Architecture" above)*

**SSD** — Solid-state drive: a fast disk with no moving parts.
</details>

```
Storage estimate: 2 bytes per sample (compressed with Prometheus TSDB chunks)
  1,000 time series × 1 sample/15s × 86,400s/day = 5,760,000 samples/day
  = 5,760,000 × 2 bytes = ~11 MB/day (incredibly cheap)

At 100,000 time series:
  = 1.1 GB/day → 33 GB/month (still manageable on a single node)
  
At 10,000,000 time series (high cardinality):
  = 110 GB/day → 3.3 TB/month → need Thanos, Cortex, or VictoriaMetrics

Retention: default 15 days. For long-term retention:
  Thanos: stores blocks in S3 (cheap cold storage)
  Cortex: multi-tenant Prometheus with long-term storage
  VictoriaMetrics: efficient single-node up to ~100M time series
```

### Log Ingestion Cost at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Ingestion** — Taking data in and storing it (here: log lines arriving at the log system).

**Volume estimation** — A back-of-the-envelope calculation: 100 pods × 1,000 lines/s × 500 bytes = 50,000,000 bytes/s = 50 MB/s. Over a day: 50 MB × 86,400 s ≈ 4.3 TB (terabytes, about a trillion bytes). *(pods explained fully in "3. Structured Logging" above)*

**Replica** — A copy of the data kept on another machine for safety. One replica doubles the storage, hence 8.6 TB/day.

**Full-text index** — Elasticsearch indexes the words of every log line so searches are quick, but the index itself takes space and CPU. *(index explained fully in "3. Structured Logging" above)*

**Loki: index labels only** — It stores log content as compressed chunks and indexes only labels. **gzip** is a common compression method that shrinks text greatly. The result: roughly 5–10× cheaper storage.

**Trade-off: slower queries** — Searching raw compressed text (like `grep` across files) is slower than looking up an index. It works well when you can first narrow by label (service name).
</details>

```
Volume estimation:
  100 pods × 1,000 log lines/sec × 500 bytes/line = 50 MB/s = 4.3 TB/day

Elasticsearch storage (with 1 replica): 4.3 TB × 2 = 8.6 TB/day

This is why Grafana Loki exists:
  Loki does NOT index log content, only labels
  Storage: raw logs compressed with gzip = ~0.5-1 TB/day (5-10× cheaper)
  Trade-off: queries are slower (grep over raw files, not index lookup)
  Suitable for: logs where you know which service emitted them (filter by label first)
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit costs you something else; there is no free lunch. The table lists decision / benefit / cost.

**Pull model** — Prometheus fetches metrics. Benefit: a missing reply proves the service is down. Cost: it must be allowed to reach every service (*firewall rules*, the network's allow/deny lists). *(explained fully in "2. Prometheus Architecture" above)*

**Sampling rate (100% vs 0.1%)** — The share of requests whose traces are kept. 100% = complete but expensive; 0.1% = cheap but you may miss rare problems. *(sampling explained fully in "4. Distributed Tracing" above)*

**Tail-based sampling** — Deciding after the request completes. Benefit: keep every interesting trace. Cost: a ~30 s *buffering delay* and a harder-to-run collector. *(explained fully in "4. Distributed Tracing" above)*

**Structured logging; marshaling** — *Marshaling* (also "serialising") is converting data in memory into text such as JSON. Slight CPU cost, more verbose output. *(structured logging explained fully in "3. Structured Logging" above)*

**High-cardinality metrics (labels)** — Many distinct label values; slices well but can exhaust memory (*OOM*) or slow queries. *(explained fully in "2. Prometheus Architecture" above)*

**Histogram over Summary** — Histogram can be combined across instances but needs buckets chosen up front. *(explained fully in "1. Metrics" above)*

**SLO-based alerting** — Fewer false alarms and awareness of the budget, but harder queries and the need to define SLOs first. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*
</details>

| Decision | Benefit | Cost |
|----------|---------|------|
| Prometheus pull model | Easy failure detection (missing scrape = down) | Prometheus must reach all targets (firewall rules) |
| High sampling rate (100%) | Complete trace data | Enormous storage cost, trace backend overload |
| Low sampling rate (0.1%) | Low cost | Miss rare errors and slow requests |
| Tail-based sampling | Keep all interesting traces | 30-second buffering delay, complex collector setup |
| Structured logging | Machine-parseable, filterable | More verbose, slight CPU overhead for marshaling |
| High-cardinality metrics (labels) | Slice data any way | Prometheus OOM, query timeouts |
| Histogram over Summary | Aggregatable across instances | Must pre-define buckets at instrumentation time |
| SLO-based alerting | Fewer false positives, budget awareness | More complex PromQL, requires SLO definition |

---

## Alternatives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Alternative** — Another tool you could choose instead.

**Open source vs commercial** — *Open source* software has publicly available code that anyone can use and modify, usually free (you run it yourself). *Commercial* products are sold, typically hosted for you, with support.

**Metrics collection** — *Prometheus* (explained fully in "Learning Objectives" above) and *VictoriaMetrics* (see "Prometheus Storage" above) are open source; *Datadog*, *New Relic* and *Dynatrace* are paid platforms that offer monitoring, tracing and more in one product.

**Long-term metrics** — *Thanos* and *Cortex* (see "Prometheus Storage" above), or paid *Grafana Cloud* / *Datadog*.

**Log aggregation** — *ELK/EFK* and *Grafana Loki* (explained fully in "3. Structured Logging" above) are open source; *Splunk* (powerful but costly), *Datadog Logs* and *Papertrail* (a simple hosted log service) are commercial.

**Distributed tracing** — *Jaeger*, *Zipkin* and *Grafana Tempo* (explained in "The Signal Flow in a Production System" above); *Honeycomb*, *Datadog APM* (Application Performance Monitoring) and *Lightstep* are commercial.

**Full observability stack** — The Grafana stack (Prometheus + Loki + Tempo) versus all-in-one commercial suites.

**Alerting** — *Alertmanager* (explained fully in "2. Prometheus Architecture" above) is open source; *PagerDuty* and *OpsGenie* are commercial services that route alerts to the on-call person's phone.
</details>

| Need | Open Source | Commercial |
|------|-------------|-----------|
| Metrics collection | Prometheus, Victoria Metrics | Datadog, New Relic, Dynatrace |
| Metrics long-term | Thanos, Cortex | Grafana Cloud, Datadog |
| Log aggregation | ELK/EFK, Grafana Loki | Splunk, Datadog Logs, Papertrail |
| Distributed tracing | Jaeger, Zipkin, Grafana Tempo | Honeycomb, Datadog APM, Lightstep |
| Full observability | Grafana Stack (Prometheus+Loki+Tempo) | Datadog, Honeycomb, New Relic |
| Alerting | Alertmanager | PagerDuty (alert routing), OpsGenie |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system used by real customers. *(explained fully in "Importance" above)*

**Business outcome vs technical metric** — A *business outcome* is the result the company cares about (an order completed). A *technical metric* measures machinery (CPU, status codes). An HTTP 200 is meaningless if the reply body says `success: false`.

**Counters like `orders_processed_total`** — Counters named after real business events. *(counters explained fully in "1. Metrics" above)*

**Correlate** — Link related data from different sources using shared IDs: `traceId` in logs, exemplars on metrics, and `orderId`/`userId` on spans. *(exemplar explained fully in "4. Distributed Tracing" above)*

**Log level in production** — DEBUG and TRACE are very chatty, generate huge volume and cost CPU (marshaling), so they are normally off. INFO records key business events. ERROR should raise alerts. *(levels explained fully in "3. Structured Logging" above)*

**Dynamic log-level adjustment** — Changing a running program's log level without restarting it. *Spring Boot Actuator* is a built-in management feature of Spring Boot that exposes such controls; *log4j2* is a Java logging library, and *JMX* (Java Management Extensions) is a Java feature for managing running programs.

**Alert on user impact** — Page only when users are hurt. A pod restarting or a pool being full is useful context but not an alert by itself.

**Game Day / chaos experiment** — A rehearsal where engineers deliberately break something in a controlled way (kill a pod, add 500 ms delay to a database) to verify that the alerts, traces and logs would reveal it. "Chaos engineering" is the practice of such deliberate fault injection.
- *Analogy:* a fire drill.
</details>

1. **Instrument business outcomes, not just technical metrics.** HTTP 200 status means nothing if the response contains `success: false`. Track: orders_processed_total, payments_succeeded_total, inventory_updated_total — the actual business operations, not the HTTP layer.
2. **Correlate metrics, logs, and traces via common IDs.** Every log line must carry `traceId`. Every metric exemplar should point to a traceId. Every trace span should carry the correlation IDs (orderId, userId). Without correlation, debugging requires manually guessing which log belongs to which trace.
3. **Set log levels correctly in production.** DEBUG and TRACE logs should be off in production (they generate enormous volume and consume CPU for marshaling). INFO should record business events. ERROR should fire alerts. Use dynamic log level adjustment (Spring Boot Actuator, log4j2 JMX) to enable DEBUG temporarily during incidents.
4. **Alert on user impact, not implementation details.** "Pod restarted" is noise. "Error budget burning at 14×" is signal. "DB connection pool exhausted" is useful context but not an alert by itself — is it causing user-facing errors? That's the real signal.
5. **Run regular Game Days (chaos experiments) and verify your observability catches them.** Kill a pod. Inject 500ms latency on a critical DB. Verify: the right alert fires in < 5 minutes. The trace shows the slow span. The log shows the error. If the observability doesn't catch a known failure mode, it won't catch an unknown one either.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**High-cardinality label values** — IDs unique per user/request (`userId`, `requestId`, `sessionId`) used as labels create one time series per value, exhausting memory. Use traces for per-user analysis. *(cardinality explained fully in "2. Prometheus Architecture" above)*

**Pre-aggregated counts** — Totals already combined before storing (e.g. "requests per path"), as opposed to one record per user.

**Sensitive data / PII** — *PII* (Personally Identifiable Information) is data that identifies a person: name, email, address, card number. Logging it creates security and legal risk.

**Credentials in logs** — Passwords and *JWT tokens* (JSON Web Tokens, digital passes proving who you are) must never be logged because anyone reading the logs could misuse them.

**Redact** — Replace with a placeholder: `user.password = [REDACTED]`.

**Compliance (PCI, GDPR)** — Legal/industry rules. *PCI DSS* governs credit-card data; *GDPR* is the EU's personal-data law.

**Threshold at 0% error rate** — Alerting on "any error at all". Every real system has some background errors, so this alerts constantly. Base alerts on the budget burn rate instead. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*
</details>

1. **Using high-cardinality values as Prometheus labels** (userId, requestId, sessionId). Each unique combination = a separate time series. 1 million users = 1 million time series per metric = Prometheus OOM. Use traces for high-cardinality queries; use pre-aggregated counts in metrics.
2. **Logging sensitive data** (passwords, PII, full credit card numbers, JWT tokens). Structured logs make it easy to accidentally log entire request/response bodies containing sensitive data. Always redact: `user.password = [REDACTED]`. Compliance (PCI, GDPR) requires this.
3. **Setting alert thresholds at 0%** error rate. "Any error = alert" causes constant alert fatigue. Every system has some background error rate. Set thresholds based on SLO burn rate, not zero-tolerance.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prometheus Summary vs Histogram** — A summary calculates percentiles inside each instance; you cannot combine ten instances' p99 values into a fleet p99. Histograms can be added. *(explained fully in "1. Metrics" above)*

**Fleet** — All the running copies of a service.

**Observability of the observability pipeline** — The monitoring tools themselves can fail silently, so monitor them: scrape failures (Prometheus cannot reach a target), log-collector drop rate (log lines thrown away), Jaeger ingestion rate (traces received per second), OTel Collector queue depth (spans waiting to be processed).

**Drop rate** — The share of data discarded because the system couldn't keep up.

**Queue depth** — How many items are waiting. *(explained fully in "1. Metrics" above)*

**Rare-event bias in sampling** — Random sampling keeps only a small share of rare problems. The text's example: 0.1% errors at 100 RPS = 0.1 errors/s = 6 per minute; at 1% sampling you keep 0.06 error traces per minute — about one every 17 minutes. Tail-based sampling avoids that by always keeping errors. *(sampling explained fully in "4. Distributed Tracing" above)*

**Alert-only observability** — Having alerts but no dashboards, no searchable logs, no traces: you know something is wrong but not why, so each incident requires manually searching log files (*log-grepping*).
</details>

1. **Using Prometheus Summary instead of Histogram for service latency.** Summaries cannot be aggregated across instances. If you have 10 pods each computing their own p99, you cannot combine them into a fleet-wide p99. Use histograms. The only valid use of Summary is when you have a single instance and need very accurate quantiles.
2. **Neglecting the observability of the observability pipeline itself.** If Prometheus is down, you can't see that it's down. If the log collector is dropping logs, you don't know. Monitor: Prometheus scrape failures, Fluentd/Fluent Bit drop rate, Jaeger ingestion rate, OTel Collector queue depth.
3. **Sampling without considering rare-event bias.** 1% sampling means 1 in 100 errors is recorded. At 100 RPS, you see 1 error trace per 100 errors. For debugging a 0.1% error rate: at 100 RPS = 6 errors/minute, sampled to 0.06 traces/minute. You might wait 17 minutes for a trace of the failing request. Use tail-based sampling to always capture errors.
4. **Alert-only observability** (no dashboards, no log exploration, no tracing). Alerts tell you something is wrong. They don't tell you why. An alert without the ability to drill into traces and logs means every incident requires log-grepping by hand.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design that does not prove a bug but suggests trouble, like a faint odour in a kitchen.

**`/metrics` endpoint** — The address where a service publishes its metrics. Without it Prometheus can't scrape the service, leaving a blind spot. *(explained fully in "2. Prometheus Architecture" above)*

**RED/USE signals** — The standard service and resource measurements. *(explained fully in "1. Metrics" above)*

**Noise flood** — So many low-value messages that real errors are hidden.

**Context propagation / `traceparent` header / orphan spans** — If a service fails to pass the trace header on, the next service starts a new trace and its spans become *orphans* (detached from their parent), breaking the story. *(explained fully in "4. Distributed Tracing" above)*

**Infra metrics vs business metrics** — Infrastructure metrics (CPU, memory) show the machines are fine; business metrics show whether orders and payments are succeeding.

**Runbook link** — A URL in the alert pointing to the instructions. *(runbook explained fully in "2. Prometheus Architecture" above)*

**Unlimited label cardinality** — Letting any value be a Prometheus label. *(explained fully in "2. Prometheus Architecture" above)*
</details>

- **Services with no `/metrics` endpoint** → can't measure their RED/USE signals → blind spots
- **All logs at INFO or DEBUG in production** → noise flood → real errors invisible
- **Traces without context propagation** (missing `traceparent` header) → traces break at service boundaries → orphan spans → unusable
- **Dashboards with only infra metrics (CPU, memory) but no business metrics** → you know the machine is healthy but not that the business is healthy
- **Alerts with no runbook link** → oncall sees alert, doesn't know what to do → slow response
- **Prometheus with unlimited label cardinality** → will OOM under load (user_ids, request_ids as labels)

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — One of the most senior engineers in a company, who sets technical direction and reviews designs across many teams.

**Forcing function** — Something that compels you to do a needed thing. Deciding what to observe forces you to define what "healthy" means.

**Operate (a system)** — Run it day to day: deploy, monitor, fix.

**Fail silently / HTTP 200 wrong answer** — A response that looks successful but is wrong. *(explained fully in "Scenario 1: Observability Blind Spot Causes 4-Hour Incident" above)*

**Cascading failure** — One failure spreading to others. *(explained fully in "Prerequisites" above)*

**SLO burn-rate alert** — An alert when the error budget is being used too fast. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Onboarding a new engineer / debugging without help** — Good logs, traces and runbooks let a newcomer solve incidents alone.

**Cost of observability** — Storage and processing are not free. The text's example: 50 TB/day × $0.03/GB = 50,000 GB × $0.03 = $1,500/day. *(Note: cloud storage such as S3 is usually priced per GB per month, so the real cost depends on how long you retain data.)* Controls: *retention policies* (delete after N days), sampling, and cheaper tools like Loki.

**Observability maturity model** — A ladder of stages from none (Level 0) to advanced (Level 5):
- Level 0: no instrumentation; engineers use **SSH** (a secure way to log in remotely to another computer) and `grep` through logs.
- Level 1: basic metrics.
- Level 2: RED + USE, structured logs, alerts.
- Level 3: distributed tracing, SLO alerting, error-budget dashboards.
- Level 4: business metrics, exemplars, tail-based sampling, Game Days.
- Level 5: high-cardinality event-based observability where you can slice by any attribute.

**Microservices architecture** — A design where a product is built from many small services (see "Learning Objectives" above).
</details>

Observability is a forcing function for good architecture. A system that is hard to observe is usually hard to understand, hard to debug, and hard to operate. The act of designing observability — what metrics matter, what log events are meaningful, what should trigger an alert — forces clarity about what the system is supposed to do and what "healthy" means.

**What Principal Engineers ask when reviewing observability:**

1. **If this service has a bug that causes 5% of orders to fail silently (HTTP 200, wrong answer), how long until we know?** If the answer is "weeks" (because users report it), the observability is insufficient. It should be "minutes" (because business metrics alert on `orders_failed_total`).

2. **If a cascading failure starts at this service, will we see it in time to intervene?** The SLO burn rate alert should fire within 2–5 minutes of a significant degradation. If it takes 30 minutes, the cascade has already spread.

3. **Can a new engineer debug a production incident in this service without help?** The logs must have enough context (traceId, relevant business IDs, error detail). The traces must connect across services. The runbooks must explain what to do when each alert fires.

4. **What is the cost of the observability infrastructure vs the value?** At 50 TB/day of logs at $0.03/GB on S3 = $1,500/day. Is that justified? Set retention policies. Sample traces. Use Loki instead of Elasticsearch. Observability has real cost.

**The observability maturity model:**
```
Level 0: No instrumentation. Debugging = SSH to pod, grep logs.
Level 1: Basic metrics (CPU, memory, error rate). No tracing.
Level 2: RED + USE metrics, structured logs, basic alerting.
Level 3: Distributed tracing, SLO-based alerting, error budget dashboards.
Level 4: Business metrics, exemplars, tail-based sampling, Game Days to validate.
Level 5: High-cardinality event-based observability (Honeycomb model).
         Arbitrary slice/dice of any attribute. Unknown unknowns discoverable.
```

Most production systems are at Level 2. Level 3 is the target for any serious microservices architecture. Level 4 is where Principal Engineers operate.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting where senior engineers examine a design and ask probing questions to find weaknesses before it is built or released.

**Specific users who experienced errors** — Needs request-level data (logs or traces), not just aggregate metrics.

**RED metrics** — Request rate, error rate, duration histogram. **USE metrics** — Utilization, saturation, errors. *(both explained fully in "1. Metrics" above)*

**Connection pool saturation** — All connections busy with others waiting. *(explained fully in "Why This Matters" above)*

**Structured logs (JSON) with traceId/spanId** — *(explained fully in "3. Structured Logging" above)*

**Context propagation across HTTP, Kafka, gRPC** — The trace ID must be carried across each kind of communication channel, not just web calls. *(explained fully in "4. Distributed Tracing" above)*

**SLOs and burn-rate alerts for every user-facing service** — *User-facing* means directly used by customers. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Trace sampling rate / error traces always sampled** — Is the percentage kept sensible, and are failed requests guaranteed to be kept? *(explained fully in "4. Distributed Tracing" above)*

**Metric → trace → log in 60 seconds** — A test of whether the three data types are linked through shared IDs and exemplars.

**Business outcome metrics** — Orders processed, payments succeeded. *(explained fully in "Production Considerations" above)*

**Game Day** — A deliberate failure rehearsal. *(explained fully in "Production Considerations" above)*
</details>

1. Can you answer the following in under 5 minutes: "Which specific users experienced errors in the last hour, and what did they have in common?"
2. Does every service expose RED metrics (request rate, error rate, duration histogram)?
3. Does every service expose USE metrics (CPU/memory utilization, connection pool saturation)?
4. Are logs structured (JSON)? Do they include traceId and spanId?
5. Is distributed tracing configured with context propagation across all service boundaries (HTTP, Kafka, gRPC)?
6. Are SLOs defined for every user-facing service? Are burn rate alerts configured?
7. What is the trace sampling rate? Does it ensure error traces are always sampled?
8. Can you go from a metric alert to the specific trace and then to the specific log lines within 60 seconds?
9. Are business outcome metrics tracked (orders processed, payments succeeded) — not just technical metrics?
10. When was the last Game Day where you validated that observability correctly diagnosed a simulated failure?

---

## Visual / Animation Specification

### Animation 1: Metrics → Traces → Logs Drill-Down

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written storyboard describing how an animated teaching video or interactive graphic should look. Nothing here is code; it is a plan for a designer.

**Frame** — One still picture in the sequence, like a page of a flip-book.

**Grafana dashboard / line chart** — A web page of charts (see "The Signal Flow in a Production System" above). A line chart plots a value up the side against time along the bottom.

**p99 latency** — The time that 99% of requests beat; the slowest 1% are slower. *(explained fully in "The Three Pillars and Their Relationships" above)* "~12 ms" is the normal value; "4,200 ms" is 4.2 seconds.

**Spike / threshold line** — A sudden jump on the chart and a horizontal red line marking the danger level. When the value crosses it, the alert fires (the *bell icon* flashes).

**Query traces for that time window** — Clicking the spike asks the trace tool for traces recorded in those minutes.

**Waterfall trace view** — Bars cascading down a timeline, one per span. *(explained fully in "4. Distributed Tracing" above)* `API GW` = API Gateway, `payment-svc` = payment service, DB span = the database call.

**Span tags / `db.statement`, `db.rows_examined`, `db.index_used`** — Facts attached to the span: the SQL text, how many rows the database had to read (2,400,000), and whether an index was used (`false`). *(SQL and index explained fully in "7. The Observability Stack in Practice" above)*

**Seq scan** — The database reading the whole table row by row. *(explained fully in "7. The Observability Stack in Practice" above)*

**View logs for this trace** — A button that filters logs to the `traceId` so you see only that request's log lines. *(traceId explained fully in "4. Distributed Tracing" above)*

**WARN log "Slow query: 4183ms, no index on user_id column"** — A warning-level entry reporting a slow database query. *(log levels explained fully in "3. Structured Logging" above)*

**Caption** — The text shown beneath the animation: the point is the speed of getting from alert to root cause.
</details>

**Frame 1:** Grafana dashboard. Line chart: p99 latency for payment-service. Normal (~12ms). Then at T=14:32, spike: 4,200ms. Red threshold line crossed. Alert fires (bell icon flashes).

**Frame 2:** Click on the spike → query traces for that time window. List of traces appears. One trace highlighted in red (has ERROR spans). Click it.

**Frame 3:** Waterfall trace view expands: API GW (2ms) → payment-svc (4,190ms) → DB span (4,180ms, red). DB span label: "SELECT orders WHERE user_id=?". Duration: 4,180ms.

**Frame 4:** Click DB span → right panel shows span tags: `db.statement`, `db.rows_examined: 2,400,000`, `db.index_used: false`. "SEQ SCAN" highlighted.

**Frame 5:** Click "View logs for this trace." Log lines filter to traceId=abc123. One WARN log: "Slow query: 4183ms, no index on user_id column."

**Caption:** "Alert to root cause: 3 minutes. Metrics → Traces → Logs → Fix."

### Animation 2: Error Budget Burn Rate

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Error budget** — The amount of failure the SLO allows over a period. Think of it as a fuel tank that slowly empties as errors happen. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Circular gauge** — A round dial, like a car's fuel meter, showing the share of budget remaining (100% full, 0% empty).

**Depletes** — Slowly runs down. A calm green gauge means a normal, healthy pace.

**Burn rate indicator "14.4×"** — Shows the budget is being consumed 14.4 times faster than the "exactly on target" pace. *(burn rate explained fully in "6. SLIs, SLOs, and SLAs" above)* *(Note: this animation shows the gauge falling 25 percentage points in five minutes, which would actually be a far faster burn than 14.4×; treat the numbers as illustrative.)*

**PagerDuty notification** — A phone alert to the on-call engineer. *(explained fully in "2. Prometheus Architecture" above)*

**Incident resolved / stabilizes** — The problem is fixed and the gauge stops falling; burn rate returns to 1×, the normal pace.

**Month ends / "45% budget remaining"** — Of the allowed failure, 55% was used; the unused 45% means there was room to spare, so the team may ship riskier changes next month. *(SLO maintained = the target was met)*
</details>

**Circular gauge (like a fuel tank) labeled "Error Budget — January."**

**Days 1-20:** Budget slowly depletes: 100% → 85%. Calm, green gauge.

**Day 21, 14:32:** Spike. Gauge drops rapidly: 85% → 60% in 5 minutes. Burn rate indicator: "14.4×!" Red flashing. PagerDuty notification pops up.

**Day 21, 14:37:** Incident resolved. Gauge stabilizes at 60%. Burn rate drops to 1×.

**Day 21-31:** Gauge slowly depletes: 60% → 55%. Month ends.

**Caption:** "30 days. 45% budget remaining. Next month: more room to experiment. SLO maintained."

---

## Hands-On Tutorial

### Setting Up a Basic Observability Stack

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Docker / Docker Compose** — *Docker* packages a program with everything it needs into a *container* so it runs the same anywhere. *Docker Compose* starts several containers together from one file (here Prometheus, Grafana and a sample service).

**`prometheus.yml` (YAML config)** — Prometheus's settings file, written in YAML (indentation-based `key: value` format; a `-` starts a list item). *(YAML explained fully in "2. Prometheus Architecture" above)*
- `global: scrape_interval: 15s` — fetch metrics every 15 seconds.
- `scrape_configs:` — the list of things to scrape. `job_name: 'payment-service'` is a label for the group.
- `static_configs: targets: ['payment-service:8080']` — a fixed list of addresses (`host:port`): the machine named `payment-service`, port 8080.
- `metrics_path: '/actuator/prometheus'` — the address path where Spring Boot offers metrics.

**Spring Boot / Actuator** — Spring Boot is a Java framework; its *Actuator* adds built-in management and metrics endpoints.

**`pom.xml` / `<dependency>`** — A *dependency* is an outside code library your project uses. `pom.xml` is the project file for *Maven*, a Java build tool that downloads such libraries. `groupId` and `artifactId` are the library's publisher and name. XML is a tag-based text format (`<tag>value</tag>`).

**Micrometer** — A Java library for recording metrics. `micrometer-registry-prometheus` makes it publish them in Prometheus format. It automatically counts HTTP requests and times them, giving `http_server_requests_seconds_count`, `_sum` and `_bucket` series (rate and errors from the count, duration from the histogram buckets). *(RED, counters, histograms explained fully in "1. Metrics" above)*

**Java code walk-through (custom business metric)**
- `//` — a comment.
- `@Service public class PaymentService` — a class marked as a Spring service. *(class and annotation explained fully in "4. Distributed Tracing" above)*
- `private final Counter paymentsProcessed;` — fields holding two counters; `private final` = internal and never reassigned.
- `public PaymentService(MeterRegistry registry) { ... }` — a *constructor*: special code that runs when the object is created. It receives the `MeterRegistry` (the place metrics are registered).
- `this.paymentsProcessed = Counter.builder("payments.processed.total")` — creates a counter with that name and stores it in the field; `this` refers to the object itself.
- `.description("...")`, `.tag("reason", "db_timeout")`, `.register(registry)` — chained steps: add a description, add a label (reason = db_timeout), and register it.
- *Note:* Micrometer would export `payments.processed.total` as `payments_processed_total` (dots become underscores in Prometheus).

**Grafana panel expressions** — A *panel* is one chart. `expr:` is the PromQL formula it plots: request rate, error rate (5xx ÷ all) and p99 duration. `job="payment-service"` selects the scrape job. `|` after `expr:` allows several lines. *(PromQL explained fully in "1. Metrics" above)*

**OpenTelemetry auto-instrumentation command**
- `java -javaagent:opentelemetry-javaagent.jar ... -jar payment-service.jar` — start the Java program (`-jar` = run this packaged file) with the OTel agent attached. *(Java agent explained fully in "4. Distributed Tracing" above)*
- `\` at the end of a line — continues the command on the next line.
- `-Dotel.service.name=payment-service` — `-D` sets a *system property* (a named setting) for the program: here the service's name in traces.
- `-Dotel.exporter.otlp.endpoint=http://otel-collector:4317` — where to send telemetry (the collector, port 4317).
- `-Dotel.traces.sampler=parentbased_traceidratio` and `-Dotel.traces.sampler.arg=0.01` — keep 1% of traces, but if a parent span says "sampled" follow it (consistent whole traces). *(sampling explained fully in "4. Distributed Tracing" above)*
- The `#` comments list what is traced: *Spring MVC* (Spring's web layer), *JDBC* (database calls), Kafka producer/consumer, and *gRPC/RPC* (*Remote Procedure Call*: calling a function on another machine). All propagate the W3C `traceparent` header.
</details>

```bash
# Docker compose: Prometheus + Grafana + sample service

# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'payment-service'
    static_configs:
      - targets: ['payment-service:8080']
    metrics_path: '/actuator/prometheus'  # Spring Boot
```

```java
// Spring Boot: expose RED metrics automatically
// pom.xml:
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>

// Micrometer auto-instruments:
// http_server_requests_seconds_count{method, uri, status} (rate → R and E)
// http_server_requests_seconds_sum and _bucket (histogram → D)

// Custom business metric:
@Service
public class PaymentService {
    private final Counter paymentsProcessed;
    private final Counter paymentsFailed;
    
    public PaymentService(MeterRegistry registry) {
        this.paymentsProcessed = Counter.builder("payments.processed.total")
            .description("Total payments successfully processed")
            .register(registry);
        this.paymentsFailed = Counter.builder("payments.failed.total")
            .tag("reason", "db_timeout")
            .description("Total payment failures")
            .register(registry);
    }
}
```

```yaml
# Grafana dashboard JSON snippet for RED dashboard:
# Rate panel:
expr: rate(http_server_requests_seconds_count{job="payment-service"}[5m])

# Error rate panel:
expr: |
  rate(http_server_requests_seconds_count{job="payment-service",status=~"5.."}[5m])
  / rate(http_server_requests_seconds_count{job="payment-service"}[5m])

# p99 Duration panel:
expr: |
  histogram_quantile(0.99,
    rate(http_server_requests_seconds_bucket{job="payment-service"}[5m]))
```

```bash
# OpenTelemetry auto-instrumentation for Java:
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.service.name=payment-service \
  -Dotel.exporter.otlp.endpoint=http://otel-collector:4317 \
  -Dotel.traces.sampler=parentbased_traceidratio \
  -Dotel.traces.sampler.arg=0.01 \
  -jar payment-service.jar

# This auto-instruments:
# - Spring MVC (HTTP spans)
# - JDBC (DB query spans)  
# - Kafka producer/consumer (message spans)
# - gRPC calls (RPC spans)
# All with context propagation via W3C traceparent headers
```

---

## Failure Injection Lab

### Lab: Validate Observability Catches a Real Failure

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Lab** — A hands-on practical exercise.

**Failure injection** — Deliberately causing a controlled fault to test that your tools notice it. *(Game Day explained fully in "Production Considerations" above)*

**Deploy** — Put the program onto servers so it runs.

**Baseline** — The healthy "before" measurements to compare against: p99 ≈ 12 ms (the ≈ sign means "approximately") and error rate ≈ 0%.

**Inject / simulate** — Add the fault on purpose; here, a 5-second delay in the database.

**PostgreSQL** — A popular free database. A *function* is a stored routine in the database.

**SQL code walk-through**
- `-- ...` — a comment in SQL.
- `CREATE OR REPLACE FUNCTION get_user_orders(uid uuid)` — define (or redefine) a function that takes one input `uid` of type `uuid` (a universally unique ID such as a user's identifier).
- `RETURNS TABLE(...)` — the function returns rows; `...` stands for the column list that the text leaves out. *(Note: it is a sketch; to run it you must list real columns.)*
- `AS $$ ... $$` — the body is wrapped in `$$` markers. `BEGIN ... END;` marks the body.
- `PERFORM pg_sleep(5);` — run `pg_sleep`, which just waits 5 seconds (the injected fault).
- `RETURN QUERY SELECT * FROM orders WHERE user_id = uid;` — return all matching order rows.
- `LANGUAGE plpgsql;` — written in PL/pgSQL, PostgreSQL's built-in procedural language.
- `DROP FUNCTION get_user_orders` — deletes it, ending the experiment.

**Observe metrics / alert / trace / logs** — The steps follow the drill-down: p99 jumps to 5,000 ms and errors to 40% (requests exceed a 3 s *timeout*, so some fail); the burn-rate alert should fire within 2 minutes; in Jaeger filter for duration > 1 s and status = ERROR; in Loki or Kibana search the `traceId`. *(all explained fully in "4. Distributed Tracing", "3. Structured Logging" and "6. SLIs, SLOs, and SLAs" above)*

**Assessment** — Judge honestly: did the alert come within 5 minutes? did the trace show the slow span? did the log have enough context? Fix any gap you find.
</details>

1. **Setup:** Deploy payment-service with Prometheus, Grafana, Jaeger, and structured logging.
2. **Baseline:** Record normal RED metrics (p99 ≈ 12ms, error rate ≈ 0%).
3. **Inject:** Add `SLEEP 5` to the DB query used by payment-service (simulate slow DB):
   ```sql
   -- In PostgreSQL: use pg_sleep in a function the service calls
   CREATE OR REPLACE FUNCTION get_user_orders(uid uuid)
   RETURNS TABLE(...) AS $$
   BEGIN
     PERFORM pg_sleep(5);  -- inject 5-second delay
     RETURN QUERY SELECT * FROM orders WHERE user_id = uid;
   END;
   $$ LANGUAGE plpgsql;
   ```
4. **Observe metrics:** p99 latency: 12ms → 5,000ms. Error rate: 0% → 40% (timeout at 3s).
5. **Observe alert:** SLO burn rate alert fires within 2 minutes.
6. **Find trace:** In Jaeger, filter for duration > 1s, status = ERROR. Find the DB span: 5,000ms, tagged with the slow query.
7. **Find logs:** In Loki/Kibana, filter by traceId from the slow trace. Find the WARN/ERROR log with durationMs=5000.
8. **Remove injection:** `DROP FUNCTION get_user_orders`. Verify system recovers. Metrics normalize. Alert resolves.
9. **Assessment:** Did the alert fire within 5 minutes? Did the trace show the slow span? Did the log have enough context? If not: fix the gap.

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question for you to try, with answers later in "Solutions".

**Conceptual / Architecture / Quantitative** — Three categories: understanding ideas, designing systems, and working out numbers.

**Counter, Gauge, Histogram, Summary** — The four Prometheus metric types. *(explained fully in "1. Metrics — The Aggregate View" above)*

**Aggregated across instances** — Combined from several running copies. *(explained fully in "1. Metrics" above)*

**Observability vs monitoring** — *(explained fully in "Importance" above and "The Observability vs. Monitoring Distinction" above)*

**Tail-based vs head-based sampling** — Deciding to keep a trace after vs before the request runs. *(explained fully in "4. Distributed Tracing" above)*

**Error budget; SLO 99.9% with 1,000 RPS** — Budget = failures allowed. At 1,000 requests per second, how many may fail in a day? *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Microservice** — A small single-purpose service. *(explained fully in "Learning Objectives" above)*

**Metrics, log fields, trace attributes** — The three types of data you must plan for a new service.

**Alert fatigue; 2,000 alerts** — So many alerts that people ignore them. *(explained fully in "Scenario 2: Alert Fatigue Causing Missed P1" above)*

**Intermittent issue** — A problem that happens only "sometimes", so it is hard to catch.

**99.95% availability** — Allows 0.05% of requests to fail.

**Outage** — A period when the service is down. *"100% error rate"* means every request fails.

**Time series count and daily storage** — Prometheus must keep one sample every 15 s for each unique series (50 metrics × 10 services × 500 label combinations = 250,000 series). *(explained fully in "Prometheus Storage" above)*
</details>

**Conceptual:**
1. Explain the difference between a Counter, Gauge, and Histogram in Prometheus. When would you use each?
2. Why can't Prometheus Summaries be aggregated across multiple instances? What should you use instead?
3. What is the difference between observability and monitoring? Give an example of a failure that monitoring catches and one that only observability enables you to diagnose.
4. What is tail-based sampling? What are its advantages over head-based sampling?
5. Explain the error budget concept. A service has an SLO of 99.9%. It has 1,000 RPS. How many errors per day is it allowed to have?

**Architecture:**
6. You are designing a new microservice. List the specific metrics, log fields, and trace attributes you would instrument. Justify each choice.
7. Your team has 2,000 Prometheus alerts configured. Oncall engineers acknowledge them without reading them (alert fatigue). Design a process to reduce alerts to fewer than 20 meaningful ones.
8. A customer reports that their orders take 10 seconds to process "sometimes." How would you use metrics, logs, and traces to isolate this intermittent issue?

**Quantitative:**
9. A service has an SLO of 99.95% availability, 1,000 RPS, running for 30 days. It experiences a 5-minute outage (100% error rate). What percentage of the monthly error budget was consumed by this one incident?
10. Your Prometheus has 50 metrics × 10 services × 500 unique label combinations = 250,000 time series. At 2 bytes/sample, 1 sample/15 seconds, what is the daily storage consumption? Monthly?

---

## Solutions

### Exercise 5

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Monthly error budget** — With a 99.9% SLO, 1 − 0.999 = 0.001 = 0.1% of requests may fail. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Arithmetic notation** — `×` multiplies; `=` shows the result; `**bold**` just highlights the final answer.

**Total requests** — 1,000 requests/s × 86,400 seconds/day × 30 days = 2,592,000,000 (2.592 billion).

**Allowed failures** — 0.001 × 2,592,000,000 = 2,592,000 per month, which is 86,400 per day (÷ 30). *(This is the correct figure; the earlier overview text's per-day and per-hour numbers contain slips, as noted in "6. SLIs, SLOs, and SLAs" above.)*

**RPS** — Requests per second.
</details>

Monthly error budget = 1 - SLO = 0.001 = 0.1% of requests.
Total monthly requests = 1,000 RPS × 86,400 s/day × 30 days = 2,592,000,000.
Allowed failures = 0.001 × 2,592,000,000 = **2,592,000 failures per month** = **86,400 per day**.

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**SLO 99.95%** — Allows 100 − 99.95 = 0.05% = 0.0005 of requests to fail. *(SLO explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Outage at 100% error rate** — Every request fails for the duration. 5 minutes = 300 seconds; 1,000 requests/s × 300 s = 300,000 errors.

**Monthly budget** — 0.0005 × 2,592,000,000 total monthly requests = 1,296,000 allowed errors.

**Budget consumed** — 300,000 ÷ 1,296,000 ≈ 0.231 = 23.1%. So this single 5-minute incident used nearly a quarter of the month's allowance, leaving 76.9%.

**Notable event** — Worth noticing and investigating even though the SLO is still met.
</details>

Outage: 5 minutes at 100% error rate, 1,000 RPS.
Errors during outage = 1,000 × 300 seconds = **300,000 errors**.
Monthly budget (99.95% SLO) = 0.0005 × 2,592,000,000 = **1,296,000 allowed errors**.
Budget consumed = 300,000 / 1,296,000 = **23.1%** of monthly budget in 5 minutes.
Remaining budget: 76.9% (still well within SLO for the month, but a notable event).

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Time series / samples per day** — A *series* is one tracked measurement; a *sample* is a single value of it. One sample every 15 s means 86,400 ÷ 15 = 5,760 samples per series per day. For 250,000 series: 250,000 × 5,760 = 1,440,000,000 samples/day (1.44 billion). *(explained fully in "Prometheus Storage" above)*

**Storage** — At 2 bytes per sample: 1.44 billion × 2 = 2.88 billion bytes = 2.88 GB/day (GB = gigabyte, a billion bytes). Over 30 days = 86.4 GB.

**Single Prometheus node with a 512 GB SSD** — One machine with a 512-gigabyte solid-state disk can hold that comfortably (about 17% of the disk). *(SSD explained fully in "Prometheus Storage" above)* The text's "monthly" assumes only 30 days of data and ignores the 15-day default retention, which would make it even smaller.
</details>

Samples per day = 250,000 time series × (86,400s / 15s per sample) = 250,000 × 5,760 = 1,440,000,000 samples/day.
Storage = 1,440,000,000 × 2 bytes = **2.88 GB/day**.
Monthly = 2.88 × 30 = **86.4 GB/month** (easily fits on a single Prometheus node with a 512GB SSD).

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Typical questions asked in a job interview for a software-engineering role. They are grouped by level: Beginner, Senior, Staff, Principal.

**Three pillars of observability** — Metrics, logs and traces. *(explained fully in "Learning Objectives" above)*

**Metric vs log** — A metric is a number measured over time (cheap, aggregated); a log is a record of an individual event (detailed). *(explained fully in "Learning Objectives" above)*

**Distributed trace** — The journey of one request through many services; it solves the problem of "where did the time go across services?". *(explained fully in "4. Distributed Tracing" above)*
</details>

- What are the three pillars of observability?
- What is the difference between a metric and a log?
- What is a distributed trace? What problem does it solve?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An engineer with several years of experience who designs features independently.

**RED method** — Rate, Errors, Duration for each service. *(explained fully in "1. Metrics" above)*

**Prometheus Histogram vs Summary** — Histogram: buckets, combinable across instances. Summary: percentiles computed locally, not combinable. *(explained fully in "1. Metrics" above)*

**SLO and error budget; burn rate alerting** — Target, allowed failure, and alerting on how fast it is used. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Context propagation** — Passing the trace ID along each call so a trace can cross service boundaries. *(explained fully in "4. Distributed Tracing" above)*
</details>

- Explain the RED method. What metrics does it require for each service?
- What is the difference between a Prometheus Histogram and Summary? When should you use each?
- What is an SLO and an error budget? How does burn rate alerting work?
- What is context propagation in distributed tracing? How does a trace cross service boundaries?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A level above senior: leads technical work across several teams.

**Error rate 0% but users report failures** — The silent-failure case: the technical layer shows success while the business operation failed. Answer: instrument business outcomes. *(explained fully in "Scenario 1: Observability Blind Spot Causes 4-Hour Incident" above)*

**Platform / standardize** — A shared base used by all teams. To *standardize* is to agree on one common set of metrics, log fields, trace attributes and alerts everywhere.

**Monitoring vs observability** — *(explained fully in "Importance" above and "The Observability vs. Monitoring Distinction" above)*

**Tail-based sampling at 1% volume** — Keep every error trace (and slow ones) while dropping most successful ones so the total is about 1% of all traces. *(explained fully in "4. Distributed Tracing" above)*
</details>

- How would you diagnose a production incident where a service's error rate is 0% but users are reporting failed operations?
- Design the observability strategy for a new microservices platform: which metrics, log fields, trace attributes, and alerts would you standardize?
- Explain the difference between monitoring and observability. Give an example of a production failure that monitoring would miss but proper observability would catch.
- What is tail-based sampling? How do you ensure that all error traces are captured while keeping overall trace volume at 1%?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — A very senior engineer who shapes technology decisions for the whole organisation. *(explained fully in "Principal Engineer Perspective" above)*

**Alert rationalization** — Pruning and organising alerts so only meaningful ones remain. *(alert fatigue explained fully in "Scenario 2: Alert Fatigue Causing Missed P1" above)*

**Classify severity** — Mark each alert as critical, warning or informational so response is proportionate.

**Enterprise customers / `eu-west-1` / Tuesdays 2–4 AM** — *Enterprise* customers are large paying business accounts; `eu-west-1` is Amazon's Ireland region; the narrow time window shows how precise the investigation must be. It illustrates the need for high-cardinality data. *(high-cardinality observability explained fully in "How Honeycomb Changed Observability" above)*

**500-service platform, 50,000 RPS** — A big system: 500 separate services handling fifty thousand requests every second.

**30-day trace retention** — Traces must be kept for 30 days before deletion. *(retention explained fully in "Prometheus Storage" above)*

**$50,000/month budget** — A cost limit; you must compare open-source tools (cheap licences, you run them) with commercial ones (paid, managed). *(open source vs commercial explained fully in "Alternatives" above)*
</details>

- You have joined a company where on-call engineers are burned out from 200 daily alerts. Design a complete alert rationalization strategy — what alerts to keep, what to delete, how to classify severity, and how to set SLO-based burn rate alerts.
- A service exhibits a 0.1% error rate only for enterprise customers in eu-west-1 on Tuesdays between 2-4 AM. Walk through exactly how you would use metrics, logs, and traces to isolate this issue — including what specific queries you would run.
- Design an observability stack for a 500-service microservices platform with 50,000 RPS, 30-day trace retention requirements, and a $50,000/month budget. Compare open-source vs commercial options.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the chapter's key points.

**Metrics (Prometheus)** — Aggregated numbers over time. Counter = only up (rates), Gauge = up and down (current values), Histogram = distribution of values (latency). RED (Rate/Errors/Duration) for services; USE (Utilization/Saturation/Errors) for resources. Avoid *high-cardinality* labels (too many distinct values). *(explained fully in "1. Metrics" and "2. Prometheus Architecture" above)*

**Logs (EFK/Loki)** — One record per event, structured as JSON with consistent fields (`traceId`, `spanId`, `service`, `version`). *Log levels* used correctly, and ERROR is not for every exception. *EFK* = Elasticsearch + Fluentd + Kibana. *(explained fully in "3. Structured Logging" above)*

**Distributed tracing (Jaeger/Tempo + OTel)** — The journey of one request; spans carry `parentSpanId` to show causality; context travels in W3C `traceparent` headers; head-based sampling saves cost; tail-based sampling guarantees errors are captured. *(explained fully in "4. Distributed Tracing" above)*

**Exemplars** — A histogram bucket annotated with the trace ID of a real example, bridging metrics and traces. *(explained fully in "4. Distributed Tracing" above)*

**SLIs/SLOs/Error budgets; burn-rate alerting** — Measure health, set targets, allow a budget of failure, and alert on the rate at which the budget burns using multiple time windows. It replaces threshold alerting, so there are fewer false positives and sustained problems are detected sooner. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Drill-down flow** — Alert on a metric → find slow spans in traces → read the logs of that trace → root cause. This loop turns hours of searching into minutes.
</details>

Observability is the engineering discipline that makes distributed systems understandable and debuggable:

- **Metrics (Prometheus):** Aggregated numeric measurements — cheap, queryable, alertable. Use Counter (rates), Gauge (current values), Histogram (latency distributions). Instrument with RED (Rate/Errors/Duration for services) and USE (Utilization/Saturation/Errors for resources). Avoid high-cardinality labels.

- **Logs (EFK/Loki):** Per-event records — structured JSON with consistent fields including traceId, spanId, service, version. Log levels used correctly (ERROR ≠ every exception). Correlated with traces via traceId.

- **Distributed Tracing (Jaeger/Tempo + OTel):** The journey of one request across all services. Spans carry parentSpanId for causality. Context propagated via W3C traceparent headers. Head-based sampling for cost efficiency, tail-based sampling to always capture errors.

- **Exemplars:** The bridge from metrics to traces — a histogram bucket annotated with a traceId from a specific sample.

- **SLIs/SLOs/Error Budgets:** Quantify service health. Burn rate alerting (multi-window, multi-burn-rate) replaces threshold alerting — fewer false positives, faster detection of sustained burns.

- **The drill-down flow:** Metric alert fires → trace shows which span is slow → log shows what happened → root cause identified. This is the loop that makes incident response minutes rather than hours.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**✅ (check mark)** — A tick showing each item is something you should be able to explain after the chapter. Use it as a self-test.

**What each pillar uniquely provides** — Metrics: *that* something is wrong; logs: *what* happened; traces: *where*. *(explained fully in "The Three Pillars and Their Relationships" above)*

**Why user IDs must not be labels** — Each unique value creates a new time series, causing memory exhaustion. *(explained fully in "2. Prometheus Architecture" above)*

**Why Histograms, not Summaries, for multi-instance percentiles** — Histogram counts can be added across instances; summary percentiles cannot. *(explained fully in "1. Metrics" above)*

**How trace context crosses service boundaries** — By carrying `traceparent` in headers on every call. *(explained fully in "4. Distributed Tracing" above)*

**Error budget and burn-rate alerting** — Allowed failure and how fast it is consumed. *(explained fully in "6. SLIs, SLOs, and SLAs" above)*

**Drill from metric alert to trace to log line in under 5 minutes** — The workflow in "Correlation in Practice" (see "7. The Observability Stack in Practice" above).
</details>

- ✅ What each pillar of observability uniquely provides and why you need all three
- ✅ Why high-cardinality values (user IDs) must not be Prometheus labels
- ✅ Why Histograms must be used (not Summaries) for multi-instance latency percentiles
- ✅ How distributed trace context propagates across service boundaries
- ✅ What an error budget is and why burn rate alerting is superior to threshold alerting
- ✅ How to drill from a metric alert to a trace to a log line in under 5 minutes

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Level 1 Checkpoint / Foundations** — The curriculum is divided into levels. Level 1 (ten chapters) teaches the foundations: how computers work, concurrency, networks, storage, distributed systems and observability. A *checkpoint* is a pause point to review before moving on.

**Revisit / incomplete exercises** — Go back to chapters you found hardest and finish exercises you skipped.

**Level 2 (Service Design & APIs)** — The next stage, about how to design services and their interfaces.

**API (Application Programming Interface)** — The defined way one program asks another to do something, like a restaurant menu: you may order only what is listed and the kitchen decides how to make it. *API design principles* are rules for making those menus clear, consistent and safe to change.

**Chapter 11** — The next lesson, "API Design Principles", which shows how distributed systems present their interfaces to the outside world.

**Distributed systems exposing interfaces** — Services need a stable public "front door" that other programs can call; the observability you learned here will be how you watch those doors.
</details>

**Level 1 Checkpoint: Foundations Complete.** You have now completed the 10-chapter foundations of the curriculum. Before proceeding to Level 2 (Service Design & APIs), revisit your weakest chapters and complete any incomplete exercises. Then proceed to **Chapter 11 — API Design Principles**, which begins the study of how distributed systems expose their interfaces to the world.
