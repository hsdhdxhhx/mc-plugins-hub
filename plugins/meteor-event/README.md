---
name: MeteorEvent
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/meteor-event/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/meteor-event/MeteorEvent-1.0.0.jar
summary: "Periodic falling meteors with particle trails, craters, ore clusters, and loot chests."
---
# MeteorEvent

A lightweight Paper plugin that spawns periodic falling meteors with particle trails, craters, ore clusters, and loot chests in configured worlds.

## Features

- Periodic meteor spawns at configurable intervals and distances around online players
- Animated falling trail with flame, smoke, lava particles, and sound effects
- Configurable impact crater, ore cluster generation, and randomized loot chest
- Coordinate broadcast on impact with customizable formatting
- Zero external dependencies

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/meteorevent` | Base command | `meteorevent.use` | `true` |
| `/meteorevent next` | Show time until the next meteor | `meteorevent.next` | `true` |
| `/meteorevent spawn` | Manually trigger a meteor event | `meteorevent.spawn` | `op` |
| `/meteorevent reload` | Reload `config.yml` | `meteorevent.admin` | `op` |

## Default Configuration

```yaml
enabled-worlds:
  - world

interval-seconds: 1800
min-players: 1

min-distance: 80
max-distance: 250
spawn-height: 90
fall-speed: 1.5

crater:
  enabled: true
  radius: 3

impact-mode: BOTH

ore-materials:
  - IRON_ORE
  - GOLD_ORE
  - DIAMOND_ORE
  - ANCIENT_DEBRIS

loot:
  - "IRON_INGOT:3:8:0.85"
  - "GOLD_INGOT:2:6:0.65"
  - "DIAMOND:1:3:0.35"
  - "EMERALD:1:4:0.40"
  - "GOLDEN_APPLE:1:2:0.25"
  - "OBSIDIAN:2:5:0.50"

broadcast:
  enabled: true
  message: "&6[MeteorEvent] &eA meteor impacted in &f{world} &eat &f{x}, {y}, {z}&e."
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
