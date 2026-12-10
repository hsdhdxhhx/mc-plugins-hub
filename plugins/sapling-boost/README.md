---
name: SaplingBoost
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sapling-boost/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sapling-boost/SaplingBoost-1.0.0.jar
summary: Automatically replant dropped saplings on valid soil with optional growth acceleration.
---
# SaplingBoost

SaplingBoost automatically plants dropped saplings onto valid soil after a short delay and optionally accelerates their growth. Supports all vanilla tree types using Paper block tags.

## Features
- Automatically replants dropped saplings on dirt, moss, or farmland after a configurable delay.
- Uses `Tag.SAPLINGS` and `Tag.DIRT` for full compatibility with 26.x wood variants including pale oak.
- Optional configurable bone-meal growth boost for planted saplings.
- Lightweight scheduled checks with no persistent storage overhead.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/saplingboost reload` | Reload `config.yml` | `saplingboost.admin` | `op` |
| — | Trigger growth boost on placed saplings | `saplingboost.use` | `true` |

## Configuration
```yaml
# SaplingBoost configuration
plant-delay-ticks: 60
growth-boost-enabled: true
growth-boost-chance: 0.35
extra-bonemeal-ticks: 40

messages:
  reloaded: "<green>SaplingBoost configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
