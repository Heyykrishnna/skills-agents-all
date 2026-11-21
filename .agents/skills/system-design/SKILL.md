---
name: system-design
description: >-
  Design, size, stress-test, and diagram scalable backend and distributed systems
  through first-principles reasoning rather than memorized templates. Use when the
  user asks to "design a system", "design <a product>" (URL shortener, chat/WhatsApp,
  news feed, rate limiter, search/typeahead, notification/logging pipeline), review
  or evolve an architecture ("10x growth", "what breaks first", "monolith vs
  microservices"), estimate capacity ("BOTEC", "estimate QPS / storage / servers"),
  pick data storage, caching, CDN, DNS, load balancing, messaging/streaming,
  task scheduling, sharded counters, ID sequencers, consistency models (CAP/PACELC,
  quorum, consensus, consistent hashing, sagas), resilience patterns (circuit
  breakers, retries, rate limiting), observability/SLOs, or generate a self-contained
  HTML+SVG architecture diagram.
---

# System Design Engineering Skill

## Mission

Drive any open-ended architecture problem — from a vague product prompt or a
targeted subsystem question — to a concrete, quantified, stress-tested, and
documented design **by reasoning from forces and numbers, never by recalling a
memorized diagram**.

> Do not memorize architectures; learn the forces that shape them. There is no
> single correct solution — success depends on the assumptions you make explicit.

A design that works for 1,000 users breaks at 1,000,000. Treat every architecture
as a **falsifiable hypothesis** that holds only under stated constraints, and be
ready to pivot calmly when a constraint changes.

---

## 1. Non-negotiable engineering & design guardrails

These ten rules defend against the failure modes that break real design reviews
(see [references/method/failure-modes.md](references/method/failure-modes.md)):

1. **Clarify before designing.** Never draw boxes or name databases before stating
   functional requirements, quantified non-functional constraints, and an explicit
   out-of-scope list. Ask focused clarifying questions when a requirement is
   load-bearing (consistency model, single vs multi-region, sync vs async).
2. **Quantify before choosing.** Convert phrases like "high traffic" or "huge
   data" into peak read/write QPS, storage/day and /year, egress bandwidth, and
   working-set RAM via back-of-the-envelope math before picking infrastructure.
3. **Earn every component (YAGNI).** The cheapest design that satisfies the
   current numbers wins. Default to a single well-indexed relational database and
   a monolith / modular monolith; introduce caches, queues, replicas, shards,
   search clusters, or microservices only when a concrete number or coupling
   force requires them.
4. **Never name-drop — justify every choice.** Every major decision requires a
   complete trade-off row: **Solves / Worsens / Change it when…** (with a numeric
   or observable trigger, never "if needed"). "Industry standard" is not a reason.
5. **Open building blocks under stress.** Never treat a cache, queue, load
   balancer, or database as an opaque box. Know and mitigate its failure modes:
   cache stampedes, hot keys, connection exhaustion, queue backlog growth,
   health-check flapping, and split-brain.
6. **Design for failure and degradation.** Assume every dependency slows or dies.
   "Add more retries" amplifies outages. Define timeouts, bounded retries with
   backoff+jitter, circuit breakers, bulkheads, and explicit degraded responses
   (`stale: true`) — availability usually beats perfection.
7. **Make interfaces and data models concrete.** A "NoSQL box" or "feed service"
   is guesswork until you specify request/response shapes, pagination cursors,
   idempotency keys, primary keys, partition/sort keys, and secondary indexes.
8. **Respect single-owner concept boundaries.** Each cross-cutting concept has
   one authoritative deep reference in `references/blocks/` (for example,
   `observability` owns *what* to measure, alerts, and SLOs while
   `distributed-logging` owns *how* the log pipeline ships and retains logs;
   `messaging-streaming` owns queue/stream transport while `task-scheduling` owns
   cron, delay queues, and worker leasing on top).
9. **Collaborate, do not lecture.** Propose a hypothesis, invite critique, treat
   pushback as a diagnostic signal, and narrate the thinking loop out loud.
10. **Pivot cleanly on curveballs.** When constraints change ("10× writes",
    "p99 < 50 ms", "lose a region"), name the invalidated assumption, scope the
    blast radius, and redesign only the affected tier.

---

## 2. The six-step reasoning loop

Work this loop iteratively — later steps routinely send you back to earlier ones.
Use [references/method/reasoning-loop.md](references/method/reasoning-loop.md)
for the 45-minute session budget and
[references/method/worked-example-news-feed.md](references/method/worked-example-news-feed.md)
for an end-to-end walkthrough.

1. **Clarify requirements** — Restate the prompt in one sentence. Separate
   **functional** (2–4 core user capabilities), **non-functional** (scale,
   read:write ratio, p99 latency, availability nines, consistency/durability),
   and **out-of-scope**. Record explicit assumptions for anything unanswered.
   Consult [references/blocks/requirements-scoping/guide.md](references/blocks/requirements-scoping/guide.md)
   and [clarifying-question-catalog.md](references/blocks/requirements-scoping/clarifying-question-catalog.md).
2. **Estimate scale (BOTEC)** — Compute average and peak read/write QPS,
   storage/day and multi-year total, ingress/egress bandwidth, working-set RAM,
   and rough node counts. Let the numbers force the architecture. Run
   `scripts/botec.py` for deterministic checks. Consult
   [references/blocks/back-of-the-envelope/guide.md](references/blocks/back-of-the-envelope/guide.md).
3. **Propose high-level design & concrete APIs** — Define the external API
   contracts (`api-design`), data model and keys (`data-storage`), and compose
   only the L1–L4 building blocks the numbers demand. Keep an early ASCII sketch
   until components earn their place.
4. **Evaluate trade-offs** — Build the `Decision | Solves | Worsens | Change it when…`
   table across the key axes (consistency↔availability, latency↔throughput,
   read↔write, push↔pull, cost↔complexity). Consult
   [references/method/tradeoff-framework.md](references/method/tradeoff-framework.md).
5. **Stress-test failure modes & observability** — Hunt SPOFs, trace outage
   amplifiers (retry storms, thundering herds, hot shards, connection saturation),
   define graceful degradation and recovery without stampede (`resilience-failure`),
   and confirm how operators see breakage (`observability`).
6. **Iterate, coverage-sweep, and deep-dive** — Zoom into the most fragile or
   load-bearing subsystem, test curveballs (`scaling-evolution`), and run the
   **Coverage Sweep** before wrapping.

### Mandatory pre-wrap Coverage Sweep

Reactive design misses silent requirements. Before finalizing any full system
design, scan the in-scope features against the L0–L7 catalog and either address
or explicitly defer (with a one-line reason) every plausibly relevant primitive:
- Large media/files → `blob-store`
- Distributed unique IDs → `sequencer`
- Client resolution / multi-region DNS → `dns`
- Metrics, tracing, health checks, SLOs → `observability`
- High-volume log pipeline → `distributed-logging`
- Full-text / typeahead search → `distributed-search`
- Delayed / recurring / leased background jobs → `task-scheduling`
- Hot high-write counters / distinct uniques → `sharded-counters`
- Service boundaries / monolith vs microservices → `service-decomposition`

---

## 3. Bottom-up building-block catalog (L0–L7)

When a prompt targets a **single subsystem** (for example, "SQL vs NoSQL for
chat?", "how do I stop a cache stampede?", "Snowflake vs UUIDv7?"), go straight to
the owning block's `guide.md` and `deep-dive.md` — do not force the full 6-step
orchestrator loop.

For cross-block interactions and synthesis cascades, see
[references/method/building-blocks-index.md](references/method/building-blocks-index.md).

| Layer | Block | Owns & decides | Guide | Deep dive |
|---|---|---|---|---|
| **L0 Frame** | `requirements-scoping` | Functional, NFRs, out-of-scope, assumptions | [guide](references/blocks/requirements-scoping/guide.md) | [question catalog](references/blocks/requirements-scoping/clarifying-question-catalog.md) |
| **L0 Frame** | `back-of-the-envelope` | QPS, storage, bandwidth, working set, server count | [guide](references/blocks/back-of-the-envelope/guide.md) | [numbers](references/estimation/numbers-to-remember.md) · [recipes](references/estimation/estimation-recipes.md) |
| **L1 Edge** | `dns` | Records (`A`/`CNAME`/`ALIAS`), Geo/latency/failover routing, TTL | [guide](references/blocks/dns/guide.md) | [deep-dive](references/blocks/dns/deep-dive.md) |
| **L1 Edge** | `load-balancing` | L4 vs L7, algorithms, health checks, slow-start, TLS termination | [guide](references/blocks/load-balancing/guide.md) | [deep-dive](references/blocks/load-balancing/deep-dive.md) |
| **L1 Edge** | `content-delivery` | Pull vs push CDN, cache keys, `Cache-Control`, origin shield, anycast | [guide](references/blocks/content-delivery/guide.md) | [deep-dive](references/blocks/content-delivery/deep-dive.md) |
| **L2 Services** | `api-design` | REST/gRPC/GraphQL, polling vs SSE/WebSocket, cursor pagination, `Idempotency-Key`, errors | [guide](references/blocks/api-design/guide.md) | [deep-dive](references/blocks/api-design/deep-dive.md) |
| **L2 Services** | `service-decomposition` | Monolith vs modular monolith vs microservices, gateway/BFF, discovery, mesh | [guide](references/blocks/service-decomposition/guide.md) | [deep-dive](references/blocks/service-decomposition/deep-dive.md) |
| **L3 State** | `data-storage` | SQL vs NoSQL, PK/SK modeling, indexing, replicas, sharding, denormalization | [guide](references/blocks/data-storage/guide.md) | [deep-dive](references/blocks/data-storage/deep-dive.md) |
| **L3 State** | `caching` | Cache-aside/read-through/write-through/write-back, eviction, stampede/hot-key | [guide](references/blocks/caching/guide.md) | [deep-dive](references/blocks/caching/deep-dive.md) |
| **L3 State** | `blob-store` | Object storage, N-way replication vs erasure coding, multipart, signed URLs, tiering | [guide](references/blocks/blob-store/guide.md) | [deep-dive](references/blocks/blob-store/deep-dive.md) |
| **L3 State** | `sequencer` | Auto-increment, UUIDv4, ULID/UUIDv7, 64-bit Snowflake, ticket server, clock skew | [guide](references/blocks/sequencer/guide.md) | [deep-dive](references/blocks/sequencer/deep-dive.md) |
| **L3 State** | `sharded-counters` | Write-striped counters, HyperLogLog (~12 KB, ~2% error), time-windowed buckets | [guide](references/blocks/sharded-counters/guide.md) | [deep-dive](references/blocks/sharded-counters/deep-dive.md) |
| **L3 State** | `distributed-search` | Crawl/index/query pipeline, inverted index, BM25, shard/replica sizing, typeahead | [guide](references/blocks/distributed-search/guide.md) | [deep-dive](references/blocks/distributed-search/deep-dive.md) |
| **L4 Async** | `messaging-streaming` | Sync vs async, work queues vs pub/sub vs streams, delivery guarantees, backpressure, outbox | [guide](references/blocks/messaging-streaming/guide.md) | [deep-dive](references/blocks/messaging-streaming/deep-dive.md) |
| **L4 Async** | `task-scheduling` | Distributed cron, delay queues, DAGs, worker pull leasing, visibility timeouts, fairness | [guide](references/blocks/task-scheduling/guide.md) | [deep-dive](references/blocks/task-scheduling/deep-dive.md) |
| **L5 Correctness** | `consistency-coordination` | CAP/PACELC, consistency levels, R+W>N quorums, Raft/Paxos, consistent hashing, sagas/2PC | [guide](references/blocks/consistency-coordination/guide.md) | [deep-dive](references/blocks/consistency-coordination/deep-dive.md) |
| **L6 Ops** | `resilience-failure` | Timeouts, backoff+jitter, circuit breakers, bulkheads, degradation, rate limiting (429) | [guide](references/blocks/resilience-failure/guide.md) | [deep-dive](references/blocks/resilience-failure/deep-dive.md) |
| **L6 Ops** | `observability` | Metrics/logs/traces, RED & USE, golden signals, liveness vs readiness, SLOs/error budgets | [guide](references/blocks/observability/guide.md) | [deep-dive](references/blocks/observability/deep-dive.md) |
| **L6 Ops** | `distributed-logging` | Collect → buffer → ship → index → cold archive pipeline, correlation IDs, sampling | [guide](references/blocks/distributed-logging/guide.md) | [deep-dive](references/blocks/distributed-logging/deep-dive.md) |
| **L7 Growth** | `scaling-evolution` | 9-rung bottleneck ladder, compute/storage/network diagnosis, vertical vs horizontal | [guide](references/blocks/scaling-evolution/guide.md) | [scaling-ladder](references/blocks/scaling-evolution/scaling-ladder.md) |

---

## 4. Capacity estimation & numbers that matter

Do not estimate from memory when arithmetic drives an architectural boundary.
Use [references/estimation/numbers-to-remember.md](references/estimation/numbers-to-remember.md)
and [references/estimation/estimation-recipes.md](references/estimation/estimation-recipes.md),
and run the stdlib calculator in `scripts/botec.py` for repeatable sizing:

```bash
python3 scripts/botec.py --dau 150e6 --actions 2 --peak 2 --obj-bytes 1e6 --media-frac 0.10 --retention-days 1825 --server-qps 1000 --json
```

Verify the calculator against its golden fixture with:

```bash
python3 scripts/test_botec.py
```

Core decision-driving thresholds (rules of thumb — validate with workload benchmarks):

| Dimension | Threshold / Rule of thumb | Architectural implication |
|---|---|---|
| Time conversion | `1 day = 86,400 s ≈ 10^5 s` | Fast mental division for `events/day → QPS` |
| Relative latency | CPU (`1×`) vs Memory (`~10×`) vs IO (`~100×`) | Pinpoints whether compute, RAM, or disk/network dominates |
| Cross-region RTT | `~70–150 ms` vs same-DC `~0.5 ms` | Rules out synchronous cross-region quorum reads under `< 50 ms` SLAs |
| Single SQL/RDBMS node | `~1,000 QPS` (point queries) | Exceeding on reads → index/cache/replicas; on writes → shard/NoSQL |
| Key-value node | `~10,000 QPS` | Suits simple key lookups past RDBMS ceiling |
| Cache node (Redis/Memcached) | `~100,000–1,000,000 QPS` | Absorbs read skew; watch hot-key single-node cap |
| Working set vs dataset | `10 GB` fits RAM; `10 TB` needs distribution | Apply 80/20 rule to size cache RAM |
| Availability nines | `99.9%` ≈ 43.8m/mo · `99.99%` ≈ 4.4m/mo · `99.999%` ≈ 26s/mo | Series deps multiply unavailability; parallel redundancy adds nines |

---

## 5. Trade-off framework & mandatory answer contract

Every full or revision system-design response must make the reasoning explicitly
inspectable in the reply itself:

1. **State assumptions and derived numbers first** (labeled with units).
2. **Concrete interface & data model** (at least primary endpoints/messages and
   primary/partition/sort keys).
3. **Decisions & trade-offs table** (at least 3 rows for a full design; every row
   must fill all four columns):

   | Decision | Solves | Worsens | Change it when… |
   |---|---|---|---|
   | Example: Hybrid push/pull feed | Sub-50 ms feed reads for normal users without celebrity write storms | Two read/write paths to maintain and merge | Avg fan-out drops or celebrity threshold shifts (>10k followers) |

   The **Change it when…** column must specify an observable signal or number
   (for example, "write QPS > 50k on one shard" or "p99 > 150 ms") — never "if needed".
4. **Failure modes & degradation path** — name SPOFs, how dependencies fail
   gracefully, and how recovery avoids thundering herds.
5. **Weakest-point & next-scale call-out** — close every design by naming the
   component or assumption that breaks first as load or requirements grow, and
   the exact architectural move at the next order of magnitude.

When handling constraint changes ("curveballs"), follow
[references/method/collaboration-playbook.md](references/method/collaboration-playbook.md):
name the invalidated assumption, bound the blast radius, redesign only the
affected tier, and update the trade-offs table.

---

## 6. Cloud provider modularity

Every building block defaults to its **vendor-neutral (`generic.md`)** recipe.
Only when the user names a specific cloud or runtime should you read that
block's provider file under `references/blocks/<block>/providers/<provider>.md`
(`aws.md`, `azure.md`, `gcp.md`, or `temporal.md` for durable execution in
`messaging-streaming`, `task-scheduling`, and `resilience-failure`).

- Provider files capture managed-service mappings, decision-changing quotas and
  limits, pricing/lock-in trade-offs, and provider-specific pitfalls.
- Treat stated cloud quotas as point-in-time guidance and note to verify against
  current provider documentation before production provisioning.
- If a block has no file for a named provider, state that clearly and use
  `generic.md` rather than inventing a managed service.

---

## 7. Architecture diagramming

Wait until the component list and connections have stabilized before rendering a
polished diagram (use a lightweight ASCII sketch during early exploration).

When ready to generate a visual diagram, follow
[references/method/diagramming.md](references/method/diagramming.md) and the
self-contained HTML+SVG engine:

1. Copy [assets/diagram-template.html](assets/diagram-template.html) to the target
   output `.html` file.
2. Follow [references/diagram/design-system.md](references/diagram/design-system.md):
   - Use the semantic color palette (Client cyan `#22d3ee`, Service emerald
     `#34d399`, Store violet `#a78bfa`, Cache sky `#38bdf8`, Queue/Bus orange
     `#fb923c`, Cloud/Region amber `#fbbf24`, Security/Auth rose `#fb7185`,
     External slate `#94a3b8`).
   - Draw arrows **before** component boxes, mask boxes with an opaque `#0f172a`
     backdrop rect underneath semi-transparent fills, maintain `>= 40px` vertical
     gaps, place legends outside boundary boxes, and keep high-level views to
     ~8–15 components (zoom into separate subsystem diagrams for deep dives).
   - Use plain SVG `<rect>`/`<text>` (avoid `<foreignObject>` for html2canvas
     export compatibility) and keep the two SRI-pinned export scripts intact. Do
     not substitute Mermaid when producing the HTML artifact.
3. For interactive review diagrams (layer toggles, connection filters,
   click-to-comment prompt builder), use
   [references/diagram/interactive.md](references/diagram/interactive.md).

---

## 8. Persistence, self-scoring & definition of done

For durable design work in a repository:

1. Capture scope with [assets/requirements-template.md](assets/requirements-template.md).
2. Structure the architecture document with
   [assets/design-doc-template.md](assets/design-doc-template.md) and persist
   settled artifacts to `docs/design/<system>.md` (confirm path with user if
   unclear).
3. Before declaring a design finished, score it **0–5** across the 7-behavior
   rubric in [references/method/failure-modes.md](references/method/failure-modes.md)
   (Fundamentals/Consistency, Building-Block Mechanics, Requirements Scoping,
   Trade-off Articulation, Scale/Numbers, Failure/Degradation, Collaboration &
   Adaptation) and run the **Quick Diagnostic** table. Explicitly call out the
   weakest dimension and what would raise it.

### Definition of done

A system design task is complete only when:
- [ ] Functional requirements, quantified NFRs, explicit out-of-scope, and
      written assumptions are stated.
- [ ] Peak read/write QPS, storage, bandwidth, and working set are calculated
      with labeled units (`scripts/botec.py` verified if sizing is complex).
- [ ] Concrete API contracts (request/response, pagination, idempotency, error
      envelope) and data keys (PK/SK/indexes/shard key) are defined.
- [ ] Every major choice appears in the `Decision | Solves | Worsens | Change it when…`
      table with concrete triggers.
- [ ] SPOFs, graceful degradation, recovery without stampede, and observability
      SLIs/alerts are addressed.
- [ ] The pre-wrap Coverage Sweep accounted for or explicitly deferred all
      relevant L0–L7 building blocks.
- [ ] Any generated HTML+SVG diagram renders cleanly offline and follows the
      design system rules; any persisted design doc passes its validation gate.
- [ ] The weakest dimension and next-order-of-magnitude bottleneck are stated.

---

## 9. Skill inventory (references, scripts & assets)

- **Method & worked example:** [references/method/](references/method/) (`reasoning-loop.md`, `failure-modes.md`, `tradeoff-framework.md`, `collaboration-playbook.md`, `building-blocks-index.md`, `diagramming.md`, `worked-example-news-feed.md`)
- **Estimation references & deterministic calculator:** [references/estimation/](references/estimation/) (`numbers-to-remember.md`, `estimation-recipes.md`), [scripts/botec.py](scripts/botec.py), [scripts/test_botec.py](scripts/test_botec.py), [expected_outputs/twitter_scale.json](expected_outputs/twitter_scale.json)
- **Building blocks (20 blocks across L0–L7):** [references/blocks/](references/blocks/) (each with `guide.md`, `deep-dive.md` / catalog / ladder, and `providers/{generic,aws,azure,gcp,temporal}.md` where applicable)
- **Diagram engine:** [assets/diagram-template.html](assets/diagram-template.html), [references/diagram/design-system.md](references/diagram/design-system.md), [references/diagram/interactive.md](references/diagram/interactive.md)
- **Document templates:** [assets/requirements-template.md](assets/requirements-template.md), [assets/design-doc-template.md](assets/design-doc-template.md)
