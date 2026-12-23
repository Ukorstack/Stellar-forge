# API Gateway

## Overview

The `api_gateway` module provides an Axum-based HTTP gateway for routing requests to configured upstream services. It matches routes by path prefix, HTTP method, and header predicates, and can apply API-key authentication, per-key rate limiting, protocol transformations, and API-version lifecycle handling. When analytics are enabled, it records request events and aggregates request counts, errors, and latency by route. The gateway can be run on its configured address or embedded in an existing Axum application.

## Main types and functions

### Configuration (`config.rs`)

- `GatewayConfig` — Configures the listener, routes, rate limits, API versioning, and analytics.
- `RouteConfig` — Defines a route's path, methods, upstream, protocol, version, predicates, and deprecation metadata.
- `Protocol` — Identifies a route's REST, gRPC, or GraphQL protocol.
- `RateLimitConfig` — Sets default request and burst limits and per-key overrides.
- `VersioningConfig` — Lists current, deprecated, and sunset API versions, their dates, and the extraction strategy.
- `VersionStrategy` — Selects URL-path, `Accept`-header, or custom-header version extraction.

### Authentication (`auth.rs`)

- `ApiKey` — Stores a key's hash and owner, scopes, activity, expiry, and optional rate-limit metadata.
- `ApiKey::generate` — Creates an active key record and returns its raw key value once.
- `ApiKey::verify` — Checks a raw key against the record, including whether the key is active.
- `ApiKey::is_expired` — Checks whether the record's expiry timestamp has passed.
- `ApiKeyStore` — Provides thread-safe in-memory storage and authentication for API keys.
- `ApiKeyStore::new` — Creates an empty key store.
- `ApiKeyStore::upsert` — Adds a key or replaces the entry with the same ID.
- `ApiKeyStore::revoke` — Deactivates a key by ID.
- `ApiKeyStore::authenticate` — Finds a matching active, unexpired key for a raw value.
- `ApiKeyStore::list` — Returns key metadata without the stored hash.
- `ApiKeyInfo` — Represents public-safe key details without the hash.

### Routing (`router.rs`)

- `RouteMatch` — Holds the matched route and the path remaining after its prefix.
- `Router` — Holds the route table and versioning configuration.
- `Router::new` — Builds a router from route definitions and versioning settings.
- `Router::match_route` — Matches a request, preferring the longest eligible path prefix.
- `MatchResult` — Represents a match, no matching route, or a sunset version.

### Server (`server.rs`)

- `ApiGateway` — Owns the gateway configuration and API-key store.
- `ApiGateway::new` — Creates a gateway from its configuration.
- `ApiGateway::key_store` — Provides access to the key store for pre-populating keys.
- `ApiGateway::into_router` — Builds an Axum router with proxy and gateway management endpoints.
- `ApiGateway::serve` — Binds to the configured address and serves the gateway.

### Protocol transformation (`transform.rs`)

- `TransformError` — Describes unsupported transformations and serialization or transform errors.
- `NormalizedRequest` — Holds a normalized request body and content type.
- `NormalizedResponse` — Holds a normalized response body, content type, and status.
- `transform_request` — Converts a request body from a client protocol to an upstream protocol.
- `transform_response` — Converts an upstream response body to the client's protocol.

### API versioning (`versioning.rs`)

- `VersionStatus` — Represents a version as current, deprecated, sunset, or unknown.
- `check_version` — Determines a version's lifecycle status from the versioning configuration.
- `extract_version_from_path` — Extracts a `vN` version segment from a URL path.
- `extract_version_from_headers` — Extracts a version according to a configured header strategy.
- `deprecation_headers` — Builds the deprecation, successor-version, and optional sunset headers.
- `sunset_headers` — Builds an optional sunset header for a sunset version.

### Analytics (`analytics.rs`)

- `RequestEvent` — Records request time, route, method, path, status, latency, key ID, and version.
- `RouteStats` — Aggregates request count, error count, and total latency for a route.
- `RouteStats::mean_latency_ms` — Returns the mean latency in milliseconds, or zero when there are no requests.
- `AnalyticsStore` — Keeps recent request events and per-route aggregate statistics.
- `AnalyticsStore::new` — Creates a store with a configured event capacity.
- `AnalyticsStore::record` — Records an event and updates the route's aggregate statistics.
- `AnalyticsStore::stats_snapshot` — Returns a snapshot of the aggregated route statistics.
- `AnalyticsStore::recent_events` — Returns up to the requested number of most recent events.

## Use in the operator

The module is exposed from the crate root as `api_gateway` (`src/lib.rs`). Its `ApiGateway` can be started with `serve` or mounted into another Axum server with `into_router`; the gateway's server also registers `/_gateway/keys` and `/_gateway/analytics`. In this source tree, the operator startup code does not instantiate this `ApiGateway`, so it is available as a gateway component rather than an automatically enabled operator service.
