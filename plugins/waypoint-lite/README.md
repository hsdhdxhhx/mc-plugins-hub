---
name: WaypointLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/waypoint-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/waypoint-lite/WaypointLite-1.0.0.jar
summary: Personal custom waypoints with live Actionbar distance and direction tracking for Paper 26.x.
---
WaypointLite lets players save personal waypoints and track distance and direction to them on the Actionbar. All waypoint data is stored locally in YAML with zero external dependencies.

## Features

- Save, list, and remove named personal waypoints per player with configurable limits.
- Live Actionbar navigation showing distance, cardinal direction, relative facing indicator, and vertical offset.
- Cross-world awareness that displays target world and coordinates when in another dimension.
- Configurable MiniMessage formatting, update interval, and optional auto-untrack on arrival.
- Permission checks, tab completion, and live configuration reload via `/waypoint reload`.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/waypoint set <name>` | Save a waypoint at your current location | `waypointlite.use` | `true` |
| `/waypoint remove <name>` | Delete a saved waypoint | `waypointlite.use` | `true` |
| `/waypoint list` | List all saved waypoints | `waypointlite.use` | `true` |
| `/waypoint track <name>` | Track a waypoint on the Actionbar | `waypointlite.use` | `true` |
| `/waypoint untrack` | Stop tracking the active waypoint | `waypointlite.use` | `true` |
| `/waypoint reload` | Reload `config.yml` | `waypointlite.admin` | `op` |

Alias: `/wp`

## Default Configuration

```yaml
max-waypoints-per-player: 10
update-interval-ticks: 10
arrival-distance: 5.0
auto-untrack-on-arrival: false
actionbar-format: "<gold><name></gold> <gray>|</gray> <aqua><distance>m</aqua> <yellow><direction></yellow> <white>(<relative>)</white> <gray>Y:<dy></gray>"
actionbar-cross-world-format: "<gold><name></gold> <gray>|</gray> <red>World: <world></red> <gray>(<x>, <y>, <z>)</gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
