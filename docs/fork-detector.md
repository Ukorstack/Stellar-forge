# Fork Detector

## Overview

The `fork_detector` module monitors the local Stellar Core ledger and compares it with observations from configured anchor endpoints. It checks hashes at matching ledger sequences and determines whether the local node diverges from the anchor majority. Persistent divergence beyond the configured ledger threshold raises an alert, while polling errors and synchronization confidence are exposed through Prometheus metrics. The module also serves `/metrics`, `/healthz`, and `/readyz` endpoints for monitoring and probes.

## Main types and functions

- `ForkDetectorConfig` sets the local endpoint, anchor endpoints, polling and timeout intervals, divergence threshold, metrics bind address, network, and node label.
- `LedgerObservation` records a source, ledger sequence, hash, and fetch success status.
- `ForkCheckResult` summarizes local ledger state, anchor agreement, detected divergence, and sync confidence for a poll cycle.
- `StellarCoreInfoResponse`, `StellarCoreInfo`, and `StellarCoreLedger` model the relevant Stellar Core `/info` response.
- `HorizonLedgersResponse`, `HorizonEmbedded`, and `HorizonLedger` model the latest-ledger Horizon response.
- `ForkDetectorLabels` labels metrics with network and node identifiers.
- `build_registry` creates a Prometheus registry containing the detector's metric families.
- `run_fork_detector` starts periodic local and anchor polling, comparison, alerts, and the metrics HTTP server.
- `SYNC_CONFIDENCE` reports the agreement fraction as an integer gauge scaled from 0 to 1000.
- `CONSECUTIVE_DIVERGING_LEDGERS` tracks consecutive divergent cycles; `FORK_ALERTS_TOTAL` counts fired alerts.
- `POLL_ERRORS_TOTAL`, `LOCAL_LEDGER_SEQUENCE`, and `RESPONDING_ANCHORS` expose poll health and current observations.

Configuration defaults are defined by `ForkDetectorConfig::default`. The poll interval and request timeout are expressed in seconds.

The detector compares anchor observations at the same ledger sequence as the local observation. Sync confidence is the fraction of responding anchors that agree.

The metrics server exposes readiness only after a successful local ledger observation.

## Operator usage

The detector is shipped as the standalone `stellar-fork-detector` binary, which loads `ForkDetectorConfig` and calls `run_fork_detector`. It runs as a monitoring sidecar or process alongside Stellar Core; the module source does not attach it to the main operator reconciliation path.
