---
name: ComposterFast
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/composter-fast/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/composter-fast/ComposterFast-1.0.0.jar
summary: Speed up composter filling with extra fill levels or instant completion.
---
# ComposterFast

ComposterFast accelerates composter filling by adding configurable extra levels per composted item or enabling instant completion. It also supports an optional chance for bonus bone meal on harvest.

## Features
- Adds configurable extra fill levels whenever a compostable item raises a composter's level.
- Optional instant-fill mode for one-click composter completion.
- Configurable chance to drop an extra bone meal when harvesting a full composter.
- Uses permission checks and standard Bukkit block data with no dependencies.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/composterfast reload` | Reload `config.yml` | `composterfast.admin` | `op` |
| — | Use accelerated composting | `composterfast.use` | `true` |

## Configuration
```yaml
# ComposterFast configuration
extra-levels: 2
instant-fill: false
extra-bonemeal-chance: 0.25

messages:
  reloaded: "<green>ComposterFast configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
