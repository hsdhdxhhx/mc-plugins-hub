---
name: SnowballWar
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/snowball-war/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/snowball-war/SnowballWar-1.0.0.jar
summary: "Lightweight snowball PvP minigame with configurable damage, knockback, scoring, and BossBar timers."
---
# SnowballWar

A lightweight snowball PvP minigame plugin for Paper 26.x servers. Players throw snowballs with configurable damage, knockback, and scoring during timed matches or continuous play.

## Features
- Configurable snowball damage, knockback multiplier, and throw cooldown
- Optional automatic snowball refill for participants
- Timed matches with a live BossBar countdown and winner announcement
- Hit and elimination point tracking with top-5 leaderboard

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/snowballwar join` | Join the snowball match | `snowballwar.use` |
| `/snowballwar leave` | Leave the snowball match | `snowballwar.use` |
| `/snowballwar stats` | View the top 5 scores | `snowballwar.use` |
| `/snowballwar start [seconds]` | Start a timed match | `snowballwar.admin` |
| `/snowballwar stop` | Stop the active match | `snowballwar.admin` |
| `/snowballwar reload` | Reload `config.yml` | `snowballwar.admin` |

## Configuration

```yaml
match:
  always-active: false
  default-duration-seconds: 180
  give-snowballs-on-join: true

snowball:
  damage: 2.0
  knockback-multiplier: 1.2
  cooldown-ms: 250
  auto-refill: true

scoring:
  hit-points: 1
  kill-points: 5

messages:
  prefix: "&b[SnowballWar] &r"
  bossbar-title: "&bSnowballWar &7- &f%time%s"
  joined: "&aJoined the snowball match."
  already-joined: "&eYou are already in the snowball match."
  left: "&eLeft the snowball match."
  not-joined: "&cYou are not in the snowball match."
  match-started: "&aSnowballWar started for %time% seconds!"
  match-ended: "&aSnowballWar ended! Winner: &f%player% &7(%score% points)"
  match-ended-none: "&eSnowballWar ended with no scores."
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
