# AdMarkt — System Design

*Date: 2026-12-04 · Status: draft for review*

## 1. Intent — why this exists

AdMarkt is a small, real-time ad auction service (an "ad exchange") built as a
personal project. It has two jobs:

1. **Strengthen an application** for the Teads *Software Engineer Assistant –
   Internship* (Montpellier). The job description stresses: good testing habits,
   high-throughput / low-latency systems (responses < 150 ms), processing large
   amounts of data, an *experimental mindset* ("prove an idea first"), and
   production practice (release, observability, troubleshooting). Teads mostly
   uses **Scala and TypeScript**.
2. **Teach the author TypeScript (and some Scala)**, starting from little
   JavaScript experience.

So the project is judged less by feature count and more by whether it can show
**measured evidence**: tests, latency numbers under load, dashboards, and the
result of one real experiment — and whether the author can explain every part
of it in an interview.

## 2. Goals, non-goals, anti-goals

**Goals**
- G1. An exchange that accepts a simplified **OpenRTB 2.6** bid request, asks
  several bidders in parallel with a hard deadline, picks a winner, and returns
  a bid response.
- G2. Every auction is recorded as an event on a Kafka topic; a **Scala** service
  turns that stream into per-minute business statistics.
- G3. Observability: Prometheus metrics, structured logs, Grafana dashboards
  (technical + business).
- G4. A repeatable **load test** (k6) with published numbers in the README.
- G5. One **A/B experiment**: first-price vs second-price auctions, measured on
  revenue and bidder behaviour, written up with the result.
- G6. Unit tests for all auction logic; integration tests for the HTTP path.

**Non-goals** (explicitly not built in the core)
- Real money, real advertisers, real ad rendering or a user-facing app. (The
  one exception is the optional, read-only live auction feed in §10.1, a
  demo page and not a product UI.)
- Authentication / multi-tenant accounts.
- Cloud deployment (runs on a laptop with Docker Compose; cloud is a stretch).
- Machine-learning bid prediction.
- Full OpenRTB coverage (video, native, audio, PMP deals, etc.).

**Anti-goals** (would make it a failure even if it "works")
- **Code the author can't explain.** Every component must be written or
  rewritten by the author with understanding; AI help is for explanation and
  review, not bulk generation. An interviewer will ask "why did you do X?".
- Features without tests or measurements.
- A pile of half-finished services. A finished, measured core beats breadth.
- Copying or imitating Teads' proprietary systems or branding.

## 3. Constraints

- Author has little JS/TS experience; no fixed application date, so the goal
  is to be **apply-ready as soon as possible** (≈ 4 weeks part-time), then keep
  improving for ≈ 4 more weeks (see §14).
- Development machine: **Windows 11**. All infrastructure runs in **Docker
  Compose** (Docker Desktop with WSL 2) so it behaves the same everywhere.
- Free / open-source tools only.
- Use current stable versions (as of Dec 2026):

| Tool | Version to use | Notes |
|---|---|---|
| Node.js | **26 LTS** | Runs `.ts` files directly (type stripping is stable) |
| TypeScript | **7.x** (`tsc`) | Native Go compiler; used for type-checking only (`--noEmit`) |
| Fastify | **5.x** | HTTP framework; v6 is still alpha — don't use it |
| Vitest | **4.x** | Test runner for TS |
| Kafka client (TS) | `@confluentinc/kafka-javascript` | KafkaJS-compatible API, maintained by Confluent |
| Broker | **Redpanda** (Kafka-compatible) | Single container, no ZooKeeper |
| Scala | **3.9 LTS** | Current long-term-support line |
| sbt | **2.x** | Build definitions are written in Scala 3 |
| Kafka client (Scala) | Apache `kafka-clients` (Java) | Simple poll loop; fs2-kafka is a stretch |
| Database | **PostgreSQL 17+** | Stores aggregated stats |
| Metrics | `prom-client` → Prometheus → Grafana | |
| Load test | **Grafana k6 1.x+** | Scripts written in TypeScript |
| Spec | **OpenRTB 2.6** (IAB Tech Lab, GitHub `openrtb2.x`) | Use a small subset |

## 4. Approaches considered

| | Approach | Trade-off | Decision |
|---|---|---|---|
| **A** | **One exchange service + separate mock bidder processes + Kafka + Scala aggregator** | Covers the real hard parts (parallel fan-out, deadlines, slow bidders, streaming data) with a manageable number of moving parts | **Chosen** |
| B | Microservices from day one (campaigns, budgets, auction, reporting as separate services) | Impressive on paper, but most time goes into plumbing in a language still being learned | Rejected |
| C | One process, everything in memory, no Kafka | Fastest, but shows none of the distributed / data-processing skills the JD asks for | Rejected |

