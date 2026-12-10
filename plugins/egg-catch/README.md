---
name: EggCatch
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/egg-catch/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/egg-catch/EggCatch-1.0.0.jar
summary: Catch mobs with thrown chicken eggs to obtain their spawn eggs.
---
# EggCatch

EggCatch lets players capture mobs by hitting them with thrown chicken eggs. Captured mobs drop their corresponding spawn egg based on configurable chances and mob filters.

## Features
- Configurable capture probability per thrown egg.
- Prevents hatched baby chickens when an egg captures a mob.
- Configurable blacklist for bosses and excluded entity types.
- Optional protection for tamed mobs owned by other players.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/eggcatch reload` | Reload `config.yml` | `eggcatch.admin` | `op` |
| — | Catch mobs with thrown eggs | `eggcatch.use` | `true` |

## Configuration
```yaml
# EggCatch configuration
catch-chance: 0.5
skip-tamed: true
disabled-mobs:
  - ender_dragon
  - wither
  - warden
  - elder_guardian

messages:
  caught: "<green>Caught <white>{mob}</white> into a spawn egg.</green>"
  reloaded: "<green>EggCatch configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
