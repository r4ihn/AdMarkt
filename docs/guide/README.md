# The AdMarkt Build Guide

A step-by-step guide to building AdMarkt and learning TypeScript and Scala as
you go. It is written in simple English. Each week has:

- **Learn**: what to read first, with links to the official docs.
- **Build**: what to make.
- **Check**: how you know you are done.

Read the design first: [`docs/superpowers/specs/2026-12-04-admarkt-design.md`](../superpowers/specs/2026-12-04-admarkt-design.md).

> **The most important rule:** write the code yourself. Ask Claude (or anyone)
> to *explain*, *review*, or *give a hint* — not to write whole files. In the
> interview you will be asked "why did you do it this way?" and you must be
> able to answer.

Versions were checked in **December 2026**. If a version below is old when you
read this, use the newest stable one and check its release notes.

### The plan at a glance — apply as soon as possible

| Phase | Weeks | What you have at the end |
|---|---|---|
| **1 · Apply-ready** | 1–4 | A tested, measured exchange on public GitHub, with CI and latency numbers in the README. **➡ Send the application.** |
| **2 · Make it stronger** | 5–8 | The first-price vs second-price experiment, Kafka events, and a Scala aggregator. Each one is new to talk about in interviews. |

Push to a **public** GitHub repo from week 1, so the person who referred you can
share the link at any time. A clear "Work in progress" note plus a "What's next"
list in the README is fine. Unfinished-but-honest looks better than nothing.

There's also an **optional live auction feed page** (about 1 day, any time after
week 4). It gives people who won't run the code something to watch. See
"Optional — The live auction feed" near the end.

---

## Part 0 — Words you need to know

| Word | Simple meaning |
|---|---|
| **Impression** | One chance to show one ad, in one place on a web page. |
| **Publisher** | The website that has space for ads (a news site, for example). |
| **Advertiser / Bidder** | Someone who wants to show an ad and will pay for it. In ad tech, the bidder is often called a **DSP** (demand-side platform). |
| **Exchange** | The middle-man that runs the auction. **This is what you are building.** |
| **Bid request** | The message the exchange sends to bidders: "Here is an impression — do you want it?" |
| **Bid response** | A bidder's answer: "Yes, I'll pay this much, here is my ad" — or "no" (HTTP 204). |
| **CPM** | "Cost per mille" — the price for **1,000** impressions. A bid of `2.00` means $2 per 1,000 ads, so one ad costs $0.002. |
| **Bid floor** | The lowest price the publisher accepts. Bids below it lose. |
| **First-price auction** | The winner pays what they bid. |
| **Second-price auction** | The winner pays just a little more than the second-highest bid. |
| **Bid shading** | Bidding *less* than your true value in a first-price auction, so you don't overpay. |
| **OpenRTB** | The standard JSON format that exchanges and bidders use to talk. Made by the IAB Tech Lab. "RTB" = real-time bidding. |
| **`tmax`** | The maximum time (in milliseconds) the auction may take. |
| **Latency** | How long something takes. |
| **p50 / p99** | Percentiles. "p99 = 80 ms" means 99 out of 100 requests finished in 80 ms or less. Companies care about p99 because the slowest users matter too. |
| **Throughput** | How many requests per second the system handles. |
| **Hot path / cold path** | Hot path = the code that must be fast (the auction). Cold path = things that can be slow (reports). |
| **Kafka topic** | A log of messages. Producers write to the end; consumers read from it at their own speed. |
| **Observability** | Being able to see what your running system is doing: metrics, logs, and traces. |

**Read:** the OpenRTB 2.6 spec on GitHub —
<https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md>.
Don't read all of it. Read the sections on **BidRequest**, **Imp**, **Banner**,
**BidResponse**, **SeatBid** and **Bid**, and the `at` and `tmax` fields. That's
about 30 minutes.

---

## Part 1 — Set up your computer (Windows 11)

### 1.1 Install the tools

