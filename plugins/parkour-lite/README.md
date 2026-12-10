---
name: ParkourLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/parkour-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/parkour-lite/ParkourLite-1.0.0.jar
summary: "Lightweight parkour timer plugin with checkpoints, live action-bar timer, fall reset, and top times leaderboard."
---
ParkourLite is a lightweight, zero-dependency parkour timer and checkpoint plugin for Paper 26.x servers. Players race through configurable checkpoints with a live action-bar timer and personal best tracking.

## Features

- Configurable start, ordered checkpoints, and finish locations with automatic pressure plate support
- Live action-bar timer showing elapsed time and checkpoint progress
- Automatic fall-reset back to the last reached checkpoint with fall-damage protection
- Persistent best-time leaderboard stored in `times.yml` and viewable with `/parkour top`
- Full tab completion and per-command permissions

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/parkour join` | Teleport to the parkour start and begin a run | `parkourlite.play` |
| `/parkour leave` | Exit the active parkour run | `parkourlite.play` |
| `/parkour reset` | Restart the timer and return to the start | `parkourlite.play` |
| `/parkour top` | Display the fastest recorded completion times | `parkourlite.play` |
| `/parkour setstart` | Set the parkour start location | `parkourlite.admin` |
| `/parkour setcp [index]` | Add or update a checkpoint at your location | `parkourlite.admin` |
| `/parkour setend` | Set the parkour finish location | `parkourlite.admin` |
| `/parkour reload` | Reload `config.yml` | `parkourlite.admin` |

## Default Configuration

```yaml
fall-reset-offset: 8.0
min-fall-y: -64.0
action-bar-interval-ticks: 2
top-limit: 10
auto-join-on-plate: true
place-pressure-plates: true
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development with Bitcoin:

`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
