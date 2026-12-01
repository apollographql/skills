# Router Customization

Extend Apollo Router functionality with Rhai scripts or external coprocessors.

## Customization Options

| Option | Language | Use Case |
|--------|----------|----------|
| **Rhai Scripts** | Rhai (embedded) | Simple transformations, header manipulation |
| **Coprocessors** | Any (HTTP service) | Complex logic, external service calls |
| **Native Plugins** | Rust | Maximum performance, deep integration |

## Rhai Scripts

Rhai is an embedded scripting language for lightweight customizations that run inside the Router.

### Enable Rhai

```yaml
# router.yaml
rhai:
  scripts: ./rhai
  main: main.rhai
```

### Script Location

```
project/
├── router.yaml
└── rhai/
    ├── main.rhai        # Entry point
    └── helpers.rhai     # Optional modules
```

### Basic Script Structure

```rhai
// main.rhai

// Called for each incoming request
fn supergraph_service(service) {
    service.map_request(|request| {
        // Modify request
        print(`Received request: ${request.uri.path}`);
    });
}

// Called for each subgraph request
fn subgraph_service(service, subgraph) {
    service.map_request(|request| {
        // Add header for specific subgraph
        if subgraph == "products" {
            request.subgraph.headers["x-products-version"] = "v2";
        }
    });
}
```

### Common Rhai Patterns

**Add Request Headers:**
```rhai
fn supergraph_service(service) {
    service.map_request(|request| {
        request.headers["x-custom-header"] = "value";
    });
}
```

**Access JWT Claims:**
```rhai
fn supergraph_service(service) {
    service.map_request(|request| {
        let claims = request.context[Router.APOLLO_AUTHENTICATION_JWT_CLAIMS];
        if claims != () {
            request.headers["x-user-id"] = claims["sub"];
        }
    });
}
```

**Modify Response:**
```rhai
fn supergraph_service(service) {
    service.map_response(|response| {
        response.headers["x-served-by"] = "apollo-router";
    });
}
```

**Early Return (Reject Request):**
```rhai
fn supergraph_service(service) {
    service.map_request(|request| {
        if request.headers["x-api-key"] == () {
            throw #{
                status: 401,
                message: "API key required"
            };
        }
    });
}
```

### Rhai Error Sanitization (v2.19.0+)

In Router v2.19.0+, Rhai errors are sanitized before reaching clients. Previously the router included internal details like script callback names, line numbers, and position in client-facing error responses.

- When you `throw` a string, only the string you threw is returned — no `rhai execution error: 'Runtime error: ... (line N, position M)'` wrapper.
- When you `throw` only a status (e.g., `throw #{ status: 400 }`), the client sees the status code's reason phrase ("Bad Request") instead of the thrown object.
- Errors from Rhai engine functions (`env::get()`, `base64::decode()`, `json::decode()`) are no longer sent to clients. Clients see the status code reason phrase; full details go to router logs.

### Rhai Hooks

| Hook | Description |
|------|-------------|
| `router_service` | Earliest hook — raw HTTP request/response |
| `supergraph_service` | Entry point for all GraphQL requests |
| `execution_service` | After query planning |
| `subgraph_service` | Before each subgraph request |

Rhai has no connector hook — connector requests and responses cannot be customized with Rhai scripts. Use a coprocessor for connector-stage customization.

## Coprocessors

External HTTP services that process requests/responses at various stages.

### Enable Coprocessor

```yaml
# router.yaml
coprocessor:
  url: http://localhost:8080
  timeout: 2s
  router:
    request:
      headers: true
      body: true
    response:
      headers: true
      body: true
```

### Coprocessor Stages

Five stages are available: `router`, `supergraph`, `execution`, `subgraph`, and `connector`.

```yaml
coprocessor:
  url: http://localhost:8080
  
  # Router-level (full HTTP request)
  router:
    request:
      headers: true
      body: true
    response:
      headers: true
      body: false
  
  # Supergraph-level (parsed GraphQL operation)
  supergraph:
    request:
      headers: true
      body: true
      context: all    # "all" (v2 key names), "deprecated" (v1 key names), or selective list
    response:
      headers: true
      body: true
      context: all

  # Execution-level (after query planning)
  execution:
    request:
      headers: true
      body: true
      context: all
    response:
      headers: true
      body: true
      context: all

  # Subgraph-level (per subgraph call)
  subgraph:
    all:
      request:
        headers: true
        body: false
  
  # Connector-level (per connector HTTP call)
  connector:
    all:
      request:
        headers: true
        body: true
      response:
        headers: true
        body: true
```

