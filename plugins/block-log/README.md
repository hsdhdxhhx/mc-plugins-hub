---
name: BlockLog
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/block-log/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/block-log/BlockLog-1.0.0.jar
summary: Minimalist block placement and break logger with in-game inspection and async binary storage.
---
# BlockLog

BlockLog is a lightweight block placement and break logger for Paper servers. It records recent block changes in memory and persists them asynchronously to a compact binary file with no external database dependencies.

## Features

- Records player block placements and breaks with material keys and timestamps
- Interactive `/blocklog inspect` mode to view block history by clicking any block
- Coordinate lookup via `/blocklog lookup <x> <y> <z>` with tab completion
- Bounded per-block ring buffer, configurable total block cap, and day-based retention pruning
- Asynchronous GZIP binary persistence (`logs.dat`) with no H2 or SQLite dependencies

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/blocklog inspect` (`/bl inspect`) | Toggle block inspection mode | `blocklog.inspect` | `op` |
| `/blocklog lookup <x> <y> <z>` | View logged history at coordinates in your current world | `blocklog.inspect` | `op` |
| `/blocklog reload` | Reload `config.yml` and storage limits | `blocklog.reload` | `op` |

## Configuration

```yaml
storage:
  file: "logs.dat"
  max-entries-per-block: 20
  max-total-blocks: 50000
  retention-days: 30
  save-interval-seconds: 60

logging:
  log-place: true
  log-break: true
  ignored-worlds: []

lookup:
  default-limit: 10

messages:
  prefix: "<gray>[<gold>BlockLog</gold>]</gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  players-only: "<red>This command can only be used by players.</red>"
  inspect-enabled: "<green>Inspect mode enabled.</green> <gray>Click any block to view its history.</gray>"
  inspect-disabled: "<yellow>Inspect mode disabled.</yellow>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: <white>/blocklog <inspect | lookup <x> <y> <z> | reload></white></gray>"
  invalid-coords: "<red>Invalid coordinates. Use integers: /blocklog lookup <x> <y> <z></red>"
  no-history: "<gray>No recorded history at <white><world> (<x>, <y>, <z>)</white>.</gray>"
  history-header: "<gold>History at <white><world> (<x>, <y>, <z>)</white>:</gold>"
  history-entry: "<gray>[<time>]</gray> <action_tag> <white><player></white> <gray>-</gray> <aqua><material></aqua>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