1. **Git** — you already have it.
2. **Node.js 26 LTS** — <https://nodejs.org/en/download>.
   Check: `node --version` should print `v26.x`.
3. **Docker Desktop** (with WSL 2) — <https://docs.docker.com/desktop/setup/install/windows-install/>.
   Check: `docker compose version`.
4. **VS Code** with these extensions: *ESLint*, *Vitest*, *Docker*, *Metals* (for Scala, later).
5. **Scala tools** (you can do this in week 7): install **Coursier**, which then installs Java, sbt and Scala for you —
   <https://docs.scala-lang.org/getting-started/install-scala.html>. Run `cs setup`.

### 1.2 Why Node can run TypeScript directly now

Node 26 can run `.ts` files directly: `node src/server.ts`.
It does this by **removing the type annotations** ("type stripping"). Two
important things:

- Node **does not check your types**. You still run `tsc --noEmit` to catch
  type errors (in your editor, and in CI).
- Only "erasable" TypeScript works. **Don't use `enum` or `namespace`.** Use a
  union of strings instead: `type Arm = "first_price" | "second_price"`.

Docs: <https://nodejs.org/api/typescript.html> and
<https://nodejs.org/en/learn/typescript/run-natively>.

### 1.3 Create the workspace

From the repo root:

```powershell
npm init -y
npm install --save-dev typescript@latest vitest@latest @types/node
```

