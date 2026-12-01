# Router Telemetry

Configure logging, metrics, and tracing with OpenTelemetry-compatible exporters.

## Telemetry Overview

The Router supports three types of telemetry:

| Type | Description | Exporters |
|------|-------------|-----------|
| **Logs** | Structured event logging | stdout, file |
| **Metrics** | Numerical measurements | Prometheus, OTLP, Datadog |
| **Traces** | Distributed request tracing | OTLP, Datadog (Zipkin deprecated; Jaeger removed — use OTLP) |

## Basic Configuration

```yaml
telemetry:
  exporters:
    logging:
      stdout:
        enabled: true
        format: json

    metrics:
      prometheus:
        enabled: true
        listen: 127.0.0.1:9090
        path: /metrics

    tracing:
      otlp:
        enabled: true
        endpoint: http://collector:4317
```

## Logging

### Stdout Logging

```yaml
telemetry:
  exporters:
    logging:
      stdout:
        enabled: true
        format: json  # or "text" for human-readable
```

### Log Level

Set via environment variable:
```bash
APOLLO_ROUTER_LOG=debug router
```

Or in configuration:
```yaml
telemetry:
  exporters:
    logging:
      stdout:
        enabled: true
      common:
        service_name: my-router
```

Log levels: `off`, `error`, `warn`, `info`, `debug`, `trace`

## Metrics

### Prometheus

```yaml
telemetry:
  exporters:
    metrics:
      prometheus:
        enabled: true
        listen: 127.0.0.1:9090
        path: /metrics
```

Access metrics at `http://localhost:9090/metrics`.

Common metrics:
- `apollo_router_http_requests_total` - Request count
- `apollo_router_http_request_duration_seconds` - Latency histogram
- `apollo_router_cache_hit_count` - Cache hit/miss
- `http.server.active_requests` - Currently active requests (replaces deprecated `apollo.router.session.count.active`)

### Response Cache Metrics (v2.6.0+)

| Metric | Description |
|--------|-------------|
| `apollo.router.operations.response_cache.fetch` | Time to fetch from cache |
| `apollo.router.operations.response_cache.insert` | Time to insert into cache |
| `apollo.router.operations.response_cache.invalidation.entry` | Entries invalidated |
| `apollo.router.cache.redis.commands_executed` | Total Redis commands |
| `apollo.router.cache.redis.errors` | Redis errors by type |

