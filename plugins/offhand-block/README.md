---
name: OffhandBlock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/offhand-block/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/offhand-block/OffhandBlock-1.0.0.jar
summary: Blocks configurable items from being equipped in the offhand slot on Paper 26.x.
---
# OffhandBlock

OffhandBlock prevents players from placing configured materials into their offhand slot.

## Features
- Blocks offhand hand-swapping, direct slot clicks, hotbar key swaps, and inventory drags.
- Configured using standard Minecraft material keys such as `totem_of_undying` and `shield`.
- Supports a bypass permission node and optional player warning messages.
- Includes a list command and live config reload.

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/offhandblock list` | List blocked offhand materials | `offhandblock.admin` |
| `/offhandblock reload` | Reload `config.yml` | `offhandblock.admin` |
| — | Bypass offhand item restrictions | `offhandblock.bypass` |

## Default Configuration
```yaml
notify-player: true
blocked-materials:
  - totem_of_undying
  - shield
messages:
  blocked: "&cThis item cannot be placed in your offhand."
  list-format: "&eBlocked offhand items: &f{items}"
  list-empty: "&7No materials are currently blocked."
  reloaded: "&aOffhandBlock configuration reloaded."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /offhandblock <list|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
