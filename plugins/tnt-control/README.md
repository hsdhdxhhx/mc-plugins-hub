---
name: TntControl
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/tnt-control/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/tnt-control/TntControl-1.0.0.jar
summary: "Control TNT block destruction, entity damage, and fire ignition per world and Y-level."
---
# TntControl

Control TNT block destruction, entity damage, and fire ignition per world and Y-level.

## Features

- Disable TNT and TNT minecart block destruction while keeping explosion effects.
- Toggle fire ignition, player damage, and non-player entity damage independently.
- Restrict protection by world list and minimum Y-level threshold.
- Includes /tntcontrol status and /tntcontrol reload commands.

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/tntcontrol <status|reload>` | View current rules or reload config.yml | `tntcontrol.admin` |

## Configuration

```yaml
# TntControl configuration
enabled: true

# Worlds where TNT rules apply (empty list = all worlds)
worlds: []

# Prevent TNT and TNT minecart explosions from breaking blocks
block-block-damage: true

# Prevent TNT explosions from creating fire
block-fire: true

# Prevent TNT explosions from damaging players
block-player-damage: false

# Prevent TNT explosions from damaging non-player entities (such as item frames or armor stands)
block-entity-damage: true

# Only apply block-damage protection at or above this Y coordinate (set to -1000 to protect all heights)
min-protect-y: -1000

messages:
  no-permission: "You do not have permission to use this command."
  reloaded: "TntControl configuration reloaded."
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
