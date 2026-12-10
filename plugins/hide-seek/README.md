---
name: HideSeek
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/hide-seek/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/hide-seek/HideSeek-1.0.0.jar
summary: "Lightweight Hide and Seek minigame with seeker blind countdown, hider stealth, and endgame glowing pings."
---
# HideSeek

Lightweight Hide and Seek minigame plugin for Paper 26.x with role assignment, seeker blind countdown, hider invisibility, and endgame glowing pings.

## Features

- Automatic Seeker and Hider role assignment based on configurable ratio
- Blind and frozen hide phase countdown for Seekers while Hiders take cover
- Optional invisibility for Hiders and speed boost for Seekers
- Periodic glowing pings on remaining Hiders during the final seconds
- Instant hit-to-tag elimination with spectator mode and timer-based win detection

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/hideseek join` | Join the Hide and Seek match | `hideseek.use` | `true` |
| `/hideseek leave` | Leave the current match | `hideseek.use` | `true` |
| `/hideseek start` | Force start the match | `hideseek.admin` | `op` |
| `/hideseek stop` | Stop the active match | `hideseek.admin` | `op` |
| `/hideseek setlobby` | Set the lobby spawn location | `hideseek.admin` | `op` |
| `/hideseek setarena` | Set the arena spawn location | `hideseek.admin` | `op` |
| `/hideseek reload` | Reload `config.yml` | `hideseek.admin` | `op` |

## Default Configuration

```yaml
min-players: 2
max-players: 16
lobby-countdown-seconds: 15
hide-phase-seconds: 30
seek-phase-seconds: 180
seeker-ratio: 0.25
hider-invisibility: true
endgame-glow-seconds: 30
glow-ping-interval-seconds: 10
glow-ping-duration-ticks: 40
seeker-speed-amplifier: 0
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development with Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
