# Nexus Distributed Job Platform

A multi-tenant, PostgreSQL-backed distributed job execution service demonstrating atomic claims, fenced worker leases, retry scheduling, crash recovery, independent API/worker processes, and Prometheus metrics.

**Release:** `1.0.2` — portfolio-grade reference implementation. It is not independently security-certified or production-certified; validate it in your own infrastructure before handling critical workloads.

## Architecture

```mermaid
flowchart LR
  Client --> API[HTTP API + tenant auth]
  API --> DB[(PostgreSQL)]
  DB --> Claim[Atomic SKIP LOCKED claims]
  Claim --> Worker[Worker pool]
  Worker --> Handler[Registered handlers]
  Worker --> DB
  API --> APIM[API metrics]
  Worker --> WM[Worker metrics]
```

## Capabilities

- Tenant-scoped enqueue, list, and get operations with service-layer validation of tenant IDs, retry limits, idempotency keys, and scheduling dates.
- API-key authentication; development-only tenant header fallback.
- Tenant-scoped idempotency keys (body field or `Idempotency-Key` header).
- Atomic concurrent claims with `FOR UPDATE SKIP LOCKED`.
- Per-attempt UUID lease tokens (fencing) prevent stale workers from acknowledging a newer attempt.
- Lease heartbeats, expired-lease recovery, bounded exponential retry, and dead-letter state.
- Versioned PostgreSQL migrations guarded by an advisory lock.
- Separate API and worker processes; worker metrics exposed independently.
- Production startup validation for API and metrics secrets.
- Docker Compose, Kubernetes starter manifests, GitHub Actions CI, k6 load-test scenario, runbook, and ADRs.

## Quick start

Requires Node.js 22+, Docker Compose, and npm. The sample `DATABASE_URL` targets the Compose service `postgres`; if running Node directly on your host, change the hostname to `localhost`.

```bash
cp .env.example .env
# Replace API_KEYS and METRICS_TOKEN with unique random secrets.
docker compose up --build -d
```

Scale worker processes with `docker compose up --build -d --scale worker=3`.

## Submit a job

```bash
curl -X POST http://localhost:3000/v1/jobs \
  -H 'content-type: application/json' \
  -H 'authorization: Bearer replace-with-your-api-key' \
  -H 'idempotency-key: echo-001' \
  -d '{"type":"demo.echo","payload":{"message":"hello"}}'
```

## API

| Method | Path | Description |
|---|---|---|
| GET | `/health/live` | Process liveness |
| GET | `/health/ready` | PostgreSQL readiness |
| GET | `/metrics` | API Prometheus metrics |
| POST | `/v1/jobs` | Enqueue a job |
| GET | `/v1/jobs` | List tenant jobs |
| GET | `/v1/jobs/:id` | Get tenant-scoped job |

Worker Prometheus metrics listen on port `9464` inside each worker container network namespace; scrape each worker instance privately.

## Engineering contract

Delivery is **at least once**, not exactly once. Fencing prevents stale database acknowledgements, but cannot undo an external side effect that occurred before a worker crash. Handlers that call external systems must be idempotent or use an outbox/inbox pattern.

See `docs/system-design.md`, `docs/security.md`, `docs/operations.md`, and `docs/adr/`.

## Verification

```bash
npm install
npm run check
npm run test:integration # requires disposable PostgreSQL via DATABASE_URL
k6 run load/k6-jobs.js   # requires a running stack and k6
```

The GitHub Actions CI workflow is configured to run dependency audit, database migrations, typecheck, unit/integration tests, and build. Database integration tests are explicitly environment-dependent. Do not interpret a green unit-test run as proof of production readiness.
