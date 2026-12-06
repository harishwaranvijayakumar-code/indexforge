# IndexForge · [Try IndexForge](https://indexforge-awp2.onrender.com)

![Python](https://img.shields.io/badge/Python-3.13%20%7C%20Django%205.2-3776AB?style=flat-square&logo=python&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-PostgreSQL%2017%20%7C%20OpenSearch%203.9-336791?style=flat-square&logo=postgresql&logoColor=white)
![Crawling](https://img.shields.io/badge/Crawler-HTTPX%20%7C%20BeautifulSoup-60D0E4?style=flat-square)
![CI](https://img.shields.io/badge/CI-pytest%20%7C%20Ruff-2ea043?style=flat-square)

**IndexForge** is a search-index synchronization and lifecycle management service engineered to keep OpenSearch indices convergent with authoritative PostgreSQL records across partial failures, redelivered events, stale background workers, and alias cutovers. Rather than assuming cross-store atomicity or exact-once transport, it formalizes durable indexing intent, idempotent retry semantics, and gated index replacement as explicit systems invariants[span_0](start_span)[span_0](end_span).

---

## Problem Formulation & Thesis

Updating a relational store and a search engine sequentially creates an irreducible dual-write window: if PostgreSQL commits and OpenSearch fails, the derived index lags behind ground truth; reversing the sequence risks exposing uncommitted mutations. Compounding this failure surface, workers can stall mid-batch, redeliver events after transient faults, or promote an incomplete index rebuild[span_1](start_span)[span_1](end_span).

IndexForge resolves this decoupling through transactional event persistence, claim-fenced batch execution, and alias-indirected index lifecycles:

```text
PostgreSQL Transaction (Collection / Document + OutboxEvent)
  ──▶ Claim-Fenced Outbox Worker (retries, backoff, timeouts) ──▶ OpenSearch Index / Alias
                                                                        ▲
Restricted Web Crawler (HTTPX / BeautifulSoup) ──▶ PostgreSQL Docs ─────┘
```

---

## Architectural Design & Correctness Invariants

The codebase cleanly partitions authoritative domain storage, asynchronous batch workers, index lifecycle management, and operational telemetry[span_2](start_span)[span_2](end_span):

```text
indexforge/
├── .github/workflows/ci.yml           # Ruff format/lint, Django checks, migrations, pytest on PG
├── config/                            # Django settings, URLs, WSGI/ASGI entrypoints
├── documents/
│   ├── models.py                      # Collection, Document, OutboxEvent, CrawlJob
│   ├── worker.py                      # Batch outbox execution, retries, timeouts, claim tokens
│   ├── search_client.py               # OpenSearch client (HTTP local / HTTPS + TLS & auth hosted)
│   ├── index_manager.py               # Index generation naming & alias bindings (default v1)
│   ├── monitoring.py                  # Outbox operational metrics & retry configuration
│   └── management/commands/           # process_outbox, retry_outbox, process_crawl_jobs,
│                                      # crawl_site, rebuild_index, rollback_index
├── templates/ & documents/static/     # Operational dashboard (Search, Discovery, Crawl,
│                                      # Platform, Activity) served via WhiteNoise
└── tests/                             # Automated test suite
```

### Core Systems Invariants
* **Authoritative Source & Atomic Intent:** PostgreSQL remains the sole source of truth (`Collection`, `Document`). Each state transition records an `OutboxEvent` within the same database transaction, ensuring indexing intent neither outlives a rolled-back write nor vanishes on process termination.
* **At-Least-Once Idempotency & Claim Fencing:** Because workers may crash after mutating OpenSearch but before acknowledging completion, indexing operations rely on stable document identities. Retries are bounded by maximum attempt ceilings, base backoff delays, batch sizes, and processing timeouts, while claim tokens prevent stalled workers from finalizing reclaimed events.
* **Alias-Gated Index Replacement:** Candidate generations (defaulting to `indexforge-documents-v1` behind alias `indexforge-documents`) are constructed, populated, and validated prior to mutating the active alias. If post-cutover anomalies emerge, `rollback_index` restores the prior generation without application-level redeployments.
* **Bounded Ingestion & Dependency Probes:** The web crawler enforces same-host containment, `robots.txt` compliance, page/byte caps, disabled automatic redirects, public DNS resolution, destination pinning, and stale-job eviction. Operational state is exposed through `/health/` (process liveness) and `/ready/` (PostgreSQL and OpenSearch connectivity).[span_3](start_span)[span_3](end_span)

### Interfaces & Operational Controls

| Surface | Endpoint / Command | Operational Role |
| :--- | :--- | :--- |
| Dashboard & Admin | `GET /`, `GET /admin/` | Search, Discovery, Crawl, Platform, and Activity workspace |
| Liveness & Readiness | `GET /health/`, `GET /ready/` | App responsiveness vs. PostgreSQL & OpenSearch readiness (`200` / `503`) |
| Search & Telemetry | `/api/search/`, `GET /api/monitoring/outbox/` | Query active alias and inspect pending/failed outbox metrics |
| Crawl Control Plane | `/api/crawl/jobs/`, `/api/crawl/jobs/create/` | Enqueue and audit bounded website crawl jobs |
| Outbox & Index CLI | `process_outbox`, `retry_outbox`, `rebuild_index`, `rollback_index` | One-shot batch execution, recovery, candidate rebuilds, and rollbacks |
| Crawl Worker CLI | `process_crawl_jobs [--once]`, `crawl_site` | Single-job (`--once`) or continuous polling crawl execution[span_4](start_span)[span_4](end_span) |

---

## Empirical Baseline & Epistemic Boundaries

In a recorded local load test (`5` concurrent users over `60` seconds, `183` requests, `0` failures), IndexForge sustained `3.19 req/s` with `36 ms` mean latency (`31 ms` median, `63 ms` p95, `904 ms` max)[span_5](start_span)[span_5](end_span).

Consistent with rigorous systems evaluation, that single local run characterizes one controlled environment rather than a production SLA[span_6](start_span)[span_6](end_span). IndexForge deliberately trades immediate read-after-write search visibility for durable eventual consistency across PostgreSQL and OpenSearch, provides at-least-once rather than exact-once delivery, and relies on explicit external scheduling when deployed on free-tier infrastructure (Render web service + Aiven PostgreSQL/OpenSearch) where idle instances suspend and persistent background workers are absent[span_7](start_span)[span_7](end_span).

---

## Local Verification & Deployment

### Local Environment (PowerShell)
```powershell
git clone [https://github.com/harishwaranvijayakumar-code/indexforge.git](https://github.com/harishwaranvijayakumar-code/indexforge.git)
cd indexforge
python -m venv .venv
.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
docker compose up -d postgres opensearch
python manage.py migrate
python manage.py check
python manage.py runserver
```

### Static Analysis & Test Suite
```powershell
ruff format --check .
ruff check .
python manage.py check
python manage.py collectstatic --noinput
python -m pytest -q
```

### Production Topology (Render + Aiven)
* **Build Command:** `pip install -r requirements.txt && python manage.py collectstatic --noinput`
* **Start Command:** `gunicorn config.wsgi:application --bind 0.0.0.0:$PORT`[span_8](start_span)[span_8](end_span)

| Subsystem | Configuration Variables |
| :--- | :--- |
| Django | `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `DJANGO_SECURE_SSL_REDIRECT` |
| PostgreSQL | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_SSLMODE` |
| OpenSearch | `OPENSEARCH_URL`, `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`, `OPENSEARCH_INDEX`, `OPENSEARCH_ALIAS` |
| Outbox Worker | `OUTBOX_BATCH_SIZE`, `OUTBOX_MAX_ATTEMPTS`, `OUTBOX_RETRY_BASE_SECONDS`, `OUTBOX_PROCESSING_TIMEOUT_SECONDS`[span_9](start_span)[span_9](end_span) |
