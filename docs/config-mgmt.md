# Configuration Management (`src/config_mgmt/`)

## Overview

The `config_mgmt` module provides advanced configuration management capabilities for `StellarNode` specifications and operator configurations. It is organized into five submodules covering rule-based validation, change impact analysis, drift detection, version history tracking, and automated rollback checks. Together, these components help catch invalid specs before they are applied, estimate whether a configuration change will require a restart or cause downtime, and detect divergence between desired and actual runtime state. When deployment failures occur, the module also determines whether a rollback is warranted and identifies the previous configuration version to restore.

## Main Types and Functions

### Core (`src/config_mgmt/mod.rs`)

- `ConfigChangeResult` — Represents the outcome of a configuration change, including success status, version number, message, impact score, and validation errors.
- `ConfigMetadata` — Stores audit metadata for configuration history entries, including author, timestamp, reason, and previous hash.

### Drift Detection (`src/config_mgmt/drift.rs`)

- `DriftReport` — Records a single field-level discrepancy between desired and actual `StellarNodeSpec` values along with its severity.
- `DriftSeverity` — Classifies configuration drift as `Critical`, `Major`, or `Minor`.
- `DriftDetector` — Stateless utility for comparing desired and actual node specifications.
- `DriftDetector::detect_drift` — Compares desired and actual `StellarNodeSpec` instances and returns `DriftReport` entries for `version` (`Critical`) and `resources.requests` (`Major`) mismatches.
- `DriftDetector::should_remediate` — Returns `true` if any reported drift has `Critical` or `Major` severity.

### Impact Analysis (`src/config_mgmt/impact.rs`)

- `ImpactAnalysis` — Summarizes the estimated effect of a spec change, including a `0.0`–`1.0` impact score, restart and downtime flags, and CPU/memory deltas.
- `ImpactAnalyzer` — Stateless utility for evaluating the operational risk of configuration updates.
- `ImpactAnalyzer::analyze` — Scores differences between an old and new `StellarNodeSpec` across version, resource, and network changes to produce an `ImpactAnalysis`.

### Rollback (`src/config_mgmt/rollback.rs`)

- `RollbackManager` — Stateless utility for deciding when to roll back a failing deployment and selecting a target spec.
- `RollbackManager::should_rollback` — Checks node status conditions and returns `true` when `Ready` is `False` due to `CrashLoopBackOff` or `ImagePullBackOff`.
- `RollbackManager::get_rollback_target` — Looks up the version immediately preceding the latest entry in a `VersionManager` and returns its `StellarNodeSpec`.

### Validation (`src/config_mgmt/validation.rs`)

- `ValidationRule` — Describes a named validation rule with its description and `ValidationSeverity`.
- `ValidationSeverity` — Categorizes validation findings as `Error`, `Warning`, or `Info`.
- `Validator` — Stateless engine for validating `StellarNodeSpec` objects against operator rules.
- `Validator::validate` — Checks CPU request/limit consistency, non-empty software version, custom network passphrase presence, and validator node configuration, returning any error messages.

### Versioning (`src/config_mgmt/versioning.rs`)

- `ConfigVersion` — Represents a single versioned snapshot of a `StellarNodeSpec` with its version number, UTC timestamp, and serialized hash.
- `VersionManager` — Maintains a bounded in-memory `VecDeque` of `ConfigVersion` entries up to `max_history`.
- `VersionManager::new` — Creates a `VersionManager` with the specified maximum history capacity.
- `VersionManager::push` — Hashes and appends a `StellarNodeSpec` as the next version, evicting the oldest entry if the history limit is reached.
- `VersionManager::get_latest` — Returns a reference to the most recent `ConfigVersion`, if any.
- `VersionManager::get_version` — Looks up and returns a reference to a specific `ConfigVersion` by version number.

## Where It Is Used in the Operator

- **Controller Reconciler (`src/controller/reconciler.rs`)**: During `StellarNode` reconciliation, the reconciler calls `Validator::validate` to check incoming specs for configuration errors and `RollbackManager::should_rollback` on status conditions to detect critical deployment failures.
- **REST API Dashboard (`src/rest_api/dashboard_handlers.rs` and `src/rest_api/dashboard_dto.rs`)**: The `analyze_config_impact` handler calls `ImpactAnalyzer::analyze` and `Validator::validate` to return a `ConfigImpactResponse`, while `ConfigDriftResponse` exposes `DriftReport` entries for cluster drift reporting.
