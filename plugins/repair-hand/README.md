---
name: RepairHand
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/repair-hand/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/repair-hand/RepairHand-1.0.0.jar
summary: Repair the item in your main hand using player experience with configurable costs and cooldowns.
---
RepairHand lets players repair the damaged item in their main hand using experience points. It supports per-point or flat XP pricing, configurable cooldowns, and MiniMessage formatting.

## Features

- Repair the held item with `/repair` or `/fix` using player experience
- Choose between per-durability-point or flat XP cost modes
- Configurable cooldowns and bypass permissions
- Reload configuration in-game with `/repair reload`

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/repair` (`/fix`) | Repairs the damaged item in the main hand | `repairhand.use` |
| `/repair reload` | Reloads `config.yml` from disk | `repairhand.reload` |
| `repairhand.use` | Allows using `/repair` and `/fix` | `true` |
| `repairhand.free` | Repairs items without deducting XP | `op` |
| `repairhand.bypass.cooldown` | Bypasses the repair cooldown | `op` |
| `repairhand.reload` | Allows running `/repair reload` | `op` |

## Configuration

```yaml
# RepairHand configuration

# Cost calculation mode: "per-point" or "flat"
cost-mode: per-point

# XP cost per durability point when cost-mode is "per-point" (rounded up)
cost-per-point: 1.0

# Flat XP cost when cost-mode is "flat"
flat-cost: 50

# Cooldown between repairs in seconds (0 to disable)
cooldown-seconds: 30

# Play anvil sound on successful repair
play-sound: true

# Messages support MiniMessage formatting
messages:
  repaired: "<green>Repaired your item (<white>{damage}</white> durability) for <white>{cost}</white> XP.</green>"
  repaired-free: "<green>Repaired your item (<white>{damage}</white> durability) at no XP cost.</green>"
  no-item: "<red>Hold a damaged item in your main hand.</red>"
  not-damageable: "<red>This item cannot be repaired.</red>"
  already-repaired: "<yellow>This item is already at full durability.</yellow>"
  not-enough-xp: "<red>You need <white>{cost}</white> XP to repair this item (you have <white>{xp}</white> XP).</red>"
  cooldown: "<red>Wait <white>{seconds}</white>s before repairing again.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>Only players can use this command.</red>"
  reloaded: "<green>RepairHand configuration reloaded.</green>"
  usage: "<red>Usage: /repair [reload]</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
