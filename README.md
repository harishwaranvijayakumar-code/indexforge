# IndexForge · [Try IndexForge](https://indexforge-awp2.onrender.com)

[![CI](https://img.shields.io/badge/IndexForge%20CI-passing-2ea44f?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/harishwaranvijayakumar-code/indexforge)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Backend](https://img.shields.io/badge/Backend-Django%205.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Source DB](https://img.shields.io/badge/Source%20DB-PostgreSQL%2017-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Search](https://img.shields.io/badge/Search-OpenSearch%203.9-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)](https://opensearch.org/)
[![Quality](https://img.shields.io/badge/Quality-Ruff%20%2B%20pytest-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)](https://docs.astral.sh/ruff/)

**IndexForge** is a fault-tolerant search-index management service that keeps derived OpenSearch indexes synchronized with authoritative PostgreSQL records across worker crashes, upstream search outages, and live schema rebuilds. It combines a transactional outbox, claim-token worker fencing, atomic alias cutovers, and an SSRF-hardened web crawler behind an operational dashboard.

> **Consistency & Hosting Note:** IndexForge trades immediate search visibility for durable recoverability—committed PostgreSQL mutations are eventually consistent with OpenSearch. The public demo runs on Render's free web tier backed by Aiven PostgreSQL and OpenSearch, where background workers execute on scheduled invocations rather than an always-on daemon.

---

## 1. Problem Formulation: Dual Writes & Zero-Downtime Index Cutover

Because PostgreSQL and OpenSearch do not share a distributed atomic transaction, naive dual writes create silent divergence whenever the application crashes or OpenSearch rejects a request post-commit:

```text
Naive Dual Write (Unsafe)                 Transactional Outbox (IndexForge)
─────────────────────────                 ─────────────────────────────────
1. COMMIT PostgreSQL   ──► [OK]           1. BEGIN TX
2. Index OpenSearch    ──► [FAIL]            ├── Write Document
                                             ├── Write OutboxEvent
Result: Silent index drift;               2. COMMIT TX (Atomic intent)
        document is unsearchable.         3. Async Worker ──► OpenSearch (Retryable)
```

IndexForge addresses three coupled infrastructure failure modes:
1. **Lost Indexing Intent:** Persisting `Document` mutations and `OutboxEvent` records in a single PostgreSQL transaction guarantees that no committed write is ever lost before indexing.
2. **Stale Worker Completions:** Workers claim outbox batches using fenced claim tokens and processing timeouts (`OUTBOX_PROCESSING_TIMEOUT_SECONDS`), preventing a delayed or partitioned worker from overwriting state after another worker reclaims the batch.
3. **Incomplete Rebuilds:** Rebuilding an index in place exposes users to partial results. IndexForge constructs and validates a candidate index generation before atomically repointing the read alias (`indexforge-documents`).

---

## 2. System Architecture & Data Model

### Ingestion, Outbox, and Alias Topology

```text
  ┌──────────────────────────┐       ┌──────────────────────────────────────────┐
  │     Django Dashboard     │──────►│              PostgreSQL 17               │
  │      & REST APIs         │       │  Collection │ Document │ Outbox │ Crawl  │
  └────────────┬─────────────┘       └───────┬──────────────────────────┬───────┘
               │                             │ (Poll & Claim)           │ (Poll & Claim)
               ▼                             ▼                          ▼
  ┌──────────────────────────┐       ┌───────────────┐          ┌───────────────┐
  │    Search Query API      │       │ Outbox Worker │          │ Crawl Worker  │
  │     (/api/search/)       │       │ (Claim-Fenced)│          │ (SSRF-Safe)   │
  └────────────┬─────────────┘       └───────┬───────┘          └───────┬───────┘
               │                             │ (Bulk Upsert)            │ (Persist Docs)
               ▼                             ▼                          │
  ┌──────────────────────────────────────────────────┐                  │
  │                  OpenSearch 3.9                  │◄─────────────────┘
  │   Alias: [indexforge-documents]                  │
  │     ├──► Active:    indexforge-documents-v1      │
  │     └──► Candidate: indexforge-documents-v2      │
  └──────────────────────────────────────────────────┘
```

### Core Persistence Schema

| Entity | Store | Architectural Role |
| :--- | :--- | :--- |
| `Collection` | PostgreSQL | Logical namespace partitioning indexed documents. |
| `Document` | PostgreSQL | Authoritative source record populated via API ingestion or crawl jobs. |
| `OutboxEvent` | PostgreSQL | Durable indexing intent with attempt counters, retry backoff, and claim-token fencing. |
| `CrawlJob` | PostgreSQL | Queued web-discovery job with heartbeat timestamps for stale-worker detection. |
| `Index / Alias` | OpenSearch | Derived search projection; queries target the stable alias (`OPENSEARCH_ALIAS`) during rebuilds and rollbacks. |

### HTTP Control & Telemetry Surface

| Method | Endpoint | Semantics |
| :--- | :--- | :--- |
| `GET` | `/` | Operational dashboard (`Search`, `Discovery`, `Crawl`, `Platform`, `Activity`). |
| `GET` | `/health/` | **Liveness probe:** confirms the Django/Gunicorn process is responsive. |
| `GET` | `/ready/` | **Readiness probe:** verifies PostgreSQL and OpenSearch cluster health (`200 OK` vs. `503 Service Unavailable`). |
| `GET` | `/api/search/` | Queries the active OpenSearch alias across ingested collections. |
| `GET` | `/api/monitoring/outbox/` | Exposes pending, failed, and deferred outbox event counts for operational alerting. |
| `GET` / `POST` | `/api/crawl/jobs/`, `/create/` | Submits and inspects bounded website-crawling jobs. |

### Repository Layout

```text
indexforge/
├── .github/workflows/ci.yml       # Ruff format/lint + Django check + pytest against PostgreSQL
├── config/                        # Settings, URL routing, liveness/readiness views, WSGI/ASGI
├── documents/
│   ├── models.py                  # Collection, Document, OutboxEvent, CrawlJob schemas
│   ├── worker.py                  # Claim-fenced outbox batch processor and backoff logic
│   ├── index_manager.py           # Index generation creation, validation, alias swap, rollback
│   ├── search_client.py           # TLS-verified OpenSearch client wrapper
│   ├── monitoring.py              # Outbox telemetry aggregation
│   └── management/commands/       # process_outbox, retry_outbox, rebuild_index, rollback_index,
│                                  # crawl_site, process_crawl_jobs
├── tests/                         # Automated health, outbox, and indexing test suite
├── docker-compose.yml             # Local PostgreSQL 17 and OpenSearch 3.9 containers
└── pyproject.toml                 # Ruff formatting and linting configuration
```

---

## 3. Correctness Invariants & Security Guardrails

### Distributed & Data Invariants
* **Atomic Source-to-Intent Commit:** Every `Document` creation or update commits its corresponding `OutboxEvent` in the same PostgreSQL transaction; rolled-back writes never emit orphan indexing events.
* **Idempotent At-Least-Once Indexing:** Outbox retries upsert documents by deterministic source identifiers, converging to identical search state under repeated delivery.
* **Claim-Token Fencing:** Workers stamp claimed events with unique tokens and bounded timeouts (`OUTBOX_PROCESSING_TIMEOUT_SECONDS`), rejecting completions from stale workers after lease expiration.
* **Atomic Alias Cutover:** `rebuild_index` populates and validates a candidate index before repointing `OPENSEARCH_ALIAS`; `rollback_index` reverts the alias to the prior generation without re-indexing.

### SSRF & Crawler Boundaries
Website crawling (`HTTPX` + `Beautiful Soup`) enforces strict network isolation to prevent Server-Side Request Forgery (SSRF) and unbounded traversal:
* **Public DNS & Destination Pinning:** Resolves target hostnames prior to connection, rejects private/loopback/reserved IP ranges, and pins the validated destination IP.
* **Redirect & Scope Containment:** Disables automatic HTTP redirects, restricts traversal strictly to the seed host, obeys `robots.txt`, and caps fetched page and response byte budgets.

---

## 4. Empirical Baseline & Verification

### Recorded Load-Test Baseline
In a 60-second local benchmark against the running stack (5 concurrent workers), IndexForge recorded zero failed requests across 183 operations:

| Concurrent Users | Duration | Total Requests | Error Rate | Throughput | Mean | $p_{50}$ | $p_{95}$ | Max |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `5` | `60 s` | `183` | `0.00%` (0 failed) | `3.19 req/s` | `36 ms` | `31 ms` | `63 ms` | `904 ms` |

*(Baseline reflects a single local Docker Compose run and serves as a reference point rather than a hosted SLA.)*

### CI & Local Verification Suite

```powershell
# Static formatting and lint gates
ruff format --check .
ruff check .

# Django configuration, static assets, and pytest suite
python manage.py check
python manage.py collectstatic --noinput
python -m pytest -q
```

---

## 5. Local Development, Operations & Deployment

### Local Setup (Windows PowerShell)

```powershell
git clone [https://github.com/harishwaranvijayakumar-code/indexforge.git](https://github.com/harishwaranvijayakumar-code/indexforge.git)
cd indexforge
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env

# Start PostgreSQL (127.0.0.1:5432) and OpenSearch ([http://127.0.0.1:9200](http://127.0.0.1:9200))
docker compose up -d postgres opensearch
python manage.py migrate
python manage.py check
python manage.py runserver
```

Verify liveness and dependency readiness at `http://127.0.0.1:8000/health/` and `http://127.0.0.1:8000/ready/`.

### Worker & Index Lifecycle CLI

```powershell
# Process one outbox batch and exit (defaults to OUTBOX_BATCH_SIZE)
python manage.py process_outbox --batch-size 10

# Re-queue eligible failed/deferred outbox events
python manage.py retry_outbox

# Process a single queued crawl job and exit (or omit --once for continuous polling)
python manage.py process_crawl_jobs --once

# Zero-downtime candidate index rebuild and alias rollback
python manage.py rebuild_index
python manage.py rollback_index
```

### Production Deployment (Render + Aiven)

* **Build Command:** `pip install -r requirements.txt && python manage.py collectstatic --noinput`
* **Start Command:** `gunicorn config.wsgi:application --bind 0.0.0.0:$PORT`

| Subsystem | Environment Variables |
| :--- | :--- |
| **Django Security** | `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=False`, `DJANGO_ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `DJANGO_SECURE_SSL_REDIRECT` |
| **Aiven PostgreSQL** | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_SSLMODE` |
| **Aiven OpenSearch** | `OPENSEARCH_URL`, `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`, `OPENSEARCH_INDEX`, `OPENSEARCH_ALIAS` |
| **Outbox Tuning** | `OUTBOX_BATCH_SIZE`, `OUTBOX_MAX_ATTEMPTS`, `OUTBOX_RETRY_BASE_SECONDS`, `OUTBOX_PROCESSING_TIMEOUT_SECONDS` |

---

## 6. Operational Boundaries

* **Eventual Search Consistency:** Committed source writes do not appear in `/api/search/` until `process_outbox` drains the corresponding event into OpenSearch.
* **Scheduled vs. Daemon Execution:** On Render's free web tier, background management commands (`process_outbox`, `process_crawl_jobs --once`) do not run continuously unless triggered via an external scheduler; indexing lag equals the scheduling interval.
* **Bounded Crawl Coverage:** Submitting a seed URL in the search input executes a search query rather than initiating a crawl; crawl jobs only index static HTML pages reachable within same-host, `robots.txt`, and page-budget limits.
