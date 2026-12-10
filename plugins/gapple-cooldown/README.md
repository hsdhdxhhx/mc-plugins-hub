---
name: GappleCooldown
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/gapple-cooldown/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/gapple-cooldown/GappleCooldown-1.0.0.jar
summary: Separate configurable cooldowns for Golden Apples and Enchanted Golden Apples with ActionBar or chat feedback and client cooldown sync.
---
GappleCooldown adds separate configurable cooldowns for Golden Apples and Enchanted Golden Apples with client visual cooldown synchronization. Players attempting to consume an apple while on cooldown receive a configurable ActionBar or chat message with the remaining time.

## Features

- Independent cooldown durations in seconds for `GOLDEN_APPLE` and `ENCHANTED_GOLDEN_APPLE`
- Client visual cooldown synchronization via `player.setCooldown` and internal timestamp tracking
- ActionBar, chat, or disabled cooldown notifications formatted with MiniMessage
- Bypass permission (`gapplecooldown.bypass`) for privileged players
- Runtime status inspection and configuration reload command with tab completion

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/gapplecooldown status` (`/gc status`) | Displays active Golden Apple and Enchanted Golden Apple cooldowns | `op` |
| `/gapplecooldown reload` (`/gc reload`) | Reloads `config.yml` settings | `op` |
| `gapplecooldown.command` | Base permission for `/gapplecooldown` | `op` |
| `gapplecooldown.status` | Allows running `/gapplecooldown status` | `op` |
| `gapplecooldown.reload` | Allows running `/gapplecooldown reload` | `op` |
| `gapplecooldown.bypass` | Bypasses Golden Apple and Enchanted Golden Apple cooldowns | `op` |

## Default Configuration

```yaml
# GappleCooldown Configuration

# Cooldown duration in seconds for regular Golden Apples (0 to disable).
golden-apple-cooldown-seconds: 15.0

# Cooldown duration in seconds for Enchanted Golden Apples (0 to disable).
enchanted-golden-apple-cooldown-seconds: 60.0

# Notification display mode when a player tries to consume an apple on cooldown.
# Valid options: ACTION_BAR, CHAT, NONE
display-mode: ACTION_BAR

# Message shown when a player is on cooldown.
# Supports MiniMessage formatting and {item}, {time} placeholders.
cooldown-message: "<red>{item} on cooldown: <yellow>{time}s</yellow></red>"

# Display names used for the {item} placeholder.
item-names:
  golden-apple: "Golden Apple"
  enchanted-golden-apple: "Enchanted Golden Apple"

# Command messages (MiniMessage format).
messages:
  no-permission: "<red>You do not have permission to use this command.</red>"
  reloaded: "<green>GappleCooldown configuration reloaded.</green>"
  usage: "<gray>Usage: /gapplecooldown <status|reload></gray>"
  status-header: "<gold>GappleCooldown Status</gold>"
  status-golden: "<gray>Golden Apple: <white>{seconds}s</white> (<white>{ticks} ticks</white>)</gray>"
  status-enchanted: "<gray>Enchanted Golden Apple: <white>{seconds}s</white> (<white>{ticks} ticks</white>)</gray>"
  status-display: "<gray>Display Mode: <white>{mode}</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful on your server, you can support development with Bitcoin:

`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
