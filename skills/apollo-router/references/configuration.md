# Router Configuration Reference

The Router is configured via a YAML file (`router.yaml`). This reference covers the most common configuration options.

## Basic Structure (v2 default)

```yaml
supergraph:
  listen: 127.0.0.1:4000
  introspection: true
  path: /

sandbox:
  enabled: true

homepage:
  enabled: false

cors:
  allow_any_origin: true  # development only

headers:
  all:
    request:
      - propagate:
          matching: ".*"

telemetry:
  # ... telemetry config
```

## Basic Structure (v1 legacy)

```yaml
cors:
  origins:
    - "*"
```

## Supergraph Configuration

```yaml
supergraph:
  # Address to listen on
  listen: 127.0.0.1:4000

  # GraphQL endpoint path (v2 default is "/")
  path: /

  # Enable introspection queries
  introspection: true

  # Query planning options
  query_planning:
    # Enable query plan caching
    cache:
      in_memory:
        limit: 512
```

## Sandbox and Introspection

```yaml
# Apollo Sandbox (GraphQL IDE)
sandbox:
  enabled: true  # Disabled by default in production

# Introspection (required for Sandbox)
supergraph:
  introspection: true  # Disabled by default in production
```

For development mode, both are enabled automatically with `--dev`.

## CORS Configuration

> **v1 vs v2**: CORS schemas are incompatible. See [divergence-map.md](../divergence-map.md) for details.

### v1 (flat schema)

```yaml
cors:
  origins:
    - http://localhost:3000
    - https://studio.apollographql.com
  allow_headers:
    - Content-Type
    - Authorization
  methods:
    - GET
    - POST
    - OPTIONS
  allow_credentials: true
  max_age: 24h  # duration string
```

### v2 (policies schema)

```yaml
cors:
  allow_credentials: true
  methods:
    - GET
    - POST
    - OPTIONS
  max_age: 24h
  expose_headers: []           # response headers visible to browser scripts
  policies:
    - origins:
        - https://app.example.com
        - https://studio.apollographql.com
      match_origins:                      # regex patterns for dynamic origins
        - "^https://.*\\.example\\.com$"
      allow_headers:
        - Content-Type
        - Authorization
      expose_headers:
        - X-Request-Id
      private_network_access:             # allow requests to private networks
        access_id: "01:23:45:67:89:0A"   # optional device identifier
        access_name: "internal device"    # optional device name
```

Per-policy fields (`allow_credentials`, `allow_headers`, `expose_headers`, `methods`, `max_age`) inherit from global defaults unless explicitly overridden. Set `methods: []` in a policy to allow no methods for that origin.

`match_origins` entries are regular expressions, so anchor them and escape dots (`^https://.*\.example\.com$`); a glob such as `https://*.example.com` matches nothing. `private_network_access` is set per policy only.

## Subgraph Configuration

```yaml
# Override subgraph URLs (useful for local development)
override_subgraph_url:
  products: http://localhost:4001/graphql
  reviews: http://localhost:4002/graphql

# Subgraph-specific settings
traffic_shaping:
  all:
    timeout: 30s
  subgraphs:
    products:
      timeout: 60s  # Override for slow subgraph
```

## Traffic Shaping

```yaml
traffic_shaping:
  # Apply to all subgraphs
  all:
    # Request timeout
    timeout: 30s

    # Rate limiting
    global_rate_limit:
      capacity: 1000
      interval: 1s

  # Router-level settings
  router:
    timeout: 60s

  # Per-subgraph settings
  subgraphs:
    slow-service:
      timeout: 120s
```

`traffic_shaping.deduplicate_variables` is deprecated and ignored — variable deduplication is always enabled.

## Authentication (JWT)

> **v1 vs v2**: The `issuer` field was renamed to `issuers` (plural array) in v2. `issuer` is v1-only.

### v1

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          issuer: https://auth.example.com/  # singular string

authorization:
  require_authentication: true
```

### v2

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          issuers:                              # plural array
            - https://auth.example.com/
          allow_missing_exp: false              # set true to accept tokens without exp
          poll_interval: 60s
      header_name: Authorization               # default
      header_value_prefix: Bearer              # default
      ignore_other_prefixes: false             # set true to allow other auth schemes
      on_error: Error                          # Error | RedactedError | Continue
      # When `issuers` is configured, tokens without an `iss` claim are rejected.
      sources:                                 # alternative token locations
        - type: header
          name: X-Authorization
          value_prefix: Bearer
        - type: cookie
          name: authz

authorization:
  require_authentication: true
```

`on_error` controls behavior on JWT validation failure: `Error` returns details, `RedactedError` returns a generic message (recommended for public APIs), `Continue` proceeds with no claims.

When `issuers` is configured, the router rejects JWTs that lack an `iss` claim entirely (v2.16.1+). If your identity provider omits `iss` from some tokens, add an `iss` claim on the IdP side. Removing `issuers` also stops the rejections, but it turns off issuer checking for every token: the router then accepts any token signed by a trusted JWKS key, whatever its issuer.

