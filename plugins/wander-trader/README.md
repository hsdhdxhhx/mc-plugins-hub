---
name: WanderTrader
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/wander-trader/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/wander-trader/WanderTrader-1.0.0.jar
summary: Customize Wandering Trader offers through config.yml with chance and use limits.
---
# WanderTrader

WanderTrader allows server administrators to add or replace Wandering Trader offers using `config.yml`. Each offer supports custom ingredients, max uses, price multipliers, and spawn probability.

## Features
- Add custom trades to newly spawned Wandering Traders or replace vanilla offers completely.
- Supports one or two ingredients per trade, custom max uses, and per-trade roll chances.
- Includes a `/wandertrader spawn` command to test configured offers immediately.
- Uses `Material.matchMaterial` for safe item resolution across Paper 26.x updates.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/wandertrader spawn` | Spawn a configured Wandering Trader at your location | `wandertrader.admin` | `op` |
| `/wandertrader reload` | Reload `config.yml` | `wandertrader.admin` | `op` |

## Configuration
```yaml
# WanderTrader configuration
replace-vanilla: false

trades:
  - result:
      material: NAME_TAG
      amount: 1
    ingredients:
      - material: EMERALD
        amount: 8
    max-uses: 3
    experience-reward: true
    price-multiplier: 0.05
    chance: 1.0
  - result:
      material: SADDLE
      amount: 1
    ingredients:
      - material: EMERALD
        amount: 6
      - material: LEATHER
        amount: 2
    max-uses: 2
    experience-reward: true
    price-multiplier: 0.05
    chance: 0.75

messages:
  spawned: "<green>Spawned a configured Wandering Trader.</green>"
  player-only: "<red>This command can only be used by a player.</red>"
  reloaded: "<green>WanderTrader configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
