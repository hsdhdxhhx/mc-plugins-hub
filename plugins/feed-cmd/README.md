---
name: FeedCmd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/feed-cmd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/feed-cmd/FeedCmd-1.0.0.jar
summary: "Lightweight /feed command for Paper with configurable cooldowns, saturation control, and target player support."
---
FeedCmd is a lightweight Paper plugin that adds a cooldown-based `/feed` command to restore player hunger and saturation. It has zero external dependencies and supports feeding other players and reloading configuration in-game.

## Features
- Configurable cooldown in seconds with a bypass permission (`feedcmd.bypass`).
- Configurable target food level, saturation, and exhaustion reset.
- Optional target player support (`/feed <player>`) with `feedcmd.others`.
- MiniMessage formatting for all plugin messages.
- Live configuration reload via `/feed reload`.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/feed` | Restore your own hunger and saturation | Everyone (`feedcmd.use`) |
| `/feed <player>` | Restore another player's hunger and saturation | OP (`feedcmd.others`) |
| `/feed reload` | Reload `config.yml` from disk | OP (`feedcmd.reload`) |
| `feedcmd.use` | Allows using `/feed` for yourself | `true` |
| `feedcmd.others` | Allows using `/feed <player>` | `op` |
| `feedcmd.bypass` | Bypasses the `/feed` cooldown | `op` |
| `feedcmd.reload` | Allows running `/feed reload` | `op` |

## Default Configuration

```yaml
# FeedCmd configuration

# Cooldown in seconds between /feed uses (0 to disable).
cooldown-seconds: 60

# Food level to restore (0 to 20, where 20 is full hunger).
food-level: 20

# Saturation level to set (0.0 to 20.0; capped at food-level by Minecraft).
saturation: 20.0

# Whether to reset player exhaustion to 0.0 when fed.
reset-exhaustion: true

# Messages support MiniMessage formatting.
messages:
  fed-self: "<green>Your hunger and saturation have been restored.</green>"
  fed-other: "<green>Restored hunger and saturation for <white>{player}</white>.</green>"
  fed-by-other: "<green>Your hunger and saturation were restored by <white>{sender}</white>.</green>"
  cooldown: "<red>You must wait <white>{time}</white> before using /feed again.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-not-found: "<red>Player <white>{player}</white> is not online.</red>"
  player-only: "<red>Specify a player name when running this command from console.</red>"
  reloaded: "<green>FeedCmd configuration reloaded.</green>"
  usage: "<gray>Usage: /feed [player|reload]</gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
