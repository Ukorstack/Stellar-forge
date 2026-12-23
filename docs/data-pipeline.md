# Data Pipeline

## Overview

The `src/data_pipeline/` module contains data-processing components for Stellar ledger and event data. Its main streaming path consumes Kafka messages, transforms and validates their JSON payloads, and fans records out to configured PostgreSQL, Elasticsearch, and S3 sinks. Supporting components provide ledger ingestion buffers, data-quality rules, partition keys, warehouse adapter interfaces, metrics, lineage tracking, and dead-letter handling. Kafka consumption is feature-gated; without the `kafka` feature, `DataPipeline` starts in a no-op mode.

## Main types and functions

### Configuration (`config.rs`)

- `PipelineConfig` holds Kafka, sink, and ETL settings, plus source topics, the consumer group, and the dead-letter topic.
- `KafkaConfig` defines broker, security, SASL, and fetch-buffer settings.
- `SinksConfig` enables optional PostgreSQL, Elasticsearch, and S3 sinks.
- `PostgresSinkConfig` specifies the database URL, destination table, and batch size.
- `ElasticsearchSinkConfig` specifies the endpoint, index, and batch size.
- `S3SinkConfig` specifies the bucket, object prefix, region, and batch size.
- `EtlConfig` controls invalid-record handling and pipeline metadata enrichment.

### Orchestration and records (`pipeline.rs`, `etl.rs`)

- `DataPipeline::new` creates an orchestrator from a `PipelineConfig`.
- `DataPipeline::start` builds configured sinks and starts processing in a background Tokio task.
- `PipelineHandle::shutdown` signals the background pipeline to stop.
- `PipelineHandle` exposes pipeline metrics and a lineage tracker.
- `EtlRecord` is the normalized record passed from transformation to sinks.
- `EtlTransformer::new` configures whether pipeline metadata is added.
- `EtlTransformer::transform` parses, validates, normalizes, and enriches a raw Kafka payload.
- `TransformError` describes schema, data-quality, and transformation failures.

### Ingestion and failed records (`ingestion.rs`, `dead_letter.rs`)

- `StreamConfig` sets the Stellar Core endpoint, starting ledger, polling interval, buffer capacity, and batch size.
- `LedgerRecord` represents a raw ledger record; `LedgerRecord::new` creates one with default field values.
- `LedgerIngestion::new` initializes the bounded in-memory ledger buffer and metrics.
- `LedgerIngestion::ingest_record` adds a record to the buffer, dropping the oldest if it is full.
- `LedgerIngestion::drain_batch` removes up to the configured batch size for downstream processing.
- `LedgerIngestion::metrics` returns the current ingestion counters and buffer utilization.
- `LedgerIngestion::start` runs the ledger-ingestion loop; `LedgerIngestion::stop` stops it.
- `FailedRecord` stores a failed payload, its stage and error, and its retry state.
- `FailedRecord::is_exhausted` reports whether the record has reached its retry limit.
- `DeadLetterQueue` is a capacity-limited in-memory queue for failed records.
- `DeadLetterQueue::drain_for_retry` removes and returns records that have retries remaining.

### Sinks and quality (`sinks.rs`, `quality.rs`)

- `Sink` defines the asynchronous `write_batch` interface and a sink name.
- `SinkError` represents sink-specific and serialization errors.
- `build_sinks` constructs the configured PostgreSQL, Elasticsearch, and S3 sinks.
- `DataQualityEngine::with_default_rules` creates an engine with the built-in ledger quality checks.
- `DataQualityEngine::validate` checks one `EtlRecord` and returns its violations.
- `DataQualityEngine::validate_batch` returns a `QualityReport` for a batch.
- `ValidationRule::new` creates a named quality rule with a severity and record-check closure.
- `QualityReport::has_critical` indicates whether a report contains a critical violation.

### Partitioning, warehouses, and observability

- `PartitionKey::storage_path` formats a partition key as a storage path.
- `PartitionStrategy::compute_key` derives a partition key from an ETL record.
- `PartitionStrategy::group` groups records by their computed partition keys.
- `WarehouseConfig::noop` creates a no-op warehouse configuration for dry runs.
- `WarehouseAdapter` defines the interface for writing partition batches and ensuring tables.
- `create_adapter` selects a warehouse adapter from its configuration.
- `PipelineMetrics::snapshot` returns a snapshot of the pipeline counters and latency.
- `PipelineMonitor::record_ingestion`, `record_transform`, `record_quality`, `record_write`, and `record_dlq` update monitored metrics.
- `PipelineMonitor::prometheus_metrics` renders the monitor metrics in Prometheus text format.
- `LineageTracker::record` records a processing event for a record.
- `LineageTracker::snapshot` and `LineageTracker::for_record` retrieve recorded lineage events.

## Use in the operator

The operator crate exports this module as `crate::data_pipeline` from `src/lib.rs`. The current source does not show a controller or reconciler calling it, so it is available as an operator library component but is not wired into a reconciliation path. The Kafka-backed `DataPipeline` orchestration and the Stellar Core `LedgerIngestion` helper are separate entry points in the module.
