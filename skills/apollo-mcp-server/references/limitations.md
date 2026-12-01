# Known Limitations

## Tool-Definition Integrity

For predefined operation tools, Apollo MCP Server stores the executable GraphQL document separately from model-facing metadata. Changing a tool description cannot add a new server-side code path. However, the server does not provide:

- Automatic scanning of tool names, descriptions, or input descriptions for hidden or model-directed instructions
- Comparison of the live `tools/list` response with an approved snapshot
- A semantic diff or approval step before applying a hot-reloaded operation or schema source update
- Independent enforcement of the generated JSON `inputSchema` for predefined operation arguments

The `execute` tool accepts a new GraphQL document with each call and is not bound to a previously reviewed document.

Treat operation, schema, manifest, collection, and configuration sources as trusted inputs. Hot-reloaded changes are applied when observed, and model-facing text can steer an agent even when the stored operation itself is unchanged. See [best practices](best-practices.md) for guidance on protecting tool definitions from poisoning.

## Intent-Flow Enforcement

Apollo MCP Server dispatches tool calls but does not compare a proposed call with the user's original goal. The server does not:

- Detect instructions embedded in retrieved context
- Label tool results as untrusted for the model
- Detect intent drift
- Require human confirmation before each call

For predefined operations, the requested tool name must match an entry in the current operation catalog, and execution uses the stored document. This bounds calls to the live tool surface but does not establish that you reviewed every loaded operation or that a call was intended.

Adopting `execute` expands the surface to agent-supplied queries, and to mutations when `mutation_mode` is `all`. The upstream GraphQL API remains responsible for authorization and execution controls.

## Operation Validation and Execution

Apollo MCP Server parses predefined and ad-hoc GraphQL documents and enforces operation-type restrictions, but does not validate documents against the configured schema before exposing or forwarding them. An operation containing an unknown field can become a predefined tool or be sent through `execute`.

The upstream GraphQL endpoint validates documents when it receives them. The optional `validate` tool validates against the configured schema without executing, but clients are not required to call `validate` before `execute`.

The base request path sends GraphQL as a structured JSON HTTP request. It does not invoke an operating-system shell or child process from MCP tool input. Rhai scripts run before outgoing requests and can change the endpoint, headers, and make outbound HTTP requests. Treat the script directory as trusted code.

## OAuth Token Passthrough

> **Security: confused deputy risk.** Apollo MCP Server passes validated OAuth tokens to upstream GraphQL APIs by default. This can lead to audience confusion and confused deputy vulnerabilities.

Disable automatic passthrough when your GraphQL API does not need the caller's token:

```yaml
transport:
  type: streamable_http
  auth:
    disable_auth_token_passthrough: true
```

When disabled, the server still validates tokens for MCP client authentication but does not forward them downstream.

### Security Implications

- Upstream APIs might treat successful MCP-server validation as proof a token was issued for the upstream API
- Tokens intended for the MCP server audience might be used with different services
- Forwarded credentials might be captured when upstream logging records request headers
- If upstream APIs enforce proper audience (`aud` claim) validation, they reject tokens not intended for them

### Recommendations

- Disable automatic passthrough and remove `authorization` from `forward_headers` when your GraphQL API does not require the caller's token
- Verify that upstream APIs validate token audiences
- Redact authorization headers from logs and traces
- If `forward_headers` contains `authorization`, the server still copies the incoming header even when passthrough is disabled
- When passthrough is enabled, the validated token replaces a forwarded `authorization` header

## Ground Rules

- ALWAYS treat operation, schema, and configuration sources as trusted inputs with restricted write access
- ALWAYS enforce authorization and demand controls at the GraphQL API, not only at the MCP server
- ALWAYS review the live `tools/list` response after hot-reloaded changes
- NEVER assume the server validates intent alignment or scans tool metadata for hidden instructions
