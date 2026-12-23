# Caching

## Overview

The `src/caching/` module implements an advanced multi-tier cache management system designed for the Stellar-K8s operator. It coordinates an L1 in-memory cache with least-recently-used (LRU) eviction and an L2 Redis-compatible distributed cache behind a single `CacheManagementSystem` facade. Reads check L1 first and fall back to L2, automatically promoting L2 hits back into L1, while writes and single-key invalidations apply to both tiers. The module also provides rule-based cache invalidation, cache warming strategies, and hit/miss/invalidation metrics tracking. In the current implementation, `DistributedCache` is backed by a local in-memory `HashMap` rather than a live Redis client, and pattern invalidation and cache warming are stubbed to return `0`.

## Main Types and Functions

### System Coordination (`src/caching/mod.rs`)

- `CacheSystemConfig` — Combines `CacheConfig`, `DistributedCacheConfig`, `InvalidationConfig`, and `WarmingConfig` into a single configuration struct.
- `CacheManagementSystem` — Top-level facade coordinating the L1 cache, L2 distributed cache, invalidator, warmer, and metrics collector.
- `CacheManagementSystem::new` — Initializes all cache tiers, invalidation, warming, and metrics components from a `CacheSystemConfig`.
- `CacheManagementSystem::get` — Performs a multi-tier lookup (L1 then L2), records hit/miss metrics, and promotes L2 hits into L1.
- `CacheManagementSystem::set` — Stores a key-value entry with an optional TTL in both L1 and L2 caches.
- `CacheManagementSystem::invalidate` — Removes a key from both L1 and L2 caches and records an invalidation metric.
- `CacheManagementSystem::invalidate_pattern` — Delegates pattern-based invalidation to `CacheInvalidator::invalidate_pattern`.
- `CacheManagementSystem::warm_cache` — Delegates cache warming to `CacheWarmer::warm_cache`.
- `CacheManagementSystem::get_statistics` — Aggregates L1, L2, and metrics statistics into a `CacheSystemStatistics` snapshot.
- `CacheManagementSystem::l1_cache`, `l2_cache`, `invalidator`, `warmer`, `metrics` — Accessors returning cloned `Arc` handles to each underlying component.
- `CacheSystemStatistics` — Serializable snapshot containing `l1_statistics`, `l2_statistics`, and `metrics`.

### L1 In-Memory Cache (`src/caching/cache.rs`)

- `CacheConfig` — Configures `max_entries` (default `10_000`), `default_ttl_secs` (default `3600`), and `enable_compression` (default `false`).
- `CacheEntry` — Stores cached bytes along with `created_at`, optional `expires_at`, `access_count`, and `last_accessed_at` timestamps.
- `CacheEntry::is_expired` — Returns `true` if the entry's `expires_at` timestamp is in the past.
- `Cache` — Async `RwLock`-protected in-memory key-value store with TTL expiration and LRU eviction when `max_entries` is reached.
- `Cache::new` — Creates an empty L1 `Cache` from a `CacheConfig`.
- `Cache::get` — Retrieves a value by key, evicting it if expired and updating `access_count` and `last_accessed_at` on hit.
- `Cache::set` — Inserts a key-value entry with an optional TTL, evicting the least-recently-accessed entry if at capacity.
- `Cache::delete` — Removes a single entry from the L1 cache.
- `Cache::clear` — Removes all entries from the L1 cache.
- `Cache::get_statistics` — Returns a `CacheStatistics` snapshot of total entries, expired entries, and total accesses.
- `CacheStatistics` — Serializable struct reporting `entries`, `expired_entries`, `total_accesses`, and `timestamp`.

### L2 Distributed Cache (`src/caching/distributed.rs`)

