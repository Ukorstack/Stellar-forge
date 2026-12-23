# Database Management

## Overview

The `db_management` module provides a unified analysis and maintenance facade for Horizon and Soroban PostgreSQL databases. `DbOptimizer` coordinates query analysis, index review, vacuum scheduling, connection-pool recommendations, replication checks, and backup reporting. Its full analysis returns a `DashboardSnapshot` that can also be rendered as HTML. Configuration selects a database target and sets thresholds and pool bounds. The module also exposes its backup manager for manual backup and point-in-time-recovery operations.

## Main types and functions

- `DbOptimizer` owns the database pool and composes the analysis subsystems.
- `DbOptimizer::new` creates the facade from a `PgPool` and `DbManagementConfig`.
- `DbOptimizer::run_full_analysis` runs query, index, vacuum, pool, replication, and backup analysis and returns a `DashboardSnapshot`.
- `DbOptimizer::html_dashboard` returns the full analysis rendered as HTML.
- `DbOptimizer::backup_manager` exposes the shared `BackupManager`.
- `DbManagementConfig`, `DbTarget`, `HealthStatus`, and `DbAlert` define settings, target selection, health, and alerts.
- `QueryAnalyzer`, `QueryStat`, and `QueryAnalysisReport` analyze query performance and report statistics.
- `IndexManager`, `MissingIndexHint`, `UnusedIndex`, and `IndexReport` describe index analysis results.
- `VacuumScheduler`, `TableBloat`, and `VacuumReport` represent vacuum scheduling and table-bloat findings.
- `PoolOptimizer`, `PoolStats`, `PoolRecommendation`, and `PoolReport` report pool statistics and recommendations.
- `ReplicationMonitor`, `ReplicaStatus`, and `ReplicationReport` represent replication health information.
- `BackupManager`, `BackupRecord`, `BackupStatus`, `PitrPoint`, and `BackupReport` describe backup and recovery-point reporting.
- `DashboardSnapshot` combines subsystem reports into a dashboard view.

## Operator usage

The module is exported from the crate as `db_management` and operates on a supplied SQLx `PgPool`. Callers can target Horizon, Soroban, or a custom database with `DbTarget`. `DbOptimizer` is the main integration point; its source runs the analysis subsystems together and exposes the resulting dashboard and backup manager.
