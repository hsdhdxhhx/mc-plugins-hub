---
name: VanishLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/vanish-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/vanish-lite/VanishLite-1.0.0.jar
summary: "Lightweight staff vanish plugin for Paper with join/quit suppression, pickup/mob protection, and action bar indicator."
---
# VanishLite

VanishLite is a lightweight staff vanish plugin for Paper servers. It hides vanished staff members from regular players while suppressing join/quit messages and preventing world interactions like item pickups and mob targeting.

## Features

- Hides vanished players from any online player without the `vanishlite.see` permission.
- Suppresses join and quit messages for vanished players and optionally preserves vanish state across relogs.
- Prevents item pickups and mob targeting while vanished.
- Displays a configurable periodic action bar indicator to vanished players.
- Supports MiniMessage formatting and live configuration reloading.

## Commands and Permissions

| Command | Alias | Description | Permission | Default |
| --- | --- | --- | --- | --- |
| `/vanish` | `/v` | Toggle vanish for yourself | `vanishlite.use` | `op` |
| `/vanish <player>` | `/v <player>` | Toggle vanish for another player | `vanishlite.others` | `op` |
| `/vanish list` | `/v list` | List currently vanished players | `vanishlite.use` or `vanishlite.see` | `op` |
| `/vanish reload` | `/v reload` | Reload plugin configuration | `vanishlite.reload` | `op` |
| - | - | See vanished players | `vanishlite.see` | `op` |

## Configuration

```yaml
# VanishLite Configuration

# Suppress join and quit messages for vanished players
suppress-join-message: true
suppress-quit-message: true

# Keep vanish state if a vanished player disconnects and reconnects
persist-on-relog: true

# Prevent vanished players from picking up items or being targeted by mobs
prevent-item-pickup: true
prevent-mob-target: true

# Periodic action bar indicator shown to vanished players
action-bar:
  enabled: true
  interval-ticks: 20
  message: "<gray>You are currently <aqua>vanished</aqua>.</gray>"

# Plugin messages (MiniMessage format)
messages:
  prefix: "<dark_gray>[<aqua>VanishLite</aqua>]</dark_gray> "
  vanish-enabled: "<green>You are now vanished.</green>"
  vanish-disabled: "<red>You are no longer vanished.</red>"
  vanish-enabled-other: "<green>Vanished <white><player></white>.</green>"
  vanish-disabled-other: "<red>Unvanished <white><player></white>.</red>"
  vanish-list-empty: "<gray>No players are currently vanished.</gray>"
  vanish-list: "<gray>Vanished players (<white><count></white>): <white><players></white></gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  player-not-found: "<red>Player <white><player></white> is not online.</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
