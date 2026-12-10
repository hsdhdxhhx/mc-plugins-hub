---
name: EggCollector
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/egg-collector/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/egg-collector/EggCollector-1.0.0.jar
summary: "Automatically collect chicken-laid eggs into nearby chests, barrels, or hoppers."
---
# EggCollector

EggCollector intercepts eggs laid by chickens and places them directly into nearby chests, barrels, or hoppers. This reduces dropped item entities around chicken farms without extra redstone.

## Features
- Collects standard and variant eggs dropped by chickens into nearby containers.
- Configurable search radius (up to 16 blocks) and allowed container types.
- Handles full containers cleanly by leaving overflow eggs on the ground.
- Zero external dependencies or background polling tasks.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/eggcollector reload` | Reload `config.yml` | `eggcollector.admin` | `op` |

## Configuration
```yaml
# EggCollector configuration
radius: 5
play-sound: true
target-containers:
  - chest
  - trapped_chest
  - barrel
  - hopper

messages:
  reloaded: "<green>EggCollector configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