Language: **TypeScript for the exchange and bidders, Scala for the event
aggregator** (author's choice delegated; recommended because TS is the faster
learning path and Scala on the data side mirrors Teads' stack).

## 5. Architecture

```
                         ┌───────────────────────────────┐
   k6 load test ───────▶ │  EXCHANGE  (TypeScript,       │
   (fake publishers)     │  Fastify)                     │
   POST /openrtb2/auction│  1 validate request           │
                         │  2 choose experiment arm      │
                         │  3 fan-out to bidders ────────┼──▶ BIDDER A (fast, honest)
                         │     (parallel, deadline)      │──▶ BIDDER B (slow, often times out)
                         │  4 run auction                │──▶ BIDDER C (flaky, errors)
                         │  5 reply 200 / 204            │      (same TS app, different config)
                         │  6 publish AuctionEvent ──┐   │
                         │  /metrics                 │   │
                         └───────────┬───────────────┼───┘
                                     │               ▼
                              Prometheus     Redpanda topic "auction-events"
                                     │               │
                                     │               ▼
                                     │     ┌──────────────────────┐
                                     │     │ AGGREGATOR (Scala)   │
                                     │     │ per-minute stats     │
                                     │     └─────────┬────────────┘
                                     │               ▼
                                     │          PostgreSQL
                                     ▼               │
                                   Grafana ◀─────────┘
                   (technical dashboard + business dashboard)
```

**Key idea: the hot path and the cold path are separate.** The exchange must
answer within the deadline; it never waits for Kafka, the database, or the
aggregator. Anything slow happens after the response, on the other side of the
Kafka topic.

### 5.1 Components

**Exchange (`exchange/`, TypeScript)**
- `POST /openrtb2/auction` — accepts a BidRequest, returns a BidResponse (200) or
  no-bid (204).
- `GET /health` — liveness; `GET /metrics` — Prometheus format.
- Bidder list comes from config (env / JSON file): `id`, `url`.
- Structured into **pure logic** (no I/O: validation helpers, auction rules,
  experiment assignment) and **adapters** (HTTP server, bidder HTTP client,
  Kafka producer, metrics). Pure logic is where most unit tests live.

**Mock bidder (`bidder/`, TypeScript)** — one app, run as 3 instances with
different config so the exchange faces realistic behaviour:

| Config | Meaning |
|---|---|
| `BID_PROBABILITY` | chance of bidding at all (else 204) |
| `LATENCY_MS_MEDIAN`, `LATENCY_MS_P99` | simulated think time |
| `ERROR_RATE` | chance of returning 500 |
| `VALUE_MIN`, `VALUE_MAX` | bidder's private value per impression (CPM) |
| `SHADE_FACTOR` | in first-price auctions (`at=1`) bid `value × SHADE_FACTOR`; in second-price (`at=2`) bid the full value |

**Redpanda** — topic `auction-events`, keyed by auction id. JSON values.

**Aggregator (`aggregator/`, Scala)** — consumes `auction-events`, keeps
in-memory counters per (minute, bidder, experiment arm), flushes to PostgreSQL
every few seconds with an upsert, then commits Kafka offsets.

**PostgreSQL** — tables `imp_stats` and `bidder_stats` (§6.4).

**Prometheus + Grafana** — Prometheus scrapes the exchange (and bidders).
Grafana has two dashboards, provisioned from files in the repo.

## 6. Data contracts

### 6.1 BidRequest (subset of OpenRTB 2.6)

```jsonc
{
  "id": "auc-123",            // required, unique auction id
  "imp": [{                   // required, 1..N impressions (core: handle N, test with 1)
    "id": "1",
    "banner": { "w": 300, "h": 250 },
    "bidfloor": 0.50,         // CPM, default 0
    "bidfloorcur": "USD"      // only USD supported
  }],
  "site": { "domain": "news.example" },
  "device": { "ua": "...", "geo": { "country": "FRA" } },
  "user": { "id": "u-42" },
  "tmax": 120,                // ms the caller will wait; default 120, clamp to [50, 500]
  "at": 2                     // set BY THE EXCHANGE when forwarding (1 first, 2 second price)
}
```

Validation uses Fastify's built-in JSON-Schema validation. Invalid → 400.

### 6.2 BidResponse (from bidders and from the exchange)

```jsonc
{
  "id": "auc-123",
  "seatbid": [{ "seat": "bidder-a", "bid": [{
      "id": "b1", "impid": "1", "price": 1.20, "adm": "<div>ad</div>", "crid": "cr-9"
  }]}],
  "cur": "USD"
}
```
No bid = HTTP **204** with empty body (standard OpenRTB practice).

*Builder's call, settled in review:* the **exchange's** response to the caller
has one `seatbid` per winning bidder, and each `bid.price` is the **clearing
price** (what the publisher earns), not the bidder's original bid. There are
**no win notifications** (`nurl`/`burl`) in the core — bidders use a fixed
shading factor, so they don't need to learn outcomes. Win notices are a stretch
goal.

### 6.3 AuctionEvent (Kafka value, one per impression)

```jsonc
{
  "auctionId": "auc-123", "impId": "1", "ts": "2026-12-04T10:00:00.123Z",
  "arm": "second_price",        // or "first_price"
  "floor": 0.50,
  "bids": [
    { "bidder": "bidder-a", "status": "bid",        "price": 1.20, "latencyMs": 18 },
    { "bidder": "bidder-b", "status": "timeout",    "latencyMs": 100 },
    { "bidder": "bidder-c", "status": "error",      "latencyMs": 5 },
    { "bidder": "bidder-d", "status": "no_bid",     "latencyMs": 9 },
    { "bidder": "bidder-e", "status": "below_floor","price": 0.30, "latencyMs": 12 }
  ],
  "winner": "bidder-a",          // null if no valid bid
  "clearingPrice": 0.51,         // what the winner pays (CPM); null if no winner
  "totalLatencyMs": 104
}
```
`status` ∈ `bid | no_bid | timeout | error | invalid | below_floor`.

### 6.4 Statistics tables *(builder's call, settled in review)*

The **unit of counting is the impression** (one `AuctionEvent`). Invalid
requests (HTTP 400) never produce events and are excluded from all
comparisons. Two tables, because "per auction" and "per bidder" questions need
different keys:

`imp_stats` — one row per (minute, arm); answers experiment and fill questions

| column | type |
|---|---|
| minute | timestamptz (truncated to minute) |
| arm | text |
| impressions | bigint — events received |
| filled | bigint — impressions with a winner |
| revenue_micros | bigint — sum of clearing prices |
| PRIMARY KEY | (minute, arm) |

`bidder_stats` — one row per (minute, bidder, arm); answers bidder-health questions

| column | type |
|---|---|
| minute, bidder, arm | timestamptz, text, text |
| calls, bids, wins, no_bids, timeouts, errors, invalid, below_floor | bigint |
| latency_ms_sum | bigint |
| PRIMARY KEY | (minute, bidder, arm) |

Derived numbers: fill rate = `filled / impressions`; revenue per 1,000
impressions (eCPM) = `revenue_micros / impressions` (micros per impression
equals CPM in micros); win rate = `wins / bids`.

Upsert adds the new counts to existing ones (`ON CONFLICT … DO UPDATE SET x = t.x + EXCLUDED.x`).

## 7. Auction rules (core business logic)

For each impression:
1. Collect bids whose `impid` matches. Discard bids with `price <= 0` or
   malformed fields (`invalid`) and bids `< bidfloor` (`below_floor`).
2. If none remain → no winner.
3. Highest price wins. **Ties:** earliest-received bid wins (deterministic and
   easy to test).
4. Clearing price:
   - **First price** (`at=1`): winner pays its own bid.
   - **Second price** (`at=2`): winner pays `max(second-highest valid bid, floor) + 0.01`,
     capped at its own bid. Single valid bid → pays `floor + 0.01` (capped).
5. Prices are CPM in USD. Use **integer micros** internally (1 USD = 1,000,000)
   to avoid floating-point rounding errors; convert at the edges.

## 8. Fan-out and deadlines (the hot path)

- Deadline for bidders = `tmax − 20 ms` (safety margin for our own work).
- Call all bidders **in parallel** using Node's built-in `fetch` with
  `AbortSignal.timeout(deadline)`; gather with `Promise.allSettled` so one
  failure never fails the auction.
- A bidder that misses the deadline is recorded as `timeout` and ignored.
- Reuse HTTP connections (keep-alive via an `undici` `Agent`) — opening a new TCP
  connection per request would waste most of the latency budget.
- The Kafka publish happens **after** the reply is sent and is non-blocking. If
  the producer's local buffer is full, drop the event and increment
  `auction_events_dropped_total` — the auction must never slow down because of
  analytics.

## 9. The experiment (first-price vs second-price)

- Arm assignment: `hash(auctionId) % 100 < 50 → first_price`, else
  `second_price`. Deterministic, so it's testable and reproducible.
  The split percentage is config.
- The exchange tells bidders the auction type via OpenRTB's `at` field; mock
  bidders shade their bids in first-price auctions.
- **Hypothesis to write down before running:** "With bidders shading at 0.8,
  first-price revenue per 1,000 auctions is within ±5 % of second-price."
- **First measurement (phase 1/2, before Kafka exists):** from the exchange's
  Prometheus counters `auction_impressions_total{arm, filled}` and
  `auction_revenue_micros_total{arm}` — revenue per 1,000 impressions and fill
  rate per arm.
- **Cross-check (after the aggregator exists):** recompute the same numbers
  from `imp_stats` / `bidder_stats`, plus win rate per bidder. The two sources
  should agree within 1 %. Run long enough to have ≥ 100,000 auctions per arm. Report the
  result and whether the hypothesis held, in `docs/experiments/`.

## 10. Observability

**Exchange metrics (Prometheus):**
- `auction_requests_total{result="filled|no_fill|invalid"}` (HTTP requests)
- `auction_impressions_total{arm, filled="true|false"}` (impressions auctioned; matches events sent)
- `auction_revenue_micros_total{arm}` (sum of clearing prices, for the experiment)
- `auction_duration_seconds` (histogram) — the headline latency number
- `bidder_requests_total{bidder, status}`
- `bidder_latency_seconds{bidder}` (histogram)
- `auction_clearing_price_cpm` (histogram)
- `auction_events_dropped_total`
- default Node.js process metrics (event-loop lag, heap)

**Logs:** Fastify's built-in pino JSON logs; one line per request with
`auctionId`. No per-bid log lines on the hot path (too much volume).

**Dashboards:**
- *Technical:* request rate, p50/p95/p99 latency, per-bidder timeout rate,
  event-loop lag, dropped events.
- *Business:* revenue per minute, fill rate, win rate by bidder, first-price vs
  second-price comparison (from PostgreSQL).

**Stretch:** OpenTelemetry tracing across exchange → bidders.

### 10.1 Optional stretch: live auction feed

**Why:** people who won't run the project (recruiters, interviewers) can *see*
auctions happen, and it makes a good GIF for the README. **When:** after
Phase 1 (week 4), so it never delays the application. About one day of work.

**What it looks like:** one page where each auction scrolls past as it happens:

```
10:00:01.123  auc-8812  bidder-a 1.20 ✅  bidder-b ⏱ timeout  bidder-c ❌ error   → a pays 0.51
10:00:01.130  auc-8813  bidder-a 0.40 ✗ below floor  bidder-c 0.90 ✅            → c pays 0.51
```
Plus a small header: auctions/s, fill rate, current p99. These are computed in
the browser from the events it receives.

**How it works:**
- The exchange serves `GET /live` (one static HTML file with a small script, no
  framework) and `GET /live/events`, a **Server-Sent Events** (SSE) stream.
  SSE is a one-way, server → browser stream over plain HTTP; the browser
  reads it with the built-in `EventSource`.
- After an auction's reply is sent, the exchange hands a compact summary (a
  subset of `AuctionEvent`, §6.3) to an in-memory broadcaster, which writes
  it to every connected browser.
