---
name: OreRegen
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/ore-regen/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/ore-regen/OreRegen-1.0.0.jar
summary: Configurable ore regeneration zones that replace mined ores with placeholder blocks before restoring them.
---
# OreRegen

OreRegen creates configurable mining zones where broken ore blocks temporarily turn into placeholder blocks and regenerate after a set delay.

## Features

- Defines cuboid regeneration zones per world or applies regeneration across entire worlds.
- Replaces mined ores with configurable placeholder blocks such as cobblestone, cobbled deepslate, or netherrack.
- Supports per-ore regeneration delays and optional placeholder block protection with action bar countdowns.
- Restores all pending regenerating blocks immediately on server shutdown or plugin disable.
- Includes in-game zone creation, removal, listing, toggling, and config reload commands.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/oreregen reload` | Reload `config.yml` settings | `oreregen.reload` | `op` |
| `/oreregen addzone <name> <x1> <y1> <z1> <x2> <y2> <z2> [world]` | Create or update a cuboid zone | `oreregen.manage` | `op` |
| `/oreregen removezone <name>` | Remove a configured zone | `oreregen.manage` | `op` |
| `/oreregen list` | List active zones and status | `oreregen.list` | `op` |
| `/oreregen toggle` | Enable or disable ore regeneration | `oreregen.toggle` | `op` |

`oreregen.admin` grants all management permissions and defaults to `op`. `oreregen.bypass` allows breaking placeholder blocks during regeneration and defaults to `op`.

## Configuration

```yaml
enabled: true
affect-creative: false
protect-placeholder: true
show-regen-timer: true
global-worlds: []

ores:
  COAL_ORE:
    placeholder: COBBLESTONE
    delay-seconds: 20
  DEEPSLATE_COAL_ORE:
    placeholder: COBBLED_DEEPSLATE
    delay-seconds: 20
  IRON_ORE:
    placeholder: COBBLESTONE
    delay-seconds: 45
  DEEPSLATE_IRON_ORE:
    placeholder: COBBLED_DEEPSLATE
    delay-seconds: 45
  DIAMOND_ORE:
    placeholder: COBBLESTONE
    delay-seconds: 180
  DEEPSLATE_DIAMOND_ORE:
    placeholder: COBBLED_DEEPSLATE
    delay-seconds: 180
  ANCIENT_DEBRIS:
    placeholder: BASALT
    delay-seconds: 300

zones: {}
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, consider supporting development:

- Bitcoin (BTC): `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
