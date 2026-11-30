# Rover LSP Command

Start a language server for schema editing tools. The LSP provides real-time composition diagnostics as you edit subgraph schemas.

## Basic Usage

```bash
# Start the language server (communicates over stdin/stdout)
rover lsp

# With a specific supergraph config
rover lsp --supergraph-config supergraph.yaml

# Custom polling interval for introspection-based subgraphs
rover lsp --supergraph-config supergraph.yaml --polling-interval 10
```

With `--supergraph-config`, the LSP reads that `supergraph.yaml` to discover subgraph schemas, watches for file changes, and reports composition diagnostics to the editor. Without it, the LSP starts with no composition, so it produces no composition diagnostics.

## Options

| Option | Description | Default |
|--------|-------------|---------|
| `--supergraph-config <PATH>` | Absolute path to the supergraph config file. Without it, no composition diagnostics are produced | None |
| `--polling-interval, -i <SECONDS>` | Interval for polling introspection-based subgraphs | 5 |
| `--skip-update` | Skip plugin auto-update checks | false |
| `--elv2-license <accept\|warn>` | Accept ELv2 license non-interactively | Prompt |

## Editor Integration

`rover lsp` is hidden from `rover --help` because editor extensions launch it for you. It communicates over stdin/stdout using the Language Server Protocol.

### VS Code

Install the Apollo GraphQL extension, then add a `rover` key to `apollo.config.json` (or `apollo.config.yaml`) at the project root. The extension then runs Rover for composition diagnostics:

```jsonc
{
  "rover": {
    // optional; defaults to supergraph.yaml in the folder of this config file
    "supergraphConfig": "./supergraph.yaml"
  }
}
```

`{ "rover": {} }` is enough when `rover` is on your `PATH` and `supergraph.yaml` sits beside the config file.

## What It Provides

- **Composition diagnostics** as you edit subgraph schemas
- **Real-time feedback** on schema changes that would break composition
- **File watching** for schema files referenced in `supergraph.yaml`

## Prerequisites

- Rover installed and on your `PATH`
- A `supergraph.yaml` file in your project
- ELv2 license acceptance (prompted on first use)
