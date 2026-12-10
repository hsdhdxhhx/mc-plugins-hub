---
name: ChestSign
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chest-sign/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chest-sign/ChestSign-1.0.0.jar
summary: Attach persistent floating TextDisplay labels to chests and trapped chests with automatic cleanup on break.
---
ChestSign attaches persistent floating `TextDisplay` labels to chests and trapped chests without requiring wall space for wooden signs. Labels are tagged with `PersistentDataContainer` data and are removed automatically when the chest is broken.

## Features

- Supports both standard chests and trapped chests.
- Set or clear MiniMessage-formatted floating labels with `/chestsign` (`/cs`).
- Apply renamed Name Tags by shift-right-clicking a chest.
- Automatically cleans up `TextDisplay` entities when chests are broken, burned, or exploded.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/chestsign set <text>` (`/cs set <text>`) | Set the floating label on the targeted chest | `chestsign.use` |
| `/chestsign clear` (`/cs clear`) | Remove the floating label from the targeted chest | `chestsign.use` |
| `/chestsign reload` (`/cs reload`) | Reload `config.yml` | `chestsign.reload` |
| `chestsign.use` | Set and clear chest labels via command or Name Tag | `true` |
| `chestsign.reload` | Reload plugin configuration | `op` |

## Default Configuration

```yaml
# ChestSign configuration

# Allow shift-right-clicking a chest with a renamed Name Tag to set its label.
allow-nametag-apply: true

# Consume one Name Tag when applying a label via shift-right-click.
consume-nametag: false

# Vertical offset above the chest block center for the floating TextDisplay.
label-y-offset: 1.25

# Display appearance settings
display:
  shadowed: true
  see-through: false
  background-alpha: 140
  view-range: 1.0

# Messages use MiniMessage formatting.
messages:
  prefix: "<dark_gray>[<gold>ChestSign</gold>]</dark_gray> "
  label-set: "<green>Chest label set to: <white><label></white></green>"
  label-cleared: "<yellow>Chest label cleared.</yellow>"
  no-label: "<gray>This chest does not have a label.</gray>"
  not-a-chest: "<red>Look at a chest or trapped chest within 5 blocks.</red>"
  empty-nametag: "<red>Rename the Name Tag in an anvil before applying it.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: <white>/chestsign <set <text>|clear|reload></white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
