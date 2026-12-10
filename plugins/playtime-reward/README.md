---
name: PlaytimeReward
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/playtime-reward/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/playtime-reward/PlaytimeReward-1.0.0.jar
summary: Lightweight playtime milestone and interval rewards plugin for Paper 26.x.
---
# PlaytimeReward

PlaytimeReward tracks online player time and automatically grants configurable one-time milestone and repeating interval rewards.

## Features

- Tracks active player playtime in local YAML storage
- Configurable one-time playtime milestones in minutes
- Optional repeating interval rewards for ongoing play
- Supports item rewards, experience points, and console commands

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/playtime` | View your tracked playtime | `playtimereward.use` | `true` |
| `/playtime reload` | Reload `config.yml` and restart timer | `playtimereward.admin` | `op` |

## Default Configuration

```yaml
# PlaytimeReward configuration
# Check interval in seconds for awarding playtime milestones
check-interval-seconds: 60

# Repeating reward given every N minutes online (set 0 to disable)
repeating:
  interval-minutes: 60
  xp: 20
  items:
    - "EMERALD:1"
  commands: []

# One-time milestone rewards keyed by total playtime in minutes
milestones:
  "30":
    xp: 30
    items:
      - "IRON_INGOT:5"
    commands: []
  "120":
    xp: 75
    items:
      - "GOLD_INGOT:5"
    commands: []
  "300":
    xp: 150
    items:
      - "DIAMOND:3"
    commands:
      - "say {player} reached 5 hours of playtime."

messages:
  prefix: "<gray>[<aqua>PlaytimeReward</aqua>]</gray> "
  playtime-info: "<aqua>Total playtime: <white>{time}</white>.</aqua>"
  milestone-claimed: "<green>Unlocked {minutes}-minute playtime milestone.</green>"
  repeating-claimed: "<green>Received {minutes}-minute playtime reward.</green>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
