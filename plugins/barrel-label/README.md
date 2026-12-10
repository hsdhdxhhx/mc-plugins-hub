---
name: BarrelLabel
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/barrel-label/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/barrel-label/BarrelLabel-1.0.0.jar
summary: Attach persistent floating TextDisplay labels to barrels across all facing directions with automatic cleanup on break.
---
BarrelLabel attaches persistent floating `TextDisplay` labels to barrels across all six facing directions. Labels are tagged with `PersistentDataContainer` data and are removed automatically when the barrel is broken.

## Features

- Supports all barrel orientations (`UP`, `DOWN`, `NORTH`, `SOUTH`, `EAST`, `WEST`).
- Set or clear MiniMessage-formatted floating labels with `/barrellabel` (`/bl`).
- Apply renamed Name Tags by shift-right-clicking a barrel.
- Automatically cleans up `TextDisplay` entities when barrels are broken, burned, or exploded.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/barrellabel set <text>` (`/bl set <text>`) | Set the floating label on the targeted barrel | `barrellabel.use` |
| `/barrellabel clear` (`/bl clear`) | Remove the floating label from the targeted barrel | `barrellabel.use` |
| `/barrellabel reload` (`/bl reload`) | Reload `config.yml` | `barrellabel.reload` |
| `barrellabel.use` | Set and clear barrel labels via command or Name Tag | `true` |
| `barrellabel.reload` | Reload plugin configuration | `op` |

## Default Configuration

```yaml
# BarrelLabel configuration

# Allow shift-right-clicking a barrel with a renamed Name Tag to set its label.
allow-nametag-apply: true

# Consume one Name Tag when applying a label via shift-right-click.
consume-nametag: false

# Offset distance in front of the barrel's facing side (supports UP, DOWN, NORTH, SOUTH, EAST, WEST).
facing-offset: 0.65

# Display appearance settings
display:
  shadowed: true
  see-through: false
  background-alpha: 140
  view-range: 1.0

# Messages use MiniMessage formatting.
messages:
  prefix: "<dark_gray>[<gold>BarrelLabel</gold>]</dark_gray> "
  label-set: "<green>Barrel label set to: <white><label></white></green>"
  label-cleared: "<yellow>Barrel label cleared.</yellow>"
  no-label: "<gray>This barrel does not have a label.</gray>"
  not-a-barrel: "<red>Look at a barrel within 5 blocks.</red>"
  empty-nametag: "<red>Rename the Name Tag in an anvil before applying it.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: <white>/barrellabel <set <text>|clear|reload></white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
