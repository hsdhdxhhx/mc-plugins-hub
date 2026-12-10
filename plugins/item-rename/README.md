---
name: ItemRename
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/item-rename/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/item-rename/ItemRename-1.0.0.jar
summary: Rename held items with color codes and configurable XP or item costs for Paper 26.x.
---
# ItemRename

ItemRename lets players rename their held item using MiniMessage or legacy color codes with configurable XP level or item costs.

## Features

- Supports both MiniMessage tags and `&` color formatting
- Configurable cost mode using experience levels, an inventory item, or free renaming
- Configurable maximum name length and blocked word list
- Permission-gated color formatting and cost bypass

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/rename <name>` | Rename the item in your main hand | `itemrename.use` | `true` |
| `/itemrename reload` | Reload `config.yml` | `itemrename.admin` | `op` |
| — | Allow color formatting in names | `itemrename.color` | `true` |
| — | Bypass rename cost | `itemrename.bypass` | `op` |

## Default Configuration

```yaml
# ItemRename configuration
# Cost mode: "xp" (experience levels), "item" (material in inventory), or "none"
cost:
  mode: "xp"
  amount: 3
  item: "EMERALD"

max-length: 48
allow-colors: true
blocked-words:
  - "admin"
  - "staff"

messages:
  prefix: "<gray>[<yellow>ItemRename</yellow>]</gray> "
  renamed: "<green>Renamed item to <reset>{name}</reset><green>.</green>"
  hold-item: "<red>Hold an item in your main hand.</red>"
  too-long: "<red>Name exceeds the maximum length of {max} characters.</red>"
  blocked-word: "<red>That name contains a blocked word.</red>"
  insufficient-xp: "<red>You need {amount} experience levels to rename this item.</red>"
  insufficient-item: "<red>You need {amount}x {item} to rename this item.</red>"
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
