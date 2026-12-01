# Rover Dev Command

Run a local supergraph for development with automatic schema composition and hot reloading.

## Basic Usage

```bash
# Start with supergraph config
rover dev --supergraph-config supergraph.yaml

# Start on specific port
rover dev --supergraph-config supergraph.yaml --supergraph-port 4000
```

**Default behavior:**
- Router listens on `127.0.0.1:4000` (`--supergraph-address` + `--supergraph-port` defaults)
- GraphQL endpoint: `http://localhost:4000`
- Health check: `http://localhost:4000/health`
- Loads a `.env` file from the working directory before reading environment variables (see [`.env` File Loading](#env-file-loading))

## Configuration File

Create `supergraph.yaml` for local development:

```yaml
federation_version: =2.9.0

subgraphs:
  products:
    routing_url: http://localhost:4001/graphql
    schema:
      file: ./products/schema.graphql

  reviews:
    routing_url: http://localhost:4002/graphql
    schema:
      subgraph_url: http://localhost:4002/graphql

  users:
    routing_url: http://localhost:4003/graphql
    schema:
      file: ./users/schema.graphql
```

## Hot Reloading

### File-based Schema

When using `schema.file`, Rover watches for file changes:

```yaml
subgraphs:
  products:
    schema:
      file: ./products/schema.graphql  # Watched for changes
```

Save the file and Rover automatically recomposes.

### Introspection-based Schema

When using `schema.subgraph_url`, Rover polls for changes:

```yaml
subgraphs:
  reviews:
    schema:
      subgraph_url: http://localhost:4002/graphql  # Polled for changes
```

## Using with GraphOS Variant

Start with a GraphOS variant as baseline and override locally:

```bash
rover dev --graph-ref my-graph@staging --supergraph-config local-overrides.yaml
```

**local-overrides.yaml:**
```yaml
federation_version: =2.9.0

subgraphs:
  # Override products with local version
  products:
    routing_url: http://localhost:4001/graphql
    schema:
      file: ./products/schema.graphql
  # Other subgraphs come from GraphOS variant
```

## Router Configuration

### Custom Router Config

```bash
rover dev \
  --supergraph-config supergraph.yaml \
  --router-config router.yaml
```

**router.yaml:**
```yaml
supergraph:
  listen: 127.0.0.1:4000

headers:
  all:
    request:
      - propagate:
          matching: "^x-.*"

cors:
  origins:
    - http://localhost:3000
  allow_headers:
    - Content-Type
    - Authorization

telemetry:
  apollo:
    endpoint: https://usage.api.apollographql.com/api/ingress/traces
```

### Common Router Options

```yaml
# Sandbox enabled (default in dev)
sandbox:
  enabled: true

# Introspection enabled (default in dev)
introspection: true

# Query plans in response
include_subgraph_errors:
  all: true
```

## MCP Server Integration

Enable MCP server alongside Router:

```bash
# Enable with default config
rover dev --supergraph-config supergraph.yaml --mcp

# Enable with a custom MCP config file
rover dev --supergraph-config supergraph.yaml --mcp .apollo/mcp.local.yaml

# Override the MCP server version
rover dev --supergraph-config supergraph.yaml --mcp --mcp-version 0.3.0
```

**Use cases:**
- AI agent integration during development
- Testing MCP-based tools
- Local agentic workflow development

## Multiple Subgraph Development

### Single Machine Setup

```bash
# Terminal 1: Products subgraph
cd products && npm run dev  # Runs on 4001

# Terminal 2: Reviews subgraph
cd reviews && npm run dev   # Runs on 4002

# Terminal 3: Rover dev
rover dev --supergraph-config supergraph.yaml
```

### Adding a New Subgraph

1. Add to `supergraph.yaml`:
```yaml
subgraphs:
  # existing...

  new-service:
    routing_url: http://localhost:4004/graphql
    schema:
      file: ./new-service/schema.graphql
```

2. Rover automatically detects changes and recomposes.

## Options Reference

| Option | Description | Default |
|--------|-------------|---------|
| `--supergraph-config <PATH>` | Path to supergraph config. Can't be combined with `--url`, `--name`, or `--schema` | None |
| `--graph-ref <REF>` | GraphOS variant for baseline | None |
| `--supergraph-port, -p <PORT>` | Supergraph listen port | 4000 |
| `--supergraph-address <ADDRESS>` | Supergraph listen address | 127.0.0.1 |
| `--router-config <PATH>` | Custom Router config file (watched for changes) | None |
| `--router-version <VERSION>` | Override Router version (env: `APOLLO_ROVER_DEV_ROUTER_VERSION`) | Latest |
| `--composition-version <VERSION>` | Override composition version (env: `APOLLO_ROVER_DEV_COMPOSITION_VERSION`). Must be exact, e.g. `2.9.0` | Latest |
| `--federation-version <VERSION>` | Federation version for composition (takes precedence over `--composition-version`) | None |
| `--license <PATH>` | Path to offline enterprise license file | None |
| `--supergraph-output <PATH>` | Write composed supergraph SDL to this file on every successful composition | None |
| `--mcp` | Enable MCP server (optionally pass config path) | false |
| `--mcp-version <VERSION>` | Override MCP server version (env: `APOLLO_ROVER_DEV_MCP_VERSION`) | Latest |
| `--log <LEVEL>` | Log level | info |

## Troubleshooting

### Port Already in Use

```bash
# Check what's using port 4000
lsof -i :4000

# Use different port
rover dev --supergraph-config supergraph.yaml --supergraph-port 4001
```

### Subgraph Not Reachable

```
Error: Could not connect to subgraph "products" at http://localhost:4001/graphql
```

- Ensure subgraph server is running
- Check correct port in config
- Verify subgraph URL responds to introspection

### Composition Fails

```bash
# Check composition separately
rover supergraph compose --config supergraph.yaml

# Look for specific errors in output
```

### Schema Not Updating

For file-based schemas:
- Ensure file path is correct
- Check file permissions
- Try saving file again

For introspection:
- Ensure server has introspection enabled
- Check for authentication requirements

## `.env` File Loading

`rover dev` loads a `.env` file from the working directory before it reads any environment variable or CLI flag backed by an environment variable. This applies to variables such as `APOLLO_GRAPH_REF`, `APOLLO_KEY`, `APOLLO_ELV2_LICENSE`, `APOLLO_ROVER_DEV_ROUTER_VERSION`, and `APOLLO_LOG_LEVEL`.

A variable that is already set in the real environment takes precedence over the same variable in `.env`. Other Rover commands do not read `.env`.

Example `.env`:

```bash
APOLLO_GRAPH_REF=my-graph@staging
APOLLO_KEY=service:my-graph:secret
APOLLO_ROVER_DEV_ROUTER_VERSION=2.1.0
```

## Environment Variables

```bash
# Required for GraphOS features
export APOLLO_KEY=your-api-key
export APOLLO_GRAPH_REF=my-graph@staging

# Run with environment
APOLLO_KEY=$APOLLO_KEY rover dev \
  --graph-ref $APOLLO_GRAPH_REF \
  --supergraph-config local.yaml
```

## Development Workflow

### Typical Session

```bash
# 1. Start subgraph servers
npm run dev:subgraphs  # Custom script to start all

# 2. Start Rover dev
rover dev --supergraph-config supergraph.yaml

# 3. Open http://localhost:4000 for Sandbox
# 4. Make schema changes - auto-reloads
# 5. Ctrl+C to stop
```

### With Docker Compose

```yaml
# docker-compose.yaml
services:
  products:
    build: ./products
    ports:
      - "4001:4001"

  reviews:
    build: ./reviews
    ports:
      - "4002:4002"
```

```bash
# Start services
docker-compose up -d

# Start Rover dev
rover dev --supergraph-config supergraph.yaml
```
