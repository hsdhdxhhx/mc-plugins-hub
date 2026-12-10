---
name: NbtClean
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/nbt-clean/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/nbt-clean/NbtClean-1.0.0.jar
summary: "Detects and strips or blocks items with oversized NBT, PDC, book data, nested containers, and modifiers on Paper 26.x."
---
NbtClean detects and strips or blocks items with oversized NBT and data components on Paper 26.x servers. It prevents chunk bans, packet overflow kicks, and inventory exploits caused by bloated item payloads.

## Features
- Inspects PersistentDataContainer key counts and serialized byte sizes.
- Enforces limits on written and writable book pages, page length, titles, and authors.
- Recursively checks shulker boxes, bundles, and container items up to a configurable nesting depth.
- Truncates or removes oversized display names, lore lines, raw component strings, enchantments, and attribute modifiers.
- Runs automatically on join, item pickup, inventory click, creative inventory, and item drop, with manual `/nbtclean` commands.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/nbtclean scan [player]` | Scan online players or a target player for oversized items | `op` (`nbtclean.admin`) |
| `/nbtclean clean [player]` | Clean or remove oversized items from online players or a target player | `op` (`nbtclean.admin`) |
| `/nbtclean reload` | Reload `config.yml` settings | `op` (`nbtclean.reload`) |
| `nbtclean.admin` | Access `/nbtclean` subcommands and receive staff alerts | `op` |
| `nbtclean.reload` | Reload the plugin configuration | `op` |
| `nbtclean.bypass` | Bypass automatic item checks on player events | `op` |

Command alias: `/nc`

## Default Configuration

```yaml
action: STRIP

events:
  on-join: true
  on-pickup: true
  on-inventory-click: true
  on-creative-inventory: true
  on-drop: true

logging:
  console: true
  notify-player: true
  notify-admins: true

pdc:
  enabled: true
  max-keys: 32
  max-bytes: 16384

book:
  enabled: true
  max-pages: 50
  max-page-length: 1024
  max-title-length: 64
  max-author-length: 32

container:
  enabled: true
  max-depth: 2
  max-items-per-container: 27

text:
  enabled: true
  max-display-name-length: 128
  max-lore-lines: 20
  max-lore-line-length: 256
  max-raw-component-length: 32768

modifiers:
  enabled: true
  max-enchantments: 12
  max-enchantment-level: 10
  max-attribute-modifiers: 12
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
