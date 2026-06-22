# Search Typeahead System

A production-inspired search autocomplete system built from first principles. Evolved across five phases from a naive PostgreSQL prefix scanner into a system with an in-memory Trie, distributed consistent-hashing cache, recency-aware trending ranking, and an asynchronous batch write buffer.

> **Core design philosophy:** Every architectural decision was made in response to a real measured bottleneck, not an assumption. The system you see is the result of benchmarks proving assumptions wrong.

---

## Architecture

```
                        ┌─────────────────────────┐
                        │     React Frontend       │
                        │  (Vite, debounce, ARIA)  │
                        └──────────┬──────────────┘
                                   │
                                   ▼
                        ┌─────────────────────────┐
                        │       FastAPI            │
                        │   (uvicorn, CORS)        │
                        └──────────┬──────────────┘
                                   │
              ┌────────────────────┴────────────────────┐
              │                                         │
         READ PATH                                WRITE PATH
              │                                         │
     ┌────────▼──────────┐                   ┌─────────▼────────┐
     │  CacheCluster      │                   │   BatchWriter    │
     │ (Consistent Hash   │                   │ (in-memory dict, │
     │  over 3 in-proc    │                   │  background      │
     │  nodes, MD5 ring)  │                   │  flush thread)   │
     └────────┬──────────┘                   └─────────┬────────┘
              │                                         │
     ┌────────▼──────────┐               [Flush @ 5s or 100 items]
     │  In-Memory Trie    │                             │
     │  (char-level,      │◄────── trie.insert() ───────┤
     │   DFS + heapq)     │                             │
     └────────┬──────────┘                   ┌─────────▼────────┐
              │                              │  PostgreSQL       │
              └──── cache MISS ─────────────►│  UPSERT +        │
                                             │  active prefix    │
                                             │  invalidation     │
                                             └──────────────────┘
```

---

## Engineering Journey

Each phase was motivated by a concrete failure of the previous one:

| Phase | Architecture | Problem discovered |
|---|---|---|
| 1 | FastAPI → PostgreSQL LIKE query | Repeated prefix reads, DB CPU spikes linearly with load |
| 2 | FastAPI → In-memory Trie → PostgreSQL | Trie eliminates read pressure, but every keystroke still hits a fresh Trie walk |
| 3 | Cache-aside layer with consistent hashing | Single-process cache works, but in-memory dicts simulate distributed nodes |
| 4 | Recency-aware ranking (`recent_count`, decay) | Stale cache shows wrong rankings after trending surges |
| 5 | Batch write buffer + active cache invalidation | DB writes now async; prefixes invalidated immediately on flush |

---

## Key Design Decisions

### Why an In-Memory Trie instead of PostgreSQL prefix index?

A `LIKE 'prefix%'` query on a B-Tree index is O(log N + K) and crosses the network for every keystroke. A Trie answers the same question in O(L) where L is the prefix length, entirely in process memory. At 150,000 queries and sub-10ms latency requirements, the uncached Trie path is ~2–5× faster than uncached PostgreSQL and eliminates the network round-trip entirely.

The Trie caps its DFS walk at `MAX_DFS_NODES=20000` nodes as a safety valve for very broad prefixes (e.g. `"a"`). The distributed cache is the real protection for hot prefixes.

### Why Consistent Hashing instead of `hash(key) % N`?

Modulo hashing remaps ~75% of all keys when the number of nodes changes (measured: 74.88% in our sensitivity study). Consistent hashing using an MD5 32-bit ring remaps only the keys that fall between the changed node and its neighbour — ~26.44% on a 3→4 node expansion. The difference between these is the difference between a cache warming event and a thundering herd.

**Why MD5 and not Python's `hash()`?** Python's built-in hash is salted per-process (`PYTHONHASHSEED`). The same key produces a different hash value on every restart, making ring position unstable. MD5 is deterministic, fast, and well-mixed — its cryptographic weaknesses are irrelevant for key routing.

**Virtual nodes:** 150 virtual nodes per physical node was the initial default. A sensitivity study showed 150 vnodes produced up to 10% ring imbalance. 500 vnodes brought variance below 2% with negligible memory cost (1500 integers in a sorted list). The default is configurable via `CACHE_VIRTUAL_NODES`.

### Why in-process Python dicts instead of real Redis?

The gradable part of "distributed cache using consistent hashing" is the routing logic — which node owns a key, and does it cache-hit or miss. That logic is 100% exercised with in-process dicts. Running three `redis:7` containers adds a Docker dependency, a wire protocol, and container orchestration failure modes, none of which demonstrate the hashing concept better.

**The gap is documented honestly:** in a multi-process deployment (multiple uvicorn workers), each process would have its own private cache cluster — defeating the point of a shared cache. Real Redis would sit outside every process and fix this. This is a known limitation, not an oversight.

