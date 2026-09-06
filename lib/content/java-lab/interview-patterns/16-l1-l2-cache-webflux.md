# L1 + L2 Cache in Microservices with WebFlux — Architect's Guide

> In a multi-instance microservice, in-memory concurrent types like `ConcurrentHashMap` are JVM-local.
> They do not share state across pods. This lesson shows you how to design a two-tier cache
> that is both fast (local) and correct (distributed) — and when each tier is the right choice.

---

## The Problem: Why In-Memory Fails at Scale

```
Pod 1: ConcurrentHashMap { "user:42" → User{name="Alice"} }
Pod 2: ConcurrentHashMap { }   ← same request, cache miss, hits DB again
Pod 3: ConcurrentHashMap { }   ← same again

Result: 3× DB load instead of 1×. Cache is pointless.
```

In-memory concurrent types (`ConcurrentHashMap`, `AtomicInteger`) are valid **within a single JVM**,
but in a horizontally-scaled microservice they give you:

- **Inconsistent data** — each pod may hold a different version
- **Wasted DB trips** — no shared hit rate
- **Stale writes** — Pod 1 updates the user; Pod 2 still serves the old cached copy

---

## The Solution: Two-Tier Cache (L1 + L2)

```
Request
  │
  ▼
L1 (Local — Caffeine)        ← fast, ~1ms, JVM-local, short TTL (30s)
  │  miss
  ▼
L2 (Distributed — Redis)     ← consistent across pods, ~5ms, longer TTL (10min)
  │  miss
  ▼
Database (Postgres / etc.)   ← source of truth, ~50ms
  │  hit
  └─ populate L2 → populate L1 → return
```

### Why this works

| Tier | Hit latency | Shared across pods | TTL |
|------|-------------|-------------------|-----|
| L1 (Caffeine) | ~1ms | No (JVM-local) | 30s |
| L2 (Redis) | ~5ms | Yes | 10min |
| DB | ~50ms | Yes (source of truth) | — |

Stale data is bounded by the L1 TTL (30s). After that, L1 expires and L2 is consulted.
If a write occurs, you invalidate L2 — pods refetch from DB on next L1 miss.

---

## Implementation

### Dependencies

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis-reactive</artifactId>
</dependency>
```

---

### Step 1 — L1 Local Cache (Caffeine)

```java
@Configuration
public class CaffeineCacheConfig {

    @Bean
    public Cache<String, User> userL1Cache() {
        return Caffeine.newBuilder()
                       .maximumSize(1_000)
                       .expireAfterWrite(30, TimeUnit.SECONDS)
                       .recordStats()          // expose hit/miss metrics
                       .build();
    }
}
```

---

### Step 2 — L2 Distributed Cache (Redis reactive)

```java
@Configuration
public class RedisConfig {

    @Bean
    public ReactiveRedisTemplate<String, User> userRedisTemplate(
            ReactiveRedisConnectionFactory factory) {

        RedisSerializationContext<String, User> context =
            RedisSerializationContext.<String, User>newSerializationContext(
                    new StringRedisSerializer())
                .value(new Jackson2JsonRedisSerializer<>(User.class))
                .build();

        return new ReactiveRedisTemplate<>(factory, context);
    }
}
```

---

### Step 3 — The Two-Tier Cache Service

```java
@Service
@RequiredArgsConstructor
public class UserCacheService {

    private final Cache<String, User>              l1Cache;      // Caffeine
    private final ReactiveRedisTemplate<String, User> l2Cache;   // Redis
    private final UserRepository                   repository;

    private static final Duration L2_TTL = Duration.ofMinutes(10);

    // ── READ: L1 → L2 → DB ───────────────────────────────────────────────
    public Mono<User> getUser(String id) {
        String key = "user:" + id;

        // 1. Check L1 (synchronous — ~0ms, no reactor overhead)
        User l1Hit = l1Cache.getIfPresent(key);
        if (l1Hit != null) {
            return Mono.just(l1Hit);
        }

        // 2. Check L2 (Redis, non-blocking)
        return l2Cache.opsForValue().get(key)
            .doOnNext(user -> l1Cache.put(key, user))   // warm L1 on L2 hit

            // 3. Fallback to DB
            .switchIfEmpty(
                repository.findById(id)
                    .flatMap(user ->
                        l2Cache.opsForValue()
                               .set(key, user, L2_TTL)  // populate L2
                               .doOnSuccess(__ -> l1Cache.put(key, user)) // populate L1
                               .thenReturn(user)
                    )
            );
    }