## Authorization Directives (field-level)

`authorization.require_authentication` above is an all-or-nothing gate on the whole request. For **field- and type-level** access control, use the declarative authorization directives — `@authenticated`, `@requiresScopes`, and `@policy` — applied in your **subgraph schemas**. The router filters out unauthorized fields before query planning and returns `UNAUTHORIZED_FIELD_OR_TYPE` errors for them.

> **GraphOS feature.** Requires a router connected to GraphOS — Router v1.29.1+; on Developer/Standard plans, Router v2.6.0+. The directives need a **claims source**: configure JWT authentication (claims land at the `apollo::authentication::jwt_claims` context key) or inject claims with a coprocessor.

> **Enabled by default.** The directives are on as soon as your router is GraphOS-connected and your schema uses them. Config only *disables* them:

```yaml
authorization:
  directives:
    enabled: false   # default is true — only set this to turn directives OFF
```

The directives themselves live in subgraph schemas, imported via `@link`:

```graphql
extend schema
  @link(url: "https://specs.apollo.dev/federation/v2.6",
        import: ["@authenticated", "@requiresScopes", "@policy"])

type Query {
  me: User @authenticated
  users: [User!]! @requiresScopes(scopes: [["read:others"]])
}

type User {
  id: ID!
  email: String @requiresScopes(scopes: [["read:email"]])
  creditCard: String @policy(policies: [["read_credit_card"]])
}
```

- `@authenticated` — field requires any valid identity (claims present).
- `@requiresScopes(scopes: [[...]])` — requires specific scopes. Inner array = **AND**, outer array = **OR**. Reads the `scope` key (space-separated string) from the claims object.
- `@policy(policies: [[...]])` — custom authorization. Requires a **Supergraph plugin** (Rhai script or coprocessor): the router populates `apollo::authorization::required_policies` as a `policy -> null` map, and your plugin sets each to `true`/`false`. Unset (`null`) is treated as `false`.

> **Context key differs by version** (relevant if a coprocessor reads claims): v2 uses `apollo::authentication::jwt_claims`; v1 used `apollo_authentication::JWT::claims`. See [divergence-map.md](../divergence-map.md).

## Response Caching (v2.6.0+)

> Response caching uses the `response_cache` top-level key (not `supergraph.cache`).
> `preview_entity_cache` is deprecated — use `response_cache` instead.
> See [response-caching.md](response-caching.md) for full setup, schema directives, invalidation, and observability.

```yaml
# Minimal response caching setup
response_cache:
  enabled: true
  subgraph:
    all:
      enabled: true
      ttl: 5m
      redis:
        urls: ["redis://localhost:6379"]
```

## Automatic Persisted Queries (APQ)

