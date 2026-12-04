# Snip

![ci](https://github.com/agarwalnishi/Snip/actions/workflows/ci.yml/badge.svg)

A high-throughput URL shortener with a Redis cache-aside layer, built with FastAPI, PostgreSQL, Redis and Docker.

**Results:** with the cache on, p95 redirect latency fell from **300 ms to 13 ms** and throughput rose from **568 to 1,236 requests per second**, at a **93.3% cache hit rate** over 147,694 requests. See [Benchmark](#benchmark).

## Features

- Short links with random 7-character base62 codes, custom aliases and optional expiry
- Duplicate long URLs return the same code, detected with a SHA-256 hash
- Redis cache in front of PostgreSQL, including negative caching of unknown codes
- Click counting off the request path, batch-flushed to PostgreSQL every 10 seconds
- Per-IP rate limiting on link creation (10 per minute)
- Keeps redirecting from PostgreSQL if Redis goes down
- Live metrics at `/metrics` in Prometheus format
- 26 integration tests against real PostgreSQL and Redis, run in GitHub Actions on every push

## How it works

```mermaid
flowchart LR
    U[Browser] --> A[FastAPI, 4 workers]
    A -->|1. look up code| C[(Redis cache)]
    A -->|2. only on a miss| P[(PostgreSQL)]
    A -->|count click| K[(Redis counters)]
    K -->|batch flush every 10 s| P
```

On a cache hit, a redirect is two Redis calls and never touches PostgreSQL.

## API

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/shorten` | Create a short link. Body: `url`, optional `alias`, optional `expires_in_minutes` |
| GET | `/{code}` | 302 redirect to the long URL (404 unknown, 410 expired) |
| GET | `/stats/{code}` | Link details and click count |
| GET | `/metrics` | Cache hits, misses, 404s and the live hit ratio (Prometheus format) |
| GET | `/health` | Checks PostgreSQL and Redis |

Example:

```bash
curl -X POST localhost:8000/shorten -H "Content-Type: application/json" -d '{"url": "https://github.com"}'
```

## Run it

```bash
docker compose up -d --build
```

Then open http://localhost:8000/docs for the interactive API page.

## Run the tests

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
docker compose up -d db redis
pytest -v
```

26 integration tests run against real PostgreSQL and Redis with a clean state per test, including one that simulates a Redis outage. Two more unit tests cover the base62 encoder.

## Benchmark

Locust, 50 users for 2 minutes against 4 Uvicorn workers in Docker, on a Windows laptop. 10,000 seeded links; traffic is 90% to 200 popular links, 8% to any link and 2% to codes that don't exist.

| Run | Requests | Throughput | p50 (ms) | p95 (ms) | Cache hit rate |
| --- | --- | --- | --- | --- | --- |
| Cache off | 67,639 | 568 req/s | 14 | 300 | n/a |
| Cache on | 147,694 | 1,236 req/s | 6 | 13 | 93.3% |

The 2% of requests to codes that don't exist return 404 by design; Locust reports them as failures. Locust and the API shared one laptop's CPU, so absolute latencies are higher than on dedicated hardware; the comparison between the two runs is what matters.

To reproduce:

```bash
python -m loadtest.seed
CACHE_ENABLED=false docker compose up -d --force-recreate api
locust -f loadtest/locustfile.py --host http://localhost:8000 --headless -u 50 -r 10 -t 2m
```

Then repeat with `CACHE_ENABLED=true`.

## Design decisions

- **302, not 301.** Browsers cache a 301 permanently, which would skip click counting and make links impossible to expire or change.
- **Random base62 codes.** 7 characters give 62^7 (about 3.5 trillion) codes. Random rather than sequential, so links can't be guessed by counting. Collisions are retried.
- **Cache-aside with negative caching.** Unknown codes are cached as "not found" for 60 seconds, so scans for random codes can't hammer PostgreSQL. Creating a link clears its cache entry, which fixed a stale-404 bug that negative caching introduced.
- **TTL capped at expiry.** A cached link never outlives its expiry time.
- **Batched click counting.** Clicks go into a Redis hash and reach PostgreSQL in one UPDATE every 10 seconds. Each batch is taken with an atomic RENAME, so no click is counted twice. Trade-off: up to 10 seconds of clicks can be lost if Redis crashes, which is acceptable for analytics.
- **Redis is optional, not a single point of failure.** If Redis goes down, lookups fall back to PostgreSQL and click counting is skipped, so redirects keep working.
- **Metrics shared across workers.** Counters live in Redis, so `/metrics` shows one total for all 4 workers rather than one per process.
- **Fixed-window rate limiting.** 10 link creations per IP per minute. Simple and cheap; the trade-off is a possible burst of 20 across a minute boundary. Redirects are never limited.

## Project structure

```text
app/        FastAPI app: routes, cache, click counting, metrics, rate limiting
tests/      pytest integration tests
loadtest/   Locust load test and seed script
docker/     database init script
.github/    CI workflow
```

## Tech

Python 3.13, FastAPI, SQLAlchemy 2 (async) with asyncpg, PostgreSQL 16, Redis 7, Docker Compose, pytest, Locust, GitHub Actions.

## License

MIT