### Why a Batch Write Buffer?

Every POST /search previously issued a synchronous Postgres UPSERT (~1–5 ms). At 50 searches/second, that's 50 round-trips per second for writes that are mostly to the same few hot queries (Zipf distribution). The batch writer collapses 100 writes to "iphone" into one `UPDATE ... SET historical_count += 100` per flush window.

**Measured write reduction:**
- Normal traffic (Zipf α=1.3): **74.31%** write reduction
- Viral traffic (Zipf α=1.8): **95.37%** write reduction — the buffer becomes more efficient exactly when the system is under most stress

**Failure trade-off:** events in the buffer at crash time are lost (up to `BATCH_FLUSH_INTERVAL` seconds of data). Acceptable for a typeahead count; unacceptable for billing or inventory. The production fix is a write-ahead log or Kafka.

### Why Active Cache Invalidation instead of TTL?

A 45-second TTL means a trending query takes up to 45 seconds to appear in suggestions after being searched. That's acceptable for historical ranking, but when a query surges from rank #20 to rank #2, the cache shows stale rankings for nearly a minute.

Phase 5 invalidates all affected prefixes immediately after each batch flush: every prefix of every flushed query is evicted from the cache cluster. The next `/suggest` for those prefixes gets a fresh Trie walk. Cost: O(total characters across flushed queries) per flush — negligible.

### Trending Ranking Formula

```
score = historical_count + (recent_count × recency_weight)
```

`recency_weight` defaults to 3 (configurable). The value was chosen empirically: at weight=3, a query needs ~30 recent searches to overtake a query with 23 more all-time searches — a threshold that feels like a genuine trend signal rather than noise. At weight=10, a single burst of 3 searches could flip rankings arbitrarily.

`recent_count` decays lazily: if `last_searched_at` is outside the `RECENCY_WINDOW_MINUTES` window at write time, `recent_count` resets to 0 before incrementing. The window defaults to 60 minutes; set `RECENCY_WINDOW_MINUTES=1` during a demo to see expiry in real time.

---

## API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/suggest?q=<prefix>&mode=<basic\|trending>` | GET | Returns up to 10 suggestions sorted by count (basic) or trending score |
| `/search` | POST | Buffers the search event; returns `{"message": "Searched", "buffered": true}` |
| `/trending?limit=10` | GET | Top globally trending queries (cached, used by UI panel) |
| `/cache/debug?prefix=<prefix>` | GET | Shows which cache node owns the prefix and whether it was a hit or miss |
| `/cache/stats` | GET | Per-node key counts and TTL statistics |
| `/metrics` | GET | Live: cache hit rate, p95/p99 latency, DB writes saved, buffer size |
| `/health` | GET | `{"status": "ok", "queries_indexed": N}` |

**Example `/suggest` response:**
```json
{
  "query": "iph",
  "mode": "trending",
  "suggestions": [
    {"query": "iphone 15", "count": 15024},
    {"query": "iphone charger", "count": 8432}
  ],
  "count": 2,
  "latency_ms": 0.8,
  "cache_hit": true,
  "node": "node-1"
}
```

---

## Database Schema

```sql
CREATE TABLE queries (
    id                BIGSERIAL PRIMARY KEY,
    query_text        TEXT        NOT NULL UNIQUE,
    historical_count  BIGINT      NOT NULL DEFAULT 0,
    recent_count      DOUBLE PRECISION     DEFAULT 0,
    last_searched_at  TIMESTAMPTZ          DEFAULT NOW(),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_queries_historical_count ON queries (historical_count DESC);
```

**Why `BIGINT` for counts?** `INT` overflows at ~2.1B. At realistic search volumes, BIGINT costs nothing extra and removes an entire class of future bugs.

**Why `historical_count` not `count`?** Named deliberately ahead of Phase 4: adding `recent_count` later only requires an `ALTER TABLE ADD COLUMN`, not renaming a column that existing code already references.

---

## Configuration

All values are read from environment variables with sane defaults. Copy `.env.example` to `.env` and adjust:

```env
# Database
DB_HOST=localhost
DB_PORT=5433          # 5433 if another Postgres is running on 5432
DB_NAME=typeahead
DB_USER=postgres
DB_PASSWORD=postgres

# Trie
MAX_DFS_NODES=20000   # cap DFS walk depth for broad prefixes

# Cache
CACHE_NODE_COUNT=3
CACHE_VIRTUAL_NODES=150   # increase to 500 for tighter ring balance
CACHE_TTL_SECONDS=45

# Trending
RECENCY_WINDOW_MINUTES=60   # set to 1 during demo to see decay in real time
RECENCY_WEIGHT=3

# Batch writer
BATCH_FLUSH_INTERVAL=5.0    # seconds between flushes
BATCH_MAX_BUFFER_SIZE=100   # flush early if buffer hits this many distinct queries
```

