# Performance Engineering & Optimization

Staff-level performance analysis, optimization, and scalability engineering.

## Overview

Staff engineers must deeply understand performance:
- Profile and identify bottlenecks
- Optimize critical paths
- Design for scale from the start
- Benchmark and measure impact
- Make informed performance trade-offs

## Folder Structure

```
performance-engineering/
├── profiling/
│   ├── cpu-profiling/      # CPU flame graphs, hotspot analysis
│   ├── memory-profiling/   # Heap analysis, memory leaks
│   ├── database/           # Query optimization, indexing
│   └── network/            # Latency analysis, packet captures
├── benchmarking/
│   ├── load-testing/       # k6, Gatling, JMeter
│   ├── stress-testing/     # Breaking point analysis
│   ├── chaos-engineering/  # Failure injection
│   └── synthetic-monitoring/ # Continuous performance testing
├── optimization/
│   ├── algorithms/         # Big-O to real-world
│   ├── caching/            # Cache strategies
│   ├── concurrency/        # Parallel processing
│   └── database/           # Query optimization
├── case-studies/
│   ├── before-after/       # Real optimization stories
│   ├── war-stories/        # Production incidents
│   └── analysis/           # Deep performance investigations
└── scaling/
    ├── horizontal/         # Scale-out patterns
    ├── vertical/           # Scale-up strategies
    ├── sharding/           # Data partitioning
    └── caching/            # Caching layers
```

## Key Performance Concepts

### 1. The Performance Mindset

**Measure, Don't Guess**
- Profile before optimizing
- Benchmark your changes
- Monitor in production
- Use real-world data

**Amdahl's Law**
```
Speedup = 1 / ((1 - P) + P/S)
where:
  P = portion that can be parallelized
  S = speedup of parallelized portion

Example: If 60% of program can be parallelized 10x:
Speedup = 1 / (0.4 + 0.6/10) = 1 / 0.46 = 2.17x

Takeaway: Optimize the right things (largest P)
```

**Latency Numbers Every Staff Engineer Should Know** (2026)
```
L1 cache reference:           0.5 ns
Branch mispredict:            5 ns
L2 cache reference:           7 ns
Mutex lock/unlock:            25 ns
Main memory reference:        100 ns
Compress 1K bytes (Snappy):   3,000 ns  (3 µs)
Send 1K bytes over 1 Gbps:    10,000 ns (10 µs)
SSD random read:              150,000 ns (150 µs)
Read 1 MB sequentially (SSD): 1,000,000 ns (1 ms)
Disk seek:                    10,000,000 ns (10 ms)
Read 1 MB sequentially (disk): 20,000,000 ns (20 ms)
Send packet CA->NL->CA:       150,000,000 ns (150 ms)
```

### 2. Performance Metrics

**RED Method** (for services)
- **R**ate: Requests per second
- **E**rrors: Error rate
- **D**uration: Latency distribution (p50, p95, p99, p99.9)

**USE Method** (for resources)
- **U**tilization: % time resource is busy
- **S**aturation: Queue length or wait time
- **E**rrors: Error count

## Profiling & Analysis

### CPU Profiling

**Python Example** (your Kafka services)
```python
import cProfile
import pstats
from pstats import SortKey

# Profile your consumer
def profile_consumer():
    profiler = cProfile.Profile()
    profiler.enable()
    
    # Run consumer for 60 seconds
    consumer.poll(timeout_ms=60000)
    
    profiler.disable()
    stats = pstats.Stats(profiler)
    stats.sort_stats(SortKey.CUMULATIVE)
    stats.print_stats(20)  # Top 20 functions

# Example output analysis:
#   ncalls  tottime  percalls  cumtime  filename:lineno(function)
#   45000   12.234   0.000     45.123   json.py:123(loads)
#                                        ^ BOTTLENECK: JSON parsing
```

**Flamegraphs**
```bash
# Install py-spy (no code changes needed!)
pip install py-spy

# Profile running process
sudo py-spy record -o profile.svg --pid 12345

# Or profile from start
py-spy record -o profile.svg -- python consumer.py
```

**Analysis Example**:
```
Flamegraph shows:
- 45% time in json.loads()
  → Solution: Use orjson (faster C-based parser)
  → Result: 2x faster message processing

- 23% time in database queries
  → Solution: Add connection pooling, batch inserts
  → Result: 40% latency reduction

- 15% time in network I/O (Kafka fetch)
  → Solution: Increase fetch.min.bytes to batch more
  → Result: 30% higher throughput
```

