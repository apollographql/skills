# Plugin List

List the plugins installed in this project and globally.

## Basic Usage

```bash
# List all installed plugins (project and global)
rover plugin list

# List only global plugins
rover plugin list --global

# List plugins for a specific project manifest
rover plugin list --manifest-path .rover/rover.yaml
```

## Output

The listing shows every installed copy of every plugin, grouped by level (project first, then global), with version and install location:

```
Installed in this project (/work/app/.rover/bin):
* router v2.1.0

Installed globally (/home/me/.rover/bin):
* supergraph v2.9.3
  supergraph v2.9.2
```

The `*` marker indicates the copy Rover uses for each plugin, going by `rover.yaml` and `plugin-versions.lock`. A version flag, an environment variable, or `supergraph.yaml` can select another.

When no plugins are installed:

```
No plugins are installed in this project or globally.
```

## JSON Output

```bash
rover plugin list --format json
```

The `data` object contains:

- `levels`: each level with its `level` (`"project"` or `"global"`) and `bin_dir`
- `plugins`: every installed copy with `name`, `version`, `level`, `path`, and `selected` (boolean, the `*` marker)

## Options

| Option | Description |
|--------|-------------|
| `-g, --global` | List only the global install root |
| `-m, --manifest-path <FILE>` | List the project whose manifest this is |
| `--format <FORMAT>` | Output format (`plain` or `json`) |

`--global` and `--manifest-path` cannot be combined. The `APOLLO_ROVER_GLOBAL` environment variable has the same effect as `--global`.

## Offline

`rover plugin list` never contacts the plugin registry. It reads only from the local filesystem.
