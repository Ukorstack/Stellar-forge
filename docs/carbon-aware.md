# Carbon-Aware Scheduling

## Overview

The `carbon_aware` module retrieves regional carbon-intensity information and uses it to inform Stellar node scheduling. `CarbonIntensityAPI` obtains intensity data from the configured provider, while `CarbonAwareScheduler` evaluates regional data and maintains scheduling statistics. The module's types represent current intensity, forecasts, per-region data, provider choices, and configuration. The scheduler is intended to favor lower-carbon regions when workloads can be placed flexibly. It is exported as a crate module with the API and scheduler as its primary entry points.

## Main types and functions

- `CarbonIntensityAPI` provides the API client for carbon-intensity data.
- `CarbonAwareScheduler` coordinates intensity-aware scheduling decisions.
- `CarbonStats` represents scheduler statistics.
- `CarbonIntensityData` models carbon-intensity information.
- `CarbonForecast` represents forecast intensity data.
- `RegionCarbonData` associates carbon data with a region.
- `CarbonAwareConfig` configures the carbon-aware feature.
- `CarbonProvider` identifies the supported carbon data provider.
- `CarbonIntensityAPI::new` constructs the API client from configuration.
- `CarbonAwareScheduler::new` constructs a scheduler using its configuration and API dependencies.
- `CarbonAwareScheduler::get_carbon_stats` returns current carbon scheduling statistics.
- `CarbonIntensityAPI::fetch_all_regions` retrieves regional intensity data; `fetch_region` retrieves one region.
- `CarbonAwareScheduler::score_nodes_carbon_aware` scores nodes, and `should_schedule_carbon_aware` checks whether a pod should use carbon-aware scheduling.

The scheduler can refresh regional data through `start_refresh_loop` and exposes its current values as `CarbonStats`.

`RegionCarbonData` stores the set of regional readings used when assessing placement choices.

## Operator usage

The module is exported from the crate as `carbon_aware`; its public exports include `CarbonIntensityAPI`, `CarbonAwareScheduler`, `CarbonIntensityData`, and `RegionCarbonData`. The scheduling component is the integration point for code that wants to use regional intensity data in placement decisions. Source inspection found no direct call from the main operator reconcile path.