### Memory Profiling

**Python Memory Profiler**
```python
from memory_profiler import profile

@profile
def process_messages(messages):
    # Line-by-line memory usage
    results = []
    for msg in messages:
        parsed = json.loads(msg)  # How much memory?
        results.append(parsed)
    return results

# Output:
# Line    Mem usage    Increment   Line Contents
# 123     45.2 MiB     0.0 MiB     results = []
# 124     278.5 MiB    233.3 MiB   for msg in messages:
#                                  ^ Loading all into memory!
```

**Solution**:
```python
# Generator pattern - constant memory
def process_messages(messages):
    for msg in messages:
        yield json.loads(msg)
    # Memory stays flat!
```

### Database Query Optimization

**Analyze Slow Queries** (PostgreSQL)
```sql
-- Enable query logging
ALTER SYSTEM SET log_min_duration_statement = 100; -- Log queries >100ms

-- Analyze a query
EXPLAIN ANALYZE
SELECT o.*, c.name 
FROM orders o 
JOIN customers c ON o.customer_id = c.id
WHERE o.created_at > '2026-01-01'
ORDER BY o.created_at DESC
LIMIT 100;

-- Example output:
-- Seq Scan on orders  (cost=0..1000000 rows=500000) (actual time=5234.123)
--   ^ PROBLEM: Sequential scan, not using index
```

**Optimization**:
```sql
-- Add index
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);

-- Re-run EXPLAIN ANALYZE:
-- Index Scan on orders  (cost=0..100 rows=100) (actual time=12.456)
--   ^ 400x faster!
```

**Common Query Anti-Patterns**:
```sql
-- ❌ BAD: N+1 queries
for order in orders:
    customer = db.query("SELECT * FROM customers WHERE id = ?", order.customer_id)

-- ✅ GOOD: Single query with JOIN
SELECT o.*, c.name 
FROM orders o 
JOIN customers c ON o.customer_id = c.id

-- ❌ BAD: SELECT *
SELECT * FROM orders  -- Returns 50 columns, need only 3

-- ✅ GOOD: Select only needed columns
SELECT id, customer_id, total FROM orders

-- ❌ BAD: OFFSET pagination without index
SELECT * FROM orders ORDER BY created_at OFFSET 1000000 LIMIT 100
-- Scans 1M rows to skip them!

-- ✅ GOOD: Cursor-based pagination
SELECT * FROM orders 
WHERE created_at < '2025-12-31'  -- Use last seen value
ORDER BY created_at DESC 
LIMIT 100
```

## Benchmarking

### Load Testing with k6

**Example**: Test Kafka consumer performance
```javascript
// k6-load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '2m', target: 100 },   // Ramp to 100 users
    { duration: '5m', target: 100 },   // Stay at 100
    { duration: '2m', target: 200 },   // Ramp to 200
    { duration: '5m', target: 200 },   // Stay at 200
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<200'],  // 95% requests < 200ms
    http_req_failed: ['rate<0.01'],    // <1% errors
  },
};

export default function () {
  let response = http.post('http://api/orders', JSON.stringify({
    customerId: 'cust-001',
    items: [{ sku: 'LAPTOP-001', quantity: 1 }]
  }), {
    headers: { 'Content-Type': 'application/json' },
  });
  
  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

**Run and analyze**:
```bash
k6 run k6-load-test.js

# Output:
# http_req_duration........: avg=145ms p95=198ms p99=450ms
# http_req_failed..........: 0.05%  (50 failed / 100000 total)
# ^ 95th percentile meets SLA, but 99th is too high
```

### Stress Testing

**Find breaking point**:
```javascript
export let options = {
  stages: [
    { duration: '2m', target: 1000 },
    { duration: '5m', target: 2000 },
    { duration: '5m', target: 3000 },  // Keep increasing until it breaks
  ],
};

