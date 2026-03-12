# OpenTelemetry Stack Modernization

## Overview

The observability stack was modernized from an 8-service setup to a streamlined 5-service architecture while preserving full traces, metrics, and logs functionality.

## Services Removed

- **Jaeger** — Tempo natively supports the Jaeger protocol, making a standalone Jaeger instance redundant.
- **Zipkin** — Same as above; Tempo accepts Zipkin spans directly.
- **Prometheus** — Replaced by Mimir, which is fully Prometheus-compatible and serves as both scrape target and long-term storage. The previous setup had Prometheus remote-writing to Mimir anyway, creating duplicate data.

## Current Architecture

```
Applications
    |
    | OTLP (gRPC :9001 / HTTP :9002)
    v
OTel Collector (otel/opentelemetry-collector-contrib:0.120.0)
    |
    |--- traces -----> Tempo (grafana/tempo:2.7.1)             :3200
    |--- metrics ----> Mimir (grafana/mimir:2.15.0)            :9009
    |--- logs -------> Loki  (grafana/loki:3.4.2)              :3100
    |
    |--- all signals -> file exporters (_logs/otel-collector/)

Grafana (grafana/grafana:11.5.2)                               :3000
    |--- queries Tempo for traces
    |--- queries Mimir for metrics (Prometheus-compatible API)
    |--- queries Loki for logs
```

## Changes Applied

### docker-compose.yml
- Removed deprecated `version: '3'` field.
- Pinned all images to specific versions.
- Added `restart: unless-stopped` to all services.
- Removed Jaeger, Zipkin, and Prometheus services and their associated ports/dependencies.

### otel-collector/config.yaml
- Replaced deprecated `loki` exporter with `otlphttp/loki` (pointing to Loki's `/otlp` endpoint).
- Removed `zipkin`, `otlp/jaeger`, and `prometheus` exporters.
- Added `memory_limiter` processor (512 MiB limit, 128 MiB spike) before `batch`.
- Enabled `health_check` extension.

### tempo/tempo.yaml
- Fixed `replication_factor` from 3 to 1 (single-instance deployment).
- Removed deprecated `opencensus` receiver.
- Set OTLP receiver endpoints to `0.0.0.0` so the collector can reach Tempo over the Docker network.

### grafana/datasources.yml
- Consolidated to three datasources: Mimir, Loki, Tempo.
- Added `tracesToMetrics` link from Tempo to Mimir.
- Removed Jaeger, Zipkin, and standalone Prometheus datasources.

### Removed
- `prometheus/prometheus.yml` — no longer needed.