Add this to the root `package.json`, so `exchange`, `bidder` and `shared` are
linked together (npm workspaces docs: <https://docs.npmjs.com/cli/using-npm/workspaces>):

```json
{
  "private": true,
  "type": "module",
  "workspaces": ["shared", "exchange", "bidder"]
}
```

A starting `tsconfig.json` (copy it, then read what each option means in the
TSConfig reference: <https://www.typescriptlang.org/tsconfig/>):

```jsonc
{
  "compilerOptions": {
    "target": "es2024",
    "module": "nodenext",
    "strict": true,
    "noEmit": true,                     // Node runs the .ts files; tsc only checks
    "allowImportingTsExtensions": true, // lets you write: import x from "./auction.ts"
    "erasableSyntaxOnly": true,         // errors if you use enum/namespace
    "verbatimModuleSyntax": true,       // forces "import type" for types
    "noUncheckedIndexedAccess": true    // arr[0] might be undefined — good habit
  }
}
```

TypeScript 7 is the new, much faster compiler written in Go. It is installed
from the normal `typescript` package and you still run it as `tsc`.

---

## Part 2 — Week 1: TypeScript basics + the auction rules

### Learn
- The TypeScript Handbook, "The Basics" up to "Narrowing" —
  <https://www.typescriptlang.org/docs/handbook/intro.html>.
  Focus on: types, interfaces vs `type`, union types, `null`/`undefined`,
  arrays, functions, and narrowing.
- Modern JavaScript you will use a lot: `const`/`let`, arrow functions,
  destructuring, spread `...`, `Array.prototype.map/filter/sort`, template
  strings. MDN's JavaScript Guide is the best reference:
  <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide>.
- Vitest "Getting Started" — <https://vitest.dev/guide/>.

### Build
1. In `shared/src/openrtb.ts`, write types for the OpenRTB subset in the design
   (§6): `BidRequest`, `Imp`, `BidResponse`, `SeatBid`, `Bid`.
2. In `shared/src/money.ts`, write two small functions: CPM dollars → micros
   (integer), micros → dollars.

   *Why micros?* In JavaScript, `0.1 + 0.2` gives `0.30000000000000004`.
   With money, small errors add up. Store `1.20` USD as `1_200_000` micros.
3. In `exchange/src/auction.ts`, write a **pure function** (no network, no
   time, no randomness):

   ```ts
   export function runAuction(input: AuctionInput): AuctionResult
   ```
   It follows the rules in design §7. You choose the exact shape of the
   input and result types — that's a good design exercise.
4. **Write the tests first** (`exchange/test/auction.test.ts`). One test per
   rule. At minimum:
   - no bids → no winner
   - all bids below floor → no winner
   - one bid, second price → pays floor + 0.01
   - two bids, second price → pays second + 0.01
   - second-price never charges more than the winner's own bid
   - first price → pays own bid
   - tie → earliest bid wins
   - bid with price 0 or negative → ignored
5. **Set up CI now** (it's small, and it proves "testing is second nature").
   Add `.github/workflows/ci.yml` that runs `npm ci`, `npx tsc --noEmit` and
   `npx vitest run` on every push. Guide:
   <https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-nodejs>.
   Use `actions/setup-node` with `node-version: 26`.

### Check
`npx vitest run` is green, `npx tsc --noEmit` shows no errors, and the CI
badge on GitHub is green.

> **Why pure functions first?** They are the easiest code to test and the
> heart of the business. In an interview, "I wrote the auction rules
> test-first as pure functions, then wrapped them in HTTP" is a strong answer.

---

## Part 3 — Week 2: The exchange HTTP endpoint

### Learn
- Fastify "Getting Started" — <https://fastify.dev/docs/latest/Guides/Getting-Started/>
- Fastify + TypeScript — <https://fastify.dev/docs/latest/Reference/TypeScript/>
- Validation with JSON Schema — <https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/>
- Testing with `inject` (no real network needed) — <https://fastify.dev/docs/latest/Guides/Testing/>
- `async`/`await` and Promises (MDN) — <https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS>

Use **Fastify 5.x** (`npm install fastify` inside `exchange/`). Fastify 6 is
still in alpha.

### Build
1. `exchange/src/app.ts`: a function `buildApp(config)` that creates the Fastify
   app and registers routes. Keep it separate from `server.ts` (which calls
   `listen`). This lets tests create the app without opening a port.
2. Routes: `GET /health` and `POST /openrtb2/auction`.
3. Add a JSON schema for the request body. Bad input must return **400**.
4. For now, the auction route uses a **fake** list of bids so you can test the
   whole path before bidders exist.

### Check
- Integration tests using `app.inject(...)`: valid request → 200 or 204;
  bad request → 400.
- Manual test:

```powershell
node exchange/src/server.ts
```

```powershell
curl.exe -X POST http://localhost:8080/openrtb2/auction -H "Content-Type: application/json" -d '{\"id\":\"a1\",\"imp\":[{\"id\":\"1\",\"banner\":{\"w\":300,\"h\":250},\"bidfloor\":0.5}]}'
```

(On Windows, use `curl.exe`, not `curl`, because PowerShell has a different
`curl` alias.)

---

## Part 4 — Week 3: Mock bidders and the parallel fan-out

This is the most important week. It is the "real-time" part.

### Learn
- `fetch` in Node — <https://nodejs.org/en/learn/getting-started/fetch>
- `AbortSignal.timeout()` (MDN) — <https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static>
- `Promise.allSettled()` (MDN) — <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled>
- Connection pooling with undici's `Agent` — <https://undici.nodejs.org/#/docs/api/Agent>
- The Node.js event loop, explained simply — <https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick>

### Understand the idea first

```
time ──────────────────────────────────────────────▶
          0ms                                100ms (deadline)
Bidder A  ├──── 20ms ──┤ ✅ bid 1.20
Bidder B  ├──────────────────────── 300ms ───────────────┤ ❌ too late → "timeout"
Bidder C  ├─ 5ms ┤ ❌ HTTP 500 → "error"
                                              ▲
                                exchange stops waiting here
```

The exchange sends **all** requests at the same time, then waits **at most**
until the deadline. One slow bidder must never make everyone wait.

### Build
1. `bidder/`: a small Fastify app. It reads its behaviour from environment
   variables (see design §5.1). Use `setTimeout` (wrapped in a Promise) to fake
   "thinking time". It reads the `at` field: in first-price auctions it bids
   `value × SHADE_FACTOR`.
2. `exchange/src/bidders.ts`: a function that calls one bidder and **always**
   returns a result object — never throws. Status is one of
   `bid | no_bid | timeout | error | invalid`. Also record how long it took
   (`performance.now()`).
3. In the auction route: call all bidders with
   `Promise.allSettled`, each with `AbortSignal.timeout(tmax - 20)`. Then feed
   the bids into your `runAuction` from week 1.
4. Use one shared undici `Agent` with keep-alive, so connections are reused.

### Check
An integration test starts 3 tiny in-process bidders (fast, slow, broken) on
random ports. It sends `tmax: 100` and asserts that:
- the response arrives in **under ~100 ms**
- the fast bidder wins
- the slow one is marked `timeout`

---

## Part 5 — Week 4: Docker, metrics, dashboards, first load test

### Learn
- Docker Compose quickstart — <https://docs.docker.com/compose/gettingstarted/>
- Writing a Dockerfile for Node — <https://docs.docker.com/guides/nodejs/>
- `prom-client` (Prometheus metrics for Node) — <https://github.com/siimon/prom-client>
- Prometheus metric types (counter, gauge, histogram) — <https://prometheus.io/docs/concepts/metric_types/>
- Histograms and percentiles — <https://prometheus.io/docs/practices/histograms/>
- Grafana provisioning (dashboards from files) — <https://grafana.com/docs/grafana/latest/administration/provisioning/>
- k6 "Get started" — <https://grafana.com/docs/k6/latest/get-started/>
- k6 thresholds — <https://grafana.com/docs/k6/latest/using-k6/thresholds/>

### Build
1. Add the metrics from design §10 with `prom-client`, served at `/metrics`.
2. `infra/docker-compose.yml` with: `exchange`, 3 × `bidder` (different
   env settings), `prometheus`, `grafana`.
3. Grafana dashboard: request rate, p50/p95/p99 latency (use
   `histogram_quantile` in PromQL), timeouts per bidder.
4. `loadtest/auction.ts` — a k6 script. k6 can run TypeScript directly
   (`k6 run loadtest/auction.ts`). Ramp up to 1,000 requests per second. Add
   thresholds: `http_req_duration: ['p(99)<150']`, `http_req_failed: ['rate<0.01']`.

### Check
- `docker compose up` starts everything; Grafana shows live graphs while k6 runs.
- **Write your first numbers in the README** (requests/s, p99, error rate)
  with a screenshot. This is your *baseline*. Every later change can be compared
  to it — that's the "experimental mindset" from the job description.

> **Tip:** if p99 is bad, check the "event loop lag" metric first. If it is
> high, something is blocking Node's single thread (for example, a big
> `JSON.stringify` or a synchronous loop).

### ➡ Apply-ready checkpoint (end of Phase 1)

Before you send the application, check that the README has:
- one paragraph on what AdMarkt is and why you built it
- the architecture diagram (copy it from the design doc)
- how to run it: `docker compose up`, then `k6 run loadtest/auction.ts`
- **your numbers**: requests per second, p50/p99 latency, error rate, plus one Grafana screenshot
- a green CI badge
- a short **"What's next"** list: the experiment, Kafka events, the Scala aggregator

Then apply. Keep building Phase 2 while you wait, so you have fresh progress
to talk about in interviews.

---

## Part 6 — Week 5: The experiment (first-price vs second-price)

You run the experiment *before* adding Kafka. The exchange's Prometheus counters
are enough to measure it, and it's the strongest proof of the "experimental
mindset" from the job description.

### Learn
- A/B testing basics: change one thing; give each request an arm that is
  random but stable; collect enough samples; and write the hypothesis
  **before** you look at the data.
- PromQL `increase()` and `rate()` — <https://prometheus.io/docs/prometheus/latest/querying/functions/>
- OpenRTB's `at` field (auction type) — in the BidRequest section of the
  [2.6 spec](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md).

### Build
1. Experiment arm assignment (design §9): `hash(auctionId) % 100`. Write a
   test showing the same id always gets the same arm, and that about 50 %
   of 10,000 random ids go to each arm.
2. The exchange sets `at` (1 or 2) on the request it forwards to bidders. The
   bidders already shade in first-price auctions (week 3).
3. Add the counters `auction_impressions_total{arm, filled}` and
   `auction_revenue_micros_total{arm}` (design §10).
4. Write your hypothesis in `docs/experiments/001-first-vs-second-price.md`
   **before running anything**.
5. Run k6 until each arm has at least 100,000 impressions. In Prometheus,
   compute per arm: revenue per 1,000 impressions and fill rate.
6. Write the result: what you expected, what happened, why, and what you would
   try next (for example, a different `SHADE_FACTOR`). Link it from the README.

### Check
The write-up exists, has real numbers, and says clearly whether the hypothesis
held.

---

## Part 7 — Week 6: Sending auction events to Kafka

### Learn
- Kafka in simple terms — the introduction at <https://kafka.apache.org/documentation/#introduction>
  (topics, partitions, producers, consumers, consumer groups, offsets).
- Redpanda quickstart with Docker — <https://docs.redpanda.com/current/get-started/quick-start/>
  (Redpanda speaks the Kafka protocol, and it is one container instead of several.)
- Confluent's JavaScript Kafka client — <https://docs.confluent.io/kafka-clients/javascript/current/overview.html>
  Use its **KafkaJS-style (promise) API**. The package is
  `@confluentinc/kafka-javascript`.

### Build
1. Add `redpanda` and `redpanda-console` (a web UI for viewing topics) to
   Docker Compose. Create topic `auction-events`.
2. In the exchange, after sending the HTTP reply, build an `AuctionEvent`
   (design §6.3) and send it **without awaiting it on the request path**.
   Use the auction id as the message key.
3. If sending fails or the buffer is full: **drop the event** and increase
   `auction_events_dropped_total`. Never slow down the auction for analytics.
4. On shutdown (`SIGTERM`), flush the producer so no events are lost.

### Check
- You can see events arriving in Redpanda Console.
- Run k6 again. p99 should be almost the same as your week-4 baseline. If it
  got worse, find out why and write down what you learned.

> **Windows note:** this client uses a native library (librdkafka). If
> `npm install` fails on Windows, run the exchange inside Docker (you already
> have a Dockerfile) or inside WSL.

---

## Part 8 — Weeks 7–8: The Scala aggregator

Now you learn a second language. Scala runs on the JVM (like Java) and mixes
object-oriented and functional programming.

### Learn
- **Scala 3 Book** (official, free, beginner-friendly) — <https://docs.scala-lang.org/scala3/book/introduction.html>
  Read: "A Taste of Scala", "Domain Modeling" (case classes, enums), "Methods",
  "Collections", "Functional Programming" (immutability, `Option`, `Either`).
- **Coming from TypeScript?** Mapping you already know:

  | TypeScript | Scala 3 |
  |---|---|
  | `type Bid = { price: number }` | `case class Bid(price: Double)` |
  | `"a" \| "b"` union | `enum Arm { case FirstPrice, SecondPrice }` |
  | `x ?? fallback` / `undefined` | `Option[T]` with `.getOrElse(fallback)` |
  | `arr.map(f).filter(g)` | `list.map(f).filter(g)` (same idea!) |
  | `const` | `val` (immutable) |
  | `npm` + `package.json` | `sbt` + `build.sbt` |
  | Vitest | munit |

- sbt 2 documentation — <https://www.scala-sbt.org/2.x/docs/en/>
  (in sbt 2, `build.sbt` is written in Scala 3, the same language as your code)
- munit (testing) — <https://scalameta.org/munit/docs/getting-started.html>
- Kafka Java consumer (you'll call it from Scala) — <https://kafka.apache.org/documentation/#consumerapi>
- JSON in Scala — use **circe** (<https://circe.github.io/circe/>) or **jsoniter-scala** (<https://github.com/plokhotnyuk/jsoniter-scala>). Circe is simpler to start with.
- PostgreSQL `INSERT ... ON CONFLICT` (upsert) — <https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT>

Use **Scala 3.9 (LTS)** and **sbt 2.x**.

### Build
1. `aggregator/build.sbt` with Scala 3.9, `kafka-clients`, circe, the
   PostgreSQL JDBC driver, munit. Pin the sbt version in
   `aggregator/project/build.properties` (`sbt.version=2.x.y`, using the newest
   2.x release), so everyone (and CI) uses the same one.
2. A `case class AuctionEvent` that matches the JSON from the exchange.
3. A **pure** function: `(stats, event) => newStats`. It updates counters per
   (minute, bidder, arm). Test it with munit — no Kafka needed.
4. The main loop:
   `poll Kafka → update stats in memory → every 5 s write to Postgres (upsert) → commit offsets`.
5. `infra/sql/001_stats.sql` creates the `imp_stats` and `bidder_stats` tables (design §6.4). Add
   `postgres` and `aggregator` to Docker Compose.
6. Grafana: add PostgreSQL as a data source and build the **business
   dashboard** (revenue per minute, fill rate, win rate by bidder).
7. Re-check the week-5 experiment: compute revenue per 1,000 impressions and
   fill rate per arm from `imp_stats`. It should match your Prometheus numbers.
8. Add `sbt test` to CI (GitHub Actions setup: <https://github.com/sbt/setup-sbt>).

### Check
- After a k6 run, `SUM(impressions)` in `imp_stats` matches the exchange's
  `auction_impressions_total` metric (minus any dropped events) to within 1 %.
- All 5 success criteria in the design (§12) are met. Update the README with
  the data pipeline, and move items out of "What's next".

> **Think about this (good interview topic):** you commit offsets *after*
> writing to Postgres. If the aggregator crashes between the two, it will read
> some events again and count them twice. This is called **at-least-once**
> delivery. How could you make it **exactly-once**? (Hint: store the Kafka
> offsets in the same Postgres transaction as the stats.)

---

## Part 9 — Talking about AdMarkt in your application and interviews

Link each part to a line from the job description:

| Job description says | AdMarkt shows |
|---|---|
| "Testing your code is second nature" | Test-first auction rules, integration tests with fake bidders, CI |
| "High-throughput, distributed systems" | Parallel fan-out, deadlines, Kafka between the hot and cold paths |
| "Processing large amounts of data" | Streaming aggregation in Scala → Postgres |
| "Analytical and experimental mindset… prove an idea first" | Baseline numbers before optimizing; first-price vs second-price experiment with a hypothesis |
| "Production knowledge (release, observability, troubleshooting)" | Prometheus metrics, Grafana dashboards, the event-loop-lag investigation, graceful shutdown |
| "We use mostly Scala and TypeScript" | Both, used where each fits |

**A 30-second pitch you can adapt:**
"I built a small real-time ad exchange. It takes OpenRTB bid requests, asks
several bidders in parallel with a hard deadline, and picks the winner. At
1,000 requests per second its p99 is X ms, even with a slow bidder. Every
auction goes to Kafka, and a Scala service turns that stream into revenue
stats. I used that to run a first-price vs second-price experiment, and found Y."

**Be ready to answer:**
- Why does the exchange not wait for Kafka?
- What happens when a bidder is slow? Broken? Sends garbage?
- Why integer micros for money?
- Why is p99 more important than the average?
- What would break first at 10× traffic, and how would you find out?
- At-least-once vs exactly-once in your aggregator.

---

## Optional — The live auction feed (any time after week 4, about 1 day)

An exchange has no app. This page is a "window" so people can *watch*
auctions happen. Record a short GIF of it during a k6 run and put it at the top
of your README. Design: §10.1.

```
10:00:01.123  auc-8812  bidder-a 1.20 ✅  bidder-b ⏱ timeout  bidder-c ❌ error   → a pays 0.51
10:00:01.130  auc-8813  bidder-a 0.40 ✗ below floor  bidder-c 0.90 ✅            → c pays 0.51
```

### Learn
- Server-Sent Events, the idea and the message format (MDN) —
  <https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events>
- `EventSource` in the browser (MDN) — <https://developer.mozilla.org/en-US/docs/Web/API/EventSource>
- Fastify: writing directly to the response stream (`reply.hijack()` and
  `reply.raw`) — <https://fastify.dev/docs/latest/Reference/Reply/>
- Back-pressure (why `write()` can return `false`) —
  <https://nodejs.org/en/learn/modules/backpressuring-in-streams>
- Serving a static file with `@fastify/static` — <https://github.com/fastify/fastify-static>

**SSE in one sentence:** the browser opens one long HTTP request, and the server
keeps writing lines like `data: {...}\n\n` to it, one per event.

### Build
1. `exchange/src/liveFeed.ts`: a small "broadcaster" with three jobs:
   add a client, remove a client, and publish a summary.
   - **Sampling:** send at most 20 events per second per client. Skip the rest.
   - **Slow client:** if `write()` returns `false`, skip that client until
     its `'drain'` event fires. Never build up a queue.
2. Routes, registered only when `LIVE_FEED=true`:
   - `GET /live/events` sets the header `Content-Type: text/event-stream`, adds
     the client, and removes it when the connection closes.
   - `GET /live` serves `exchange/public/live.html`.
3. After an auction's reply is sent, call `publish(summary)`, next to where you
   send the Kafka event (or where it will go later).
4. `live.html`: plain HTML with a `<script>` that uses `new EventSource("/live/events")`.
   It adds a row for each message and keeps only the newest 50 rows. A header
   shows auctions/s and fill rate, counted in the browser.
5. Add the gauge `live_feed_clients`.

### Check
- Unit test: publish 1,000 summaries in one second → a client gets ≤ 20.
- Unit test: a client whose `write()` returns `false` is skipped, and the others still receive events.
- Integration test: open `/live/events`, run one auction, and receive its summary.
- k6 with the page open: p99 is about the same as your baseline.

---

## Part 10 — Stretch goals (only after Phase 2 is done)

- **OpenTelemetry tracing** across exchange → bidders —
  <https://opentelemetry.io/docs/languages/js/getting-started/nodejs/>
- **Redis budgets** in the bidder (stop bidding when the daily budget is spent),
  using atomic `DECRBY`.
- **Exactly-once aggregation** (offsets stored in Postgres).
- **Profile the exchange** with `node --cpu-prof` and fix the top hotspot;
  compare before/after numbers.
- **fs2-kafka** for the aggregator (functional streaming in Scala) —
  <https://fd4s.github.io/fs2-kafka/>
- **Deploy** to a small cloud VM or Kubernetes cluster.

---

## Sources checked (December 2026)

- Node.js release schedule — <https://github.com/nodejs/release#release-schedule>
- Node.js TypeScript (type stripping) — <https://nodejs.org/api/typescript.html>
- sbt 2 — <https://www.scala-sbt.org/2.x/docs/en/>
- TypeScript 7.0 announcement — <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>
- Fastify releases — <https://github.com/fastify/fastify/releases>
- Vitest 4 — <https://vitest.dev/blog/vitest-4>
- Grafana k6 1.0 (TypeScript without a build step) — <https://grafana.com/blog/grafana-k6-1-0-release/>
- Confluent JavaScript client — <https://docs.confluent.io/kafka-clients/javascript/current/overview.html>
- Scala 3.9 LTS — <https://scala-lang.org/news/3.9/>
- OpenRTB 2.6 — <https://github.com/InteractiveAdvertisingBureau/openrtb2.x>
