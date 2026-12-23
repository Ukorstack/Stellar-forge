# Event Processing

## Overview

The `src/event_processing/` module provides a structured pipeline for processing versioned events in Stellar-K8s. Events use a common envelope and can be validated against schemas registered in the event catalog. The module streams and replays events, correlates related events, detects patterns, runs automation rules, and collects analytics. `EventProcessingSystem` connects these components behind a publish entry point and can start background tasks such as periodic correlation flushing.

## Main Types and Functions

- `ProcessingEvent` - The versioned event envelope carrying type, source, severity, timestamps, correlation data, payload, and labels.
- `EventSchema` - A catalog schema definition for an event type, including its version and payload schema.
- `EventProcessingSystem` - The unified system that owns the stream, CEP, correlation, automation, replay, analytics, and catalog components.
- `EventProcessingConfig` - Top-level configuration for the stream processor, correlation engine, and replay capacity.
- `EventProcessingSystem::new` - Constructs and wires all event-processing components.
- `EventProcessingSystem::publish` - Validates, records, correlates, automates, and streams one `ProcessingEvent`.
- `EventProcessingSystem::start` - Starts background processing tasks, including periodic correlation flushing.
- `EventStreamProcessor` - Publishes events and creates subscriptions for the processing stream.
- `EventSubscription::recv` - Receives the next event from a stream subscription.
- `EventReplayStore` - Stores recorded events in a bounded buffer for replay and snapshots.
- `ReplayOptions` - Controls replay filtering and the starting point for replay operations.
- `CepEngine` - Registers and evaluates complex-event-processing patterns.
- `CepPattern` - Defines a named CEP pattern and its trigger conditions.
- `PatternMatch` - Describes an event pattern match emitted by `CepEngine`.
- `CorrelationEngine` - Groups related events and emits correlated groups.
- `CorrelationConfig` - Configures correlation grouping and time-window behavior.
- `CorrelatedGroup` - Represents events grouped by a correlation key.
- `AutomationAction` - Defines logging, synthetic-event emission, HTTP callback, or sequenced rule actions.
- `AutomationRule` - Associates an event condition with an action and optional firing rate limit.
- `AutomationExecutor` - Registers rules, checks enabled conditions, applies rate limits, and executes actions.
- `EventCatalog` - Registers event schemas and validates events against their latest catalog entries.
- `CatalogEntry` - Stores the latest catalog schema, registration metadata, and schema history.
- `ValidationResult` - Reports whether event validation succeeded and contains any validation errors.
- `EventTypeStats` - Aggregates counts and latency for one event type.
- `AnalyticsSnapshot` - Captures totals, per-type statistics, and leading event sources at one point in time.
- `AnalyticsEngine` - Records event statistics and produces snapshots and HTML reports.

## Operator Usage

In the current source tree, `src/event_processing/` is not declared as a module in `src/lib.rs`, and there are no references to it in `src/commands/operator.rs` or other operator code found under `src/`. It is therefore not currently integrated into or executed by the operator binary; `EventProcessingSystem` is the module's intended unified entry point for use if and when it is wired into the operator.
