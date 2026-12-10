---
name: SpleefLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/spleef-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/spleef-lite/SpleefLite-1.0.0.jar
summary: "Lightweight Spleef minigame plugin with instant snow breaking, snowball hits, fall elimination, and auto floor reset."
---
SpleefLite is a lightweight, zero-dependency Spleef minigame plugin for Paper 26.x servers. Players break snow blocks with shovels or thrown snowballs to drop opponents below the arena floor.

## Features

- Configurable arena floor bounds, arena spawn, and lobby spawn via in-game commands
- Instant snow-block breaking with shovels and snowball projectile hits during active matches
- Automatic fall-threshold elimination and last-player-standing win detection
- Automatic arena floor restoration and player inventory/gamemode restoration after each match
- Full tab completion and per-command permissions

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/spleef join` | Join the Spleef queue | `spleeflite.play` |
| `/spleef leave` | Leave the current match or queue | `spleeflite.play` |
| `/spleef start` | Force-start the match | `spleeflite.admin` |
| `/spleef stop` | Stop the active match and reset the floor | `spleeflite.admin` |
| `/spleef setspawn [arena\|lobby]` | Set the arena or lobby spawn at your location | `spleeflite.admin` |
| `/spleef setfloor [pos1\|pos2\|<radius>]` | Set floor corners or generate a square floor | `spleeflite.admin` |
| `/spleef reload` | Reload `config.yml` | `spleeflite.admin` |

## Default Configuration

```yaml
min-players: 2
countdown-seconds: 10
floor-material: SNOW_BLOCK
shovel-material: DIAMOND_SHOVEL
give-snowballs-on-break: true
snowball-chance: 0.5
fall-y-offset: 6.0
fall-y-override: null
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development with Bitcoin:

`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