- `DistributedCacheConfig` — Configures optional `redis_url`, `default_ttl_secs` (default `3600`), and `max_connections` (default `10`).
- `DistributedCache` — Redis-compatible L2 cache abstraction (currently backed by a local `RwLock<HashMap<String, Vec<u8>>>`).
- `DistributedCache::new` — Initializes a `DistributedCache` from a `DistributedCacheConfig`.
- `DistributedCache::get` — Retrieves a value by key from the distributed cache store.
- `DistributedCache::set` — Inserts a key-value entry with an optional TTL into the distributed cache store.
- `DistributedCache::delete` — Removes a key from the distributed cache store.
- `DistributedCache::get_statistics` — Returns a `DistributedCacheStatistics` snapshot of entry count and timestamp.
- `DistributedCacheStatistics` — Serializable struct reporting `entries` and `timestamp`.

### Cache Invalidation (`src/caching/invalidation.rs`)

- `InvalidationConfig` — Enables or disables `enable_event_driven`, `enable_ttl_based`, and `enable_pattern_based` invalidation (all `true` by default).
- `InvalidationStrategy` — Enum of invalidation strategies: `EventDriven`, `TtlBased`, `PatternBased`, and `Lazy`.
- `InvalidationRule` — Associates a key `pattern` with an `InvalidationStrategy` and `created_at` timestamp.
- `CacheInvalidator` — Manages registered `InvalidationRule` entries and executes pattern-based invalidations.
- `CacheInvalidator::new` — Initializes a `CacheInvalidator` from an `InvalidationConfig`.
- `CacheInvalidator::add_rule` — Appends an `InvalidationRule` to the invalidator's rule list.
- `CacheInvalidator::invalidate_pattern` — Invalidates entries matching a pattern (currently logs and returns `Ok(0)`).
- `CacheInvalidator::get_rules` — Returns a cloned list of all registered `InvalidationRule` entries.

### Cache Warming (`src/caching/warming.rs`)

- `WarmingConfig` — Configures `enable_predictive` (default `true`), `enable_scheduled` (default `true`), and `batch_size` (default `100`).
- `WarmingStrategy` — Enum of warming strategies: `Predictive`, `Scheduled`, and `OnDemand`.
- `WarmingRule` — Associates a `key_pattern` with a `WarmingStrategy` and `created_at` timestamp.
- `CacheWarmer` — Manages registered `WarmingRule` entries and runs cache warming.
- `CacheWarmer::new` — Initializes a `CacheWarmer` from a `WarmingConfig`.
- `CacheWarmer::add_warming_rule` — Appends a `WarmingRule` to the warmer's rule list.
- `CacheWarmer::warm_cache` — Executes cache warming for predictive entries (currently logs and returns `Ok(0)`).
- `CacheWarmer::get_rules` — Returns a cloned list of all registered `WarmingRule` entries.

### Cache Metrics (`src/caching/metrics.rs`)

- `CacheMetrics` — Tracks per-level hit counts, per-level miss counts, and total invalidation counts behind async `RwLock`s.
- `CacheMetrics::new` — Creates a zero-initialized `CacheMetrics` tracker.
- `CacheMetrics::record_hit` — Increments the hit counter for a given cache level (e.g., `"l1"` or `"l2"`).
- `CacheMetrics::record_miss` — Increments the miss counter for a given cache level.
- `CacheMetrics::record_invalidation` — Increments the total invalidation counter.
- `CacheMetrics::get_statistics` — Computes `total_hits`, `total_misses`, `hit_rate`, and `total_invalidations` as a `MetricsStatistics` snapshot.
- `MetricsStatistics` — Serializable struct reporting `total_hits`, `total_misses`, `hit_rate`, `total_invalidations`, and `timestamp`.

## Where It Is Used in the Operator

`src/caching/` is currently a standalone module in the repository and is not yet declared in `src/lib.rs` or `src/main.rs`, nor wired into any controller reconciliation loops. Other subsystems in the operator currently use their own specialized caching implementations—for example, `src/controller/horizon_cache/` for Horizon query optimization and `src/simulation_cache.rs` for RPC simulation caching.
