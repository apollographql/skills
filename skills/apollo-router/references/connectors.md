# Router Connectors Configuration (v2)

Apollo Connectors are configured in Router v2 under the `connectors` key.

## Core Rules

- Use `connectors` (GA), not `preview_connectors` (early v2 preview).
- Source keys use `<subgraph>.<source>` naming.
- `<source>` must match the `@source(name: "...")` used in your connector schema.

## Minimal Router v2 Example

```yaml
connectors:
  sources:
    my_subgraph.my_api:
      $config:
        api_version: "v2"
        feature_flag: true
```

Use `${env.VAR}` for sensitive values instead of hardcoding secrets in `$config`.

## Configuration Fields

| Field | Default | Description |
|-------|---------|-------------|
| `sources` | `{}` | Source-to-config mapping using `<subgraph>.<source>` keys |
| `subgraphs` | `{}` | **Deprecated.** Use `sources` instead |
| `max_requests_per_operation_per_source` | `null` (unlimited) | Maximum HTTP requests a single GraphQL operation can make to each connector source |
| `debug_extensions` | `false` | Include connector debug information in GraphQL response extensions |
| `expose_sources_in_context` | `false` | Expose the list of connector sources used in the query plan via the `apollo_connectors::sources_in_query_plan` context key |

### Full configuration example

```yaml
connectors:
  max_requests_per_operation_per_source: 50
  debug_extensions: false     # set true only in development
  expose_sources_in_context: false
  sources:
    my_subgraph.my_api:
      $config:
        api_version: "v2"
```

> **Security:** Do not enable `debug_extensions` in production — it exposes internal connector request details in GraphQL responses.

## Migration Note

If you have early v2 preview config:

- Rename `preview_connectors` -> `connectors`
- Move source mapping from `subgraphs.<name>.sources.<source>` to `sources.<subgraph>.<source>`
- Rename `connectors.subgraphs` -> `connectors.sources` (the `subgraphs` key is deprecated)

## Connect Protocol Versions

Connect v0.4 is GA — the `preview_connect_v0_4` configuration key is a deprecated no-op and can be safely removed.

## Parameter Checklist

- Subgraph name (for example: `products`)
- Source name (for example: `inventory`)
- `$config` keys used by your schema (for example: `api_version`)

## Validate

```bash
router config validate router.yaml
```

## Response Caching for Connectors

Router v2.19.0+ can cache connector HTTP responses with the `response_cache.connector` block. See [Connector response caching](response-caching.md#connector-response-caching) for configuration, including how to choose `cache_key_headers` safely.