// Results:
// - 1000 RPS: Healthy (p95<200ms, 0% errors)
// - 2000 RPS: Degraded (p95=350ms, 0.1% errors)
// - 3000 RPS: Breaking (p95=2000ms, 5% errors)
//
// Conclusion: Safe capacity is 2000 RPS with 50% headroom
```

## Real-World Optimizations

### Case Study 1: Kafka Consumer Lag

**Problem**: Consumer can't keep up with producer rate
```
Producer: 10,000 msg/sec
Consumer: 3,000 msg/sec
Lag: Growing to millions
```

**Investigation**:
```python
# Profile consumer
# Bottleneck: JSON deserialization (45% of time)
# Bottleneck: Database inserts (40% of time)
```

**Optimizations**:

1. **Use Faster JSON Library**
```python
# Before: stdlib json (slow)
import json
data = json.loads(message)

# After: orjson (5x faster)
import orjson
data = orjson.loads(message)

# Result: 2x throughput (3K → 6K msg/sec)
```

2. **Batch Database Inserts**
```python
# Before: One insert per message
for msg in messages:
    db.insert(msg)
# 3000 inserts/sec = 3000 DB round-trips

# After: Batch inserts
batch = []
for msg in messages:
    batch.append(msg)
    if len(batch) >= 100:
        db.bulk_insert(batch)
        batch = []
# 30 DB round-trips for same throughput

# Result: 3x throughput (6K → 18K msg/sec)
```

3. **Parallel Processing**
```python
# Before: Single-threaded
for msg in consumer:
    process(msg)

# After: Process pool
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor(max_workers=4) as executor:
    futures = []
    for msg in consumer:
        futures.append(executor.submit(process, msg))
        if len(futures) >= 100:
            # Wait for batch to complete
            concurrent.futures.wait(futures)
            futures = []

# Result: 2x throughput (18K → 36K msg/sec)
```

**Final Result**: 10x improvement (3K → 36K msg/sec)

### Case Study 2: API Response Time

**Problem**: API p99 latency is 2.5 seconds (SLA: 500ms)

**Investigation**:
```
Request -> Auth (50ms) -> DB Query (2200ms) -> Serialize (100ms)
                           ^ BOTTLENECK
```

**Database Query Analysis**:
```sql
EXPLAIN ANALYZE
SELECT o.* FROM orders o
WHERE o.customer_id = '123'
  AND o.status IN ('pending', 'processing')
ORDER BY o.created_at DESC
LIMIT 20;

-- Seq Scan on orders (cost=0..500000)
-- Planning Time: 0.5ms
-- Execution Time: 2234.5ms
```

**Optimization**:
```sql
-- Add composite index
CREATE INDEX idx_orders_customer_status_created 
ON orders(customer_id, status, created_at DESC);

-- After: Index Scan (cost=0..25)
-- Execution Time: 8.3ms  (270x faster!)
```

**Result**: p99 latency: 2500ms → 180ms ✅

### Case Study 3: Memory Leak

**Problem**: Consumer memory grows from 100MB to 8GB over 24 hours, then OOM crash

**Investigation**:
```python
from memory_profiler import profile

# Found: Accumulating processed messages in list
processed_messages = []
for msg in consumer:
    result = process(msg)
    processed_messages.append(result)  # Never cleared!
```

**Fix**:
```python
# Don't accumulate, just process
for msg in consumer:
    result = process(msg)
    send_to_output(result)
    # result goes out of scope, gets GC'd
```

**Result**: Memory stable at 150MB ✅

## Performance Patterns

### Caching Strategies

**1. Cache-Aside (Lazy Loading)**
```python
def get_user(user_id):
    # Check cache first
    user = redis.get(f"user:{user_id}")
    if user:
        return json.loads(user)
    
    # Cache miss - load from DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    
    # Populate cache
    redis.setex(f"user:{user_id}", 3600, json.dumps(user))
    
    return user
```

**2. Write-Through Cache**
```python
def update_user(user_id, data):
    # Update DB first
    db.update("users", user_id, data)
    
    # Update cache
    redis.setex(f"user:{user_id}", 3600, json.dumps(data))
```

**3. Cache Invalidation** (hardest problem in CS!)
```python
# Time-based (simple)
redis.setex(key, ttl=300, value)  # Expire after 5 minutes

# Event-based (accurate)
@app.on_event('user.updated')
def invalidate_user_cache(user_id):
    redis.delete(f"user:{user_id}")

# Cache stamping (best of both)
def get_user(user_id):
    cached = redis.get(f"user:{user_id}")
    if cached:
        data, timestamp = json.loads(cached)
        if time.time() - timestamp < 300:  # Fresh
            return data
        # Stale - refresh async, return stale data
        asyncio.create_task(refresh_user(user_id))
        return data
    return load_user(user_id)
