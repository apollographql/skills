# Plugin Uninstall

Remove installed plugins from this project, or globally.

## Basic Usage

```bash
# Remove every installed version of a plugin
rover plugin uninstall supergraph

# Remove a specific version
rover plugin uninstall router@=2.1.0

# Remove multiple plugins at once
rover plugin uninstall supergraph router

# Remove from the global install root
rover plugin uninstall supergraph --global

# Remove from a specific project manifest
rover plugin uninstall router --manifest-path .rover/rover.yaml
```

## Version Format

| Format | Meaning |
|--------|---------|
| `supergraph` | Remove every installed version of the plugin |
| `router@=2.1.0` | Remove only that exact version |
| `router@2` | Refused as ambiguous — use a bare name or an exact version |

Floating versions like `router@2` are refused before anything is removed, since they could match multiple installed copies.

## Scope

Inside a project (a `.rover/` directory found by searching up from the working directory), `rover plugin uninstall` removes from that project. Outside a project, it removes globally.

| Flag | Effect |
|------|--------|
| (none) | Remove from the project in scope, or globally if none |
| `--global` | Remove from the global install root |
| `--manifest-path <FILE>` | Remove from the named project |

`--global` and `--manifest-path` cannot be combined. The `APOLLO_ROVER_GLOBAL` environment variable has the same effect as `--global`.

The command never removes another level's copy. If a plugin is not installed at the target level but is installed elsewhere, the output says where:

```
`supergraph` isn't installed in this project. It resolves from the global install;
re-run with `--global` to remove it there.
```

## Declaration Cleanup

When no copy of a plugin is left at the target level, its entries are removed from both `rover.yaml` and `plugin-versions.lock`, keeping the rest of `rover.yaml` exactly as written.

When other copies remain but the locked version was removed, a warning notes that the next plugin-using command will download it again (or fail if downloads are disabled).

## Offline

`rover plugin uninstall` never contacts the plugin registry. It removes only from the local filesystem.