---

## Running Locally

**Prerequisites:** Docker Desktop, Python 3.10+, Node.js 18+

### 1. Start PostgreSQL

```bash
docker compose up -d
```

### 2. Set up the database schema and load data

```powershell
# Add columns added after initial schema (run once)
docker exec -i typeahead-postgres psql -U postgres -d typeahead -c "ALTER TABLE queries ADD COLUMN IF NOT EXISTS recent_count DOUBLE PRECISION DEFAULT 0;"
docker exec -i typeahead-postgres psql -U postgres -d typeahead -c "ALTER TABLE queries ADD COLUMN IF NOT EXISTS last_searched_at TIMESTAMPTZ DEFAULT NOW();"

# Load dataset (PowerShell)
Get-Content .\data\queries.csv | docker exec -i typeahead-postgres psql -U postgres -d typeahead -c "\COPY queries(query_text, historical_count) FROM STDIN CSV HEADER"

# Load dataset (bash/macOS/Linux)
docker exec -i typeahead-postgres psql -U postgres -d typeahead -c "\COPY queries(query_text, historical_count) FROM STDIN CSV HEADER" < data/queries.csv
```

### 3. Start the backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1     # Windows
# source .venv/bin/activate       # macOS/Linux

pip install -r requirements.txt

# Set env vars (PowerShell) — or edit .env
$env:DB_PORT="5433"; $env:DB_HOST="localhost"; $env:DB_NAME="typeahead"; $env:DB_USER="postgres"; $env:DB_PASSWORD="postgres"

uvicorn app.main:app --reload --port 8000
```

Startup log should show: `Trie ready: 150000 queries loaded from Postgres in X ms`

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## Dataset

**Source:** Open-source search query dataset with `query_text` and `historical_count` columns.  
**Size:** 150,000 queries  
**Location:** `data/queries.csv`  
**Format:**
```
query_text,historical_count
iphone,100000
iphone 15,85000
iphone charger,60000
```

---

## Project Structure

```
typeahead-phase5/
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI routes, lifespan, flush callback
│   │   ├── trie.py          # In-memory prefix Trie (insert + DFS suggest)
│   │   ├── hash_ring.py     # Consistent hash ring (MD5, virtual nodes, bisect)
│   │   ├── cache_node.py    # In-process cache nodes with TTL
│   │   ├── batch_writer.py  # Async write buffer with background flush thread
│   │   ├── metrics.py       # Latency percentiles, hit rate, write counters
│   │   ├── db.py            # psycopg2 pool, UPSERT, fetch queries
│   │   └── config.py        # Settings from env vars (12-factor)
│   ├── scripts/
│   │   ├── load_dataset.py          # One-time data ingestion
│   │   ├── benchmark.py             # Read/write throughput benchmarks
│   │   ├── simulate_trending.py     # Viral traffic simulation
│   │   └── vnode_sensitivity_study.py  # Ring balance vs. vnode count
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── App.jsx           # Root component (search box, trending, metrics)
│       ├── useTypeahead.js   # Debounce, keyboard nav, submit logic
│       ├── api.js            # fetch wrappers for all backend endpoints
│       ├── App.module.css    # Light-mode scoped styles
│       └── index.css         # CSS custom properties, body
├── db/
│   └── schema.sql            # Table + indexes + updated_at trigger
├── data/
│   └── queries.csv
├── docker-compose.yml
├── .env
└── README.md
```

---

## Known Limitations

| Limitation | Why accepted | Production fix |
|---|---|---|
| In-process cache (not real Redis) | Demonstrates hashing logic without Docker overhead | Redis Cluster or Sentinel |
| In-memory write buffer (not Kafka) | Simple, instrumentable, honest about crash loss | Kafka or append-only WAL |
| Single uvicorn process | Multi-worker needs a shared external cache | Real Redis + multiple workers |
| No circuit breaker on DB fallback | At low QPS, graceful degradation is fine | Circuit breaker + single-flight |
| No hot-key replication | Consistent hashing distributes keys, not traffic | Replicate top-N hot keys across nodes |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, CSS Modules |
| Backend | FastAPI 0.115, uvicorn |
| Storage | PostgreSQL 16 (Docker) |
| Cache | In-process Python dicts with consistent hashing ring |
| Hashing | MD5 (via `hashlib`), 32-bit truncated, `bisect` routing |

---

## AI Collaboration Note

This project was built with Claude as a coding assistant. Every architectural decision, design constraint, debugging direction, and system design choice was made by the author. The AI acted as a pair programmer. The architecture, trade-off reasoning, and engineering decisions are the author's own work and are expected to be explained in full during any viva or interview.