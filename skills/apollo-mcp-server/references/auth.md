# Apollo MCP Server Authentication and Authorization

## Overview

Apollo MCP Server supports OAuth 2.1 authentication for `streamable_http` transport. Auth is configured under `transport.auth` (not at the top level). The `stdio` transport does not support authentication.

The server validates signed JWT bearer access tokens by default. Each JWT must contain a `kid` header, plus `exp` and `sub` claims. To accept opaque access tokens instead, configure [token introspection](#opaque-token-introspection).

## Configuration

```yaml
transport:
  type: streamable_http
  auth:
    servers:
      - https://auth.example.com
    audiences:
      - https://api.example.com
    issuers:
      - "https://auth.example.com"
    allow_any_audience: false
    resource: https://hosted.mcp.server/mcp
    resource_documentation: https://info.mcp.server
    scopes:
      - read
      - write
    scope_mode: require_all
    discovery_timeout: 5s
    discovery_headers:
      User-Agent: apollo-mcp-server
    disable_auth_token_passthrough: false
    tls:
      ca_cert: /path/to/ca-certificate.pem
      danger_accept_invalid_certs: false
```

## Auth Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `servers` | `List<URL>` | | Issuer URLs of upstream OAuth servers, not discovery-document URLs (must support RFC 8414 or OIDC discovery) |
| `audiences` | `List<string>` | `[]` | Accepted JWT audience values |
| `issuers` | `List<string>` | `[]` | Allowlist for token issuers. When set, `iss` must match this list and discovery metadata |
| `allow_any_audience` | `bool` | `false` | Skip audience validation entirely |
| `resource` | `string` | | Externally available URL of this MCP server |
| `resource_documentation` | `string` | | Link to documentation for this MCP server |
| `scopes` | `List<string>` | `[]` | Global OAuth scopes. Advertised and enforced per `scope_mode`. Omitting defaults to an empty list (no global scope requirement) |
| `scope_mode` | `string` | `require_all` | `require_all`, `require_any`, or `disabled` |
| `disable_auth_token_passthrough` | `bool` | `false` | Disable automatic propagation of validated token to downstream API |
| `discovery_timeout` | `Duration` | `5s` | Timeout for metadata discovery requests |
| `discovery_headers` | `Map<string, string>` | `{}` | Custom headers for OIDC discovery and JWKS requests |
| `tls.ca_cert` | `string` | | Path to CA certificate (PEM) for private CA or self-signed certs |
| `tls.danger_accept_invalid_certs` | `bool` | `false` | Accept invalid TLS certificates (development only) |

## Scope Enforcement

| Mode | Behavior |
|------|----------|
| `require_all` | Token must have all configured scopes (default) |
| `require_any` | Token must have at least one scope |
| `disabled` | Skip global scope check; per-operation requirements still apply |

## Per-Operation Scope Requirements

Declare additional scopes per tool using `overrides.required_scopes`:

```yaml
overrides:
  required_scopes:
    GetUser:
      - user:read
    DeleteUser:
      - user:write
      - admin
```

A flat list requires all scopes. Nested lists express alternatives (inner = AND, outer = OR):

```yaml
overrides:
  required_scopes:
    UpdateUser:
      - [user:write, tenant:admin]
      - [admin]
```

When a token lacks required scopes, the server returns `403 Forbidden` with a `WWW-Authenticate` header. Per-operation requirements add to (not replace) the global requirement.

## Skipping Token Validation

Allow specific requests to bypass token validation when no `Authorization` header is present:

```yaml
transport:
  type: streamable_http
  auth:
    servers:
      - https://auth.example.com
    skip_token_validation:
      methods:
        - initialize
        - notifications/initialized
        - tools/list
      tools:
        - SearchDocs
      headers:
        - x-api-key
```

| List | Matches on | Notes |
|------|-----------|-------|
| `methods` | JSON-RPC method name | `tools/call` cannot be listed here (rejected at startup) |
| `tools` | Tool name in `tools/call` | Specific tools reachable without a token |
| `headers` | HTTP header name | Skips validation for any method when header is present |

> **Security:** A request with a listed header skips token validation for all methods and tools. Ensure something downstream validates the header value. Also list the header in `forward_headers` so it reaches your API.

A request that carries an `Authorization` header is always validated, even if it matches a skip rule. An expired token on a public tool returns `401`, while no token succeeds.

## Rate Limiting

Rate limiting protects against brute-force authentication attempts. Enabled by default.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `rate_limit.enabled` | `bool` | `true` | Rate limit bearer credentials that fail authentication |
| `rate_limit.requests_per_second` | `number` | `10` | Sustained requests per second for each failing credential |
| `rate_limit.burst` | `number` | `50` | Burst requests before sustained rate applies |
| `rate_limit.per_client` | `bool` | `false` | Also rate limit each client address that fails authentication at the same rate and burst. Behind a reverse proxy, add the proxy's IP or CIDR to `transport.trusted_proxies` |

```yaml
transport:
  type: streamable_http
  auth:
    servers:
      - https://auth.example.com
    rate_limit:
      enabled: true
      requests_per_second: 10
      burst: 50
      per_client: false
```

Set `enabled: false` when requests are already rate limited before reaching the server.

## HTTP Error Responses

| Status | When |
|--------|------|
| `401 Unauthorized` | Token missing, malformed, expired, bad signature, or fails audience/issuer check |
| `403 Forbidden` | Token valid but lacks required scopes |

Both responses include a `WWW-Authenticate` header with `resource_metadata` URL and `scope` parameters.

## Discovery Compatibility

The server tries discovery URLs in order:

1. RFC 8414 path-insertion (`/.well-known/oauth-authorization-server/<path>`)
2. OIDC Discovery path-insertion (`/.well-known/openid-configuration/<path>`)
3. OIDC Discovery path-appending (`/<path>/.well-known/openid-configuration`)

The first parseable metadata document is used.

## Opaque Token Introspection

Some authorization servers issue opaque access tokens instead of JWTs (e.g., Okta's org authorization server). Configure `transport.auth.introspection` to validate these with OAuth 2.0 Token Introspection (RFC 7662):

```yaml
transport:
  type: streamable_http
  auth:
    servers:
      - https://idp.example.com/oauth2
    audiences:
      - mcp-server
    resource: https://mcp.example.com/mcp
    introspection:
      client_id: ${env.INTROSPECTION_CLIENT_ID}
      client_secret: ${env.INTROSPECTION_CLIENT_SECRET}
      auth_method: client_secret_basic # or client_secret_post
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `introspection.client_id` | `string` | | Client ID for the introspection endpoint |
| `introspection.client_secret` | `string` | | Client secret for the introspection endpoint |
| `introspection.auth_method` | `string` | `client_secret_basic` | How credentials are sent: `client_secret_basic` or `client_secret_post` |

With `introspection` set, every token is introspected and JWTs are not validated locally.

**Requirements:**

- `servers` must list exactly one authorization server (an opaque token doesn't identify its issuer)
- The server's discovery metadata must contain `issuer` and `introspection_endpoint`
- When the server URL uses `https`, the `introspection_endpoint` must too (the server won't send credentials over plain HTTP)
- The server must answer discovery and introspection requests without redirecting

**Validation:** The token is rejected unless the response has `active: true` and a `sub`. The response also passes the same audience, issuer, and scope checks as a JWT.

**Caching:** Active results are cached for 60 seconds, or until `exp` if that comes sooner. Concurrent requests for the same token share one introspection call. The server runs at most 100 concurrent introspection calls; requests exceeding this limit receive `503 Service Unavailable` with `Retry-After: 1`.

> **Security:** Set `rate_limit.per_client: true` when using `introspection`. Without it, a client sending a different fabricated token on each request is not rate limited and can exhaust the 100-call concurrency limit.

## JWKS Caching

- Cached per issuer, entries stay fresh for 10 minutes
- Known `kid` values served from stale cache during outages
- Per-issuer rate limiting prevents fabricated `kid` attacks
