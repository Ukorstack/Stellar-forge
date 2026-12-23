# Gateway

The `src/gateway/` module provides HTTP proxy middleware for Soroban RPC nodes in Stellar-K8s. It combines per-IP sliding-window request rate limiting with dynamic throttling based on live CPU utilisation metrics. It also performs multi-cluster health monitoring backed by circuit breakers to track which regions can safely serve read or write traffic. Finally, it routes incoming RPC requests across regions with automatic failover and exposes lightweight routing and rate-limiting metrics.

## Module Layout

`src/gateway/` is organized across 6 source files (~2,912 lines):

- `src/gateway/mod.rs` — Module root re-exporting the public API from `health`, `ratelimit`, and `router`.
- `src/gateway/health.rs` — Multi-cluster health monitoring and circuit-breaker state tracking.
- `src/gateway/router.rs` — Multi-region RPC traffic routing, forwarding, and failover metrics.
- `src/gateway/ratelimit/mod.rs` — Re-exports the rate-limiting engine and sliding-window tracker.
- `src/gateway/ratelimit/engine.rs` — CPU-aware rate-limit engine, configuration, decisions, and client IP extraction.
- `src/gateway/ratelimit/window.rs` — Per-IP sliding-window state and eviction tracker.

## Main Types and Functions

### Health Monitoring (`src/gateway/health.rs`)

- `type ClusterId = String` — Identifier alias for a monitored Soroban RPC cluster.
- `enum BreakerState` — Circuit breaker state with `allows_traffic(self)` indicating whether requests may pass.
- `struct CircuitBreakerConfig` — Configuration parameters governing circuit-breaker thresholds and recovery.
- `struct BreakerState_` — Mutable circuit-breaker state providing `record_success`, `record_failure`, and `maybe_half_open`.
- `enum ClusterHealth` — Cluster health status with `allows_traffic`, `allows_reads`, and `allows_writes` helpers.
- `struct ClusterHealthConfig` — Configuration for cluster health probing and classification.
- `struct ClusterHealthEntry` — Per-cluster health record exposing `can_serve_reads` and `can_serve_writes`.
- `struct HealthSnapshot` — Immutable snapshot of cluster health with `get`, `read_capable_clusters`, and `write_capable_clusters`.
- `struct ClusterHealthMonitor` — Background monitor managing clusters via `new`, `add_cluster`, `remove_cluster`, `start`, `snapshot`, `snapshot_blocking`, `update_cluster_health`, and `record_probe_failure`.
- `enum ProbeError` — Error type returned when a cluster health probe fails.

### Routing and Failover (`src/gateway/router.rs`)

- `enum RpcMethodKind` — Classifies Soroban RPC methods using `from_method` and `is_write`.
- `struct RouterConfig` — Configuration controlling multi-region routing behavior.
- `struct RoutingDecision` — Result of selecting a target cluster for an incoming RPC payload.
- `enum RouteReason` — Explains why the router chose a particular target or fallback path.
- `struct NoClusterError` — Error returned when no eligible cluster is available for a request.
- `struct MultiRegionRouter` — Routes and forwards RPC requests with `new`, `health_snapshot`, `metrics`, `route`, `route_blocking`, `forward`, `http_client`, and `config`.
- `enum ForwardError` — Error type returned when forwarding an HTTP request to a target cluster fails.
- `struct RouterMetrics` — Snapshot of router counters and routing metrics.
- `struct AtomicRouterMetrics` — Thread-safe metric counters exposing `snapshot`.

### Rate Limiting (`src/gateway/ratelimit/`)

- `struct RateLimitDecision` — Outcome of a rate-limit check with `http_status` and `error_body`.
- `struct RateLimitConfig` — Configuration controlling base limits, windows, and CPU-aware throttling.
- `struct RateLimitEngine` — Main rate-limiting engine exposing `new`, `start_background_tasks`, `effective_limit`, `check`, `update_config`, and `metrics`.
- `struct EngineMetrics` — Snapshot of rate-limit engine metrics.
- `fn extract_client_ip` — Extracts the client `IpAddr` for per-IP rate-limit tracking.
- `struct WindowState` — Per-IP timestamp window providing `new`, `try_record`, `count_in_window`, and `retry_after`.
- `struct SlidingWindowTracker` — Tracks active client windows via `new`, `try_record`, `count`, `evict_idle`, and `tracked_ips`.

## Where It Is Used

The module is exported publicly from the crate root in `src/lib.rs` via `pub mod gateway;` as part of the operator library, making its HTTP proxy middleware components (`health`, `ratelimit`, and `router`) available to library consumers and integration tests. It is not directly referenced in `src/main.rs`.
