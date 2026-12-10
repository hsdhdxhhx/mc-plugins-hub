---
name: TntRun
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/tnt-run/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/tnt-run/TntRun-1.0.0.jar
summary: Lightweight TNT Run minigame with multi-layer arena snapshot and automatic block restoration.
---
# TntRun

Lightweight TNT Run minigame plugin for Paper 26.x with multi-layer arena support and automatic block restoration.

## Features

- Configurable block decay delay for sand, red sand, gravel, or custom block materials
- Automatic removal of TNT blocks directly beneath triggered floor blocks
- Multi-layer arena snapshot and physics-free restoration after each match
- Y-level elimination threshold with spectator mode and winner detection
- Full player inventory, health, gamemode, and location save/restore

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/tntrun join` | Join the TNT Run match | `tntrun.use` | `true` |
| `/tntrun leave` | Leave the current match | `tntrun.use` | `true` |
| `/tntrun start` | Force start the match | `tntrun.admin` | `op` |
| `/tntrun stop` | Stop the active match and restore blocks | `tntrun.admin` | `op` |
| `/tntrun setspawn [arena\|lobby]` | Set arena or lobby spawn | `tntrun.admin` | `op` |
| `/tntrun setbounds <pos1\|pos2\|coords>` | Set arena bounding box for full restore | `tntrun.admin` | `op` |
| `/tntrun reload` | Reload `config.yml` | `tntrun.admin` | `op` |

## Default Configuration

```yaml
min-players: 2
max-players: 16
lobby-countdown-seconds: 15
block-decay-delay-ticks: 8
elimination-y: 60.0
trigger-materials:
  - SAND
  - RED_SAND
  - GRAVEL
remove-tnt-below: true
bounds:
  enabled: false
  world: world
  min-x: 0
  min-y: 60
  min-z: 0
  max-x: 0
  max-y: 80
  max-z: 0
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development with Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