Full metrics reference and telemetry config: [response-caching.md](response-caching.md#observability)

### Cardinality Limits

OpenTelemetry metrics support up to 2000 distinct attribute combinations by default. When exceeded, additional combinations are grouped into an overflow series tagged `otel_metric_overflow="true"`. Monitor `apollo.router.telemetry.metrics.cardinality_overflow` to detect when a metric hits its limit.

```yaml
telemetry:
  exporters:
    metrics:
      common:
        cardinality_limit: 5000  # applies to every metric without a per-view override
        views:
          - name: http.server.request.duration
            cardinality_limit: 20000  # per-view value wins over global
```

### OTLP Metrics

```yaml
telemetry:
  exporters:
    metrics:
      otlp:
        enabled: true
        endpoint: http://collector:4317
        protocol: grpc  # or "http"
```

### Datadog Metrics

```yaml
telemetry:
  exporters:
    metrics:
      datadog:
        enabled: true
        endpoint: https://api.datadoghq.com
```

Set `DD_API_KEY` environment variable.

## Tracing

### OTLP (OpenTelemetry)

```yaml
telemetry:
  exporters:
    tracing:
      otlp:
        enabled: true
        endpoint: http://collector:4317
        protocol: grpc

      common:
        service_name: apollo-router
```

### Jaeger

The native Jaeger exporter was removed in Router v2. Jaeger now fully supports OTLP ingestion. Send traces to Jaeger via the OTLP exporter:

```yaml
telemetry:
  exporters:
    tracing:
      propagation:
        jaeger: true    # Jaeger propagation headers (not the exporter)
      otlp:
        enabled: true
        endpoint: "http://${env.JAEGER_HOST}:4317"
```

Jaeger must have `COLLECTOR_OTLP_ENABLED=true` and expose ports 4317/4318.

### Zipkin (deprecated)

> The native Zipkin exporter is deprecated and will be removed in the next major Router version. Prefer OTLP, but only when the Zipkin server can ingest it: stock Zipkin accepts only Zipkin formats on port 9411, and OTLP ingestion needs the [zipkin-otel](https://github.com/openzipkin-contrib/zipkin-otel) module (or an OpenTelemetry Collector in front of Zipkin).

**Native exporter (still works in v2, and the only option for a stock Zipkin server):**

```yaml
telemetry:
  exporters:
    tracing:
      zipkin:
        enabled: true
        endpoint: http://zipkin:9411/api/v2/spans
```

**Recommended replacement (OTLP, requires zipkin-otel on the Zipkin server):**

```yaml
telemetry:
  exporters:
    tracing:
      otlp:
        enabled: true
        endpoint: "http://${env.ZIPKIN_HOST}:9411"
        protocol: http
```

### Datadog

```yaml
telemetry:
  exporters:
    tracing:
      datadog:
        enabled: true
        endpoint: http://localhost:8126
```

## Sampling

Control trace sampling rate globally and per-exporter:

```yaml
telemetry:
  exporters:
    tracing:
      common:
        sampler: 0.1  # 10% global sampling rate

      otlp:
        enabled: true
        endpoint: http://collector:4317
        sampler: 0.02  # 2% to external OTLP (must not exceed common sampler)

      # Or always sample
      # common:
      #   sampler: always_on

      # Or never sample
      # common:
      #   sampler: always_off

  apollo:
    sampler: 0.1  # 10% to Apollo Studio (must not exceed common sampler)
```

Per-exporter `sampler` is available on OTLP, Zipkin, Datadog, and Apollo exporters. Each must not exceed `telemetry.exporters.tracing.common.sampler`.

The per-exporter `sampler` uses the same trace-ID-based algorithm as the common sampler: `sampler: 0.02` means 2% of all requests, not 2% of the already-sampled spans. When `parent_based_sampler` is enabled (default), traces arriving with a sampled `traceparent` header are forwarded regardless of the per-exporter sampler value.

## Selectors

### Router service selectors

| Selector | Description |
|----------|-------------|
| `response_errors_count` | JSONPath against response `errors` array, returns match count. Use as a counter value. |
| `response_errors_field` | JSONPath per error object, collects results as string array. Use for log attributes. |
| `router_overhead` | Router processing overhead in seconds (excludes subgraph wait time) |

Example — count errors per request:

```yaml
telemetry:
  instrumentation:
    instruments:
      router:
        my.errors.total:
          type: counter
          unit: error
          description: "Sum of GraphQL errors per request"
          value:
            response_errors_count: "$[*]"
```

Example — extract error codes for logging:

```yaml
telemetry:
  instrumentation:
    events:
      router:
        my.error.event:
          level: warn
          on: response
          condition:
            eq:
              - on_graphql_error: true
              - true
          attributes:
            error_messages:
              response_errors_field: "$.message"
            error_codes:
              response_errors_field: "$.extensions.code"
```

### Subgraph service selectors

| Selector | Description |
|----------|-------------|
| `response_cache` | Cache hit/miss count (`hit` or `miss`) |
| `response_cache_status` | Cache status string (`hit`, `partial_hit`, `miss`) |
| `response_cache_control` | Cache-Control fields (`max_age`, `scope`, `no_store`) |

### Deprecated metrics

| Old Name | Replacement |
|----------|-------------|
| `apollo.router.session.count.active` | `http.server.active_requests` |

## Custom Attributes

Add custom attributes to spans:

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          # Static attribute
          environment:
            static_value: production

          # From request header
          client_id:
            request_header: x-client-id

          # From response header
          cache_status:
            response_header: x-cache-status
```

## Trace Context Propagation

```yaml
telemetry:
  exporters:
    tracing:
      propagation:
        # W3C Trace Context (default)
        trace_context: true

        # Jaeger propagation
        jaeger: true

        # Zipkin B3
        zipkin: true

        # Datadog
        datadog: true
```

## GraphOS Studio

Send telemetry to GraphOS Studio:

```yaml
telemetry:
  apollo:
    client_name_header: apollographql-client-name
    client_version_header: apollographql-client-version
```

Requires `APOLLO_KEY` and `APOLLO_GRAPH_REF` environment variables.

## Complete Example

```yaml
telemetry:
  apollo:
    client_name_header: apollographql-client-name
    client_version_header: apollographql-client-version

  exporters:
    logging:
      stdout:
        enabled: true
        format: json

    metrics:
      prometheus:
        enabled: true
        listen: 0.0.0.0:9090
        path: /metrics

    tracing:
      otlp:
        enabled: true
        endpoint: http://otel-collector:4317
        protocol: grpc

      common:
        service_name: apollo-router
        sampler: 0.1  # 10% sampling

      propagation:
        trace_context: true

  instrumentation:
    spans:
      router:
        attributes:
          environment:
            static_value: ${env.ENVIRONMENT:-development}
          client:
            request_header: x-client-id
```

## Docker Compose Example

```yaml
version: "3.8"
services:
  router:
    image: ghcr.io/apollographql/router:latest
    ports:
      - "4000:4000"
      - "9090:9090"
    environment:
      - APOLLO_ROUTER_LOG=info
    volumes:
      - ./router.yaml:/etc/router/router.yaml
      - ./supergraph.graphql:/etc/router/supergraph.graphql

  prometheus:
    image: prom/prometheus
    ports:
      - "9091:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  jaeger:
    image: jaegertracing/all-in-one
    environment:
      - COLLECTOR_OTLP_ENABLED=true
    ports:
      - "16686:16686"     # Jaeger UI
      - "4317:4317"       # OTLP gRPC
```
