---
name: DoorKnock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/door-knock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/door-knock/DoorKnock-1.0.0.jar
summary: Play a configurable knocking sound when players click doors or trapdoors.
---
Play a configurable knocking sound when players click doors or trapdoors.

## Features
- Plays a configurable sound effect when players knock on doors (`Tag.DOORS`) and optionally trapdoors (`Tag.TRAPDOORS`).
- Supports `LEFT`, `RIGHT`, or `BOTH` click types and optional empty-hand requirement.
- Configurable sound key via `Registry.SOUNDS`, volume, pitch, and per-player cooldown.
- Permission-based access control and live configuration reload with `/doorknock reload`.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/doorknock reload` (`/dk reload`) | Reloads `config.yml` | `op` (`doorknock.admin`) |
| `doorknock.use` | Allows knocking on doors and trapdoors | `true` |
| `doorknock.admin` | Allows running `/doorknock reload` | `op` |

## Default Configuration

```yaml
# DoorKnock default configuration

# Block types that can be knocked on
doors: true
trapdoors: false

# Click type to trigger a knock: LEFT, RIGHT, or BOTH
click-type: LEFT

# Require an empty main hand to knock
require-empty-hand: false

# Sound key resolved from Registry.SOUNDS
sound: "minecraft:entity.zombie.attack_wooden_door"
volume: 0.7
pitch: 1.3

# Cooldown per player in milliseconds (0 to disable)
cooldown-ms: 500

# Require the doorknock.use permission node
require-permission: true
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