- **It must never slow the hot path:**
  - It is turned off unless `LIVE_FEED=true`.
  - It is **sampled**: at most 20 events/s are sent per browser, no matter how
    many auctions are running.
  - If a browser's connection can't keep up (the socket write reports
    back-pressure), events for that browser are skipped, not queued.
  - When a browser disconnects, it is removed from the broadcaster.
- Metric: `live_feed_clients` (gauge).
- Read-only, no login. It runs on localhost only, like the rest of the project.

**Tests:**
- An integration test opens `/live/events`, runs one auction, and receives
  its summary.
- A unit test of the broadcaster shows that sampling caps output at 20/s, and
  that a "stuck" client is skipped without blocking others.
- A k6 run with the feed open shows p99 unchanged compared with the baseline.

## 11. Testing strategy

- **Unit (Vitest):** auction rules (every case in §7, especially ties, floors,
  single bid, no bids, second-price cap), experiment assignment, money
  conversion. Write these *first* (test-driven).
- **Integration (Vitest + Fastify `inject`)**: exchange HTTP path with fake
  bidders started in-process (one fast, one slow, one erroring) → assert
  response and that slow bidders are timed out.
- **Aggregator (munit):** pure counting logic tested without Kafka.
- **End-to-end smoke:** `docker compose up`, send one request with `curl`,
  check a row appears in `imp_stats`.