    // ── WRITE: update DB, then invalidate both caches ────────────────────
    public Mono<User> updateUser(String id, User updated) {
        String key = "user:" + id;

        return repository.save(updated)
            .flatMap(saved ->
                l2Cache.delete(key)                     // evict L2 across all pods
                       .doOnSuccess(__ -> l1Cache.invalidate(key)) // evict L1 locally
                       .thenReturn(saved)
            );
    }
}
```

---

### Step 4 — Controller wiring

```java
@RestController
@RequestMapping("/users")
@RequiredArgsConstructor
public class UserController {

    private final UserCacheService cacheService;

    @GetMapping("/{id}")
    public Mono<User> getUser(@PathVariable String id) {
        return cacheService.getUser(id);
    }

    @PutMapping("/{id}")
    public Mono<User> updateUser(@PathVariable String id, @RequestBody User body) {
        return cacheService.updateUser(id, body);
    }
}
```

---

## Cache Invalidation Strategies

This is the hardest part of distributed caching. Three common approaches:

### 1. Delete-on-write (shown above)
```
Write to DB → delete L2 key → next reader fetches fresh from DB
```
- Simple and safe
- Brief window where L1 on other pods still serves stale (bounded by L1 TTL)
- **Best for**: read-heavy data, tolerable short staleness (e.g., user profiles)

### 2. Write-through
```
Write to DB → immediately update L2 with new value
```
- No stale window in L2
- Race condition risk if two writes happen concurrently
- **Best for**: critical shared data (pricing, inventory)

### 3. Redis Pub/Sub — broadcast L1 invalidation
```java
// On write, publish to all pods
redisTemplate.convertAndSend("cache:invalidate", key);

// Each pod subscribes and evicts its own L1
@Component
public class CacheInvalidationListener {

    @EventListener
    public void onMessage(String key) {
        l1Cache.invalidate(key);   // evict this pod's L1
    }
}
```
- Eliminates the 30s L1 stale window
- Adds operational complexity (Pub/Sub infra)
- **Best for**: consistency-critical data, strict SLAs

---

## Architect Decision Checklist

Use this when choosing a cache strategy for your team:

```
1. Is the data read-heavy (>10:1 read/write ratio)?
   YES → caching is worth it
   NO  → cache adds complexity for little gain

2. Can the team tolerate up to 30s staleness?
   YES → L1 + L2 with delete-on-write is simplest
   NO  → Write-through or Pub/Sub invalidation

3. Is Redis already in the stack?
   YES → use it for L2; don't add another infra component
   NO  → evaluate if the read load justifies adding Redis

4. Is the data user-scoped or global?
   User-scoped → key by userId, short TTL is fine
   Global (config, feature flags) → use AtomicReference (L1 only)
     or a dedicated Config Server (Spring Cloud Config)

5. How large is the value?
   <10KB → fine to cache in Redis
   >100KB → cache a summary or ID, fetch full object on demand
```

---

## What to Say in an Interview

> "In a single instance, `ConcurrentHashMap` is sufficient for local caching.
> But in a multi-pod deployment, each JVM has its own heap — there is no shared state.
> My default approach is a two-tier cache: Caffeine as L1 (fast, local, 30s TTL)
> and Redis as L2 (shared, 10min TTL). On a cache write, I evict L2 so all pods
> eventually refetch from the DB. If the team has strict consistency requirements,
> I add Redis Pub/Sub to broadcast L1 invalidation across pods immediately."

---

## Common Mistakes to Avoid

| Mistake | Consequence | Fix |
|---------|-------------|-----|
| Using only `ConcurrentHashMap` in multi-pod | Each pod is an island — no shared hit rate | Add Redis as L2 |
| Forgetting to set TTL on Redis keys | Redis fills up; keys never expire | Always set `Duration` in `set()` |
| Caching mutable aggregates (e.g., order totals) | Stale totals serve wrong data | Cache only stable entities, or use write-through |
| Blocking inside `doOnNext` when populating L1 | Blocks Netty event loop | Caffeine writes are synchronous but non-blocking (in-memory), safe |
| Not recording cache stats | Blind to hit rate; can't tune TTLs | Enable `recordStats()` on Caffeine; expose via Actuator/Micrometer |
