---
name: FallDamageCap
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/fall-damage-cap/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/fall-damage-cap/FallDamageCap-1.0.0.jar
summary: Caps maximum fall damage for players and entities with per-world configuration on Paper 26.x.
---
# FallDamageCap

FallDamageCap limits incoming fall damage to a configurable maximum value per hit.

## Features
- Caps `FALL` damage at a configurable maximum (10.0 = 5 hearts by default).
- Supports restricting the cap to players only or applying it to all living entities.
- Includes per-world exclusions and a bypass permission node.
- Allows updating the cap in-game and reloading `config.yml`.

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/falldamagecap set <amount>` | Set maximum fall damage | `falldamagecap.admin` |
| `/falldamagecap reload` | Reload `config.yml` | `falldamagecap.admin` |
| — | Bypass the fall damage cap | `falldamagecap.bypass` |

## Default Configuration
```yaml
max-damage: 10.0
players-only: true
disabled-worlds:
  - example_disabled_world
messages:
  updated: "&aFall damage cap set to &f{amount}&a."
  reloaded: "&aFallDamageCap configuration reloaded."
  invalid-number: "&cPlease enter a valid non-negative number."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /falldamagecap <set <amount>|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
