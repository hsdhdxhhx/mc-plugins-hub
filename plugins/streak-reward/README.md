---
name: StreakReward
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/streak-reward/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/streak-reward/StreakReward-1.0.0.jar
summary: Lightweight consecutive daily login streak rewards plugin for Paper 26.x.
---
# StreakReward

StreakReward tracks consecutive daily player logins and grants configurable item, experience, and command rewards for maintaining a streak.

## Features

- Tracks current and best login streaks per player in local YAML storage
- Configurable claim cooldown, streak expiration window, and optional auto-claim on join
- Supports milestone and fallback daily reward tiers with items, XP, and console commands
- Admin commands to adjust player streaks and reload `config.yml`

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/streak` | View your current and best login streak | `streakreward.use` | `true` |
| `/streak claim` | Claim your daily streak reward | `streakreward.use` | `true` |
| `/streak set <player> <days>` | Set a player's current streak | `streakreward.admin` | `op` |
| `/streak reload` | Reload `config.yml` | `streakreward.admin` | `op` |

## Default Configuration

```yaml
# StreakReward configuration
streak:
  # Minimum hours between claims (default 20 hours to allow flexible daily logins)
  min-hours-between-claims: 20
  # Maximum hours before a streak resets (default 48 hours)
  reset-after-hours: 48
  # Automatically claim on join if eligible
  auto-claim-on-join: false
  # Loop back to day 1 after reaching the highest configured day
  loop-after-max: true

# Milestone and daily streak rewards keyed by streak day number
rewards:
  "1":
    xp: 15
    items:
      - "IRON_INGOT:3"
    commands: []
  "2":
    xp: 25
    items:
      - "GOLD_INGOT:3"
    commands: []
  "3":
    xp: 40
    items:
      - "EMERALD:2"
    commands: []
  "7":
    xp: 100
    items:
      - "DIAMOND:2"
      - "GOLDEN_APPLE:1"
    commands:
      - "say {player} reached a 7-day login streak."

messages:
  prefix: "<gray>[<gold>StreakReward</gold>]</gray> "
  claimed: "<green>Claimed day {streak} streak reward.</green>"
  already-claimed: "<yellow>You already claimed today. Next claim in {remaining}.</yellow>"
  streak-reset: "<red>Your previous login streak expired and was reset.</red>"
  status: "<aqua>Current streak: <white>{streak}</white> days | Best streak: <white>{best}</white> days.</aqua>"
  set-success: "<green>Set {player}'s streak to {streak} days.</green>"
  player-not-found: "<red>Player not found: {player}</red>"
  invalid-number: "<red>Please enter a valid non-negative integer.</red>"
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
