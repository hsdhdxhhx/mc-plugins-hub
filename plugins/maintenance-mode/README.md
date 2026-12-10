---
name: MaintenanceMode
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/maintenance-mode/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/maintenance-mode/MaintenanceMode-1.0.0.jar
summary: "Lightweight Paper plugin for toggling maintenance mode with custom MOTD, kick messages, and whitelist management."
---
MaintenanceMode is a lightweight, zero-dependency Paper plugin for toggling server maintenance mode. It blocks non-whitelisted players, customizes the server list MOTD and version status, and manages a persistent whitelist by UUID or player name.

## Features

- Toggle maintenance mode on or off with optional automatic kicking of non-whitelisted online players.
- Block non-whitelisted players at login with a customizable MiniMessage kick message.
- Override server list MOTD, version status text, and player count visibility while maintenance mode is active.
- Manage a persistent whitelist supporting both player names and UUIDs, with automatic UUID resolution on login.
- Full command tab completion and live configuration reloading.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/maintenance on` | Enable maintenance mode and optionally kick non-whitelisted players | `maintenancemode.admin` |
| `/maintenance off` | Disable maintenance mode | `maintenancemode.admin` |
| `/maintenance status` | Show current maintenance state and whitelist count | `maintenancemode.admin` |
| `/maintenance add <player\|uuid>` | Add a player name or UUID to the whitelist | `maintenancemode.admin` |
| `/maintenance remove <player\|uuid>` | Remove a player name or UUID from the whitelist | `maintenancemode.admin` |
| `/maintenance list` | List all whitelisted entries | `maintenancemode.admin` |
| `/maintenance reload` | Reload `config.yml` and `whitelist.yml` | `maintenancemode.admin` |

Alias: `/maint`

## Permissions

| Permission | Description | Default |
| --- | --- | --- |
| `maintenancemode.admin` | Access to `/maintenance` and all subcommands | `op` |
| `maintenancemode.bypass` | Bypass maintenance mode restrictions on login and enable | `op` |

## Default Configuration

```yaml
# MaintenanceMode Configuration

# Whether maintenance mode is currently active.
enabled: false

# Kick online players who do not have bypass permission or whitelist access when enabling maintenance mode.
kick-online-on-enable: true

# Allow server operators (OP) to bypass maintenance mode automatically.
allow-op-bypass: true

# Kick message shown to non-whitelisted players (MiniMessage format).
kick-message: "<red>Server Maintenance</red>\n<gray>The server is currently undergoing maintenance. Please check back later.</gray>"

# Server list ping customization while maintenance mode is active.
motd:
  enabled: true
  line1: "<red><bold>Maintenance Mode</bold></red> <dark_gray>|</dark_gray> <gray>Server Offline</gray>"
  line2: "<gray>Scheduled maintenance in progress. Please try again later.</gray>"

server-list:
  # Replace the version/player count display with custom status text.
  custom-version-enabled: true
  version-text: "Maintenance"
  hide-players: true

# Plugin messages (MiniMessage format).
messages:
  prefix: "<dark_gray>[<gold>Maintenance</gold>]</dark_gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<gray>Usage: <white>/maintenance <on|off|status|add|remove|list|reload></white></gray>"
  enabled: "<green>Maintenance mode enabled.</green> <gray>Kicked <white><count></white> non-whitelisted online player(s).</gray>"
  disabled: "<yellow>Maintenance mode disabled.</yellow>"
  already-enabled: "<gray>Maintenance mode is already enabled.</gray>"
  already-disabled: "<gray>Maintenance mode is already disabled.</gray>"
  status-on: "<gray>Maintenance mode is currently <green>ENABLED</green> (<white><count></white> whitelisted).</gray>"
  status-off: "<gray>Maintenance mode is currently <red>DISABLED</red> (<white><count></white> whitelisted).</gray>"
  whitelist-usage: "<gray>Usage: <white>/maintenance <add|remove> <player|uuid></white></gray>"
  whitelist-added: "<green>Added <white><target></white> to the maintenance whitelist.</green>"
  whitelist-already: "<gray><white><target></white> is already on the maintenance whitelist.</gray>"
  whitelist-removed: "<yellow>Removed <white><target></white> from the maintenance whitelist.</yellow>"
  whitelist-not-found: "<red><white><target></white> was not found on the maintenance whitelist.</red>"
  whitelist-list-header: "<gray>Maintenance Whitelist (<white><count></white>):</gray>"
  whitelist-list-entry: "<dark_gray>- <white><entry></white></dark_gray>"
  whitelist-list-empty: "<gray>The maintenance whitelist is empty.</gray>"
  reloaded: "<green>MaintenanceMode configuration and whitelist reloaded.</green>"
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
