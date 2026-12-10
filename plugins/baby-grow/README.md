---
name: BabyGrow
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/baby-grow/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/baby-grow/BabyGrow-1.0.0.jar
summary: Accelerates baby mob growth when fed configurable food items on Paper 26.x.
---
# BabyGrow

BabyGrow lets players feed baby animals with configured food items to speed up their growth into adults.

## Features
- Accelerates baby mob aging by a configurable number of ticks per feed.
- Supports any valid Minecraft material key in `feed-items`.
- Consumes one item in Survival/Adventure mode and plays particle and sound feedback.
- Includes in-game tick adjustment and live config reload.

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| — | Feed baby mobs to speed up growth | `babygrow.use` |
| `/babygrow set <ticks>` | Set growth ticks per feed | `babygrow.admin` |
| `/babygrow reload` | Reload `config.yml` | `babygrow.admin` |

## Default Configuration
```yaml
growth-ticks-per-feed: 2400
play-effects: true
feed-items:
  - wheat
  - carrot
  - potato
  - beetroot
  - wheat_seeds
  - apple
  - golden_carrot
messages:
  updated: "&aGrowth per feed set to &f{ticks} &aticks."
  reloaded: "&aBabyGrow configuration reloaded."
  invalid-number: "&cPlease enter a valid integer (minimum 20)."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /babygrow <set <ticks>|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
