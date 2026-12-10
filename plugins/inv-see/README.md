---
name: InvSee
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/inv-see/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/inv-see/InvSee-1.0.0.jar
summary: "Inspect and edit online players' inventories and ender chests with permission-based read-only mode."
---
# InvSee

InvSee is a Paper plugin for inspecting and editing online players' inventories and ender chests. It supports permission-based read-only mode and exemption controls.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Features

- Inspect online players' inventories with `/invsee <player>`.
- Inspect online players' ender chests with `/invsee ender <player>`.
- Enforce read-only mode when the viewer lacks `invsee.edit` or the target has `invsee.exempt`.
- Reload `config.yml` at runtime with `/invsee reload`.
- Full tab completion for subcommands and online player names.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/invsee <player>` | Open a player's inventory | `invsee.use` | `op` |
| `/invsee ender <player>` | Open a player's ender chest | `invsee.ender` | `op` |
| `/invsee reload` | Reload `config.yml` | `invsee.reload` | `op` |
| - | Allow editing inspected inventories | `invsee.edit` | `op` |
| - | Prevent others from editing your inventory | `invsee.exempt` | `false` |

## Configuration

```yaml
# InvSee Configuration

# Allow inspecting your own inventory or ender chest
allow-self-inspect: true

# Messages support MiniMessage formatting (e.g. <green>, <red>, <gray>)
messages:
  prefix: "<dark_gray>[<gold>InvSee<dark_gray>] "
  no-permission: "<red>You do not have permission to do that."
  player-only: "<red>This command can only be used by players."
  player-not-found: "<red>Player <white><target></white> is not online."
  self-inspect-disabled: "<red>You cannot inspect your own inventory."
  usage: "<yellow>Usage: /invsee <player> | /invsee ender <player> | /invsee reload"
  opened-inventory: "<green>Opened <white><target></white>'s inventory <gray>(<mode>)."
  opened-ender: "<green>Opened <white><target></white>'s ender chest <gray>(<mode>)."
  mode-edit: "editable"
  mode-readonly: "read-only"
  read-only-blocked: "<red>This inventory is read-only."
  target-disconnected: "<yellow><target> disconnected; closed inspection view."
  reloaded: "<green>Configuration reloaded."
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