- **Load (k6):** ramp to target rate, assert thresholds
  (`http_req_duration p(99) < 150`, error rate < 1 %).
- **CI:** GitHub Actions runs type-check, lint, unit + integration tests on every
  push.

## 12. Success criteria

1. On a laptop, at a sustained **1,000 requests/s** with one bidder deliberately
   slow, the exchange keeps **p99 < 150 ms** and < 1 % errors. Numbers and
   Grafana screenshots in the README. *Builder's call:* this is a target, not a
   hard gate — everything (k6 included) shares one laptop. If it isn't reached,
   the README shows the highest rate that meets the p99, plus evidence of the
   bottleneck (e.g. event-loop lag, CPU profile). Node clustering is a stretch.
2. A slow or broken bidder never makes an auction exceed its deadline (proven
   by an integration test and by the load test).
3. In a normal run, `SUM(impressions)` in `imp_stats` matches the exchange's
   `auction_impressions_total` minus `auction_events_dropped_total` within 1 %.
4. The experiment write-up exists with a clear result.
5. The author can explain every component, and why it is built that way, in
   five minutes.

## 13. Repository layout

```
AdMarkt/
  exchange/          TypeScript service (src/, test/)
  bidder/            TypeScript mock bidder
  shared/            shared TS types for OpenRTB subset + AuctionEvent
  aggregator/        Scala sbt project
  loadtest/          k6 scripts (.ts)
  infra/             docker-compose.yml, prometheus.yml, grafana/ provisioning, SQL
  docs/              design, guide, experiment write-ups
  .github/workflows/ CI
```
TS packages are linked with **npm workspaces**.

