---
name: PearlCooldown
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/pearl-cooldown/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/pearl-cooldown/PearlCooldown-1.0.0.jar
summary: "Configurable Ender Pearl cooldown with ActionBar or chat notifications, client visual cooldown sync, bypass permission, and world restrictions."
---
PearlCooldown replaces the vanilla Ender Pearl cooldown with a configurable duration and syncs the client visual cooldown overlay. It supports ActionBar or chat notifications, bypass permissions, and per-world restrictions.

## Features

- Configurable Ender Pearl cooldown duration in seconds (supports fractional seconds or `0` to disable)
- Client visual cooldown synchronization via `player.setCooldown`
- ActionBar, chat, or disabled cooldown notifications formatted with MiniMessage
- Bypass permission (`pearlcooldown.bypass`) and optional per-world enable/disable lists
- Runtime status inspection and configuration reload command with tab completion

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/pearlcooldown status` (`/pc status`) | Displays active cooldown duration, display mode, and world filters | `op` |
| `/pearlcooldown reload` (`/pc reload`) | Reloads `config.yml` settings | `op` |
| `pearlcooldown.command` | Base permission for `/pearlcooldown` | `op` |
| `pearlcooldown.status` | Allows running `/pearlcooldown status` | `op` |
| `pearlcooldown.reload` | Allows running `/pearlcooldown reload` | `op` |
| `pearlcooldown.bypass` | Bypasses the custom Ender Pearl cooldown | `op` |

## Default Configuration

```yaml
# PearlCooldown Configuration

# Cooldown duration in seconds after throwing an Ender Pearl.
# Set to 0 to remove the vanilla 1-second cooldown.
cooldown-seconds: 10.0

# Notification display mode when a player tries to throw a pearl on cooldown.
# Valid options: ACTION_BAR, CHAT, NONE
display-mode: ACTION_BAR

# Message shown when a player is on cooldown.
# Supports MiniMessage formatting and the {time} placeholder (remaining seconds).
cooldown-message: "<red>Ender Pearl on cooldown: <yellow>{time}s</yellow></red>"

# Optional world restrictions.
# If enabled-worlds is non-empty, the custom cooldown only applies in these worlds.
enabled-worlds: []

# Worlds where the custom cooldown is disabled (takes priority over enabled-worlds).
disabled-worlds: []

# Command messages (MiniMessage format).
messages:
  no-permission: "<red>You do not have permission to use this command.</red>"
  reloaded: "<green>PearlCooldown configuration reloaded.</green>"
  usage: "<gray>Usage: /pearlcooldown <status|reload></gray>"
  status-header: "<gold>PearlCooldown Status</gold>"
  status-cooldown: "<gray>Cooldown: <white>{seconds}s</white> (<white>{ticks} ticks</white>)</gray>"
  status-display: "<gray>Display Mode: <white>{mode}</white></gray>"
  status-worlds: "<gray>Enabled Worlds: <white>{enabled}</white> | Disabled Worlds: <white>{disabled}</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful on your server, you can support development with Bitcoin:

`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