```

### Database Connection Pooling

**Problem**: Creating DB connection per request is expensive
```python
# BAD - New connection every request (100ms overhead)
def handle_request():
    conn = psycopg2.connect("...")
    result = conn.execute("...")
    conn.close()
```

**Solution**: Connection pool
```python
from psycopg2 import pool

# Create pool at startup
connection_pool = pool.ThreadedConnectionPool(
    minconn=5,
    maxconn=20,
    host="postgres",
    database="orders"
)

def handle_request():
    conn = connection_pool.getconn()  # Fast - reuses existing
    try:
        result = conn.execute("...")
        return result
    finally:
        connection_pool.putconn(conn)  # Return to pool
```

### Async I/O

**Problem**: Blocking I/O wastes CPU time
```python
# Synchronous - wastes time waiting
def process():
    user = requests.get(f"http://api/users/{user_id}")  # Wait 50ms
    orders = requests.get(f"http://api/orders/{user_id}")  # Wait 50ms
    # Total: 100ms, CPU idle most of the time
```

**Solution**: Async I/O
```python
import asyncio
import aiohttp

async def process():
    async with aiohttp.ClientSession() as session:
        # Concurrent requests
        user_task = session.get(f"http://api/users/{user_id}")
        orders_task = session.get(f"http://api/orders/{user_id}")
        
        user, orders = await asyncio.gather(user_task, orders_task)
        # Total: 50ms (parallel), 2x faster
```

## Performance Testing in CI/CD

**GitHub Actions Example**:
``yaml
name: Performance Tests

on:
  pull_request:
    branches: [main]

jobs:
  performance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Start services
        run: docker-compose up -d
      
      - name: Run load test
        run: |
          k6 run --out json=results.json load-test.js
      
      - name: Check performance regression
        run: |
          # Compare to baseline
          python check-regression.py results.json baseline.json
          # Fails PR if p95 latency increased >10%
```

## Capacity Planning

**Example**: Plan Kafka cluster capacity
```python
# Requirements
messages_per_day = 10_000_000_000  # 10B messages/day
avg_message_size = 1_024  # 1KB
retention_days = 7

# Storage calculation
storage_per_day = messages_per_day * avg_message_size
total_storage = storage_per_day * retention_days * 1.2  # 20% overhead
# = 10B * 1KB * 7 * 1.2 = 84 TB

# With replication factor 3
total_storage_with_replication = total_storage * 3
# = 252 TB

# Broker sizing
brokers = 6  # For availability
storage_per_broker = total_storage_with_replication / brokers
# = 42 TB per broker

# Throughput calculation
messages_per_second = messages_per_day / 86400
# = 115,740 msg/sec

throughput_mbps = (messages_per_second * avg_message_size * 8) / 1_000_000
# = 948 Mbps

# Network per broker (with replication and consumers)
network_per_broker = throughput_mbps * (1 + 2 + 1) / brokers
# Producer + Replication + Consumers = 4x
# = 632 Mbps per broker

# Result: 6 brokers, 42TB storage each, 10 Gbps network
```

## Staff-Level Deliverables

1. **Performance Runbook**
   - How to profile services
   - Common bottlenecks and solutions
   - Optimization patterns

2. **Benchmarking Suite**
   - Automated performance tests
   - Regression detection
   - Capacity planning tools

3. **Case Studies**
   - Real optimizations with metrics
   - Before/after comparisons
   - Lessons learned

4. **Performance Reviews**
   - Review PRs for performance impact
   - Catch regressions early
   - Educate team

## Resources

### Books
- **Systems Performance** - Brendan Gregg
- **Designing Data-Intensive Applications** - Martin Kleppmann
- **High Performance Browser Networking** - Ilya Grigorik
- **Database Internals** - Alex Petrov

### Tools
- **Profiling**: py-spy, pprof, Java Flight Recorder
- **Load Testing**: k6, Gatling, Locust
- **APM**: Datadog, New Relic, Dynatrace
- **Databases**: pgBadger, pt-query-digest, EXPLAIN ANALYZE

## Getting Started

**Week 1**: Profile your Kafka consumers, identify bottlenecks
**Week 2**: Optimize the top bottleneck, measure improvement
**Week 3**: Set up load testing for your services
**Week 4**: Write performance regression tests
**Week 5**: Document your optimizations as case study

Performance engineering is **essential for staff engineers**. Start measuring!