> **Performance only — not a security control.** APQ lets clients send the SHA-256 hash of an operation instead of the full string to save bandwidth. The router caches **any** operation it receives at runtime, so APQ does **not** restrict which operations can run. For an operation allowlist, use [Persisted Query Safelisting](#persisted-query-safelisting-pql) below — and note the two are mutually exclusive.

```yaml
apq:
  enabled: true
  router:
    cache:
      in_memory:
        limit: 512
      # Or Redis
      # redis:
      #   urls:
      #     - redis://localhost:6379
```

## Persisted Query Safelisting (PQL)

> **Security control, distinct from APQ.** Clients register trusted operations to a GraphOS-managed **Persisted Query List (PQL)** at build time (via `rover persisted-queries publish` in their CI/CD). The router fetches the PQL on startup and can **reject any operation not on the list**. Requires a router connected to GraphOS (`APOLLO_KEY` + `APOLLO_GRAPH_REF`), or `local_manifests` for offline licenses.
>
> **Config key:** GA `persisted_queries` since v1.32.0 (was `preview_persisted_queries` in v1.25.0–v1.32.0); GA in all v2.

Adopt incrementally — start in audit mode, then enforce once you confirm all clients are registered.

**Audit mode** (logs unregistered operations, rejects nothing):

```yaml
persisted_queries:
  enabled: true
  log_unknown: true
```

**Safelisting** (rejects unregistered operations; registered IDs *and* full strings both accepted):

```yaml
persisted_queries:
  enabled: true
  safelist:
    enabled: true
apq:
  enabled: false   # REQUIRED: APQ and safelisting are mutually exclusive
```

**Safelisting, IDs only** (also rejects freeform operation strings, even registered ones):

```yaml
persisted_queries:
  enabled: true
  safelist:
    enabled: true
    require_id: true
apq:
  enabled: false
```

**Offline / air-gapped** (use a local manifest instead of fetching from GraphOS Uplink):

```yaml
persisted_queries:
  enabled: true
  local_manifests:
    - ./persisted-query-manifest.json
  hot_reload: true   # optional: reload the manifest file on change (local_manifests only)
```

The key `experimental_local_manifests` is deprecated — use `local_manifests`.

You can opt individual requests out of enforcement from a Rhai script or coprocessor by setting the `apollo_persisted_queries::safelist::skip_enforcement` context key to `true`.

## Limits and Security

On Router v2.15.0+, all operation and network limits are nested under `limits.router`, and subgraph and connector response size limits are separate sections. Routers v2.0–v2.14 reject `limits.router`: put the same request fields directly under `limits` (for example `limits.max_depth`) and omit `limits.subgraph`/`limits.connector`. v2.15.0+ still loads the flat shape but logs an error asking you to upgrade the config, so `router config upgrade` it.

```yaml
limits:
  router:
    # Network limits
    http_max_request_bytes: 2000000      # 2MB (default)
    http1_max_request_headers: 100       # default
    http1_max_request_buf_size: 400KiB   # default
    http2_max_headers_list_bytes: 16KiB  # default

    # Parser limits
    parser_max_tokens: 15000             # default
    parser_max_recursion: 500            # default

    # Operation limits (require GraphOS license)
    max_depth: 50
    max_height: 200
    max_aliases: 30
    max_root_fields: 20

    # Available on all plans
    max_recursive_selections: 10000000   # default
    introspection_max_depth: true        # default; set false to disable

    # warn_only: true                    # log violations but don't reject

  # Subgraph response size limits
  subgraph:
    all:
      http_max_response_size: 10MiB
    subgraphs:
      products:
        http_max_response_size: 20MiB

  # Connector response size limits
  connector:
    all:
      http_max_response_size: 5MiB
    sources:
      products.rest:
        http_max_response_size: 10MiB
```

## Include Subgraph Errors

```yaml
# Control which subgraph errors are exposed to clients
include_subgraph_errors:
  all: true  # Include all subgraph errors (development)

  # Or selectively
  # all: false
  # subgraphs:
  #   products: true  # Only expose products errors
```

## Subscriptions

```yaml
subscription:
  enabled: true
  max_lifetime: null             # optional max subscription duration (e.g. 1h)
  deduplication:                 # v2.15.0+
    all:
      enabled: true              # default: true
      ignore_auth_context: false # set true to deduplicate across users (non-personalized data only)
      ignored_headers:
        - user-agent             # headers excluded from dedup comparison
    subgraphs:
      article:
        enabled: false           # disable dedup for specific subgraph
  mode:
    passthrough:
      all:
        path: /ws
        max_reconnect_attempts: 0  # set >0 to auto-reconnect on subgraph drop
        reconnect_delay: 1s        # delay between reconnect attempts
      subgraphs:
        products:
          max_reconnect_attempts: 5
          reconnect_delay: 2s

    # Or callback-based
    # callback:
    #   public_url: https://router.example.com/callback
```

Reconnection re-establishes the subgraph WebSocket connection without interrupting the client. Events emitted during the reconnect window are lost. Only applies to passthrough mode.

Subscription deduplication is enabled by default — identical subscriptions share a single subgraph WebSocket. Set `ignore_auth_context: true` only when subscription data is non-personalized (e.g., price feeds). When using JWT auth, decoded claims are part of the dedup key even if the `Authorization` header is not forwarded, so `ignore_auth_context: true` is what removes them. If you also forward `Authorization` to the subgraph, add `authorization` to `ignored_headers` too, or the raw token still separates subscriptions.

## Development vs Production

### Development Configuration

```yaml
# router.dev.yaml
supergraph:
  introspection: true

sandbox:
  enabled: true

include_subgraph_errors:
  all: true

telemetry:
  exporters:
    logging:
      stdout:
        enabled: true
        format: text
```

### Production Configuration

```yaml
# router.prod.yaml
supergraph:
  listen: 0.0.0.0:4000
  introspection: false

sandbox:
  enabled: false

homepage:
  enabled: false

health_check:
  enabled: true
  listen: 0.0.0.0:8088
  path: /health
  readiness:
    allowed: 100       # max load-shedding rejections per sampling interval
    interval:
      sampling: 5s     # readiness sampling interval
      unready: 10s     # how long to stay unready after threshold exceeded

include_subgraph_errors:
  all: false

# CORS — use v1 or v2 format as appropriate (see CORS section above)
cors:
  origins:
    - https://app.example.com

telemetry:
  exporters:
    tracing:
      otlp:
        enabled: true
        endpoint: http://collector:4317
```

For complete production templates with all features, see:
- [templates/v1/production.yaml](../templates/v1/production.yaml)
- [templates/v2/production.yaml](../templates/v2/production.yaml)

## Environment Variable Expansion

Use environment variables in configuration:

```yaml
supergraph:
  listen: ${env.ROUTER_LISTEN_ADDRESS:-127.0.0.1:4000}

override_subgraph_url:
  products: ${env.PRODUCTS_URL}

authentication:
  router:
    jwt:
      jwks:
        - url: ${env.JWKS_URL}
```

## Configuration Validation

Validate configuration without starting the Router:

```bash
router config validate router.yaml
```
