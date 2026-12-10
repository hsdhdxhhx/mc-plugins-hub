---
name: KillStreak
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/kill-streak/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/kill-streak/KillStreak-1.0.0.jar
summary: "Track consecutive player kills, broadcast streak milestones and shutdowns, and run console reward commands."
---
# KillStreak

KillStreak tracks consecutive player-versus-player kills and broadcasts configurable milestone and shutdown messages across the server. It supports optional console reward commands and per-event streak resets.

- Tracks consecutive player kills and persists active streaks across restarts when quit-reset is disabled
- Broadcasts configurable MiniMessage milestone announcements with optional console reward commands
- Announces streak shutdowns when a player ends an opponent's streak above a configurable threshold
- Provides `/killstreak` (`/ks`) subcommands with permission checks and tab completion

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/killstreak check [player]` | View your own or another player's current streak | `killstreak.check` | `true` |
| `/killstreak top` | List the highest active kill streaks | `killstreak.top` | `true` |
| `/killstreak reset <player>` | Reset a player's kill streak to zero | `killstreak.reset` | `op` |
| `/killstreak reload` | Reload `config.yml` from disk | `killstreak.reload` | `op` |

## Configuration

```yaml
# KillStreak configuration

# Reset a player's streak when they die
reset-on-death: true

# Reset a player's streak when they disconnect
reset-on-quit: false

# Minimum streak required on a victim to broadcast a shutdown message
shutdown-min-streak: 3

# Number of entries shown in /killstreak top
top-limit: 10

# Configurable milestone broadcasts and optional console reward commands
# Placeholders: {player}, {streak}
milestones:
  3:
    message: "<gold>{player}</gold> <gray>is on a</gray> <yellow>{streak}</yellow> <gray>kill streak.</gray>"
    commands: []
  5:
    message: "<gold>{player}</gold> <gray>is unstoppable with</gray> <yellow>{streak}</yellow> <gray>kills.</gray>"
    commands:
      - "give {player} golden_apple 1"
  10:
    message: "<red>{player}</red> <gray>is dominating with a</gray> <gold>{streak}</gold> <gray>kill streak.</gray>"
    commands:
      - "give {player} diamond 2"
  15:
    message: "<dark_red>{player}</dark_red> <gray>reached a</gray> <gold>{streak}</gold> <gray>kill streak.</gray>"
    commands:
      - "give {player} netherite_ingot 1"

# Messages (MiniMessage format)
messages:
  prefix: "<dark_gray>[<gold>KillStreak</gold>]</dark_gray> "
  shutdown: "<gold>{killer}</gold> <gray>ended</gray> <red>{victim}</red><gray>'s</gray> <yellow>{streak}</yellow> <gray>kill streak.</gray>"
  check-self: "<gray>Your current kill streak is</gray> <yellow>{streak}</yellow><gray>.</gray>"
  check-other: "<gold>{player}</gold><gray>'s current kill streak is</gray> <yellow>{streak}</yellow><gray>.</gray>"
  top-header: "<gold>Top Kill Streaks</gold>"
  top-entry: "<gray>{rank}.</gray> <white>{player}</white> <dark_gray>-</dark_gray> <yellow>{streak}</yellow>"
  top-empty: "<gray>No active kill streaks.</gray>"
  reset-success: "<gray>Reset kill streak for</gray> <gold>{player}</gold><gray>.</gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-not-found: "<red>Player not found or has no recorded streak.</red>"
  player-only: "<red>Specify a player name when running from console.</red>"
  usage: "<gray>Usage: /killstreak <check [player]|top|reset <player>|reload></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