### Per-Stage Coprocessor URLs

Override the global coprocessor URL for each stage:

```yaml
coprocessor:
  url: http://127.0.0.1:3000
  supergraph:
    request:
      url: "http://127.0.0.1:3001"  # stage-specific URL
      headers: true
      body: true
```

### Context Configuration

Control which context entries are sent to the coprocessor:

```yaml
coprocessor:
  url: http://127.0.0.1:3000
  supergraph:
    request:
      context: all                           # send all context with v2 key names
    response:
      context:
        selective:                           # send only specific keys
          - apollo::supergraph::operation_name
          - apollo::demand_control::actual_cost
  subgraph:
    all:
      request:
        context: deprecated                  # send all context with v1 key names (migration)
  connector:
    all:
      request:
        context: all
```

### Coprocessor Request Format

The Router sends POST requests with this structure:

```json
{
  "version": 1,
  "stage": "RouterRequest",
  "control": "continue",
  "id": "request-uuid",
  "headers": {
    "authorization": ["Bearer token"],
    "content-type": ["application/json"]
  },
  "body": "{\"query\": \"{ users { id } }\"}"
}
```

### Coprocessor Response Format

Return JSON to modify the request/response:

```json
{
  "version": 1,
  "stage": "RouterRequest",
  "control": "continue",
  "headers": {
    "x-user-id": ["123"]
  }
}
```

To reject a request:

```json
{
  "version": 1,
  "stage": "RouterRequest",
  "control": {
    "break": 403
  },
  "body": "{\"errors\": [{\"message\": \"Forbidden\"}]}"
}
```

### Example Coprocessor (Node.js)

```javascript
const express = require('express');
const app = express();
app.use(express.json());

app.post('/', (req, res) => {
  const { stage, headers, body } = req.body;
  
  // Authentication check
  if (stage === 'RouterRequest') {
    if (!headers.authorization) {
      return res.json({
        version: 1,
        stage,
        control: { break: 401 },
        body: JSON.stringify({
          errors: [{ message: 'Unauthorized' }]
        })
      });
    }
  }
  
  // Continue with optional modifications
  res.json({
    version: 1,
    stage,
    control: 'continue',
    headers: {
      'x-processed-by': ['coprocessor']
    }
  });
});

app.listen(8080);
```

## Choosing Between Rhai and Coprocessors

| Criteria | Rhai | Coprocessor |
|----------|------|-------------|
| Latency | ~1-5ms | ~10-50ms (network) |
| Language | Rhai only | Any language |
| Complexity | Simple logic | Complex business logic |
| External calls | Not supported | Supported |
| Deployment | Bundled with Router | Separate service |

### When to Use Rhai

- Header manipulation
- Simple request/response transformations
- Logging and debugging
- Context value extraction

### When to Use Coprocessors

- External API calls (validation, enrichment)
- Complex business logic
- Database lookups
- Integration with existing services
- Team uses a specific language

## Native Plugins (Advanced)

For maximum performance, build custom Router binaries with Rust plugins.

```bash
# Clone Router
git clone https://github.com/apollographql/router.git

# Create custom plugin in apollo-router/src/plugins/

# Build with custom plugins
cargo build --release
```

Native plugins require Rust knowledge and a custom build pipeline.

## Coprocessor Context Configuration

Control which context data is sent to your coprocessor:

```yaml
coprocessor:
  url: http://localhost:8080
  supergraph:
    request:
      context: all          # send all context with v2 key names
    response:
      context: all
  subgraph:
    all:
      request:
        context: deprecated  # send with v1 key names (migration)
  connector:
    all:
      request:
        context: all
```

Context options:
- `false` (default) — do not send context
- `all` — send all context with v2 key names (recommended)
- `deprecated` — send all context with v1 key names (for migration from v1)
- `selective` — send only listed keys (must use v2 key names)

```yaml
context:
  selective:
    - apollo::supergraph::operation_name
    - apollo::demand_control::actual_cost
```

> `context: true` from Router v1 is still accepted and is an alias for `context: deprecated`. Prefer `context: all` for new deployments.
