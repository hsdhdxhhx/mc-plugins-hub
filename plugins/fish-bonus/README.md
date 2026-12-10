---
name: FishBonus
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/fish-bonus/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/fish-bonus/FishBonus-1.0.0.jar
summary: Configurable weighted bonus rewards and experience when players catch fish on Paper 26.x.
---
FishBonus adds configurable weighted bonus rewards and experience when players catch fish. Server administrators can customize drop tables, delivery behavior, and MiniMessage notifications in `config.yml`.

## Features
- Configurable trigger chance on every caught fish (`PlayerFishEvent.State.CAUGHT_FISH`).
- Weighted reward table with min/max item amounts and optional bonus XP.
- Flexible item delivery to player inventory (with overflow drop), player location, or hook location.
- Adventure MiniMessage notifications via actionbar or chat.
- Live config reload and reward roll preview command with tab completion.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/fishbonus reload` | Reload `config.yml` | `fishbonus.admin` | `op` |
| `/fishbonus test` | Preview a weighted reward roll | `fishbonus.admin` | `op` |
| — | Receive bonus fishing rewards | `fishbonus.use` | `true` |

Alias: `/fb`

## Default `config.yml`

```yaml
bonus-chance: 0.25
delivery-mode: inventory

notification:
  mode: actionbar
  message: "<gold>Bonus catch! <yellow>+<amount> <item></yellow>"
  exp-suffix: " <aqua>(+<exp> XP)</aqua>"

rewards:
  prismarine_shard:
    material: PRISMARINE_SHARD
    amount-min: 1
    amount-max: 3
    weight: 40
    exp-bonus: 5
  gold_nugget:
    material: GOLD_NUGGET
    amount-min: 2
    amount-max: 6
    weight: 30
    exp-bonus: 8
  emerald:
    material: EMERALD
    amount-min: 1
    amount-max: 2
    weight: 15
    exp-bonus: 15
  nautilus_shell:
    material: NAUTILUS_SHELL
    amount-min: 1
    amount-max: 1
    weight: 10
    exp-bonus: 20
  diamond:
    material: DIAMOND
    amount-min: 1
    amount-max: 1
    weight: 5
    exp-bonus: 35
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
