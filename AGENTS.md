# AGENTS.md

Instructions for coding agents (Codex, Claude Code, OpenCode, Gemini CLI) working in this repository. `CLAUDE.md` only imports this file.

## What this is

`viva_telemetry` is an **observability suite for Gleam on the BEAM**: three
independent surfaces — structured logging, Prometheus-shaped metrics, and
statistical micro-benchmarks. Pure Gleam plus two small Erlang FFI files.
Part of the VIVA ecosystem; `viva_tensor` and the main `viva` app depend on it.

- Target: `erlang` only. License: **Apache-2.0** (the other `viva_*` packages are MIT).
- Version: see `gleam.toml` (VIVA `X.Y.NNN` scheme).
- Tests: 41 (2026-11-01, Gleam 1.17.0 / OTP 28 — all passing, format clean).

## Commands

```bash
gleam deps download
gleam build
gleam test                       # gleeunit, test/viva_telemetry_test.gleam
gleam format --check src test    # CI gate (make check)
gleam format src test            # make format
gleam docs build                 # make docs
gleam run -m viva_telemetry/examples/log_example      # make log
gleam run -m viva_telemetry/examples/metrics_example  # make metrics
gleam run -m viva_telemetry/examples/bench_example    # make bench
gleam publish                    # make publish (maintainer only)
```

`Makefile` wraps the above (`build test bench log metrics docs format check clean publish examples`).

## Layout

```
src/viva_telemetry.gleam              Facade: info/error shortcuts
src/viva_telemetry/log.gleam          Structured logging API
src/viva_telemetry/log/level.gleam    Levels (internal for docs)
src/viva_telemetry/log/entry.gleam    Log entry record (internal for docs)
src/viva_telemetry/log/handler.gleam  Console / JSON-file / Erlang :logger handlers
src/viva_telemetry/metrics.gleam      Counter, Gauge, Histogram, BeamMemory, Prometheus export
src/viva_telemetry/bench.gleam        run/run_with_config/run_all/compare, JSON + Markdown output
src/viva_telemetry/examples/          Runnable examples (also used as smoke checks)
src/viva_telemetry_ffi.erl            Logging FFI (Erlang :logger bridge)
src/viva_telemetry_metrics_ffi.erl    ETS-backed metric storage
test/viva_telemetry_test.gleam        Full suite
```

`[documentation] internal_modules` in `gleam.toml` hides `log/entry` and
`log/level` from hexdocs; register new internal modules there.

## Conventions

- Public types/functions carry `///` docs; modules carry `////`.
- `case`, never `match`. `let assert` only in tests. Public API returns `Result`
  with typed errors, never bare `String`.
- Metrics live in ETS via the FFI — tests that touch metrics should call
  `metrics.reset()` so state doesn't leak between tests.
- **No `list.range`.** It was replaced in 1.0.102 by a local `range_int`
  helper (`bench.gleam`, examples) to stay compatible with newer
  `gleam_stdlib`. Keep that pattern; don't reintroduce `list.range`.
- Run `gleam format` before committing (Claude Code does it via hook; Codex must
  run it explicitly). CI (`.github/workflows/test.yml`, Gleam 1.16 / OTP 27)
  runs `gleam test` and `gleam format --check`.

## Dependencies

| Dep            | Range                     | Purpose                 |
| :------------- | :------------------------ | :---------------------- |
| `gleam_stdlib` | `>= 0.55.0 and < 2.0.0`    | core                    |
| `gleam_json`   | `>= 3.0.0 and < 4.0.0`     | JSON log/bench output   |
| `simplifile`   | `>= 2.2.0 and < 3.0.0`     | JSON file log handler   |

Dev: `gleeunit`. No `viva_*` upstream deps — this is a leaf package.

## Ecosystem notes (VIVA)

- Downstream pins: `viva_tensor` requires `>= 1.0.102`; `viva` requires `>= 1.0.1`.
  Breaking the public API of `log`/`metrics`/`bench` ripples into both — run
  their test suites before publishing.
- Release: bump `gleam.toml`, add `CHANGELOG.md` entry, tag `vX.Y.NNN`, `gleam publish`.
- `gleam.toml` `links` still points "VIVA Project" at `viva_gleam`; the repo is
  now `gabrielmaialva33/viva`. Fix when touching metadata.
