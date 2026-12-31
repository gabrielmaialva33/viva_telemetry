# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.0.103] - 2026-12-31

### Fixed

- Histogram output follows the Prometheus text format, including bucket order when other labels end in `le`.
- `bench` honours the configured confidence level.

## [1.0.102] - 2026-05-20

### Fixed

- Replaced `list.range/2` (removed from `gleam_stdlib` 1.0) with a local
  `range_int/2` helper across `viva_telemetry/bench` and example modules.
  Restores build compatibility with the current Gleam stdlib.

### Changed

- Bumped minimum `gleam_stdlib` requirement to `>= 0.55.0` to align with the
  range-helper migration.

## [1.0.1] - 2025-01-26

### Fixed
- `print_stderr` now correctly writes to stderr using `standard_error`
- `version()` function returns correct version
- Removed "coming soon" from module docstrings

### Improved
- WCAG accessible colors in Mermaid diagrams
- Added `internal_modules` config for cleaner documentation
- Replaced ASCII art with proper Markdown tables

## [1.0.0] - 2025-01-26

### Added
- **Logging**: Structured logging with RFC 5424 levels
  - Console, JSON, and File handlers
  - Context propagation
  - Lazy evaluation for performance
  - Sampling for high-volume logs
- **Metrics**: Counter, Gauge, and Histogram types
  - ETS-backed storage
  - Prometheus export format
  - BEAM memory tracking
- **Benchmarking**: Statistical benchmarks
  - Warmup and sample collection
  - Mean, stddev, percentiles (p50, p95, p99)
  - 95% confidence intervals
  - JSON/Markdown export
  - Comparison with speedup calculation

### Infrastructure
- CI/CD with auto-publish to Hex on tags
- 32 tests covering all modules
- Examples for each module
