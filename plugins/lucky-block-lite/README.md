---
name: LuckyBlockLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/lucky-block-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/lucky-block-lite/LuckyBlockLite-1.0.0.jar
summary: "Break configurable lucky blocks in survival to trigger weighted random loot, mobs, potion effects, or fireworks."
---
LuckyBlockLite turns configurable blocks broken in survival into weighted random events such as item drops, mob spawns, potion effects, explosions, and fireworks. Server admins can either use any block of the configured material or require custom-named lucky block items distributed via command.

## Features

- Configurable block material (`SPONGE`, `GOLD_BLOCK`, or any solid block) and world allowlist
- Optional strict mode that only triggers on placed custom lucky block items
- Weighted random outcome table supporting loot drops, mob spawns, potion effects, explosions, and fireworks
- Command to give custom-named lucky blocks, inspect outcome probabilities, and reload configuration

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/luckyblock list` | List configured outcomes and drop weights | `luckyblock.list` | `true` |
| `/luckyblock give <player> [amount]` | Give custom lucky block items to a player | `luckyblock.give` | `op` |
| `/luckyblock reload` | Reload `config.yml` | `luckyblock.reload` | `op` |
| — | Allow breaking lucky blocks to trigger outcomes | `luckyblock.use` | `true` |
| — | Grants all admin permissions | `luckyblock.admin` | `op` |

## Default Configuration

```yaml
worlds: []

block:
  material: SPONGE
  require-custom-item: false
  cancel-normal-drops: true
  survival-only: true
  item-name: "Lucky Block"
  item-lore:
    - "Place and break in survival"
    - "for a random outcome."

outcomes:
  diamond_cache:
    name: "Diamond Cache"
    type: LOOT
    weight: 15
    message: "You uncovered a cache of diamonds."
    items:
      - material: DIAMOND
        min-amount: 2
        max-amount: 5
      - material: EMERALD
        min-amount: 1
        max-amount: 3
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development with Bitcoin:

`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
