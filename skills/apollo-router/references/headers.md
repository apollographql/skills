# Header Configuration

Configure how the Router handles HTTP headers for requests to subgraphs and responses to clients.

## Header Propagation

Pass headers from client requests to subgraph requests.

### Propagate All Headers

```yaml
headers:
  all:
    request:
      - propagate:
          matching: ".*"  # Regex pattern
```

### Propagate Specific Headers

```yaml
headers:
  all:
    request:
      # Propagate by exact name
      - propagate:
          named: Authorization

      # Propagate by pattern
      - propagate:
          matching: "^x-.*"  # All x-* headers

      # Rename while propagating
      - propagate:
          named: Authorization
          rename: X-Auth-Token
```

### Per-Subgraph Headers

```yaml
headers:
  # Default for all subgraphs
  all:
    request:
      - propagate:
          named: Authorization

  # Override for specific subgraph
  subgraphs:
    products:
      request:
        - propagate:
            named: Authorization
        - propagate:
            named: X-Products-Key
```

## Inserting Headers

Add static or dynamic headers to subgraph requests.

### Static Headers

```yaml
headers:
  all:
    request:
      - insert:
          name: X-Router-Version
          value: "1.0"

      - insert:
          name: X-Api-Key
          value: ${env.API_KEY}  # From environment
```

### Dynamic Headers from Context

```yaml
headers:
  all:
    request:
      # Insert from request context
      - insert:
          name: X-Request-Id
          from_context: request_id

      # Insert from response context (for response headers)
      - insert:
          name: X-Trace-Id
          from_context: apollo_telemetry::trace_id
```

### Headers from Request Body

```yaml
headers:
  all:
    request:
      # Insert from request body using JSON path
      - insert:
          name: X-Operation-Name
          path: ".operationName"
          default: "UNKNOWN"

      # Nested JSON path
      - insert:
          name: X-App-Name
          path: ".extensions.metadata[0].app_name"
```

## Removing Headers

Remove headers before sending to subgraphs or clients.

```yaml
headers:
  all:
    request:
      # Remove specific header
      - remove:
          named: Cookie

      # Remove by pattern
      - remove:
          matching: "^x-internal-.*"
```

## Response Headers

Configure headers sent back to clients.

```yaml
headers:
  all:
    # Response headers to clients
    response:
      # Propagate from subgraph response
      - propagate:
          named: X-Cache-Status

      # Insert static header
      - insert:
          name: X-Powered-By
          value: "Apollo Router"

      # Remove sensitive headers
      - remove:
          named: X-Internal-Debug
```

## Default Headers

Headers sent to subgraphs by default:

| Header | Description |
|--------|-------------|
| `Content-Type` | `application/json` |
| `Accept` | `application/json` |
| `apollographql-client-name` | Client name (if provided) |
| `apollographql-client-version` | Client version (if provided) |

## Complete Example

```yaml
headers:
  all:
    request:
      # Propagate auth
      - propagate:
          named: Authorization

      # Propagate custom headers
      - propagate:
          matching: "^x-custom-.*"

      # Add router metadata
      - insert:
          name: X-Router-Request-Id
          from_context: request_id

      # Remove cookies (not needed by subgraphs)
      - remove:
          named: Cookie

    response:
      # Add cache headers
      - insert:
          name: Cache-Control
          value: "private, max-age=60"

      # Propagate trace ID
      - propagate:
          named: X-Trace-Id

  subgraphs:
    products:
      request:
        # Additional header for products
        - insert:
            name: X-Products-Version
            value: "v2"

    legacy-service:
      request:
        # Rename header for legacy service
        - propagate:
            named: Authorization
            rename: X-Legacy-Auth
```

## Header Order

Operations execute in order. Later operations can override earlier ones:

```yaml
headers:
  all:
    request:
      # First: propagate all
      - propagate:
          matching: ".*"
      # Then: remove sensitive ones
      - remove:
          matching: "^x-internal-.*"
      # Finally: add new ones
      - insert:
          name: X-Router
          value: "true"
```

## Environment Variable Expansion

```yaml
headers:
  all:
    request:
      - insert:
          name: X-Api-Key
          value: ${env.API_KEY}

      - insert:
          name: X-Environment
          value: ${env.ENVIRONMENT:-development}  # With default
```

## Common Patterns

### Authentication Propagation

```yaml
headers:
  all:
    request:
      - propagate:
          named: Authorization
      - propagate:
          named: Cookie
```

### Request Tracing

```yaml
headers:
  all:
    request:
      - propagate:
          named: X-Request-Id
      - propagate:
          named: X-Correlation-Id
      - insert:
          name: X-Router-Trace
          from_context: apollo_telemetry::trace_id
```

### Multi-Tenant Headers

```yaml
headers:
  all:
    request:
      - propagate:
          named: X-Tenant-Id
      - propagate:
          named: X-Organization-Id
```

## Header Masking (v2.16.0+)

The router automatically masks sensitive header values in logs, telemetry events, and coprocessor communications to prevent accidental exposure of credentials, API keys, and session tokens.

**Fail-secure by default**: when no `masking:` block is configured, masking is enabled with a built-in sensitive-header list (`authorization`, `cookie`, `set-cookie`, `x-api-key`, etc.). Header name matching is case-insensitive. Masked values appear as `***MASKED***` while preserving header names for debugging.

On v2.16.0+, `request` is a mapping with two keys: `operations` (the list of `propagate`/`insert`/`remove` rules) and `masking`. The bare list form used in the other examples in this file (`request:` followed directly by `- propagate: ...`) is still accepted: the router wraps it under `operations` automatically and logs a startup warning asking you to update the file. A bare list can't hold `masking`, so move the rules under `operations` when you add it. `response` accepts `masking` only.

```yaml
headers:
  all:
    request:
      operations:
        - propagate:
            named: Authorization
      masking:
        enabled: true  # default
        sensitive_headers:
          - x-custom-secret  # additional headers on top of built-in list
    response:
      masking:
        enabled: true
        sensitive_headers:
          - x-internal-trace-id

  subgraphs:
    products:
      request:
        operations:
          - insert:
              name: X-Subgraph
              value: products
        masking:
          enabled: true
          sensitive_headers:
            - x-products-api-key
```

To replace the built-in list entirely (advanced):

```yaml
headers:
  all:
    request:
      masking:
        replace_defaults: true
        sensitive_headers:
          - x-only-this
```

Connectors have no `masking` block. They inherit the masking rules of their parent subgraph.

### Per-Selector Override (telemetry)

Telemetry header selectors accept an optional `redact` field to override masking for a single attribute:

- `redact: mask` — always mask this header's value
- `redact: allow` — always emit the raw value
- Omitted (default) — defer to configured masking rules

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          my.auth.header:
            request_header: authorization
            redact: mask
```

> **Security:** Masking applies to header *values* only. If a coprocessor copies a sensitive header value into a request `body` or `context`, that copy is logged verbatim. Avoid placing secrets in those fields when debug logging is enabled.