## 14. Milestones — apply as soon as possible

There is no fixed application date, so the plan is ordered to reach an
**apply-ready** state as early as possible, then keep improving while the
application is being reviewed. Each phase ends with something complete and
demonstrable — never a half-built service.

**Phase 1 — Apply-ready (≈ 4 weeks).** A working, tested, *measured* exchange.

| Week | Milestone | Proof it's done |
|---|---|---|
| 1 | TS fundamentals; auction rules as pure functions; **public GitHub repo + CI** from day one | Vitest suite green in GitHub Actions |
| 2 | Exchange HTTP endpoint with validation | Integration test, `curl` works |
| 3 | Mock bidders + parallel fan-out with deadlines | Slow-bidder test passes |
| 4 | Metrics, Docker Compose, Grafana, first k6 run, **README with numbers** | Baseline numbers + screenshot in README |

➡ **Apply here.** The README tells the story: what it is, how to run it, the
latency numbers, and a short "what's next" list (phase 2).

**Phase 2 — Make it stronger (≈ 4 weeks, while the application is reviewed).**
Each item is something new to mention in interviews.

| Week | Milestone | Proof it's done |
|---|---|---|
| 5 | **Experiment** first- vs second-price, measured with Prometheus counters (§9) | Write-up in `docs/experiments/` |
| 6 | Kafka events from the exchange | Events visible in Redpanda Console; p99 unchanged vs baseline |
| 7–8 | Scala aggregator → PostgreSQL → business dashboard; re-check the experiment numbers from the event data | Success criteria 3 and 4 |

The experiment moves before Kafka because it only needs counters the exchange
already has, and it is the strongest proof of the "experimental mindset" in the
job description. Kafka + Scala then add the data-pipeline story and a second
language.

## 15. Who builds it

**The author implements everything**, following the step-by-step curriculum
in [`docs/guide/README.md`](../../guide/README.md). AI assistance is limited to
explaining, hinting and reviewing (see anti-goals). Any implementation plan
derived from this design should therefore be written as small, teachable
steps with review checkpoints — not as finished code to paste.

## 16. Decided vs left to the builder

**Decided:** everything in §§3–12 (stack, versions, contracts, auction rules,
deadline handling, experiment design, metrics names, success criteria).

**Left to the builder (sensible defaults allowed):**
- Exact folder structure inside each package.
- Lint/format tooling (suggest ESLint + Prettier, or Biome).
- Hash function for arm assignment (any stable, fast string hash).
- Aggregator flush interval (suggest 5 s) and batching details.
- Grafana panel layout.
- Whether bidders also expose `/metrics`.
