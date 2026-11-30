---
name: caching-strategy-selector
description: "Guide to choosing a caching strategy (Cache Aside, Write Through, Write Behind, etc.) via a selection matrix, using Redis/Memcached, designing TTLs, and cache invalidation patterns. Use this skill for caching design, such as 'caching strategy', 'Redis', 'cache invalidation', 'TTL', 'Cache Aside', 'Write Through', 'CDN caching', or 'cache stampede'. Strengthens optimization-engineer's caching design capabilities. Note: full performance profiling and benchmarking are outside this skill's scope."
---

# Caching Strategy Selector — Caching Strategy Selection Guide

A methodology for choosing the right caching strategy and implementing it effectively.

## Caching Strategy Comparison

### 1. Cache Aside (Lazy Loading)

```
Read:  App → check cache → miss → query DB → store in cache → return
Write: App → write DB → invalidate (delete) cache
```

| Pros | Cons |
|------|------|
| Most general-purpose | First request always misses |
| Falls back to DB on cache failure | Read-modify-write race conditions |
| Caches only needed data | Window of data inconsistency |

### 2. Write Through

```
Write: App → write cache → write DB (synchronous)
Read:  App → check cache → always hits
```

| Pros | Cons |
|------|------|
| Read-write consistency | Higher write latency |
| Cache always current | Caches data that is never read |

### 3. Write Behind (Write Back)

```
Write: App → write cache → asynchronous batch write to DB
Read:  App → check cache → always hits
```

| Pros | Cons |
|------|------|
| Maximizes write performance | Data loss on cache failure |
| Smooths DB load | Complex to implement |

### Strategy Selection Matrix

| Requirement | Cache Aside | Write Through | Write Behind |
|------------|------------|---------------|-------------|
| Read-heavy | ★★★ | ★★ | ★★ |
| Write-heavy | ★ | ★ | ★★★ |
| Consistency critical | ★★ | ★★★ | ★ |
| Performance critical | ★★ | ★ | ★★★ |
| Simple implementation | ★★★ | ★★ | ★ |
| Data loss unacceptable | ★★★ | ★★★ | ★ |

## Cache Invalidation Patterns

### 1. TTL (Time-To-Live)

```python
# TTL guide
CACHE_TTL = {
    "user_profile": 300,      # 5 min — changes infrequently
    "product_list": 60,       # 1 min — moderate change frequency
    "stock_count": 10,        # 10 s — changes often
    "config": 3600,           # 1 hour — rarely changes
    "session": 86400,         # 24 hours — session lifetime
}

# Add jitter (prevents cache stampede)
import random
ttl = base_ttl + random.randint(0, base_ttl // 10)
```

### 2. Event-Based Invalidation

```python
# Event-driven invalidation
@event_handler("user.updated")
def invalidate_user_cache(event):
    cache.delete(f"user:{event.user_id}")
    cache.delete(f"user_profile:{event.user_id}")
    # Also invalidate related list caches
    cache.delete("user_list:page:*")
```

### 3. Version-Based

```python
# Invalidate everything at once with a version key
version = cache.get("product_version") or 1
key = f"product_list:v{version}"
# Invalidate: just bump the version
cache.incr("product_version")
```

## Solving Cache Problems

### Cache Stampede (Thundering Herd)

```
Problem: When a cache entry expires, all concurrent requests hit the DB
Solutions:

1. Mutex Lock
   if cache.miss(key):
       if cache.lock(key + ":lock", timeout=5):
           result = db.query()
           cache.set(key, result, ttl)
           cache.unlock(key + ":lock")
       else:
           wait_and_retry()

2. Stale-While-Revalidate
   cache.set(key, data, ttl=300, stale_ttl=600)
   # After TTL expiry, keep serving stale data while refreshing in the background

3. Probabilistic Early Expiry
   delta = ttl * beta * log(random())
   if now() - fetched_at > ttl + delta:
       refresh()
```

### Cache Penetration

```
Problem: Repeated requests for nonexistent keys → DB hit every time
Solutions:
1. Bloom filter: check possible existence first
2. Cache empty results: cache.set(key, NULL, ttl=60)
3. Request validation: block invalid keys up front
```

### Cache Avalanche

```
Problem: Many cache entries expire at once → DB overload
Solutions:
1. Spread TTLs: TTL + random jitter
2. Tiered expiry: different TTLs by importance
3. Warm-up: preload the cache at deploy time
```

## Cache Tier Design

```
L1: Local cache (in-process)
    ├── Capacity: ~100MB
    ├── Speed: ~0.1ms
    └── Best for: config, constants, frequent reads

L2: Distributed cache (Redis/Memcached)
    ├── Capacity: ~10GB
    ├── Speed: ~1ms
    └── Best for: sessions, profiles, lists

L3: CDN cache (CloudFront/Cloudflare)
    ├── Capacity: unlimited
    ├── Speed: ~5ms at the edge
    └── Best for: static assets, API responses

L4: Browser cache
    ├── Cache-Control: max-age, stale-while-revalidate
    └── ETag / Last-Modified
```

## Choosing Redis Data Structures

| Structure | Best For | Examples |
|-----------|---------|----------|
| String | Simple key-value | Sessions, config, counters |
| Hash | Object fields | User profiles |
| List | Recent items | Recently viewed products (LPUSH + LTRIM) |
| Set | Unique sets | Online users |
| Sorted Set | Rankings | Leaderboards, trending |
| HyperLogLog | Approximate counting | Unique visitor counts |
